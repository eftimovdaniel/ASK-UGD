---
description: "GET /metrics explained: why it is closed by default, what happens with a missing or wrong key, what every field means, how to read the numbers, how to lock it down in production, and how to test it."
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# GET /metrics

[← Back to API and endpoints](api-endpoints.md)

This endpoint returns the internal metrics of the system: how many requests it has handled, how many failed, how long answers take, and how well the cache is working. It only works with an `X-API-Key`. It is for administrators, not for students or the widget.

> Related: [API and endpoints](api-endpoints.md) · [Health and Ready](health-and-ready.md) · [Access and sessions](access-and-sessions.md) · [Conventions](conventions.md) · [Testing the API](api-testing.md) · [Production, Docker and Nginx](../../deployment/production-docker-nginx.md)

## At a glance

| | |
|---|---|
| Method and path | `GET /metrics` |
| Protection | `X-API-Key` is required. An allowed `Origin` is **not** enough. |
| Closed by default | Yes. Without `api_access_key` on the server it answers `403`. |
| Request body | None |
| Response | One JSON object with counters and cache statistics |
| Available on the Space | No (`404`) |
| Who uses it | Administrators and monitoring scripts |

{% hint style="warning" %}
**This endpoint only exists when the system is started with `main.py`** (locally, in Docker, or on Render). The production Hugging Face Space is started with `app.py` and does not have it, so it returns `404`.
{% endhint %}

