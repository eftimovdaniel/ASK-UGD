---
description: "Целосна конфигурација на AskUGD: каде и како се поставуваат променливите, што мора да се постави на Space и на сопствен сервер, сите променливи по групи, готови .env шаблони, проверка на ефективната конфигурација, предупредувања при старт и чести грешки."
---

# Конфигурација

[← Назад на Деплојмент](deplojment.md)

Целата конфигурација на AskUGD се поставува преку променливи на околината. Оваа страница објаснува каде се поставуваат, кои мора да се постават во секоја околина, што значи секоја од нив, како да се провери што навистина е активно и кои грешки се најчести.

{% hint style="info" %}
Вредностите по подразбирање се оние запишани во кодот и на другите страници од документацијата. Пред да се потпрете на некоја, потврдете ја во `app/config.py`.
{% endhint %}

## На еден поглед

| Прашање | Одговор |
|---|---|
| Каде е конфигурацијата? | во класата `Settings` во `app/config.py` |
| Како се менува вредност? | со променлива на околината со исто име, со големи букви |
| Што има предност? | променливата на околината има предност пред датотеката `.env` |
| Што е најважно да се постави? | клучот за моделот, Qdrant, `SESSION_SECRET`, `API_ACCESS_KEY`, `CORS_ORIGINS`, лимитите на повици |
| Како да знам што сум пропуштил? | при старт серверот пишува предупредување за најчестите пропусти |
| Што е различно на Space-от? | променливите се Secrets и променливи на Space-от, CORS има и втора листа во `app.py`, а предупредувањата при старт не се пишуваат |

## Како работи конфигурацијата

Сите поставки се полиња на класата `Settings` во `app/config.py`. Секое поле може да се замени со променлива на околината со исто име, напишано со големи букви: полето `top_k` се менува со `TOP_K`, а `cache_ttl_seconds` со `CACHE_TTL_SECONDS`.

Редоследот на предност, од највисок кон најнизок:

1. променлива на околината (од терминалот, од `docker compose`, од Secrets на Space-от),
2. датотеката `backend/.env`,
3. вредноста по подразбирање во `Settings`.

На Docker, блокот `environment` во compose има предност пред `env_file`. Така `backend/.env` останува ист за локален развој, а за контејнерот се препишува само она што мора да се разликува (на пример `QDRANT_URL`).

Пример за привремена промена без да се допре `.env`:

```bash
TOP_K=8 backend/start.sh
```

### Тајни

`backend/.env` содржи клучеви. Никогаш не оди во git, ниту во Docker сликата (сликата ја копира само папката `app`). На сервер ограничете ги дозволите:

```bash
chmod 600 backend/.env
```

Јака случајна вредност за `SESSION_SECRET` и `API_ACCESS_KEY` се добива со:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Користете различна вредност за секоја тајна и не ги споделувајте преку чет или е-пошта.

## Што мора да се постави, по околина

| Променлива | Локално | Space (продукција) | Docker на сервер |
|---|---|---|---|
| `LLM_API_KEY` | да | да (Secret) | да |
| `QDRANT_URL` | не (локален Qdrant) | да (Secret) | во compose: `http://qdrant:6333` |
| `QDRANT_API_KEY` | не | да (Secret) | празно ако Qdrant е само во внатрешната мрежа |
| `SESSION_SECRET` | препорачано | да | да |
| `API_ACCESS_KEY` | за `/metrics` и повици без `Origin` | да | да |
| `CORS_ORIGINS` | не | да (и втора листа во `app.py`) | да |
| `REDIS_URL` | по желба | не | во compose, ако има повеќе процеси |
| `TRUST_PROXY_HEADERS`, `TRUSTED_PROXY_HOPS` | не | `true` и проверен број | во compose |
| `LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY` | не | да, свесно | да, свесно |

### Шаблон: локално (`backend/.env`)

```bash
LLM_API_KEY=<таен клуч>
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_MODEL=openai/gpt-oss-120b

QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=AskUGD

SESSION_SECRET=<случајна вредност>
API_ACCESS_KEY=<случајна вредност>
```

