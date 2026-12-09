---
description: "Input protection in AskUGD: how a request is validated (size, Pydantic, cleaning), how the key and the metrics are protected, and how the client safely displays text and links."
---

# Input protection

[← Back to Security](security.md)

AskUGD has one real input: the text of a question and, optionally, a session identifier. But everything else that arrives with it is input too, and can be abused: the headers, the size of the body and the shape of the JSON.

This page follows the path of that input:

1. three checks on the server, before the question reaches the logic;
2. the protection of the secrets (the key and the metrics);
3. the errors that go out;
4. the client, which is the last point where the input and the output touch the user.

Protection against prompt injection is on a [separate page](prompt-injection.md), and the limits on [another](rate-limiting.md).

## At a glance

| Layer                 | What it protects from                         | Where                    | Response             |
| --------------------- | --------------------------------------------- | ------------------------ | -------------------- |
| Body size             | oversized requests                            | `body_size_limit`        | `413`                |
| Shape of the request  | empty, long or malformed fields               | `ChatRequest` (Pydantic) | `422`                |
| Cleaning the text     | control characters, injection phrases         | `sanitize_question`      | the text is cleaned  |
| API key               | unauthorised administration and metrics       | `verify_api_key`         | `401` / `403`        |
| Error messages        | leaking internal details                      | general messages         | `503` / `500`        |
| Client display        | XSS, dangerous links                          | `renderMarkdown`, `safeSourceUrl` | text and links are filtered |

## Three levels of validation

A request passes through three separate checks. Each one is cheap, and each one stops a different kind of problem:

1. `body_size_limit` rejects bodies that are too large (`413`).
2. `ChatRequest` (Pydantic) checks the shape of the JSON (`422`).
3. `sanitize_question` cleans the text that got through.

The order is from the cheapest to the most expensive. The first looks at only one header, the second is automatic in FastAPI, and the third is a regular expression over the text.

### 1. Body size

```python
# 64 KiB е доволно за JSON chat; премалку за base64 слики (намерно — нема upload).
_MAX_BODY_BYTES = 64 * 1024

@app.middleware("http")
async def body_size_limit(request: Request, call_next) -> Response:
    if request.method in ("POST", "PUT", "PATCH"):
        content_length = request.headers.get("content-length")
        if content_length and content_length.isdigit() and int(content_length) > _MAX_BODY_BYTES:
            return Response(
                content='{"detail":"Барањето е преголемо"}',
                status_code=413, media_type="application/json",
            )
    return await call_next(request)
```

The comment says: "64 KiB is enough for a JSON chat; too little for base64 images (deliberately — there is no upload)." The response says "The request is too large".

**Why 64 KiB.** The limit is much more than a question needs. A question of 1000 Cyrillic letters in JSON is about 2 KB (UTF-8, two bytes per letter), or about 6 KB if the client sends the Cyrillic as `\uXXXX` (six characters per letter). Tested: 1000 times "ш" is 2016 bytes with `ensure_ascii=False` and 6016 with the standard `json.dumps`. Both are far below the limit, so a real request never comes near it. The goal is to reject something that is not a question, for example a large image or a file.

**The weakness.** The check looks only at the `Content-Length` header, which is written by the client. A request without it (`Transfer-Encoding: chunked`), or with a falsely small header, gets around this layer. Real protection is a limit at the proxy level (for example `client_max_body_size` in Nginx). On Hugging Face this is controlled by the platform, not by the project. The priority is low, because the next layer rejects an oversized text anyway.

### 2. The shape of the request: `ChatRequest`

This is the most important part of the validation. The model of the body is:

```python
class ChatRequest(BaseModel):
    question: str = Field(..., min_length=1, max_length=settings.max_question_chars)
    session_id: str | None = Field(
        default=None,
        max_length=64,
        pattern=r"^[A-Za-z0-9_-]{8,64}$",
    )
```

