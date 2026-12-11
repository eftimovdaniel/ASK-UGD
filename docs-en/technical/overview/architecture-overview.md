---
description: "The architecture of AskUGD at a glance: RAG as the main idea, the two phases (ingestion and question), the guiding principles, the life of one question from end to end, and how the system keeps working when a part fails."
---

# Architecture overview

[← Back to Technical documentation](../technical-home.md)

AskUGD is a **layered system** with clearly separated responsibilities (separation of concerns). Each layer can be developed, tested and changed on its own. This page shows the whole picture first, and then goes through it step by step.

> Related: [Layers and modules](layers-and-modules.md) · [AI assistant](ai-assistant.md) · [Question flow](../backend/question-flow.md) · [Prompt injection protection](../backend/security/prompt-injection.md)

## At a glance

| | |
|---|---|
| Main idea | **RAG**: search first, answer only from what was found |
| Two phases | Ingestion (offline) and Question (real time) |
| The meeting point | Only the database (Qdrant) |
| Main principles | Accuracy, modularity, portability, resilience |
| Cheapest path | Fixed intent or cache: no search and no model |
| Costly steps | `retrieve` (step 9) and `generate` (step 10) |

## 1. RAG as the main idea

**What it is.** RAG means *retrieval-augmented generation*: the model does not answer from memory, it answers from passages that were found first.

**Why it matters.** A language model used alone tends to **hallucinate**: it writes a confident answer even when it does not know. For a fee, a deadline or a procedure at the university, this is not acceptable. So the system does this:

1. It first **searches** the store of official documents.
2. It finds the relevant passages.
3. Only then does it give them to the model, with the task to answer **only from them**.

The knowledge is not hidden in the weights of the model. It lives in an outside database that can be checked, extended and refreshed.

| Without RAG | With RAG (AskUGD) |
|---|---|
| The model answers from memory | The model answers from passages |
| Old or wrong facts are possible | The facts come from the current documents |
| No way to check | Every answer has sources |
| To update, the model must be retrained | To update, a document is added again |

## 2. The two phases of work

**What it is.** The system does two different jobs, at two different times.

```text
      PHASE 1: INGESTION (offline)                PHASE 2: QUESTION (real time)
 ┌───────────────────────────────────┐       ┌───────────────────────────────────────┐
 │ UGD PDFs and web pages            │       │ A student's question                  │
 │   ↓ extract text / tables         │       │   ↓ security gate + rate limit        │
 │   ↓ clean + neutralize            │       │   ↓ sanitizing                        │
 │   ↓ split into chunks             │       │   ↓ cache?  → yes: return at once     │
 │   ↓ vectorize (dense + BM25)      │       │   ↓ hybrid search (RRF)               │
 │   ↓ upsert                        │       │   ↓ rerank (cross-encoder)            │
 └────────────────┬──────────────────┘       │   ↓ LLM generation (context only)     │
                  │ writes                   │   ↓ commit (cleaning, cache, history) │
                  ▼                          └────────────────┬──────────────────────┘
             ┌──────────┐   reads                             │
             │  Qdrant  │◄────────────────────────────────────┘
             └──────────┘
```

{% hint style="success" %}
The two phases are independent. They meet **only in the database**: ingestion only **writes**, a question only **reads**. This is why the database can be refreshed **without stopping the service** while it serves students.
{% endhint %}

| | Ingestion | Question |
|---|---|---|
| When | Offline, when documents change | Every time a student asks |
| What it does | Prepares and stores the knowledge | Finds knowledge and writes the answer |
| Touches Qdrant | Writes | Reads |
| Speed matters | No | Yes |

## 3. The guiding principles

* **Accuracy.** Every decision is aimed at an answer that is true to the official information.
* **Modularity.** Clearly separated parts, each with an exact role.
* **Portability.** Outside dependencies (the LLM) sit behind clean borders, so they can be replaced.
* **Resilience.** The system keeps going when a document is damaged, a service is down or the input is unexpected.

## 4. Non-functional requirements that shape the architecture

| Requirement | How it is met |
|---|---|
| Trustworthiness | RAG, a low `temperature`, a strict system prompt, sources shown |
| Responsiveness | Cache, streaming (SSE), warming up the models |
| Security | 5 layers against prompt injection, rate limiting, secure by default |
| Maintainability | An OpenAI-compatible client, central configuration |
| Scalability | Idempotent ingestion, Redis for shared state |

## 5. The life of one question, from end to end

Let us follow the question **"How much does a semester enrolment cost?"** through the whole system. This is an illustrative example.

