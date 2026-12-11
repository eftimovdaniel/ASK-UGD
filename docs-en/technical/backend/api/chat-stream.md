---
description: "POST /chat/stream in detail: the sequence of events, the format on the wire, the known-answer shortcut, why redact exists, a complete JavaScript client, proxy settings, errors by moment, manual checks and troubleshooting."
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

# POST /chat/stream

[← Back to API and endpoints](api-endpoints.md)

It returns the answer **piece by piece** as Server-Sent Events (SSE). This is the endpoint the widget uses. The student starts reading after the first second, instead of looking at an empty screen until the whole answer is ready.

> Related: [POST /chat](chat.md) · [API and endpoints](api-endpoints.md) · [Access and sessions](access-and-sessions.md) · [Conventions](conventions.md) · [Testing the API](api-testing.md) · [Streaming the answer (widget side)](../../frontend/streaming.md)

## At a glance

| | |
|---|---|
| Method and path | `POST /chat/stream` |
| Type of the response | `text/event-stream` |
| Protection | `guard`, the same as `/chat` |
| Logic | identical to `/chat` (`start_turn → plan → stream_generate → commit`) |
| Request body | the same as `/chat`: `question` and, for a follow-up, `session_id` |
| Who uses it | the widget, and any client where a person watches the answer |
| When to prefer `/chat` | scripts and tests that only need the finished answer |
| Exists on the Space | yes |

{% hint style="info" %}
The endpoint differs from `/chat` only in the way the answer is delivered. The security gate, the limits, the history of the conversation and the cleaning of the answer are exactly the same, because both go through `pipeline.py`.
{% endhint %}

