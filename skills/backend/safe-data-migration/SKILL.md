---
name: safe-data-migration
description: Change database schemas and migrate data without loss or downtime — expand/contract ordering, tested rollback, backfill strategy. Use for any schema change, data transformation, or destructive DB operation. The highest-consequence skill in the repo; never skipped for "simple" migrations.
---

# Safe Data Migration

## Purpose
Code rolls back with a revert; data doesn't. A dropped column, a lossy type cast, a backfill that overwrote good values — these are permanent. Every rule here exists to keep one property true: *at every intermediate moment, the running code and the current schema are compatible, and the previous state is reachable.*

## Workflow
1. **Classify the change**: additive (new table/column, nullable) / transforming (type change, split, merge, backfill) / destructive (drop, delete). Ceremony scales with class; destructive additionally requires explicit human sign-off (`deployment/release-readiness`).
2. **Expand → migrate → contract**, never in one step:
   - *Expand*: add the new structure alongside the old; deploy code that writes both, reads old.
   - *Migrate*: backfill in batches (bounded size, resumable, logging progress); then flip reads to new; watch.
   - *Contract*: only after the new path has soaked, remove old structure — as its own later release.
   A one-shot `ALTER` + code swap means some deployed instance is always wrong during rollout.
3. **Never write the destructive step in the same migration as the expansion** — the gap between them is your rollback window.
4. **Rehearse on a restored copy**: run the full migration against a snapshot restore (which simultaneously proves your backup is restorable — an untested backup is a hope, not a backup). Record row counts before/after; the transform's arithmetic must reconcile.
5. **Backfills are idempotent and interruptible**: re-runnable without double-applying, killable without corruption (batch + checkpoint).
6. **Write the down-migration and test it** — and be honest where down is impossible (data created under new schema): that boundary goes in the release notes.
7. **Verify with invariants, not vibes**: row counts, checksums on migrated columns, spot-queries comparing old vs new for a sample — before and after, recorded.

## Example
Splitting `name` into `first`/`last`: expand (add nullable columns; code writes all three); batch backfill 10k rows/step with checkpoint; flip reads behind a flag; soak a release; contract (drop `name`) two releases later. Rollback anywhere before contract = flip the flag back.

## Anti-patterns
- `DROP COLUMN` in the same PR that stops using it.
- Backfilling with one `UPDATE` on a 50M-row table (lock storm).
- Testing the migration only on an empty dev DB — the pathologies (nulls, legacy encodings, orphan rows) live in real data.
- A "rollback plan" that has never been executed anywhere.

## Failure modes
- **Mixed-version fleet during rollout**: expand/contract exists precisely for this; if you're tempted to skip it, you're assuming atomic deploys you don't have.
- **Backfill races live writes**: order so the dual-write starts before the backfill, and the backfill only fills rows the new writer hasn't touched.
- **Data that violates the new constraint** (nulls where NOT NULL is coming): query for violations *before* adding the constraint; decide their fate explicitly.

## Verification
Rehearsal on restored snapshot passed with reconciled invariants; down-migration executed at least once; batch job proven resumable (kill it mid-run in rehearsal).

## Success criteria
Zero data loss, zero downtime, and at every step a written way back — or a written, signed-off acknowledgment that there isn't one.

## Exit criteria
Contract phase shipped and verified, old structure gone, notes recorded. Interim states are stable by design — pausing between phases is normal, not failure.

## Related skills
- Gated by `deployment/release-readiness`; contract changes surface in `backend/api-design`; sign-off rules from `planning/plan-before-code` (irreversibility).

## Meta
- **Why it exists**: the one domain where an agent's mistake is unrecoverable; deserves maximum explicit procedure.
- **Why separate**: release-readiness gates *operations generally*; this owns the data-specific mechanics (expand/contract, backfills, invariants).
- **Activation frequency**: low; consequence extreme.
- **Overlaps**: none requiring merge.
