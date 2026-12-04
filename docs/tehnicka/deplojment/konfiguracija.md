# Конфигурација

Сите поставки се на едно место (`app/config.py`, класата `Settings`, `pydantic-settings`) и се менуваат **без промена на код**, преку променливи на околина или `.env`. Имињата се **case-insensitive**: `llm_model` во кодот е `LLM_MODEL` во `.env`. Шаблонот е `backend/.env.example`.

> Поврзани: Деплојмент · Продукција: Docker и Nginx · Пристап и сесии · Безбедност

### 1. Референца (вистински подразбрани вредности)

#### LLM

| Променлива | Default | Значење |
|---|---|---|
| `LLM_API_KEY` | *(празно)* | клуч на доставувачот. **Таен.** Без него `get_llm_client` фрла `RuntimeError` |
| `LLM_BASE_URL` | `https://api.groq.com/openai/v1` | адреса на OpenAI-компатибилен доставувач |
| `LLM_MODEL` | `openai/gpt-oss-120b` | модел (Groq) |
| `llm_temperature` | `0.1` | ниска, за помалку измислување |
| `max_answer_tokens` | `1200` | горна граница на должина на одговор |
| `llm_retries` | `3` | обиди кон LLM |

{% hint style="info" %}
За модели со „gpt-oss“ во името, `llm_extra()` додава `reasoning_effort = low`, за да се троши помалку токени и да се побрз одговорот. За други модели не се праќа ништо.
{% endhint %}

#### Qdrant и модели

| Променлива | Default | Значење |
|---|---|---|
| `QDRANT_URL` | `http://localhost:6333` | адреса на Qdrant |
| `QDRANT_API_KEY` | *(нема)* | клуч. Потребен за далечен Qdrant (во спротивно се пишува предупредување) |
| `QDRANT_COLLECTION` | `AskUGD` | име на колекцијата |
| `use_hybrid` | `true` | BM25 + RRF |
| `dense_model` | `intfloat/multilingual-e5-large` | густ модел (1024) |
| `dense_dim` | `1024` | димензија |
| `sparse_model` | `Qdrant/bm25` | редок модел |
| `rerank_model` | `jinaai/jina-reranker-v2-base-multilingual` | cross-encoder |

#### Пребарување

| Поставка | Default | Значење |
|---|---|---|
| `candidate_k` | `20` | кандидати по верзија на прашање |
| `top_k` | `5` | делови што одат до LLM |
| `rerank_threshold` | `0.15` | делови под овој праг (0 до 1) се отфрлаат |
| `max_retrieval_iterations` | `3` | најмногу верзии на прашање |
| `use_translation` | `true` | превод и транслитерација за пребарување |
| `use_query_rewrite` | `true` | претворање на надоврзувачко прашање во самостојно |
| `max_context_chars` | `12000` | вкупен буџет на контекст што му се дава на LLM |
| `history_message_chars` | `1200` | колку знаци од секоја порака од историјата |

#### Безбедност

| Променлива | Default | Значење |
|---|---|---|
| `API_ACCESS_KEY` | *(нема)* | таен клуч за директен API пристап и за `/metrics` |
| `SESSION_SECRET` | *(празно)* | тајна за HMAC потпис на `session_id` (ако е празно, се користи `API_ACCESS_KEY`; ако и тој е празен, ID е само nonce) |
| `CORS_ORIGINS` | *(празно)* | листа на дозволени `Origin`-и, одвоени со запирка |
| `rate_limit` | `20` | барања **по сесија** во 60 s |
| `rate_limit_ip` | `300` | барања **по IP** во 60 s |
| `TRUST_PROXY_HEADERS` | `false` | дали да се верува на `X-Forwarded-For` |
| `TRUSTED_PROXY_HOPS` | `1` | број доверливи proxy-ја пред апликацијата |
| `max_question_chars` | `1000` | максимална должина на прашање (и `max_length` во `ChatRequest`) |
| `_MAX_BODY_BYTES` | `64 KiB` | максимална големина на тело (во `main.py`, `413` над лимитот) |

#### Лимити на LLM повици (`budget.py`)

| Променлива | Default | Значење |
|---|---|---|
| `LLM_MAX_CALLS_PER_HOUR` | `0` | часовен лимит; `0` значи исклучено |
| `LLM_MAX_CALLS_PER_DAY` | `0` | дневен лимит; `0` значи исклучено |

Во `render.yaml` се поставени `100` на час и `500` на ден.

#### Кеш, историја, Redis

