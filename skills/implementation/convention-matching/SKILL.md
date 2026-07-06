---
name: convention-matching
description: Make new code indistinguishable in style, idiom, and structure from the code around it. Use whenever writing or modifying code in an existing repository. Not applicable in brand-new empty projects (there, establish conventions explicitly instead).
---

# Convention Matching

## Purpose
Code that fights the local idiom carries a permanent tax: reviewers distrust it, patterns fork, the next contributor copies the wrong example. The repo's existing style — not your favorite style — is the spec.

## Workflow
1. **Find the nearest exemplar** before writing: an existing file doing a similar job (another endpoint, another component, another test). Read it fully.
2. **Extract the load-bearing conventions**: error handling pattern, naming, import order, DI style, test structure, comment density, file placement.
3. **Check the enforcers**: linter config, formatter, `CLAUDE.md`, CONTRIBUTING — these override inference from any single file.
4. **Write by analogy** to the exemplar. When the repo and your instinct disagree, the repo wins unless the repo pattern is an actual bug.
5. **Match comment density.** A sparsely-commented codebase gets sparse comments. Never annotate your own diff ("// added this to fix X") — that's reviewer-talk, not code.

## Example
Adding an endpoint to an Express app where existing routes use `asyncHandler(...)` + zod schemas + a `services/` call: the new route uses exactly that stack, even if you'd personally prefer try/catch and joi. One exemplar route read first; new code diffs cleanly against the pattern.

## Anti-patterns
- Introducing a new utility/library when the repo already has one for the job (lodash vs native, axios vs the repo's `httpClient`).
- "Improving" style in lines you didn't need to touch — that's `implementation/minimal-diff` violation and review noise.
- Copying an exemplar's accidental bugs along with its structure. Convention ≠ every character; distinguish idiom from mistake.

## Failure modes
- **Two competing conventions in one repo** (mid-migration): match the *newer* one — find which direction migrations are flowing via git history or grep counts, or ask.
- **Exemplar is the worst file in the repo**: sample 2–3 exemplars when the first looks off.

## Verification
Read your diff pretending you're the repo's maintainer: would any line make them ask "why is this different from everything else?" Run the repo's own linter/formatter, not your defaults.

## Success criteria
A reviewer can't tell which contributor wrote it.

## Exit criteria
Applies for the duration of writing; no separate exit.

## Related skills
- Depends on `architecture/codebase-mapping` for locating exemplars.
- Constrains `implementation/minimal-diff` and `testing/test-writing` output.

## Meta
- **Why it exists**: style mismatch is the most common review complaint against generated code.
- **Why separate**: it's a cross-cutting constraint that testing/backend/frontend skills all reference — inlining it in each would duplicate instructions.
- **Activation frequency**: very high — every code-writing task.
- **Overlaps**: comment guidance overlaps `documentation/comment-discipline`; this skill owns "match density," that skill owns "what deserves a comment."
