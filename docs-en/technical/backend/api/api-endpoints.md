---
description: "An overview of the AskUGD API: all five endpoints, the security gate guard step by step, status codes, the stream format, and how to test it."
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

# API and endpoints

[← Back to Technical documentation](../../technical-home.md)

The backend is built with **FastAPI**. The frontend widget talks to the system only through the endpoints on this page. This page is the overview: it lists every endpoint, explains the security gate that every chat request passes through, and shows the status codes and the format of the stream. Each endpoint also has its own page with more detail.

> Related: [POST /chat](chat.md) · [POST /chat/stream](chat-stream.md) · [Health and Ready](health-and-ready.md) · [Metrics](metrics.md) · [Access and sessions](access-and-sessions.md) · [Conventions](conventions.md) · [Testing the API](api-testing.md) · [Rate limiting](../security/rate-limiting.md)

## At a glance

| Method | Path | Description | Protection | On the Space |
| ------ | ---- | ----------- | ---------- | ------------ |
| `POST` | `/chat` | The complete answer at once | `guard` (`Origin` or `X-API-Key`, rate limit) | Yes |
| `POST` | `/chat/stream` | The answer piece by piece (SSE) | `guard` (the same) | Yes |
| `GET` | `/metrics` | Internal metrics | `X-API-Key` is required | No (`404`) |
| `GET` | `/health` | Health of the process | None | No (`404`) |
| `GET` | `/ready` | Readiness (includes Qdrant) | None | No (`404`) |

{% hint style="info" %}
Both chat endpoints share the same flow (`pipeline.py`: `start_turn → plan → commit`). The only difference is how the answer is delivered: all at once, or piece by piece.
{% endhint %}

{% hint style="warning" %}
**Not every endpoint exists everywhere.** The production Hugging Face Space (started with `app.py`) has only `/chat` and `/chat/stream`. The endpoints `/health`, `/ready` and `/metrics`, and the `413` size check, exist only when the system is started with `main.py` (locally or in Docker). On the Space they return `404`.
{% endhint %}

### Which endpoint should I use?

| I want to… | Use | Why |
| ---------- | --- | --- |
| Show the answer to a person in a chat window | `POST /chat/stream` | The reader starts reading after the first second. |
| Get the whole answer in a script or a test | `POST /chat` | One plain JSON, nothing to assemble. |
| Know if the process is alive | `GET /health` | Cheap, and needs no key. |
| Know if the system can answer questions | `GET /ready` | It also checks Qdrant. |
| Look at the counters | `GET /metrics` | It needs `X-API-Key`. |

### The path of a chat request

```mermaid
sequenceDiagram
    participant C as Client
    participant M as body_size_limit
    participant V as FastAPI validation
    participant G as guard
    participant P as pipeline.py
    C->>M: POST /chat/stream
    M->>V: the size is fine
    V->>G: the body matches ChatRequest
    G->>G: Origin or key, limit per IP, limit per session
    G->>P: start_turn, plan, generate, commit
    P-->>C: sources, token, token, ..., done
```

A request can be stopped in three places, and each one gives a different status: `413` (too big), `422` (wrong shape), and `403` or `429` (the gate). Only a request that passes all three reaches the model.

## 1. The security gate `guard`

**What it is.** A function that runs before any chat request is processed. If one of its checks fails, the request stops there and the rest of the system never sees it.

**How it works.** It makes three checks, always in the same order:

```python
def guard(req: ChatRequest, request: Request) -> None:
    if not chat_allowed(request.headers.get("origin"), request.headers.get("x-api-key")):
        raise HTTPException(status_code=403, detail=ACCESS_DENIED)
    ip_adresa = _client_ip(request)
    if not ip_rate_limiter.allow(f"ip:{ip_adresa}"):
        raise HTTPException(status_code=429, detail="Too many requests - try again in a minute")
    kluc_sesija = req.session_id or ip_adresa
    if not session_rate_limiter.allow(f"s:{kluc_sesija}"):
        raise HTTPException(status_code=429, detail="Too many requests - try again in a minute")
```

{% hint style="info" %}
The messages in this code are translated. The real server returns them in Macedonian (for example, the `429` message is the Macedonian text for "Too many requests, try again in a minute"). A client should check the status code, not the text.
{% endhint %}