FastAPI applies it automatically, before `guard` or anything else is called. The answer is `422`, and the logic never runs, if:

* `question` is empty or longer than 1000 characters;
* `session_id` contains a forbidden character or has a wrong length.

Unknown extra fields are ignored (this is the Pydantic default), so they cannot inject anything.

**Why `session_id` is restricted.** The identifier goes into a Redis key (`rl:s:<id>`), into the logs and into the lookup of the history. The narrow set of characters (`[A-Za-z0-9_-]`) means that it cannot carry a new line, a space, a colon or anything else that would break a key or a log line. The same pattern is repeated in `SESSION_ID_RE` in `sessions.py`.

**Where the length limit is.** `max_length=settings.max_question_chars` is a Pydantic limit, not only a cleaning step. A question of 1001 characters gets `422` and is not cut quietly. In `sanitize_question` the shortening (`prashanje[: settings.max_question_chars]`) is a second line that in practice has nothing left to cut.

**A known mismatch with the widget.** In `ugdAgent.ts`, `MAX_MESSAGE_LENGTH` is 2000, and the server allows only 1000. A student who types 1500 characters gets a `422` error and an unclear message. The solution is for the constant in the widget to become 1000 (or to be read from the configuration).

### 3. Cleaning the text

`sanitize_question` cleans what got through: control characters, spaces and injection phrases. It is described in detail on [the page about prompt injection](prompt-injection.md). Here only its place matters: it is third and last, after the size and the shape.

## Secrets: the API key

The key is needed only for administration (`curl`, metrics), and for access when `CORS_ORIGINS` is not set. The comparison is not `==`:

```python
def verify_api_key(provided: str | None) -> bool:
    if not settings.api_access_key:
        return True
    if not provided:
        return False
    return hmac.compare_digest(provided, settings.api_access_key)
```

**Why `compare_digest`.** An ordinary comparison stops at the first different letter. An attacker who measures how long the response takes for different guesses could reconstruct the key character by character: a guess that matches the first three characters takes slightly longer than one that matches the first two. `compare_digest` compares all the characters and takes the same time wherever the difference is. In practice, network noise makes this attack hard, so this is a cheap standard measure, not a defence against a real attack.

**Open mode.** Look at the first lines: if `API_ACCESS_KEY` is not set, the function returns `True` for everyone. For this reason the key must be set on a public instance. `/metrics` is additionally protected from this case (see below). With a strong key (random, at least 32 characters), guessing is infeasible even without `compare_digest`.

## Secrets: `/metrics`

The metrics reveal how the system works (the number of requests, latency, errors, the cache), which helps someone who is planning an attack. For this reason the default is closed:

```python
@app.get("/metrics")
async def get_metrics(request: Request) -> dict:
    if not settings.api_access_key:
        raise HTTPException(status_code=403, detail="Metrics се затворени: постави API_ACCESS_KEY")
    if not verify_api_key(request.headers.get("x-api-key")):
        raise HTTPException(status_code=401, detail="Невалиден API клуч")
    ...
```

The messages say "Metrics are closed: set API_ACCESS_KEY" and "Invalid API key".

| State                                               | Response                      |
| --------------------------------------------------- | ----------------------------- |
| no `API_ACCESS_KEY` is set                          | `403`, the metrics are closed |
| a key is set, and the request has none or a wrong one | `401`                       |
| a valid key                                         | the metrics                   |

The two codes are different on purpose: `403` means "this endpoint is not turned on yet", and `401` means "there is no valid authentication". The error never says that the key is "close", or how many characters are correct.

## Errors that go out

What is returned to the client is also an input and output control, because a detailed error reveals internals.

```python
GENERIC_ERROR = "Настана грешка при обработката. Обиди се повторно."

except Exception:
    logger.exception("Генерацијата падна")
    raise HTTPException(status_code=503, detail=GENERIC_ERROR) from None
```

