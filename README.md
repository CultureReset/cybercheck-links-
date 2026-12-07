# cybercheck-links-

**What it is:** a snapshot of the CyberCheck front end from mid 2026: about 130 static HTML pages, 55 JavaScript modules, a sales-material folder and planning screenshots. CyberCheck is the private business network behind Gulf Coast Radar. Plain HTML, CSS and JavaScript, served by Vercel with no build step, last changed functionally on 2026-07-27.

**What it does:** it holds three things.
1. The public pages a business gets: a QR menu (`/:slug/menu`), a links page, a mobile home page, booking pages for photographers, charters and boat rentals, reviews, rides, a directory and a search page.
2. The business owner's dashboard and menu editors (`dashboard.html`, `restaurant-editor.html`, `menu-editor-clean.html`, the daily-menu pages), plus an all-sites admin (`admin-editor.html`, about 8,000 lines).
3. CyberCheck and "aWavegent" sales pages, pitch decks, white papers and seed data for sample businesses.

**Status:** snapshot, superseded. The earlier README says the React apps (`Dashboards-users-`, `gcr-unified`) and the `gcr-api-clean` API replaced it. Nothing in this repo runs on its own: every page calls remote Supabase and Vercel APIs.

## Where it fits

It is the old "CyberCheck" half of the product: the private business network where each business keeps its menu, hours, bookings and reviews, which Gulf Coast Radar (the public visitor guide) then shows. It matches the "email-first intake" story only loosely: here a business edits its own data through a dashboard or a texted update link (`/update/:token`), not by email. It is separate from the box, Paperclip and the approval flow. Related repos: `cybercheck-login`, `cybercheck-api-database`, `cybercheck-dashboard`, `gcr-unified`, `gcr-public`, `Dashboards-users-`, `gcr-api-clean`.

## How it works

1. `vercel.json` rewrites clean URLs to the static files: `/:slug/menu` to `qr-menu.html?slug=...`, `/:slug/menu-photo`, `/:slug/home`, `/:slug/links`, `/:slug/book` (photographer), `/:slug/charter`, `/:slug/rent`, `/:slug/edit`, `/update/:token` (menu editor opened from a link), `/reviews/:site_id`, `/rides`, `/rides/join`, `/search`, `/directory` and `/card`.
2. A page reads the business slug from the URL and loads its data. Public pages call the GCR API (`gcr-api-gules.vercel.app`, also `gcr-api-clean.vercel.app` in some pages). The dashboard talks to Supabase directly from the browser.
3. `js/supabase-client.js` creates the Supabase client with a public "anon" key and caches the signed-in session and the business record. `js/cc.js` (`CC`, 1,148 lines) is the API client the dashboard modules call (`CC.dashboard.getBookings()` and so on). Login goes through Supabase Auth; signup goes through the backend API, which needs a service key to create the first records. `js/auth.js` holds signup, login and reset.
4. `dashboard.html` loads one module per area, and `js/module-loader.js` shows or hides sections by business type (rental, restaurant, salon, shop, service). `js/router.js` switches sidebar sections. Modules include bookings, calendar-view, availability, inventory, addons, locations, waivers, waitlist, menu, specials, staff, customers (a small CRM), coupons, reviews (1,055 lines), messaging (SMS notices, voice AI), analytics, SEO, social, billing, domain, publish, media, theme, page builders, a CSV importer (9 record types), a site/website-content editor and `ai-assistant.js` (calls `/api/dashboard/ai-chat`; no keys in the browser).
5. The sales pages call `js/sales-config.js` (`SalesConfig.load`), which overlays text from `/api/gcr/sales-page/<id>` on hard-coded defaults and falls back silently to the defaults.
6. Small embeddable widgets: `js/review-consent-widget.js`, `js/ride-request-widget.js`, `js/gcr-live-photo.js` (verified live food photo), `js/ar-hunt-manager.js` (a location-based AR treasure hunt). `wp-plugin/cybercheck-consent` is a WordPress plugin that adds the review-consent widget by shortcode.

## What's inside

