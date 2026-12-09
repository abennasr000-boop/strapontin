# Project documentation

This folder is the project's memory. It answers two questions for anyone on the team:

1. **What do we know, and where does it come from?** → `knowledge/`
2. **What did we decide, on what grounds, and is it still valid?** → `decisions/`

Client and team reviews are logged in `feedback/`; the client's prompts, word for word and grouped by conversation, are in `prompt-log.md`. Dated changes to the prototype, with links to the records behind them, are in `changelog.md`. The current pages and routes of the prototype are mapped in `sitemap.md` (text, every route) and `site-map.html` (visual). Ideas raised but not built live in `ideas/`. The December 2026 research review (the compiled recommendations, the site checked against them, and the update plan) is in `update-plan-2026-12-research.md`. The `contribution-matrix.md` file links the two: for each piece of knowledge, the concrete things it changed in the product.

## How the system works

**Knowledge notes (`knowledge/Kxx-*.md`)** hold one source or body of evidence each: what it says, how reliable it is, its limits, and which decisions rely on it. A claim we could not verify ourselves is marked as such.

**Decision records (`decisions/Dxxx-*.md`)** hold one decision each, always with the same fields:

- **Status**: Accepted · Provisional (accepted but must be tested) · Open · Superseded
- **Context**: the problem
- **Decision**: what we do
- **Arguments**: why, each tied to a knowledge note (`K..`), a feedback entry (`F..`) or stated as our own judgement
- **Risks / what would change our mind**
- **Where it shows** in the prototype

**Rules**

- Never edit a decision to change its meaning. Write a new one and mark the old one `Superseded by Dxxx`.
- Every design choice that costs more than an hour to reverse gets a record.
- An argument without a source is allowed, but must be labelled "judgement".
- When new evidence arrives (a user test, a client review), add it to `knowledge/` or `feedback/` first, then update the decisions it touches.

## Index of decisions

| ID | Decision | Status |
|---|---|---|
| D001 | Build a standalone prototype instead of editing the Lovable project | Accepted |
| D002 | Cover the full journey: home, film, venue, booking | Accepted |
| D003 | French by default, English toggle, "English-friendly" filter | Accepted |
| D004 | Keep the name Strapontin | Accepted |
| D005 | Programme dates generated from today; started screenings not bookable | Accepted |
| D006 | A when / where / version finder on the homepage | Accepted; "Tonight" superseded by D042 |
| D007 | Every showtime is a ticket showing price and "Réserver" | Accepted; stub colour changed by D043 |
| D008 | Film cards show venue count, next showtime, lowest price | Accepted |
| D009 | All-in pricing and reassurance strip under the header | Accepted; the strip itself is gone since v3 (see its update) |
| D010 | No urgency or crowd signals; legitimacy through critics and programmers | Accepted |
| D011 | Engagement hooks: bookmark, follow, list without account, carnet | Accepted |
| D012 | Search with autocomplete across films, people, seasons, venues | Accepted |
| D013 | Card payment delegated to Stripe's hosted form | Accepted |
| D014 | Identity v1: bold Didone, geometric posters, circled word, seat mark | Superseded by D015 |
| D015 | Identity v2: film grain, hazy stills, light serif + typewriter, lines only on actions | Superseded by D022 |
| D016 | Homepage opens on the photo gallery, finder second | Superseded by D021 |
| D017 | Palette mood: Faded print or Dusk | Closed by D022 |
| D018 | Sticky header | Accepted |
| D019 | Accessibility and consent baseline | Accepted; raised to AAA by D029 |
| D020 | This documentation system | Accepted |
| D021 | Home page is a filterable poster gallery, with a list view | Accepted as goal; **untested** |
| D022 | Identity v3: the grid sheet | Accepted (direction); colour values revised by D030 |
| D023 | Real film posters in the internal mockup | Internal review only; **rights not cleared** |
| D024 | Home gallery layout: mosaic, drift or accordion | Decided: Mosaïque, built; motion revised by D038 |
| D025 | Search and filters in a floating dock at the bottom centre | Accepted; refined by D034, D035; first phone test F006 |
| D026 | Test catalogue is films only, every title with a poster | Films extended by D037 and D039 (44 films); films-only scope superseded by D042 |
| D027 | Microsoft Clarity tracking tag kept on the prototype | Accepted for the test; loads only after cookie consent |
| D028 | Google Analytics 4 tag on the prototype | Accepted for the test; loads only after cookie consent |
| D029 | Accessibility target: WCAG 2.2 AAA where it can be met, with named exceptions | Accepted; automated checks only |
| D030 | Colour values revised for 7:1 text contrast | Accepted; client to confirm the darker look |
| D031 | Accessible names, link context, status announcements, heading structure | Accepted |
| D032 | Keyboard focus ring and dialog behaviour | Accepted |
| D033 | Targets of at least 44 × 44 px | Accepted; seat map excepted |
| D034 | Dock filters: native selects under a visible label, and their wording | Accepted |
| D035 | Phone performance rules: what may re-render, what is too costly | Accepted; **not yet confirmed on real devices** |
| D036 | Interface wording and the header on narrow phones | Accepted; header refined by D043 |
| D037 | Catalogue extended to 35 films; Wikipedia poster limit confirmed | Accepted for the test |
| D038 | Gallery motion: a film opens out of its tile, nothing is stretched | Accepted; refined by D040 |
| D039 | The test catalogue grows to 44 films (16 added, merged with D037) | Accepted for the test; extends D026 and D037 |
| D040 | Gallery motion: slower unfold, gliding neighbours, grain veil | Accepted; refines D038; emulation only |
| D041 | The test programme is spread across every filter | Accepted for the test |
| D042 | Day and time are separate filters; "Ce soir" is no longer a date | Accepted; **untested** |
| D043 | The "Réserver" stub is orangeade at rest, not only on hover | Accepted |
| D044 | Dark mode | Accepted; **not checked on real devices** |
| D045 | Practical facts in plain words: prices, versions, access, entry, Paris time, sold out | Accepted; **untested** |
| D046 | Letterboxd as a mock: watchlist, ratings, friends | Accepted as a mock; **real feasibility unchecked** |
| D047 | Checkout trust: no default payment method, card area, help, seller, next steps, legal pages | Accepted; to be tested (K09 part 4 protocol) |
| D048 | A theatre page built on the cinema gallery | Accepted for the test; supersedes D026's films-only scope |
| D049 | Header with four destinations: Cinéma, Théâtre, Agenda, Salles | Accepted; refines D036 |
| D050 | One legal information page | Accepted for the prototype; publisher details to complete |
| D051 | Theatre branch merged into the main site; the opened card's poster column sized from its height | Accepted |
| D052 | Header tools on the right; a calendar to pick a specific day | Accepted; **untested** |
| D053 | No carnet fare or carnet payment in booking | Accepted; carnet still shown on Venues and in price tables |
