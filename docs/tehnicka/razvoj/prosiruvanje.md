# Водич за проширување

Рецепти за најчестите измени. Кодот е **скелет** изведен од опишаната архитектура, не копија од вашиот репозиториум.

{% hint style="info" %}
Принцип од архитектурата: надворешните зависности се зад чисти граници, па повеќето измени се **додавање функција**, не преработка.
{% endhint %}

> Поврзани: Развој, преглед · Внесување и освежување · Тестирање

### 1. Нов тип извор (на пример DOCX или HTML)

Потребна е само нова **влезна функција** што враќа чист текст. Останатото (`chunk_document`, векторизација, замена по извор) се користи без измена.

```python
# Скелет: docx_loader.py
from docx import Document   # python-docx

def load_docx(path) -> str:
    doc = Document(path)
    parts = [p.text for p in doc.paragraphs if p.text.strip()]
    return clean_text("\n\n".join(parts))   # повторно користи clean_text
```

1. Напишете `load_<формат>(…) -> str` и фрлете исклучок сличен на `PdfError` за грешки.
2. Повикајте `clean_text` (отстранува невидливи знаци).
3. Ако форматот има табели, напишете екстрактор што враќа `TableBlock[]`.
4. Додајте го во `run_ingestion.py`.
5. Внесете, па проверете (страницата „Внесување и освежување“).

Слика 3 од трудот прикажува влез DOCX и HTML. Проверете што е веќе имплементирано.

### 2. OCR за скенирани PDF

Сега `_extract` фрла `PdfError` ако нема текст. Опција: пред грешката обидете OCR.

```python
import fitz, pytesseract
from PIL import Image
import io

def ocr_page(page) -> str:
    pix = page.get_pixmap(dpi=200)
    img = Image.open(io.BytesIO(pix.tobytes("png")))
    return pytesseract.image_to_string(img, lang="mkd+eng")
```

OCR греши кај бројки, а точноста на износите е критична. Проверувајте рачно по секое OCR-внесување.

### 3. Нов вид документ со своја структура

Ако документот нема „Член N“, а има „Глава“ или „Точка“:

1. Додајте регуларен израз (на пример `SECTION_RE`) во `chunker.py`.
2. Додајте `_chunk_by_sections(text)` по примерот на `_chunk_by_articles`.
3. Проширете ја одлуката во `chunk_document` (праг и приоритет).
4. Напишете тест.

### 4. Замена на LLM доставувач

Само конфигурација:

| Што | Каде |
|---|---|
| Адреса на доставувачот | base URL во `.env` |
| Клуч | API клуч во `.env` |
| Модел | `llm_model` |
| Специфични опции | `llm_extra()` (на пример `reasoning_effort=low` за gpt-oss) |

Проверка по замена: `eval/run_eval.py` (пребарувањето не се менува) и 20 рачни прашања, бидејќи стилот и јазикот на одговорот се менуваат.

### 5. Нов јазик

1. `detect_language`: ако јазикот се меша со друг, додајте правила (како за македонска латиница).
2. `_INJECTION_RE`: додајте инјекциски фрази на тој јазик (сега македонски и англиски).
3. `_e_obid_izvlekuvanje`, `_e_pozdrav`, `_e_avtorstvo`: додајте фрази.
4. `no_info_msg`, одбивање, поздрав, авторство: преведете ги пораките.
5. Превод на прашање во `retrieve`: потврдете дека го поддржува јазикот.

### 6. Нова фиксна намера

```python
def fiksna_namera(surovo, ocisteno):
    if _e_obid_izvlekuvanje(surovo): return _odbieno_msg(surovo)
    if _e_avtorstvo(surovo):         return _avtor_msg(surovo)
    if _e_pozdrav(ocisteno):         return _pozdrav_msg(ocisteno)
    if _e_blagodarnost(ocisteno):    return _blagodarnost_msg(ocisteno)   # ново
    return None
```

Најевтин начин да се скратат повторливи прашања: нема пребарување, нема повик кон моделот.

### 7. Филтри по циклус, факултет, насока

1. При внесување, извлечете `cycle`, `faculty`, `program` од патеката и ставете ги во payload.
2. Креирајте payload индекси:

```python
client.create_payload_index(ime, field_name="faculty",
                            field_schema=models.PayloadSchemaType.KEYWORD)
```

3. Додајте `query_filter` во `query_points` во `search`:

```python
from qdrant_client import models
flt = models.Filter(must=[models.FieldCondition(
    key="faculty", match=models.MatchValue(value="Факултет за информатика"))])
# query_points(..., query_filter=flt)
```

4. Одредете од каде доаѓа филтерот (избор во виџетот или препознавање од прашањето).

Ризик: премногу строг филтер дава празен резултат. Задржете резервен пат без филтер.

### 8. Промена на embedding модел

{% hint style="danger" %}
Нов модел значи нови вектори. Постоечката колекција **не е** компатибилна.
{% endhint %}

1. Нова колекција (`qdrant_collection` = `askugd_v2`) со новата димензија (`dense_dim`).
2. Прилагодете ги префиксите (`_PASSAGE_PREFIX`, `_QUERY_PREFIX`) според моделот.
3. Внесете сè повторно.
4. Пуштете `eval/run_eval.py` на двете колекции и споредете.
5. Префрлете го `qdrant_collection`, а старата задржете ја за враќање.

### 9. Нов ендпоинт

```python
@app.get("/version")
async def version() -> dict:
    return {"version": "…"}
```

Ако е чувствителен, заштитете го како `/metrics`: клуч, и `403` кога клучот не е конфигуриран.

### 10. Прилагодување на прагови

| Што | Ефект при зголемување |
|---|---|
| Праг на реранкирање | попрецизно, повеќе „нема информација“ |
| `top_k` | повеќе контекст, поскапо, повеќе шум |
| `MAX_WORDS`, `PARAGRAPH_TARGET` | поголеми делови, помалку точност |
| `OVERLAP_RATIO` | повеќе преклопување, поголема база |
| `TABLE_MAX_WORDS` | поголеми табели, помалку точно совпаѓање |
| `temperature` | повеќе слобода, повеќе ризик од измислување |
| TTL на кеш | постар одговор, повеќе погодоци |

Секоја промена мерете ја со `eval/run_eval.py` пред и после.
