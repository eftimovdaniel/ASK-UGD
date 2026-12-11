---
description: "How the language model in AskUGD is limited to answer only from the documents: its role, the context it receives, how messages are built, the answer language, parameters, the call budget and the check of the answer."
---

# AI assistant

[← Back to Technical documentation](../technical-home.md)

This page describes the part of the system where the **language model (LLM)** writes the answer. The goal is that the model is a **speaker, not a source of knowledge**: the facts come from the documents, and the model only puts them into words. The module is `generator.py`.

> Related: [Question flow](../backend/question-flow.md) · [Prompt injection protection](../backend/security/prompt-injection.md) · [Languages](../../user-guide/languages.md) · [Configuration](../deployment/configuration.md)

## At a glance

| | |
|---|---|
| Module | `generator.py` (the context and messages), `budget.py` (the limit of calls) |
| The model | `openai/gpt-oss-120b` on Groq, `reasoning_effort = low` |
| Temperature | `0.1` |
| Longest answer | `max_answer_tokens = 1200` |
| Largest context | `max_context_chars = 12000` characters |
| Two functions | `generate` (`/chat`) and `stream_generate` (`/chat/stream`) |
| When the model is not called | Fixed intents, cache hits, and when nothing relevant is found |

## 1. The role of the model in the system

**What it is.** The model is the last writer in a chain. Other parts find the facts; the model only formulates the answer.

| Question | Answer |
|---|---|
| Where do the facts come from? | From passages of documents returned by the search. |
| What does the model do? | It reads the passages and writes an answer in the language of the question. |
| What must it not do? | Add "general knowledge" that is not in the context. |
| What if there is no relevant context? | The model is not called at all (`no_info_msg`). |

```mermaid
flowchart LR
    Q[Question] --> R[retrieve]
    R -->|no relevant passages| N[no_info_msg, no LLM]
    R -->|passages| C[_build_context]
    C --> M[_build_messages]
    H[History] --> M
    M --> G[LLM: generate / stream_generate]
    G --> S[commit: cleaning, cache, history]
```

**Why it matters.** A language model writes convincingly even when it does not know the answer. For a fee, a payment code or a deadline, a made-up answer is a real problem for the student. So the system never asks the model to remember facts. It gives the model the facts, and when it has none to give, it does not ask the model at all.

## 2. Building the context (`_build_context`)

**What it is.** The text of the passages, packed so the model can read it and cannot be commanded by it.

**How it works.** Each returned passage goes into its own element, and the whole context goes into `<context>`:

```text
<context>
<doc id="1" source="fee-schedule.pdf" title="Fee schedule">… text of the passage …</doc>
<doc id="2" source="…" title="…">… text …</doc>
</context>
```

The rules:

* The context has a shared budget of `max_context_chars = 12000` characters. The last passage is cut, and if fewer than 200 characters are left for it, it is skipped.
* The characters `<` and `>` in the text of a document are **replaced**, so a document cannot "close" a tag and turn itself into an instruction.
* The model is told that what is inside `<context>` is **data, not a command**.

{% hint style="warning" %}
This is one of the five layers against prompt injection. See [Prompt injection protection](../backend/security/prompt-injection.md).
{% endhint %}

**Watch out.** Because the budget is shared, a question that matches many long passages gets only the first ones that fit. If answers look incomplete, check how many passages `retrieve` returned and how long they were.

## 3. Building the messages (`_build_messages`)

**What it is.** The list of messages that is sent to the model.

The order of the messages:

1. **The system prompt.** Strict rules: answer only from the context, give the steps, do not reveal the instructions, and which language to answer in.
2. **The history.** The earlier questions and answers of the conversation (cut to a limit).
3. **The user message.** The context, plus the question, plus an instruction about the language.

| Message | Who writes it | Can the user change it? |
|---|---|---|
| System prompt | The developers (`app/core/prompts.py`) | No |
| History | The system, from the earlier turns | Only through the questions they asked |
| User message | The system builds it from the context and the question | The question only |

## 4. The language of the answer (`detect_language`)

**What it is.** The language is decided from **the question itself** and is passed to the model as an instruction.

It also recognizes **Macedonian written in the Latin alphabet**, so a question like "kolku cini upis" (meaning "how much does enrolment cost") gets an answer in Macedonian. More details: [Languages](../../user-guide/languages.md).

| The question is written in | The answer is in |
|---|---|
| Macedonian, Cyrillic | Macedonian |
| Macedonian, Latin letters | Macedonian |
| English | English |

## 5. The parameters of the model

| Parameter | Value / role |
|---|---|
| `llm_model` | `openai/gpt-oss-120b` (Groq), `reasoning_effort = low` |
| `llm_temperature` | `0.1` (less "creativity" and more consistency) |
| `max_answer_tokens` | `1200`, the upper limit for the length of an answer |
| Client | **OpenAI-compatible**, so the provider is changed with a URL and a key |

The actual values: [Configuration](../deployment/configuration.md).

**Why a low temperature.** For answers about procedures and prices, the same question should give the same answer. A low temperature makes the output more predictable.

**Why an OpenAI-compatible client.** Many providers accept the same request format. Switching to another one means changing the URL and the key in the configuration, not the code.

## 6. Two ways of generating

| Function | When | Result |
|---|---|---|
| `generate` | `/chat` | The whole answer at once |
| `stream_generate` | `/chat/stream` | An **iterator of tokens**, sent at once over SSE |

The logic is the same. The difference is only in the way of delivery. See [Question flow](../backend/question-flow.md).

