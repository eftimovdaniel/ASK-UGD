# Слоеви и модули

[← Назад на Техничка документација](../tehnicka-pocetna.md)

## Слоеви на backend

1. **API слој** (`chat.py`) — прима барања од интерфејсот, ги проверува и ги насочува. Тенок слој: само комуникација.
2. **Безбедносни механизми** (`security.py` и middleware) — rate limiting, проверка на големина на барање, проверка на пристап. Се извршуваат **пред** барањето да стигне до основната логика.
3. **Јадро (pipeline)** (`pipeline.py`) — заедничка логика за двата ендпоинти: `start_turn` → `plan` → `commit`.
4. **Компоненти на јадрото** — векторизација, пребарување + реранкирање, генерирање, историја, кеш.
5. **Ingestion** — одвоен од работата во реално време; се извршува однапред.

## Мапа на модули

Структура на `backend/` (според репозиториумот):

```text
backend/
├── app/
│   ├── main.py            # FastAPI: CORS, лимит на тело, observability, warmup, /health /ready /metrics
│   ├── config.py          # Settings (pydantic-settings)
│   ├── security.py        # rate limiters, API клуч, sanitize_question
│   ├── observability.py   # JSON логови, request id, метрики
│   ├── api/chat.py        # /chat, /chat/stream, guard, SSE
│   ├── models/schemas.py  # ChatRequest, ChatResponse, Source
│   └── core/              # логика на системот
├── ingestion/             # внесување (offline)
├── eval/                  # автоматска евалуација
├── data/                  # sources.yaml, pdfs/, ocr/
├── Dockerfile, docker-compose.yml, render.yaml
├── requirements.txt, requirements-api.txt
└── start.sh, start-prod.sh
```

| Модул | Улога |
|---|---|
| `app/main.py` | влезна точка, middleware (`body_size_limit`, `observability_middleware`), загревање на модели, `/health`, `/ready`, `/metrics` |
| `app/api/chat.py` | `guard`, `_client_ip`, `/chat`, `/chat/stream`, SSE настани |
| `app/core/pipeline.py` | `start_turn`, `plan`, `commit`, „нема информација“ на 5 јазици |
| `app/core/intents.py` | фиксни намери (поздрав, авторство, извлекување) и `scrub_leaked_answer` |
| `app/core/retriever.py` | `retrieve`, `extract_sources`, `RetrievalUnavailable` |
| `app/core/rewrite.py` | претворање на надоврзувачко прашање во самостојно |
| `app/core/translate.py` | транслитерација и превод на прашањето |
| `app/core/language.py` | `detect_language`, македонска латиница, транслитерација |
| `app/core/vectorstore.py` | `ensure_collection`, `upsert_chunks`, `delete_by_source`, `search`, `_with_retries` |
| `app/core/rerank.py` | cross-encoder реранкирање со fallback |
| `app/core/generator.py` | `_build_context`, `_build_messages`, `generate`, `stream_generate`, `llm_extra` |
| `app/core/prompts.py` | `SYSTEM_PROMPT` |
| `app/core/cache.py` | кеш на одговори (memory или Redis), `normalize_key` |
| `app/core/history.py` | историја на разговор (memory или Redis) |
| `app/core/sessions.py` | потпишани `session_id` |
| `app/core/budget.py` | часовен и дневен кап на LLM повици, `consume_llm` |
| `ingestion/run_ingestion.py` | оркестрација на внесувањето (`--only`, `--dry-run`, `--file`) |
| `ingestion/pdf_loader.py` | `clean_text`, `_extract`, `load_pdf`, `load_pdf_bytes` |
| `ingestion/ocr.py`, `ocr_ops.py` | OCR (Tesseract), кеш, карантин на лични податоци |
| `ingestion/table_extractor.py` | `extract_tables`, `TableBlock` (pdfplumber) |
| `ingestion/chunker.py` | `chunk_document` (членови или пасуси), `neutralize_injections` |
| `ingestion/chunker_tabeli.py` | `chunk_table_blocks` |
| `ingestion/html_scraper.py` | crawler и преземање на веб-страници и PDF |
| `ingestion/doc_api.py`, `pull_docs.py` | опционално повлекување од Document API |
| `ingestion/ingest_one.py` | брзо освежување на еден PDF |
| `eval/run_eval.py` | евалуација (`--pipeline`, `--answers`), праг 80% |

Целосна листа на поставки: [Конфигурација](../deplojment/konfiguracija.md).
