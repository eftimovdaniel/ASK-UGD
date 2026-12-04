---
description: POST /chat/stream, одговор по настани (SSE)
---

# POST /chat/stream

[← Назад на API и ендпоинти](api-endpointi.md)

Го враќа одговорот **дел по дел** како Server-Sent Events. Ова е ендпоинтот што го користи виџетот.

## 1. Накусо

| | |
|---|---|
| Метод и патека | `POST /chat/stream` |
| Тип на одговор | `text/event-stream` |
| Заштита | `guard`, исто како `/chat` |
| Логика | идентична на `/chat` (`start_turn → plan → stream_generate → commit`) |

## 2. Низа на настани

```mermaid
sequenceDiagram
    participant К as Клиент
    participant С as Сервер
    К->>С: POST /chat/stream
    С-->>К: sources (извори + session_id)
    loop додека моделот пишува
        С-->>К: token
    end
    alt commit открие протекување
        С-->>К: redact (заменска порака)
    end
    С-->>К: done
```

## 3. Видови настани

| `type` | Содржина | Забелешка |
|---|---|---|
| `sources` | извори + `session_id` | **прв**; клиентот може веднаш да ги прикаже изворите и да го зачува `session_id` |
| `token` | дел од текстот | повеќекратно |
| `redact` | `message` | клиентот го **отфрла** прикажаното и го заменува |
| `error` | порака за грешка | клиентот ја прикажува |
| `done` | крај | последен настан |

Формат на жицата: линија `data: <JSON>` проследена со празен ред.

```
data: {"type":"sources","sources":[...],"session_id":"<nonce>-<sig>"}

data: {"type":"token","token":"Упис"}

data: {"type":"done"}
```

## 4. Што ако одговорот е веќе познат

Кога `plan()` врати `Ready` (фиксна намера, кеш, нема информација), целиот текст се праќа како **еден** `token` настан, а потоа `done`. Клиентот не мора да знае дека нема стриминг.

## 5. Зошто постои `redact`

При стриминг, токените се праќаат **пред** одговорот да може да се провери во целина. Ако `commit` подоцна открие дека одговорот го открива системскиот prompt, серверот праќа `redact`, а виџетот ја брише прикажаната порака и ја заменува.

{% hint style="info" %}
Тоа е ценa за подобрата одзивност: проверка по испорака, наместо пред неа. Затоа `/chat` е посигурен кога ви треба целосна проверка пред приказ.
{% endhint %}

## 6. Клиент (JavaScript)

```js
const res = await fetch("https://<хост>/chat/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: "Колку чини упис?", session_id })
});
const reader = res.body.getReader();
const dec = new TextDecoder();
let buf = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buf += dec.decode(value, { stream: true });
  const parts = buf.split("\n\n");
  buf = parts.pop();
  for (const p of parts) {
    const ev = JSON.parse(p.replace(/^data: /, ""));
    if (ev.type === "token") render(ev.token);
    if (ev.type === "redact") replaceAll(ev.message);
  }
}
```

{% hint style="warning" %}
Примерот е илустративен. Имињата на полињата (`question`, `session_id`) проверете ги со реалната шема.
{% endhint %}

## 7. Nginx и стриминг

За да стигаат настаните до клиентот веднаш, reverse proxy-то мора да има **исклучено баферирање** и доволно долг `proxy_read_timeout`. Видете [Продукција, Docker и Nginx](../../deplojment/produkcija-docker-nginx.md).

## 8. Грешки

Исти како кај [POST /chat](chat.md). Грешките пред почетокот на потокот (`401/403/413/422/429`) се враќаат како обичен HTTP одговор, а не како SSE настан.
