---
description: How to read the answers, check the sources, and understand the different kinds of replies
---

# Answers and sources

[← Back to How to use AskUGD](how-to-use.md)

Every answer from AskUGD is composed **only from parts of official documents** of the University. The assistant is not supposed to answer from general knowledge, and when it cannot find a suitable part of a document, it says so instead of guessing. This page explains what an answer consists of, how the assistant arrives at it, how to read it, how to verify the information you are going to rely on, and what the different kinds of replies mean when an answer looks different from the usual one.

## 1. What an answer consists of

A complete answer has up to four parts. You do not need to do anything to get them, but it helps to know what each one is for.

| Part | Description |
|---|---|
| **Text** | the answer itself, in the language of your question; it appears gradually, word by word, so you can start reading while it is still being written |
| **Steps** | for procedures, the actions are numbered and given in the order in which you carry them out |
| **Highlighted values** | the key amounts, payment codes and deadlines, set apart so that they are easy to notice and to copy exactly |
| **Sources** | the documents the answer was composed from, listed under the text |

The text is in the language of your question, but the sources always carry the original name of the document, which is usually in Macedonian. This is intentional: the name is what you will search for on the UGD website.

Some replies appear all at once instead of word by word. This happens, for example, with a short fixed reply such as a greeting, with a message that there is no information, or when the same first question was asked a short time ago and the earlier answer is reused. The content is of the same kind; only the way it appears is different.

## 2. How the assistant arrives at an answer

The assistant works in a fixed order, from the cheapest step to the most expensive one, and the first step that can answer stops the process.

1. **Fixed replies.** Some messages do not need any documents at all, for example a greeting, a question about who made the assistant, or an attempt to make it reveal its internal instructions. These get a prepared reply.
2. **A recent identical question.** If the first question of a conversation was asked a short time ago, the stored answer and its sources can be reused.
3. **Search in the documents.** Otherwise, your question is used to look for the parts of the official documents that are most likely to contain the answer. The system first collects about twenty candidate parts, then scores each one on how well it answers your specific question, discards the weak ones, and keeps at most the five best.
4. **Writing the answer.** The language model receives only those parts, together with your question, and writes the answer based on them.
5. **Final check.** Before the answer is finished, it is checked to make sure it does not contain leaked internal instructions.

The important rule is what happens at step 3 when nothing suitable is found. In that case the model is not asked to answer at all. The assistant tells you that it has no such information and directs you to the student services office. This is why it does not fill gaps with general knowledge about universities.

```mermaid
flowchart LR
    Q[Your question] --> F{Fixed reply?}
    F -- yes --> R[Prepared reply]
    F -- no --> S[Search in the official documents]
    S --> D{Were relevant parts found?}
    D -- yes --> A[Answer only from those parts + sources]
    D -- no --> N[Message that there is no information + referral to the office]
```

In more detail, with the technical side: [Question flow](../technical/backend/question-flow.md).

## 3. Sources

Under a complete answer the documents that were used are listed, at most three. For each one the title is shown, and where it is known, the number of the article as well, for example when the information was taken from a specific article of a regulation. Two different articles of the same regulation count as two different sources, while the same article is never listed twice.

Why at most three? The model may receive up to five parts of documents, and several of them can come from the same article. The list under the answer is shortened to the three most relevant distinct sources so that it stays easy to read. If the answer seems to rely on something that is not in the list, ask a follow-up question about that specific point.

Click on a source to open the official document on the UGD website and compare the information with the answer. Some sources may have no link, for example documents that are not published on the web, and then you see only the name. In that case the name is still enough to ask the student services office for the document.

{% hint style="success" %}
The links are clickable only if they lead to `ugd.edu.mk`. This way you cannot be redirected to a fake page through a source.
{% endhint %}

Not every reply has sources. A prepared reply, a "no information" message and a refusal have none, because no document was used.

### How to check a specific piece of information

Checking takes less than a minute, and it is worth doing every time the information has consequences, such as a payment or a deadline.

