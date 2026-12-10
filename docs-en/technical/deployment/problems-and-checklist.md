---
description: "How to find the cause when an answer is bad or the system does not work: debugging by layer, symptom to module, a table of problems with a check and a solution, and checklists for the Space and for your own server."
---

# Problems and checklist

[← Back to Deployment](deployment.md)

When something does not work, the question is usually "why", not "what". This page is organized around that: first a method for finding the layer where the problem is, then tables symptom by symptom, then what to read in the logs, and at the end two checklists, one for the Space (the production) and one for Docker on your own server. Many symptoms differ in the two places, because the Space starts `app.py`, not `main.py` ([Production, Docker and Nginx](production-docker-nginx.md)), so wherever it matters, the labels "Space" and "local/Docker" keep them apart.

## Debugging by layer

A bad or empty answer has one of three causes, and they are checked in order, because each depends on the previous one.

| # | Question | How to check | If not |
|---|---|---|---|
| 1 | Is the data in the database? | the number of chunks per source in Qdrant | a problem of **ingestion** |
| 2 | Does `retrieve` return that chunk? | `eval/run_eval.py` or a call to `retrieve` | a problem of **search** (hybrid, threshold, reranking, query preparation) |
| 3 | Does the model answer correctly from the context? | the system prompt, the context, the language | a problem of **generation** |

The first check is directly in Qdrant, with the number of points per `source`:

```bash
curl -s -X POST "$QDRANT_URL/collections/AskUGD/points/count" \
  -H 'Content-Type: application/json' -H "api-key: $QDRANT_API_KEY" \
  -d '{"filter":{"must":[{"key":"source","match":{"value":"file.pdf"}}]},"exact":true}'
```

If the number is `0`, the document has not been ingested (or it was ingested under another `source` name). If it is above zero, go to the second step. The second one is run from `backend/`:

```bash
.venv/bin/python eval/run_eval.py              # search: does it find the expected source
.venv/bin/python eval/run_eval.py --pipeline   # and the intents, the output check, through the same flow
.venv/bin/python eval/run_eval.py --answers    # and the answer from the model (spends calls)
```

The success threshold is `0.8` (`MIN_HIT_RATE`): if fewer than 80% of the test questions find the expected source, the script fails. The test set is small (about twenty questions), so "passes" does not mean "works for everything". The third step is checked by reading the answer and the sources given to the model, and with `--answers`.

One warning about the second step: the test questions are in Macedonian, so `eval` does not cover the English path and the translation ([Query preparation](../backend/rewrite-and-translation.md)).

## Symptom to module

| Symptom | Most likely module |
|---|---|
| The price has no column or is in the wrong column | `table_extractor.py` |
| A table from the second page has no header | `extract_tables` (`tekoven`) |
| An article is split or mixed up | `chunker.py` (`ARTICLE_RE`, threshold ≥ 3) |
| An exact code (`723019`) is not found | the BM25 vector, `USE_HYBRID` |
| A synonym is not found | the dense vector, the e5 prefixes |
| An English question gives weak results | query preparation: the translation is almost never searched |
| A follow-up question ("and for the second cycle?") gives a wrong answer | `rewrite.py`: it was not rewritten, or rewritten wrongly |
| Macedonian Latin is rewritten wrongly | `language.py` (`is_mk_latin`, `_TERMS`) |
| The answer is in the wrong language | `detect_language` |
| An old price or deadline | the cache (TTL 900 s) or an old source in the database |
| "No information" although the document exists | the rerank threshold (`RERANK_THRESHOLD`), `eval` |
| The answer contains `[отстранета инструкција]` (instruction removed) | `neutralize_injections` deleted an innocent phrase (for example `act as a`) |
| The answer is replaced with a refusal for no reason | `scrub_leaked_answer`: a fingerprint that appeared in normal text |
| Leaking of instructions | `scrub_leaked_answer`, `promptGuard.ts` |
| `429` for many students | the per-IP limit, `TRUST_PROXY_HEADERS` and `TRUSTED_PROXY_HOPS` |

## Table of problems

### Availability and access

