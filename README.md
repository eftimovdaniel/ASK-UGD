---
title: AskUGD
emoji: 🚀
colorFrom: pink
colorTo: yellow
sdk: gradio
sdk_version: 6.31.0
python_version: '3.12'
app_file: app.py
pinned: false
---

<!--
The block above is the configuration for Hugging Face, not for students.
It tells Hugging Face that this Space is a Gradio app, that it should run app.py, and that Python is 3.12. It has to stay at the very top of the file.
-->

# AskUGD

AskUGD is an assistant that answers students' questions about Goce Delčev University in Štip. You ask it a question the way you would ask at the student office, for example "how much does semester enrolment cost" or "when is the exam registration deadline", and it answers and shows which official document the information came from.

It was built as part of the diploma thesis "AskUGD: Design and Implementation of an Autonomous RAG-based LLM Agent", at the Faculty of Computer science - 2026.

The reason for this approach is a known weakness of language models. They write fluently, but when they don't know something, they tend to make up an answer that sounds convincing. That is a serious problem when the question is about a price, a deadline or a payment code, because a wrong answer can cost a student money or a place.

AskUGD solves this with RAG (Retrieval-Augmented Generation). Instead of letting the model answer from its own memory, the system works in two steps. First it searches the university's official documents and finds the passages that match the question. Only then does the language model write the answer, and it is told to use only those passages. Every answer shows its sources, so it can be checked. If the documents don't contain the answer, the assistant says so instead of guessing.

Note: for privacy and administrative reasons the original repository is not public. This repository is the main place where the full code is shared, including the latest changes.

## Try it and read about it

You can try the assistant here: https://eftimovdaniel-askugd-frontend.static.hf.space/index.html

The documentation is on GitBook, in two languages:

- English: https://daniel-15.gitbook.io/daniel-docs/askugd-en/
- Macedonian: https://daniel-15.gitbook.io/daniel-docs/

Each version has a guide for students and a technical part for anyone who wants to run or extend the system. The source files of the documentation are in the `docs-en` folder (English) and the `docs` folder (Macedonian), together with the OpenAPI files `docs-en/openapi_en.yaml` and `docs/openapi.yaml`.

## Why it exists

Everything a student needs to know is public: deadlines, fees, payment codes, procedures. The problem is that it is spread over regulations, price lists, enrolment calls, academic calendars and web pages. To find one fact, a student often has to open several documents or go to the student office, which hears the same questions every day.

It is hardest for international students, who don't know the procedures and often can't read the language of the documents. The project started with them, but because the assistant answers in the language of the question, it works for local students too.

The knowledge base currently holds 26,337 passages from 422 official sources.

## How it works

The system has two separate parts that only meet in the database.

The first part is ingestion. It runs in advance, not when someone asks a question. It reads the PDFs and web pages, cleans the text, reads tables separately from normal text so that prices stay with their columns, cuts everything into small passages, and stores them in Qdrant. Scanned pages are read with OCR (Tesseract). Running it again replaces the old version of a document, so outdated information doesn't stay behind.

The second part answers questions. When a student asks something, the backend first checks the request (size, origin, rate limits). Greetings and repeated questions are answered right away, without searching and without the model. For everything else, it searches Qdrant by meaning and by exact words at the same time, merges the two result lists, and re-orders the best passages with a second model. Only those passages go to the language model, with strict instructions to answer from them and nothing else. The answer is streamed back to the widget as it is written, with its sources.

Because the two parts only meet in the database, documents can be refreshed while the system is running.

## What it can do

- It searches by meaning and by exact words at the same time, so it finds both "how do I enrol" and a specific code or amount.
- It re-checks the results with a second model, so the best passages come first.
- It answers in the language of the question: Macedonian (Cyrillic or Latin letters), English, Turkish and others.
- Every answer links back to the official document.
- It reads tables properly, so prices and codes stay connected to their columns, even when a table continues on the next page.
- It protects itself against prompt injection and abuse, with five layers of protection, rate limits and signed session IDs.
- It streams the answer as it is written and caches frequent questions.

## What it can't do

- It only knows what is in the ingested documents. If a document was never added, the assistant can't find it.
- It doesn't replace the student office. When there is no answer, it points to the office.
- OCR can make mistakes with numbers, so scanned documents that contain amounts should be checked by hand.
- DOCX files are not read directly. The supported inputs are PDF (digital or scanned), HTML and images.

## What it is built with

The backend is Python with FastAPI. The documents are stored in Qdrant, a vector database. Search uses multilingual-e5-large for meaning and BM25 for exact words, and jina-reranker-v2 re-orders the results. The answers are written by `openai/gpt-oss-120b` through the Groq API. Redis is used for the cache and sessions, and it is required when the API runs with two or more workers. The frontend is a TypeScript widget that can be embedded in a website.

## Project layout

- `backend/app/` is the API: the FastAPI app, the security checks, and the question pipeline in `core/`.
- `backend/ingestion/` is the offline part that loads and prepares the documents.
- `backend/eval/` is the automatic evaluation of the search.
- `backend/data/` holds the sources (`sources.yaml`) and the local PDFs.
- `docs/` and `docs-en/` are the Macedonian and English documentation.

The API has two endpoints for questions, `/chat` (the whole answer at once) and `/chat/stream` (the answer piece by piece). There are also `/health`, `/ready` and `/metrics` for monitoring. The full description is in the technical documentation.

## Adding documents

New PDFs go in a folder under `backend/data/pdfs/`, organised by cycle, faculty and programme. Web sources are added to `backend/data/sources.yaml`. Then, from the `backend` folder, run:

```bash
python -m ingestion.run_ingestion
```

You can add `--only pdf` or `--only web` to process just one kind of source, `--dry-run` to try without writing to Qdrant, and `--file "<path>.pdf"` to process a single PDF. The technical documentation explains how to run the system locally, how to configure it and how to deploy it.