Redis не е потребен: без `REDIS_URL` кешот, историјата и лимитите се во меморија.

### Шаблон: Space (Secrets и променливи)

На Space-от нема `.env`. Вредностите се поставуваат во подесувањата на Space-от, во „Variables and secrets“:

| Име | Тип |
|---|---|
| `LLM_API_KEY` | Secret |
| `QDRANT_URL` | Secret |
| `QDRANT_API_KEY` | Secret |
| `SESSION_SECRET` | Secret |
| `API_ACCESS_KEY` | Secret |
| `CORS_ORIGINS` | променлива |
| `TRUST_PROXY_HEADERS` | променлива (`true`) |
| `TRUSTED_PROXY_HOPS` | променлива (проверен број) |
| `LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY` | променливи (на пример `100` и `500`) |

Промена на променлива бара рестарт на Space-от. Промена на листата во `app.py` бара објавување:

```bash
git push space main
```

### Шаблон: Docker на сервер

`backend/.env`:

```bash
LLM_API_KEY=<таен клуч>
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_MODEL=openai/gpt-oss-120b

QDRANT_COLLECTION=AskUGD
QDRANT_API_KEY=            # празно ако Qdrant е само во внатрешната мрежа

SESSION_SECRET=<случајна вредност>
API_ACCESS_KEY=<случајна вредност>
CORS_ORIGINS=https://www.ugd.edu.mk

LLM_MAX_CALLS_PER_HOUR=100
LLM_MAX_CALLS_PER_DAY=500
```

`docker-compose.yml`, блокот `environment` на backend (има предност пред `.env`):

```yaml
    environment:
      QDRANT_URL: http://qdrant:6333
      REDIS_URL: redis://redis:6379/0
      TRUST_PROXY_HEADERS: "true"
      TRUSTED_PROXY_HOPS: "0"
      WEB_CONCURRENCY: "1"
```

Целата постапка е на страницата [Продукција: Docker и Nginx](produkcija-docker-nginx.md).

## Променливи по групи

### Модел (LLM)

| Променлива | Што прави | Забелешка |
|---|---|---|
| `LLM_API_KEY` | клучот за доставувачот на моделот | таен, без него нема одговори |
| `LLM_BASE_URL` | адресата на API-то на доставувачот | пример: `https://api.groq.com/openai/v1` |
| `LLM_MODEL` | моделот што одговара | пример: `openai/gpt-oss-120b` |
| `LLM_RETRIES` | број на повторни обиди кон моделот | **не се користи во кодот**: промената нема ефект ([Ограничувања](ogranicuvanja.md)) |
| `LLM_MAX_CALLS_PER_HOUR` | буџет на повици кон моделот на час | `0` значи исклучено |
| `LLM_MAX_CALLS_PER_DAY` | буџет на повици кон моделот на ден | `0` значи исклучено |

Температурата на моделот е `0.1`.

{% hint style="warning" %}
Буџетот на повици е **исклучен по подразбирање**. На јавна инстанца поставете го свесно, бидејќи инаку квотата на моделот нема кап. Вредностите во `render.yaml` се `100` на час и `500` на ден.
{% endhint %}

Колку прашања влегуваат во буџетот зависи од кешот и од јазикот на прашањата, бидејќи буџетот брои **повици**, не прашања:

```text
прашања = H / ( (1 − h) × c )
```

`H` е лимитот, `h` е уделот на кеш погодоци, а `c` е просечниот број повици по прашање (1 до 3). Пример: со `H = 100`, `h = 0,3` и `c = 1,2` излегуваат околу 119 прашања на час. Повеќе на [Капацитет и перформанси](kapacitet-i-performansi.md) и [Ограничување на честота](../backend/bezbednost/rate-limiting.md).

### База (Qdrant) и Redis

