# D042 · Day and time are separate filters; "Ce soir" is no longer a date

**Status:** Accepted; untested with users
**Date:** 8 Dec 2026
**Changes:** D006 (the finder's "Tonight" choice); refines D025 and D034 (the dock)

## Context
- F010: the client asked to remove "tonight" from the date choices.
- The "Quand" filter offered Aujourd'hui, Ce soir, Demain, Ce week-end, 7 jours. "Ce soir" was a day *and* a time in one choice: "demain soir" or "ce week-end en soirée" could not be expressed.
- K09 part 1: one interviewee looks for screenings after 18–19h within budget; the other wants something nearby starting within two hours. Parts 1, 3 and 6 ask for time and place filters that combine.

## Decision
- **Quand** keeps days only: Aujourd'hui, Demain, Ce week-end, 7 jours.
- A new **Heure** filter sits next to it in the dock:
  - Toutes les heures;
  - Dans les 2 heures (aujourd'hui);
  - Matin (avant 12h);
  - Après-midi (12h – 18h);
  - Soirée (après 18h).
- It combines with day, area and version. The page title says it in words: "À l'affiche demain en soirée · 5e".
- "Dans les 2 heures" only exists today: choosing it sets the day to today, and choosing another day lifts it.
- The film page's time-of-day chips use the same thresholds. The home page's version and time filters now carry into the film page, so a choice is not lost on the way (K09 parts 1 and 8: keep the user's intent).
- On phones the four filters need the width of the shuffle button. "Un film au hasard" stays under the gallery. Labels follow D034: the category at rest ("Heure"), the value when set ("Soirée"), full wording in the picker.

## Arguments
- F010 (client).
- K09 part 1: the date/time-first user exists, and "starting soon" is their main question; parts 3 and 6: combinable filters.
- K02: students decide late, so "dans les 2 heures" is their question as well.
- Judgement: one control per dimension is easier to read than combined shortcuts, and it is what the title line can restate (K03, uncertainty avoidance).

## Risks / what would change our mind
- A fourth filter makes the phone dock tight. It fits from 320px in French and English (measured with every combination of values), but with less air.
- Losing the one-tap "ce soir" could slow the most common evening search. Watch for it in the R01 test (`docs/update-plan-2026-12-research.md`).
- "Bientôt" is short for "dans les 2 heures"; the picker and the title spell it out.

## Where it shows
`WHEN()`, `momOk()`, `MOMW()`, `dockOpts().mom`, the `change` handler, and `route()` (filters carried to the film page) in `site/index.html`.
