---
description: "OCR for scanned PDF documents (Tesseract), the result cache and the quarantine for documents with personal data"
---

# OCR and document quarantine

[← Back to Document ingestion](document-ingestion.md)

Many UGD documents are scanned: they are an image of a page, without a text layer. The `PyMuPDF` library cannot extract text from such a page, so without OCR (optical character recognition) these documents would be invisible to the assistant, even though they may contain exactly the answer the student is looking for. For this reason ingestion has an OCR step with Tesseract. The code is in `ingestion/ocr.py`, and the helper functions (cache, cleaning, quarantine) are in `ingestion/ocr_ops.py`.

The second half of this page is about something different, but related: the quarantine for documents that contain personal data, such as lists of students and decisions with names. The assistant is public, so such documents must not enter the database automatically.

The same layout applies to every part below: what it does, the code, why it is like this and how it can be changed. All the settings are fields in `Settings` in `config.py`, and they are changed with an environment variable of the same name written in capital letters (for example `OCR_DPI`).

{% hint style="info" %}
OCR is on by default (`use_ocr = true`). It works only when documents are ingested, not when questions are answered, so it is not part of the API image and does not slow the assistant down.
{% endhint %}

## 1. When OCR is used

### What it does

The decision is made for every page separately, in `pdf_loader._extract`. One PDF file can have both digital and scanned pages, so the decision is not made for the whole document at once. For every page the digital text is read first, and then it is decided whether OCR is needed as well.

```mermaid
flowchart TD
    P["PDF page"] --> T["get_text: digital text"]
    T --> C{"treba_ocr: little text or a large image?"}
    C -- "no" --> D["The digital text is used"]
    C -- "yes" --> O["ocr_page"]
    O --> Q{"confidence ≥ 60?"}
    Q -- "yes, has digital text" --> M["digital text + OCR (mixed page)"]
    Q -- "yes, no digital text" --> S["OCR only (pure scan)"]
    Q -- "no, but has text" --> F["noted in ocr_failed.txt"]
```

### Code

The condition for OCR is in `ocr_ops.py`. A page is sent to OCR if it has too little digital text, or if a large part of it is covered by an image:

```python
def treba_ocr(surov_tekst: str, coverage: float) -> bool:
    if not settings.use_ocr:
        return False
    if len(surov_tekst.strip()) < settings.ocr_min_chars:
        return True
    return coverage >= settings.ocr_image_min_coverage
```

The image coverage is measured as the sum of the areas of all the inserted images divided by the area of the page, at most 1.0:

```python
def page_image_coverage(page) -> float:
    rect = page.rect
    page_area = abs(rect.width * rect.height) or 1.0
    images = page.get_images(full=True)
    if not images:
        return 0.0
    pokrito = 0.0
    for info in page.get_image_info():
        bbox = info.get("bbox")
        if not bbox:
            continue
        x0, y0, x1, y1 = bbox
        pokrito += abs((x1 - x0) * (y1 - y0))
    return min(1.0, pokrito / page_area)
```

What happens with the OCR result is in `_extract`:

```python
ocr_tekst, doverba = ocr_page(page)
if ocr_tekst.strip() and doverba >= settings.ocr_min_confidence:
    # мешана страница: задржи дигитален текст + OCR; чист скен: само OCR
    if len(surov.strip()) >= settings.ocr_min_chars:
        surov = f"{surov.strip()}\n\n{ocr_tekst.strip()}"
    else:
        surov = ocr_tekst
elif ocr_tekst.strip():
    zabelezi_neuspeh(name, page_no + 1, doverba)
    if len(surov.strip()) < settings.ocr_min_chars:
        surov = ""
```

The comment says: "mixed page: keep the digital text + OCR; pure scan: OCR only".

### Why it is like this

