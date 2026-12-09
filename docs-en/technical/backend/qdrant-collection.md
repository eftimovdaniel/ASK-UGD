---
description: >-
  The AskUGD Qdrant collection: configuration and settings, the structure of
  points, dense and BM25 vectors, hybrid search with RRF, local Qdrant and
  Qdrant Cloud, checking and maintenance
---

# The Qdrant collection

[← Back to Backend](backend.md)

The database is the only point shared between the two phases of the backend. Ingestion fills it, and answering reads from it. We use Qdrant, a vector database, for two reasons. First, it searches by similarity between vectors, not by exact text match. Second, it allows several vectors in one point that are searched together, which is a condition for hybrid search.

The picture shows the `AskUGD` collection and one point in it. The upper table is the configuration of the collection: two vectors and an index. The lower one is one point: the ID, the two vectors and a payload with the text and the metadata. The link between them means that one collection contains many points.

The page follows this order: where and how the database is configured, what a collection and a point are, how it is created, why there are two vectors, how it is searched and how the results are merged, then how Qdrant is used locally and in the cloud, how much space it takes and how it is checked. How the points are filled (splitting, IDs, batches) is on the page [Processing and storing](processing-and-storage.md), and what happens to them after the search is in [The flow of a question](question-flow.md).

## 1. Configuration

### How the settings are read

All the backend settings are fields of the `Settings` class in `app/config.py`. They are read with `pydantic-settings`. Every field can be replaced with an environment variable of the same name written in capital letters. For example, the field `qdrant_url` is changed with `QDRANT_URL`. For local development the variables are put in the file `backend/.env` (an example is `backend/.env.example`), and on a server they are set in the environment of the platform.

If there is no variable, the default value from the code is used. An environment variable takes precedence over the `.env` file. For this reason the same code works both locally and in production, and only the settings change.

### Database settings

| Setting             | Default                          | What it controls                                           |
| ------------------- | -------------------------------- | ---------------------------------------------------------- |
| `QDRANT_URL`        | `http://localhost:6333`          | the address of Qdrant                                      |
| `QDRANT_API_KEY`    | none                             | the access key; needed when Qdrant is not local            |
| `QDRANT_COLLECTION` | `AskUGD`                         | the name of the collection                                 |
| `USE_HYBRID`        | `true`                           | whether BM25 is used in addition to the dense vector       |
| `DENSE_MODEL`       | `intfloat/multilingual-e5-large` | the model for dense vectors                                |
| `DENSE_DIM`         | `1024`                           | the size of the dense vector (must match the model)        |
| `SPARSE_MODEL`      | `Qdrant/bm25`                    | the model for the sparse vector                            |

### Search settings

| Setting                    | Default                                     | What it controls                                              |
| -------------------------- | ------------------------------------------- | ------------------------------------------------------------- |
| `CANDIDATE_K`              | `20`                                        | how many candidates the search returns before reranking       |
| `TOP_K`                    | `5`                                         | how many pieces are finally sent to the language model        |
| `RERANK_MODEL`             | `jinaai/jina-reranker-v2-base-multilingual` | the model for reranking                                       |
| `RERANK_THRESHOLD`         | `0.15`                                      | the minimum score (0 to 1) for a piece to stay                |
| `MAX_RETRIEVAL_ITERATIONS` | `3`                                         | how many variants of the question are searched                |

### Which settings must not be changed lightly

Not all settings are equally safe to change. The search settings (`CANDIDATE_K`, `TOP_K`, the threshold) can be changed and tried freely, because they affect only what is read. The settings `DENSE_MODEL`, `DENSE_DIM`, `SPARSE_MODEL` and `USE_HYBRID` affect what the data itself looks like, so changing them requires a new collection. This is explained in section 3.

## 2. Collection and point

### Collection

All the data is in one collection named `AskUGD`. According to the last ingestion, it contains 26,337 pieces from 422 sources (the figure may have changed, check it with the command in section 10).

### Point

The basic unit is a point: one meaningful piece of a document and everything that belongs to it. An illustrative record (the vector values are shortened, and the field names come from `chunker.py`, `chunker_tabeli.py` and `run_ingestion.py`):

```json
{
  "id": "3f2c9a10-5b7e-1c4d-8a22-0f6e1d9b7a45",
  "vector": {
    "dense": [0.0132, -0.0481, 0.0207, "... вкупно 1024 броја ..."],
    "bm25": { "indices": [10234, 88121, 4410], "values": [1.82, 2.41, 0.95] }
  },
  "payload": {
    "text": "[Тарифник, стр. 3–4]\nКолони: Ред. бр., Опис на услугата, Шифра, Износ\nОпис на услугата: Упис на семестар | Шифра: 723019 | Износ: 500 денари",
    "source": "tarifnik.pdf",
    "title": "Тарифник",
    "url": null,
    "doc_type": "pdf",
    "lang": "mk",
    "content_type": "table",
    "strategy": "table",
    "page_start": 3,
    "page_end": 4,
    "part": 0,
    "ingested_at": "2026-..."
  }
}
```

