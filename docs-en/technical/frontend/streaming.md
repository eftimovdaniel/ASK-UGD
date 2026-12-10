---
description: "Streaming the answer: how text travels from the model to the screen word by word, the SSE format in detail, the server and widget code, the order of events with a full worked example, the double cleaning (redact), what happens on errors, how to test and debug it, and its limitations."
---

# Streaming the answer

[← Back to Frontend](frontend.md)

A language model does not write the answer at once. It builds it word by word, and a whole answer often takes several seconds. If the widget waited for it to finish, the student would see only three blinking dots, and even after five or six seconds they could not tell whether anything is happening or whether the page has frozen. That is why AskUGD uses streaming: every piece of text is sent and shown as soon as it is ready, and the student can start reading the first sentence while the model is still writing the last one.

This page follows that path from start to end: first on the server, then on the network, then in the widget. It shows the exact format of the data, the code on both sides, the order in which things happen, what the student sees at each moment, and where each error that can appear is hiding. How the stream is read is also touched on [Communication with the backend](backend-communication.md), and the server side of the endpoint is described on [POST /chat/stream](../backend/api/chat-stream.md). Here the two are joined into one story.

> Related: [Frontend](frontend.md) · [Communication with the backend](backend-communication.md) · [Conversation logic](conversation-logic.md) · [Client security](client-security.md) · [Prompt injection](../backend/security/prompt-injection.md) · [Interface and accessibility](interface.md)

## At a glance

