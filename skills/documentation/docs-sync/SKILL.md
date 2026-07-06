---
name: docs-sync
description: Keep user-facing documentation (README, setup guides, API refs, CLAUDE.md, changelogs) accurate when behavior changes, and write new docs that stay maintainable. Use when a change alters commands, config, APIs, or setup steps, or when explicitly asked to document something.
---

# Docs Sync

## Purpose
Docs don't fail loudly — they silently teach the next person the old behavior. The discipline is a *coupling rule*: any diff that changes observable behavior carries the doc delta with it, in the same unit of work, because "later" means never.

## Workflow
1. **After any behavior-changing diff, sweep for stale references**: grep docs for the command/flag/endpoint/env-var you changed. README, `docs/`, `CLAUDE.md`, `.env.example`, code samples in comments, CI docs.
2. **Update by the same minimal-diff rule as code**: fix what your change made false; don't rewrite the whole README as a side quest (note broader rot to the user instead).
3. **When writing new docs, order by reader task, not by code structure**: what they're trying to do → the shortest working path → then reference detail. Lead with a copy-pasteable working example.
4. **Every code sample in docs must be executed once** before committing it — untested examples are the primary source of doc distrust.
5. **State versions and dates on anything that will rot** ("as of v2.3"); prefer linking to the single source of truth over duplicating it.
6. **CLAUDE.md is docs for agents**: keep it to durable, non-derivable facts (commands, conventions, gotchas) — not narration of past work.

## Example
You rename `--output` to `--dest` in the CLI: same PR updates README usage block, the two tutorials that mention it, `.env.example`'s comment, and adds one line to the changelog. Grep `\-\-output` across docs proves closure.

## Anti-patterns
- Writing documentation from the code's current behavior when the behavior is a bug — docs launder defects into contracts.
- Aspirational docs ("will support X") indistinguishable from current truth.
- Three docs explaining the same setup slightly differently; consolidate to one and link.

## Failure modes
- **Docs in places you didn't grep**: wikis, package registry READMEs, IDE snippets. Ask/note when the repo isn't the only doc home.
- **Generated docs edited by hand**: find the generator first (`grep` for "auto-generated" headers) or your edit dies on next build.

## Verification
Grep for the old term returns only historical files (changelogs); every new code sample was run; a newcomer could follow the changed path successfully.

## Success criteria
No document contradicts current behavior in the change's blast radius.

## Exit criteria
Sweep done and deltas shipped with the change. Full-doc overhauls are separate explicit tasks.

## Related skills
- Triggered by `implementation/minimal-diff` completions; sample-testing is `verification/verify-before-done` applied to docs; in-code comments → `documentation/comment-discipline`.

## Meta
- **Why it exists**: doc drift is the default outcome without an explicit coupling rule.
- **Why separate**: audience (users of the system) and trigger (behavior deltas) differ from comment-discipline (maintainers, while-writing).
- **Activation frequency**: medium-high.
- **Overlaps**: none requiring merge.
