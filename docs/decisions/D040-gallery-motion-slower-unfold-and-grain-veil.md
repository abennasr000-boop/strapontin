# D040 · Gallery motion: a slower unfold, gliding neighbours and a grain veil

**Status:** Accepted; refines D038; **checked in phone emulation only**
**Date:** 1 Dec 2026

## Context
F009: the client prefers D038's motion, but it still felt a bit jumpy on a phone. Tiles dashed into the free space. On closing, the film's tile went far up the page, leaving the screen nearly empty mid-way.

## Decision
1. **Slower unfold:** 920 ms instead of 640 ms. The card uses a softer curve, `cubic-bezier(.32,.62,.16,1)`. Its text panel arrives later (from 320 ms, over 640 ms) and rises less (14 px).
2. **Neighbours glide.** The surrounding tiles use an ease-in-out curve (`.34,.04,.16,1`) instead of a fast start. Each starts up to 120 ms later the further it is from the film, so the movement spreads outwards from it instead of everything leaping at once.
3. **Grain veil.** While the gallery moves, the surrounding posters get a light paper tint and a fine grain, which fade in over 0.26 s and out over 0.6 s, from about half-way through. It softens the travel of the tiles without hiding them, and recalls the film grain of the earlier identity (D015). Only opacity changes, which phones handle cheaply.
4. **Closing in place.** When a film closes, the page scrolls so its tile lands where its poster was. The film shrinks where the visitor is looking, and the gallery re-forms around it.
5. The caption and card fades are slightly longer (0.26 s and 0.38 s) to match.

## Arguments
- F009.
- Judgement, from frame captures in iPhone 13 emulation: the closing sequence no longer passes through an empty screen, and no tile reaches its place before the film has started to open.

## Risks / what would change our mind
- **Not seen on a real phone.** If 920 ms feels slow in use, the first value to tune is `MO.dur`. The grain is an SVG noise tile that some older phones may render coarsely.
- The veil slightly lowers the contrast of tile captions for about half a second, while they move. Contrast at rest is unchanged.

## Where it shows
`MO`, `flip()` and `openTile()`, and the `.timg::after` and `.mos.moving` styles, in `site/index.html`.
