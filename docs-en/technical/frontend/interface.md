---
description: "Interface and accessibility of the AskUGD widget: how the window is built, how messages, sources and the bar of suggestions work, and what is done for keyboard and screen-reader users, with full code, examples, known gaps and a manual test guide."
---

# Interface and accessibility

[← Back to Frontend](frontend.md)

This page describes what the student sees and touches when they open the assistant. We go through the window from top to bottom, see how messages and sources are shown, how the bar of ready-made questions works, and what makes the widget usable without a mouse. All the HTML of the widget is in `widgetMarkup.ts`, and how it reacts to clicks and the keyboard is in `ugdAgent.ts`. Colours, sizes and animations are in `styles.css` and are not part of this page.

Every piece of code is shown with an explanation, so you can read the page without opening the project.

> Related: [Frontend](frontend.md) · [Conversation logic](conversation-logic.md) · [Embedding and release](embedding.md) · [Client security](client-security.md)

{% hint style="info" %}
In the real widget the visible texts (titles, labels, placeholders, suggestions, messages) are written in Macedonian, with some suggestions in English. On this page they are shown **translated into English**, and the places where the real code differs are marked in comments.
{% endhint %}

## At a glance

| Part | File | What matters | Accessibility |
|---|---|---|---|
| Window and root | `widgetMarkup.ts` | one root element, `ugd-ai-widget`; parts found by `id` | one place to add or remove the widget |
| Header | `widgetMarkup.ts` | logo, title, status, "+" button | decoration hidden; the button has `aria-label` and `title` |
| Greeting | `ugdAgent.ts` | the text comes from `COPY` | one source for all texts |
| Messages | `ugdAgent.ts` | the student's text as text, the answer as Markdown | the decorative avatar is hidden |
| Typing indicator | `ugdAgent.ts` | three blinking dots | `role="status"`, `aria-live`, `aria-label` |
| Auto-scroll | `ugdAgent.ts` | scrolls only the body of the window | does not drag the UGD page |
| Sources | `ugdAgent.ts` | built with `textContent`, safe links | `rel="noopener noreferrer"` |
| Input | `widgetMarkup.ts` | a real `<form>` | Enter submits, the send button has `aria-label` |
| Round button | `widgetMarkup.ts` | open and closed state | `aria-expanded`, `aria-controls`, a changing `aria-label` |
| Suggestions | both | 8 questions, a moving bar with a rewind arrow | copies hidden from readers and from Tab, `lang` on each chip |
| Keyboard | `ugdAgent.ts` | `Esc` closes, focus returns to the button | works without a mouse |

## 1. How the window is built

**What it is.** When a student opens the UGD page, they see only a round button at the bottom right. A click opens a window with, from top to bottom: a header, a middle part where the conversation happens, a bar of suggestions, and an input field at the bottom. All of it is wrapped in one root element, `ugd-ai-widget`, so the widget is easy to add to the page and remove as a whole.

```text
ugd-ai-widget
├── ugd-ai-panel           ← the window
│   ├── header             ← logo, "AskUGD", status, "+" button
│   ├── ugd-ai-intro       ← the greeting
│   ├── ugd-ai-messages    ← the conversation
│   ├── ugd-ai-suggestions ← the bar of suggestions
│   └── ugd-ai-form        ← the input field
└── ugd-ai-launcher        ← the round button
```

**How it works.** Every element that matters for the logic has its own `id`, and `ugdAgent.ts` finds the elements by exactly those `id`s. This is why the look can be changed freely, as long as the `id`s stay the same.

| `id` | What it is | Used for |
|---|---|---|
| `ugd-ai-widget` | the root | the open/closed state (`data-open`), the backend address (`data-api-url`) |
| `ugd-ai-panel` | the window | shown or hidden, controlled by the round button |
| `ugd-ai-messages` | the conversation | where messages and sources are added |
| `ugd-ai-form`, `ugd-ai-input` | the form and the field | sending a question |
| `ugd-ai-new-chat` | the "+" button | a new conversation |
| `ugd-ai-launcher` | the round button | opening and closing |

