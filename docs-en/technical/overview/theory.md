---
description: "Theoretical background: natural language processing, embeddings, the vector database, large language models and RAG, and how each idea is used in AskUGD."
---

# Theoretical background

[← Back to Technical documentation](../technical-home.md)

The system rests on a few connected areas: natural language processing, vector representation of text, search by similarity, large language models and, as the whole that joins them, **RAG**. Each section below ends with how the concept is used in AskUGD, so the theory always has a place in the real system.

> Related: [System overview](system-overview.md) · [Architecture overview](architecture-overview.md) · [Technology stack](technology-stack.md) · [Qdrant collection](../backend/qdrant-collection.md)

## At a glance

| Concept | In one sentence | Used in AskUGD for |
|---|---|---|
| **NLP** | Teaching computers to work with human language | Cleaning documents and normalizing the question |
| **Embeddings** | Text as a list of numbers that stands for its meaning | Finding passages with the same meaning |
| **Vector database** | Search for the nearest vectors, not for exact matches | Qdrant, with two vectors per chunk |
| **LLM** | A model that writes text, but can also invent facts | Writing the final answer only |
| **RAG** | Search first, then write the answer from what was found | The whole flow of a question |

## 1. Natural language processing (NLP)

**What it is.** The area of artificial intelligence about how computers understand, process and produce human language. The challenge is that language is ambiguous, depends on context and is full of nuance, while a computer works only with numbers.

**The basic steps of preparing text.**

| Step | What it does |
|---|---|
| Tokenization | Splits text into smaller units (tokens) |
| Normalization | Brings the text to a consistent form |
| Historical: removing common words, reducing words to a base form | Used by the classic methods |

**How the field developed.** Hand-written rules → statistical methods → deep learning → **transformers**, which capture the context and the relations between words.

**In AskUGD.** NLP appears in two places:

1. When the documents are prepared: cleaning invalid and invisible characters.
2. When a question arrives: normalizing the question before the search.

## 2. Vector representation (embeddings)

**What it is.** An embedding is a list of numbers that stands for the meaning of a text (a word, a sentence, a paragraph) in a space with many dimensions. Texts with a similar meaning get **close** vectors.

```text
"semester enrolment"      → [0.12, -0.40, 0.07, ...]
"registering for a term"  → [0.11, -0.38, 0.09, ...]   ← close (similar meaning)
"exam deadline"           → [-0.30, 0.22, 0.51, ...]   ← far
```

This is an illustration, not real values.

**Why it matters.** The computer does not need the same words. It only compares how close two vectors are. This is how a question can find a passage that uses other words for the same idea.

**Multilingual models.** These models are trained on many languages at the same time. The **meaning**, not the language, decides the position. For example, "enrollment" (English) and the Macedonian word for enrolment end up close to each other.

**In AskUGD.** A multilingual model (e5, 1024 dimensions) is used for every chunk and every question. This is why a foreign student can ask in their own language and still find a fact in a Macedonian document.

## 3. The vector database and search by similarity

**What it is.** A classic database looks for an **exact match**. A vector database looks for the **nearest vectors**.

* **The measure.** Most often **cosine similarity**: how much two vectors point in the same direction.
* **Approximate search.** Because there are very many vectors, special structures are used for **approximate** search, so the question is not compared with every vector.
* **Hybrid search.** Meaning search catches synonyms, but it can miss exact strings such as codes, numbers and amounts. So it is combined with keyword search, and the results are joined into one ranked list.

| | Meaning search (dense) | Keyword search (sparse) |
|---|---|---|
| Finds | Similar meaning | The same words |
| Strong at | Synonyms, other wording | Codes, amounts, dates |
| Weak at | Exact strings | Different words with the same meaning |

**In AskUGD.** Qdrant. Every chunk has two vectors (dense and BM25), joined with RRF. Details: [Qdrant collection](../backend/qdrant-collection.md).

## 4. Large language models and hallucination

**What it is.** An LLM is a model trained on huge amounts of text. It understands questions and writes readable text. Its main limit is **hallucination**: it writes facts that sound convincing but are not true. There are two causes:

1. The model does not "know" facts. It predicts the most likely next text.
2. Its knowledge stops at the time of training, and it does not contain the current data of one institution.

**Why it matters.** For prices, deadlines and procedures this is not acceptable. A confident wrong answer is worse than no answer.

**In AskUGD.** The LLM is used **only to write the final answer**, with strict instructions to answer only from the passages it is given. It is reached through an OpenAI-compatible client, so the model can be changed without changing the code. See [AI assistant](ai-assistant.md).

## 5. RAG: retrieval-augmented generation

**What it is.** Instead of letting the model answer from general, fixed knowledge, a step of **search before generation** is added. The system first finds the relevant passages in its own knowledge, and then gives them to the model with a clear task: answer only from these.

```text
        PREPARATION PHASE (once)                    WORKING PHASE (for every question)
 documents → chunks → vectors → database      question → vector → search → LLM → answer
```

| Advantage | Explanation |
|---|---|
| A grounded answer | Based on real, current documents |
| Verifiability | The source can be shown |
| Freshness | The knowledge lives in a database that is refreshed, not in the weights of the model |
| Less risk of invention | Greatly reduced |

**In AskUGD.** The [two phases](architecture-overview.md) are independent and meet only in the database.

## 6. A worked example: one question through the concepts

The question is "How do I enrol for the next semester?". This is an illustrative example.

| Step | Concept | What happens |
|---|---|---|
| 1 | NLP | The question is normalized and checked |
| 2 | Embeddings | The question becomes a vector, and a keyword vector is made |
| 3 | Vector database | The nearest chunks are found, by meaning and by words |
| 4 | Hybrid search | The two lists are joined into one ranked list |
| 5 | Reranking | A cross-encoder orders the best chunks more precisely |
| 6 | LLM | The model writes the answer from these chunks |
| 7 | RAG | The answer is shown with its sources |

{% hint style="info" %}
The real system answers in the language of the question, including Macedonian (Cyrillic). The example above is in English only for this page.
{% endhint %}

## Summary: from concept to module

| Concept | Module or component |
|---|---|
| NLP cleaning | `pdf_loader.clean_text`, `sanitize_question` |
| Embeddings | `vectorstore` (e5, prefixes `passage:` and `query: `) |
| Vector database | Qdrant, the collection `AskUGD` |
| Keyword search | The BM25 sparse vector |
| Joining | RRF (`FusionQuery`) |
| Reordering | `rerank.py` (cross-encoder) |
| LLM | `generator.py` |
| The whole RAG flow | `pipeline.py` |

## Frequently asked questions

**Why not train a model on the university documents?** Training is costly, it must be repeated whenever a document changes, and it cannot show a source. With RAG, a document is simply replaced.

**What is the difference between a token and a chunk?** A token is a small unit of text for the model, such as a word or part of a word. A chunk is a piece of a document that is stored and searched on its own.

**Why does the system need two kinds of search?** Meaning search finds synonyms but can miss codes and amounts. Keyword search finds exact strings but cannot match different words. Together they cover both.

**What does "approximate" search mean?** The database does not compare the question with every vector. It uses a structure that finds very close ones quickly, and accepts a tiny chance of missing one.

**Can the model still make mistakes?** Yes, but the risk is much lower, because it answers only from the passages it is given, and the answer shows its sources.

**Next:** [Source data and strategy](data-sources.md)