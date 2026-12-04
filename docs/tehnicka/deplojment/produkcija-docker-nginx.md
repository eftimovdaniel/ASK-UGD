# Продукција, Docker и Nginx

{% hint style="warning" %}
**Ова е предлог-архитектура изведена од барањата на системот, не опис на постоечка инсталација.** Трудот не опишува продукциски деплојмент. Прилагодете имиња, патеки и порти според вашиот `docker-compose.yml` и `start.sh`.
{% endhint %}

> Поврзани: Деплојмент · Конфигурација · Пристап и сесии · Безбедност

### 1. Топологија

```text
Интернет ──► Nginx (HTTPS, лимити) ──► backend (FastAPI :8000)
                                         ├──► Qdrant  (:6333, само внатрешно)
                                         ├──► Redis   (:6379, само внатрешно)
                                         └──► LLM доставувач (надворешно, HTTPS)
```

Принципи:

- **Qdrant и Redis не се јавно достапни.** Само backend ги користи.
- **Nginx е единствената јавна точка.** Таму се HTTPS, лимитот на тело и заштитата на `/metrics`.
- Backend работи зад proxy, па се вклучува `trust_proxy_headers` со точен `trusted_proxy_hops`.

### 2. `docker-compose.yml` (скелет)

```yaml
# Илустрација. Прилагодете според вашиот реален compose.
services:
  qdrant:
    image: qdrant/qdrant:latest
    restart: unless-stopped
    volumes:
      - qdrant_data:/qdrant/storage
    ports:
      - "127.0.0.1:6333:6333"       # само локално

  redis:
    image: redis:7
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    ports:
      - "127.0.0.1:6379:6379"       # само локално

  backend:
    build: ./backend                 # backend/Dockerfile
    restart: unless-stopped
    env_file: ./backend/.env
    environment:
      REDIS_URL: redis://redis:6379/0
    depends_on:
      - qdrant
      - redis
    volumes:
      - model_cache:/root/.cache/askugd   # да не се преземаат моделите при секој рестарт
    expose:
      - "8000"

volumes:
  qdrant_data:
  redis_data:
  model_cache:
```

| Елемент | Причина |
|---|---|
| `127.0.0.1:6333:6333` | портата е врзана само за локалниот компјутер, не е јавна |
| `restart: unless-stopped` | автоматски се подига по пад или рестарт на машината |
| Named volumes | податоците преживуваат рестарт на контејнерите |
| `model_cache` | моделите не се преземаат повторно при секој рестарт |
| `expose` наместо `ports` | backend е достапен само за Nginx, не директно од интернет |

{% hint style="danger" %}
Во продукција **никогаш** не користете `docker compose down -v` без бекап. Тоа ги брише named volumes, значи и базата.
{% endhint %}

*(Препорака, не е дел од трудот: `depends_on` не чека Qdrant да биде спремен. Додадете `healthcheck` за Qdrant и Redis, за backend да стартува кога тие навистина одговараат.)*

### 3. Dockerfile (скелет)

Вистинскиот `backend/Dockerfile` (скратено):

```dockerfile
FROM python:3.12-slim
ENV HF_HOME=/models FASTEMBED_CACHE_PATH=/models/fastembed
WORKDIR /srv
COPY requirements-api.txt requirements.txt        # само чат API (без PDF и OCR)
RUN pip install --no-cache-dir -r requirements.txt && useradd -m appuser ...
USER appuser
# моделите се симнуваат при build (lazy_load), за рестарт да не ги влече пак (3.2 GB)
RUN python -c "from fastembed import TextEmbedding, SparseTextEmbedding; ..."
COPY --chown=appuser:appuser app ./app
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=300s CMD ... /health
CMD ["sh", "-c", "gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w ${WEB_CONCURRENCY:-1} -b 0.0.0.0:${PORT:-8000} --timeout 120 --graceful-timeout 30"]
```

| Одлука | Причина |
|---|---|
| `requirements-api.txt` | PDF, OCR и scraper зависностите се потребни само за внесување, не за сервирање |
| Непривилегиран `appuser` | помала штета при пробив |
| Моделите се симнуваат при build | рестарт на бесплатен хост да не ги влече пак |
| `-w ${WEB_CONCURRENCY:-1}` | секој worker ги држи моделите во RAM (околу 4 до 6 GB), на мал хост е 1 |
| `--timeout 120` | долги SSE одговори |