| Order | Check | Fails with | Why it comes in this order |
| ----- | ----- | ---------- | -------------------------- |
| 1 | Access (`chat_allowed`) | `403` | A caller without access should not use up any limit. |
| 2 | The limit per IP | `429` | It is the cheapest check, and it stops one machine. |
| 3 | The limit per session | `429` | It is the strictest limit, for one conversation. |

### How access is proven (`chat_allowed`)

| Method | When | Explanation |
| ------ | ---- | ----------- |
| The **`Origin`** header | The widget in a browser | The browser sets it, and the user cannot forge it. It must be one of the allowed addresses of the university. |
| The **`X-API-Key`** header | Maintenance or a direct API call | A secret key, compared with `hmac.compare_digest`. |

The widget works **without a built-in key**, because its code is public. The API is still not open to everyone.

**Watch out.** A key built into public code is not a secret. This is why the widget never carries one, and why `X-API-Key` is only for scripts and administrators.

### The limits

| Limit | Value | Key in the limiter | Status |
| ----- | ----- | ------------------ | ------ |
| Per IP address | 300 per minute | `ip:<address>` | `429` |
| Per session | 20 per minute | `s:<session_id>` (or the IP when there is no session) | `429` |
| Length of a question | 1 to 1000 characters | | `422` |
| Size of the body (`main.py` only) | 64 KiB | | `413` |

The limit per IP is more generous because many students on the campus share one address (NAT). See [Rate limiting](../security/rate-limiting.md) for more.

## 2. Status codes

| Code | When | What the client should do |
| ---- | ---- | ------------------------- |
| `200` | Success | Read the body or the stream. |
| `401` | Invalid API key (on `/metrics`) | Send the right key. |
| `403` | Unauthorized access (`ACCESS_DENIED`), or `/metrics` when no key is configured | Check the `Origin` or the key, and the server configuration. |
| `413` | The body is larger than `_MAX_BODY_BYTES` ("The request is too large"). `main.py` only. | Send a shorter request. |
| `422` | The request does not match the schema (an empty or too long question, a bad `session_id`) | Fix the field named in `detail`. |
| `429` | The limit per IP or per session is exceeded | Wait about a minute. |
| `503` | The service cannot answer now (the model quota is used up, or a general failure) | Try again later, not in a tight loop. |

**Watch out.** After a `/chat/stream` response has started, its status is already `200` and cannot change. A failure at that point arrives as an `error` event, so a streaming client must follow the events too, not only the status.

## 3. `POST /chat`

**What it is.** It returns the finished answer with its sources. The flow is `start_turn → plan → (generate) → commit`.

**How it works.** The request carries the question and, for a follow-up, the session:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `question` | string | The text of the question. It is sanitized and truncated to `max_question_chars`. |
| `session_id` | string, optional | A signed identifier. If it is missing or invalid, a new one is issued. |

The response looks like this:

```json
{
  "answer": "…",
  "sources": [{"title": "…", "url": "…", "article_no": null, "source": "…"}],
  "session_id": "…"
}
```

The question is the field `question` (1 to 1000 characters). `session_id` must match `^[A-Za-z0-9_-]{8,64}$`.

```bash
curl -X POST https://<host>/chat \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "When is the deadline to register for exams?"}'
```

The response contains a `session_id`. Send it with the next question, so the assistant can understand a follow-up such as "And how much does it cost?".

**Watch out.** The `answer` is Markdown written by a language model. Treat it as untrusted text and escape HTML before you put it in a page.

More details: [POST /chat](chat.md).

## 4. `POST /chat/stream` (SSE)

**What it is.** The endpoint the widget uses. It takes the same request as `/chat`, but sends the answer in pieces while the model is still writing it, as Server-Sent Events.

