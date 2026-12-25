# Unslop reference

Read this after the live-theme audit, and again when filling the report. Mark every row **Pass**, **Fail**, or **N/A**. N/A is only for a surface the page does not have (no cinematic hero, single route, no booking form).

## How to score

- **Pass** — the criterion is true on desktop and mobile, including reduced motion where the row mentions motion.
- **Fail** — any primary viewport still shows the failure, or the craft exists in one section only.
- **N/A** — the page has no such surface. Write why in Notes.

Sitewide means the shared shell or a reused primitive. A one-off hero treatment does not pass a continuity row.

## Scorecard

| Item | Pass when | Pass? | Notes |
|------|-----------|-------|-------|
| Established theme kept | Colors, type, and card language still match the audited brand | | |
| One concept finished | One direction shipped; no leftover half-theme | | |
| Eyebrows removed | Tiny kicker labels above titles are gone unless the brand requires them | | |
| Title ≤72px / body 18px | Centered hero titles stay ≤72px; body is 18px unless the brand system differs | | |
| ≤2 typefaces | At most two families; brand face preferred; no italic-serif AI mix unless branded | | |
| Brand face kept | No Inter / Geist / Roboto / Arial / naked system-ui primary stack | | |
| Button hover motion | Primary buttons have intentional hover, active, and focus states | | |
| Tracking tightens with size | Larger titles use tighter letter-spacing than body | | |
| Equal spacing rhythm | Repeated gaps are equal; no random 13/27/41 stacks | | |
| Decluttered chrome | Tiny labels, captions, and “scroll to explore” are gone | | |
| Images bleed / peek | Key images run large or off-canvas, not trapped in equal card grids by default | | |
| Drag or small interaction | At least one small direct interaction exists where the content supports it | | |
| Dark stage / mode | Existing brand stage kept, or dark mode added only after the owner asked | | |
| Short preloader | Absent, or short + skippable + calm under reduced motion; added only after asking | | |
| Mobile hero not empty-tall | First mobile viewport shows brand, message, and CTA without a huge empty void | | |
| Hero full-bleed | Cinematic hero is edge-to-edge; otherwise N/A | | |
| Hero intro paced | Message stays readable ~4s+ and can be skipped; otherwise N/A | | |
| No hero pause / play chrome | No playback controls over the reel unless asked; otherwise N/A | | |
| Hero footage visible | Light contrast gradient only; poster matches the reel; otherwise N/A | | |
| Uniform product cards | Sibling cards share aspect ratio and column span | | |
| No clever asymmetry | No featured double-wide card unless the owner approved a mock | | |
| Booking media height stable | Companion image keeps its own height/aspect; otherwise N/A | | |
| Sharp media | Correct `sizes`, no muddy CSS blur, no accidental downscale | | |
| Nav not redundant on laptop | One primary way in; hamburger and full text links are not duplicated | | |
| Reduced motion respected | Every motion system has a calm fallback | | |
| Dead code / unused effects removed | Leftover preloaders, duplicate CTAs, unused motion, dead components deleted | | |
| Motion budget lean | Shared easing tokens; few intentional motions; smooth on mobile | | |
| Media weight reasonable | Hero sources compressed; below-fold media lazy; no extra full-res duplicates | | |

## Continuity staples (sitewide — not one section)

| Staple | Pass when | Sitewide system? | Notes |
|--------|-----------|------------------|-------|
| Section handoffs | Adjacent sections share an edge, mask, clip, or color plane | | |
| Page / route continuity | Multi-route chrome persists or uses view transitions; single-page = N/A | | |
| Parallax (subtle) | Depth on atmospheric layers only, or skipped for motion budget with a note | | |
| Scroll-progress motion | Enter/exit/scrub tied to scroll, not the same fade-up on every block | | |
| Cursor (fine pointer only) | One module, `(pointer: fine)`, off on touch and reduced motion; or skipped with a note | | |
| Media showcase pattern | One reused frame / bleed / caption rule | | |
| Micro-interactions on controls | Hover, active, and focus feedback on primary controls | | |

## Casa Momo intro lessons (structure only)

Reference: https://www.details.so/inspo/casamomo-f657f3 · https://casamomo.at

- Full-bleed photographic / video plane first
- Brand lettering as the first event (slow, confident)
- Then media + one clear CTA
- Calm timing — never rush the reveal
- Do **not** copy Casa Momo’s dark olive / cream serif palette onto another brand

## Project overlays

Apply an overlay only when the workspace matches. Overlay locks beat generic Kevin defaults. They do not beat a newer owner instruction.

### Any locked product kit

If the product already has a tuned kit (for example violet / ink / white cards), **keep it**. Unslop the craft inside that system. “Dark mode” may already be the marketing stage — do not force a cream clone.

### RUTA (`ruta-pwc-alpha`)

- Palette: cream / paper, sea blue, gold sun, Plus Jakarta (+ brand wordmark face if present).
- Product: loyalty layer (LT/ST), not OTA; demo ledger; not crypto.
- Hero: journey video reel, full-bleed, no pause control, light overlay only.
- Intro: brand lettering first → reel + CTA (Casa Momo pace).
- Trips: equal card sizes; booking photo height independent of form.
- Ask before changing nav model, dark mode scope, or motion intensity.

### RUTA correction pass

Use when a prior pass left: inset hero, pause control, fast intro, blurred reel, featured trip card, booking image stretching with the form, Menu + desktop links together.

## Codex / multi-agent prompt stub

```
Load the unslop-landing skill. Audit this site's established theme first.
Ask me whatever you need for guidance — short multiple-choice questions are best —
then apply Kevin's checklist and the sitewide continuity staples. Ship mobile-first.
Fill the scorecard with Pass / Fail / N/A. Write a changelog. Do not invent a new palette.
This is an unslop pass, not a from-scratch redesign.
```
