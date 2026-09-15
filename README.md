# cybercheck-links-

Not an app — a mixed dump of static HTML pages, reusable page components, a
real WordPress plugin, a domain/subdomain architecture note, and two folders
of screenshots. No `package.json`, no build step, no `.env`. 289 files.

## The one real piece of code: a WordPress plugin

`wp-plugin/cybercheck-consent/cybercheck-consent.php` — "CyberCheck Review
Consent": *"Adds a SMS review-consent widget to any page via shortcode. Drop
on booking confirmation pages."* Real plugin header, versioned 1.0.0, zipped
copy included alongside the source (`cybercheck-consent.zip`).

## `js/domain.js` is a design document, not code

It's a `.js` file, but the working content is an ASCII architecture diagram
in a comment block: every business gets a free `businessname.cybercheck.app`
subdomain, an optional custom domain via CNAME to `sites.cybercheck.app`, SSL
auto-provisioned, static sites served from Google Cloud Storage / AWS S3.
Worth reading as documentation, not running as a script.

## `components/` — reusable page sections

`shared`, `open-loyalty`, `happy-hour`, `artist-schedule`, `rallly`,
`easy-appointments`, `booking`, `events`, `menu-with-images`,
`menu-no-images` — one `.html` file each, presumably meant to be dropped into
a page rather than run standalone.

## Everything else is loose HTML pages + screenshot dumps

`menu-updates.html`, `mobile_restaurant_homepage.html`, `reviews.html`,
`reviews-page.html`, `photographer-booking.html`, `onboarding.html`,
`directory.html`, `artists.html`, `card.html`, `qr-menu-simple.html`,
`dashboard.html`, and more at the root — 16 standalone pages.

Two folders are almost entirely photos, not code: `PLAN /` (31 files, nearly
all `.PNG`/`.JPG` screenshots) and `sales /` (mixed screenshots plus a handful
of sales-page HTML files, echoing `live-sales-pages-`). **Both directory names
have a trailing space** (`PLAN ` and `sales `, not `PLAN` and `sales`) — that
breaks or surprises a lot of tooling (shell globs, some CI, some editors) and
is worth renaming.

`untitled folder/` — 11 more HTML files, the same "untitled folder" naming
`cybercheck-orchestrator/RECOVERY.md` describes as the source it was
reconstituted from. Whether this is the same folder or a coincidence in
naming habit isn't something the file contents settle either way.
