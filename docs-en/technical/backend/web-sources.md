---
description: >-
  How AskUGD fetches web pages and PDFs from the UGD website: sources.yaml,
  the crawler, security checks and the Document API.
---

# Web sources and the Document API

Part of the assistant's knowledge does not come from PDFs on disk, but from the university website itself: the enrolment pages, the contacts, the calls for applications and the announcements. These pages change often, so the system fetches them automatically from the addresses listed in `data/sources.yaml`. This page explains how that list is read, how the crawler works, which security checks it has and what the Document API is.

## 1. sources.yaml

The list of sources is the file `backend/data/sources.yaml`. Every entry under `web_sources` describes one starting address.

```yaml
web_sources:
  - url: https://www.ugd.edu.mk/upisi/prv-ciklus-studii/
    title: Упис — прв циклус студии
    crawl: true
    max_depth: 1
    max_pages: 30
    fetch_pdfs: true
```

The title reads "Enrolment — first cycle studies".

| Field        | Meaning                                         | If it is missing                           |
| ------------ | ----------------------------------------------- | ------------------------------------------ |
| `url`        | the starting address                            | the entry is invalid and is reported as a failure |
| `title`      | the title shown as a source                     | the address itself is used                 |
| `crawl`      | whether to follow links from the page           | only that one page is fetched              |
| `max_depth`  | how many levels deep to go                      | 1 (`DEFAULT_CRAWL_DEPTH`)                  |
| `max_pages`  | the maximum pages per entry                     | 30 (`DEFAULT_CRAWL_PAGES`)                 |
| `fetch_pdfs` | whether to download PDFs found on the pages     | yes                                        |

The list currently covers enrolment for the three cycles, contacts, reporting corruption, protection of personal data, information of a public character, the student organisation and the ombudsman, public procurement, calls and announcements, and the pages of the Office for International Cooperation at `cmus.ugd.edu.mk`.

**How to add a new source.** Add an entry at the end of the list and run `python -m ingestion.run_ingestion --only web --dry-run -v`. The trial shows how many pages and pieces would be obtained. If the numbers are reasonable, run it without `--dry-run`. To remove a page, delete the entry and manually delete its pieces (see [Ingesting and refreshing the data](ingestion-and-refresh.md)), because deleting from the list does not delete it from the database.

## 2. How the path is chosen

The function `ingest_web` reads the entries one by one and for each one chooses one of three paths. The order of the checks matters.

```python
adresa = str(zapis["url"]).strip()
naslov = zapis.get("title") or adresa
try:
    if adresa.split("?")[0].lower().endswith(".pdf"):   # direkten pdf link
        podatoci = download_pdf(adresa)
        tekst = load_pdf_bytes(podatoci, name=adresa)
        ...
        broj_parchinja = _replace_source(parchinja, adresa, dry_run)
    elif zapis.get("crawl"):                            # crawl na sajt
        rezultat = crawl(adresa, max_depth=..., max_pages=..., fetch_pdfs=...)
        for stranica in rezultat.pages:
            _ingest_page(stranica.url, naslov_stranica, stranica.text, statistika, dry_run)
        for pdf_adresa, podatoci in rezultat.pdfs.items():
            _ingest_crawled_pdf(pdf_adresa, podatoci, statistika, dry_run)
    else:                                               # obicna stranica
        tekst = scrape_url(adresa)
        _ingest_page(adresa, naslov, tekst, statistika, dry_run)
except Exception as greshka:
    statistika.fail(adresa, str(greshka))
```

The comments say: a direct PDF link, a site crawl, an ordinary page.

**What it does.** If the address ends in `.pdf`, it fetches it as a document. Otherwise, if `crawl: true`, it processes a whole site. In all other cases it fetches one page.

**Why it is like this.** The check for `.pdf` is first, so an entry that is a direct link to a PDF does not go to the crawler even if it has `crawl: true`. In the current list this hits the entry "Родова еднаквост" ("Gender equality", `plan-za-rodova-ednakvost-na-ugd.pdf`): `crawl`, `max_depth` and `max_pages` do nothing there. It does no harm, but the fields are redundant.

**Errors.** `try/except` is around every entry separately. If one source fails (the page is unavailable, a PDF is damaged), it is noted in the list of failures, and the others continue. At the end the script returns the exit code `1`.

## 3. The crawler: step by step

The crawler is the function `crawl` in `ingestion/html_scraper.py`. It is an ordinary breadth-first search (BFS): it starts from the starting address, reads the links of the page, and then visits the links of the next level.

```python
redica = [(seed_url, 0)]
while redica and len(poseteni) < max_pages:
    url, dlabocina = redica.pop(0)
    if url in poseteni:
        continue
    poseteni.add(url)
    ...
    if dlabocina < max_depth:
        for vrska in html_linkovi:
            if vrska not in poseteni and _same_domain(vrska, osnoven_domen):
                redica.append((vrska, dlabocina + 1))
    time.sleep(CRAWL_DELAY_SECONDS)
```