| Question | Short answer | Section |
|---|---|---|
| Why stream at all? | the student sees the answer grow instead of waiting several seconds | intro |
| Which format? | SSE: lines of text, each event ends with a blank line | [2](#2-why-sse-and-not-something-else), [3](#3-the-sse-format-in-detail) |
| Why not `EventSource`? | it can send only `GET`, and the question is a `POST` with JSON | [2](#2-why-sse-and-not-something-else) |
| Who produces the pieces? | `stream_generate` in `generator.py`, a Python generator | [4.1](#41-the-model-returns-word-by-word) |
| In which order do events come? | `sources`, then `token`s, then maybe `redact`, then `done` | [4.3](#43-the-order-of-events) |
| Which headers keep it alive? | `text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no` | [4.5](#45-headers-that-keep-the-stream-alive) |
| How does the widget read it? | `fetch`, `getReader`, a buffer split on a blank line | [5.2](#52-reading-in-a-loop) |
| What if the answer leaks instructions? | two layers: `scrubLeakedAnswer` in the widget, `redact` from the server | [7](#7-the-double-cleaning-redact) |
| What if something fails? | depends on the moment: a status, an `error` event, or a cut connection | [8](#8-when-something-goes-wrong) |
| How do I test it? | six manual tests, `curl -N`, DevTools | [9](#9-how-to-test-and-debug-it) |
| What is missing? | no stop button, no keep-alive line, no automatic retry | [10](#10-limitations-and-proposals) |

## 1. The path of one word

**What it is.** The shortest possible description of streaming is a chain of small hand-overs. Each link in the chain passes the new piece of text to the next one as soon as it receives it, without waiting for the rest.

```mermaid
sequenceDiagram
    participant M as Model
    participant G as stream_generate
    participant C as chat.py
    participant N as Network (and nginx)
    participant W as Widget
    participant S as Screen
    M->>G: a new piece (delta)
    G->>C: yield delta
    C->>N: data: {"type":"token","token":"…"} + blank line
    N->>W: a chunk of the response body
    W->>W: buffer, split on a blank line, parse JSON
    W->>W: full += token
    W->>S: redraw the whole text (renderMarkdown)
```

**How it works.**

1. The model creates the word, and the model client (`stream_generate`) hands it over with `yield`.
2. `chat.py` packs it into one line that starts with `data:` (the SSE format) and sends it.
3. The network (and nginx, if it stands in front) passes it on, without collecting it.
4. The browser receives it as a small piece of the response body.
5. The widget splits the received text into events, reads the JSON, and adds the word to the whole text.
6. The whole text is drawn again, so the word appears on the screen.

**Watch out.** The chain is only as fast as its slowest link. If any link in the middle collects the pieces into a bigger block (most often a proxy), the student sees the answer all at once, at the end, and streaming exists only on paper. That is why section [4.5](#45-headers-that-keep-the-stream-alive) is about one single header.

### 1.1 What the student sees, moment by moment

The times below are illustrative, to show the order, not measurements. Real values depend on the model, the load, and the network.

| Moment | What happens | What the student sees |
|---|---|---|
| 0.0 s | the student presses Send, the widget sends the request | their message appears, and the "The assistant is typing" indicator |
| 0.0–1.0 s | the server checks the request and searches the documents | the typing indicator (nothing else is possible yet) |
| about 1.0 s | the `sources` event arrives | still the indicator (the sources are kept for later) |
| about 1.5 s | the first `token` arrives | the indicator is replaced by the first words |
| 1.5–6 s | many `token` events arrive | the text grows word by word |
| about 6 s | the `done` event, the stream closes | the answer is complete, the sources appear under it, the input is enabled again |

The most important difference is the time to the **first word**. Without streaming the student waits for the whole answer (here about 6 seconds). With streaming they see the first word after about 1.5 seconds, and for the rest of the time they are already reading.

## 2. Why SSE and not something else

**What it is.** SSE (Server-Sent Events) is a simple format: the server keeps one connection open and sends lines of text over it, and each event ends with a blank line.

**How it works.** There are other well-known ways to do this, but this one is the simplest and enough, because the communication flows in one direction only (from the server to the student) and it needs no new libraries on either side.

| Option | Why not (or why yes) |
|---|---|
| SSE | one direction, plain text, works through ordinary HTTP, no new libraries: **chosen** |
| WebSocket | two directions, more to set up and keep alive, a new protocol to protect and to proxy; not needed here |
| Polling (asking again and again) | many requests, delayed words, more load on the server |
| Waiting for the whole answer | the simplest, but the student waits several seconds looking at a blank indicator |

**Why `fetch` and not `EventSource`.** The widget does not use the browser's built-in `EventSource`. The reason is that `EventSource` can send only `GET` requests, while the question is sent as a `POST` with JSON in the body (a question in a URL would end up in logs and would be limited in length). With `fetch`, the body of the response can be read piece by piece, which is all that is needed. The price is that the widget does the work that `EventSource` would otherwise do: cutting the text into events and reading them. That is the buffer in section [5.2](#52-reading-in-a-loop).

**Watch out.** `EventSource` reconnects by itself when the connection breaks. A `fetch` loop does not. If the connection breaks, the widget does not try again by itself (see [10](#10-limitations-and-proposals)).

## 3. The SSE format in detail

**What it is.** An SSE event is one or more lines of text that end with an empty line. In AskUGD every event has exactly one line, `data:` followed by JSON.

Here is what one event really looks like on the network, with the invisible characters written out (`⏎` is a new line):

```text
data: {"type": "token", "token": " deadline"}⏎
⏎
```

The first `⏎` ends the line with the data. The second `⏎`, the empty line, ends the event. For the reader, that empty line is the only sign that an event is complete.

**How it works.** The widget therefore needs to know only three rules:

| Rule | Meaning |
|---|---|
| an event is everything up to the next blank line (`\n\n`) | the reader cuts the text exactly there |
| the part after `data:` is JSON | each complete event is parsed on its own |
| the field `type` says what the event is | the widget decides by it what to do |

Here are the five kinds of event with the whole JSON (the values are illustrative):

```text
data: {"type": "sources", "sources": [{"title": "Exam rules", "url": "https://www.ugd.edu.mk/…"}], "session_id": "<nonce>-<sig>"}

data: {"type": "token", "token": "The"}

data: {"type": "redact", "message": "I cannot help with that."}

data: {"type": "error", "message": "Something went wrong. Please try again."}

data: {"type": "done"}
```

**Watch out.**

- If the server forgets the second new line, the widget never finds the end of the event, and the event stays in the buffer until the stream closes. The student would see nothing until the very end.
- A line that is not valid JSON is skipped by the widget, so one broken line does not destroy the whole answer. This is a deliberate choice, but it also hides server bugs: if events seem to "disappear", look at the raw response (section [9](#9-how-to-test-and-debug-it)).

## 4. The server

### 4.1 The model returns word by word

**What it is.** In `generator.py`, the call to the model has `stream=True`. Then the model does not return a whole answer, but a stream of small pieces, and each carries only what is new (`delta`). The function is a Python generator: with `yield` it hands each new piece to whoever called it, and continues from the same place when it is called again.

```python
def stream_generate(prashanje, parchinja, istorija=None):
    consume_llm()                                   # counted in the limit of calls
    strim = get_llm_client().chat.completions.create(
        model=settings.llm_model,
        messages=_build_messages(prashanje, parchinja, istorija or []),
        temperature=settings.llm_temperature,
        max_tokens=settings.max_answer_tokens,
        stream=True,                                # return piece by piece
        **llm_extra(),
    )
    for delce in strim:
        delta = delce.choices[0].delta.content if delce.choices else None
        if delta:
            yield delta                             # send the new text at once
```

**How it works.** The first line, `consume_llm()`, counts the call in the daily and hourly limit of the model (when the limit is used up, the call fails and the student gets a message, see section [8](#8-when-something-goes-wrong)). Then the request to the model is created, with the question, the retrieved passages, and the history. The loop reads the stream in pieces. Some pieces from the model are empty (for example when only an end marker arrives), so `if delta` skips them.

The variable names in this part of the code are transliterated Macedonian words. This table explains them:

| Name in the code | Meaning |
|---|---|
| `prashanje` | the question |
| `parchinja` | the retrieved passages (chunks) |
| `istorija` | the conversation history |
| `strim` | the stream returned by the model |
| `delce` | one piece of that stream |
| `delta` | the new text in that piece |

**Watch out.** `max_tokens=settings.max_answer_tokens` is a hard ceiling. If the model reaches it in the middle of a sentence, the stream simply ends and the answer stays cut. The widget cannot tell the difference between a finished and a cut answer (see [10](#10-limitations-and-proposals)).

### 4.2 Packing into SSE

**What it is.** Every piece is packed into one line by a helper function. The format is strict: `data:`, then JSON, then two new lines.

```python
def _sse(podatoci: dict) -> str:
    return f"data: {json.dumps(podatoci, ensure_ascii=False)}\n\n"
```

**How it works.** `ensure_ascii=False` matters for Macedonian. Without it, every Cyrillic letter would be sent as an escape sequence of the form `\uXXXX` (six characters instead of one letter), which makes the stream much longer and harder to read in the debugger, with no benefit. With it, the text travels as it is, in UTF-8.

**Watch out.** UTF-8 is also the reason for the careful decoding in the widget: a Cyrillic letter takes two bytes, and the network can split those two bytes between two chunks (see [5.3](#53-a-worked-example-of-the-buffer)).

### 4.3 The order of events

**What it is.** The whole answer is one generator, `stream()`, inside `chat_stream`. The order is always the same: first the sources, then the tokens, then, if needed, `redact`, and at the end `done`.

```python
def stream():
    try:
        planiran = plan(turn)                       # intent, cache or search
    except RetrievalUnavailable:
        yield _sse({"type": "error", "message": GENERIC_ERROR})
        return
    except LlmBudgetExceeded:
        yield _sse({"type": "error", "message": BUDGET_MSG})
        return

    if isinstance(planiran, Ready):                 # a ready answer: greeting, cache...
        gotov = commit(turn, planiran.answer, planiran.sources, cacheable=planiran.cacheable)
        yield _sse({"type": "sources", "sources": gotov.sources, "session_id": turn.session_id})
        yield _sse({"type": "token", "token": gotov.answer})   # one "token" with the whole message
        yield _sse({"type": "done"})
        return

    yield _sse({"type": "sources", "sources": planiran.sources, "session_id": turn.session_id})
    delovi: list[str] = []
    for token in stream_generate(turn.prashanje, planiran.parchinja, turn.istorija):
        delovi.append(token)
        yield _sse({"type": "token", "token": token})
    gotov = commit(turn, "".join(delovi), planiran.sources, cacheable=True)
    if gotov.scrubbed:
        yield _sse({"type": "redact", "message": gotov.answer})
    yield _sse({"type": "done"})
```

**How it works.** There are three possible roads through this function:

| Road | When | Events, in order |
|---|---|---|
| A failure at the start | search is unavailable, or the model limit is used up | `error` |
| A ready answer | a greeting, a refusal, or an answer found in the cache | `sources`, one `token` with the whole text, `done` |
| A real streamed answer | a normal question | `sources`, many `token`s, maybe `redact`, `done` |

And these are the events themselves:

| Event | When | Carries |
|---|---|---|
| `sources` | first | the list of sources and the `session_id` |
| `token` | many times | one piece of text |
| `redact` | only if the finished answer had to be replaced | the refusal message |
| `done` | last | nothing |
| `error` | instead of the rest, when the start fails | a message |

**Watch out.** A few things are worth noticing:

- **Searching comes first.** The search (`plan`) runs before the first event is sent, so at exactly that moment the student sees the "The assistant is typing" indicator. Only after the documents are found do the sources arrive, and right after them the text.
- **Sources go first**, before the text, so the widget can have them ready, even though it shows them only at the end.
- **A ready answer is a stream of one piece.** When the answer is ready in advance (a greeting, a refusal, the cache), there is nothing to stream, so the whole answer goes as one single `token`. For the widget that is the same as real streaming of one piece, so it needs no special path.
- **`commit` runs after the whole text.** It cleans and stores the history and the cache. It follows from the code that if the connection breaks in the middle, `commit` does not run, so that half-message enters neither the history nor the cache.
- **The `session_id` travels with the sources.** It is the first event, so the widget remembers the session before the text even starts (see [Conversation logic](conversation-logic.md)).

### 4.4 What `commit` does and when

`commit` is the last step of every answer. It is worth knowing exactly when it runs, because it decides what stays in the memory of the conversation.

| Situation | Does `commit` run? | Effect |
|---|---|---|
| The stream finishes normally | yes, after the last token | the answer is cleaned, stored in the history, and (if allowed) in the cache |
| The answer had a leak | yes, after the last token | the stored answer is the clean replacement, and `redact` is sent |
| A ready answer (greeting, cache) | yes, before the events are sent | the same, only earlier |
| The connection breaks halfway | no | nothing is stored: neither the history nor the cache |
| The search or the limit fails at the start | no | nothing is stored |

That is why a student who loses the connection and asks the same question again does not get a half-answer from the cache.

### 4.5 Headers that keep the stream alive

**What it is.** The answer is sent as a `StreamingResponse` with a few important headers:

```python
return StreamingResponse(
    stream(),
    media_type="text/event-stream",
    headers={
        "Cache-Control": "no-cache",
        "X-Accel-Buffering": "no",     # nginx must not buffer the SSE
    },
)
```

| Header | What it does |
|---|---|
| `text/event-stream` | tells the browser this is a stream of events |
| `Cache-Control: no-cache` | does not let an intermediary remember the response |
| `X-Accel-Buffering: no` | tells nginx not to buffer the response |

**How it works.** `X-Accel-Buffering: no` is the most important. nginx, which stands in front of the server in production, by default collects everything until it becomes a big block, and only then sends it. That would destroy the streaming, because the student would get the whole answer at once, at the end. With this header, nginx passes each piece on immediately.

{% hint style="warning" %}
**Watch out.** If streaming works locally but in production the answer appears all at once, check this first. The symptom is exactly that: the same code, a perfect stream on `127.0.0.1`, and a "dead" typing indicator followed by a full answer behind nginx.
{% endhint %}

{% hint style="info" %}
On the production Hugging Face Space, the Gradio page must not run with server-side rendering for the chat route: `GRADIO_SSR_MODE` has to be off, otherwise `/chat/stream` returns `405` (see [Production, Docker and Nginx](../deployment/production-docker-nginx.md)).
{% endhint %}

## 5. The widget

### 5.1 Sending the request

The widget sends an ordinary `fetch` request with the question in a JSON body (the details, the headers, and the CORS rules are on [Communication with the backend](backend-communication.md)). The difference from a normal request is only in what happens with the answer: instead of waiting for `response.json()`, the widget takes the **reader** of the body, which hands over the data piece by piece.

### 5.2 Reading in a loop

**What it is.** The loop calls `reader.read()` again and again. Every call returns the next piece of bytes, or a sign that the stream has ended:

```ts
const reader = response.body.getReader();
const decoder = new TextDecoder();
let buffer = "";

for (;;) {
  const { done, value } = await reader.read();
  if (done) break;
  buffer += decoder.decode(value, { stream: true });
  const parts = buffer.split("\n\n");
  buffer = parts.pop() ?? "";          // the unfinished part waits
  for (const part of parts) applyEvent(part);
}
if (buffer.trim()) applyEvent(buffer);
```

**How it works.** The pieces from the network do not line up with the events. One piece can hold two and a half events, or only half of one. So everything that arrives is collected into `buffer`, split on `\n\n` (the end of an event), only the complete parts are processed, and the last, possibly unfinished one, goes back into the buffer for the next round.

| Step | What it does |
|---|---|
| `reader.read()` | waits for the next chunk of bytes |
| `decoder.decode(value, { stream: true })` | turns bytes into text, keeping an unfinished character for the next chunk |
| `buffer.split("\n\n")` | cuts the text at the ends of events |
| `parts.pop()` | takes the last, maybe incomplete part back into the buffer |
| `applyEvent(part)` | processes each complete event |
| `if (buffer.trim())` | after the loop, processes any remainder |

**Watch out.** The `await` inside the loop is what keeps the page responsive: while the widget waits for the next chunk, the browser is free to draw and to react to clicks.

### 5.3 A worked example of the buffer

Here is how the loop behaves when the network delivers the same three events in awkward pieces. The stream contains these events:

```text
data: {"type": "token", "token": "The"}⏎⏎data: {"type": "token", "token": " exam"}⏎⏎data: {"type": "done"}⏎⏎
```

Imagine the network cuts it into three chunks in the worst possible places:

| Round | New chunk | `buffer` after adding | After `split("\n\n")`, complete parts | `buffer` after `pop()` |
|---|---|---|---|---|
| 1 | `data: {"type": "token", "token": "The"}⏎⏎data: {"ty` | the same text | one: the `The` event | `data: {"ty` |
| 2 | `pe": "token", "token": " exam"}⏎` | `data: {"type": "token", "token": " exam"}⏎` | none (no `\n\n` yet) | the same text, waiting |
| 3 | `⏎data: {"type": "done"}⏎⏎` | the previous text plus this chunk | two: the `exam` event and the `done` event | empty |

Notice round 2: the event is complete as text, but its blank line has not arrived yet, so the widget correctly waits. In round 3 the missing `⏎` arrives, and the event can finally be processed.

**A Cyrillic letter cut in two.** The same thing can happen inside a single character. The letter «д» is two bytes in UTF-8, and a chunk may end after the first byte. Without `{ stream: true }`, the decoder would turn that half-letter into a replacement character (�) and the second half into another one, and the student would see broken text. With `{ stream: true }`, the decoder keeps the first byte and waits for the second one in the next chunk.

### 5.4 Handling one event

**What it is.** For every complete event, `applyEvent` removes the prefix `data:`, reads the JSON, and decides by `type` what to do. An event that is not valid JSON is silently ignored.

```ts
if (evt.type === "sources") {
  sources = normalizeSources(evt.sources);
} else if (evt.type === "redact" && evt.message) {
  full = evt.message;          // the whole answer is replaced
  sources = [];                // and the sources are deleted
  onUpdate(full);
} else if (evt.type === "token" && evt.token) {
  full += evt.token;
  onUpdate(scrubLeakedAnswer(full));
} else if (evt.type === "error") {
  streamError = evt.message || COPY.error;
}
```

**How it works.**

| `type` | What the widget does |
|---|---|
| `sources` | cleans the list with `normalizeSources` (see [Client security](client-security.md)) |
| `redact` | replaces the whole text with the message, deletes the sources, and updates the screen |
| `token` | adds the piece to `full`, and shows the text after the leak check |
| `error` | remembers the message (used only if no text arrived, see section [8](#8-when-something-goes-wrong)) |
| `done` | not handled specially |
| anything else | ignored, so a newer server can add event types without breaking an older widget |

**Watch out.** The `done` event is not handled specially. The widget does not need it, because the end of the stream is already seen as `done: true` from the reader. `done` exists more as a clear sign for other clients, for example `curl`.

### 5.5 Drawing the text

**What it is.** Every time a word arrives, `onUpdate` draws the **whole** text up to that moment. The first time it replaces the "The assistant is typing" indicator with the real message, and after that it only changes its content:

```ts
(fullText) => {
  if (!mounted) {
    typingRow.remove();               // the indicator disappears
    messagesEl.appendChild(botRow);   // the message appears
    mounted = true;
  }
  botEl.innerHTML = renderMarkdown(fullText);
  scrollToBottom(messagesEl);
}
```

**How it works.** On every word the text is turned from Markdown into HTML from the beginning. For an answer of a few hundred words this is imperceptibly fast, and it has an advantage: the formatting is always correct. When `**bold**` is being assembled halfway, the opening stars are shown as plain text for a moment and the whole word becomes bold when the closing stars arrive. The widget never has to remember "I am inside a bold part".

**Watch out.**

- `renderMarkdown` escapes `&`, `<`, and `>` **first**, and only then adds its own tags, so text coming from the model can never become HTML (see [Client security](client-security.md)).
- The sources appear only after the streaming ends and the function `streamBackend` returns its result. Then the list is added under the answer (see [Conversation logic](conversation-logic.md)).
- `scrollToBottom` runs on every word. If the student scrolls up to read, the next word pulls them down again. This is a known limitation of the simple approach (see [10](#10-limitations-and-proposals)).

## 6. A complete worked example

Take one real question and follow every event. The student asks: "When is the exam registration deadline?"

**What the server sends** (illustrative text and sources):

```text
data: {"type": "sources", "sources": [{"title": "Exam registration", "url": "https://www.ugd.edu.mk/…"}], "session_id": "k3x9…-a81f…"}

data: {"type": "token", "token": "The"}

data: {"type": "token", "token": " registration"}

data: {"type": "token", "token": " deadline"}

data: {"type": "token", "token": " is"}

data: {"type": "token", "token": " announced"}

data: {"type": "token", "token": " each"}

data: {"type": "token", "token": " semester."}

data: {"type": "done"}
```

**What the widget keeps after each event:**

| Event | `sources` | `full` | On the screen |
|---|---|---|---|
| (start) | empty | empty | the typing indicator |
| `sources` | one source | empty | still the typing indicator |
| `token` "The" | one source | `The` | the indicator disappears, the message shows "The" |
| `token` " registration" | one source | `The registration` | the message grows |
| … | one source | … | … |
| `token` " semester." | one source | `The registration deadline is announced each semester.` | the whole sentence |
| `done` / the stream closes | one source | the same | the sources appear under the answer, the input is enabled, the focus goes back to the input field |

**What the student never sees.** The `sources` event arrives at the very beginning, but nothing on the screen changes because of it. And `done` changes nothing visible by itself: the end of the stream, which the reader reports, is what unlocks the form.

## 7. The double cleaning (`redact`)

**What it is.** The most interesting part of streaming is the protection against leaking the internal instructions. The text starts being sent before the whole answer is known. If the model "blurts out" the instructions in the middle of an answer, the first pieces have already been sent, and they cannot be taken back.

**How it works.** That is why there are two layers, one that is quick and one that is certain:

| Layer | Where | When | What it does |
|---|---|---|---|
| 1 | the widget | on every token | the whole text so far is checked with `scrubLeakedAnswer`; if a forbidden phrase appears, the screen at once shows a refusal |
| 2 | the server | after the answer is finished | `commit` checks the whole answer; if it was replaced, the server sends a `redact` event with the refusal message |

When `redact` arrives, the widget replaces the whole text and deletes the sources, so that under the refusal no source stays that does not belong to it. The server's history receives only the clean version, so the next question cannot "continue" from the leaked text.

**An example, step by step.** Imagine a trick question makes the model start repeating its instructions:

| Step | What happens | What the student sees |
|---|---|---|
| 1 | the first tokens look normal: "Sure, here is how I…" | normal text growing |
| 2 | a token completes a forbidden phrase, the widget's check `scrubLeakedAnswer(full)` now matches | the screen at once switches to the refusal message |
| 3 | the model keeps writing, and more tokens arrive | the refusal stays (each new check matches again) |
| 4 | the stream ends, `commit` on the server finds the leak and replaces the stored answer | nothing changes yet |
| 5 | the server sends `redact` with the refusal message | the same refusal, and the sources disappear |

**Why both layers.** Layer 1 reacts in the same moment, without waiting for the end, but it knows only a list of fingerprints. Layer 2 sees the whole answer and is the one that decides what is stored. Together they cover both cases: a fast reaction on the screen, and a clean memory on the server.

**Watch out.** The lists of forbidden phrases in the widget (`LEAK_ANSWER`) and on the server have to stay the same, otherwise one layer would let through what the other would block. More about both checks is on [Client security](client-security.md) and [Protection from prompt injection](../backend/security/prompt-injection.md).

## 8. When something goes wrong

Errors appear in three different moments, and each has its own way of being handled.

```mermaid
flowchart TD
    A[The student sends a question] --> B{Does the server accept the request?}
    B -- no --> C["HTTP status 422 / 403 / 429 / 503"]
    B -- yes, status 200 --> D{Does the start work? search and limit}
    D -- no --> E["An error event, then the stream ends"]
    D -- yes --> F[Sources and tokens are streaming]
    F --> G{Does the connection hold?}
    G -- no --> H["The reader throws: the partial answer stays"]
    G -- yes --> I{Was the answer clean?}
    I -- no --> J["A redact event: the refusal replaces the text"]
    I -- yes --> K["done: the answer is complete"]
```

**1. A bad request from the start.** If the request is bad from the beginning (an empty question, or too long), `start_turn` throws an error before the streaming starts, and the client gets an ordinary HTTP status `422`. In the same way, the guard returns `403` or `429` before the generator is reached. The widget reads the status and shows a suitable message (see [Communication with the backend](backend-communication.md)).

**2. A failure at the start of the stream.** If something fails at the beginning of the streaming, in the search or in the call limit, the server has already sent status `200`, so the error is sent as an `error` event. That is unavoidable: once the HTTP status has been sent, it cannot be changed. If no token has arrived until that moment, the widget shows the message from the event as a message from the assistant. If there is already text, the student sees what arrived.

**3. A cut connection.** If the connection breaks halfway, `reader.read()` throws an error. The widget catches it in the `catch` block, but if the message has already started, it does not add a second one, so the student stays with the partial answer. That is a deliberate choice, because a partial answer is better than a vanished one. It happens rarely, most often with a weak internet connection or a restart of the server.

| Moment | What it looks like for the client | What the student sees |
|---|---|---|
| A bad request | status `422`, `403` or `429` | an error message |
| An error before the first token | an `error` event, status `200` | an error message |
| An error after the first token | an `error` event or a cut | the partial answer |
| A leaking answer | a `redact` event | a refusal message |

**Watch out.** In every one of these cases the widget must end in the same state: the typing indicator removed, `busy` set back to `false`, the input enabled. If one road forgot this, the student would be stuck with a locked form. That is why the unlocking is placed in a `finally` block (see [Conversation logic](conversation-logic.md)).

## 9. How to test and debug it

### 9.1 From the terminal

Streaming can also be tried without the widget. With `curl`, the option `-N` turns off buffering, so the events are seen as they arrive:

```bash
curl -N -X POST http://127.0.0.1:8000/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_KEY" \
  -d '{"question": "When is the exam registration deadline?"}'
```

If streaming works, the `data:` lines will appear one by one, not all at once at the end. If they all appear at once, most likely an intermediary (most often nginx) buffers the stream, and the `X-Accel-Buffering` header has to be checked.

{% hint style="info" %}
This command assumes the local server started from `main.py`. On the production Space the address, the key, and the allowed origin are different (see [Production, Docker and Nginx](../deployment/production-docker-nginx.md)).
{% endhint %}

### 9.2 In the browser

1. Open Developer Tools and the "Network" tab.
2. Send a question in the widget and find the request `chat/stream`.
3. In the "EventStream" (or "Response") tab, the events appear one by one: `sources`, then `token`s, then `done`.

### 9.3 What to look for

| You see | It means |
|---|---|
| events appear one by one | streaming works |
| everything appears at once at the end | an intermediary buffers the stream (check `X-Accel-Buffering`) |
| the request ends immediately with a status like `422` | the request was rejected before streaming started |
| `200` with an `error` event as the first event | a failure at the start (search or limit) |
| the request stays "pending" and nothing arrives | the search or the model is slow, or the server is stuck before the first event |
| a status `405` on the Space | `GRADIO_SSR_MODE` is on |
| the text on the screen has strange characters (�) | the decoder is used without `{ stream: true }` |

### 9.4 Symptoms, causes, and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| The answer appears all at once | a proxy buffers the response | send `X-Accel-Buffering: no`, and check the nginx settings for the route |
| The text stops in the middle of a sentence | `max_answer_tokens` was reached, or the connection broke | raise the limit, or check the network and the server logs |
| One word is missing from the answer | an event was not valid JSON and was skipped | look at the raw response; fix the code that builds the event |
| The first event arrives only at the end | the blank line after the event is missing | check that `_sse` ends with `\n\n` |
| The form stays locked after an error | the unlocking is not in `finally` | restore it (see [Conversation logic](conversation-logic.md)) |
| A refusal appears instead of a normal answer | a leak phrase matched | check `LEAK_ANSWER` and the server list; the phrase may be too broad |

### 9.5 Six manual tests

Run these after any change to streaming. Each one has an expected result.

| # | Test | Expected result |
|---|---|---|
| 1 | Ask a normal question in the widget | the indicator appears, then the text grows word by word, then the sources appear under it |
| 2 | Run the `curl -N` command from [9.1](#91-from-the-terminal) | the `data:` lines arrive one by one; the first is `sources`, the last is `done` |
| 3 | Say only "hello" | one short answer; in the stream, a single `token` with the whole greeting |
| 4 | Ask a question that tries to reveal the instructions (see [Prompt injection](../backend/security/prompt-injection.md)) | the answer is replaced with a refusal and no sources stay |
| 5 | Start a question and turn off the network in DevTools while the text is growing | the partial answer stays, the form unlocks, no second message appears |
| 6 | Ask the same normal question twice | both work; the second may come from the cache as a single `token` |

## 10. Limitations and proposals

These are the things that streaming does **not** do today. Everything marked "not in code" is a proposal, not a description of the current behavior.

| Limitation | What happens today | Proposal (not in code) |
|---|---|---|
| No stop button | the student must wait for the answer to finish | keep an `AbortController`, give it to `fetch` as `signal`, and add a "Stop" button that calls `abort()` |
| No automatic retry | a cut connection leaves the partial answer, and the student asks again | on a cut before the first token, retry once after a short pause |
| No keep-alive line | a very long silence (a slow model) may make a proxy close an idle connection | send a comment line (for example `: ping`) every few seconds; the widget already skips lines that are not valid JSON |
| A cut answer looks complete | when `max_answer_tokens` is reached, the answer simply ends | the server could send a `truncated` flag, and the widget could add "…" |
| The scroll jumps | `scrollToBottom` runs on every word, even if the student scrolled up | scroll down only if the student was already near the bottom |
| The whole text is rendered again on every word | cost grows with the length of the answer | for very long answers, render only the last paragraph again |
| `done` is not used by the widget | nothing is lost, but the event carries no information to the widget | keep it for other clients, or use it to confirm that the answer is complete |

## 11. Why it is built this way

| Decision | Reason |
|---|---|
| SSE, not WebSocket | the communication goes in one direction, and plain HTTP is enough |
| `fetch`, not `EventSource` | the question is a `POST` with JSON, which `EventSource` cannot send |
| A hand-written buffer | the network does not respect event borders, so the reader must |
| Redrawing the whole text | the formatting is always correct, and the cost is small for answers of this size |
| A ready answer as one `token` | the widget has a single path for all answers |
| `commit` only after the whole text | a cut connection must not leave half-answers in the history or the cache |
| Two cleaning layers | the widget is fast, the server is certain |
| Ignoring broken events | one bad line must not destroy the whole answer |

## 12. Frequently asked questions

**Why does the whole text get redrawn on every word?** It keeps the Markdown formatting correct at every moment, and for answers of this size it costs almost nothing.

**Why are the sources sent first but shown last?** So the widget has them ready, but the student is not distracted from reading while the answer is still being written.

**Why is a ready answer sent as one `token`?** The widget then needs only one path. A greeting and a real answer are handled the same way.

**Why can an error arrive with status `200`?** Because the stream has already started, and the HTTP status cannot change after it has been sent.

**Is a half-written answer saved in the history?** No. `commit` runs only after the whole text is finished, so a cut connection leaves nothing in the history or the cache.

**Can I use `EventSource` instead?** Not without changing the endpoint. `EventSource` sends only `GET`, so the question would have to be put in the address.

**Why is nothing shown while the search runs?** The first event can only be sent after the documents are found. During that time the typing indicator is the honest answer: the system is working, but there is no text yet.

**Does a longer answer cost more on the screen?** Slightly, because the whole text is rendered again on each word. For the answer sizes AskUGD gives, this is not noticeable.

## 13. Where to make a change

| I want to change… | Where |
|---|---|
| the shape of an event | `_sse` and the `yield _sse(...)` calls in `chat_stream` |
| a new event type | the server (`yield _sse({...})`) and `applyEvent` in the widget |
| the headers of the stream | the `StreamingResponse` in `chat_stream` |
| how the text is drawn | `onUpdate` and `renderMarkdown` in the widget |
| the maximum length of an answer | `max_answer_tokens` in the settings |
| the leak phrases | `LEAK_ANSWER` in the widget, and the same list on the backend |
| the behavior on a cut connection | the `catch` block around the loop in the widget |

**Checklist before changing streaming.**

- [ ] Every event still ends with a blank line (`\n\n`).
- [ ] The decoder is still used with `{ stream: true }`.
- [ ] A new event type is handled in `applyEvent`, and unknown types are still ignored safely.
- [ ] `commit` still runs only after the whole text is finished.
- [ ] `X-Accel-Buffering: no` is still sent, and the result was tested behind nginx.
- [ ] I checked with `curl -N` that the events arrive one by one.
- [ ] The leak phrases are the same on the server and in the widget.
- [ ] After every road (success, `error`, cut connection, `redact`), the form is unlocked again.
- [ ] I ran the six manual tests from [9.5](#95-six-manual-tests).
- [ ] If I changed the API, I updated [POST /chat/stream](../backend/api/chat-stream.md) too.

Next: [Interface and accessibility](interface.md).