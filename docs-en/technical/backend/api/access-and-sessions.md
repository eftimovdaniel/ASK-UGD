---
description: "Who may ask, how a session is recognized and how often one may ask: the guard gate, Origin and API key, signed session identifiers, two rate limiters, client IP detection, the global model budget, tests and common problems."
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

# Access and sessions

[← Back to API and endpoints](api-endpoints.md)

AskUGD has no login. So instead of "Authentication", this page describes three things: **who may ask**, **how a session is recognized**, and **how often one may ask**. All three are handled in the security gate `guard`, which is the first step of `/chat` and `/chat/stream`.

There are no passwords, no login tokens and no cookies. The student opens the widget and types.

> Related: [API and endpoints](api-endpoints.md) · [Conventions](conventions.md) · [Security](../security/security.md) · [Rate limiting](../security/rate-limiting.md) · [Question flow](../question-flow.md) · [Configuration](../../deployment/configuration.md)

## At a glance

| Question | Answer |
|---|---|
| Is there a login or an account? | No. |
| How is access proven? | An `Origin` from an allowed university address, **or** an `X-API-Key`. |
| How is a session recognized? | A signed identifier `nonce-signature`, issued by the server. |
| What protects the service from abuse? | A limit per IP, a limit per session, and a global limit on calls to the model. |
| What is protected with a key? | `/metrics`. |

## 1. Overview

**What it is.** The whole access model in five questions. The rest of the page explains each answer.

{% hint style="info" %}
Everything on this page happens **before** any resource is spent. The gate runs before the search in the documents and before the model, so a refused request costs almost nothing.
{% endhint %}

## 2. The order of the checks (`guard`)

**What it is.** Three checks that run in order before the search or the model uses any resource.

**How it works.**

```python
def guard(req: ChatRequest, request: Request) -> None:
    if not chat_allowed(request.headers.get("origin"), request.headers.get("x-api-key")):
        raise HTTPException(status_code=403, detail=ACCESS_DENIED)
    ip_adresa = _client_ip(request)
    if not ip_rate_limiter.allow(f"ip:{ip_adresa}"):
        raise HTTPException(status_code=429, detail="Too many requests - try again in a minute")
    kluc_sesija = req.session_id or ip_adresa
    if not session_rate_limiter.allow(f"s:{kluc_sesija}"):
        raise HTTPException(status_code=429, detail="Too many requests - try again in a minute")
```

{% hint style="info" %}
The messages in the code are translated. The real server returns them in Macedonian. A client should check the status code, not the text.
{% endhint %}

| Step | Check | If it fails |
|---|---|---|
| 1 | `chat_allowed(origin, x-api-key)` | `403` |
| 2 | The limit per IP, key `ip:<address>` | `429` |
| 3 | The limit per session, key `s:<session_id>` | `429` |

```mermaid
flowchart TD
    A["Request to /chat or /chat/stream"] --> B{"Origin in the list<br/>OR a valid X-API-Key?"}
    B -- no --> X1["403 ACCESS_DENIED"]
    B -- yes --> C["_client_ip: find the IP"]
    C --> D{"Limit per IP<br/>exceeded?"}
    D -- yes --> X2["429"]
    D -- no --> E{"Limit per session<br/>(or per IP if no session)<br/>exceeded?"}
    E -- yes --> X2
    E -- no --> F["start_turn → plan → generate → commit"]
```

The limit on the size of the body (`413`) is applied before all of this, when the request is read. It exists only with `main.py`.

## 3. Who may ask (`chat_allowed`)

**What it is.** The check that decides whether a request is allowed in. The logic is **OR**: one of the two ways is enough.

| Way | Header | When | Explanation |
|---|---|---|---|
| An allowed address | `Origin` | The widget in a browser | The browser sets it, and the JavaScript of the page cannot change it. It must be one of the allowed university addresses. |
| An API key | `X-API-Key` | Maintenance, scripts, direct calls | A secret key, compared with `hmac.compare_digest`. |

**Why the widget has no key.** The code of the widget is public, and anyone can open it in DevTools. A key built into it would not be a secret. So for browsers the server checks `Origin`, and the key is for trusted clients.

{% hint style="warning" %}
**The exact behavior in the code.** If `CORS_ORIGINS` is set, the request passes when `Origin` matches exactly one entry of the list. Otherwise it needs a valid `X-API-Key`, and only if `API_ACCESS_KEY` is configured. If `CORS_ORIGINS` is empty, only `verify_api_key` decides, and it **returns `true` when no key is configured**. This means an instance with no `CORS_ORIGINS` and no `API_ACCESS_KEY` is open to everyone (a warning is written at start-up).
{% endhint %}

