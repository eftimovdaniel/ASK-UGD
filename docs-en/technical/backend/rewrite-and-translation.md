---
description: >-
  How the question is prepared for searching: rewriting follow-up questions,
  transliteration and translation, with code, tested examples, and an important
  weakness in the search over the variants.
---

# Rewriting and translating the question

[← Back to The flow of a question](question-flow.md)

The documents are in Macedonian, in Cyrillic, and students write however comes to them: in Cyrillic, in Macedonian with Latin letters ("kolku cini upis"), in English, or as a short follow-up ("а за втор циклус?", "and for the second cycle?"). A question like "а за втор циклус?" makes no sense on its own, and the vector of "kolku cini upis" does not look much like the vector of "колку чини упис". For this reason, before searching, the question is prepared in two independent steps: first it is rewritten if it is a follow-up, then it is decided whether it needs a translation or a transliteration.

The picture shows the whole path. The two steps are separate: the first changes the "base" of the question, and the second adds to it (only if needed) a second variant. The bottom of the picture, where the search stops after the first variant, is explained in the section "Variants and early stop" and is the most important thing on this page.

The whole preparation is at the beginning of `retrieve`:

```python
def retrieve(prashanje: str, istorija: list[dict] | None = None) -> list[dict]:
    baranje = rewrite_query(prashanje, istorija or [])
    videni: dict[str, dict] = {}
    varijanti = _query_variants(baranje)
    ...
    oceni = reranker.rerank(baranje, [kand["text"] for kand in kandidati])
```

Two things are visible from these lines. The rewritten question (`baranje`) is used for searching **and for reranking**, but not for generation: the model that writes the answer receives the original question and the history. And the translation is only in the list of variants, not in `baranje`, so the reranker never sees the translation.

## Rewriting a follow-up question

When a student writes "а за втор циклус?" ("and for the second cycle?"), the search needs to know what it is about. One short LLM call turns the question into a self-contained sentence, using the previous messages.

The call is not made for every question. The condition is in `treba_rewrite`:

```python
_FOLLOWUP = re.compile(
    r"(?i)"
    r"^(а|па|и)\s+"
    r"|^(and|what about|how much is (that|it)|the same|same for)\b"
    r"|\b(тоа|ова|она|истиот|истата|истото|that|those)\b"
)

def treba_rewrite(prashanje: str, istorija: list[dict]) -> bool:
    if not settings.use_query_rewrite or not istorija:
        return False
    return bool(_FOLLOWUP.search((prashanje or "").strip()))
```

The Macedonian words in the expression are: "а", "па", "и" (and / so / and) at the beginning, and "тоа", "ова", "она", "истиот", "истата", "истото" (that, this, that one, the same, in the three genders).

Two conditions must be met at the same time: there has to be a history (so it is not the first question in the conversation) and the question has to look like a follow-up. Without a history there is nothing to follow up on, so the first question is never rewritten. This is why no call is paid for an ordinary "колку чини упис?" ("how much does enrolment cost?") after a greeting.

The sign `^` in front of "а / па / и" is deliberate. At the beginning of a sentence these words mean a follow-up ("а за втор циклус?"), but in the middle they are ordinary conjunctions ("упис и заверка", "enrolment and certification"). Tested:

| Question (with a history)                                 | Rewriting   |
| --------------------------------------------------------- | ----------- |
| А за втор циклус? (And for the second cycle?)             | yes         |
| И кога е рокот (And when is the deadline)                 | yes         |
| Колку чини ова? (How much does this cost?)                | yes (`ова`) |
| Што значи тоа за стипендија (What does that mean for a scholarship) | yes (`тоа`) |
| What about the second cycle                               | yes         |
| Упис и заверка кога се (Enrolment and certification, when are they) | no |
| Кога е рокот за упис (When is the enrolment deadline)     | no          |
| Колку чини упис на семестар? (How much does semester enrolment cost?) | no |

The pattern is a simple regular expression, not an understanding of the language, so it has false matches: "Колку чини ова?" is an ordinary self-contained question, and it will trigger a call. This is an accepted cost: a false positive spends one call and gives a rewrite that, if it is good, does no harm, while a false negative means that the follow-up is searched without context.

The call:

