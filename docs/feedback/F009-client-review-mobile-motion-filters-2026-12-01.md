# F009 · Client review of the mobile version: posters, browsing spread, filter bug, motion (1 Dec 2026)

## What was said
1. The new mobile version is better.
2. Double-check for missing posters. A film without an available poster should be removed rather than shown with a placeholder.
3. The films should be spread logically across the filters, so browsing in a test feels realistic.
4. Bug: on mobile, once a filter is set, it shows a sort of black triangle and not the chosen value.
5. The new animation is preferred, but still feels a bit jumpy on mobile. It should unfold a little more slowly, with perhaps a slight grain fade on the surrounding pictures. The tiles shouldn't dash into the open space; they should move towards it elegantly.

## What we found
- **Posters:** all 31 films have a poster that loads. Atlantique pointed to a Wikipedia page that does not exist, so it would have shown a placeholder; its link is fixed. No film had to be removed (D039).
- **Spread:** "English-friendly" returned nothing in the 5th arrondissement on any day, and nothing in the 6th today. All special screenings involved the first fifteen films. Two of the three seasons were small.
- **Black triangle:** the hover style of the dock filters used the `background` shorthand, which reset the size and position of the arrow drawn in the background. An active filter under the pointer became a dark triangle covering its value. iOS keeps `:hover` after a tap, so on iPhones this happened every time a filter was set. Reproduced in Chromium by hovering an active filter.
- **Motion:** at 640 ms on a fast-start curve, distant tiles dashed into place. On closing, the film's tile ended far up the page, so mid-way the screen was nearly empty.

## What it changed
- D040: slower unfold, gliding neighbours with a slight stagger, grain veil, closing in place.
- D041: programme spread across filters; two new seasons; four new special screenings.
- Dock filters: hover changes only the background colour (changelog, 1 Dec).
