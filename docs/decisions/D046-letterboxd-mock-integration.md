# D046 · Letterboxd, as a mock: watchlist, ratings and friends, quiet on the gallery, clearer when opened

**Status:** Accepted as a mock; the real integration is not feasible until access and terms are checked
**Date:** 8 Dec 2026
**Builds:** I002 (as a mock); qualifies D010 for friends' signals

## Context
- F010: the client asked for a mock Letterboxd API linked to the user's account. It should show when a film is on the user's watchlist, when friends have saved it, and the user's rating. Very light on the gallery, a little clearer once a film is opened.
- I002 had left three questions open: feasibility, the tension with D010 (no crowd signals), and clutter.

## Decision
- **Mock API** (`LB_API`): `authorize()` and `library(token)` answer after a delay, like network calls, for a demo account with a watchlist, ratings and five fictional friends. It is read-only. Films are keyed by Letterboxd-style slugs of the original title, and `lbSlug()` matches them to the catalogue. This keeps the real problem visible: French titles differ.
- **Gallery tile:** nothing until linked. Once linked, one line at most, with at most two facts in words: "Ma watchlist · Camille +1", "Vu ★ 4,5 · Inès", "Watchlist de Yanis". A hollow dot marks it, not a logo. Screen readers hear a full sentence.
- **Opened film and film page:** a block with the account name; "Dans votre watchlist" or "Vu · votre note" with stars and the number; friends' initials with "Dans la watchlist de Camille et Yanis". Before linking: one discreet "Relier Letterboxd" line.
- **My list:** "Letterboxd · votre watchlist à l'affiche (n)", each with its next bookable showtime; the account; "Déconnecter Letterboxd". "Ma liste" stays separate and remains the site's own list.
- **Linking dialog:** what is read, that nothing is posted, no rankings or counts, unlinking deletes everything. "Annuler" and "Relier (démo)" have equal weight. Labelled as a mock.
- **Not done, on purpose:** no Letterboxd logo; no writing to the account; no "popular with your friends"; the gallery order stays random (D021); no watchlist filter in the dock yet.

## Arguments
- F010 (client), I002.
- **D010 and K03 (individualism):** friends are people the user chose. They are shown by first name, never as a number or a ranking. K09 part 2 recommends testing personal discovery tools against crowd cues; this is the personal side.
- **K09 part 3:** favourites that last and a reason to return. "Your watchlist is playing this week" is the strongest return prompt, and it comes from the viewer.
- **K09 part 2 (words, not icons):** every mark is a word ("Ma watchlist", "Vu").
- **K09 part 3 ("no clutter")** and F003 (lightness): one line per tile, and only for linked users.
- **GDPR:** friends' activity is other people's data, so it is read-only and shown only to the user. It is stored in memory and deleted on unlinking. The legal page says so (D047).

## Risks / what would change our mind
- **Feasibility is unverified.** Letterboxd's API is not open to everyone, and its terms for showing friends' activity on another site are unknown. This mock is a design proposal, not evidence it can be built.
- Title matching will fail for some films ("Taxi Téhéran" becomes "taxi"). A real build needs IDs such as TMDb.
- "Camille +1" could be read as a crowd count. Check it in the R11 test.
- The connect prompt appears on every opened film for users who never link. If it annoys, show it only in My list.

## Where it shows
`LB_API`, `lbSlug()`, `lbFor()`, `lbLine()`, `lbBlock()`, `lbDrawer()`, `lbConnect()`, `lbDisconnect()` and the `.lbd` dialog in `site/index.html`.