| Path | Contents |
| --- | --- |
| Root `*.html` (50 pages) | Public pages (`qr-menu`, `qr-menu-simple`, `links-page`, `mobile_menu_with_photos`, `mobile_restaurant_homepage`, `card`, `review`, `reviews-page`, `rides`, `directory`, `businesses`, `search`, `artists`, `booking` and three booking pages), owner tools (`dashboard`, `restaurant-editor`, `simple-edit`, the `menu-editor-*` family, `daily-menu`, `daily-items`, `menu-setup`, `menu-update*`, `onboarding`, `signup`, `login`, `reset-password`, `partner-portal`, `taxi-dashboard`), admin (`admin-editor`, `admin-menu-editors`, `automations`), and marketing (`index`, `gcr`, `platform`, `reviews`, `gcr-for-business 4`). Several are older variants or backups (`menu-old`, `menu-editor.html.backup`, `test-menu`). |
| `js/` | 55 files: the dashboard modules above, `cc.js`, `supabase-client.js`, plus vendored libraries (`choices`, `dayjs`, `flatpickr`, `fullcalendar`, `pikaday`, `signature_pad`, `swiper`). |
| `components/` | 16 HTML snippets: menu with and without images, specials, happy hour, events, booking, artist schedule, shared, and stubs named after open-source tools (alfio, castopod, easy-appointments, frappe, open-food-network, open-loyalty, open-table-alt, rallly). |
| `css/` | 8 stylesheets (dashboard, sales, AI assistant, analytics, and vendored widget CSS). |
| `templates.json` | Four page templates and their routes: dark photo menu, dark home, links/bio page, QR menu. |
| `sales /` (104 files) | Sales pages for CyberCheck, "aWavegent" (booking for activities, charters, restaurants, services), reviews and GCR; `sales /Plans /` has pitch decks (.pptx), white papers (.docx, .pdf), a provisional patent specification, launch plans (`Launching .txt`, `Launch gcr .txt`), screenshots, and seed data for sample businesses (Cobalt, Dockside, Tee Off, Sunny Lady as .sql and .json); an `Awavegent/` folder has 14 landing pages. |
| `PLAN /` (31 files) | Planning screenshots (28 PNG and 3 JPG, mostly UUID file names) with no text, about 46 MB. |
| `untitled folder/` (11 files) | Loose copies of sales and menu pages. |
| `wp-plugin/` | WordPress review-consent plugin (`cybercheck-consent.php`, `readme.txt`) and its zip. |
| `img/`, `IMG_1007.jpg` | Logos and photos. |
| `cybercheck-links.code-workspace`, `.DS_Store` | Editor and Mac leftovers. |

## Run / deploy

No build. Open pages from any static server, or deploy to Vercel (`vercel.json` holds the rewrites). The pages need live access to Supabase and the GCR/CyberCheck APIs. There are no tests, no package manifest, no Dockerfile, and no environment variables: all configuration is hard-coded in the pages (`window.CC_API_BASE`, `SUPABASE_URL`, and similar constants).

## Last month

- 2026-11-11: two README-only commits. No code or content changes since 2026-07-27 (the last two commits removed leftover Twilio references from text and comments, 2026-07-25 and 2026-07-27).

## Gaps and risks

- **Keys in client code (by path):** public Supabase "anon" keys in `js/supabase-client.js`, `signup.html`, `onboarding.html`, `reset-password.html`, `dashboard.html` and `sales /index 2.html`, for two different Supabase projects; a Stripe publishable test key in `dashboard.html`. These are meant for browsers, but they tie the pages to those projects and should be checked against the projects' row-level security. I found no secret or service key. The admin page has fields where a Stripe secret key and Square application id can be typed (`admin-editor.html`, `js/oauth.js`); they hold placeholders only.
- Hard-coded API hosts (`gcr-api-gules`, `gcr-api-clean`, `cybercheck-links.vercel.app`, `cybercheck-login`, `gcr-rosy`) mixed across pages, so behaviour depends on which hosts are still live.
- Several pages are Beachside Circle Boats-specific templates (comments say so) rather than generic.
- `card.html` and sample data carry real-looking business and person names from the owner's test set.
- Large binaries in git (pitch decks, white papers, zips, about 46 MB of screenshots).
- Many duplicates and numbered copies (`... 2.html`, `... 3.html`, `.backup`), and component stubs named after other open-source projects that contain only HTML.
- Replaced by React apps and `gcr-api-clean`; do not extend this version.
