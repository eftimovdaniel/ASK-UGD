---
description: >-
  How documents get into the system: PDF and web sources, text cleaning with
  PyMuPDF, table extraction with pdfplumber, limits, errors and ingestion
  commands
---

# Document ingestion

[← Back to Backend](backend.md)

This page describes how documents get into the system and how text and tables are extracted from them. This is the first half of the writing path (ingestion). The second half, splitting into pieces, vectorization and writing to the database, is on the page [Processing and storing](processing-and-storage.md).

Ingestion prepares knowledge. It runs in advance, not in real time, and is repeated whenever the documents change. The student never waits for it, and the system can work normally while ingestion is running, because the only place where ingestion and answering meet is [Qdrant](qdrant-collection.md).

The same layout applies to every part below: what it does, the code, why it is like this and how it can be changed.

## 1. Overview

| Question                     | Answer                                                               |
| ---------------------------- | -------------------------------------------------------------------- |
| When does it run?            | in advance, when documents are added or changed                      |
| What does it read?           | PDF documents (digital and scanned), web pages and images from UGD   |
| What does it write?          | only to Qdrant                                                       |
| Does it affect the students? | no                                                                   |
| Orchestrator                 | `ingestion/run_ingestion.py`                                         |

Steps 1 and 2 are on this page, and 3 and 4 are on the page about processing and storing.

{% hint style="info" %}
OCR is part of the text extraction. Pages without a text layer are read with Tesseract (Macedonian and English), with a cache and a quarantine for documents with personal data. There are more details on the page [OCR and quarantine](ocr.md). The input formats are PDF (digital or scanned), HTML and images. DOCX is not read directly, so Figure 3 of the thesis, which shows "DOCX", does not match the code.
{% endhint %}

### Principles

Ingestion is guided by five rules. Prose and tables are treated differently, because prose is read linearly, and a table by position. Running it again must not create duplicates (idempotence). A damaged page or table is skipped and does not bring down the whole document. The text is cleaned of noise and invisible characters. And every piece passes through the neutralisation of dangerous phrases before being written. The replacement of an old source is explained on the page about processing, because it does not apply equally to all kinds of sources.

## 2. Sources

### What it does

Documents come from two places: local PDFs in a folder and web sources listed in the configuration.

| Source       | Where it is                       | What it is                                                         |
| ------------ | --------------------------------- | ------------------------------------------------------------------ |
| local PDFs   | `backend/data/pdfs/`              | regulations, price lists, calls for applications, academic calendars |
| web sources  | `backend/data/sources.yaml`       | pages on ugd.edu.mk and the PDFs found on them                     |
| Document API | `DOC_API_URL` and `DOC_API_TOKEN` | an optional source of documents from a university database         |

Web pages are fetched by `ingestion/html_scraper.py` (the crawler). They and the PDFs found on them are read directly from memory (`load_pdf_bytes`), without being written to disk. There is more on the page [Web sources and the Document API](web-sources.md).

### Folder structure

Local PDFs are organised into folders, and the structure carries information. The first folder is the cycle, the third is the faculty, the fourth is the programme. They become metadata of every piece (`ciklus`, `fakultet`, `nasoka`):

```python
pateka_delovi = pdf.relative_to(PDF_DIR).parts[:-1]      # папките без името на датотеката
for parche in parchinja:
    if len(pateka_delovi) >= 1:
        parche.metadata["ciklus"] = pateka_delovi[0]
    if len(pateka_delovi) >= 3:
        parche.metadata["fakultet"] = pateka_delovi[2]
    if len(pateka_delovi) >= 4:
        parche.metadata["nasoka"] = pateka_delovi[3]
```

The comment says "the folders without the file name". Note that the second folder (index 1) is not used. The structure has to follow this convention, otherwise `fakultet` and `nasoka` will get wrong values. The source (`source`) is the relative path inside `data/pdfs`, so two files with the same name in different folders are two different sources.

### Optional manifest

Besides the folders, a title and a link can be set for every document in `data/pdfs.yaml`. Every entry has a `file` field (the name or relative path of the file), and optionally `title`, `url` and `tables`:

```yaml
pdfs:
  - file: "vtor ciklus/upis_vtor_2026_27.pdf"
    title: "Конкурс за упис, втор циклус 2026/27"
    url: "https://www.ugd.edu.mk/..."
    tables: true
```

The folder name "vtor ciklus" means "second cycle", and the title reads "Call for enrolment, second cycle 2026/27". `title` is the title the student sees under the answer (if it is missing, the file name is used), `url` is the link, and `tables: false` turns off table processing for that document. The manifest is looked up first by the relative path, then by the file name. An invalid entry is skipped with a warning, and invalid YAML is ignored completely.

