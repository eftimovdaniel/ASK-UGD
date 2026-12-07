---
description: "Структура и модули на виџетот: кои датотеки постојат, што прави секоја, како се поврзани и каде да се менува"
---

# Структура и модули

[← Назад на Frontend](frontend.md)

Frontend-от е напишан во TypeScript и има околу 960 реда код, поделени на осум датотеки. Најголемиот дел (544 реда) е `ugdAgent.ts`, каде е логиката на самиот разговор. Останатите се мали и секоја има една јасна задача. Оваа страница објаснува што прави секоја датотека, во каков редослед се вклучуваат и каде да гледате кога ќе треба нешто да се провери или смени. Страницата е подолга, па може да ја користите и како прирачник: секој дел може да се чита одделно.

## Датотеките

Целиот код е во папката `frontend/src`. Покрај неа, во `frontend` стојат `styles.css` (изгледот), `assets/` (сликите), `dist/` (пакуваниот резултат), `tsconfig.json` и `package.json`.

```text
frontend/
├── src/
│   ├── main.ts          ← влезна точка
│   ├── config.ts        ← конфигурација од script тагот
│   ├── embed.ts         ← вметнување во страницата
│   ├── widgetMarkup.ts  ← HTML на виџетот и предлозите
│   ├── ugdAgent.ts      ← логика на разговорот
│   ├── promptGuard.ts   ← заштита од извлекување на инструкции
│   ├── security.ts      ← чистење на адреси и линкови
│   └── localNav.ts      ← навигација при локален развој
├── dist/custom.js       ← пакуваниот резултат
├── styles.css
├── tsconfig.json
└── package.json
```

Накусо, задачата на секоја датотека:

| Датотека | Задача |
| --- | --- |
| `main.ts` | Ги вика четирите стартни функции по правилен редослед. Има само 9 реда. |
| `config.ts` | Го наоѓа script тагот и ја чита адресата на backend-от и местото од каде се земаат стиловите и сликите. |
| `embed.ts` | Ги додава во страницата стиловите, иконите, самиот виџет и копчето „Нагоре“. |
| `widgetMarkup.ts` | Содржи HTML на виџетот како текст и ја гради лентата со предлози. |
| `ugdAgent.ts` | Отворање и затворање, испраќање на прашања, читање на одговорот, прикажување на изворите, сесијата. |
| `promptGuard.ts` | Препознава прашања што бараат внатрешни инструкции и одговори што ги откриваат. |
| `security.ts` | Проверува дали адресите се безбедни и ги заштитува линковите што се отвораат во нов таб. |
| `localNav.ts` | Само за развој: линковите кон `ugd.edu.mk` ги пренасочува кон локалната копија. |

## Како започнува

Целиот виџет се вклучува од една мала датотека. Таа не содржи логика, само ги вика четирите функции по ред:

```ts
import { initFrontendSecurity } from "./security";
import { bootstrapEmbed } from "./embed";
import { initLocalNav } from "./localNav";
import { initUgdAgent } from "./ugdAgent";

bootstrapEmbed();        // 1. ги додава стиловите и виџетот во страницата
initLocalNav();          // 2. локална навигација (само при развој)
initFrontendSecurity();  // 3. ги заштитува линковите на страницата
initUgdAgent();          // 4. го оживува виџетот
```

Редоследот е важен. Прво мора да постои HTML на виџетот (чекор 1), за потоа `initUgdAgent` да има на што да ги закачи копчињата и формуларот. Ако се сврти, `initUgdAgent` нема да го најде виџетот и тивко ќе заврши. Со `esbuild` сите датотеки се пакуваат во еден `custom.js`, па страницата вчитува само еден фајл.

## config.ts: од каде се зема конфигурацијата

Виџетот мора да знае две работи: од каде да ги земе стиловите и сликите и на која адреса е backend-от. Двете се читаат од script тагот што ја вчитал датотеката. Ако ги нема, се користат претпоставени вредности: backend на `http://127.0.0.1:8000`, а стиловите од папката од која е вчитана скриптата.

```ts
export type EmbedConfig = {
  assetsBase: string;   // каде се styles.css, фонтови, слики
  apiUrl: string;       // адреса на backend-от
};

const DEFAULT_API_URL = "http://127.0.0.1:8000";
```

Најтешкиот дел е да се најде вистинскиот script таг, бидејќи некои WordPress додатоци ги вчитуваат скриптите на необичен начин. Затоа се пробуваат три начини по ред:

```ts
function findEmbedScript(): HTMLScriptElement | null {
  // 1. скриптата што моментално се извршува
  if (document.currentScript instanceof HTMLScriptElement) {
    return document.currentScript;
  }
  // 2. таг со познат id
  const byId = document.getElementById("ugd-ai-agent-script");
  if (byId instanceof HTMLScriptElement) return byId;

  // 3. последната скрипта чие име содржи custom.js
  const scripts = document.querySelectorAll<HTMLScriptElement>('script[src*="custom.js"]');
  return scripts.length ? scripts[scripts.length - 1] : null;
}
```

Од најдениот таг се читаат `data-api-url` и `data-assets-base`. Ако `data-assets-base` не е зададен, базата се извлекува од самата адреса на скриптата: од `…/dist/custom.js` останува `…/`.

```ts
const scriptUrl = new URL(script.src, window.location.href);
const derivedBase = scriptUrl.href.replace(/dist\/[^/]+$/, "");

return {
  assetsBase: normalizeBase(script.dataset.assetsBase || derivedBase),
  apiUrl: sanitizeHttpUrl(script.dataset.apiUrl || "", apiUrl),
};
```

Адресата на backend-от секогаш минува низ `sanitizeHttpUrl`, која прифаќа само `http` и `https`. Дури и ако некој постави `javascript:…` како адреса, виџетот тоа го отфрла и ја користи претпоставената вредност. Заедно со тоа ги симнува и завршните коси црти, па `https://api.example.mk/` и `https://api.example.mk` се исто. Целиот процес е објаснет и на страницата [Вградување и пуштање](vgraduvanje.md).

## embed.ts: што се вметнува во страницата

`embed.ts` не знае ништо за разговорот, само ги подготвува елементите. Секоја негова функција најпрвин проверува дали елементот веќе постои, па ако постои, не прави ништо. Затоа `bootstrapEmbed()` може безбедно да се повика повеќе пати без да се добијат дупли виџети.

```ts
function ensureWidget(apiUrl: string): void {
  if (document.getElementById("ugd-ai-widget")) return;   // веќе постои

  const mount = document.createElement("div");
  mount.innerHTML = getWidgetMarkup(apiUrl);
  const widget = mount.firstElementChild;
  if (!widget) return;

  document.body.appendChild(widget);
}
```

Истиот принцип важи за стиловите. Забележете го `?v=13` на крајот од адресата, кој служи против кешот:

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

Прелистувачите често ги чуваат стилските датотеки во кешот и по промената. Кога некој ќе го смени `styles.css`, треба да го зголеми `WIDGET_STYLE_VERSION` (на пример на `"14"`), за адресата да стане нова и прелистувачот да го повлече свежиот фајл.

На ист начин се додаваат двата CSS фајлови на Font Awesome (иконите) и копчето „Нагоре“, кое не е дел од чатот, туку го повторува она на `ugd.edu.mk`.

## widgetMarkup.ts: HTML на виџетот

Целиот HTML на виџетот е еден текст во функцијата `getWidgetMarkup`. Така нема потреба од шаблони и од дополнителни датотеки. Во него секој важен елемент има `id`, а `ugdAgent.ts` по тие `id` ги наоѓа елементите:

| id | Елемент |
| --- | --- |
| `ugd-ai-widget` | Целиот виџет, носи `data-open` и `data-api-url` |
| `ugd-ai-launcher` | Кружното копче |
| `ugd-ai-panel` | Прозорецот за разговор |
| `ugd-ai-intro` | Поздравот |
| `ugd-ai-messages` | Местото каде се додаваат пораките |
| `ugd-ai-suggestions` | Лентата со предлози |
| `ugd-ai-form`, `ugd-ai-input` | Формуларот и полето за пишување |
| `ugd-ai-new-chat` | Копчето „+“ за нов разговор |

Секоја вредност што се вметнува во HTML минува низ `escapeHtmlAttr`. Тоа е важно за адресата на backend-от, која инаку би можела да ги скрши наводниците и да вметне туѓ код:

```ts
const safeApi = escapeHtmlAttr(apiUrl);
// ...
<div class="ugd-ai-widget" id="ugd-ai-widget" data-open="false" data-api-url="${safeApi}">
```

### Предлозите за прашања

Предлозите се две низи, четири на македонски и четири на англиски. Функцијата `interleaveSuggestions` ги преплетува, па лентата редува јазици: македонско, англиско, македонско, англиско.