{% openapi-operation spec="asked-api-en" path="/chat/stream" method="post" %}
[OpenAPI asked-api-en](https://app.gitbook.com/o/0os4jHrtgOAu7IlZRWgD/settings/openapi)
{% endopenapi-operation %}

## 1. The sequence of events

**What it is.** A fixed order in which the server sends events over one open connection.

**How it works.**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /chat/stream
    S-->>C: sources (sources + session_id)
    loop while the model writes
        S-->>C: token
    end
    alt commit detects a leak
        S-->>C: redact (a replacement message)
    end
    S-->>C: done
```

The order is always `sources`, then a series of `token`, then `redact` only if needed, and `done` at the end. The sources arrive before the first word, because they are chosen before the writing starts. The short pause before the first `token` is therefore the search in the documents, not a slowness of the model.

**Watch out.** `error` can appear at any point after the stream has started. It replaces the normal ending: after an `error` there may be no `done`.

## 2. Kinds of events

| `type` | Content | Note |
|---|---|---|
| `sources` | the sources + `session_id` | **first**; the client can show the sources at once and keep the `session_id` |
| `token` | a piece of the text | many times |
| `redact` | `message` | the client **discards** what was displayed and replaces it |
| `error` | an error message | the client shows it |
| `done` | the end | the last event |

The format on the wire is a line `data: <JSON>` followed by an empty line.

```text
data: {"type":"sources","sources":[...],"session_id":"<nonce>-<sig>"}

data: {"type":"token","token":"To "}

data: {"type":"done"}
```

### The fields of each event

| Field | In event | Meaning |
|---|---|---|
| `type` | all | the kind of event |
| `sources` | `sources` | a list; each item has `title`, `url`, `article_no`, `source`; it can be empty |
| `session_id` | `sources` | the identifier of the conversation, in the form `<nonce>-<sig>` |
| `token` | `token` | the next piece of text; join the pieces in the order they arrive |
| `message` | `redact`, `error` | the replacement text, or the error text |

A client should ignore an event with an unknown `type`, so that a newer server can add new kinds without breaking an older client.

## 3. When the answer is already known

When `plan()` returns `Ready` (a fixed intent, a cache hit, or no information found), the whole text is sent as **one** `token` event, followed by `done`. The client does not need to know that there was no real streaming.

| Situation | What arrives |
|---|---|
| the model writes the answer | `sources`, many `token`, optionally `redact`, `done` |
| a fixed intent (a greeting, authorship, an attempt to extract instructions) | `sources`, **one** `token`, `done` |
| a hit in the cache (a first question only, about 15 minutes) | `sources`, **one** `token`, `done` |
| nothing relevant found in the documents | `sources` (usually empty), **one** `token` with the "no information" message, `done` |

## 4. Why `redact` exists

While streaming, the tokens are sent **before** the answer can be checked as a whole. If `commit` later finds that the answer reveals the system prompt, the server sends `redact`, and the widget deletes the displayed message and replaces it.

{% hint style="info" %}
This is the price of a more responsive interface: the check happens after delivery, not before it. This is why `/chat` is safer when you need a full check before anything is shown.
{% endhint %}

**What the client must do.** When `redact` arrives, replace **everything** shown so far with `message`. Do not append it to the text that is already there.

## 5. A client (JavaScript)

```js
const res = await fetch("https://<host>/chat/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: "How much does enrolment cost?", session_id })
});
const reader = res.body.getReader();
const dec = new TextDecoder();
let buf = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buf += dec.decode(value, { stream: true });
  const parts = buf.split("\n\n");
  buf = parts.pop();
  for (const p of parts) {
    const ev = JSON.parse(p.replace(/^data: /, ""));
    if (ev.type === "token") render(ev.token);
    if (ev.type === "redact") replaceAll(ev.message);
  }
}
```

{% hint style="warning" %}
The example is illustrative. Check the names of the fields (`question`, `session_id`) against the real schema. The question is in English here for readability; the real widget sends Macedonian (Cyrillic) text.
{% endhint %}

### What each part does

| Part | Purpose |
|---|---|
| `fetch` with `POST` | `EventSource` cannot send a `POST`, so the stream is read through `fetch` |
| `getReader()` | reads the body in chunks as they arrive |
| `TextDecoder` with `{ stream: true }` | keeps an unfinished character (a Cyrillic letter takes two bytes) until its second half arrives |
| `buf.split("\n\n")` and `parts.pop()` | the network does not respect the borders of the events; the last part may be unfinished, so it stays in `buf` for the next chunk |
| `replaceAll` on `redact` | discards what was shown, instead of appending |

### A more complete client

The short example above ignores errors. A client that is ready for real use also checks the status first and follows `error` and `done`:

```js
async function ask(question, sessionId) {
  const res = await fetch("https://<host>/chat/stream", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ question, session_id: sessionId })
  });
  if (!res.ok) throw new Error("HTTP " + res.status);   // 403, 422, 429, 503 ...

  const reader = res.body.getReader();
  const dec = new TextDecoder();
  let buf = "", text = "", session = sessionId, finished = false;

  while (true) {
    const { value, done } = await reader.read();
    if (done) break;
    buf += dec.decode(value, { stream: true });
    const parts = buf.split("\n\n");
    buf = parts.pop();
    for (const p of parts) {
      if (!p.startsWith("data: ")) continue;
      const ev = JSON.parse(p.slice(6));
      if (ev.type === "sources") session = ev.session_id;
      else if (ev.type === "token") text += ev.token;
      else if (ev.type === "redact") text = ev.message;
      else if (ev.type === "error") throw new Error(ev.message);
      else if (ev.type === "done") finished = true;
    }
  }
  if (!finished) throw new Error("The stream ended without done");
  return { text, session };
}
```

## 6. Nginx and streaming

For the events to reach the client at once, the reverse proxy must have **buffering turned off** and a long enough `proxy_read_timeout`. See [Production, Docker and Nginx](../../deployment/production-docker-nginx.md).

```nginx
location /chat/stream {
    proxy_pass http://backend:8000;
    proxy_buffering off;
    proxy_read_timeout 120s;
}
```

{% hint style="warning" %}
The values above are an illustration. Take the real configuration from the deployment page. The server also sends the header `X-Accel-Buffering: no`, which tells Nginx not to buffer this response, but the setting in the configuration is the safer choice.
{% endhint %}

## 7. Errors

They are the same as for [POST /chat](chat.md). The errors **before** the stream starts (`403`, `413`, `422`, `429`, `503`) come back as a normal HTTP response, not as an SSE event. (`401` applies only to `/metrics`.)

### Errors by moment

| Moment of the failure | What the client sees | What to do |
|---|---|---|
| before the stream starts | an HTTP status (`403`, `413`, `422`, `429`, `503`) and a JSON `detail`; no events | handle the status |
| right after the start (for example the search is unavailable) | status `200`, then an `error` event | show the message from the event |
| in the middle of the answer | an `error` event, or the connection is cut | keep or discard the partial text; treat the answer as failed |
| the answer must not remain | a `redact` event | replace everything shown with `message` |
| the end | a `done` event | finish the display |

**Watch out.** Once the stream has started, the status is already `200` and cannot be changed. This is why a streaming client must follow the events too, not only the HTTP status. A stream that ends without `done` is incomplete.

## 8. Manual checks

| # | What to try | Command | Expected |
|---|---|---|---|
| 1 | a normal question | `curl -N -X POST https://<host>/chat/stream -H "Content-Type: application/json" -H "X-API-Key: <key>" -d '{"question":"When is the deadline to register for exams?"}'` | `sources`, several `token`, `done` |
| 2 | a greeting | the same, with `{"question":"Hello"}` | `sources`, **one** `token`, `done` |
| 3 | the same first question twice | repeat check 1 within 15 minutes | the second time arrives as **one** `token` (a cache hit) |
| 4 | a follow-up | send the `session_id` from `sources` with a second question | the answer takes the first one into account |
| 5 | no access | the same request without a key and without `Origin` | `403`, no events |
| 6 | an empty question | `{"question":""}` | `422`, no events |
| 7 | without `-N` | check 1 without the `-N` flag | the output appears all at once: this is `curl` buffering, not the server |