The Macedonian text in the example reads: "... 1024 numbers in total ...", and the text of the piece: "[Price list, pp. 3–4]", "Columns: Ser. no., Description of the service, Code, Amount", "Description of the service: Semester enrolment | Code: 723019 | Amount: 500 denars". The title is "Price list".

The payload is free JSON, and the fields depend on the kind of piece:

| Field                                      | Meaning                                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------------------------- |
| `text`                                     | the original text of the piece                                                               |
| `source`                                   | the source document: the name of a PDF or a URL (indexed)                                    |
| `title`, `url`                             | the title and the link shown in the interface (`url` may be empty)                           |
| `doc_type`, `lang`                         | `pdf`, `web` or `image`; the language                                                        |
| `content_type`, `strategy`                 | `prose` or `table`; `article`, `paragraph` or `table`                                        |
| `article_no`, `section`, `part`            | the article, the part of the document, the order of a sub-piece                              |
| only for tables                            | `columns`, `page_start`, `page_end`, `table_index`, `n_parts`, `n_rows`, `extraction_method` |
| `chunk_index`, `word_count`, `ingested_at` | the position, the number of words, the time of ingestion                                     |
| for local PDFs                             | `ciklus`, `fakultet`, `nasoka` from the structure of the folders                             |

{% hint style="info" %}
The payload is not for the search itself, but for verifiability: every returned answer can be traced back to the official document. The sources the student sees under the answer are composed from `source`, `title` and `url`.
{% endhint %}

For comparison with a classic SQL database:

| Classic SQL database       | Qdrant                                                          |
| -------------------------- | --------------------------------------------------------------- |
| a row in a table           | a point                                                         |
| columns with a fixed schema | the payload (free JSON)                                        |
| an index by value          | an index by vector (approximate search) and payload indexes     |
| `WHERE x = ...`            | a search by similarity and optional filters                     |

## 3. Creating the collection

### What it does

The collection is created only if it does not exist, and at the first real write, not when the server starts. This way `--dry-run` and the quarantine of documents work even without Qdrant.

### Code

```python
def ensure_collection() -> None:
    client = get_client()
    ime = settings.qdrant_collection
    if client.collection_exists(ime):
        return                                    # не се преправа при секое внесување
    retka_konfig = None
    if settings.use_hybrid:
        retka_konfig = {"bm25": models.SparseVectorParams(modifier=models.Modifier.IDF)}
    client.create_collection(
        collection_name=ime,
        vectors_config={"dense": models.VectorParams(
            size=settings.dense_dim, distance=models.Distance.COSINE)},
        sparse_vectors_config=retka_konfig,
    )
    client.create_payload_index(ime, field_name="source",
                                field_schema=models.PayloadSchemaType.KEYWORD)
```

The comment says "it is not rebuilt at every ingestion". The configuration has three parts. The dense vector is called `dense`, has `DENSE_DIM` (1024) numbers and is measured with `COSINE`. The sparse vector is called `bm25` and has the modifier `IDF`. And an index of type `KEYWORD` is made on the field `source`. The names `dense` and `bm25` matter: the same ones are used by `upsert_chunks` when writing and by `search` when searching.

### Why it is like this

The `collection_exists` check is a precaution: ingestion is run often and must not rebuild the existing database. But it also has a consequence that is easy to overlook. The configuration is taken only at creation. If the collection was made with `USE_HYBRID=false`, and later `USE_HYBRID=true` is turned on, the collection has no `bm25` vector and writing will fail. The same applies if `DENSE_DIM` or the model is changed: the existing collection keeps the old size.

### How to change it

To change the configuration (hybrid, model, dimension), a new collection is created, either with another name (`QDRANT_COLLECTION`) or by deleting the old one, and then everything is ingested again. Vectors from different models are not comparable, so mixing them in the same collection is not an option. The collection is deleted with `curl -X DELETE http://localhost:6333/collections/AskUGD`, but first check that you have a way to repeat the ingestion (the PDFs and `sources.yaml`).

## 4. The index on `source`

### What it does

The index of type `KEYWORD` on the field `source` lets Qdrant find all the pieces of one document directly. It is used by `delete_by_source` (deleting before replacement) and by the commands for counting per source.

### Code

