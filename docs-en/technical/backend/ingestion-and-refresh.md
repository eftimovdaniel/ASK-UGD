---
description: >-
  An operational guide: how a document is added, changed and removed from the
  database, and how to check that the system gives up-to-date answers.
---

# Ingesting and refreshing the data

The previous pages explain how ingestion works. This one says what you do when a regulation has changed, when a new call for applications comes out or when a university web page has been updated. The goal is simple: after every change, the student should get an answer from the new version, not the old one.

Ingestion only writes to Qdrant, so it can be run while the system is answering students. The only exception is the short window during the replacement of a source, described in section 8.

## 1. What a "source" is and why it is key

Every piece in the database carries the field `source`. It is the glue between a document and its pieces, and the replacement and the deletion are done by it. For this reason you must know exactly what the source is:

* **A local PDF:** the relative path from `data/pdfs/`, for example `vtor ciklus/upis_vtor_2026_27.pdf` ("vtor ciklus" means "second cycle"). It is not only the file name. Two files with the same name in different folders are two different sources.
* **A web page, a PDF from the web or an image:** the whole URL address.

This is from `ingest_pdfs`, where the source is made like this:

```python
izvor = str(pdf.relative_to(PDF_DIR))   # relativna pateka kako izvor
```

The comment says "the relative path as the source". Two practical rules follow from this. If you move the file to another folder, for the system it is a new source. And if you rename it, it is also a new source, and the old one stays in the database.

## 2. Two functions for writing

All the ingestion logic comes down to two functions in `run_ingestion.py`.

```python
def _push(parchinja, izvor, dry_run) -> int:
    ...
    upsert_chunks(tekstovi, metadatoci, identifikatori)   # samo dodava / prepisuva po ID
    return len(parchinja)

def _replace_source(parchinja, izvor, dry_run) -> int:
    if not parchinja:
        logger.warning("%s: 0 парчиња — старите податоци остануваат недопрени", izvor)
        return 0
    if not dry_run:
        _osiguri_kolekcija()
        delete_by_source(izvor)          # prvo gi brise starite parcinja na izvorot
    return _push(parchinja, izvor, dry_run)   # pa gi zapisuva novite
```

The comments say: "only adds / overwrites by ID", "first deletes the old pieces of the source" and "then writes the new ones". The warning says "{source}: 0 pieces — the old data remains untouched".

**What it does.** `_push` writes pieces. `_replace_source` first deletes all the existing pieces of that source, and then calls `_push`.

**Why it is like this.** The ID of a piece is made from the source, the serial number and the text (`_stable_id`). If the text changes, the ID changes, so "overwriting" does not touch the old piece. Without an explicit deletion, the old and the new version would live together, and the search could return a deadline or a price from either. `_replace_source` solves this by deleting everything under that source before the write.

**Protections in the code.** If the new version gives no piece at all (for example the page did not load), the old data stays. If it is `--dry-run`, there is no deletion and no write.

**Where which is used.** After the fix, all sources pass through `_replace_source`: local PDFs (`ingest_pdfs`, `ingest_one`), web pages (`_ingest_page`), PDFs from the web (`_ingest_crawled_pdf` and a direct link) and images (`_ingest_slika`). So "same name, new content" is replaced automatically everywhere.

**What the code does NOT save you from.** It replaces only the source that you are ingesting now. If you rename the document, the old name is not touched, because the code does not know it is the same document. This is the case in section 6.

## 3. Running ingestion

```bash
python -m ingestion.run_ingestion                # сè: PDF од data/pdfs + веб-извори
python -m ingestion.run_ingestion --only pdf     # само локални PDF
python -m ingestion.run_ingestion --only web     # само веб-извори од sources.yaml
python -m ingestion.run_ingestion --file "vtor ciklus/upis_vtor_2026_27.pdf" -v
python -m ingestion.run_ingestion --dry-run -v   # проба: ништо не се запишува
python -m ingestion.ingest_one "data/pdfs/vtor ciklus/upis_vtor_2026_27.pdf"
```

The comments say: everything: PDFs from `data/pdfs` + web sources; only local PDFs; only web sources from `sources.yaml`; a trial: nothing is written.

The commands are run from the `backend/` folder.

**`--file`** takes a name or a relative path and can be repeated several times. It looks for a match by the whole path, by the name or by the end of the path (`_izberi_pdfovi`), so often just the name is enough. If there is no match, it reports an error. It cannot be combined with `--only web`.

**`--dry-run`** reads and splits the documents and shows how many pieces would be written, but does not touch Qdrant. Always run it before a real ingestion of a new or changed document. It does not delete the old pieces either, so it is completely safe.