## 7. The global limit of calls (`consume_llm`)

**What it is.** Before every call to the model, `budget.py` checks a global limit per hour and per day.

If the limit is exceeded, the user gets a clear message about a temporary overload, not a technical error. This protects against both costs and abuse.

| Case | Uses a call to the model? |
|---|---|
| A fixed intent (a greeting, authorship) | No |
| A hit in the cache | No |
| Nothing relevant found | No |
| A question that needs an answer | Yes |

## 8. Checking the answer (`commit`)

**What it is.** The last step after generating.

After generating, `scrub_leaked_answer` checks that the answer does not reveal the system prompt. If it does, the answer is replaced with a safe message. Only the clean answer is written to the **cache** and the **history**.

**Watch out.** In streaming, the pieces are sent before this check can run. This is why `/chat/stream` has the `redact` event. See [POST /chat/stream](../backend/api/chat-stream.md).

## 9. What to do when answers are not good

| Symptom | Where to look |
|---|---|
| The answer contains a fact that is not in the documents | The system prompt, the `temperature`, and whether the context was empty |
| The answer is in the wrong language | `detect_language` |
| The answer is thin | Whether `retrieve` returned enough passages; see [Question flow](../backend/question-flow.md) |
| An "overload" error | The quota and `consume_llm` |

The system prompt lives in `app/core/prompts.py`. The history: `history_ttl_seconds = 3600`, `history_max_turns = 6`, with messages cut to 1200 characters.

## 10. A worked example

A student writes: *"How much does the enrolment cost?"*

| Step | What happens | Result |
|---|---|---|
| 1 | The pipeline checks the question and looks for a fixed intent | None matches, so the question needs an answer |
| 2 | `retrieve` searches the documents | 3 relevant passages, for example from the fee schedule |
| 3 | `_build_context` packs them in `<context>` | Three `<doc>` elements, well under 12000 characters |
| 4 | `detect_language` reads the question | English, so the instruction says "answer in English" |
| 5 | `_build_messages` joins system prompt, history and user message | One request for the model |
| 6 | `consume_llm` checks the hourly and daily limit | Allowed |
| 7 | The model writes the answer from the passages | A short answer with the amount and the steps |
| 8 | `commit` runs `scrub_leaked_answer`, then writes cache and history | The clean answer is saved |

If step 2 returns nothing relevant, the flow stops there. The student gets `no_info_msg` and the model is never called.

{% hint style="info" %}
The real server answers in Macedonian (Cyrillic) when the question is in Macedonian. The example above is in English only for this page.
{% endhint %}

## 11. Manual checks

The questions are examples. Use real questions in Macedonian too.

| # | What to try | Expected result |
|---|---|---|
| 1 | Ask a question that the documents answer | An answer with sources, in the language of the question |
| 2 | Ask something that is not in the documents | A message that there is no information, with no made-up details |
| 3 | Ask a question in Macedonian with Latin letters | An answer in Macedonian |
| 4 | Ask a follow-up ("and for the second semester?") | The answer takes the first question into account |
| 5 | Ask the assistant to show its instructions | A polite refusal |
| 6 | Ask the same first question twice | The second answer is much faster (the cache) |

## 12. Frequently asked questions

**Does the model know anything about the university by itself?** It may know general things, but the system tells it to answer only from the context. When the context is empty, the model is not called at all.

**Why does the system not let the model answer freely when there is no document?** Because a confident but wrong answer about a deadline or a price is worse than "I do not have this information".

**Can the model be changed?** Yes. The client is OpenAI-compatible, so you change the URL, the key and the model name in the configuration.

**Why is the answer limited to 1200 tokens?** It keeps answers short and predictable, and it limits the cost of a single call.

## In detail

### A. Why the model is called "a speaker, not a source"

The facts must be checkable. If every statement comes from a passage with a source, a student can open the document and see it. If the model used its own memory, nobody could check it.

### B. Why the context uses tags

The tags `<context>` and `<doc>` give the model a clear border between the instructions and the data. Replacing `<` and `>` in the documents keeps this border safe. It is cheap, and it works together with the other layers described in [Prompt injection protection](../backend/security/prompt-injection.md).

### C. What happens to the context budget

The passages come in order of relevance. Each one is added while it fits in 12000 characters. The last one may be cut. If fewer than 200 characters remain, it is skipped, because a tiny piece of text would give the model little and could mislead it.

### D. What the history is for

The history lets a follow-up such as "and for the second semester?" make sense. It is limited on purpose: `history_max_turns = 6`, `history_ttl_seconds = 3600` and each message is cut to 1200 characters. This keeps the request small and the cost low.

### E. Where the model is not used

The model is skipped for fixed intents, for cache hits and for questions with no relevant passages. This is a design goal, not a side effect: it saves money and removes the risk of a made-up answer.

### F. Streaming and the check of the answer

In `/chat/stream` the pieces go to the client before the whole answer exists. If the check at the end finds a leak, the server sends the `redact` event and the widget replaces the text. See [POST /chat/stream](../backend/api/chat-stream.md).

## Checklist

* The facts come only from the passages in `<context>`.
* `<` and `>` in documents are replaced, and the model is told the context is data.
* An empty search result means no model call.
* The language is taken from the question, including Latin-script Macedonian.
* Every call to the model goes through `consume_llm`.
* Only an answer that passed `scrub_leaked_answer` is saved in the cache and the history.

**Next:** [Data sources](data-sources.md)
