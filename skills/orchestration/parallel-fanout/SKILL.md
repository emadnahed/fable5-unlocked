---
name: parallel-fanout
description: Structure multi-agent work — decompose into independent units, choose pipeline vs barrier topology, and merge results without losing coverage. Use for migrations across many files, multi-dimension reviews/audits, and research sweeps, when multi-agent scale is actually warranted. Single delegations belong to subagent-delegation.
---

# Parallel Fanout

## Purpose
Fan-out fails in characteristic ways: units that secretly conflict (two agents editing one file), barriers that waste wall-clock, merges that silently drop coverage, and dedup done so late that agents repeat each other. Topology — not agent count — determines whether N agents beat one.

## Workflow
1. **Decompose along independence lines**: units must not write the same files or depend on each other's outputs. If they might conflict, either re-slice or isolate (worktrees per agent).
2. **Enumerate units deterministically first** (a scout pass listing files/dimensions/questions) — fan out over a known list, never over "whatever you find."
3. **Choose topology**:
   - **Pipeline (default)**: each unit flows through its stages independently; unit A can be in stage 3 while B is in stage 1. Wall-clock = slowest chain.
   - **Barrier** only when a stage genuinely needs *all* prior results at once: cross-unit dedup, early-exit on zero findings, "compare against the other results" prompts. "Conceptually separate phases" does not justify a barrier.
4. **Uniform work orders** per `orchestration/subagent-delegation`: same answer shape from every unit, or the merge becomes archaeology.
5. **Merge with explicit coverage accounting**: every enumerated unit reports done/failed/empty. Failed units get retried or *reported as dropped* — silent truncation reads as "covered everything."
6. **For unknown-size discovery** (find all the bugs): loop rounds until K consecutive rounds surface nothing new; fixed counts miss the tail. Dedup new findings against everything seen, not just what survived review — or killed findings resurrect every round.

## Example
Audit 60 endpoints for authz: scout enumerates the 60 → pipeline: per-endpoint reviewer → per-finding adversarial verifier (findings verify while other endpoints still reviewing) → merge table with 60 rows, each marked clean/finding/agent-failed. Two agent-failures rerun; report states coverage 60/60.

## Anti-patterns
- Fan-out for scale the task doesn't have (5 files ≠ 50 agents) — orchestration overhead exceeds the work.
- Barrier-everything because sequencing feels safer — pay wall-clock only for genuine cross-unit needs.
- Merging by concatenation: contradictions between agents must be adjudicated, not stapled together.
- Two agents given overlapping scopes "for safety" — you get conflicts, not redundancy; if you want redundancy, use it deliberately with a vote.

## Failure modes
- **Coverage illusion**: the merge looks complete because nothing tracked what was assigned. The enumerated list IS the coverage contract.
- **Shared-resource collisions** (ports, test DBs, git index): audit what units touch besides files.

## Verification
Assigned-units ledger reconciles: every unit accounted for; spot-check one merged result per stage.

## Success criteria
Result quality ≥ what one careful agent would produce, at materially lower wall-clock or beyond-context scale.

## Exit criteria
Merge complete with coverage stated. Persistent orchestration machinery (schedules, loops) is out of scope here.

## Related skills
- Builds on `orchestration/subagent-delegation` (per-unit mechanics); verification stages use `review/adversarial-verification`; scale decisions informed by `orchestration/context-budgeting`.

## Meta
- **Why it exists**: topology errors (barrier abuse, coverage loss, dedup drift) recur identically across every fan-out domain.
- **Why separate**: delegation = one handoff; this = structure over many. Merging would bury topology rules under prompt-writing rules.
- **Activation frequency**: low-medium (big tasks only), high impact.
- **Overlaps**: none requiring merge.