```python
client.create_payload_index(ime, field_name="source",
                            field_schema=models.PayloadSchemaType.KEYWORD)

def delete_by_source(source: str) -> None:
    _with_retries(
        lambda: get_client().delete(
            collection_name=settings.qdrant_collection,
            points_selector=models.FilterSelector(filter=models.Filter(must=[
                models.FieldCondition(key="source",
                                      match=models.MatchValue(value=source)),
            ])),
        ),
        f"Qdrant delete за {source}",
    )
```

The last string means "Qdrant delete for {source}".

### Why it is like this

Without an index, `delete_by_source("tarifnik.pdf")` would go through all the points and check the field of each one. With an index it finds the points of that source directly. This is why refreshing one document stays fast even as the database grows. The `KEYWORD` type is the right choice because `source` is compared by exact value, not by text.

## 5. The stable identifier

The ID of a point is a UUID calculated from the content: SHA-256 of `source : index : text`, turned into a UUID. The same piece always gets the same ID, so `upsert` overwrites it instead of making a duplicate, and ingestion can safely be run as many times as you like. The code and the consequences (including the fact that for local PDFs the old pieces have to be deleted manually) are on the page [Processing and storing](processing-and-storage.md), sections 4 and 7.

## 6. Why two vectors

Every point has two vectors, and this is not redundancy, but complementing. Each one covers the weakness of the other.

| Vector             | Strong side                                          | Weak side                                                        |
| ------------------ | ---------------------------------------------------- | ---------------------------------------------------------------- |
| dense (`dense`, e5) | synonyms and related terms ("упис" ≈ "запишување", both meaning "enrolment") | may link close topics that do not contain the exact data |
| sparse (`bm25`)    | exact codes (`723019`), amounts, dates               | blind to synonyms                                                |

### The dense vector

The e5 model turns the text into a sequence of 1024 numbers. Each number is a coordinate in a 1024-dimensional space, and the meaning is encoded in the direction of the vector. Cosine similarity measures the angle between two vectors:

```
cos(a, b) = (a · b) / (‖a‖ · ‖b‖)
```

A value close to 1 means a similar meaning, close to 0 means unrelated. For this reason "упис на семестар" and "запишување на семестар" (both "semester enrolment") end up close together, even though they share few words. The weakness is that the dense vector "rounds off": the question "code 723019" may return pieces for similar services with other codes, because for the model that is similar in meaning.

### The sparse vector

The dictionary is huge, and one piece contains only a small part of it. So the vector has many zeros, and only the non-zero ones are stored: `indices` (which words) and `values` (weights). The IDF modifier gives more weight to rare words: "723019" is rare and weighs a lot, "на" ("of") is common and weighs little. There is no "meaning": "упис" and "запишување" are different indexes. But the exact data (a code, an amount, a date) matches for certain.

### How they behave on concrete questions

| Question                                              | Dense                                              | BM25                   |
| ----------------------------------------------------- | -------------------------------------------------- | ---------------------- |
| "How much does semester enrolment cost?" ("Колку чини запишување на семестар?") | finds the piece with "упис на семестар" (a synonym) | weak (a different word) |
| "What is code 723019?" ("Што е шифра 723019?")        | may confuse similar ones                           | an exact match         |
| "Deadline for exam registration" ("Рок за пријава на испит") | good                                        | good                   |

Student questions are often of both kinds: some are put in their own words, others ask for an exact code or amount. For this reason one is not chosen, and both are used.

## 7. Search and merging the results (RRF)

### What it does

Every question is turned into two vectors (dense and sparse), they are searched separately, and the two lists are merged into one. The code is in `vectorstore.search`:

```python
def search(query: str, limit: int) -> list[dict]:
    gust_vektor = list(_get_dense().embed([_QUERY_PREFIX + query]))[0].tolist()
    if settings.use_hybrid:
        retko_baranje = list(_get_sparse().embed([query]))[0]
        rezultat = _with_retries(
            lambda: get_client().query_points(
                collection_name=settings.qdrant_collection,
                prefetch=[
                    models.Prefetch(query=gust_vektor, using="dense", limit=limit * 2),
                    models.Prefetch(
                        query=models.SparseVector(
                            indices=retko_baranje.indices.tolist(),
                            values=retko_baranje.values.tolist()),
                        using="bm25", limit=limit * 2),
                ],
                query=models.FusionQuery(fusion=models.Fusion.RRF),
                limit=limit, with_payload=True,
            ),
            "Qdrant hybrid search",
        )
    else:
        rezultat = _with_retries(
            lambda: get_client().query_points(
                collection_name=settings.qdrant_collection,
                query=gust_vektor, using="dense", limit=limit, with_payload=True,
            ),
            "Qdrant dense search",
        )
```

