---
description: Вовед во техничката документација на AskUGD
---

# Техничка документација

[← Назад на Избор на документација](../izbor.md)

Техничката документација е за луѓето што го одржуваат, пуштаат или надградуваат AskUGD, и за оние што сакаат да разберат како е направен. Системот има два главни дела: **backend**, кој ги чува документите и составува одговори, и **frontend**, виџетот што студентот го гледа на страницата на УГД.

<table data-view="cards" data-card-size="large"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Backend</strong></td><td>Серверскиот дел: FastAPI ендпоинти, базата на знаење (Qdrant), внесување на документи, поврзување со јазичниот модел и безбедност. Тука се одвива целата логика од прашање до одговор.</td><td><a href="backend/backend.md">backend.md</a></td></tr><tr><td><strong>Frontend</strong></td><td>TypeScript виџетот што се вградува во страницата на УГД: интерфејс, комуникација со backend во реално време (SSE) и безбедност на клиентската страна.</td><td><a href="frontend/frontend.md">frontend.md</a></td></tr></tbody></table>

## Останато

Покрај двата дела, документацијата има и општ преглед, водич за пуштање и упатство за развој.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Општо за системот</strong></td><td>Барања, архитектура, теоретска основа (RAG), изворни податоци и технолошки стек.</td><td><a href="opsto/opsto-za-sistemot.md">opsto-za-sistemot.md</a></td></tr><tr><td><strong>Деплојмент и операции</strong></td><td>Локално пуштање, конфигурација, Docker, капацитет и ограничувања.</td><td><a href="deplojment/deplojment.md">deplojment.md</a></td></tr><tr><td><strong>Развој</strong></td><td>Модели на податоци, проширување на системот, одлуки за дизајн и тестирање.</td><td><a href="razvoj/razvoj-pregled.md">razvoj-pregled.md</a></td></tr></tbody></table>

## Од каде да почнете

Ако системот ви е нов, прочитајте ги [Анализа на барањата](opsto/barania.md) и [Преглед на архитектурата](opsto/arhitektura-pregled.md), па [Тек на прашањето](backend/tek-na-prasanjeto.md). Ако сакате само да го пуштите, одете на [Деплојмент и локално пуштање](deplojment/pregled-i-lokalno.md). Термините што не ви се јасни се во [Глосарот](../dodatok/glosar.md).