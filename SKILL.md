---
name: unslop-landing
description: >-
  Polishes vibecoded landing and marketing pages into designed product surfaces.
  Audits the live brand first, asks short multiple-choice questions, then applies
  Kevin K. craft, sitewide continuity, and lean-code cleanup. Use when the user
  wants to unslop a landing, raise the craft bar, remove AI-looking layout, or
  polish a marketing or promo page while keeping the product. Not for a
  from-scratch brand redesign.
---

# Unslop landing / marketing pages

## When to use

Use this skill to raise craft on an existing landing, marketing site, or promo page.

Do **not** use it to invent a new brand, rewrite positioning, or replace the information architecture. If the user asks for a full redesign, stop and ask which job they want: unslop the current surface, or start a separate redesign.

Read these files only when the step needs them:

- Scorecard, overlays, and prompt stub: [reference.md](reference.md)
- Worked audit: [examples/sample-audit.md](examples/sample-audit.md)
- Question bank: [examples/sample-questions.md](examples/sample-questions.md)
- Finished report: [examples/sample-report.md](examples/sample-report.md)

## Mission

Turn AI-looking landings into designed product surfaces. **Keep the product.** Change craft: type, spacing, images, motion, chrome — **sitewide**, not one hero section.

**Old page = research.** Established brand tokens beat invented palettes.

## Hard rules

1. **Audit the live theme first** — colors, type, card language, assets the owner already tuned. Do not invent a parallel system.
2. **Ask freely for guidance** — as many questions as needed before and during the work. Do not artificially cap questions. Only skip questions when the user already answered them or explicitly said “just ship / no questions.” Prefer **short, concrete multiple-choice questions**. Use [examples/sample-questions.md](examples/sample-questions.md) as the starting bank, then add questions the page actually raises.
3. **One concept** — finish one direction; no half-finished theme swaps.
4. **Sitewide craft is mandatory** — the seven continuity pillars below apply to the whole surface, not a single block.
5. **Checklist order** — finish each Kevin pass across the page before the next.
6. **Changelog** — write what changed and why into `CURSOR FILES/` (or the project docs folder) when the repo uses that convention.
7. **Mobile-first verify** — absurd hero height / empty card voids are ship blockers.
8. **Max 2 font families.** Prefer the brand face, or a face the owner already named. Avoid italic-serif + sans “AI mix” unless the brand requires it. Do not introduce Inter, Geist, Roboto, Arial, or naked `system-ui` as the primary stack.
9. **Titles ≤72px** (centered hero), **body 18px** unless the brand system already defines otherwise.
10. **Respect `prefers-reduced-motion`** — offer calm fallbacks for every motion system.
11. **Never ship “clever” layout asymmetry** (one featured card larger than siblings, media height bound to a sibling column) unless the owner explicitly asked for it after seeing a mock.
12. **Media must stay sharp** — use correct `sizes`, avoid heavy CSS blur on hero footage, prefer high-quality sources / Next Image quality settings. Soft posters that look muddy on laptop are a ship blocker.
13. **Code unslop is part of the job** — craft must stay light enough for smooth mobile/low-connection use. Delete dead components, unused motion, duplicate chrome, and “impressive” effects that cost FPS or bytes without helping the product story. Prefer one shared system over per-section copies. If a feature needs a library or continuous animation, justify it; otherwise cut it.
14. **Kevin items yield to a locked brand** — “Add a dark mode” and “A preloader is nice” are craft options, not theme swaps. If the brand is already light, already dark, or has no boot sequence, ask before adding either. A preloader must stay short, skippable, and still under reduced motion.
15. **Mark scorecard rows Pass, Fail, or N/A** — a missing cinematic hero is N/A, not a silent skip. Use the criteria in [reference.md](reference.md).

## Sitewide continuity craft (mandatory staples)

These separate average sites from high-end ones. Implement as **shared systems** (layout shell, motion tokens, global cursor, shared media frame), not one-off section hacks.

1. **Section transitions** — sections hand off to each other (shared edge, clip, mask, shared color plane). Do not ship the same fade-up on every block.
2. **Page transitions** — routes feel like one continuous surface (shared layout persistence, view transitions, or matched chrome). Avoid full browser-refresh feel when the stack allows. Single-page sites: N/A.
3. **Parallax** — subtle depth that rewards scroll without fighting reading speed. Prefer slow transforms on atmospheric layers; never on body copy.
4. **Scroll animations** — motion tied to scroll **progress** (enter/exit/scrub), not identical `opacity 0→1` on every div.
5. **Cursor interactions** — on fine pointers only, cursor reacts to what’s underneath (links, media, CTAs). Disable on coarse/touch; never block accessibility.
6. **Media showcase** — images and video framed as the main event (bleed, peek, billboard). Not dropped into equal card grids by default.
7. **Micro interactions** — tiny feedback on hover, click, focus, and state change so the site feels alive. Every primary control gets an intentional `:hover` / `:active` / focus ring.

### Continuity implementation notes

- Prefer CSS variables for motion easing and durations sitewide (`--ease`, `--dur-fast`, `--dur-med`).
- Wire section handoffs in the page shell / section primitive, not per marketing copy block.
- Page transitions belong in the app router layout / shared chrome when the product is multi-route.
- One custom cursor module max; gate with `(pointer: fine)` and reduced-motion.
- Media: one showcase pattern reused (frame + bleed + caption rules).
- If the motion budget is tight, keep section handoff, scroll progress, and control feedback first. Ask before adding parallax or a custom cursor.

## Kevin checklist (verbatim — apply in order, sitewide)