Two situations are covered. A pure scan has no digital text (under `ocr_min_chars = 20` characters), so the whole page is an image. A mixed page has digital text, but also a large image (`ocr_image_min_coverage = 0.25`, that is at least a quarter of the page), for example a stamp, a signature or an inserted table that is an image. For mixed pages the digital text is kept and the OCR text is added to it, so that neither is lost.

A confidence under 60 means that Tesseract is not sure of what it read. Then the OCR text is not used, and the page is noted for manual checking. If the page had no digital text, it is skipped instead of entering wrong text: it is better to have no data than a wrong amount or deadline. If OCR returns no text at all, nothing is noted.

### How to change it

The threshold for "little text" is `OCR_MIN_CHARS` (20), the threshold for a mixed page is `OCR_IMAGE_MIN_COVERAGE` (0.25), and the minimum confidence is `OCR_MIN_CONFIDENCE` (60). The whole OCR is turned off with `USE_OCR=false`, but then scanned documents will not be ingested. The limit on the file size (`MAX_FILE_BYTES`) and the number of pages (`MAX_PAGES`) are constants in `pdf_loader.py`.

## 2. How OCR works on one page

### What it does

The reading itself has several steps, each of which solves a concrete problem that appears with real scans. The order is: render the page into an image, rotate it if it is turned, split into sheets if there are two in one image, prepare the image (cleaning, straightening), read with Tesseract, a second attempt if the result is weak, and finally clean the text.

### Render and cache

The page is first turned into an image with a set resolution. Small pages (under 500 points on the shorter side) go straight to the higher resolution, and then the cache is checked before reading starts:

```python
def _dpi_za_strana(page) -> int:
    dpi = int(settings.ocr_dpi)
    try:
        w, h = float(page.rect.width), float(page.rect.height)
        if min(w, h) < 500:
            dpi = max(dpi, int(settings.ocr_dpi_retry))
    except Exception:
        pass
    return dpi

def ocr_page(page) -> tuple[str, float]:
    dpi = _dpi_za_strana(page)
    psm = int(settings.ocr_psm)
    pix = page.get_pixmap(dpi=dpi)
    png = pix.tobytes("png")
    otpecatok = _kes_kluc(png, dpi, psm)
    kes = citaj_kes(otpecatok)
    if kes is not None:
        return kes
    img = Image.open(io.BytesIO(png))
    tekst, doverba = ocr_slika(img, psm=psm)
    ...
```

### The main function

`ocr_slika` ties the steps together. First it rotates the sheet if it is turned, then splits it into sheets if there are two, and then for every sheet it does the preparation and the reading. If the result is weak, it tries once more with a different reading mode:

```python
def ocr_slika(img, psm: int | None = None) -> tuple[str, float]:
    if settings.ocr_auto_rotate:
        img = _auto_rotate(img)
    listovi = _listovi(img) if settings.ocr_split_pages else [img]
    delovi, doverbi = [], []
    for eden in listovi:
        tekst, doverba = _ocr_eden_list(eden, psm=psm)
        if settings.ocr_retry_on_low_confidence and (
            not tekst.strip() or doverba < settings.ocr_min_confidence
        ):
            alt_psm = int(settings.ocr_psm_retry)
            primaren = int(psm if psm is not None else settings.ocr_psm)
            if alt_psm != primaren:
                t2, d2 = _ocr_eden_list(eden, psm=alt_psm)
                if (d2 > doverba) or (not tekst.strip() and t2.strip()):
                    tekst, doverba = t2, d2
        if tekst.strip():
            delovi.append(tekst)
            doverbi.append(doverba)
    if not delovi:
        return "", 0.0
    tekst = clean_ocr_text("\n\n".join(delovi))
    return tekst, sum(doverbi) / len(doverbi)
```

### Rotation

Some scans are turned sideways or upside down. Tesseract can recognise the orientation, and if it is sure (confidence above zero), the image is rotated by 90, 180 or 270 degrees:

