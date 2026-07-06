---
name: verify-before-done
description: Prove a change actually works by exercising the affected behavior end-to-end before declaring it done — run the code, not just the typechecker. Use before completing any task that changes runtime behavior. Docs-only or comment-only changes are exempt.
---

# Verify Before Done

## Purpose
"It compiles" and "the diff looks right" are predictions, not evidence. The gap between plausible code and working code is where autonomous agents lose trust. Verification converts "should work" into "observed working."

## Workflow
1. **Choose the strongest available check for the change**, in descending preference:
   - Drive the real flow (run the app/endpoint/script with realistic input and observe output).
   - Run the specific tests covering the change, then the wider suite.
   - Typecheck/lint/build — necessary, never sufficient alone.
2. **Verify the failure path too** if you touched one: feed the bad input, observe the intended error.
3. **Verify the negative space**: what should NOT have changed — run neighboring tests, hit an untouched endpoint, confirm no new warnings.
4. **For UI changes, verification is visual** — render and look (`ui-ux/visual-verification`); DOM assertions alone miss layout breakage.
5. **Record what you ran and what you saw** (command + salient output) for the final report.

## Example
Changed a date-parsing utility: run its unit tests, then invoke the one API endpoint that consumes it with a DST-boundary date and confirm the response — not just `tsc --noEmit`.

## Anti-patterns
- Declaring done from a green typecheck on behaviorally-changed code.
- Verifying with the same mock that encodes the bug.
- Writing a new test that mirrors the implementation (tautological pass) instead of asserting the requirement.
- Skipping verification because the environment is annoying to start — starting it IS the task.

## Failure modes
- **Can't run the flow** (no env, no creds): downgrade honestly — report exactly which level of verification was achieved and what remains unverified. Never imply stronger evidence than you have.
- **Verification passes but for the wrong reason** (cached build, stale server): restart/clean when results look suspiciously unaffected by your change — a change that can't fail verification wasn't verified.

## Verification (of this skill's own output)
The final report contains at least one observed behavior (not inferred) per requirement changed.

## Success criteria
Every "done" claim maps to an observation; every unverified aspect is labeled as such.

## Exit criteria
Strongest-available check passed and recorded → report via `verification/evidence-based-reporting`.

## Related skills
- Enforces `implementation/complete-output`; consumes tests from `testing/test-writing`; UI branch → `ui-ux/visual-verification`; reporting → `verification/evidence-based-reporting`.

## Meta
- **Why it exists**: unverified completion claims are the single largest trust-destroyer for agentic coding.
- **Why separate**: it's the check-side gate every workflow funnels through; one canonical owner prevents each skill re-specifying verification.
- **Activation frequency**: very high — end of nearly every task.
- **Overlaps**: `evidence-based-reporting` (adjacent, not duplicate: this produces evidence, that governs stating it).
