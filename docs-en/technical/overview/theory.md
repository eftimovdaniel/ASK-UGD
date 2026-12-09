---
description: "Theoretical background: NLP, embeddings, the vector database, LLM and RAG"
---

# Theoretical background

[← Back to Technical documentation](../technical-home.md)

The system relies on interconnected areas: natural language processing, vector representation of text, similarity search, large language models and, as the whole that unites them, **RAG**. Each part ends with how the concept is applied in AskUGD.

## 1. Natural language processing (NLP)

An area of artificial intelligence about how computers understand, process and generate human language. The challenge: language is ambiguous, contextual and full of nuances, while the computer works only with numbers.

Basic steps for preparing text:

| Step | What it does |
|---|---|
| Tokenization | splits the text into smaller units (tokens) |
| Normalization | brings the text into a consistent form |
| Historically: removing common words, reducing to the base form | used by the classical methods |

Development: manual rules → statistical methods → deep learning → **transformers**, which capture the context and the relationships between words.

**In AskUGD:** NLP appears in two places: (1) when the documents are prepared (cleaning invalid and invisible characters), (2) when a question is asked (normalization of the question before the search).

## 2. Vector representation (embeddings)

An embedding is a sequence of numbers that represents the meaning of a text (a word, a sentence, a paragraph) in a multidimensional space. Texts with similar meaning get **close** vectors.

```
"упис на семестар"        → [0.12, -0.40, 0.07, ...]   (semester enrolment)
"запишување на семестар"  → [0.11, -0.38, 0.09, ...]   ← close (similar meaning)
"рок за испит"            → [-0.30, 0.22, 0.51, ...]   ← far (exam deadline)
```

(An illustration, not real values.)

**Multilingual models** are trained on several languages at the same time: the meaning, not the language, determines the position. "enrollment" and "упис" end up close to each other.

**In AskUGD:** a multilingual model (e5, 1024 dimensions) for every passage and every question. This is why an international student can ask in their own language and find information from a Macedonian document.

## 3. The vector database and similarity search

Classical databases look for an **exact match**; vector databases look for the **closest vectors**.

* The measure: most often **cosine similarity**, how much two vectors point in the same direction.
* Because there are many vectors, structures for **approximate** search are used (without comparing with every vector).
* **Hybrid search:** semantic search catches synonyms, but it can miss exact strings (codes, numbers); for this reason it is combined with keyword search, and the results are merged into one ranked list.

**In AskUGD:** Qdrant. Every passage has two vectors (dense + BM25), merged with RRF. Details: [Qdrant collection](../backend/qdrant-collection.md).

## 4. Large language models and hallucination

An LLM is a model trained on huge amounts of text that understands questions and generates readable text. The essential limitation: **hallucination**, generating facts that sound convincing but are not accurate. The causes:

1. the model does not "know" facts, but predicts the most likely next text;
2. its knowledge is limited to the moment of training and does not contain the up-to-date data of one institution.

For prices, deadlines and procedures this is unacceptable.

**In AskUGD:** the LLM is used **only for the final wording** of the answer, under strict instructions to answer exclusively from the given excerpts. Access is through an OpenAI-compatible client, so the model can be changed without changing the code.

## 5. RAG: generation supported by search

Instead of the model answering from general, static knowledge, a step of **search before generation** is introduced. The system first finds relevant excerpts from its own knowledge, and then gives them to the model with a clear task: answer only on the basis of them.

```
        PREPARATION PHASE (once)                  WORKING PHASE (for every question)
 documents → passages → vectors → database   question → vector → search → LLM → answer
```

| Advantage | Explanation |
|---|---|
| Grounded answer | based on real, up-to-date documents |
| Verifiability | the source can be shown |
| Up-to-date knowledge | the knowledge lives in a database that is refreshed, not in the weights of the model |
| Lower risk of invention | drastically reduced |

**In AskUGD:** the [two phases](architecture-overview.md) are independent and meet only in the database.

## Summary: from concept to module

| Concept | Module/component |
|---|---|
| NLP cleaning | `pdf_loader.clean_text`, `sanitize_question` |
| Embeddings | `vectorstore` (e5, prefixes `passage:`/`query: `) |
| Vector database | Qdrant, collection `AskUGD` |
| Keyword search | BM25 sparse vector |
| Merging | RRF (`FusionQuery`) |
| Reordering | `rerank.py` (cross-encoder) |
| LLM | `generator.py` |
| Whole RAG flow | `pipeline.py` |