All this HTML is one long string inside the function `getWidgetMarkup`. It receives the backend address and puts it into the root element as the attribute `data-api-url`, but first it escapes it, so that a wrong address cannot break the HTML:

```ts
export function getWidgetMarkup(apiUrl: string): string {
  const logo = assetUrl("assets/udg_symbol.png");
  const launcherIcon = assetUrl("assets/ai-agent-icon.png");
  const safeApi = escapeHtmlAttr(apiUrl);
  // ...
  return `
<div class="ugd-ai-widget" id="ugd-ai-widget" data-open="false" data-api-url="${safeApi}">
  ...
</div>`.trim();
}
```

Two things to notice:

- The images are loaded through `assetUrl`, not through a fixed path, because the widget does not know in advance which server it will be hosted on.
- `data-open="false"` is the initial state: the window is closed. Later, `setOpen` only changes this attribute, and CSS shows or hides the window according to it.

{% hint style="warning" %}
**Watch out.** If someone renames `ugd-ai-form` (or any other `id` the code uses) to something else, the widget stops working, because the code will not find the element. Change the look through classes and `styles.css`, not through the `id`s.
{% endhint %}

## 2. The header

**What it is.** The header holds the UGD logo, the title "AskUGD", the text "UGD intelligent assistant – Štip" with a small green dot before it, and the "+" button for a new conversation.

**How it works.** The logo and the dot are only decoration, so they are hidden from screen readers with `aria-hidden="true"`. The image has an empty `alt=""`, which means "this is decoration, skip it". If the image had a description, the reader would read it on every opening, which would only bother the student.

```html
<header class="ugd-ai-panel-header">
  <div class="ugd-ai-panel-header-brand" aria-hidden="true">
    <img class="ugd-ai-header-logo" src="${logo}" alt="" aria-hidden="true"/>
  </div>
  <div class="ugd-ai-panel-header-text">
    <div class="ugd-ai-panel-title">AskUGD</div>
    <div class="ugd-ai-panel-status">
      <span class="ugd-ai-status-dot" aria-hidden="true"></span>
      <span class="ugd-ai-panel-status-label">UGD intelligent assistant – Štip</span>
    </div>
  </div>
  <div class="ugd-ai-panel-header-actions">
    <button type="button" class="ugd-ai-header-icon-btn ugd-ai-header-plus"
            id="ugd-ai-new-chat" aria-label="New conversation" title="New conversation">+</button>
  </div>
</header>
```

The "+" button has two descriptions:

| Attribute | Who uses it | What it does |
|---|---|---|
| `aria-label` | a screen reader | is read aloud as the name of the button |
| `title` | a mouse user | appears as a small tooltip when the cursor stops over the button |

Both are needed, because the sign "+" alone does not tell the user what will happen if they press it. The button clears the screen and forgets the session, as explained in [Conversation logic](conversation-logic.md).

## 3. The greeting and the conversation

**What it is.** While the conversation is empty, a short greeting is shown in the middle: "Hello 👋" and a sentence saying what can be asked. As soon as the student sends the first question, the greeting hides, and the question and the answer are added to `ugd-ai-messages`. The "New conversation" button brings the greeting back.

**How it works.** The greeting text exists in two places. Once it is in the HTML, as an initial value, and once in the object `COPY`. At startup `setupAgent` overwrites the HTML with the values from `COPY`, so **the only real source is `COPY`**:

```ts
const introDesc = introEl?.querySelector(".ugd-ai-desc");
if (introDesc) introDesc.textContent = COPY.desc;
const introGreeting = introEl?.querySelector(".ugd-ai-greeting");
if (introGreeting) introGreeting.textContent = COPY.greeting;
```

This small step makes sense. If a second language is ever added, all texts change in one place and the HTML does not need to be touched. The same is done for the input field, the send button and the "+" button: their `aria-label` and `placeholder` are set from `COPY`.