```python
posledni = []
for poraka in istorija:
    role = "Студент" if poraka.get("role") == "user" else "Асистент"
    posledni.append(f"{role}: {(poraka.get('content') or '')[:400]}")
...
resp = get_llm_client().chat.completions.create(
    model=settings.llm_model,
    temperature=0.0,
    max_tokens=80,
    messages=[
        {"role": "system", "content": "Претвори го последното прашање во ЕДНА самостојна "
                                       "реченица за пребарување во документација на УГД. "
                                       "Без одговор, без наводници, само реченицата."},
        {"role": "user", "content": "\n".join(posledni) + f"\nСтудент: {prashanje}"},
    ],
    **llm_extra(),
)
```

The labels are "Студент" (Student) and "Асистент" (Assistant). The system instruction says: "Turn the last question into ONE self-contained sentence for searching the UGD documentation. No answer, no quotation marks, only the sentence."

The history (up to 6 exchanges) is cut to 400 characters per message, so that a long previous answer does not fill the helper call. The temperature is `0.0` because the rewrite should be predictable, and `max_tokens=80` is an upper limit against a "talkative" model. `llm_extra()` adds `reasoning_effort: low` for `gpt-oss` models.

The output is checked before it is used:

```python
rewritten = (resp.choices[0].message.content or "").strip().translate(_NAVODNICI)
if rewritten.lower().startswith("прашање"):
    rewritten = rewritten.split(":", 1)[-1].strip()
if not (3 <= len(rewritten) <= 300):
    return prashanje
```

Quotation marks are removed (otherwise they would enter the vector), the label "Прашање:" ("Question:") is cut if the model repeated it, and a value shorter than 3 or longer than 300 characters is rejected. Shorter means an empty answer, and longer means that the model started to explain instead of rewriting. In both cases the original is safer.

If the call fails or the budget is exhausted, `rewrite_query` catches the errors and quietly returns the original. The search goes on, only with a weaker result.

## Transliteration and translation

The second step decides what to do about the language. There are three cases, determined by two helper checks in `language.py`:

```python
def ima_kirilica(tekst: str) -> bool:
    return bool(CYRILLIC_RE.search(tekst or ""))

def is_mk_latin(tekst: str) -> bool:
    if not tekst or ima_kirilica(tekst):
        return False
    if _MK_FUNC.search(tekst):
        return True
    return bool(_MK_TERMS.search(tekst) and not _EN_FUNC.search(tekst))
```

`_MK_FUNC` are function words that students write in Latin letters (`kolku`, `koga`, `kako`, `shto`, `dali`, `treba`, `cini`, `nema`, `koj` and others). `_MK_TERMS` are academic terms (`upis`, `zaverka`, `semestar`, `ispit`, `ciklus`, `rok`…). The second group counts only if there are no English function words (`the`, `how`, `what`, `my`, `enrollment`…), so that "How much is the upis?" is not wrongly read as Macedonian.

| Question                  | What `translate_query` does | LLM call |
| ------------------------- | --------------------------- | -------- |
| Cyrillic                  | nothing, it stays           | no       |
| Macedonian in Latin letters | transliteration into Cyrillic | no     |
| Another language          | translation into Macedonian | yes      |

Tested examples:

| Input                              | Decision                                                  |
| ---------------------------------- | --------------------------------------------------------- |
| Колку чини упис?                   | Cyrillic, no translation                                  |
| Kolku cini upis?                   | transliteration → "колку чини упис?"                      |
| kako se prijavuva ispit            | transliteration → "како се пријавува испит"               |
| How much does enrollment cost?     | LLM translation                                           |
| Wie viel kostet die Einschreibung? | LLM translation                                           |
| Sa kushton regjistrimi?            | LLM translation                                           |

Transliteration first uses a dictionary of whole words, and only then letter by letter:

```python
def transliterate_mk(tekst: str) -> str:
    def zamena(sovpaganje: re.Match[str]) -> str:
        zbor = sovpaganje.group(0)
        kluc = zbor.lower()
        if kluc in _TERMS:
            return _TERMS[kluc]
        return _bukvi(zbor)
    return _WORD_RE.sub(zamena, tekst)
```

The dictionary (`_TERMS`) is the reason why "cini" gives "чини" and not "цини": the rule "c → ц" would be wrong for `cini`, `cena` and the like. The digraphs (`sh`, `ch`, `zh`, `dzh`, `gj`, `kj`, `lj`, `nj`) are replaced in a strict order, `dzh` before `zh` and `dz`, otherwise `dzh` would become "дж" instead of "џ". Numbers, codes and punctuation are not changed, because `_WORD_RE` takes only Latin letters. The letters `q`, `w`, `x`, `y` have no counterpart in the table and stay unchanged.

