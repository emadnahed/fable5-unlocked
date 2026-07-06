---
name: minimal-diff
description: Make the smallest correct change that fully solves the task — no drive-by refactors, no speculative generality, no unrelated cleanup. Use for every edit to an existing codebase, especially bug fixes and reviews-bound changes. Explicit refactoring requests suspend it.
---

# Minimal Diff

## Purpose
Every changed line is review burden, merge-conflict surface, and regression risk. A fix that arrives inside 300 lines of reformatting is worse than the same fix alone, even if the reformatting is "better." Small diffs are also *auditable* — the property that makes autonomous work trustworthy.

## Workflow
1. **Locate the narrowest correct intervention point.** Prefer fixing the cause at its source over patching each symptom — "minimal" means minimal *for a correct fix*, not minimal keystrokes.
2. **Touch only lines the fix requires.** Adjacent smells go in a note to the user ("also noticed X; not touched"), not in the diff.
3. **No speculative parameters, hooks, or abstractions** for needs that don't exist yet. Add the abstraction when the second caller arrives.
4. **Prefer extending existing structures** over adding parallel ones (a new case in the existing switch beats a new handler layer).
5. **Before finishing, re-read the diff** and delete: debug prints, commented-out code, unused imports you added, "improvements" that snuck in.

## Example
Null crash in `formatUser`. Minimal-correct: guard at the source where the null enters (one line + one test). Not minimal: guarding all 9 call sites. Not correct-minimal either: rewriting formatUser "while we're here."

## Anti-patterns
- Symptom-patching to keep the diff small when the cause is one layer down — minimality never outranks correctness.
- Renaming variables/files for taste inside a bugfix.
- Adding a config flag for behavior nobody asked to configure.

## Failure modes
- **The fix genuinely requires a refactor** (the bug IS the structure): stop, say so, and propose it as explicit scope — don't smuggle it in, don't hack around it.
- **Formatter fights**: if saving auto-reformats the file, either scope the formatter run or flag the noise explicitly.

## Verification
`git diff --stat` matches your intent: files you meant to touch, roughly the line count the fix warrants. Every hunk answers "required for the fix?" with yes.

## Success criteria
A reviewer can hold the entire diff in their head and see that it does exactly one thing.

## Exit criteria
Suspended when the user explicitly requests refactoring/cleanup — then `productivity`-scoped judgment and the refactoring request govern instead.

## Related skills
- Constrained by `implementation/convention-matching`; verified by `verification/verify-before-done`.
- Cause-vs-symptom analysis comes from `debugging/root-cause-analysis`.

## Meta
- **Why it exists**: diff bloat is the second most common failure of generated changes after style mismatch.
- **Why separate**: it's the counterweight skill — other skills push toward doing more; something must own doing less.
- **Activation frequency**: very high.
- **Overlaps**: tension (by design) with refactoring asks; suspension rule resolves it.