{% openapi-operation spec="asked-api-en" path="/chat/stream" method="post" %}
[OpenAPI asked-api-en](https://app.gitbook.com/o/0os4jHrtgOAu7IlZRWgD/settings/openapi)
{% endopenapi-operation %}

**How it works.** The generator `stream()` sends the events one by one:

```python
def stream():
    planiran = plan(turn)
    if isinstance(planiran, Ready):                 # a known answer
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

### Kinds of events

| `type` | Content | Note |
| ------ | ------- | ---- |
| `sources` | The list of sources and the `session_id` | Always sent first. |
| `token` | A piece of the answer | Sent many times, as the text arrives from the model. |
| `redact` | A replacement message | Sent when `commit` detects a leak. The interface **discards** what it showed. |
| `error` | An error during processing | The interface knows how to handle it. |
| `done` | The end of the answer | Always the last event. |

An example of the order:

```text
data: {"type":"sources","sources":[...],"session_id":"<nonce>-<sig>"}

data: {"type":"token","token":"To "}
data: {"type":"token","token":"register "}
...
data: {"type":"done"}
```

{% hint style="warning" %}
`redact` exists because, while streaming, the pieces are sent before the whole answer can be checked.
{% endhint %}

### Two shapes of a stream

| Situation | What arrives |
| --------- | ------------ |
| The model writes the answer | `sources`, many `token`, maybe `redact`, `done` |
| The answer is already known (a fixed intent, a cache hit, or nothing found) | `sources`, **one** `token` with the whole text, `done` |

The client code is the same for both.

**Watch out.** If the connection is cut before `done`, the answer is incomplete and should be treated as failed. A proxy that buffers the response (for example Nginx without `proxy_buffering off` for `/chat/stream`) makes the whole stream arrive at once.

More details: [POST /chat/stream](chat-stream.md).

## 5. `GET /metrics`

**What it is.** Internal counters for administrators. The endpoint is closed by default.

**How it works.**

```python
@app.get("/metrics")
async def get_metrics(request: Request) -> dict:
    if not settings.api_access_key:
        raise HTTPException(status_code=403, detail="Metrics are closed")
    if not verify_api_key(request.headers.get("x-api-key")):
        raise HTTPException(status_code=401, detail="Invalid API key")
    return {**metrics.snapshot(), **answer_cache.stats()}
```

* Without a configured `api_access_key`, the answer is **403** (closed by default).
* With the right key, it returns the processing time, the number of requests and errors, and the state of the cache (hits and misses).

```bash
curl http://127.0.0.1:8000/metrics -H "X-API-Key: <key>"
```

**Watch out.** Unlike `/chat`, an allowed `Origin` is not enough here. Only the key opens the metrics.

More details: [Metrics](metrics.md).

## 6. Fixed intents (no model call)

**What it is.** Before searching the documents, `fiksna_namera` recognizes a few kinds of messages and answers them without calling the language model.

| Intent | Answer |
| ------ | ------ |
| An attempt to extract the instructions | A polite refusal |
| "Who made you?" | The authorship message |
| A greeting | A greeting |

**Why it matters.** These answers cost nothing and come back at once. They are sent as one `token` followed by `done` (see "Two shapes of a stream" above).

## 7. An example client

```bash
curl -N -X POST https://<host>/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "How much does semester enrollment cost?"}'
```

The flag `-N` turns off the buffering of `curl`, so you see the events as they arrive.

{% hint style="warning" %}
The field `question` is real. The host is only an example. The questions in this page are in English to be easy to read, but the real widget sends and receives Macedonian (Cyrillic) text.
{% endhint %}

## 8. `GET /health` and `GET /ready`

**What it is.** Endpoints for monitoring and orchestration. The local setup uses them for its checks.

| Endpoint | What it checks | When to use it |
| -------- | -------------- | -------------- |
| `/health` | The process is running. | Liveness: decide whether to restart the container. |
| `/ready` | The process is ready, **including whether Qdrant answers**. | Readiness: decide whether to send traffic to it. |

```bash
curl -s http://localhost:8000/health
curl -s http://localhost:8000/ready
```

`/ready` returns `503` when Qdrant is not available. Format and examples: [Health and Ready](health-and-ready.md).

{% hint style="info" %}
The difference matters. `/health` can say "ok" while Qdrant is down and the system cannot answer. A load balancer should follow `/ready`.
{% endhint %}

## 9. Manual tests

Run these after any change to the API or its configuration. Replace `<host>` and `<key>`:

| # | What to try | Command | Expected result |
| - | ----------- | ------- | --------------- |
| 1 | No `Origin` and no key | `curl -i -X POST https://<host>/chat -H "Content-Type: application/json" -d '{"question":"test"}'` | `403` |
| 2 | An empty question | `curl -i -X POST https://<host>/chat -H "Content-Type: application/json" -H "X-API-Key: <key>" -d '{"question":""}'` | `422` |
| 3 | A question over 1000 characters | Send a `question` with 1001 characters | `422` |
| 4 | A bad `session_id` | Add `"session_id": "x"` to the body | `422` for a badly formed value, or a new session |
| 5 | Too many requests | Send more than 20 requests in a minute with the same `session_id` | `429` |
| 6 | The stream | `curl -N` with the request from section 7 | Events arrive one by one, and the last is `done` |
| 7 | Closed metrics | `curl -i http://127.0.0.1:8000/metrics` without a key | `403` if `API_ACCESS_KEY` is not set, `401` if it is |
| 8 | A body over 64 KiB (`main.py` only) | Send a very large body | `413` |

More ready-made checks and a smoke-test script: [Testing the API](api-testing.md).

## 10. Troubleshooting

| Problem | Likely cause | What to do |
| ------- | ------------ | ---------- |
| `403` from a browser | The address of the page is not in `CORS_ORIGINS` | Add it, with the protocol and without a slash at the end. |
| `403` from a script | No key, or a wrong one | Send `X-API-Key`. |
| `403` on `/metrics` with a key | `API_ACCESS_KEY` is not set on the server | Set it. |
| `422` for a normal question | `Content-Type` is not `application/json`, or the field has another name | Check the body. |
| `429` right away | Many users behind one IP, or a script in a loop | Wait, and slow the script down. |
| The stream arrives all at once | A proxy buffers the response | Set `proxy_buffering off` for `/chat/stream`. |
| `404` on `/health`, `/ready` or `/metrics` | The server is the Space (`app.py`) | Use `main.py` or Docker for these. |
| `405` on `/chat/stream` (Space) | `GRADIO_SSR_MODE` is on | Turn it off. |

---

## In detail

### A. What happens during `POST /chat/stream`, in order

1. **The `body_size_limit` middleware** runs first, for every `POST`, `PUT` and `PATCH`. It reads the `Content-Length` header. If it is a number larger than `_MAX_BODY_BYTES`, the middleware returns `413` with the JSON `{"detail": "The request is too large"}` and **does not call** the rest (`call_next`). This happens on purpose _before_ the body is validated, because an oversized body must not be read.
2. **FastAPI validation.** `ChatRequest` checks the types of the fields. An invalid request is rejected here, with an automatic `422`.
3. **`guard`.** Three checks in order (see below).
4. **`start_turn`** prepares the question and the session.
5. **The generator `stream()`** produces an HTTP response of type `text/event-stream`. Every `yield` is one SSE event.

### B. `guard`, check by check

#### Check 1: `chat_allowed(origin, x-api-key)`

The logic is **OR**: one of the two is enough.

| Condition | Result |
| --------- | ------ |
| `Origin` is in the list of allowed university addresses | Let it through (the widget). |
| `X-API-Key` is valid (`verify_api_key`) | Let it through (maintenance or a script). |
| Neither of the above | `403 ACCESS_DENIED` |

**Why `Origin` can be trusted for the widget.** The **browser** sets it, and the JavaScript of the page cannot change it. So the widget does not need a secret key in its code, which is public anyway (anyone can open DevTools).

{% hint style="warning" %}
**Limitation.** `Origin` protects against other **websites** that try to use your API from a browser. A script outside a browser (`curl`, Python) can set `Origin` itself. This is why it is only one layer. Real protection against abuse also needs rate limiting and the global limit on model calls.
{% endhint %}

#### Check 2: the rate limit per IP

The key is `ip:<address>`. The address comes from `_client_ip` (see [Rate limiting](../security/rate-limiting.md)). The limit is more generous because of the campus NAT.

#### Check 3: the rate limit per session

The key is `s:<session_id>`. If there is no `session_id`, it falls back to the IP. This limit is stricter.

Both limits return `429` with the message "Too many requests, try again in a minute".

### C. `/chat` compared with `/chat/stream`

| Aspect | `/chat` | `/chat/stream` |
| ------ | ------- | -------------- |
| Transport | One JSON response | SSE (several events) |
| When the client gets text | When the answer is complete | Right away, token by token |
| Logic | `start_turn → plan → generate → commit` | **The same** (`stream_generate` instead of `generate`) |
| When to use it | Integrations and tests | The widget (a better user experience) |
| Checking the answer | Checked before delivery | Checked **after** delivery, so `redact` is needed |

Both give the same result, because the logic lives in `pipeline.py`. The file `chat.py` is only a "pipe".

### D. `Ready` and `NeedGenerate`

`plan()` returns one of two types:

```python
Ready(answer=..., sources=[...])              # the answer is already known
NeedGenerate(parchinja=[...], sources=[...])  # the language model is needed
```

**`Ready`** is returned when:

1. A fixed intent matched (a greeting, authorship, an attempt to extract instructions).
2. There is a hit in the cache.
3. `retrieve` found nothing relevant (`no_info_msg`).

**`NeedGenerate`** is returned when there are relevant passages. In streaming, a `Ready` answer is sent as **one** `token` event with the whole text, followed by `done`, so the client does not need to know the difference.

The cache is used only for the first question of a conversation (no history), and an entry lives for about 15 minutes. A follow-up depends on the history, so it is never answered from the cache.

### E. The SSE format: what goes over the wire

Each event is a line `data: <JSON>` followed by an empty line (`_sse` builds it). An example (illustrative):

```text
data: {"type":"sources","sources":[{"title":"Fee schedule","url":"https://..."}],"session_id":"Qx9...-1a2b3c4d5e6f7a8b"}

data: {"type":"token","token":"Enrolment"}

data: {"type":"token","token":" for a semester costs "}

data: {"type":"done"}

```

#### Why `sources` comes **first**

The interface can show right away which documents the answer is based on, and save the `session_id` for the next question, before the text starts. The sources are chosen before the model writes anything, so the short pause before the first `token` is the search in the documents, not a slow model.

#### How the client handles each event

| `type` | What the widget does |
| ------ | -------------------- |
| `sources` | Keeps the sources (only safe links to `ugd.edu.mk`) and saves the `session_id`. |
| `token` | Adds it to the message bubble (as plain text, then safe formatting). |
| `redact` | **Deletes** the displayed message and replaces it with `message`. |
| `error` | Shows an error message. |
| `done` | Finishes the display. |

### F. Status codes and what they mean for an integrator

| Code | Reason | What the client should do |
| ---- | ------ | ------------------------- |
| 401 | Invalid `X-API-Key` (`/metrics`) | Check the key. |
| 403 | `chat_allowed` fails, or `/metrics` has no configured key | Check the `Origin` or the key, and the configuration. |
| 413 | The body is over the limit | Send a shorter request. |
| 422 | The schema is invalid (FastAPI) | Check the fields. |
| 429 | The limit is exceeded | Wait (about a minute). |

### G. `/metrics`: why 401 and 403 are different

| State | Code | Meaning |
| ----- | ---- | ------- |
| `api_access_key` is **not set** | **403** | "The endpoint is closed." A configuration mistake must not open it. |
| A key is set, but the request has none or a wrong one | **401** | "Try again with a valid key." |

This is "secure by default": a forgotten configuration means the endpoint stays **closed**, not open.

### H. An integration example (JavaScript, `fetch` + SSE)

```js
const res = await fetch("https://<host>/chat/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json" },   // the browser adds Origin
  body: JSON.stringify({ question: "How much does enrolment cost?", session_id })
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
This client is an illustration. Check the field names (`question`, `session_id`) against the real schema. A more complete version, with error handling, is on the page [POST /chat/stream](chat-stream.md).
{% endhint %}

### I. Frequently asked questions

**Why does the widget not send a key?** Its code is public, so a key inside it would protect nothing. The `Origin` header, which the browser sets, does that job.

**Can I use `Origin` instead of a key in a script?** A script can set any `Origin`, so it would work, but it proves nothing. That is why `Origin` is only one layer among several. Use the key for scripts.

**Why are there two chat endpoints?** One is for people (`/chat/stream`, with live text), and one is for programs (`/chat`, one JSON). Both use the same logic.

**Why is `/ready` not enough on its own?** It only tells you whether Qdrant answers. It does not tell you whether the model works. A used-up model quota shows up as `503` on the chat endpoints.

**Where do I change the limits and the allowed addresses?** In the server configuration. The allowed addresses are in `CORS_ORIGINS` (on the Space also in `allow_origins` in `app.py`), and the key for `/metrics` and scripts is `API_ACCESS_KEY`. The limits are described on the page [Rate limiting](../security/rate-limiting.md).

**Next:** [POST /chat](chat.md)