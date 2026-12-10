---
description: >-
  Rate limiting in AskUGD: two limiters (per session and per IP), an in-memory
  and a Redis version, a global budget of calls to the model, with code and
  known weaknesses.
---

# Rate limiting

[← Back to Security](security.md)

A public system without a login has one real defence against overload: it counts how many requests it receives from each source and rejects the excess. AskUGD uses two separate mechanisms for this, with different goals:

* **The limiters** (per session and per IP) protect the system from one aggressive user or script.
* **The call budget** protects the model quota from all users together.

Which of the two reacts depends on the kind of overload, so both are described below. The picture shows this: its upper part is the order of the checks in `guard`, and its lower part is how the sliding window works, with an example of three requests in 60 seconds.

## Where the limits are applied: `guard`

The limits are applied as a dependency (`Depends`) of the two endpoints, `/chat` and `/chat/stream`, before the pipeline starts working:

```python
def guard(req: ChatRequest, request: Request) -> None:
    if not chat_allowed(request.headers.get("origin"), request.headers.get("x-api-key")):
        raise HTTPException(status_code=403, detail=ACCESS_DENIED)
    ip_adresa = _client_ip(request)
    if not ip_rate_limiter.allow(f"ip:{ip_adresa}"):
        raise HTTPException(status_code=429, detail="Премногу барања — обиди се за минута")
    kluc_sesija = req.session_id or ip_adresa
    if not session_rate_limiter.allow(f"s:{kluc_sesija}"):
        raise HTTPException(status_code=429, detail="Премногу барања — обиди се за минута")
```

The message means "Too many requests — try again in a minute".

The order is deliberate: access first (`403`), then the limit per IP, then the limit per session. This way a request from a forbidden source does not use up a place in any counter.

The two limiters are created at startup:

```python
session_rate_limiter = _make_limiter(settings.rate_limit)       # по сесија
ip_rate_limiter = _make_limiter(settings.rate_limit_ip)         # по IP адреса
```

The comments say "per session" and "per IP address".

| Limiter     | Key                                         | Default      | Variable        | Purpose                                      |
| ----------- | ------------------------------------------- | ------------ | --------------- | -------------------------------------------- |
| per session | `s:<session_id>`, or `s:<IP>` if no session | 20 per 60 s  | `RATE_LIMIT`    | fair use per student                         |
| per IP      | `ip:<address>`                              | 300 per 60 s | `RATE_LIMIT_IP` | stops obvious abuse from a single machine    |

The limit per IP is deliberately high. On a campus many students reach the internet through the same public address (NAT). If the limit were 20 per IP, the first 20 requests in a minute from the whole building would pass, and the other legitimate students would get `429`. For this reason the main limit is per session, and the limit per IP is only a ceiling.

The window is 60 seconds and cannot be changed with a variable (`window_seconds=60`).

## The in-memory limiter

The basic version is a sliding window. For every key it keeps a list of the times of the latest requests:

```python
class RateLimiter:
    def __init__(self, limit: int, window_seconds: float = 60.0) -> None:
        self.limit = limit
        self.window = window_seconds
        self._hits: dict[str, deque[float]] = defaultdict(deque)
        self._lock = threading.Lock()

    def allow(self, key: str) -> bool:
        sega = time.monotonic()
        with self._lock:
            vremenski_zapisi = self._hits[key]
            while vremenski_zapisi and sega - vremenski_zapisi[0] > self.window:
                vremenski_zapisi.popleft()
            if len(vremenski_zapisi) >= self.limit:
                return False
            vremenski_zapisi.append(sega)
            ...
            return True
```

Three choices in this code are worth explaining.

**Why `time.monotonic()`.** Monotonic time never jumps backwards when the system clock is corrected (NTP, daylight saving), unlike `time.time()`. A jump backwards would make old records look like they are from the future, and the limit would stop working correctly.

**Why a `Lock`.** FastAPI runs synchronous functions (such as `guard`) in threads, so two requests can change the same list at the same time. The lock makes sure they go one at a time.

**Why a sliding window and not a fixed one.** With a fixed window (a counter that resets every minute), someone can use the whole limit at the end of one window and the whole limit again at the start of the next, which means double in a short time. A sliding window always looks at "the last 60 seconds from now", so that border does not exist.

An example with a limit of 3: requests at 0, 10 and 20 s pass. The fourth, at 30 s, finds three records in the last 60 seconds and is rejected. The request at 65 s deletes the record from 0 s (65 − 0 > 60), two remain, and it passes. A rejected request is not recorded, so it does not extend the wait of whoever is waiting.

