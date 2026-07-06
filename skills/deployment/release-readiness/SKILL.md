---
name: release-readiness
description: Gate a deploy/release/publish on a concrete readiness check — verification evidence, rollback path, config/migration safety, and explicit human sign-off for irreversible steps. Use before deploying, publishing packages, running prod migrations, or tagging releases.
---

# Release Readiness

## Purpose
Everything before a release is reversible with `git revert`; the release itself often isn't (published versions, migrated data, cached clients). The gate exists to convert "it should be fine" into a checked list, and to guarantee the irreversible step is taken knowingly.

## Workflow
1. **Confirm the artifact is the one you verified**: clean build from the exact commit; no uncommitted local changes riding along; version bumped per the repo's scheme.
2. **Evidence check**: the change's `verification/verify-before-done` record exists for this build. A release is not the place to first-run the tests.
3. **Config & environment delta**: list every env var, secret, infra setting the release needs that prod doesn't have yet — and set them *before* the deploy, not during the outage. Secrets handled per `security/secrets-hygiene`.
4. **Migration safety** (if any): see `backend/safe-data-migration` — backward-compatible ordering, tested rollback, backup confirmed *restorable*.
5. **Rollback path written down before deploying**: the exact command/procedure to get back, and what it does NOT roll back (data written under the new schema, sent emails, published packages).
6. **Human sign-off for irreversible externals**: publishing to a registry, notifying users, prod data migration — confirm explicitly unless durably pre-authorized. State what will happen, then do it.
7. **Post-deploy verification is part of the release**: hit the health check, exercise the changed flow in prod, watch errors for the defined soak window. A deploy without post-verification is a deploy that failed silently.

## Example
Shipping the mobile API v1.4: build from tag; test evidence linked; new `RATE_LIMIT_REDIS_URL` set in prod first; migration is additive (column + backfill job, drop deferred to v1.5); rollback = redeploy v1.3 (safe because schema is additive); after deploy, exercise login + one paid flow, watch Sentry 15 min.

## Anti-patterns
- Deploying to "see if it works" — prod is not the verification environment.
- Rollback plan of "revert the commit" for a change that migrated data.
- Bundling an unrelated risky change into a routine deploy because the train was leaving.
- Declaring success at "deploy pipeline green" without exercising the app.

## Failure modes
- **Works-in-staging drift**: enumerate staging/prod differences (data scale, config, traffic) and judge which ones your change is sensitive to.
- **Partial deploy** (some instances new, some old): confirm the rollout strategy tolerates mixed versions or forces atomicity.

## Verification
Each checklist line has evidence, not intention; the rollback procedure has actually been read (or rehearsed for high-stakes releases).

## Success criteria
The release either succeeds verified, or fails and is rolled back within the plan — no improvisation.

## Exit criteria
Post-deploy verification passed and soak window clean → report. Failures route to `deployment/ci-triage` or `debugging/reproduce-first` against prod symptoms.

## Related skills
- Consumes `verification/verify-before-done`, `backend/safe-data-migration`, `security/secrets-hygiene`; failures → `deployment/ci-triage`.

## Meta
- **Why it exists**: the irreversibility boundary deserves a dedicated gate; every incident postmortem contains a skipped line from this list.
- **Why separate**: verification proves the code; readiness proves the *operation* — env, rollback, sign-off.
- **Activation frequency**: low-medium, highest stakes in the repo.
- **Overlaps**: migration content delegated to safe-data-migration to avoid duplication.