| Step | Where | What happens | Result |
|---|---|---|---|
| 1 | The widget (TypeScript) | The student types the question. The local `promptGuard.ts` checks for an attempt to extract instructions. The text is shown as **plain text**. | The question is sent with `POST /chat/stream` |
| 2 | Middleware `body_size_limit` | Checks `Content-Length`. Above `_MAX_BODY_BYTES` it returns **413**. | A small request goes on |
| 3 | `guard` → `chat_allowed` | Checks the `Origin` header (widget) or `X-API-Key`. | If neither matches → **403** |
| 4 | `guard` → `_client_ip` | Finds the real IP behind the proxy (from the right of `X-Forwarded-For`). | An IP address |
| 5 | `ip_rate_limiter` / `session_rate_limiter` | Sliding window: too many requests in the last minute? | If yes → **429** |
| 6 | `start_turn` | Issues or verifies the signed `session_id`, sanitizes the question, loads the history. | A `turn` object |
| 7 | `plan` → `fiksna_namera` | Is it a greeting, "who made you" or an attempt to extract instructions? | If yes → a `Ready` answer, no LLM |
| 8 | `plan` → cache | `normalize_key` makes a key from the question. Is there an answer already? | If yes → `Ready` (from the cache) |
| 9 | `retrieve` | The question (original and translated) → dense + BM25 → RRF → rerank → threshold. | The top N passages |
| 10 | `generate` / `stream_generate` | `consume_llm()` (global limit) → the LLM with the context. | The answer, token by token |
| 11 | `commit` | `scrub_leaked_answer`, then a write to the cache and the history. | A clean answer |
| 12 | SSE | Events `sources` → `token` … → `done`. | The student sees the answer appear step by step |

{% hint style="info" %}
The **most expensive steps (9 and 10) are skipped** when step 7 or step 8 gives an answer. This is the reason for the stepped `plan`. The real server answers in Macedonian (Cyrillic) when the question is in Macedonian; the example is in English only for this page.
{% endhint %}

## 6. Why a layered architecture

The alternative would be a "monolith": one function that takes a question, searches, calls the LLM and returns an answer. The problems with that:

| Problem in a monolith | How layers solve it |
|---|---|
| Changing the LLM provider means rewriting all the logic | The LLM is behind an OpenAI-compatible client, so you change the URL and the key |
| Search is hard to test on its own | `eval/run_eval.py` calls only `retrieve` |
| Security checks are scattered | `guard`, the middleware and `commit` are at clear points |
| The frontend knows internal details | The frontend knows only the API (SSE events) |
| Changing the chunking needs a service restart | Ingestion is separate and works offline |

## 7. Why the two phases share only the database

The ingestion phase **never reads** from the user flow, and the question phase **never writes** to the collection (it writes only to the cache and the history, which are other stores). This gives three results:

1. **Safe refresh while live.** While ingestion deletes and rewrites a document, a user may get an answer from the old version or from the new one. Stable IDs and replacement by source (`delete_by_source` → `upsert`) make the process safe to repeat.
2. **Independent scaling.** Ingestion can run on another machine or at another time.
3. **Simple debugging.** A wrong answer: first check what is in the database (an ingestion problem), then what `retrieve` returned (a search problem), then what the LLM did (a generation problem).

{% hint style="info" %}
**Debugging by layer:** (1) "the data is not in the database" → ingestion; (2) "it is there, but it was not returned" → hybrid search, rerank, threshold; (3) "it was returned, but the answer is bad" → system prompt, LLM, context.
{% endhint %}

## 8. What "resilience" means in practice

The system has **degraded modes** instead of a full failure.

| What fails | Without resilience | With resilience (AskUGD) |
|---|---|---|
| The rerank model | A 500 error | Returns `None`, and the order from the hybrid search is used |
| Redis | A 500 error, or everything passes | `_fallback` to the in-memory rate limiter |
| One PDF page | The whole document fails | `try/except`, the page is skipped |
| One table | The whole document fails | `_redovi_so_pozicii` returns `[]` |
| A short break to Qdrant | Ingestion fails | `_with_retries`, up to 3 attempts |
| The LLM quota is used up | A technical error | A clear message about overload |

**Watch out.** A degraded mode gives a worse result, not no result. A skipped page or a missing rerank means the answer may be a little weaker, so look at the logs if answers suddenly get worse.

## 9. Manual checks

The questions are examples. Use real ones too, including Macedonian.

| # | What to try | What it shows |
|---|---|---|
| 1 | Say "hello" | A fast answer, no LLM (fixed intent) |
| 2 | Ask a real question twice | The second answer is faster (cache) |
| 3 | Ask something the documents answer | An answer with sources |
| 4 | Ask something outside the documents | A message that there is no information |
| 5 | Ask for the instructions of the assistant | A polite refusal |
| 6 | Send more than the limit in one minute | A `429` answer |

## 10. Frequently asked questions

**Where is the knowledge of the system stored?** In Qdrant, as passages of documents with their vectors. It is not in the model.

**Can the documents be updated while students are using the system?** Yes. The two phases meet only in the database, and the replacement by source is safe to repeat.

**Why are there two search methods?** Dense search finds the meaning, and BM25 finds exact words such as codes and names. RRF joins the two lists.

**What if the model provider changes?** Change the URL, the key and the model name in the configuration. See [Configuration](../deployment/configuration.md).

**Next:** [Layers and modules](layers-and-modules.md)