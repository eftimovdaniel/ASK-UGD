---
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# API и ендпоинти

## API и ендпоинти

[← Назад на Техничка документација](../../tehnicka-pocetna.md)

Backend: **FastAPI**. Фронтенд виджетот комуницира само преку овие ендпоинти.

### Преглед

| Метод  | Патека         | Опис                           | Заштита                                      |
| ------ | -------------- | ------------------------------ | -------------------------------------------- |
| `POST` | `/chat`        | Целосен одговор одеднаш        | `guard` (Origin или `X-API-Key`, rate limit) |
| `POST` | `/chat/stream` | Одговор дел по дел (SSE)       | `guard` (исто)                               |
| `GET`  | `/metrics`     | Внатрешни метрики              | `X-API-Key` задолжителен                     |
| `GET`  | `/health`      | Здравје на процесот            | нема                                         |
| `GET`  | `/ready`       | Подготвеност (вклучува Qdrant) | нема                                         |

{% hint style="info" %}
Двата чат-ендпоинти го делат истиот тек (`pipeline.py`: `start_turn → plan → commit`). Разликата е само во начинот на испорака.
{% endhint %}

### Безбедносна порта `guard`

Се извршува пред обработката:

```python
def guard(req: ChatRequest, request: Request) -> None:
    if not chat_allowed(request.headers.get("origin"), request.headers.get("x-api-key")):
        raise HTTPException(status_code=403, detail=ACCESS_DENIED)
    ip_adresa = _client_ip(request)
    if not ip_rate_limiter.allow(f"ip:{ip_adresa}"):
        raise HTTPException(status_code=429, detail="Премногу барања — обиди се за минута")
    kluc_sesija = req.session_id or ip_adresa
    if not session_rate_limiter.allow(f"s:{kluc_sesija}"):
        raise HTTPException(status_code=429, detail="Премногу барања — обиди се за минута")
```

#### Како се докажува пристап (`chat_allowed`)

| Начин                    | Кога                           | Објаснување                                                                                                 |
| ------------------------ | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| Заглавие **`Origin`**    | виџет во прелистувач           | го поставува прелистувачот (корисникот не може да го фалсификува); мора да е меѓу дозволените адреси на УГД |
| Заглавие **`X-API-Key`** | одржување / директен API повик | таен клуч; се споредува со `hmac.compare_digest`                                                            |

Виџетот работи **без вграден клуч** (кодот е јавен), а API-то не е отворено за сите.

### Статус кодови

| Код   | Кога                                                                         |
| ----- | ---------------------------------------------------------------------------- |
| `200` | успешно                                                                      |
| `401` | невалиден API клуч (на `/metrics`)                                           |
| `403` | неовластен пристап (`ACCESS_DENIED`); `/metrics` кога клуч не е конфигуриран |
| `413` | тело на барање поголемо од `_MAX_BODY_BYTES` (`Барањето е преголемо`)        |
| `429` | надминат лимит по IP или по сесија                                           |

### `POST /chat`

Враќа готов одговор со извори. Тек: `start_turn → plan → (generate) → commit`.

**Барање (`ChatRequest`):**

| Поле         | Тип                | Опис                                                                |
| ------------ | ------------------ | ------------------------------------------------------------------- |
| прашање      | string             | текст на прашање (се санитизира и скратува до `max_question_chars`) |
| `session_id` | string, опционално | потпишан идентификатор; ако недостасува/невалиден → се издава нов   |

Одговор: `{"answer": "…", "sources": [{"title", "url", "article_no", "source"}], "session_id": "…"}`. Прашањето е `question` (1 до 1000 знаци), `session_id` мора да одговара на `^[A-Za-z0-9_-]{8,64}$`. Детали: [POST /chat](chat.md).

### `POST /chat/stream` (SSE)

