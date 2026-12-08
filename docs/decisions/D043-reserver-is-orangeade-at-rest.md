# D043 · The "Réserver" stub is orangeade at rest, not only on hover

**Status:** Accepted
**Date:** 8 Dec 2026
**Changes:** D007 (ticket hover); keeps D022 ("orangeade only for booking")

## Context
- F010: the client asked for the "Réserver" button to be red all the time, for visibility.
- The ticket's stub (price and "Réserver") was paper-coloured at rest and turned orangeade on hover (D007, liked in F001).
- Phones have no hover, so on the main device (D021) the action never looked like one.
- K09 part 4 calls it "the most important button".

## Decision
- The stub is orangeade (`--accent` #9C2B0B) with cream text at rest, everywhere a ticket appears.
- Hover darkens it (#7E2309) and keeps the tear-off tilt.
- Sold-out and past showtimes keep a dashed outline and no colour, so red always means "you can book this".

## Arguments
- F010 (client).
- K09 parts 4 and 6: the booking action must be found without hunting.
- D022: orangeade keeps a single meaning, book. More of it on the page reinforces that meaning rather than diluting it.
- K08 / D030: cream #FBF7F0 on #9C2B0B is 7.11:1; the price stays readable at AAA.

## Risks / what would change our mind
- A list or film page with many tickets now carries a lot of red; D022 relied on a neutral page to let posters speak. If it feels loud, try red on "Réserver" only and keep the price on paper.
- The hover cue is weaker now that the rest state is already coloured; the tilt carries it.

## Where it shows
`.tk-stub`, `.tk-cta`, `a.tk:hover` and the `hover:none` rules in `site/index.html`; ticket sample in `site/identity.html`.
