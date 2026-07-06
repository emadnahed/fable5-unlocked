# Roadmap — gaps and future skills

> v1.2 added: `animation/` (RN + web, 2D + 3D), `mobile/` (veteran RN: architecture, performance, offline-first, release engineering), the isolated `comedy/` domain pack (6 skills for the comedy-teaching product), and `creativity/niche-experience-design` (domain → interface conviction pipeline). Now 55 skills / 22 categories. Follow-on candidates: `mobile/native-modules-authoring` (writing TurboModules), `mobile/push-and-engagement`, `comedy/improv-and-crowd-work`, `animation/lottie-asset-pipeline`.
>
> v1.1 added a growth/creative layer (marketing×3, automation×1, creativity×1, ui-ux/elite-visual-craft), bringing the repo to 40 skills. "Deliberate app updates for visibility" was merged into app-store-optimization's cadence section rather than split out. Candidate follow-ons for this layer: `marketing/landing-page-conversion`, `marketing/email-lifecycle`, `marketing/analytics-attribution` (measuring which channel actually drives installs — currently smeared across the three marketing skills).

Skills deliberately not built in v1, ranked by expected value. Each entry names the category it would join, why it's missing, and what currently covers the gap (imperfectly).

## High priority

1. **`productivity/effort-calibration`** — matching depth of work to the stakes and the user's ask (quick answer vs exhaustive audit). Community Fable-derived skill sets treat this as a first-class behavior; here it's smeared across plan-before-code and adversarial-verification's "cost tracks stakes" notes. Extracting it needs care to avoid overlapping every skill's exit criteria.
2. **`orchestration/autonomous-continuation`** — long-horizon self-pacing: when to keep going without asking, retry-after-error policy, ending turns only when blocked. Public demos show this is central to Fable-class behavior; currently only implied by plan-before-code's "don't ask permission" rules. Blocked on: mostly harness-level behavior; a skill can only encode the judgment layer.
3. **`implementation/refactoring`** — the explicit counterpart that activates when minimal-diff suspends: seams, strangler-fig, behavior-preserving transformation with characterization tests. Currently the largest true workflow gap.
4. **`testing/characterization-testing`** — pinning legacy behavior before change. Referenced conceptually by refactoring and migration work; no owner yet.

## Medium priority

5. **`debugging/performance-profiling`** — measure-first performance work (profiles before optimization, benchmark discipline). RCA covers correctness only.
6. **`backend/observability`** — logging/metrics/tracing as part of building, error-budget thinking. Release-readiness's soak window implies it but nothing owns it.
7. **`security/dependency-hygiene`** — supply-chain evaluation beyond the review-time CVE check: choosing, pinning, and updating dependencies.
8. **`orchestration/repo-generation`** — multi-file scaffolding of whole projects (the "repository generation" behavior): template choice, incremental verification during generation. complete-output covers the honesty side only.
9. **`documentation/adr-writing`** — architecture decision records; system-design's "name the trade-off" is the seed.

## Lower priority / speculative

10. **`productivity/git-discipline`** — commit shaping, branch hygiene, PR narratives. Partially harness-owned; unclear how much a skill adds.
11. **`ui-ux/motion-design`** — animation with intent; design-intent's kill-list touches it.
12. **`backend/queue-and-job-design`** — idempotent consumers, retry/backoff, DLQs; api-design's idempotency rule is the seed.
13. **`unknowns/estimation`** — sizing work honestly under uncertainty.

## Known unfillable gaps

- **Model-internal behaviors** (reasoning-effort selection, tool-call batching policy, context-compaction handling) are harness/model features, not skill-expressible — no public information changes this.
- **Exact Fable 5 activation heuristics** for its internal skill-equivalents are not public; descriptions here are engineered from observable behavior and documented best practice, and will drift from the original. Treat activation precision as an ongoing tuning task: when the wrong skill fires, tighten its description's "not for" clause first.

## Maintenance rules

- New skill proposals must name: the workflow it owns, the neighboring skill that currently half-covers it, and why extraction beats extension.
- Any PR that adds an instruction appearing in two skills must instead add a cross-reference to the canonical owner.
- Re-audit for merges when any category exceeds ~4 skills.
