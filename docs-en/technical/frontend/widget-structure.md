---
description: "Widget structure and modules: which files exist, what each one does, how they start, and where to make a change."
---

# Widget structure and modules

[← Back to Frontend](frontend.md)

The frontend is written in TypeScript and has about 960 lines of code, divided into eight files. The biggest part (544 lines) is `ugdAgent.ts`, where the logic of the conversation itself lives. The others are small, and each has one clear job. This page explains what each widget file does, in which order they start, and where to look when something has to be checked or changed. The page is long, so it can also be used as a handbook: every section can be read on its own.

> Related: [Frontend](frontend.md) · [Embedding and release](embedding.md) · [Conversation logic](conversation-logic.md) · [Interface and accessibility](interface.md) · [Client security](client-security.md) · [Communication with the backend](backend-communication.md)

## At a glance

| Question | Short answer | Section |
|---|---|---|
| How many files does the widget have? | eight in `frontend/src`, about 960 lines in total | [1](#1-the-files) |
| Which is the biggest? | `ugdAgent.ts`, 544 lines | [6](#6-ugdagentts-the-heart-of-the-widget) |
| Where does everything start? | `main.ts`, 9 lines, four calls | [2](#2-how-it-starts) |
| Where is the backend address read? | `config.ts` | [3](#3-configts-where-the-configuration-comes-from) |
| What puts the widget on the page? | `embed.ts` and `widgetMarkup.ts` | [4](#4-embedts-what-is-inserted-into-the-page), [5](#5-widgetmarkupts-the-html-of-the-widget) |
| Where is the conversation logic? | `ugdAgent.ts` | [6](#6-ugdagentts-the-heart-of-the-widget) |
| Where is the security code? | `promptGuard.ts` and `security.ts` | [7](#7-the-protection-files) |
| What is only for development? | `localNav.ts` | [8](#8-localnavts-development-only) |
| Where do I change a text, a suggestion, a limit? | a table and five walkthroughs | [9](#9-where-to-make-a-change) |

## 1. The files

**What it is.** All the widget code is in the folder `frontend/src`. Next to it, in `frontend` there are `styles.css` (the look), `assets/` (the images), `dist/` (the packaged result), `tsconfig.json`, and `package.json`.

```text
frontend/
├── src/
│   ├── main.ts          ← entry point
│   ├── config.ts        ← configuration from the script tag
│   ├── embed.ts         ← insertion into the page
│   ├── widgetMarkup.ts  ← HTML of the widget and the suggestions
│   ├── ugdAgent.ts      ← conversation logic
│   ├── promptGuard.ts   ← protection from extracting the instructions
│   ├── security.ts      ← cleaning of addresses and links
│   └── localNav.ts      ← navigation during local development
├── dist/custom.js       ← the packaged result
├── styles.css
├── tsconfig.json
└── package.json
```

**How it works.** In short, the job of each file:

| File | Job |
|---|---|
| `main.ts` | calls the four start-up functions in the correct order; it has only 9 lines |
| `config.ts` | finds the script tag and reads the address of the backend and the place from which the styles and images are taken |
| `embed.ts` | adds to the page the styles, the icons, the widget itself, and the "Back to top" button |
| `widgetMarkup.ts` | holds the HTML of the widget as text and builds the bar with suggestions |
| `ugdAgent.ts` | opening and closing, sending questions, reading the answer, showing the sources, the session |
| `promptGuard.ts` | recognizes questions that ask for the internal instructions and answers that reveal them |
| `security.ts` | checks that addresses are safe and protects the links that open in a new tab |
| `localNav.ts` | development only: redirects the links to `ugd.edu.mk` to the local copy |

**Watch out.** The file `dist/custom.js` is a build result. It is created by `npm run build` and is the only file the page really loads (see [Embedding and release](embedding.md)).

## 2. How it starts

**What it is.** The whole widget is switched on from one small file. It contains no logic, only calls the four functions in order:

```ts
import { initFrontendSecurity } from "./security";
import { bootstrapEmbed } from "./embed";
import { initLocalNav } from "./localNav";
import { initUgdAgent } from "./ugdAgent";

bootstrapEmbed();        // 1. adds the styles and the widget to the page
initLocalNav();          // 2. local navigation (development only)
initFrontendSecurity();  // 3. protects the links on the page
initUgdAgent();          // 4. brings the widget to life
```

**How it works.** The order is important. First the HTML of the widget must exist (step 1), so that `initUgdAgent` has something to attach the buttons and the form to. If the order is turned around, `initUgdAgent` will not find the widget and will quietly finish. With `esbuild`, all the files are packed into one `custom.js`, so the page loads just one file.

```mermaid
sequenceDiagram
    participant M as main.ts
    participant E as embed.ts
    participant P as Page
    participant S as security.ts
    participant A as ugdAgent.ts
    M->>E: bootstrapEmbed()
    E->>P: styles, icons, widget HTML, "Back to top"
    M->>M: initLocalNav()
    M->>S: initFrontendSecurity()
    S->>P: protect the links
    M->>A: initUgdAgent()
    A->>P: find the elements by id, attach the listeners
```

| Step | Function | What it needs from the earlier steps |
|---|---|---|
| 1 | `bootstrapEmbed()` | nothing; it creates the widget |
| 2 | `initLocalNav()` | nothing; it only rewrites links |
| 3 | `initFrontendSecurity()` | nothing special; it protects the links on the page |
| 4 | `initUgdAgent()` | the widget HTML from step 1 |

**Watch out.** "Quietly finishes" means that no error appears in the Console, which makes a wrong order hard to notice. If the button is missing but the file loaded with status `200`, check this order first.

## 3. config.ts: where the configuration comes from

**What it is.** The widget has to know two things: where to take the styles and images from, and at which address the backend is. Both are read from the script tag that loaded the file. If they are missing, default values are used: the backend at `http://127.0.0.1:8000`, and the styles from the folder from which the script was loaded.

```ts
export type EmbedConfig = {
  assetsBase: string;   // where styles.css, fonts, images are
  apiUrl: string;       // address of the backend
};

const DEFAULT_API_URL = "http://127.0.0.1:8000";
```

**How it works.** The hardest part is finding the right script tag, because some WordPress add-ons load scripts in an unusual way. That is why three methods are tried, in order:

```ts
function findEmbedScript(): HTMLScriptElement | null {
  // 1. the script that is currently running
  if (document.currentScript instanceof HTMLScriptElement) {
    return document.currentScript;
  }
  // 2. a tag with the known id
  const byId = document.getElementById("ugd-ai-agent-script");
  if (byId instanceof HTMLScriptElement) return byId;

  // 3. the last script whose name contains custom.js
  const scripts = document.querySelectorAll<HTMLScriptElement>('script[src*="custom.js"]');
  return scripts.length ? scripts[scripts.length - 1] : null;
}
```

From the found tag, `data-api-url` and `data-assets-base` are read. If `data-assets-base` is not set, the base is taken from the address of the script itself: from `…/dist/custom.js` what remains is `…/`.

```ts
const scriptUrl = new URL(script.src, window.location.href);
const derivedBase = scriptUrl.href.replace(/dist\/[^/]+$/, "");

return {
  assetsBase: normalizeBase(script.dataset.assetsBase || derivedBase),
  apiUrl: sanitizeHttpUrl(script.dataset.apiUrl || "", apiUrl),
};
```

Here are a few inputs and what comes out:

| Input | Result |
|---|---|
| `data-api-url="https://api.example.mk/"` | `https://api.example.mk` (the slash is removed) |
| `data-api-url` missing | `http://127.0.0.1:8000` |
| `data-api-url="javascript:alert(1)"` | rejected, the default is used |
| `data-assets-base` missing, script at `https://site.mk/askugd/dist/custom.js` | `https://site.mk/askugd/` |

**Watch out.** The address of the backend always goes through `sanitizeHttpUrl`, which accepts only `http` and `https`. Even if someone sets `javascript:…` as the address, the widget rejects it and uses the default value. Together with that, the trailing slashes are removed, so `https://api.example.mk/` and `https://api.example.mk` are the same. The whole process is explained on [Embedding and release](embedding.md).

## 4. embed.ts: what is inserted into the page

**What it is.** `embed.ts` knows nothing about the conversation. It only prepares the elements. Every function of it first checks whether the element already exists, and if it does, it does nothing. That is why `bootstrapEmbed()` can safely be called several times without getting duplicate widgets.

```ts
function ensureWidget(apiUrl: string): void {
  if (document.getElementById("ugd-ai-widget")) return;   // already exists

  const mount = document.createElement("div");
  mount.innerHTML = getWidgetMarkup(apiUrl);
  const widget = mount.firstElementChild;
  if (!widget) return;

  document.body.appendChild(widget);
}
```

**How it works.** The same principle applies to the styles. Notice `?v=13` at the end of the address, which works against the cache:

```ts
const STYLESHEET_ID = "ugd-ai-agent-styles";
const WIDGET_STYLE_VERSION = "13";

function ensureStylesheet(): void {
  if (document.getElementById(STYLESHEET_ID)) return;

  const link = document.createElement("link");
  link.id = STYLESHEET_ID;
  link.rel = "stylesheet";
  link.href = `${assetUrl("styles.css")}?v=${WIDGET_STYLE_VERSION}`;
  document.head.appendChild(link);
}
```

Browsers often keep style files in the cache even after a change. When someone changes `styles.css`, they should raise `WIDGET_STYLE_VERSION` (for example to `"14"`), so the address becomes new and the browser fetches the fresh file.

In the same way, the two CSS files of Font Awesome (the icons) are added, and also the "Back to top" button, which is not part of the chat but repeats the one on `ugd.edu.mk`.

| Function | What it adds | Skipped when |
|---|---|---|
| `ensureStylesheet` | the link to `styles.css` | an element with the id `ugd-ai-agent-styles` already exists (for example printed by the WordPress plugin) |
| `ensureWidget` | the widget HTML | an element with the id `ugd-ai-widget` already exists |

**Watch out.** On WordPress the style link is normally printed by the plugin with the same id, so `ensureStylesheet` does nothing there, and the number that counts is `UGD_AI_AGENT_VERSION` in the PHP file (see [Embedding and release](embedding.md)).

## 5. widgetMarkup.ts: the HTML of the widget

**What it is.** The whole HTML of the widget is one text in the function `getWidgetMarkup`. That way there is no need for templates or extra files. In it, every important element has an `id`, and `ugdAgent.ts` finds the elements by those ids:

| id | Element |
|---|---|
| `ugd-ai-widget` | the whole widget, carries `data-open` and `data-api-url` |
| `ugd-ai-launcher` | the round button |
| `ugd-ai-panel` | the conversation window |
| `ugd-ai-intro` | the greeting |
| `ugd-ai-messages` | the place where messages are added |
| `ugd-ai-suggestions` | the bar with suggestions |
| `ugd-ai-form`, `ugd-ai-input` | the form and the writing field |
| `ugd-ai-new-chat` | the "+" button for a new conversation |

**How it works.** Every value that is inserted into the HTML goes through `escapeHtmlAttr`. This matters for the address of the backend, which could otherwise break out of the quotes and insert foreign code:

```ts
const safeApi = escapeHtmlAttr(apiUrl);
// ...
<div class="ugd-ai-widget" id="ugd-ai-widget" data-open="false" data-api-url="${safeApi}">
```

**Watch out.** The ids are a contract between two files. If an id is renamed in `widgetMarkup.ts` and not in `ugdAgent.ts` (or the other way around), the element is not found and the widget stops working without an error. Change both together, and test.

### 5.1 The suggested questions

The suggestions are two arrays, four in Macedonian and four in English. The function `interleaveSuggestions` interleaves them, so the bar alternates languages: Macedonian, English, Macedonian, English.

```ts
const SUGGESTED_QUESTIONS: Record<SuggestionLang, string[]> = {
  mk: [
    /* Macedonian: "When is the deadline to register for exams?" */
    /* Macedonian: "How much is the tuition for first cycle studies?" */
    /* Macedonian: "How do I certify a semester?" */
    /* Macedonian: "How many credits does one course carry?" */
  ],
  en: [
    "When is the deadline to register for exams?",
    "How much is the tuition for first cycle studies?",
    "How do I certify a semester?",
    "How many credits does one course carry?",
  ],
};
```

{% hint style="info" %}
In the real code, the `mk` array holds the four questions written in Macedonian (Cyrillic). Here they are replaced by comments that give their English meaning, so that the English documentation stays in one language. The `en` array is the same text as in the code.
{% endhint %}

The bar turns endlessly, so the whole content is drawn three times: one group for the animation, one for going back with the arrow, and one reserve that covers the gap. The two "duplicate" groups are hidden from screen readers and from the Tab key, so the same question is not read and focused three times:

```ts
function renderSuggestionGroup(duplicate: boolean): string {
  const chips = interleaveSuggestions()
    .map(({ lang, question }) => {
      const safe = escapeHtmlAttr(question);
      const tabindex = duplicate ? ' tabindex="-1"' : "";
      return `<button type="button" class="ugd-ai-chip" lang="${lang}" data-question="${safe}"${tabindex}>${safe}</button>`;
    })
    .join("");
  const hidden = duplicate ? ' aria-hidden="true"' : "";
  return `<div class="ugd-ai-suggestions-group"${hidden}>${chips}</div>`;
}
```

| Attribute | Why it is there |
|---|---|
| `lang="…"` | tells a screen reader which language to pronounce |
| `data-question` | the exact text of the question for that chip |
| `tabindex="-1"` on duplicates | the Tab key skips the copies |
| `aria-hidden="true"` on duplicates | screen readers skip the copies |

More about the look and accessibility is on [Interface and accessibility](interface.md).

## 6. ugdAgent.ts: the heart of the widget

This file is the biggest, and everything that is "alive" is in it. At the beginning there are a few constants that determine the limits:

```ts
const MAX_MESSAGE_LENGTH = 2000;
const MAX_SOURCES = 3;
const SESSION_KEY = "askugd.session_id";
const SESSION_ID_RE = /^[A-Za-z0-9_-]{8,64}$/;
const UGD_HOST_RE = /(^|\.)ugd\.edu\.mk$/i;
```

| Constant | Meaning |
|---|---|
| `MAX_MESSAGE_LENGTH` | the longest question the widget accepts (2000); the backend allows only 1000 |
| `MAX_SOURCES` | how many sources are shown under an answer |
| `SESSION_KEY` | the key under which the session id is kept in `sessionStorage` |
| `SESSION_ID_RE` | the allowed shape of a session id: letters, digits, `_`, `-`, 8 to 64 characters |
| `UGD_HOST_RE` | which domains a source link may point to |

### 6.1 Which source addresses are accepted

The last expression is key for the sources. It lets through only addresses whose domain is `ugd.edu.mk` or its subdomain, for example `www.ugd.edu.mk`. An address like `ugd.edu.mk.malicious.example` does not pass, because the expression requires the domain to end exactly with `ugd.edu.mk`. This is done by the function `safeSourceUrl`:

```ts
function safeSourceUrl(raw: unknown): string | null {
  if (typeof raw !== "string") return null;
  const trimmed = raw.trim();
  if (!trimmed) return null;
  try {
    const parsed = new URL(trimmed);
    if (parsed.protocol !== "https:" && parsed.protocol !== "http:") return null;
    if (!UGD_HOST_RE.test(parsed.hostname)) return null;
    return parsed.href;
  } catch {
    return null;
  }
}
```

| Address | Result | Why |
|---|---|---|
| `https://www.ugd.edu.mk/page` | accepted | a subdomain of `ugd.edu.mk` |
| `https://ugd.edu.mk/page` | accepted | the domain itself |
| `https://ugd.edu.mk.malicious.example/page` | rejected | the host does not end with `ugd.edu.mk` |
| `https://malicious.example/ugd.edu.mk` | rejected | `ugd.edu.mk` is only in the path, not in the host |
| `javascript:alert(1)` | rejected | not `http` or `https` |
| `not a url` | rejected | `new URL` throws, and the `catch` returns `null` |
| a number or `null` | rejected | not a string |

### 6.2 All the texts in one place

The messages that the student sees are collected in the object `COPY`, instead of being scattered across the code. If someone wants to change a wording, they change only that object:

```ts
const COPY = {
  open: "Open UGD assistant",
  close: "Close UGD assistant",
  newChat: "New conversation",
  greeting: "Hello 👋",
  desc: "Ask me about enrollment, deadlines, prices, credits, or administrative procedures at UGD.",
  placeholder: "Write a question...",
  send: "Send",
  typing: "The assistant is typing",
  error: "An error occurred. Check that the backend is running and try again.",
  rateLimit: "Too many requests. Wait a little and try again.",
  forbidden: "The assistant works only on the UGD website.",
  busy: "The service is temporarily overloaded. Try again later.",
  source: "Source",
  sources: "Sources",
} as const;
```

{% hint style="info" %}
In the real code these texts are in Macedonian (Cyrillic). They are translated here so that the English documentation stays in one language.
{% endhint %}

At the beginning of `setupAgent` these texts are applied to the elements: the `placeholder`, the `aria-label` of the buttons, and the text of the greeting are set. That way the HTML in `widgetMarkup.ts` and `COPY` are always brought into agreement.

### 6.3 Types

The data from the server has defined shapes, so TypeScript reports an error if a wrong field is used:

```ts
type ChatSource = {
  title: string;
  url: string | null;
  article_no: string | null;
};

type StreamEvent = {
  type?: string;       // "sources" | "token" | "redact" | "error" | "done"
  token?: string;
  message?: string;
  session_id?: string;
  sources?: unknown;
};
```

Notice that `sources` is `unknown`, not `ChatSource[]`. This is deliberate: data from the network is not trusted, so every source is checked and cleaned in `normalizeSources` before it is shown.

### 6.4 Showing messages

The assistant's answer is Markdown, and the student's question is always plain text. That difference matters for security, and it is visible in one small function:

```ts
function createTextMessage(className: string, text: string): HTMLParagraphElement {
  const el = document.createElement("p");
  el.className = className;
  if (className.includes("ugd-ai-msg-agent")) {
    el.innerHTML = renderMarkdown(text);   // the assistant's answers are Markdown
  } else {
    el.textContent = text;                 // the student's input ALWAYS as text
  }
  return el;
}
```

`renderMarkdown` first "escapes" HTML (`&`, `<`, `>`), and only then applies a small amount of formatting: bold with `**`, headings, lists with `-` and numbers, and new lines. That means that even if the model returns `<script>`, on the screen it appears as text, not as code.

| Who wrote the text | How it enters the page | Why |
|---|---|---|
| the student | `textContent` | the browser never interprets it as HTML |
| the assistant | `innerHTML` after `renderMarkdown` | formatting is needed, but `&`, `<`, `>` are escaped first |

The display scrolls to the bottom by itself. The scrolling is deliberately limited to the body of the window only, never the whole page, so the widget does not drag the UGD page:

```ts
function scrollToBottom(el: HTMLElement): void {
  requestAnimationFrame(() => {
    const cel = (el.closest(".ugd-ai-panel-body") as HTMLElement | null) ?? el;
    cel.scrollTo({ top: cel.scrollHeight, behavior: "smooth" });
  });
}
```

### 6.5 Helper functions

Around the main logic there are small functions that are repeated:

| Function | Job |
|---|---|
| `qs` | finds an element |
| `sanitizeMessageText` | cleans a question |
| `clearMessages` | deletes the conversation from the screen |
| `readSessionId`, `writeSessionId`, `clearSessionId` | the session, wrapped in `try/catch` in case `sessionStorage` is blocked |
| `wrapAgentBubble`, `createTypingIndicator`, `createSourcesEl` | build parts of the screen |

### 6.6 What the widget remembers

While the widget works, inside `setupAgent` there are only two variables that change:

```ts
let busy = false;                    // whether an answer is being awaited
let sessionId = readSessionId();     // the session id, or null
```

Everything else is either in the HTML (what is on the screen) or on the server (the history of the conversation). The widget has no memory of the conversation of its own, so there is nothing that can get out of sync. How the two variables are used is explained in [Conversation logic](conversation-logic.md).

## 7. The protection files

`promptGuard.ts` and `security.ts` are separate so that the security can be reviewed in one place, without reading the whole `ugdAgent.ts`.

### 7.1 promptGuard.ts

`promptGuard.ts` holds a list of regular expressions in Macedonian, in English, and in Latin transliteration. Before comparing, the text is normalized: it is turned to lower case, control characters are removed, and dashes, dots, and underscores become spaces. That way `system_prompt`, `system-prompt`, and `System Prompt` are treated the same.

```ts
function fold(text: string): string {
  return text
    .toLowerCase()
    .replace(_CONTROL, "")
    .replace(/[_\-./\\'"`·•]+/g, " ")
    .replace(/\s+/g, " ")
    .trim();
}

export function isLeakQuestion(text: string): boolean {
  const n = fold(text);
  if (!n) return false;
  return LEAK_QUESTION.some((re) => re.test(n));
}
```

The protection also works in the opposite direction. If the model's answer contains pieces of the internal instructions, `scrubLeakedAnswer` replaces it with a refusal before it is shown.

| Function | Direction | What it does |
|---|---|---|
| `isLeakQuestion` | student → widget | recognizes a question that asks for the internal instructions |
| `scrubLeakedAnswer` | model → widget | replaces an answer that reveals the instructions with a refusal |
| `fold` | helper | normalizes the text before it is compared |

### 7.2 security.ts

Besides `sanitizeHttpUrl` and `escapeHtmlAttr`, `security.ts` has a function that adds `rel="noopener noreferrer"` to all links with `target="_blank"`. Without it, the opened page could control the page it was opened from:

```ts
function hardenBlankLinks(): void {
  document.querySelectorAll<HTMLAnchorElement>('a[target="_blank"]').forEach((link) => {
    const rel = link.getAttribute("rel") ?? "";
    const parts = new Set(rel.split(/\s+/).filter(Boolean));
    parts.add("noopener");
    parts.add("noreferrer");
    link.setAttribute("rel", [...parts].join(" "));
  });
}
```

A `Set` is used, so an existing `rel` value is kept and no word is repeated. More about both files is on [Client security](client-security.md).

## 8. localNav.ts: development only

When the UGD page is copied and opened locally, the links in it still lead to the real site `ugd.edu.mk`. During development that is a nuisance, so this file rewrites them so that they stay on the same server. On the real site it does nothing visible.

```ts
const UGD_HOSTS = new Set(["www.ugd.edu.mk", "ugd.edu.mk"]);

export function rewriteUgdLinksToLocal(): void {
  if (location.protocol === "file:") return;

  document.querySelectorAll<HTMLAnchorElement>("a[href]").forEach((link) => {
    const url = new URL(link.href, location.href);
    if (!UGD_HOSTS.has(url.hostname)) return;
    link.href = url.pathname + url.search + url.hash;   // only the path
  });
}
```

Because WordPress menus (for example Elementor) sometimes add links later, the file also uses a `MutationObserver`, which runs the function again every time the page gets new elements.

| Situation | What `localNav.ts` does |
|---|---|
| the page is opened as `file://` | nothing |
| a link points to `ugd.edu.mk` or `www.ugd.edu.mk` | keeps only the path, query, and hash, so the link stays local |
| a link points to another site | untouched |
| the page adds links later | the observer runs the function again |

## 9. Where to make a change

This is a short help if you need a specific change:

| What you want | Where |
|---|---|
| A different text on a button or message | `COPY` in `ugdAgent.ts` |
| Different suggested questions | `SUGGESTED_QUESTIONS` in `widgetMarkup.ts` |
| A different look | `styles.css`, then raise `WIDGET_STYLE_VERSION` in `embed.ts` |
| More or fewer sources | `MAX_SOURCES` in `ugdAgent.ts` |
| A different question length | `MAX_MESSAGE_LENGTH`, and match the limit on the backend (1000 characters) |
| A new protection pattern | `LEAK_QUESTION` in `promptGuard.ts` |
| A different default backend address | `DEFAULT_API_URL` in `config.ts` |

After every change, the code is packaged and checked like this, from the `frontend` folder:

```bash
npm run build          # esbuild → dist/custom.js
npx tsc --noEmit       # type check
```

`npm run build` only packages the code and does not check types, so `tsc` has to be run separately. The whole release process is on [Embedding and release](embedding.md).

### 9.1 Four walkthroughs

**Add a suggested question.**

1. Open `widgetMarkup.ts` and find `SUGGESTED_QUESTIONS`.
2. Add the question to the `mk` array, and its translation to the `en` array, so the languages stay balanced.
3. Run `npm run build` and `npx tsc --noEmit`.
4. Open the widget and check that the new question appears in the bar.

**Change a message.**

1. Open `ugdAgent.ts` and find the key in `COPY` (for example `busy`).
2. Change the text.
3. Build, open the widget, and cause the situation (for example stop the backend to see `error`).

**Show more sources.**

1. Change `MAX_SOURCES` in `ugdAgent.ts`.
2. Build and ask a question that has several sources.
3. Check the look of the list under the answer in `styles.css`; a longer list may need more space.

**Add a protection pattern.**

1. Open `promptGuard.ts` and find `LEAK_QUESTION`.
2. Add the new expression. The text is normalized by `fold` before it is compared: it is lower case, and `_ - . / \ ' " ` · •` are already turned into spaces, so the pattern must match that form.
3. Build and ask the new question as a student, and check that the refusal appears.

## 10. Checking by hand

| # | What to check | Expected result |
|---|---|---|
| 1 | Open the page and look at the Elements panel | one element with the id `ugd-ai-widget`, and one link with the id `ugd-ai-agent-styles` |
| 2 | Reload the page several times | still exactly one widget each time, no duplicates |
| 3 | Look at the `data-api-url` attribute of the widget | it matches the address in the script tag |
| 4 | Type `<b>test</b>` as a question | the message shows the characters exactly as typed, not in bold |
| 5 | Ask a question that returns sources, and inspect the links under the answer | every link points to `ugd.edu.mk` or a subdomain |
| 6 | Look at the Console after the page loads | no red errors from `custom.js` |
| 7 | Run `npx tsc --noEmit` | prints nothing |

## 11. Known gaps

| Gap | What happens today | Proposal (not in code) |
|---|---|---|
| The widget limit is 2000, the backend limit is 1000 | a question of 1500 characters passes the widget and gets `422` from the backend | set `MAX_MESSAGE_LENGTH` to 1000 (see [Conversation logic](conversation-logic.md)) |
| The ids are a hidden contract | a renamed id breaks the widget without an error | gather the ids in one object that both files import |
| The same texts exist twice | the markup and `COPY` both hold texts such as the greeting, and they are matched at start | keep the texts only in `COPY` and fill the markup from it |
| A wrong start-up order fails quietly | no message in the Console | log a short warning when the widget is not found |

## 12. Frequently asked questions

**Why is `ugdAgent.ts` so much bigger than the others?** Because everything that changes while the widget works is in it: the conversation, the streaming, the sources, and the session. The other files only prepare things or protect them.

**Why is the HTML a text in a function and not a separate file?** So the packaged result is one file, with no extra files to load and no template system to keep.

**Can I change the order of the four start-up calls?** No. The widget HTML (`bootstrapEmbed`) must exist before `initUgdAgent` runs.

**Why is `sources` of type `unknown`?** To force every source through `normalizeSources`. TypeScript does not let `unknown` be used before it is checked.

**Is `localNav.ts` risky in production?** No. It only changes links that point to `ugd.edu.mk` into paths on the same host, which on the real site changes nothing visible.

**Where is the code that talks to the backend?** In `ugdAgent.ts`. It is explained on [Communication with the backend](backend-communication.md) and [Streaming the answer](streaming.md).

## 13. Checklist before changing the widget

- [ ] The change is in the file whose job it is (see the table in section [1](#1-the-files)).
- [ ] If an `id` was changed, it was changed in both `widgetMarkup.ts` and `ugdAgent.ts`.
- [ ] Texts for the student are in `COPY`, not scattered in the code.
- [ ] Student text still enters the page only as `textContent`.
- [ ] Data from the network is still checked before use.
- [ ] A new start-up call in `main.ts` comes after the steps it depends on.
- [ ] `npm run build` and `npx tsc --noEmit` both pass.
- [ ] If `styles.css` changed, the version number was raised (`WIDGET_STYLE_VERSION`, and `UGD_AI_AGENT_VERSION` on WordPress).

Next: [Embedding and release](embedding.md).