---
description: GET /metrics, внатрешни метрики (само со клуч)
---

# GET /metrics

[← Назад на API и ендпоинти](api-endpointi.md)

Враќа внатрешни метрики на системот. Достапен е **само** со `X-API-Key`.

## 1. Однесување

| Состојба | Код | Значење |
|---|---|---|
| `api_access_key` **не е конфигуриран** | `403` | ендпоинтот е затворен (secure by default) |
| клуч е конфигуриран, но барањето нема или има погрешен | `401` | обидете се со валиден клуч |
| валиден клуч | `200` | метрики |

```python
@app.get("/metrics")
async def get_metrics(request: Request) -> dict:
    if not settings.api_access_key:
        raise HTTPException(status_code=403, detail="Metrics се затворени")
    if not verify_api_key(request.headers.get("x-api-key")):
        raise HTTPException(status_code=401, detail="Невалиден API клуч")
    return {**metrics.snapshot(), **answer_cache.stats()}
```

{% hint style="success" %}
Заборавена конфигурација значи **затворено**, не отворено. Клучот се споредува со `hmac.compare_digest`.
{% endhint %}

## 2. Што враќа

Одговорот е спој од `metrics.snapshot()` и `answer_cache.stats()`:

| Поле | Значење |
|---|---|
| `requests` | вкупен број на барања |
| `errors` | барања со статус 500 или повеќе |
| `avg_latency_ms` | просечно време на обработка |
| `cache_size` | број записи во кешот (`-1` за Redis) |
| `cache_hits`, `cache_misses` | погодоци и промашувања |
| `cache_hit_rate` | удел на погодоци (0 до 1) |
| `cache_backend` | `memory` или `redis` |

Секое барање добива и `X-Request-ID` (12 знаци), што се појавува во JSON логовите.

## 3. Пример

```bash
curl -s https://<хост>/metrics -H "X-API-Key: <клуч>"
```

## 4. Како да ги читате метриките

| Показател | Што да барате |
|---|---|
| висок удел на погодоци во кешот | помалку LLM повици, пониски трошоци |
| раст на грешки | проверете Qdrant, LLM квота |
| раст на времето на обработка | претоварување, бавен LLM, реранкирање |

## 5. Ограничување на пристапот

Во продукција ограничете го `/metrics` и на ниво на Nginx (само интерна мрежа или одредени IP). Видете [Продукција, Docker и Nginx](../../deplojment/produkcija-docker-nginx.md).
