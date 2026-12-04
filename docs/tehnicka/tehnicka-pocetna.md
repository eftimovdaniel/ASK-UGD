---
description: Архитектура, API, база, внесување, безбедност и деплојмент на AskUGD
---

# Техничка документација

[← Назад на Избор на документација](../izbor.md)

Овој дел е наменет за програмери, одржувачи и прегледувачи на код. Содржината оди од општата слика (барања, архитектура, технологии), преку Backend (база, внесување, пребарување, API, безбедност), до виџетот и деплојментот.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Општо за системот</strong></td><td>Барања, теоретска основа (RAG, embeddings, векторска база), изворни податоци, слоеви и модули, технолошки стек.</td><td><a href="opsto-za-sistemot.md">opsto-za-sistemot.md</a></td></tr><tr><td><strong>Backend</strong></td><td>Qdrant база, внесување и поделба на документи, тек на прашањето, REST ендпоинти, безбедност и референца за развој.</td><td><a href="backend.md">backend.md</a></td></tr><tr><td><strong>Frontend</strong></td><td>TypeScript виџет, SSE клиент и безбедност на клиентската страна.</td><td><a href="frontend.md">frontend.md</a></td></tr><tr><td><strong>Деплојмент и операции</strong></td><td>Локално пуштање, конфигурација, Docker и Nginx, runbook, тестирање, капацитет и ограничувања.</td><td><a href="deplojment.md">deplojment.md</a></td></tr></tbody></table>

## Брза ориентација: каде да барам

| Прашање | Страница |
|---|---|
| Од кој модул доаѓа еден одговор? | [Дебагирање по слој](deplojment/problemi-i-checklist.md) |
| Како да додадам нов документ? | [Runbook за внесување](backend/vnesuvanje-i-osvezuvanje.md) |
| Како да го пуштам локално? | [Локално пуштање](deplojment/pregled-i-lokalno.md) |
| Што значи некој термин? | [Глосар](../dodatok/glosar.md) |
| Која функција што прави? | [Референца на функции](razvoj/modeli-na-podatoci.md) |
| Како да проширам (јазик, извор, модел)? | [Водич за проширување](razvoj/prosiruvanje.md) |
| Како да ги пуштам тестовите? | [Тест-план](razvoj/test-plan.md) |
| Колку корисници поднесува? | [Капацитет](deplojment/kapacitet-i-performansi.md) |
