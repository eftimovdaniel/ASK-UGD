---
description: "OCR за скенирани PDF документи (Tesseract), кеш на резултатите и карантин за документи со лични податоци"
---

# OCR и карантин на документи

[← Назад на Внес на документација](vnes-na-dokumentacija.md)

Многу документи на УГД се скенирани: тие се слика на страница, без текстуален слој. Библиотеката `PyMuPDF` од таква страница не може да извлече текст, па без OCR (оптичко препознавање на знаци) тие документи би биле невидливи за асистентот, иако можеби содржат токму одговорот што го бара студентот. Затоа внесувањето има OCR чекор со Tesseract. Кодот е во `ingestion/ocr.py`, а помошните функции (кеш, чистење, карантин) во `ingestion/ocr_ops.py`.

Втората половина на оваа страница е за нешто поразлично, но блиско: карантин за документи што содржат лични податоци, како списоци на студенти и одлуки со имиња. Асистентот е јавен, па такви документи не смеат автоматски да влезат во базата.

За секој дел подолу важи ист распоред: што прави, кодот, зошто е така и како може да се смени. Сите поставки се полиња во `Settings` во `config.py` и се менуваат со променлива на околината со истото име напишано со големи букви (на пример `OCR_DPI`).

{% hint style="info" %}
OCR е вклучен по default (`use_ocr = true`). Тој работи само при внесување на документите, не при одговарање на прашања, па не е дел од API сликата и не го забавува асистентот.
{% endhint %}

## 1. Кога се користи OCR

### Што прави

Одлуката се носи за секоја страница одделно, во `pdf_loader._extract`. Една PDF датотека може да има и дигитални и скенирани страници, па не се одлучува за целиот документ одеднаш. За секоја страница прво се чита дигиталниот текст, па се одлучува дали е потребен и OCR.

```mermaid
flowchart TD
    P["Страница од PDF"] --> T["get_text: дигитален текст"]
    T --> C{"treba_ocr: малку текст или голема слика?"}
    C -- "не" --> D["Се користи дигиталниот текст"]
    C -- "да" --> O["ocr_page"]
    O --> Q{"доверба ≥ 60?"}
    Q -- "да, има дигитален текст" --> M["дигитален текст + OCR (мешана страница)"]
    Q -- "да, нема дигитален текст" --> S["само OCR (чист скен)"]
    Q -- "не, но има текст" --> F["се бележи во ocr_failed.txt"]
```

### Код

Условот за OCR е во `ocr_ops.py`. Една страница се праќа на OCR ако има премалку дигитален текст или ако е голем дел од неа покриен со слика:

```python
def treba_ocr(surov_tekst: str, coverage: float) -> bool:
    if not settings.use_ocr:
        return False
    if len(surov_tekst.strip()) < settings.ocr_min_chars:
        return True
    return coverage >= settings.ocr_image_min_coverage
```

Покриеноста на сликата се мери како збир од површините на сите вметнати слики поделен со површината на страницата, најмногу 1.0:

```python
def page_image_coverage(page) -> float:
    rect = page.rect
    page_area = abs(rect.width * rect.height) or 1.0
    images = page.get_images(full=True)
    if not images:
        return 0.0
    pokrito = 0.0
    for info in page.get_image_info():
        bbox = info.get("bbox")
        if not bbox:
            continue
        x0, y0, x1, y1 = bbox
        pokrito += abs((x1 - x0) * (y1 - y0))
    return min(1.0, pokrito / page_area)
```

Што се случува со резултатот од OCR е во `_extract`:

```python
ocr_tekst, doverba = ocr_page(page)
if ocr_tekst.strip() and doverba >= settings.ocr_min_confidence:
    # мешана страница: задржи дигитален текст + OCR; чист скен: само OCR
    if len(surov.strip()) >= settings.ocr_min_chars:
        surov = f"{surov.strip()}\n\n{ocr_tekst.strip()}"
    else:
        surov = ocr_tekst
elif ocr_tekst.strip():
    zabelezi_neuspeh(name, page_no + 1, doverba)
    if len(surov.strip()) < settings.ocr_min_chars:
        surov = ""
```

### Зошто е така

