---
description: "The conventions shared by every AskUGD endpoint: base URLs, request and response formats, errors, status codes, the endpoint pattern, security rules, language of the question, CORS, OpenAPI and testing."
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

# API conventions

[← Back to API and endpoints](api-endpoints.md)

All endpoints of the API follow the **same rules**: the format of requests, the format of responses, the handling of errors, the status codes and the security. This page collects those shared conventions in one place, so they are not repeated on every endpoint page. When the documentation of a specific endpoint says "errors come back as `{"detail": ...}`", the definition of that behavior is here.

The goal is simple: any endpoint should behave predictably. Once you learn these rules, you know them for the whole backend.

> Related: [API and endpoints](api-endpoints.md) · [Access and sessions](access-and-sessions.md) · [Backend overview](../../overview/layers-and-modules.md) · [Security](../security/security.md) · [Testing the API](api-testing.md)

## At a glance

| Topic | The rule |
| ----- | -------- |
| Base URL | one per environment; the widget reads it from `data-api-url` |
| Requests | `POST` with a JSON body and `Content-Type: application/json`; `GET` has no body |
| Responses | `/chat`: one JSON; `/chat/stream`: Server-Sent Events |
| Errors | always `{"detail": ...}` with a meaningful HTTP status |
| Access | `Origin` **or** `X-API-Key`; the widget carries no key |
| Limits | per IP (more generous) and per session (stricter) |
| Question | 1 to 1000 characters, cleaned and truncated |
| Order inside an endpoint | `guard` first, `commit` last |

## 1. Base URL

All paths are relative to the base URL.

| Environment | Base URL |
| ----------- | -------- |
| Production (frontend, a static page) | `https://eftimovdaniel-askugd-frontend.static.hf.space` |
| Production (backend) | the address from the `data-api-url` of the widget (depends on the host, for example Render) |
| Local development | `http://localhost:8000` |

So the path `POST /chat/stream` means `http://localhost:8000/chat/stream` locally.

The widget does not hard-code the URL. It reads it from the embedding tag (a `data-` attribute), so the same code works both locally and in production.

{% hint style="info" %}
The production Hugging Face Space, started with `app.py`, exposes only `/chat` and `/chat/stream`. The endpoints `/health`, `/ready` and `/metrics`, and the `413` check, exist only with `main.py`.
{% endhint %}

## 2. The format of requests

Chat requests are **POST** with a **JSON** body and the header `Content-Type: application/json`. The check endpoints (`GET`) take no body.

```text
POST /chat/stream HTTP/1.1
Content-Type: application/json
Origin: https://<allowed-site>

{ "question": "How much does semester enrollment cost?", "session_id": "<optional>" }
```

| Type | Where the data goes | Example |
| ---- | ------------------- | ------- |
| `POST /chat`, `POST /chat/stream` | the JSON body | `{ "question": "..." }` |
| `GET /health`, `/ready`, `/metrics` | no body | |

The fields of `ChatRequest` (`app/models/schemas.py`):

| Field | Type | Required | Rules |
| ----- | ---- | -------- | ----- |
| `question` | string | yes | 1 to `max_question_chars` (1000) characters; an empty or too long one gives `422` |
| `session_id` | string | no | up to 64 characters, the pattern `^[A-Za-z0-9_-]{8,64}$`; if invalid, `422` |

If the question is empty after cleaning, the API returns `422` with the message "Empty question".

The question is cleaned and truncated to `max_question_chars`. An oversized body (over `_MAX_BODY_BYTES`) is rejected with `413`.

{% hint style="info" %}
The text of the messages in this documentation is translated. The real server returns its messages in Macedonian, so a client should decide by the status code and not by the text.
{% endhint %}

### What "cleaned" means

| Step | Effect |
| ---- | ------ |
| control characters | removed |
| length | truncated to `max_question_chars` |
| empty result | rejected with `422` |
| attempts at injection | handled by later layers (see section 7) |

## 3. The format of responses

The response depends on the endpoint.

**`/chat`** returns one JSON with the answer and the sources. The schema (`ChatResponse`):

```json
{
  "answer": "Enrolment for a semester costs **500 denars** (code 723019).",
  "sources": [
    { "title": "Fee schedule", "url": "https://www.ugd.edu.mk/...", "article_no": null, "source": "fee-schedule.pdf" }
  ],
  "session_id": "<nonce>-<signature>"
}
```

{% hint style="warning" %}
The amount and the code in the example are illustrative.
{% endhint %}

A source (`Source`) has `title`, `url` (can be `null`), `article_no` (the article, can be `null`) and `source` (a file or a URL).

**`/chat/stream`** returns a stream of events (**Server-Sent Events**). Each event is a line `data: {JSON}`:

| `type` | Content |
| ------ | ------- |
| `sources` | a list of sources and the `session_id`, sent first |
| `token` | the next piece of the text |
| `redact` | a replacement message if `commit` detects a leak |
| `error` | an error that happened after the stream started |
| `done` | the end of the answer |

