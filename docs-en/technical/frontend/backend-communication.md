---
description: "How the AskUGD widget talks to the backend: the address, the request, headers, CORS and Origin, status codes and errors, reading the SSE stream, and what the function returns, with a full call diagram, a worked example, a diagnostics guide, and known limitations."
---

# Communication with the backend

[← Back to Frontend](frontend.md)

All communication between the widget and the server happens in one function, `streamBackend`, and one call, `POST /chat/stream`. This page walks through that call in order: where the widget gets the address from, what exactly it sends, how the server decides whether to answer, how the widget reads statuses and errors, and what comes back at the end. The streaming itself, piece by piece, is explained in more detail on [Streaming the answer](streaming.md), so here it is covered only as much as the whole picture needs. On the server side, the same call is described on [POST /chat/stream](../backend/api/chat-stream.md).

> Related: [Frontend](frontend.md) · [Streaming the answer](streaming.md) · [Conversation logic](conversation-logic.md) · [Client security](client-security.md) · [Rate limiting](../backend/security/rate-limiting.md) · [Access and sessions](../backend/api/access-and-sessions.md)

{% hint style="info" %}
In the real widget the error messages shown to the student are in Macedonian. On this page they are shown **translated into English**.
{% endhint %}

## At a glance

| Step | Where | What matters | If it fails |
|---|---|---|---|
| 1. Find the address | `config.ts`, `getApiBase` | the `data-api-url` attribute, cleaned twice | the fallback `http://127.0.0.1:8000` |
| 2. Send the request | `streamBackend` | a small JSON, no API key | "Could not connect to the backend" |
| 3. Server checks | the backend | size, origin, rate limits, validity, budget | a status: `413`, `403`, `429`, `422`, `503` |
| 4. Read the status | `streamBackend` | fixed texts for `429` and `403`, the server's `detail` for the rest | an error message in the chat |
| 5. Read the stream | `streamBackend`, `applyEvent` | a buffer split on a blank line | the error shows only if no text arrived |
| 6. Return | `streamBackend` | `{ sessionId, sources }` | the caller shows the result |

### The whole call in one picture

```mermaid
sequenceDiagram
    participant W as Widget (browser)
    participant B as Backend
    W->>W: getApiBase() → address, sanitizeHttpUrl
    W->>B: OPTIONS /chat/stream (preflight, sent by the browser)
    B-->>W: allowed origin, methods, headers (CORS)
    W->>B: POST /chat/stream {question, session_id?} + Origin (set by the browser)
    B->>B: size, origin, limits, validity, budget
    alt a check fails
        B-->>W: 413 / 403 / 429 / 422 / 503
        W->>W: map the status to a message
    else all checks pass
        B-->>W: 200 + stream of events
        B-->>W: sources, token, token, … , done
        W->>W: buffer, applyEvent, show the text
    end
    W-->>W: return { sessionId, sources }
```

### Terms used on this page

| Term | Meaning |
|---|---|
| CORS | the browser's rule for requests between different sites; the server must explicitly allow the site |
| Preflight (`OPTIONS`) | a preliminary question the browser sends by itself before some requests, to ask if they are allowed |
| `Origin` | a header the browser adds, with the address of the page; scripts cannot change it |
| SSE | server-sent events: the server sends a stream of small events over one response |
| Event | one piece of the stream, written as `data: {…}` and ended by a blank line |
| Token | one piece of the answer text (usually a word) |
| Buffer | a variable where incomplete text waits until it forms a full event |

## 1. The backend address

**What it is.** The address is not written in the code. It is read from the script tag, so the same file works locally and in production.

**How it works.** The path has four steps:

1. The script tag has `data-api-url="https://..."`.
2. `config.ts` finds that tag and cleans the value with `sanitizeHttpUrl`. If the value is missing or invalid, the fallback `http://127.0.0.1:8000` is used.
3. `widgetMarkup.ts` writes the address into the widget's HTML as the attribute `data-api-url` (through `escapeHtmlAttr`).
4. `getApiBase` in `ugdAgent.ts` reads it from that attribute, cleans it again, and if it is missing, falls back to `getApiUrl()`.

