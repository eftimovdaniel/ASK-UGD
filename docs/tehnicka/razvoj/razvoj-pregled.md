# Развој, преглед

Оваа страница е за некој што ќе го менува кодот: како е организиран проектот, како модулите зависат еден од друг и каде да почне за да направи одредена измена.

> Поврзани: Архитектура · Модели на податоци · Водич за проширување · Одлуки за дизајн · Тестирање

### 1. Технолошки стек

| Слој | Технологија | Причина |
|---|---|---|
| Backend јазик | **Python** | богат екосистем за NLP, ML и AI |
| Веб рамка | **FastAPI** | брзина, вграден async, автоматска валидација на влез |
| Векторска база | **Qdrant** | пребарување по сличност, повеќе вектори по точка (потребно за хибридно) |
| Густи вектори | **e5** (мултијазичен, 1024-d) | иста смисла на различни јазици дава блиски вектори |
| Ретки вектори | **BM25** со IDF | точни шифри, износи, датуми |
| Реранкирање | **cross-encoder** | гледа прашање и дел заедно, па е попрецизно |
| PDF текст | **PyMuPDF** (`fitz`) | реконструкција на текст од PDF инструкции |
| PDF табели | **pdfplumber** | геометрија на ќелии (координати) |
| LLM клиент | **OpenAI-компатибилен** | замена на доставувач со промена на URL и клуч |
| Кеш и состојба | **Redis** (опционално) | споделена состојба меѓу повеќе процеси |
| Транспорт | **SSE** | стриминг на одговорот |
| Frontend | **TypeScript** виџет | нема логика за пребарување или генерирање |

### 2. Слоеви

| # | Слој | Модул | Улога |
|---|---|---|---|
| 1 | API | `chat.py` | прима барања, ги проверува и ги насочува. Тенок слој, само комуникација |
| 2 | Безбедност | `security.py`, middleware | ограничување на честота, големина, пристап. Се извршува **пред** јадрото |
| 3 | Јадро | `pipeline.py` | заеднички тек: `start_turn` → `plan` → `commit` |
| 4 | Компоненти | векторизација, пребарување, генерирање, историја, кеш | градбени блокови на јадрото |
| 5 | Внесување | `run_ingestion.py` и модулите што ги повикува | одвоено од работата во реално време |

Правило: **`chat.py` е само „цевка“.** Логиката е во `pipeline.py`, па `/chat` и `/chat/stream` даваат ист резултат и се разликуваат само во испораката.

### 3. Мапа на модули

| Модул | Улога |
|---|---|
| `chat.py` | ендпоинти, `guard`, SSE настани |
| `pipeline.py` | `start_turn`, `plan`, `commit` |
| `security.py` | `sanitize_question`, `_INJECTION_RE`, `scrub_leaked_answer`, `verify_api_key`, `chat_allowed`, ограничувачи |
| `sessions.py` | потпишани сесии (`mint_session_id`, `resolve_session_id`) |
| `retriever.py` | `retrieve`: повеќе верзии на прашањето, дедупликација, реранкирање, праг |
| `vectorstore.py` | `ensure_collection`, `upsert_chunks`, `delete_by_source`, `search` |
| `rerank.py` | cross-encoder со fallback |
| `generator.py` | `_build_context`, `_build_messages`, `detect_language`, `generate`, `stream_generate` |
| `cache.py` | TTL и LRU кеш, `normalize_key` |
| `budget.py` | глобален лимит на повиците кон моделот, `consume_llm` |
| `pdf_loader.py` | `clean_text`, `_extract`, `load_pdf`, `load_pdf_bytes` |
| `table_extractor.py` | `extract_tables`, `TableBlock` |
| `chunker.py` | `chunk_document`, `neutralize_injections` |
| `chunker_tabeli.py` | `chunk_table_blocks` |
| `run_ingestion.py` | оркестрација на внесувањето |
| `eval/run_eval.py` | автоматска евалуација на пребарувањето |

### 4. Кој кого повикува

```mermaid
flowchart TD
    chat["chat.py"] --> sec["security.py"]
    chat --> pipe["pipeline.py"]
    pipe --> sess["sessions.py"]
    pipe --> sec
    pipe --> cache["cache.py"]
    pipe --> ret["retriever.py"]
    pipe --> gen["generator.py"]
    ret --> vs["vectorstore.py"]
    ret --> rr["rerank.py"]
    gen --> bud["budget.py"]
    ing["run_ingestion.py"] --> pdf["pdf_loader.py"]
    ing --> tab["table_extractor.py"]
    ing --> ch["chunker.py"]
    ing --> cht["chunker_tabeli.py"]
    ing --> vs
    ch --> sec
```