```text
data: {"type":"sources","sources":[...],"session_id":"<nonce>-<sig>"}

data: {"type":"token","token":"To "}
data: {"type":"token","token":"register "}
data: {"type":"done"}
```

Instead of a field that is filled once, the text arrives gradually. The client collects it by appending each `token`, and if `redact` arrives, it discards what it has and shows the replacement text.

## 4. The format of errors

Errors are returned through the FastAPI `HTTPException`, which always has the same shape: an object with one field, `detail`.

```json
{ "detail": "Too many requests - try again in a minute" }
```

The message in `detail` is written to be understandable to the user and is often shown directly in the interface. The HTTP status code tells the type of the error (see below).

| Rule | Why |
| ---- | --- |
| the shape is always `{"detail": ...}` | a client needs only one way to read an error |
| decide by the status code, not by the text | the text is for people and can change |
| for `422`, `detail` is a list | the validation can find several wrong fields at once |

An example of a `422` response, produced by FastAPI:

```json
{
  "detail": [
    {
      "type": "string_too_long",
      "loc": ["body", "question"],
      "msg": "String should have at most 1000 characters",
      "input": "..."
    }
  ]
}
```

## 5. HTTP status codes

| Code | Meaning | When it is returned |
| ---- | ------- | ------------------- |
| `200` | OK | a successful request |
| `401` | Unauthorized | an invalid `X-API-Key` on `/metrics` |
| `403` | Forbidden | no allowed `Origin` or key; `/metrics` without a configured key |
| `413` | Payload Too Large | a body larger than allowed ("The request is too large") |
| `422` | Unprocessable Entity | an invalid body (for example no question field), returned by FastAPI |
| `429` | Too Many Requests | the limit per IP or per session is exceeded |

The status `503` is also returned, by `/ready` when Qdrant does not answer (`{"status":"not ready"}`), and by the chat endpoints when the budget of LLM calls is spent, when the search is unavailable or when the generation fails (for safety, without internal details).

### What a client should do

| Code | Reaction |
| ---- | -------- |
| `401`, `403` | fix the key or the origin; do not retry unchanged |
| `413`, `422` | fix the request; do not retry unchanged |
| `429` | wait about a minute, then try again |
| `503` | try again later, with a pause between attempts |

## 6. The pattern of an endpoint

Both chat endpoints follow the same scheme: first the security gate, then the shared flow, and at the end cleaning and saving.

```python
@router.post("/chat/stream")
def chat_stream(req: ChatRequest, request: Request):
    guard(req, request)                 # 1. access, IP and limits
    turn = start_turn(req)              # 2. session, cleaning, history
    planiran = plan(turn)               # 3. a fixed intent, the cache or a search
    ...                                 # 4. generating and sending (SSE)
    commit(turn, odgovor, izvori)       # 5. cleaning, cache and history
```

Why this scheme matters:

* **`guard` is first.** Nothing expensive runs before the check of access and limits.
* **A shared flow.** `/chat` and `/chat/stream` share the same `pipeline.py`, so the difference is only in the way of delivery.
* **`commit` is last.** Only the cleaned answer is written to the cache and the history.

*(The code is a simplified illustration. Check it against your `chat.py`.)*

## 7. Security

Several rules apply to the whole backend:

* **Access through `Origin` or `X-API-Key`.** The widget has no built-in secret key, because its code is public.
* **Rate limiting** per IP (more generous, because of the NAT of the campus) and per session (stricter).
* **Cleaning the question** before it reaches the model: control characters, length, attempts at injection.
* **Isolation of the context.** The documents are inside `<doc>` tags, with `<` and `>` escaped.
* **Checking the output.** `scrub_leaked_answer` replaces the answer if it leaks a system instruction.
* **Secrets only from the configuration.** The keys (`api_access_key`, the LLM key) are read from the environment, never written in code.
* **A global limit of calls to the model** (`consume_llm`), so the quota is not exhausted.

In more detail: [Security](../security/security.md).

## 8. The language of the question

Some students write Macedonian in the **Latin alphabet**, while the documents are in Cyrillic. This is why `detect_language` recognizes the language even for questions written like "kolku cini upis" (Macedonian in Latin letters, meaning "how much does enrolment cost"), and the answer is in Macedonian. For other languages (for example English) the question is searched with a translated version as well.

| Question written as | What happens |
| ------------------- | ------------ |
| Macedonian, Cyrillic | searched as it is |
| Macedonian, Latin letters | the language is recognized; the answer is in Macedonian |
| English or another language | searched with a translated version too |

## 9. Endpoints by group

AskUGD does not have a separate router for every topic. The endpoints are a small and clearly separated set:

| Group | Endpoints | Job |
| ----- | --------- | --- |
| Chat | `POST /chat`, `POST /chat/stream` | a question and an answer |
| Health | `GET /health`, `GET /ready` | checking the process and Qdrant |
| Metrics | `GET /metrics` | internal metrics, only with a key |

## 10. CORS

The widget runs on `ugd.edu.mk`, and the backend is on another address, so the browser asks for a CORS permission. The allowed `Origin` values are also checked by `guard`.

CORS is turned on only if `CORS_ORIGINS` is set (a comma-separated list):

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=_domeni,
    allow_credentials="*" not in _domeni,
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type", "X-API-Key"],
)
```

If `CORS_ORIGINS` is empty, requests from a browser do not work, and a warning is written at start-up. In production the list should contain only the addresses of the university, not `*`.

| Setting | Effect |
| ------- | ------ |
| `CORS_ORIGINS` set | the listed origins are allowed |
| `CORS_ORIGINS` empty | browser requests fail; a warning at start-up |
| `*` in the list | credentials are not allowed; not for production |
| methods | only `GET` and `POST` |
| headers | only `Content-Type` and `X-API-Key` |

{% hint style="warning" %}
On the production Space the allowed origins live in **two** lists: `allow_origins` in `app.py` and `CORS_ORIGINS`. When a new address is added, both must be updated.
{% endhint %}

## 11. OpenAPI and testing

FastAPI generates an OpenAPI specification from the code automatically. By default it is available at:

| URL | Purpose |
| --- | ------- |
| `/docs` | Swagger UI, interactive testing in a browser |
| `/redoc` | ReDoc, readable documentation |
| `/openapi.json` | the raw OpenAPI specification |

`FastAPI(...)` is created without `docs_url=None`, so these pages are **turned on** by default, in production too. If you do not want a public Swagger page, turn them off with `docs_url=None, redoc_url=None, openapi_url=None`.

Interactive testing in GitBook ("Test it") is possible only if you load the OpenAPI specification into GitBook. This documentation does that with the file `openapi_en.yaml`. Until then, use the `curl` commands from the page [Testing the API](api-testing.md).

## 12. The flow of data (diagram)

```mermaid
sequenceDiagram
    actor S as Student
    participant W as Widget
    participant B as Backend (/chat/stream)
    participant Q as Qdrant
    participant L as LLM
    S->>W: types a question
    W->>W: promptGuard.ts (a local check)
    W->>B: POST /chat/stream
    B->>B: guard (access, IP, limit)
    B->>B: start_turn, plan
    alt a fixed intent or the cache
        B-->>W: sources, token, done
    else a search
        B->>Q: hybrid search (dense + BM25)
        Q-->>B: candidates
        B->>B: reranking, threshold
        B->>L: context and question
        L-->>B: tokens
        B-->>W: sources, token..., done
    end
    B->>B: commit (cleaning, cache, history)
    W-->>S: the answer gradually, with sources
```

---

## In detail

### A. The order of the checks

For a chat request, the checks always run in the same order, and each has its own status:

| Order | Check | Status |
| ----- | ----- | ------ |
| 1 | the size of the body (`main.py` only) | `413` |
| 2 | the shape of the JSON (FastAPI) | `422` |
| 3 | access (`Origin` or `X-API-Key`) | `403` |
| 4 | the limit per IP | `429` |
| 5 | the limit per session | `429` |
| 6 | the question after cleaning | `422` |
| 7 | the search and the model | `503` |

This is why a request with a wrong shape never reaches the gate, and a request without access never uses up a limit.

### B. The same rules in the widget

The widget follows the same conventions from the other side: it sends JSON, never carries a key, reads the stream event by event, treats `redact` as a replacement and `error` as a failure, and keeps the `session_id` from `sources`. See [Streaming the answer](../../frontend/streaming.md).

### C. A new endpoint

A new endpoint is consistent with the rest if it:

* uses a JSON body for `POST` and no body for `GET`;
* calls `guard` first, when it can be abused;
* returns errors as `HTTPException`, so they have the shape `{"detail": ...}`;
* uses the status codes from section 5 for the same situations;
* writes only a cleaned answer to the cache and the history;
* reads its secrets from the environment.

### D. Frequently asked questions

**Why is the error always `{"detail": ...}`?** It is the standard shape of the FastAPI `HTTPException`. A client needs only one way to read an error.

**Why does the widget need no key?** Its code is public, so a key in it would protect nothing. The `Origin` header, set by the browser, is used instead.

**Why is `/docs` public?** It is the default of FastAPI. It can be turned off (section 11) if the specification should not be public.

**Does a `503` mean my request was wrong?** No. It is a failure on the side of the service (a spent budget, an unavailable search, a failed generation). Try again later.

**Where do I change the allowed addresses?** In `CORS_ORIGINS`, and on the Space also in `allow_origins` of `app.py`.

**Next:** [Testing the API](api-testing.md)