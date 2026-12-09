---
description: Introduction to the technical documentation of AskUGD
---

# Technical documentation

[← Back to Choose documentation](../choose-documentation.md)

The technical documentation is for the people who maintain, deploy or upgrade AskUGD, and for those who want to understand how it was built. The system has two main parts: the **backend**, which stores the documents and composes the answers, and the **frontend**, the widget that the student sees on the UGD website.

<table data-view="cards" data-card-size="large"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Backend</strong></td><td>The server side: FastAPI endpoints, the knowledge base (Qdrant), document ingestion, the connection to the language model, and security. The whole logic from question to answer happens here.</td><td><a href="backend/backend.md">backend.md</a></td></tr><tr><td><strong>Frontend</strong></td><td>The TypeScript widget that is embedded in the UGD website: the interface, real-time communication with the backend (SSE), and client-side security.</td><td><a href="frontend/frontend.md">frontend.md</a></td></tr></tbody></table>

## Everything else

Besides the two parts, the documentation also has a general overview, a guide to deployment, and a development guide.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>System overview</strong></td><td>Requirements, architecture, the theoretical basis (RAG), source data and the technology stack.</td><td><a href="overview/system-overview.md">system-overview.md</a></td></tr><tr><td><strong>Deployment and operations</strong></td><td>Local setup, configuration, Docker, capacity and limitations.</td><td><a href="deployment/deployment.md">deployment.md</a></td></tr><tr><td><strong>Development</strong></td><td>Data models, extending the system, design decisions and testing.</td><td><a href="development/development-overview.md">development-overview.md</a></td></tr></tbody></table>

## Where to start

If the system is new to you, read [Requirements analysis](overview/requirements.md) and [Architecture overview](overview/architecture-overview.md), and then [Question flow](backend/question-flow.md). If you only want to run it, go to [Deployment overview and local setup](deployment/overview-and-local.md). Terms that are not clear are explained in the [Glossary](../appendix/glossary.md).
