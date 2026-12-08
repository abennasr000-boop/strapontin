# Strapontin

Discovery and booking for the independent cinemas and pocket theatres of Paris. UX course project (EMLV). Private repository, shared with the project team only.

| What | Where |
|---|---|
| Clickable prototype (current, v3) | `site/index.html` |
| Brand identity guide (current, v3) | `site/identity.html` |
| Earlier versions | `site/archive/` |
| Original Lovable prototype (v0) | https://pocket-stage-passport.lovable.app/ |
| Site map of the prototype | `docs/site-map.html` (visual), `docs/sitemap.md` (text, every route) |
| Why things are the way they are | `docs/` (start with `docs/README.md`) |
| Research review and update plan (Dec 2026) | `docs/update-plan-2026-12-research.md` |
| The client's prompts, word for word, by conversation | `docs/prompt-log.md` |
| Working rules for contributors (tracking tags, accessibility) | `CONTRIBUTING.md` |

## Run locally

```bash
python3 -m http.server 4173 --directory site
```

Then open http://localhost:4173. Both pages are single self-contained HTML files (fonts load from Google Fonts).

## Status (8 December 2026)

- Research review: the team's research summaries were compiled into 29 recommendations, the site was checked against each, and the plan was carried out. Start with `docs/update-plan-2026-12-research.md`.
- New since 1 Dec: separate day and time filters (no "ce soir"), orangeade "Réserver" at rest, dark mode, a **mock** Letterboxd link, sold-out showtimes, and a clearer checkout (no default payment method, separate card area, help, legal page).
- Still true: venues, showtimes and prices are fictional; payment is simulated; the Letterboxd data is a demo account; the prototype has not been tested with users.

## Status (14 November 2026)

- v3: the home page is a filterable poster gallery with a list view (D021); identity follows the grid-sheet reference (D022).
- The mockup shows real film posters looked up on Wikipedia when you run it locally. They are for internal review only, are not stored here, and their rights are not cleared (D023). The published page shows typographic tiles instead.
- Venues, showtimes and prices are fictional. Payment is simulated. Nothing has been tested with users yet.
- 1 December 2026: 44 films and a theatre page with 14 classic plays and public-domain posters (D048); a legal information page (D050). (Merged into the main site on 8 Dec 2026; see D051.) See `docs/changelog.md`.
