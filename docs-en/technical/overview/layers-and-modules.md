---
description: "The layers of the AskUGD backend and a map of the modules: which file is responsible for what, and where to look when something goes wrong."
---

# Layers and modules

[← Back to Technical documentation](../technical-home.md)

This page answers two practical questions: **how is the backend divided into layers**, and **which file does which job**. Use it as a map. When you read the code, or when something goes wrong, it tells you where to look first.

> Related: [Architecture overview](architecture-overview.md) · [Question flow](../backend/question-flow.md) · [AI assistant](ai-assistant.md) · [Configuration](../deployment/configuration.md)

## At a glance

| | |
|---|---|
| Backend layers | 5: API, security, core (pipeline), core components, ingestion |
| Main framework | FastAPI |
| The shared logic | `pipeline.py`: `start_turn` → `plan` → `commit` |
| The thin layer | `chat.py`, which only does communication |
| Runs offline | The `ingestion/` folder |
| Evaluation | `eval/run_eval.py`, with a threshold of 80% |

## 1. The layers of the backend

**What it is.** The backend is divided into five layers. Each layer has one job and talks only to the layers next to it.

1. **The API layer** (`chat.py`). It receives requests from the interface, checks them and sends them on. It is a **thin layer**: only communication, no business logic.
2. **Security mechanisms** (`security.py` and the middleware). Rate limiting, a check of the size of the request and a check of access. They run **before** the request reaches the main logic.
3. **The core (pipeline)** (`pipeline.py`). The logic shared by both endpoints: `start_turn` → `plan` → `commit`.
4. **Components of the core.** Vectorization, search and reranking, generation, history and cache.
5. **Ingestion.** Separate from the real-time work. It runs in advance.

```mermaid
flowchart TD
    UI[Widget] --> API[1. API layer: chat.py]
    API --> SEC[2. Security: security.py, middleware]
    SEC --> PIPE[3. Core: pipeline.py]
    PIPE --> COMP[4. Components: retrieve, rerank, generate, history, cache]
    ING[5. Ingestion, offline] --> DB[(Qdrant)]
    COMP --> DB
```

**Why it matters.** Because the API is thin, both endpoints (`/chat` and `/chat/stream`) use the same pipeline. A fix in the logic is made once. Because security runs first, a bad request never reaches the costly parts.

| Layer | Question it answers | What it must not do |
|---|---|---|
| API | "Is this a valid request, and where does it go?" | Contain business logic |
| Security | "Is this caller allowed, and not too fast?" | Know how an answer is written |
| Core | "In which order do the steps run?" | Talk to the user directly |
| Components | "How is each single step done?" | Decide the order of the steps |
| Ingestion | "How do documents get into the database?" | Run during a question |

## 2. The map of modules

The structure of `backend/`, according to the repository:

```text
backend/
├── app/
│   ├── main.py            # FastAPI: CORS, body limit, observability, warmup, /health /ready /metrics
│   ├── config.py          # Settings (pydantic-settings)
│   ├── security.py        # rate limiters, API key, sanitize_question
│   ├── observability.py   # JSON logs, request id, metrics
│   ├── api/chat.py        # /chat, /chat/stream, guard, SSE
│   ├── models/schemas.py  # ChatRequest, ChatResponse, Source
│   └── core/              # the logic of the system
├── ingestion/             # ingestion (offline)
├── eval/                  # automatic evaluation
├── data/                  # sources.yaml, pdfs/, ocr/
├── Dockerfile, docker-compose.yml, render.yaml
├── requirements.txt, requirements-api.txt
└── start.sh, start-prod.sh
```

### The application (`app/`)

| Module | Role |
|---|---|
| `app/main.py` | The entry point. Middleware (`body_size_limit`, `observability_middleware`), warming up the models, `/health`, `/ready`, `/metrics` |
| `app/api/chat.py` | `guard`, `_client_ip`, `/chat`, `/chat/stream`, the SSE events |

### The core (`app/core/`)

| Module | Role |
|---|---|
| `app/core/pipeline.py` | `start_turn`, `plan`, `commit`, and the "no information" message in 5 languages |
| `app/core/intents.py` | Fixed intents (greeting, authorship, extraction) and `scrub_leaked_answer` |
| `app/core/retriever.py` | `retrieve`, `extract_sources`, `RetrievalUnavailable` |
| `app/core/rewrite.py` | Turns a follow-up question into a standalone one |
| `app/core/translate.py` | Transliteration and translation of the question |
| `app/core/language.py` | `detect_language`, Macedonian in Latin letters, transliteration |
| `app/core/vectorstore.py` | `ensure_collection`, `upsert_chunks`, `delete_by_source`, `search`, `_with_retries` |
| `app/core/rerank.py` | Cross-encoder reranking, with a fallback |
| `app/core/generator.py` | `_build_context`, `_build_messages`, `generate`, `stream_generate`, `llm_extra` |
| `app/core/prompts.py` | `SYSTEM_PROMPT` |
| `app/core/cache.py` | The answer cache (memory or Redis), `normalize_key` |
| `app/core/history.py` | The conversation history (memory or Redis) |
| `app/core/sessions.py` | Signed `session_id` |
| `app/core/budget.py` | The hourly and daily cap on LLM calls, `consume_llm` |