Проектот има и `render.yaml` за Render (Docker, `healthCheckPath: /health`, `TRUST_PROXY_HEADERS=true`, `LLM_MAX_CALLS_PER_HOUR=100`, `LLM_MAX_CALLS_PER_DAY=500`) и `backend/docker-compose.yml` што подига **само Qdrant и Redis** врзани на `127.0.0.1` (за локален развој).

{% hint style="info" %}
При **повеќе workers** без Redis секој процес има свој кеш, историја и ограничувач, па лимитот се множи. Затоа `REDIS_URL` е задолжителен кога има повеќе процеси.
{% endhint %}

### 4. Nginx

```nginx
# Илустрација. Домен и сертификати зависат од вашиот сервер.
server {
    listen 443 ssl http2;
    server_name askugd.example.mk;

    ssl_certificate     /etc/ssl/askugd/fullchain.pem;
    ssl_certificate_key /etc/ssl/askugd/privkey.pem;

    # Втор слој на лимитот на тело (првиот е body_size_limit во апликацијата)
    client_max_body_size 64k;

    # SSE: без бафер, долг read timeout
    location /chat/stream {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 300s;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Метриките само од внатрешна мрежа
    location = /metrics {
        allow 10.0.0.0/8;
        deny all;
        proxy_pass http://backend:8000;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location / {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name askugd.example.mk;
    return 301 https://$host$request_uri;
}
```

**Зошто овие поставки:**

| Поставка | Причина |
|---|---|
| `proxy_buffering off` на `/chat/stream` | без ова Nginx ги собира токените и ги праќа одеднаш, па стримингот не се гледа |
| `proxy_read_timeout 300s` | подолги одговори не се прекинуваат |
| `X-Forwarded-For $proxy_add_x_forwarded_for` | го **додава** вистинскиот IP на **десниот крај**, што апликацијата го чита |
| `client_max_body_size` | втор слој на лимит на тело, апликацијата проверува само `Content-Length` |
| Ограничување на `/metrics` | дополнително на клучот, не наместо него |
| Пренасочување од 80 на 443 | целиот сообраќај е шифриран |

`client_max_body_size` треба да е усогласен со `_MAX_BODY_BYTES` во апликацијата. Ако Nginx е построг, студентот добива `413` од Nginx, а ако е поблаг, од апликацијата.

### 5. Усогласување Nginx и апликација

1. Nginx е единствен proxy: `trust_proxy_headers=true`, `trusted_proxy_hops=0`.
2. Има CDN пред Nginx: `trusted_proxy_hops=1`.
3. Дозволени `Origin`-и се само вистинските адреси на УГД.
4. `api_access_key` и тајната за сесии се поставени.

### 6. HTTPS

HTTPS се става на Nginx (на пример Let's Encrypt). Виџетот на `https://` страница не смее да повикува `http://` backend, бидејќи прелистувачот го блокира тоа (mixed content).

### 7. Ажурирање без прекин

| Што се менува | Постапка |
|---|---|
| Документи | внесување во живо, без рестарт |
| Backend код | нов контејнер, префрлете го сообраќајот откако `/ready` ќе одговори |
| Модел на LLM | промена на `llm_model` и URL во `.env`, па рестарт |
| Embedding модел | **нов индекс** (видете подолу) |

{% hint style="danger" %}
Промена на embedding моделот (или `dense_dim`) ја прави постоечката колекција некомпатибилна, бидејќи векторите се различни. Создадете нова колекција, внесете сè, па префрлете го `qdrant_collection`.
{% endhint %}

### 8. Бекап

- **Qdrant:** snapshot на колекцијата или бекап на volume.
- Базата е **извлечена** од документите, па изворните PDF-ови се вистинскиот бекап. Колекцијата може да се обнови со повторно внесување.

```bash
curl -s -X POST http://localhost:6333/collections/AskUGD/snapshots
```

*(Проверете ја командата за вашата верзија на Qdrant.)*

### 9. Предлози што не се во трудот

Следново е моја препорака, не опис на постоечко поставување.

| Предлог | Причина |
|---|---|
| `limit_req` во Nginx на `/chat` и `/chat/stream` | втор слој против преоптоварување, пред да стигне до апликацијата |
| Мониторинг на `/ready` | автоматско известување кога Qdrant падне |
| Ротација на логови | прашањата може да бидат во логови, ограничете го чувањето |
| Автоматски бекап (snapshot) на Qdrant | брзо враќање по загуба на податоци |
