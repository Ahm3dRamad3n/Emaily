<div align="center">

# Emaily: Frontend

**The web client for Emaily**, a form-to-email routing service: a public marketing site, an authenticated dashboard, and a separate admin panel, built as a multi-page app in plain HTML, CSS and JavaScript.

[**Live demo →**](https://emaily-plus.vercel.app/) · [**Backend repository →**](https://github.com/Ahm3dRamad3n/EmailyBackend)

</div>

---

## What it is

Emaily lets a developer connect an email account they already own, Gmail, Outlook, SendGrid, Resend or plain SMTP, and route form submissions through it with one API key. This repository is the complete client for that service:

- a **public site**, landing page, features, pricing, docs, API reference, support, privacy, terms;
- an **authenticated app**, dashboard, projects, services, templates and a full-page template editor, submission history, analytics, billing, account;
- an **admin panel**, users, projects, templates, services, bans, plans, system logs, platform analytics.

It is a multi-page application: every route is a real `.html` file, not a client-side route. One shared script (`js/app.js`) drives the interactivity of every page.

> The API lives in a separate repository: [EmailyBackend](https://github.com/Ahm3dRamad3n/EmailyBackend).

## Project status

Emaily is an educational project, built end to end, database, API, background jobs, security, this client, and a live deployment you can sign up for and use.

Its scope limits are deliberate: there is no payment provider, so the pricing page is informational and a paid plan is activated by an admin rather than bought.

## Pages

**Public.** Reachable without an account.

| File | Page |
|---|---|
| `index.html` | Landing page: positioning, routing animation, how it works, capabilities, integrations, security, pricing preview |
| `app/features.html` | Every capability, grouped by purpose |
| `app/pricing.html` | Free, Pro and Business plans with their limits, and how quota overruns behave |
| `app/docs.html` | Quick start, access modes, template variables, submitting from code, logs and retries |
| `app/api-reference.html` | Endpoint reference with request/response tables and copyable cURL and JavaScript snippets |
| `app/support.html` | Complaint and suggestion forms, searchable FAQ |
| `app/privacy.html`, `app/terms.html` | Legal pages |

**Account.** `src/login.html`, `src/register.html` (consumes the `?token=` from the verification email), `src/reset-password.html` (consumes the `?token=` from the reset email).

**Application.** Requires a session.

| File | Page |
|---|---|
| `src/dashboard.html` | Account summary, plan, remaining quota |
| `src/projects.html` | Create and edit projects, regenerate keys, access mode, domain allow-list, pause/resume, delete, unlock |
| `src/services.html` | Connect Gmail or Microsoft (OAuth popup), Resend or SendGrid (API key), SMTP (app password); edit, pause, delete |
| `src/templates.html` | Templates per project |
| `src/template-editor.html` | Full-page editor: subject and HTML, recipients, CC/BCC/reply-to, service, history flag, reCAPTCHA v2, App Check, auto-reply, attachments, test submission, copy-paste snippets in Browser JavaScript, Node.js, Python and C# |
| `src/history.html` | Submissions per project: status, stored payload and rendered HTML, error, AI summary, manual retry |
| `src/analytics.html` | Volume and success rate, account-wide and per project, drawn as inline SVG |
| `src/billing.html` | Current plan and subscription, invoices, plan change (Free downgrade; paid plans via the admin) |
| `src/account.html` | Profile, password, account deletion |

**Admin.** Requires the `Admin` role, and uses a different accent palette so it is obvious which app you are in.

`admin/index.html` (overview), `admin/analytics.html`, `admin/users.html`, `admin/projects.html`, `admin/templates.html`, `admin/services.html`, `admin/banned.html`, `admin/plans.html`, `admin/logs.html`.

## How it talks to the API

Two files hold everything that is not page logic.

**`js/env.js`, configuration.** One export:

```js
export const BASE_URL = "https://localhost:7104/api";
```

`BASE_URL` is the full API base including `/api`, and it is imported by `js/api.js` and `js/app.js`. Every request, the OAuth launch form, and the popup origin check are derived from it. **This file is gitignored and is not in the repository**, see Getting started.

**`js/api.js`, transport and services.**

- A `transport()` helper builds `${BASE_URL}${endpoint}`, attaches `Authorization: Bearer <access token>` when a token is passed, and handles JSON and multipart bodies.
- `tokenStore` keeps the access and refresh tokens in `localStorage` under `emaily_access_token` and `emaily_refresh_token`.
- `refreshAccessToken()` serialises refreshes: only one refresh request is in flight at a time, and concurrent callers wait for it. A rejected refresh clears the tokens and dispatches a `session-expired` event; a 5xx refresh dispatches `server-error`.
- `ApiError` carries the message, the HTTP status and the parsed body, so pages can distinguish 400 from 401 from 403.
- Service modules map to the API: `AuthService`, `UserService`, `BillingService`, `ProjectService`, `ServiceService`, `IntegrationService`, `TemplateService`, `SubmissionService`, `AnalyticsService`, `AdminService`.
- `startOAuth(provider, serviceId, fromName)` calls `POST /oauth/start` and returns the state token.

**`js/app.js`, the app shell.** Each page declares itself with `<body data-page="…">`. On load, `app.js` maps that key to its URL (`PAGE_URLS`) and to its init function (`PAGE_INIT`), mounts the shared navbar, sidebar and footer into empty containers the pages provide (`#navbar-root`, `#sidebar-root`, `#dynamic-footer`), enforces the page's auth and admin guard, and runs the page's init.

All interactivity goes through one delegated click handler keyed by `data-action`; there are more than 60 distinct actions (CRUD, tabs, copy, retry, unlock, pagination, admin actions). Adding a control usually means adding a `data-action` value and a case.

### The OAuth connect flow

1. The page calls `startOAuth(...)`; the API returns a short-lived `state`.
2. The page opens a popup named with a random id, then builds a hidden form that POSTs `state` to `${BASE_URL}/oauth/launch` with `target` set to that popup. The state travels in the body, not the URL.
3. The API redirects the popup to Google or Microsoft. This is why the site's Content-Security-Policy needs `form-action` entries for the API origin and both providers (see Deployment).
4. On success or failure the popup posts `oauth_done` or `oauth_error` to the opener. The handler checks `event.origin` against the API origin and `event.source` against the popup before doing anything.
5. The flow gives up after 5 minutes, or when the popup is closed.

Tokens never pass through the browser in this flow; the API stores them and the page simply reloads the service list.

## Design system

The look is deliberate: dark navy surfaces, a faint blueprint grid, no border radius, dashed structural borders, hard offset shadows. Every theme value is a CSS variable in the `:root` block of `css/style.css`, so the whole site can be re-themed from one place. The admin panel redefines the accent variables at the bottom of that file.

Conventions worth knowing before editing styles:

- Structural borders are dashed; state indicators (focus rings, active tabs) are solid, so feedback is never lost in the sketch-line styling.
- Buttons press into their shadow on click; cards lift away from theirs on hover.
- Motion is kept cheap: the grid is `position: fixed` rather than `background-attachment: fixed`, the routing animation moves with `transform`, and the decorative glow orbs are disabled. `prefers-reduced-motion` is respected.

## Tech stack

| | |
|---|---|
| Markup and styling | Semantic HTML5, Tailwind CSS (compiled, not from a CDN) plus `css/style.css` for the design system |
| Scripting | Vanilla JavaScript (ES2020+), native ES modules, no framework |
| Fonts | Sora, Inter and JetBrains Mono from Google Fonts |
| Analytics | Google Analytics, injected by `app.js` (measurement id `G-2C5RFCVWX8`) |
| Build | Tailwind CLI only (`tailwindcss` 3.4.x as a dev dependency); no bundler, no transpiler |
| Hosting | Vercel, static output, with headers and caching defined in `vercel.json` |

Because the scripts are native ES modules, the site **must be served over HTTP**. Opening `index.html` from the filesystem will not work.

## Repository structure

```
/
├── index.html                 landing page
├── app/                       public pages (features, pricing, docs, api-reference, support, privacy, terms)
├── src/                       authenticated app pages
├── admin/                     admin panel pages
├── js/
│   ├── env.js                 BASE_URL (gitignored, created locally, not in the repo)
│   ├── api.js                 transport, token storage and refresh, service modules
│   └── app.js                 page bootstrap, rendering, guards, the data-action handler
├── css/
│   ├── input.css              the three @tailwind directives
│   ├── tailwind.css           compiled Tailwind output (committed build artifact)
│   └── style.css              the design system
├── assets/                    logo, routing animation
├── tailwind.config.js         content globs and font families
├── vercel.json                clean URLs, CSP and the other security headers, cache rules
├── robots.txt, sitemap.xml    crawler files
├── googleb9ba8f2840f23dc9.html  Google Search Console verification file
└── package.json               the single dev dependency: tailwindcss
```

## Getting started

**1. Create `js/env.js`.** It is gitignored, so a fresh clone has no configuration and every page fails at the first import (`Failed to resolve module specifier "./env.js"`), leaving a blank screen.

The repository should carry a committed template, `js/env.example.js`, with no real values:

```js
// js/env.example.js
export const BASE_URL = "https://localhost:7104/api";
```

Copy it and adjust for your API:

```bash
cp js/env.example.js js/env.js
```

`BASE_URL` must include the `/api` segment. For the deployed API that is its origin plus `/api`; for a local backend the `https` launch profile listens on `https://localhost:7104`.

**2. Build the CSS.** Tailwind is compiled, not loaded from a CDN, and the compiled file is what the pages link:

```bash
npm install
npx tailwindcss -i ./css/input.css -o ./css/tailwind.css --minify
```

Run this after adding or changing Tailwind classes in any `.html` or `.js` file. `tailwind.config.js` scans `index.html`, `app/**/*.html`, `src/**/*.html`, `admin/**/*.html` and `js/**/*.js`, so a class used only in a file outside those globs will not be generated.

`css/tailwind.css` is **committed on purpose**: the site is deployed as static files with no build step on the host, so the compiled output has to be in the repository. Treat it as a build artifact, do not hand-edit it, and do not expect the deployed site to pick up class changes until it is rebuilt.

**3. Serve the repository over HTTP.**

```bash
npx serve .
# or: python3 -m http.server 3000
# or the VS Code Live Server extension
```

Open the served root for the landing page, or `/src/login.html` to reach the app. Paths in `app.js` are resolved from the site root, so serve the repository root, not a subfolder.

**4. Allow the origin on the API.** The API's `ClientUrl` setting drives CORS and the OAuth origin checks, so a local frontend origin must match it, and the backend must allow credentials from that origin.

## Deployment

The site is deployed on Vercel as static output, with `vercel.json` supplying the headers. Points that matter:

- **`js/env.js` must exist in the deployed output.** Since it is gitignored, a deploy straight from the repository will be missing it. Add the file to the deployment (for example by committing a real `js/env.js` for that environment, or by generating it in a build step) and set `BASE_URL` to the deployed API.
- **Content-Security-Policy.** The header in `vercel.json` is the security boundary for the page, and the OAuth popup flow depends on it:

  - `form-action` must list `'self'`, the API origin, `https://accounts.google.com` and `https://login.microsoftonline.com`. The connect flow submits a hidden form to the API, which then redirects to the provider; drop any of these and the popup dies silently.
  - `connect-src` must list the API origin, or every `fetch` to the backend is blocked.
  - `script-src` allows `'self'` and inline scripts (the pages and `app.js` rely on it), plus Google Tag Manager for analytics.
  - `style-src` allows Google Fonts, `img-src` and `media-src` cover the analytics endpoints and the local animation.

  The API origin is written into the CSP by hand. **Changing the API host means editing `vercel.json` as well as `js/env.js`.**
- **`Cross-Origin-Opener-Policy: same-origin-allow-popups`** is required for the OAuth popup to keep its `window.opener` reference; with a stricter value the `postMessage` handshake never arrives.
- `cleanUrls` and `trailingSlash: false` mean `/src/login.html` is also reachable as `/src/login`. Links inside the app are generated from `PAGE_URLS` and work either way.
- `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, HSTS and a restrictive `Permissions-Policy` are set on every response. `/css/` and `/js/` are served with `must-revalidate`; `/assets/` is cached for a week.

## Known limitations

- **`js/env.js` is not in the repository**, so a clone is not runnable until it is created. This is the first thing to fix for anyone cloning the project.
- **`BASE_URL` is switched by hand.** There is no environment selection; the deployed value lives in the deployed copy of `js/env.js`.
- **Tailwind output must be rebuilt and committed** after any class change, and a forgotten rebuild ships stale styles.
- **Tokens are kept in `localStorage`**, readable by any script running on the origin.
- **Frontend guards are not security.** The `src/` and `admin/` redirects exist for navigation; the API enforces authorization.
- **Secondary data fails quietly.** Non-essential calls fall back to empty values, so a panel can render empty instead of showing an error.
- **Some comments are stale.** `js/api.js` refers to a `CHANGELOG.txt` that is not in the repository.
- **Chart colours are inline hex values** in `app.js`, so they do not follow theme changes.
- **The analytics measurement id is hardcoded** in `app.js`.
- No automated tests and no linting setup.

## Screenshots

<!-- Add images to docs/screenshots/ and replace this comment with a table, for example:

| Landing | Dashboard | Template editor |
|---|---|---|
| ![](docs/screenshots/landing.png) | ![](docs/screenshots/dashboard.png) | ![](docs/screenshots/template-editor.png) |
-->

The live demo at [emaily-plus.vercel.app](https://emaily-plus.vercel.app/) shows every screen described above.

## Author

**Ahmed Ramadan**, [portfolio and contact](https://ahm3dramad3n.github.io/portfolio/en/contact.html)

## License

Released under the **Emaily Personal & Educational License**, see [`LICENSE`](./LICENSE) for the authoritative text. In short: you may read, study and learn from the code and reuse snippets for personal or educational purposes; you may not use the Emaily name, logo or design system, host a clone as your own product, or use it commercially. The software is provided "as is", without warranty of any kind.
