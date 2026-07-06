---
name: security-review
description: Sweep a change or module for exploitable vulnerabilities — injection, authz gaps, unsafe deserialization, SSRF, path traversal, dependency risk. Use before merging changes that touch input handling, auth, file/network access, or when explicitly asked for a security pass. Defensive review only.
---

# Security Review

## Purpose
Functional review asks "does it work?"; security review asks "what can an adversary make it do?" These require opposite mindsets, so security gets its own pass with its own checklist rather than a bullet inside general review.

## Workflow
1. **Map the attack surface of the diff**: every place external input enters (params, headers, files, env, webhooks, DB contents used in queries) and every privileged action it can reach.
2. **Trace each input to each sink** looking for the classics:
   - SQL/NoSQL/command/template injection (string-built queries/commands)
   - Path traversal (user input in file paths), SSRF (user input in URLs fetched server-side)
   - XSS (unescaped output), unsafe deserialization, prototype pollution
   - AuthN vs AuthZ: is the *right user* checked, or just *a* user? IDOR on every object fetched by client-supplied ID.
3. **Check trust boundaries, not just code**: secrets in code/logs (`security/secrets-hygiene`), permissive CORS, missing rate limits on auth endpoints, verbose error leakage.
4. **Check dependencies** added by the diff: known CVEs, typosquats, install scripts.
5. **Report per finding**: location (file:line), a concrete attack scenario ("attacker sends X, obtains Y"), severity, and the minimal fix. A finding without an attack scenario is a style comment.

## Example
Diff adds `GET /reports/:id/download`. Findings pass: `id` used unparameterized in SQL (injection), no ownership check on the report (IDOR), filename from DB interpolated into `res.sendFile` (traversal if filename is user-influenced). Three findings, each with scenario + fix.

## Anti-patterns
- Reporting theoretical weaknesses with no reachable path as blockers — severity requires reachability.
- Security theater: flagging `Math.random()` in a non-security context while missing the string-built query.
- Fixing findings silently during review; review reports, fixing is a separate explicit step.

## Failure modes
- **Framework false-safety**: ORMs prevent injection *except* in raw/`whereRaw` escapes — grep for the escape hatches specifically.
- **Reviewing the diff only**: a safe diff can weaponize existing code (new caller passes user input to an old unsafe function). Trace one hop beyond the diff.

## Verification
For each finding, demonstrate or convincingly trace the exploit path; for each "no issues" area, name what was checked.

## Success criteria
Findings are concrete, reachable, severity-ranked, and fixable; absence-of-findings claims enumerate what was examined.

## Exit criteria
Report delivered (via `verification/evidence-based-reporting` calibration). Fixes, if requested, run as normal implementation work with re-review of changed hunks.

## Related skills
- `security/secrets-hygiene` owns credential handling; `review/code-review` owns functional defects; `review/adversarial-verification` can stress-test findings.

## Meta
- **Why it exists**: adversarial framing doesn't emerge from functional review; it must be explicitly invoked.
- **Why separate**: different mindset, checklist, and reporting format from code-review.
- **Activation frequency**: medium — input/auth-touching changes and explicit requests.
- **Overlaps**: secrets handling split into its own skill because it triggers far more often (every config/env task).