| Text | Where it comes from |
|---|---|
| the greeting and the description | `COPY.greeting`, `COPY.desc` |
| the typing indicator label | `COPY.typing` |
| the sources label | `COPY.source` (one) and `COPY.sources` (several) |
| `aria-label` and `placeholder` of the form and the buttons | `COPY` |

## 4. Messages

### 4.1 The rows and the avatar

**What it is.** Every message in the conversation is one row, wrapped in a function that adds an avatar to it. The user's messages are shown on one side, and the assistant's answers on the other. The avatar is the small UGD logo before the answer. It is decorative, so it again has an empty `alt` and `aria-hidden`:

```ts
function createAgentAvatar(): HTMLImageElement {
  const img = document.createElement("img");
  img.className = "ugd-ai-avatar";
  img.src = assetUrl("assets/udg_symbol.png");
  img.alt = "";
  img.setAttribute("aria-hidden", "true");
  return img;
}

function wrapAgentBubble(content: HTMLElement): HTMLDivElement {
  const row = document.createElement("div");
  row.className = "ugd-ai-msg-row ugd-ai-msg-row-agent";
  row.appendChild(createAgentAvatar());
  row.appendChild(content);
  return row;
}
```

### 4.2 Text and Markdown

**How it works.** When the message itself is created, there is one difference that is very important for security. The assistant's answer is Markdown and is turned into HTML, while the student's question is never turned into HTML but is placed as plain text. So if a student writes `<script>alert(1)</script>`, exactly that text appears on the screen and nothing is executed:

```ts
function createTextMessage(className: string, text: string): HTMLParagraphElement {
  const el = document.createElement("p");
  el.className = className;
  if (className.includes("ugd-ai-msg-agent")) {
    el.innerHTML = renderMarkdown(text);   // the assistant's answers are Markdown
  } else {
    el.textContent = text;                 // the student's input is ALWAYS text
  }
  return el;
}
```

The difference is `innerHTML` versus `textContent`. The first interprets the text as HTML, the second never does. That is why `renderMarkdown`, before it applies any formatting, first replaces the characters `&`, `<` and `>`, and only then changes the asterisks, headings and lists:

```ts
function renderMarkdown(text: string): string {
  const escaped = text
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
  return escaped
    .replace(/\*\*(.+?)\*\*/g, "<strong>$1</strong>")
    .replace(/^#{1,4}\s+(.*)$/gm, "<strong>$1</strong>")
    .replace(/^\s*[-•]\s+(.*)$/gm, "&nbsp;&nbsp;• $1")
    .replace(/^\s*(\d+)\.\s+(.*)$/gm, "&nbsp;&nbsp;$1. $2")
    .replace(/\n/g, "<br>");
}
```

This is deliberately simple. It is not full Markdown, only what the assistant uses:

| In the answer | Shown as |
|---|---|
| `**text**` | bold text |
| `# Heading` (one to four `#`) | bold text (no real headings) |
| `- item` or `• item` | an indented bullet line |
| `1. item` | an indented numbered line |
| a new line | a line break |

Because HTML is escaped first, the model cannot insert code even if it wanted to. The full reasoning, with examples, is in [Client security](client-security.md).

### 4.3 The "The assistant is typing" indicator

**What it is.** While the first part of the answer is awaited, three blinking dots are shown instead of text.

**How it works.** The dots are made so that a screen reader also knows what they mean. They are three empty `span` elements animated by CSS. A reader would read three empty elements, so the container carries the meaning instead: its `aria-label` says "The assistant is typing".

```ts
function createTypingIndicator(): HTMLDivElement {
  const typingEl = document.createElement("div");
  typingEl.className = "ugd-ai-typing";
  typingEl.setAttribute("role", "status");
  typingEl.setAttribute("aria-live", "polite");
  typingEl.setAttribute("aria-label", COPY.typing);
  for (let i = 0; i < 3; i += 1) {
    typingEl.appendChild(document.createElement("span"));
  }
  return typingEl;
}
```

| Attribute | Effect |
|---|---|
| `role="status"` | tells the reader this is a status message |
| `aria-live="polite"` | announce it when it appears, but without interrupting what is already being read |
| `aria-label` | the text that is read instead of three empty elements |

