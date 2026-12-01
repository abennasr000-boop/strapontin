# D037 · Catalogue extended to 35 films; poster quality limit confirmed

**Status:** Accepted for the test
**Date:** 16 Nov 2026

## Context
D026 left fifteen films. The gallery needs more content, and the Wikipedia posters (D023) look soft at large sizes.

## Decision
Twenty more critic-acclaimed art-house films were added (35 in total, each with one or two fictional screenings): Jeanne Dielman, Voyage à Tokyo, La Complainte du sentier, Les Parapluies de Cherbourg, Le Goût de la cerise, Yi Yi, Oncle Boonmee, Amour, Ida, Léviathan, Taxi Téhéran, Toni Erdmann, Burning, Une affaire de famille, Cold War, Atlantique, Titane, Julie (en 12 chapitres), Anora, Un simple accident. Five of them also join the "Regards d'Asie" season. Posters still come from Wikipedia at view time (D023).

Poster search result (16 Nov 2026): Wikipedia posters are stored at about 220–275 px wide by policy, so they stay soft. Only Voyage à Tokyo has a large file (1308 px). The iTunes Search API now returns no films; Wikidata holds no poster images for these films; other-language Wikipedias are no better. A sharper source needs an API key (TMDB, free for non-commercial use).

## Arguments
- Judgement: a fuller gallery is easier to judge as a product.
- F002 point 5 (real, critic-awarded films).

## Risks / what would change our mind
- Film facts (awards, running times, casts) were written from memory and cross-checked only against Wikipedia summaries; check them before any external use.
- Posters are not cleared for publication (D023). Soft posters remain until a better source is chosen.
- Voyage à Tokyo is a 1308 px poster, so it looks sharper than the rest.
