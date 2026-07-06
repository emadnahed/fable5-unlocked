---
name: discovery-spike
description: Resolve a technical unknown (unfamiliar API, library, feasibility question) with a timeboxed, throwaway experiment before committing the real implementation to a guess. Use when the plan hinges on something no doc or grep can settle. The spike's output is knowledge, not code.
---

# Discovery Spike

## Purpose
When a plan step rests on "I *think* the API supports streaming uploads," building the whole feature on that guess turns one unknown into a late, expensive surprise. A spike spends an hour of throwaway code to buy certainty where it's cheapest — before the design hardens.

## Workflow
1. **Phrase the unknown as a falsifiable question with an observable answer**: "Can lib X resume an interrupted upload? Evidence: a script that kills mid-transfer and completes the file."
2. **Timebox it** and honor the box: a spike that runs long is answering a different (usually vaguer) question — stop and re-phrase.
3. **Build the ugliest thing that answers the question**: hardcoded values, no error handling, prints instead of logs. Spike code is exempt from every quality skill *because it will be deleted*.
4. **Check docs before building** (`context7`/official docs): 15 minutes of reading beats an hour of empiricism — but *verify* the doc's claim with the experiment when the plan is load-bearing; docs lie about edge cases.
5. **Record the answer, not the code**: what was tried, what was observed, version numbers (answers rot with versions), and what it means for the plan.
6. **Delete the spike** (or quarantine under `spikes/` clearly marked). Spike code promoted to production is how "temporary" architecture is born.

## Example
Unknown: "will WebSocket connections survive our load balancer's 60s idle timeout?" Spike: 20-line script holding an idle connection through the real LB → dies at 60s → answer changes the design to include heartbeats. One hour; the alternative was discovering it in staging.

## Anti-patterns
- Spiking what a doc/changelog answers directly.
- The "spike" that quietly becomes the implementation branch.
- Answering the question on a toy environment when the unknown IS the real environment (the LB above can't be spiked against localhost).
- Serial spiking as procrastination — max 1–2 unknowns genuinely block a plan; the rest are resolvable in-flow.

## Failure modes
- **Ambiguous result** (works sometimes): the question was underspecified — tighten the evidence criterion and rerun once; don't shrug into "probably fine."
- **Answer invalidated by version drift later**: recorded versions make this detectable.

## Verification
The question has a yes/no/measured answer backed by an observed run, and the plan step that depended on it is updated.

## Success criteria
The unknown no longer appears in the plan's risk list; no production code was built on the guess.

## Exit criteria
Question answered and recorded → back to `planning/task-decomposition`. If the answer kills the approach, that's the spike *succeeding*.

## Related skills
- Invoked from `unknowns/assumption-audit` (uninvestigable-by-reading unknowns) and `planning/task-decomposition` (risk-first step). Records feed `productivity/memory-capture`.

## Meta
- **Why it exists**: models default to either assuming or over-building; the cheap-throwaway-experiment move needs explicit legitimacy (including its exemption from quality rules).
- **Why separate**: resolves unknowns by building; assumption-audit resolves them by triage.
- **Activation frequency**: low-medium.
- **Overlaps**: none requiring merge.