The two `Prefetch` entries are the two separate searches, each by its own vector. Then `FusionQuery` with `RRF` merges them into one list. If `USE_HYBRID=false`, only the dense vector is used. The question gets the prefix `query:`, and the documents at ingestion get `passage:` (e5 requires this), while BM25 works on raw text.

### Why `limit * 2`

Each of the two lists returns twice as many candidates as the final `limit`. The reason is that RRF merges two lists that may differ. If each has only `limit` candidates, the merge does not have enough material to choose the best from both. With `CANDIDATE_K = 20`, each list brings 40 candidates, and the best 20 are returned from the merge.

### How RRF works

The scores of the two vectors are not comparable: cosine similarity is something like 0.82, and a BM25 score may be 14.3. So RRF (Reciprocal Rank Fusion) does not look at the scores, only at the rank of the piece in each list:

```
RRF(d) = Σ  1 / (k + rang_i(d))
```

Here `rang` means "rank". The sum is over every list `i` in which the piece appears. A piece that is high in both lists gets the highest score, and a piece that is good in only one stays further behind.

Qdrant uses the rank from zero (the best has 0) and a standard constant `k = 2`. The classic value `k = 60` comes from the original RRF paper, but Qdrant has its own default. The code does not change the constant (`models.Fusion.RRF` has no parameters). From Qdrant version 1.16, `k` can be set through `RrfQuery`.

An example with five pieces:

| Piece | Rank in the dense list | Rank in BM25 | RRF score (k = 2)     |
| ----- | ---------------------- | ------------ | --------------------- |
| A     | 1                      | 2            | 1/2 + 1/3 = **0.833** |
| C     | 3                      | 1            | 1/4 + 1/2 = **0.750** |
| B     | 2                      | 4            | 1/3 + 1/5 = **0.533** |
| E     | none                   | 3            | 1/4 = **0.250**       |
| D     | 4                      | none         | 1/5 = **0.200**       |

Piece A wins because it is high in both lists. C is first in BM25 (it probably contains an exact code), but is third in the dense list, so it is second. E and D, good in only one list, are at the bottom. The rank in the table is counted from 1 for readability, and the formula uses the rank from 0, so "rank 1" means the denominator `2 + 0`.

With `k = 60` the order in this example is the same, but the differences are much smaller (about 0.0325, 0.0323, 0.0318, 0.0159, 0.0156). The smaller `k` is, the more the first places are rewarded.

{% hint style="info" %}
The score (`score`) returned by the hybrid search is an RRF score, not cosine similarity. It is only for ordering and is not compared with a threshold. A threshold exists only afterwards, in reranking (`RERANK_THRESHOLD = 0.15`), which gives a score from 0 to 1.
{% endhint %}

### What happens next

`search` turns the points into plain dictionaries with `id`, `text`, `score` and the whole `payload`:

```python
return [
    {
        "id": str(tocka.id),
        "text": (tocka.payload or {}).get("text", ""),
        "score": tocka.score,
        "payload": tocka.payload or {},
    }
    for tocka in rezultat.points
]
```

From there `retriever.retrieve` merges the results from several variants of the question (the original and the translation) and keeps the best result per ID. Then it reranks the best 20 candidates and keeps 5 (`TOP_K`). The whole flow is on the page about the flow of a question.

### Errors

If the search fails, `_with_retries` tries two more times (pauses of 1 and 2 seconds). If all the variants of the question fail, `RetrievalUnavailable` is raised, and the API returns 503. If the database works but there is no match, an empty list is returned and the assistant answers that it has no information.

## 8. Local Qdrant (Docker)

For development and testing, Qdrant is run locally with Docker Compose, together with Redis:

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "127.0.0.1:6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
    restart: unless-stopped
```

Three things matter here. The port is bound only to `127.0.0.1`, so the database is not reachable from the network. The data is in a named volume (`qdrant_data`), so it survives `docker compose down`. And `docker compose down -v` also deletes the volumes, that is the whole database, which is useful for a clean trial, but dangerous by mistake. The image is `latest`, which means that a new version of Qdrant can arrive unnoticed, so for production it is better to pin the version.

Locally, Qdrant also has a web interface at `http://localhost:6333/dashboard`. In it you can see the collections, their configuration and the points themselves with the payload, which is the fastest way to check whether ingestion did what was expected.

## 9. Qdrant Cloud

### When it is useful

Local Qdrant is good for development, but students use the assistant over the internet, so the database has to be available even when your computer is switched off. One solution is Qdrant Cloud: a managed service where Qdrant runs on someone else's server, and you connect with an address and a key. The code does not change. The only difference is `QDRANT_URL` and `QDRANT_API_KEY`.

