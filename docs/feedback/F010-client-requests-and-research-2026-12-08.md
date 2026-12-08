# F010 · Client requests with the research summaries (8 Dec 2026)

## What was asked
1. Compile the team's research summaries (K09) into one list of recommendations without repeats. Review the site against it: which points are obsolete, which are worth building. Plan the update, then complete the design justifications so every choice, old or new, can be traced to the research.
2. Direct changes:
   - remove "tonight" from the date choices;
   - add a dark mode;
   - make the "Réserver" button always red, not only on hover, for visibility;
   - add a mock Letterboxd API that links to the user's account. It shows when a film is on their watchlist, when friends have saved it, and their rating if any. Very light in the gallery, a little clearer once a film is opened. Think the details through in the light of the research.

## What we found
- **"Ce soir" mixed a day and a time in one control.** It could not express "demain soir" or "ce week-end en soirée". Part 1 of the research asks for time and place filters that combine. Removing it called for a separate time filter. That filter is the only way to keep the evening search Emine described.
- **The "Réserver" stub was paper-coloured at rest.** It turned orangeade only on hover, and phones have no hover, so on a phone the main action never looked like one. Part 4 calls "Réserver" "the most important button".
- **No dark theme existed.** Colours were partly hard-coded (dock, focus halo, bookmark, QR code).
- **Letterboxd had been logged as I002** with three open points: feasibility, the tension with D010 (no crowd signals), and clutter on posters. The mock answers the second and third. The first, API access and terms, stays open for a real build.
- **The film pop-up bug from part 4 could not be reproduced.** We opened all 28 tiles showing today at widths of 800, 1024, 1180, 1366, 1440 and 1920 px. No ticket, button or bookmark in the opened film was covered or off-screen. The motion rewrite of 1 Dec (D038), which may postdate part 4's review, is the likely fix. It stays on the test checklist.

## What it changed
- `docs/update-plan-2026-12-research.md`: the compiled list (R01–R29), the review and the plan.
- D042 (separate day and time filters, no "ce soir"), D043 ("Réserver" orangeade at rest), D044 (dark mode), D045 (practical facts in plain words), D046 (Letterboxd mock), D047 (checkout trust and legal pages), I003 (AI concierge, later).
- Research updates appended to the earlier decisions listed in K09.

## Update (8 Dec 2026, later the same day)
The film pop-up bug did exist. It shows with large poster files, which the theatre plays have and the films do not. It is fixed in D051.