The limiter works **per process**. If the server runs several workers, each one has its own counter, and the total limit is multiplied by the number of workers. `main.py` writes a warning about this.

## A weakness: the memory cleanup cleans nothing

In `allow` there is a block meant to limit the growth of memory:

```python
if len(self._hits) > 10_000:
    zastareni = [kluc for kluc, pogodoci in self._hits.items() if not pogodoci]
    for kluc in zastareni:
        del self._hits[kluc]
```

The idea: when there are more than 10,000 keys, delete the empty lists. But a list is never empty after `allow`. If a record expires, `popleft` deletes it, but then `append` immediately adds a new one. The only path without an `append` is a rejection, and that requires the list to have at least `limit` elements. So the condition `not pogodoci` is true for no key.

Tested with 30,000 different keys:

```python
r = RateLimiter(20, 0.01)
for i in range(30000): r.allow(f"s:{i}")
time.sleep(0.05)
for i in range(5): r.allow(f"s:{i}")
print(len(r._hits), sum(1 for p in r._hits.values() if not p))
# 30000 0
```

All 30,000 keys stayed, and none of them was empty. A key that appeared once and is never used again stays forever with its last record. In normal operation this is harmless (few students, small amounts), but together with the weakness about invented `session_id`s from [the threat model](threat-model.md) it means something more: a script that sends a new random identifier in every request creates a new key every time, and memory keeps growing.

The fix is to clean by age, not by emptiness:

```python
if len(self._hits) > 10_000:
    zastareni = [k for k, p in self._hits.items() if p and sega - p[-1] > self.window]
    for k in zastareni:
        del self._hits[k]
```

A key whose newest record is older than the window is irrelevant, and can be deleted without changing any decision. This proposal has not been applied.

## The Redis limiter

When `REDIS_URL` is set, `_make_limiter` returns a `RedisRateLimiter`:

```python
def _make_limiter(limit: int):
    if settings.redis_url:
        return RedisRateLimiter(settings.redis_url, limit=limit)
    return RateLimiter(limit=limit)
```

The counter lives in a shared Redis and applies to all workers:

```python
def allow(self, key: str) -> bool:
    try:
        redis_kluc = f"rl:{key}"
        pipe = self._r.pipeline()
        pipe.incr(redis_kluc)
        pipe.expire(redis_kluc, self.window, nx=True)
        brojac, _ = pipe.execute()
        return int(brojac) <= self.limit
    except Exception as greshka:
        logger.warning("Redis rate limit недостапен (%s) — fallback на in-memory", greshka)
        return self._fallback.allow(key)
```

The log message means "Redis rate limit unavailable (%s) — fallback to in-memory".

How it works:

* `INCR` is atomic, so no `Lock` is needed between processes.
* `EXPIRE ... NX` sets an expiry only if there is none yet, that is, only on the first request in the window. Without `nx`, every request would extend the expiry, and under constant traffic the counter would never expire.
* `pipeline` sends the two commands in one network round trip (by default redis-py also wraps them in a transaction).
* The `NX` option of `EXPIRE` requires Redis 7.0 or newer, which is also the version in `docker-compose.yml` (`redis:7-alpine`).

There is one difference from the in-memory version that deserves attention: the Redis version is a **fixed window**. The counter starts with the first request and resets when 60 seconds have passed. So at the end of one window and the start of the next, up to twice as many requests as the limit can briefly pass. For a limit that serves as protection against abuse this is acceptable, but it should be known. Also, `INCR` counts rejected requests too (the counter keeps growing above the limit), without extending the expiry.

If Redis fails, the limiter switches to an in-memory copy in the same process. The service does not stop working because of a helper component, and the protection stays, only per process. The comment at the top of `security.py` calls this "fail-open", but "degrades" is more accurate: it does not let everything through, it is stricter than that.

Whether Redis is used at all on the Hugging Face Space depends on `REDIS_URL` there. Without it, the in-memory limiter is used, which is fine for one worker.

## What the user sees

`guard` raises an `HTTPException` with `429` and the message "Премногу барања — обиди се за минута" ("Too many requests — try again in a minute"). No `Retry-After` header is sent, so the client does not know how long to wait. The widget maps the status to its own message (`COPY.rateLimit` in `ugdAgent.ts`) before it reads the body:

```ts
if (response.status === 429) {
  throw new Error(COPY.rateLimit);
}
```