| Symptom | Cause | Check | Solution |
|---|---|---|---|
| The Space does not respond, or the first question takes minutes | cold start: the models are being loaded | the time of the first request | wait, it is faster later. More in [Capacity and performance](capacity-and-performance.md) |
| `404` on `/health`, `/ready`, `/metrics` on the Space | those routes are in `main.py`, and the Space starts `app.py` | `curl $URL/health` | expected according to the code, it is not an error. For monitoring, they would have to be added to `app.py` |
| `/ready` fails (local/Docker) | Qdrant unavailable | `docker compose ps` | `docker compose up -d` |
| A "CORS" error in the browser | the address is not in the list in `app.py` | the console in DevTools | add it to `allow_origins` in `app.py` and publish (`git push space main`) |
| `403` from the widget | the `Origin` is not in `CORS_ORIGINS` (the variable), and there is no key | the `Origin` header in DevTools | add the address, without a trailing slash, and restart |
| `403` on `/metrics` (local/Docker) | `API_ACCESS_KEY` is not set | the variables | set a key |
| `401` on `/metrics` | a wrong key | the `X-API-Key` header | check the key |
| `422` | an empty question, longer than 1000 characters, or an invalid `session_id` | the body of the error, `detail` | the widget allows 2000 characters and the server 1000: shorten or align them |
| `413` (local/Docker) | a body over 64 KiB | the size of the request | shorten it. On the Space, this check does not exist |
| The browser gets `405` on `/chat/stream` on the Space | Gradio serves the site through Node (SSR) | `GRADIO_SSR_MODE` | `app.py` turns SSR off. Do not change it, and do not upgrade the Gradio version without testing |

### Limits and quota

| Symptom | Cause | Check | Solution |
|---|---|---|---|
| `429` for all students | `TRUST_PROXY_HEADERS=false` behind a proxy, so everyone is one address | what is written in `X-Forwarded-For` | `TRUST_PROXY_HEADERS=true` and the correct `TRUSTED_PROXY_HOPS` ([Configuration](configuration.md)) |
| `429` too early | `RATE_LIMIT` is too small | `RATE_LIMIT` and `RATE_LIMIT_IP` | increase them |
| "The service is temporarily overloaded" (`503`) | the budget is spent (`LLM_MAX_CALLS_*`) | the variables | wait until the next hour or day, increase the limit, improve the cache |
| An English question is refused with "overloaded", while a Macedonian one passes | `translate_query` throws the exhaustion further, and `rewrite` swallows it | the question is in another language | a fix in the code ([Query preparation](../backend/rewrite-and-translation.md)); temporarily, increase the limit |
| A `429` from the Gradio page never happens | that page bypasses `guard` | | a known limitation ([Limitations](limitations.md)) |

### Answer and search

| Symptom | Cause | Check | Solution |
|---|---|---|---|
| "No information" for every question | an empty database or unavailable Qdrant | the number of points, the log | ingest documents, check `QDRANT_URL` and the key |
| "Пребарувањето е недостапно" (the search is unavailable) | Qdrant or the embedding is unavailable (`RetrievalUnavailable`) | the log | check the database and the network |
| Reranking does not work | the model did not load | the log "Reranker не се вчита" (the reranker did not load) | it works without it (with a weaker order), check memory and the network |
| An old price or deadline after a correction | the cache keeps an answer for 15 minutes | `cache_hits` | wait or restart |
| Duplicates in the sources | a new `source` without deleting the old one | points per `source` | delete the old one ([Ingesting and refreshing](../backend/ingestion-and-refresh.md)) |
| Repeated and confusing answers | a history from a previous topic | | "New conversation" (the history is up to 6 exchanges and lives for 1 hour) |
| An English question gives a weak result | the translation is made, but the second variant is not searched | the log "Retrieval: … кандидати" (candidates) | write the question in Macedonian. A fix has been proposed |
| "and for the second cycle?" does not understand the context | the follow-up pattern does not match, or the rewriting failed | the log "Query rewrite" (if it is absent, it was not attempted) | rewrite the question so that it stands on its own |
| Macedonian Latin gives nonsense | `is_mk_latin` was wrong (for example the German `nie`) | the log "Транслитерација" (transliteration) | write it in Cyrillic |
| The answer is suddenly replaced with a refusal | the output check (`redact`) | the log "Одговорот е заменет" (the answer was replaced) | if it is a false positive, check the fingerprints in `_LEAK_ANSWER_MARKERS` |

### Ingestion

| Symptom | Cause | Check | Solution |
|---|---|---|---|
| `PdfError`: no extractable text | a scanned document without OCR | `pdffonts` | OCR, or a PDF with a text layer |
| `PdfError`: password | the document is protected | | remove the password |
| A document in `ocr_failed.txt` | OCR confidence below 60 | `data/ocr/ocr_failed.txt` | a better scan ([OCR](../backend/ocr.md)) |
| A document in `za_pregled` | it contains names (quarantine) | `data/ocr/za_pregled` | a manual review |
| A Redis error in the logs | Redis unavailable | the log "Redis … недостапен" (unavailable) | the system continues in memory, fix Redis |

### Streaming and proxy

These apply only to Docker and Nginx on your own server ([Alternative: Docker and Nginx](production-docker-nginx.md)).

| Symptom | Cause | Check | Solution |
|---|---|---|---|
| The stream arrives all at once | the proxy buffers the response | `proxy_buffering` | `proxy_buffering off` on `/chat/stream` |
| The answer is cut off | a short `proxy_read_timeout` | the Nginx logs | increase it |
| `502` or a cut-off after 120 s | `gunicorn --timeout 120` | | increase it, or shorten the answer |

