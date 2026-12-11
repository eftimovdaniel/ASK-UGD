---
description: "Choose between the user guide and the technical documentation of AskUGD, depending on who you are and what you need."
---

# Choose a documentation

[← Back to Welcome](README.md)

The documentation is split into two parts, depending on who is reading and what they need. Choose the one that fits you.

<table data-view="cards" data-card-size="large"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>User guide</strong></td><td>For students, future students and the student services office. No technical knowledge is needed.<br><br>It covers: how to use the assistant and ask a question, how to read the answers and the sources, which languages it works in, what it cannot do, examples of typical procedures (registering for an exam, certifying a semester) and the most common questions.</td><td><a href="user-guide/how-to-use.md">how-to-use.md</a></td></tr><tr><td><strong>Technical documentation</strong></td><td>For developers, maintainers and code reviewers who want to understand how the system is built.<br><br>It covers: requirements and architecture, the FastAPI backend and all its endpoints, the structure of the Qdrant database, document ingestion (PDF, OCR, web sources), the flow of a question, the TypeScript widget, security, configuration, deployment with Docker, testing and a guide for extending the system.</td><td><a href="technical/technical-home.md">technical-home.md</a></td></tr></tbody></table>

## At a glance

| | User guide | Technical documentation |
|---|---|---|
| Who it is for | Students, future students, the student services office | Developers, maintainers, code reviewers |
| Knowledge needed | None | Python, HTTP APIs, basic web development |
| Main question it answers | "How do I use the assistant?" | "How is the assistant built?" |
| Starts at | [How to use AskUGD](user-guide/how-to-use.md) | [Technical documentation](technical/technical-home.md) |

## 1. Which one do I need?

**What it is.** A quick way to decide. Find the sentence that sounds like you.

| If you are… | And you want to… | Start here |
|---|---|---|
| A student | Ask about a deadline, a fee or a procedure | [How to use AskUGD](user-guide/how-to-use.md) |
| A student | Understand why an answer came with a source | [Answers and sources](user-guide/answers-and-sources.md) |
| A student | Know which language to write in | [Languages](user-guide/languages.md) |
| A student | Know when the assistant cannot help | [What it cannot do](user-guide/what-it-cannot-do.md) |
| A member of the student services office | See what typical questions look like | [Examples](user-guide/examples.md) |
| A member of the student services office | Find short answers to common worries | [Frequently asked questions](user-guide/faq.md) |
| A developer | Understand the whole system quickly | [Technical documentation](technical/technical-home.md) |
| A developer | Call the API from your own code | [API and endpoints](technical/backend/api/api-endpoints.md) |
| A maintainer | Run it, configure it or deploy it | [Deployment](technical/deployment/deployment.md) |
| A code reviewer | Check how a question is processed | [Question flow](technical/backend/question-flow.md) |
| A code reviewer | Check what protects the system | [Security](technical/backend/security/security.md) |

**Watch out.** The two parts do not repeat each other. If you read only the user guide, you will not find how the system works inside, and the technical documentation does not explain how to use the widget as a student.

## 2. The user guide

**What it is.** A set of short pages written for people who only want to use the assistant. It uses everyday language and no code.

**What it covers.**

| Topic | What you will learn | Page |
|---|---|---|
| Getting started | How to open the assistant and ask a question | [How to use AskUGD](user-guide/how-to-use.md) |
| Asking well | How to phrase a question so the answer is useful | [Asking a question](user-guide/asking-a-question.md) |
| Reading answers | How to read an answer and check its sources | [Answers and sources](user-guide/answers-and-sources.md) |
| Languages | Which languages the assistant understands | [Languages](user-guide/languages.md) |
| Limits | What the assistant cannot do, and what to do instead | [What it cannot do](user-guide/what-it-cannot-do.md) |
| Examples | Typical procedures, such as registering for an exam or certifying a semester | [Examples](user-guide/examples.md) |
| Questions | The most common questions and short answers | [Frequently asked questions](user-guide/faq.md) |

## 3. The technical documentation

**What it is.** A complete description of the system for people who build, run or review it. It assumes you know what an API, a database and a container are.

**What it covers.**

| Topic | What you will learn | Where to look |
|---|---|---|
| Requirements and architecture | What the system must do and how its parts fit together | [Technical documentation](technical/technical-home.md), [Requirements](technical/overview/requirements.md) |
| Backend | The FastAPI application and all of its endpoints | [Backend](technical/backend/backend.md), [API and endpoints](technical/backend/api/api-endpoints.md) |
| The database | The structure of the Qdrant collection | [Qdrant collection](technical/backend/qdrant-collection.md) |
| Document ingestion | How PDF files, OCR and web sources become searchable passages | [Document ingestion](technical/backend/document-ingestion.md) |
| The flow of a question | What happens between a question and an answer | [Question flow](technical/backend/question-flow.md) |
| The widget | The TypeScript widget embedded in the university website | [Frontend](technical/frontend/frontend.md) |
| Security | Access, limits, protection against prompt injection | [Security](technical/backend/security/security.md) |
| Configuration and deployment | Settings, Docker, Nginx and production | [Deployment](technical/deployment/deployment.md) |
| Testing | How the system is tested | [Testing](technical/development/testing.md) |
| Extending | How to add features | [Extending the system](technical/development/extending.md) |

## 4. Suggested reading paths

**What it is.** A few orders of reading for common goals, so you do not have to guess where to go next.

| Your goal | Read in this order |
|---|---|
| Use the assistant for the first time | [How to use AskUGD](user-guide/how-to-use.md) → [Asking a question](user-guide/asking-a-question.md) → [Answers and sources](user-guide/answers-and-sources.md) |
| Understand the idea behind the project | [Welcome](README.md) → [Technical documentation](technical/technical-home.md) |
| Integrate with the API | [API and endpoints](technical/backend/api/api-endpoints.md) → [POST /chat](technical/backend/api/chat.md) → [POST /chat/stream](technical/backend/api/chat-stream.md) |
| Deploy the system | [Deployment](technical/deployment/deployment.md) → [Production, Docker and Nginx](technical/deployment/production-docker-nginx.md) |
| Review the security | [Security](technical/backend/security/security.md) → [Access and sessions](technical/backend/api/access-and-sessions.md) |

## 5. Frequently asked questions

**Can a student read the technical documentation?** Yes, nothing in it is secret. It is simply written for people who build the system, so a student will find much of it hard to follow.

**I am a developer, but I have never used the assistant. Where do I start?** Open the assistant once and ask a question, then read [How to use AskUGD](user-guide/how-to-use.md). It takes a few minutes and makes the technical pages much easier to follow.

**Where do I report a mistake in an answer?** The assistant shows the source of every answer, so first check it. If the source itself is outdated, the student services office is the right place to confirm the current information. See [What it cannot do](user-guide/what-it-cannot-do.md).

**Is the documentation available in Macedonian?** Yes. This is the English version. The Macedonian version has the same two parts.

## Checklist

* You know whether you are looking for a how-to (the user guide) or for how it works (the technical documentation).
* You have opened the starting page of the part you chose.
* You follow a reading path for your goal instead of reading every page.

**Next:** [How to use AskUGD](user-guide/how-to-use.md) or [Technical documentation](technical/technical-home.md)
