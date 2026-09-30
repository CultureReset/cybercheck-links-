# cybercheck-links-

A static website folder of CyberCheck / Gulf Coast Radar business pages: menus, booking, reviews, editors and dashboards.

## What it is

Plain HTML, CSS and JavaScript with no server code and no build step. It holds the customer-facing pages (QR menus, link pages, booking pages, review pages) and the owner-side pages (dashboard, menu editors, onboarding, signup), plus sales material and screenshots. It is not an app on its own: every page reads and writes data through hosted APIs and Supabase.

## How it works

- 289 tracked files. Roughly 50 `.html` pages sit at the repo root (for example `qr-menu.html`, `links-page.html`, `restaurant-editor.html`, `menu-editor-clean.html`, `dashboard.html`, `onboarding.html`, `signup.html`, `reviews-page.html`, `directory.html`, `search.html`).
- `vercel.json` has 15 rewrites that give pretty URLs: `/:slug/menu`, `/:slug/links`, `/:slug/edit`, `/update/:token`, `/:slug/book`, `/:slug/charter`, `/:slug/rent`, `/reviews/:site_id`, `/rides`, `/directory`, `/card`, `/search`.
- `js/` (55 files) holds the dashboard modules: bookings, menu, reviews, billing, oauth, page builder, CSV import and more. `js/domain.js` is a comment-only architecture note.
- `components/` has 16 drop-in HTML blocks (events, specials, happy-hour, booking, menus). `templates.json` lists page templates.
- `wp-plugin/cybercheck-consent/` is a WordPress plugin that adds an SMS review-consent widget through a shortcode (a zip copy is alongside).
- `sales /` (trailing-space folder), `PLAN /` (screenshots) and `untitled folder/` (draft HTML) are sales, planning and scratch material.
- Pages call hosted APIs with `fetch`. Counts in the code: `gcr-api-gules.vercel.app` (36 references), `cybercheck-links.vercel.app` (11), `gcr-api-clean.vercel.app` (8), plus a few to `cybercheck-login`, `circle-boats-main-` and `launching-gcr`. Some pages also use Supabase directly from the browser.

## Run it

There is nothing to install and no environment variables.

```sh
python3 -m http.server 8000     # then open http://localhost:8000/index.html
```

The pretty URLs in `vercel.json` only work on Vercel. Pages need the live external services to show real data.

## Status

In use as a deployed static front end (the code refers to it as `cybercheck-links.vercel.app`), but messy: working pages, older copies and sales assets are mixed together, and large parts are an asset dump.

## Where it fits

```mermaid
flowchart LR
  U[Customers and owners] --> L[cybercheck-links- static pages<br/>cybercheck-links.vercel.app]
  L -->|fetch /api/gcr, /api/dashboard| G[gcr-api-gules.vercel.app]
  L -->|menu and daily pages| C[gcr-api-clean.vercel.app]
  L -->|browser Supabase client| S[(Supabase projects)]
  L -.-> CL[cybercheck-login.vercel.app]
```

## Related repos

- `live-gcr-`: its `admin/` pages and much of its `js/` are near copies of files here.
- `gcr-api-clean`: newer backend that some pages already call.
- `cybercheck-login`, `circle-boats-main-`, `launching-gcr`: other sites this code links to.
- `live-sales-pages-`: the sales material here echoes it.
