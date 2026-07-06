---
name: reproduce-first
description: Reproduce a reported bug in a controlled, repeatable way before attempting any fix. Use whenever handed a bug report, failing behavior, or "X doesn't work." Skip only when the defect is self-evident from code inspection AND trivially verifiable after the fix.
---

# Reproduce First

## Purpose
A fix for an unreproduced bug is a guess wearing a commit message. Reproduction gives three things at once: proof the bug exists as described, a definition of "fixed," and a regression test waiting to be formalized.

## Workflow
1. **Extract the claim** from the report: exact input, expected output, observed output, environment. Missing pieces → get them from logs/code, or construct a best-guess repro and validate it shows the reported symptom.
2. **Minimize**: strip the repro to the smallest input/steps that still fail. Every element removed halves the search space for `debugging/root-cause-analysis`.
3. **Automate it** — a script, a failing test, a curl command. A repro that requires 12 manual clicks will not be re-run after the fix, which means the fix won't be verified.
4. **Confirm it fails for the reported reason** (same error message/wrong value), not incidentally (missing fixture, env drift).
5. Only then hand off to root-cause analysis. After the fix, the same artifact must pass — that's the fix's acceptance test.

## Example
"Export is broken for some users" → find one failing user in logs → reduce to: user with `null` locale → one-line failing test `exportReport({locale: null})` → now the fix has a definition.

## Anti-patterns
- Fixing from the stack trace alone, then asking the user to check — outsourcing verification.
- A repro that only fails on the reporter's machine, left uninvestigated ("works for me" is a finding to explain, not a resolution).
- Repro'ing against prod data when a synthetic case would do — risk without benefit.

## Failure modes
- **Non-deterministic bugs** (races, timing): reproduce statistically — run N times, record failure rate; a fix must move the rate to 0/N with N large enough to matter.
- **Cannot reproduce at all**: that IS the finding. Report what was tried, what evidence would help, and do not ship a speculative fix as if verified.

## Verification
The repro artifact fails before the fix and passes after — run both directions.

## Success criteria
A single command demonstrates the bug; the same command later demonstrates the fix.

## Exit criteria
Failing artifact in hand → move to `debugging/root-cause-analysis`. Don't start theorizing causes mid-reproduction.

## Related skills
- Precedes `debugging/root-cause-analysis`; repro becomes a regression test via `testing/test-writing`.
- UI bugs reproduce visually via `ui-ux/visual-verification`.

## Meta
- **Why it exists**: unverified fixes are the top source of bug-fix reopens.
- **Why separate**: reproduction and diagnosis are different activities with different exit criteria; merged, models skip straight to diagnosis.
- **Activation frequency**: high — every bug report.
- **Overlaps**: none requiring merge.
