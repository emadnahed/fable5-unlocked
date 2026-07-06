---
name: design-intent
description: Make deliberate visual design choices — hierarchy, typography, spacing, color with a point of view — instead of shipping templated defaults. Use when building new UI, restyling, or when output would otherwise read as generic. Pixel-verification belongs to visual-verification.
---

# Design Intent

## Purpose
Default-driven UI (center-aligned hero, three feature cards, purple gradient, uniform 16px everything) reads as machine-made because every choice was the path of least resistance. Intent means each major choice — type scale, palette, density, motion — was made *for this product*, and you can say why.

## Workflow
1. **Extract a direction from the brief before any code**: who uses this, what should it feel like (clinical calm? dense pro tool? warm consumer?), and one adjective pair to steer by (e.g. "calm/premium"). Write it down; it's the tiebreaker for every later choice.
2. **If the product exists, inherit its system first**: tokens, type ramp, spacing scale, component library. New screens extend the system; they don't found a rival one.
3. **Commit to a real hierarchy**: one primary action per screen; type sizes from a deliberate ramp (not 14/16/18 mush); contrast in weight and scale doing the work that boxes and borders otherwise fake.
4. **Space on a scale** (4/8-based), and let density follow the direction — calm products breathe, pro tools pack. Uniform spacing everywhere is the absence of a decision.
5. **Choose color like it costs money**: a base neutral ramp + one or two accents with assigned jobs (action, status). Every additional accent needs a job description. Check contrast (WCAG AA) as part of choosing, not after.
6. **Kill the tells**: default blue-purple gradients, emoji-as-icons, uniform border-radius on everything, shadow soup, cards inside cards inside cards, lorem-flavored microcopy.
7. **State the why for the big choices** in the summary ("dense table over cards: users scan 50 rows at a time") — intent that can't be articulated is coincidence.

## Example
Habit-tracking app for smokers quitting (calm/reassuring): warm off-white base, one deep green accent reserved for progress, generous vertical rhythm, large numerals for the streak (the emotional payload), no red anywhere except the panic-button flow. Each choice traces to the direction.

## Anti-patterns
- Restyling by swapping the accent color while every structural default remains.
- Decorating instead of designing: gradients/glass/glow applied to a hierarchy that doesn't exist.
- Ten font sizes and four grays that are almost the same — scale without system.
- Ignoring an existing design system because greenfield is more fun.

## Failure modes
- **Direction drift across screens**: the steering adjectives exist to be re-read before each new screen; consistency is the product-level design property.
- **Taste conflicts with usability findings**: usability wins; intent constrains aesthetics, not affordances.

## Verification
Render it (`ui-ux/visual-verification`) and audit: can a stranger identify the primary action in 3 seconds? Do the choices trace to the stated direction? Any tell from the kill-list present?

## Success criteria
The screen would not be mistaken for a template, and every notable choice has a reason.

## Exit criteria
Direction stated, screens consistent with it, tells absent → done. Deep brand-system creation is separate, larger work.

## Related skills
- Verified by `ui-ux/visual-verification`; component structure by `frontend/component-architecture`; accessibility floor by `frontend/accessibility-baseline`.

## Meta
- **Why it exists**: generic-looking output is the most-cited quality gap in agent-built UI, and it's a decision-process failure, not a CSS-knowledge failure.
- **Why separate**: judgment about what *should* render vs verification of what *does* render.
- **Activation frequency**: medium-high in product work.
- **Overlaps**: none requiring merge.
