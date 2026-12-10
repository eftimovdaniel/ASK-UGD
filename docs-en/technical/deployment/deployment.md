---
description: "Deployment and operations of AskUGD: from a local run to production on a Hugging Face Space, configuration, problems and limitations."
---

# Deployment and operations

[← Back to Technical documentation](../technical-home.md)

This group is about how AskUGD is run and maintained. It covers the whole path: a local run on your own computer, production on a Hugging Face Space, an alternative for your own server, and everything that comes after the system is running (configuration, problems, optimization, capacity and limitations).

The system has two parts that are deployed separately, and it is important to keep them apart:

* **The API (the reading path).** The backend that receives questions and answers them. This is what is "deployed" and what students use.
* **Ingestion (the writing path).** The scripts that read the documents and fill the database. They are run by hand, from a computer, and are not part of the API image. See [Ingesting and refreshing](../backend/ingestion-and-refresh.md).

The only place where the two meet is Qdrant, the vector database.

## Three ways to run the system

| | Local run | Production, Docker and Nginx | Alternative: Docker and Nginx |
| --- | --- | --- | --- |
| **Purpose** | development and testing | the real, public system | a proposal for your own server |
| **Started through** | `start.sh` (the `main.py` application) | `app.py` | Docker image behind Nginx |
| **Database** | Qdrant in Docker, on `127.0.0.1:6333` | a remote Qdrant, set with `QDRANT_URL` and `QDRANT_API_KEY` | Qdrant, local or remote |
| **Redis** | in Docker (optional) | optional, set with `REDIS_URL` | optional |
| **Status** | a working setup | the production | described as a proposal, not as the production |

The most important thing to remember: production is the Hugging Face Space, and it is started differently from the local run (through `app.py`, not `main.py`). For this reason it has its own page, and what works locally cannot be assumed to work the same way on the Space.

## Where to start

| Your situation | Start from |
| --- | --- |
| I am running the system for the first time | Local run, then Configuration |
| I want to understand every setting | Configuration |
| I maintain the production | Production, Docker and Nginx, then Problems and checklist |
| Something does not work | Problems and checklist |
| I want to run it on my own server | Alternative: Docker and Nginx, then Configuration |
| The answers are slow or the load is growing | Optimization, then Capacity and performance |
| A document has changed or a new one appeared | Ingesting and refreshing |
| I want to know what the system does not solve | Limitations |

## The pages in this group

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Local run</strong></td><td>Qdrant and Redis with Docker, the backend with start.sh, checking /health and /ready.</td><td><a href="overview-and-local.md">overview-and-local.md</a></td></tr><tr><td><strong>Configuration</strong></td><td>All the environment variables and their default values, and which of them are safe to change.</td><td><a href="configuration.md">configuration.md</a></td></tr><tr><td><strong>Production, Docker and Nginx</strong></td><td>How the real production works, what is active and what is not, and how it is changed.</td><td><a href="production-docker-nginx.md">production-docker-nginx.md</a></td></tr><tr><td><strong>Alternative: Docker and Nginx</strong></td><td>A proposal for your own server. It is not a description of production.</td><td><a href="production-docker-nginx.md">production-docker-nginx.md</a></td></tr><tr><td><strong>Problems and checklist</strong></td><td>Debugging by layer and a checklist before going live.</td><td><a href="problems-and-checklist.md">problems-and-checklist.md</a></td></tr><tr><td><strong>Optimization</strong></td><td>The cache, streaming and what affects speed.</td><td><a href="optimization.md">optimization.md</a></td></tr><tr><td><strong>Capacity and performance</strong></td><td>How much it can serve and where the bottleneck is.</td><td><a href="capacity-and-performance.md">capacity-and-performance.md</a></td></tr><tr><td><strong>Limitations</strong></td><td>What the system does not solve and what should be known.</td><td><a href="limitations.md">limitations.md</a></td></tr><tr><td><strong>Ingesting and refreshing</strong></td><td>The procedure for new and changed documents, separate from deployment.</td><td><a href="../backend/ingestion-and-refresh.md">ingestion-and-refresh.md</a></td></tr></tbody></table>

## What is the same everywhere

Whichever way the system is run, a few things do not change:

* **The same code.** The environments differ only in settings, not in the application. All settings are fields of the `Settings` class in `app/config.py`, and each one can be replaced with an environment variable of the same name written in capital letters. An environment variable takes precedence over the `.env` file.
* **The same health checks.** `/health` answers whether the process is running, and `/ready` checks whether Qdrant responds.
* **The same startup warnings.** At every start the server writes a warning for the most common omissions (for example a missing `SESSION_SECRET`, `REDIS_URL` or `QDRANT_API_KEY`), so the startup log is the quickest check after any deployment.
* **The same separation of ingestion.** The API image does not contain the ingestion code, the documents or the `.env` file. Documents are ingested from a computer, and the result is written to Qdrant.

{% hint style="info" %}
`/ready` only checks that Qdrant answers. It does not mean that the collection has data: an empty collection is also "ready". After every ingestion or deployment, also check the number of points (see [Qdrant collection](../backend/qdrant-collection.md)).
{% endhint %}

## A quick check after any deployment

1. **The process is up.** `/health` answers.
2. **The database is reachable.** `/ready` answers `ready`.
3. **The log is clean.** Read the warnings written at startup and ask yourself for each one whether it is intentional.
4. **The data is there.** The number of points in the collection is above zero and reasonable.
5. **An answer works.** Send a test question about a known document and check that the right source is cited.
6. **Access is closed to others.** `/chat` without an allowed `Origin` returns `403`, and `/metrics` without a key returns `403` (see [Security](../backend/security/security.md)).

The full, detailed checklist, with debugging by layer, is on the page Problems and checklist.

## Related pages

* [Security](../backend/security/security.md): what protects the system on a public address, and which variables must be set before going public.
* [The Qdrant collection](../backend/qdrant-collection.md): the database, local Qdrant and Qdrant Cloud.
* [Ingesting and refreshing](../backend/ingestion-and-refresh.md): how documents are added, changed and removed.