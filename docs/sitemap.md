# Sitemap: current prototype (text version)

Snapshot of `site/` on 8 December 2026, after the theatre merge (D051) and the research update (D042–D047). It was first written on 1 December (commit `db0e3ee`, which was never merged) and is refreshed here. The visual version is `docs/site-map.html`. The prototype is a single page (`site/index.html`). Every "page" below is a hash route handled by `parse()` / `view()`, and any unknown hash falls back to the cinema gallery.

## Map

```mermaid
flowchart TD
  H["#home · Cinéma<br/>poster mosaic ⇄ list view"]
  T["#theatre · Théâtre<br/>same gallery, plays"]
  A["#agenda · Agenda"]
  S["#salles · Salles"]
  L["#mentions-legales · Informations légales<br/>#cgv · #confidentialite · #accessibilite · #credits"]
  F["#film-&lt;id&gt; · Film page<br/>(44 films)"]
  P["#piece-&lt;id&gt; · Play page<br/>(14 plays)"]
  V["#salle-&lt;id&gt; · Venue page<br/>(4 cinemas, 3 theatres)"]
  C["#cycle-&lt;id&gt; · Season page<br/>(7 seasons)"]
  B["#reserver-&lt;showtime&gt; · Booking"]
  X["Sold out or started:<br/>alternatives, no sale"]
  B1[1 Tarif] --> B2[2 Places] --> B3[3 Récapitulatif] --> B4[4 Paiement] --> B5[5 E-billet]

  H -- open tile / full details --> F
  T -- open tile / full details --> P
  H -- showtime ticket --> B
  T -- performance ticket --> B
  A -- special screening or talk --> F
  A -- special screening or talk --> P
  A -- season card --> C
  S --> V
  F -- venue name --> V
  P -- theatre name --> V
  F -- showtime --> B
  P -- performance --> B
  V -- programme row --> B
  C -- showtime --> B
  B -. complet / started .-> X
  B4 -- terms, privacy links --> L
  B --- B1

  subgraph Everywhere["On every page"]
    N[Header: Cinéma · Théâtre · Agenda · Salles, then at the right end FR/EN · dark mode on desktop · Ma liste]
    CAL[Calendar pop-up: pick a day; days with nothing showing are disabled]
    D[Ma liste drawer: saved films and plays, followed venues and seasons, Letterboxd watchlist now showing, dark mode on phones]
    K[Dock: search films, plays, people, countries, seasons, venues; day · time · area · version or surtitles; gallery ⇄ list<br/>hidden on booking]
    LB[Letterboxd link dialog, mock]
    CK[Cookie banner and settings → Clarity + GA4 only after consent]
    FT[Footer: guarantees · Paris time · four destinations · five legal sections · cookies · dark mode]
  end
```

## Main pages