### How to change it

A new local document is put in the appropriate folder under `data/pdfs/`. A new web source is added to `sources.yaml`. How many pages and how deep the crawler goes is set per source (`max_depth`, `max_pages`), and `fetch_pdfs` decides whether the PDFs that are found are downloaded too.

## 3. Types of documents and challenges

| Type                | Characteristics                         | Challenge                                  |
| ------------------- | --------------------------------------- | ------------------------------------------ |
| regulations         | divided into articles                   | natural boundaries for splitting           |
| price lists         | tables with a price and a code          | the meaning is in the position (column, row) |
| calls               | seasonal, change every year             | outdated data, refreshing is needed        |
| academic calendars  | tables across several pages             | losing the header                          |
| web pages           | frequent changes                        | direct ingestion from the internet         |
| scanned documents   | an image instead of text                | OCR is needed                              |

## 4. Extracting text (`pdf_loader.py`)

### Why it is not simple

PDF is a format for display, not for machine reading. A page is a list of instructions such as "draw the character at position (72, 700)". There is no notion of a paragraph, a heading or a reading order. The PyMuPDF library (`fitz`) reconstructs the text from the geometry, so the raw result contains repeated headers and page numbers on every page, invisible characters (zero-width, soft hyphens) and line breaks that can change the order of words.

### Cleaning (`clean_text`)

```python
NOISE_PATTERNS = [
    r"УНИВЕРЗИТЕТСКИ\s+ГЛАСНИК",
    r"Број\s+\d+,\s*\w+\s+\d{4}",
    r"Ознака:\s*\S+",
    r"Верзија:\s*\S+",
    r"Страница\s*\d+\s*/\s*\d+",
    r"Овој документ е сопственост.*?авторски права\.",
    r"Забрането е\s+фотографирање.*?запис\.",
]
_NOISE_RE = re.compile("|".join(NOISE_PATTERNS), re.IGNORECASE | re.DOTALL)
_INVISIBLE_RE = re.compile("[\u200b\u200c\u200d\u2060\ufeff\u00ad]")

def clean_text(text: str) -> str:
    text = _NOISE_RE.sub(" ", text)                      # заглавија и потписи
    text = _INVISIBLE_RE.sub("", text)                   # невидливи знаци
    text = text.replace("\xa0", " ")                     # тврд простор
    text = "".join(znak for znak in text
                   if znak == "\n" or znak == "\t" or ord(znak) >= 32)   # контролни знаци
    text = re.sub(r"\n\s*\n+", "\n\n", text)             # повеќе празни редови во еден
    text = re.sub(r"[ \t]+", " ", text)                  # повеќе празнини во една
    return text.strip()
```

The comments say: headers and signatures, invisible characters, hard space, control characters, several empty lines into one, several blanks into one.

What each pattern catches:

| Pattern                                          | What it catches                                                     |
| ------------------------------------------------ | ------------------------------------------------------------------- |
| `УНИВЕРЗИТЕТСКИ\s+ГЛАСНИК`                       | the header of an official gazette ("University Gazette")            |
| `Број\s+\d+,\s*\w+\s+\d{4}`                      | "Број 12, март 2024" (Issue 12, March 2024)                         |
| `Ознака:\s*\S+`, `Верзија:\s*\S+`                | the code and version of a document ("Ознака: ПР-05", "Code: PR-05") |
| `Страница\s*\d+\s*/\s*\d+`                       | "Страница 3 / 8" (Page 3 / 8)                                       |
| `Овој документ е сопственост.*?авторски права\.` | a legal notice ("This document is the property… copyright."); `.*?` is lazy so that it does not swallow too much |
| `Забрането е\s+фотографирање.*?запис\.`          | a ban on recording ("Photographing… is forbidden … recording.")     |

Tested on the real function, an input that contains a header, a code, a version, invisible characters and a page number:

```
УНИВЕРЗИТЕТСКИ ГЛАСНИК / Број 12, март 2024 / Ознака: ПР-05 / Верзија: 3
Член 5
Студентот[invisible character] е[hard space]должен  да[soft hyphen]
уплати надоместок.
Страница 3 / 8
```

gives:

```
Член 5
Студентот е должен да
уплати надоместок.
```

The text reads "Article 5. The student is obliged to pay a fee."

### Why it is like this

