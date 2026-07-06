---
name: codebase-mapping
description: Build an accurate mental model of an unfamiliar codebase or subsystem before changing it. Use when starting work in a repo/module you haven't touched, when a task spans multiple subsystems, or when you can't yet name the files a change will touch. Not for repos you already know or single-file edits.
---

# Codebase Mapping

## Purpose
Changes made without a structural model produce plausible-but-wrong code: duplicated helpers, violated layering, missed call sites. This skill front-loads a cheap, targeted survey so every later edit lands in the right place.

## Workflow
1. **Entry points first.** Find how the system starts: `main`, route registration, app config, build scripts. Read `README`, `CLAUDE.md`, and top-level config before any source file.
2. **Follow one representative flow end-to-end** (e.g. one HTTP request, one screen render) rather than reading files alphabetically. Trace: entry → routing → business logic → persistence.
3. **Map by search, not by reading.** Use glob/grep for naming conventions (`*Service`, `*Controller`, `use*`), then read only the 3–5 files that anchor the pattern.
4. **Record the model** as a short list: layers, where each concern lives, the idioms in use (error handling style, DI pattern, test layout).
5. **Locate the blast radius** of the intended change: call sites, tests, config that references the code.

## Example
Task: "add rate limiting to the API." Mapping pass: find server bootstrap → note middleware chain in `app.ts` → grep `middleware` for existing patterns → find one existing middleware + its test → now you know where the limiter goes, what style it uses, and where its test lives. ~6 file reads total.

## Anti-patterns
- Reading whole directories top-to-bottom; you drown context before understanding structure.
- Trusting stale docs over code — verify one claim from any doc against the source before relying on it.
- Skipping the map because the task "looks small," then discovering an existing helper after re-implementing it.

## Failure modes
- **Model built from tests only**: tests can encode legacy behavior; confirm against production code paths.
- **Monorepo confusion**: same-named packages in different workspaces. Anchor every finding to an absolute path.

## Verification
State the model back explicitly ("requests flow A → B → C; errors are handled by X") and check that at least one grep confirms each claim. If a claim can't be grounded in a specific file:line, re-investigate.

## Success criteria
You can name the exact files a change will touch and the convention each new artifact must follow, before writing code.

## Exit criteria
Stop mapping once the blast radius is known. Further exploration is procrastination — hand off to [planning/task-decomposition] or start implementing.

## Related skills
- Feeds `planning/task-decomposition` and `architecture/system-design`.
- For fan-out searches too broad for one context, delegate via `orchestration/subagent-delegation`.

## Meta
- **Why it exists**: most incorrect AI-generated changes stem from acting before locating conventions and call sites.
- **Why separate**: `system-design` decides *new* structure; this skill discovers *existing* structure. Different inputs, different outputs.
- **Activation frequency**: very high — near-every task in an unfamiliar repo.
- **Overlaps**: `unknowns/discovery-spike` (that one targets external/unfamiliar tech, this one targets the local repo). No merge recommended.
