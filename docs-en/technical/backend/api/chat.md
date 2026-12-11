---
description: "POST /chat in detail: the whole answer at once as one JSON, the path of the request step by step, every field of the request and the response, errors with what to do, worked scenarios, manual checks and when to prefer streaming."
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

# POST /chat

[← Back to API and endpoints](api-endpoints.md)

It returns a **finished answer** with its sources in one JSON response. It is used for integrations, scripts and tests. The widget uses the streaming endpoint ([POST /chat/stream](chat-stream.md)).

> Related: [API and endpoints](api-endpoints.md) · [POST /chat/stream](chat-stream.md) · [Access and sessions](access-and-sessions.md) · [Conventions](conventions.md) · [Testing the API](api-testing.md)

## 1. At a glance

| | |
|---|---|
| Method and path | `POST /chat` |
| Protection | `guard`: `Origin` **or** `X-API-Key`, a limit per IP and per session |
| Format of the request | JSON |
| Format of the response | JSON |
| Shared rules | [Conventions](conventions.md), [Access and sessions](access-and-sessions.md) |
| Exists on the Space | yes |
| Best for | integrations, scripts, tests, and any case where the answer must be checked before anything is shown |

{% hint style="info" %}
`/chat` and `/chat/stream` share the same logic in `pipeline.py` (`start_turn → plan → generate → commit`). `/chat` waits for the whole answer and returns it once; `/chat/stream` sends it piece by piece.
{% endhint %}

