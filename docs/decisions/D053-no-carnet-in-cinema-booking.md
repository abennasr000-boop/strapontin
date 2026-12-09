# D053 · No carnet fare or carnet payment in booking

**Status:** Accepted; extended on 9 Dec to the whole site (see update)
**Date:** 9 Dec 2026
**Changes:** D011 (the carnet as a booking tariff), D013 (payment methods)

## Context
- The client asked to remove the "Place carnet" option from the cinema payment.
- In booking step 1 ("Tarif"), cinemas offered a "Place carnet" fare. Choosing it added "Carnet Strapontin" as a payment method at step 4.
- Theatres had no carnet.

## Decision
- **Booking:** the "Place carnet" fare and the "Carnet Strapontin" payment method are removed. Every booking, cinema or theatre, offers full, reduced and child fares, and card or Pass Culture payment.
- **Wording:** the price line next to tickets no longer mentions carnets. It now reads: "Tarif réduit ou enfant au choix à l'étape suivante, Pass Culture au paiement".
- **Carnet offer:** the Venues page no longer says "Choisissez « Place carnet » au moment de réserver", which would now be a broken promise.

## Arguments
- Client request.
- Judgement: an option in the booking flow that cannot be explained at the venue (how a carnet is bought, held and decremented) is better removed than half-shown.

## Risks / what would change our mind
- **The carnet still appears outside booking:**
  - the carnet offer on the Venues page;
  - the "Place carnet" price in each cinema's price table;
  - "Carnet x €" in the film page's venue groups.
  Nothing on the site now says how to use one. Either remove these too, or state how a carnet is used, for example at the venue's counter.
- D011 counted the carnet as a return-visit hook (K03 long-term orientation, K09 part 6). That hook is weaker without it in booking.

## Where it shows
`TAR()`, booking step 4 and `priceNote()` and `salles()` in `site/index.html`.

## Update (9 Dec 2026, later): carnet removed everywhere
The client asked to remove the carnet from the Venues page and the price tables too. This answers the risk above: the site now has no carnet at all.
- **Removed:**
  - the "Le carnet, toutes les salles" block on the Venues page;
  - the "Place carnet" row in each cinema's price table;
  - "Carnet x €" in the film page's venue groups;
  - the carnet prices in the venue data;
  - the carnet field of the booking state.
- **Still standing:** the return-visit hooks of D011 are the bookmark, "Ma liste", following venues and seasons, and the Letterboxd watchlist (D046).
- **If it comes back:** a carnet needs a whole flow, not a fare line: where it is bought, where it is held, and how it is decremented. Write a new decision for it.