```ts
function getApiBase(root: HTMLElement): string {
  const fromData = root.dataset.apiUrl?.trim();
  if (fromData) return sanitizeHttpUrl(fromData, getApiUrl());
  return getApiUrl();
}
```

The cleaning means that an address that is not `http` or `https` (for example `javascript:...`) is rejected, and a trailing slash is cut off:

| In `data-api-url` | The request goes to |
|---|---|
| `https://api.ugd.mk/` | `https://api.ugd.mk/chat/stream` (not `https://api.ugd.mk//chat/stream`) |
| `https://api.ugd.mk` | `https://api.ugd.mk/chat/stream` |
| `javascript:alert(1)` | the fallback, `http://127.0.0.1:8000/chat/stream` |
| empty | the fallback |

{% hint style="warning" %}
**Watch out.** Always write `https://` at the start. An address without a protocol is treated as a path on the current page, and the request goes to the wrong place. More about this check is in [Client security](client-security.md).
{% endhint %}

## 2. The request

**What it is.** One `POST` to `/chat/stream` with a small JSON body.

```ts
const body: { question: string; session_id?: string } = { question };
if (sessionId) body.session_id = sessionId;

response = await fetch(`${apiBase}/chat/stream`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(body),
});
```

**How it works.** The body has at most two fields:

| Field | When it is sent | Meaning |
|---|---|---|
| `question` | always | the cleaned question |
| `session_id` | only if a session already exists | the identifier issued by the server; the first question of a conversation does not have one, so the server creates a new session |

The widget **does not send** the earlier conversation. The history is kept by the server under the session. That is why the request is always small (the server has a limit of 64 KiB).

The only header is `Content-Type`. There is no `X-API-Key`, and that is intentional: a key in JavaScript would be public, so it would protect nothing. Instead of a key, the server looks at where the request comes from.

### 2.1 CORS and the Origin header

**What it is.** When the widget is loaded on `www.ugd.edu.mk` and the server is at another address, the browser treats this as a request between different origins and applies CORS.

**How it works.** Because the request is a `POST` with `Content-Type: application/json`, the browser first sends a "preliminary" question (`OPTIONS`) to ask whether it is allowed. The server answers according to `CORS_ORIGINS`:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=_domeni,
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type", "X-API-Key"],
)
```

Then, on the real request, the browser automatically adds an `Origin` header with the address of the page. The widget does not set that header and cannot change it: the browser sets it. The server checks it in `chat_allowed`:

```python
def chat_allowed(origin, api_key):
    dozvoleni = settings.cors_origin_list
    if dozvoleni:
        if (origin or "").strip() in dozvoleni:
            return True
        return bool(settings.api_access_key) and verify_api_key(api_key)
    return verify_api_key(api_key)