**`ingest_one`** is a shortcut for one PDF. It does the same as `--file`, but without loading the web sources.

**Output.** At the end the script prints the total pieces and sources, how many documents are in quarantine and a list of failed sources. If something failed, the exit code is `1`, and an error with one source does not interrupt the others.

```
Вкупно 143 парчиња од 3 извори во 'AskUGD' (hybrid=True, карантин=0)
```

This line says "Total 143 pieces from 3 sources in 'AskUGD' (hybrid=True, quarantine=0)".

## 4. A new document

1. Put the PDF in the appropriate folder in `data/pdfs/`, in the structure cycle / faculty / programme. The folders become metadata (`ciklus`, `fakultet`, `nasoka`) by which the source is filtered and displayed.
2. Run a trial: `python -m ingestion.run_ingestion --file "<path>" --dry-run -v`.
3. If the number of pieces is reasonable and the document is not in quarantine, run without `--dry-run`.
4. Clear the cache (section 7) and check (section 9).

A PDF is rejected if it has more than 500 pages (`MAX_PAGES`) or is larger than 50 MB (`MAX_FILE_BYTES`). A scanned document is processed with OCR (see "OCR"), and if it contains personal data, it goes to `data/ocr/za_pregled/` and waits for manual review.

Optionally, `data/pdfs.yaml` can give a title and a link for every PDF:

```yaml
pdfs:
  - file: "vtor ciklus/upis_vtor_2026_27.pdf"
    title: "Упис на втор циклус 2026/27"
    url: "https://www.ugd.edu.mk/..."
    tables: true
```

The title reads "Enrolment in the second cycle 2026/27". The field `file` is the same as the source (a relative path, or just a name). If the entry is missing, the title is the file name. `tables: false` turns off table extraction for that document.

## 5. Changing an existing document with the same name

Replace the file with the new version under the same name and in the same folder, and then run:

```bash
python -m ingestion.run_ingestion --file "vtor ciklus/upis_vtor_2026_27.pdf" --dry-run -v
python -m ingestion.run_ingestion --file "vtor ciklus/upis_vtor_2026_27.pdf" -v
```

`_replace_source` deletes the old pieces of that source and writes the new ones. There is no manual deletion. Then clear the cache.

The same applies to web pages. You run `--only web` and every page from `sources.yaml` is fetched again and replaced by its URL. For a source with `crawl: true`, every page that is found and every PDF that is found is a separate source and is replaced individually.

{% hint style="info" %}
If a page that existed before no longer exists (the crawl did not find it), its old pieces stay, because the code replaces only what it finds. Such sources are deleted manually, as in section 6.
{% endhint %}

## 6. A new name and removal: manual deletion

This is the only case that is not automatic. A typical example: the call is now `konkurs-2026.pdf`, and the old `konkurs-2025.pdf` stays.

The procedure: ingest the new document, count the pieces of the old name, delete them and count again.

The code in the project already has a function for deleting (`delete_by_source`) and a client for Qdrant (`get_client`), so you do not need anything new. From `backend/`:

First find the exact name of the source, because a mistake in writing (letters, a space, `.pdf`) means 0 deleted or, even worse, someone else's source:

```bash
python - <<'EOF'
from app.config import settings
from app.core.vectorstore import get_client

klient = get_client()
izvori, nastapka = set(), None
while True:
    tocki, nastapka = klient.scroll(
        settings.qdrant_collection, limit=500, offset=nastapka,
        with_payload=["source"], with_vectors=False)
    izvori.update(t.payload["source"] for t in tocki)
    if nastapka is None:
        break
for i in sorted(izvori):
    print(i)
EOF
```

Then count the pieces of the source you are deleting:

```bash
python - <<'EOF'
from qdrant_client import models
from app.config import settings
from app.core.vectorstore import get_client

IZVOR = "vtor ciklus/konkurs-2025.pdf"      # точно како што е испишан погоре
filter_ = models.Filter(must=[models.FieldCondition(
    key="source", match=models.MatchValue(value=IZVOR))])
print(get_client().count(settings.qdrant_collection, count_filter=filter_, exact=True).count)
EOF
```

The comment says "exactly as it is printed above". If the number is above 0 and within what is expected, delete with the function from the project:

```bash
python -c "from app.core.vectorstore import delete_by_source; delete_by_source('vtor ciklus/konkurs-2025.pdf')"
```

Run the count again: the result must be 0. At the end also delete the file from `data/pdfs/`, otherwise it comes back at the next full ingestion.

If you use Qdrant through `curl`, the same is done with `points/count` and `points/delete` (in Qdrant Cloud add `-H 'api-key: <key>'`). The ready scripts above are more practical, because they read `QDRANT_URL` and `QDRANT_API_KEY` from the same `.env` that the application uses, so they work both locally and in the cloud.

