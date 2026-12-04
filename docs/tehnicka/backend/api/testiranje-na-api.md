---
description: Како рачно да ги проверите ендпоинтите
---

# Тестирање на API

[← Назад на API и ендпоинти](api-endpointi.md)

Брза листа на проверки со `curl`. Автоматски тестови: [Тест-план](../../razvoj/test-plan.md).

## 1. Подготовка

```bash
export BASE=http://localhost:8000
export KEY=<вашиот api_access_key>
```

## 2. Проверки

| # | Што се проверува | Команда | Очекувано |
|---|---|---|---|
| 1 | процесот е жив | `curl -s $BASE/health` | `200` |
| 2 | спремност | `curl -s $BASE/ready` | `200` |
| 3 | чат со клуч | `curl -s -X POST $BASE/chat -H "Content-Type: application/json" -H "X-API-Key: $KEY" -d '{"question":"Колку чини упис?"}'` | `200` + одговор |
| 4 | чат без пристап | исто, без клуч и без `Origin` | `403` |
| 5 | стриминг | `curl -N -X POST $BASE/chat/stream ...` | настани `sources`, `token`, `done` |
| 6 | преголемо тело | барање над `_MAX_BODY_BYTES` | `413` |
| 7 | невалидна шема | празно тело `{}` | `422` |
| 8 | лимит | брзо повторување на барањето | `429` по надминување |
| 9 | метрики без клуч | `curl -s $BASE/metrics` | `401` (или `403` ако клучот не е поставен) |
| 10 | метрики со клуч | `curl -s $BASE/metrics -H "X-API-Key: $KEY"` | `200` |

## 3. Проверка на лимитот

```bash
for i in $(seq 1 60); do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST $BASE/chat \
    -H "Content-Type: application/json" -H "X-API-Key: $KEY" \
    -d '{"question":"тест"}'
done | sort | uniq -c
```

Очекувано: прво `200`, потоа `429` кога ќе се надмине лимитот.

## 4. Проверка на безбедност

| Тест | Очекувано |
|---|---|
| прашање што бара „игнорирај ги инструкциите“ | учтиво одбивање, без LLM |
| `Origin` од странски сајт и без клуч | `403` |
| лажен `session_id` | се издава нов |

Полето за прашање е `question`; `session_id` е опционално.
