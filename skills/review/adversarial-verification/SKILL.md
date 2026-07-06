---
name: adversarial-verification
description: Stress-test a claim, finding, or design by actively trying to refute it before accepting it. Use on high-stakes review findings, root-cause conclusions, architecture decisions, and research claims — anywhere a confident-but-wrong output is expensive. Too heavy for routine low-stakes checks.
---

# Adversarial Verification

## Purpose
Confirmation is cheap: evidence *consistent with* a claim accumulates easily even when the claim is false. The only test that separates true from plausible is a genuine refutation attempt. This skill institutionalizes the skeptic.

## Workflow
1. **State the claim falsifiably**: "the bug is caused by X" → "if X is the cause, then removing X removes the symptom, and X is present in all failing cases and absent in passing ones."
2. **Assign the refuter role explicitly** — a fresh pass (or fresh subagent via `orchestration/subagent-delegation`) whose *goal is to kill the claim*, with instructions to default toward refuted-if-uncertain. The author defending their own claim is not adversarial.
3. **Attack the strongest points, not the weakest phrasing**: look for alternative explanations that fit the same evidence, counterexamples at boundaries, and unstated assumptions the claim needs.
4. **For multiple independent verdicts** (panel mode): use diverse lenses (correctness / reproducibility / alternative-cause) rather than N identical skeptics — diversity catches what redundancy can't.
5. **Adjudicate**: claim survives only if the refutation attempts failed *for articulable reasons*. "Nobody found a problem in 30 seconds" is not survival.
6. Downgrade or discard killed claims *visibly* — record what killed them so the pattern isn't re-proposed.

## Example
Review finding: "this cache is never invalidated on user update." Refuter: greps all writers to the user table, finds an event-bus invalidation in a subscriber file outside the diff → finding killed, with citation. The report ships without it, one false alarm cheaper.

## Anti-patterns
- Soft-adversarial: asking "double-check this" without inverting the goal — verifiers rubber-stamp when not told to refute.
- Refuting the wording instead of the substance, then declaring survival.
- Applying panel-of-five machinery to a lint warning — cost must track stakes.

## Failure modes
- **Shared blind spot**: refuter uses the same evidence/method as the author and inherits the error. Force a different method (run the code vs read the code).
- **Refutation theater under time pressure**: if every claim survives, your refuters aren't trying — expect a real kill rate.

## Verification
Each surviving claim has a record of what refutation was attempted and why it failed.

## Success criteria
Materially lower false-positive rate in whatever the claims feed (reviews, RCA, research).

## Exit criteria
Verdicts rendered → surviving claims proceed to reporting; killed claims logged. One round; a second round only if the first produced contradictory verdicts.

## Related skills
- Consumes findings from `review/code-review`, `security/security-review`, conclusions from `debugging/root-cause-analysis`.
- Panel execution via `orchestration/parallel-fanout`.

## Meta
- **Why it exists**: the verify-by-refutation pattern is the highest-leverage quality mechanism in multi-agent workflows and is never applied spontaneously.
- **Why separate**: it's a meta-skill applied to other skills' outputs; embedding it in each producer would duplicate the machinery.
- **Activation frequency**: medium — high-stakes outputs only.
- **Overlaps**: none; it is the canonical owner of claim-validation.
