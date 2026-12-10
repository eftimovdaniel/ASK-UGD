---
description: "All the structures that flow through AskUGD, from a document to an SSE event: what each one is, which step creates it, its fields and examples, and the things worth knowing when reading the code."
---

# Data models

[← Back to Development](development-overview.md)

This page lists all the structures that flow through the system, from a document to an SSE event. For each one it says what it is, which step creates it, what its fields hold, and gives an example. The values come from the code (`app/models/schemas.py`, `app/core/pipeline.py`, `ingestion/`).

> Related: [Development overview](development-overview.md) · [The Qdrant collection](../backend/qdrant-collection.md) · [API conventions](../backend/api/conventions.md)

## At a glance

| # | Structure | What it is | Created by | Used by |
|---|---|---|---|---|
| 1 | `TableBlock` | a table extracted from a PDF | table extraction (`table_extractor.py`) | the chunker |
| 2 | `Chunk` | a piece of text with its metadata | the chunker (`chunker.py`) | ingestion |
| 3 | Qdrant point | a stored chunk with its vectors | ingestion | the search |
| 4 | `search` result | a found chunk with a score | `search` | `plan` |
| 5 | `Turn` | the state of one question | `start_turn` | `plan`, `commit` |
| 6 | `Ready`, `NeedGenerate` | the result of planning | `plan` | `generate`, `commit` |
| 7 | `Committed` | the final answer | `commit` | the response, the cache |
| 8 | Cache entry | a stored answer | `commit` | `plan` |
| 9 | SSE events | the pieces of the streamed answer | the streaming route | the widget |
| 10 | Session identifier | a signed conversation id | the server | `guard`, `start_turn` |
| 11 | Limiter state | request counters | `guard` | `guard` |
| 12 | Conversation history | the messages of a session | `commit` | `_build_messages` |

## 1. The flow of the data

The structures follow the path of the data: first from a document into the database (ingestion), then from a question to an answer (the request).

```mermaid
flowchart LR
    A["PDF"] -->|table extraction| B["TableBlock / text"]
    B -->|chunker| C["Chunk"]
    C -->|ingestion| D["Qdrant point"]
    D -->|search| E["search result"]
    E -->|plan| F["NeedGenerate"]
    F -->|generate, commit| G["Committed"]
    G -->|streaming route| H["SSE events"]
```

The left half (a PDF to a Qdrant point) happens once, during ingestion. The right half (a search result to SSE events) happens for every question.

### A note on the names in the code

Some names in the code are in transliterated Macedonian. They are real identifiers, so they are kept as they are:

| Name in the code | Meaning |
|---|---|
| `surovo` | raw (the raw text of the question) |
| `prashanje` | question |
| `istorija` | history |
| `kluc_kes` | cache key |
| `parchinja` | chunks (pieces) |

## 2. `TableBlock`: the output of table extraction

**What it is.** One table taken from a PDF, with its text already written one row per line. Tables that continue on the next page are joined into one block.

```python
TableBlock(
    text="[Тарифник, стр. 3–4]\nРед. бр.: 1 | Опис на услугата: Упис на семестар | Шифра: 723019 | Износ: 500\n…",
    section="Тарифник",
    page_start=3,
    page_end=4,
    n_rows=30,
    columns=["Ред. бр.", "Опис на услугата", "Шифра", "Износ"],
    metadata={"extraction_method": "pdfplumber", "source": "tarifnik.pdf"},
)
```

The sample text is in Macedonian, because the documents are in Macedonian.

| Field | Type | Meaning |
|---|---|---|
| `text` | `str` | the first line is a title `[section, p. X–Y]`, then one row per line |
| `section` | `str` | the section above the table |
| `page_start`, `page_end` | `int` | the range of pages (different for tables that span pages) |
| `n_rows` | `int` | the number of data rows |
| `columns` | `list[str]` | the column names |
| `metadata` | `dict` | `extraction_method`, `source` |

## 3. `Chunk`: the output of the splitting

**What it is.** A piece of text of a size suitable for search, together with the metadata that says where it came from.

```python
Chunk(text, {"article_no": "Член 12", "part": 0, …})
```

| Metadata | When | Example |
|---|---|---|
| `article_no` | a regulation | `"Член 12"` |
| `part` | parts of an overlong article | `0, 1, 2` |
| `section` | free text | `"дел 3"` |
| source, title, `url`, language | always | `tarifnik.pdf`, `lang="mk"` |
| strategy | always | articles, paragraphs, table |
| word count | always | `812` |
| content type | always | prose or table |
| columns, pages | tables | `columns`, `page_start`, `page_end` |

## 4. The Qdrant point

**What it is.** What is stored in the database for each chunk: the text, two vectors and the metadata. The same chunk always gets the same `id`, so ingesting it again does not create a duplicate.

| Field | Type | Description |
|---|---|---|
| `id` | `string` | a SHA-256 of the content, formatted as a UUID |
| `dense` | `vector[1024]` | e5, COSINE |
| `bm25` | sparse vector | `indices` and `values` |
| `text` | `text` | the original text of the chunk |
| `source` | metadata | the document it comes from (**indexed**) |
| `title` | metadata | the title |
| `url`, `doc_type`, `lang` | metadata | a link for display; `pdf` or `web`; the language |
| `article_no`, `section`, `part` | metadata | the article, the part of the document, the number of the part |
| `content_type`, `strategy` | metadata | `prose` or `table`; `article`, `paragraph`, `table` |
| tables | metadata | `columns`, `page_start`, `page_end`, `table_index`, `n_parts`, `n_rows`, `extraction_method` |
| `chunk_index`, `word_count`, `ingested_at` | metadata | the position, the word count, the time |