```

| Situation | Result |
|---|---|
| `Origin` is in the `CORS_ORIGINS` list | access is allowed |
| `Origin` is not in the list, and a valid `X-API-Key` is sent | allowed (this is for administrators and `curl`, not for the widget) |
| `Origin` is not in the list, no valid key | `403` |
| `CORS_ORIGINS` is empty | only a valid `X-API-Key` is allowed, so the widget gets `403` |

{% hint style="warning" %}
**Watch out.** The address of the site where the widget is embedded must be in `CORS_ORIGINS`, otherwise the widget gets `403`.
{% endhint %}

{% hint style="info" %}
On the production Hugging Face Space, CORS is set in two lists: `allow_origins` in `app.py` and `CORS_ORIGINS`. If you add a new site, check both (see [Production, Docker and Nginx](../deployment/production-docker-nginx.md)).
{% endhint %}

## 3. What the server checks before answering

**What it is.** Before it starts searching and generating, the server passes the request through several checks. Each of them can return a status, and the widget must know how to handle each one.

| Check | Status | When |
| --- | --- | --- |
| Size of the body | `413` | over 64 KiB |
| Allowed source (`Origin`) | `403` | the page is not in `CORS_ORIGINS` |
| Limit per IP | `429` | over 300 requests per minute |
| Limit per session | `429` | over 20 requests per minute |
| Validity of the request | `422` | an empty question, too long (over 1000), an invalid session |
| Limit on calls to the model | `503` / an `error` event | the daily or hourly limit is used up |
| Search is unavailable | an `error` event | Qdrant is down |

The limit per session is measured by `session_id`, and if there is none, by the IP address. It is described in detail on the pages about [rate limiting](../backend/security/rate-limiting.md) and [access and sessions](../backend/api/access-and-sessions.md).

{% hint style="info" %}
The size check (`413`) lives in `main.py`. The production Space starts `app.py`, which does not have it (see [Production, Docker and Nginx](../deployment/production-docker-nginx.md)).
{% endhint %}

## 4. What the widget does with the status

**What it is.** After the response arrives, but before it starts reading the body, the widget looks at the status. The code is short and worth reading in full:

```ts
try {
  response = await fetch(...);
} catch {
  throw new Error("Could not connect to the backend. Start the API at http://127.0.0.1:8000 and open the page through http (not file://).");
}

if (response.status === 429) throw new Error(COPY.rateLimit);
if (response.status === 403) throw new Error(COPY.forbidden);

if (!response.ok || !response.body) {
  let detail: string = response.status === 503 ? COPY.busy : COPY.error;
  try {
    const payload = (await response.json()) as { detail?: string | { msg?: string }[] };
    if (typeof payload.detail === "string" && payload.detail) {
      detail = payload.detail;
    } else if (Array.isArray(payload.detail) && payload.detail[0]?.msg) {
      detail = String(payload.detail[0].msg);
    }
  } catch {
    // ignore parse errors
  }
  throw new Error(detail);
}
```

**How it works.** The decision flow:

```mermaid
flowchart TD
    A["fetch(...)"] -->|"throws"| N["Could not connect to the backend"]
    A --> S{"status"}
    S -->|"429"| R["COPY.rateLimit (fixed text)"]
    S -->|"403"| F["COPY.forbidden (fixed text)"]
    S -->|"not ok"| D{"readable detail?"}
    D -->|"yes"| M["the detail from the server"]
    D -->|"no, 503"| B["COPY.busy"]
    D -->|"no, other"| E["COPY.error"]
    S -->|"ok"| ST["read the stream"]
```

What the student sees in each case:

| Situation | Message the student sees |
| --- | --- |
| The connection fails completely (`fetch` throws) | "Could not connect to the backend…" |
| `429` | "Too many requests. Please wait a moment…" (a fixed text from `COPY`) |
| `403` | "The assistant works only on the UGD page." |
| `503` with a message from the server | the message from the server (for example about a used-up limit) |
| `503` without a readable message | "The service is temporarily overloaded…" |
| `422` | the first message from the list of errors (standard, in English) |
| `413` | the `detail` from the server if it sends one, otherwise the general error |
| other errors | the message from `detail`, or "An error occurred…" |

There is an order in the code that is not obvious. For `429` and `403` the message is always the fixed one from `COPY`, and whatever the server says is ignored. For all other errors, the body is read first, and if the server sent `detail` as text, it takes precedence over the ready-made messages. That is why `COPY.busy` is used only when the body cannot be read.

{% hint style="warning" %}
**Watch out: `200` can still hide an error.** The server can answer with status `200` and still have an error. That happens when the stream has already started, so the status can no longer change. Then the error arrives as an `error` event (see section 5.2).
{% endhint %}

## 5. Reading the stream

### 5.1 The loop and the buffer

**What it is.** When the status is fine, the widget reads the body piece by piece. All the logic is in a loop that collects text into a buffer and splits it on `\n\n` (a blank line, which ends one event):

```ts
const reader = response.body.getReader();
const decoder = new TextDecoder();
let buffer = "";