The queue (`redica`) holds a pair (address, depth). The starting page is at depth 0. With `max_depth: 1` the starting page and all the pages it leads to are visited, but not the pages that you would find on those pages. The set `poseteni` ("visited") prevents the same page from being visited twice.

For every page the following happens:

1. **Checking the address** (`_validate_url`, see section 4).
2. **robots.txt.** If the site forbids access to the page for our `User-Agent`, it is skipped and noted as "blocked by robots.txt".
3. **Fetching** with limits (section 5).
4. **The content type.** A PDF is kept in memory. HTML is parsed. Everything else (images, Word files) is skipped.
5. **Parsing.** Clean text is extracted and the links are collected. Links that end in `.pdf` go to a separate list and, if `fetch_pdfs` is true and they are on the same domain, they are fetched immediately.
6. **Next pages.** HTML links on the same domain are added to the queue if the depth allows.
7. **A pause of 0.5 seconds** before the next request, so that the site is not overloaded.

The result is a `CrawlResult` object with three parts: `pages` (pages with a title and text), `pdfs` (address → bytes) and `errors` (address → reason). An error on one page never interrupts the crawl, it is only recorded.

**What "the same domain" means.** From the starting address the domain is taken without `www.`, so `www.ugd.edu.mk` becomes `ugd.edu.mk`. The check accepts exactly that domain and all its subdomains. So entries that start from `www.ugd.edu.mk` may follow links to `cmus.ugd.edu.mk` too, while entries from `cmus.ugd.edu.mk` stay on `cmus`.

**What `max_pages` counts.** The limit applies to visited HTML pages, including those that failed or were blocked. The PDFs found along the way are not counted, and there is no separate limit on their number (only on their size).

## 4. Security: SSRF protection

The system takes addresses from the configuration and from links on web pages, so it must take care that the server is not forced to access something internal, for example an administration panel or the metadata of a cloud. This attack is called SSRF. The protection is in `_validate_url`:

```python
def _validate_url(url: str) -> str:
    url, _ = urldefrag(url)
    parsirano = urlparse(url)
    if parsirano.scheme not in ALLOWED_SCHEMES:       # samo http / https
        raise ScrapeError(...)
    if not parsirano.hostname: ...
    if parsirano.username or parsirano.password:      # nema vgradeni kredencijali
        raise ScrapeError(...)
    adres_info = socket.getaddrinfo(parsirano.hostname, parsirano.port or 0, proto=socket.IPPROTO_TCP)
    for info in adres_info:
        ip = ipaddress.ip_address(info[4][0])
        if (ip.is_private or ip.is_loopback or ip.is_link_local
                or ip.is_reserved or ip.is_multicast or ip.is_unspecified):
            raise ScrapeError(f"... недозволена адреса {ip} (SSRF заштита)")
    return url
```

The comments say "only http / https" and "no embedded credentials", and the error says "... forbidden address {ip} (SSRF protection)".

**What it does.** It allows only `http` and `https` (not `file://`, not `ftp://`), rejects addresses with an embedded user name and password, resolves the domain name into IP addresses and rejects everything that is private (`10.x`, `192.168.x`), local (`127.0.0.1`), link-local (`169.254.x`, where the cloud metadata is) or reserved.

**Why at the level of the IP and not the name.** An attacker can register a domain that points to `127.0.0.1`. If only the name is checked, the check passes. Checking the resolved IP address catches this.

**Limitations you should know.** This is a good basic protection, but it is not complete:

* The check resolves the name, and the `requests` library then resolves it again when making the request. In theory the DNS answer can change between the two (DNS rebinding).
* Redirects are checked after the request: `_fetch` checks the final address only after the response is received. This prevents the internal response from being used, but does not prevent the request itself from being sent.

The risk is low because the addresses are entered by the administrator in `sources.yaml`, and the crawler stays on the domain. But if you ever accept addresses from users, this protection must be strengthened (for example by pinning the IP address before the request).

## 5. Fetching with limits

One function, `_fetch`, fetches all the pages and documents. It is meant to prevent one large or slow page from bringing down the process.

```python
USER_AGENT = "AskUGD-bot/1.0 (+https://ugd.edu.mk)"
REQUEST_TIMEOUT = (10, 20)          # 10 s za vrska, 20 s za citanje
MAX_HTML_BYTES = 5 * 1024 * 1024    # 5 MB po stranica
MAX_PDF_BYTES = 30 * 1024 * 1024    # 30 MB po pdf
CRAWL_DELAY_SECONDS = 0.5
RETRY_TOTAL = 3
```

The comments say: 10 s for the connection, 20 s for reading; 5 MB per page; 30 MB per PDF.

