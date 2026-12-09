# D011 · Engagement hooks: bookmark, follow, list without account, carnet

**Status:** Accepted
**Date:** 14 Nov 2026

## Context
K02: engagement rate is the critical success factor; K04 I2 found no reason to come back.

## Decision
Bookmark on every still, follow on venues and seasons, a "Ma liste" drawer stored on the device (no account needed), and the carnet as a tariff and a section.

## Arguments
- K02 success factor.
- K03: individualism (personal curation), long-term orientation (loyalty).
- K06: the CIP Ciné Carte shows shared loyalty is plausible.

## Risks / what would change our mind
- Alerts are promised but not built.
- "Engagement rate" is undefined (K02 open point), so we cannot yet say which hook matters.

## Where it shows
Cards, venue and season pages, drawer, booking step 1.

## Research update (8 Dec 2026)
**Confirmed by K09 parts 3 and 6:** favourites, follows, a device-saved list and carnets without forced sign-up. Part 3 adds one requirement: favourites must never disappear.
- **New rule:** never rename a local-storage key without migrating its contents. The list key has changed before, which would have emptied lists.
- **Added by D046:** the Letterboxd watchlist joins My list as a read-only section. "Ma liste" stays the site's own list.

## Update (9 Dec 2026)
The carnet is no longer a fare or payment method in booking (D053). Later the same day the carnet was removed from the whole site: the Venues page, price tables and film pages (D053). The carnet is no longer one of these hooks.
