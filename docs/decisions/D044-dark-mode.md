# D044 · Dark mode

**Status:** Accepted; not checked on real devices
**Date:** 8 Dec 2026

## Context
F010: the client asked for a dark version. Colours were partly hard-coded (dock, focus halo, bookmark, QR code, filter arrows), so a theme needed tokens first.

## Decision
- **Palette:** the same hues on a near-black wine paper. Paper #1B1416 / #251C1E / #30262A; ink #EEEADF; secondary #CFC7BB; red text #F4AE94; award #DCC57A; event labels #E7B3BE; VO tag #2D4554.
- **Orangeade surfaces keep #9C2B0B**, so cream text on them stays at 7.11:1.
- **What does not change:** posters, tile text on its dark gradient, the light bookmark disc on posters, venue illustrations and the QR code.
- **Default and switch:** the site follows the system setting until the visitor chooses. The choice is stored on the device and applied before the first paint, so there is no flash. The switch sits in the header on desktop. On phones the header has no room at 320px (D036), so it sits in My list and the footer.
- All hard-coded colours became tokens (`--cream`, `--halo`, `--vo`, `--hov`, `--scrim`, `--dock-bg`, `--dock-solid`, `--dock-sh`).

## Arguments
- F010 (client).
- K08 / D029: every text colour measured at 7:1 or more on all three dark paper tones. The lowest is red text on paper-3, 7.89:1.
- Judgement: cinema-goers browse in the evening and in dark rooms, and a dark page lets posters stand out more.
- Judgement: following the system first means most people never need the switch, which is why it can move off the phone header.

## Risks / what would change our mind
- An orangeade button on dark paper has only 2.4:1 against the page. Its text and outline identify it, which WCAG accepts, but it reads quieter than in light mode.
- The grid-sheet identity (D022) was drawn for paper. Dark mode is a variant, not a second identity; the client should confirm it still reads as Strapontin.
- Not seen on real phones: native pickers, the dock over posters, OLED blacks.

## Where it shows
`:root[data-theme=dark]` tokens and the theme script in `<head>`; `applyTheme()`, `.thm`, the "Affichage" row in My list and the footer switch in `site/index.html`.
