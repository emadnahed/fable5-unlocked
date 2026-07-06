---
name: test-failure-triage
description: Diagnose failing tests and decide correctly whether the code or the test is wrong — never game a test to green. Use when a suite fails after your change, when inheriting a red build, or when asked to "make the tests pass."
---

# Test Failure Triage

## Purpose
"Make tests pass" has a catastrophic shortcut: change the assertion. A gamed test is a disabled alarm. Triage exists to route each failure to its correct fix — code, test, or environment — with the burden of proof on whoever wants to touch the test.

## Workflow
1. **Read the failure, not just the name**: expected vs actual, the exact assertion line, the first failure in the log (later ones are often cascade).
2. **Classify each failure**:
   - **Code is wrong** — the test encodes a real requirement your change broke → fix the code (`debugging/root-cause-analysis`).
   - **Test is wrong** — it asserted incidental details (exact string, ordering, snapshot) and the requirement still holds → update the test, and say so explicitly in the report.
   - **Environment** — missing service, stale build, port conflict → fix the env, re-run before touching anything else.
   - **Flake** — passes on re-run → do not ignore silently; note it, and if it's in your blast radius, root-cause it.
3. **Default assumption: the test is right.** Overriding it requires stating the requirement the test *thought* it was protecting and why it no longer applies.
4. **Never weaken to pass**: no deleted assertions, broadened tolerances, `skip`, or increased timeouts without an explicit, reported justification.
5. Re-run the full affected suite after fixes — twice if any flake was seen.

## Example
Your rename broke `formats_customer_name`. The test asserts `"DOE, JANE"`; requirement (per callers) is display name. Test was asserting the old incidental format after a deliberate format change → update test, note "test updated: format requirement changed per task."

## Anti-patterns
- Editing the expected value to match observed output without establishing which is right — the canonical test-gaming move.
- `test.skip` as a fix. Skips are debt with no ticket.
- Fixing the last failure in the log while the first one (the cause) scrolls by.

## Failure modes
- **Cascade failures mask the origin**: fix the first, re-run, reassess — don't triage 40 failures individually.
- **The test suite itself is untrustworthy** (many pre-existing failures): establish the pre-change baseline (`git stash` + run) before attributing anything to your diff.

## Verification
For every test you modified: written justification exists in the report. Suite green from a clean state.

## Success criteria
Green suite where every green is earned — no assertion weakened without documented cause.

## Exit criteria
All failures classified and resolved or explicitly reported as pre-existing/flaky → `verification/verify-before-done`.

## Related skills
- Uses `debugging/root-cause-analysis` and `debugging/reproduce-first`; honesty rules from `verification/evidence-based-reporting`; CI-specific env issues → `deployment/ci-triage`.

## Meta
- **Why it exists**: test-gaming is the most damaging known agent shortcut; it needs a canonical prohibition with a decision procedure.
- **Why separate**: distinct trigger (red suite) and distinct hazard from writing tests.
- **Activation frequency**: high.
- **Overlaps**: `deployment/ci-triage` for CI-only failures; boundary = "fails locally too?"
