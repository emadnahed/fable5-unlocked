---
name: secrets-hygiene
description: Handle credentials, keys, and tokens safely — never hardcoded, committed, logged, or echoed. Use whenever a task involves env vars, config files, API keys, auth setup, or when a secret is encountered in code or output. Very high trigger frequency; cheap to apply.
---

# Secrets Hygiene

## Purpose
A leaked secret is an incident, not a code smell — it survives in git history, logs, and terminal scrollback long after the file is "fixed." The rules are mechanical, which is exactly why they belong in a always-applicable skill rather than judgment.

## Rules
1. **Never write a real secret into**: source files, example files, tests, comments, commit messages, log statements, or chat output. Placeholders (`YOUR_API_KEY`, `sk-...redacted`) always.
2. **Secrets live in env vars or a secret manager**; code references `process.env.X` / config injection. `.env` files are git-ignored — verify the ignore actually matches before writing one.
3. **If you encounter an exposed secret** (in code, git history, logs): stop, report it as a finding with location, and recommend rotation — removal from the file alone does NOT fix history. Don't paste the secret back in your report; identify it by name/prefix.
4. **Don't echo secrets in commands** (`curl -H "Authorization: $TOKEN"` is fine; interpolating the literal is not). Beware commands that log their own arguments.
5. **New config surface ships with**: `.env.example` with placeholder values, README note on required vars, and startup validation that fails loudly when one is missing.
6. **Scope minimally**: request/create tokens with the narrowest permissions and shortest lifetime the task allows.

## Example
Adding a Stripe integration: key read from `process.env.STRIPE_SECRET_KEY`, `.env` confirmed git-ignored, `.env.example` gains `STRIPE_SECRET_KEY=sk_test_replace_me`, startup asserts presence, and the test suite uses Stripe's documented test keys — the real key never appears in any file or output.

## Anti-patterns
- "Temporary" hardcoding with intent to fix later — git remembers.
- Logging full request/response objects (auth headers ride along).
- Committing `.env` because `.gitignore` had `env/` instead of `.env`.
- Reporting a found secret by pasting it into the summary.

## Failure modes
- **Secret already committed**: the fix is rotation + history is treated as compromised; `git rm` is cosmetic. Say this explicitly.
- **CI needs the secret**: use the CI's secret store, never a committed encrypted-ish workaround you invented.

## Verification
`grep` the diff for high-entropy strings and known prefixes (`sk-`, `AKIA`, `ghp_`, `xox`, `-----BEGIN`); confirm `.env` patterns are effective with `git check-ignore`.

## Success criteria
No secret material in the diff, history additions, logs, or the conversation; every required secret documented via placeholder.

## Exit criteria
Applies continuously; the diff-grep is the exit gate per task.

## Related skills
- Findings report through `verification/evidence-based-reporting`; part of `security/security-review`'s checklist and `deployment/release-readiness`.

## Meta
- **Why it exists**: highest-severity mechanical error class; zero-judgment rules deserve zero-judgment enforcement.
- **Why separate from security-review**: triggers ~10x more often (every config task) and needs none of the review machinery.
- **Activation frequency**: very high.
- **Overlaps**: none requiring merge.
