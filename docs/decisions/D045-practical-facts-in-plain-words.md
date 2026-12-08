# D045 · Practical facts in plain words: prices, versions, access, entry, Paris time, sold out

**Status:** Accepted; untested with users
**Date:** 8 Dec 2026

## Context
The research review (`docs/update-plan-2026-12-research.md`, from K09) found the site already met most information needs (D003, D005, D007, D009). It left gaps where a fact was implicit, hidden in a code or tooltip, or missing:
- tickets showed the full price only, with reduced fares appearing a step later (risk already noted in D007; raised again by K09 parts 2 and 6);
- version codes were explained only in a tooltip, which phones do not show (part 2: words, not codes or icons);
- access and entry rules did not appear in the booking summary (parts 1, 3);
- the clock followed the visitor's device (part 3: showtimes off by 5–6 hours for a user abroad);
- the Venues list had no address or métro (parts 2, 6);
- there was no sold-out state (part 1);
- search ignored a film's country (part 3).

## Decision
1. **Price line** wherever tickets appear outside the film page (opened film, film sheet) and above the film page's showtimes: "Prix affichés : plein tarif TTC, sans frais. Tarif réduit, enfant, carnet ou Pass Culture : au choix à l'étape suivante, avant tout paiement." The home stats line says "plein tarif TTC sans frais".
2. **Version legend** under each film's showtimes, in words, for the versions that film actually has, plus "English-friendly" when relevant.
3. **Access and entry** in the booking summary and sidebar: step-free access or not, and "Un justificatif est demandé pour le tarif réduit ou enfant" when such a fare is chosen.
4. **Paris time.** "Today" and "now" are computed in Europe/Paris, whatever the device's clock says. The film page and footer say "heure de Paris".
5. **Venues list** shows address, métro with walking time, and "pas d'accès fauteuil" when that is the case.
6. **Sold out.** A sold-out showtime keeps the ticket shape, dashed, uncoloured, reading "Complet". Outside the film page it links to the film's other showtimes ("Autres séances →"). Its booking page lists up to six alternatives. Tiles skip sold-out showtimes when naming the next one. There is never a "few seats left".
7. **Search** also matches the country of origin, in French and English.

## Arguments
- K09 parts 1, 2, 3, 6 (details in the review table, items R02, R03, R05, R06, R08, R10, R14, R17).
- K03: high uncertainty avoidance. A fact that has to be guessed is a reason to leave.
- D010: "Complet" is a fact, not pressure. We show it because a dead end is worse, and offer the way out next to it.
- Judgement: showing "dès 6,00 €" on tickets was rejected. It would mislead full-price buyers the way the full price misled students.

## Risks / what would change our mind
- More small text under tickets. If tests show it is not read, keep it in the booking flow only.
- Sold-out showtimes are simulated (about one in twenty) and do not depend on bookings made in the mockup.
- Paris time depends on the browser's time-zone data, which all current browsers have.

## Where it shows
`priceNote()`, `verLegend()`, `full()`, `chip()`, `parisNow()`, `salles()`, `buildIndex()` and the booking summary, sidebar and sold-out page in `site/index.html`.
