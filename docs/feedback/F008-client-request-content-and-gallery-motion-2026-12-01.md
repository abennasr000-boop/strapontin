# F008 · Client request: more films, and a gallery that opens without popping (1 Dec 2026)

## What was asked
1. Add 16 more critically acclaimed films with posters, so the prototype has an interesting amount of content.
2. Test the current version on mobile. When a film is opened in the gallery view the animation is not nice: it should feel like the film opens up among the others while they shrink, without the feeling of it popping.
3. Fix any other problems found on the way.

## What the test found (iPhone 13 emulation, animation stepped frame by frame)
- **The open and close motion distorts everything.** Posters turn oval and text is squeezed while tiles resize, a smooth scroll runs at the same time, and the opened card jumps to its final framing at the end. Causes are listed in D037.
- **The bookmark on gallery tiles was misplaced.** A later rule (`.bm{position:relative}`, added for 44px targets in D033) overrode the button's absolute position. The bookmark sat half outside the tile's top-left corner, where it was clipped. Tapping near the top-left of a tile saved the film instead of opening it.
- **The booking step bar hid steps 4 and 5 on small phones.** It scrolled sideways, and since the later steps are disabled buttons, keyboard users could not scroll it (axe: scrollable-region-focusable).
- **Only about nine films on a given day**, too few to judge the mosaic (D038).

## What it changed
- D037: new open and close motion.
- D038: catalogue grows from 15 to 31 films.
- The booking step bar wraps onto two lines instead of scrolling.
- The bookmark is back in the tile's top-right corner. The larger invisible hit area from D033 still applies.