### 4.4 Automatic scrolling

**What it is.** When new text arrives, the conversation moves down by itself, so the student always sees the last part.

**How it works.** This looks simple, but there was a problem. The first version walked up through the element's parents and scrolled the first one that can scroll, and sometimes that was the whole UGD page, which was pulled down. So the scrolling is now limited exactly to the body of the window, and never to the page:

```ts
function scrollToBottom(el: HTMLElement): void {
  requestAnimationFrame(() => {
    const cel = (el.closest(".ugd-ai-panel-body") as HTMLElement | null) ?? el;
    cel.scrollTo({ top: cel.scrollHeight, behavior: "smooth" });
  });
}
```

| Part | Why |
|---|---|
| `closest(".ugd-ai-panel-body")` | finds the body of the window; if for some reason it is missing, the messages themselves are scrolled |
| `requestAnimationFrame` | waits for the browser to draw the new message before the height is calculated, otherwise the scrolling would stop one message early |
| `behavior: "smooth"` | a gentle movement instead of a jump |

{% hint style="warning" %}
**Watch out.** Never scroll "the first scrollable parent". On a page that is not ours, that can be the UGD page itself, and the student would lose their place.
{% endhint %}

## 5. The sources under the answer

**What it is.** When the answer ends, a small list of sources appears under it. It starts with the label "Source" (if there is one) or "Sources" (if there are more), then a list. Every source with a safe link is clickable, and one without a link is plain text. If the source has an article number, it is added in brackets, for example "Study Regulations (Article 12)".

```ts
function createSourcesEl(sources: ChatSource[]): HTMLDivElement {
  const wrap = document.createElement("div");
  wrap.className = "ugd-ai-sources";
  const label = document.createElement("span");
  label.className = "ugd-ai-sources-label";
  label.textContent = sources.length === 1 ? COPY.source : COPY.sources;
  const list = document.createElement("ul");
  for (const src of sources) {
    const li = document.createElement("li");
    const caption = src.article_no ? `${src.title} (${src.article_no})` : src.title;
    if (src.url) {
      const link = document.createElement("a");
      link.href = src.url;
      link.target = "_blank";
      link.rel = "noopener noreferrer";
      link.textContent = caption;
      li.appendChild(link);
    } else {
      li.textContent = caption;
    }
    list.appendChild(li);
  }
  wrap.appendChild(label);
  wrap.appendChild(list);
  return wrap;
}
```

**How it works.** Everything is created with `createElement` and `textContent`, not by assembling HTML text. So the title of a source, even if it contains strange characters, can never turn into code. The links open in a new tab and have `rel="noopener noreferrer"`, so the new page cannot control this one. Which links are allowed at all is decided earlier, in `safeSourceUrl` (see [Client security](client-security.md)).

| Case | What the student sees |
|---|---|
| one source with a link | the label "Source", and one clickable line |
| several sources | the label "Sources", and a list (at most three) |
| a source without a safe link | the title as plain text, not clickable |
| a source with an article number | the title and the number in brackets, e.g. "Study Regulations (Article 12)" |

## 6. The input field

**What it is.** At the bottom there is a plain HTML form with one text field and a send button.

**How it works.** That is a deliberate and important decision. Because it is a real `<form>`, pressing Enter submits the question automatically, with no special keyboard code. The suggestions use the same form, so every question, however it was entered, goes through the same path.

```html
<form class="ugd-ai-footer-form" id="ugd-ai-form">
  <div class="ugd-ai-input-wrap">
    <input id="ugd-ai-input" type="text" autocomplete="off"
           maxlength="1000" placeholder="Write a question..."/>
    <button type="submit" class="ugd-ai-send" aria-label="Send">
      <svg ... aria-hidden="true">...</svg>
    </button>
  </div>
</form>
```