The configuration for Render (`render.yaml`) already expects exactly these two variables (`QDRANT_URL` and `QDRANT_API_KEY`, without a value in the file, so that keys are not kept in the repository). This means that the project is prepared for a cloud database, and the values are entered manually in Render.

### Procedure

1. At cloud.qdrant.io an account is created, and in the Clusters section "Create" is chosen with a free (Free) cluster.
2. When the cluster is ready, an API key is created ("API Keys" section on the cluster page). The key is copied immediately and kept safe, like a password.
3. The address of the cluster has the form `https://<cluster-id>.<region>.<provider>.cloud.qdrant.io`, and the key is sent in the `api-key` header.
4. These two values are put in `backend/.env` for ingestion, and in the environment variables on Render for the API:

```
QDRANT_URL=https://xyz-example.eu-central.aws.cloud.qdrant.io:6333
QDRANT_API_KEY=<клучот>
QDRANT_COLLECTION=AskUGD
```

The placeholder `<клучот>` means `<the key>`.

5. Ingestion is run from your computer, as before (`python -m ingestion.run_ingestion`). The models for vectorization run locally, and the result is written to the cloud. The collection is created by itself at the first write.
6. Checking that the connection works:

```bash
curl -s "$QDRANT_URL/collections" -H "api-key: $QDRANT_API_KEY"
```

7. In Render the same `QDRANT_URL` and `QDRANT_API_KEY` are entered, and after a restart `/ready` should return `ready`.

To look at the data, the cluster page has a "Cluster UI" button that opens the same web interface as locally, but for the cloud database.

### Limitations of the free cluster

The free cluster has one node with 0.5 vCPU, 1 GB of RAM and 4 GB of disk. The dense vectors of AskUGD (about 105 MB, see section 11) fit into that, but the real consumption depends on the payload, the BM25 vectors and the Qdrant configuration, so follow the consumption in the Cloud Console. If the database grows beyond the limits, you move to a Standard cluster. The terms (for example what happens to an inactive free cluster) may change, so check them in the Qdrant documentation before relying on the free plan for production.

### Security

The cluster is publicly reachable over the internet, so the key is the only protection. Therefore:

* the key never goes into the repository, into `.env.example` or into the documentation, only into environment variables;
* when the API starts, if `QDRANT_URL` is not local and there is no `QDRANT_API_KEY`, a warning is written to the log;
* if the key leaks in a public place, a new one is created in the Cloud Console and the old one is deleted.

### Local or cloud

| Question     | Local (Docker)                | Qdrant Cloud                              |
| ------------ | ----------------------------- | ----------------------------------------- |
| price        | free, but needs a server      | a free plan, then by consumption          |
| availability | only while the machine runs   | constant                                  |
| maintenance  | you (versions, copies, disk)  | the service                               |
| security     | a port only on localhost      | a key over a public address               |
| when         | development and testing       | production behind Render                  |

## 10. Checking and maintenance

The number of points in the collection:

```bash
curl -s http://localhost:6333/collections/AskUGD | jq '.result.points_count'
```

The number of points from one source:

```bash
curl -s -X POST http://localhost:6333/collections/AskUGD/points/count \
  -H 'Content-Type: application/json' \
  -d '{"filter":{"must":[{"key":"source","match":{"value":"tarifnik.pdf"}}]},"exact":true}'
```

For the cloud, the address is `QDRANT_URL`, and every command also gets `-H "api-key: $QDRANT_API_KEY"`.

For the health of the server, `/ready` of the API only checks whether Qdrant responds (`get_collections`). This does not mean that the collection has data: an empty collection is also "ready". For this reason, after every ingestion check the number of points.

## 11. How much space it takes

A dense vector: 1024 numbers of 4 bytes each (float32) is about 4 KB per point. For 26,337 points that is about 105 MB for the dense vectors alone, without the payload and BM25. For this reason the database fits comfortably in the memory of one server. The real figure depends on the configuration and the quantization of Qdrant, so this is a rough estimate.

## 12. In brief

The `AskUGD` collection stores points with an ID from the content, two vectors (dense for meaning, BM25 for exact words) and a payload with the text and the source. The index on `source` makes refreshing one document fast. The search looks at the two vectors separately and merges them with RRF, where Qdrant uses `k = 2` by default. The configuration of the collection is taken only at creation, so changing the hybrid, the model or the dimension requires a new collection. The database can run locally in Docker or in Qdrant Cloud, and the code changes only with `QDRANT_URL` and `QDRANT_API_KEY`.