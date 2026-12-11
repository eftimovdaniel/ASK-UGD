---
description: "GET /health and GET /ready in detail: the difference between liveness and readiness, the exact responses, use in Docker and Render, a start-up wait script, diagnostics, manual checks and frequently asked questions."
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

# GET /health and GET /ready

[← Back to API and endpoints](api-endpoints.md)

Two endpoints for monitoring and orchestration. They have no `guard`, because they return no data and do not call a language model. One tells whether the process is alive, the other tells whether the system can actually answer questions.

> Related: [API and endpoints](api-endpoints.md) · [Metrics](metrics.md) · [POST /chat](chat.md) · [Conventions](conventions.md) · [Testing the API](api-testing.md) · [Problems and checklist](../../deployment/problems-and-checklist.md)

## At a glance

| | `/health` | `/ready` |
|---|---|---|
| Method and path | `GET /health` | `GET /ready` |
| The question it answers | is the process alive? | is it ready to receive traffic (including Qdrant)? |
| Protection | none | none |
| Checks Qdrant | **no** | **yes** (`vectorstore.ready()`) |
| Success | `200` `{"status":"ok"}` | `200` `{"status":"ready"}` |
| Failure | no answer at all | `503` `{"status":"not ready"}` |
| Typical user | a container restart policy, Docker `HEALTHCHECK`, Render | a load balancer, a deployment script |
| Exists on the Space | no (`404`) | no (`404`) |

{% hint style="warning" %}
**These endpoints exist only when the system is started with `main.py`** (locally, in Docker, or on Render). The production Hugging Face Space, started with `app.py`, does not have them and returns `404`. A `404` there is expected, not a sign of a fault.
{% endhint %}