for (;;) {
  const { done, value } = await reader.read();
  if (done) break;
  buffer += decoder.decode(value, { stream: true });
  const parts = buffer.split("\n\n");
  buffer = parts.pop() ?? "";
  for (const part of parts) applyEvent(part);
}
if (buffer.trim()) applyEvent(buffer);
```

**How it works.** The pieces from the network do not match the events. One network piece can contain half an event, or three events at once. So everything is collected into the buffer, only complete events are processed, and the unfinished remainder waits for the next round. An illustration:

| Network piece | Buffer after splitting | Events processed |
|---|---|---|
| `data: {"type":"sources",…}\n\ndata: {"type":"tok` | `data: {"type":"tok` | the `sources` event |
| `en","token":"Hel"}\n\ndata: {"type":"token","token":"lo"}\n\n` | (empty) | two `token` events |
| `data: {"type":"done"}` (no blank line yet) | `data: {"type":"done"}` | none yet |
| the stream ends | processed after the loop (`if (buffer.trim())`) | the `done` event |

Why `{ stream: true }` matters, and what one event looks like, is explained on [Streaming the answer](streaming.md).

### 5.2 The events

**What it is.** `applyEvent` removes the `data:` prefix, reads the JSON (a broken line is silently ignored) and decides by `type`:

| `type` | What the widget does |
| --- | --- |
| `sources` | cleans the sources with `normalizeSources` (at most 3, only links to `ugd.edu.mk`) and remembers them until the end |
| `token` | adds the word to `full` and shows the text (through `scrubLeakedAnswer`) |
| `redact` | replaces the whole text with the message from the server and deletes the sources |
| `error` | remembers the message, but uses it only if not a single token has arrived |
| `done` | does nothing special; the end of the stream is seen by the reader |

The session identifier can arrive in any event, and it is always checked with `isSessionId` before it is accepted. In practice it arrives in the first one (`sources`).

### 5.3 Errors after the start

This means one practical thing for errors: if the answer has already started to be written and an `error` then arrives, the widget ignores it and shows what it has. The error is shown only if there is no text:

```ts
if (!full) {
  throw new Error(streamError || COPY.error);
}
return { sessionId: receivedSession, sources };
```

| Situation | What the student sees |
|---|---|
| tokens arrived, then an `error` | the text that already arrived, no error message |
| an `error` before any token | the error message (from the event, or `COPY.error`) |
| the stream ended with no text and no `error` | the general error `COPY.error` |

## 6. What the function returns

**What it is.** At the end, `streamBackend` returns a simple object: `{ sessionId, sources }`.

**How it works.** The text of the answer is not returned, because it is already shown through `onUpdate` while it was arriving. `sessionId` is the latest identifier, and `sources` is the cleaned list. The caller (the `submit` handler, see [Conversation logic](conversation-logic.md)) stores them and shows them.

### The function in order

Putting the pieces together, `streamBackend` does exactly this, in this order:

| # | Step | Section |
|---|---|---|
| 1 | build the body from `question` and, if present, `session_id` | [2](#2-the-request) |
| 2 | `fetch` to `${apiBase}/chat/stream`; a thrown error means "no connection" | [2](#2-the-request), [4](#4-what-the-widget-does-with-the-status) |
| 3 | `429` and `403` become fixed messages | [4](#4-what-the-widget-does-with-the-status) |
| 4 | any other not-ok status becomes the server's `detail`, or a general message | [4](#4-what-the-widget-does-with-the-status) |
| 5 | read the stream into a buffer and process complete events | [5.1](#51-the-loop-and-the-buffer) |
| 6 | apply each event: `sources`, `token`, `redact`, `error`, `done` | [5.2](#52-the-events) |
| 7 | if no text arrived, throw the stored error | [5.3](#53-errors-after-the-start) |
| 8 | return `{ sessionId, sources }` | [6](#6-what-the-function-returns) |

## 7. A worked example, from start to end

**The situation.** A student on `www.ugd.edu.mk` asks "When is the exam registration deadline?" It is the first question of the conversation.

**1. The request** (what the widget sends; the browser adds `Origin: https://www.ugd.edu.mk`):

```http
POST /chat/stream HTTP/1.1
Content-Type: application/json
Origin: https://www.ugd.edu.mk

{"question": "When is the exam registration deadline?"}
```

There is no `session_id`, because there is no session yet.

**2. The response** (the status is `200`, and then events arrive one by one; the field names other than `type` and `token` are illustrative, the exact ones are on the [API page](../backend/api/chat-stream.md)):

```text
data: {"type":"sources","session_id":"<new id>","sources":[{"title":"Study Regulations","url":"https://www.ugd.edu.mk/…","article_no":"Article 12"}]}

data: {"type":"token","token":"The "}

data: {"type":"token","token":"deadline "}

data: {"type":"token","token":"is …"}

data: {"type":"done"}
```

**3. What the student sees, and what the widget does.**

| Moment | The widget | The student sees |
|---|---|---|
| before the first event | shows the typing indicator | three blinking dots |
| `sources` event | cleans the sources, saves the session id | nothing new yet |
| `token` events | `full` grows, text goes through `scrubLeakedAnswer` | the answer appears word by word |
| `done` | the reader ends | the answer is complete |
| after the loop | returns `{ sessionId, sources }` | the sources appear under the answer |

**4. The next question.** The widget now has the session identifier, so the next request includes `"session_id": "<new id>"`, and the server continues the same conversation.

## 8. How to watch the call

**In the browser.**

1. Open Developer Tools and the "Network" tab.
2. Send a question in the widget.
3. Find the request `chat/stream`.
4. In the "Response" or "EventStream" tab, the events appear one by one, in the order `sources`, `token`…, `done`.

**Without the widget, with `curl`:**

```bash
curl -N -X POST http://127.0.0.1:8000/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_KEY" \
  -d '{"question": "When is the exam registration deadline?"}'
```

`-N` turns off buffering. The field is called `question`, not `message`.

## 9. Diagnosing a problem, step by step

When the widget does not answer, go through the layers from the outside in. Each step tells you which layer is at fault.

| # | Check | How | If it fails |
|---|---|---|---|
| 1 | Is the backend running? | `curl -i http://<backend>/ready` (on a local `main.py`) | start the backend |
| 2 | Is the address right? | look at `data-api-url` and the request URL in the "Network" tab | fix the attribute; it must start with `https://` |
| 3 | Does the preflight pass? | see the command below | add the site to `CORS_ORIGINS` (and to `allow_origins` in `app.py` on the Space) |
| 4 | Is the `Origin` accepted? | see the command below | `403` means the site is not allowed |
| 5 | Is a limit reached? | repeat the request after a minute | `429` means the limit per session or IP |
| 6 | Does the stream arrive piece by piece? | `curl -N …` | if it arrives at once, an intermediary buffers it (nginx) |

**Check the preflight (step 3):**

```bash
curl -i -X OPTIONS https://<backend>/chat/stream \
  -H "Origin: https://www.ugd.edu.mk" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type"
```

A healthy answer includes an `access-control-allow-origin` header with the site's address. If the header is missing, the site is not in the allowed list.

**Check that the `Origin` is accepted (step 4):**

```bash
curl -i -X POST https://<backend>/chat/stream \
  -H "Content-Type: application/json" \
  -H "Origin: https://www.ugd.edu.mk" \
  -d '{"question": "Hello"}'
```

`200` means the site is accepted. The same call with `-H "Origin: https://evil.example"` and no key must give `403`.

### Who is responsible

| Symptom | Layer | Who fixes it |
|---|---|---|
| "Could not connect…" | network, address or server not running | whoever runs the backend, or the person embedding the widget |
| a "CORS" error in the console | server configuration | the operator (`CORS_ORIGINS`) |
| `403` message | the site is not allowed | the operator |
| `429` message | rate limit | nobody: wait; the operator may change limits |
| `503` message | the budget for the model, or overload | the operator |
| a wrong or empty answer | search and generation | the backend team, not the widget |

## 10. Typical problems

| Symptom | Most likely cause |
| --- | --- |
| "Could not connect…" | the backend is not running; a wrong address in `data-api-url`; the page is opened through `file://`; or an https page calls an http address (the browser blocks it) |
| A "CORS" error in the console | the address of the page is not in `CORS_ORIGINS` |
| "The assistant works only on the UGD page" | `403`: an unknown page, or `CORS_ORIGINS` is not set |
| "Too many requests" | the limit per session or IP was exceeded |
| The answer arrives all at once at the end | an intermediary buffers the stream (most often nginx, see `X-Accel-Buffering`) |
| An English message, "String should have at most 1000 characters" | a question over 1000 characters |

## 11. Known limitations

| Limitation | What it means | Possible fix (a proposal, not in the code now) |
|---|---|---|
| `422` errors are in English | when a question is over 1000 characters, the server validates the request with Pydantic, whose message is standard and in English; the widget shows it as it is | stop at 1000 characters (`MAX_MESSAGE_LENGTH = 1000` in `ugdAgent.ts`), or map `422` to its own message |
| The "no connection" message is written for a programmer | it mentions `http://127.0.0.1:8000` and `file://`, which helps in development but confuses a student in production | simplify it before release |
| No timeout | the request has no `AbortController`, so if the server does not answer, the widget waits (see "Limitations" in [Conversation logic](conversation-logic.md)) | add a timeout on the first byte |
| No retry | if the request fails, the student must send it again | none intended |

The "no retry" decision is deliberate. Automatically repeating a request that spends a call to the model could double the cost.

Two small sketches of the proposals (not in the code now):

```ts
// 1. map 422 to a friendly message
if (response.status === 422) throw new Error(COPY.tooLong);   // COPY.tooLong would be a new text

// 2. a timeout while waiting for the first byte
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 60_000);
response = await fetch(url, { method: "POST", headers, body, signal: controller.signal });
clearTimeout(timer);
```

## 12. Frequently asked questions

**Why does the widget not send the previous messages?** The server keeps the history under the session (the last six exchanges). Sending it again would make requests bigger and let a client fake the history.

**Why is there no API key in the widget?** Anything in the widget code is public. A key there protects nothing, so the server checks the `Origin` (which the browser sets) and the rate limits instead.

**Why does `429` ignore the server's message?** So the student always sees the same, friendly text, and so a server message cannot be mistaken for a different kind of error.

**Can the widget retry by itself?** No, on purpose. A repeated request would spend another call to the model.

**Why can an error arrive with status `200`?** Because the stream already started, and the status cannot change after that. The error arrives as an `error` event.

## 13. Where to make a change

| I want to change… | Where |
|---|---|
| the backend address for a site | `data-api-url` on the script tag |
| the default address | `config.ts` |
| the texts for `429`, `403`, `503` and the general error | `COPY` in `ugdAgent.ts` |
| how an event type is handled | `applyEvent` in `ugdAgent.ts` |
| the maximum number of sources | `MAX_SOURCES` |
| which sites may use the widget | `CORS_ORIGINS` on the server (and `allow_origins` in `app.py` on the Space) |

**Checklist before changing the communication.**

- [ ] The address is written with `https://` and goes through `sanitizeHttpUrl`.
- [ ] No API key or secret was added to the widget.
- [ ] A new status or event type has a defined message or behaviour.
- [ ] The session identifier is still checked with `isSessionId` before use.
- [ ] I tested a normal answer, a `429`, a `403`, and a stream that fails after the first token.
- [ ] The change works behind nginx too (no stream buffering).

Next: [Interface and accessibility](interface.md).