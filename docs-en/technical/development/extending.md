---
description: "A guide to extending AskUGD: recipes for the most common changes, such as a new document type, a new language, a new fixed intent, filters, a different LLM provider or embedding model, and tuning the thresholds."
---

# Extension guide

[← Back to Development](development-overview.md)

Recipes for the most common changes. The code is a **skeleton** derived from the described architecture, not a copy of the repository: the names and details in the real code can differ.

{% hint style="info" %}
A principle of the architecture: external dependencies are behind clean boundaries, so most changes are **adding a function**, not reworking something.
{% endhint %}

> Related: [Development overview](development-overview.md) · [Ingesting and refreshing](../backend/ingestion-and-refresh.md) · [Testing](testing.md)

## At a glance

| # | I want to… | What changes | Risk |
|---|---|---|---|
| 1 | add a new type of source (DOCX, HTML) | a new loader function | low |
| 2 | read scanned PDFs | OCR when a page has no text (already implemented, see [OCR](../backend/ocr.md)) | OCR makes mistakes with numbers |
| 3 | support a document with its own structure | a new regular expression and splitter in `chunker.py` | medium |
| 4 | change the LLM provider | configuration only | the style and language of the answers change |
| 5 | add a new language | detection, patterns, messages, translation | medium |
| 6 | add a new fixed intent | one function in `fiksna_namera` | low |
| 7 | filter by cycle, faculty, programme | ingestion, payload indexes, `search` | a too strict filter gives an empty result |
| 8 | change the embedding model | a new collection and a new ingestion | the existing collection is not compatible |
| 9 | add a new endpoint | one route | protect it if it is sensitive |
| 10 | tune the thresholds | settings | measure before and after |

## 1. A new type of source (for example DOCX or HTML)

**What it is.** Only a new **input function** that returns clean text is needed. The rest (`chunk_document`, vectorization, replacement by source) is used without change.

```python
# Skeleton: docx_loader.py
from docx import Document   # python-docx

def load_docx(path) -> str:
    doc = Document(path)
    parts = [p.text for p in doc.paragraphs if p.text.strip()]
    return clean_text("\n\n".join(parts))   # reuses clean_text
```

**Steps.**

1. Write `load_<format>(…) -> str` and raise an exception similar to `PdfError` for errors.
2. Call `clean_text` (it removes invisible characters).
3. If the format has tables, write an extractor that returns `TableBlock[]`.
4. Add it to `run_ingestion.py`.
5. Ingest, then check (see [Ingesting and refreshing](../backend/ingestion-and-refresh.md)).

Figure 3 of the thesis shows a DOCX and HTML input. Check what is already implemented. Web pages (HTML) are already ingested by the web crawler (see [Web sources](../backend/web-sources.md)), so a new loader is needed only for files.

## 2. OCR for scanned PDFs

**What it is.** A scanned PDF has no text layer, so `_extract` would raise `PdfError`. The idea of the recipe: try OCR on the page before raising the error.

```python
import fitz, pytesseract
from PIL import Image
import io

def ocr_page(page) -> str:
    pix = page.get_pixmap(dpi=200)
    img = Image.open(io.BytesIO(pix.tobytes("png")))
    return pytesseract.image_to_string(img, lang="mkd+eng")
```

{% hint style="info" %}
This is the idea in its simplest form. OCR is already part of ingestion in a fuller form (a higher resolution, a cache, a quarantine for documents with personal data): see [OCR](../backend/ocr.md).
{% endhint %}

{% hint style="warning" %}
OCR makes mistakes with numbers, and the accuracy of amounts is critical. Check by hand after every OCR ingestion.
{% endhint %}

## 3. A new kind of document with its own structure

**What it is.** If a document has no "Член N" (an article) but has "Глава" (a chapter) or "Точка" (a point), it needs its own splitter.

**Steps.**

1. Add a regular expression (for example `SECTION_RE`) to `chunker.py`.
2. Add `_chunk_by_sections(text)`, following the example of `_chunk_by_articles`.
3. Extend the decision in `chunk_document` (the threshold and the priority). For articles, the splitter is chosen only when the document has at least 3 occurrences of "Член N"; a new splitter needs a threshold of the same kind.
4. Write a test.

## 4. Replacing the LLM provider

**What it is.** Configuration only:

| What | Where |
|---|---|
| The address of the provider | the base URL in `.env` |
| The key | the API key in `.env` |
| The model | `llm_model` |
| Specific options | `llm_extra()` (for example `reasoning_effort=low` for gpt-oss) |

**Check after the replacement.** `eval/run_eval.py` (it checks the search, which does not depend on the provider) and 20 questions by hand, because the style and the language of the answers change.

## 5. A new language

**Steps.**

1. `detect_language`: if the language is mixed up with another one, add rules (as for Macedonian Latin).
2. `_INJECTION_RE`: add injection phrases in that language (currently Macedonian and English).
3. `_e_obid_izvlekuvanje`, `_e_pozdrav`, `_e_avtorstvo`: add phrases.
4. `no_info_msg`, the refusal, the greeting, the authorship: translate the messages.
5. The translation of the question in `retrieve`: confirm that it supports the language.

## 6. A new fixed intent

**What it is.** A fixed intent answers a recurring question without any search and without a call to the model. It is the cheapest way to handle recurring questions.

```python
def fiksna_namera(surovo, ocisteno):
    if _e_obid_izvlekuvanje(surovo): return _odbieno_msg(surovo)
    if _e_avtorstvo(surovo):         return _avtor_msg(surovo)
    if _e_pozdrav(ocisteno):         return _pozdrav_msg(ocisteno)
    if _e_blagodarnost(ocisteno):    return _blagodarnost_msg(ocisteno)   # new
    return None
```

Here `surovo` is the raw text of the question and `ocisteno` is the cleaned one (see [Data models](data-models.md)).

## 7. Filters by cycle, faculty, programme

**Steps.**

1. At ingestion, extract `cycle`, `faculty` and `program` from the path and put them in the payload.
2. Create payload indexes (`ime` is the name of the collection):

   ```python
   from qdrant_client import models

   client.create_payload_index(ime, field_name="faculty",
                               field_schema=models.PayloadSchemaType.KEYWORD)
   ```
   
3. Add a `query_filter` to `query_points` in `search`:

   ```python
   from qdrant_client import models
   flt = models.Filter(must=[models.FieldCondition(
       key="faculty", match=models.MatchValue(value="Факултет за информатика"))])
   # query_points(..., query_filter=flt)
   ```

4. Decide where the filter comes from (a choice in the widget, or recognition from the question).

**Risk.** A too strict filter gives an empty result. Keep a fallback path without a filter.

## 8. Changing the embedding model

{% hint style="danger" %}
A new model means new vectors. The existing collection is **not** compatible.
{% endhint %}

**Steps.**

1. A new collection (`qdrant_collection` = `askugd_v2`) with the new dimension (`dense_dim`).
2. Adjust the prefixes (`_PASSAGE_PREFIX`, `_QUERY_PREFIX`) according to the model.
3. Ingest everything again.
4. Run `eval/run_eval.py` on both collections and compare.
5. Switch `qdrant_collection`, and keep the old one for a rollback.

## 9. A new endpoint

```python
@app.get("/version")
async def version() -> dict:
    return {"version": "…"}
```

If it is sensitive, protect it like `/metrics`: a key, `403` when the key is not configured, and `401` when the key is wrong.

{% hint style="warning" %}
A route added to `main.py` does not exist on the production Space, because the Space starts `app.py`, not `main.py` (see [Production, Docker and Nginx](../deployment/production-docker-nginx.md)).
{% endhint %}

## 10. Tuning the thresholds

| What | Current value | Effect of increasing it |
|---|---|---|
| The reranking threshold (`RERANK_THRESHOLD`) | `0.15` | more precise, more "no information" |
| `top_k` | `5` | more context, more expensive, more noise |
| `MAX_WORDS`, `PARAGRAPH_TARGET` | `1000`, `800` | larger chunks, less accuracy |
| `OVERLAP_RATIO` | `0.15` | more overlap, a larger database |
| `TABLE_MAX_WORDS` | `350` | larger tables, a less exact match |
| `temperature` | `0.1` | more freedom, more risk of making things up |
| The cache TTL (`CACHE_TTL_SECONDS`) | `900` s | an older answer, more hits |

When a change takes effect: the chunk sizes (`MAX_WORDS`, `PARAGRAPH_TARGET`, `OVERLAP_RATIO`, `TABLE_MAX_WORDS`) apply only after the documents are ingested again, because the chunks are created at ingestion. The other values apply after the backend is restarted.

Measure every change with `eval/run_eval.py` before and after.