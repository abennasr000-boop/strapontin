# D006 · A when / where / version finder on the homepage

**Status:** Accepted
**Date:** 14 Nov 2026

## Context
K04 N1: the homepage did not answer "what can I see tonight, where, for how much".

## Decision
A finder with Today / Tonight / Tomorrow / This weekend, arrondissement, and version, listing bookable showtimes. It defaults to tonight, or tomorrow once tonight is over. Other cities are removed.

## Arguments
- K04: second audit priority.
- K06 (CNC, as cited): 75.1% consider proximity.
- K02: students decide late; K03: version is a core filter.

## Risks / what would change our mind
- Since v2 the finder sits *below* the gallery (see D016).
- Arrondissement is a coarse proxy for proximity; a map or "near me" was not built.

## Where it shows
Homepage section "Séances".

## Research update (8 Dec 2026)
**Status now:** the "Tonight" choice is superseded by D042. Days and times are separate filters, and "Ce soir" is no longer a date.

**Confirmed by K09 parts 1, 2, 3, 6:** arrondissement and neighbourhood filters, and address and métro on screens (part 6 restates the CNC 75.1% figure from K06). The Venues list now shows address and métro too (D045). "Near me" is still not built; it needs location consent.
