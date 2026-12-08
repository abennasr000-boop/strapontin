# D052 · Header tools on the right; a calendar to pick a specific day

**Status:** Accepted; untested with users
**Date:** 8 Dec 2026
**Refines:** D049 (header), D042 (day and time filters), D034 (dock wording)

## Context
The client asked for two changes:
1. Language, dark mode and My list should sit at the right end of the top bar. On desktop they followed the navigation, leaving the right of the bar empty.
2. A way to pick a specific date. "Select date" should open a small calendar pop-up, and a day with nothing showing should not be clickable.

## Decision
1. **Header:** the tools group (FR/EN, dark mode, My list) is pushed to the right end of the bar on every width. On phones it already was.
2. **Date choice:** the dock's "Quand" filter gains a last option, "Choisir une date…" / "Pick a date…".
   - It opens a calendar dialog showing the month or months that cover the 7-day programme, weeks starting on Monday.
   - **A day is a button only if it has something to show with the other filters set:** time of day, area, version or surtitles, and cinema or theatre.
   - Other days stay visible but disabled and struck through. A screen reader reads the reason: "aucune séance avec vos filtres" or "hors programme". For example, theatres are closed on Mondays, so on the theatre page Monday cannot be picked.
   - A line under the calendar says how many days can be picked, and why the others cannot.
   - Picking today or tomorrow sets "Aujourd'hui" or "Demain". Any other day shows the date in the filter ("Ven. 11 déc." on desktop, "11 déc." on phones) and in the page title ("À l'affiche le vendredi 11 décembre").
   - "Dans les 2 heures" only exists today, so picking another day lifts it.
   - **Keyboard:** focus starts on the current day, arrow keys move between available days, Escape closes, and focus returns to the "Quand" filter.

## Arguments
- Client request.
- K09 part 1: the date-first user plans ahead ("samedi après 19 h"). A specific day was only reachable through "7 jours" or "Ce week-end".
- K03 / D045: a day that cannot be picked is greyed out in advance, so nobody chooses a date and then finds an empty page.
- D034: the option and the picked date are whole words; the native select stays, so iOS still does not zoom.
- D033: every day cell is at least 44 px tall.

## Risks / what would change our mind
- The programme is published only 7 days ahead, so most of the month is disabled. Showing a whole month may promise more than it delivers. A one-week strip would be an alternative if testers find it confusing.
- Reopening the calendar needs choosing "Choisir une date…" again: a native select does not fire for a re-selected option. The picked date is always the visible value, so the state stays clear.

## Where it shows
`.tools` (CSS), `whenDays.date`, `otherOk()`, `dayHas()`, `calHTML()`, `openCal()`, `closeCal()`, `dockOpts().when` and the `change` handler in `site/index.html`.
