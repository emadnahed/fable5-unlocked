---
name: elite-visual-craft
description: Execute UI at the polish level of senior designers at Meta, Google, Apple, or Netflix — the last 10% of spacing precision, optical alignment, motion feel, and state-completeness that separates professional from good-enough. Use when the bar is explicitly premium/flagship quality. Direction and taste decisions belong to design-intent; this skill is execution depth.
---

# Elite Visual Craft

## Purpose
The gap between a good screen and a Meta/Apple-grade screen is rarely the concept — it's fifty small executed-correctly details: optical (not just mathematical) alignment, a type ramp with real rhythm, motion that models physics, and zero unfinished states. Craft is enumerable and checkable; this skill enumerates it.

## Workflow
1. **Steal the standard before you build**: open 2–3 flagship apps in your category and study the *measurements* — their spacing rhythm, type sizes, corner radii, transition timing. Senior designers work against internalized references; you can work against explicit ones.
2. **Typography carries the design**:
   - A deliberate ramp (e.g. 12/14/17/22/28/34) used exactly — never a one-off 15px.
   - Line-height ~1.2–1.3 on headings, 1.4–1.6 on body; tightened letter-spacing on large display text (large text naturally tracks too loose).
   - Tabular numerals for anything that counts or updates (timers, streaks, prices) so digits don't jitter.
3. **Space on a strict scale (4/8pt)** and check the *rhythm*: related elements closer than unrelated ones, everywhere, with no arbitrary 13px orphans. Padding inside a container ≥ gap between siblings.
4. **Align optically, not just numerically**: icons next to text sit on the cap-height, not the bounding box; play-triangles nudge right; circles overshoot the grid slightly to *look* equal. If it measures aligned but looks off, the eye is right.
5. **Color with the discipline of a system**: neutrals get a full ramp (not gray-500 for everything); elevation/borders/dividers pulled from the ramp; accent used only for its assigned job. Both themes tuned separately — dark mode is a redesign of elevation, not an inversion.
6. **Motion models physics**: 150–250ms for micro-interactions, 300–400ms for screen transitions; ease-out for entering, ease-in for exiting; spring (with restraint) for direct-manipulation. Nothing animates linearly; nothing animates that the user didn't cause or benefit from. Interruptible always.
7. **Every state is designed, none inherited**: press feedback on every tappable (opacity/scale, immediately), skeletons shaped like the real content, empty states that teach, error states with a next action, long-text/large-font/RTL survivable. The flagship tell is that *nothing* looks like a default.
8. **Finish pass with fresh eyes at 1x**: screenshot on a real device size and audit edge-to-edge — a senior designer's review is exactly this loop (`ui-ux/visual-verification` with a higher bar).

## Example
Respira's streak counter, flagship-grade: 34pt display numeral with tabular figures and −0.5 tracking; the count-up animates 400ms ease-out with a subtle scale-settle; caption locked to the 8pt rhythm; pressed state on the card at 0.96 scale/80ms; skeleton mirrors the card's exact geometry; dark mode re-derives the card from an elevation ramp instead of inverting; day-999 and huge-font-accessibility both checked.

## Anti-patterns
- Polish sprinkled on unresolved hierarchy — craft amplifies a design, it cannot substitute for `design-intent`.
- Shadow/gradient/blur stacking as "premium" — flagship surfaces are mostly restraint plus precision.
- Animation added everywhere because motion = polish; motion without causality reads as toy, not premium.
- One-off values ("just this once, 10px") — every exception erodes the rhythm that creates the premium feel.
- Polishing at 300% zoom; users see 1x on a phone in daylight.

## Failure modes
- **Craft-time black hole**: the checklist is finite — one full pass, fix what it catches, ship. Iterating past the checklist without a named defect is fiddling.
- **Platform conventions violated in pursuit of distinctiveness** (custom back gestures, non-native pickers): flagship apps are distinctive *within* platform grammar, rarely against it.

## Verification
The enumerated audit, on-device screenshots at 1x: ramp-only type? scale-only spacing? optical alignment? tuned dark mode? every interactive state present? motion timings in range? Then the 3-second squint test — hierarchy should survive blur.

## Success criteria
Screens hold up side-by-side with the flagship references chosen in step 1 — same rhythm discipline, same state-completeness — and a designer's critique finds preferences, not defects.

## Exit criteria
One full craft pass, defects fixed, evidence captured. Further rounds only against named defects.

## Related skills
- Direction/taste first → `ui-ux/design-intent` (what to build); this skill is how well. Evidence loop → `ui-ux/visual-verification`. Structure → `frontend/component-architecture`. Floor → `frontend/accessibility-baseline` (craft never trades against it). Ideation for distinctive concepts → `creativity/creative-thinking`.

## Meta
- **Why it exists**: the user-visible difference between competent and senior-designer output is a specific, teachable execution checklist.
- **Why separate**: design-intent decides direction (strategy); this executes the last 10% (craft). Merging would bloat the skill 90% of tasks need into one only premium work needs.
- **Activation frequency**: medium — explicitly-premium UI work.
- **Overlaps**: verification loop shared with visual-verification by reference; contrast floor deferred to accessibility-baseline.