| Detail | Why |
|---|---|
| a real `<form>` | Enter submits with no extra code |
| `aria-label="Send"` | the button is only an icon (a paper plane), so without a label a screen reader would not know what it is |
| `aria-hidden="true"` on the SVG | the icon is not read twice |
| `autocomplete="off"` | turns off the browser's suggestions of previously typed values, which would get in the way in a chat |

{% hint style="warning" %}
**Watch out: two limits.** The HTML says `maxlength="1000"`, but as soon as the widget starts, `setupAgent` overwrites it with 2000: `input.maxLength = MAX_MESSAGE_LENGTH;`. The backend accepts at most 1000 characters. So a student can write up to 2000 characters, but a question longer than 1000 gets a `422` error. In practice few people write that long, but the mismatch exists and is described in [Client security](client-security.md).
{% endhint %}

## 7. The round button

**What it is.** The button in the corner has two icons: one for a closed window (the image `ai-agent-icon.png`) and one for an open window (the sign ✕). CSS shows only the one that matches the state.

**How it works.** The most important part is that the attributes of the button tell a screen reader what is happening:

```html
<button type="button" class="ugd-ai-launcher" id="ugd-ai-launcher"
        aria-expanded="false" aria-controls="ugd-ai-panel"
        aria-label="Open the UGD assistant">
  <span class="ugd-ai-launcher-open" aria-hidden="true">
    <img class="ugd-ai-launcher-icon" src="${launcherIcon}" alt="" aria-hidden="true"/>
  </span>
  <span class="ugd-ai-launcher-close" aria-hidden="true">✕</span>
</button>
```

| Attribute | Meaning |
|---|---|
| `aria-expanded` | whether the window is open (`false` or `true`) |
| `aria-controls` | which element the button controls (`ugd-ai-panel`) |
| `aria-label` | changes between "Open the UGD assistant" and "Close the UGD assistant" on every opening and closing |

| State | `aria-expanded` | `aria-label` | Icon shown |
|---|---|---|---|
| closed | `false` | "Open the UGD assistant" | the image |
| open | `true` | "Close the UGD assistant" | ✕ |

The two icons inside are hidden, because the real description is carried by the button itself. The function `setOpen`, which changes all these attributes at once, is explained in [Conversation logic](conversation-logic.md).

## 8. The bar of suggestions

### 8.1 What it is

Under the conversation there is a bar of ready-made questions, so the student does not have to start from an empty field. There are eight in total: four in Macedonian and four in English. Clicking a suggestion puts the question into the field and sends it, exactly as if the student had written it.

| # | Language | Question |
|---|---|---|
| 1 | Macedonian | When is the deadline to register for exams? |
| 2 | Macedonian | How much is the tuition for the first cycle? |
| 3 | Macedonian | How is a semester certified? |
| 4 | Macedonian | How many credits does a course carry? |
| 5 | English | When is the deadline to register for exams? |
| 6 | English | How much is the tuition for first cycle studies? |
| 7 | English | How do I certify a semester? |
| 8 | English | How many credits does one course carry? |

The suggestions are two plain arrays in `widgetMarkup.ts`. The function `interleaveSuggestions` interleaves them so that the bar alternates languages (Macedonian, English, Macedonian, English), and no language dominates:

```ts
const SUGGESTED_QUESTIONS: Record<SuggestionLang, string[]> = {
  mk: [
    // Macedonian in the real code; translated here:
    "When is the deadline to register for exams?",
    "How much is the tuition for the first cycle?",
    "How is a semester certified?",
    "How many credits does a course carry?",
  ],
  en: [
    "When is the deadline to register for exams?",
    "How much is the tuition for first cycle studies?",
    "How do I certify a semester?",
    "How many credits does one course carry?",
  ],
};

function interleaveSuggestions(): Suggestion[] {
  const { mk, en } = SUGGESTED_QUESTIONS;
  const out: Suggestion[] = [];
  for (let i = 0; i < Math.max(mk.length, en.length); i += 1) {
    if (mk[i]) out.push({ lang: "mk", question: mk[i] });
    if (en[i]) out.push({ lang: "en", question: en[i] });
  }
  return out;
}
```

