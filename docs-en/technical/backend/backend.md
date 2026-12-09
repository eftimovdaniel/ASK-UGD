---
description: "Backend overview: code structure, the two phases of work, what main.py does and where everything is"
---

# Backend

[← Back to Technical documentation](../technical-home.md)

The backend is the server part of AskUGD. It is written in Python with FastAPI, it keeps knowledge in the Qdrant vector database, and it calls the language model to compose an answer. Everything the student sees in the widget, from the check of the question to the last word of the answer, passes through it.

It is easiest to understand if you know that the backend works in two completely separate phases. The first is **ingestion**: the UGD documents are read, cleaned, split into pieces and written into Qdrant. It is run manually or on a schedule, and it can take minutes. The second is **answering**: the student asks a question, the system finds the most relevant pieces and composes an answer from them, in a few seconds. The only thing the two phases share is the database, and that is why it has its own page.

This page is a map. It does not explain every detail, but says what is where and in which order to read the rest.

## Code structure

The `backend/` folder has several parts, each with a clear task:

```text
backend/
├── app/                 # API: everything that runs while the student waits
│   ├── main.py          # entry point: FastAPI, CORS, limits, /health /ready /metrics
│   ├── config.py        # all settings (Settings)
│   ├── security.py      # sanitization, API key, rate limiter
│   ├── observability.py # logs, metrics, Request-ID
│   ├── api/chat.py      # /chat and /chat/stream
│   └── core/            # the logic of answering
├── ingestion/           # ingestion: OCR, PDF, web pages, chunking
├── eval/                # quality check (run_eval.py, test_questions.yaml)
├── data/sources.yaml    # list of sources that are ingested
├── requirements-api.txt # dependencies for the API only
└── requirements.txt     # everything, including PDF and OCR
```

The code excerpts on this page are shown exactly as they are in the repository. The comments and messages in them are in Macedonian, and the text around each excerpt explains what they say.

The split into `app/` and `ingestion/` is deliberate. The API is small and starts quickly, while ingestion is heavy, with OCR and PDF processing. For this reason `requirements-api.txt` contains only the packages for the API (`fastapi`, `qdrant-client`, `fastembed`, `openai`, `redis`, `langdetect`), while the PDF and OCR packages are only in `requirements.txt`. This way the Docker image of the server does not carry libraries that it never uses.

Inside `app/core/` every file has one job:

| File | Task |
| --- | --- |
| `pipeline.py` | ties the steps together: plan, search, generate, save |
| `intents.py` | fixed intents (greeting, author, an attempt to extract the instructions) |
| `rewrite.py`, `translate.py`, `language.py` | rewriting the question, translation, language detection |
| `vectorstore.py`, `retriever.py`, `rerank.py` | search in Qdrant, merging the results, reranking |
| `generator.py`, `prompts.py` | the call to the language model and the instructions given to it |
| `cache.py`, `history.py`, `sessions.py` | answer cache, conversation history, signed sessions |
| `budget.py` | limiting the number of calls to the model |

## Where it starts: main.py

The file `app/main.py` is the entry point. When the server starts, it does several things that are good to know.

Before it starts receiving questions, it **warms up** the models. The embedding model, the BM25 model and the reranker are loaded from disk at startup, in a separate thread, so that they do not block the server:

```python
def _warmup() -> None:
    """Вчитај dense/sparse/rerank при старт — првиот студент да не чека download."""
    try:
        list(vectorstore._get_dense().embed(["query: загревање"]))
        if settings.use_hybrid:
            list(vectorstore._get_sparse().embed(["загревање"]))
        rerank.rerank("загревање", ["документ за загревање"])
    except Exception as greshka:
        logger.warning("Warmup не успеа: %s", greshka)
```

The docstring says: load dense/sparse/rerank at startup, so that the first student does not wait for a download. The word "загревање" in the strings simply means "warm-up", and it is only a dummy text used to trigger the loading.

Without this, the first question after the start would wait while the models are loaded, which can take too long. With warm-up, the server pays that cost at startup, not the first student. If the warm-up fails, the server still starts and only writes a warning.

At startup the settings are also checked, and if something is risky, a warning is written to the log. This happens, for example, when `CORS_ORIGINS` is not set (browser requests will not work), when `API_ACCESS_KEY` is not set (`/chat` is publicly available, and `/metrics` is closed), when `SESSION_SECRET` is not set (the session identifier is not signed), when `REDIS_URL` is not set (with several workers the history and the limit are not shared), or when Qdrant is not local and has no API key. None of this stops the server, but it warns you in time that production is not set up well.

### What happens before the endpoint

Every request passes through two layers, `body_size_limit` and `observability_middleware`, before it reaches the code of the endpoint. The first limits the body of the request to 64 KiB:

