# Changelog

What changed in the prototype, newest first. Each line points to the records that explain why. Earlier history is in the decision records (D001–D028) and in git.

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
