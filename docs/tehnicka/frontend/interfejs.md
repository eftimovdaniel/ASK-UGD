---
description: "Интерфејс и пристапност: како е составен прозорецот на виџетот, како се прикажуваат пораките и изворите, како работи лентата со предлози и што е направено за пристапност"
---

# Интерфејс и пристапност

[← Назад на Frontend](frontend.md)

Оваа страница го опишува она што студентот го гледа и допира кога ќе го отвори асистентот. Ќе поминеме низ прозорецот од врвот до дното, ќе видиме како се прикажуваат пораките и изворите, како работи лентата со готови прашања и што е направено виџетот да може да се користи и без глушец. Целиот HTML на виџетот стои во `widgetMarkup.ts`, а тоа како реагира на кликови и тастатура е во `ugdAgent.ts`. Боите, големините и анимациите се во `styles.css` и не се дел од оваа страница.

Кодот е покажан со објаснување пред него, па можете да ја читате страницата и без да го отворате проектот.

## Како е составен прозорецот

Кога студентот ќе ја отвори страницата на УГД, гледа само кружно копче долу десно. Со клик на него се отвора прозорец, а во него од горе надолу има заглавие, средина каде се води разговорот, лента со предлози и на дното поле за пишување. Сето тоа е завиткано во еден корен елемент, `ugd-ai-widget`, па виџетот лесно се додава и отстранува како една целина.

```text
ugd-ai-widget
├── ugd-ai-panel           ← прозорецот
│   ├── заглавие           ← лого, „AskUGD“, статус, копче „+“
│   ├── ugd-ai-intro       ← поздравот
│   ├── ugd-ai-messages    ← разговорот
│   ├── ugd-ai-suggestions ← лентата со предлози
│   └── ugd-ai-form        ← полето за пишување
└── ugd-ai-launcher        ← кружното копче
```

Секој елемент што е важен за логиката има свој `id`, и `ugdAgent.ts` ги наоѓа токму по тие `id`. Тоа е причината изгледот да може слободно да се менува, сè додека `id` остануваат исти. Ако некој преименува `ugd-ai-form` во нешто друго, виџетот ќе престане да работи, бидејќи кодот нема да го најде формуларот.

Целиот овој HTML е еден долг текст во функцијата `getWidgetMarkup`. Таа добива адреса на backend-от и ја вметнува во корениот елемент, како атрибут `data-api-url`, но пред тоа ја „ескејпира“, за да не може некој со погрешна адреса да го скрши HTML-от:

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

Две работи вреди да се забележат. Сликите се земаат преку `assetUrl`, а не со фиксна патека, затоа што виџетот не знае на кој сервер ќе биде поставен. И `data-open="false"` е почетната состојба: прозорецот е затворен, а подоцна `setOpen` само го менува овој атрибут.

## Заглавието

Во заглавието стои логото на УГД, насловот „AskUGD“, текстот „Интелигентен асистент на УГД – Штип“ со мала зелена точка пред него и копчето „+“ за нов разговор. Логото и точката се само украс, па се скриени од читачите на екран со `aria-hidden="true"`. Сликата има празен `alt=""`, што значи „ова е декорација, прескокни“. Ако сликата имаше опис, читачот би го прочитал при секое отворање, а тоа само би му пречело на студентот.

```html
<header class="ugd-ai-panel-header">
  <div class="ugd-ai-panel-header-brand" aria-hidden="true">
    <img class="ugd-ai-header-logo" src="${logo}" alt="" aria-hidden="true"/>
  </div>
  <div class="ugd-ai-panel-header-text">
    <div class="ugd-ai-panel-title">AskUGD</div>
    <div class="ugd-ai-panel-status">
      <span class="ugd-ai-status-dot" aria-hidden="true"></span>
      <span class="ugd-ai-panel-status-label">Интелигентен асистент на УГД – Штип</span>
    </div>
  </div>
  <div class="ugd-ai-panel-header-actions">
    <button type="button" class="ugd-ai-header-icon-btn ugd-ai-header-plus"
            id="ugd-ai-new-chat" aria-label="Нов разговор" title="Нов разговор">+</button>
  </div>
</header>
```

Копчето „+“ има два описа, `aria-label` и `title`. Првиот го чита читачот на екран, а вториот се појавува како мал облаков кога курсорот ќе застане над копчето. Двата се потребни, бидејќи знакот „+“ сам по себе не му кажува ништо на корисникот што ќе се случи ако го притисне. Колку повеќе деталите одат во „нов разговор“, толку повеќе е јасно: тоа го брише екранот и ја заборава сесијата, како што е објаснето во [Логика на разговорот](logika-na-razgovor.md).

## Поздравот и разговорот