```python
_MAX_BODY_BYTES = 64 * 1024

@app.middleware("http")
async def body_size_limit(request: Request, call_next) -> Response:
    if request.method in ("POST", "PUT", "PATCH"):
        content_length = request.headers.get("content-length")
        if content_length and content_length.isdigit() and int(content_length) > _MAX_BODY_BYTES:
            return Response(content='{"detail":"Барањето е преголемо"}',
                            status_code=413, media_type="application/json")
    return await call_next(request)
```

The message in the response means "The request is too large". The chat receives only a small JSON with a question, so 64 KiB is more than enough. It is small on purpose: there is no need for an upload, and a large body would only be a way to misuse the server.

The second layer gives each request a short identifier (`X-Request-ID`), measures how long it takes, and adds the security headers:

```python
id_baranje = uuid.uuid4().hex[:12]
request_id_var.set(id_baranje)
...
response.headers["X-Request-ID"] = id_baranje
response.headers["X-Content-Type-Options"] = "nosniff"
response.headers["Cache-Control"] = "no-store"
```

`X-Request-ID` is useful when someone reports a problem: with that identifier it is easy to find exactly that request in the log. If an unexpected error happens, the layer saves it in the log and returns the message "Internal error" (Внатрешна грешка), without revealing the details to the client.

### Endpoints

The endpoints `/health`, `/ready` and `/metrics` are defined directly in `main.py`, while `/chat` and `/chat/stream` come from the router in `app/api/chat.py`. The first three serve maintenance. `/health` only confirms that the process is alive, `/ready` checks whether Qdrant responds (for Docker and a load balancer), and `/metrics` gives latency and cache statistics, and works only with a valid `X-API-Key`. It is described in more detail on the API page.

### CORS

If `CORS_ORIGINS` is set, the server accepts requests only from those domains. Only the methods `GET` and `POST` and only the headers `Content-Type` and `X-API-Key` are allowed. When an asterisk (`*`) is set, cookies are not allowed (`allow_credentials` becomes `false`), because the combination "all domains plus cookies" is unsafe and is not even permitted by the standard itself.

## The two phases

Ingestion and answering share only Qdrant, and that is the whole connection between them. Ingestion fills the database, and answering reads it.

```mermaid
flowchart LR
    subgraph IN["Ingestion (manual or scheduled)"]
        A["PDF, web, Document API"] --> B["OCR, text, tables"]
        B --> C["cleaning and splitting into pieces"]
        C --> D["dense + BM25 vectors"]
    end
    D --> Q[("Qdrant")]
    subgraph OUT["Answering (for every question)"]
        E["question"] --> F["protection and plan"]
        F --> G["hybrid search + reranking"]
        G --> H["LLM generates the answer"]
    end
    Q --> G
    H --> I["answer with sources"]
```

The split has a practical reason. Ingestion is slow and rare: it is run when the documents change. Answering is fast and frequent: it happens for every question. If they were mixed, every question would wait for documents to be processed, and an OCR error would bring down the chat. Because they are separate, a failure of ingestion does not affect what the students see, and the database stays as it was.

## Where everything is in the documentation

Every card leads to a page that explains that part with real code.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Database</strong></td><td>The Qdrant collection: two kinds of vectors (dense and BM25), an index on the source, stable IDs and RRF merging.</td><td><a href="qdrant-collection.md">qdrant-collection.md</a></td></tr><tr><td><strong>Document ingestion</strong></td><td>Extracting text and tables, cleaning, splitting into pieces, vectorization and refreshing.</td><td><a href="document-ingestion.md">document-ingestion.md</a></td></tr><tr><td><strong>OCR and quarantine</strong></td><td>Reading scanned PDFs with Tesseract and separating documents that contain personal data.</td><td><a href="ocr.md">ocr.md</a></td></tr><tr><td><strong>Question flow</strong></td><td>Sanitization, hybrid search, reranking, generation and returning the answer.</td><td><a href="question-flow.md">question-flow.md</a></td></tr><tr><td><strong>API and endpoints</strong></td><td>/chat, /chat/stream, /metrics, /health, /ready, status codes and access.</td><td><a href="api/api-endpoints.md">api-endpoints.md</a></td></tr><tr><td><strong>Security</strong></td><td>Protection against prompt injection, rate limiting, input protection and the threat model.</td><td><a href="security/security.md">security.md</a></td></tr></tbody></table>

## In which order to read

If you want to understand what happens when a student asks a question, start with [Question flow](question-flow.md). It follows the question first from the request to the answer, and everything else is an explanation of one of its steps.

If you want to understand where the assistant gets its knowledge, read the [Qdrant collection](qdrant-collection.md), and then [Document ingestion](document-ingestion.md). They explain what exactly is stored and how it gets there.

If you deploy or maintain the system, the most important are [API and endpoints](api/api-endpoints.md) and [Security](security/security.md), and for the settings and deployment go to [Deployment and operations](../deployment/deployment.md). If you want to add something new, [Development](../development/development-overview.md) has an extension guide and the design decisions.
