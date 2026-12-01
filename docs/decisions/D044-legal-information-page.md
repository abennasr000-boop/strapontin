# D044 · One legal information page

**Status:** Accepted for the prototype; **publisher details to complete before any public release**
**Date:** 1 Dec 2026

## Context
F010: a fully functional prototype needs working legal links. The footer listed "Mentions légales", "Conditions générales de vente" and "Confidentialité" as plain text.

## Decision
One page, "Informations légales", with five anchored sections. Each footer link opens it at its section (`#mentions-legales`, `#cgv`, `#confidentialite`, `#accessibilite`, `#credits`).
- **Legal notice:**
  - publisher, publication director and contact are marked as placeholders to complete;
  - host: Vercel Inc.;
  - a statement that venues, companies, times and prices are fictional.
- **Terms of sale:**
  - prices include tax and no fees;
  - reduced fares need proof;
  - card payment goes through Stripe's hosted form (D013);
  - e-ticket by email and in My list;
  - free exchange up to 2 hours before;
  - automatic refund if the venue cancels;
  - no right of withdrawal for dated leisure services (Code de la consommation, art. L221-28 12°);
  - late arrival at the theatre.
- **Privacy and cookies:**
  - local storage only for language, list and follows;
  - Microsoft Clarity and Google Analytics 4 only after consent (D019, D027, D028), with their cookie lifetimes;
  - GDPR rights and the CNIL;
  - a "Cookie settings" button.
- **Accessibility statement:** WCAG 2.2 AAA target, partially compliant, automated checks only; the seat map stated as the known exception (D029, D033).
- **Poster credits:**
  - film posters are not cleared (D023);
  - each play's artwork is credited, with the CC BY licence for La Tosca.

## Arguments
- F010.
- K07 and D019: consent, cookie management and an accessibility statement are expected on a French ticketing site.
- Judgement: placeholders are better than invented company details. Nothing on the page pretends to be a real business.

## Risks / what would change our mind
- **Not legal advice.** The terms mirror the promises already made in the interface (D009). A real service needs a lawyer's review and the publisher's real details.
- Cookie lifetimes are the tools' documented defaults, not measured on this site.

## Where it shows
`legal()` and `LEGAL` in `site/index.html`, and the footer links.
