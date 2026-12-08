# F011 · Client request: a theatre page, a legal page, and a site map (1 Dec 2026)

## What was asked
1. The previous round is tested and validated.
2. Make a theatre page that follows the same logic as the cinema gallery, and make sure it sits well in the header. Elements may be moved or one header element hidden to make room.
3. Use classic theatre posters.
4. Add a legal page, for a fully functional prototype.
5. Test everything, mobile first.
6. Push, and produce a professional, easy-to-read site map diagram ready to share.

## What we found
- **The header could not take a fourth item on phones.** With Cinéma, Théâtre, Agenda and Salles, it needed 376 px at 320 px in French and 395 px in English. It overflowed at every phone width up to 430 px.
- **Theatres need numbered seats.** That brings back the seat map, which no cinema showed (all have free seating). axe found one violation in its legend, now fixed.
- **Classic theatre posters exist in the public domain.** Mucha's posters for Sarah Bernhardt, Jarry's Ubu, and period engravings and illustrations are hosted on Wikimedia Commons. Unlike the film posters (D023), their rights are clear.

## What it changed
- D048: theatre page.
- D049: header with four destinations.
- D050: legal information page.
- A site map diagram: `docs/site-map.html`, also published as a shareable page (link in the changelog).
