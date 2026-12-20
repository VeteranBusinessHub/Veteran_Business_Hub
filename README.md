# Veteran Business Hub

Bilingual (UA/EN) guide to benefits, business grants, discounts and opportunities for Ukrainian veterans, serving personnel, families of the fallen and foreign defenders.

Static site, no build step. Deployed on Vercel. Content is refreshed weekly.

Live site: https://veteranbusinesshub.vercel.app

## Files

- `index.html` — the main directory (cards are rendered from data in the page).
- `guides/` — question-focused guide pages (UBD status, land plots, grants, foreign volunteers) for search engines. Each guide folder holds one `index.html`; shared styles are in `guides/guide.css`.
- `sitemap.xml`, `robots.txt`, `og-image.png` — search and social sharing.

## URL parameters on the main page

`?lang=en`, `?cat=<category>` (e.g. `grant`, `home`), `?a=<audience>` (`ubd`, `inv`, `fam`, `rod`, `srv`, `for`) and `?q=<search>` open the directory pre-filtered. Guides link to it this way.

## When updating

When you add a new page, add it to `sitemap.xml`. When a guide's facts change, update its "Оновлено / Updated" date, the `dateModified` in its JSON-LD and its `lastmod` in `sitemap.xml`.
