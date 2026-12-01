# F005 · Client reviews of the dock and mosaic behaviour (14 Nov 2026)

Short follow-ups after the floating dock was built (F004). Full wording in `docs/prompt-log.md`, entries P07–P09.

## What was said
1. The dark floating bar is counter-intuitive; make it light with a floating glow for now, to refine later. (P07)
2. When another film is clicked while one is enlarged, the open one should return to normal size and the new one should enlarge. (P08)
3. Mosaic tiles must not all be the same size, in the spirit of Mondrian. (P09)

## What it changed
1. D025 updated: light, slightly translucent dock with a glow and a fine edge; an active filter turns ink. Identity guide 3.1.
2. The whole poster tile is clickable (before, only the caption strip responded), so a click on any tile swaps the enlarged film.
3. Six tile sizes at rest, and mixed sizes kept around an opened film instead of all shrinking to one size.
