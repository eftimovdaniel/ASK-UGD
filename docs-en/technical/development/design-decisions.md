---
description: "The key design decisions of AskUGD: for each one why it was made, what the alternative was, and what it costs. Grouped by data and search, document processing, generation, security and performance."
---

# Design decisions

[← Back to Development](development-overview.md)

For each key decision, this page gives: **why** it was made, **what the alternative was**, and **what it costs**. The reasoning comes from the thesis. The alternatives marked "in general" are common solutions given for comparison, not something the thesis tested.

> Related: [Development overview](development-overview.md) · [Architecture](../overview/layers-and-modules.md) · [Security](../backend/security/security.md)

## At a glance

There are 29 decisions, numbered D1 to D29. They fall into five groups, and by what they protect they fall into four priorities.

| Group | Decisions | What they decide |
|---|---|---|
| [Data and search](#data-and-search) | D1 to D6 | RAG, the database, the vectors, fusion, reranking, languages |
| [Document processing](#document-processing) | D7 to D12 | prose and tables, columns, splitting, sizes, identifiers |
| [Generation](#generation) | D13 to D16 | the model client, the prompt, the context, the language |
| [Security](#security) | D17 to D25 | layers, limits, sessions, access, fallbacks |
| [Performance](#performance) | D26 to D29 | the cache, streaming, warm-up, the call budget |

| Priority | Decisions | What it means |
|---|---|---|
| Accuracy | D1, D3, D5, D7, D8, D10, D14 | the answer must be correct, because a wrong price or deadline has consequences |
| Security | D15, D17 to D24 | the system must survive misuse on a public address |
| Availability | D25, D26, D27, D28, D29 | the system must keep answering, quickly, when parts fail |
| Maintainability | D12, D13, D19 | the system must stay easy to change |

Two decisions do not line up exactly between the two tables. D25 (a fallback instead of a crash) belongs to the Security group, but it counts towards availability. D16 (the language directive) is not listed under any priority.

### How to read the tables

Each row is one decision. **Reason** says why it was chosen. **Alternatives** says what else could have been done (marked "in general" where the thesis did not test it). **Cost** says what is paid for the choice. Not every table has all the columns: where there is no Alternatives column, or no Cost column, the thesis gives only the reason, or the reason and the cost.

## Data and search

Where explained: [The Qdrant collection](../backend/qdrant-collection.md), [Rewrite and translation](../backend/rewrite-and-translation.md).

| # | Decision | Reason | Alternatives (in general) | Cost |
|---|---|---|---|---|
| D1 | RAG instead of a direct model | a model hallucinates, its knowledge is frozen, and for prices and deadlines a mistake has consequences | fine-tuning, search only | more parts that can fail, and the quality depends on the search |
| D2 | Qdrant | it searches by similarity and allows several vectors per point | pgvector, FAISS, Elasticsearch | an additional service |
| D3 | Two vectors (dense + BM25) | dense catches synonyms, BM25 catches exact data | dense only | double vectorization and a larger index |
| D4 | RRF for fusion | the scores are not comparable, and RRF uses only the rank | weighted summing | it loses the information about how much closer one result is than another |
| D5 | Cross-encoder reranking | "close" does not mean "relevant" | no reranking | it is more expensive, so it runs only over a narrowed set |
| D6 | A multilingual embedding and translation of the question | the documents are in Macedonian, students ask in several languages, and BM25 depends on the language | Macedonian only | translation is an additional step |

## Document processing

Where explained: [Document ingestion](../backend/document-ingestion.md), [Processing and storage](../backend/processing-and-storage.md).

| # | Decision | Reason | Risk or cost |
|---|---|---|---|
| D7 | Prose and tables separately | in a table the meaning is in the position | two modules to maintain |
| D8 | Columns from coordinates, not from a given schema | the UGD documents have no single structure | it relies on the heuristic that a table row contains a digit |
| D9 | "No header = a continuation" | a header appears only once | two different tables without headers would be merged |
| D10 | Splitting by structure | mechanical cutting breaks thoughts apart | a threshold is needed (at least 3 occurrences of "Член N") |
| D11 | Sizes of 1000, 800 and 350 words and 15% overlap | a compromise between context and noise | it has to be measured |
| D12 | A stable ID and `delete_by_source` | idempotence (ingesting again creates no duplicates) and no outdated chunks | the replacement is by source name |

## Generation

Where explained: [Question flow](../backend/question-flow.md), [Prompt injection](../backend/security/prompt-injection.md).

| # | Decision | Reason |
|---|---|---|
| D13 | An OpenAI-compatible client | many providers follow the same standard, so switching provider means changing the URL and the key |
| D14 | A low `temperature` and a strict system prompt | less randomness, closer to the context |
| D15 | The context in `<context>` and `<doc>` with escaping | a document cannot "close" a block and insert a false instruction |
| D16 | A language directive and detection of Macedonian Latin | the documents are in Macedonian, and `langdetect` mixes Latin with Croatian and Serbian |

## Security

Where explained: [Security](../backend/security/security.md), [Threat model](../backend/security/threat-model.md), [Rate limiting](../backend/security/rate-limiting.md), [Input protection](../backend/security/input-protection.md).

| # | Decision | Reason |
|---|---|---|
| D17 | Five layers, not one | no single filter is perfect |
| D18 | Neutralize, do not refuse (for questions) | most students are well-intentioned |
| D19 | A shared `_INJECTION_RE` | one list to maintain, and a change strengthens both points |
| D20 | Two limiters (per IP and per session) | a campus sits behind one address (NAT), so a strict per-IP limit alone would block everyone |
| D21 | `X-Forwarded-For` read from the right | the left part is written by the client |
| D22 | Server-issued, signed sessions | identifiers made up by the client would cancel the limit |
| D23 | No sign-in | open to prospective students, but there is no identity |
| D24 | `/metrics` closed without a key, and a key comparison without a timing leak | secure by default |
| D25 | A fallback instead of a crash | the failure of a helper service must not bring the system down |

{% hint style="warning" %}
**Intent versus the current state.** A decision describes what was chosen, and some are not fully in force in the code yet: D19 (the code still has two copies of the regular expression and of the fingerprints), D22 (`guard` uses `session_id` before checking its signature), and D28 below (the warm-up does not run on the production Space). See [Limitations](../deployment/limitations.md) for the full list and for what has been proposed.
{% endhint %}

## Performance

Where explained: [Optimization](../deployment/optimization.md), [Capacity and performance](../deployment/capacity-and-performance.md).

| # | Decision | Reason | Cost |
|---|---|---|---|
| D26 | A cache with TTL and LRU | the information changes, and the memory is limited | an old answer can be returned until the TTL expires |
| D27 | Streaming (SSE) and `redact` | the user does not wait at an empty screen | the text is checked after it has already been sent, so it may have to be replaced (`redact`) |
| D28 | Warm-up of the models at start | the first student does not wait for loading | a longer start |
| D29 | A global limit on calls to the model | the model is the most expensive and the most vulnerable resource | one attack can exhaust the quota for everyone |

## Summary by priority

| Priority | Decisions | In one sentence |
|---|---|---|
| Accuracy | D1, D3, D5, D7, D8, D10, D14 | search both by meaning and by exact words, keep tables intact, and keep the model close to the documents |
| Security | D15, D17 to D24 | several layers instead of one filter, and limits and sessions that a client cannot forge |
| Availability | D25, D26, D27, D28, D29 | fallbacks, a cache, streaming, a warm start, and a cap on the model calls |
| Maintainability | D12, D13, D19 | stable identifiers, a replaceable model provider, and one shared list for the injection patterns |