Додека разговорот е празен, во средината се гледа кус поздрав: „Здраво 👋“ и реченица што кажува за што може да се праша. Штом студентот го испрати првото прашање, поздравот се крие и прашањето со одговорот се додаваат во `ugd-ai-messages`. Копчето „Нов разговор“ го враќа поздравот.

Занимливо е што текстот на поздравот го има на две места. Еднаш е во HTML-от, како почетна вредност, а втор пат во објектот `COPY`. При стартување `setupAgent` го презапишува HTML-от со вредностите од `COPY`, па единствен вистински извор е `COPY`:

```ts
const introDesc = introEl?.querySelector(".ugd-ai-desc");
if (introDesc) introDesc.textContent = COPY.desc;
const introGreeting = introEl?.querySelector(".ugd-ai-greeting");
if (introGreeting) introGreeting.textContent = COPY.greeting;
```

Оваа мала постапка има смисла. Ако некогаш се додаде втор јазик, сите текстови се менуваат на едно место, а HTML-от не треба да се допира. Истото се прави и за полето за пишување, копчето за испраќање и копчето „+“: нивните `aria-label` и `placeholder` се поставуваат од `COPY`.

## Пораките

Секоја порака во разговорот е еден ред, а тој е завиткан во функција што му го додава аватарот. Корисничките пораки се прикажуваат на едната страна, а одговорите на асистентот на другата. Аватарот е малото лого на УГД пред одговорот. Тој е декоративен, па повторно има празен `alt` и `aria-hidden`:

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

Кога се создава самата порака, постои една разлика што е многу важна за безбедноста. Одговорот на асистентот е Markdown и се претвора во HTML, а прашањето на студентот никогаш не се претвора во HTML, туку се става како обичен текст. Тоа значи дека ако студентот напише `<script>alert(1)</script>`, на екранот ќе се појави точно тој текст, а нема да се изврши ништо:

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

Разликата е во `innerHTML` наспроти `textContent`. Првото го толкува текстот како HTML, а второто никогаш. Затоа и `renderMarkdown`, пред да примени каква било форма, најпрво ги заменува знаците `&`, `<` и `>`, па дури потоа ги менува звездичките, наслови и списоци:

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

Ова е намерно едноставно. Не е целосен Markdown, туку само она што асистентот го користи: задебелен текст со `**`, наслови (прикажани како задебелен текст), списоци со цртичка или точка, нумерирани списоци и нови редови. Бидејќи HTML се „ескејпира“ однапред, моделот не може да вметне код ни кога би сакал.

### Индикаторот „Асистентот пишува“

Додека се чека првиот дел од одговорот, место текст се гледаат три точки што трепкаат. Тие се направени така што и читач на екран да знае што значат. Точките се три празни `span` елементи што CSS-от ги анимира, а читачот, наместо три празни елементи, го чита `aria-label`, т.е. „Асистентот пишува“:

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

`role="status"` и `aria-live="polite"` му кажуваат на читачот да го најави текстот кога ќе се појави, но без да го прекинува она што веќе го чита.

### Автоматско скролање

Кога стигнува нов текст, разговорот сам се поместува надолу, за студентот секогаш да го гледа последното. Тоа изгледа едноставно, но имаше проблем: првата верзија се качуваше нагоре по родителите на елементот и скролаше првиот што може да се скролира, а понекогаш тоа беше целата страница на УГД, и таа се повлекуваше надолу. Затоа сега скролањето е ограничено точно на телото на прозорецот и никогаш на страницата:

```ts
function scrollToBottom(el: HTMLElement): void {
  requestAnimationFrame(() => {
    const cel = (el.closest(".ugd-ai-panel-body") as HTMLElement | null) ?? el;
    cel.scrollTo({ top: cel.scrollHeight, behavior: "smooth" });
  });
}
```

`closest(".ugd-ai-panel-body")` го наоѓа телото на прозорецот, а ако по некоја причина го нема, се скролаат самите пораки. `requestAnimationFrame` чека прелистувачот да ја исцрта новата порака пред да се пресмета висината, инаку скролањето би застанало една порака порано.

## Изворите под одговорот

Кога одговорот ќе заврши, под него се појавува мал список со извори. Тој почнува со ознака „Извор“ (ако е еден) или „Извори“ (ако се повеќе), па листа. Секој извор што има безбеден линк е кликлив, а оној без линк е обичен текст. Ако изворот има број на член, тој се додава во загради, на пример „Правилник за студирање (член 12)“:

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

Сè се креира преку `createElement` и `textContent`, а не преку склопување на HTML текст. Така насловот на изворот, дури и да содржи чудни знаци, никогаш не може да се претвори во код. Линковите се отвораат во нов таб и имаат `rel="noopener noreferrer"`, за новата страница да не може да ја контролира оваа.

