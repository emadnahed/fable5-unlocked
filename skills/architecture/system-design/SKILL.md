---
name: system-design
description: Design the structure of a new feature, service, or system before implementation — boundaries, data flow, contracts, and trade-offs. Use for greenfield features, cross-cutting changes, or "how should we architect X" questions. Not for bug fixes or changes confined to one existing module.
---

# System Design

## Purpose
Structure decided implicitly while typing code is structure decided badly. This skill forces the three decisions that are expensive to reverse — boundaries, data ownership, contracts — to be made explicitly and cheaply, on paper, first.

## Workflow
1. **Restate the requirement as observable behavior**, not implementation ("users see updated totals within 5s" — not "add a websocket").
2. **Inventory what exists.** Run `architecture/codebase-mapping` first; reuse beats invention. List existing components the design must fit.
3. **Choose boundaries by rate of change and data ownership**: things that change together live together; each datum has one writing owner.
4. **Write the contracts** — function signatures, API shapes, events, schema deltas — before any body code. Contracts are the design.
5. **Name the trade-off you're making** (e.g. "polling over push: simpler, costs freshness") and the trigger that would revisit it.
6. **Design the failure path** with the same care as the happy path: what happens on timeout, partial write, duplicate delivery.

## Example
"Add offline support to the mobile app": behavior restated (reads work offline, writes queue and sync); boundary decision (sync engine as its own module, not smeared through screens); contract (a `MutationQueue` interface with `enqueue/flush/onConflict`); trade-off named (last-write-wins now, CRDT trigger = first support ticket about lost edits).

## Anti-patterns
- Designing for imagined future scale; design for stated requirements plus one order of magnitude.
- Producing a design doc with no contracts in it — prose without signatures isn't a design.
- Presenting three options with no recommendation. Recommend one; note the strongest alternative in a sentence.

## Failure modes
- **Boundary drawn on nouns instead of change-rate** — "UserModule" that half the codebase must import.
- **Hidden coupling through shared mutable state** — two "independent" modules writing the same table.

## Verification
Walk one concrete scenario (including one failure scenario) through the design step by step. Every step must name the component and contract that handles it. If a step has no owner, the design has a hole.

## Success criteria
An implementer who wasn't in the conversation could build it from the contracts alone, and would make the same major decisions.

## Exit criteria
Contracts written, one trade-off named, one failure path traced. Then move to `planning/task-decomposition` — more design beyond this point is speculation.

## Related skills
- Requires `architecture/codebase-mapping` output.
- Feeds `planning/task-decomposition`, `backend/api-design`, `frontend/component-architecture`.
- Large or contested designs: get an adversarial pass via `review/adversarial-verification`.

## Meta
- **Why it exists**: irreversible structural decisions deserve an explicit, cheap decision point.
- **Why separate**: `planning/task-decomposition` sequences work; this decides shape. You can decompose a bad design perfectly.
- **Activation frequency**: medium — new features and cross-cutting changes.
- **Overlaps**: `backend/api-design` (that skill is the HTTP-specific specialization; keep both, api-design defers to this for boundaries).
