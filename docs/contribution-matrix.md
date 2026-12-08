# Contribution matrix: what each piece of knowledge changed

Read across: a source, and the concrete things in the product that exist because of it.

| Knowledge | Concrete contribution | Decisions |
|---|---|---|
| **K01 Project brief** | The discover → compare → book structure of the whole prototype | D002, D006, D008 |
| **K02 Segments, tasks, constraints, success factor** | EN toggle and English-friendly filter; finder for late deciders; bookmark/follow/list/carnet; Stripe hand-off; the test criteria for the homepage | D003, D006, D011, D013, D016 |
| **K03 Hofstede (FR vs IN)** | Price, end time, language on every showtime; refund/exchange stated at each step; no urgency or rankings; personal list instead of crowd signals; default one ticket; carnet and heritage seasons; venue bar/café line | D005, D007, D009, D010, D011 |
| **K04 NCPI audit** | Live dates; finder; ticket component; card meta line; reassurance strip; autocomplete; sticky header; single badge; unique venue images; label size and contrast; skip link; no carousel | D005–D009, D011, D012, D018, D019 |
| **K05 Mood board** | Colour values; instant-photo frames; hairline, box-free layout; light serif with italics; thumbnail gallery with reveal | D014 (superseded), D015, D016, D017 |
| **K06 Market evidence** | Arrondissement filter and address/métro everywhere; multi-venue comparison; carnet precedent | D002, D006, D008, D011 |
| **K07 UX and compliance references** | Autocomplete; no carousel; freshness guard; equal cookie buttons; contrast and focus rules; no card fields | D005, D012, D013, D016, D019 |
| **F002 Client review of v2** | Gallery home with sticky filters and list view; grid-sheet identity; real films and posters; removal of textures and opening statement | D021, D022, D023 |
| **F001 Client review of v1** | The whole v2 identity; removal of the circled word; new logo; palette study; sticky fix; this documentation | D015–D018, D020 |
| **K08 WCAG 2.2 AAA criteria and measurements** | 7:1 colour values; 44px targets; two-tone focus ring; hidden context on links and buttons; one status region; heading order; the axe test method | D029, D030, D031, D032, D033 |
| **F006 First phone test and audit** | Search that keeps its text; resize and keyboard rules; native 16px filters with whole-word labels; lines that break between items; one name for the agenda page; header that fits 320px | D034, D035, D036 |
| **F008 Client request: more films, gallery motion** | Films that open out of their tile with no stretched posters or text; 31 films; bookmark back in the tile corner | D038, D039 |
| **F009 Client review of the mobile version** | Slower unfold with gliding neighbours and grain veil; closing in place; English-friendly showtimes in every area; Palmes d'or and critics' classics seasons; dock filter that keeps its value | D040, D041 |
| **K09 Team research (parts 1, 2, 3, 4, 6, 8)** | Separate day and time filters with "dans les 2 heures"; filters carried to the film page; price line by fare; version legend in words; Paris time; access and entry proof in the summary; address and métro on the Venues list; sold-out state with alternatives; country in search; no pre-selected payment; separate card area; help on payment; seller and next steps; legal page. Also a research update on 16 earlier decisions (see K09) | D042, D045, D047; updates to D003–D013, D019, D021, D023, D025, D026, D034 |
| **F010 Client requests, 8 Dec 2026** | No "ce soir" date; "Réserver" orangeade at rest; dark mode; Letterboxd mock | D042, D043, D044, D046 |
| **F011 Client request: theatre and legal pages** | Theatre gallery on the same engine with public-domain posters; four-destination header that fits 320 px; legal information page; seat-map legend fix | D048, D049, D050 |
| **K09 part 4 (R27) and the merge of 8 Dec** | Opened card's poster column sized from its height, so large artwork no longer covers the text and Réserver | D051 |
| **F007 External accessibility review** | Full names for "FR", "EN" and the list counter; keyboard-visible filters; the AAA target and its exception list | D029–D034 |

## Where the grounding is thin
- **Very little user evidence.** K09 adds two exploratory interviews and 65 public comments. These are qualitative and not representative, but they are the first evidence from people. The prototype itself has still not been tested with users; F006 is a single informal phone test. The test protocols are in `update-plan-2026-12-research.md`, section 4.
- **Accessibility is checked by tools only (K08).** No test with screen-reader users or on real devices yet; D029's AAA claim means "no automated violations".
- **Hofstede scores and external statistics are quoted, not verified** (K03, K06, K07, K09). K09 restates the same Hofstede and CNC values; agreement between team documents is not verification.
- **The Letterboxd integration (D046) is a mock.** Whether Letterboxd's API and terms allow it is unknown.
- **D016 and D017** rest mostly on taste so far. D016 has a test plan; D017 needs the client's call and ideally a quick preference test with people from the three segments.
