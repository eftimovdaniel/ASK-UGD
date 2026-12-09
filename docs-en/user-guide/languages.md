---
description: Which languages you can ask in and which language the answer is in
---

# Languages

[← Back to How to use AskUGD](how-to-use.md)

The official UGD documents are written in Macedonian, and students ask in different languages, especially international students. The assistant solves this by **answering in the language in which the question was asked**, while the source under the answer stays the original Macedonian document. You do not need to know Macedonian to get a useful answer.

## 1. What is supported

| Language of the question | Language of the answer | Note |
|---|---|---|
| Macedonian (Cyrillic) | Macedonian | the basic case |
| Macedonian (Latin script) | Macedonian (Cyrillic) | "kolku cini upis" is recognised |
| English | English | the documents are in Macedonian, and the answer is in English |
| Turkish, Albanian, German | the same language | for these languages the assistant has ready-made messages for when there is no information |
| Another language | the same language | the quality depends on the language model and may be weaker |

{% tabs %}
{% tab title="Cyrillic" %}
"Колку чини заверка на семестар?" (How much does semester certification cost?) = the answer is in Macedonian.
{% endtab %}

{% tab title="Latin script" %}
"kolku cini upis na semestar" (how much does semester enrolment cost) = the assistant recognises that this is Macedonian written in Latin script and answers in Macedonian (in Cyrillic).
{% endtab %}

{% tab title="English" %}
"How much does enrollment cost?" = the answer is in English, with sources from the Macedonian documents.
{% endtab %}

{% tab title="Türkçe" %}
"Dönem kaydı ne kadar?" = the answer is in Turkish, with sources from the Macedonian documents.
{% endtab %}
{% endtabs %}

## 2. How it works, briefly

When you send the question, the assistant first determines which language it is written in, including whether it is Macedonian written in Latin script. This matters for two reasons. The documents are in Macedonian, so a question in English cannot be compared with them directly. And the Latin-script text "kolku cini upis" does not look like "колку чини упис", although they mean the same.

For this reason the system searches the documents in several ways at the same time:

| Way | When it is used | Example |
|---|---|---|
| The question as it was written | always | "How much does enrollment cost?" |
| Converted to Cyrillic | when it is Macedonian in Latin script | "kolku cini upis" = "колку чини упис" |
| Translated to Macedonian | when it is in another language | "How much does enrollment cost?" = "Колку чини запишувањето?" |

The results of all the searches are merged, so the right document is found even when the question is in another language or written in Latin script. If one translation fails, the assistant continues with the other ways and does not stop.

After it finds the documents, the assistant composes the answer in the language of your question. The documents are the same, and the answer is in the language you use.

Technical details: [Question flow](../technical/backend/question-flow.md) and [Question rewrite and translation](../technical/backend/rewrite-and-translation.md).

## 3. What to expect from the answer

* **The text of the answer** is in your language.
* **The sources** are listed with their original name, in Macedonian, and lead to the official documents. We do not translate them, so that you can find them on the website.
* **The names of services, documents and the amounts** stay as they are in the source. For example, an answer in English may contain "Тарифник" (Price list) or the name of a form in Macedonian, because that is what it is called in the document.
* **Codes and amounts** are not changed in translation. They are the same as in the document.

A short example of what this looks like. A student asks in English how much a duplicate diploma costs. The text of the answer is in English, the amount and the payment code are exactly as in the Macedonian price list, and under the text the source is listed with its Macedonian title. If you want to find that document yourself, search the UGD website for that Macedonian title.

## 4. Tips

* **Latin script.** Write the way you normally write, without special characters for ч, ш, ж. "kolku cini upis" works without a problem.
* **Language of the answer.** If the answer is not in the language you want, repeat the question with more words in that language, for example "Please answer in English: …".
* **Less common languages.** For languages other than Macedonian, English, Turkish, Albanian and German, the quality may be weaker. Check amounts and deadlines in the source.
* **Mixing languages.** You can mix them, for example Macedonian terms in an English sentence ("What is the cena na upis?"), but a clear question in one language gives the best result.
* **One question, one language.** If you change the language in the middle of a conversation, the assistant follows the language of the last question.
* **Use the Macedonian term when you know it.** If you know that a document or a service has a Macedonian name, such as "Тарифник", adding it to your English question can help the search find the right document.

## 5. When there is no information

If there is no information in the documents, the assistant says so in your language and directs you to the student services office. For Macedonian, English, Turkish, German and Albanian these messages are prepared in advance, and for the other languages the model formulates the message itself.

## 6. Frequently asked questions

<details>
<summary>Is the answer in English a transfer from Macedonian, or a separate text?</summary>

The assistant writes the answer directly in the language of the question, based on the Macedonian documents it found. It is not a mechanical translation of a ready-made Macedonian answer.

</details>

<details>
<summary>Why is the name of a document sometimes in Macedonian in an English answer?</summary>

Because that is what it is called in the official document (as recorded in the database). This makes it easier to find the document on the UGD website.

</details>

<details>
<summary>Do I have to use Cyrillic?</summary>

No. Latin script works equally well, and you will get the answer in Cyrillic.

</details>

<details>
<summary>Can I trust an amount in an English answer as much as in a Macedonian one?</summary>

The amounts and codes are taken from the same document and are not changed in translation. The advice is the same in every language: check them in the source before you pay.

</details>

Next: [What the assistant cannot do](what-it-cannot-do.md)
