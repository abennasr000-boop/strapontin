# D048 · A theatre page built on the cinema gallery

**Status:** Accepted for the test; supersedes D026's films-only scope
**Date:** 1 Dec 2026

## Context
F011. Theatre is part of the brief (K01) but was taken out of the test because no real artwork existed (D026). The cinema gallery, filters, motion (D038, D040), film pages and booking are now validated (F009).

## Decision
1. **Same structure, separate page.** `#theatre` reuses the mosaic gallery, list view, dock filters, open and close motion, detail page, "My list" and booking flow. "Cinéma" (`#home`) shows only films; "Théâtre" shows only plays. Play pages live at `#piece-…`.
2. **Programme:** fourteen classic plays, from Euripides to Chekhov. They are staged by fictional companies at three fictional theatres:
   - Théâtre de la Lanterne (11th);
   - Théâtre du Passage (10th);
   - Théâtre de la Butte (13th).
   Theatres are closed on Mondays and have numbered seats. Some performances have English surtitles.
3. **Artwork:** public-domain posters and illustrations from Wikimedia Commons:
   - Mucha's posters for Sarah Bernhardt: Hamlet, Médée, Lorenzaccio, La Dame aux camélias, La Tosca;
   - Jarry's woodcut for Ubu roi;
   - 17th–19th-century engravings and illustrations for Phèdre, Tartuffe, Le Misanthrope, Le Jeu de l'amour et du hasard and Le Cid;
   - the 1901 first-edition cover of Les Trois Sœurs;
   - the 1654 portrait of the real Cyrano;
   - Beardsley's Salomé.
   The La Tosca scan is CC BY 4.0 (Wellcome Collection) and is credited. The line under each title names the artwork instead of an award.
4. **Wording follows the art form:**
   - performances instead of showtimes;
   - theatres instead of venues;
   - playwright instead of director;
   - genre instead of origin;
   - the dock's "Version" filter becomes "Surtitres" (all, or English surtitles), and its area list shows only theatre districts.
5. **Two seasons and two talks:**
   - "Les rôles de Sarah Bernhardt" (the five Mucha posters);
   - "Le Grand Siècle" (Corneille, Molière, Racine);
   - two after-show talks with the fictional companies, one with English surtitles.

## Arguments
- K01: the product sells cinema and theatre tickets.
- F011.
- Judgement: one gallery engine for both art forms keeps behaviour identical, so a tester learns it once. It also halves the code to maintain.
- Judgement: public-domain artwork removes the rights issue that D023 and D026 flagged, for this half of the catalogue.

## Risks / what would change our mind
- Real theatres would show current productions with their own artwork, not historical posters. The posters stand in for a style, not for real shows.
- Most Mucha posters are very tall (about 1:2.8). In square-ish tiles they are cropped to the middle. The opened card shows them whole.
- The seat map's 26 px seats remain the stated exception to 44 px targets (D033). It now appears for every theatre booking.

## Where it shows
`V` (three theatres), `P(…)` plays, `PROG`, `SPEC` and `CYC`, and `isP()`, `wl()`, `KD()`, `SE()` and `isG()`, in `site/index.html`.