## Полето за пишување

На дното е обичен HTML формулар со едно текстуално поле и копче за испраќање. Тоа е намерна и важна одлука: бидејќи е вистински `<form>`, притискањето на Enter автоматски го испраќа прашањето, без да е потребен посебен код за тастатура. Истиот формулар го користат и предлозите, па секое прашање, без разлика како е внесено, минува низ ист пат.

```html
<form class="ugd-ai-footer-form" id="ugd-ai-form">
  <div class="ugd-ai-input-wrap">
    <input id="ugd-ai-input" type="text" autocomplete="off"
           maxlength="1000" placeholder="Напишете прашање..."/>
    <button type="submit" class="ugd-ai-send" aria-label="Испрати">
      <svg ... aria-hidden="true">...</svg>
    </button>
  </div>
</form>
```

Копчето за испраќање е само иконка (хартиено авионче), па без `aria-label` читачот на екран не би знаел што е. Самата икона е SVG со `aria-hidden="true"`, за да не се чита двапати. `autocomplete="off"` го исклучува предлогот на прелистувачот за претходно впишани вредности, кој во чат би пречел.

Во овој код има една ситница што треба да се знае: во HTML пишува `maxlength="1000"`, но штом виџетот ќе се стартува, `setupAgent` го пребришува на 2000:

```ts
input.maxLength = MAX_MESSAGE_LENGTH;   // 2000
```

Backend-от пак прифаќа најмногу 1000 знаци. Затоа студентот може да напише до 2000 знаци, но прашање подолго од 1000 ќе добие грешка `422`. Во пракса ретко кој пишува толку долго, но несовпаѓањето постои и е опишано во [Безбедност на клиентот](bezbednost-na-klient.md).

## Кружното копче

Копчето во аголот има две иконки, една за затворен прозорец (сликата `ai-agent-icon.png`) и една за отворен (знакот ✕), а CSS ја прикажува само онаа што одговара на состојбата. Најважно е што атрибутите на копчето му кажуваат на читачот на екран што се случува:

```html
<button type="button" class="ugd-ai-launcher" id="ugd-ai-launcher"
        aria-expanded="false" aria-controls="ugd-ai-panel"
        aria-label="Отвори УГД асистент">
  <span class="ugd-ai-launcher-open" aria-hidden="true">
    <img class="ugd-ai-launcher-icon" src="${launcherIcon}" alt="" aria-hidden="true"/>
  </span>
  <span class="ugd-ai-launcher-close" aria-hidden="true">✕</span>
</button>
```

`aria-expanded` кажува дали прозорецот е отворен, `aria-controls` покажува кој елемент го контролира копчето, а `aria-label` се менува меѓу „Отвори УГД асистент“ и „Затвори УГД асистент“ при секое отворање и затворање. Двете иконки внатре се скриени, бидејќи вистинскиот опис го носи самото копче. Функцијата `setOpen`, што ги менува сите овие атрибути одеднаш, е објаснета во [Логика на разговорот](logika-na-razgovor.md).

## Лентата со предлози

Под разговорот има лента со готови прашања, за студентот да не мора да почнува од празно поле. Има вкупно осум: четири на македонски и четири на англиски. На македонски се прашањата за рокот за пријава на испити, школарината за прв циклус, заверката на семестар и кредитите по предмет, а англиските ги кажуваат истите работи. Кликот на предлог го става прашањето во полето и го испраќа, исто како да го напишал студентот.

Предлозите се две обични низи во `widgetMarkup.ts`. Функцијата `interleaveSuggestions` ги преплетува така што лентата редува јазици, македонско, англиско, македонско, англиско, за ниту еден јазик да не доминира:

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

Лентата се движи сама и бесконечно, а студентот може и рачно да ја врати наназад со стрелката лево. За движењето да биде непрекинато и да не се појави празнина на крајот, целата содржина се исцртува трипати: една група за анимацијата, една за враќањето и една резерва. Само првата група е вистинска. Другите две се копии, па мора да се скријат, инаку читачот на екран би го прочитал истото прашање три пати, а табулаторот би застанал на сите три копии:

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

Копијата има `aria-hidden="true"` (читачот ја прескокнува) и `tabindex="-1"` на копчињата (табулаторот ги прескокнува), а секое копче има `lang="mk"` или `lang="en"`, за читачот да знае со кој изговор да го чита прашањето. Прашањето се вметнува преку `escapeHtmlAttr`, па дури и ако некој предлог содржи наводници или знаци `<`, не може да го скрши HTML-от.

### Стрелката за враќање