{% openapi-operation spec="asked-api-en" path="/metrics" method="get" %}
[OpenAPI asked-api-en](https://app.gitbook.com/o/0os4jHrtgOAu7IlZRWgD/settings/openapi)
{% endopenapi-operation %}

## 1. How it behaves

**What it is.** A protected endpoint. What you get depends on the server configuration and on the key you send.

| Situation | Code | What it means |
|---|---|---|
| `api_access_key` is **not set** on the server | `403` | The endpoint is closed. |
| A key is set, but your request has no key or a wrong one | `401` | Send the correct key. |
| The key is correct | `200` | You get the metrics. |

**How it works.** The server checks the configuration first, then the key:

```python
@app.get("/metrics")
async def get_metrics(request: Request) -> dict:
    if not settings.api_access_key:
        raise HTTPException(status_code=403, detail="Metrics are closed")
    if not verify_api_key(request.headers.get("x-api-key")):
        raise HTTPException(status_code=401, detail="Invalid API key")
    return {**metrics.snapshot(), **answer_cache.stats()}
```

{% hint style="info" %}
The messages in this code are translated. The real server returns them in Macedonian. Always check the status code, not the text of the message.
{% endhint %}

{% hint style="success" %}
If someone forgets to configure the key, the endpoint stays **closed**, not open. The key is compared with `hmac.compare_digest`, which takes the same time for any wrong key, so an attacker cannot guess the key by measuring response times.
{% endhint %}

**Watch out.** Unlike `/chat`, an allowed `Origin` does not help here. Browsers are not supposed to read the metrics, so only the key opens this endpoint.

### Why 401 and 403 are different

| Code | The question it answers | Who has to act |
|---|---|---|
| `403` | Is the endpoint open at all? | The administrator, by setting `API_ACCESS_KEY` on the server. |
| `401` | Is this the right key? | The caller, by sending the correct key. |

If both cases returned the same code, you could not tell whether your request was wrong or the server was never set up.

## 2. What it returns

**What it is.** One flat JSON object. It combines `metrics.snapshot()` (the counters of the application) with `answer_cache.stats()` (the statistics of the cache).

| Field | What it means |
|---|---|
| `requests` | Total number of requests |
| `errors` | Number of requests that ended with status 500 or higher |
| `avg_latency_ms` | Average processing time, in milliseconds |
| `cache_size` | Number of entries in the cache (`-1` when the cache is Redis) |
| `cache_hits`, `cache_misses` | How often an answer was, or was not, found in the cache |
| `cache_hit_rate` | Share of hits, from 0 to 1 |
| `cache_backend` | `memory` or `redis` |

**Good to know.** Every request also gets an `X-Request-ID` (12 characters), which appears in the JSON logs. If a user reports a problem, this ID lets you find that exact request in the logs.

## 3. Example

```bash
curl -s https://<host>/metrics -H "X-API-Key: <key>"
```

A sample response:

```json
{
  "requests": 128,
  "errors": 1,
  "avg_latency_ms": 2140.5,
  "cache_size": 12,
  "cache_hits": 31,
  "cache_misses": 97,
  "cache_hit_rate": 0.242,
  "cache_backend": "memory"
}
```

{% hint style="warning" %}
These numbers are only an example. They show the shape of the response.
{% endhint %}

## 4. How to read the numbers

**What it is.** A guide to what the numbers say about the health of the system.

| What you see | What it tells you |
|---|---|
| A high cache hit rate | Fewer calls to the language model, so lower costs. |
| `errors` is growing | Something is failing. Check Qdrant and the model quota. |
| `avg_latency_ms` is growing | The system is overloaded, the model is slow, or reranking takes longer. |

### Working out the numbers

| What you want to know | How to calculate it | With the example above |
|---|---|---|
| Share of failed requests | `errors` ÷ `requests` | 1 ÷ 128 ≈ 0.8 % |
| Share of cache hits | `cache_hits` ÷ (`cache_hits` + `cache_misses`) | 31 ÷ 128 ≈ 0.242 |
| Average time in seconds | `avg_latency_ms` ÷ 1000 | about 2.1 s |

You do not need to calculate the cache share yourself, because `cache_hit_rate` already contains it.

**Watch out.** `avg_latency_ms` is one average for everything. Answers from the cache or from a fixed intent are fast, and answers that need the model are slow. The average mixes both, so a high number does not mean that every answer is slow.

### What counts as an error

`errors` only counts responses with status 500 or higher. A `403`, `422` or `429` is the system working correctly, so these do not count. If `errors` grows, there is a real problem: a database that is down, a failed model call, or a bug.

### The two kinds of cache

| `cache_backend` | `cache_size` | Note |
|---|---|---|
| `memory` | The real number of entries | Entries live inside the process, so they are lost when it restarts. |
| `redis` | `-1` | The number is not reported. The entries live outside the process. |

## 5. Restricting access

**What it is.** A second layer of protection for production. The key already protects the endpoint, but there is no reason to expose it to the whole internet.

**How it works.** In Nginx, only your internal network (or a few trusted IP addresses) can reach `/metrics`. See [Production, Docker and Nginx](../../deployment/production-docker-nginx.md).

```nginx
location /metrics {
    allow 10.0.0.0/8;
    deny all;
    proxy_pass http://backend:8000;
}
```

{% hint style="warning" %}
The addresses above are only an example. Use your real internal network. The key is still required: the Nginx rule is an extra layer, not a replacement.
{% endhint %}

| Layer | What it does |
|---|---|
| `API_ACCESS_KEY` | The application refuses any caller without the key. |
| Nginx `allow` / `deny` | Requests from outside never reach the application. |
| Not publishing the port | The endpoint cannot be reached from the internet at all. |

## 6. Manual tests

| # | What to try | Command | Expected result |
|---|---|---|---|
| 1 | A valid key | `curl -i http://127.0.0.1:8000/metrics -H "X-API-Key: <key>"` | `200` and the JSON |
| 2 | No key | `curl -i http://127.0.0.1:8000/metrics` | `401` (or `403` if no key is configured) |
| 3 | A wrong key | `curl -i http://127.0.0.1:8000/metrics -H "X-API-Key: wrong"` | `401` |
| 4 | A server without a key | Start the server without `API_ACCESS_KEY`, then call `/metrics` | `403`, even if you send a header |
| 5 | The counters move | Note `requests`, ask one chat question, call `/metrics` again | `requests` went up |
| 6 | The cache works | Ask the same first question twice, then compare `cache_hits` | `cache_hits` went up by one |
| 7 | The request ID | Call any endpoint with `curl -i` and read the headers | An `X-Request-ID` with 12 characters |
| 8 | The Space | Call `/metrics` on the production address | `404` |

## 7. Troubleshooting

| Problem | Likely cause | What to do |
|---|---|---|
| `403` even with the right key | `API_ACCESS_KEY` is not set on the server | Set it and restart. |
| `401` with a key you think is right | The server has a different key, or your key has an extra space or new line | Compare the two values exactly. |
| `404` | The server is the Space (`app.py`) | Use `main.py` or Docker for metrics. |
| All counters are zero | The process has just started or was restarted | Send a few requests and check again. |
| `cache_size` is `-1` | The cache is Redis | This is normal. |
| `errors` keeps growing | Qdrant is down, or the model quota is used up | Check [Health and Ready](health-and-ready.md) and the logs. |

## 8. Where to change things

| What you want to change | Where |
|---|---|
| Turn the endpoint on, or change the key | `API_ACCESS_KEY` in the server configuration |
| Restrict who can reach it | The `/metrics` location in the Nginx configuration |
| Which cache is used | The cache settings in the configuration (`memory` or Redis) |

---

## In detail

### A. What the server does, step by step

1. The request arrives at `/metrics`. There is no `guard` here, so the per-IP and per-session limits do not apply.
2. If `api_access_key` is empty, the server answers `403` right away, **before** it looks at your key.
3. Otherwise it compares the key from `X-API-Key` with its own. A missing or wrong key gives `401`.
4. If the key is correct, the server combines the application counters and the cache statistics into one JSON and returns it.

Because of the order of steps 2 and 3, a server without a key always answers `403`, even if the caller sends some key. It does not accept any key until it has one of its own.

### B. Where the numbers come from

| Part | Source | Fields |
|---|---|---|
| The application | `metrics.snapshot()` | `requests`, `errors`, `avg_latency_ms` |
| The cache | `answer_cache.stats()` | `cache_size`, `cache_hits`, `cache_misses`, `cache_hit_rate`, `cache_backend` |

The two results are merged with `{**a, **b}`, so the response is flat, with no nested objects.

### C. What the metrics are good for

| Question | Where to look |
|---|---|
| Is the system under load? | `requests` over time and `avg_latency_ms` |
| Is something failing? | `errors` |
| Are we saving calls to the model? | `cache_hit_rate` |
| Is the cache filling up? | `cache_size` (with the `memory` cache) |
| Is the system alive and able to answer? | Not here. See [Health and Ready](health-and-ready.md). |

The numbers are a snapshot, not a history. To see a trend, call the endpoint regularly and store the values, for example in a monitoring tool.

### D. Frequently asked questions

**Can the widget call `/metrics`?** No. The widget carries no key, and an allowed `Origin` does not open this endpoint.

**Why is there no rate limit?** `/metrics` has no `guard`. It is protected by the key and, in production, by the Nginx restriction.

**Is it safe to give the key to a monitoring tool?** Yes, if you treat it like any other secret. Keep it in the tool's configuration, never in a public repository or in code that runs in a browser.

**What is `X-Request-ID` for?** It identifies one request. When someone reports a problem, you can use the ID from the response headers to find that request in the JSON logs.

**Why is `cache_size` equal to `-1`?** The cache is Redis, and this endpoint does not count Redis entries.

**Next:** [Testing the API](api-testing.md)