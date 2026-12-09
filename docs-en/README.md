---
description: Documentation of AskUGD, the AI assistant of UGD
---

# Welcome

AskUGD is an assistant for the students of Goce Delchev University in Shtip. You write a question the way you would say it at the counter of the student services office, for example "how much does a semester certification cost" or "when is the exam registration deadline", and it answers you and shows which official document it took the information from.

It was built as part of the diploma thesis "AskUGD: Design and Implementation of an Autonomous RAG-based LLM Agent" at the Faculty of Informatics, 2026.

You can try it here: [eftimovdaniel-askugd-frontend.static.hf.space](https://eftimovdaniel-askugd-frontend.static.hf.space/index.html)

## Why it exists

Everything a student needs to know is publicly available: deadlines, fees, payment codes, procedures. The problem is that it is scattered across regulations, price lists, enrolment calls, academic calendars and web pages. Whoever needs one piece of information often has to open several documents or go to the student services office, where they hear the same questions every day. It is even worse when someone relies on outdated information.

It is hardest for international students, who are unfamiliar with both the procedures and the language of the documents. The idea started with them, but the assistant answers in the language of the question, so it works for local students as well.

## Why not just "ChatGPT"

Language models write convincingly, but they can make up an answer, and they have no up-to-date data about UGD. For a price, a payment code or a deadline, a wrong answer is a real problem for the student.

That is why AskUGD works on the RAG principle: before answering, it searches the official documentation, then gives the model only the passages it found and tells it to answer from them. If the documents contain no answer, the assistant says so, and every answer carries a source that can be checked.

## What it is built from

The knowledge base contains 26,337 passages from 422 official sources. The system consists of five parts:

| Part | Technology | Role |
|---|---|---|
| Backend | FastAPI (Python) | receives questions and runs the whole process up to the answer |
| Knowledge base | Qdrant | stores the documents and searches them by meaning and by keywords |
| Language model | Groq / Google Gemini | writes the answer based on the passages that were found |
| Cache and limits | Redis (optional) | caches answers and counts requests to protect against abuse |
| Frontend | TypeScript widget | is embedded in the UGD website and displays the conversation |

More: [Technology stack](technical/overview/technology-stack.md).

## How to read the documentation

The user guide is for students and for the student services office. The technical documentation is for those who maintain or extend the system.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>User guide</strong></td><td>How to ask a question, how to read the answers and sources, and what to do when there is no answer.</td><td><a href="user-guide/how-to-use.md">how-to-use.md</a></td></tr><tr><td><strong>Technical documentation</strong></td><td>Architecture, API, document ingestion, security and deployment.</td><td><a href="technical/technical-home.md">technical-home.md</a></td></tr></tbody></table>