Потешкиот дел е стрелката лево. Лентата веќе се движи со CSS анимација, а стрелката мора да додаде второ, независно поместување. Решението е една идеја: бидејќи содржината се повторува на секој „период“, поместување за цел период е невидливо за окото. Затоа, штом поместувањето ќе го надмине периодот, тивко се враќа во опсегот и лентата никогаш не остава празнина.

Функцијата `initSuggestionRewind` прво го мери периодот, т.е. ширината на една група плус разликата меѓу копчињата. Мерењето се повторува откако ќе се вчитаат фонтовите (`document.fonts.ready`), бидејќи ширината на копчињата зависи од нив, и секогаш кога ќе се промени големината (`ResizeObserver`). Ако панелот е затворен, ширината е нула и мерењето се прескокнува:

```ts
const measure = (): void => {
  const width = group.getBoundingClientRect().width;
  if (width <= 0) return;                          // затворен панел: нема ширина
  const gap = parseFloat(getComputedStyle(track).columnGap) || 0;
  const next = width + gap;                        // еден период
  if (next === period) return;
  period = next;
  shift = -period;
  applyShift(false);
};

measure();
document.fonts?.ready.then(measure).catch(() => undefined);
new ResizeObserver(measure).observe(group);
```

Потоа следат самата стрелка и „тивкото враќање“. Секој клик го поместува за `SUGGESTION_STEP` (260 пиксели), а штом поместувањето ќе заврши и ќе излезе од опсегот, се одзема еден период без анимација:

```ts
const SUGGESTION_STEP = 260;     // колку пиксели наназад по еден клик

prevBtn.addEventListener("click", () => {
  if (period <= 0) return;
  shift += SUGGESTION_STEP;
  applyShift(true);                                // со анимација
});

shiftEl.addEventListener("transitionend", (e) => {
  if (e.propertyName !== "transform" || shift < 0) return;
  shift -= period;                                 // тивко назад во опсегот
  applyShift(false);                               // без анимација
});
```

За студентот сето ова е едноставно: притиска стрелка и лентата се враќа малку наназад, колку пати сака, без никогаш да остане празна.

## Пристапност

Виџетот е направен така што да може да се користи и со тастатура и со читач на екран. Прозорецот се отвора со Enter или празно место на копчето (тоа го прави секое `<button>` во прелистувачот, без посебен код), а се затвора со `Esc`. Кога ќе се затвори, фокусот се враќа на копчето, па студентот не се губи на страницата, а кога ќе се отвори, курсорот оди директно во полето за пишување:

```ts
document.addEventListener("keydown", (e) => {
  if (e.key !== "Escape" || !isOpen()) return;
  e.preventDefault();
  setOpen(false);
  launcher.focus();
});
```

За читачите на екран се грижат атрибутите што ги видовте низ страницата. Прозорецот има `aria-hidden` што се менува со состојбата, копчето има `aria-expanded` и `aria-controls`, секое копче што е само иконка има `aria-label`, декоративните слики имаат празно `alt` или `aria-hidden`, полето има `aria-label` затоа што нема видлива ознака, а индикаторот „Асистентот пишува“ е `role="status"`. Предлозите имаат `lang` за правилен изговор, а пораките за грешка се напишани на македонски и кажуваат што да се направи, на пример „Почекајте малку и обидете се повторно“.

Има и две работи што сè уште не се направени, и подобро е отворено да се напишат. Контејнерот со пораките (`ugd-ai-messages`) нема `aria-live`, па новите одговори не се најавуваат автоматски на читач на екран, туку само индикаторот за пишување. Исто така, прозорецот е обична `<section>` без `role="dialog"` и без `aria-label`, па читачот не го најавува како дијалог. И двете се решаваат со по неколку атрибути во `widgetMarkup.ts`, без да се менува логиката:

```html
<div class="ugd-ai-thread" id="ugd-ai-messages" aria-live="polite"></div>
```

## Каде да направите промена

Ако ви треба друг поздрав или друг текст во полето, менувате `COPY` во `ugdAgent.ts`. Насловот и статусот во заглавието се во самото заглавие во `widgetMarkup.ts`, каде се и предлозите (`SUGGESTED_QUESTIONS`). Колку пиксели се враќа лентата по еден клик е `SUGGESTION_STEP` во `ugdAgent.ts`, а колку извори се прикажуваат е `MAX_SOURCES`. За друг изглед се менува `styles.css`, а потоа се зголемува бројот на верзија (види [Вградување и пуштање](vgraduvanje.md)). А ако сакате новите одговори да ги чита читачот на екран, на `ugd-ai-messages` се додава `aria-live="polite"`.

Следно: [Безбедност на клиентот](bezbednost-na-klient.md).