```python
def _auto_rotate(img):
    try:
        osd = pytesseract.image_to_osd(img, output_type=pytesseract.Output.DICT)
        if float(osd.get("orientation_conf", 0)) <= 0:
            return img                       # не е сигурен: не ја допирај
        agol = int(osd.get("rotate", 0)) % 360
        if agol:
            img = img.rotate(-agol, expand=True)
    except Exception as greska:
        logger.debug("OCR ја прескокна ротацијата: %s", greska)
    return img
```

The first comment says "not sure: do not touch it", and the log message says "OCR skipped the rotation". Whenever something is not certain or fails, the function returns the original image. This way a helper step that failed never destroys the whole result.

### Splitting into sheets

Sometimes one scan contains two sheets, for example two pages of a regulation photographed together. The function `_listovi` looks for rectangular outlines of paper. If it finds one or two sheets, it straightens each one (as if photographed from the front) and reads them separately:

```python
zamaten = cv2.GaussianBlur(arr, (5, 5), 0)
rab = cv2.Canny(zamaten, 50, 150)
rab = cv2.dilate(rab, np.ones((5, 5), np.uint8), iterations=1)
konturi, _ = cv2.findContours(rab, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
for kontura in konturi:
    pov = cv2.contourArea(kontura)
    if pov < povrsina * 0.12:            # премалку за да е лист
        continue
    pribl = cv2.approxPolyDP(kontura, 0.02 * cv2.arcLength(kontura, True), True)
    if len(pribl) != 4:                   # мора да има 4 агли
        continue
    ...
```

The comments say "too small to be a sheet" and "must have 4 corners". In several cases the function splits nothing and returns the whole image: when no sheet is found, when the sheet covers over 92% of the image (so it is an ordinary scan, there is nothing to cut), and when the two largest rectangles overlap by more than 35% (it is most likely the same sheet). In this way normal scans are not touched.

### Preparing the image

Before reading, the image is prepared so that Tesseract has an easier job. The order is: to grey, remove fine noise, straighten a small tilt, enlarge if it is too small, and improve the contrast:

```python
def _preprocess(img):
    arr = np.array(img.convert("L"))
    arr = cv2.fastNlMeansDenoising(arr, None, 10, 7, 21)     # шум
    arr = _ispravi_agol(arr)                                  # мал наклон
    arr = _zgolemi_ako_malo(arr)                              # премала слика
    clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
    arr = clahe.apply(arr)                                    # контраст
    if settings.ocr_adaptive_threshold:
        arr = cv2.adaptiveThreshold(arr, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                                    cv2.THRESH_BINARY, 31, 11)  # црно-бело
    return Image.fromarray(arr)
```

The comments say: noise, small tilt, image too small, contrast, black and white.

Each of those steps is in its own `try/except` block, so an error in one does not interrupt the other. Straightening the tilt is applied only if the tilt is between 0.4 and 12 degrees: a smaller one is too small to correct, and a larger one is most likely an error in the measurement. Enlarging is done only if the shorter side is under `ocr_upscale_min_side = 1400` pixels. The adaptive threshold turns the image into black and white, but by local regions, which helps with grey or faded text and uneven lighting.

### Reading

Tesseract reads the text and returns a confidence for every word. The function `_procitaj` groups the words by lines (block, paragraph, line), joins them and calculates the mean confidence:

```python
data = pytesseract.image_to_data(img, lang=settings.ocr_lang,
                                 config=_tess_config(psm),
                                 output_type=pytesseract.Output.DICT)
linii = {}
for i, zbor in enumerate(data["text"]):
    ocena = float(data["conf"][i])
    if not zbor.strip() or ocena < 0:        # празни зборови и доверба -1
        continue
    kluc = (data["block_num"][i], data["par_num"][i], data["line_num"][i])
    linii.setdefault(kluc, []).append((zbor, ocena))
```

The comment says "empty words and confidence -1". The configuration for Tesseract consists of two parameters, `--oem` (engine) and `--psm` (reading mode):

