---
name: ci-triage
description: Diagnose CI/CD pipeline failures — distinguish real regressions from environment drift, flake, and infra issues, and fix the right layer. Use when a pipeline is red, especially "passes locally, fails in CI." Local-only test failures belong to test-failure-triage.
---

# CI Triage

## Purpose
CI failures carry an extra suspect list local failures don't: the environment itself (caches, runners, versions, parallelism, network). Triage means identifying *which layer* failed — code, test, or pipeline — because fixing the wrong layer (retrying a real regression; "fixing" code to appease a broken cache) both end badly.

## Workflow
1. **Read the actual log, first failure first** — not the summary badge. Note the failing step, exact error, and whether the failure is in *your* code, a *test*, or the *pipeline machinery* (checkout, install, cache, artifact upload).
2. **Establish differential vs local**: same commit, same command locally? If it passes locally, enumerate the differences and test them one at a time:
   - Versions (node/python/tool) — pin check: does CI resolve the same lockfile?
   - Clean state — CI starts cold; locally, build cache/`node_modules`/DB state may be hiding a missing dependency or ordering assumption. Repro with a clean clone.
   - Parallelism & isolation — CI shards or parallel jobs sharing a port/DB/fixture.
   - Time/locale/timezone — CI runs UTC; date tests break at midnight boundaries.
   - Resources — memory/CPU limits causing timeouts that look like logic failures.
3. **Check history before blaming the diff**: did this job fail on main recently? A pre-existing red or known flake is not your regression — cite the run.
4. **Flake protocol**: passes on retry ≠ resolved. Record it; if it's in your blast radius, root-cause (usually a race or shared state); if not, report it as repo debt. Never install retry-until-green as the fix for a deterministic failure.
5. **Fix at the failing layer**: code regression → `debugging/root-cause-analysis`; test wrongness → `testing/test-failure-triage`; pipeline (stale cache, runner image, secret expiry) → pipeline config, with the cause named in the commit.
6. **Verify by rerunning the pipeline** on the fix — local green does not close a CI failure.

## Example
CI-only failure in a date test at 00:30 UTC: differential points to timezone; local run with `TZ=UTC` reproduces → test was asserting local-midnight behavior → fix the test's clock injection, note the flake window it caused for others.

## Anti-patterns
- Hammering re-run until green and merging — the failure now ships probabilistically.
- Bumping timeouts as a reflex; timeouts are symptoms with causes.
- Clearing caches as a ritual without confirming cache-staleness was the mechanism.
- Editing code you believe is correct to satisfy a CI difference you haven't identified.

## Failure modes
- **Two differences interact** (clean state AND parallelism): change one variable per experiment or the differential tells you nothing.
- **Secrets/permissions differ per branch** (fork PRs get no secrets): recognize the pattern before debugging "auth failures" in code.

## Verification
The named cause predicts both the failure and the fix: pipeline green on rerun, AND you can say why it failed *there* and not locally.

## Success criteria
Green pipeline with the mechanism identified — not merely a green retry.

## Exit criteria
Cause fixed at its layer and pipeline verified → done. Recurring flake patterns worth remembering → `productivity/memory-capture`.

## Related skills
- Specializes `debugging/root-cause-analysis` for pipeline environments; shares the no-gaming rules of `testing/test-failure-triage`; gate context from `deployment/release-readiness`.

## Meta
- **Why it exists**: env-differential debugging is a distinct playbook models replace with retry-and-pray.
- **Why separate**: the suspect list (drift, parallelism, cold state) doesn't exist in local triage.
- **Activation frequency**: medium.
- **Overlaps**: boundary with test-failure-triage = "does it fail locally?"
