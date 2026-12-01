# D041 · The test programme is spread across every filter

**Status:** Accepted for the test
**Date:** 1 Dec 2026

## Context
F009: with 31 films, browsing in a test should feel like a real week in Paris. That means every filter combination returns something plausible. A count of titles per day × area × version showed gaps:
- "English-friendly" returned nothing in the 5th on any day, and nothing in the 6th today.
- All special screenings involved the first fifteen films.
- Two of the three seasons were small.

## Decision
- **English-friendly everywhere:** French films with English subtitles at the Lucernaire Bleu (Cléo de 5 à 7, Mon oncle), the Cinématographe (À bout de souffle, Jeanne Dielman) and the Studio des Abbesses (Les Parapluies de Cherbourg). Aftersun (in English) is also shown in the 5th. On a typical day, English-friendly now finds films in all four areas.
- **Four new special screenings** with fictional hosts (D023): an English-language film club for Moonlight, a family film club for Mon oncle, a film club for Jeanne Dielman, and a film-and-debate evening for Atlantique.
- **Two new seasons:** "Les Palmes d'or" (six films, 1964–2024) and "Les classiques des critiques" (four films from the top of the 2022 Sight and Sound poll).
- The overall balance stays close to Paris art-house programming: about two thirds of showtimes are in the original language with French subtitles. The single-screen Studio des Abbesses shows fewer films than the others.

## Arguments
- F009.
- K02: English speakers are a target segment, so the English-friendly filter must work across the city, not only in the 20th.
- Judgement: realistic spread makes filter results in a user test meaningful. An empty result should mean "nothing fits", not "the mockup has no data".

## Risks / what would change our mind
- Showtimes are generated from today's date, so counts vary from day to day. Some films drop out on some days, by design (D005).
- Programming is still invented. A real programme would cluster more (several screenings of the same new release, fewer of classics).

## Where it shows
`PROG`, `SPEC` and `CYC` in `site/index.html`.