```ts
const SUGGESTED_QUESTIONS: Record<SuggestionLang, string[]> = {
  mk: [
    "Кога е рокот за пријава на испити?",
    "Колку изнесува школарината за прв циклус?",
    "Како се заверува семестар?",
    "Колку кредити носи еден предмет?",
  ],
  en: [
    "When is the deadline to register for exams?",
    "How much is the tuition for first cycle studies?",
    "How do I certify a semester?",
    "How many credits does one course carry?",
  ],
};
```

Лентата се врти бесконечно, па целата содржина се исцртува трипати: една група за анимацијата, една за враќањето назад со стрелката и една резерва што ја покрива празнината. Двете „дупликат“ групи се скриени од читачите на екран и од табулаторот, за да не се чита и фокусира истото прашање три пати:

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

Повеќе за изгледот и пристапноста е на страницата [Интерфејс и пристапност](interfejs.md).

## ugdAgent.ts: срцето на виџетот

Оваа датотека е најголема и во неа е сè што е „живо“. На почетокот има неколку константи што ги одредуваат ограничувањата:

```ts
const MAX_MESSAGE_LENGTH = 2000;
const MAX_SOURCES = 3;
const SESSION_KEY = "askugd.session_id";
const SESSION_ID_RE = /^[A-Za-z0-9_-]{8,64}$/;
const UGD_HOST_RE = /(^|\.)ugd\.edu\.mk$/i;
```

Последниот израз е клучен за изворите. Тој пропушта само адреси чиј домен е `ugd.edu.mk` или негов поддомен, на пример `www.ugd.edu.mk`. Адреса како `ugd.edu.mk.злонамерно.com` не поминува, бидејќи изразот бара доменот да завршува точно на `ugd.edu.mk`. Тоа го прави функцијата `safeSourceUrl`:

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

### Сите текстови на едно место

Пораките што ги гледа студентот се собрани во објектот `COPY`, наместо да бидат расфрлани низ кодот. Ако некој сака да ја смени формулацијата, го менува само тој објект:

```ts
const COPY = {
  open: "Отвори УГД асистент",
  close: "Затвори УГД асистент",
  newChat: "Нов разговор",
  greeting: "Здраво 👋",
  desc: "Прашај ме за упис, рокови, цени, кредити или административни постапки на УГД.",
  placeholder: "Напишете прашање...",
  send: "Испрати",
  typing: "Асистентот пишува",
  error: "Се појави грешка. Проверете дали backend-от работи и обидете се повторно.",
  rateLimit: "Премногу барања. Почекајте малку и обидете се повторно.",
  forbidden: "Асистентот работи само на страницата на УГД.",
  busy: "Сервисот е привремено преоптоварен. Обидете се подоцна.",
  source: "Извор",
  sources: "Извори",
} as const;
```

На почетокот на `setupAgent` овие текстови се применуваат на елементите: поставуваат се `placeholder`, `aria-label` на копчињата и текстот на поздравот. Така HTML-от во `widgetMarkup.ts` и `COPY` секогаш се усогласуваат.

### Типови

Податоците од серверот имаат дефинирани облици, па TypeScript јавува грешка ако се користи погрешно поле:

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

Забележете дека `sources` е `unknown`, а не `ChatSource[]`. Тоа е намерно: податоците од мрежата не се веруваат, па секој извор се проверува и чисти во `normalizeSources` пред да се прикаже.

### Прикажување на пораки

Одговорот на асистентот е Markdown, а прашањето на студентот е секогаш обичен текст. Таа разлика е важна за безбедноста и се гледа во една мала функција:

```ts
function createTextMessage(className: string, text: string): HTMLParagraphElement {
  const el = document.createElement("p");
  el.className = className;
  if (className.includes("ugd-ai-msg-agent")) {
    el.innerHTML = renderMarkdown(text);   // одговорите на асистентот се Markdown
  } else {
    el.textContent = text;                 // влезот на студентот СЕКОГАШ како текст
  }
  return el;
}
```

`renderMarkdown` прво го „ескејпира“ HTML (`&`, `<`, `>`), па дури потоа применува мало форматирање: задебелување со `**`, наслови, списоци со `-` и бројки, и нови редови. Тоа значи дека дури и ако моделот врати `<script>`, на екранот ќе се појави како текст, а не како код.

Прикажувањето се автоматски скролува до дното. Скролањето е намерно ограничено само на телото на прозорецот, никогаш на целата страница, за да виџетот не ја влече страницата на УГД:

```ts
function scrollToBottom(el: HTMLElement): void {
  requestAnimationFrame(() => {
    const cel = (el.closest(".ugd-ai-panel-body") as HTMLElement | null) ?? el;
    cel.scrollTo({ top: cel.scrollHeight, behavior: "smooth" });
  });
}
```

