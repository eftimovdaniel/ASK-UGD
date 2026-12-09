---
description: "How to run AskUGD on your own server with Docker Compose and Nginx: topology, server preparation, compose, the image, Nginx, HTTPS, the first run step by step, updating, backup and problems. An alternative to the production."
---

# Production: Docker and Nginx

[← Back to Deployment](deployment.md)

{% hint style="warning" %}
This is not the production. The production is the Hugging Face Space ([Production: Hugging Face Space](hugging-face-space.md)). This page describes how the same system would be run on your own server, for example at UGD. `backend/Dockerfile` and `backend/docker-compose.yml` (for Qdrant and Redis) are real. The compose file with the backend and Nginx, the Nginx configuration and the commands for the certificate and the backup are my proposal and have not been tried on a real server. Where something is an assumption, it is said so.
{% endhint %}

This page has two goals. The first is to answer the question "what would I have to do if the Space stops responding for me". The second is to serve as an explanation of the architecture: why Nginx stands in front of the application, why the database is not public, why the models are in the image. This is why it is longer than the other pages and can be read from top to bottom, like a guide. If you only want the commands, go to "The first run, step by step".

## When this variant makes sense

The Space is free and needs no server maintenance, but it has limitations that can be seen in the code. It starts `app.py`, not `main.py`, so the body size limit, `/health`, `/ready`, `/metrics` and the startup warnings are missing. It goes to sleep when inactive, so the first question after a pause waits for minutes. There is no Redis, so the limits apply to a single process only. On your own server you get all of that, and you pay for it with maintenance.

| What | Hugging Face Space | Docker and Nginx on a server |
| --- | --- | --- |
| What is started | `app.py` (Gradio and the chat route) | `app.main:app` through gunicorn |
| `413` for an oversized body, `X-Request-ID`, headers | no | yes |
| `/health`, `/ready`, `/metrics` | no | yes |
| Startup warnings, warm-up of the models | no | yes |
| CORS | a list written in `app.py` | from `CORS_ORIGINS` |
| Going to sleep, cold start | yes | no (the process is always alive) |
| Redis, several processes | no | optional |
| HTTPS and a domain | provided by the platform | set up by you |
| Maintenance (updates, backups, server security) | the platform | you |

So this variant makes sense when: UGD wants the system on its own infrastructure, when a predictable speed without a cold start is needed, or when more than one process is needed. If none of that is needed, the Space is the simpler choice.

## Topology

The figure shows the four nodes and a boundary drawn once: everything inside the dashed rectangle is not reachable from outside. Only Nginx has public ports (80 and 443). The backend listens on port 8000, but that port is published only in the internal Docker network, not on the server. The same goes for Qdrant and Redis. When the backend calls `http://qdrant:6333`, Docker resolves the name `qdrant` to the address of the container in the same network. The language model is outside the network, and the backend reaches it over HTTPS.

The idea of a reverse proxy is simple: traffic from the internet never reaches the application directly. Nginx receives it, terminates the encrypted connection (TLS), checks basic things (the size of the request), and then forwards it to the backend over a plain HTTP connection in the internal network. The application gets this for free: it does not have to know about certificates, and what stands in front of it is easily changed without touching it. The price is one more component that can fail and be misconfigured, and two places (Nginx and the application) that deal with the same value, for example the body size limit.

## Preparing the server

Before touching Docker, the server has to meet a few conditions. They are not specific to AskUGD, but many omissions come from exactly here.

**Hardware.** The biggest item is memory. `backend/.env.example` notes that a single process holds the models in RAM, about 4 to 6 GB, and the `Dockerfile` notes that the models are about 3.2 GB on disk. That alone means the server needs at least 8 GB of RAM, to leave room for Qdrant (the dense vectors are about 105 MB, with the indexes hundreds), Redis, Nginx and the operating system itself. This is a rough estimate derived from those numbers, not a measurement, so measure with `docker stats` after the first run. For disk: the image with the models is several gigabytes, plus the Qdrant data and the logs, so 20 GB is a reasonable starting point.