### Ingestion (`ingestion/`)

| Module | Role |
|---|---|
| `ingestion/run_ingestion.py` | Orchestrates the ingestion (`--only`, `--dry-run`, `--file`) |
| `ingestion/pdf_loader.py` | `clean_text`, `_extract`, `load_pdf`, `load_pdf_bytes` |
| `ingestion/ocr.py`, `ocr_ops.py` | OCR (Tesseract), cache, quarantine of personal data |
| `ingestion/table_extractor.py` | `extract_tables`, `TableBlock` (pdfplumber) |
| `ingestion/chunker.py` | `chunk_document` (articles or paragraphs), `neutralize_injections` |
| `ingestion/chunker_tabeli.py` | `chunk_table_blocks` |
| `ingestion/html_scraper.py` | The crawler, and the download of web pages and PDFs |
| `ingestion/doc_api.py`, `pull_docs.py` | Optional pulling from the Document API |
| `ingestion/ingest_one.py` | A quick refresh of a single PDF |

### Evaluation (`eval/`)

| Module | Role |
|---|---|
| `eval/run_eval.py` | Evaluation (`--pipeline`, `--answers`), with a threshold of 80% |

Full list of settings: [Configuration](../deployment/configuration.md).

## 3. A question through the modules

This is the same question as in the [Architecture overview](architecture-overview.md), now shown by module. It is an illustrative example.

| Stage | Module | What it does |
|---|---|---|
| Entry | `app/main.py` | `body_size_limit` checks the size of the request |
| Gate | `app/api/chat.py` → `guard` | Checks access, finds the IP with `_client_ip`, applies the limits |
| Start | `app/core/pipeline.py` → `start_turn` | Session, sanitized question, history |
| Shortcuts | `intents.py`, `cache.py` | A fixed intent or a cached answer ends the flow early |
| Language | `language.py`, `translate.py` | Detects the language and prepares the question for search |
| Search | `retriever.py`, `vectorstore.py`, `rerank.py` | Finds and orders the passages |
| Answer | `generator.py`, `prompts.py`, `budget.py` | Builds the context and writes the answer |
| End | `pipeline.py` → `commit`, `intents.py` | Cleans the answer, saves cache and history |
| Delivery | `app/api/chat.py` | Sends the SSE events |

## 4. Why the code is divided this way

| Decision | Reason |
|---|---|
| One shared pipeline for both endpoints | The logic exists once. `/chat` and `/chat/stream` cannot drift apart |
| Security before the logic | A bad or too-fast request is stopped before it costs anything |
| Intents, cache and retrieval in separate modules | Each can be tested alone. For example, `eval/run_eval.py` calls only `retrieve` |
| Ingestion in its own folder | It runs offline and can be changed without touching the live system |
| One module for the prompt (`prompts.py`) | The most sensitive text is in one clear place |
| Memory or Redis behind the same interface | The same code works on one machine and on several |

## 5. Where to look when something goes wrong

| Symptom | Start with |
|---|---|
| A request is refused (`403`, `413`, `429`) | `app/api/chat.py` (`guard`), `app/main.py`, `app/security.py` |
| The answer is in the wrong language | `app/core/language.py` |
| A follow-up question is not understood | `app/core/rewrite.py`, `app/core/history.py` |
| The right passage is not found | `retriever.py`, `vectorstore.py`, `rerank.py` |
| The answer contains something that is not in the documents | `generator.py`, `prompts.py` |
| A "no information" message that seems wrong | `pipeline.py` (`plan`), `retriever.py` |
| Old answers keep coming back | `app/core/cache.py` |
| A document is not in the answers | `ingestion/` (start with `run_ingestion.py`) |
| A table gives wrong numbers | `ingestion/table_extractor.py`, `chunker_tabeli.py` |
| The model is "overloaded" | `app/core/budget.py` |

## 6. Manual checks

The questions are examples. Use real ones too, including Macedonian.

| # | What to try | Module that is tested |
|---|---|---|
| 1 | Say "hello" | `intents.py` (no search, no model) |
| 2 | Ask the same question twice | `cache.py` |
| 3 | Ask a follow-up question | `rewrite.py`, `history.py` |
| 4 | Ask in Macedonian with Latin letters | `language.py` |
| 5 | Send too many requests in one minute | `security.py`, `guard` |
| 6 | Run `eval/run_eval.py` | `retriever.py` and the search |

## 7. Frequently asked questions

**Where does a new endpoint go?** In `app/api/chat.py` (or a new file in `app/api/`). Keep it thin: it should call the pipeline, not contain logic.

**Where do I change how a question becomes an answer?** In `app/core/pipeline.py`. Both endpoints use it, so a change there applies to both.

**Where is the system prompt?** In `app/core/prompts.py`, as `SYSTEM_PROMPT`.

**Where do I add a new kind of source?** In `ingestion/`. A new loader or a new entry in `data/sources.yaml`, then run the ingestion.

**Can the cache or the history use Redis?** Yes. `cache.py` and `history.py` work in memory or with Redis.

**Which files start the application?** `start.sh` and `start-prod.sh`, and `Dockerfile`, `docker-compose.yml` and `render.yaml` for the deployment. See [Configuration](../deployment/configuration.md).

**Next:** [Technology stack](technology-stack.md)