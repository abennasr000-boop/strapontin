# Research review and update plan · December 2026

**Inputs:** the six research summaries (K09) and the client's direct requests (F010), both from 8 Dec 2026.
**Purpose:** one list of what the research recommends, with no repeats. It records which points the site already met, which were worth building, and which were set aside and why. It also lists what was built and which records justify the result.

How to read the status column:
- **Already met:** the site did this before the research. The research is now an extra argument, appended to the decision named.
- **Built:** a gap, closed in this update.
- **Partly met → built:** the site did part of it; the gap is closed in this update.
- **Not reproducible:** checked, not found on the current version.
- **Deferred:** legitimate, not built now, for the reason given.
- **Out of scope:** not for this prototype.

---

## 1. The compiled recommendations

Repeats are merged; the "Parts" column shows how often each point came up. A point raised by four or more parts is marked ●.

### A · Finding a screening
| # | Recommendation | Parts |
|---|---|---|
| R01 | Two ways in, by title and by time. A "starting soon" view, an evening option, and time and place filters that combine. | 1, 3, 6 |
| R02 ● | Paris only, filterable by arrondissement or neighbourhood. Address and nearest métro with walking time wherever venues are listed. | 1, 2, 3, 6 |
| R03 | French interface with an English option. VO / VF / VOSTFR and English subtitles shown per showtime. | 1, 2, 3 |
| R04 | French age ratings. | 2 |
| R05 | Short summaries, plus practical facts per showtime up front: end time, step-free access, entry rules (e-ticket, ID). | 1, 3 |
| R06 | More ways to narrow down: venue, director, country of origin, event type, and a clear "today". | 2, 3 |
| R07 | Showtimes grouped by title, with listed prices. | 1 |

### B · Trusting what is shown
| # | Recommendation | Parts |
|---|---|---|
| R08 | Accurate, current schedules, shown in the right time zone. | 1, 3 |
| R09 | Fast, stable pages, and favourites that never disappear. | 3 |
| R10 | Rules written in words, never in an icon or a colour alone. | 2 |
| R11 | No fake urgency, no crowd cues; critics and Art et Essai labels instead. Test personal tools against crowd cues. | 2, 6 |

### C · From choice to booking
| # | Recommendation | Parts |
|---|---|---|
| R12 | The chosen screening carries into booking. Where a venue cannot be booked online, say how to book there. | 1, 8 |
| R13 ● | One all-in price in euros from the first screen. Total for the chosen quantity before payment. Amount on the pay button. | 1, 2, 4, 6, 8 |
| R14 | Price by ticket type (full, reduced, carnet, Pass Culture), shown before the fare step. | 2, 6 |
| R15 | Before payment, say who sells the ticket, where the booking happens and what comes next. | 1, 3, 8 |
| R16 ● | Exchange, refund and cancellation rules on every step. Customer changes kept distinct from cancellations by the venue. Entry rules stated. | 1, 2, 3, 4, 6 |
| R17 | Sold-out showtimes clearly marked, with alternatives. | 1 |

### D · Payment
| # | Recommendation | Parts |
|---|---|---|
| R18 ● | The certified provider named near the pay button. Card numbers not stored. The card area visually separate, with a padlock and the provider's name. | 2, 3, 4, 6 |
| R19 | No payment method selected by default. | 4 |
| R20 | Help or contact on the payment step. | 4 |
| R21 | French payment options: card, Pass Culture, carnet. | 2, 6 |
| R22 | French legal pages (mentions légales, CGV, privacy, cookie choice) linked from the payment step. "Refuser" as visible as "Accepter". | 2, 6 |
| R23 | An honest demo label. | 4 |

### E · Coming back
| # | Recommendation | Parts |
|---|---|---|
| R24 | Save and follow without an account: a list, followed venues and seasons, carnets. Practical features first, no clutter. | 3, 6 |
| R25 | What the ads promise is what the site shows: "Prix TTC, sans frais de réservation", "Découvrez les salles indépendantes". | 6 |
| R26 | French action verbs on buttons: Choisir une séance, Réserver, Payer. | 6 |

### F · Bugs, tests, future
| # | Recommendation | Parts |
|---|---|---|
| R27 | Bug: on desktop, a poster tile covers the "Réserver" button in the film pop-up. | 4 |
| R28 | Test protocol (3 people, 2 tickets, 3 questions and a confidence score). Validate the changes with user tests before calling them improvements. | 3, 4 |
| R29 | 2029 concept: a French-first AI concierge with verified shortlists, explicit approval before payment, filters kept. | 8 |

