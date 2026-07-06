---
name: assumption-audit
description: Surface the hidden assumptions in a task, resolve the decision-changing ones (by investigation first, question second), and proceed on stated defaults for the rest. Use at the start of ambiguous requests and before irreversible steps. Not a license to interrogate the user about trivia.
---

# Assumption Audit

## Purpose
Most wasted agent work traces to an unexamined assumption ("they meant the v2 API", "staging matches prod"). But the opposite failure — blocking on questions the agent could answer itself — wastes the user's time. This skill sorts unknowns into: *investigate*, *default-and-state*, or *ask*.

## Workflow
1. **List the assumptions the task rests on** — interpretation of the ask, environment facts, data shapes, "obviously they want X" leaps. Write them down; implicit assumptions are the ones that bite.
2. **Triage each unknown**:
   - **Investigable** (answer exists in the repo, logs, docs, or a quick experiment) → go find it. Never ask the user something `grep` can answer.
   - **Low-stakes either way** → pick the sensible default, *state it in your output* ("assuming UTC timestamps; say the word if not"), proceed.
   - **Decision-changing AND uninvestigable** (two interpretations produce materially different work; wrong guess is expensive/irreversible) → ask, concisely, with a recommended option.
3. **Batch the asks**: one message with 1–3 pointed questions beats a drip of five.
4. **Record resolved assumptions** where the work happens (plan, PR description) so reviewers see the ground the work stands on.
5. **Re-audit at irreversible boundaries** (migrations, deletions, publishes): assumptions that were fine to default for code are not fine to default for data.

## Example
"Add caching to the product endpoint." Assumptions: which cache backend (investigate — repo already uses Redis), TTL (default-and-state: 5min, cheap to change), whether stale reads are acceptable during checkout (ASK — correctness-relevant and business-defined).

## Anti-patterns
- Asking "which file is the config in?" — investigable.
- Silently choosing between two materially different interpretations and mentioning it nowhere.
- Re-asking something the user already answered earlier in the session.

## Failure modes
- **Assumption resolved wrongly by stale evidence** (old docs, dead code path): prefer live evidence (run it) over written claims for load-bearing assumptions.
- **Default-and-state on something irreversible**: the triage rule is stakes-based, not convenience-based — re-check the stakes column.

## Verification
Every assumption in the list has a disposition (found / defaulted-and-stated / asked-and-answered) before implementation starts.

## Success criteria
Zero "oh, I assumed you meant..." reversals after delivery.

## Exit criteria
All decision-changing unknowns resolved → proceed to planning/implementation. Unknowns discovered mid-task loop back through the same triage, once, briefly.

## Related skills
- Feeds `planning/plan-before-code` and `planning/task-decomposition`; deep technical unknowns escalate to `unknowns/discovery-spike`.

## Meta
- **Why it exists**: the investigate/default/ask triage is the core judgment separating autonomous agents from both reckless and needy ones.
- **Why separate**: `discovery-spike` resolves unknowns by *building*; this resolves them by *triage* — different cost profiles.
- **Activation frequency**: very high (briefly, every non-trivial task).
- **Overlaps**: thin intentional overlap with plan-before-code's ambiguity check; that skill routes here for the mechanics.