| Route | Page | Reached from | What's on it |
|---|---|---|---|
| `#home` (also empty or unknown hash) | **Cinéma** (Now showing) | Logo, nav | Count line (titles · showtimes · venues · full price all-in). Poster mosaic with an expandable tile (synopsis, Letterboxd block once linked, 4 showtimes, price line, "Fiche complète", bookmark) or a list view. "See all as list", "Special events and seasons", "Surprise me". Empty state with "see later" and "clear filters" |
| `#theatre` | **Théâtre** (On stage) | Nav | The same gallery for plays: surtitles filter instead of version, theatre districts only, no Letterboxd |
| `#agenda` | **Agenda** (What's on) | Nav (below 560 px: footer and end of each gallery) | 11 special screenings and talks, seasons and retrospectives with a follow button, programmers' favourites |
| `#salles` | **Salles** (Venues) | Nav, venue breadcrumb | 7 venue cards with address, métro, access and a follow button; carnet offer (5 or 10 tickets) |
| `#film-<id>` | **Film page** | Home tile, agenda, season page, search, My list | Poster, credits, award, Letterboxd block, facts, synopsis, "Choisir une séance", add to list. Showtimes: version legend in words, price line, 7-day strip, version / time-of-day / wheelchair filters (carried over from the gallery), showtimes by venue in Paris time, "Complet" tickets |
| `#piece-<id>` | **Play page** | Theatre tile, agenda, season page, search, My list | The same, for plays: playwright, genre, poster credit, "Jouée en français" line, English surtitles filter |
| `#salle-<id>` | **Venue page** | Venues, film and play pages, agenda, search, My list | Facade, labels, description, follow; address, screens, accessibility, before/after; prices; 7-day programme |
| `#cycle-<id>` | **Season page** | Agenda, search, My list | Title, description, follow; upcoming showtimes across all venues |
| `#reserver-<showtime id>` | **Booking** (5 steps, same URL) | Any showtime or performance ticket | 1 Fares (full, reduced, child). 2 Seats (seat map at theatres, free-seating note at cinemas). 3 Summary: access, seller, proof at the door, what happens next, help. 4 Payment: nothing pre-selected, Stripe card area with padlock, Pass Culture, help, terms and privacy links. 5 E-ticket. Side panel recap. Error states: no longer exists, already started, sold out (with alternatives) |
| `#mentions-legales`, `#cgv`, `#confidentialite`, `#accessibilite`, `#credits` | **Informations légales** | Footer, pay button | One page, five sections. Old `#infos`, `#infos-cgv`, `#infos-confidentialite`, `#infos-mentions` and `#infos-cookies` still open it |

## Overlays and global elements (no URL of their own)

- **Header:** logo → `#home` and nav (Cinéma, Théâtre, Agenda, Salles) on the left; at the right end FR/EN, the dark mode switch (desktop) and the **Ma liste** button.
- **Calendar pop-up** (dialog, D052): opened from the dock's "Choisir une date…".
- **Ma liste drawer** (dialog):
  - To see (saved films and plays);
  - followed venues and seasons;
  - Letterboxd: your watchlist now showing, link or unlink;
  - "Affichage" dark mode switch.
- **Dock** (bottom centre, all pages except booking):
  - search with autocomplete, grouped Films/Plays · Seasons · Venues, up to 9 results. It matches title, director or playwright, cast and country.
  - filters *Quand* (today, tomorrow, weekend, 7 days, or "Choisir une date…", which opens a calendar where days with nothing to show under the other filters are disabled), *Heure* (any time, in the next 2 hours, morning, afternoon, evening), *Quartier*, *Version* (or *Surtitres* on the theatre page);
  - gallery/list switch.
- **Letterboxd link dialog** (mock, D046): what is read, nothing posted, equal "Annuler" / "Relier (démo)".
- **Cookie banner** and "Gérer les cookies": Clarity (D027) and GA4 (D028) load only after acceptance.
- **Footer:**
  - tagline and mockup disclaimer;
  - guarantees, including "Horaires à l'heure de Paris";
  - the four destinations;
  - the five legal sections;
  - cookie settings and the dark mode switch.
- **Film quick-view sheet** (`sheetHTML()`): still in the code, but no button opens it (no `data-act="sheet"` in the markup). Candidate for removal.

## Dynamic pages

### Films (44)

| Route | Title | Director | Year |
|---|---|---|---|
| `#film-anatomie-d-une-chute` | Anatomie d'une chute | Justine Triet | 2023 |
| `#film-perfect-days` | Perfect Days | Wim Wenders | 2023 |
| `#film-la-zone-d-interet` | La Zone d'intérêt | Jonathan Glazer | 2023 |
| `#film-past-lives` | Past Lives | Celine Song | 2023 |
| `#film-aftersun` | Aftersun | Charlotte Wells | 2022 |
| `#film-drive-my-car` | Drive My Car | Ryūsuke Hamaguchi | 2021 |
| `#film-portrait-de-la-jeune-fille-en-feu` | Portrait de la jeune fille en feu | Céline Sciamma | 2019 |
| `#film-parasite` | Parasite | Bong Joon-ho | 2019 |
| `#film-in-the-mood-for-love` | In the Mood for Love | Wong Kar-wai | 2000 |
| `#film-cleo-de-5-a-7` | Cléo de 5 à 7 | Agnès Varda | 1962 |
| `#film-les-quatre-cents-coups` | Les Quatre Cents Coups | François Truffaut | 1959 |
| `#film-la-chimere` | La Chimère | Alice Rohrwacher | 2023 |
| `#film-close` | Close | Lukas Dhont | 2022 |
| `#film-all-we-imagine-as-light` | All We Imagine as Light | Payal Kapadia | 2024 |
| `#film-sans-toit-ni-loi` | Sans toit ni loi | Agnès Varda | 1985 |
| `#film-les-parapluies-de-cherbourg` | Les Parapluies de Cherbourg | Jacques Demy | 1964 |
| `#film-une-affaire-de-famille` | Une affaire de famille | Hirokazu Kore-eda | 2018 |
| `#film-roma` | Roma | Alfonso Cuarón | 2018 |
| `#film-moonlight` | Moonlight | Barry Jenkins | 2016 |
| `#film-une-separation` | Une séparation | Asghar Farhadi | 2011 |
| `#film-timbuktu` | Timbuktu | Abderrahmane Sissako | 2014 |
| `#film-jeanne-dielman` | Jeanne Dielman, 23 quai du Commerce, 1080 Bruxelles | Chantal Akerman | 1975 |
| `#film-beau-travail` | Beau travail | Claire Denis | 1999 |
| `#film-voyage-a-tokyo` | Voyage à Tokyo | Yasujirō Ozu | 1953 |
| `#film-mon-oncle` | Mon oncle | Jacques Tati | 1958 |
| `#film-a-bout-de-souffle` | À bout de souffle | Jean-Luc Godard | 1960 |
| `#film-decision-to-leave` | Decision to Leave | Park Chan-wook | 2022 |
| `#film-anora` | Anora | Sean Baker | 2024 |
| `#film-le-gout-de-la-cerise` | Le Goût de la cerise | Abbas Kiarostami | 1997 |
| `#film-les-feuilles-mortes` | Les Feuilles mortes | Aki Kaurismäki | 2023 |
| `#film-atlantique` | Atlantique | Mati Diop | 2019 |
| `#film-la-complainte-du-sentier` | La Complainte du sentier | Satyajit Ray | 1955 |
| `#film-yi-yi` | Yi Yi | Edward Yang | 2000 |
| `#film-oncle-boonmee` | Oncle Boonmee | Apichatpong Weerasethakul | 2010 |
| `#film-amour` | Amour | Michael Haneke | 2012 |
| `#film-ida` | Ida | Paweł Pawlikowski | 2013 |
| `#film-leviathan` | Léviathan | Andreï Zviaguintsev | 2014 |
| `#film-taxi-teheran` | Taxi Téhéran | Jafar Panahi | 2015 |
| `#film-toni-erdmann` | Toni Erdmann | Maren Ade | 2016 |
| `#film-burning` | Burning | Lee Chang-dong | 2018 |
| `#film-cold-war` | Cold War | Paweł Pawlikowski | 2018 |
| `#film-titane` | Titane | Julia Ducournau | 2021 |
| `#film-julie-en-12-chapitres` | Julie (en 12 chapitres) | Joachim Trier | 2021 |
| `#film-un-simple-accident` | Un simple accident | Jafar Panahi | 2025 |

### Plays (14)

| Route | Title | Playwright | Year |
|---|---|---|---|
| `#piece-hamlet` | Hamlet | William Shakespeare | 1601 |
| `#piece-medee` | Médée | Euripide | 431 av. J.-C. |
| `#piece-lorenzaccio` | Lorenzaccio | Alfred de Musset | 1834 |
| `#piece-la-dame-aux-camelias` | La Dame aux camélias | Alexandre Dumas fils | 1852 |
| `#piece-la-tosca` | La Tosca | Victorien Sardou | 1887 |
| `#piece-ubu-roi` | Ubu roi | Alfred Jarry | 1896 |
| `#piece-phedre` | Phèdre | Jean Racine | 1677 |
| `#piece-tartuffe` | Tartuffe | Molière | 1669 |
| `#piece-le-misanthrope` | Le Misanthrope | Molière | 1666 |
| `#piece-le-jeu-de-l-amour-et-du-hasard` | Le Jeu de l’amour et du hasard | Marivaux | 1730 |
| `#piece-le-cid` | Le Cid | Pierre Corneille | 1637 |
| `#piece-les-trois-soeurs` | Les Trois Sœurs | Anton Tchekhov | 1901 |
| `#piece-cyrano-de-bergerac` | Cyrano de Bergerac | Edmond Rostand | 1897 |
| `#piece-salome` | Salomé | Oscar Wilde | 1891 |

### Venues (7)

| Route | Name | Arr. | Type |
|---|---|---|---|
| `#salle-lucernaire-bleu` | Le Lucernaire Bleu | 5e | Cinema |
| `#salle-studio-des-abbesses` | Studio des Abbesses | 18e | Cinema |
| `#salle-le-cinematographe` | Le Cinématographe | 6e | Cinema |
| `#salle-eden-menilmontant` | L'Éden Ménilmontant | 20e | Cinema |
| `#salle-theatre-de-la-lanterne` | Théâtre de la Lanterne | 11e | Theatre |
| `#salle-theatre-du-passage` | Théâtre du Passage | 10e | Theatre |
| `#salle-theatre-de-la-butte` | Théâtre de la Butte | 13e | Theatre |

### Seasons (7)

| Route | Title | Titles |
|---|---|---|
| `#cycle-sarah-bernhardt-affiches` | Les rôles de Sarah Bernhardt | 5 |
| `#cycle-grand-siecle` | Le Grand Siècle | 4 |
| `#cycle-retrospective-agnes-varda` | Rétrospective Agnès Varda | 2 |
| `#cycle-cycle-nouvelle-vague` | Cycle Nouvelle Vague | 4 |
| `#cycle-palmes-d-or` | Les Palmes d'or | 6 |
| `#cycle-sight-and-sound` | Les classiques des critiques | 4 |
| `#cycle-regards-d-asie` | Regards d'Asie | 11 |

Booking routes are generated per showtime: about 578 showtimes and performances over 7 days, dated from today (D005). They are not listed.

## Other files

| File | What it is |
|---|---|
| `site/identity.html` | Identity board (current identity, D022) |
| `site/propositions.html` | Home gallery layout proposals (D024) |
| `site/archive/prototype-v1.html`, `site/archive/prototype-v2.html` | Earlier prototypes (identities v1 and v2) |
| `site/archive/identity-v1.html`, `site/archive/identity-v2.html` | Earlier identity boards (D014, D015) |
| `docs/site-map.html` | The visual site map |
