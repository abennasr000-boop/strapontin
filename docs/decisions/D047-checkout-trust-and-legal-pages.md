# D047 · Checkout trust: no default payment method, a separate card area, help, seller, next steps, legal pages

**Status:** Accepted; to be tested with K09 part 4's protocol
**Date:** 8 Dec 2026
**Refines:** D013 (payment delegated to Stripe), D009, D019

## Context
K09 part 4 reviewed the payment steps. It confirmed what to keep: all-in price, summary, refund rule, named provider, amount on the button, demo label. It listed what to change: "Carte bancaire" pre-selected (idea 18), no visual separation of the card area (idea 3), and no help on the payment step (idea 34). Parts 1, 3 and 8 asked to name the seller and what happens next before payment. Part 2 asked for the French legal pages; the footer listed them as plain text, not links.

## Decision
- **No pre-selected payment method.** "Payer" is disabled until one is chosen, with the sentence "Choisissez un moyen de paiement pour continuer. Aucun n'est choisi d'avance." The choice is announced.
- **A separate card area** when "Carte bancaire" is chosen: framed, on a different background, with a padlock and "Paiement sécurisé par Stripe". It says Stripe is PCI DSS certified, that the card number goes straight to Stripe, and that Strapontin neither sees nor keeps it. The mock card fields sit inside.
- **Seller and next steps** in the summary: "Vendu par : Strapontin, pour le compte de [salle]" (also in the sidebar). An "Ensuite" block: 1. payment, cards on Stripe's form; 2. e-ticket shown here and sent by email; 3. show it at the door.
- **Help** ("Besoin d'aide ? Questions fréquentes") on the summary and payment steps. It answers the test's three questions (total, refund, card number), plus a contact line marked as not active in the mock.
- **Legal page** (`#infos`): mentions légales, a CGV summary (seller, prices, exchange, refund, what is not refunded, proof for reduced fares, payment), privacy (what stays on the device, consent-gated measurement, Letterboxd), and cookies. It is linked from the footer and from a line under the pay button: "En payant, vous acceptez les conditions générales de vente."

## Arguments
- K09 part 4 (ideas 3, 18, 34), with Baymard as cited there: 19% of abandoned checkouts cite distrust of the site with their card.
- K09 parts 1, 3 and 8: name the seller and the next step; parts 2 and 6: legal pages and payment security stated clearly.
- K03: uncertainty avoidance. Nothing is left to guess before paying.
- D019 / CNIL: a free choice is not pre-filled, the same logic as equal cookie buttons.

## Risks / what would change our mind
- One more tap before paying. If the test shows hesitation at a disabled button, keep it enabled and ask for the method on press.
- The CGV and privacy texts are summaries for the mockup, not legal texts; they must be written with the venues and a lawyer. The "not refunded otherwise" rule is a promise the venues must accept (D009 risk).
- "Strapontin, pour le compte de la salle" assumes a commission model, which is not decided yet.

## Where it shows
Booking steps 3 and 4 (`booking()`), `legal()`, `parse()` and the footer in `site/index.html`.
