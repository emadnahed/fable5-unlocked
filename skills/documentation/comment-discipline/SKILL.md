---
name: comment-discipline
description: Decide what deserves a code comment and write only those — constraints and non-obvious whys, never narration of the diff or the obvious. Use while writing or reviewing code with comments. Docstring/API-reference authoring belongs to docs-sync.
---

# Comment Discipline

## Purpose
Comments are the only part of the code the compiler never checks, so every comment is a maintenance liability that must earn its place. The test: a comment states something the code *cannot* say — a constraint, an external fact, a deliberate trade-off. Everything else rots.

## Rules
1. **Write a comment when the code can't carry the why**: protocol quirks ("Stripe retries webhooks; must be idempotent"), deliberate non-obvious choices ("linear scan: n<50 always, map overhead loses"), workaround provenance with a condition for removal ("remove when lib >= 4.2").
2. **Never write**: what the next line does; that you changed something ("// updated to fix bug"); reviewer-directed justification ("// this is safe because..." — if it needs saying, say it to the reviewer in the PR, or restructure the code until it's evident); commented-out code (delete it; git remembers).
3. **Match the codebase's density** (`implementation/convention-matching`). Don't sprinkle comments over a bare codebase or strip a chatty one.
4. **Prefer making the code self-stating**: a well-named extracted function beats the comment that explains the block.
5. **When you edit commented code, update the comment or delete it** — a stale comment is worse than none.

## Example
Good: `// 250ms: p99 of the payment API before its own timeout; ours must be shorter to return a clean error.`
Bad: `// set timeout to 250` — narration. Bad: `// increased timeout to fix flaky checkout` — changelog in the code.

## Anti-patterns
- Comment-per-line habit in generated code — the strongest "AI wrote this" tell.
- TODO comments as scope escape hatches (see `implementation/complete-output`).
- Docstrings that restate the signature ("@param name - the name").

## Failure modes
- **The constraint the comment states changes silently elsewhere** (the 250ms above): anchor comments to their source ("p99 per dashboard X, 2026-06") so staleness is detectable.

## Verification
Re-read each comment asking: "does this state something not derivable from the code, and will it still be true in a year?" Fail either → delete or fix.

## Success criteria
Every comment survives the two-question test; no diff-narration anywhere.

## Exit criteria
Continuous constraint while writing; comment sweep is part of the pre-finish diff re-read.

## Related skills
- Density rule from `implementation/convention-matching`; external-facing docs → `documentation/docs-sync`.

## Meta
- **Why it exists**: over-commenting is a distinctive generation failure needing an explicit counter-rule with rationale.
- **Why separate from docs-sync**: comments serve future maintainers of the code; docs serve users of the code — different audience, different rot dynamics.
- **Activation frequency**: very high (whenever writing code).
- **Overlaps**: complete-output owns TODO-as-stub; this owns TODO-as-comment-habit — boundary noted in both.
