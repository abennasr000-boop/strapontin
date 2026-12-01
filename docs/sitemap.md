# Sitemap: current prototype

Snapshot of `site/` on 2026-12-01 (branch state after commit `b09296a`). The prototype is a single page (`site/index.html`); every "page" below is a hash route handled by `parse()` / `view()`. Any unknown hash falls back to the home page.

## Map

```mermaid
flowchart TD
  H["#home · À l'affiche<br/>poster mosaic ⇄ list view"]
  A["#agenda · Agenda"]
  S["#salles · Salles"]
  F["#film-&lt;id&gt; · Film page<br/>(35 films)"]
  V["#salle-&lt;id&gt; · Venue page<br/>(4 venues)"]
  C["#cycle-&lt;id&gt; · Season page<br/>(3 seasons)"]
  B["#reserver-&lt;showtime&gt; · Booking"]
  B1[1 Tarif] --> B2[2 Places] --> B3[3 Récapitulatif] --> B4[4 Paiement] --> B5[5 E-billet]

  H -- open tile / full details --> F
  H -- showtime chip --> B
  A -- special screening --> F
  A -- special screening --> V
  A -- season card --> C
  A -- programmer pick --> F
  S --> V
  F -- venue name --> V
  F -- showtime --> B
  V -- programme row --> B
  V -- breadcrumb --> S
  C -- showtime --> B
  C -- breadcrumb --> A
  B --- B1

  subgraph Everywhere["On every page"]
    N[Header nav: À l'affiche · Agenda · Salles]
    L[FR / EN toggle]
    D[Ma liste drawer: films saved, venues & seasons followed]
    K[Search & filter dock: search films / seasons / venues; when · area · version; gallery ⇄ list<br/>hidden on booking]
    CK[Cookie banner & settings → Clarity + GA4 only after consent]
    FT[Footer: guarantees · legal links · cookie settings]
  end
```

## Main pages

