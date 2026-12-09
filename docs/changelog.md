# Changelog

What changed in the prototype, newest first. Each line points to the records that explain why. Earlier history is in the decision records (D001–D028) and in git.

## 9 Dec 2026 · Carnet removed from the whole site
Trigger: client request (D053, update).
- **Removed:**
  - the carnet block on the Venues page;
  - the "Place carnet" row in cinema price tables;
  - "Carnet x €" next to venues on film pages;
  - the carnet prices in the venue data.
- **Checks:**
  - no page mentions a carnet;
  - a cinema booking runs to the e-ticket;
  - axe-core, 56 runs (FR/EN, light/dark, desktop/phone; booking steps, Venues page, a venue page, a film page): no violations once the page has settled. A run taken during the scroll to the payment step flagged the step buttons as partly under the header; this is a timing artefact.

## 9 Dec 2026 · No carnet in booking
Trigger: client request (D053).
- **Booking:** step 1 no longer offers "Place carnet" for cinemas, and step 4 no longer offers "Carnet Strapontin". Fares are full, reduced and child; payment is by card or Pass Culture.
- **Wording:**
  - the price line no longer mentions carnets;
  - the Venues page no longer tells visitors to pick "Place carnet" when booking.
- **Still shown (to decide):** the carnet offer on the Venues page and the carnet price in cinema price tables (D053, risks).
- **Checks:**
  - a cinema and a theatre booking run to the e-ticket;
  - axe-core, 40 runs (FR/EN, light/dark, desktop/phone; booking steps 1, 3, 4 and the Venues page): no violations.

## 8 Dec 2026 · Header tools on the right, date picker
Trigger: client request (D052).
- **Header:** language, dark mode and My list now sit at the right end of the top bar on desktop too.
- **Pick a date:**
  - "Choisir une date…" in the dock's "Quand" filter opens a calendar of the programme's 7 days;
  - a day with nothing to show under the other filters is disabled and says why;
  - the picked date shows in the filter and the page title.
- **Checks:**
  - axe-core, 64 runs (FR/EN, light/dark, desktop/phone; cinema and theatre; home, calendar, calendar with restrictive filters, picked date): no violations;
  - the dock still fits from 320 px;
  - every enabled day was verified to return results.

## 8 Dec 2026 · Site map updated
- `docs/sitemap.md`, a text site map listing every route, written on 1 Dec on a branch that was never merged (`claude/awesome-planck-klpfre`), is merged and refreshed: theatre, legal page, new filters, Letterboxd, 44 films, 14 plays, 7 venues, 7 seasons.
- `docs/site-map.html`, and its shareable page, now shows the 8 Dec features, each marked "new":
  - the time filter;
  - the Letterboxd mock (tiles, opened film, My list, linking dialog);
  - dark mode;
  - plain-word facts and sold-out pages;
  - the new summary and payment steps;
  - legal page additions;
  - address and métro on venue cards;
  - country search;
  - filters carried into film pages.
- Season count corrected to 7.

## 8 Dec 2026 · Theatre page merged back into the site
Trigger: the client noticed the plays had disappeared. They never had: the theatre work of 1 Dec (now D048–D050, F011) was committed after its pull request was merged, and never reached `main`. This entry merges it with the 8 Dec update (D051).
- **Theatre is back:** 14 plays at three theatres, at `#theatre` and `#piece-…`, with the 8 Dec features:
  - the time filter;
  - the orangeade "Réserver";
  - dark mode;
  - plain-word facts (a version line for plays: "Jouée en français", English surtitles);
  - sold-out performances;
  - the new checkout.
  Letterboxd is a film service, so plays show no Letterboxd marks.
- **Header:** Cinéma · Théâtre · Agenda · Salles (D049), plus the dark mode switch on desktop (D044).
- **One legal page:** the 1 Dec page (D050: legal notice, terms, privacy and cookies, accessibility, credits) replaces the 8 Dec summary page. The 8 Dec additions moved into it: the seller, what is not refunded, the theme setting, Letterboxd. Old `#infos-…` links still work.
- **Bug fixed (research R27):** in an opened film or play on desktop, the poster column took the width of the image file. Large images (the Mucha posters) pushed the text and "Réserver" under the next tile. The column is now sized from the card's height at 2:3. This is the "poster covers Réserver" bug from K09 part 4 (D051).
- **Posters:** seven play images pointed to `thumb.wikimedia.org`, which did not load; they now use Wikimedia's standard image address. An image that fails to load leaves the coloured tile instead of a broken-image box.
- **Records renumbered:** the 1 Dec theatre records were D042–D044 and F010, which clashed with the 8 Dec records, so they are now D048–D050 and F011. In the prompt log, conversations are now in date order: the 1 Dec conversation keeps C7 (P19–P23), and the 8 Dec one becomes C8 (P24–P27).