All the patterns are joined with `|` into one regular expression that is compiled once at module level. This is considerably faster than applying each one separately over hundreds of documents and thousands of pages. `re.DOTALL` is needed for a notice that stretches over two lines, and `re.IGNORECASE` for differences in upper and lower case.

Invisible characters are deleted because for BM25 the words `надоместок` and `надо­месток` (with a soft hyphen) are two different tokens. The user would never write the second one, so the document would not be found by that word.

### How to change it

If a document has its own repeating noise (a new stamp, logo, code), add a pattern to `NOISE_PATTERNS`. Take care that the pattern is not too wide: `.*?` with `DOTALL` can delete a lot of text if the end of the pattern does not appear. After a change, the documents have to be ingested again for the cleaning to apply.

### The main function (`_extract`)

The code reads page by page. For every page it first takes the digital text and checks whether OCR is needed. Then it cleans the text and collects it:

```python
def _extract(dokument, name: str) -> str:
    if dokument.needs_pass:
        raise PdfError(f"'{name}' е заштитен со лозинка — прескокнат")
    if dokument.page_count > MAX_PAGES:
        raise PdfError(f"'{name}' има {dokument.page_count} страници (лимит {MAX_PAGES})")
    stranici = []
    for page_no in range(dokument.page_count):
        try:
            page = dokument.load_page(page_no)
            surov = page.get_text("text") or ""
            coverage = page_image_coverage(page)
            if treba_ocr(surov, coverage):
                ocr_tekst, doverba = ocr_page(page)
                ...        # дигитален текст + OCR, или само OCR (види OCR страница)
        except Exception as greshka:
            logger.warning("Прескокната страница %d во '%s': %s", page_no + 1, name, greshka)
            continue
        iscisten = clean_text(surov)
        if iscisten:
            stranici.append(iscisten)
    if not stranici:
        raise PdfError(f"'{name}' не содржи извлечлив текст")
    return "\n\n".join(stranici)
```

The messages say: "'{name}' is protected with a password — skipped", "'{name}' has {n} pages (limit {MAX_PAGES})", "Page %d in '%s' skipped: %s" and "'{name}' contains no extractable text". The comment says "digital text + OCR, or only OCR (see the OCR page)".

The protections inside:

| Protection                    | Purpose                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------- |
| `needs_pass`                  | a document with a password is rejected with a clear error                     |
| `MAX_PAGES = 500`             | protection against oversized documents                                        |
| `try/except` per page         | a damaged page does not bring down the document                               |
| an empty result gives `PdfError` | a document without text, even after OCR                                    |
| `"\n\n".join(...)`            | pages are separated by an empty line, which later serves as a paragraph boundary |

One bad page gives a warning and the document continues. Zero extracted pages give an error, so that the operator knows the document was not ingested.

### Input functions and limits

```
диск:    load_pdf(path)        ─┐
                                ├─► _extract(dokument, name) ─► текст
веб/RAM: load_pdf_bytes(bytes) ─┘
```

The labels mean: "disk" and "web/RAM", and "text" at the end of the arrow.

| Function                         | Input                              | Additional checks              |
| -------------------------------- | ---------------------------------- | ------------------------------ |
| `load_pdf(path)`                 | a file on disk                     | existence and `MAX_FILE_BYTES` |
| `load_pdf_bytes(podatoci, name)` | bytes in memory (a PDF from the web) | `MAX_FILE_BYTES`             |

The limits are constants at the top of `pdf_loader.py`: `MAX_FILE_BYTES = 50 MB` and `MAX_PAGES = 500`. The two functions share the same logic, so a new source (for example Google Drive) needs only a new input function. The document is opened with `with`, to free the memory after reading, which matters with hundreds of sources.

## 5. Extracting tables (`table_extractor.py`)

Library: pdfplumber.

### The problem

In a table the meaning is in the position (column, row), not in the order of the words. Linear reading turns the price "500" into a bare number, cut off from the header "Износ" ("Amount"). Price lists and curricula (ECTS) are exactly like that.

### The idea

The columns are not set in advance. They are discovered from the horizontal overlap of the cells, according to the coordinates `x0` and `x1`. First the header is looked for (up to six rows from the top that have no digits), columns with their boundaries are built from it, and then every data cell is put in the column it overlaps with.

### Functions

