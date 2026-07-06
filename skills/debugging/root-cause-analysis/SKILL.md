---
name: root-cause-analysis
description: Locate the actual cause of a reproduced defect via hypothesis-driven investigation, instead of patching symptoms. Use after a bug is reproduced, when a fix attempt didn't work, or when the same class of bug keeps recurring. Requires a reproduction (see reproduce-first).
---

# Root Cause Analysis

## Purpose
Symptom patches multiply: guard the null here, and it resurfaces in the next caller. Finding *where the invalid state is born* — not where it crashes — produces one fix instead of a whack-a-mole series.

## Workflow
1. **State the anomaly precisely**: expected X, observed Y, delta Z. Vague anomaly → vague search.
2. **Form ranked hypotheses** (2–3 max) that would each fully explain the observation. A hypothesis that explains only part of the evidence is wrong or incomplete.
3. **Design the cheapest discriminating probe** per hypothesis — a log line, a debugger breakpoint, a bisect, an isolated unit call. One probe should kill at least one hypothesis.
4. **Trace backward from the failure point** to where the bad value/state originated. The fix belongs at the origin or at the earliest validated boundary — not at the crash site.
5. **Explain the whole story before fixing**: why it fails, why it only fails in this case, why it didn't fail before (what changed — use `git log`/bisect when "it used to work").
6. Fix at the identified origin; keep it `implementation/minimal-diff`-shaped.

## Example
API 500s on some dates → hypothesis A: timezone parsing; B: DB constraint. Probe: log the parsed date at the boundary → A confirmed (off-by-one on DST). Origin: parsing with local TZ in one code path. Fix there — not a try/catch at the handler.

## Anti-patterns
- Shotgun debugging: changing several things at once, then not knowing which mattered.
- Accepting "flaky" as a cause. Flakiness has mechanisms (races, ordering, shared state); name one.
- Stopping at the first plausible cause without confirming it reproduces the exact observed behavior.

## Failure modes
- **Two bugs masking each other** — fixing one changes the symptom instead of clearing it. Re-run the full repro after each candidate fix, not just the probe.
- **Cause in a dependency**: still trace it to the exact dependency behavior and pin/patch/document — "library weirdness" is not a root cause.

## Verification
The causal story predicts: repro fails before fix, passes after, AND you can articulate what other inputs were at risk (and check one).

## Success criteria
One-sentence causal chain from origin to symptom, fix applied at the origin, repro green.

## Exit criteria
Cause confirmed by probe → fix → hand to `verification/verify-before-done`. If 3 hypothesis rounds fail, escalate: widen evidence (bisect, more instrumentation) rather than iterating blind guesses.

## Related skills
- Requires `debugging/reproduce-first`. Fix constrained by `implementation/minimal-diff`. Regression test via `testing/test-writing`.

## Meta
- **Why it exists**: cause-vs-symptom discrimination is the core debugging judgment and degrades first under pressure.
- **Why separate**: reproduction (establishing truth) and diagnosis (explaining it) have different tools and exits.
- **Activation frequency**: high.
- **Overlaps**: `deployment/ci-triage` specializes this for CI environments; kept separate because CI adds env-drift causes that local RCA lacks.