{% hint style="info" %}
The code writes `payload={"text": tekst, **metas[i]}`. Figure 2 of the thesis names the fields `tekst`, `naslov`, `stranici`; in the code the names are `text`, `title`, `page_start`/`page_end`. The names in the code are the correct ones.
{% endhint %}

More about the collection itself is on [The Qdrant collection](../backend/qdrant-collection.md).

## 5. The result of `search`

**What it is.** A chunk found for a question, with its score and metadata.

```python
{"id": "3f2c…", "text": "…", "score": 0.0323, "payload": {"source": "tarifnik.pdf", "title": "Тарифник", …}}
```

| Stage | What the score is | Range |
|---|---|---|
| After the search | **RRF** (the fusion of the dense and the BM25 ranking) | a small number, for example `0.0323`; not a cosine |
| After reranking | the score of the reranker (a sigmoid) | **0 to 1** |

The two scores must not be compared with each other or with the same threshold.

## 6. The state of one question: `Turn`

**What it is.** Everything the system knows about one question while it processes it. It is created by `start_turn`.

| Field | Description |
|---|---|
| `surovo` | the **raw** text of the question (for detecting extraction attempts) |
| `prashanje` | the cleaned question |
| `session_id` | the signed identifier |
| `istorija` | a list of `{"role": "user" or "assistant", "content": "…"}` |
| `kluc_kes` | the normalized cache key, or `None` if it is not cacheable |

`Turn`, `Ready`, `NeedGenerate` and `Committed` are `dataclass`es.

`kluc_kes` is `None` when the session **has a history**, because the same question means something different in context. Such a turn is not cached.

## 7. The result of `plan`

**What it is.** The decision of the planner: either the answer is already known, or a model is needed.

```python
Ready(answer="…", sources=[], cacheable=False)        # a known answer
NeedGenerate(parchinja=[…], sources=[…])              # a model is needed
```

| Result | When | What follows |
|---|---|---|
| `Ready` | a fixed answer, an answer from the cache, or "no information" | the answer is returned without a model call |
| `NeedGenerate` | documents were found | the model generates the answer from the chunks |

`Ready.cacheable` is `False` by default.

## 8. The result of `commit`

**What it is.** The final answer, after the output check, ready to be returned and stored.

```python
Committed(answer="…clean…", sources=[…], scrubbed=False)
```

`scrubbed=True` means that the answer was replaced with a refusal (a leak was detected), and then `sources=[]`.

## 9. A cache entry

**What it is.** A stored answer that is returned for the same first question without calling the model.

```text
key:   "колку чини упис на семестар?"                # normalize_key
value: (time_of_entry, (answer, sources))
```

The key is the normalized question (lowercase, with the whitespace collapsed). An entry expires after the TTL (`CACHE_TTL_SECONDS`, 900 seconds).

## 10. SSE events

**What it is.** The pieces in which the answer is sent to the widget. Each event is a JSON with a `type`.

| `type` | Field | Type |
|---|---|---|
| `sources` | `sources` | `list` (title, url, …) |
| `sources` | `session_id` | `string` |
| `token` | `token` | `string` |
| `redact` | `message` | `string` |
| `error` | `message` | `string` (a general message or "Сервисот е привремено преоптоварен", i.e. "The service is temporarily overloaded") |
| `done` | | |

The order is always: `sources` → `token`* → (`redact`)? → `done`. The sources arrive before the first token, because they are chosen before the writing starts.

## 11. The session identifier

**What it is.** A signed identifier of the conversation. The server issues it and checks the signature, so a made-up identifier is not accepted as valid.

```text
<nonce>-<sig>
nonce = secrets.token_urlsafe(16)        # ~22 characters, can contain "-" and "_"
sig   = HMAC-SHA256(secret, nonce).hexdigest()[:16]
```

The secret is `SESSION_SECRET` (see [Configuration](../deployment/configuration.md)).

## 12. The state of the limiter

**What it is.** The counters used to limit the number of requests per IP address and per session.

| Implementation | Structure | Key |
|---|---|---|
| In memory | `dict[str, deque[float]]` (the times of the requests) | `ip:<address>`, `s:<session>` |
| Redis | a counter with a TTL | `rl:ip:<address>`, `rl:s:<session>` |

More on [Rate limiting](../backend/security/rate-limiting.md).

## 13. The conversation history

**What it is.** The messages of one session, so that a follow-up question ("and the deadlines?") can be understood.

A list of messages per `session_id`. It is appended in `commit` (first `user`, then `assistant`) and given to `_build_messages`. With `REDIS_URL` it is shared between processes.

| Setting | Value | Meaning |
|---|---|---|
| Key | `hist:<session_id>` | where the history is kept |
| `history_ttl_seconds` | `3600` | the history lives for 1 hour |
| `history_max_turns` | `6` | how many of the latest messages are returned (up to `2 × 6` are kept) |
| `history_message_chars` | `1200` | each message sent to the LLM is truncated to this length |
| In memory | at most 5000 sessions | the oldest are deleted, with a cleanup every 60 s |

## Things worth knowing

* **Two different scores.** The search returns an RRF score (small, not a cosine). Only after reranking is the score between 0 and 1.
* **A follow-up question is never cached.** `kluc_kes` is `None` whenever the session has a history.
* **`scrubbed=True` means a refusal.** The original answer is gone, and `sources` is empty.
* **`redact` replaces what is displayed.** It arrives after tokens that were already shown, so the client has to replace the text, not append to it.
* **The same chunk always has the same `id`.** Ingesting it again does not create a duplicate.
* **The code names win.** Where the thesis uses other names for the fields, the names in the code are the correct ones.