The resulting order is: Macedonian 1, English 1, Macedonian 2, English 2, and so on.

### 8.2 Three groups, and why

The bar moves by itself, endlessly, and the student can also move it back by hand with the arrow on the left. To keep the movement continuous and avoid a gap at the end, the whole content is drawn **three times**: one group for the animation, one for the rewind and one spare. Only the first group is real. The other two are copies, so they must be hidden. Otherwise a screen reader would read the same question three times, and the Tab key would stop on all three copies:

```ts
function renderSuggestionGroup(duplicate: boolean): string {
  const chips = interleaveSuggestions()
    .map(({ lang, question }) => {
      const safe = escapeHtmlAttr(question);
      const tabindex = duplicate ? ' tabindex="-1"' : "";
      return `<button type="button" class="ugd-ai-chip" lang="${lang}"
              data-question="${safe}"${tabindex}>${safe}</button>`;
    })
    .join("");
  const hidden = duplicate ? ' aria-hidden="true"' : "";
  return `<div class="ugd-ai-suggestions-group"${hidden}>${chips}</div>`;
}

const chips = `${renderSuggestionGroup(false)}${renderSuggestionGroup(true)}${renderSuggestionGroup(true)}`;
```

| What | Effect |
|---|---|
| `aria-hidden="true"` on a copy | the screen reader skips it |
| `tabindex="-1"` on the buttons of a copy | the Tab key skips them |
| `lang="mk"` or `lang="en"` on each chip | the reader knows which pronunciation to use |
| `escapeHtmlAttr(question)` | even if a suggestion contains quotes or `<`, it cannot break the HTML |

### 8.3 The rewind arrow

The harder part is the arrow on the left. The bar already moves with a CSS animation, and the arrow has to add a second, independent shift. The solution is one idea: **because the content repeats every "period", a shift by a whole period is invisible to the eye.** So as soon as the shift goes past the period, it quietly returns into range, and the bar never leaves a gap.

**Step 1: measuring the period.** `initSuggestionRewind` first measures the period, that is, the width of one group plus the gap between the buttons. The measuring is repeated after the fonts load (`document.fonts.ready`), because the width of the buttons depends on them, and every time the size changes (`ResizeObserver`). If the panel is closed, the width is zero and the measuring is skipped:

```ts
const measure = (): void => {
  const width = group.getBoundingClientRect().width;
  if (width <= 0) return;                          // closed panel: no width
  const gap = parseFloat(getComputedStyle(track).columnGap) || 0;
  const next = width + gap;                        // one period
  if (next === period) return;
  period = next;
  shift = -period;
  applyShift(false);
};

measure();
document.fonts?.ready.then(measure).catch(() => undefined);
new ResizeObserver(measure).observe(group);
```

**Step 2: the arrow and the quiet return.** Every click shifts the bar by `SUGGESTION_STEP` (260 pixels). As soon as the shift ends and goes out of range, one period is subtracted **without animation**:

```ts
const SUGGESTION_STEP = 260;     // how many pixels back per click

prevBtn.addEventListener("click", () => {
  if (period <= 0) return;
  shift += SUGGESTION_STEP;
  applyShift(true);                                // with animation
});

shiftEl.addEventListener("transitionend", (e) => {
  if (e.propertyName !== "transform" || shift < 0) return;
  shift -= period;                                 // quietly back into range
  applyShift(false);                               // without animation
});
```

**An example with numbers** (illustrative). Say one period is 1200 px, so after measuring, `shift = -1200`.

| Event | `shift` | What happens |
|---|---|---|
| after measuring | -1200 | the starting position |
| click 1 | -940 | moves back 260 px, with animation |
| click 2 | -680 | moves back again |
| … after several clicks | 100 | out of range (≥ 0) |
| `transitionend` | 100 − 1200 = -1100 | quietly returns by one period, without animation; the picture looks the same |

For the student all this is simple: they press the arrow and the bar goes back a little, as many times as they want, and never ends up empty.