{% openapi-operation spec="AskUGD-api" path="/chat/stream" method="post" %}
[OpenAPI AskUGD-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/ec5704b1d1941060f3b9c4c8617f107569334c8e868351814a59ffd274a70845.yaml?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261208%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261208T131601Z&X-Amz-Expires=172800&X-Amz-Signature=97641b93211201dac1522b60157ccb7649c08e043ce8dc39b8f68426251ae315&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

```python
def stream():
    planiran = plan(turn)
    if isinstance(planiran, Ready):                 # познат одговор
        gotov = commit(turn, planiran.answer, planiran.sources, cacheable=planiran.cacheable)
        yield _sse({"type": "sources", "sources": gotov.sources, "session_id": turn.session_id})
        yield _sse({"type": "token", "token": gotov.answer})
        yield _sse({"type": "done"})
        return
    yield _sse({"type": "sources", "sources": planiran.sources, "session_id": turn.session_id})
    delovi = []
    for token in stream_generate(turn.prashanje, planiran.parchinja, turn.istorija):
        delovi.append(token)
        yield _sse({"type": "token", "token": token})
    gotov = commit(turn, "".join(delovi), planiran.sources, cacheable=True)
    if gotov.scrubbed:
        yield _sse({"type": "redact", "message": gotov.answer})
    yield _sse({"type": "done"})
```

#### Видови настани

| `type`    | Содржина                        | Забелешка                                                               |
| --------- | ------------------------------- | ----------------------------------------------------------------------- |
| `sources` | список на извори + `session_id` | се праќа прв                                                            |
| `token`   | дел од одговорот                | повеќекратно, како што пристигнува од LLM                               |
| `redact`  | заменска порака                 | кога `commit` открие протекување; интерфејсот го **отфрла** прикажаното |
| `error`   | грешка при обработка            | интерфејсот знае како да ја обработи                                    |
| `done`    | крај на одговор                 | последен настан                                                         |

Пример редослед:

```
data: {"type":"sources","sources":[...],"session_id":"<nonce>-<sig>"}

data: {"type":"token","token":"За "}
data: {"type":"token","token":"заверка "}
...
data: {"type":"done"}
```

{% hint style="warning" %}
`redact` постои бидејќи при стриминг деловите се испраќаат пред одговорот да може да се провери во целина.
{% endhint %}

### `GET /metrics`

```python
@app.get("/metrics")
async def get_metrics(request: Request) -> dict:
    if not settings.api_access_key:
        raise HTTPException(status_code=403, detail="Metrics се затворени")
    if not verify_api_key(request.headers.get("x-api-key")):
        raise HTTPException(status_code=401, detail="Невалиден API клуч")
    return {**metrics.snapshot(), **answer_cache.stats()}
```

* Без конфигуриран `api_access_key` → **403** (затворено по default).
* Враќа: време на обработка, број на барања/грешки, состојба на кешот (погодоци/промашувања).

### Фиксни намери (без LLM повик)

`fiksna_namera` пред пребарувањето препознава:

| Намера                            | Одговор             |
| --------------------------------- | ------------------- |
| обид за извлекување на инструкции | учтиво одбивање     |
| „кој те направи?“                 | порака за авторство |
| поздрав                           | поздрав             |

### Пример клиент

```bash
curl -N -X POST https://<хост>/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <клуч>" \
  -d '{"question": "Колку чини упис на семестар?"}'
```

{% hint style="warning" %}
Полето `question` е реално; хостот е илустративен.
{% endhint %}

### `GET /health` и `GET /ready`

Ендпоинти за следење и оркестрација (локалната поставеност ги користи за проверка).

| Ендпоинт  | Што проверува                                            | Кога да го користите                        |
| --------- | -------------------------------------------------------- | ------------------------------------------- |
| `/health` | процесот работи                                          | liveness: дали да се рестартира контејнерот |
| `/ready`  | процесот е спремен, **вклучувајќи дали Qdrant одговара** | readiness: дали да му се праќа сообраќај    |

```bash
curl -s http://localhost:8000/health
curl -s http://localhost:8000/ready
```

`/ready` враќа `503` кога Qdrant е недостапен. Формат и примери: [Health и Ready](health-i-ready.md).

{% hint style="info" %}
Разликата е важна: `/health` може да е „ок“ додека Qdrant е паднат, а системот не може да одговара. Балансерот треба да се води по `/ready`.
{% endhint %}

***

## Детално објаснување

### А. Што се случува при `POST /chat/stream` — по редослед

1. **Middleware `body_size_limit`** се извршува први, за секој `POST/PUT/PATCH`. Чита заглавие `Content-Length`; ако е цифра и поголемо од `_MAX_BODY_BYTES` → враќа `413` со JSON `{"detail":"Барањето е преголемо"}` и **не го повикува** остатокот (`call_next`). Ова е намерно _пред_ валидацијата на телото: преголемо тело не смее да се чита.
2. **FastAPI валидација** — `ChatRequest` ги проверува типовите на полињата. Неисправно барање се одбива уште тука (автоматски 422).
3. **`guard`** — три проверки по ред (види подолу).
4. **`start_turn`** → подготовка на прашање/сесија.
5. **Генератор `stream()`** → HTTP одговор со `text/event-stream`; секој `yield` е еден SSE настан.

### Б. `guard` — детално по проверка

#### Проверка 1: `chat_allowed(origin, x-api-key)`

Логиката е **ИЛИ**: доволно е едно од двете.

| Услов                                            | Заклучок                     |
| ------------------------------------------------ | ---------------------------- |
| `Origin` е во листата на дозволени адреси на УГД | пропушти (виџет)             |
| `X-API-Key` е валиден (`verify_api_key`)         | пропушти (одржување/скрипта) |
| ништо од горното                                 | `403 ACCESS_DENIED`          |

**Зошто `Origin` е доверлив за виџет:** го поставува **прелистувачот**, и JavaScript на страницата не може да го смени. Значи не треба таен клуч во кодот на виџетот (кој е јавен — секој може да го отвори DevTools).

{% hint style="warning" %}
**Ограничување:** `Origin` штити од други **сајтови** што користат вашиот API од прелистувач. Скрипта надвор од прелистувач (`curl`, Python) може да го постави `Origin` сама. Затоа е слој меѓу повеќе слоеви; реалната заштита од злоупотреба вклучува и rate limiting и глобалниот LLM кап.
{% endhint %}

#### Проверка 2: rate limit по IP

Клуч `ip:<адреса>`. Адресата доаѓа од `_client_ip` (види [IP и сесии](../bezbednost/rate-limiting.md)). Поблаг лимит поради NAT на кампусот.

#### Проверка 3: rate limit по сесија

Клуч `s:<session_id>`; ако нема `session_id` → паѓа назад на IP. Построг лимит.

Двата враќаат `429` со порака „Премногу барања — обиди се за минута“.

### В. Разликата `/chat` ⇄ `/chat/stream`

| Аспект                         | `/chat`                                 | `/chat/stream`                                 |
| ------------------------------ | --------------------------------------- | ---------------------------------------------- |
| Транспорт                      | еден JSON одговор                       | SSE (повеќе настани)                           |
| Кога клиентот добива текст     | кога е целосен                          | веднаш по токен                                |
| Тек на логика                  | `start_turn → plan → generate → commit` | **ист** (`stream_generate` наместо `generate`) |
| Кога се користи                | интеграции, тестови                     | виджет (подобро корисничко искуство)           |
| Проблем со проверка на одговор | проверен пред испорака                  | проверен **по** испорака → потребен `redact`   |

Затоа имаат ист резултат — логиката е во `pipeline.py`, а `chat.py` е само „цевка“.

### Г. `Ready` наспроти `NeedGenerate`

`plan()` враќа еден од два типа:

```python
Ready(answer=..., sources=[...])          # одговорот е веќе познат
NeedGenerate(parchinja=[...], sources=[...])  # треба LLM
```

**`Ready`** се враќа кога:

1. фиксна намера (поздрав/авторство/извлекување),
2. погодок во кеш,
3. `retrieve` не вратил ништо релевантно (`no_info_msg`).

**`NeedGenerate`** кога има релевантни делови. Во стриминг, `Ready` се испраќа како **еден** `token` настан (цел текст), следен од `done` — клиентот не мора да знае разлика.

### Д. SSE формат — што точно оди по жицата

Секој настан е линија `data: <JSON>` проследена со празен ред (`_sse` го пакува). Пример (илустративно):

```
data: {"type":"sources","sources":[{"title":"Тарифник","url":"https://..."}],"session_id":"Qx9...-1a2b3c4d5e6f7a8b"}

data: {"type":"token","token":"Упис"}

data: {"type":"token","token":" на семестар чини "}

data: {"type":"done"}

```

#### Зошто `sources` оди **прв**

Интерфејсот веднаш може да прикаже од кои документи доаѓа одговорот и да го зачува `session_id` за следното прашање, пред да почне текстот.

#### Обработка на клиентот

| `type`    | Што прави виџетот                                                                   |
| --------- | ----------------------------------------------------------------------------------- |
| `sources` | ги чува изворите (само безбедни линкови кон `ugd.edu.mk`), го зачувува `session_id` |
| `token`   | го додава во балонот (чист текст → безбедно форматирање)                            |
| `redact`  | **ја брише** прикажаната порака и ја заменува со `message`                          |
| `error`   | прикажува порака за грешка                                                          |
| `done`    | завршува приказ                                                                     |

### Ѓ. Статус кодови и што значат за интегратор

| Код | Причина                                                          | Што да направи клиентот                   |
| --- | ---------------------------------------------------------------- | ----------------------------------------- |
| 401 | невалиден `X-API-Key` (`/metrics`)                               | провери клуч                              |
| 403 | не поминува `chat_allowed`, или `/metrics` без конфигуриран клуч | провери `Origin` или клуч / конфигурација |
| 413 | тело над лимитот                                                 | скрати барање                             |
| 422 | невалидна шема (FastAPI)                                         | провери полиња                            |
| 429 | надминат лимит                                                   | почекај (повторно за \~минута)            |

### Е. `/metrics` — зошто 401 и 403 се различни

| Состојба                                     | Код     | Значење                                                                |
| -------------------------------------------- | ------- | ---------------------------------------------------------------------- |
| `api_access_key` **не е поставен**           | **403** | „ендпоинтот е затворен“ (грешка во конфигурација не смее да го отвори) |
| клуч поставен, но барањето нема/има погрешен | **401** | „обидете се со валиден клуч“                                           |

Ова е „secure by default“: заборавена конфигурација → **затворено**, а не отворено.

### Ж. Пример за интеграција (JavaScript, `fetch` + SSE)

```js
const res = await fetch("https://<хост>/chat/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json" },   // Origin го додава прелистувачот
  body: JSON.stringify({ question: "Колку чини упис?", session_id })
});
const reader = res.body.getReader();
const dec = new TextDecoder();
let buf = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buf += dec.decode(value, { stream: true });
  for (const part of buf.split("\n\n").slice(0, -1)) {
    const ev = JSON.parse(part.replace(/^data: /, ""));
    if (ev.type === "token") render(ev.token);
    if (ev.type === "redact") replaceAll(ev.message);
  }
  buf = buf.split("\n\n").pop();
}
```

{% hint style="warning" %}
Овој клиент е илустрација. Имињата на полињата (`question`, `session_id`) проверете ги со реалната шема.
{% endhint %}