```python
odgovor = sesija.get(url, timeout=REQUEST_TIMEOUT, stream=True)
odgovor.raise_for_status()
deklarirano = odgovor.headers.get("Content-Length")
if deklarirano and deklarirano.isdigit() and int(deklarirano) > max_bytes:
    odgovor.close()
    raise ScrapeError(...)
telo = bytearray()
for delce in odgovor.iter_content(chunk_size=65536):
    telo.extend(delce)
    if len(telo) > max_bytes:
        odgovor.close()
        raise ScrapeError(...)
```

The response is read in pieces of 64 KB (`stream=True`), not completely at once. If the server says at the start that the response is too large (the `Content-Length` header), the request is stopped immediately. If it does not say (or lies), counting the bytes while reading stops the download as soon as the limit is exceeded.

The session automatically repeats failed requests up to 3 times with a growing pause, but only for GET/HEAD and only for the statuses 429, 500, 502, 503 and 504. At most 5 redirects are allowed.

The identity is clear: `AskUGD-bot/1.0` with a link to the site. If the administrator of the site notices traffic from our crawler, they know who it is.

For `robots.txt`: if the file does not exist (status 400 or higher) or cannot be reached, fetching is allowed. This is common practice, but it means that a problem with `robots.txt` does not stop the crawl.

## 6. From HTML to text

The page is not taken whole as it is. Navigation, scripts and footers would fill the index with noise that repeats on every page. For this reason `_extract_text` first removes such tags, then turns the tables, and then takes the main part.

```python
_STRIP_TAGS = ["script", "style", "nav", "footer", "header", "noscript",
               "iframe", "form", "svg", "aside", "button"]

for tag in soup(_STRIP_TAGS):
    tag.decompose()
for tabela in soup.find_all("table"):
    tabela_md = _table_to_markdown(tabela)
    tabela.replace_with(soup.new_string("\n" + tabela_md + "\n") if tabela_md else "")
glavno = soup.find("main") or soup.find("article") or soup.body
```

**Tables.** An HTML table is turned into a Markdown table, with a header and a separator line, and the sign `|` inside a cell is replaced with `/`. The reason is the same as for PDF tables: if the row "Упис на семестар | 500" ("Semester enrolment | 500") falls apart into two separate lines of text, the model does not know what amount belongs to what.

**The main part.** `<main>` is taken, if it is missing `<article>`, if that is missing the whole `<body>`. Then the empty lines are removed.

**Title and encoding.** The title is the content of `<title>`, and if it is missing, the address. The encoding is guessed (`apparent_encoding`), which is needed to read Cyrillic correctly.

**A practical rule.** If something from the page is missing in the database, first check whether it is in a tag that is removed. For example, text placed in `<header>` or `<aside>` does not get in. This is changed in the list `_STRIP_TAGS`.

## 7. What happens with the pages obtained

Every page that is found is processed with `_ingest_page`:

```python
def _ingest_page(adresa, naslov, tekst, statistika, dry_run):
    parchinja = chunk_document(tekst, source=adresa, doc_type="web", title=naslov, url=adresa)
    broj_parchinja = _replace_source(parchinja, adresa, dry_run)
    statistika.ok(broj_parchinja)
```

The source is the address of the page, and `doc_type` is `web`. It is split with the same `chunk_document` as the PDFs, and `_replace_source` deletes the old pieces of that address before writing the new ones. For this reason running `--only web` again refreshes the content without duplicates, and if the page does not load, the old version stays (0 pieces delete nothing).

For the **title**, the title from `sources.yaml` is used on the starting page, and on the other pages the `<title>` of the page itself. The comparison is `stranica.url != adresa`. A note: if the starting address in `sources.yaml` has a fragment (for example `#contact-us`), the crawler cuts the fragment off, so the comparison is never equal and the title from `sources.yaml` is not used. This is a small oversight, and it is fixed by removing `#...` from the address in `sources.yaml`.

**PDFs found along the way** (`_ingest_crawled_pdf`) and direct PDF links are read from memory with `load_pdf_bytes`, without being saved to disk. They pass through the same check for personal data and the same quarantine as local PDFs. The only difference: for them **tables are not extracted** (`_parchinja_od_tabeli` needs a file on disk), so a table in a PDF taken from the site is indexed only as ordinary text. If an important PDF with a table is on the site, download it, put it in `data/pdfs/` and ingest it as a local one.

## 8. What is not refreshed by itself

* **Pages that have disappeared.** The crawler replaces only the pages that it finds. If a page is removed from the site or is no longer linked, its old pieces stay. Delete them manually by source.
* **A schedule.** There is no scheduler in the project. Ingestion is run manually, and if you want it automatic, put the command in cron. It is advisable before the start of every enrolment period.
* **Dynamic pages.** Pages whose content is loaded with JavaScript are not seen, because `requests` reads only the raw HTML.

