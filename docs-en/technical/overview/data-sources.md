---
description: "Where the AskUGD data comes from, why it is hard to process, and how each problem is solved before the data reaches the search."
---

# Data analysis and preparation

[← Back to Technical documentation](../technical-home.md)

A RAG system is only as good as the documents behind it. If a price is read wrongly from a PDF, the assistant will repeat the wrong price with full confidence, and no model can fix this later. This page explains what the source documents are, why they are hard to read, and what the system does about each problem. It starts with the big picture and then goes into detail.

> Related: [Requirements analysis](requirements.md) · [Architecture overview](architecture-overview.md) · [Prompt injection protection](../backend/security/prompt-injection.md)

## At a glance

| | |
|---|---|
| Sources | Regulations, price lists, admission calls, academic calendars, UGD web pages |
| Hardest part | **Tables**, such as prices and dates, which are also what students ask about most |
| Main problems | PDFs have no real structure, tables lose meaning, tables run over pages, old data stays |
| Main idea | Process each kind of content in the way that fits it |
| Tools | PyMuPDF for text, pdfplumber for tables |
| Safe refresh | The old version of a document is replaced, never just added to |
| Where it runs | In the ingestion phase, offline, before any question is asked |

## 1. Why the data matters so much

**What it is.** The data is the only source of truth for the assistant. The model does not know the rules of the university. It only repeats what the documents say.

**Why it matters.** There is a simple rule: *garbage in, garbage out*. If a document is read badly, is incomplete or is distorted, the answer will be wrong, even with the best model. In a system that gives facts, such as a fee or a deadline, a mistake made while preparing the data goes straight into the answer.

So the preparation of the data is not a small step before the "real" work. It is a large part of the work.

**Watch out.** A mistake in the data is silent. The system does not show an error. It gives a clean, confident answer that is simply wrong. This is why the preparation is designed with so much care.

| If the preparation is bad | What the student sees |
|---|---|
| A price loses its column | A number with no meaning, or the wrong price for a service |
| A page is skipped | "No information", although the document has it |
| An old version stays | An old deadline, given with confidence |
| A hidden instruction is kept | The model may follow text that came from a document |

## 2. The source data

**What it is.** The information is not in one place and not in one format. There are five groups.

| Group | What it looks like | What it means for processing |
|---|---|---|
| **Regulations** | Long documents, divided into **articles** | An article is a natural place to cut the text |
| **Price lists (tariffs)** | Almost always **tables**: service, price, code. Students ask about them the most | The meaning depends on the position in the table, so they need special care |
| **Admission calls** | Conditions, deadlines and quotas. They are **seasonal** and change every year | They must be refreshed, and the old versions must be replaced |
| **Academic calendars** | Dates in tables, often over several pages | Tables that run over pages, and a change every year |
| **UGD web pages** | Current announcements. This is the data that changes the most | They are read directly from the internet, not only from files |

### Why each group is hard in its own way

* **Regulations** are long and formal. The risk is cutting an article in the middle and losing its meaning.
* **Price lists** are small, but one wrong cell means a wrong price. They are the most valuable and the most fragile.
* **Admission calls** look the same every year, but the numbers change. The risk is mixing two years.
* **Academic calendars** have many dates, and the table often continues on the next page.
* **Web pages** are not files at all. They have menus, headers and other text that is not content.

### How the files are organized

The official PDFs are kept in **folders by cycle, faculty and program**. This is more than tidiness. The folder path tells the system what the document belongs to, and this can be saved as **metadata** (extra information about a document) and used later to filter results.

```text
documents/
├── prv-ciklus/
│   ├── <faculty>/
│   │   └── <program>/ ... .pdf
├── vtor-ciklus/ ...
└── tret-ciklus/ ...
```

This structure is an illustration. The names `prv-ciklus`, `vtor-ciklus` and `tret-ciklus` mean the first, second and third cycle. The PDFs are stored in `backend/data/pdfs/`, and the path is used as metadata. An optional file `data/pdfs.yaml` can give a title and a link for each PDF, so the answer can show a nice source name.

## 3. The challenges of processing