{% openapi-operation spec="asked-api-en" path="/chat" method="post" %}
[OpenAPI asked-api-en](https://app.gitbook.com/o/0os4jHrtgOAu7IlZRWgD/settings/openapi)
{% endopenapi-operation %}

## 2. The path of a request

**What it is.** The steps that one request goes through, from the client to the answer.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware (body_size_limit)
    participant G as guard
    participant P as pipeline
    C->>M: POST /chat (JSON)
    M-->>C: 413 if Content-Length is too large
    M->>G: continues
    G-->>C: 403 / 429 if access or the limit does not pass
    G->>P: start_turn
    P->>P: plan (intent, cache, retrieve)
    alt Ready
        P-->>C: a finished answer (no LLM)
    else NeedGenerate
        P->>P: generate (consume_llm, LLM)
        P->>P: commit (cleaning, cache, history)
        P-->>C: answer + sources
    end
```

**How it works.** Each step can stop the request, and each stops it with its own status:

| Step | What happens | Can stop the request with |
|---|---|---|
| `body_size_limit` | the size of the body is checked (`main.py` only) | `413` |
| validation | the shape of the JSON is checked against `ChatRequest` | `422` |
| `guard` | access, then the limit per IP, then the limit per session | `403`, `429` |
| `start_turn` | the question is cleaned; the history of the session is taken | `422` (empty after cleaning) |
| `plan` | a fixed intent, the cache, or a search in the documents | `503` (the search is unavailable) |
| `generate` | the model writes the answer; the call is counted against the budget | `503` (the budget is spent, or the generation failed) |
| `commit` | the answer is cleaned, saved in the history and, when allowed, in the cache | nothing: a text that must not remain is replaced |

**Watch out.** `plan`, `generate` and `commit` are exactly the steps `/chat/stream` runs too. The only difference is that `/chat` waits for all of them before it answers.

## 3. The request

| Field | Type | Required | Description |
|---|---|---|---|
| `question` | string | yes | the text of the question; it is sanitized and truncated to `max_question_chars` |
| `session_id` | string | no | a signed identifier of the session; if it is missing or invalid, a new one is issued |

The fields are `question` (1 to 1000 characters) and `session_id` (optional, the pattern `^[A-Za-z0-9_-]{8,64}$`). See [Conventions](conventions.md).

| Rule | Value | If broken |
|---|---|---|
| `Content-Type` | `application/json` | `422` |
| `question` length | 1 to 1000 characters | `422` |
| `question` after cleaning | not empty | `422` |
| `session_id` pattern | `^[A-Za-z0-9_-]{8,64}$` | `422` |

```bash
curl -X POST https://<host>/chat \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "How much does semester enrollment cost?"}'
```

{% hint style="info" %}
The questions on this page are in English for readability. The real assistant is used in Macedonian (Cyrillic).
{% endhint %}

### Continuing a conversation

The first question is sent without a `session_id`. Take the `session_id` from the response and send it with the next question, so that the assistant sees the earlier exchanges:

```bash
curl -X POST https://<host>/chat \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "And what about the second semester?", "session_id": "<nonce>-<signature>"}'
```

## 4. The response

The schema `ChatResponse`:

| Field | Type | Description |
|---|---|---|
| `answer` | string | the text of the answer (Markdown) |
| `sources` | list | each source has `title`, `url` (or `null`), `article_no` (or `null`), `source` |
| `session_id` | string | for the next question in the same conversation |

```json
{
  "answer": "Enrolment for a semester costs **500 denars** (code 723019).",
  "sources": [
    {"title": "Fee schedule", "url": "https://www.ugd.edu.mk/...", "article_no": null, "source": "fee-schedule.pdf"}
  ],
  "session_id": "<nonce>-<signature>"
}
```

{% hint style="warning" %}
The amount and the code in the example are illustrative. They only show the shape of a response.
{% endhint %}

### What each field is for

| Field | What to do with it |
|---|---|
| `answer` | show it to the person; it is Markdown from a model, so **escape HTML** before inserting it into a page |
| `sources[].title` | show it; make it a link when there is a `url` |
| `sources[].url` | can be `null` for a document without a public address; open it only if it points to a site you trust |
| `sources[].article_no` | the article of a regulation, if it was recognized; `null` otherwise |
| `sources[].source` | the internal name of the document; not meant to be shown to students |
| `session_id` | keep it and send it with the next question |

The list `sources` can be empty, for example for a greeting or a refusal.

## 5. Errors

| Code | Cause | What to do |
|---|---|---|
| `403` | no valid `Origin` or key (`ACCESS_DENIED`) | add the origin to `CORS_ORIGINS`, or send a valid `X-API-Key` |
| `413` | the body is larger than allowed ("The request is too large"); `main.py` only | send a shorter request |
| `422` | an invalid structure, a question that is too long, an invalid `session_id`, or an empty question after cleaning | fix the field named in `detail` |
| `429` | the limit per IP or per session is exceeded | wait about a minute |
| `503` | the budget of LLM calls is spent, the search (Qdrant) is unavailable, or the generation failed | try again later; do not retry in a tight loop |

The format is `{"detail": "..."}`; see [Conventions](conventions.md). The text of `detail` is for people, so build the logic of a client on the status code.

{% hint style="info" %}
The code `401` does not appear on `/chat`: the gate answers a missing or wrong key with `403`. `401` is returned only by `/metrics`.
{% endhint %}

**Watch out.** There are no partial answers: either the whole JSON arrives, or an error status does.

## 6. When to use it instead of streaming

| Scenario | Recommendation |
|---|---|
| a user experience with a gradual display | `/chat/stream` |
| an integration without SSE, a script, a test | `/chat` |
| you want a check before anything is shown | `/chat` (the answer is checked before delivery) |

## 7. Worked scenarios

Four requests and what the server does with each. The question texts are illustrative.

| Scenario | What the server does | What the client gets |
|---|---|---|
| **A normal question** | `plan` finds relevant passages (`NeedGenerate`); the model writes the answer; `commit` cleans and saves it | `200`, a full `answer`, several `sources`, a `session_id`; takes several seconds |
| **A greeting** | `plan` recognizes a fixed intent (`Ready`); there is no search and no model call | `200`, a short `answer`, usually an empty `sources`; arrives almost at once |
| **The same first question again** | `plan` finds the answer in the cache (`Ready`) | `200`, the same answer, much faster; this works only for a first question without history, for about 15 minutes |
| **A question about something not in the documents** | `retrieve` finds nothing relevant (`Ready` with the "no information" message) | `200`, an `answer` that says there is no information, usually an empty `sources` |

A request that fails is just as predictable:

| Request | Stopped at | Status |
|---|---|---|
| no `Origin` and no key | `guard`, check 1 | `403` |
| the 21st request in a minute with the same `session_id` | `guard`, check 3 | `429` |
| `{"question": ""}` | validation | `422` |
| a body of 70 KiB (`main.py`) | `body_size_limit` | `413` |
| a valid request while the call budget is spent | `generate` | `503` |

## 8. Code samples

### JavaScript (`fetch`)

```js
const response = await fetch("https://<host>/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: "How much does semester enrollment cost?" }),
});
if (!response.ok) throw new Error("HTTP " + response.status);
const data = await response.json();
console.log(data.answer, data.sources, data.session_id);
```

{% hint style="warning" %}
From a browser this works only if the address of the page is in `CORS_ORIGINS`. The browser then adds the `Origin` header by itself, and no key is needed. Never put `X-API-Key` into code that runs in a browser.
{% endhint %}

## 9. Manual checks

| # | What to try | Command | Expected |
|---|---|---|---|
| 1 | a normal question | the `curl` from section 3 | `200` with `answer`, `sources`, `session_id` |
| 2 | a greeting | `{"question":"Hello"}` | `200`, a short answer without a long wait |
| 3 | a follow-up | send the `session_id` from check 1 with a second question | the answer takes the first one into account |
| 4 | no access | the same request without a key and without `Origin` | `403` |
| 5 | an empty question | `{"question":""}` | `422` |
| 6 | a question over 1000 characters | a `question` of 1001 characters | `422` |
| 7 | the same question twice | repeat check 1 within about 15 minutes | the second answer is much faster (a cache hit) |
| 8 | too many requests | more than 20 requests in a minute with the same `session_id` | `429` |

## 10. When something does not work

| Symptom | Likely cause | What to do |
|---|---|---|
| `403` from a browser | the address of the page is not in `CORS_ORIGINS` | add it, with the protocol and without a slash at the end |
| `403` from a script | no key, or a wrong one | send `X-API-Key` |
| `422` for a normal question | `Content-Type` is not `application/json`, or the field is not named `question` | check the body |
| a slow answer | the model is writing; `/chat` returns nothing until it is finished | use `/chat/stream` for a person, or raise the timeout of the client |
| `503` | the budget of calls is spent, or Qdrant is down | try again later; the administrator checks `/ready` and the budget |
| `429` right away | many users behind one IP, or a script in a loop | wait; slow the script down |

---

## In detail

### A. What the server does, in order

1. **Size and shape.** The size of the body is checked (`main.py` only), then FastAPI validates the shape of `ChatRequest`.
2. **`guard`.** Access first (`Origin` or `X-API-Key`), then the limit per IP, then the limit per session.
3. **`start_turn`.** The question is cleaned: control characters are removed and the text is truncated. The history of the session is taken when the `session_id` is valid; otherwise a new session is created.
4. **`plan`.** It returns `Ready` (the answer is known: a fixed intent, the cache, or nothing relevant found) or `NeedGenerate` (there are relevant passages).
5. **`generate`.** For `NeedGenerate`, the model writes the answer from the passages. The call is counted against the budget of calls.
6. **`commit`.** The answer is cleaned. If it must not remain (for example it reveals internal instructions), it is replaced with a refusal message. Then it is saved in the history, and in the cache when it is allowed.
7. **The response.** The whole JSON is returned.

### B. Why `/chat` is the safer endpoint

In `/chat`, `commit` runs **before** the answer leaves the server, so a text that must not remain is replaced before the client ever sees it. In `/chat/stream` the tokens are already sent when `commit` runs, so a replacement message (`redact`) is needed. When a full check before display matters more than speed, use `/chat`.

### C. `Ready` versus `NeedGenerate`

`plan()` returns one of two types:

```python
Ready(answer=..., sources=[...])              # the answer is already known
NeedGenerate(parchinja=[...], sources=[...])  # the LLM is needed
```

| Type | When | Model call |
|---|---|---|
| `Ready` | a fixed intent, a hit in the cache, or nothing relevant found | none |
| `NeedGenerate` | there are relevant passages | yes, counted against the budget |

### D. The cache

| Question | Answer |
|---|---|
| what is cached | the answer to a **first** question in a conversation (without history) |
| for how long | about 15 minutes |
| are follow-ups cached | no, they depend on the history |
| how do I notice it | the answer arrives much faster than a normal one |

### E. The session

The `session_id` has the form `<nonce>-<signature>`. The signature lets the server check that the identifier was issued by it, so a client cannot invent one. If you send a missing or invalid value, the server issues a new session, and the earlier history is not available. Treat the value as opaque. See [Access and sessions](access-and-sessions.md).

### F. Frequently asked questions

**Why does `/chat` sometimes answer in a fraction of a second?** The answer was known without the model: a fixed intent (a greeting, authorship) or a hit in the cache.

**Can the `sources` list be empty?** Yes, for a greeting, a refusal, or when nothing relevant was found.

**Is it safe to put the `answer` into a page?** Only after escaping HTML. It is Markdown written by a model, so treat it as untrusted text.

**Should I retry on `503`?** Yes, but with a pause between attempts. The failure is on the side of the service, and an immediate retry loop only adds load.

**Does `/chat` exist on the production Space?** Yes. Only `/health`, `/ready` and `/metrics` do not.

**Next:** [POST /chat/stream](chat-stream.md)