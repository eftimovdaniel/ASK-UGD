---
description: "The technical documentation of AskUGD: how the system is built, how to run it, and where to find each topic."
---

# Technical documentation

[← Back to Choose documentation](../choose-documentation.md)

This is the technical documentation of AskUGD. It is for people who run, set up or change the system. It is also for anyone who wants to know how the system was built. If you are a student and only want to use the assistant, go to the [user guide](../user-guide/how-to-use.md).

The system has two main parts. The **backend** keeps the documents and writes the answers. The **frontend** is the chat widget that the student sees on the UGD website.

<table data-view="cards" data-card-size="large"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Backend</strong></td><td>The server side. It has the FastAPI endpoints, the knowledge base (Qdrant), the loading of documents, the link to the language model, and security. The whole way from a question to an answer is here.</td><td><a href="backend/backend.md">backend.md</a></td></tr><tr><td><strong>Frontend</strong></td><td>The TypeScript widget on the UGD website. It has the chat window, the live connection to the backend (SSE), and the safety checks on the client side.</td><td><a href="frontend/frontend.md">frontend.md</a></td></tr></tbody></table>

## At a glance

| | |
|---|---|
| Who it is for | People who run, set up or change AskUGD |
| Main parts | The backend (server) and the frontend (widget) |
| Other sections | System overview, deployment, development |
| Main idea | **RAG**: first search the official documents, then answer only from what was found |
| Best first page | [Architecture overview](overview/architecture-overview.md) |

## 1. The system in short

A student writes a question in the widget. The backend checks the question and searches the official UGD documents. It gives the best parts to a language model. The model writes the answer **only from those parts**. The widget shows the answer bit by bit, with its sources. If the documents do not have the information, the system says so.

```mermaid
flowchart LR
    W[Widget on the UGD site] -->|question| B[Backend: FastAPI]
    B --> Q[(Qdrant: documents)]
    B --> L[Language model]
    L -->|answer| W
```

The documents are prepared in advance, in a separate step called ingestion. The full picture is in the [System overview](overview/system-overview.md).

## 2. The other sections

The documentation also has a general overview, a guide to deployment, and a guide for developers.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>System overview</strong></td><td>The requirements, the architecture, the theory behind RAG, the source data and the tools used.</td><td><a href="overview/system-overview.md">system-overview.md</a></td></tr><tr><td><strong>Deployment and operations</strong></td><td>Local setup, settings, Docker, capacity and limits.</td><td><a href="deployment/deployment.md">deployment.md</a></td></tr><tr><td><strong>Development</strong></td><td>Data models, how to extend the system, design decisions and testing.</td><td><a href="development/development-overview.md">development-overview.md</a></td></tr></tbody></table>

## 3. Where to start

Choose the page that matches what you want to do.

| If you want to … | Start with |
|---|---|
| Learn the system from the beginning | [Requirements analysis](overview/requirements.md), then the [Architecture overview](overview/architecture-overview.md) |
| See how a question becomes an answer | [Question flow](backend/question-flow.md) |
| Run the system on your computer | [Deployment overview and local setup](deployment/overview-and-local.md) |
| Put the system into production | [Deployment and operations](deployment/deployment.md) |
| Find where a part of the code is | [Layers and modules](overview/layers-and-modules.md) |
| Change or extend the system | [Development](development/development-overview.md) |
| See how the answers stay honest | [AI assistant](overview/ai-assistant.md) |
| Work on the widget | [Frontend](frontend/frontend.md) |

## 4. Suggested reading paths

**You are new to the project.** Read the [System overview](overview/system-overview.md), then the [Requirements analysis](overview/requirements.md), then the [Architecture overview](overview/architecture-overview.md), then the [Question flow](backend/question-flow.md).

**You only want to run it.** Read the [Deployment overview and local setup](deployment/overview-and-local.md), then [Deployment and operations](deployment/deployment.md).

**You want to change it.** Read [Layers and modules](overview/layers-and-modules.md), then [Development](development/development-overview.md).

## 5. A few key terms

| Term | What it means |
|---|---|
| **RAG** | Find the right parts first, then write the answer from them |
| **Ingestion** | Preparing the documents and putting them in the database before any question is asked |
| **Qdrant** | The database that stores the parts of the documents |
| **LLM** | The language model that writes the answer |
| **SSE** | The way the answer is sent to the widget bit by bit |

If a term is not here, look in the [Glossary](../appendix/glossary.md).

## 6. Frequently asked questions

**Do I have to read the pages in order?** No. The table in section 3 shows where to start for each goal. You can read each page on its own.

**Where is the API described?** In the backend section. It covers the endpoints, the limits, the sessions and the OpenAPI file.

**Where are the settings?** In the deployment section, on the configuration page.

**I am a student. Is this the right place?** No. Go to the [user guide](../user-guide/how-to-use.md). It shows how to ask a question and how to read the answer.

**Next:** [System overview](overview/system-overview.md)