---
description: "AskUGD frontend overview: the widget on the UGD page, why it is built the way it is, what it does and remembers, its limits, its files, and where to start."
---

# Frontend

[← Back to Technical documentation](../technical-home.md)

The AskUGD frontend is the chat widget the student sees on the UGD page: a round button at the bottom right, a chat window, answers that appear word by word, and sources below them. It is deliberately small: it takes the question, sends it, and shows what comes back, safely. It does not search documents, generate text or decide what a correct answer is. The backend does that.

> Related: [Structure and modules](widget-structure.md) · [Embedding and release](embedding.md) · [Client security](client-security.md) · [Backend](../backend/backend.md)

## At a glance

| Question | Short answer | Section |
|---|---|---|
| What is it? | a chat widget embedded in the UGD page | [1](#1-why-it-is-built-this-way) |
| Built with | plain TypeScript, packed by esbuild into `dist/custom.js` | [1](#1-why-it-is-built-this-way) |
| How is it embedded? | one `<script>` tag with `data-api-url` | [1](#1-why-it-is-built-this-way) |
| What does it do? | opens, asks, sends, streams, shows sources | [2](#2-what-the-widget-does) |
| What does it send? | `POST /chat/stream` with `question` and `session_id` | [3](#3-the-path-of-one-question) |
| What does it remember? | `busy` and `sessionId` only | [4](#4-what-the-widget-remembers) |
| What are its limits? | 2000 characters, 3 sources, UGD links only | [5](#5-values-and-limits) |
| What is not its job? | correctness, search, history, choosing sources | [6](#6-what-the-widget-does-not-do) |
| Where is the code? | `frontend/src`, eight small files | [7](#7-how-the-code-is-organized) |
| Where is the real protection? | on the backend (CORS and `Origin`) | [1](#1-why-it-is-built-this-way) |

## 1. Why it is built this way

The widget lives on a UGD web page, which is a WordPress site and not part of this project. We cannot change its code, install packages on its server or impose libraries on it. That led to four rules:

| Rule | Why | Consequence |
|---|---|---|
| Embedding is one line | the page cannot be changed | one `<script>` tag is enough, the widget creates its own elements |
| No big framework | it must not slow the page or clash with it | plain TypeScript, packed with esbuild into one file, `dist/custom.js` |
| No secrets in the code | the code is public, anyone can open it in the browser | the only protection is the check on the backend (CORS and the `Origin` header) |
| The backend address is not in the code | the same file must work locally and in production | the address is read from the script tag |

The most common form of embedding:

```html
<script
  id="ugd-ai-agent-script"
  src="https://…/custom.js"
  data-api-url="https://backend-address"
  defer
></script>
```

What each attribute means, and how the address is found, is on the [Embedding and release](embedding.md) page.

## 2. What the widget does

When a student opens the page, the widget loads, adds its HTML and styles to the page, and shows the button at the bottom right. Nothing else happens until the student clicks it.

| Step | What happens |
|---|---|
| 1. Open | a click opens the window with a short greeting and suggested questions |
| 2. Ask | the student writes a question and presses Enter; the widget cleans the text and checks whether it asks for the system's internal instructions |
| 3. Send | if it does not, the widget sends `POST /chat/stream` and shows the indicator "The assistant is typing" |
| 4. Stream | the answer arrives in small pieces, and each piece is added to the screen at once, so the student does not wait for the whole text |
| 5. Sources | when the answer ends, the sources appear under it: at most three, and only if they lead to `ugd.edu.mk` |
| 6. Continue or reset | the session identifier is kept in `sessionStorage`, so follow-up questions continue the earlier ones; "New conversation" deletes the identifier and the screen |

## 3. The path of one question

The easiest way to understand the widget is to follow one question from start to end.

```mermaid
sequenceDiagram
    participant S as Student
    participant W as Widget (ugdAgent.ts)
    participant B as Backend (/chat/stream)
    S->>W: writes a question, Enter
    W->>W: cleaning, shortening, check for instruction extraction
    W->>B: POST {question, session_id}
    B-->>W: sources
    B-->>W: token, token, token …
    W-->>S: the text grows on the screen
    B-->>W: done
    W-->>S: sources under the answer
```

{% hint style="info" %}
If the client check finds an attempt to extract the internal instructions, the question never goes to the backend. The widget itself shows a refusal message. See [Client security](client-security.md).
{% endhint %}

## 4. What the widget remembers

The widget has no database and keeps no history. It remembers only two small things:

| What | Where | Meaning |
|---|---|---|
| `busy` | a variable | whether an answer is being awaited; while it is on, a second question cannot be sent, so the same question cannot be sent twice by accident |
| `sessionId` | a variable and `sessionStorage` under the key `askugd.session_id` | the identifier issued by the backend; accepted only if it matches `^[A-Za-z0-9_-]{8,64}$` |

The conversation history (the last six exchanges) is kept by the **backend**, not by the widget. So if the student closes the tab, the widget loses the conversation, and if they refresh the page in the same tab, the session continues.

## 5. Values and limits

These values are built into the widget code. They are useful when someone asks why something behaves a certain way.

| What | Value | Where |
|---|---|---|
| Maximum length of a question (client) | 2000 characters | `MAX_MESSAGE_LENGTH` |
| Most sources shown | 3 | `MAX_SOURCES` |
| Allowed domains for links | `ugd.edu.mk` and subdomains | `UGD_HOST_RE` |
| Session key | `askugd.session_id` | `sessionStorage` |
| Default backend address | `http://127.0.0.1:8000` | `config.ts` |
| Suggested questions | 8 (4 in Macedonian, 4 in English) | `widgetMarkup.ts` |
| Version of the styles | `13` | `WIDGET_STYLE_VERSION` |

{% hint style="warning" %}
The widget shortens a question to 2000 characters, but the backend accepts at most 1000. A question between 1001 and 2000 characters passes the widget, but the server returns a `422` error. Students rarely write questions this long, but the mismatch is documented in [Communication with the backend](backend-communication.md) and on the security pages.
{% endhint %}

## 6. What the widget does not do

| Not the widget's job | Whose job it is |
|---|---|
| checking that an answer is correct | the backend (search, generation, checks) |
| searching documents | the backend |
| keeping the conversation history | the backend (last six exchanges) |
| deciding which sources exist | the backend; the widget only filters them by domain and cuts them to three |
| creating content | nobody in the widget: it shows only what the backend sends |

The widget shows nothing that did not arrive from the backend: no invented sources and no prepared answers, except its own error and refusal messages. If an answer is wrong or has no source, the cause is on the server, not in the widget.

## 7. How the code is organized

All the code is in `frontend/src`, split into small files with a clear role:

```text
frontend/src/
├── main.ts          ← entry point: loads the styles and places the widget
├── config.ts        ← finds the script tag and reads the backend address
├── embed.ts         ← creates the elements in the page (idempotent)
├── widgetMarkup.ts  ← the widget's HTML and the bar of suggestions
├── ugdAgent.ts      ← the conversation logic and the communication with the backend
├── promptGuard.ts   ← the check for attempts to extract the instructions
├── security.ts      ← text cleaning and link checks
└── localNav.ts      ← local navigation during development
```

More detail on each file, with code, is on the [Structure and modules](widget-structure.md) page.

## 8. How the code is checked

The project uses strict TypeScript (`strict`), but esbuild only packs the code and does **not** check types. So the types are checked separately before a release, from the `frontend` folder:

```bash
npx tsc --noEmit
```

If the command prints nothing, there are no type errors. The whole process of packing and release is on the [Embedding and release](embedding.md) page.

## 9. What is in this section

The frontend documentation has six topic pages. Each covers one topic, so you do not have to read them in order.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Structure and modules</strong></td><td>Which files exist, what each does, and what the widget remembers.</td><td><a href="widget-structure.md">widget-structure.md</a></td></tr><tr><td><strong>Embedding and release</strong></td><td>The script tag, configuration, WordPress, packing and type checking.</td><td><a href="embedding.md">embedding.md</a></td></tr><tr><td><strong>Conversation logic</strong></td><td>Opening and closing, sending a question, a new conversation.</td><td><a href="conversation-logic.md">conversation-logic.md</a></td></tr><tr><td><strong>Communication with the backend</strong></td><td>SSE, events, showing the answer and sources, error handling.</td><td><a href="backend-communication.md">backend-communication.md</a></td></tr><tr><td><strong>Interface and accessibility</strong></td><td>The widget's HTML, the bar of suggestions and accessibility.</td><td><a href="interface.md">interface.md</a></td></tr><tr><td><strong>Client security</strong></td><td>XSS protection, link checks and protection from instruction extraction.</td><td><a href="client-security.md">client-security.md</a></td></tr></tbody></table>

## 10. Where to start

| I want to… | Start with |
|---|---|
| understand the widget for the first time | [Structure and modules](widget-structure.md), then [Conversation logic](conversation-logic.md) and [Communication with the backend](backend-communication.md) |
| embed it in a page | [Embedding and release](embedding.md) |
| change the look or the suggestions | [Interface and accessibility](interface.md) |
| change how links or text are protected | [Client security](client-security.md) |
| understand what happens on the server | [Backend](../backend/backend.md) |

**Checklist for a new developer.**

- [ ] I know the widget is public code and holds no secrets.
- [ ] I know the backend address comes from `data-api-url`, not from the code.
- [ ] I know the history is kept by the backend, not the widget.
- [ ] I ran `npx tsc --noEmit` from the `frontend` folder before changing anything.
- [ ] I know the widget limit (2000) and the backend limit (1000) differ.