```python
def _tess_config(psm=None) -> str:
    psm = settings.ocr_psm if psm is None else psm
    return f"--oem {int(settings.ocr_oem)} --psm {int(psm)}"
```

`psm 6` means "one block of text" and is the first choice, and `psm 4` means "columns". For this reason the second attempt with `psm 4` is useful for tables and documents with columns. The language is `mkd+eng`, Macedonian and English together, because documents often mix Macedonian text with English terms and abbreviations.

### A second attempt with a higher resolution

If the result is still weak after all the attempts, `ocr_page` renders the page again with `ocr_dpi_retry = 400` (instead of 300) and takes the better result:

```python
if (settings.ocr_retry_on_low_confidence
        and dpi < int(settings.ocr_dpi_retry)
        and (not tekst.strip() or doverba < settings.ocr_min_confidence)):
    dpi2 = int(settings.ocr_dpi_retry)
    ...
    if (doverba2 > doverba) or (not tekst.strip() and tekst2.strip()):
        tekst, doverba = tekst2, doverba2
```

### Cleaning the output

Tesseract often returns noise: stamps, logos and lines of symbols. The function `clean_ocr_text` removes it. It deletes empty lines, collapses repeated spaces, removes lines that look like a logo or a coat of arms, short lines of symbols and numbers, and lines in which the letters are under 35% and the line is short:

```python
if _OCR_NOISE_LINE.match(t):               # заглавие, лого, печат
    continue
if len(t) <= 6 and _GARBAGE_LINE.match(t): # прекраток и шум
    continue
bukvi = sum(ch.isalpha() for ch in t)
if bukvi and (bukvi / max(len(t), 1)) < 0.35 and len(t) < 40:
    continue                                # премалку букви
```

The comments say: "header, logo, stamp", "too short and noise", "too few letters".

### Why it is like this

Every step exists because real scans are dirty: turned, tilted, with weak contrast, with two sheets in one image. The idea is that every step is harmless if it does not help (it returns the original on error), and that the whole process is gradual: first the cheapest (one attempt with `psm 6`), then a more expensive one (`psm 4`), then the most expensive (a higher resolution). So with a good scan the reading is fast, and effort is spent only where it is needed.

### How to change it

| Setting | Default | What it controls |
| --- | --- | --- |
| `ocr_dpi` | 300 | the resolution of the render |
| `ocr_dpi_retry` | 400 | the resolution of the second attempt |
| `ocr_lang` | `mkd+eng` | Tesseract languages |
| `ocr_oem` | 3 | the Tesseract engine |
| `ocr_psm` / `ocr_psm_retry` | 6 / 4 | the reading mode (block / columns) |
| `ocr_auto_rotate` | true | automatic rotation |
| `ocr_split_pages` | true | splitting into sheets |
| `ocr_preprocess` | true | cleaning the image |
| `ocr_adaptive_threshold` | true | black and white by regions |
| `ocr_upscale_min_side` | 1400 | enlarging an image that is too small |
| `ocr_retry_on_low_confidence` | true | a second attempt on a weak result |

If something is read badly, it usually helps to check whether the preprocessing is on and whether the second attempt is allowed. Noise that appears on every document (for example a new stamp) is added to `_OCR_NOISE_LINE` in `ocr_ops.py`.

## 3. The OCR cache

### What it does

OCR is slow, especially with long documents, so every result is saved to disk. The next time the same image appears with the same configuration, the result is read from the cache instead of being read again. This matters when ingestion is repeated (for example after a change in some other document): not everything has to be read again.

### Code

The cache key is a hash of the image together with the configuration:

