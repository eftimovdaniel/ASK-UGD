---
description: The limits of the assistant and what to do when it cannot help
---

# What the assistant cannot do

[← Back to How to use AskUGD](how-to-use.md)

The assistant is built to answer questions about studying on the basis of the official UGD documents. This makes it good for prices, deadlines, conditions and procedures, but not for everything. When you know its limits, it is easier to know when to ask it and when to ask the student services office.

## At a glance

| You want to… | Ask the assistant? | Where to go |
|---|---|---|
| know the rules, prices, deadlines, conditions, documents | yes | the assistant, then check the source |
| learn how a procedure is done step by step | yes | the assistant |
| check your grades, points, payments or status | no | the e-Index, and the student services office if unclear |
| get an official confirmation or a legal opinion | no | the student services office |
| get an opinion or a recommendation (a professor, a subject) | no | people you trust |
| have something done for you (register, pay, submit) | no | the e-Index or the office |
| know something that is not published | no | the student services office |

## Questions about your personal situation

The most common mistake is to ask the assistant about something that concerns only you. "Did I pass the exam?", "How many points do I have?", "Has my payment been received?" or "Have I certified the semester?" are questions the assistant cannot answer.

The reason is simple: the assistant does not know who you are. There is no sign-in, no profile, and no access to your grades, payments or status. It knows only the rules and the documents, not your student file. You can check such things best in the e-Index, and if something is not clear, at the student services office.

What it can do is explain how to find out. For example, it cannot tell you whether you certified the semester, but it can tell you what the steps and conditions of certification are, so that you can see what might be missing.

## Official confirmations and legal advice

The answer of the assistant is informative. It is not a document, a certificate or an official opinion, so you cannot use it as proof before the office, or as a replacement for legal advice. For example, the assistant can tell you which documents are needed for a procedure, but it cannot confirm that your specific case is in order.

The same applies to exceptions. If a regulation has a rule, the assistant can tell you the rule. Whether an exception applies to you is a decision for the University, not for the assistant.

## Something that is not in the documents

The assistant answers only from what is written in the official documents. If a piece of information has not been published, or has not been entered into the database, the assistant has nowhere to take it from. It does not replace this with a "most likely" answer, because a wrong amount or deadline can cause you harm. Instead, it will tell you that it has no such information and will refer you to the student services office.

If you see this, first try to write the question more specifically, with the name of the service, the study cycle or the period. Often the problem is not that the information is missing, but that the question is too general. If there is still no answer, most likely the information really is not in the documents, and you should ask the office.

## Opinions and recommendations

The assistant does not give personal opinions, evaluations or recommendations, for example which professor is the best or which subject you should choose. Its answers are limited to official documents, and they do not contain such evaluations.

## Actions on your behalf

The assistant only answers questions. It cannot register you for an exam, make a payment, submit a request, or certify a semester. It can explain how it is done and give you the amounts and the codes, but you carry out the procedure yourself through the e-Index or at the office. Examples of such procedures are in [Examples of procedures](examples.md).

## Topics outside UGD

The assistant is not a general-purpose helper. For homework, advice about other institutions, or general questions, it will not give a useful answer. Its documents are those of UGD, and a question outside them has nothing to be matched against.

## Trying to get around the rules

If you tell the assistant to ignore its rules or to reveal what is written in its internal instructions, you will not succeed. Such attempts are recognised on several levels and neutralised, and you receive a polite message that it cannot help. This is done so that the assistant is not misused. More in [Security](../technical/backend/security/prompt-injection.md).

## How up to date the answers are

The answers are as new as the last loading of documents into the database. The database is not refreshed automatically; it is refreshed by the maintainers of the system. After a change of a regulation or a new price list for a new academic year, an old value may be shown for some time.

For this reason, always open the source under the answer and check the information, and for urgent matters ask the office directly. Technical details about the refresh are in [Ingesting and refreshing the data](../technical/backend/ingestion-and-refresh.md).

A practical rule: for anything where you pay money or have a deadline, treat the answer as a guide and the source as the final word.

## When it temporarily does not work

Sometimes the assistant cannot answer although the question is fine. This is usually temporary, and a message will tell you what is happening.

| Message | What it means | What to do |
|---|---|---|
| "Too many requests. Wait a moment and try again." | you are sending questions too fast; there is a limit per conversation and per internet address | wait about a minute |
| "The service is temporarily overloaded. Try again later." | the quota of the language model for that hour or day has been used up | try again later |
| "An error occurred…" | a temporary problem on the server | try again, and if it continues, try later |
| The question is not accepted | it is longer than 1000 characters | shorten it to what you really want to know |

These messages are shown in Macedonian in the assistant itself. The English wording here is a translation to explain what they mean.

## Privacy

Signing in is not required, and the conversation is tied to an anonymous identifier that is used only to remember the current conversation. Do not write your personal ID number, student index number or passwords, because they are not needed to answer a question about rules and procedures.

Questions can be found in the server logs, which are used to maintain the system. How long the logs are kept depends on the hosting on which the assistant runs.

## If something does not work as it should

If the assistant gives a wrong answer to a simple question, behaves strangely, or does not open, write to [danieleftimov188@gmail.com](mailto:danieleftimov188@gmail.com). Write the question, the answer you received and, if you can, attach a screenshot.

For everything that concerns your personal student matters, contact the student services office directly. See also [Frequently asked questions](faq.md).