For other languages, the translation is an LLM call:

```python
consume_llm()
resp = client.chat.completions.create(
    model=settings.llm_model,
    messages=[
        {"role": "system", "content": "Translate the user's question to Macedonian. Return ONLY the translation, nothing else."},
        {"role": "user", "content": question},
    ],
    temperature=0.0,
    max_tokens=200,
)
translated = (resp.choices[0].message.content or "").strip()
return TranslationResult(translated=translated or None, attempted=True)
```

The result has an `attempted` field, to tell "there was no need" from "I tried and it failed". If the translation fails, the search goes on with the original.

### Wrong language recognition

The recognition is done with regular expressions, not with understanding, so there are situations where it makes mistakes. The cleanest case: `nie` is on the list of Macedonian function words (`nie` means "ние", "we"), but it is also a German word.

| Input                                | Result                                                                 |
| ------------------------------------ | ---------------------------------------------------------------------- |
| Ich habe nie einen Index             | "transliteration" → "ич хабе ние еинен индеx" (nonsense)               |
| Where is the office, ima li parking? | "transliteration" → "wхере ис тхе оффице, има ли паркинг?"             |

This does not break the search, because the original is always first, but it means that such a question does not get a real translation. The solution would be for `is_mk_latin` to require more than one Macedonian word, or not to count `nie` as Macedonian.

## Variants and early stop

From the base and from the result of `translate_query`, a list of variants is made:

```python
def _query_variants(prashanje: str) -> list[str]:
    varijanti = [prashanje]
    if not settings.use_translation:
        return varijanti
    rezultat = translate_query(prashanje)
    prevod = rezultat.translated
    if prevod and prevod.lower() != prashanje.lower():
        varijanti.append(prevod)
    return varijanti[: settings.max_retrieval_iterations]
```

The original is always first, the translation second. The maximum is **two** variants, not three: the base and at most one translation or transliteration. Rewriting does not add a variant, it changes the base. The old version of this page claimed "up to three versions", which is not correct. The limit `MAX_RETRIEVAL_ITERATIONS = 3` is never reached, because the list cannot have more than two.

The search goes variant by variant, with a stop:

```python
for varijanta_br, varijanta in enumerate(varijanti, 1):
    pogodoci = vectorstore.search(varijanta, limit=settings.candidate_k)
    for pogodok in pogodoci:
        ...
    if len(videni) >= settings.candidate_k:
        break
```

Here is the problem. `vectorstore.search` with `limit = candidate_k = 20` returns at most 20 results and has no similarity threshold, so with a collection of over 26,000 pieces it always returns exactly 20. After the first variant `videni` ("seen") has 20 entries, the condition `>= candidate_k` is true and the loop stops. **The second variant, the translation or the transliteration, is never searched.** Tested with a simulation of the loop, where a fake `search` always returns 20 results:

```
англиско прашање, 2 варијанти:
  search: How much does enrollment cost?
```

The first line means "English question, 2 variants". Only the first variant was searched. The consequence has two sides.

**A call is paid for and not used.** For an English question, the translation is an LLM call that counts against the budget and that the user waits for, and the result is thrown away. Transliteration is free, so nothing is lost there except part of the search.

**The search depends on how well e5 understands the languages.** The dense model (`multilingual-e5-large`) works across languages, so an English question still finds Macedonian documents. But the BM25 part (keywords) finds nothing in Macedonian text with English or Latin words, so hybrid search for such questions is practically only dense. An exact code such as `723019` and dates are not affected, because they are written the same way.

This is not visible in `eval`, because the test questions are in Macedonian, where there is one variant.

A proposal (not applied): search all the variants and remove the stop. For Macedonian questions in Cyrillic there is one variant, so nothing changes, and for the others one more embedding and search is added.

```python
for varijanta_br, varijanta in enumerate(varijanti, 1):
    try:
        pogodoci = vectorstore.search(varijanta, limit=settings.candidate_k)
    except Exception as greshka:
        ...
        continue
    for pogodok in pogodoci:
        prethoden = videni.get(pogodok["id"])
        if prethoden is None or pogodok["score"] > prethoden["score"]:
            videni[pogodok["id"]] = pogodok
# без `if len(videni) >= candidate_k: break`. По спојувањето, кандидатите се
# сортираат и се сечат на candidate_k, па резултатот не расте.
```