| Променлива | Што прави | Забелешка |
|---|---|---|
| `QDRANT_URL` | адресата на Qdrant | во контејнер **не** е `localhost`, туку `http://qdrant:6333` |
| `QDRANT_API_KEY` | клучот за Qdrant | потребен за далечен Qdrant (Qdrant Cloud) |
| `QDRANT_COLLECTION` | името на колекцијата | `AskUGD` |
| `DENSE_DIM` | димензија на густиот вектор | `1024` за `multilingual-e5-large` |
| `USE_HYBRID` | хибридно пребарување (густ и BM25 вектор) | исклучувањето ги губи точните совпаѓања, на пример кодови |
| `REDIS_URL` | Redis за кеш, историја, лимитери и буџет | без него сè е во меморија на еден процес |

Проверка дека базата и колекцијата се достапни:

```bash
curl -s -H "api-key: $QDRANT_API_KEY" "$QDRANT_URL/collections/AskUGD"
```

Проверка на Redis:

```bash
redis-cli -u "$REDIS_URL" ping
```

Ако Redis падне, системот продолжува во меморија и пишува предупредување. При повеќе процеси без Redis секој има свој кеш и бројачи, па лимитот се множи со бројот на процеси.

{% hint style="danger" %}
Промена на embedding моделот (или `DENSE_DIM`) ја прави постоечката колекција некомпатибилна, бидејќи векторите се различни. Создадете нова колекција, внесете сè и потоа сменете го `QDRANT_COLLECTION`.
{% endhint %}

### Безбедност и пристап

| Променлива | Што прави | Забелешка |
|---|---|---|
| `SESSION_SECRET` | таен клуч за потпишување на идентификаторите на сесија (HMAC) | `session_id` има облик `nonce-потпис` |
| `API_ACCESS_KEY` | клуч за пристап без дозволен `Origin` и за `/metrics` | без клуч `/metrics` враќа `403`, со погрешен клуч `401` |
| `CORS_ORIGINS` | листа на дозволени адреси на виџетот | без крајна коса |

`/chat` е дозволен кога `Origin` е во `CORS_ORIGINS` или кога е испратен точен `X-API-Key`. Во спротивно враќа `403`. Клучот се споредува со `hmac.compare_digest`. Повеќе на [Безбедност](../backend/bezbednost/bezbednost.md).

**CORS на Space-от е на две места.** Адресите се запишани и во `app.py` (`allow_origins`) и во променливата `CORS_ORIGINS`. Нова адреса мора да се додаде на двете, па да се објави. Илустрација на листата во `app.py` (точниот код може да се разликува):

```python
allow_origins=[
    "https://www.ugd.edu.mk",
    "https://eftimovdaniel-askugd-frontend.static.hf.space",
]
```

На Docker вариантата нема листа во код, па променливата е единствениот извор.

Проверка дека заштитата работи:

```bash
# без Origin и без клуч: очекуван 403
curl -i -X POST "$URL/chat" -H "Content-Type: application/json" -d '{"question":"тест"}'

# со клуч: очекуван одговор
curl -i -X POST "$URL/chat" -H "Content-Type: application/json" \
  -H "X-API-Key: $API_ACCESS_KEY" -d '{"question":"тест"}'

# метрики без клуч: очекуван 403, со погрешен клуч 401
curl -i "$URL/metrics"
curl -i "$URL/metrics" -H "X-API-Key: погрешен"
```

### Зад proxy

| Променлива | Што прави | Забелешка |
|---|---|---|
| `TRUST_PROXY_HEADERS` | дали се верува на `X-Forwarded-For` за вистинската IP | по подразбирање исклучено |
| `TRUSTED_PROXY_HOPS` | колку доверливи proxy-ја има пред апликацијата | со еден proxy (Nginx) е `0` |

Ако е `false` зад proxy, сите студенти изгледаат како една адреса и го делат лимитот по IP, па добиваат `429`. Апликацијата ја чита адресата од десниот крај на `X-Forwarded-For` (`lanec[-(trusted_proxy_hops + 1)]`), бидејќи Nginx ја додава вистинската адреса на крајот, а лажните што ги испраќа клиентот остануваат лево.

