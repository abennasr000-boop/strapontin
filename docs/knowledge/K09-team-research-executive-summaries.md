# K09 · Team research: executive summaries of parts 1, 2, 3, 4, 6 and 8

**Source:** executive summaries of the team's market and user research, given by the client on 8 Dec 2026. Six parts, by four authors:

| Part | Author | Subject | Evidence behind it |
|---|---|---|---|
| 1 | Daniel | Brand, users and journey | BookMyShow India compared with six Paris routes: SéancesCiné, Cinéfil, CIP, Le Champo, Billet Réduc', Théâtre de la Huchette. Two exploratory interviews in Paris: Emine, who starts from a title, and Amine, who starts from a time. |
| 2 | Abi | Culture and localisation audit | BookMyShow walkthrough screenshots (Chennai, Nov 2026); Hofstede scores France vs India; Hall and Meyer on communication; French cinema price references. |
| 3 | Dani | Public evidence | 65 public comments on 13 platforms or venue services: La Bobine, AlloCiné, L'Officiel des Spectacles, MK2, Pathé, theatre ticketing, independent venues. Discovery-to-booking walkthroughs on La Bobine, AlloCiné (redirects to MK2) and L'Officiel des Spectacles. |
| 4 | Hars | Problem framing and ideas | Baymard checkout figures; Hofstede; a review of the prototype's payment steps; numbered ideas 3, 18, 23 and 34. |
| 6 | Abi | Marketing layer | The value proposition; Instagram A/B ads (A: "Découvrez les salles indépendantes"; B: "Réservez sans frais cachés"); a review of the prototype's booking steps; CNC 2026 study as cited in project notes. |
| 8 | Daniel | Goals and a future concept | Links the interface to booking and engagement goals; proposes a 2029 AI Cultural Concierge. |

Parts 5 and 7 were not provided.

**Reliability:**
- **The interviews are two people, exploratory.** They show that two ways in exist. They do not show how common each is.
- **Part 3 is qualitative.** Its own authors say so: it mixes cinema, theatre and general ticketing, and "should guide design decisions, not be treated as a representative survey".
- **The competitor walkthroughs are first-hand and dated.** The Le Champo example (a 17:55 link for *1984* that lost the time) and the fee examples are observations, not claims.
- **Quoted figures were not re-checked by us.** These are Hofstede uncertainty avoidance 86 vs 40 and individualism 74 vs 24 (the same values as K03), Baymard (19% abandon for lack of trust in the site, 40% for extra costs, general e-commerce, not cinema), and CNC 75.1% proximity (the same as K06).
- **Part 4 reviewed an earlier build.** Its film pop-up bug could not be reproduced on the current version (see the review in `docs/update-plan-2026-12-research.md`, item R27).

## What it says, in short
1. **Two ways in.** Some people start from a film title, others from a time and place ("near me, within two hours"; "after 7 pm, within budget"). Filters must combine time and place, and show grouped showtimes with prices (parts 1, 3, 6).
2. **Local and precise.** Paris by arrondissement, address and métro with walking time, VO/VF/VOSTFR, French age ratings, an English option (parts 1, 2, 3, 6).
3. **Rules in words.** No meaning carried by an icon or a colour alone: prices, exchange, cancellation and access are written out (part 2, Hall's low-context reading).
4. **Price and terms before payment.** One all-in price in euros from the first screen, by ticket type. Before payment: the seller, the total for the chosen quantity, key terms, and what happens next. Fees and terms disclosed late are the observed failure on competitors (parts 1, 2, 4, 6, 8).
5. **Continuity.** The chosen screening must carry into booking. Sold-out showtimes are marked and offer alternatives (parts 1, 8).
6. **Payment trust.** Name the certified provider near the pay button and say card numbers are not stored. Keep the card area visually separate. Pre-select no payment method. Offer help on the payment step. Link the French legal pages (parts 2, 3, 4, 6).
7. **Reliability.** Accurate schedules (one complaint: times off by 5–6 hours from Guadeloupe), fast pages, favourites that never disappear (part 3).
8. **Engagement without clutter.** Favourites, follows and carnets without forcing an account; no fake urgency; test personal tools (saved list, director and version filters) against crowd cues (parts 2, 3, 6).
9. **Test.** Three people book two tickets alone, then answer three questions: what is the total, can they get a refund, where does their card number go. They also give a confidence score. It passes if at least 2 of 3 answer correctly and score 4–5 (part 4).
10. **Future (2029).** A French-first assistant that turns a request into comparable, verified cards. It flags stale data, rechecks price and availability, needs explicit approval before payment, and keeps the standard filters (part 8).

## Limits
- Two interviews, plus no test of this prototype with users. Every "users want" above is a hypothesis to validate (part 3 says the same).
- Part 4's "keep" list describes the prototype as built. It confirms our choices are visible, not that they work for people.
- Theatre findings (La Huchette fees and ID rules, Billet Réduc' cancellations) apply when theatre returns to the test (D026).

## Contribution to the project
The deduplicated list of recommendations (R01–R29) and what each one changed are in `docs/update-plan-2026-12-research.md`. Decisions: D042, D043, D045, D046, D047; updates appended to D003, D005, D006, D007, D008, D009, D010, D011, D012, D013, D019, D021, D023, D025, D026, D034; idea I003.
