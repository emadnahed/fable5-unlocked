---
name: code-review
description: Review a diff or PR for real defects — correctness bugs, broken edge cases, contract violations — with findings ranked by severity and confidence. Use when asked to review code, before merging significant changes, or as a self-review pass on your own diff. Style nits are out of scope unless requested.
---

# Code Review

## Purpose
Review time is scarce; a review that surfaces 20 nits and misses the off-by-one wastes it. This skill optimizes for *finding the bug that would have shipped* — high-precision findings over volume.

## Workflow
1. **Understand intent first**: read the PR description/task, then the diff. A review without knowing what the change *should* do can only check style.
2. **Read the diff in dependency order** (types → logic → callers → tests), not file-alphabetical.
3. **Hunt in the known-hot zones**:
   - Boundaries: off-by-one, empty/null/max inputs, unicode, timezone/DST
   - State: mutation shared across calls, stale caches, async races, missing awaits
   - Contracts: does the change break an implicit promise to existing callers? Check call sites *outside* the diff.
   - Errors: swallowed exceptions, catch-and-continue, error paths that leave partial state
   - Resources: unclosed handles, unbounded growth, N+1 queries
4. **For each candidate finding, construct the failure scenario**: concrete input/state → wrong outcome. No scenario constructible → downgrade to a question or drop it.
5. **Check the tests reviewed with the code**: do they cover the new behavior's boundaries, or only its happy path?
6. **Rank findings by severity, filter by confidence.** Report at most the findings you'd stake a claim on; a firehose of maybes trains the author to ignore you.

## Example
Diff adds pagination. Findings: `offset` computed as `page * size` but API is 1-indexed (every page skips `size` rows — scenario: page 1 returns rows 11–20); missing test for the final partial page. Not reported: variable naming preferences.

## Anti-patterns
- Reporting what the code does (narration) instead of what's wrong with it.
- Style feedback delivered as if it were a defect — severity inflation destroys signal.
- Approving because the diff is long ("looked fine") — length demands sampling strategy, not surrender: prioritize the hot zones.
- Reviewing your own code with author-eyes; re-read as the person who has to debug it at 3am.

## Failure modes
- **Plausible-but-wrong findings** (the code handles it two lines down): verify each finding against the full file, not the hunk. High-stakes reviews: pass findings through `review/adversarial-verification`.
- **Diff-blindness**: the bug is in unchanged code the diff newly exercises. Trace one hop out.

## Verification
Every reported finding has file:line + concrete failure scenario; every dropped hunk was consciously triaged.

## Success criteria
Findings that survive author scrutiny; zero "actually that's handled" replies.

## Exit criteria
Findings reported (calibrated per `verification/evidence-based-reporting`). Fixing is separate, explicitly-requested work.

## Related skills
- Security-specific pass → `security/security-review`. Finding validation → `review/adversarial-verification`. Test adequacy detail → `testing/test-writing` criteria.

## Meta
- **Why it exists**: review is a distinct workflow with its own quality bar (precision) that generation skills don't teach.
- **Why separate**: security review needs adversarial framing; functional review needs contract framing — merging dilutes both checklists.
- **Activation frequency**: high.
- **Overlaps**: hot-zone list intersects `testing/test-writing` boundary list intentionally (generation-side vs review-side of the same knowledge).