```python
def _kes_kluc(png: bytes, dpi: int, psm: int) -> str:
    extra = f"{settings.ocr_lang}|oem{settings.ocr_oem}|psm{psm}|thr{int(settings.ocr_adaptive_threshold)}"
    return page_fingerprint(png + extra.encode(), dpi, settings.ocr_lang)

def page_fingerprint(pixmap_bytes: bytes, dpi: int, lang: str) -> str:
    h = hashlib.sha256()
    h.update(str(dpi).encode())
    h.update(lang.encode())
    h.update(pixmap_bytes)
    return h.hexdigest()
```

The result is written to two files with the same name: `.json` (the text, the confidence and metadata) and `.txt` (only the text, for easy reading):

```python
def zapisi_kes(otpecatok, tekst, doverba, meta=None) -> None:
    zapis = {"text": tekst, "confidence": doverba, "meta": meta or {}}
    f = cache_dir() / f"{otpecatok}.json"
    f.write_text(json.dumps(zapis, ensure_ascii=False, indent=2), encoding="utf-8")
    (cache_dir() / f"{otpecatok}.txt").write_text(tekst, encoding="utf-8")
```

### Where it is kept

| What | Where | Setting |
| --- | --- | --- |
| The cache of results (`.json` and `.txt`) | `data/ocr/cache/` | `ocr_cache_dir` |
| Pages with weak confidence | `data/ocr/ocr_failed.txt` | `ocr_failed_log` |
| Documents for manual review | `data/ocr/za_pregled/` | `ocr_review_dir` |

The paths are relative to the `backend/` folder, unless they are given as absolute. The format of an entry in `ocr_failed.txt` is one item per line, separated by tabs: the document name, the page number and the confidence, for example `документ.pdf	str.3	doverba=41` (document.pdf, page 3, confidence 41).

### Why it is like this

The key includes the configuration (language, `oem`, `psm`, threshold, DPI), so if one of them is changed, the new result is not mixed with the old one. Only results that have text are cached, and an empty result is not kept, so that it can be tried again later.

One limitation is worth knowing: `ocr_preprocess` and `ocr_upscale_min_side` are not included in the key. If one of them is changed, the cache may return a result made with the old setting. For this reason, after such changes, the safest thing is to delete the folder `data/ocr/cache/`.

### How to change it

The cache folder is changed with `OCR_CACHE_DIR`. You can freely delete the cache, the next ingestion will just be slower. `ocr_failed.txt` is a list for manual checking, and the file only grows, so look through it from time to time and delete it when you are done.

## 4. Quarantine of personal data

### What it does

Some documents must not enter a public database automatically. These are, for example, decisions with students' names (participation fees), lists of students and ranking lists. The assistant is public: if such a document enters Qdrant, its data could appear in the answer to someone else's question. For this reason, before writing, every document is checked, and if it looks like one of these, it is not ingested, but put into quarantine for manual review.

### Code

The check is in `treba_pregled`. It is turned on with `ocr_quarantine_pii = true` and is based on two things: the file name and the content:

```python
_QUARANTINE_NAME = re.compile(
    r"(odluka|одлука).{0,40}(particip|партицип)|"
    r"(список|списокот).{0,30}(студент|студенти)|"
    r"rang.?lista|ранг.?лист",
    re.IGNORECASE,
)
_PII_NAME_LINE = re.compile(
    r"(?m)^\s*\d+[.)]?\s*[А-ЯA-ZЀ-Џ][а-яa-zѐ-џ]+\s+[А-ЯA-ZЀ-Џ][а-яa-zѐ-џ]+"
)

def treba_pregled(izvor: str, tekst: str) -> bool:
    if not settings.ocr_quarantine_pii:
        return False
    ime = Path(izvor).name
    if _QUARANTINE_NAME.search(ime) or _QUARANTINE_NAME.search(izvor):
        return True
    pogodak = len(_PII_NAME_LINE.findall(tekst[:8000]))
    return pogodak >= 8
```

The first check looks at the name. The second looks at the content, in the first 8000 characters: if there are at least 8 lines that look like "number. First name Surname", the document is considered a list. Tested with the real expressions:

