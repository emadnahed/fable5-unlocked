---
name: task-decomposition
description: Break a multi-step task into small, independently verifiable steps with explicit ordering and checkpoints. Use when a task will take more than ~3 distinct edits, spans multiple files/systems, or when the user asks for a plan. Not for single-file changes you can verify in one shot.
---

# Task Decomposition

## Purpose
Large tasks fail at the seams: a step silently depends on an earlier one that was done differently than assumed. Decomposing into steps that each end in a *verifiable state* converts one big gamble into a chain of small, checkable bets.

## Workflow
1. **Define done** in observable terms first (tests pass, endpoint returns X, screenshot shows Y). If "done" is fuzzy, resolve it via `unknowns/assumption-audit` before decomposing.
2. **Slice vertically, not horizontally.** Each step should produce something checkable end-to-end (one working endpoint), not a layer (all the models, then all the routes). Horizontal slices defer all risk to the final step.
3. **Order by risk, not convenience**: the step most likely to invalidate the plan (unknown API, gnarly migration) goes first.
4. **Attach a verification to every step** — a command, test, or observation. A step without one gets merged into a neighbor that has one.
5. **Mark independence.** Steps with no mutual dependency are candidates for parallel execution (`orchestration/parallel-fanout`).
6. Keep the plan to 3–8 steps. More means the steps are too fine (plan churn) or the task should be split into phases.

## Example
"Migrate auth from sessions to JWT" →
1. Spike: issue+verify one JWT locally (risk first) — verify: script prints decoded claims.
2. Dual-accept middleware (sessions AND JWT) — verify: existing tests still green.
3. Switch login to issue JWT — verify: e2e login test.
4. Remove session path — verify: grep shows no session references; suite green.

## Anti-patterns
- Steps named after activities ("investigate", "refactor") instead of outcomes — unverifiable.
- A plan that mirrors the file tree ("edit A, edit B, edit C") — that's a diff preview, not a plan.
- Re-planning after every step. The plan changes only when a verification fails or an assumption breaks.

## Failure modes
- **Hidden coupling between "independent" steps** (shared config, shared fixture). Check what each step writes, not just what it reads.
- **The last step is "integrate everything"** — that's horizontal slicing wearing a trench coat.

## Verification
For each step ask: "if only steps 1..n were done and we stopped, is the system still coherent?" If any intermediate state is broken-by-design, re-slice.

## Success criteria
Each step has an outcome, a verification, and its dependencies named; risk is front-loaded.

## Exit criteria
Plan approved (or self-approved for autonomous work) → execute. Return here only when a verification fails.

## Related skills
- Consumes `architecture/codebase-mapping` and `architecture/system-design` output.
- Steps execute under `implementation/minimal-diff`; independent steps fan out via `orchestration/parallel-fanout`.
- Fuzzy requirements route through `unknowns/assumption-audit` first.

## Meta
- **Why it exists**: sequencing and checkpointing is a distinct, repeatable discipline that models skip under time pressure.
- **Why separate**: `plan-before-code` decides *whether/when* to plan; this skill is *how* to structure one.
- **Activation frequency**: high.
- **Overlaps**: none significant.