### 3.1 A PDF is made to be shown, not to be read

**What it is.** A PDF remembers **where** on the page each character is drawn. It does not remember **what the characters mean together**.

**Why it matters.** A person looks at a page and sees at once a title, a paragraph and a table. A computer sees only characters at positions. To get the structure back, the system has to rebuild it from the geometry of the page. Think of a printed newspaper that has been cut into single letters: you can still read it, but only if you remember where each letter was.

### 3.2 Text and tables are different

| | Plain text | A table |
|---|---|---|
| Where the meaning is | In the **order** of the words | In the **position**: which column and which row |
| One sentence alone | Is usually still clear | Often means nothing |
| Reading in one line | Works well | **Loses** the link to the header |

For example, the number "500" cut out of a table is only a number. Nobody knows that it is a price, or for which service. It is an unlucky fact that the most asked-for data, such as prices and dates, is also the most easily damaged data.

### 3.3 Tables that run over several pages

**What it is.** The header with the names of the columns appears **once**, at the start of the table. The next pages have only rows of data.

**Why it matters.** If each page is processed alone, the rows on page 2 have no column names. They become "orphans": numbers and words with no meaning.

### 3.4 Spread and change

* **One topic, many documents.** The same topic can be spread over several documents, so a full answer sometimes needs more than one source.
* **Data that changes.** Deadlines and admission calls change every year. Processing the documents **once is not enough**.
* **Outdated leftovers.** This is the sneaky problem. If the system only adds new data, the old and the new information live side by side, and the student may get the old deadline.

{% hint style="warning" %}
An outdated leftover does not cause an error. The system just answers confidently with the old value. This is why a refresh must **replace** the old data, not only add the new.
{% endhint %}

## 4. The strategy

The main rule is: **each kind of content is processed according to its nature**. Here is each decision, with the reason.

| Decision | What it means | Why |
|---|---|---|
| **Prose and tables are separate** | Two flows: PyMuPDF reads the text, pdfplumber reads the tables with its own logic | A table needs its positions, and text does not |
| **Chunks of moderate size** | A *chunk* is a piece of a document that is stored and searched on its own | A chunk that is too small loses its context. A chunk that is too big brings noise |
| **Chunks follow the structure** | Articles in regulations, paragraphs in other documents, and a table is kept as one whole | A piece that follows the meaning is easier to find and to understand |
| **Overlap at the borders** | A sentence at the border of two chunks is in both | Nothing is lost when a cut falls in the middle of an idea |
| **Repeatable processing** | The process is *idempotent*: running it again gives the same result and does not make copies. On a refresh, the old data is replaced | It is safe to run ingestion again at any time |
| **Clean and safe text** | Invisible and control characters are removed, and hidden instructions are neutralized | A document must not be able to trick the model |

## 5. Map: challenge → solution → page

| Challenge | Solution | Page |
|---|---|---|
| A PDF without structure | PyMuPDF and `clean_text` | [Text extraction](../backend/document-ingestion.md) |
| A table is position | pdfplumber, coordinates, `_red_vo_tekst` | [Table extraction](../backend/document-ingestion.md) |
| A table over pages | `extract_tables` and `tekoven` | [Table extraction](../backend/document-ingestion.md) |
| Size and borders | `chunk_document`, `_split_by_words` | [Splitting](../backend/processing-and-storage.md) |
| Change and outdated leftovers | `delete_by_source` and stable IDs | [Vectorization](../backend/processing-and-storage.md) |
| Hidden instructions | `neutralize_injections` | [Prompt injection](../backend/security/prompt-injection.md) |

## 6. A worked example: a price table over two pages

A price list has a header (Service, Price, Code) on page 1. Page 2 has only more rows. This is an illustration.

| Step | Naive processing | AskUGD |
|---|---|---|
| Page 1 | Reads the header and the rows | Reads the header and the rows, and remembers the column names |
| Page 2 | Rows with no header | Uses the remembered header (`tekoven`) |
| One row | A loose "500" | "Service: enrolment, Price: 500, Code: …", with its columns |
| A refresh next year | Old rows stay beside the new ones | `delete_by_source` removes the old rows first |

