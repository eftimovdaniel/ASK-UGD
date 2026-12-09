---
description: Where the assistant is located and what the interface looks like
---

# The assistant on the website

[← Back to How to use AskUGD](how-to-use.md)

This page describes the parts of the interface and what happens behind them, so you know what is what before you start asking questions.

## 1. Where it is located

The assistant is built into the official UGD website. It is not a separate application, it is not installed, and it does not require signing in. On the page it appears as a small round button in the bottom corner, and the whole conversation takes place in a window that opens over the content of the page.

You can also try the live version: [AskUGD, live version](https://eftimovdaniel-askugd-frontend.static.hf.space/index.html).

![The AI agent on the UGD portal](../.gitbook/assets/slika5-vidzet-portal.png)

## 2. Parts of the interface

| Part | Where it is | What it does |
|---|---|---|
| **Round button** | the bottom corner of the page | opens and closes the conversation window; while the window is closed, this is the only thing you see |
| **Header** | the top of the window | shows the University logo, the name of the assistant, and a status showing that it is active |
| **New conversation** | header, on the right | deletes the conversation so far and starts from scratch |
| **Greeting and suggestions** | in the body, when the conversation is empty | a short greeting ("Hello 👋"), a description of what you can ask, and a few ready-made questions that are sent with one click |
| **Conversation body** | the middle | your questions and the assistant's answers, visually separated |
| **Input field** | the bottom | where you type your question (the text "Write a question...") and a send button |
| **Sources** | under each answer | the documents the answer was built from, at most three |

The greeting and suggestions are visible only while the conversation is empty. Once you send the first question, they are replaced by your conversation, and they come back when you click **New conversation**.

## 3. Keyboard and mouse

You can use the assistant with the keyboard alone:

| Action | How |
|---|---|
| Open the window | click the round button |
| Close the window | click the round button again, or press `Esc` |
| Type a question | the cursor is already in the input field when the window opens |
| Send the question | press `Enter`, or click the send button |
| Start from scratch | click **New conversation** |
| Open a source | click its title under the answer |

## 4. States of the window

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: click the button
    Open --> Closed: click again or Esc
    Open --> Answering: you send a question
    Answering --> Open: the answer is finished
    Open --> Open: New conversation (clean history)
```

* **Closed.** Only the round button is visible, so the assistant does not get in the way of the rest of the page.
* **Open.** The window is visible and the cursor is placed in the input field automatically, so you can start typing right away. It closes with another click on the button or with `Esc`.
* **Answering.** While the assistant is working, the screen shows "The assistant is typing", and then the answer starts to appear word by word, not all at once. You can start reading while it is still being written.
* **New conversation.** It deletes the conversation. The assistant no longer "remembers" it, so the next question is treated as the first one.

## 5. What you see while waiting

After you send a question, the assistant first searches the documents and only then starts writing. This means there can be a short pause before the first words appear, and the status "The assistant is typing" is shown during that time. Once the first words appear, the rest follows continuously.

Some replies appear all at once. This is normal for short fixed replies, such as a greeting, and for a repeated first question whose answer was stored a short time ago. The content is of the same kind, only the way it appears is different.

## 6. What the assistant knows about you

The assistant **does not know who you are**. There is no sign-in and no profile. The conversation is tied to an anonymous signed identifier that your browser receives and that is used only to remember the current conversation, so that follow-up questions ("what about the deadlines?") can be understood.

The identifier is kept only in the current browser tab. This means:

* if you close the tab or the browser, the next time you get a new identifier and start from scratch;
* if you open the assistant in another tab, it has a separate conversation;
* with **New conversation**, the identifier changes immediately.

{% hint style="info" %}
For this reason, do not write personal data (personal ID number, student index number, passwords). The assistant answers general rules and procedures, not personal questions about your account or student file.
{% endhint %}

## 7. If it does not open or does not answer

| Symptom | Most likely cause | What to do |
|---|---|---|
| The button does not appear | the page is not fully loaded, or the script that holds the assistant's code is blocked | refresh the page (Ctrl/Cmd + R) or try another browser |
| The window opens, but there is no answer | a temporary problem with the service | try again in a few seconds, and if it continues, in a few minutes |
| "Too many requests. Wait a moment and try again." | you are sending questions too fast | wait about one minute |
| "The service is temporarily overloaded. Try again later." | the model's allowed quota has been used up | try again later |
| "The assistant works only on the UGD website." | you are using it from a page where it is not allowed | open it on the official UGD website |

These messages are shown in Macedonian in the assistant itself. The English wording here is a translation to explain what they mean.

If none of this helps, write to [danieleftimov188@gmail.com](mailto:danieleftimov188@gmail.com) with a description and, if you can, a screenshot.

Next: [Asking a question](asking-a-question.md)
