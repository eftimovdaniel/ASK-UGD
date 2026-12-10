---
description: "What AskUGD does not solve: limits of the data, the model and the search, security and operational weaknesses found in the code, what to tell students, and what would be improved first."
---

# Limitations

[← Back to Deployment](deployment.md)

This page collects what the system does not guarantee. It is written for people who maintain AskUGD, and also for anyone who has to decide how far the answers can be trusted.

The limitations fall into three kinds, and they are kept apart because they call for different reactions:

* **By design.** An accepted cost of how the system is built (for example, there is no sign-in). They are not fixed, they are known.
* **Operational.** They come from where and how the system is run (a free Space, one process, a modest set of metrics).
* **Weaknesses in the code.** Plain defects found while writing the documentation, which are not fixed yet. These are work to be done.

Each limitation points to the page where it is explained in more detail.

## At a glance

| Kind | What it means | Section |
|---|---|---|
| By design | An accepted cost of how the system is built | [Limitations by design](#limitations-by-design) |
| Operational | Comes from where and how the system is run | [Operational limitations](#operational-limitations) |
| Weakness in the code | Verified in the code and not fixed yet | [Weaknesses in the code](#weaknesses-in-the-code-found-while-documenting) |
| Not solved | Not solved and not promised either | [What is not solved](#what-is-not-solved-and-not-promised-either) |
| What to tell students | Practical advice for users | [What students should know](#what-students-should-know) |
| What to fix first | A suggested order of work | [Possible improvements](#possible-improvements) |

## Limitations by design

### The answers are only as good as the documents

**What it is.** The system answers from the official documents that have been ingested, and from nothing else. It does not check whether a document is correct or current.

**Why it matters.** If a document is outdated, incomplete or wrong, the answer will be too. A typical case: a new call for applications has not been ingested yet, or it has been ingested under a new source name so that the old one is still in the database. A student then gets a correct answer about an old call.

**Measure.** The measure is procedural, not technical: a yearly refresh and a check of the source names (see [Ingesting and refreshing](../backend/ingestion-and-refresh.md)). Replacement by source (`_replace_source`) only applies when the source is ingested under the same path or URL. A renamed source is treated as a new one.

### OCR makes mistakes

**What it is.** Scanned documents are read with Tesseract (`mkd+eng`). The result is only as good as the scan.

**What can go wrong.**

* With a poor scan, numbers and deadlines can be read wrongly. This is the most harmful kind of error, because a wrong amount looks like a normal answer.
* Pages with a confidence below `60`, or without text, are rejected and written to `data/ocr/ocr_failed.txt`, so their content is missing from the answers.
* Documents that contain names are kept in `za_pregled` instead of the database (`OCR_QUARANTINE_PII`), so they are not searchable until they are reviewed by hand.

**Measure.** A better scan, or a PDF with a text layer, and a manual check of amounts and deadlines (see [OCR](../backend/ocr.md)).

### The model is an external component

**What it is.** The answers are composed by an LLM at a provider, over the network. Its behavior is not completely under control.

**What can go wrong.** Rarely, the model can phrase something inaccurately even when the context it was given is correct.

**What reduces the risk.**

* a low temperature (`0.1`),
* strict rules in the system prompt,
* the model is not called at all when there are no relevant documents.

**What is missing.** There is no automatic check that the numbers in an answer really appear in the context. This would be a natural future control (see [Possible improvements](#possible-improvements)).

### Questions leave for an external provider

**What it is.** Every question, together with the relevant context, is sent to the model provider.

**Why it matters.** If a student writes personal data in a question, that data leaves the system.

**Measure.** This is not a technical control. It is a message in the widget or in the terms, telling students not to write personal data.

### There is no sign-in

**What it is.** The session is not an identity. The system does not know who is asking.

**Consequences.**

* Personal questions ("my exam", "my grade") cannot be answered. Only general questions about the rules are possible.
* A session identifier stolen from `sessionStorage` in someone else's browser still works (see [Security](../backend/security/security.md)).

**Why it is accepted.** It is a compromise for the sake of availability: future students can ask without creating an account.

### The evaluation is small

**What it is.** `eval/run_eval.py` checks:

* whether the search finds the expected source (hit threshold `0.8`),
* whether the fixed intents and the output check work,
* with the `--answers` option, whether the answer contains the expected phrases.

**The limit.** The test set is about twenty questions. That is good for detecting a **regression** (something that used to work and stopped), but it is not a measure of answer quality in wide use. For that, a larger, permanent set and a measurement of faithfulness (does the answer stay within the documents) are needed.

### The search does not know about a faculty or a study cycle

**What it is.** Chunks are found by meaning and keywords. There is no filtering by cycle or faculty, even though the metadata from the folder structure would allow it.

**Consequence.** A question about the first cycle can be answered with a chunk from a document for the second cycle, if the wording is similar. The reranker and the system prompt reduce this, but nothing excludes it.

## Operational limitations

### Production is a free Space with a single process

**What it means.** The limits and the in-memory cache are accurate, because there is only one process. But there is no horizontal scaling, and the Space goes to sleep when it is inactive.

**Cold start.** The first question after waking up pays for loading the models (about 3 GB), and that can take several minutes. See [Capacity and performance](capacity-and-performance.md) for how to measure it.

### The limits and the in-memory cache apply to one process

**What it means.** With several processes, each one has its own counters, so the effective limit is multiplied by the number of processes.

**Measure.** Several processes need `REDIS_URL`. Note that when Redis fails, the system degrades to memory, so the limits go back to being per process.

### The cache is not cleared after a new ingestion

**What it means.** An answer lives in the cache for 900 seconds (`CACHE_TTL_SECONDS`). After a document is corrected, a student can keep getting the old version for up to 15 minutes.

**Practical advice.** After an urgent correction, expect up to 15 minutes before every student sees it.

### The metrics are modest

**What exists.** `/metrics` only gives the number of requests, errors, the average latency and the cache statistics.

**What is missing.** Percentiles, the time to first token, and a counter of calls to the model. For streaming, the average does not include the generation. On the Space, `/metrics` does not exist at all.

**Measure.** Measure from the outside with a script (see [Capacity and performance](capacity-and-performance.md)).

### There is no automatic dependency scanning

**What it means.** `requirements.txt` is updated by hand, so a vulnerable version can stay unnoticed.

**A related risk.** The Gradio version (`sdk_version`) is pinned, because `app.py` patches the internal function `create_app` and could stop working after an upgrade. An upgrade therefore has to be tested, not just applied.

## Weaknesses in the code, found while documenting

These are concrete things that were verified in the code and are not fixed. Each one has a page with the code and a proposal.

| Weakness | Consequence | Explained in |
|---|---|---|
| The Space starts `app.py`, not `main.py` | no `413`, `X-Request-ID`, `/health`, `/ready`, `/metrics`, startup warnings or warm-up | [Hugging Face Space](production-docker-nginx.md) |
| The Gradio page calls `odgovori` without `guard` | a path to the model with no per-IP or per-session limit and no `Origin` check (the budget still applies) | [Hugging Face Space](production-docker-nginx.md) |
| `guard` uses `session_id` before checking its signature | made-up identifiers bypass the session limit | [Threat model](../backend/security/threat-model.md) |
| The memory cleanup in `RateLimiter` deletes nothing | with many different keys, memory grows | [Rate limiting](../backend/security/rate-limiting.md) |
| Invisible characters (`\u200b` and so on) are not removed | the injection regular expressions can be bypassed | [Prompt injection](../backend/security/prompt-injection.md) |
| The document title is not escaped in `<doc source="…">` | a title from a source can break the format of the context | [Prompt injection](../backend/security/prompt-injection.md) |
| Two copies of the injection regular expression and of the fingerprints | changing one does not change the other, and the lists differ | [Prompt injection](../backend/security/prompt-injection.md) |
| `\w*` in `promptGuard.ts` does not recognize Cyrillic | the client-side "system prompt" filter does not work (the server catches it) | [Prompt injection](../backend/security/prompt-injection.md) |
| The widget allows 2000 characters, the server 1000 | a question of 1001 to 2000 characters gets a `422` error | [Input protection](../backend/security/input-protection.md) |
| `LLM_RETRIES` is not used | changing the variable has no effect | [Configuration](configuration.md) |
| CORS is written in `app.py`, and `CORS_ORIGINS` is a second list | a new origin has to be added in two places | [Hugging Face Space](production-docker-nginx.md) |
| The English text `act as a` is removed at ingestion | a piece of a document loses content | [Prompt injection](../backend/security/prompt-injection.md) |

{% hint style="info" %}
Some of these may already be fixed by the time you read this page. The date of the check is December 2026, and before relying on a row it is advisable to open the corresponding code.
{% endhint %}

### How the weaknesses group together

The twelve rows are not independent. Most of them belong to one of four themes:

| Theme | Rows |
|---|---|
| **The Space is not the same as the local run** | `app.py` instead of `main.py`; the Gradio page without `guard`; CORS in two places |
| **Limits that can be bypassed or that grow** | `session_id` before the signature check; the `RateLimiter` cleanup; the 2000/1000 mismatch |
| **Prompt-injection filtering with gaps** | invisible characters; two copies of the expression; `\w*` and Cyrillic; the title not escaped; `act as a` |
| **A setting that does nothing** | `LLM_RETRIES` |

## What is not solved (and not promised either)

* **It is not 100% resistant to prompt injection.** The goal is that an attack has to get through all the layers, and the blind spots (paraphrase, other languages, homoglyphs) are listed openly.
* **It is not protected against a distributed attack.** The limits are per IP and per session. Against many addresses, protection at the network level is needed.
* **There is no HTTPS, CSP or body size limit at the level of its own infrastructure.** The platform it runs on provides these.
* **The accuracy of the content of the documents is not checked.** The system only passes on what the documents say.

## What students should know

The following is what follows from the limitations above, and it can be used as a short notice in the widget or in the terms:

* The answers are based on the official documents, but they can be outdated or contain a reading error from a scan. **Amounts and deadlines should be confirmed** with the faculty before acting on them.
* **Do not write personal data** in a question: the question is sent to an external provider.
* The assistant does not know who you are, so it cannot answer questions about your own exams, grades or account.
* After a document is corrected, the old answer can stay visible for up to 15 minutes.

## Possible improvements

These are my own proposals, derived from the limitations. They are not features the system has.

| Area | Proposal |
|---|---|
| Production | in `app.py`, add `/health`, `/ready`, the body size limit and `guard` for the Gradio page, and read CORS from `CORS_ORIGINS` |
| Security | one shared module for the regular expression, removal of invisible characters, checking the signature before the limit, escaping the title |
| Data | automatic detection of new versions of documents, clearing the cache after ingestion |
| Search | filters by study cycle and faculty |
| Quality | a larger test set, measuring MRR and Recall@k, an automatic check that the numbers in an answer exist in the context |
| Operations | metrics with percentiles and time to first token, counting calls to the model, a measuring script (`measure.py` in [Capacity and performance](capacity-and-performance.md)) |
| Maintenance | automatic dependency scanning |

### A suggested order

If the work has to be ordered, this is a reasonable one, judged by how much each item reduces the risk for the effort it needs:

1. **The Space.** Bringing `app.py` closer to `main.py` (the body size limit, `guard` on the Gradio page, health checks) closes the biggest gap, because it is the production that students actually use.
2. **The limit bypass.** Checking the signature of `session_id` before the limit is a small change with a clear benefit.
3. **The injection gaps.** Removing invisible characters and keeping a single copy of the expression and the fingerprints.
4. **The answer check.** An automatic check that the numbers in an answer exist in the context addresses the most harmful kind of error (a wrong amount or deadline).
5. **The rest.** Filters by cycle, a larger test set and richer metrics, as time allows.