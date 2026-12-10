---
description: "Three optimizations that change speed and efficiency but not quality: the answer cache, streaming and model warm-up, how each one works, what it does not cover, and how to check it."
---

# Optimization

[← Back to Technical documentation](../technical-home.md)

AskUGD has three optimizations. All three **change the speed and the efficiency, not the quality** of the answers: the same documents, the same search, the same model, only less waiting and fewer calls to the model.

The sequence of a question: the student asks → the backend checks the cache → **if the answer is there**, the stored answer is returned immediately; **if not**, the question goes to the search and the LLM, the new answer is **stored**, and it is returned as a stream.

## At a glance

| Optimization | What it does | Where | Effect | Where it does not help |
|---|---|---|---|---|
| Answer cache | Frequent questions are answered from memory, with no call to the model | `cache.py` | saves time and LLM calls (and quota) | follow-up questions and other languages |
| Streaming | The answer appears word by word | `stream_generate`, SSE | a faster feeling, especially for long answers | the total time does not shrink |
| Warm-up | The heavy models are loaded in advance | at server start | the first student does not wait | not run on the production Space |

The system also stays usable when a part fails (see [Resilience](#resilience)), and it can be observed from the outside (see [Observability](#observability)).

## 1. The answer cache (`cache.py`)

### What it is

A cache of finished answers. Frequent questions ("how much does the enrollment per semester cost") are answered from memory, without a new call to the model. This is the only one of the three optimizations that also saves **quota**, because a cache hit makes no LLM call at all.

### How it works

**Structure.** The cache is a dictionary (`_store`) of `key → (time, value)`, kept in order of use (in the style of an `OrderedDict`, with `move_to_end`).

**The key.** The key is the normalized question:

```python
def normalize_key(question: str) -> str:
    return _WS_RE.sub(" ", question).strip().lower()
```

"Колку чини упис?" and "колку чини упис?" → the same key.

**Reading an entry.** This is `get`, line by line:

```python
def get(self, key):
    sega = time.monotonic()
    with self._lock:
        zapis = self._store.get(key)
        if zapis is None:           # no entry
            self.misses += 1
            return None
        vreme, vrednost = zapis
        if sega - vreme > self._ttl:  # expired
            del self._store[key]
            self.misses += 1
            return None
        self._store.move_to_end(key)  # LRU: "fresh access"
        self.hits += 1
        return vrednost
```

| Part | Purpose |
| --- | --- |
| `Lock` | safety with parallel requests |
| TTL check on read | expiry without a separate background thread (lazy expiry) |
| `move_to_end` | the most recently used entries stay; when the cache overflows, the beginning (the oldest) is thrown out |
| `hits/misses` | `hit rate = hits / (hits + misses)` through `/metrics` |

### The policies

| Policy | Purpose |
| --- | --- |
| **TTL** (time-to-live) | the information at UGD changes, so an entry expires (900 s, `CACHE_TTL_SECONDS`) |
| **LRU** | when the cache is full, the least recently used entry is thrown out |
| `Lock` | safety with parallel requests |
| statistics (hits/misses) | measuring effectiveness, available through `/metrics` |

**An LRU example** (capacity 3):

| Action | State (old → new) |
| --- | --- |
| set A, B, C | A, B, C |
| get A | B, C, A |
| set D (full → throw out B) | C, A, D |

### What the key is, and what it is not

The key is the normalized **question** (`kluc_kes`). This has three consequences:

* **The same question in a different spelling hits.** "Колку чини упис?" and "колку чини упис?" share a key.
* **Another language means another key.** There is no sharing between languages. The one exception is Macedonian Latin, which is transliterated, so "Kolku cini upis" and "колку чини упис" share a key.
* **Follow-up questions are not cached.** A question such as "and the deadlines?" depends on the history, so it must not be cached by its text alone. This is why `start_turn` sets `kluc_kes = None` when the session **has a history**, and such turns are never cached.

### Where the cache is stored

| Setup | Where the cache lives |
|---|---|
| Without `REDIS_URL` | in memory, for a single process |
| With `REDIS_URL` | in Redis, so the cache, the history and the rate limiter are shared between worker processes |

If Redis becomes unavailable, the system falls back to memory (see [Resilience](#resilience)).

### Safety

The cache cannot be poisoned by a leaked answer: if a leak is detected, `commit` deletes the entry.

### Choosing the TTL

| TTL | Effect |
| --- | --- |
| Shorter | fresher data, lower hit rate |
| Longer | more hits, a risk of an outdated deadline or price |

{% hint style="warning" %}
**The cache is not cleared after an ingestion.** After a new call for applications is ingested, the cache can keep an old answer until the TTL expires (up to 15 minutes at 900 s). It is advisable to clear the cache after ingestion. There is **no endpoint** for clearing. With Redis, the cache can be cleared by hand:

```bash
redis-cli --scan --pattern 'ans:*' | xargs -r redis-cli del
```
{% endhint %}

### Limits

The cache helps less than it seems, because it only works for the first question in a session, only for the same or a very similar question, and only for 900 seconds. How much it actually saves is measured, not assumed: see `cache_hit_rate` in [Capacity and performance](capacity-and-performance.md).

## 2. Streaming

### What it is

The answer is sent while it is being generated, so it appears word by word. Technically: `stream=True` towards the LLM, plus a generator with `yield`, and the pieces are passed on through SSE.

```python
strim = get_llm_client().chat.completions.create(..., stream=True)
for delce in strim:
    delta = delce.choices[0].delta.content if delce.choices else None
    if delta:
        yield delta
```

### Why it helps

| | What the user waits for |
|---|---|
| Without streaming | `search + complete generation`, before the first character |
| With streaming | `search + time to first token` (time-to-first-token), and the rest flows in |

The total time is almost the same. What changes is what people perceive: they judge the system by when the text starts to appear, not by when it ends. This matters most for long answers (steps, amounts).

### Why a generator

A generator (`yield`) means the server does **not hold** the whole answer in memory while sending it. It is passed on piece by piece, as it comes, to the SSE stream.

### What to keep in mind

* **The average latency from `/metrics` does not include the generation** for streaming, because the response "starts" immediately. For the real time to first token, measure from the outside (see [Capacity and performance](capacity-and-performance.md)).
* **The text is sent before the final check of the answer.** If a leak is found afterwards, the stream ends with a `redact` event, and the client replaces the displayed message (see [Prompt injection](../backend/security/prompt-injection.md)).

## 3. Model warm-up

### What it is

The embedding and rerank models are heavy to load the first time. With warm-up they are loaded **when the server starts, in the background**, so the first student does not wait.

| Without warm-up | With warm-up |
| --- | --- |
| The first student waits for e5 + BM25 + cross-encoder to load | The first real user gets normal speed |
| Unpredictable latency | The latency is paid at the start of the server |

### Limits

* **A short window after a start.** Because the warm-up runs in the background, for the first few seconds after a start the models may not be ready. The fallback logic (rerank → `None`) covers this case for reranking.
* **It does not run on the production Space.** Warm-up (`_warmup`) is part of the local start through `main.py`. The production Space starts `app.py`, so the first question after a wake-up still pays for loading e5, BM25 and the reranker (see [Capacity and performance](capacity-and-performance.md) and [Hugging Face Space](production-docker-nginx.md)).

## Resilience

The optimizations are backed by fallbacks, so a failing part makes the system degrade instead of stopping:

| Failure | Behavior |
| --- | --- |
| network problem towards Qdrant | `_with_retries`: up to 3 attempts |
| rerank unavailable | continues without reranking |
| Redis unavailable | fallback to in-memory |
| database unavailable during a search | a clear error |
| LLM quota exhausted | a message about temporary overload (`budget.py`) |

Note that the Redis fallback changes the behavior: the cache and the limits go back to being per process.

## Observability

* Every request gets an **identifier**, and the processing time is measured.
* Metrics (requests, errors, cache) are available through the protected **`/metrics`**.

The metrics below are an illustrative example of the shape:

```json
{
  "requests": 1534,
  "errors": 12,
  "avg_latency_ms": 2140,
  "hits": 410,
  "misses": 1124
}
```

{% hint style="info" %}
This example only shows the shape. The real fields are: `requests`, `errors`, `avg_latency_ms`, `cache_size`, `cache_hits`, `cache_misses`, `cache_hit_rate`, `cache_backend` (see [GET /metrics](../backend/api/metrics.md)). On the production Space, `/metrics` does not exist.
{% endhint %}

### How to read them

| Signal | What to check |
| --- | --- |
| `hit rate` is low | the TTL and the normalization of the key |
| `errors` are growing | Qdrant and the LLM |
| `latency` is growing | rerank or the LLM is the bottleneck |

## What these optimizations do not do

* They do **not improve the quality** of the answers. A wrong or outdated document still gives a wrong or outdated answer, and a cache can repeat it for up to 15 minutes.
* They do **not remove the model quota** as the bottleneck. They only reduce the calls, and only for repeated first questions.
* They do **not make the production Space faster at waking up**. The cold start is still paid in full there.

## Checklist

- [ ] `cache_hit_rate` read from `/metrics` and compared with what was expected (on a local/Docker run)
- [ ] `CACHE_TTL_SECONDS` chosen on purpose, knowing the cost of an outdated answer
- [ ] The cache cleared after an urgent document correction (with Redis, by the command above)
- [ ] `REDIS_URL` set if there is more than one process
- [ ] Time to first token measured from the outside, not taken from the average latency
- [ ] The cold start of the Space measured separately

## Related pages

* [Capacity and performance](capacity-and-performance.md): where the time goes, how to measure, and the model quota.
* [Limitations](limitations.md): the cache is not cleared after an ingestion, and the metrics are modest.
* [Rewrite and translation](../backend/rewrite-and-translation.md): what the cache does and does not cover.
* [Prompt injection](../backend/security/prompt-injection.md): the output check and the `redact` event during streaming.