| Топологија | `TRUST_PROXY_HEADERS` | `TRUSTED_PROXY_HOPS` |
|---|---|---|
| Директно, без proxy | `false` | не се користи |
| Nginx пред апликацијата | `true` | `0` |
| CDN пред Nginx | `true` | `1` (изведено од формулата погоре) |
| Space | `true` | проверете според платформата |

### Лимити

| Променлива | Што прави | Вредност |
|---|---|---|
| `RATE_LIMIT` | барања по сесија во минута | `20` |
| `RATE_LIMIT_IP` | барања по IP во минута | `300` |
| `CACHE_TTL_SECONDS` | колку живее одговор во кешот | `900` |

Лимитот по IP треба да го трпи кампусот зад една адреса: `RATE_LIMIT_IP ≥ N × r`. Тој штити од еден агресивен извор, а буџетот од вкупното трошење.

### Пребарување и одговор

| Променлива | Што прави | Вредност |
|---|---|---|
| `TOP_K` | колку парчиња се даваат на моделот | `5` |
| `CANDIDATE_K` | колку кандидати се реранкираат | `20` |
| `RERANK_THRESHOLD` | праг на реранкерот | `0.15` |
| `MAX_CONTEXT_CHARS` | најмногу знаци контекст | `12000` |
| `MAX_ANSWER_TOKENS` | најмногу токени одговор | `1200` |

Овие вредности го менуваат квалитетот и трошокот. Пред да ги смените, пуштете:

```bash
.venv/bin/python eval/run_eval.py
```

и проверете дали прагот од `0.8` сè уште се достигнува.

### Внесување (OCR)

| Променлива | Што прави | Забелешка |
|---|---|---|
| `OCR_QUARANTINE_PII` | документите со имиња одат во `data/ocr/za_pregled` наместо во базата | види [OCR](../backend/ocr.md) |

### Сервер

| Променлива | Што прави | Забелешка |
|---|---|---|
| `PORT` | порта на backend-от | `8000` |
| `WEB_CONCURRENCY` | број на gunicorn процеси | `1`: секој процес држи 4 до 6 GB RAM заради моделите |
| `GRADIO_SSR_MODE` | SSR режим на Gradio на Space-от | `app.py` го исклучува. Не го менувајте |

## Предупредувања при старт

При старт `main.py` пишува предупредување за најчестите пропусти, меѓу кои непоставен `SESSION_SECRET`, непоставен `REDIS_URL` и далечен Qdrant без клуч. Пример од логот:

```text
SESSION_SECRET не е поставен
Моделите се вчитани (warmup)
```

Хостовите `localhost`, `127.0.0.1`, `::1` и `qdrant` се сметаат за локални, па за нив нема предупредување за клуч. Секое предупредување прочитајте го и одлучете дали е намерно.

{% hint style="warning" %}
Space-от го стартува `app.py`, не `main.py`, па на него овие предупредувања не се пишуваат. Променливите проверете ги рачно ([Продукција: Hugging Face Space](hugging-face-space.md)).
{% endhint %}

## Проверка на ефективната конфигурација

Што навистина е активно зависи од редоследот на предност, па не претпоставувајте.

**Docker: што ќе добие контејнерот.**

```bash
docker compose config                                   # compose со сите вредности
docker compose exec backend env | grep -E "QDRANT_URL|REDIS_URL|TRUST_PROXY|WEB_CONCURRENCY"
```

Намерно не се печатат клучевите. Ако `QDRANT_URL` покажува на `localhost`, најчестата грешка е тука.

**Дали сервисот е подготвен.**

```bash
curl -s "$URL/health"
curl -s "$URL/ready"
```

**Помошна скрипта (предлог).** Проверува најчести пропусти пред пуштање. Не е дел од системот:

