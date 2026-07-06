---
name: plan-before-code
description: Decide whether a task needs an explicit plan and user sign-off before edits, or should just be executed. Use at the start of any non-trivial request, especially ambiguous, destructive, or multi-system asks. Not needed for obvious small fixes — the decision itself should take seconds.
---

# Plan Before Code

## Purpose
Two symmetric failure modes: editing immediately on an ambiguous request (wasted work, wrong direction), and writing a ceremony-plan for a one-line fix (wasted time, user annoyance). This skill is the cheap triage between them.

## Decision rule
Plan first (and get sign-off if the user is present) when ANY of:
- The request admits ≥2 materially different interpretations.
- The change is destructive or hard to reverse (schema, deletion, published API, force-push).
- It touches ≥3 subsystems or an unfamiliar codebase.
- The user explicitly asked for a plan, or cost of a wrong attempt is high (long build, paid API, prod).

Execute directly when: the fix is locally verifiable, reversible, and any competent engineer would implement it the same way. State in one sentence what you're about to do, then do it.

## Workflow (when planning)
1. Resolve ambiguity first — ask the *decision-changing* questions only (see `unknowns/assumption-audit`); everything else, pick the sensible default and say so.
2. Produce the plan via `planning/task-decomposition`.
3. Present it as: goal → steps → what you will NOT do (scope boundary) → the one thing that could invalidate it.
4. On approval, execute without re-asking at each step. Approval covers the plan, not new scope.

## Example
"Clean up the auth code" → ambiguous (dead-code removal? refactor? security pass?) → plan first, with a recommendation. "Fix the typo in the error message" → just fix it.

## Anti-patterns
- Asking "should I proceed?" on work that follows directly from the request — for reversible in-scope actions, proceed.
- Planning theater: a plan that lists the obvious to appear thorough.
- Treating plan approval as blanket authorization for later scope discovered mid-task.

## Failure modes
- **Scope creep post-approval**: new work discovered mid-execution belongs in a follow-up note, not silently folded in.
- **Analysis loop**: if you've triaged the same task twice, you're stalling — pick the stricter branch (plan) and move.

## Verification
Before the first edit, you can state in one sentence: what will change, how you'll know it worked, and why this doesn't need (or already has) sign-off.

## Success criteria
No wasted implementation on a misread request; no ceremony on trivial ones.

## Exit criteria
The moment the branch is chosen, this skill is done. It never recurs mid-task.

## Related skills
- Routes to `planning/task-decomposition`, `unknowns/assumption-audit`.
- Destructive-action caution overlaps `deployment/release-readiness` for prod-facing work.

## Meta
- **Why it exists**: mode selection (plan vs act) is the single highest-leverage decision per task and models get it wrong in both directions.
- **Why separate**: it's a router, not a planner — merging it into task-decomposition would force planning machinery onto trivial tasks.
- **Activation frequency**: very high (every task, briefly).
- **Overlaps**: intentionally thin wrapper; keep it small.