**Domain and DNS.** You need a name (for example `askugd.ugd.edu.mk`) that points (an A record) to the public IP of the server. Without a name there is no Let's Encrypt certificate, and a widget on an `https://` page cannot call an `http://` address.

**Firewall.** From outside, only port 80 (for the redirect and for the certificate), port 443 (HTTPS) and a port for SSH should be open. Everything else should be closed. On Ubuntu with `ufw`:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Be careful: Docker changes the rules in `iptables` by itself, and the ports it publishes (`ports:`) can bypass the rules of `ufw`. This is why in the proposal only Nginx publishes ports, and for Qdrant and Redis `expose` is used, or binding to `127.0.0.1` only.

**Software.** Docker Engine with Compose. The installation depends on the distribution and is described in the official Docker documentation, so it is not repeated here.

## What goes where

The proposal assumes the following structure on the server, with the repository cloned into a single folder:

```
/opt/askugd/
├── backend/
│   ├── Dockerfile            # the real image of the API
│   ├── .env                  # secrets, never in git
│   └── app/                  # the code that goes into the image
├── docker-compose.yml        # a proposal (below)
└── nginx/
    └── askugd.conf           # a proposal (below)
```

The file `backend/.env` must exist before the run and have strict permissions (`chmod 600 backend/.env`), because it contains keys. The image copies only the `app` folder (`COPY app ./app`), so `.env`, `data/` and `ingestion/` do not end up in it.

## `docker-compose.yml`

The existing `backend/docker-compose.yml` starts only Qdrant and Redis, bound to `127.0.0.1`, for local development. For a server it is extended with the backend and Nginx. This is the proposal, and each service is explained below.

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    restart: unless-stopped
    volumes:
      - qdrant_data:/qdrant/storage

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      retries: 5

  backend:
    build: ./backend
    restart: unless-stopped
    env_file: ./backend/.env
    environment:
      QDRANT_URL: http://qdrant:6333
      REDIS_URL: redis://redis:6379/0
      TRUST_PROXY_HEADERS: "true"
      TRUSTED_PROXY_HOPS: "0"
      WEB_CONCURRENCY: "1"
    depends_on:
      redis:
        condition: service_healthy
      qdrant:
        condition: service_started
    expose:
      - "8000"

  nginx:
    image: nginx:stable
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/askugd.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    depends_on:
      - backend

volumes:
  qdrant_data:
  redis_data:
```

**Qdrant.** It uses the official image. The only thing configured is `volumes`: the data is in a named volume (`qdrant_data`), which survives deleting and recreating the container. There is no `ports`, so the database is not reachable from outside, and the backend finds it by the name `qdrant`. The `latest` tag is convenient to start with, but for predictability in production it is better to pin a version, because an upgrade of Qdrant can change the storage format.

**Redis.** It serves the cache, the conversation history, the limiters and the budget of calls, shared between processes ([Rate limiting](../security/rate-limiting.md)). The `--appendonly yes` option writes every line to disk, but this is not critical: if Redis is lost, only the cache and the history are lost, which is not a catastrophe. It has a `healthcheck` (`redis-cli ping`), and the backend waits for it to become "healthy" before starting. For Qdrant there is no `healthcheck`, because it is not certain that its image has `curl` or `wget` inside. This is not a problem, because every network operation towards Qdrant is repeated up to three times (`_with_retries`), and `/ready` shows when the database really responds.

**Backend.** `build: ./backend` builds the image from `backend/Dockerfile`. The most important thing is the `environment` block, which takes precedence over `env_file`. This way `backend/.env` stays the same for local development, and what has to be different for the container is changed. The most common mistake on the first run is exactly `QDRANT_URL`: in `.env` it usually says `http://localhost:6333`, but inside a container `localhost` is the backend itself, not Qdrant. This is why it is overridden to `http://qdrant:6333`. `REDIS_URL` is overridden for a similar reason. `TRUST_PROXY_HEADERS` and `TRUSTED_PROXY_HOPS: "0"` tell `_client_ip` that there is exactly one proxy (Nginx), and that it adds the real client at the right end of `X-Forwarded-For` ([Configuration](configuration.md)). `WEB_CONCURRENCY: "1"` is one process, for the reason of memory. The value `expose` means that port 8000 exists only in the internal network.

