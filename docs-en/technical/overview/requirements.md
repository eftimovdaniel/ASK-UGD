---
description: 'Requirements analysis: actors, functional and non-functional requirements'
---

# Requirements analysis

[← Back to Technical documentation](../technical-home.md)

The requirements for AskUGD come from two sides: from the needs of the target group (students and prospective freshmen), and from the nature of the data, that is, the official documentation, where **accuracy is not desirable, but mandatory**.

## Actors and use cases

| Actor | What they do |
| --- | --- |
| **Visitor without sign-in** | asks a question in natural language, gets an accurate answer with a source, and gets a pointer to the office |
| **Student** | the same, plus follows the history of the conversation (follow-up questions) |
| **UGD office** | maintains the documents and refreshes the index |

## Target group

* **Primary:** UGD students of all three cycles, prospective, newly enrolled and current. A special emphasis is on **international students**, who are most often not familiar with how the documents are organised and with the language in which they are published.
* **Secondary:** the student services office, which is relieved of routine and repetitive questions.

## Functional requirements (what the system does)

| # | Requirement | Where it is solved |
| --- | --- | --- |
| F1 | Receives questions in natural language and returns a clear answer about deadlines, amounts, prices, documents and procedures | [Question phase](../backend/question-flow.md) |
| F2 | Every answer is based on official documents and is **verifiable** (shows a source) | [Generation](../backend/question-flow.md), the `sources` event in the [API](../backend/api/api-endpoints.md) |
| F3 | Serves meaning-based questions and precise data (codes, amounts, dates) equally well | [Hybrid search](../backend/qdrant-collection.md) |
| F4 | Understands follow-up questions (conversation history) | `history` in `commit` |
| F5 | Answers in the language of the question | `detect_language` + the language directive |
| F6 | Available to visitors without sign-in | signed sessions, [IP and sessions](../backend/security/rate-limiting.md) |
| F7 | When there is no information: does not invent, refers to the office | `no_info_msg` in `plan` |
| F8 | The office can update the documents | [Ingestion](architecture-overview.md), [Runbook](../backend/ingestion-and-refresh.md) |

## Non-functional requirements (how well it does it)

| # | Requirement | What it means | Mechanism |
| --- | --- | --- | --- |
| N1 | **Reliability** | avoiding hallucination; it shapes the whole architecture | RAG, low `temperature`, strict system prompt |
| N2 | **Responsiveness** | a fast answer even when the database grows; gradual arrival of the answer | cache, streaming, warm-up |
| N3 | **Security** | protection against manipulation, overload and misuse of the input | [5 layers](../backend/security/prompt-injection.md), rate limiting |
| N4 | **Maintainability and upgradability** | the LLM can be changed without reworking the code; independent parts | OpenAI-compatible client, layers |
| N5 | **Scalability** | the database can be extended or refreshed at any moment, even live | independent phases, idempotent ingestion |

{% hint style="info" %}
The requirements are not independent. It is their **simultaneous** fulfilment that makes the problem non-trivial: it is easy to build a system that is fast but inaccurate, or accurate but closed and hard to maintain.
{% endhint %}

## Acceptance criteria (a proposal for verification)

A proposal derived from the requirements, not a claim from the thesis:

| Requirement | How it is checked | Criterion |
| --- | --- | --- |
| F2 | manual check of 30–50 answers | 100% have a source that contains the information |
| F3 | `eval/run_eval.py` | hit rate ≥ 80% |
| F5 | manual check per language | the answer is in the language of the question |
| F7 | questions outside the documents | the message "no information", without an invented answer |
| N2 | `/metrics` | lower latency for a cache hit than for a miss |
