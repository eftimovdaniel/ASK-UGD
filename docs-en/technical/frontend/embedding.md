---
description: "Embedding and releasing the widget: the script tag, configuration, the WordPress plugins, packaging, CORS, local testing, a safe release and rollback routine, a post-release check, and troubleshooting."
---

# Embedding and release

[← Back to Frontend](frontend.md)

This page explains the whole journey of the widget, from the source code to the student's screen. First it shows what the embedding looks like and why it was made that way. Then it shows how the widget runs on the UGD WordPress site, how the code is packaged, and what has to be set on the backend so that the widget can talk to it at all. The second half is practical: how to test locally, how to release a new version, how to go back to an old one, and what to do when something does not work.

> Related: [Frontend](frontend.md) · [Communication with the backend](backend-communication.md) · [Client security](client-security.md) · [Production, Docker and Nginx](../deployment/production-docker-nginx.md) · [Configuration](../deployment/configuration.md) · [Interface and accessibility](interface.md)

## At a glance

| Question | Short answer | Section |
|---|---|---|
| How is the widget added to a page? | one `<script>` tag | [3](#3-the-script-tag) |
| Where does the backend address live? | in the tag (`data-api-url`), never in the code | [3](#3-the-script-tag) |
| Which files must be on the server? | `dist/custom.js`, `styles.css`, `assets/` | [2](#2-what-must-exist-on-the-server) |
| How does the widget find its own tag? | three methods, in order | [4](#4-how-the-widget-reads-its-configuration) |
| How is it added to WordPress? | a normal plugin or a must-use plugin | [5](#5-wordpress) |
| How is the code packaged? | `esbuild`, one file, `iife` format | [6](#6-packaging-the-code) |
| Why does the widget "not work" after embedding? | most often CORS | [8](#8-the-backend-must-allow-the-domain) |
| How do I release a new version? | build, check types, upload, raise the version number, clear the cache | [9](#9-releasing-a-new-version) |
| How do I go back? | restore the old files and raise the number again | [9.1](#91-going-back-to-an-old-version) |
| Something does not work | a table of symptoms and fixes | [11](#11-troubleshooting) |

## 1. The idea behind the embedding

**What it is.** UGD has its own website, maintained by other people, and AskUGD is not a part of it. That means the project cannot ask for a change of the page itself, a new installation on the server, or a special process for every publication. The only thing it can rely on is that **one `<script>` tag** can be added to the page, and in WordPress that is easily done for all pages at once.

**How it works.** That is exactly why the widget is made as a self-contained unit. The code is packed into one file, and at start-up it adds by itself everything it needs: styles, icons, the HTML of the window, and the button. The page does not have to know anything about it.

**Watch out.** There is a pleasant consequence: if the widget ever has to be removed, it is enough to delete the tag, and nothing is left on the page.

| Property | What it gives |
|---|---|
| One script tag | the UGD side has almost nothing to do |
| The widget builds its own HTML | no changes to the page templates |
| The backend address is in the tag | the same file works locally, on a test server, and in production |
| Delete the tag, the widget is gone | easy to switch off, no leftovers |

## 2. What must exist on the server

For the widget to work, three things must reach the page: the packaged code (`dist/custom.js`), the styles (`styles.css`), and the images (the `assets/` folder). Besides them, the backend must run at an address that the student's browser can reach, and it must allow the domain from which the request comes.

Most often all the files from the `frontend` folder are uploaded to one place on the UGD server, for example `wp-content/uploads/askugd/`, and a small script loads them on every page. The structure there looks like this:

```text
wp-content/uploads/askugd/
├── styles.css
├── dist/
│   └── custom.js
└── assets/
    ├── udg_symbol.png
    └── ai-agent-icon.png
```

The Font Awesome icons (the files `Styles/fontawesome.min.css` and `Styles/solid.min.css`) are loaded from the same base, so they also have to be available there if the page does not have them already.

| Piece | Where it lives | Who provides it |
|---|---|---|
| `dist/custom.js` | `…/askugd/dist/` | the build (`npm run build`) |
| `styles.css` | `…/askugd/` | the repository, `frontend/` |
| `assets/` | `…/askugd/assets/` | the repository, `frontend/` |
| Font Awesome files | the same base | the page itself, or copied there |
| The backend | its own address | the deployment (see [Deployment](../deployment/production-docker-nginx.md)) |

## 3. The script tag

**What it is.** The smallest embedding is one tag, at the end of the page:

```html
<script
  id="ugd-ai-agent-script"
  src="https://ugd.edu.mk/wp-content/uploads/askugd/dist/custom.js"
  data-api-url="https://your-backend-address"
  data-assets-base="https://ugd.edu.mk/wp-content/uploads/askugd/"
  defer
></script>
```

**How it works.** Every attribute has its role:

| Attribute | Role |
|---|---|
| `id="ugd-ai-agent-script"` | one of the three ways the widget finds its own tag; the safest when the page loads scripts in an unusual way |
| `src` | the packaged code |
| `data-api-url` | the address of the backend; if it is missing, `http://127.0.0.1:8000` is used, which is for local development only |
| `data-assets-base` | where `styles.css`, the icons, and the images are; if it is missing, it is worked out from `src` by cutting off `dist/custom.js` |
| `defer` | the script runs after the page has loaded, so it does not block it |

**Watch out.** The most important rule is that the backend address is **never written in the code**. It is in this tag. That is why the same `custom.js` can be used on a local computer, on a test server, and in production, with only the `data-api-url` different. No repackaging is needed to change the server.

{% hint style="warning" %}
**Watch out.** If `data-api-url` is forgotten in production, the widget silently falls back to `http://127.0.0.1:8000`. On a student's computer that address points to their own machine, and the widget shows the "cannot connect" message. This is the first thing to check after a fresh embedding.
{% endhint %}

## 4. How the widget reads its configuration

**What it is.** When `custom.js` loads, the first thing it has to do is find the tag that loaded it, because that tag carries the two addresses.

**How it works.** This is not as simple as it looks: some WordPress add-ons load scripts later or through another mechanism, so `document.currentScript` is sometimes empty. That is why three methods are tried, in order:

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

| Method | When it works | When it fails |
|---|---|---|
| `document.currentScript` | the normal case, a plain `<script>` | when the script is loaded dynamically or as a module |
| the known `id` | the tag has `id="ugd-ai-agent-script"` | the tag has no such id |
| `src` contains `custom.js` | the file name was not changed | the file was renamed |

From the found tag the two `data-` attributes are read. If `data-assets-base` is not set, the base is taken from the address of the script itself: from `…/dist/custom.js` what remains is `…/`. The backend address is always cleaned:

```ts
const scriptUrl = new URL(script.src, window.location.href);
const derivedBase = scriptUrl.href.replace(/dist\/[^/]+$/, "");

return {
  assetsBase: normalizeBase(script.dataset.assetsBase || derivedBase),
  apiUrl: sanitizeHttpUrl(script.dataset.apiUrl || "", apiUrl),
};
```

`sanitizeHttpUrl` accepts the address only if it is `http` or `https`, and it removes the slash at the end. That is why `https://api.example/` and `https://api.example` are the same. If someone sets `javascript:…` by mistake or on purpose, the widget rejects it and uses the default value (see [Client security](client-security.md)).

**Watch out.** If the file is renamed to something without `custom.js`, and the tag has no `id`, none of the three methods works and the widget does not start. Keep either the name or the `id`.

## 5. WordPress

The UGD site is WordPress, so instead of changing every page by hand, the tag is added automatically to all of them. There are two ready ways for that, both in the folder `frontend/wordpress`.

| | Normal plugin | Must-use plugin |
|---|---|---|
| File | `ugd-ai-agent.php` | `mu-plugins/ugd-ai-agent.php` |
| Goes to | `wp-content/plugins/ugd-ai-agent/` | `wp-content/mu-plugins/` |
| Activation | in WP Admin, in Plugins | automatic |
| Can the admin switch it off? | yes | no (only by renaming or deleting the file) |
| Best when | you want an easy on and off switch | you want the widget always present |

### 5.1 The normal plugin

The file `ugd-ai-agent.php` is an ordinary WordPress plugin. It is installed in four steps:

1. The content of `frontend/` is uploaded to `wp-content/uploads/askugd/` (that is `styles.css`, `dist/custom.js`, `assets/`).
2. The file is placed at `wp-content/plugins/ugd-ai-agent/ugd-ai-agent.php`.
3. The plugin is activated in WP Admin, in the Plugins section.
4. The cache is cleared (for example WP Fastest Cache, Delete Cache), so the new version is seen.

The advantage of this way is that the plugin can be switched off from the admin panel, so the widget disappears temporarily without deleting any files.

### 5.2 The must-use plugin

The second possibility is `mu-plugins/ugd-ai-agent.php`. "Must-use" plugins activate by themselves, without being switched on in the admin panel, and they cannot be switched off by accident. The file is copied to `wp-content/mu-plugins/ugd-ai-agent.php` (the folder is created if it does not exist), and the widget files go to the same place as before, `wp-content/uploads/askugd/`. This way is better when the widget should be permanently present, regardless of what the administrator does.

### 5.3 What the plugins do

Both plugins work in the same way: on every page, in `wp_footer`, they print a style link and a script tag. The priority is `9999`, which means last, so the result does not depend on the order of other add-ons:

```php
define('UGD_AI_AGENT_BASE', content_url('uploads/askugd/'));
define('UGD_AI_AGENT_API_URL', 'http://127.0.0.1:8000');
define('UGD_AI_AGENT_VERSION', '10');

add_action('wp_footer', function (): void {
    static $printed = false;
    if ($printed) { return; }
    $printed = true;                     // at most once per page

    $base = trailingslashit(UGD_AI_AGENT_BASE);
    $v = UGD_AI_AGENT_VERSION;

    printf('<link rel="stylesheet" id="ugd-ai-agent-styles" href="%s" />',
        esc_url($base . 'styles.css?v=' . $v));
    printf('<script id="ugd-ai-agent-script" src="%s" data-api-url="%s" data-assets-base="%s" defer></script>',
        esc_url($base . 'dist/custom.js?v=' . $v),
        esc_attr(UGD_AI_AGENT_API_URL),
        esc_attr($base));
}, 9999);
```

Three things are worth remembering:

| Constant or line | Why it matters |
|---|---|
| `static $printed` | stops the widget from being added twice if `wp_footer` is called several times |
| `UGD_AI_AGENT_API_URL` | in the repository its value is `http://127.0.0.1:8000`; **in production it must be changed to the real backend address** |
| `UGD_AI_AGENT_VERSION` | when a new version of the code is released, the number is raised, so browsers do not use an old file from the cache |

The functions `esc_url` and `esc_attr` are the WordPress way to make the output safe to insert into the page.

{% hint style="danger" %}
**Danger.** The value `http://127.0.0.1:8000` in the repository is a development default. If the plugin is installed without changing it, every student's browser will try to reach its own computer.
{% endhint %}

### 5.4 The two version numbers

There are two numbers in the project that look alike but are not the same:

| Number | Where | Used for |
|---|---|---|
| `UGD_AI_AGENT_VERSION` | the PHP file | added to the addresses of the two files (`?v=10`) |
| `WIDGET_STYLE_VERSION` | `embed.ts` | used only if the widget inserts the style itself |

Because the plugin already prints the style link with the same `id` (`ugd-ai-agent-styles`), the widget recognizes it and does not add a second one. That is why on WordPress the number from the PHP file counts, so it is the one to raise when `styles.css` or `custom.js` change.

## 6. Packaging the code

The code is packaged with `esbuild`. In `package.json` there are two commands:

```json
"scripts": {
  "build": "esbuild src/main.ts --bundle --outfile=dist/custom.js --format=iife --target=es2020",
  "watch": "esbuild src/main.ts --bundle --outfile=dist/custom.js --format=iife --target=es2020 --watch"
}
```

| Part of the command | Meaning |
|---|---|
| `src/main.ts` | the starting file; everything it imports is included |
| `--bundle` | joins all the files into one |
| `--outfile=dist/custom.js` | the result |
| `--format=iife` | the whole code is wrapped in a self-running function, so nothing "leaks" into the global space of the page and it cannot collide with other scripts |
| `--target=es2020` | old enough for all modern browsers, new enough that no extra translation is needed |
| `--watch` | the same, but it repackages automatically on every change, which is convenient during development |

From the `frontend` folder, the whole process in short:

```bash
npm install            # once: esbuild and typescript
npm run build          # packaging → dist/custom.js
npx tsc --noEmit       # type check
```

It is important to know that `esbuild` does **not check types**; it only packages the code. That means code with a type error will still be packaged and will run. That is why `tsc` is run separately. `tsconfig.json` is strict (`strict`) and has `noEmit`, which means `tsc` only checks and does not create files. If `npx tsc --noEmit` prints nothing, there are no errors.

## 7. Testing locally

Before anything is released on the real page, it is good to check it locally. Two things are needed: the backend running at `http://127.0.0.1:8000` (exactly that is the default address), and a page that loads the widget over `http`, not over `file://`.

The second remark is important. If the page is opened as a file (`file://…`), the browser blocks the requests to the backend. That is why the widget has a special message for such a case: "I cannot connect to the backend. Start the API at http://127.0.0.1:8000 and open the page over http (not file://)." The easiest way is to serve the local page with any simple web server, for example:

```bash
cd frontend
npm run build
python3 -m http.server 5500
```

and then open `http://127.0.0.1:5500/` with a page that loads `dist/custom.js`. For the backend, `CORS_ORIGINS` must also contain this local domain, for example `http://127.0.0.1:5500`, to avoid a `403` error.

{% hint style="info" %}
The real widget shows this message in Macedonian (Cyrillic). It is translated here so that the English documentation stays in one language.
{% endhint %}

During such development, the file `localNav.ts` makes sure the links on the copied UGD page stay local, instead of leading to the real site.

**A local test, step by step.**

1. Start the backend (see [Overview and local run](../deployment/overview-and-local.md)).
2. In `frontend`, run `npm run build`.
3. Start `python3 -m http.server 5500` in the same folder.
4. Make sure `CORS_ORIGINS` contains `http://127.0.0.1:5500`, and restart the backend if you changed it.
5. Open `http://127.0.0.1:5500/` and check that the button appears.
6. Click one of the suggestions and check that the answer streams in.

## 8. The backend must allow the domain

**What it is.** The most common reason why the widget "does not work" after embedding is CORS. The browser does not allow a page from `ugd.edu.mk` to send requests to another domain unless that domain explicitly allows it. That is why the backend has the variable `CORS_ORIGINS`, a list of allowed domains separated by commas:

```env
CORS_ORIGINS=https://ugd.edu.mk,https://www.ugd.edu.mk
```

**How it works.** The backend uses it in two places. First, FastAPI has a `CORSMiddleware` that allows only the methods `GET` and `POST` and only the headers `Content-Type` and `X-API-Key`. Second, every request to `/chat` additionally checks the `Origin` header:

```python
def chat_allowed(origin: str | None, api_key: str | None) -> bool:
    dozvoleni = settings.cors_origin_list
    if dozvoleni:
        if (origin or "").strip() in dozvoleni:
            return True
        return bool(settings.api_access_key) and verify_api_key(api_key)
    return verify_api_key(api_key)
```

The variable `dozvoleni` is the Macedonian word for "allowed" (here: the list of allowed origins).

The logic is simple:

| Situation | Result |
|---|---|
| the request comes from an allowed domain | it passes |
| the domain is not allowed, but a correct `X-API-Key` is sent | it passes (for administrators and tools such as `curl`) |
| the domain is not allowed and there is no correct key | the backend answers `403` |

The widget never sends a key, because the code is public and anyone could read it. If the domain is not on the list, the backend answers `403`, and the widget shows "The assistant only works on the UGD website". So that message is not an error in the widget, but a sign that the domain is not allowed.

**Watch out.**

- The addresses must be written exactly, with the protocol and without a slash at the end. `https://ugd.edu.mk` and `https://www.ugd.edu.mk` are two different domains, and both must be listed if both are used.
- If `CORS_ORIGINS` is empty, the backend prints a warning at start-up that requests from a browser will not work.

{% hint style="info" %}
On the production Hugging Face Space the application starts from `app.py`, where CORS is set in two places: the `allow_origins` list in `app.py` and the `CORS_ORIGINS` variable. When a new domain is added, check both (see [Production, Docker and Nginx](../deployment/production-docker-nginx.md)).
{% endhint %}

## 9. Releasing a new version

**What it is.** When something is changed in the widget, the procedure is always the same.

**How it works.**

1. The code in `frontend/src` (or `styles.css`) is changed.
2. `npm run build` is run, then `npx tsc --noEmit` for the check.
3. The new `dist/custom.js` and `styles.css` are uploaded to the server, in the place `wp-content/uploads/askugd/`.
4. In the PHP file `UGD_AI_AGENT_VERSION` is raised (for example from `10` to `11`), so the addresses become new.
5. The WordPress cache is cleared.

The fourth step is the easiest to forget, and it is exactly what makes the difference between a student who sees the new version and a student who still sees the old one. If after a release some users complain about a broken look, it is almost always an old file from the cache.

**An example of why the number matters.**

| Moment | Address the browser asks for | What happens |
|---|---|---|
| Before the release | `custom.js?v=10` | the browser has this file in its cache |
| The new file is uploaded, the number stays `10` | `custom.js?v=10` | the browser sees the same address and uses the **old** file from its cache |
| The number is raised to `11` | `custom.js?v=11` | the browser sees a new address and downloads the **new** file |

### 9.1 Going back to an old version

If the new version has a problem, the fastest way is to restore the previous `custom.js` and `styles.css` and to **raise** the version number again (not to put it back), because browsers could show the new version from the cache. If the problem is serious, the widget can be switched off completely: the plugin is deactivated (normal plugin) or the file is renamed (must-use plugin), and the page continues to work without it.

| Situation | What to do |
|---|---|
| The new version has a bug | restore the old files, raise the number (for example from `11` to `12`) |
| The new version breaks the page | switch the widget off (deactivate the plugin, or rename the must-use file), then fix it |
| Not sure what changed | keep a copy of the previous `dist/custom.js` and `styles.css` before every release |

**Watch out.** Never lower the number. If `11` goes back to `10`, users whose browsers already saved `?v=10` from long ago may see an even older file.

### 9.2 A release checklist

- [ ] `npm run build` finished without errors.
- [ ] `npx tsc --noEmit` printed nothing.
- [ ] The widget was tried locally (section [7](#7-testing-locally)).
- [ ] A copy of the previous `custom.js` and `styles.css` was saved.
- [ ] The new `custom.js` and `styles.css` were uploaded to `wp-content/uploads/askugd/`.
- [ ] `UGD_AI_AGENT_VERSION` was raised.
- [ ] `UGD_AI_AGENT_API_URL` points to the real backend, not to `127.0.0.1`.
- [ ] The WordPress cache was cleared.
- [ ] The check from section [10](#10-checking-after-a-release) was done.

## 10. Checking after a release

When a new version is put in place, this is the fastest way to check that everything works:

1. Open the UGD page and press Ctrl+F5 (or Cmd+Shift+R), to bypass the cache. The button at the bottom right should appear.
2. Open the developer tools (F12), the Network section. The files `custom.js` and `styles.css` should have status `200` and the version number in the address.
3. Open the window and click one of the suggestions. In Network a `chat/stream` request should appear with status `200`.
4. If the widget appears but the answers do not come, look at the Console. A CORS error means the domain is not in `CORS_ORIGINS`.
5. Open `…/health` on the backend. It should return `ok`. `…/ready` should return `200`, and if Qdrant is not available, it returns `503`.

| Check | Good result | Bad result means |
|---|---|---|
| the button is visible after a hard reload | the widget is loaded | the files are missing, or the plugin is off |
| `custom.js` and `styles.css` in Network | `200` with `?v=…` | `404`: wrong place; no `?v=`: the plugin is not used |
| a suggestion is clicked | `chat/stream` with `200` | `403`: CORS; no request: the script has an error |
| `/health` | `ok` | the backend is not running |
| `/ready` | `200` | `503`: Qdrant is not available |

## 11. Troubleshooting

The following table covers the most common problems. The first column is what the student or the developer sees, and the second is where to look for the cause.

| Symptom | Most likely cause | What to do |
|---|---|---|
| There is no button on the page | the files are not at the expected place, or the cache is old | look at Network: is `custom.js` `200` or `404`; clear the cache |
| The button is there, but the look is broken | `styles.css` did not load, or it is an old version | raise the version number and clear the cache |
| "I cannot connect to the backend" | a wrong `data-api-url`, the backend is not running, or the page is opened over `file://` | check the address and open `…/health` |
| "The assistant only works on the UGD website" | the domain is not in `CORS_ORIGINS` | add the exact domain, with the protocol |
| "Too many requests" | the request limit was reached (20 per session and 300 per IP in 60 seconds) | wait a minute and try again |
| "The service is temporarily overloaded" | the backend returned `503`, most often because Qdrant is not available | look at `…/ready` and the backend logs |
| The widget appears twice | the plugin is installed both as a normal and as a must-use one, or the tag was also added by hand | leave only one way of embedding |
| Changes to the code are not seen | cache, or the version number was not raised | raise `UGD_AI_AGENT_VERSION` and clear the cache |

If none of this helps, it is best to open the Console in the browser and check the first red error. It almost always tells the cause.

{% hint style="info" %}
The messages in the first column are the ones the real widget shows in Macedonian. Here they are translated.
{% endhint %}

## 12. Frequently asked questions

**Can I use the widget on another website?** Yes, with the same tag, as long as the domain of that website is added to `CORS_ORIGINS` (and, on the Space, to the `allow_origins` list too).

**Do I have to repackage the code for a different backend?** No. The address is in `data-api-url`, so only the tag (or the PHP constant) changes.

**Why is the version number in the PHP file and not in the code?** Because the cache problem is on the page side. The PHP file prints the addresses of the files, and that is the only place where the number can change them.

**Why does the widget not send an API key?** The code is public. A key in it would be visible to everyone, so it would protect nothing. The protection for the widget is the `Origin` check.

**What if the page loads scripts in a strange way?** The widget tries three ways to find its tag. The `id="ugd-ai-agent-script"` is the safest one.

**Does `esbuild` catch my type errors?** No. Run `npx tsc --noEmit` separately.

## 13. Where to make a change

| I want to change… | Where |
|---|---|
| the backend address | `data-api-url` in the tag, or `UGD_AI_AGENT_API_URL` in the PHP file |
| where the files are loaded from | `data-assets-base`, or `UGD_AI_AGENT_BASE` in the PHP file |
| the version number | `UGD_AI_AGENT_VERSION` in the PHP file |
| how the tag is found | `findEmbedScript` in `embed.ts` |
| the build command | `scripts` in `package.json` |
| the allowed domains | `CORS_ORIGINS` (and `allow_origins` in `app.py` on the Space) |
| the local links of the copied page | `localNav.ts` |

**Checklist before embedding on a new site.**

- [ ] The files `custom.js`, `styles.css`, and `assets/` are uploaded.
- [ ] The tag has the correct `data-api-url` (not `127.0.0.1`).
- [ ] The domain of the new site is in `CORS_ORIGINS` (and in `allow_origins` on the Space).
- [ ] Only one way of embedding is used.
- [ ] The check from section [10](#10-checking-after-a-release) passes.

Next: [Interface and accessibility](interface.md).