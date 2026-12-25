# Sample audit

Fictional page: **Harbor Desk**, a climate-economics consultancy landing. Use this shape on a real site. Do not copy Harbor Desk’s palette onto another brand.

## Look

- Desktop: inset hero “TV” card, Inter + italic Playfair, tiny eyebrow “CLIMATE STRATEGY”, first service card double-wide.
- Mobile: hero is `100vh` with the headline below the fold; hamburger and Home / Services / Contact all visible.
- Brand already on the live site: deep ink `#102027`, paper `#F4F0E6`, one accent `#C4A265`, wordmark in a custom grotesque. The owner tuned that kit last month.

## Kevin failures

- Ugly eyebrows on hero and every section
- Three families: Inter, Playfair italic, and the brand grotesque
- Titles ~88px on desktop; body 15px
- Buttons have color change only, no hover travel or focus ring
- Uneven gaps: 12 / 28 / 40 between repeated stacks
- Clutter: “Scroll to explore”, 11px captions, badge soup
- Images sit in equal cards; none bleed
- No drag or small interaction
- Dark mode: page is already a light paper stage — do not add dark mode unless asked
- Preloader: none — ask before adding one

## Continuity gaps

- Every section uses the same fade-up
- No section handoff
- Single page, so route continuity is N/A
- No scroll-progress motion
- No cursor response
- Media is carded, not showcased
- Micro-interactions missing on nav and cards

## Hero / nav / grid blockers

- Hero is inset, not full-bleed
- No cinematic reel, so intro pace / pause chrome / poster match are N/A unless a reel is added
- Laptop nav duplicates Menu and text links
- First service card is double-wide
- No booking form, so booking-media height is N/A

## Lean-code notes

- Unused `HeroCarousel.tsx` still imported
- Two animation libraries doing fade-ups
- Hero poster is a 4MB PNG

## Keep vs kill (ask before acting)

- Keep: ink / paper / gold, wordmark, service list, contact CTA
- Propose killing: eyebrows, italic mix, inset frame, featured card, duplicate nav, dead carousel
