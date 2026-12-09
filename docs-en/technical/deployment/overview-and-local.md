---
description: "What the system consists of when it runs, the environments, the prerequisites, and how to run it on your own computer."
---

# Deployment: overview and local run

[← Back to Deployment](deployment.md)

This page explains what the system consists of when it runs, and how to run it on your own computer. Production is on the third page of the group.

> Related: [Configuration](configuration.md) · [Production: Docker and Nginx](production-docker-nginx.md) · [Ingesting and refreshing](../backend/ingestion-and-refresh.md) · [Problems and checklist](problems-and-checklist.md)

## 1. What the system consists of

| Part | Role | Where it runs |
|---|---|---|
| Backend (FastAPI) | API, search, generation | port `8000` |
| Qdrant | vector database | port `6333` |
| Redis | cache, history, rate limiters | port `6379` |
| LLM provider | generating answers | external (HTTPS) |
| Widget | the interface on `ugd.edu.mk` | the student's browser |

```mermaid
flowchart LR
    W["Widget<br/>(ugd.edu.mk)"] -->|HTTPS| N["Nginx"]
    N --> B["Backend<br/>FastAPI :8000"]
    B --> Q["Qdrant :6333"]
    B --> R["Redis :6379"]
    B -->|HTTPS| L["LLM provider"]
```

## 2. Environments

| Environment | What it is | Status in the documentation |
|---|---|---|
| Local | development on your own computer | described, according to your setup |
| Production | the public service for students | **proposal** |

## 3. Prerequisites

| What | Why |
|---|---|
| Docker Desktop (or Docker Engine + Compose) | Qdrant and Redis |
| Python (the version according to `backend`) | the backend with FastAPI |
| A key for an LLM provider | generating answers |
| Disk space for the models | the e5 and reranker models are downloaded on the first run |

Python **3.12** (according to the `Dockerfile`), Docker with Compose. For OCR during ingestion: `tesseract` with the languages `mkd` and `eng`.

## 4. Local run

### Step 1: Configuration

```bash
cd backend
cp .env.example .env
# edit .env and enter the keys
```

The variables are described on the "Configuration" page.

### Step 2: Helper services (Qdrant and Redis)

From the `backend` folder:

```bash
docker compose up -d
```

| Service | Port | Availability |
|---|---|---|
| Qdrant | `6333` | bound only to this computer |
| Redis | `6379` | bound only to this computer |

Qdrant dashboard: `http://localhost:6333/dashboard`.

**Shutting down:**

| Command | Effect |
|---|---|
| `docker compose down` | stops the services and **keeps the data** |
| `docker compose down -v` | stops them and **deletes the data** (an empty database) |

{% hint style="danger" %}
`down -v` deletes the whole vector database. After that, the ingestion of the documents must be run again.
{% endhint %}

### Step 3: Backend

```bash
backend/start.sh
```

The script:

* keeps the model cache in `~/.cache/askugd`, so the first run is slower (downloading) and the following ones are fast,
* serves the service at `http://localhost:8000`.

### Step 4: Check

| Check | Command | Meaning |
|---|---|---|
| Health | `curl http://localhost:8000/health` | the process is running |
| Readiness | `curl http://localhost:8000/ready` | the process is ready, **including whether Qdrant responds** |

{% hint style="info" %}
`/health` says that the **process is alive**, and `/ready` that it **can serve**. A load balancer or an orchestrator should use `/ready`.
{% endhint %}

### Step 5: The first question

```bash
curl -N -X POST http://localhost:8000/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <key>" \
  -d '{"question": "Колку чини упис на семестар?"}'
```

The field is `question`.

If the database is empty, the answer is a message that there is no information. Run an ingestion (the "Ingesting and refreshing" page).

## 5. The most common problems when starting

| Symptom | Cause | Solution |
|---|---|---|
| `/ready` fails | Qdrant is not running | `docker compose ps`, `docker compose up -d` |
| The first run takes a long time | models are being downloaded | wait, the cache is in `~/.cache/askugd` |
| "port in use" | there is already a process on 6333, 6379 or 8000 | stop it or change the port |
| `403` on `/chat` | the `Origin` is not allowed and there is no key | add `X-API-Key` |
| "No information" for every question | the database is empty | run an ingestion |