Because `main.py` knows the host `qdrant` as "local" (`_qdrant_remote_unprotected` has a list `localhost`, `127.0.0.1`, `::1`, `qdrant`), no warning about a missing key will be written when Qdrant is in the same network.

**Nginx.** The only service with `ports`: 80 and 443 on the server. It reads the configuration from `./nginx/askugd.conf` (read-only) and the certificates from `/etc/letsencrypt`.

{% hint style="danger" %}
In production, do not run `docker compose down -v` without a backup. The `-v` option deletes the volumes, and so the database too.
{% endhint %}

## The backend image

`backend/Dockerfile` is real, and it is worth understanding what it does, because the size, the speed of the start and the security depend on it.

```dockerfile
FROM python:3.12-slim
ENV HF_HOME=/models FASTEMBED_CACHE_PATH=/models/fastembed
WORKDIR /srv
COPY requirements-api.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt && useradd -m appuser ...
USER appuser
RUN python -c "from fastembed import TextEmbedding, ...; TextEmbedding(..., lazy_load=True); ..."
COPY --chown=appuser:appuser app ./app
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=300s CMD ... /health
CMD ["sh", "-c", "gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w ${WEB_CONCURRENCY:-1} -b 0.0.0.0:${PORT:-8000} --timeout 120 --graceful-timeout 30"]
```

The first choice is `requirements-api.txt` instead of `requirements.txt`. The API image only serves answering questions, so it does not contain the PDF, OCR and scraper dependencies, which are needed only during ingestion. This makes the image smaller and the attack surface smaller.

The second choice is that the models are downloaded when the image is built. The line with `lazy_load=True` only loads the files onto the disk, without holding them in RAM, so the image contains the three models (e5, BM25 and the reranker, about 3.2 GB). This means a restart of the container does not pull them from the internet again. Because of this, **no volume is needed for the models**: the old version of this page mounted a volume at `/root/.cache/askugd`, which is a wrong path, because the models are in `/models` and `appuser` runs, not `root`. The price of the built-in models is a large image and a slow build.

The third choice is an unprivileged user (`USER appuser`): if someone exploits a vulnerability in the application, they do not have `root` rights in the container.

The fourth choice is `COPY ... app ./app` at the end, after the installation and the models. The Docker layers are cached in order, so a change in the code repeats only the last steps, not the downloading of the models again.

The start command uses gunicorn as the process manager and `uvicorn.workers.UvicornWorker` as a worker that understands the asynchronous interface (ASGI) of FastAPI. The number of workers is `WEB_CONCURRENCY`, 1 by default. Each worker loads the models again, so two workers mean double the RAM. `--timeout 120` is the upper limit of a single request, and `--graceful-timeout 30` gives a worker time to finish the current requests on shutdown.

`HEALTHCHECK` calls `/health` every 30 seconds, and `--start-period=300s` is a five-minute period of "grace" at startup. This is needed because at the start `main.py` calls `_warmup()`, which loads the models (embedding, BM25, reranker) into memory, and that takes time. Because of this, in this variant the first question does not pay for loading the models (unlike on the Space), but the start itself takes minutes before `/ready` answers.

## Configuration for this variant

The variables are described on [Configuration](configuration.md). For a server, `backend/.env` should look like this (the secrets are empty places to fill in):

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

`QDRANT_URL`, `REDIS_URL`, `TRUST_PROXY_HEADERS`, `TRUSTED_PROXY_HOPS` and `WEB_CONCURRENCY` are set in compose (above), so they do not have to be repeated here. A strong random value is obtained with:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Two things deserve attention. First, `CORS_ORIGINS` must contain the exact addresses the widget comes from, without a trailing slash, and if the documentation with "Test it" is used, its address too. In this variant there is no second list in the code, so the variable is the only source. Second, `LLM_MAX_CALLS_*` are `0` by default (off), so on a public instance they are set deliberately, because otherwise the quota of the model has no cap.

## Nginx

The configuration below is a proposal. The domain and the paths to the certificates depend on the server. Each block is explained afterwards.