The comment says: "without `if len(videni) >= candidate_k: break`. After merging, the candidates are sorted and cut to candidate_k, so the result does not grow."

The pieces from the two variants are merged by `id`, keeping the best score. The results of two separate searches are compared by RRF score, which is a rank-based measure, so it is approximately comparable.

## Budget and errors

The two helper calls pass through `consume_llm()` and are counted in the global hourly and daily limit ([Rate limiting](../security/rate-limiting.md)). But when the limit is exhausted, the two behave differently:

| Call              | When the budget is exhausted                                   | When the call fails   |
| ----------------- | -------------------------------------------------------------- | --------------------- |
| `rewrite_query`   | catches `LlmBudgetExceeded` and uses the original              | uses the original     |
| `translate_query` | **raises it further** (`except LlmBudgetExceeded: raise`)      | uses the original     |

So when the quota is exhausted, a follow-up question goes on without rewriting, while an English question is rejected completely (`503`, or an `error` event on the stream), even though the search could have gone on with the original. This is a mismatch: both are helper steps, but only one of them "swallows" the exhaustion. Given that the translation now has no effect anyway (the previous section), the fix is easy: the translation should catch the exception like `rewrite` does.

A second difference: `rewrite_query` passes `**llm_extra()` (for `gpt-oss`, `reasoning_effort: low`), and `translate_query` does not. With models that spend tokens on thinking, a call without that setting and with `max_tokens=200` may spend part of the token budget on thinking. If the output stays empty, `translated or None` quietly turns into "no translation". Whether this happens depends on the model and has not been checked, but it is simple to add `**llm_extra()` for consistency.

## Security

Both calls send the model text from the student, so this is one more place where text enters the LLM. The risk is small, because the output is never shown to the user. The rewritten question and the translation are used only as text for searching and reranking. So an injection in these calls, at worst, spoils the search for that one question.

But there is a difference in the checking: the output of `rewrite` is limited (3 to 300 characters, without quotation marks), and the output of `translate` is not checked at all, except that it is limited to 200 tokens. The question that reaches both calls has already been cleaned with `sanitize_question` ([Protection against prompt injection](../security/prompt-injection.md)).

## The cache key uses the same transliteration

```python
def normalize_key(question: str) -> str:
    kluc = _WS_RE.sub(" ", question).strip().lower()
    if is_mk_latin(kluc):
        kluc = transliterate_mk(kluc)
    return kluc
```

For this reason "Kolku cini upis" and "колку чини упис" give the same key ("колку чини упис") and are answered from the cache. Tested. Rewriting does not affect the key, and does not have to: the cache is used only for a question without a history (`kluc_kes = None` when there is a history), and rewriting happens only when there is a history.

## How it is changed

| What                                           | How                                                                          |
| ---------------------------------------------- | ---------------------------------------------------------------------------- |
| Turn off rewriting                             | `USE_QUERY_REWRITE=false`                                                    |
| Turn off translation and transliteration       | `USE_TRANSLATION=false` (only the original remains)                          |
| A new Macedonian word written in Latin letters | in `_MK_TERMS` (for recognition) and in `_TERMS` (for exact transliteration) |
| A new pattern for follow-ups                   | in `_FOLLOWUP` in `rewrite.py`                                               |
| A different length of the rewrite              | `max_tokens=80` and the limits 3 to 300 in `rewrite_query`                   |

A quick check of the decisions without a server (from `backend/`, only `language.py` is needed):

```python
from app.core.language import ima_kirilica, is_mk_latin, transliterate_mk

for q in ["Kolku cini upis?", "How much does enrollment cost?", "Колку чини упис?"]:
    mk = is_mk_latin(q)
    print(q, "->", transliterate_mk(q) if mk else ("нема" if ima_kirilica(q) else "LLM превод"))
```

In the printed result, "нема" means "none" (no translation needed) and "LLM превод" means "LLM translation".

## Summary

The preparation consists of two steps: rewriting follow-up questions (one LLM call, only with a history and a pattern match) and transliteration or translation according to the language (transliteration is free, translation is an LLM call). The result is at most two variants. The biggest weakness is that the search stops after the first variant when it gives 20 candidates, which is almost always, so the translation and the transliteration are practically not used. This, the mismatch in behaviour when the budget is exhausted, and the wrong recognition of `nie` are the three things to fix.