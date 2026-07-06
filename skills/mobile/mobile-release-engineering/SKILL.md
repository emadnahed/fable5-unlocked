---
name: mobile-release-engineering
description: Ship React Native apps to the stores like a veteran — signing and build pipelines (EAS/Fastlane), versioning, phased rollouts, OTA updates and their store-policy limits, crash monitoring, and the review-rejection playbook. Use when preparing store submissions, setting up release pipelines, or managing updates to a live app. Generic deploy gating lives in deployment/release-readiness.
---

# Mobile Release Engineering

## Purpose
Mobile releases are unlike web deploys in three brutal ways: you can't roll back (users keep old binaries for months), a human reviewer stands between you and shipping, and a bad release burns ratings you never fully recover. Veteran release engineering is designing around those three facts, not fighting them.

## Workflow
1. **Automate the build path on day one**: EAS Build (Expo or bare) or Fastlane — reproducible signed builds from CI, never from someone's laptop. Signing material (keystores, certs, provisioning profiles, ASC API keys) lives in the pipeline's secret store (`security/secrets-hygiene`); losing an Android upload key or letting certs expire are self-inflicted outages — document recovery paths.
2. **Version with intent**: user-facing semver + always-incrementing build numbers, automated in the pipeline (manual bumping is the #1 "binary rejected: duplicate build number" cause). Maintain a release branch/tag discipline so any shipped build maps to an exact commit.
3. **Respect the no-rollback reality in code**: every API change assumes months-old clients still call it (server-side tolerance per `backend/api-design`); feature flags / remote config for anything risky so a bad feature can be disabled *without* a release; kill-switch + forced-update mechanism built before you need it (minimum-supported-version check on launch, gentle then hard).
4. **OTA updates (expo-updates/CodePush-class) — powerful, bounded**: JS/asset-only fixes ship in hours, not review cycles — but store policy limits them to bug fixes and content within the app's approved purpose (no sneaking features past review); native changes always need a binary. Treat OTA channels like deploy environments (staging → production), with the same gating as any release, and remember an OTA can brick startup — test the update path itself, keep the rollback-to-embedded story verified.
5. **Roll out in phases, watching the only metrics that matter**: internal → TestFlight/internal testing → staged rollout (Play percentage rollout; iOS phased release). Gates between stages = crash-free-sessions rate (Sentry/Crashlytics, ≥99.5%-class bar) and vitals (ANR rate — a Play ranking factor). Halt criteria written *before* the rollout starts; halting at 5% is a save, at 100% it's an incident.
6. **Crash monitoring wired before launch, triaged after**: symbolicated (dSYMs/ProGuard mappings uploaded per build — a pipeline step, not a memory), release-tagged, alerting on new-crash-signature spikes. The first 48 hours of a rollout are an active watch, not a fire-and-forget (`deployment/release-readiness` soak discipline, mobile-flavored).
7. **The review playbook**: submission checklist per store (privacy labels / data safety, screenshots, age ratings, demo account for reviewers, purpose strings for every permission); common rejection classes pre-checked (broken demo login, permission without purpose string, mentioning other platforms, IAP bypass). On rejection: read the exact guideline cited, fix or appeal factually, resubmit — arguing tone with reviewers costs days. Budget review latency into every launch date.
8. **Release cadence as policy**: a regular train (e.g. biweekly) with OTA between trains beats heroic irregular releases — it amortizes review risk, keeps diffs small, and pairs with the ASO freshness rhythm (`marketing/app-store-optimization`).

## Example
Comedy app v1.2: EAS builds from CI on the release tag; build numbers auto-incremented; new drill feature behind a remote flag; submitted with demo account + updated privacy labels; Play staged rollout 10% → crash-free 99.7% for 48h → 50% → 100%; iOS phased release in parallel; a text-overflow bug found at 50% fixed via OTA the same day (JS-only); dSYMs uploaded by pipeline; the one rejection (missing microphone purpose string) fixed and resubmitted within hours because the checklist caught everything else.

## Anti-patterns
- Building releases on a laptop with signing files in a folder called `keys-final-2`.
- Shipping a schema/API change that strands six-month-old clients because "everyone updates."
- Using OTA to ship a feature review would have questioned — the account-level penalty dwarfs the review wait.
- 100% rollout on day one because the deadline said so; the deadline doesn't answer the 1-star reviews.
- Crash reports unsymbolicated ("it crashes in `a.b.c`") because mapping upload was manual and forgotten.
- Discovering the forced-update mechanism doesn't exist the day a critical security fix must reach everyone.

## Failure modes
- **Bad build at 100% and no rollback exists**: this is why flags, OTA, staged gates, and server-side tolerance are all *pre-built* — the recovery toolkit can't be built during the incident. Immediate moves: halt rollout, disable via flag, OTA if JS-reachable, expedited review request if not.
- **Store account/policy surprises** (expiring agreements, new privacy requirements per SDK): a quarterly compliance sweep is cheaper than a delisted app.
- **OTA update loop bricking startup**: always verify the embedded-fallback path and keep OTA rollout percentage-gated too.

## Verification
Pipeline produces a signed installable build from a clean checkout; staged-rollout gates and halt criteria written down; crash reporting symbolicated on a test crash; OTA staging channel round-trip tested including rollback; store checklists green before submit.

## Success criteria
Releases are boring: predictable cadence, crash-free rate stable across versions, rejections rare and same-day-fixable, and every incident answerable by a pre-built lever (flag, OTA, halt) rather than a panic binary.

## Exit criteria
Pipeline + playbooks established and one full release cycle executed through them. Store *listing* optimization is `marketing/app-store-optimization`; generic gate philosophy is `deployment/release-readiness` (this skill is its mobile execution arm).

## Related skills
- `deployment/release-readiness` (gate philosophy), `marketing/app-store-optimization` (listing, cadence-as-visibility), `security/secrets-hygiene` (signing material), `backend/api-design` (old-client tolerance), `mobile/mobile-performance` (vitals feeding rollout gates), `automation/lightweight-automation` (pipeline chores).

## Meta
- **Why it exists**: the no-rollback + human-review + ratings-permanence triangle makes mobile shipping a distinct engineering discipline veterans carry as scar tissue.
- **Why separate**: release-readiness gates any deploy; this owns the mobile-specific machinery (signing, OTA, staged rollouts, review playbook).
- **Activation frequency**: medium — every release cycle of a live app.
- **Overlaps**: cadence guidance shared with ASO by reference; soak/watch discipline inherited from release-readiness.