```nginx
server {
    listen 443 ssl;
    http2 on;                       # in older versions: listen 443 ssl http2;
    server_name askugd.example.mk;

    ssl_certificate     /etc/letsencrypt/live/askugd.example.mk/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/askugd.example.mk/privkey.pem;

    client_max_body_size 64k;

    location /chat/stream {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 300s;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location = /metrics {
        allow 10.0.0.0/8;
        deny all;
        proxy_pass http://backend:8000;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location / {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name askugd.example.mk;
    return 301 https://$host$request_uri;
}
```

**Streaming (`/chat/stream`).** This is the most important block. The answer is sent as a stream of events (Server-Sent Events): each token is a separate line that arrives as soon as the model produces it. By default Nginx collects the responses from the backend in a buffer and sends them when it fills up, which would mean that the student does not see text appearing, but waits and gets the whole answer at once. This is why `proxy_buffering off` and `proxy_cache off`. `proxy_http_version 1.1` and the empty `Connection ""` keep a persistent connection with the backend, which is needed for a long-open stream. `proxy_read_timeout 300s` allows a pause of up to five minutes between two tokens, so that a longer answer or a slow model is not cut off. If the stream "arrives all at once", this is the first thing to check ([Problems and checklist](problems-and-checklist.md)).

**The real IP of the client (`X-Forwarded-For`).** For the limits (per IP), the application needs to know where the student comes from, and it only sees the address of Nginx. This is why Nginx adds the real client to the `X-Forwarded-For` header. The directive `$proxy_add_x_forwarded_for` **appends** the address at the end of the already existing value. This is important, because the client can send `X-Forwarded-For` with fake addresses itself, and they stay on the left, while the real address that Nginx adds is the rightmost. The application reads from the right (`lanec[-(trusted_proxy_hops + 1)]`), so with one proxy (`TRUSTED_PROXY_HOPS=0`) it takes exactly that rightmost one. `X-Forwarded-Proto` tells the backend whether the request was HTTPS, but `_client_ip` does not use it, so it is here only by convention.

**The size of a request.** `client_max_body_size 64k` is a second layer of the limit. The application has a `body_size_limit` of 64 KiB, but it only looks at the `Content-Length` header, which a client can omit. Nginx checks the real size of the body, so it also catches requests without that header. The two values are the same (64 KiB), so they do not disturb each other. If Nginx is stricter, the student gets a `413` from Nginx, and if it is looser, from the application.

**Metrics.** `/metrics` is allowed only from the internal network (`allow 10.0.0.0/8`). This is in addition to the key (`API_ACCESS_KEY`), not instead of it. If the metrics are not read from outside, they can also be blocked completely (`deny all`).

**Redirect from 80 to 443.** Everything that arrives on `http` is redirected to `https`, so that all the traffic is encrypted.

If one more layer against overload is wanted, Nginx can limit requests before they reach the application. This is a proposal, not part of the system:

```nginx
# in the http { } block
limit_req_zone $binary_remote_addr zone=chat:10m rate=30r/m;

# in location /chat/stream and location /
limit_req zone=chat burst=20 nodelay;
```

If there is a CDN in front of Nginx, `$binary_remote_addr` will be the address of the CDN, so the limit would apply to everyone together. In that case the `real_ip` module is needed to use the real address.

## HTTPS with Let's Encrypt

HTTPS is not only good practice but also a technical need: a widget on an `https://` page must not call an `http://` backend, because the browser blocks that (mixed content). This is why the `data-api-url` of the widget must be `https://askugd.example.mk`.

A certificate is obtained from Let's Encrypt with `certbot`. The simplest way is to obtain the certificate before starting Nginx, with the built-in web server of `certbot`, which temporarily listens on port 80:

```bash
sudo apt install certbot
sudo certbot certonly --standalone -d askugd.example.mk
```

This creates `/etc/letsencrypt/live/askugd.example.mk/fullchain.pem` and `privkey.pem`, and the same paths are in the Nginx configuration and mounted in the container. The certificates are valid for 90 days, and `certbot` installs automatic renewal. For Nginx to load the new files, it has to be reloaded, and this is done with a hook:

```bash
sudo certbot renew --deploy-hook "docker compose -f /opt/askugd/docker-compose.yml exec nginx nginx -s reload"
```

Note: when renewing with `--standalone`, `certbot` again needs a free port 80, which Nginx occupies. For the longer term, the `webroot` method is therefore better (Nginx serves files from `/.well-known/acme-challenge/`), which requires an additional `location` in the configuration. It is not included here, to keep the proposal short.

## The first run, step by step

The procedure assumes an empty server with Docker, a domain that points to it, and open ports 80 and 443.

1. **Clone the repository** into `/opt/askugd` and create `backend/.env` from `backend/.env.example`, with the keys. Set `chmod 600 backend/.env`.
2. **Obtain a certificate** (the previous section).
3. **Place `docker-compose.yml` and `nginx/askugd.conf`** (the proposals above), with the real domain.
4. **Build the images and start:**

   ```bash
   cd /opt/askugd
   docker compose build backend
   docker compose up -d
   ```

   The build is long the first time (the models are downloaded, about 3.2 GB).
5. **Follow the start:**

   ```bash
   docker compose logs -f backend
   ```

   In the log you should see "Моделите се вчитани (warmup)" (the models are loaded). Before that, warnings are written for variables that are not set, for example "SESSION_SECRET не е поставен" (SESSION_SECRET is not set), and each one should be read ([Configuration](configuration.md)). If there are none, there are no omissions.
6. **Check that it is ready:**

   ```bash
   curl -s https://askugd.example.mk/ready
   ```

   The expected answer is `{"status":"ready"}`. If it is `503`, the backend is running, but Qdrant does not respond (or the database is not available yet).
7. **Ingest the documents.** The database is empty. Ingestion does not run in the API image, which has no `ingestion/`. It runs from a computer with the full `requirements.txt`, Tesseract and access to Qdrant. Because Qdrant is not public, there are two options: publish it only on `127.0.0.1` of the server (`ports: ["127.0.0.1:6333:6333"]` for `qdrant`) and use an SSH tunnel from the computer,

   ```bash
   ssh -L 6333:127.0.0.1:6333 korisnik@askugd.example.mk
   ```

   and then the local `.env` has `QDRANT_URL=http://localhost:6333`; or the ingestion is run on the server itself. If Qdrant is protected with a key, it is set on its image through `QDRANT__SERVICE__API_KEY`, and the same key in `QDRANT_API_KEY`. The ingestion itself is described on [Ingesting and refreshing](../backend/ingestion-and-refresh.md).
8. **Test with a question:**

   ```bash
   curl -N -X POST https://askugd.example.mk/chat/stream \
     -H "Content-Type: application/json" \
     -H "X-API-Key: <key>" \
     -d '{"question": "Колку чини упис на семестар?"}'
   ```

   The answer should arrive token by token, not all at once. Then also from the widget, from an allowed address.
9. **Check the controls** ([Security](../security/security.md)): `/chat` without an `Origin` and a key should return `403`, `/metrics` without a key should return `403` or `401`, an oversized body should return `413`.

## Updating

| What changes | Procedure |
| --- | --- |
| Documents | ingestion while running, no restart |
| Backend code | `docker compose build backend && docker compose up -d backend` |
| A variable | a change in `.env` or `environment`, then a restart of the backend |
| The LLM model | `LLM_MODEL` (and `LLM_BASE_URL`), restart |
| The embedding model | a new collection (below) |

When updating the backend with a single process, there is an interruption for as long as the start and the warm-up of the models take, and that is minutes. There is no interruption only with a second instance, which is started and whose `/ready` is awaited before the traffic is switched. This requires double the memory and is not set up here.

{% hint style="danger" %}
Changing the embedding model (or `DENSE_DIM`) makes the existing collection incompatible, because the vectors are different. Create a new collection, ingest everything, and then switch `QDRANT_COLLECTION`.
{% endhint %}

## Backup and restore

The database is derived from the documents, so the real backup is the source PDFs and the list of web sources: the collection can be rebuilt by ingesting again. A backup only shortens the restore time, from hours to minutes.

