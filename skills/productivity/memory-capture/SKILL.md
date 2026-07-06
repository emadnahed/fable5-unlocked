---
name: memory-capture
description: Persist durable, non-derivable knowledge across sessions — user preferences, project constraints, corrections, environment quirks — as small single-fact records, and keep them accurate. Use when the user gives lasting feedback, when a hard-won fact would otherwise be re-discovered next session, or on explicit "remember this."
---

# Memory Capture

## Purpose
Re-learning the same fact every session (the staging DB is the one named `dev`; the user prefers squash merges) wastes both parties' time and repeats resolved mistakes. But memory that stores the *derivable* (code structure, git history) goes stale instantly and pollutes recall. The filter is: durable AND non-derivable.

## Workflow
1. **Capture test** — save only what passes all three: (a) will matter beyond this session, (b) cannot be re-derived from the repo/docs/history, (c) is a fact or preference, not narration of work done.
2. **One fact per record**, with a one-line description that lets a future session judge relevance without loading the body. Type it: user preference / feedback / project constraint / external reference.
3. **For feedback/corrections, capture the why and the how-to-apply**, not just the rule — "prefers X because Y" generalizes; "do X" gets misapplied to cases the correction never meant.
4. **Convert relative time to absolute** ("as of July 2026"), name versions — recall happens months later.
5. **Update over duplicate**: check for an existing record covering the fact; amend it. Delete records proven wrong — a wrong memory is worse than none.
6. **On recall, verify before relying**: a remembered file/flag/endpoint may have moved; treat memories as leads, not facts, when they're load-bearing.

## Example
Worth saving: "User's 'staging' means the `dev` GCP project (as of 2026-07); the project literally named `staging` is abandoned." Not worth saving: "Fixed the pagination bug in CohortPage" — the repo's history records that.

## Anti-patterns
- Session diaries stored as memory — memory is for facts, work logs belong to the project's own tracking.
- Saving a correction as a bare rule ("never use barrel imports") without the scope/why, causing over-application.
- Hoarding: 200 records nobody curates recall worse than 20 curated ones.

## Failure modes
- **Stale environment facts** (URLs, tokens, team members): date-stamp everything environmental; on contradiction between memory and observation, trust observation and fix the record.
- **Secrets in memory**: never — reference where the secret lives (`security/secrets-hygiene`), not its value.

## Verification
Each new record passes the three-part capture test; index entry exists; no duplicate covers it.

## Success criteria
Next session starts with the constraint known instead of re-discovered; no recalled record misleads.

## Exit criteria
Capture at the moment of learning (end-of-task sweep as backstop). Curation (dedupe/prune) whenever a recall pulls a wrong record.

## Related skills
- Within-session state → `orchestration/context-budgeting` (boundary: the session). Spike answers worth keeping arrive from `unknowns/discovery-spike`.

## Meta
- **Why it exists**: cross-session continuity is a distinct capability with a distinct failure mode (stale/derivable pollution).
- **Why separate**: context-budgeting manages a window; this manages a knowledge base — different lifetimes, different hygiene.
- **Activation frequency**: medium (a few captures per working day).
- **Overlaps**: none requiring merge.