- Remove those ugly eyebrows
- Titles 72px max (centered hero), body text 18px
- Max 2 font families, avoid the italic serif mix BS
- Give your buttons nice hover animations
- The bigger the font, the tighter the letter-spacing
- Harmonious spacing: equal gaps between elements
- Cut the clutter: tiny labels, captions, "scroll to explore"
- Go big on images, let them run off the screen
- Add small interactions, like a carousel you can drag
- Add a dark mode
- A preloader is nice, just keep it short

Apply the last two only after the brand check in hard rule 14.

## Hero / intro (Casa Momo bar — mandatory when the surface has a cinematic home)

Study references like [Casa Momo](https://www.details.so/inspo/casamomo-f657f3) / casamomo.at for **pace and structure**, not palette clone. Skip this block when the page has no cinematic home; mark those scorecard rows N/A.

1. **Full-bleed first viewport** — hero media is edge-to-edge (no inset frame, no side gutters, no floating “TV” card). Brand + one line + one CTA sit on top of the media plane.
2. **Intro timing is slow and deliberate** — lettering / brand reveal first, then media and actions. Do **not** hide the message in under ~4s. Prefer ~5–8s total boot before chrome feels fully “live,” with a click-anywhere skip.
3. **Footage stays visible** — light gradient for type contrast only. No heavy blur, frosted glass, or dark wash that hides the clip.
4. **No playback chrome on the hero** — no pause / play pill, no scrubber, no “watch” badge over the reel unless the owner asks.
5. **Poster matches the reel** — never flash an unrelated fallback (e.g. old plane still under a road reel).

## Navigation chrome

1. **One primary way in** — do not stack hamburger **and** full Home/Trips/Wallet text links on laptop if both open the same destinations. Prefer: logo + Menu (drawer) + wallet chip; **or** logo + text links without hamburger. Ask which.
2. Mobile bottom bar only if the owner wants it; hide during booking flows.
3. Case / challenge stays in the drawer unless asked otherwise.

## Product grids & booking media

1. **Uniform cards** — destination / trip cards share one aspect ratio and one column span. No “first card double-wide.”
2. **Booking companion image** — fixed height (or own aspect ratio). Never `align-items: stretch` so the photo grows/shrinks with the form column as the user changes steps.
3. Images: sharp sources, sensible `sizes`, no accidental downscale blur.

## Run

1. **Look** — open the page; screenshot desktop + mobile.
2. **Audit** — list Kevin failures + which of the seven continuity staples are missing **sitewide** + hero/nav/grid blockers above. Follow [examples/sample-audit.md](examples/sample-audit.md).
3. **Guidance** — ask whatever is needed (positioning, brand fidelity, hero language, motion budget, mobile priorities, what to keep vs kill). Keep asking when uncertain; do not invent defaults to avoid dialogue.
4. **Passes** — Kevin list in order across the whole page; then continuity systems in the shell (not isolated sections); then hero/nav/grid hard rules; then **code unslop** (dead code, motion budget, media weight).
5. **Mobile** — kill viewport-forced empty heroes; tighten ~24px rhythms; no custom cursor on touch; confirm scroll feels smooth.
6. **Verify** — desktop / tablet / mobile; reduced-motion respected; hero full-bleed when cinematic; cards equal; booking image stable; no obvious jank from craft.
7. **Report** — filled scorecard from [reference.md](reference.md) + continuity notes + lean-code notes + changelog path. Shape it like [examples/sample-report.md](examples/sample-report.md).
8. **Deploy** only if project rules require it.

If a project overlay in [reference.md](reference.md) matches the workspace, apply that lock after the live-theme audit and before inventing any visual default.

## Lean code / performance (remove the slop)

Visual polish that tanks scroll or first paint is still slop.

1. **Delete before decorate** — remove unused imports, dead routes/components, leftover preloaders, duplicate CTAs, and abandoned experiments in the same pass.
2. **Motion budget** — sitewide easing tokens + a few intentional motions beat dozens of independent fade-ups, layout animations, and dual-buffer gimmicks. Honor `prefers-reduced-motion`.
3. **One mechanism per concern** — one cursor module, one page-transition pattern, one hero media pipeline. No stacked libraries doing the same job.
4. **Weight check** — large videos/images: compress, correct poster, lazy below-fold. Don’t ship multiple full-res hero sources “just in case.”
5. **Main-thread kindness** — avoid scroll handlers that `setState` every frame; prefer CSS, refs, or rAF batching already used by the repo.
6. **Ship score** — if laptop/mobile feels janky after craft work, strip effects until it feels calm again. Prefer smooth motion.

## Anti-patterns

- Theme-swap that ignores owner design time
- Syne / Inter / ice accent defaults when the brand specifies otherwise
- Fake preloaders; custom cursors on mobile
- Continuity craft applied to one hero only while the rest of the site fades in identically
- Restoring old layout with zero craft deltas and calling it done
- **Inset / framed hero video** when full-bleed was requested
- **Hero pause button** or media controls over cinematic reel
- **Intro that finishes before the user can read it**
- **Heavy blur / wash** that hides hero footage
- **Featured oversized card** in an otherwise uniform trip grid
- **Booking photo height synced to the form column**
- **Laptop chrome with Menu + redundant Home/Trips/Wallet links**
- **Blurry destination / hero stills** from bad `sizes` or CSS filter misuse
- **Heavy craft that drops FPS or bloats the bundle** without a clear UX win
- **Leaving dead code** after a redesign “for later”
- **Forcing dark mode or a preloader** onto a locked brand without asking
- **Using this skill as a from-scratch redesign**