Две ситуации се покриени. Чистиот скен нема дигитален текст (под `ocr_min_chars = 20` знаци), па целата страница е слика. Мешаната страница има дигитален текст, но и голема слика (`ocr_image_min_coverage = 0.25`, т.е. најмалку четвртина од страницата), на пример печат, потпис или вметната табела што е слика. Кај мешаните страници се задржува дигиталниот текст и му се додава текстот од OCR, за да не се загуби ниту едното.

Доверба под 60 значи дека Tesseract не е сигурен во прочитаното. Тогаш OCR текстот не се користи, а страницата се бележи за рачна проверка. Ако страницата немала дигитален текст, таа се прескокнува, наместо да се внесе погрешен текст: подобро е да нема податок отколку погрешен износ или рок. Ако OCR воопшто не врати текст, ништо не се бележи.

### Како да се смени

Прагот за „малку текст“ е `OCR_MIN_CHARS` (20), прагот за мешана страница е `OCR_IMAGE_MIN_COVERAGE` (0.25), а минималната доверба е `OCR_MIN_CONFIDENCE` (60). Целиот OCR се исклучува со `USE_OCR=false`, но тогаш скенираните документи нема да се внесат. Лимитот на големина на датотека (`MAX_FILE_BYTES`) и бројот на страници (`MAX_PAGES`) се константи во `pdf_loader.py`.

## 2. Како работи OCR на една страница

### Што прави

Самото читање има повеќе чекори, од кои секој решава конкретен проблем што се јавува со реални скенови. Редоследот е: рендер на страницата во слика, ротирање ако е свртена, поделба на листови ако има два на една слика, подготовка на сликата (чистење, исправање), читање со Tesseract, втор обид ако резултатот е слаб, и на крајот чистење на текстот.

### Рендер и кеш

Страницата прво се претвора во слика со зададена резолуција. Малите страници (помалку од 500 точки на пократката страна) одат веднаш на повисока резолуција, а потоа се проверува кешот пред да се почне со читање:

```python
def _dpi_za_strana(page) -> int:
    dpi = int(settings.ocr_dpi)
    try:
        w, h = float(page.rect.width), float(page.rect.height)
        if min(w, h) < 500:
            dpi = max(dpi, int(settings.ocr_dpi_retry))
    except Exception:
        pass
    return dpi

def ocr_page(page) -> tuple[str, float]:
    dpi = _dpi_za_strana(page)
    psm = int(settings.ocr_psm)
    pix = page.get_pixmap(dpi=dpi)
    png = pix.tobytes("png")
    otpecatok = _kes_kluc(png, dpi, psm)
    kes = citaj_kes(otpecatok)
    if kes is not None:
        return kes
    img = Image.open(io.BytesIO(png))
    tekst, doverba = ocr_slika(img, psm=psm)
    ...
```

### Главната функција

`ocr_slika` ги врзува чекорите. Прво го ротира листот ако е свртен, потоа го дели на листови ако има два, па за секој лист прави подготовка и читање. Ако резултатот е слаб, се обидува уште еднаш со друг режим на читање:

```python
def ocr_slika(img, psm: int | None = None) -> tuple[str, float]:
    if settings.ocr_auto_rotate:
        img = _auto_rotate(img)
    listovi = _listovi(img) if settings.ocr_split_pages else [img]
    delovi, doverbi = [], []
    for eden in listovi:
        tekst, doverba = _ocr_eden_list(eden, psm=psm)
        if settings.ocr_retry_on_low_confidence and (
            not tekst.strip() or doverba < settings.ocr_min_confidence
        ):
            alt_psm = int(settings.ocr_psm_retry)
            primaren = int(psm if psm is not None else settings.ocr_psm)
            if alt_psm != primaren:
                t2, d2 = _ocr_eden_list(eden, psm=alt_psm)
                if (d2 > doverba) or (not tekst.strip() and t2.strip()):
                    tekst, doverba = t2, d2
        if tekst.strip():
            delovi.append(tekst)
            doverbi.append(doverba)
    if not delovi:
        return "", 0.0
    tekst = clean_ocr_text("\n\n".join(delovi))
    return tekst, sum(doverbi) / len(doverbi)
```

### Ротација

Некои скенови се свртени на страна или наопаку. Tesseract може да ја препознае ориентацијата, и ако е сигурен (доверба над нула), сликата се врти за 90, 180 или 270 степени:

```python
def _auto_rotate(img):
    try:
        osd = pytesseract.image_to_osd(img, output_type=pytesseract.Output.DICT)
        if float(osd.get("orientation_conf", 0)) <= 0:
            return img                       # не е сигурен: не ја допирај
        agol = int(osd.get("rotate", 0)) % 360
        if agol:
            img = img.rotate(-agol, expand=True)
    except Exception as greska:
        logger.debug("OCR ја прескокна ротацијата: %s", greska)
    return img
```

Секогаш кога нешто не е сигурно или падне, функцијата ја враќа оригиналната слика. Така помошен чекор што не успеал никогаш не го уништува целиот резултат.

### Поделба на листови

Понекогаш еден скен содржи два листа, на пример две страни од правилник фотографирани заедно. Функцијата `_listovi` бара правоаголни контури на хартија. Ако најде еден или два листа, секој го исправа (како да е фотографиран отпред) и ги чита одделно:

```python
zamaten = cv2.GaussianBlur(arr, (5, 5), 0)
rab = cv2.Canny(zamaten, 50, 150)
rab = cv2.dilate(rab, np.ones((5, 5), np.uint8), iterations=1)
konturi, _ = cv2.findContours(rab, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
for kontura in konturi:
    pov = cv2.contourArea(kontura)
    if pov < povrsina * 0.12:            # премалку за да е лист
        continue
    pribl = cv2.approxPolyDP(kontura, 0.02 * cv2.arcLength(kontura, True), True)
    if len(pribl) != 4:                   // мора да има 4 агли
        continue
    ...
```

(Погоре во коментарот е напишано `//` наместо `#` само за да се појасни; во кодот е `#`.) Во неколку случаи функцијата не дели ништо и ја враќа целата слика: кога не е пронајден лист, кога листот зафаќа над 92% од сликата (значи е обичен скен, нема што да се сече), и кога двата најголеми правоаголници се преклопуваат повеќе од 35% (најверојатно е ист лист). Така нормалните скенови не се допираат.

### Подготовка на сликата

Пред читање, сликата се подготвува за Tesseract да има полесна работа. Редоследот е: во сива боја, отстранување на ситен шум, исправање на мал наклон, зголемување ако е премала и подобрување на контрастот:

```python
def _preprocess(img):
    arr = np.array(img.convert("L"))
    arr = cv2.fastNlMeansDenoising(arr, None, 10, 7, 21)     # шум
    arr = _ispravi_agol(arr)                                  # мал наклон
    arr = _zgolemi_ako_malo(arr)                              # премала слика
    clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
    arr = clahe.apply(arr)                                    # контраст
    if settings.ocr_adaptive_threshold:
        arr = cv2.adaptiveThreshold(arr, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                                    cv2.THRESH_BINARY, 31, 11)  # црно-бело
    return Image.fromarray(arr)
```

Секој од тие чекори е во свој `try/catch` блок, па грешка во еден не го прекинува другиот. Исправањето на наклонот се применува само ако наклонот е меѓу 0,4 и 12 степени: помал е премалечок за да се коригира, а поголем најверојатно е грешка во мерењето. Зголемувањето се прави само ако пократката страна е под `ocr_upscale_min_side = 1400` пиксели. Адаптивниот праг ја претвора сликата во црно-бела, но по локални региони, што помага кај сив или избледен текст и нерамномерно осветлување.

### Читање

Tesseract го чита текстот и за секој збор враќа доверба. Функцијата `_procitaj` ги групира зборовите по редови (блок, параграф, ред), ги спојува и пресметува средна доверба:

```python
data = pytesseract.image_to_data(img, lang=settings.ocr_lang,
                                 config=_tess_config(psm),
                                 output_type=pytesseract.Output.DICT)
linii = {}
for i, zbor in enumerate(data["text"]):
    ocena = float(data["conf"][i])
    if not zbor.strip() or ocena < 0:        # празни зборови и доверба -1
        continue
    kluc = (data["block_num"][i], data["par_num"][i], data["line_num"][i])
    linii.setdefault(kluc, []).append((zbor, ocena))
```

Конфигурацијата за Tesseract се состои од два параметри, `--oem` (мотор) и `--psm` (начин на читање):

