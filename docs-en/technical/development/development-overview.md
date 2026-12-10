---
description: "Developer overview of AskUGD: technology stack, layers, module map, the path of one question through the modules, local setup with troubleshooting, code conventions, rules for every change, where to start, test levels and a first-day checklist."
---

# Development overview

This page is for someone who is going to change the code: how the project is organized, how the modules depend on each other, and where to start for a particular change. Read it once from top to bottom, then come back to the tables ([3](#3-module-map), [9](#9-where-to-start)) when you need them.

> Related: [Architecture](../overview/layers-and-modules.md) · [Data models](data-models.md) · [Extension guide](extending.md) · [Design decisions](design-decisions.md) · [Testing](testing.md) · [Test plan](test-plan.md)

## At a glance

| Question | Short answer | Section |
|---|---|---|
| What is it built with? | Python, FastAPI, Qdrant, e5 + BM25, a cross-encoder, a TypeScript widget | [1](#1-technology-stack) |
| How is the backend layered? | API → security → core → components, plus a separate ingestion | [2](#2-layers) |
| Where does each thing live? | a module map grouped by job | [3](#3-module-map) |
| Who calls whom? | a dependency diagram and two example paths | [4](#4-who-calls-whom) |
| Where are the settings? | `settings`, changed through `.env` | [5](#5-configuration) |
| How do I run it locally? | five commands, a check and a troubleshooting table | [6](#6-setting-up-a-development-environment) |
| What are the code habits? | naming, private functions, error handling | [7](#7-code-conventions) |
| What must I never break? | six rules, each with a reason and a check | [8](#8-rules-for-every-change) |
| Where do I start for my change? | "I want to… / start from / also check" | [9](#9-where-to-start) |
| How do I test? | five levels, `pytest -q` | [10](#10-testing) |
| What do I do on day one? | a short checklist | [11](#11-first-day-checklist) |

## 1. Technology stack

| Layer | Technology | Reason |
|---|---|---|
| Backend language | **Python** | a rich ecosystem for NLP, ML and AI |
| Web framework | **FastAPI** | speed, built-in async, automatic input validation |
| Vector database | **Qdrant** | similarity search, several vectors per point (needed for hybrid search) |
| Dense vectors | **e5** (multilingual, 1024-d) | the same meaning in different languages gives nearby vectors |
| Sparse vectors | **BM25** with IDF | exact codes, amounts, dates |
| Reranking | **cross-encoder** | sees the question and a passage together, so it is more precise |
| PDF text | **PyMuPDF** (`fitz`) | reconstructs text from PDF instructions |
| PDF tables | **pdfplumber** | cell geometry (coordinates) |
| LLM client | **OpenAI-compatible** | the provider is replaced by changing the URL and the key |
| Cache and state | **Redis** (optional) | shared state between several processes |
| Transport | **SSE** | streaming of the answer |
| Frontend | **TypeScript** widget | no search or generation logic |

{% hint style="info" %}
Why two kinds of vectors: the dense (e5) vector finds passages with the same **meaning**, the sparse (BM25) vector finds the **exact** code, amount or date. The results are merged, then the cross-encoder puts the best passages first.
{% endhint %}

## 2. Layers

| # | Layer | Module | Role |
|---|---|---|---|
| 1 | API | `chat.py` | receives requests, checks them and routes them. A thin layer, communication only |
| 2 | Security | `security.py`, middleware | rate limiting, size, access. Runs **before** the core |
| 3 | Core | `pipeline.py` | the shared flow: `start_turn` → `plan` → `commit` |
| 4 | Components | vectorization, search, generation, history, cache | the building blocks of the core |
| 5 | Ingestion | `run_ingestion.py` and the modules it calls | separate from the real-time work |

{% hint style="info" %}
The rule: **`chat.py` is only a "pipe".** The logic lives in `pipeline.py`, so `/chat` and `/chat/stream` give the same result and differ only in how it is delivered (one JSON, or an SSE stream).
{% endhint %}

The three steps of the core:

| Step | What it does |
|---|---|
| `start_turn` | cleans and checks the question, loads the history, looks in the cache |
| `plan` | decides: a fixed answer, a cached answer, or "generate" (search, then the model) |
| `commit` | checks the finished answer, then writes it to the cache and the history |

## 3. Module map

Grouped by job, so you can find the right file quickly.

**Request path**

| Module | Role |
|---|---|
| `chat.py` | endpoints, `guard`, SSE events |
| `pipeline.py` | `start_turn`, `plan`, `commit` |
| `sessions.py` | signed sessions (`mint_session_id`, `resolve_session_id`) |
| `cache.py` | TTL and LRU cache, `normalize_key` |
| `budget.py` | the global limit on calls to the model, `consume_llm` |

**Security**

| Module | Role |
|---|---|
| `security.py` | `sanitize_question`, `_INJECTION_RE`, `scrub_leaked_answer`, `verify_api_key`, `chat_allowed`, limiters |

**Search and generation**

| Module | Role |
|---|---|
| `retriever.py` | `retrieve`: several versions of the question, deduplication, reranking, threshold |
| `vectorstore.py` | `ensure_collection`, `upsert_chunks`, `delete_by_source`, `search` |
| `rerank.py` | the cross-encoder with a fallback |
| `generator.py` | `_build_context`, `_build_messages`, `detect_language`, `generate`, `stream_generate` |

**Ingestion**

| Module | Role |
|---|---|
| `run_ingestion.py` | orchestration of ingestion |
| `pdf_loader.py` | `clean_text`, `_extract`, `load_pdf`, `load_pdf_bytes` |
| `table_extractor.py` | `extract_tables`, `TableBlock` |
| `chunker.py` | `chunk_document`, `neutralize_injections` |
| `chunker_tabeli.py` | `chunk_table_blocks` |

**Tools**

| Module | Role |
|---|---|
| `eval/run_eval.py` | automatic evaluation of the search |

## 4. Who calls whom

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

*(The diagram is derived from the description of the modules. Check it against the real imports.)*

Read it from top to bottom: an arrow means "imports and calls". Everything the user triggers starts in `chat.py`, and everything an administrator triggers starts in `run_ingestion.py`.

Two observations from the structure:

- **Ingestion and the query path meet only in `vectorstore.py`**, that is, in Qdrant. A change on one side does not touch the other.
- **External dependencies (Qdrant, the model, Redis) are behind clean boundaries.** That is why most changes are "add a function", not "rework something".

**The path of one question** (to see how the modules fit together):

| Step | Module | What happens |
|---|---|---|
| 1 | `chat.py` | the request arrives, `guard` checks the access and the limits |
| 2 | `pipeline.py` (`start_turn`) | the question is cleaned, the session and the history are resolved |
| 3 | `pipeline.py` (`plan`) | a fixed answer? a cached answer? otherwise "generate" |
| 4 | `retriever.py` | versions of the question, hybrid search in `vectorstore.py`, reranking in `rerank.py`, threshold |
| 5 | `generator.py` | the context is built (with escaped markers), the model is called (counted by `budget.py`) |
| 6 | `pipeline.py` (`commit`) | the answer is checked (`scrub_leaked_answer`), then written to the cache and the history |
| 7 | `chat.py` | the result is returned as JSON, or sent as SSE events |

**The path of one document** (ingestion):

| Step | Module | What happens |
|---|---|---|
| 1 | `pdf_loader.py` | the text is read and cleaned |
| 2 | `table_extractor.py` | the tables are extracted as `TableBlock` |
| 3 | `chunker.py`, `chunker_tabeli.py` | the text and the tables are split into chunks, injections are neutralized |
| 4 | `vectorstore.py` | the chunks are vectorized and written, replacing the old chunks of the same source |

## 5. Configuration

All settings are in `settings` and are changed through `.env`, without changing code. The list and the description are on the [Configuration](../deployment/configuration.md) page.

Two things to remember while developing:

- the environment variable has the same name as the field in `settings`, written in capital letters;
- a new setting needs a default in `settings` **and** a line in `.env.example`, so other developers do not miss it.

## 6. Setting up a development environment

```bash
git clone <repository>
cd backend
cp .env.example .env              # enter the keys
docker compose up -d              # Qdrant and Redis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt   # (for the API only: requirements-api.txt)
./start.sh                        # backend at http://localhost:8000
```

**Check:** `curl http://localhost:8000/ready`. If the database is empty, run the ingestion.

**Versions and dependencies.**

- Python **3.12** (the Dockerfile uses `python:3.12-slim`).
- `backend/requirements.txt` is the full set (with PDF and OCR); `backend/requirements-api.txt` is only the chat API, for a host.
- OCR needs the system package `tesseract` with the languages `mkd` and `eng`.

{% hint style="warning" %}
Locally the application is started through `main.py` (`./start.sh`). The production Space starts `app.py` instead, so something that works locally through `main.py` (for example an extra route or `/ready`) may not exist in production. See [Production, Docker and Nginx](../deployment/production-docker-nginx.md).
{% endhint %}

**If something does not start.**

| Symptom | Likely cause | What to do |
|---|---|---|
| `/ready` does not answer | the backend is not running, or the port is taken | check the `./start.sh` output, then the port 8000 |
| `/ready` reports a problem with the database | Qdrant is not running | `docker compose up -d`, then `docker compose ps` |
| an answer says there is no information for every question | the database is empty | run the ingestion |
| errors about the model or the key | `.env` is missing the key or the URL | check `.env` against `.env.example` |
| the first start is very slow | the models are downloaded once | wait; the next start is faster |
| OCR errors | `tesseract` or the `mkd` language is missing | install them (see above) |

## 7. Code conventions

Taken from the examples in the thesis:

| Convention | Example |
|---|---|
| Identifiers in transliterated Macedonian (Latin script) | `parchinja`, `prashanje`, `odgovor`, `izvori` |
| Private functions have a `_` prefix | `_extract`, `_build_context`, `_client_ip` |
| Constants in capital letters | `MAX_WORDS`, `NOISE_PATTERNS`, `_INJECTION_RE` |
| Regular expressions are compiled once at module level | `_NOISE_RE`, `ARTICLE_RE` |
| Errors while reading a document are `PdfError` | the document is skipped, the ingestion does not crash |
| Settings are read from `settings`, not written in code | `settings.llm_model` |
| Secrets are not logged and not committed | `.env` is in `.gitignore` |

A small example of the habits together:

```python
import re

from app.config import settings

_NOISE_RE = re.compile(r"\s{3,}")        # compiled once, private, capital-free name for a pattern

MAX_WORDS = 1000                          # a constant

def _clean_line(line: str) -> str:        # private helper
    return _NOISE_RE.sub(" ", line).strip()

def model_name() -> str:
    return settings.llm_model             # a setting, not a literal in code
```

*(Check the naming convention against the code; it was noted from the snippets in the thesis.)*

## 8. Rules for every change

| # | Rule | Why | How to check |
|---|---|---|---|
| 1 | **Do not touch the security markers and escaping without a reason.** `<` and `>` in `_build_context`, the fingerprints in `scrub_leaked_answer` and the `_INJECTION_RE` list are part of the protection | they stop a document or a question from acting as an instruction to the model | the security tests in `tests/test_units.py`; try an injection phrase by hand |
| 2 | **The list of fingerprints is the same on the server and on the client.** If you change it in one place, change it in the other too (`LEAK_ANSWER` in `promptGuard.ts`) | otherwise the widget and the server disagree about what counts as a leak | compare the two lists |
| 3 | **The cache and the history receive only a verified answer.** Do not write to them before `commit` | an unverified answer in the cache is served to many users | read the order of calls in `pipeline.py` |
| 4 | **The `fallback` is not removed.** A failure of Redis or of the reranking must not bring the system down | it is what keeps the service answering when a part fails | stop Redis locally and ask a question |
| 5 | **Measure before and after.** Every change to the search is checked with `eval/run_eval.py` | a change that feels better can lower the hit rate | run it twice and compare |
| 6 | **Changing the embedding model means a new collection** | old and new vectors are not compatible | see the recipe in the [Extension guide](extending.md) |

{% hint style="danger" %}
Rules 1 to 3 protect users and data. A change that breaks any of them is a security problem, not just a bug.
{% endhint %}

## 9. Where to start

| I want to… | Start from | Also check |
|---|---|---|
| add a new document type | `pdf_loader.py`, `run_ingestion.py` | the chunks and the sources after ingestion |
| improve the tables | `table_extractor.py`, `chunker_tabeli.py` | the tariff questions by hand |
| change how the text is split | `chunker.py` | `eval/run_eval.py`, and ingest again |
| improve the search | `vectorstore.py`, `retriever.py`, `rerank.py` | `eval/run_eval.py` before and after |
| change the style of the answer | `generator.py` (system prompt, language directive) | 20 questions by hand, in both languages |
| add a security check | `security.py` | unit tests, and the rules in section 8 |
| add an endpoint | `chat.py` | that it is protected if it is sensitive |
| change the limits | `settings` | the [Rate limiting](../backend/security/rate-limiting.md) page |
| replace the model | `.env`, `llm_extra()` | `eval/run_eval.py` and a manual check |

Detailed recipes are on the [Extension guide](extending.md) page.

## 10. Testing

| Level | What is tested | Where |
|---|---|---|
| Unit | pure functions (`clean_text`, `_preklop`, chunking, sanitize, cache, limiter, sessions, IDs) | `tests/test_units.py` |
| Integration | ingestion and idempotence against a real Qdrant | `tests/test_integration.py` |
| API | the port, status codes, the order of SSE events | `tests/test_api.py` |
| Evaluation | the hit rate of the search | `eval/run_eval.py` |
| Manual | tables (the tariff), the quality of the answers | |

```bash
pip install pytest httpx
pytest -q
```

Run a single file or a single test while you work:

```bash
pytest -q tests/test_units.py
pytest -q -k sanitize
```

The integration tests need a running Qdrant (`docker compose up -d`). More on the levels and the cases on the [Testing](testing.md) page, and the planned cases on the [Test plan](test-plan.md) page.

## 11. First-day checklist

- [ ] The environment is set up and `curl http://localhost:8000/ready` answers.
- [ ] The database has data (the ingestion was run), and a test question returns an answer with sources.
- [ ] `pytest -q` passes before you change anything.
- [ ] You have read the six rules in section 8.
- [ ] You know where your change starts (section 9) and how you will measure it.
- [ ] `.env` is not in your commit.