{% hint style="info" %}
The real documents and answers are in Macedonian (Cyrillic). The example is in English only for this page.
{% endhint %}

## 7. When something goes wrong

| Symptom | Most likely cause | Where to look |
|---|---|---|
| A price is returned without its service | The table lost its header | Table extraction, `tekoven` |
| A price from an old year is returned | An old version was not replaced | `delete_by_source`, stable IDs |
| The same fact appears twice | A file was added instead of replaced | Refresh process |
| An answer starts or ends in the middle of an idea | A cut fell in a bad place | Chunk size and overlap |
| "No information", but the PDF has it | A page or a table was skipped | The ingestion logs |
| Strange text in an answer | Invisible or control characters, or a hidden instruction | `clean_text`, `neutralize_injections` |

## 8. Manual checks

The questions are examples. Use real ones too, including Macedonian.

| # | What to try | What it shows |
|---|---|---|
| 1 | Ask for the price of a service from a price list | The right amount for the right service |
| 2 | Ask for a price that is on the second page of a table | A correct answer, not an empty one |
| 3 | Ask for a deadline from an admission call | The value matches the current year |
| 4 | Run ingestion again on the same file | No duplicate passages appear |
| 5 | Replace a file with a changed one and refresh | The old value no longer appears in answers |
| 6 | Ask about an article of a regulation | The answer covers the whole article, not a cut piece |

## In detail

### A. Why PDF is hard

A PDF was made so that a page looks the same on every printer and screen. For this, it stores drawing instructions, not meaning. The text of a paragraph can be stored as many separate pieces, and a table is only lines and words placed close to each other. All the "reading" that a person does without thinking must be done again by the program.

### B. Why text and tables use different tools

PyMuPDF is good at reading the flow of text. pdfplumber gives the **coordinates** of words and lines, so the program can find out which words are in the same row and the same column. The two jobs are different, so the system uses a tool for each, and keeps the two flows apart.

### C. Why a table is kept whole

A table is cut into chunks only with great care. A cut in the middle of a table can leave a row with no header. Keeping a table as one whole means that a price always stays next to its service and its column name.

### D. Chunk size: the balance

A chunk is the unit that the search returns. If it is **too small**, it may contain only half of an idea, and the model cannot use it. If it is **too big**, it contains many ideas, and the real answer is hidden among text that does not matter. A moderate size, cut along the structure of the document, gives the best balance.

### E. What the overlap does

Imagine a sentence that is split by a cut. Without overlap, the first half is at the end of one chunk and the second half is at the start of the next one, and neither chunk makes sense. With overlap, the sentence at the border appears in both chunks, so each of them is complete enough to be understood.

### F. What "idempotent" means in practice

If you run the ingestion of the same file ten times, the database must look the same as after running it once. The system does this with **stable IDs** (the same piece always gets the same ID) and with **replacement by source** (`delete_by_source`, then `upsert`). The old pieces of that file are removed, and the new pieces are written. This is why ingestion can be repeated safely and why old leftovers do not stay.

### G. Why the text is cleaned and neutralized

A document may contain invisible characters, control characters, or even sentences written to give orders to a language model. Cleaning removes the first two. Neutralizing makes the third harmless. This work is done **at ingestion**, so the dangerous text never enters the database. It is one of the layers described in [Prompt injection protection](../backend/security/prompt-injection.md).

## 9. Frequently asked questions

**Why not just copy the text of the PDF?** Plain copying loses the table structure, so numbers lose their columns and prices lose their services.

**Why are the tables treated separately?** In a table the meaning is in the position. Text reading would turn the rows into a flat list of words.

**What is a chunk?** One piece of a document that is stored and searched alone. The search returns chunks, not whole documents.

**Why must the processing be repeatable?** Documents change every year. If running ingestion twice made copies, old and new values would mix.

**Why is the folder structure kept?** The folder path (cycle, faculty, program) says what a document belongs to, and it can later be used to filter results.

**Do the web pages go through the same steps?** They are read directly from the internet, not from files, and they are cleaned in the same way before they are stored.

**Next:** [Architecture overview](architecture-overview.md)