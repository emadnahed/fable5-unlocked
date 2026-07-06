---
name: accessibility-baseline
description: Meet the accessibility floor on every UI change — semantic elements, keyboard operability, labels, contrast, focus management — as part of building, not as a later audit. Use whenever creating or modifying interactive UI. Full WCAG audits are separate, explicit engagements.
---

# Accessibility Baseline

## Purpose
Accessibility retrofits cost 10x and mostly never happen; the baseline is cheap only at write-time. This skill is the floor that ships with every component — not an audit, a construction standard. It also improves the product for everyone (keyboard users, bright sunlight, screen-fatigue).

## Rules
1. **Semantic elements first**: `button` for actions, `a` for navigation, real `label` for inputs, headings in order. A `div onClick` needs role, tabindex, and key handling to fake what `button` gives free — so it's almost always wrong.
2. **Everything interactive works by keyboard**: reachable (tab order follows visual order), operable (Enter/Space), escapable (modals close on Esc, focus doesn't trap accidentally — or traps deliberately in modals).
3. **Focus is managed at transitions**: opening a modal moves focus in; closing returns it; route changes announce/reset. Visible focus styles never removed without replacement.
4. **Every input has a programmatic label; every meaningful image has alt** (and decorative ones have empty alt — a lengthy alt on a decorative swirl is noise). Icon-only buttons get accessible names.
5. **Contrast meets WCAG AA** (4.5:1 text, 3:1 large/UI) — checked when choosing colors (`ui-ux/design-intent`), and *checked again in dark mode*, where most violations live.
6. **State is conveyed beyond color alone**: error fields get text/icon, not just a red border; charts get labels, not just hue (see any dataviz standard).
7. **Touch targets ≥ 44px** on mobile; motion respects `prefers-reduced-motion` for anything that moves more than trivially.
8. **On native mobile** (React Native etc.): `accessibilityLabel`/`accessibilityRole` on interactive elements is the equivalent floor.

## Example
A "Breathe Along" primary button: real `Pressable` with `accessibilityRole="button"` and label; 48px target; state change announced; the pulsing animation gated on reduced-motion; streak numerals contrast-checked against the warm background in both themes.

## Anti-patterns
- `outline: none` with nothing in its place — the classic.
- ARIA as decoration (`role="button"` on a real button; aria-labels that repeat visible text incorrectly). First rule of ARIA: prefer the native element.
- Placeholder text as the only label.
- Testing keyboard flow never, because the mouse works.

## Failure modes
- **Component library assumed accessible**: verify one instance — libraries vary wildly, and your composition can break what they got right.
- **A11y fixed in the DOM but broken visually** (focus ring clipped by `overflow: hidden`): check with eyes too (`ui-ux/visual-verification`).

## Verification
Tab through the changed screen end-to-end once; run one automated pass (axe/lighthouse or platform equivalent) on changed screens; contrast-check new color pairs. Three checks, ~5 minutes.

## Success criteria
Changed UI is keyboard-completable, labeled, AA-contrast, and clean on an automated scan — as shipped, not as follow-up.

## Exit criteria
Baseline verified per change. Anything beyond (screen-reader UX tuning, full audits) is explicit separate scope.

## Related skills
- Colors chosen in `ui-ux/design-intent` carry the contrast requirement; verification rides `ui-ux/visual-verification`; structure from `frontend/component-architecture` (semantics start at element choice).

## Meta
- **Why it exists**: the floor is skipped by default under deadline pressure unless it's part of the definition of built.
- **Why separate**: it's a normative checklist with legal/ethical weight, referenced by three other skills — one canonical owner.
- **Activation frequency**: high in frontend work.
- **Overlaps**: contrast rule shared with design-intent by reference, not duplication.
