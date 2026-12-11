---
description: "The general picture of AskUGD: the problem it solves, the idea behind it, the parts it is made of, the main design decisions and the limits of the system."
---

# System overview

[← Back to Technical documentation](../technical-home.md)

This page explains AskUGD as a whole: which problem it solves, which idea it is built on, which parts it is made of, and why it was designed this way. It is the place to start. The pages in the cards below then go deeper into each part.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Requirements analysis</strong></td><td>Who uses the system, what it must do, and how well it must do it.</td><td><a href="requirements.md">requirements.md</a></td></tr><tr><td><strong>Theoretical background</strong></td><td>The ideas behind it: RAG, embeddings, the vector database and hybrid search.</td><td><a href="theory.md">theory.md</a></td></tr><tr><td><strong>Source data and strategy</strong></td><td>Where the documents come from, why they are hard to read, and how they are prepared.</td><td><a href="data-sources.md">data-sources.md</a></td></tr><tr><td><strong>Architecture overview</strong></td><td>Two independent phases, ingestion and question, and the path of one question.</td><td><a href="architecture-overview.md">architecture-overview.md</a></td></tr><tr><td><strong>Layers and modules</strong></td><td>Which module is responsible for which job.</td><td><a href="layers-and-modules.md">layers-and-modules.md</a></td></tr><tr><td><strong>Technology stack</strong></td><td>The tools that are used, and the reasons for choosing them.</td><td><a href="technology-stack.md">technology-stack.md</a></td></tr></tbody></table>

> Related: [AI assistant](ai-assistant.md) · [Question flow](../backend/question-flow.md)

## At a glance

| | |
|---|---|
| What it is | An assistant that answers questions about UGD, using official documents |
| The problem | Information is spread over many PDFs and web pages, in tables and in a language that is hard for new students |
| Main idea | **RAG**: search the documents first, then answer only from what was found |
| Two phases | Ingestion (offline) and Question (real time) |
| Why it is built this way | Accuracy is mandatory, so every part protects it |
| Who it is for | Students and future students, with a focus on foreign students |
| What it never does | Invent an answer when the documents do not have one |

## 1. The problem

**What it is.** A student who wants to know a deadline, a fee or a procedure has to find the right document first. The information is not in one place and not in one format. It is in regulations, price lists, admission calls, academic calendars and on web pages. Much of it is in tables, some of it runs over several pages, and part of it changes every year.

**Who feels this most.** Future students and **foreign students**. They often do not know how the documents are organized, and the documents are not written in their language. The student office also feels it, because it answers the same routine questions again and again.

**Why a normal chatbot does not solve it.** A language model on its own writes confident answers, even when it does not know. For a fee or a deadline, a confident wrong answer is worse than no answer, because it can cost a student money or a place. So the solution must be able to prove where each answer comes from.

## 2. The idea: answer only from the documents

**What it is.** AskUGD uses **RAG** (retrieval-augmented generation). The system does not ask the model to remember facts. It does this instead:

1. It **searches** the store of official documents for the passages that match the question.
2. It gives only those passages to the language model.
3. The model **writes the answer from them**, in the language of the question, and the answer shows its sources.
4. If nothing relevant is found, the model is **not called at all**, and the student gets a clear "no information" message and a pointer to the office.

| A model alone | AskUGD (RAG) |
|---|---|
| Answers from memory | Answers from passages that were just found |
| Can invent a deadline | Cannot add what is not in the passages |
| Cannot show where a fact comes from | Every answer has sources |
| Old facts stay until the model is retrained | A document is replaced, and the next answer is current |

**Why it matters.** The knowledge lives in a database that people can check, extend and refresh. It is not hidden in the weights of a model.

{% hint style="info" %}
The real system answers in the language of the question, including Macedonian (Cyrillic). The examples and descriptions on these pages are in English only for this documentation.
{% endhint %}

## 3. The two phases

**What it is.** The system does two different jobs at two different times.

```mermaid
flowchart LR
    D[Official documents] -->|Phase 1: ingestion, offline| Q[(Qdrant)]
    S[Student question] -->|Phase 2: question, real time| R[Search]
    Q --> R
    R --> A[Language model writes the answer]
    A --> O[Answer with sources]
```

| | Phase 1: Ingestion | Phase 2: Question |
|---|---|---|
| When | Offline, when documents change | Every time a student asks |
| What it does | Reads the documents, cleans them, cuts them into chunks and stores them | Finds the right chunks and writes the answer |
| Touches the database | Writes | Reads |
| Does speed matter | No | Yes |

**Why it matters.** The two phases meet **only in the database**. This means the documents can be refreshed **while the system is serving students**, and each phase can be tested, run and scaled on its own. The details are in the [Architecture overview](architecture-overview.md).

## 4. What the system is made of

**What it is.** Four large parts, each with one job.