## What to read in the logs

The application writes short, recognizable messages, and searching for them most often leads straight to the cause. The messages are written in Macedonian by the code, so they are given here as they appear, with a translation:

| Message (beginning) | What it means |
|---|---|
| `Retrieval: N кандидати → M по rerank/threshold` (N candidates → M after rerank/threshold) | how many chunks the search found and how many remained after reranking |
| `Query rewrite: … → …` | the question was rewritten (if it is absent, it was not rewritten) |
| `Транслитерација: … → …` (Transliteration) | Macedonian Latin was converted to Cyrillic |
| `Injection обид детектиран во прашање` (injection attempt detected in a question) | `sanitize_question` found a phrase |
| `Одговорот е заменет — детектиран истечен системски текст` (the answer was replaced, leaked system text detected) | the output check replaced the answer |
| `Reranker не се вчита (…)` (the reranker did not load) or `Rerank падна (…)` (rerank failed) | reranking is turned off, the rank from the search is used |
| `Пребарувањето е недостапно (Qdrant/embeddings)` (the search is unavailable) | all the variants failed |
| `Redis … недостапен — fallback на in-memory` (Redis unavailable, fallback to in-memory) | Redis went down |
| `Query rewrite прескокнат — LLM буџет` (query rewrite skipped, LLM budget) | the budget is spent |

Two notes. The question is not written to the log, only these short messages. And on the Space `main.py` is not loaded, so the JSON logs (`ts`, `level`, `logger`, `request_id`, `msg`) and `X-Request-ID` do not exist, and how many of these messages are visible depends on how Gradio sets up logging. If a message is absent, that does not mean it did not happen.

## Checklist: Hugging Face Space

This is the production.

**Variables**

- [ ] `LLM_API_KEY`, `QDRANT_URL`, `QDRANT_API_KEY` are set (as Secrets)
- [ ] `CORS_ORIGINS` is only the addresses of the widget and the documentation, without a trailing slash
- [ ] `allow_origins` in `app.py` are the same addresses (two lists, see [Space](production-docker-nginx.md))
- [ ] `API_ACCESS_KEY` and `SESSION_SECRET` are set (strong, random)
- [ ] `TRUST_PROXY_HEADERS=true` and `TRUSTED_PROXY_HOPS` checked
- [ ] `LLM_MAX_CALLS_PER_HOUR` and `LLM_MAX_CALLS_PER_DAY` are set (turned off by default)

**Check after publishing**

- [ ] `POST /chat` without an `Origin` and a key returns `403`
- [ ] A question from the widget returns an answer with sources, and the stream does not arrive all at once
- [ ] The first question after a wake-up is acceptable to a user (a known cold start)
- [ ] `/gradio_api/info` does not reveal `odgovori` without protection (or it is accepted)
- [ ] The Gradio version (`sdk_version`) is the same as at the last test

**Data**

- [ ] All the expected sources are ingested (the number of points per source is above 0)
- [ ] `eval/run_eval.py` gives at least 80%
- [ ] The tables have been checked by hand against the price list
- [ ] The old versions of calls for applications and calendars have been deleted
- [ ] A Qdrant snapshot has been made
- [ ] A procedure for the yearly refresh exists

## Checklist: Docker on your own server

Only if the alternative is used.

**Security**

- [ ] `API_ACCESS_KEY` and `SESSION_SECRET` are set (`session_id` has the form `nonce-signature`)
- [ ] `CORS_ORIGINS` is only the real addresses
- [ ] `TRUST_PROXY_HEADERS` and `TRUSTED_PROXY_HOPS` match the topology
- [ ] `/metrics` returns `401` or `403` without a key
- [ ] `.env` is not in git, nor in the image
- [ ] HTTPS on the proxy

**Availability**

- [ ] `REDIS_URL` is set if there is more than one process
- [ ] A body size limit in the application (`413`) and on Nginx
- [ ] `proxy_buffering off` for `/chat/stream`
- [ ] The limits on LLM calls are set
- [ ] The model cache is on a persistent volume
- [ ] `/ready` is connected to monitoring or a load balancer
- [ ] `/metrics` is checked (latency, errors, cache hit rate)

## Summary

- The problem is searched for by layer: ingestion, search, generation. The first check is the number of points per source.
- The production is a Hugging Face Space that starts `app.py`, so `/health`, `/ready`, `/metrics`, `413` and `X-Request-ID` do not exist there, and CORS is written both in code and in a variable.
- The most common causes of "it does not work" are `CORS`/`Origin` (two lists), `TRUST_PROXY_HEADERS` and the cold start.
- Three bad behaviors are not an error in the configuration but in the code: the translation to English is almost never used, an exhausted budget refuses English questions, and `eval` misses both.
- The limits on LLM calls are off until they are set.
- Changing the embedding model requires a new collection and a new ingestion.