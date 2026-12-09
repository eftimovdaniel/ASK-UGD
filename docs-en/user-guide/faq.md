---
description: Frequently asked questions about AskUGD
---

# Frequently asked questions

[← Back to Welcome](../README.md)

Here are the answers to the questions that students ask most often. If you do not find what you are looking for, at the end of the page there is an address you can write to.

## Using the assistant

<details>
<summary>Do I need to sign in?</summary>

No. The assistant does not require signing in or an account, so future students who do not yet have a student profile can use it too. It is enough to open the UGD website and click the assistant button.
</details>

<details>
<summary>What can I ask?</summary>

Anything that is published in the official documents of the University: enrolment, semester certification, exam registration, prices and payment codes, deadlines and regulations. The assistant is not a general-purpose helper. For topics outside UGD, such as homework or advice about other institutions, it will not give you a useful answer.

</details>

<details>
<summary>Which language can I write in?</summary>

In Macedonian (in Cyrillic or Latin script), in English, or in another language. You get the answer in the language you asked in, even if the documents are in Macedonian. This makes the assistant suitable for international students as well. More on the page [Languages](languages.md).

</details>

<details>
<summary>Does it remember the previous question?</summary>

Yes, but only within the current conversation. If you ask about enrolment and then write only "what about the deadlines?", the assistant will understand that it refers to enrolment. When you move to another topic, click **New conversation**, so that the old question does not influence the new answer. If you close the tab or the browser, the conversation is deleted.

</details>

<details>
<summary>How long can a question be?</summary>

At most 1000 characters. That is much more than is usually needed, but if you are writing a whole paragraph, it is better to shorten it to what you really want to know, because the answer will also be clearer. Tips for phrasing are on the page [Asking a question](asking-a-question.md).

</details>

<details>
<summary>Can I ask several things in one message?</summary>

You can, but it works better one question at a time. Each question then gets its own answer and its own source, and nothing is mixed up.

</details>

<details>
<summary>Why did the same question appear instantly this time?</summary>

A short fixed reply, such as a greeting, appears all at once. The same happens when the same first question of a conversation was asked a short time ago and its answer was stored. The content is of the same kind, only the way it appears is different.

</details>

## Accuracy of the answers

<details>
<summary>Where does the assistant get its information?</summary>

Only from the official documentation of UGD: regulations, price lists, enrolment announcements, academic calendars and relevant web pages. Under every answer the documents it was built from are listed, so you can always check the information yourself.

</details>

<details>
<summary>Why do I see at most three sources?</summary>

The assistant may use up to five parts of documents to write an answer, and several of them can come from the same article. The list under the answer shows the three most relevant distinct sources, so that it stays easy to read. More on the page [Answers and sources](answers-and-sources.md).

</details>

<details>
<summary>Why does an answer have no sources?</summary>

Prepared replies (such as a greeting), messages that there is no information, and refusals have no sources, because no document was used for them.

</details>

<details>
<summary>Can mistakes happen?</summary>

They can. The answer is composed from the documents and always carries a source, so the chance that it invents something is very small, but it is not zero. Accuracy also depends on how up to date the documents are and on whether the language model phrased the information well. For this reason, always check amounts, deadlines and payment codes in the source.

</details>

<details>
<summary>Is the information up to date?</summary>

As up to date as the documents in the database. New or changed documents are added with a new ingestion, which is done by the maintainers of the system. It is not refreshed automatically. If you have seen a new document on the UGD website and the assistant does not know it, it may not have been loaded yet.

</details>

<details>
<summary>The assistant does not know the answer. What should I do?</summary>

It will tell you that it has no such information and will direct you to the student services office, instead of inventing an answer. First try to write the question more specifically, for example by naming the study cycle or the service. If there is still no answer, contact the student services office directly, especially for urgent or personal cases.

</details>

<details>
<summary>Can I trust it for an amount or a deadline?</summary>

Use it as a quick guide, but check the amount or the deadline in the source it names. Documents change from year to year, and in rare cases the model may phrase the information differently from the document.

</details>

<details>
<summary>Is the answer an official statement of the University?</summary>

No. The answer is informative. It is not a certificate or an official opinion, and it cannot replace a decision of the University or legal advice. More on the page [What the assistant cannot do](what-it-cannot-do.md).

</details>

## Privacy

<details>
<summary>Does it store my personal data?</summary>

The assistant does not know who you are, because there is no sign-in. The conversation is tied to an anonymous identifier, not to a person. For this reason, do not write personal data (personal ID number, student index number, passwords), because it is not needed to answer a question about rules and procedures. Questions may appear in the server logs, which are used to maintain the system.

</details>

<details>
<summary>Can the assistant see my grades, points or payments?</summary>

No. It has no access to your student data. For such things, use the e-Index, and ask the student services office if something is not clear.

</details>

## Limits and security

<details>
<summary>Why do I get "Too many requests"?</summary>

This is protection against overload. There is a separate limit per conversation and per internet address (IP address). You get the message if you send many questions in a short period. Wait about one minute and try again.

</details>

<details>
<summary>What does "The service is temporarily overloaded" mean?</summary>

The language model has a limited number of calls per hour and per day, shared by all users, in order to control the cost. When that number is used up, try again later.

</details>

<details>
<summary>Can I tell it to ignore its rules?</summary>

No. Attempts to make the assistant reveal its internal instructions or change its behaviour are recognised and neutralised on several levels, both in the widget and on the server. More in [Security](../technical/backend/security/prompt-injection.md).

</details>

<details>
<summary>The assistant does not appear or does not work. What should I do?</summary>

Refresh the page or try another browser. If the problem remains, try again in a few minutes. If that does not help either, write to us at the address below. There is more advice in [How to use AskUGD](how-to-use.md#if-something-does-not-work).

</details>

## A problem or a question?

If you run into a problem or a wrong answer, or if you have a suggestion, write to [danieleftimov188@gmail.com](mailto:danieleftimov188@gmail.com). To help us respond faster, write the question you asked, the answer you received and what you expected, and if you can, attach a screenshot.

For urgent and personal questions related to your studies, contact the student services office directly.