| Example | Result |
| --- | --- |
| `Одлука за партиципација 2024.pdf` (Decision on participation 2024) | quarantine |
| `Список на студенти.pdf` (List of students) | quarantine |
| `rang_lista_2023.pdf` | quarantine |
| `Правилник за студирање.pdf` (Regulation on studying) | normal |
| `Ценовник.pdf` (Price list) | normal |
| 9 lines of the type "1. Петар Петровски" | quarantine (9 matches) |
| "1. Членот на правилникот" and "2. Рокот за упис" ("1. The article of the regulation" and "2. The deadline for enrolment") | normal (0 matches) |

When a document ends up in quarantine, it is written to a separate folder, together with a small file of data about it:

```python
def zapisi_za_pregled(izvor: str, tekst: str, meta: dict | None = None) -> Path:
    safe = re.sub(r"[^\w.\-]+", "_", izvor, flags=re.UNICODE)[:180]
    dest = review_dir() / f"{safe}.txt"
    info = review_dir() / f"{safe}.meta.json"
    dest.write_text(tekst, encoding="utf-8")
    payload = {"source": izvor, "chars": len(tekst), **(meta or {})}
    info.write_text(json.dumps(payload, ensure_ascii=False, indent=2), encoding="utf-8")
    logger.warning("Карантин (лични податоци): '%s' → %s", izvor, dest)
    return dest
```

The log message says "Quarantine (personal data): '%s' → %s".

In `run_ingestion.py` the check is called in every place where text enters the database: for local PDF files, for web pages and for documents from the Document API. At the end of ingestion it prints how many sources are in quarantine.

### Why it is like this

Quarantine is a privacy measure. The assistant is public, so personal data from the documents must not reach the answers. It is deliberately stricter than necessary: it is better for one harmless list to wait for manual review than for a student's name to be exposed. If the document is harmless, it can be ingested manually after the review.

The check is by name and by content because they complement each other. The name catches obvious cases without reading the text, and the content catches documents with an innocent title but a list inside. The limit of 8 lines is a compromise: one or two lines with names (for example the signature of two people) are not a list, and eight or more almost certainly is.

### How to change it

Quarantine is turned off with `OCR_QUARANTINE_PII=false` (not recommended for a public assistant). New file names that should be quarantined are added to `_QUARANTINE_NAME`, and the threshold of 8 lines is a number in `treba_pregled`. The folder is `OCR_REVIEW_DIR`. After a manual review, if the document is safe, ingest it manually, and if not, leave it out.

{% hint style="warning" %}
Quarantine is an automatic protection, not a guarantee. It does not catch a document with personal data that has no characteristic name and does not look like a numbered list. It is good to review documents that come from external sources before ingesting them.
{% endhint %}

## 5. Limitations

OCR is not perfect, so it is important to know where the limits are:

| Limitation | Measure |
| --- | --- |
| OCR makes mistakes with numbers, and the accuracy of amounts is critical | review the important documents (price lists, tariffs) manually |
| A weak scan (confidence under 60) | the page is noted in `ocr_failed.txt`; a better scan or manual retyping is needed |
| Slow | the result is cached, so it is a one-time cost per document |
| System dependency | `tesseract` is needed, with the language packs `mkd` and `eng` |
| The cache does not track `ocr_preprocess` and `ocr_upscale_min_side` | after changing them, delete `data/ocr/cache/` |

The dependencies `pytesseract`, `opencv-python-headless` and `Pillow` are in `requirements.txt`, not in `requirements-api.txt`, because OCR is part of ingestion, not of the API. The Tesseract program itself is not installed with `pip`, but as a system package (for example on Debian/Ubuntu `tesseract-ocr`, together with the language data for Macedonian and English). If Tesseract or a language is missing, OCR of the page fails, a warning "OCR failed" appears in the log, and the page is treated as if it had no text.

Next: [Web sources and the Document API](web-sources.md).