### G · The client's direct requests (F010)
| # | Request |
|---|---|
| U1 | Remove "tonight" from the date choices. |
| U2 | Dark mode. |
| U3 | "Réserver" always red, not only on hover. |
| U4 | Mock Letterboxd link: watchlist, friends' watchlists, the user's rating. Light in the gallery, clearer once opened. |

---

## 2. The review: the site against each recommendation

| # | Status | What the site did before | What changed, or why not | Records |
|---|---|---|---|---|
| R01 | Partly met → built | Search by title, director and venue (D012). Day filter. A "Ce soir" choice mixed day and time. Time-of-day chips on film pages only. | A separate **time filter** in the dock: any time, in the next 2 hours, morning, afternoon, evening. It combines with day, area and version. "Ce soir" is gone (U1). | D042, D012 |
| R02 | Already met; one gap built | Paris only, arrondissement filter with neighbourhood names (D006, D025). Address and métro with minutes on film, venue and booking pages. | The **Venues list** now shows address, métro and step-free access too. "Near me" stays deferred: it needs location consent, and the arrondissement filter is the proxy (D006). | D006, D045 |
| R03 | Already met; one gap built | FR default with EN switch, version tags, English-friendly filter (D003). Codes explained only in a tooltip, which does not exist on phones. | A **plain-word legend** under each film's showtimes: "VOSTFR : version originale sous-titrée français…". | D003, D045 |
| R04 | Deferred | None. | Ratings are facts about real films. D023 rules out writing real facts from memory. Needs the CNC visa register before it is shown. | D023 |
| R05 | Partly met → built | End time on every ticket (D007). Wheelchair filter and venue access (D019). Synopsis, award, cast, origin. | **Access** and **entry rules** ("justificatif demandé" for reduced and child fares) now in the booking summary and sidebar. Synopses kept short; their length is to be tested. | D045 |
| R06 | Partly met → built | Search covers directors and venues. Each venue page has its programme. Special screenings on Agenda. | **Country of origin** added to search ("Japon", "Iran"…). Dedicated director and country filters deferred: the phone dock has no room left (D034), and part 3 warns against clutter. They are part of the R11 test. | D012, D045 |
| R07 | Already met | List view groups showtimes by film with prices. Film page groups by venue with full, reduced and carnet prices. | — | D008, D021 |
| R08 | Already met; one gap built | Dates generated from today; started screenings refused (D005). | Times are now computed in **Paris time**, whatever the device's clock says, and labelled "heure de Paris". Live venue feeds are a production requirement. | D005, D045 |
| R09 | Already met | Device-stored list (D011); performance rules (D035). | New rule: never rename a storage key without migrating it (the list key has changed before). | D011 |
| R10 | Partly met → built | Most rules already in words (D009). Version codes and some states relied on codes or colour. | Version legend; "Complet" in words; Letterboxd marks in words, not icons; payment hint in words. | D045, D046, D047 |
| R11 | Already met | No urgency, rankings or vote counts (D010). | The Letterboxd friends signal is reconciled with D010: people the user chose, by first name, no counts. Personal tools vs crowd cues added to the test plan. | D010, D046 |
| R12 | Already met; one gap built | Every ticket opens booking for that exact screening (D007). | Day-independent home filters (version, time) now **carry into the film page**. "Venue not bookable online" does not arise in the mock (every venue is bookable); it is a production state. | D045 |
| R13 | Already met | All-in prices, "0 € de frais", summary step, "Payer 16,00 €" (D009, D013). Part 4 lists all of these as "keep". | — | D009, D013 |
| R14 | Partly met → built | Film page already listed full, reduced and carnet prices per venue. Tickets, tiles and the opened film showed the full price only (risk noted in D007). | A **price line** wherever tickets appear outside the film page: "Prix affichés : plein tarif TTC… tarif réduit, enfant, carnet ou Pass Culture au choix à l'étape suivante". Showing "dès" the lowest price on tickets was rejected: it would mislead the other way. | D007, D045 |
| R15 | Partly met → built | Stripe named at payment. Seller and next steps not stated. | **"Vendu par Strapontin pour le compte de [salle]"** in the summary and sidebar; an **"Ensuite"** block in the summary (payment → e-ticket → door). | D047 |
| R16 | Already met; one gap built | Exchange and refund on steps 1–4 and the summary, separating a change of mind from a cancellation by the venue (D009). | Entry proof for reduced fares (see R05). The CGV summary states what is not refunded. | D009, D045, D047 |
| R17 | Built | No sold-out state. | A sold-out showtime keeps the ticket shape, dashed, reading **"Complet · Autres séances →"**. Its booking page lists alternatives. No "few seats left" (D010). | D045 |
| R18 | Partly met → built | Stripe named; card not stored; stated in a line under the radio button. | A **separate card area**: framed, different background, padlock, "Paiement sécurisé par Stripe", PCI DSS, the no-storage sentence, and the mock card fields. | D047 |
| R19 | Built | "Carte bancaire" was pre-selected. | **Nothing pre-selected.** "Payer" is disabled until a method is chosen, with a sentence saying why. | D047 |
| R20 | Built | No help on the payment step. | **"Besoin d'aide ?"** on the summary and payment steps, answering the three test questions (total, refund, card number) with a contact line. | D047 |
| R21 | Already met | Card, Pass Culture, carnet (D013). | — | D013 |
| R22 | Partly met → built | Footer listed the legal pages as plain text, not links. Equal cookie buttons (D019). | A **legal page** (mentions, CGV summary, privacy/GDPR, cookies), linked from the footer and from under the pay button. | D019, D047 |
| R23 | Already met | "Maquette · Aucun paiement réel". | — | D013 |
| R24 | Already met | List, follows, carnet, no account (D011). | Alerts are still not built (D011 risk). | D011 |
| R25 | Already met | "Plein tarif TTC sans frais" on the home page, every price, the footer and every booking step. | D009's original header strip no longer exists (since v3); recorded in D009. | D009, D021 |
| R26 | Already met | Choisir une séance, Réserver, Payer, Continuer. | — | D007 |
| R27 | Built (found on the second try) | — | At first not reproducible with film posters (28 tiles, six widths). Reproduced with the theatre's large poster files once the theatre page was merged: the opened card's poster column took the image file's width and pushed the text and "Réserver" under the next tile. The column is now sized from the card's height. | F010, D051 |
| R28 | Planned | — | See section 4. | — |
| R29 | Out of scope | — | Logged as an idea with its guardrails. | I003 |
| U1 | Built | — | See R01. | D042 |
| U2 | Built | — | Dark theme. It follows the system setting until the visitor chooses, with the same hues and every text colour at 7:1. Switch in the header on desktop, in My list and the footer on phones. | D044 |
| U3 | Built | — | The ticket stub (price and "Réserver") is orangeade at rest, cream text at 7.11:1, darker on hover. | D043 |
| U4 | Built (mock) | I002, logged only. | See section 3. | D046, I002 |