| Поставка | Default | Значење |
|---|---|---|
| `cache_ttl_seconds` | `900` | рок на кеширан одговор (15 минути) |
| `cache_max_size` | `1000` | капацитет (LRU) |
| `history_ttl_seconds` | `3600` | колку живее историја на сесија (1 час) |
| `history_max_turns` | `6` | колку последни пораки се враќаат како контекст |
| `REDIS_URL` | *(празно)* | **ако е поставен:** споделени кеш, историја, ограничувачи и буџет меѓу процеси; **задолжителен за 2+ workers** |
| `WEB_CONCURRENCY` | `1` | број на workers (секој ги држи моделите во RAM, околу 4 до 6 GB) |

#### OCR (само за внесување)

| Поставка | Default |
|---|---|
| `use_ocr` | `true` |
| `ocr_lang` | `mkd+eng` |
| `ocr_dpi` / `ocr_dpi_retry` | `300` / `400` |
| `ocr_psm` / `ocr_psm_retry` | `6` / `4` |
| `ocr_min_confidence` | `60.0` |
| `ocr_min_chars` | `20` |
| `ocr_quarantine_pii` | `true` |

Целосно објаснување: [OCR и карантин](../backend/ocr.md).

#### Document API (опционално)

| Променлива | Default |
|---|---|
| `DOC_API_URL` | *(празно, исклучено)* |
| `DOC_API_TOKEN` | *(празно)* |
| `doc_api_timeout` | `60` s |

#### Фиксни лимити во кодот

| Што | Вредност | Каде |
|---|---|---|
| Максимум страници во PDF | `500` | `pdf_loader.MAX_PAGES` |
| Максимум големина на PDF | `50 MB` | `pdf_loader.MAX_FILE_BYTES` |
| Максимум HTML / PDF при crawl | `5 MB` / `30 MB` | `html_scraper` |
| Максимум страници по crawl | `30` | `MAX_PAGES_PER_CRAWL` |
| Обиди кон Qdrant | `3`, пауза 1 s, 2 s | `vectorstore._with_retries` |

### 2. Пример за `.env`

```bash
# backend/.env (никогаш во git)
LLM_API_KEY=<таен клуч>
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_MODEL=openai/gpt-oss-120b

QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=
QDRANT_COLLECTION=AskUGD

REDIS_URL=redis://127.0.0.1:6379/0
WEB_CONCURRENCY=1

SESSION_SECRET=<јака случајна тајна>
API_ACCESS_KEY=<јак случаен клуч>
CORS_ORIGINS=https://www.ugd.edu.mk

LLM_MAX_CALLS_PER_HOUR=100
LLM_MAX_CALLS_PER_DAY=500
```

Сите променливи за прв старт: `backend/.env.example`.

{% hint style="warning" %}
Во `.env.example` и `config.py` подразбраниот модел е `openai/gpt-oss-120b`, а во `render.yaml` е `llama-3.3-70b-versatile`. Усогласете ги, за локално и облак да користат ист модел и квота.
{% endhint %}

### 2.1. Предупредувања при старт

`main.py` при стартување пишува во логот предупредувања кога:

| Состојба | Порака |
|---|---|
| `CORS_ORIGINS` не е поставен | browser барања нема да работат |
| `API_ACCESS_KEY` не е поставен и нема CORS | `/chat` е јавно достапен |
| нема `SESSION_SECRET` ни `API_ACCESS_KEY` | `session_id` не е потпишан |
| нема `REDIS_URL` | при 2+ workers историјата и лимитот не се делат |
| `WEB_CONCURRENCY` > 1 | секој worker ги вчитува моделите одново |
| Qdrant не е локален и нема клуч | ризик |

### 3. `trusted_proxy_hops`: како се одредува

Кодот ја чита адресата како `lanec[-(trusted_proxy_hops + 1)]`, од десно.

| Топологија | Што запишува последниот proxy | `trusted_proxy_hops` |
|---|---|---|
| Клиент → **Nginx** → backend | Nginx го додава `$remote_addr` (вистинскиот клиент) на десниот крај | **0** |
| Клиент → **CDN** → **Nginx** → backend | Nginx го додава IP на CDN, клиентот е еден чекор лево | **1** |
| Директно на backend (без proxy) | нема заглавие на кое се верува | `trust_proxy_headers=false` |

{% hint style="warning" %}
Премала вредност: сите корисници личат на IP на proxy-то, па делат еден лимит. Преголема вредност: се чита вредност што ја контролира клиентот, па лимитот се заобиколува.
{% endhint %}

### 4. Тајни

- `.env` **никогаш** во git (додајте го во `.gitignore`).
- Одвоени клучеви за развој и продукција.
- Ротирајте `api_access_key` и тајната за сесии при сомнеж за протекување. Ротација на тајната за сесии ги поништува постоечките сесии, па корисниците добиваат нови.
- Клучот на доставувачот на моделот е најчувствителен, бидејќи се однесува на квота и трошок.
