# D039 · The test catalogue grows to 44 films (16 added, merged with D037)

**Status:** Accepted for the test; extends D026 and D037
**Date:** 1 Dec 2026

## Context
F008: with 15 films, the gallery shows about nine titles on a given day. That is too little to judge the mosaic, the filters or the motion of D038 with a realistic amount of content.

## Decision
Sixteen critically acclaimed films are added, bringing the catalogue to 31. Each has a poster on English Wikipedia, which is loaded at view time like the others (D023). Each also has one factual award or critics' ranking, and is screened at two of the four fictional cinemas, with fictional times.

| Film | Director, year | Award or ranking shown |
|---|---|---|
| Les Parapluies de Cherbourg | Jacques Demy, 1964 | Grand Prix du Festival, Cannes 1964 |
| Une affaire de famille | Hirokazu Kore-eda, 2018 | Palme d'or, Cannes 2018 |
| Roma | Alfonso Cuarón, 2018 | Golden Lion, Venice 2018 |
| Moonlight | Barry Jenkins, 2016 | Academy Award for Best Picture 2017 |
| Une séparation | Asghar Farhadi, 2011 | Golden Bear, Berlinale 2011 |
| Timbuktu | Abderrahmane Sissako, 2014 | César for Best Film 2015 |
| Jeanne Dielman, 23 quai du Commerce, 1080 Bruxelles | Chantal Akerman, 1975 | No. 1, Sight and Sound critics' poll 2022 |
| Beau travail | Claire Denis, 1999 | 7th, Sight and Sound critics' poll 2022 |
| Voyage à Tokyo | Yasujirō Ozu, 1953 | 4th, Sight and Sound critics' poll 2022 |
| Mon oncle | Jacques Tati, 1958 | Academy Award for Best Foreign Language Film 1959 |
| À bout de souffle | Jean-Luc Godard, 1960 | Silver Bear for Best Director, Berlinale 1960 |
| Decision to Leave | Park Chan-wook, 2022 | Best Director, Cannes 2022 |
| Anora | Sean Baker, 2024 | Palme d'or, Cannes 2024 |
| Le Goût de la cerise | Abbas Kiarostami, 1997 | Palme d'or, Cannes 1997 |
| Les Feuilles mortes | Aki Kaurismäki, 2023 | Jury Prize, Cannes 2023 |
| Atlantique | Mati Diop, 2019 | Grand Prix, Cannes 2019 |

The New Wave season now includes Godard and Demy. The Views from Asia season adds Ozu, Kore-eda and Park Chan-wook.

## Arguments
- F008.
- Judgement: the selection widens the range of countries (Mexico, Iran, Mauritania, Senegal, Finland, Belgium, the USA), periods (1953 to 2024) and kinds of acclaim (festivals, Oscars, Césars, the Sight and Sound poll). It stays within the art-house programming that Paris independent cinemas show.
- Two new films are in English (Moonlight, Anora), so the English-friendly filter has more to show. Two French films have showtimes in French with English subtitles (Beau travail, À bout de souffle).

## Risks / what would change our mind
- **Rights are not cleared** (D023), exactly as for the first fifteen.
- **Posters checked for all 31 films (1 Dec 2026, F009).** Each film's Wikipedia page was queried through the same endpoint the site uses, and each poster file was downloaded. Atlantique pointed to a page that does not exist ("Atlantics (2019 film)"); it now uses "Atlantique (film)", which redirects to Mati Diop's film and its poster. No film had to be removed.
- **Facts were written from memory.** Running times and awards still need checking before any external use.
- Thirty-one parallel poster requests on a visitor's first visit. They are cached in the browser afterwards (D035).

## Merge with D037 (1 Dec 2026)
D037, written on another branch, had added 20 films. Seven are in both lists: Jeanne Dielman, Voyage à Tokyo, Les Parapluies de Cherbourg, Le Goût de la cerise, Une affaire de famille, Atlantique and Anora. The merged catalogue keeps one entry for each, 44 films in all:
- **The seven shared films:** this record's version, whose posters and Wikipedia links were checked here.
- **D037's thirteen others,** with their showtimes: La Complainte du sentier, Yi Yi, Oncle Boonmee, Amour, Ida, Léviathan, Taxi Téhéran, Toni Erdmann, Burning, Cold War, Titane, Julie (en 12 chapitres), Un simple accident. Their posters were checked the same way: all load, and each Wikipedia page is the right film.
- The Views from Asia season combines both lists.

## Where it shows
`W`, `PROG` and `CYC` in `site/index.html`.