The messages say "An error occurred during processing. Try again." and "The generation failed".

* The stack trace and the cause go to the log (`logger.exception`). The client gets a general message.
* Unhandled errors are caught by `observability_middleware`, which returns `{"detail":"Внатрешна грешка"}` ("Internal error") with `500` and `X-Request-ID`, without a stack trace. The request identifier makes it possible to find the record in the log, and reveals nothing to the attacker.
* Validation errors (`422`) are detailed by FastAPI itself (which field and why). This is not sensitive, because it describes only the format of the public API ([API endpoints](../api/api-endpoints.md)).

## The client (the widget)

The client is the last point where the text of the question and of the answer reaches the screen. Four things protect it.

### The question is always text, not HTML

When it is displayed, the user's message is put in with `textContent`:

```ts
if (className.includes("ugd-ai-msg-agent")) {
  el.innerHTML = renderMarkdown(text);   // одговорите од агентот се Markdown
} else {
  el.textContent = text;                 // корисничкиот влез СЕКОГАШ како текст
}
```

The comments say "the answers of the agent are Markdown" and "the user's input is ALWAYS as text".

### The answer is escaped before formatting

The model can return `<script>` or `<img onerror=…>`, directly or because of an injection. For this reason `renderMarkdown` first replaces `&`, `<` and `>`, and only then adds its own tags:

```ts
function renderMarkdown(text: string): string {
  // 1) escape на HTML (XSS безбедност), 2) минимален Markdown -> HTML
  const escaped = text
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
  return escaped
    .replace(/\*\*(.+?)\*\*/g, "<strong>$1</strong>")
    .replace(/^#{1,4}\s+(.*)$/gm, "<strong>$1</strong>")
    ...
    .replace(/\n/g, "<br>");
}
```

The comment says: "1) escape HTML (XSS safety), 2) minimal Markdown -> HTML".

This is a small, purpose-built Markdown, not a library. It creates only `<strong>`, `<br>` and blank spaces, and never creates a link or an image, so a link written in the text of an answer does not become clickable. Because the escaping comes first, nothing that comes from the model can become a tag. Quotation marks are not escaped, but this is not needed: the result is put into the content of an element (`innerHTML`), not into an attribute.

### Links to the sources go only to `ugd.edu.mk`

The only clickable links are in the list of sources, and each one passes through:

```ts
const UGD_HOST_RE = /(^|\.)ugd\.edu\.mk$/i;

function safeSourceUrl(raw: unknown): string | null {
  if (typeof raw !== "string") return null;
  const trimmed = raw.trim();
  if (!trimmed) return null;
  try {
    const parsed = new URL(trimmed);
    if (parsed.protocol !== "https:" && parsed.protocol !== "http:") return null;
    if (!UGD_HOST_RE.test(parsed.hostname)) return null;
    return parsed.href;
  } catch {
    return null;
  }
}
```

The check looks at the host obtained from the `URL` parser, not at the text of the address. The regular expression is anchored on both sides: `(^|\.)` at the start means "starts with `ugd.edu.mk` or is a subdomain", and `$` at the end means "nothing comes after it". Tested:

| Host                                              | Result                            |
| ------------------------------------------------- | --------------------------------- |
| `ugd.edu.mk`, `www.ugd.edu.mk`, `cmus.ugd.edu.mk` | allowed                           |
| `ugd.edu.mk.evil.com`                             | rejected                          |
| `evilugd.edu.mk`                                  | rejected                          |
| `https://ugd.edu.mk@evil.com/x`                   | rejected (the host is `evil.com`) |
| `javascript:alert(1)`                             | rejected (the protocol)           |

The weaker form `includes("ugd.edu.mk")` would let through the first and the third of the bad examples, so the anchored expression is the essential choice.

Other details:

* `http:` is allowed too, not only `https:`. This is a mild weakness if a source is saved with `http://`.
* If a source has no allowed URL, only its title is shown, as plain text.
* Links open with `target="_blank"` and `rel="noopener noreferrer"`, so that the new page has no access to `window.opener`.

### The address of the backend is validated

The widget reads it from `data-api-url` on the embedding tag and cleans it:

```ts
export function sanitizeHttpUrl(raw: string, fallback: string): string {
  const trimmed = (raw || "").trim();
  if (!trimmed) return fallback;
  try {
    const base = typeof window !== "undefined" ? window.location.href : "http://127.0.0.1";
    const parsed = new URL(trimmed, base);
    if (parsed.protocol !== "http:" && parsed.protocol !== "https:") return fallback;
    const path = parsed.pathname.replace(/\/$/, "");
    return `${parsed.origin}${path}`;
  } catch {
    return fallback;
  }
}
```

Only `http` and `https` are allowed, so `javascript:` and `data:` fall back to the default address. When the widget inserts the address into an HTML attribute, it additionally passes it through `escapeHtmlAttr` (which replaces `& " ' < >`).

A note: any `http(s)` address is acceptable, which means that the page that embeds the widget decides which backend it talks to. This is not a vulnerability of AskUGD (the embedder controls its own page anyway), but it is the reason why the widget must not be considered an authenticated connection.

## The container

The backend image runs as an unprivileged user, not as `root`:

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt \
    && useradd -m appuser \
    ...
USER appuser
COPY --chown=appuser:appuser app ./app
```

* Only `app` is copied into the image, not `ingestion/`, `data/` or `.env`. So neither secrets nor ingestion data are in it, and the secrets come from environment variables.
* If someone exploits a vulnerability in the application, they do not get root in the container.
* The `HEALTHCHECK` is on `/health`, which reveals nothing.

## A checklist before going public

The settings are variables of the Space (or `.env` locally). A simple test: `/chat` without an `Origin` should give `403`, and `/metrics` without a key should give `403`.

| Variable                                          | What it does                            | The risk if it is missing             |
| ------------------------------------------------- | --------------------------------------- | ------------------------------------- |
| `CORS_ORIGINS`                                    | which widget may use the API            | browser requests do not work          |
| `API_ACCESS_KEY`                                  | a key for admin and the metrics         | `/chat` is open, `/metrics` is closed |
| `SESSION_SECRET`                                  | the signature of the session identifier | the identifier is not signed          |
| `TRUST_PROXY_HEADERS`, `TRUSTED_PROXY_HOPS`       | the real IP behind a proxy              | everyone looks like one address       |
| `REDIS_URL`                                       | shared limits, history, cache           | no sharing between workers            |
| `LLM_MAX_CALLS_PER_HOUR`, `LLM_MAX_CALLS_PER_DAY` | the global budget                       | no limit                              |
| `QDRANT_API_KEY`                                  | access to a remote database             | a warning at startup                  |

At every start the server writes a warning for the most common omissions (`_lifespan` in `main.py`), so the startup log is the quickest check.

## What is not solved

* **The body limit looks only at `Content-Length`.** The solution is a limit at the proxy.
* **The widget and the server have different length limits** (2000 versus 1000).
* **`http:` is allowed** for a source link.
* **The API key is sent in a header**, so it must always go over HTTPS (provided by the host).
* **There is no CSP.** Protection against XSS relies on the escaping in the client, not on a browser policy. If Markdown with links or images is added, the escaping has to be checked again.
* **A public Space is reachable by anyone.** If the URL of the API is known, anyone can send requests to it. The protection is the limit and the budget, not the secrecy of the address.

## Summary

The input passes through three cheap checks in order: size, shape (Pydantic) and cleaning. Secrets are compared in constant time and the metrics are closed by default. Errors are general. The client displays text escaped and lets links through only to `ugd.edu.mk`. The biggest real gap here is not a security one, but a mismatch: the widget allows 2000 characters, and the server 1000.