| Function              | Task                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| `_redovi_so_pozicii`  | for every cell keeps `(x0, x1, text)`, drops the empty ones; if extraction fails, returns `[]`         |
| `_preklop`            | how much of the narrower cell overlaps with a column (threshold 30%, `_MIN_PREKLOP`)                   |
| `_e_red_so_podatoci`  | a row with at least one digit is a data row, without digits it is a header                             |
| `_e_ime_na_kolona`    | a fragment is a column name only if it has at most 70 characters and 10 words                          |
| `_spoi_zaglavie`      | builds columns from a (possibly multi-row) header                                                      |
| `_e_vistinska_tabela` | discards false tables (a list, a decorative grid)                                                      |
| `_red_vo_tekst`       | turns a row into "Column: value", and with several columns chooses the narrowest                       |
| `extract_tables`      | goes through the pages and merges tables that continue                                                 |
| `_zavrsi`             | builds a `TableBlock` with the title `[Section, pp. 3–4]`                                              |

### Overlap

```python
def _preklop(a0, a1, b0, b1):
    presek = min(a1, b1) - max(a0, b0)
    if presek <= 0:
        return 0.0
    najmala_sirina = min(a1 - a0, b1 - b0) or 1.0
    return presek / najmala_sirina     # 0..1
```

Why overlap and not an exact match: in real PDFs the cells are rarely perfectly aligned. "500" may be at `x0=385`, and the header "Износ" at `x0=380`. With the threshold of 30% a small shift is tolerated. It is divided by the narrower width, so a cell that lies entirely inside a column gets 1.0.

### Example

A header and one data row, with coordinates (illustrative):

```
Заглавие:  (40,90,"Ред. бр.")  (90,300,"Опис на услугата")  (300,380,"Шифра")  (380,460,"Износ")
Податок:   (40,90,"1")  (92,298,"Упис на семестар")  (302,378,"723019")  (385,455,"500")
```

The labels mean "Header" and "Data". The header cells are "Ser. no.", "Description of the service", "Code" and "Amount", and the data are "1", "Semester enrolment", "723019" and "500".

The first row has no digits, so it is a header. The second has "1", "723019" and "500", so it is a data row. Four columns are built from the header. For "500", `_preklop(385, 455, 380, 460)` gives 1.0, which is above 0.30, so it belongs to "Износ".

The result (tested with the real code):

```
Опис на услугата: Упис на семестар | Шифра: 723019 | Износ: 500
```

That is, "Description of the service: Semester enrolment | Code: 723019 | Amount: 500". Note that the serial number ("1") is not in the result. This is deliberate: `_red_vo_tekst` leaves out pure numbers (up to three digits) in a column whose name contains "бр" (the abbreviation for "number"), because the serial number carries no data and would only make the text longer. An earlier version of this documentation said `Ред. бр.: 1 | …`, which does not match the code.

### Sub-columns

A header of two rows, where "Прв циклус" (First cycle) has "Редовни" (Full-time) and "Вонредни" (Part-time) under it:

```
Ред 1:  [ "Прв циклус" (200–400) ]
Ред 2:  [ "Редовни" (200–300) ] [ "Вонредни" (300–400) ]
```

"Ред 1" and "Ред 2" mean "Row 1" and "Row 2". A fragment that is significantly narrower than an existing column (under 60% of its width) is treated as a sub-column, and gets the name of the parent plus its own. The value "5000" at (210, 290) overlaps both with "Прв циклус" and with "Редовни", and the narrowest is chosen. Tested:

```
Предмет: Математика | Прв циклус Редовни: 5000 | Прв циклус Вонредни: 3000
```

That is, "Subject: Mathematics | First cycle Full-time: 5000 | First cycle Part-time: 3000". Without this, the difference between full-time and part-time students would be lost. The name of the sub-column includes the parent ("Прв циклус Редовни"), not only "Редовни", which is also more accurate.

### A table across several pages

If a table without a header appears after another table, it is considered a continuation: its rows are added to the previous one, and `page_end` is extended.

| Page | What is there            | Decision                                      |
| ---- | ------------------------ | --------------------------------------------- |
| 3    | a table with a header    | a new table is started (`page_start = 3`)     |
| 4    | a table without a header | the rows are added, `page_end = 4`            |
| end  |                          | the table is closed as one `TableBlock`       |

Tested on a PDF with a header on the first page and a continuation on the second: one block of 9 rows comes out with the title `[Тарифник за услуги, стр. 1–2]` ("[Price list of services, pp. 1–2]").

### Limitations of tables

There are two limitations that are good to know.

The first is the rule for a continuation. Any table without a header that comes after another table is considered a continuation, so two different tables without a header in a row would be merged. For the UGD documents the rule works, but for other documents it needs checking.