| Route | Page | Reached from | What's on it |
|---|---|---|---|
| `#home` (also empty or unknown hash) | **À l'affiche** (Now showing) | Logo, nav | Count line (titles · showtimes · venues), poster mosaic with expandable tile (synopsis, 4 showtimes, "Fiche complète", bookmark) or list view; "See all as list", "Surprise me"; empty state with "see later" / "clear filters" |
| `#agenda` | **Agenda** (What's on) | Nav | Special screenings (Q&As, film clubs), Seasons & retrospectives cards with follow button, Programmers' favourites quotes |
| `#salles` | **Salles** (Venues) | Nav, venue breadcrumb | 4 venue cards with follow button; Carnet pass offer (5 or 10 tickets) |
| `#film-<id>` | **Film page** | Home tile, agenda, season page, search, My list | Poster, credits, award, facts, synopsis, "Choose a showtime", add to list; Showtimes section: 7-day strip, version / time-of-day / wheelchair filters, showtimes grouped by venue |
| `#salle-<id>` | **Venue page** | Venues, film page, agenda, search, My list | Facade, labels, description, follow; address, screens, accessibility, before/after; prices table; 7-day programme |
| `#cycle-<id>` | **Season page** | Agenda, search, My list | Title, description, follow; upcoming showtimes across all venues |
| `#reserver-<showtime id>` | **Booking** (5 steps, same URL) | Any showtime chip | 1 Fares · 2 Seats (seat map, or free-seating note) · 3 Summary · 4 Payment (Stripe-style card, Pass Culture) · 5 E-ticket; side panel recap. Error states: screening no longer exists / already started |

## Overlays and global elements (no URL of their own)

- **Header**: logo → `#home`; nav (À l'affiche, Agenda, Salles); FR/EN; **Ma liste** button.
- **Ma liste drawer** (dialog): To see (saved films → `#film-…`), followed venues → `#salle-…`, followed seasons → `#cycle-…`.
- **Dock** (bottom centre, all pages except booking): search with autocomplete grouped Films · Cycles · Salles (max 9 results); filters *Quand* (today, tonight, tomorrow, weekend, 7 days), *Quartier* (arrondissement), *Version* (VO, VF, English-friendly); gallery/list switch.
- **Cookie banner** and "Gérer les cookies" (footer): Clarity (D027) and GA4 (D028) load only after acceptance.
- **Footer**: tagline and mockup disclaimer; guarantees; Mentions légales, CGV, Confidentialité (plain text, not links yet); cookie settings.
- **Film quick-view sheet** (`sheetHTML()`): still in the code, but no button opens it any more (no `data-act="sheet"` in the markup). Candidate for removal.

## Dynamic pages

### Films (35)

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
| `#film-jeanne-dielman` | Jeanne Dielman | Chantal Akerman | 1975 |
| `#film-voyage-a-tokyo` | Voyage à Tokyo | Yasujirō Ozu | 1953 |
| `#film-la-complainte-du-sentier` | La Complainte du sentier | Satyajit Ray | 1955 |
| `#film-les-parapluies-de-cherbourg` | Les Parapluies de Cherbourg | Jacques Demy | 1964 |
| `#film-le-gout-de-la-cerise` | Le Goût de la cerise | Abbas Kiarostami | 1997 |
| `#film-yi-yi` | Yi Yi | Edward Yang | 2000 |
| `#film-oncle-boonmee` | Oncle Boonmee | Apichatpong Weerasethakul | 2010 |
| `#film-amour` | Amour | Michael Haneke | 2012 |
| `#film-ida` | Ida | Paweł Pawlikowski | 2013 |
| `#film-leviathan` | Léviathan | Andreï Zviaguintsev | 2014 |
| `#film-taxi-teheran` | Taxi Téhéran | Jafar Panahi | 2015 |
| `#film-toni-erdmann` | Toni Erdmann | Maren Ade | 2016 |
| `#film-burning` | Burning | Lee Chang-dong | 2018 |
| `#film-une-affaire-de-famille` | Une affaire de famille | Hirokazu Kore-eda | 2018 |
| `#film-cold-war` | Cold War | Paweł Pawlikowski | 2018 |
| `#film-atlantique` | Atlantique | Mati Diop | 2019 |
| `#film-titane` | Titane | Julia Ducournau | 2021 |
| `#film-julie-en-12-chapitres` | Julie (en 12 chapitres) | Joachim Trier | 2021 |
| `#film-anora` | Anora | Sean Baker | 2024 |
| `#film-un-simple-accident` | Un simple accident | Jafar Panahi | 2025 |

### Venues (4)

| Route | Name | Arr. |
|---|---|---|
| `#salle-lucernaire-bleu` | Le Lucernaire Bleu | 5e |
| `#salle-studio-des-abbesses` | Studio des Abbesses | 18e |
| `#salle-le-cinematographe` | Le Cinématographe | 6e |
| `#salle-eden-menilmontant` | L'Éden Ménilmontant | 20e |

### Seasons (3)

| Route | Title | Films |
|---|---|---|
| `#cycle-retrospective-agnes-varda` | Rétrospective Agnès Varda | 2 |
| `#cycle-cycle-nouvelle-vague` | Cycle Nouvelle Vague | 2 |
| `#cycle-regards-d-asie` | Regards d'Asie | 10 |

Booking routes are generated per showtime (330 showtimes over 7 days, dated from today, D005), so they are not listed.

## Other files in `site/` (not linked from the prototype)

| File | What it is |
|---|---|
| `identity.html` | Identity board (current identity, D022) |
| `propositions.html` | Home gallery layout proposals (D024) |
| `archive/prototype-v1.html`, `archive/prototype-v2.html` | Earlier prototypes (identities v1 and v2) |
| `archive/identity-v1.html`, `archive/identity-v2.html` | Earlier identity boards (D014, D015) |
