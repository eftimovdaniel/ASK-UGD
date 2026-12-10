---
description: "The complete configuration of AskUGD: where and how the variables are set, what must be set on the Space and on your own server, all the variables by group, ready .env templates, checking the effective configuration, startup warnings and common mistakes."
---

# Configuration

[← Back to Deployment](deployment.md)

The whole configuration of AskUGD is set through environment variables. This page explains where they are set, which ones must be set in each environment, what each of them means, how to check what is really active, and which mistakes are the most common.

{% hint style="info" %}
The default values are the ones written in the code and on the other pages of the documentation. Before relying on one, confirm it in `app/config.py`.
{% endhint %}

## At a glance

| Question | Answer |
|---|---|
| Where is the configuration? | in the `Settings` class in `app/config.py` |
| How is a value changed? | with an environment variable of the same name, in capital letters |
| What takes precedence? | an environment variable takes precedence over the `.env` file |
| What is most important to set? | the model key, Qdrant, `SESSION_SECRET`, `API_ACCESS_KEY`, `CORS_ORIGINS`, the call limits |
| How do I know what I missed? | at startup the server writes a warning for the most common omissions |
| What is different on the Space? | the variables are the Space's Secrets and variables, CORS also has a second list in `app.py`, and the startup warnings are not written |

## How the configuration works

All the settings are fields of the `Settings` class in `app/config.py`. Each field can be replaced with an environment variable of the same name, written in capital letters: the field `top_k` is changed with `TOP_K`, and `cache_ttl_seconds` with `CACHE_TTL_SECONDS`.

The order of precedence, from highest to lowest:

1. an environment variable (from the terminal, from `docker compose`, from the Space's Secrets),
2. the file `backend/.env`,
3. the default value in `Settings`.

On Docker, the `environment` block in compose takes precedence over `env_file`. This way `backend/.env` stays the same for local development, and only what must differ for the container is overridden (for example `QDRANT_URL`).

An example of a temporary change without touching `.env`:

```bash
TOP_K=8 backend/start.sh
```

### Secrets

`backend/.env` contains keys. It must never go into git, nor into the Docker image (the image copies only the `app` folder). On a server, restrict the permissions:

```bash
chmod 600 backend/.env
```

A strong random value for `SESSION_SECRET` and `API_ACCESS_KEY` is obtained with:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Use a different value for each secret, and do not share them over chat or email.

## What must be set, by environment

| Variable | Local | Space (production) | Docker on a server |
|---|---|---|---|
| `LLM_API_KEY` | yes | yes (Secret) | yes |
| `QDRANT_URL` | no (a local Qdrant) | yes (Secret) | in compose: `http://qdrant:6333` |
| `QDRANT_API_KEY` | no | yes (Secret) | empty if Qdrant is only in the internal network |
| `SESSION_SECRET` | recommended | yes | yes |
| `API_ACCESS_KEY` | for `/metrics` and calls without an `Origin` | yes | yes |
| `CORS_ORIGINS` | no | yes (and a second list in `app.py`) | yes |
| `REDIS_URL` | optional | no | in compose, if there is more than one process |
| `TRUST_PROXY_HEADERS`, `TRUSTED_PROXY_HOPS` | no | `true` and a checked number | in compose |
| `LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY` | no | yes, deliberately | yes, deliberately |

### Template: local (`backend/.env`)

```bash
LLM_API_KEY=<secret key>
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_MODEL=openai/gpt-oss-120b

QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=AskUGD

SESSION_SECRET=<random value>
API_ACCESS_KEY=<random value>
```

Redis is not needed: without `REDIS_URL`, the cache, the history and the limits are in memory.

### Template: Space (Secrets and variables)

On the Space there is no `.env`. The values are set in the Space settings, under "Variables and secrets":

| Name | Type |
|---|---|
| `LLM_API_KEY` | Secret |
| `QDRANT_URL` | Secret |
| `QDRANT_API_KEY` | Secret |
| `SESSION_SECRET` | Secret |
| `API_ACCESS_KEY` | Secret |
| `CORS_ORIGINS` | variable |
| `TRUST_PROXY_HEADERS` | variable (`true`) |
| `TRUSTED_PROXY_HOPS` | variable (a checked number) |
| `LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY` | variables (for example `100` and `500`) |

Changing a variable requires a restart of the Space. Changing the list in `app.py` requires a publish:

```bash
git push space main
```

### Template: Docker on a server

`backend/.env`:

```bash
LLM_API_KEY=<secret key>
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_MODEL=openai/gpt-oss-120b

QDRANT_COLLECTION=AskUGD
QDRANT_API_KEY=            # empty if Qdrant is only in the internal network

SESSION_SECRET=<random value>
API_ACCESS_KEY=<random value>
CORS_ORIGINS=https://www.ugd.edu.mk

LLM_MAX_CALLS_PER_HOUR=100
LLM_MAX_CALLS_PER_DAY=500
```

`docker-compose.yml`, the `environment` block of the backend (it takes precedence over `.env`):

```yaml
    environment:
      QDRANT_URL: http://qdrant:6333
      REDIS_URL: redis://redis:6379/0
      TRUST_PROXY_HEADERS: "true"
      TRUSTED_PROXY_HOPS: "0"
      WEB_CONCURRENCY: "1"
```

The whole procedure is on the page [Production: Docker and Nginx](production-docker-nginx.md).

## Variables by group

### Model (LLM)

| Variable | What it does | Note |
|---|---|---|
| `LLM_API_KEY` | the key for the model provider | secret, without it there are no answers |
| `LLM_BASE_URL` | the address of the provider's API | example: `https://api.groq.com/openai/v1` |
| `LLM_MODEL` | the model that answers | example: `openai/gpt-oss-120b` |
| `LLM_RETRIES` | the number of retries towards the model | **not used in the code**: changing it has no effect ([Limitations](limitations.md)) |
| `LLM_MAX_CALLS_PER_HOUR` | the budget of calls to the model per hour | `0` means off |
| `LLM_MAX_CALLS_PER_DAY` | the budget of calls to the model per day | `0` means off |

The temperature of the model is `0.1`.

{% hint style="warning" %}
The call budget is **off by default**. On a public instance, set it deliberately, because otherwise the quota of the model has no cap. The values in `render.yaml` are `100` per hour and `500` per day.
{% endhint %}

How many questions fit in the budget depends on the cache and on the language of the questions, because the budget counts **calls**, not questions:

```text
questions = H / ( (1 − h) × c )
```

`H` is the limit, `h` is the share of cache hits, and `c` is the average number of calls per question (1 to 3). For example, with `H = 100`, `h = 0.3` and `c = 1.2`, about 119 questions per hour fit. More on [Capacity and performance](capacity-and-performance.md) and [Rate limiting](../backend/security/rate-limiting.md).

### Database (Qdrant) and Redis

| Variable | What it does | Note |
|---|---|---|
| `QDRANT_URL` | the address of Qdrant | in a container it is **not** `localhost`, but `http://qdrant:6333` |
| `QDRANT_API_KEY` | the key for Qdrant | needed for a remote Qdrant (Qdrant Cloud) |
| `QDRANT_COLLECTION` | the name of the collection | `AskUGD` |
| `DENSE_DIM` | the dimension of the dense vector | `1024` for `multilingual-e5-large` |
| `USE_HYBRID` | hybrid search (dense and BM25 vector) | turning it off loses exact matches, for example codes |
| `REDIS_URL` | Redis for the cache, history, limiters and budget | without it everything is in the memory of one process |

Checking that the database and the collection are reachable:

```bash
curl -s -H "api-key: $QDRANT_API_KEY" "$QDRANT_URL/collections/AskUGD"
```

Checking Redis:

```bash
redis-cli -u "$REDIS_URL" ping
```

If Redis goes down, the system continues in memory and writes a warning. With several processes and no Redis, each one has its own cache and counters, so the limit is multiplied by the number of processes.

{% hint style="danger" %}
Changing the embedding model (or `DENSE_DIM`) makes the existing collection incompatible, because the vectors are different. Create a new collection, ingest everything, and only then change `QDRANT_COLLECTION`.
{% endhint %}

### Security and access

| Variable | What it does | Note |
|---|---|---|
| `SESSION_SECRET` | a secret key for signing the session identifiers (HMAC) | `session_id` has the form `nonce-signature` |
| `API_ACCESS_KEY` | a key for access without an allowed `Origin` and for `/metrics` | without a key `/metrics` returns `403`, with a wrong key `401` |
| `CORS_ORIGINS` | the list of allowed widget addresses | without a trailing slash |

`/chat` is allowed when the `Origin` is in `CORS_ORIGINS` or when a correct `X-API-Key` is sent. Otherwise it returns `403`. The key is compared with `hmac.compare_digest`. More on [Security](../backend/security/security.md).

**CORS on the Space is in two places.** The addresses are written both in `app.py` (`allow_origins`) and in the `CORS_ORIGINS` variable. A new address must be added to both, and then published. An illustration of the list in `app.py` (the exact code may differ):

```python
allow_origins=[
    "https://www.ugd.edu.mk",
    "https://eftimovdaniel-askugd-frontend.static.hf.space",
]
```

In the Docker variant there is no list in the code, so the variable is the only source.

Checking that the protection works:

```bash
# without an Origin and without a key: expect 403
curl -i -X POST "$URL/chat" -H "Content-Type: application/json" -d '{"question":"test"}'

# with a key: expect an answer
curl -i -X POST "$URL/chat" -H "Content-Type: application/json" \
  -H "X-API-Key: $API_ACCESS_KEY" -d '{"question":"test"}'

# metrics without a key: expect 403, with a wrong key 401
curl -i "$URL/metrics"
curl -i "$URL/metrics" -H "X-API-Key: wrong"
```

### Behind a proxy

| Variable | What it does | Note |
|---|---|---|
| `TRUST_PROXY_HEADERS` | whether `X-Forwarded-For` is trusted for the real IP | off by default |
| `TRUSTED_PROXY_HOPS` | how many trusted proxies there are in front of the application | with one proxy (Nginx) it is `0` |

If it is `false` behind a proxy, all the students look like one address and share the per-IP limit, so they get `429`. The application reads the address from the right end of `X-Forwarded-For` (`lanec[-(trusted_proxy_hops + 1)]`), because Nginx adds the real address at the end, while the fake ones sent by the client stay on the left.

| Topology | `TRUST_PROXY_HEADERS` | `TRUSTED_PROXY_HOPS` |
|---|---|---|
| Directly, no proxy | `false` | not used |
| Nginx in front of the application | `true` | `0` |
| A CDN in front of Nginx | `true` | `1` (derived from the formula above) |
| Space | `true` | check according to the platform |

### Limits

| Variable | What it does | Value |
|---|---|---|
| `RATE_LIMIT` | requests per session per minute | `20` |
| `RATE_LIMIT_IP` | requests per IP per minute | `300` |
| `CACHE_TTL_SECONDS` | how long an answer lives in the cache | `900` |

The per-IP limit has to tolerate a campus behind one address: `RATE_LIMIT_IP ≥ N × r`. It protects against one aggressive source, and the budget protects against the total spending.

### Search and answer

| Variable | What it does | Value |
|---|---|---|
| `TOP_K` | how many chunks are given to the model | `5` |
| `CANDIDATE_K` | how many candidates are reranked | `20` |
| `RERANK_THRESHOLD` | the reranker threshold | `0.15` |
| `MAX_CONTEXT_CHARS` | the most characters of context | `12000` |
| `MAX_ANSWER_TOKENS` | the most tokens of the answer | `1200` |

These values change the quality and the cost. Before changing them, run:

```bash
.venv/bin/python eval/run_eval.py
```

and check that the threshold of `0.8` is still reached.

### Ingestion (OCR)

| Variable | What it does | Note |
|---|---|---|
| `OCR_QUARANTINE_PII` | documents with names go to `data/ocr/za_pregled` instead of the database | see [OCR](../backend/ocr.md) |

### Server

| Variable | What it does | Note |
|---|---|---|
| `PORT` | the port of the backend | `8000` |
| `WEB_CONCURRENCY` | the number of gunicorn processes | `1`: each process holds 4 to 6 GB of RAM because of the models |
| `GRADIO_SSR_MODE` | the Gradio SSR mode on the Space | `app.py` turns it off. Do not change it |

## Startup warnings

At startup `main.py` writes a warning for the most common omissions, among them an unset `SESSION_SECRET`, an unset `REDIS_URL` and a remote Qdrant without a key. An example from the log (the messages are written in Macedonian by the code):

```text
SESSION_SECRET не е поставен          (SESSION_SECRET is not set)
Моделите се вчитани (warmup)          (the models are loaded)
```

The hosts `localhost`, `127.0.0.1`, `::1` and `qdrant` are considered local, so there is no key warning for them. Read each warning and decide whether it is intentional.

{% hint style="warning" %}
The Space starts `app.py`, not `main.py`, so these warnings are not written there. Check the variables by hand ([Production, Docker and Nginx](production-docker-nginx.md)).
{% endhint %}

## Checking the effective configuration

What is really active depends on the order of precedence, so do not assume.

**Docker: what the container will get.**

```bash
docker compose config                                   # compose with all the values
docker compose exec backend env | grep -E "QDRANT_URL|REDIS_URL|TRUST_PROXY|WEB_CONCURRENCY"
```

The keys are deliberately not printed. If `QDRANT_URL` points to `localhost`, the most common mistake is here.

**Whether the service is ready.**

```bash
curl -s "$URL/health"
curl -s "$URL/ready"
```

**A helper script (a proposal).** It checks the most common omissions before a run. It is not part of the system:

```python
"""python check_env.py   (reads the variables from the environment)"""
import os, re

problems = []

for name in ("LLM_API_KEY", "QDRANT_URL", "SESSION_SECRET", "API_ACCESS_KEY", "CORS_ORIGINS"):
    if not os.environ.get(name):
        problems.append(f"{name} is not set")

for name in ("SESSION_SECRET", "API_ACCESS_KEY"):
    value = os.environ.get(name, "")
    if value and len(value) < 32:
        problems.append(f"{name} is short (use at least 32 characters)")

cors = os.environ.get("CORS_ORIGINS", "")
if re.search(r"/(?=[\s,\"\]]|$)", cors.replace("://", "")):
    problems.append("CORS_ORIGINS has a trailing slash")

if os.environ.get("LLM_MAX_CALLS_PER_HOUR", "0") == "0" or os.environ.get("LLM_MAX_CALLS_PER_DAY", "0") == "0":
    problems.append("the LLM call budget is off (LLM_MAX_CALLS_* = 0)")

if os.path.exists("/.dockerenv") and "localhost" in os.environ.get("QDRANT_URL", ""):
    problems.append("QDRANT_URL points to localhost inside a container")

print("\n".join(problems) if problems else "No omissions found")
```

## Common mistakes

| Symptom | Most likely cause | Solution |
|---|---|---|
| `/ready` returns `503` in Docker | `QDRANT_URL` points to `localhost` in a container | `QDRANT_URL: http://qdrant:6333` in `environment` |
| The widget gets `403` or a CORS error | the address is not in `CORS_ORIGINS` (on the Space, also in `app.py`) | add it without a trailing slash and restart or publish |
| All students get `429` | `TRUST_PROXY_HEADERS=false` behind a proxy | `true` and the correct `TRUSTED_PROXY_HOPS` |
| "The service is temporarily overloaded" (`503`) | the call budget is spent | wait or increase the limit |
| The quota of the model has no cap | `LLM_MAX_CALLS_*` are `0` | set them |
| Changing a variable has no effect | `LLM_RETRIES` is not used, or `environment` overrides `.env` | check the order of precedence |
| `403` on `/metrics` | `API_ACCESS_KEY` is not set | set a key |
| A change of the list on the Space is not visible | it was not published | `git push space main` |

More about debugging is on [Problems and checklist](problems-and-checklist.md).

## Checklist

- [ ] `LLM_API_KEY` is set (on the Space as a Secret)
- [ ] `QDRANT_URL` and `QDRANT_API_KEY` are set (in Docker `QDRANT_URL` is `http://qdrant:6333`)
- [ ] `SESSION_SECRET` and `API_ACCESS_KEY` are strong and random
- [ ] `CORS_ORIGINS` is only the real addresses, without a trailing slash (and on the Space, the same ones in `app.py`)
- [ ] `TRUST_PROXY_HEADERS` and `TRUSTED_PROXY_HOPS` match the topology
- [ ] `LLM_MAX_CALLS_PER_HOUR` and `LLM_MAX_CALLS_PER_DAY` are set
- [ ] `REDIS_URL` is set if there is more than one process
- [ ] `backend/.env` is not in git and has permissions `600`
- [ ] The startup warnings have been read (local and Docker)
- [ ] `/chat` without an `Origin` and a key returns `403`, `/metrics` without a key returns `403` or `401`

## Related pages

* [Deployment](deployment.md): an overview of all the ways to run the system.
* [Production, Docker and Nginx](production-docker-nginx.md): where and how the Secrets are set.
* [Production: Docker and Nginx](production-docker-nginx.md): compose, Nginx and HTTPS.
* [Security](../backend/security/security.md): what the keys and CORS protect.