{% hint style="warning" %}
**Watch out.** The period depends on the real width of the chips. If you change the font, the suggestions or the gap in `styles.css`, the code re-measures by itself, but the **three groups must stay identical**, otherwise the quiet return would show a visible jump.
{% endhint %}

## 9. Accessibility

### 9.1 Keyboard

The widget is built to be usable with both a keyboard and a screen reader.

| Action | How |
|---|---|
| open the window | Enter or Space on the round button (every `<button>` does that, with no special code) |
| move between elements | Tab (the copies of suggestions are skipped) |
| send a question | Enter in the field (a real `<form>`) |
| close the window | `Esc` |

When the window closes, the focus returns to the button, so the student does not get lost on the page. When it opens, the cursor goes straight to the input field:

```ts
document.addEventListener("keydown", (e) => {
  if (e.key !== "Escape" || !isOpen()) return;
  e.preventDefault();
  setOpen(false);
  launcher.focus();
});
```

### 9.2 Screen readers

What is done for screen readers, in one place:

| Where | What is done |
|---|---|
| the window | `aria-hidden` that changes with the state |
| the round button | `aria-expanded` and `aria-controls`, and a label that changes |
| icon-only buttons | an `aria-label` on each ("+", send) |
| decorative images | an empty `alt` or `aria-hidden` |
| the input field | an `aria-label`, because it has no visible label |
| the typing indicator | `role="status"` and `aria-live="polite"` |
| suggestions | `lang` for correct pronunciation; copies hidden |
| error messages | written in plain language, and they say what to do, for example "Wait a moment and try again" |

### 9.3 Known gaps

Two things are not done yet, and it is better to state them openly:

| Gap | Effect | Fix |
|---|---|---|
| the messages container (`ugd-ai-messages`) has no `aria-live` | new answers are not announced automatically by a screen reader, only the typing indicator is | add `aria-live="polite"` to the container |
| the window is a plain `<section>` without `role="dialog"` and without `aria-label` | a screen reader does not announce it as a dialog | add `role="dialog"` and an `aria-label` |

Both are solved with a few attributes in `widgetMarkup.ts`, without changing the logic:

```html
<div class="ugd-ai-thread" id="ugd-ai-messages" aria-live="polite"></div>
```

### 9.4 How to test it by hand

1. **Keyboard only.** Put the mouse aside. Press Tab until the round button is focused, open the window with Enter, write a question and send it with Enter, then close with `Esc`. The focus must return to the round button.
2. **Tab order.** While the window is open, press Tab repeatedly. You must not stop on the same suggestion three times.
3. **Screen reader.** Turn on VoiceOver (macOS) or NVDA (Windows). Check that the round button says whether the window is open, that the "+" and send buttons have names, and that the typing indicator is announced.
4. **Zoom.** Zoom the page to 200%. The window and the input field must stay usable.

## 10. Where to make a change

| I want to change… | Where |
|---|---|
| the greeting or the text in the field | `COPY` in `ugdAgent.ts` |
| the title and the status in the header | the header in `widgetMarkup.ts` |
| the suggested questions | `SUGGESTED_QUESTIONS` in `widgetMarkup.ts` |
| how far the bar goes back per click | `SUGGESTION_STEP` in `ugdAgent.ts` |
| how many sources are shown | `MAX_SOURCES` |
| the look | `styles.css`, then increase the version number (see [Embedding and release](embedding.md)) |
| so that new answers are read aloud | add `aria-live="polite"` to `ugd-ai-messages` |

**Checklist before changing the interface.**

- [ ] The `id`s that `ugdAgent.ts` uses were not renamed.
- [ ] A new icon-only button has an `aria-label`, and a decorative image has an empty `alt`.
- [ ] A new text is added to `COPY`, not only to the HTML.
- [ ] A new suggestion has a `lang`, goes through `escapeHtmlAttr`, and exists in all three groups.
- [ ] I tested with the keyboard only (Tab, Enter, `Esc`).
- [ ] After a change in `styles.css`, the style version number was increased.

Next: [Client security](client-security.md).