The simplest way is to archive the volume itself:

```bash
docker volume ls                       # find the exact name (it has the project prefix)
docker compose stop qdrant
docker run --rm -v askugd_qdrant_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/qdrant-$(date +%F).tgz -C /data .
docker compose start qdrant
```

Qdrant also has its own mechanism (snapshots), through the REST API:

```bash
curl -s -X POST "http://localhost:6333/collections/AskUGD/snapshots" \
  -H "api-key: $QDRANT_API_KEY"
```

The `api-key` header is needed only if a key is set. The command is for the standard Qdrant API and has not been tried here, so check it for your version. The snapshot is kept in Qdrant itself, so for a real backup it has to be copied to another machine. Redis contains only the cache and the history and needs no backup.

## Monitoring and logs

Every answer gets an `X-Request-ID`, and the logs are JSON on stdout (`ts`, `level`, `logger`, `request_id`, `msg`). Reading them:

```bash
docker compose logs --tail=200 backend
docker compose logs -f backend | grep -i "warning\|error"
```

The question is not written to the log, only short messages. The useful messages are listed in [Problems and checklist](problems-and-checklist.md). For automatic monitoring, `/ready` is used, which returns `503` when Qdrant does not respond, and which is the natural choice for an external availability service. `/metrics` (with a key) returns the number of requests, errors, the average latency and the cache statistics.

## Problems specific to this variant

| Symptom | Most likely cause | Solution |
| --- | --- | --- |
| `/ready` returns `503` | `QDRANT_URL` points to `localhost` in a container | set `QDRANT_URL: http://qdrant:6333` in `environment` |
| The backend restarts in a loop | not enough RAM (the models) | `docker stats`, a bigger server, `WEB_CONCURRENCY=1` |
| The stream arrives all at once | `proxy_buffering` is not turned off on `/chat/stream` | check the block in Nginx |
| `502 Bad Gateway` right after the start | the backend is still loading the models | wait, follow `docker compose logs -f backend` |
| All students get `429` | `TRUST_PROXY_HEADERS` is `false`, or `TRUSTED_PROXY_HOPS` is wrong | fix them and restart |
| The widget gets a CORS error | the address is not in `CORS_ORIGINS` | add it (without a trailing slash) and restart |
| The certificate expired | the renewal does not work | `sudo certbot renew --dry-run`, check the hook |
| New code is not visible | the image was not rebuilt | `docker compose build backend && docker compose up -d backend` |

## Security of the server itself

None of the application protection helps if the server is weakly protected. At the very least: SSH only with keys (no password), regular patches of the operating system (`unattended-upgrades` or by hand), only ports 80, 443 and SSH open, permissions `600` on `backend/.env`, and rotation of the keys when in doubt. If Qdrant is ever published outside the internal network, a key must be set for it, and `main.py` reminds of this with a warning for a remote Qdrant without a key.

## Limitations and proposals

This proposal has not been tested on a real server, and several things are deliberately left out:

* **An interruption when updating.** With a single instance, every update means minutes of unavailability.
* **Qdrant without a `healthcheck`** in compose, so the backend can start before the database is ready. The retries soften this, but do not remove it.
* **The certificate through `standalone`** needs a free port 80 when renewing. For the long term, `webroot` is better.
* **`latest` for Qdrant.** It is better to pin a version.
* **No automatic backup.** The backup is a manual procedure, and automating it (cron) is a proposal.
* **No external monitoring.** `/ready` is ready for it, but a service is needed.

I also recommend: `limit_req` in Nginx (above), the `Strict-Transport-Security` header, a second instance of the backend for updates without an interruption, and an automatic snapshot with a copy to another machine.

## Summary

On your own server `main.py` is started, so all the controls from "Security" apply. Only Nginx is public, and Qdrant and Redis are in the internal network. The most common mistake is `QDRANT_URL` pointing to `localhost` in a container. The models are in the image, so a restart does not pull them again, but it takes minutes because of the loading. Nginx must turn off buffering on `/chat/stream`, and the real IP of the client must be read from the right end. This is an alternative, and the production is the Space.