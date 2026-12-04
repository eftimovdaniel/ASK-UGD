---
description: GET /health и GET /ready
---

# GET /health и GET /ready

[← Назад на API и ендпоинти](api-endpointi.md)

Два ендпоинти за следење и оркестрација. Немаат `guard`, бидејќи не враќаат податоци и не повикуваат јазичен модел.

## 1. Разлика

| Ендпоинт | Прашање | Користење |
|---|---|---|
| `/health` | дали процесот е жив? | liveness: ако не одговара, рестартирајте го контејнерот |
| `/ready` | дали е спремен да прима сообраќај (вклучувајќи Qdrant)? | readiness: ако не е спремен, не му праќајте барања |

{% hint style="info" %}
`/health` може да е „ок“ додека Qdrant е паднат, а системот не може да одговара на прашања. Балансерот и Docker `healthcheck` треба да се водат по `/ready`.
{% endhint %}

## 2. Проверка

```bash
curl -s http://localhost:8000/health
curl -s http://localhost:8000/ready
```

| Ендпоинт | Одговор | Код |
|---|---|---|
| `/health` | `{"status":"ok"}` | `200` |
| `/ready`, Qdrant одговара | `{"status":"ready"}` | `200` |
| `/ready`, Qdrant не одговара | `{"status":"not ready"}` | `503` |

`/health` намерно **не** го проверува Qdrant. `/ready` вика `vectorstore.ready()`.

## 3. Користење во Docker Compose

Во `backend/Dockerfile` `HEALTHCHECK` вика **`/health`** на секои 30 s, со `--start-period=300s`, бидејќи првото вчитување на моделите трае долго. Render `healthCheckPath` е исто `/health`.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=300s \
    CMD python -c "import os,urllib.request; p=os.environ.get('PORT','8000'); urllib.request.urlopen(f'http://127.0.0.1:{p}/health', timeout=3)"
```

За балансер што треба да знае дали Qdrant е достапен користете `/ready`.

## 4. Дијагностика

| Резултат | Значење | Следен чекор |
|---|---|---|
| `/health` не одговара | процесот не работи | логови на контејнерот |
| `/health` ок, `/ready` не | зависност (Qdrant) недостапна | проверете Qdrant и `QDRANT_URL` |
| и двата ок, но чатот не работи | проблем во LLM или конфигурација | [Проблеми и checklist](../../deplojment/problemi-i-checklist.md) |