If neither way works, the answer is `403`:

```json
{ "detail": "<ACCESS_DENIED>" }
```

The text is `ACCESS_DENIED`, which in English means "Access is not allowed." (the real server sends it in Macedonian). The list of allowed `Origin` values is `CORS_ORIGINS`. The match is exact, with no wildcards.

{% hint style="warning" %}
**A limit of this check.** `Origin` protects against other **websites** that use your API from a browser. A script outside a browser (`curl`, Python) can set `Origin` by itself. So `Origin` is one layer of several. Real protection against abuse also needs rate limiting and the global limit on calls to the model.
{% endhint %}

### Worked examples

| Request | `CORS_ORIGINS` | `API_ACCESS_KEY` | Result |
|---|---|---|---|
| Widget, `Origin: https://www.ugd.edu.mk` | contains it | set | `200` |
| Widget from a different site | does not contain it | set | `403` |
| `curl` with a valid `X-API-Key` | any | set | `200` |
| `curl` with no header | set | set | `403` |
| `curl` with no header | empty | **not set** | `200` (open instance, a start-up warning) |

## 4. Sessions

**What it is.** A session ties a conversation to its history. Because of it, the assistant understands follow-up questions such as "and for the master's studies?".

| Property | Value |
|---|---|
| Format | `<nonce>-<signature>` |
| `nonce` | `secrets.token_urlsafe(16)`, cryptographically random |
| Signature | The first 16 hex characters of `HMAC-SHA256(secret, nonce)` |
| Who issues it | The server |
| Verification | `hmac.compare_digest` (constant time) |
| How it reaches the client | The `sources` event of `/chat/stream` (and the `session_id` field of `/chat`) |

**How it works.**

```python
def mint_session_id() -> str:
    nonce = secrets.token_urlsafe(16)
    secret = _secret()
    if not secret:
        return nonce
    sig = hmac.new(secret, nonce.encode(), hashlib.sha256).hexdigest()[:16]
    return f"{nonce}-{sig}"

def resolve_session_id(provided) -> str:
    if provided and verify_session_id(provided):
        return provided        # a valid signature: keep it
    return mint_session_id()   # missing or forged: a new one
```

### The life of an identifier

1. The first request has no `session_id`, so the server issues a new one.
2. The identifier comes back in the `sources` event, and the widget stores it.
3. The next requests send it. The server checks the signature and keeps it.
4. "New chat" deletes the identifier, so the next request gets a new one.

**Why it is signed.** If the client could make up its own identifier, it could invent a new one for every request, and the limit per session would mean nothing. With an HMAC, the server rejects everything it did not issue itself, and it does not need to keep a list of issued identifiers.

An invalid identifier does not cause an error. The server quietly issues a new session.

{% hint style="warning" %}
**What the protection covers.** The signature stops people from **making up** new identifiers, but not from **reusing** one that was already issued. The system has no users and no login, so full identification is neither possible nor needed. This is why the limit per session is backed up by a limit per IP.
{% endhint %}

{% hint style="danger" %}
**The secret must be configured in production.** Without it, `mint_session_id` returns only the `nonce`, with no signature. Then a client can invent any session, the limit per session is bypassed, and only the limit per IP remains. A check during deployment: the identifier must look like `nonce-signature`.
{% endhint %}

### What a session looks like in practice

| Moment | What the client sends | What the server does |
|---|---|---|
| The first question | No `session_id` | Issues `Qx9…-1a2b3c4d5e6f7a8b` and returns it. |
| The second question | `Qx9…-1a2b3c4d5e6f7a8b` | The signature is valid, so the session and its history are kept. |
| A forged value | `abcdefgh12345678` | The signature is invalid, so a new session is issued (no history). |
| "New chat" | The widget forgets the identifier | The next request gets a new session. |

## 5. Rate limiting

**What it is.** Two limiters that work independently, so no one can send an unlimited number of requests.

```python
session_rate_limiter = _make_limiter(settings.rate_limit)      # stricter, per session
ip_rate_limiter      = _make_limiter(settings.rate_limit_ip)   # more generous, per IP
```

| Limiter | Key | How strict | Reason |
|---|---|---|---|
| Per session | `s:<session_id>`, and without a session `s:<IP>` | Stricter | Fair use by each student |
| Per IP | `ip:<address>` | More generous | The campus uses NAT, so many students share one public address |

The defaults: `rate_limit = 20` requests **per session** and `rate_limit_ip = 300` requests **per IP**, in a window of **60 seconds**.