A `Retry-After` header would be a small improvement. With a sliding window the exact value is "when the oldest record expires", and the Redis version has an exact value in the `TTL` of the key.

## The budget of calls to the model

The limiters do not protect against everyone together: a thousand students sending 15 requests a minute each break no limit, but they use up the whole daily quota. This is what `budget.py` is for, with a global counter per calendar hour and day:

```python
def consume_llm() -> None:
    """Повикај непосредно пред секој LLM повик — инаку тој повик не се брои во капот."""
    if not llm_budget.try_consume():
        raise LlmBudgetExceeded(BUDGET_MSG)
```

The docstring says: "Call immediately before every LLM call — otherwise that call is not counted in the cap."

`try_consume` is in-memory (per process) or Redis (shared), chosen by `REDIS_URL`, the same as for the limiters. The keys are per calendar hour and day in UTC (`llm:h:YYYYMMDDHH` and `llm:d:YYYYMMDD`; the Macedonian original writes them with ГГГГММДДЧЧ and ГГГГММДД), so the counter resets by itself when the hour or the day changes. If Redis fails, it switches to a local counter.

```python
if self.hour_limit and self._hour_n >= self.hour_limit:
    return False
if self.day_limit and self._day_n >= self.day_limit:
    return False
```

Three things to know:

**It counts calls, not questions.** `consume_llm()` is called in four places: twice in `generator.py` (an ordinary and a streaming answer), and once each in `rewrite.py` and `translate.py` (rewriting and translating the question). One question that needs both a translation and a rewrite can spend up to three calls. A cache hit, a fixed intent (a greeting, a refusal) and "no documentation" spend none, because they end before the model.

**Rewriting swallows the exhaustion, translation does not.** If the budget runs out while `rewrite` is working, it catches `LlmBudgetExceeded` and continues with the original question. `translate_query` raises it further, so a question in another language is rejected (`503`, or an `error` event on the stream) instead of continuing with the original. Only the main generation and the translation return this error to the user. The difference is described on the page [Rewriting and translating the question](../rewrite-and-translation.md).

**It is off by default.** `LLM_MAX_CALLS_PER_HOUR` and `LLM_MAX_CALLS_PER_DAY` are `0`, and zero means "no limit". The server only writes "LLM budget off". On a public instance it should be set consciously, and this is the first thing to check among the variables of the Space.

When the budget is exhausted, the user does not get a technical error, but the message "Сервисот е привремено преоптоварен. Обиди се подоцна." ("The service is temporarily overloaded. Try again later."), with `503` on `/chat` or an `error` event on the stream.

## Limiter versus budget

|                | The limiter                                | The budget                      |
| -------------- | ------------------------------------------ | ------------------------------- |
| Protects from  | one aggressive source                      | the total usage                 |
| Measures       | requests per key (session, IP)             | calls to the model (hour, day)  |
| Window         | sliding (memory) or fixed (Redis), 60 s    | calendar hour and day           |
| When it reacts | at the entrance, before the `pipeline`     | before every call to the model  |
| Response       | `429`                                      | `503` / an `error` event        |
| Default        | on (20 and 300)                            | off                             |

## Remaining limitations

* **Invented `session_id`s.** `guard` uses the identifier from the request before it checks the signature, so the session limit is bypassed, and the IP limit of 300 is the only border. A proposal with code is in [the threat model](threat-model.md).
* **The memory cleanup in the in-memory limiter** does not work, as described above.
* **A distributed attack** from many IP addresses is not stopped by a limit per IP. That is a task for the network level or a CDN.
* **A wrong IP behind a proxy.** If `TRUST_PROXY_HEADERS` is `false` behind a proxy, everyone looks like one address, and one user can use up the limit for all. If `TRUSTED_PROXY_HOPS` is wrong, the address can be invented by the client ([Input protection](input-protection.md)).
* **No `Retry-After` header**, so the client cannot know how long to wait.

## How to change it

The limits are changed only with variables, without changing code: `RATE_LIMIT`, `RATE_LIMIT_IP`, `LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY` and `REDIS_URL`. For a window different from 60 seconds, `window_seconds` (and `window` in the Redis version) in `security.py` has to be changed.

Before reducing `RATE_LIMIT` (for example for an exam period), first check how many requests a normal student makes: in a conversation of about ten exchanges in five minutes, the limit of 20 per minute is not approached. A quick check is in [API testing](../api/api-testing.md): 21 requests with the same `session_id` in one minute, and the 21st is `429`.