## 8 Dec 2026 · Research review, dark mode, Letterboxd mock, checkout trust
Trigger: the team's research summaries (K09) and the client's requests (F010). Review and plan: `update-plan-2026-12-research.md`.
- **Filters:**
  - "Ce soir" is no longer a date. A separate **time** filter (any time, in the next 2 hours, morning, afternoon, evening) combines with day, area and version;
  - the title says it in words;
  - version and time carry into the film page (D042);
  - search also finds a film's country (D045).
- **"Réserver":** the ticket stub is orangeade at rest, not only on hover (D043).
- **Dark mode:** follows the system setting until chosen; switch in the header on desktop, in My list and the footer on phones; every text colour at 7:1 (D044).
- **Plain-word facts (D045):**
  - a price line next to tickets ("plein tarif TTC… tarif réduit… à l'étape suivante");
  - a version legend in words;
  - Paris time whatever the device's clock says;
  - step-free access and entry proof in the booking summary;
  - address and métro on the Venues list;
  - sold-out showtimes ("Complet") with a way to the other times and alternatives on their booking page.
- **Letterboxd, mock (D046):**
  - one quiet line on tiles once linked;
  - your rating or watchlist, and friends by first name, when a film is opened;
  - "your watchlist, now showing" in My list;
  - a linking dialog in plain words; read-only, deleted on unlinking.
- **Checkout (D047):**
  - no payment method pre-selected;
  - a separate card area with a padlock and "Paiement sécurisé par Stripe";
  - "Vendu par Strapontin pour le compte de…" and an "Ensuite" block;
  - help on the summary and payment steps;
  - CGV and privacy links under the pay button;
  - a legal page (mentions, CGV summary, privacy, cookies), linked from the footer.
- **Fixes:**
  - items in My list were set in the italic display face, because they shared the `.it` class name;
  - the three booking dead-end pages now have a level-one heading.
- **Not reproduced:** the film pop-up bug reported in K09 part 4 (all 28 tiles showing today, six desktop widths).
- **Documentation:** K09, F010, D042–D047, I003, and research updates appended to 16 earlier decisions; the identity guide's ticket, dock and header notes.
- **Checks:** axe-core 4.10.2, 260 runs (FR/EN, light/dark, desktop/phone, every page and state, 44 film pages): no violations after the two fixes above (K08).
## 1 Dec 2026 · Theatre page, legal page, header with four destinations
Trigger: client request (F011).
- **Theatre (D048):**
  - `#theatre` is the same gallery, filters, motion, detail page and booking as cinema, for 14 classic plays at three fictional theatres;
  - public-domain posters and illustrations from Wikimedia Commons (Mucha, Jarry, period engravings);
  - wording follows the art form (performances, theatres, surtitles);
  - two seasons and two after-show talks.
- **Header (D049):** Cinéma · Théâtre · Agenda · Salles. Below 560 px Agenda moves to the footer and the end of each gallery. It fits from 320 px, in French and English.
- **Legal information (D050):** legal notice, terms of sale, privacy and cookies, accessibility statement and poster credits, on one page linked from the footer.
- **Seat map legend:** the "your choice" sample no longer misuses `aria-pressed` (axe `aria-allowed-attr`). It is first reachable now that theatres have numbered seats.
- **Footer:** links to all four destinations and all five legal sections; two columns on phones.
- **Site map:** `docs/site-map.html`, also published as a shareable page: https://claude.ai/artifact/3QUjtXx8REbp3yTK218Lhy (private until shared).
- **Checks:**
  - axe-core with WCAG A/AA/AAA and best practice, in French and English, phone and desktop: both galleries (open, list, search, My list), all 44 film and 14 play pages, six seasons, agenda, venues, both bookings including the seat map, the five legal sections and the cookie banner. No violations after the legend fix.
  - Header measured from 320 to 1280 px: no horizontal scroll.
  - Open and close motion checked frame by frame on the theatre gallery.

