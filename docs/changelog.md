# Changelog

What changed in the prototype, newest first. Each line points to the records that explain why. Earlier history is in the decision records (D001–D028) and in git.

## 1 Dec 2026 · Theatre page, legal page, header with four destinations
Trigger: client request (F010).
- **Theatre (D042):**
  - `#theatre` is the same gallery, filters, motion, detail page and booking as cinema, for 14 classic plays at three fictional theatres;
  - public-domain posters and illustrations from Wikimedia Commons (Mucha, Jarry, period engravings);
  - wording follows the art form (performances, theatres, surtitles);
  - two seasons and two after-show talks.
- **Header (D043):** Cinéma · Théâtre · Agenda · Salles. Below 560 px Agenda moves to the footer and the end of each gallery. It fits from 320 px, in French and English.
- **Legal information (D044):** legal notice, terms of sale, privacy and cookies, accessibility statement and poster credits, on one page linked from the footer.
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
