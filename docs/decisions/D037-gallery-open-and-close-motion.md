# D037 · Gallery motion: a film opens out of its tile, nothing is stretched

**Status:** Accepted; **checked in phone emulation only**. Timing, curves and closing position refined by D039 (1 Dec 2026)
**Date:** 1 Dec 2026

## Context
F008: on a phone, opening a film in the gallery did not feel like it opened among the others; it popped. We reproduced it in iPhone 13 emulation and stepped through the animation frame by frame. The causes were:
1. **Every tile was stretched.** The old animation moved each tile from its old box to its new one with a non-uniform `scale()`. Posters turned oval and text was squeezed while the tiles moved, both for the opened film and for the tiles shrinking around it.
2. **The opened card jumped.** The small tile was scaled up into the whole opened card (poster, letterbox bands and text panel together), so the text panel was stretched and the poster changed framing at the end.
3. **Two motions fought.** A smooth scroll to the opened card ran at the same time as the tile animation, and a correction snapped the page at 900 ms.
4. **Posters were rebuilt.** Each open redrew the gallery with new `<img>` elements, which can paint blank for a frame on phones.

## Decision
1. **One motion.** The page jumps to its final scroll position first; every element then moves from where it was *on screen* to where it ends. There is no separate scroll animation.
2. **The chosen film opens out of its tile.**
   - The card is revealed with a `clip-path` that starts at the tile's rectangle and grows to the full card.
   - The poster starts exactly as the tile showed it (same size and crop, scaled uniformly) and settles into place.
   - The text panel fades in and rises 18 px, slightly after the poster.
   - The tile's caption fades out over the growing card.
3. **The other tiles shrink and move without distortion.** Each tile still uses a transform, but the keyframes are computed in 18 steps along the easing curve. At every step the poster is counter-scaled so that it exactly covers the tile's current box (as `object-fit: cover` would), and the caption and bookmark are counter-scaled so the text keeps its size.
4. **Closing is the same in reverse.** The poster shrinks back from its opened size into its tile, the card (minus the poster) fades out underneath the tiles moving into its place, and the tile caption fades in during the second half.
5. **Posters are reused.** The decoded `<img>` elements are moved into the new layout instead of being created again.
6. **Timing:** 640 ms, `cubic-bezier(.22,.8,.2,1)` (a fast start and a long, soft landing). The opened card sits above the moving tiles.
7. **Reduced motion:** with `prefers-reduced-motion`, the layout changes and the page scrolls with no animation (unchanged rule from D019).

## Arguments
- F008.
- Judgement, from the frame-by-frame captures: the old frames show oval posters and squeezed text; the new ones keep posters round and text at constant size at every step, and the first and last frames match the static layouts.
- Judgement: the client asked for the film to open "in the middle while the others shrink" (F003, D024). This keeps that behaviour and only changes how it moves.

## Risks / what would change our mind
- **Not seen on a real phone.** Chromium emulation does not show how an iPhone's GPU handles 30 tiles with three animations each. If it stutters, the first thing to cut is the counter-scaling of tiles that start and end off screen. Tiles off screen in both states are already skipped.
- The caption's dark gradient now sits on a pseudo-element that extends past the tile's right edge, so it stays behind the text while it is counter-scaled. At rest it is clipped by the tile and looks the same as before. Contrast of text over posters still cannot be measured automatically (K08).
- Opening a tile near the bottom of a tall layout can still mean a long jump; the motion makes the jump readable, not shorter.

## Where it shows
`flip()`, `ghost()`, `openTile()` and the `.t .sc::before` and `.t.on` styles in `site/index.html`.
