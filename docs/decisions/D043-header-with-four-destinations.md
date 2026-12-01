# D043 · Header with four destinations: Cinéma, Théâtre, Agenda, Salles

**Status:** Accepted; refines D036
**Date:** 1 Dec 2026

## Context
F010: the theatre page needs a place in the header. Measured with four items, the header was too wide on every phone, by up to 75 px at 320 px in English.

## Decision
1. **Desktop:** Cinéma · Théâtre · Agenda · Salles, then the language toggle and My list. "À l'affiche" becomes "Cinéma", so the two galleries read as a pair. "À l'affiche" stays as the title of the cinema gallery.
2. **Below 820 px:** only the language you can switch to is shown (FR or EN), as narrow phones already did.
3. **Below 560 px, Agenda leaves the header.** It is the longest label in English ("What's on") and the destination least needed for booking. It stays reachable from:
   - a link at the end of each gallery, "Séances spéciales et cycles";
   - the footer, which now lists all four destinations.
4. **Below 440 px:** the nav letters tighten (normal width, smaller spacing).
5. **Below 340 px:** the logo hides. "Cinéma" leads to the same place.

Measured at 320, 360, 375, 390, 430, 820 and 1280 px, in French and English: no horizontal scroll, header height unchanged (58 px).

## Arguments
- F010 (the client allowed hiding one header element).
- Judgement: Cinéma and Théâtre are the two ways into the catalogue, and Salles serves venue-loyal visitors (D011). Agenda content (seasons, special screenings) is a second-level discovery path.
- D033: every remaining header target keeps 44 px.

## Risks / what would change our mind
- Phone users may not find the Agenda. If tests show seasons and special events are missed, move them into the gallery (for example as a filter) rather than back into the header.

## Where it shows
`renderChrome()` (nav, footer) and the `@media` rules after the comment "header with four destinations" in `site/index.html`.
