# Модели на податоци

Сите структури што течат низ системот, од документ до SSE настан. Вредностите се од кодот (`app/models/schemas.py`, `app/core/pipeline.py`, `ingestion/`).

> Поврзани: Развој, преглед · Qdrant колекција · API, Конвенции

### 1. Преглед на текот

```mermaid
flowchart LR
    A["PDF"] --> B["TableBlock / текст"]
    B --> C["Chunk"]
    C --> D["Qdrant точка"]
    D --> E["резултат од search"]
    E --> F["NeedGenerate"]
    F --> G["Committed"]
    G --> H["SSE настани"]
```

### 2. `TableBlock` (излез на извлекувањето на табели)

```python
TableBlock(
    text="[Тарифник, стр. 3–4]\nРед. бр.: 1 | Опис на услугата: Упис на семестар | Шифра: 723019 | Износ: 500\n…",
    section="Тарифник",
    page_start=3,
    page_end=4,
    n_rows=30,
    columns=["Ред. бр.", "Опис на услугата", "Шифра", "Износ"],
    metadata={"extraction_method": "pdfplumber", "source": "tarifnik.pdf"},
)
```

| Поле | Тип | Значење |
|---|---|---|
| `text` | `str` | прва линија е наслов `[секција, стр. X–Y]`, потоа по еден ред по линија |
| `section` | `str` | секција над табелата |
| `page_start`, `page_end` | `int` | распон на страници (различни кај табели преку страници) |
| `n_rows` | `int` | број на податочни редови |
| `columns` | `list[str]` | имиња на колони |
| `metadata` | `dict` | `extraction_method`, `source` |

### 3. `Chunk` (излез на поделбата)

```python
Chunk(text, {"article_no": "Член 12", "part": 0, …})
```

| Метаподаток | Кога | Пример |
|---|---|---|
| `article_no` | правилник | `"Член 12"` |
| `part` | делови на предолг член | `0, 1, 2` |
| `section` | слободен текст | `"дел 3"` |
| извор, наслов, `url`, јазик | секогаш | `tarifnik.pdf`, `lang="mk"` |
| стратегија | секогаш | членови, пасуси, табела |
| број на зборови | секогаш | `812` |
| вид на содржина | секогаш | проза или табела |
| колони, страници | табели | `columns`, `page_start`, `page_end` |

### 4. Qdrant точка

| Поле | Тип | Опис |
|---|---|---|
| `id` | `string` | SHA-256 од содржината, форматиран како UUID |
| `dense` | `vector[1024]` | e5, COSINE |
| `bm25` | sparse vector | `indices` и `values` |
| `text` | `text` | оригинален текст на делот |
| `source` | метаподаток | документ од кој потекнува (**индексиран**) |
| `title` | метаподаток | наслов |
| `url`, `doc_type`, `lang` | метаподатоци | врска за приказ; `pdf` или `web`; јазик |
| `article_no`, `section`, `part` | метаподатоци | член, дел од документ, број на дел |
| `content_type`, `strategy` | метаподатоци | `prose` или `table`; `article`, `paragraph`, `table` |
| табели | метаподатоци | `columns`, `page_start`, `page_end`, `table_index`, `n_parts`, `n_rows`, `extraction_method` |
| `chunk_index`, `word_count`, `ingested_at` | метаподатоци | позиција, број на зборови, време |

{% hint style="info" %}
Кодот запишува `payload={"text": tekst, **metas[i]}`. Слика 2 од трудот ги именува полињата `tekst`, `naslov`, `stranici`; во кодот имињата се `text`, `title`, `page_start`/`page_end`.
{% endhint %}

### 5. Резултат од `search`

```python
{"id": "3f2c…", "text": "…", "score": 0.0323, "payload": {"source": "tarifnik.pdf", "title": "Тарифник", …}}
```

Оценката е **RRF**, мал број, не косинус. После реранкирање оценката е **0 до 1** (сигмоида).

### 6. Состојба на едно прашање (`Turn`)

| Поле | Опис |
|---|---|
| `surovo` | **суров** текст на прашањето (за детекција на извлекување) |
| `prashanje` | исчистено прашање |
| `session_id` | потпишан идентификатор |
| `istorija` | листа `{"role": "user" или "assistant", "content": "…"}` |
| `kluc_kes` | нормализиран клуч за кеш, или `None` ако не е кешабилно |

`Turn`, `Ready`, `NeedGenerate` и `Committed` се `dataclass`. `kluc_kes` е `None` кога сесијата **има историја** (истото прашање е различно во контекст), па тој потез не се кешира; `Ready.cacheable` е по default `False`.

### 7. Резултат на `plan`

```python
Ready(answer="…", sources=[], cacheable=False)        # познат одговор
NeedGenerate(parchinja=[…], sources=[…])              # треба модел
```

### 8. Резултат на `commit`

```python
Committed(answer="…чист…", sources=[…], scrubbed=False)
```

`scrubbed=True` значи дека одговорот е заменет со одбивање (протекување), а `sources=[]`.

### 9. Запис во кеш

```text
клуч:     "колку чини упис на семестар?"            # normalize_key
вредност: (време_на_запис, (одговор, извори))
```

### 10. SSE настани

| `type` | Поле | Тип |
|---|---|---|
| `sources` | `sources` | `list` (наслов, url, …) |
| `sources` | `session_id` | `string` |
| `token` | `token` | `string` |
| `redact` | `message` | `string` |
| `error` | `message` | `string` (општа порака или „Сервисот е привремено преоптоварен“) |
| `done` | | |

Редослед: `sources` → `token`* → (`redact`)? → `done`.

### 11. Идентификатор на сесија

```text
<nonce>-<sig>
nonce = secrets.token_urlsafe(16)        # ~22 знаци, може да содржи „-“ и „_“
sig   = HMAC-SHA256(secret, nonce).hexdigest()[:16]
```

### 12. Состојба на ограничувачот

| Реализација | Структура | Клуч |
|---|---|---|
| Во меморија | `dict[str, deque[float]]` (времиња на барања) | `ip:<адреса>`, `s:<сесија>` |
| Redis | бројач со TTL | `rl:ip:<адреса>`, `rl:s:<сесија>` |

### 13. Историја на разговор

Листа пораки по `session_id`. Се додава во `commit` (прво `user`, потоа `assistant`) и се дава на `_build_messages`. Со `REDIS_URL` е споделена меѓу процеси.

Клуч `hist:<session_id>`. `history_ttl_seconds = 3600` (1 час), `history_max_turns = 6` (колку последни пораки се враќаат; се чуваат до `2 × 6`). Во меморија најмногу 5000 сесии (најстарите се бришат), чистење на секои 60 s. Секоја порака на LLM е скратена на `history_message_chars = 1200`.