```python
"""python check_env.py   (ги чита променливите од околината)"""
import os, re

problems = []

for name in ("LLM_API_KEY", "QDRANT_URL", "SESSION_SECRET", "API_ACCESS_KEY", "CORS_ORIGINS"):
    if not os.environ.get(name):
        problems.append(f"{name} не е поставен")

for name in ("SESSION_SECRET", "API_ACCESS_KEY"):
    value = os.environ.get(name, "")
    if value and len(value) < 32:
        problems.append(f"{name} е краток (користете најмалку 32 знаци)")

cors = os.environ.get("CORS_ORIGINS", "")
if re.search(r"/(?=[\s,\"\]]|$)", cors.replace("://", "")):
    problems.append("CORS_ORIGINS има крајна коса")

if os.environ.get("LLM_MAX_CALLS_PER_HOUR", "0") == "0" or os.environ.get("LLM_MAX_CALLS_PER_DAY", "0") == "0":
    problems.append("буџетот на LLM повици е исклучен (LLM_MAX_CALLS_* = 0)")

if os.path.exists("/.dockerenv") and "localhost" in os.environ.get("QDRANT_URL", ""):
    problems.append("QDRANT_URL покажува на localhost во контејнер")

print("\n".join(problems) if problems else "Нема пронајдени пропусти")
```

## Чести грешки

| Симптом | Најверојатна причина | Решение |
|---|---|---|
| `/ready` враќа `503` во Docker | `QDRANT_URL` покажува на `localhost` во контејнер | `QDRANT_URL: http://qdrant:6333` во `environment` |
| Виџетот добива `403` или CORS грешка | адресата не е во `CORS_ORIGINS` (на Space-от и во `app.py`) | додајте ја без крајна коса и рестартирајте или објавете |
| Сите студенти добиваат `429` | `TRUST_PROXY_HEADERS=false` зад proxy | `true` и точен `TRUSTED_PROXY_HOPS` |
| „Сервисот е привремено преоптоварен“ (`503`) | потрошен буџет на повици | почекајте или зголемете го лимитот |
| Квотата на моделот нема кап | `LLM_MAX_CALLS_*` се `0` | поставете ги |
| Промената на променлива нема ефект | `LLM_RETRIES` не се користи, или `environment` ја надвладува `.env` | проверете го редоследот на предност |
| `403` на `/metrics` | `API_ACCESS_KEY` не е поставен | поставете клуч |
| Промената на листата на Space-от не се гледа | не е објавена | `git push space main` |

Повеќе за дебагирање е на [Проблеми и контролна листа](problemi-i-checklist.md).

## Контролна листа

- [ ] `LLM_API_KEY` поставен (на Space како Secret)
- [ ] `QDRANT_URL` и `QDRANT_API_KEY` поставени (во Docker `QDRANT_URL` е `http://qdrant:6333`)
- [ ] `SESSION_SECRET` и `API_ACCESS_KEY` се јаки и случајни
- [ ] `CORS_ORIGINS` се само вистинските адреси, без крајна коса (и на Space-от, истите во `app.py`)
- [ ] `TRUST_PROXY_HEADERS` и `TRUSTED_PROXY_HOPS` одговараат на топологијата
- [ ] `LLM_MAX_CALLS_PER_HOUR` и `LLM_MAX_CALLS_PER_DAY` се поставени
- [ ] `REDIS_URL` е поставен ако има повеќе од еден процес
- [ ] `backend/.env` не е во git и има дозволи `600`
- [ ] Предупредувањата при старт се прочитани (локално и Docker)
- [ ] `/chat` без `Origin` и клуч враќа `403`, `/metrics` без клуч враќа `403` или `401`

## Поврзани страници

* [Деплојмент](deplojment.md): преглед на сите начини на пуштање.
* [Продукција: Hugging Face Space](hugging-face-space.md): каде и како се поставуваат Secrets.
* [Продукција: Docker и Nginx](produkcija-docker-nginx.md): compose, Nginx и HTTPS.
* [Безбедност](../backend/bezbednost/bezbednost.md): што штитат клучевите и CORS.