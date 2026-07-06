---
name: component-architecture
description: Structure frontend components — boundaries, state placement, data flow, reuse — so screens stay maintainable as they grow. Use when creating components, deciding where state lives, or untangling prop-drilling/duplication. Visual styling decisions belong to ui-ux/design-intent.
---

# Component Architecture

## Purpose
Frontend rot has a signature: 800-line screen components, state mirrored in three places, six near-identical card variants. All trace to two skipped decisions — *where does this state live?* and *is this one component or two?* This skill makes both explicit.

## Workflow
1. **Follow the repo's existing component taxonomy first** (`implementation/convention-matching`): its folder scheme, its styling approach, its state library. A better architecture that fights the repo's is a worse architecture.
2. **Place state at the lowest component that all its readers share** — no lower (prop-drilling through 4 layers), no higher (global store for one input's text). Escalate deliberately: local → lifted → context/store, each step justified by actual shared readers.
3. **Separate server state from client state**: data fetched from APIs (cache-shaped, with staleness/loading/error) and UI state (selection, open/closed) have different lifecycles; mirroring server data into local state creates the two-sources-of-truth bug class.
4. **Split components by reason-to-change, not by size**: presentation vs data-wiring, reused-thing vs screen-specific arrangement. A long but single-purpose component beats five fragments that only work together.
5. **Extract on the second real duplication, not the first imagined one** — and when extracting, parameterize by the *actual* differences observed, not speculative props.
6. **Derive, don't sync**: values computable from existing state (filtered lists, totals, validity) are computed on render/memoized — never stored and updated in parallel. Every `useEffect`-that-syncs-state is a suspected bug.
7. **Design the component's states as part of its interface**: loading, empty, error, partial — a component that only renders the happy path is half-built (`implementation/complete-output`).

## Example
A cohort dashboard with seven near-identical list pages: extract one config-driven `CohortPage` (columns, filters, fetch key as config), keep page files as thin configs. State: fetch cache holds the rows (server state); selected-row and sort live locally; nothing global.

## Anti-patterns
- Lifting everything to a global store "so it's accessible" — global state is the most expensive place state can live.
- `useEffect` chains where A sets B sets C — a derivation graph implemented as a race.
- The `utils/helpers.tsx` component junk drawer.
- Props named after the caller (`isDashboardVariant`) — the component now knows its consumers.

## Failure modes
- **Extraction too early**: the abstraction hardens around one use case and every later user pays adapter tax. The second-real-use rule exists for this.
- **Server-state library present but bypassed** (manual fetch + setState alongside react-query): use the repo's chosen mechanism or state why not.

## Verification
Trace each piece of state to its single owner; grep for state that mirrors other state; render every declared component state (`ui-ux/visual-verification` for the visual ones).

## Success criteria
A new engineer can predict where any given state lives; adding the next screen reuses without modification.

## Exit criteria
Boundaries and state placement decided and implemented; broader design-system creation is separate work.

## Related skills
- Conventions from `implementation/convention-matching`; visual quality from `ui-ux/design-intent`; rendering proof from `ui-ux/visual-verification`; a11y floor from `frontend/accessibility-baseline`.

## Meta
- **Why it exists**: state-placement and component-boundary errors are the dominant source of frontend maintenance cost.
- **Why separate**: structural (this) vs aesthetic (design-intent) vs evidential (visual-verification) — three different questions about the same screen.
- **Activation frequency**: high in frontend work.
- **Overlaps**: none requiring merge.