## 1 Dec 2026 · Softer gallery motion, filter fix, programme spread (second round)
Trigger: client review of the mobile version (F009).
- **Motion:** the card unfolds more slowly (920 ms). The neighbouring tiles glide in on an ease-in-out curve, start slightly later the further they are from the film, and pass under a light grain veil. On closing, the film shrinks where it is and the gallery re-forms around it (D040).
- **Dock filters:** an active filter no longer turns into a dark triangle hiding its value. iOS keeps hover after a tap, and the hover style reset the arrow's size and position (F009).
- **Posters:** all checked and downloadable. Atlantique's Wikipedia link fixed; no film removed (D039).
- **Merged with the D037 catalogue:** 44 films in all, seven shared films kept once, every poster checked (D039).
- **Programme:** English-friendly showtimes in every area, four new special screenings around the new films, and two new seasons: the Palmes d'or and the critics' classics (D041).
- **Checks:** axe-core, same method as below, on all film pages (44 after the merge) and five seasons: no violations.

## 1 Dec 2026 · Gallery motion, 31 films, bookmark fix
Trigger: client request for more films and a gallery that opens without popping (F008).
- **Opening a film:** the card grows out of the tapped tile, and the poster starts exactly as the tile showed it. The other tiles shrink and move with their posters and text never stretched. The page reaches its final scroll position before the motion starts, so a scroll no longer runs on top of it. Closing reverses this, and the card fades out under the tiles moving in (D038).
- **Catalogue:** 16 more critically acclaimed films, 31 in all. About 18 are on show on a given day instead of 9. The New Wave and Views from Asia seasons are extended (D039).
- **Bookmark on gallery tiles:** back in the top-right corner. A 44px-target rule (D033) had pushed it half outside the tile's top-left corner (F008).
- **Booking step bar:** wraps onto two lines on small phones instead of scrolling sideways (F008).
- **Checks:** axe-core 4.10.2 with the WCAG A/AA/AAA and best-practice rules, on every page and open state, in French and English, at 1280px and in iPhone 13 mini emulation (method in K08). The first run found one older violation: the booking step bar scrolled sideways on small phones, hiding steps 4 and 5 where the keyboard could not reach them. The bar now wraps onto two lines. After that fix, no violations.

## 1 Dec 2026 · Repository clean-up
- Contributor rules now live in `CONTRIBUTING.md`; the run command is in the README.
- Editor-specific files and meta tags removed; no visible change in a browser.
- README no longer lists hosted preview links; pages are run locally.

## 24 Nov 2026 · Accessibility towards WCAG 2.2 AAA (PR #2, second commit)
Trigger: external accessibility review rating the prototype AA (F007).
- **Target:** AAA where it can be met, with a named exception list, checked with axe-core on every page and state (D029, K08).
- **Contrast 7:1:** darker secondary grey, award green and orangeade buttons, plus a separate darker orangeade for text. Past showtimes are no longer faded, and placeholder posters adjust their colours (D030).
- **Names and announcements:**
  - "FR – français", "EN – English", "My list, N saved item(s)";
  - bookmark, remove and unfollow buttons name their film, venue or season;
  - short links carry hidden context;
  - one status region announces filter results, suggestions and confirmations;
  - heading levels no longer skip (D031).
- **Focus:** two-tone 3px ring visible on paper and posters. My list and the film sheet keep Tab inside, close with Escape, return focus and make the page behind inert (D032).
- **Targets:** 44px minimum, with the seat map as the stated exception (D033).

## 24 Nov 2026 · First phone test fixes (PR #2, first commit)
Trigger: first phone test, search lag, odd line breaks, "Tmrw" (F006).
- **Search:** keeps its text when tapped. The dock and gallery are no longer rebuilt on scroll or keyboard resizes (D035).
- **Filters:** native 16px selects under a visible label, so iOS no longer zooms. Labels are whole words: the category at rest, the value when set, full wording in the picker (D034).
- **Keyboard:** the dock moves above it on iOS; on Android the page resizes for it (D035).
- **Lighter on phones:** no backdrop blur and no sticky hover on touch screens; posters load as 640px thumbnails in parallel (D035).
- **Layout and wording:**
  - the header fits 320px phones;
  - statistic and showtime lines break only between items;
  - one name for the agenda page ("Agenda" / "What's on");
  - English quotation marks;
  - translated cookie label (D036).

## 16–23 Nov 2026
- Microsoft Clarity (D027) and Google Analytics 4 (D028), both loaded only after cookie consent (D019).