{% hint style="danger" %}
Deletion is irreversible. The most common mistake is a new name without deleting the old one: the search then finds both 2025 and 2026 and may return an old deadline or price that looks like an official answer.
{% endhint %}

If you pull documents from the Document API with `pull_docs.py` (files in `data/pdfs/from_api/`, named `<id>_<title>.pdf`, and `--since` limits from which date), the documents deleted in the API are only written to the log and are not deleted from the database. The deletion is your responsibility, as above.

## 7. The answer cache

Answers are cached (key `ans:<sha256>`, period `CACHE_TTL_SECONDS`, by default 900 seconds), so after a change in the database old answers can be returned for up to 15 minutes. For a change of deadlines, prices or rules, clear the cache.

| Environment               | How                          |
| ------------------------- | ---------------------------- |
| Without Redis (in memory) | restart the backend          |
| Redis                     | delete only the keys `ans:*` |

```bash
redis-cli --scan --pattern 'ans:*' | xargs -r redis-cli del
```

`FLUSHDB` is deliberately not used: it deletes the whole Redis, including the rate limits and the sessions. There is no separate endpoint for clearing (`clear()` exists in the code, but is not reachable from outside).

## 8. The window during replacement

`_replace_source` first deletes, and only then vectorizes and writes. During that period the source may have no pieces, so a question about that document may return "no information". For small documents this is a few seconds, for large ones (hundreds of pieces) longer, depending on the processor. It is safest to run it when there are few students (at night or at the weekend), and before a larger refresh make a snapshot (section 10).

If something fails after the deletion (for example Qdrant becomes unavailable), `_with_retries` tries up to three times with a pause of 1 and 2 seconds. If it still does not succeed, the source stays empty and the script reports it in the list of failed sources, so just run the same command again.

## 9. Checking that it worked

| # | Check                                               | Expected                                            |
| - | --------------------------------------------------- | --------------------------------------------------- |
| 1 | The log of the script                               | no failed sources, exit code 0                      |
| 2 | The number of pieces of the source (section 6)      | above 0 and reasonable for the size of the document |
| 3 | Running the same command again                      | the same number of pieces, no duplicates            |
| 4 | A test question about content from the new document | the source is among the cited                       |
| 5 | A test question about a price or code from a table  | the amount is tied to the column                    |
| 6 | `python -m eval.run_eval`                           | hits of at least 80% (`MIN_HIT_RATE`)               |

The test question (check 4) can be run directly:

```bash
curl -N -X POST http://localhost:8000/chat/stream \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <клуч>" \
  -d '{"question": "Кој е рокот за пријава на конкурсот?"}'
```

`<клуч>` means `<key>`, and the question reads "What is the deadline for applying to the call?". In the `sources` event there should be the new source, not the old one.

## 10. Yearly refresh and a backup

Before a larger refresh, make a snapshot of the collection so that you can go back. The command and the place where the snapshot is kept depend on your environment and the version of Qdrant, so check them in the Qdrant documentation. On Qdrant Cloud snapshots are made from the Cluster interface.

A checklist for a new academic year:

1. Put the new PDFs (`konkurs-<year>.pdf`) and run a trial with `--dry-run`.
2. Ingest them and check the number of pieces.
3. Count and delete the old sources (section 6).
4. Refresh the web sources: `python -m ingestion.run_ingestion --only web`.
5. Clear the cache.
6. Run `eval.run_eval` and ask 5 to 10 manual questions about deadlines and prices.

Consistent naming (`konkurs-<year>.pdf`) makes it easier to find the old sources in the list.

## 11. Common problems

| Symptom                                      | Cause                                                | Solution                                                                  |
| -------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------- |
| The answer still shows the old deadline      | the cache, or an old source stayed (a new name)      | clear the cache (section 7), then list and delete the old one (section 6) |
| "contains no extractable text"               | OCR did not read with confidence above the threshold | a better scan, see "OCR"                                                  |
| "has N pages (limit …)"                      | over 500 pages                                       | split the document                                                        |
| The document does not appear in the database | it fell into quarantine (`data/ocr/za_pregled/`)     | review it manually                                                        |
| The number of pieces is 0                    | the document gave no text                            | the old one stays untouched, check the log                                |
| The price is not tied to the column          | the table was not recognised                         | see "Table extraction"                                                    |
| An error when writing to Qdrant              | the network or Qdrant is unavailable                 | check `/ready`, run again                                                 |
| A hit rate under 80%                         | the new document changes the search                  | review which questions do not hit                                         |

For a problem that you cannot solve, write to danieleftimov188@gmail.com.