{% openapi-operation spec="asked-api-en" path="/health" method="get" %}
[OpenAPI asked-api-en](https://app.gitbook.com/o/0os4jHrtgOAu7IlZRWgD/settings/openapi)
{% endopenapi-operation %}

{% openapi-operation spec="asked-api-en" path="/ready" method="get" %}
[OpenAPI asked-api-en](https://app.gitbook.com/o/0os4jHrtgOAu7IlZRWgD/settings/openapi)
{% endopenapi-operation %}

## 1. The difference

**What it is.** Two checks that answer two different questions. Using the wrong one for a job is the most common mistake with these endpoints.

| Endpoint | Question | Use |
|---|---|---|
| `/health` | is the process alive? | **liveness**: if it does not answer, restart the container |
| `/ready` | is it ready to receive traffic (including Qdrant)? | **readiness**: if it is not ready, do not send requests to it |

{% hint style="info" %}
`/health` can be "ok" while Qdrant is down and the system cannot answer questions. A load balancer and the Docker `healthcheck` of a service that depends on Qdrant should follow `/ready`.
{% endhint %}

### Which one for which job

| Job | Endpoint | Why |
|---|---|---|
| decide whether to restart the process | `/health` | a restart cannot repair a database that is down, so it must not depend on one |
| decide whether to send traffic to an instance | `/ready` | traffic to an instance without Qdrant would only produce errors |
| wait for the system after a deployment | `/ready` | the system is useful only when it can answer |
| a quick "is it up" check by a person | either | both are cheap |

**Watch out.** If a restart policy followed `/ready`, a short outage of Qdrant would make the system restart the healthy process again and again. This is exactly why `/health` does not check Qdrant.

## 2. Checking

```bash
curl -s http://localhost:8000/health
curl -s http://localhost:8000/ready
```

| Endpoint | Response | Code |
|---|---|---|
| `/health` | `{"status":"ok"}` | `200` |
| `/ready`, Qdrant responds | `{"status":"ready"}` | `200` |
| `/ready`, Qdrant does not respond | `{"status":"not ready"}` | `503` |

`/health` intentionally does **not** check Qdrant. `/ready` calls `vectorstore.ready()`.

To see the status code too, add `-i`:

```bash
curl -i http://localhost:8000/ready
```

{% hint style="info" %}
`/ready` only confirms that Qdrant **answers**. A Qdrant that answers but has an empty collection is also "ready". Whether the documents are really loaded is a separate question, which these endpoints do not answer.
{% endhint %}

## 3. Use in Docker and Render

In `backend/Dockerfile` the `HEALTHCHECK` calls **`/health`** every 30 s, with `--start-period=300s`, because the first loading of the models takes a long time. The Render `healthCheckPath` is also `/health`.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=300s \
    CMD python -c "import os,urllib.request; p=os.environ.get('PORT','8000'); urllib.request.urlopen(f'http://127.0.0.1:{p}/health', timeout=3)"
```

| Setting | Value | Why |
|---|---|---|
| `--interval` | 30 s | how often the check runs |
| `--timeout` | 5 s | how long one check may take before it counts as a failure |
| `--start-period` | 300 s | failures during the first 5 minutes are not counted, because the models are still loading |
| the port | taken from the `PORT` variable, `8000` by default | the same port the server listens on |
| the address | `127.0.0.1` | the check runs inside the container |

For a load balancer that needs to know whether Qdrant is reachable, use `/ready`.

**Watch out.** Without a long `--start-period`, the container would be marked unhealthy while it is still loading the models, and could be restarted in a loop before it ever becomes ready.

## 4. Waiting for the system to start

A script that deploys the system and then runs tests has to wait until it can answer. An illustrative loop (the number of attempts and the pause are examples):

```bash
for i in $(seq 1 60); do
  if curl -sf http://localhost:8000/ready > /dev/null; then
    echo "ready"
    exit 0
  fi
  sleep 5
done
echo "not ready in time" >&2
exit 1
```

`curl -f` makes the command fail on a `503`, so the loop continues until `/ready` returns `200`.

## 5. Diagnostics

| Result | Meaning | Next step |
|---|---|---|
| `/health` does not answer | the process is not running | the logs of the container |
| `/health` is ok, `/ready` is not | a dependency (Qdrant) is unavailable | check Qdrant and `QDRANT_URL` |
| both are ok, but the chat does not work | a problem with the LLM or the configuration | [Problems and checklist](../../deployment/problems-and-checklist.md) |
| `404` on both | the server is the Space (`app.py`), which does not have them | check the chat endpoints instead |

## 6. Manual checks

| # | What to try | Command | Expected |
|---|---|---|---|
| 1 | the process is alive | `curl -i http://localhost:8000/health` | `200`, `{"status":"ok"}` |
| 2 | the system is ready | `curl -i http://localhost:8000/ready` | `200`, `{"status":"ready"}` |
| 3 | Qdrant is down | stop Qdrant, then `curl -i http://localhost:8000/ready` | `503`, `{"status":"not ready"}` |
| 4 | `/health` ignores Qdrant | with Qdrant still stopped, `curl -i http://localhost:8000/health` | `200`, `{"status":"ok"}` |
| 5 | recovery | start Qdrant, wait a little, call `/ready` again | `200` again |
| 6 | no key needed | call both without any header | both answer |
| 7 | the Space | call `/health` on the production address | `404` |

---

## In detail

### A. Why there is no `guard`

The two endpoints return a fixed, tiny JSON and call no model. There is nothing in them to protect, and a monitoring system or a load balancer must be able to call them without a key. A key in the configuration of every health check would also be one more place for a secret to leak.

### B. What `/ready` does

`/ready` asks Qdrant whether it answers, through `vectorstore.ready()`. If it does, the response is `200` with `ready`. If it does not, the response is `503` with `not ready`. Nothing else is checked: not the model, not the cache, not the amount of documents.

| Part of the system | Checked by `/ready` |
|---|---|
| Qdrant | yes |
| the language model and its budget | no |
| the cache | no |
| the content of the collection | no |

This is why a system can be "ready" and still return `503` on a chat request, for example when the budget of calls is spent.

### C. A timeline of a start-up

| Time | State | `/health` | `/ready` |
|---|---|---|---|
| 0 s | the process is starting | no answer | no answer |
| the models are loading | the process is up, but busy | may answer | depends on Qdrant |
| the loading is finished | the process is up | `200` | `200` if Qdrant answers |
| Qdrant goes down | the process is still up | `200` | `503` |
| Qdrant returns | the process is still up | `200` | `200` |

This is also why `--start-period` is so long: the first rows can last for minutes.

### D. Monitoring in practice

| Need | Suggestion |
|---|---|
| an alert when the process dies | alert on `/health` failing for several checks in a row |
| an alert when the system cannot answer | alert on `/ready` returning `503` |
| a dashboard of load and errors | use [Metrics](metrics.md), not these endpoints |

These endpoints answer "is it up", not "how well is it doing". For the second question, see [Metrics](metrics.md).

### E. Frequently asked questions

**Why is `/health` "ok" when the chat does not work?** It checks only the process. The chat also needs Qdrant and the model. Use `/ready` for the first, and the logs for the second.

**Can I call `/ready` very often?** It asks Qdrant once per call, so keep the interval reasonable. Every few seconds is normal for a load balancer; many times per second is not needed.

**Do they need `X-API-Key`?** No. Sending one does no harm, but it is ignored.

**Why does the Space return `404`?** The Space is started with `app.py`, which exposes only the chat endpoints. These endpoints are in `main.py`.

**Does `503` on `/ready` mean the process must be restarted?** No. The process is fine; Qdrant is the problem. Restarting the process does not repair it.

**Next:** [Metrics](metrics.md)