*(Дијаграмот е изведен од описот на модулите. Проверете го со вистинските увози.)*

Две забелешки од структурата:

- **Внесувањето и чекорот на читање се среќаваат само во `vectorstore.py`**, односно во Qdrant. Измена на едната страна не ја допира другата.
- **Надворешните зависности (Qdrant, моделот, Redis) се зад чисти граници.** Затоа повеќето измени се „додади функција“, не „преработи“.

### 5. Конфигурација

Сите поставки се во `settings` и се менуваат преку `.env`, без промена на код. Список и опис на страницата „Конфигурација“.

### 6. Поставување на околина за развој

```bash
git clone <репозиториум>
cd backend
cp .env.example .env              # внесете ги клучевите
docker compose up -d              # Qdrant и Redis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt   # (за само API: requirements-api.txt)
./start.sh                        # backend на http://localhost:8000
```

Проверка: `curl http://localhost:8000/ready`. Ако базата е празна, пуштете го внесувањето.

Python **3.12** (Dockerfile: `python:3.12-slim`). Зависностите се во `backend/requirements.txt` (целосно, со PDF и OCR) и `backend/requirements-api.txt` (само чат API, за хост). За OCR е потребен системски `tesseract` со јазици `mkd` и `eng`.

### 7. Конвенции во кодот

Од примерите во трудот:

| Конвенција | Пример |
|---|---|
| Идентификатори на транслитерирана македонска (латиница) | `parchinja`, `prashanje`, `odgovor`, `izvori` |
| Приватни функции со префикс `_` | `_extract`, `_build_context`, `_client_ip` |
| Константи со големи букви | `MAX_WORDS`, `NOISE_PATTERNS`, `_INJECTION_RE` |
| Регуларни изрази се компајлираат еднаш на ниво на модул | `_NOISE_RE`, `ARTICLE_RE` |
| Грешките при читање на документ се `PdfError` | документот се прескокнува, не се урнира внесувањето |
| Поставките се читаат од `settings`, не се пишуваат во код | `settings.llm_model` |
| Тајните не се логираат и не се комитираат | `.env` е во `.gitignore` |

*(Проверете ја конвенцијата за имиња со кодот, ова е забележано од исечоците во трудот.)*

### 8. Правила за секоја измена

1. **Безбедносните ознаки и ескејпирање не се допираат без причина.** `<` и `>` во `_build_context`, отпечатоците во `scrub_leaked_answer` и листата `_INJECTION_RE` се дел од заштитата.
2. **Листата на отпечатоци е иста на серверот и клиентот.** Ако ја менувате на едното место, сменете ја и на другото (`LEAK_ANSWER` во `promptGuard.ts`).
3. **Кеш и историја добиваат само проверен одговор.** Не запишувајте во нив пред `commit`.
4. **`fallback` не се отстранува.** Падот на Redis или реранкирањето не смее да го урне системот.
5. **Мерете пред и после.** Секоја промена на пребарувањето се проверува со `eval/run_eval.py`.
6. **Промена на embedding модел значи нова колекција.**

### 9. Каде да почнете

| Сакате да… | Почнете од |
|---|---|
| додадете нов тип документ | `pdf_loader.py`, `run_ingestion.py` |
| подобрите табели | `table_extractor.py`, `chunker_tabeli.py` |
| променете како се дели текстот | `chunker.py` |
| подобрите пребарување | `vectorstore.py`, `retriever.py`, `rerank.py` |
| променете стил на одговор | `generator.py` (system prompt, јазична директива) |
| додадете безбедносна проверка | `security.py` |
| додадете ендпоинт | `chat.py` |
| променете лимити | `settings` |
| заменете моделот | `.env`, `llm_extra()` |

Детални рецепти на страницата „Водич за проширување“.

### 10. Тестирање

| Ниво | Што се тестира | Каде |
|---|---|---|
| Единични | чисти функции (`clean_text`, `_preklop`, chunking, sanitize, кеш, лимитер, сесии, ID) | `tests/test_units.py` |
| Интеграциски | внесување и идемпотентност врз вистински Qdrant | `tests/test_integration.py` |
| API | порта, статус кодови, редослед на SSE | `tests/test_api.py` |
| Евалуација | hit rate на пребарувањето | `eval/run_eval.py` |
| Рачно | табели (тарифник), квалитет на одговори | |

```bash
pip install pytest httpx
pytest -q
```