## 9. The Document API (optional)

If the university has a document system with an API, `pull_docs.py` can download the PDFs automatically instead of putting them manually in `data/pdfs/`. At the moment the feature is off, because `DOC_API_URL` is empty.

Settings (`.env` or environment variables):

```
DOC_API_URL=https://api.ugd.edu.mk
DOC_API_TOKEN=<токен>
```

`<токен>` means `<token>`. Additionally, `doc_api_timeout` is 60 seconds.

The client (`DocApiClient`) expects three endpoints. They are an assumption, not something that exists at the university, and are changed in `doc_api.py` if the API is different:

| What                | Endpoint                                          |
| ------------------- | ------------------------------------------------- |
| A list of documents | `GET /api/v1/documents?updated_since=<ISO time>`  |
| A document's file   | `GET /api/v1/documents/{id}/file`                 |
| Deleted documents   | `GET /api/v1/documents/deleted?since=<ISO time>`  |

Authentication is `Authorization: Bearer <token>`. The list can be either a plain array or an object with the key `items`. Every document has `id`, `title`, and optionally `updated_at`, `content_hash`, `download_url`, `mime_type` and `status`.

Usage:

```bash
python -m ingestion.pull_docs                                  # сите документи
python -m ingestion.pull_docs --since 2026-10-01T00:00:00Z     # само изменетите од тој датум
python -m ingestion.pull_docs --out data/pdfs/from_api -v
python -m ingestion.run_ingestion --only pdf                   # дури потоа во базата
```

The comments say: all documents; only those changed since that date; only then into the database.

**What it does.** It downloads every document and saves it as `data/pdfs/from_api/<id>_<title>.pdf`. The name is cleaned of characters that are not allowed (`_bezbedno_ime`) and shortened to 180 characters. It writes nothing to Qdrant. The totals of successes and failures are printed, and the exit code is `1` if any failed.

**Why it is split into two steps.** Downloading and ingesting are separate so that you can look at the downloaded files (and the quarantine) before they enter the database.

**What it does not do.**

* It does not compare `content_hash`: every run downloads all the documents from the list and overwrites the files. To avoid downloading everything every time, use `--since`.
* The documents deleted in the API are only written to the log and are not deleted from the database. This is manual work.
* Because the file name is stable (`<id>_<title>`), a changed version of the same document has the same name, so the source is the same and at the next ingestion the old pieces are replaced automatically. But if the title changes, the name changes and the old source stays.

## 10. Configuration in one place

| What                    | Where                                                    | Default                    |
| ----------------------- | -------------------------------------------------------- | -------------------------- |
| The list of web sources | `data/sources.yaml`                                      | -                          |
| Depth, pages            | `max_depth`, `max_pages` in the entry                    | 1, 30                      |
| HTML / PDF limit        | `MAX_HTML_BYTES`, `MAX_PDF_BYTES` in `html_scraper.py`   | 5 MB / 30 MB               |
| Timeout                 | `REQUEST_TIMEOUT`                                        | 10 s connect, 20 s read    |
| Pause between requests  | `CRAWL_DELAY_SECONDS`                                    | 0.5 s                      |
| Attempts on error       | `RETRY_TOTAL`, `RETRY_BACKOFF`                           | 3, 0.5                     |
| Identity                | `USER_AGENT`                                             | `AskUGD-bot/1.0`           |
| Tags that are removed   | `_STRIP_TAGS`                                            | see section 6              |
| The Document API        | `DOC_API_URL`, `DOC_API_TOKEN`, `doc_api_timeout`        | empty, empty, 60 s         |

The limits in `html_scraper.py` are constants in the code, not environment variables: to change them, the file is changed.

## 11. Common problems

| Symptom                                        | Most likely cause                                                        | Solution                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------- |
| "resolves to a forbidden address"              | the address leads to a private IP (or DNS is not reachable from the server) | check the address and the network of the server    |
| "blocked by robots.txt"                        | the site forbids access                                                  | check `robots.txt`, agree with the administrator      |
| "The response is too large"                    | a page over 5 MB or a PDF over 30 MB                                     | download the PDF manually into `data/pdfs/`           |
| "Unexpected Content-Type"                      | the address is not HTML (for example an image)                           | check the address                                     |
| A page is on the site, but is not in the database | it failed one of the checks, or is outside `max_pages`/`max_depth`    | `--only web --dry-run -v` and read the log            |
| Old content from a page                        | ingestion was not run, or the answer cache                               | `--only web`, then clear the cache                    |
| A table from a PDF on the site is not recognised | web PDFs have no table extraction                                      | ingest it as a local PDF                              |
| `pull_docs`: "DOC\_API\_URL is not set"        | the feature is off                                                       | set the variables, or ignore it                       |