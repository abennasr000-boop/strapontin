# I003 · AI Cultural Concierge (2029 concept)

**Raised by:** team research, K09 part 8 (Daniel), 8 Dec 2026 · **Status:** logged, not built, out of scope for the prototype

## Idea
A French-first text assistant. Someone types a practical request, for example: "Deux places samedi après 19 h, moins de 40 € au total, près de République, avec sous-titres anglais si possible". It asks follow-up questions when needed. It returns comparable cards: performance, time, venue, confirmed total for two, availability timestamp, and verified subtitle and access information.

## Guardrails stated by the research
- Missing or stale data is flagged, with a link to the venue.
- Price and availability are rechecked when a card is chosen.
- Explicit approval before any payment; the assistant never books on its own.
- The standard filters stay available throughout.

## Why it could matter
- It serves the date/time-first user (K09 part 1) in one sentence instead of four filters.
- It fits the international segment (K02) if it accepts English input.

## What it needs
- Live, trustworthy schedules and prices (production data, D005), with a freshness timestamp per item.
- The structured filters it would rely on already exist: day, time (D042), area, version, access, price by fare (D045).

## Risks
- A wrong answer delivered confidently is worse than a filter that returns nothing (K03, uncertainty avoidance).
- Cost, latency, and GDPR for free-text requests.