1. Open the first source under the answer. If the answer covers several points, open the other sources as well.
2. Find the amount, the deadline or the condition you relied on. In long documents, use the browser search (`Ctrl/Cmd + F`) and type the number or a key word from the answer.
3. Check which academic year or period the document applies to. A correct amount from last year's price list is still the wrong amount.
4. Check that the document is about the same study cycle or service that you asked about. Different cycles often have different rules.
5. If the data do not match, or you are not sure which document is the valid one, confirm with the student services office before you act.

**Always check** amounts, payment codes and deadlines in the source before you pay or submit a request. Documents change from year to year, and the answer is only as accurate as the database is up to date.

### How to read an answer: an illustration

The example below is built from placeholders, not from real amounts, so that it shows the structure and not the content.

> **Question:** How much does a duplicate diploma cost, and how do I pay for it?
>
> **Answer (structure):** one or two sentences with the **[amount]** highlighted, followed by the steps of the procedure, for example 1. submit the request to the office, 2. pay at the given account with the payment code **[code]**, 3. bring the proof of payment. Under the text: *Price list of services (article [number])*.

When you read such an answer, look at three things: the highlighted values, which are the ones you will actually use; the order of the steps, because the order often matters; and the source, which tells you where to verify them.

## 4. Kinds of replies

Not every reply is a complete answer. The table lists everything you may see and what it means.

| Situation | What it looks like | What it means |
|---|---|---|
| Complete answer | text + sources | the information was found in the documents |
| "No information" | a message that the information is not available and a referral to the student services office | there is no sufficiently relevant part in the documents |
| Short known answer | for example a greeting, or the answer to the question "who made you" | the question has a fixed reply and no document search was needed |
| Refusal | a polite message | the question was recognised as an attempt to manipulate the assistant |
| Answer replacement | the displayed text is replaced with a safe message | the security check found a problem with the answer when it finished |

The first three are normal. The last two are protections, and you will rarely see them.

### "No information" is a normal result

A "no information" message is not a failure of the assistant; it is the assistant doing what it should. It most often means one of the following:

* the information has not been published by the University;
* the information is new and has not yet been added to the database;
* the question refers to your personal case, which the assistant cannot know;
* the question was phrased so generally that no part of a document matched it well enough.

In the last case a more specific question often solves it. Name the service, the study cycle or the document you mean.

### The answer replacement

The answer is displayed gradually, while it is being written, and the check is also done once at the end. In the rare case that the check finds leaked internal instructions in the answer, the text that was already shown is replaced with a safe message, and the answer is not stored for reuse.

{% hint style="info" %}
If this happens to a normal question, ask it again in other words. If it happens repeatedly, write to us at the address below.
{% endhint %}

## 5. What can make an answer harder to rely on

* **The question is too general.** "Prices" gives a weak result, and "how much does a duplicate diploma cost" gives an accurate one. More: [Asking a question](asking-a-question.md).
* **The information is in a table or a scanned document.** The assistant reads both tables and scanned documents (with OCR), but with a poor scan there may be a mistake in a number. For this reason, check the amount in the source.
* **Two documents differ.** If an old and a new version of the same document give different data, the answer may be confusing. Check the date of the source and prefer the more recent document.
* **The answer looks incomplete.** The assistant uses a limited number of parts (at most five) to answer. If you need more, ask a follow-up question about the specific part.
* **The question mixes several topics.** One question about enrolment, exams and payment at the same time is hard to answer well, because the five parts have to cover all of them. Ask them one by one.
* **The question depends on an earlier one.** The assistant remembers the recent messages of the conversation, but not an unlimited number. In a long conversation, repeat the key detail in the new question.

## 6. Limitations of the answers

* The answer is only as up to date as the documents in the database. New or changed documents are added by the maintainers of the system with a new loading of the documents, which is not automatic.
* The model can make a mistake in interpretation, even though it is limited to the parts that were found. This is why there is always a source: the source, not the answer, is the final authority.
* For individual cases (your status, grades, payments) the assistant cannot answer, because it has no access to your data. Contact the student services office.
* The assistant does not replace an official decision. A statement by the assistant is not a decision of the University.

If the answer looks wrong to you, write to [danieleftimov188@gmail.com](mailto:danieleftimov188@gmail.com) with the question and the answer you received. A screenshot helps us find the cause faster.

Next: [Languages](languages.md)