| Part | Its job | More |
|---|---|---|
| **The widget** (frontend) | The chat window that the student sees. It sends the question and shows the answer piece by piece | Frontend documentation |
| **The API** (backend) | Receives the question, checks it, finds the passages and builds the answer. Protects the system with limits and sessions | [Question flow](../backend/question-flow.md) |
| **The database** (Qdrant) | Stores the chunks of the documents and finds the ones that match a question | [Source data and strategy](data-sources.md) |
| **The language model** | Writes the answer from the passages that were found | [AI assistant](ai-assistant.md) |

Alongside these four runs the **ingestion process**, which prepares the documents and puts them in the database. The student never sees it, but everything depends on it.

## 5. How one question travels

The whole path is described step by step in the [Architecture overview](architecture-overview.md). In short:

| Stage | What happens |
|---|---|
| Entry | The question is checked: size, origin, limits per IP and per session |
| Shortcuts | A greeting or a repeated question is answered at once, without search and without the model |
| Search | Meaning search and exact-word search are joined, and the best passages are chosen |
| Answer | The model writes the answer only from those passages |
| Check | The answer is checked for leaks, and only a clean answer is saved |
| Delivery | The answer arrives piece by piece, with its sources |

**Why the shortcuts matter.** Search and the model are the most expensive steps. A system that skips them when it can is faster and cheaper.

## 6. The main design decisions

| Decision | Why | What it costs |
|---|---|---|
| The model answers only from retrieved passages | Accuracy and sources | An extra search step on every question |
| Prose and tables are processed separately | In a table, the meaning is in the position | Two processing flows to maintain |
| Meaning search and exact-word search are joined | Questions about meaning and about exact codes and amounts both work | Two indexes to keep |
| No login for visitors | Anyone can ask, even before enrolling | Protection must come from signed sessions and limits |
| Ingestion is separate from questions | Safe refresh in real time | Two processes to run |
| The language model is behind a standard client | The provider can change by changing a URL and a key | Some provider features are not used |

**Why it matters.** Each decision helps one requirement and costs something for another. The architecture is the balance between them.

## 7. How the system stays safe and reliable

* **Against manipulation.** Five layers protect against prompt injection. Documents are cleaned when they are ingested, the context is marked as data, and the answer is checked before it is saved. See [Prompt injection protection](../backend/security/prompt-injection.md).
* **Against overload and misuse.** Limits per IP address and per session, a limit on the size of a request, and a global limit on calls to the model.
* **When a part fails.** The system uses a weaker mode instead of stopping. For example, if the rerank model is not available, the order from the hybrid search is used. If Redis is not available, the limiter uses memory.

## 8. What the system does not do

It is as important to know the limits.

| It does not | Why |
|---|---|
| Answer from general knowledge | It could invent facts, so it answers only from the documents |
| Replace the student office | It points to the office when there is no information |
| Know about a document that was never ingested | If a document is not in the database, the system cannot find it |
| Make decisions for the student | It gives information from official documents, not advice about what to do |

## 9. Where to start

| If you want to … | Start with |
|---|---|
| Understand why the system exists and what it must do | [Requirements analysis](requirements.md) |
| Learn the ideas it is built on | Theoretical background |
| Understand why documents are hard to read | [Source data and strategy](data-sources.md) |
| See the full path of one question | [Architecture overview](architecture-overview.md) |
| Find out where a piece of code lives | [Layers and modules](layers-and-modules.md) |
| Learn how the answer is written | [AI assistant](ai-assistant.md) |
| Know which tools to install or replace | [Technology stack](technology-stack.md) |

## 10. A few key terms

| Term | In simple words |
|---|---|
| **RAG** | Retrieval-augmented generation: find the passages first, then write the answer from them |
| **LLM** | The language model that writes the answer |
| **Ingestion** | Preparing the documents and putting them in the database, offline |
| **Chunk** | One piece of a document that is stored and searched on its own |
| **Embedding** | A list of numbers that stands for the meaning of a text |
| **Qdrant** | The vector database where the chunks are stored |
| **Hybrid search** | Meaning search and exact-word search used together |
| **SSE** | The way the answer is sent to the widget piece by piece |

## 11. Frequently asked questions

**Do I need to read all six pages?** No. The table in section 9 shows where to start for each goal, and each page can be read alone.

**Where does the knowledge of the system come from?** Only from the official documents in the database. It is not in the model.

**What happens when a document changes?** It is ingested again. The old version is replaced, not added to, so the next answer uses the new one.

**Why does the system sometimes say it has no information?** Because the search found nothing relevant. This is on purpose. A clear "no information" is better than a guess.

**Is the system only for students?** The main group is students and future students, with a special focus on foreign students. The student office also benefits, because it gets fewer repeated questions.

**Where are the API, security and deployment explained?** In the other parts of the [technical documentation](../technical-home.md).

**Next:** [Requirements analysis](requirements.md)