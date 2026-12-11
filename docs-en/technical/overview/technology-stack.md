---
description: "The tools AskUGD is built with, and the reason each one was chosen: language, framework, vector database, embeddings, reranking, PDF tools, the model client, cache and the widget."
---

# Technology stack

[← Back to Technical documentation](../technical-home.md)

This page lists the tools that AskUGD uses and, more importantly, **why each one was chosen**. A tool is never chosen alone. It is chosen because it solves one problem that the system has. Read the table first, and then the sections that explain the choices.

> Related: [Layers and modules](layers-and-modules.md) · [Architecture overview](architecture-overview.md) · [Source data and strategy](data-sources.md) · [Configuration](../deployment/configuration.md)

## At a glance

| | |
|---|---|
| Backend | Python and FastAPI |
| Database | Qdrant, with several vectors per point |
| Search | e5 (dense) and BM25 (sparse), then a cross-encoder rerank |
| PDF tools | PyMuPDF for text, pdfplumber for tables |
| The model | Any provider with an OpenAI-compatible API |
| Optional | Redis for shared state |
| Delivery | SSE streaming to a TypeScript widget |
| Languages | A multilingual embedding model, and search in the original and translated question |

## 1. The full table

| Layer | Technology | Reason for the choice |
|---|---|---|
| Backend language | **Python** | A rich ecosystem for NLP, ML and AI |
| Web framework | **FastAPI** | Speed, built-in async, automatic validation of the input |
| Vector database | **Qdrant** | Search by similarity; several vectors per point (needed for hybrid search) |
| Dense vectors | **e5** (multilingual, 1024-d) | The same meaning in different languages gives close vectors |
| Sparse vectors | **BM25** (with an IDF modifier) | Exact codes, amounts and dates |
| Reranking | **cross-encoder** | Looks at the question and the passage together, so it is more precise |
| PDF text | **PyMuPDF** (`fitz`) | Rebuilds text from the instructions in a PDF |
| PDF tables | **pdfplumber** | The geometry of cells (coordinates) |
| LLM client | **OpenAI-compatible** | The provider is replaced by changing a URL and a key |
| Cache and state (optional) | **Redis** | State shared between several worker processes |
| Transport | **SSE (Server-Sent Events)** | Streaming of the answer |
| Frontend | **TypeScript** web widget | Contains no search or generation logic |

## 2. The choices, explained

### 2.1 Python and FastAPI

**What it is.** Python is the language of the backend. FastAPI is the framework that receives the requests.

**Why it was chosen.** Almost every tool for language processing, machine learning and AI has a Python library, so the system can use them directly. FastAPI is fast, has **async** built in (many requests can wait for the database or the model at the same time), and **checks the input automatically**, so wrong requests are refused before they reach the logic.

**Watch out.** The models that run inside the process (embeddings, reranking) are heavy. This is why the application warms them up at the start. See [Layers and modules](layers-and-modules.md).

### 2.2 Qdrant

**What it is.** The vector database. It stores the chunks of the documents and finds the ones most similar to a question.

**Why it was chosen.** It searches **by similarity**, and it can keep **several vectors in one point**. This second feature is the important one: a chunk needs both a dense vector (meaning) and a sparse vector (exact words) so that hybrid search works.

### 2.3 Dense vectors: e5

**What it is.** An embedding model. It turns a text into a list of 1024 numbers (a vector) that stands for its meaning.

**Why it was chosen.** It is **multilingual**: the same meaning in different languages gives close vectors. A student can ask in English and still find a document written in Macedonian.

### 2.4 Sparse vectors: BM25

**What it is.** A classic method that counts how well the exact words of the question match the words of a passage. The IDF modifier makes rare words count more than common ones.

**Why it was chosen.** Meaning search is weak at **exact** things such as codes, amounts and dates. BM25 is strong at them. The two methods cover each other's weakness, and their results are joined (RRF).

| | Dense (e5) | Sparse (BM25) |
|---|---|---|
| Finds | Similar meaning | The same words |
| Good for | "How do I enrol?" | A code, an amount, a date |
| Weak at | Exact numbers and codes | Different words with the same meaning |

### 2.5 Reranking: cross-encoder

**What it is.** A model that reads the question and a passage **together** and gives them a score.

