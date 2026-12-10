---
description: "Where the time of a single question goes, what the system measures, how to measure the real speed, how many questions the model quota allows, and where the bottlenecks are."
---

# Capacity and performance

[← Back to Deployment](deployment.md)

{% hint style="warning" %}
The project has no measured timings and no measured number of users. This page gives a method for measuring (with a script), formulas that follow from the code, and the places where the bottlenecks are. The numbers in the examples are illustrative. The real ones come from measuring on your own hardware.
{% endhint %}

"How many users can it handle?" has three different answers, because three different things run out: the **model quota** (counted calls), the **processor** (loaded models and search) and the **number of simultaneous connections**. In practice the quota runs out first. The page follows that order: where the time goes, then the quota, then the processor.

## At a glance

| Question | Short answer | Details |
|---|---|---|
| What runs out first? | The model quota, because it counts calls, not users | [Model quota capacity](#model-quota-capacity) |
| How many LLM calls does a question make? | Usually 1, at most 3 | [Where the time goes](#where-the-time-of-a-single-question-goes) |
| Does the system measure its own speed? | Only the average latency and the cache, and not for streaming | [What the system measures](#what-the-system-itself-measures) |
| How do I get the real speed? | Measure from the outside with `measure.py` | [How to measure](#how-to-measure) |
| What limits simultaneous students? | The processor, not the number of threads | [Simultaneous requests](#simultaneous-requests) |
| How much memory is needed? | 4 to 6 GB per process, mostly for the models | [Memory and storage](#memory-and-storage) |

## Where the time of a single question goes

The order below is the order in `pipeline.plan` and `retriever.retrieve`.

| Step | Where | Type of cost | When it happens |
|---|---|---|---|
| Validation, cleaning, limits | `guard`, `sanitize_question` | CPU, negligible | always |
| Fixed intent | `fiksna_namera` | CPU, negligible | always, and it stops here if the message is a greeting or a refusal |
| Cache | `answer_cache.get` | memory (or Redis) | only without history, i.e. the first question in a session |
| Query rewriting | `rewrite_query` | **LLM call** | only for a follow-up question (there is history and rewriting is needed) |
| Translation | `translate_query` | **LLM call** | only if the question is neither in Cyrillic nor in Macedonian Latin (for example English) |
| Embedding of each variant | `vectorstore.search` | CPU (e5-large, BM25) | 1 to 2 times |
| Hybrid search | Qdrant | network and database | per variant (at most `candidate_k = 20` candidates) |
| Reranking | `rerank.rerank` | CPU (cross-encoder) | once, over at most 20 candidates |
| Generation | `generate` / `stream_generate` | **LLM call** (network) | if there are documents |

Three practical conclusions:

* **The number of LLM calls depends on the question.** A Macedonian question in Cyrillic, first in a conversation, makes exactly **one** call (the generation). An English question makes two (translation and generation). A follow-up question makes two (rewriting and generation). The maximum is three.
* **A question with no answer is cheap.** If no document passes the threshold, the model is not called at all (`no_info_msg`).
* **The search does no redundant work.** If the first variant already yields `candidate_k` candidates, the second is not searched (`break`). Reranking is a single call over at most 20 chunks, not one per variant.

The biggest improvement the user perceives is streaming. People judge the system by the **time to first token**, not by the complete answer.

## What the system itself measures

`GET /metrics` (with `X-API-Key`) returns exactly this:

```json
{ "requests": 0, "errors": 0, "avg_latency_ms": 0.0,
  "cache_size": 0, "cache_hits": 0, "cache_misses": 0,
  "cache_hit_rate": 0.0, "cache_backend": "memory" }
```

That is all: the number of requests, errors, the **average** latency and the cache statistics. There are no percentiles (p50, p95), no time to first token and no counter of LLM calls.

There are two important limitations:

* **The latency of streaming is not the real one.** The meter is a middleware around the whole request, but with `/chat/stream` the response "starts" immediately (`StreamingResponse`), while the search and the generation run afterwards, as the generator is consumed. The average therefore mostly describes the short routes, not the time a student actually waits.
* **On the production Space, `/metrics` does not exist.** The Space does not load `main.py` ([Production, Docker and Nginx](production-docker-nginx.md)), so the metrics are not collected at all.

For a real picture, measure from the outside.

## How to measure

The script `measure.py` sends questions to `/chat/stream`, measures the time until the first `token` event and until `done`, and computes p50 and p95. It runs in two rounds: first different questions (no cache hit), then the same questions again (cache hit). It was tried against a fake SSE server, not against the real one.

```python
"""python measure.py URL [N]   (e.g. python measure.py http://localhost:8000 20)"""
import json, statistics, sys, time, urllib.request

URL = sys.argv[1].rstrip("/")
N = int(sys.argv[2]) if len(sys.argv) > 2 else 10
ORIGIN = "https://eftimovdaniel-askugd-frontend.static.hf.space"
# The questions are in Macedonian on purpose: this is what the system is used with
QUESTIONS = [
    "Колку чини упис на семестар?", "Кои документи се потребни за упис?",
    "Кога е рокот за пријавување на испити?", "Како се пишува дипломска работа?",
    "Колку чини партиципација по семестар?", "Што е ЕКТС кредит?",
    "Како да добијам уверение за положени испити?", "Колку чини втор циклус?",
    "Кои се условите за запишување на втор циклус?", "Како се конкурира за стипендија?",
]

def one(question):
    body = json.dumps({"question": question}).encode()
    req = urllib.request.Request(URL + "/chat/stream", data=body, headers={
        "Content-Type": "application/json", "Origin": ORIGIN})
    t0 = time.perf_counter(); first = None
    with urllib.request.urlopen(req, timeout=300) as r:
        for line in r:
            if not line.startswith(b"data:"):
                continue
            event = json.loads(line[5:])
            if event.get("type") == "token" and first is None:
                first = time.perf_counter() - t0
            elif event.get("type") in ("done", "error"):
                break
    return first, time.perf_counter() - t0

def summary(name, data):
    s = sorted(data)
    p95 = s[min(len(s) - 1, int(0.95 * len(s)))]
    print(f"{name}: n={len(s)}  p50={statistics.median(s):.2f}s  p95={p95:.2f}s  max={s[-1]:.2f}s")

first_nc, total_nc, first_c, total_c = [], [], [], []
for i in range(N):
    q = QUESTIONS[i % len(QUESTIONS)] + ("" if i < len(QUESTIONS) else f" ({i})")
    a, b = one(q); first_nc.append(a or b); total_nc.append(b)
for i in range(min(N, len(QUESTIONS))):
    a, b = one(QUESTIONS[i]); first_c.append(a or b); total_c.append(b)
summary("no cache, to first token", first_nc); summary("no cache, total         ", total_nc)
summary("cache,    to first token", first_c);  summary("cache,    total         ", total_c)
```

Three notes on reading the results:

1. **The first request after a start is a special case.** The models are loaded on first use. On a local run through `main.py`, `_warmup` does this in advance. On the Space `_warmup` does not run, so the first question (and the first one after a wake-up) pays for loading e5, BM25 and the reranker. Measure it separately, before running the script.
2. **The cache round only works for repeated questions without history.** The script sends every question in a new session, so the cache applies. The cache lives for 900 seconds.
3. **The measurement does not include the network to the user.** Running from `localhost` and from another continent gives a different time to first token.

## Model quota capacity

This is the real bottleneck. The budget (`LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY`) counts **calls**, not questions (see [Rate limiting](../backend/security/rate-limiting.md)). The number of questions that fit in the quota is:

```text
questions = H / ( (1 − h) × c )
```

| Symbol | Meaning |
|---|---|
| `H` | the budget limit (calls per hour or per day) |
| `h` | the share of questions answered from the cache, from 0 to 1 |
| `c` | the average number of LLM calls for a question that is not in the cache, from 1 to 3 (depends on the language and on follow-ups) |

Fixed intents and "no information" answers do not spend a call, so they do not appear in the formula.

**Example** with the values from `render.yaml` (`100` per hour, `500` per day), illustrative:

| Cache `h` | Calls per question `c` | Questions per hour | Questions per day |
|---|---|---|---|
| 0.0 | 1.0 | 100 | 500 |
| 0.0 | 1.5 | ~67 | ~333 |
| 0.3 | 1.2 | ~119 | ~595 |
| 0.5 | 1.2 | ~167 | ~833 |

Reading the first row: with no cache and one call per question, the hour allows 100 questions and the day allows 500. In the third row, `100 / (0.7 × 1.2) ≈ 119`.

The hourly and the daily limit apply separately, and whichever is reached first stops the traffic. Here `500` per day is less than `24 × 100`, so the daily limit is the one that really restricts all-day traffic, while the hourly limit only smooths out the peaks (for example before an exam session).

{% hint style="info" %}
**The cache helps less than it seems**, for three reasons. It only works for a question without history, so every follow-up conversation bypasses it. The key is a normalized question (`normalize_key`), so only the same or a very similar question hits. And an entry lives for only 900 seconds (`CACHE_TTL_SECONDS`).

So `h` in practice depends on how many students ask the same first question (a deadline, a price). Measure it instead of assuming it: `cache_hit_rate` from `/metrics` gives exactly that.
{% endhint %}

## Limits per IP and per session

The per-IP limit has to tolerate a campus behind a single address. If `N` students send `r` requests per minute at the same time:

```text
rate_limit_ip  ≥  N × r
```

For example, with `N = 100` and `r = 2` the limit must be at least `200` per minute. The current value is `300`, which covers about 150 students at 2 requests per minute. The session limit is `20` per minute.

The order of the bottlenecks matters here. A per-IP limit of `300` per minute is far above the quota: with `500` calls per day, a single address would use up the whole quota within a few minutes, before it ever reached `429`. So the real boundary is the **budget**, not the per-IP limit. The limits protect against one aggressive source, and the budget protects against the total spending. This is why setting the budget is the more important of the two.

## Memory and storage

**The vector database.** One dense point is `1024 × 4 B ≈ 4 KB`. For 26,337 points (from 422 sources, according to the latest ingestion) that is about 105 MB for the dense vectors alone. With BM25, the chunk text and the indexes, the total is hundreds of MB. It fits in the RAM of a single server (see [The Qdrant collection](../backend/qdrant-collection.md)).

**Models.** Three models are loaded into the process:

* `intfloat/multilingual-e5-large`
* `Qdrant/bm25`
* `jinaai/jina-reranker-v2-base-multilingual`

The `Dockerfile` notes that the files are about 3.2 GB, and `.env.example` notes that one process holds 4 to 6 GB of RAM. This is why a single process is recommended (`WEB_CONCURRENCY=1`): with `W` processes the models are loaded `W` times. On the Space there is one process, so this is not a problem, but it is a limitation for small plans.

**Disk.** The models are not kept between restarts of the Space, so they are downloaded again on every wake-up. This is part of the cold start.

## Simultaneous requests

`/chat` and `/chat/stream` are ordinary (synchronous) functions, so FastAPI runs them in a thread pool. Each request holds one thread the whole time, both for the search (CPU) and for waiting on the model (network).

The number of threads is limited (40 by default in Starlette), but the processor is the limit that comes first. Embedding and reranking are CPU operations, and when they run at the same time they compete for the same cores. So ten simultaneous students will feel it as a slower search, not as an error.

A stream also holds its connection for the whole answer, up to `max_answer_tokens = 1200` tokens. In the Docker variant, gunicorn has `--timeout 120`, which is the upper limit for a single request.

## Where the bottlenecks are

| Bottleneck | Symptom | Measure |
|---|---|---|
| Model quota | the message "temporarily overloaded", `503` | the cache, a higher quota or another provider, a lower `top_k` and `max_answer_tokens` |
| CPU (embedding, reranking) | the time to first token grows with more students | fewer candidates (`candidate_k`), a stronger plan, more processes (Docker, with Redis) |
| Cold start | the first question takes minutes | warm-up at startup, or keeping the Space awake |
| Qdrant | slow search | more RAM, closer to the service |
| Network to the model | variable latency | a closer provider, retries (`llm_retries = 3`) |

### The token cost of a request

The cost of one request is the sum of:

* the system prompt,
* the history (at most 6 messages of 1200 characters),
* the context (up to `max_context_chars = 12000` characters, at most `top_k = 5` chunks),
* the question,
* the answer.

Cyrillic uses more tokens per character than Latin, so the context is the largest part. Reducing `top_k` or `max_context_chars` lowers the cost, but it can also lower the quality. Check it with `eval/run_eval.py` before changing it.

## More processes and independent scaling

Only on the Docker/gunicorn variant (not on the Space):

1. Set `REDIS_URL`, so that the cache, the history, the limits and the budget are shared.
2. Set `WEB_CONCURRENCY=N` (watch the memory).
3. Have the load balancer check `/ready`.

Without Redis, each process has its own cache and counters, so the effective limit is multiplied by the number of processes.

Ingestion is independent of serving: it only writes to Qdrant, and a question only reads. It can run on another machine or at another time, with a short load on the database (see [Ingesting and refreshing](../backend/ingestion-and-refresh.md)).

## Checklist

- [ ] p50 and p95 measured with `measure.py`, separately for cache and no cache
- [ ] The first request after a start measured (cold start)
- [ ] `cache_hit_rate` read from `/metrics` (on a local/Docker run)
- [ ] `LLM_MAX_CALLS_PER_HOUR` and `LLM_MAX_CALLS_PER_DAY` set and matched to the number of students
- [ ] `top_k`, the threshold and `max_answer_tokens` chosen with `eval`
- [ ] The per-IP limit sized for a campus
- [ ] Redis and multiple processes only if needed, not by default