## 9. When something does not work

| Symptom | Likely cause | What to do |
|---|---|---|
| everything arrives at once | a proxy buffers the response | `proxy_buffering off` on `/chat/stream` |
| the stream is cut in the middle | a short `proxy_read_timeout` | increase it |
| `405` on `/chat/stream` (Space) | `GRADIO_SSR_MODE` is on | turn it off |
| `403` from the browser | the address of the page is not in `CORS_ORIGINS` | add it |
| a broken Cyrillic letter in the text | the decoder was called without `{ stream: true }` | use the option, as in the example |
| the text is doubled after `redact` | the client appended the message instead of replacing | replace everything |
| the stream ends without `done` | the connection dropped | treat the answer as failed and offer to try again |

---

## In detail

### A. What the server does, in order

1. The request passes the size check, the validation and `guard` (see [API and endpoints](api-endpoints.md)).
2. `start_turn` cleans the question and takes the history of the session.
3. `plan` decides: `Ready` (the answer is known) or `NeedGenerate` (the model is needed).
4. For `Ready`: `sources`, one `token`, `done`.
5. For `NeedGenerate`: `sources` is sent, then `stream_generate` produces tokens, and each is sent as a `token` event.
6. `commit` checks the whole text and saves it in the history. If it must not remain, `redact` is sent.
7. `done` is sent.

### B. The generator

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

Two details matter. In the `Ready` branch `commit` runs **before** anything is sent, so a known answer is fully checked before delivery. In the other branch `commit` runs **after** the tokens, which is exactly why `redact` is needed.

### C. A worked example on the wire

A first question, answered by the model (illustrative; the real tokens are Macedonian):

```text
data: {"type":"sources","sources":[{"title":"Fee schedule","url":"https://www.ugd.edu.mk/","article_no":null,"source":"fees.pdf"}],"session_id":"Qx9aB3dE5fGh7JkL-1a2b3c4d5e6f7a8b"}

data: {"type":"token","token":"Enrolment"}

data: {"type":"token","token":" for a semester costs "}

data: {"type":"token","token":"the amount in the fee schedule."}

data: {"type":"done"}

```

The same conversation continues by sending `session_id` with the next question. The widget does this automatically; a script must remember the value from `sources`.

### D. Why SSE and not WebSockets

| Aspect | SSE (used) | WebSockets |
|---|---|---|
| direction | server to client only | both ways |
| fits an answer that is written once | yes | more than needed |
| works through ordinary HTTP proxies | yes | needs special support |
| a new question | a new request | the same connection |

The assistant only needs one direction at a time, so SSE is simpler and passes through the infrastructure that already exists. The cost is that the browser's `EventSource` cannot send a `POST`, so the client reads the stream with `fetch`.

### E. The relation to the other endpoints

| Question | Answer |
|---|---|
| is the answer the same as from `/chat`? | the same text and sources; only the delivery differs |
| are the limits shared? | yes: the same `guard`, the same limit per IP and per session |
| does the cache apply? | yes, to a first question without history, for about 15 minutes |
| does it exist on the Space? | yes, together with `/chat` |

### F. Frequently asked questions

**Can I use `EventSource`?** No. It supports only `GET`, and this endpoint needs a `POST` with a body. Use `fetch`.

**Why is there a pause before the first word?** The sources are chosen first, and that means a search in the documents. The model starts writing only after that.

**Is it safe to show tokens as they arrive?** Yes, if the client is ready for `redact`. The text comes from a model, so it must be escaped before insertion into a page.

**What if I do not need live text?** Use [POST /chat](chat.md): one JSON, no assembling.

**What does the client do when the connection drops?** Treat the answer as failed, keep the `session_id`, and offer to ask again.

**Next:** [Health and Ready](health-and-ready.md)