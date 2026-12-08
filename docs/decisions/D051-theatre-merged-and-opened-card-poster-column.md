# D051 · Theatre work merged into the site; the opened card's poster column is sized from its height

**Status:** Accepted
**Date:** 8 Dec 2026
**Fixes:** research item R27 (K09 part 4); **brings in:** D048, D049, D050 (F011)

## Context
- The client could not find the theatre plays. The theatre page, the four-destination header and the legal page were committed on 1 Dec, after that branch's pull request had been merged. No second pull request was opened, so they never reached `main` and the published site.
- The 8 Dec update (D042–D047) then changed the same places: header, footer, legal page, filters and booking. Its record numbers also clashed with the theatre records (both used D042–D044, F010 and C7).
- K09 part 4 reported that on desktop "a poster tile covers the Réserver button" in the film pop-up. It could not be reproduced with the film posters (F010). With the theatre's posters it reproduced at once.
  - **Cause:** on desktop the opened card's poster column was `auto`, so it took the width of the image file, up to 46 vw.
  - Wikipedia film posters are small files, so the column stayed narrow.
  - The Mucha poster files are large. The column grew to about 590 px, the text column shrank, and the dates, tickets and "Réserver" slid under the neighbouring tile.

## Decision
1. **Merge both.** The theatre page gains every 8 Dec feature:
   - the time filter;
   - the orangeade "Réserver";
   - dark mode;
   - the price line;
   - sold-out state;
   - the new checkout;
   - a plain-word version line for plays ("Jouée en français", English surtitles).
2. **No Letterboxd on plays.** It is a film service, so plays show no Letterboxd line or block.
3. **One legal page, D050's.** It is the more complete one: it has the accessibility statement and poster credits. The 8 Dec additions move into it: the seller, what is not refunded, the theme setting and Letterboxd. The 8 Dec `#infos…` page is removed, but its addresses still open the right section.
4. **Header** as D049, with the dark mode switch on desktop (D044). On phones the switch stays in My list and the footer, since the header has no room at 320 px.
5. **The poster column** of an opened card on desktop is `min(46vw, card height × 2/3)`. It is computed from the card, never from the image file. The image covers it at 2:3, as tiles do. Tall posters are cropped to their middle on desktop and shown whole on phones.
6. **Play images** pointing to `thumb.wikimedia.org` (which did not load) use Wikimedia's standard `upload.wikimedia.org/…/thumb/…` address. An image that fails to load is removed, leaving the coloured tile and its caption.
7. **Renumbering.** The theatre records become D048 (theatre page), D049 (header), D050 (legal page) and F011. In the prompt log, conversations follow date order: 1 Dec is C7 (P19–P23), 8 Dec is C8 (P24–P27).

## Arguments
- F011 (the theatre request) and the client's question of 8 Dec.
- K09 part 4: "Réserver" is the most important button; nothing may cover it.
- D020: records are never rewritten to change their meaning. Renumbering a record that was never merged keeps every number unique. The changelog and the prompt log say what was renamed.
- Judgement: one legal page avoids two versions of the same terms disagreeing.

## Risks / what would change our mind
- Tall posters lose their top and bottom in the opened card on desktop. If the client prefers them whole, use `object-fit: contain` there and re-check the opening motion (D038).
- The theatre artwork loads from Wikimedia at view time. If Wikimedia rate-limits (as happened during testing), tiles fall back to colour.

## Where it shows
`.t.on` grid columns (comment "the poster column is sized from the card's height"), `verLegend()`, `lbLine()` and `lbBlock()`, the image `error` listener, `parse()` (old `#infos` addresses), and `legal()` in `site/index.html`.