**Why the IP limit is more generous.** Say 500 students are behind one public address, and the IP limit is 20 requests per minute. Then only the first 20 get through, and the other 480 get `429`, even though they are all legitimate. So the IP limit only catches obvious abuse from one machine, and fair use is guaranteed by the limit per session.

A request over the limit gets `429`:

```json
{ "detail": "Too many requests - try again in a minute" }
```

### Two implementations

| Implementation | When | Type of window |
|---|---|---|
| In-memory (`deque` + `Lock`) | One process, or when Redis is not available | Sliding |
| `RedisRateLimiter` | Several processes | Fixed (a counter with a TTL) |

* **In-memory.** It stores the times of the requests and removes the ones older than the window. It uses `time.monotonic()`, which does not jump when the system clock changes.
* **Redis.** `INCR` is atomic, and `EXPIRE ... NX` sets the expiry only on the first request in the window. Both commands go in one `pipeline`.
* **Fallback.** If Redis goes down, the limiter switches to in-memory. The service stays available, and the limit is less exact, because it now applies per process. This is a choice in favor of availability.

{% hint style="info" %}
The Redis version uses a fixed window and the in-memory version uses a sliding window. This is an acceptable compromise for rate limiting, but it helps to know it when you interpret the behavior.
{% endhint %}

## 6. Finding the IP address (`_client_ip`)

**What it is.** Behind a reverse proxy, the address of the connection is the address of the proxy, not of the student. So the real address is read from `X-Forwarded-For`, and **from the right**.

**How it works.**

```python
def _client_ip(request: Request) -> str:
    direkten = request.client.host if request.client else "unknown"
    if not settings.trust_proxy_headers:
        return direkten
    prosleden = request.headers.get("x-forwarded-for")
    if not prosleden:
        return direkten
    lanec = [ip.strip() for ip in prosleden.split(",") if ip.strip()]
    if not lanec:
        return direkten
    indeks = settings.trusted_proxy_hops
    if len(lanec) >= indeks + 1:
        return lanec[-(indeks + 1)]      # from the right, not from the left
    return lanec[0]
```

**Why from the right.** The left part of the header is written by the client itself. The right part is added by your own proxies.

```text
The attacker sends:    X-Forwarded-For: 1.2.3.4
Your proxy adds:       X-Forwarded-For: 1.2.3.4, 203.0.113.7
```

| Method | Result |
|---|---|
| Naive (the first one, from the left) | `1.2.3.4`, chosen by the attacker |
| AskUGD (from the right) | `203.0.113.7`, added by your proxy |

### The settings

| Setting | Meaning |
|---|---|
| `trust_proxy_headers = false` | The header is ignored, and the direct connection is used (locally or without a proxy). |
| `trusted_proxy_hops = 0` | One trusted proxy (for example Nginx). The last entry is used: `lanec[-1]`. |
| `trusted_proxy_hops = 1` | One more trusted proxy in front of it (for example a CDN). The second from the right is used: `lanec[-2]`. |

**Watch out.** A wrong value breaks the limit per IP. With `trust_proxy_headers = false` behind a proxy, all students are counted under the address of the proxy. With too many hops, a client can fake its address.

The defaults are `trust_proxy_headers = false` and `trusted_proxy_hops = 1`. On platforms like Render (one proxy in front of the application), set `TRUST_PROXY_HEADERS=true`. Behind only Nginx on your own server, the value is `0`.

## 7. The global limit on calls to the model

**What it is.** The rate limiters protect against one aggressive user. This limit protects the **quota of the model** from total use.

| | Rate limiter | The LLM limit (`budget.py`) |
|---|---|---|
| Protects from | One aggressive user | Total use |
| Measures | Requests per key (IP, session) | All calls to the LLM (per hour and per day) |
| When exceeded | `429` | A message that the service is temporarily overloaded (`503`) |

A cache hit or a fixed intent **does not use** a call to the model.

## 8. The protected endpoint: `/metrics`

| State | Answer |
|---|---|
| The key is not configured | `403`, closed by default |
| The key is configured, but `X-API-Key` is missing or wrong | `401` |
| The correct key | `200` |

The difference is on purpose. A forgotten configuration must not open the endpoint, so `403` means "closed", and `401` means "try again with a valid key". More details: [Metrics](metrics.md).

## 9. Testing

The calls use `http://localhost:8000`. The questions are in English for readability. The real assistant is used in Macedonian (Cyrillic).

**No `Origin` and no key, expected `403`:**

```bash
curl -i -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
```

**With a key, expected `200`:**

```bash
curl -i -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "Hello"}'
```

**Issuing a session (the first `sources` event carries the `session_id`):**