The second I found while testing. The rows of the continuation are assigned to the columns according to the coordinates from the header on the first page. If the columns on the second page have a different width (for example because of automatic adjustment), the values end up under a wrong column. In the test with automatic width, the amounts from the second page came out as "Шифра: 300" ("Code: 300") instead of "Износ: 300" ("Amount: 300"). When the columns have the same width on both pages, which is usual in official documents, the output is correct. For this reason tables that stretch over several pages with different alignment are worth checking manually.

### False tables and the final text

`_e_vistinska_tabela` discards lists and decorative grids: a table with fewer than two rows, with an average of under two filled cells per row, or filled under 15%. A table whose size cannot be measured is accepted.

`_zavrsi` builds the final `TableBlock`. Rows that are leftovers of the header are skipped, standalone short rows without digits (for example "ПРВА ГОДИНА", "FIRST YEAR") are kept as a subheading (`— ПРВА ГОДИНА —`), and the rest are turned into "Column: value". The title is `[Section, pp. 3–4]`, where the section is the line directly above the table (up to 60 points), or a short heading of the page. If nothing is found, the section is "?".

The format is optimised for two readers: BM25 (codes and amounts are tokens) and the language model (explicit pairs of column and value).

### How to change it

The overlap threshold is `_MIN_PREKLOP` (0.30), the maximum number of rows in a header is `_MAKS_ZAGLAVNI_REDOVI` (6), and the limits for a column name are `_MAKS_ZNACI_IME_KOLONA` (70) and `_MAKS_ZBOROVI_IME_KOLONA` (10). Tables for one document are turned off with `tables: false` in `pdfs.yaml`.

## 6. Text and tables together

For local PDFs both are done: prose with PyMuPDF and tables with pdfplumber, and the results are merged into one list of pieces:

```python
parchinja = chunk_document(tekst, source=izvor, doc_type="pdf", ...)
for parche in parchinja:
    parche.metadata.setdefault("content_type", "prose")
if meta_zapis.get("tables", True):
    parchinja += _parchinja_od_tabeli(pdf, izvor, meta_zapis)
```

According to this code, the content of a table appears twice: once as linear text in the prose (because PyMuPDF reads all the words on the page) and once as a structured piece with columns. This is a deliberately accepted trade-off: the linear version covers the table even when the structured extraction fails, and the structured one gives exact pairs of column and value. The consequence is that the search may return both, which the reranker usually resolves.

Tables are read only from digital text. A page that is a pure scan has no text layer, so OCR returns only plain text from it, without a column structure.

## 7. Limitations

| Limitation                                          | Consequence                                                              |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| OCR makes mistakes with numbers                     | scanned documents with amounts are checked manually, see [OCR](ocr.md)   |
| a table without a header after a table              | it is treated as a continuation                                          |
| a continuation with a different column alignment    | values may end up under a wrong column                                   |
| tables in a scan                                    | no column structure                                                      |
| protected with a password                           | they are rejected                                                        |
| over 500 pages or over 50 MB                        | they are rejected                                                        |
| DOCX                                                | it is not read directly                                                  |

Whether a PDF has a text layer is checked with `pdffonts file.pdf`: if there are no fonts, the pages go to OCR.

## 8. Step by step: adding a document

Before running, check: Qdrant is running (`/ready` or `http://localhost:6333/dashboard`), the models are downloaded, the document has a text layer (or is a scan that OCR can read), you know what the source will be called and whether it replaces an existing one, and the PDF is in a folder by cycle, faculty and programme.

The command to run (from `backend/`):

```bash
python -m ingestion.run_ingestion                          # PDF + веб
python -m ingestion.run_ingestion --only pdf               # само PDF од data/pdfs
python -m ingestion.run_ingestion --only web               # само веб-извори
python -m ingestion.run_ingestion --dry-run                # проба, без запис во Qdrant
python -m ingestion.run_ingestion --file "<патека>.pdf"    # само овој PDF
python -m ingestion.ingest_one "data/pdfs/.../fajl.pdf"    # еден PDF, побрзо
```

The comments say: PDF + web; only PDFs from `data/pdfs`; only web sources; a trial, without writing to Qdrant; only this PDF (`<path>`); one PDF, faster.

If one document raises `PdfError` (a password, too many pages, no text), the error is noted and processing continues with the next one. At the end a report is printed: how many pieces from how many sources were written, how many are in quarantine and which sources failed.

{% hint style="warning" %}
If you ingest a changed document again, the old pieces of a local PDF are not deleted by themselves. Read the section "Replacing an old source" on the page [Processing and storing](processing-and-storage.md) before running it.
{% endhint %}