```python
def _tess_config(psm=None) -> str:
    psm = settings.ocr_psm if psm is None else psm
    return f"--oem {int(settings.ocr_oem)} --psm {int(psm)}"
```

`psm 6` значи „еден блок текст“ и е првиот избор, а `psm 4` значи „колони“. Затоа вториот обид со `psm 4` е корисен кај табели и документи со колони. Јазикот е `mkd+eng`, македонски и англиски заедно, бидејќи документите често мешаат македонски текст со англиски термини и кратенки.

### Втор обид со поголема резолуција

Ако резултатот сè уште е слаб по сите обиди, `ocr_page` ја рендерира страницата одново со `ocr_dpi_retry = 400` (наместо 300) и го зема подобриот резултат:

```python
if (settings.ocr_retry_on_low_confidence
        and dpi < int(settings.ocr_dpi_retry)
        and (not tekst.strip() or doverba < settings.ocr_min_confidence)):
    dpi2 = int(settings.ocr_dpi_retry)
    ...
    if (doverba2 > doverba) or (not tekst.strip() and tekst2.strip()):
        tekst, doverba = tekst2, doverba2
```

### Чистење на излезот

Tesseract често врати шум: печати, лога и редови со симболи. Функцијата `clean_ocr_text` го отстранува тоа. Брише празни редови, ги собира повеќекратните празни места, ги отстранува редовите што личат на логото или грбот, кусите редови со симболи и броеви, и редовите во кои буквите се помалку од 35% а редот е краток:

```python
if _OCR_NOISE_LINE.match(t):               # заглавие, лого, печат
    continue
if len(t) <= 6 and _GARBAGE_LINE.match(t): # прекраток и шум
    continue
bukvi = sum(ch.isalpha() for ch in t)
if bukvi and (bukvi / max(len(t), 1)) < 0.35 and len(t) < 40:
    continue                                # премалку букви
```

### Зошто е така

Секој чекор постои бидејќи реалните скенови се нечисти: свртени, накривени, со слаб контраст, со два листа на една слика. Идејата е секој чекор да е безопасен ако не помогне (враќа оригинал при грешка), а целиот процес да е постепен: најпрво најевтиното (еден обид со `psm 6`), па поскапо (`psm 4`), па најскапо (повисока резолуција). Затоа кај добар скен читањето е брзо, а напорот се троши само каде што е потребно.

### Како да се смени

| Поставка | Стандардно | Што контролира |
| --- | --- | --- |
| `ocr_dpi` | 300 | резолуција на рендерот |
| `ocr_dpi_retry` | 400 | резолуција на вториот обид |
| `ocr_lang` | `mkd+eng` | јазици на Tesseract |
| `ocr_oem` | 3 | мотор на Tesseract |
| `ocr_psm` / `ocr_psm_retry` | 6 / 4 | начин на читање (блок / колони) |
| `ocr_auto_rotate` | true | автоматска ротација |
| `ocr_split_pages` | true | поделба на листови |
| `ocr_preprocess` | true | чистење на сликата |
| `ocr_adaptive_threshold` | true | црно-бело по региони |
| `ocr_upscale_min_side` | 1400 | зголемување на премала слика |
| `ocr_retry_on_low_confidence` | true | втор обид при слаб резултат |

Ако нешто се чита лошо, најчесто помага да се провери дали е вклучена предобработката и дали вториот обид е дозволен. Шумот што се појавува на секој документ (на пример нов печат) се додава во `_OCR_NOISE_LINE` во `ocr_ops.py`.

## 3. Кеш на OCR

### Што прави

OCR е бавен, особено кај долги документи, па секој резултат се зачувува на диск. Следниот пат кога ќе се појави иста слика со иста конфигурација, резултатот се чита од кешот наместо да се чита одново. Тоа е важно кога внесувањето се повторува (на пример по промена во некој друг документ): не мора да се чита повторно сè.

### Код

Клучот на кешот е хеш од сликата заедно со конфигурацијата:

```python
def _kes_kluc(png: bytes, dpi: int, psm: int) -> str:
    extra = f"{settings.ocr_lang}|oem{settings.ocr_oem}|psm{psm}|thr{int(settings.ocr_adaptive_threshold)}"
    return page_fingerprint(png + extra.encode(), dpi, settings.ocr_lang)

def page_fingerprint(pixmap_bytes: bytes, dpi: int, lang: str) -> str:
    h = hashlib.sha256()
    h.update(str(dpi).encode())
    h.update(lang.encode())
    h.update(pixmap_bytes)
    return h.hexdigest()
```

Резултатот се запишува во два фајла со исто име: `.json` (текст, доверба и мета-податоци) и `.txt` (само текстот, за лесно читање):

```python
def zapisi_kes(otpecatok, tekst, doverba, meta=None) -> None:
    zapis = {"text": tekst, "confidence": doverba, "meta": meta or {}}
    f = cache_dir() / f"{otpecatok}.json"
    f.write_text(json.dumps(zapis, ensure_ascii=False, indent=2), encoding="utf-8")
    (cache_dir() / f"{otpecatok}.txt").write_text(tekst, encoding="utf-8")
```

### Каде се чува

| Што | Каде | Поставка |
| --- | --- | --- |
| Кеш на резултати (`.json` и `.txt`) | `data/ocr/cache/` | `ocr_cache_dir` |
| Страници со слаба доверба | `data/ocr/ocr_failed.txt` | `ocr_failed_log` |
| Документи за рачен преглед | `data/ocr/za_pregled/` | `ocr_review_dir` |

Патеките се релативни на папката `backend/`, освен ако се зададени како апсолутни. Формат на записот во `ocr_failed.txt` е едно парче по ред, со табулатори: име на документ, број на страница и доверба, на пример `документ.pdf	str.3	doverba=41`.

### Зошто е така

Клучот ја вклучува конфигурацијата (јазик, `oem`, `psm`, праг, DPI), па ако се смени некоја од нив, добиениот резултат не се меша со стариот. Кешираат само резултати што имаат текст, празен резултат не се чува, за да може подоцна да се обиде повторно.

Едно ограничување вреди да се знае: во клучот не се вклучени `ocr_preprocess` и `ocr_upscale_min_side`. Ако се смени една од нив, кешот може да врати резултат направен со старата поставка. Затоа, по такви промени, најбезбедно е да се избрише папката `data/ocr/cache/`.

### Како да се смени

Папката за кеш се менува со `OCR_CACHE_DIR`. Кешот можете слободно да го бришете, само ќе биде побавно следното внесување. `ocr_failed.txt` е листа за рачна проверка, а датотеката само расте, па повремено прегледајте ја и избришете ја кога ќе завршите.

## 4. Карантин на лични податоци

### Што прави

Некои документи не смеат автоматски да влезат во јавна база. Тоа се, на пример, одлуки со имиња на студенти (партиципација), списоци на студенти и ранг-листи. Асистентот е јавен: ако таков документ влезе во Qdrant, неговите податоци би можеле да се појават во одговор на туѓо прашање. Затоа, пред запишување, секој документ се проверува, и ако личи на таков, не се внесува, туку се става во карантин за рачен преглед.

### Код

Проверката е во `treba_pregled`. Се вклучува со `ocr_quarantine_pii = true` и се заснова на две работи: името на датотеката и содржината:

```python
_QUARANTINE_NAME = re.compile(
    r"(odluka|одлука).{0,40}(particip|партицип)|"
    r"(список|списокот).{0,30}(студент|студенти)|"
    r"rang.?lista|ранг.?лист",
    re.IGNORECASE,
)
_PII_NAME_LINE = re.compile(
    r"(?m)^\s*\d+[.)]?\s*[А-ЯA-ZЀ-Џ][а-яa-zѐ-џ]+\s+[А-ЯA-ZЀ-Џ][а-яa-zѐ-џ]+"
)

def treba_pregled(izvor: str, tekst: str) -> bool:
    if not settings.ocr_quarantine_pii:
        return False
    ime = Path(izvor).name
    if _QUARANTINE_NAME.search(ime) or _QUARANTINE_NAME.search(izvor):
        return True
    pogodak = len(_PII_NAME_LINE.findall(tekst[:8000]))
    return pogodak >= 8
```

Првата проверка гледа во името. Втората гледа во содржината, во првите 8000 знаци: ако има најмалку 8 реда што личат на „број. Име Презиме“, документот се смета за список. Пробано со вистинските изрази:

| Пример | Резултат |
| --- | --- |
| `Одлука за партиципација 2024.pdf` | карантин |
| `Список на студенти.pdf` | карантин |
| `rang_lista_2023.pdf` | карантин |
| `Правилник за студирање.pdf` | нормално |
| `Ценовник.pdf` | нормално |
| 9 реда од типот „1. Петар Петровски“ | карантин (9 совпаѓања) |
| „1. Членот на правилникот“ и „2. Рокот за упис“ | нормално (0 совпаѓања) |

Кога документот ќе се најде во карантин, се запишува во посебна папка, заедно со мала датотека со податоци за него:

```python
def zapisi_za_pregled(izvor: str, tekst: str, meta: dict | None = None) -> Path:
    safe = re.sub(r"[^\w.\-]+", "_", izvor, flags=re.UNICODE)[:180]
    dest = review_dir() / f"{safe}.txt"
    info = review_dir() / f"{safe}.meta.json"
    dest.write_text(tekst, encoding="utf-8")
    payload = {"source": izvor, "chars": len(tekst), **(meta or {})}
    info.write_text(json.dumps(payload, ensure_ascii=False, indent=2), encoding="utf-8")
    logger.warning("Карантин (лични податоци): '%s' → %s", izvor, dest)
    return dest
```

Во `run_ingestion.py`, проверката се повикува на сите места каде што текст влегува во базата: за локалните PDF датотеки, за веб-страниците и за документите од Document API. На крајот од внесувањето се печати колку извори се во карантин.

### Зошто е така

Карантинот е мерка за приватност. Асистентот е јавен, па лични податоци од документите не смеат да стигнат до одговорите. Намерно е построг отколку потребно: подобро е еден безопасен список да чека рачен преглед отколку да се изложи име на студент. Ако документот е безопасен, може рачно да се внесе после прегледот.

Проверката е по име и по содржина затоа што се надополнуваат. Името фаќа очигледни случаи без да се чита текстот, а содржината фаќа документи со невин наслов, но со список внатре. Граница од 8 реда е компромис: еден-два реда со имиња (на пример потпис на две лица) не се список, а осум и повеќе речиси сигурно е.

### Како да се смени

Карантинот се исклучува со `OCR_QUARANTINE_PII=false` (не се препорачува за јавен асистент). Нови имиња на датотеки што треба да се карантинираат се додаваат во `_QUARANTINE_NAME`, а прагот од 8 реда е бројка во `treba_pregled`. Папката е `OCR_REVIEW_DIR`. По рачен преглед, ако документот е безбеден, внесете го рачно, а ако не, оставете го надвор.

{% hint style="warning" %}
Карантинот е автоматска заштита, не гаранција. Не фаќа документ со лични податоци што нема карактеристично име и не изгледа како нумерирана листа. Документите што доаѓаат од надворешни извори е добро да се прегледаат пред да се внесат.
{% endhint %}

## 5. Ограничувања

OCR не е совршен, и затоа важно е да се знае каде се границите:

| Ограничување | Мерка |
| --- | --- |
| OCR греши кај бројки, а точноста на износите е критична | прегледајте ги важните документи (ценовници, тарифи) рачно |
| Слаб скен (доверба под 60) | страницата се бележи во `ocr_failed.txt`; потребен е подобар скен или рачно препишување |
| Бавно | резултатот се кешира, па е еднократно по документ |
| Системска зависност | потребен е `tesseract` со јазичните пакети `mkd` и `eng` |
| Кешот не ги следи `ocr_preprocess` и `ocr_upscale_min_side` | по промена на нив, избришете `data/ocr/cache/` |

Зависностите `pytesseract`, `opencv-python-headless` и `Pillow` се во `requirements.txt`, не во `requirements-api.txt`, бидејќи OCR е дел од внесувањето, не од API. Самата програма Tesseract не се инсталира со `pip`, туку како системски пакет (на пример на Debian/Ubuntu `tesseract-ocr`, заедно со јазичните податоци за македонски и англиски). Ако Tesseract или некој јазик недостасува, OCR на страницата пропаѓа, во логот се појавува предупредување „OCR пропадна“ и страницата се третира како да нема текст.

Следно: [Веб-извори и Document API](web-izvori.md).