```bash
curl -N -X POST http://localhost:8000/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "Hello"}' | head -n 3
```

**The limit, expected `429` after a number of requests:**

```bash
for i in $(seq 1 40); do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:8000/chat \
    -H "Content-Type: application/json" -H "X-API-Key: <key>" \
    -d '{"question": "Hello"}'
done | sort | uniq -c
```

**Metrics:**

```bash
curl -i http://localhost:8000/metrics                          # 403 or 401
curl -i http://localhost:8000/metrics -H "X-API-Key: <key>"   # 200
```

The field for the question is `question`.

### More tests

| # | What to try | Expected result |
|---|---|---|
| 1 | The signature of a session | The first `session_id` has the form `nonce-signature`. If it has no `-signature`, the secret is not configured. |
| 2 | A forged session | Send `"session_id":"abcdefgh12345678"`. The response contains a **different** `session_id`. |
| 3 | A foreign origin | `-H "Origin: https://example.com"` without a key gives `403`. |
| 4 | The limit with a session | Send 21 requests in a minute with one `session_id`. The 21st gives `429`. |
| 5 | A new session avoids the session limit | After `429`, send without `session_id`. You get `200` and a new session (the IP limit still applies). |

## 10. Common problems

| Symptom | Most likely cause | Solution |
|---|---|---|
| `403` from the widget | The address of the site is not in the list of allowed `Origin` values | Add it to the configuration. |
| `403` from `curl` | There is neither `Origin` nor `X-API-Key` | Add `X-API-Key`. |
| `401` on `/metrics` | A wrong or missing key | Check the key. |
| `403` on `/metrics` | The key is not configured | Set `api_access_key`. |
| `429` for many students at the same time | The IP limit is too strict behind NAT | Raise `rate_limit_ip`. |
| The IP limit does not work, everyone has the same IP | Wrong `trust_proxy_headers` or `trusted_proxy_hops` | Correct them for the number of proxies. |
| The limit per session is bypassed | The secret for signing is not configured | Set the secret. |
| Limits are inexact after Redis goes down | The in-memory fallback is active | Check Redis, see `/ready`. |
| The instance accepts everyone | No `CORS_ORIGINS` and no `API_ACCESS_KEY` | Set at least one. There is a warning at start-up. |

## 11. Summary

* There is no login. Access is allowed through `Origin` or `X-API-Key`.
* A session is a signed identifier issued by the server. It stops people from making up identifiers, but not from reusing one.
* There are two limiters (per IP more generous, per session stricter) plus a global limit on the LLM.
* The IP is read from the right end of `X-Forwarded-For`, according to `trusted_proxy_hops`.
* `/metrics` is closed by default.

---

## In detail

### A. A request from start to finish

| Step | What happens | Possible result |
|---|---|---|
| 1 | The body is read and its size is checked (`main.py`) | `413` |
| 2 | FastAPI validates the shape | `422` |
| 3 | `chat_allowed` checks `Origin` or the key | `403` |
| 4 | `_client_ip` finds the address | |
| 5 | The limit per IP is checked | `429` |
| 6 | The session key is chosen (the session or the IP) | |
| 7 | The limit per session is checked | `429` |
| 8 | The session is resolved or issued | |
| 9 | The search and the model run (the budget is counted) | `503` if the budget is spent |

### B. Why three separate defenses

| Defense | What it stops | What it cannot stop |
|---|---|---|
| `Origin` | Other websites using the API from a browser | A script that sets `Origin` itself |
| Limit per IP | One machine sending too many requests | Many machines |
| Limit per session | One conversation sending too many requests | A client that reuses sessions or keeps a new one for each request (if the secret is missing) |
| The LLM budget | The total use of the model | Nothing at the level of one user: it is a safety net for the quota |

No single layer is enough, and together they make abuse expensive and harmless to the quota.

### C. Frequently asked questions

**Why is there no login?** The assistant answers public questions about the university. A login would be a barrier for students and would add nothing to the safety of the data.

**Can two students share a session?** Technically yes, if one sends the identifier of the other. The system has no users, so it cannot tell them apart. This is why the limit per IP exists too.

**What if I clear my browser data?** The widget forgets the identifier, so the next question starts a new conversation without history.

**Why does a forged identifier not cause an error?** An error would show an attacker which values are close to valid. A new session gives no hint.

**Why is the IP limit 300 and not lower?** Because of the campus NAT, where many students share one address.

**Does a cache hit count against the limits?** The limits count requests, so yes. A cache hit does not use a call to the model, so it does not count against the budget.

**Next:** [Conventions](conventions.md)