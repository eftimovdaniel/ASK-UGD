---
description: "Requirements analysis: actors, the target group, functional and non-functional requirements, and a proposal for how to verify them."
---

# Requirements analysis

[← Back to Technical documentation](../technical-home.md)

The requirements for AskUGD come from two sides: the needs of the target group (students and future freshmen) and the nature of the data, which is the official documentation, where **accuracy is not a wish, it is a must**. This page lists who uses the system, what it must do, how well it must do it, and how each requirement can be checked.

> Related: [Architecture overview](architecture-overview.md) · [Question flow](../backend/question-flow.md) · [Rate limiting](../backend/security/rate-limiting.md) · [Prompt injection protection](../backend/security/prompt-injection.md)

## At a glance

| | |
|---|---|
| Actors | A visitor without login, a student, the UGD office |
| Target group | Students of UGD on all three cycles, with a focus on foreign students |
| Functional requirements | F1 to F8: **what** the system does |
| Non-functional requirements | N1 to N5: **how well** it does it |
| Main idea | Accuracy is mandatory, so it shapes the whole architecture |
| Verification | A proposal with acceptance criteria (section 5) |

## 1. Actors and use cases

**What it is.** The people who use or maintain the system, and what each one does.

| Actor | What they do |
|---|---|
| **A visitor without login** | Asks a question in natural language, gets an accurate answer with a source, gets a pointer to the right office |
| **A student** | The same, plus follows the history of the conversation (follow-up questions) |
| **The UGD office** | Maintains the documents and refreshes the index |

**Watch out.** There is no login for the visitor. This is a design choice: the system must be open to anyone, and so it protects itself with signed sessions and limits instead of accounts.

## 2. The target group

* **Primary:** students of UGD on all three cycles: future, newly enrolled and current. There is a special focus on **foreign students**, who are often not familiar with how the documents are organized or with the language they are published in.
* **Secondary:** the student office, which gets relief from routine and repeated questions.

## 3. Functional requirements (what the system does)

| # | Requirement | Where it is solved |
|---|---|---|
| F1 | Takes questions in natural language and returns a clear answer about deadlines, amounts, prices, documents and procedures | [Question flow](../backend/question-flow.md) |
| F2 | Every answer is based on official documents and is **verifiable** (it shows a source) | [Question flow](../backend/question-flow.md), the `sources` event in the [API](../backend/api/api-endpoints.md) |
| F3 | Serves both questions about meaning and exact data (codes, amounts, dates) equally well | [Hybrid search](../backend/qdrant-collection.md) |
| F4 | Understands follow-up questions (conversation history) | `history` in `commit` |
| F5 | Answers in the language of the question | `detect_language` plus a language instruction |
| F6 | Is open to visitors without login | Signed sessions, [IP and sessions](../backend/security/rate-limiting.md) |
| F7 | When there is no information: does not invent, points to the office | `no_info_msg` in `plan` |
| F8 | The office can update the documents | [Ingestion](architecture-overview.md), [Runbook](../backend/document-ingestion.md) |

## 4. Non-functional requirements (how well it does it)

| # | Requirement | What it means | Mechanism |
|---|---|---|---|
| N1 | **Trustworthiness** | Avoiding hallucination; it shapes the whole architecture | RAG, a low `temperature`, a strict system prompt |
| N2 | **Responsiveness** | A fast answer even when the database grows; the answer arrives step by step | Cache, streaming, warm-up |
| N3 | **Security** | Protection from manipulation, overload and misuse of the input | [5 layers](../backend/security/prompt-injection.md), rate limiting |
| N4 | **Maintainability and upgradability** | The LLM is changed without rewriting code; parts are independent | An OpenAI-compatible client, layers |
| N5 | **Scalability** | The database can grow or be refreshed at any moment, even live | Independent phases, idempotent ingestion |

{% hint style="info" %}
The requirements are not independent. Meeting them **at the same time** is what makes the problem hard: it is easy to build a system that is fast but wrong, or correct but closed and hard to maintain.
{% endhint %}

## 5. Acceptance criteria (a proposal for verification)

This is a proposal derived from the requirements, not a claim from the thesis.

| Requirement | How it is checked | Criterion |
|---|---|---|
| F2 | A manual check of 30 to 50 answers | 100% have a source that contains the fact |
| F3 | `eval/run_eval.py` | Hit rate ≥ 80% |
| F5 | A manual check per language | The answer is in the language of the question |
| F7 | Questions outside the documents | A "no information" message, with no invented answer |
| N2 | `/metrics` | Lower latency for a cache hit than for a miss |

## 6. From requirement to design

**What it is.** A short view of how a few requirements turned into decisions.

| Requirement | The decision | The cost of the decision |
|---|---|---|
| N1 (trustworthiness) | The model answers only from retrieved passages | An extra search step on every question |
| F3 (meaning and exact data) | Dense and BM25 search joined with RRF | Two indexes to keep, not one |
| F6 (no login) | Signed sessions and rate limits | No personal data, but also no per-user history across devices |
| N2 (responsiveness) | Cache and streaming | A cache that must be cleared when documents change |
| N5 (scalability) | Ingestion separate from questions | Two processes to run and watch |

**Why it matters.** Each decision above helps one requirement and costs something for another. The architecture is the balance between them. See [Architecture overview](architecture-overview.md).

## 7. Manual checks

The questions are examples. Use real ones too, including Macedonian.

| # | What to try | Requirement |
|---|---|---|
| 1 | Ask about a deadline and open the source | F1, F2 |
| 2 | Ask for a code or an amount | F3 |
| 3 | Ask a follow-up ("and for the second cycle?") | F4 |
| 4 | Ask in two languages | F5 |
| 5 | Use the widget without any login | F6 |
| 6 | Ask something outside the documents | F7 |
| 7 | Ask the same question twice and compare the time | N2 |

## 8. Frequently asked questions

**Why is accuracy "mandatory" and not "wanted"?** A wrong fee or a missed deadline can cost a student money or a place. A slow answer is better than a wrong one.

**Why is there no login?** Visitors and future students must be able to ask before they enrol. Signed sessions and limits give enough protection for that.

**Who updates the documents?** The UGD office, with the ingestion process. See [Architecture overview](architecture-overview.md).

**Are the acceptance criteria final?** No. They are a proposal and can be changed when the system is tested on real questions.

**Next:** [Data sources](data-sources.md)