**Summary:** of the 29 recommendations:
- 9 were already met;
- 5 were already met and had a small gap closed (R02, R03, R08, R12, R16);
- 12 were partly met or missing, and are now built (R27 included: see D051);
- 1 is deferred for a stated reason (R04);
- 1 is planned (R28, the test);
- 1 is out of scope (R29).

Parts of R02, R06 and R12 are also deferred, as noted in their rows. All four direct requests are built.

---

## 3. The Letterboxd mock in detail (U4)

| Where | What shows | Why it looks like that |
|---|---|---|
| Gallery tile | Nothing until linked. Once linked, one small line under the showtime, at most two facts: "Ma watchlist · Camille +1", "Vu ★ 4,5 · Inès", "Watchlist de Yanis". A hollow dot, not a logo. | The client asked for "very light". I002 limits it to one mark per poster. Part 2 asks for words, not icons. A screen reader hears the full sentence: "Letterboxd : dans votre watchlist ; dans la watchlist de Camille et Yanis". |
| Opened film, film page | A block under the synopsis: the account name, "Dans votre watchlist" or "Vu · votre note ★★★★½ (4,5)", and the friends' initials with "Dans la watchlist de Camille et Yanis". Not linked yet: one discreet "Relier Letterboxd" line. | "A bit more clearly once clicked". Names, not counts, so it reads as people the user chose, not a crowd (D010, part 2 individualism). |
| My list | A Letterboxd section: "votre watchlist à l'affiche (n)" with each film's next bookable showtime, the account, and "Déconnecter". | I002's strongest prompt: "my watchlist is playing near me". It meets part 3's favourites need without replacing "Ma liste", which stays Strapontin's own and device-stored. |
| Linking | A dialog in plain words: what is read (watchlist, ratings, friends' watchlists), that nothing is posted, that there are no rankings or counts, and that unlinking deletes everything. "Annuler" and "Relier (démo)" have equal weight. Clearly marked as a mock. | GDPR: friends' activity is other people's data (I002). The same equal-choice rule as the cookie banner (D019). |
| Mock API | `LB_API.authorize()` and `LB_API.library(token)` answer after a delay, like a network call. Films are keyed by the original-title slug ("anatomy-of-a-fall"), so the site must match them to its French titles. | Keeps the real integration problem visible: "Taxi Téhéran" is "taxi" on the other side. Read-only by design. |

Not done, on purpose: no Letterboxd logo (brand), no writing to the user's account, no "trending among friends", no reordering of the gallery by watchlist (random order stays, D021), no dock filter yet ("Ma watchlist" is a candidate after a test).

---

## 4. The plan

### Track A · Website (done in this update unless marked)
1. Filters: separate day and time, "Ce soir" removed, home filters carried to the film page, country in search (D042, D045). **Done.**
2. Plain-word facts: price line, version legend, Paris time, access and entry proof, venue address list, sold-out state (D045). **Done.**
3. Checkout trust: no default method, card area, help, seller, next steps, legal links and page (D047). **Done.**
4. Direct requests: dark mode (D044), red "Réserver" (D043), Letterboxd mock (D046). **Done.**
5. Checks: axe-core 4.10.2 with WCAG A/AA/AAA and best-practice rules, 260 runs. They covered FR and EN, light and dark, 1280px and iPhone 13 mini, every page and state, and all 44 film pages. **Done, no violations** (K08).
6. **Next, not done:** French age ratings from the CNC register (R04); "near me" with location consent (R02); a "Ma watchlist" dock filter, only if the test supports it (R11); venue-not-bookable-online state once real data exists (R12); a real Letterboxd agreement before any public use (I002).

### Track B · Design justifications (the "why" file)
The project's justification system is `docs/` (D020). Completed as follows:
1. **New evidence first** (D020 rule): K09 for the research; F010 for the client's requests.
2. **New decisions:** D042–D047, one per choice, each with Context / Decision / Arguments / Risks / Where it shows.
3. **Old decisions:** a dated "Research update (8 Dec 2026)" section appended to each decision the research confirms or challenges. Nothing rewritten (D020). Appended to D003, D005, D006, D007, D008, D009, D010, D011, D012, D013, D019, D021, D023, D025, D026, D034.
4. **A gap in the record, closed:** D009's header strip had silently disappeared in v3; D009 now says where its promises live.
5. **Ideas:** I002 marked "built as a mock (D046)"; I003 added (AI concierge).
6. **Indexes:** `docs/README.md`, `ideas/README.md`, `contribution-matrix.md` (K09 and F010 rows, thin-grounding notes), `changelog.md`, `prompt-log.md` (Conversation 8), K08 (results of 8 Dec).

### Track C · Validation (to run)
1. **Part 4 checkout test:** three people book two tickets without help. Afterwards ask (a) what is the total, (b) can they get a refund, (c) where their card number goes, then a confidence score from 1 to 5. Pass if at least 2 of 3 answer all three correctly and score 4–5. Mobile and desktop.
2. **Two ways in (R01):** task A, "find *Perfect Days* this week, evening, in VO". Task B, "something starting within two hours in the 5e or 6e". Measure time to the first bookable ticket. Note whether people find the time filter without prompting.
3. **Personal tools vs crowd cues (R11):** with and without the Letterboxd lines. Does it change which film people open? Do they find it clutter? Also check that "Camille +1" reads as a friend, not a crowd.
4. **Leftovers from earlier records:** the D016/D021 first-click test, the D025 dock discoverability test, and R27 (opened card, now fixed in D051) on real desktop browsers.
5. **Dark mode on real phones:** poster edges, the dock over posters, and native pickers.

---

**Later change (9 Dec 2026):** at the client's request, the carnet was removed from booking and then from the whole site (D053). R21 is now met with card and Pass Culture only. R24's carnet no longer applies; the list, follows and Letterboxd remain.
