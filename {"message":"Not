# cybercheck-links-

The July 2026 CyberCheck front end: static pages for a business's public links, menus, booking, reviews, rides and directory, plus the admin editors behind them.

Plain HTML, CSS and JavaScript served by Vercel. Superseded by the React apps ([`Dashboards-users-`](https://github.com/CultureReset/Dashboards-users-), [`gcr-unified`](https://github.com/CultureReset/gcr-unified)) and the [`gcr-api-clean`](https://github.com/CultureReset/gcr-api-clean) API. Nothing current is served from here.

## How it works

Every page is a file: `card.html` (a business's link card), `daily-menu.html` and `daily-items.html`, `booking.html`, `boat-rental-booking.html`, `charter-booking.html`, `artists.html`, `businesses.html`, `directory.html` and more. Shared pieces live in `components/`, `css/` and `js/`. `vercel.json` maps clean URLs to them, for example `/reviews/:site_id` and `/rides`.

The admin side (`admin-editor.html`, `admin-menu-editors.html`, `dashboard.html`, `automations.html`) edits the same data. `PLAN /` holds the planning notes.

The last merges removed hard-coded Twilio references.