### Помошни функции

Околу главната логика има мали функции што се повторуваат: `qs` (наоѓање елемент), `sanitizeMessageText` (чистење на прашање), `clearMessages` (бришење на разговорот), `readSessionId`, `writeSessionId` и `clearSessionId` (сесијата, обвиткана во `try/catch` ако `sessionStorage` е блокиран) и функциите што градат дел од екранот, како `wrapAgentBubble`, `createTypingIndicator` или `createSourcesEl`.

### Што помни виџетот

Додека виџетот работи, внатре во `setupAgent` постојат само две променливи што се менуваат:

```ts
let busy = false;                    // дали се чека одговор
let sessionId = readSessionId();     // идентификатор на сесијата или null
```

Сè друго е или во HTML (што е на екранот) или на серверот (историјата на разговорот). Виџетот нема своја меморија за разговорот, па нема што да се расинхронизира. Како се користат двете променливи е објаснето во [Логика на разговорот](logika-na-razgovor.md).

## Заштитните датотеки

`promptGuard.ts` и `security.ts` се засебни за безбедноста да може да се прегледа на едно место, без да се чита целиот `ugdAgent.ts`.

`promptGuard.ts` содржи листа регуларни изрази на македонски, англиски и латинична транскрипција. Пред да се споредува, текстот се нормализира: се прави со мали букви, се бришат контролните знаци, а цртичките, точките и долните црти стануваат празни места. Така `system_prompt`, `system-prompt` и `System Prompt` се третираат исто.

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

Заштитата работи и во обратен правец. Ако одговорот на моделот содржи парчиња од внатрешните инструкции, `scrubLeakedAnswer` го заменува со одбивање пред да се прикаже.

`security.ts`, покрај `sanitizeHttpUrl` и `escapeHtmlAttr`, има функција што на сите линкови со `target="_blank"` им додава `rel="noopener noreferrer"`. Без тоа, отворената страница би можела да ја контролира страницата од која е отворена:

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

Подетално за двете е на страницата [Безбедност на клиентот](bezbednost-na-klient.md).

## localNav.ts: само за развој

Кога страницата на УГД се копира и се отвора локално, линковите во неа сè уште водат кон вистинскиот сајт `ugd.edu.mk`. За време на развој тоа пречи, па оваа датотека ги препишува така што остануваат на истиот сервер. На вистинскиот сајт не прави ништо видливо.

```ts
const UGD_HOSTS = new Set(["www.ugd.edu.mk", "ugd.edu.mk"]);

export function rewriteUgdLinksToLocal(): void {
  if (location.protocol === "file:") return;

  document.querySelectorAll<HTMLAnchorElement>("a[href]").forEach((link) => {
    const url = new URL(link.href, location.href);
    if (!UGD_HOSTS.has(url.hostname)) return;
    link.href = url.pathname + url.search + url.hash;   // само патеката
  });
}
```

Затоа што менијата на WordPress (на пример Elementor) понекогаш додаваат линкови подоцна, датотеката користи и `MutationObserver`, кој повторно ја извршува функцијата секогаш кога страницата ќе добие нови елементи.

## Каде да направите промена

Ова е кратка помош ако ви треба конкретна промена:

| Што сакате | Каде |
| --- | --- |
| Друг текст на копче или порака | `COPY` во `ugdAgent.ts` |
| Други предлози за прашања | `SUGGESTED_QUESTIONS` во `widgetMarkup.ts` |
| Друг изглед | `styles.css`, па зголемете го `WIDGET_STYLE_VERSION` во `embed.ts` |
| Повеќе или помалку извори | `MAX_SOURCES` во `ugdAgent.ts` |
| Друга должина на прашање | `MAX_MESSAGE_LENGTH`, а усогласете го и ограничувањето на backend-от (1000 знаци) |
| Нов образец за заштита | `LEAK_QUESTION` во `promptGuard.ts` |
| Друга претпоставена адреса на backend | `DEFAULT_API_URL` во `config.ts` |

По секоја промена кодот се пакува и проверува вака, од папката `frontend`:

```bash
npm run build          # esbuild → dist/custom.js
npx tsc --noEmit       # проверка на типовите
```

`npm run build` само го пакува кодот и не проверува типови, па `tsc` треба да се пушти одделно. Целиот процес на пуштање е на страницата [Вградување и пуштање](vgraduvanje.md).

Следно: [Вградување и пуштање](vgraduvanje.md).