**Why it was chosen.** The first search is fast but rough. The cross-encoder looks at the question and the passage as a pair, so it orders the best passages more precisely. If it is not available, the system uses the order from the hybrid search (see [Architecture overview](architecture-overview.md)).

### 2.6 PDF tools: PyMuPDF and pdfplumber

**What it is.** Two libraries, each for one job.

| Tool | Job | Why |
|---|---|---|
| **PyMuPDF** (`fitz`) | Reads the text | Rebuilds the text from the instructions in a PDF |
| **pdfplumber** | Reads the tables | Gives the geometry of cells (coordinates), so the position of each value is known |

**Why two tools.** In text the meaning is in the order of the words, and in a table it is in the position. See [Source data and strategy](data-sources.md).

### 2.7 The LLM client: OpenAI-compatible

**What it is.** The client that talks to the language model, using a request format that many providers accept.

**Why it was chosen.** The provider can be replaced by **changing a URL and a key**, without changing the code. Today the model is `openai/gpt-oss-120b` on Groq (see [AI assistant](ai-assistant.md)).

### 2.8 Redis (optional)

**What it is.** A fast store that several processes can share.

**Why it was chosen.** With more than one worker process, the cache, the history and the rate limits must be **shared**. Without Redis, they live in the memory of one process. If Redis is not available, the rate limiter falls back to memory.

### 2.9 SSE

**What it is.** Server-Sent Events: the server sends data to the browser piece by piece over one open connection.

**Why it was chosen.** The student sees the answer appear as it is written, instead of waiting for the whole answer. It is a simple, one-way channel, which is exactly what streaming an answer needs.

### 2.10 The TypeScript widget

**What it is.** The chat window on the website.

**Why it was chosen.** It contains **no search or generation logic**. It only sends the question and shows the answer. This keeps the secret parts on the server and lets the backend change without changing the widget.

## 3. Multilingual support

The documents are in Macedonian, but students, especially foreign students, ask in other languages. For this reason a **multilingual embedding model** is used: "enrollment" and "упис" get close vectors. The question is searched in both the **original** and a **translated** version.

{% hint style="info" %}
The word "упис" above is Macedonian and is shown only to explain the idea. In the real system the documents and many answers are in Macedonian (Cyrillic).
{% endhint %}

| Student asks in | Documents are in | How it is found |
|---|---|---|
| English | Macedonian | The multilingual vector matches the meaning, and the translated question adds a second search |
| Macedonian, Cyrillic | Macedonian | Direct match |
| Macedonian, Latin letters | Macedonian | The question is transliterated, and then matched |

## 4. What can be replaced, and how easily

| Part | Can it be replaced? | What changes |
|---|---|---|
| The LLM provider | Easily | A URL, a key and a model name in the configuration |
| Redis | Easily | It is optional. Without it, state lives in memory |
| The embedding model | With work | The collection must be built again, because the vectors change |
| The reranker | Easily | The system already works without it |
| Qdrant | With effort | The search code and the collection logic change |
| The widget | Easily | The backend only sees the API and the SSE events |

## 5. Where to look when something goes wrong

| Symptom | Tool to suspect |
|---|---|
| The answer is slow at the very first request | The models are not warmed up yet |
| A code or an amount is not found | BM25 / the sparse vector |
| A question in another language finds nothing | The embedding model, or the translation step |
| The best passage is not first | The reranker, and whether it was available |
| A table gives wrong numbers | pdfplumber, and how tables are extracted |
| The answer does not arrive piece by piece | SSE, and what stands between the server and the browser |
| Limits behave differently with several workers | Redis (or the lack of it) |

## 6. Frequently asked questions

**Why not use only meaning search?** It misses exact codes, amounts and dates. BM25 covers these cases.

**Why not use only BM25?** It cannot match different words that have the same meaning, and it cannot work across languages.

**Why is there a reranker if there is already a search?** The search is fast but rough. The reranker is slower but more precise, so it is used on a small set of passages.

**Why is Redis optional?** A single process works fine with memory. Redis is needed only when several worker processes must share the cache, the history and the limits.

**Can I use another language model?** Yes. Any provider with an OpenAI-compatible API works. Change the URL, the key and the model name. See [Configuration](../deployment/configuration.md).

**Why is the widget so simple?** All the logic stays on the server, so it can be protected and changed in one place.

**Next:** [AI assistant](ai-assistant.md)