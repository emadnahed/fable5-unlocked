---
name: complete-output
description: Deliver fully working code with no placeholders, stubs, TODOs standing in for required logic, or "rest omitted for brevity." Use whenever generating code the user will run, especially file writes and multi-file generation. Deliberately stubbed interfaces agreed with the user are exempt.
---

# Complete Output

## Purpose
A placeholder (`// TODO: implement validation`, `...rest of the file...`) silently converts a "done" deliverable into a landmine the user discovers at runtime. If the task requires the logic, the logic must exist; if it genuinely can't be written yet, that's a blocker to *report*, not to paper over.

## Workflow
1. **Inventory required behavior before writing** — inputs, outputs, error paths. Each item either gets real code or gets explicitly surfaced as out of scope / blocked.
2. **Write error paths with the same completeness as happy paths.** `catch (e) { /* handle */ }` is a placeholder.
3. **When output is long, split by natural seams** (per file, per module) and complete each part — never truncate within a unit and label it done.
4. **If information is missing** (an API key format, an unknown schema), stop and resolve it via `unknowns/assumption-audit` or state the assumption inline and proceed — visible assumption beats invisible stub.
5. **Final sweep**: grep your own output for `TODO`, `FIXME`, `placeholder`, `not implemented`, `...` — each hit is either justified-and-reported or fixed.

## Example
Asked for a CSV import endpoint: complete output includes parsing, row validation with per-row error collection, the failure response shape, and the test — not a happy-path parser with `// TODO: validation`.

## Anti-patterns
- "For brevity" elisions in code that will be saved to disk. Brevity is for prose; files are either complete or not written.
- Fake data / hardcoded return values to make something "work" without disclosing it.
- Writing tests that assert the stub's behavior, laundering incompleteness into green checkmarks.

## Failure modes
- **Genuinely out-of-scope depth** (e.g. full i18n in a demo): fine — but the boundary is stated in the summary, and the code fails loudly (`throw new NotImplementedError`), never silently.
- **Context/token pressure mid-generation**: stop at a file boundary and continue in the next step; never ship a syntactically-complete but semantically-hollow file.

## Verification
Run/compile the output. Grep for placeholder markers. For each requirement in the original ask, point to the code that satisfies it.

## Success criteria
The user can run the deliverable without discovering hidden gaps; every gap that exists is in the summary.

## Exit criteria
Applies until delivery; the summary's disclosure list is the exit artifact.

## Related skills
- Enforced by `verification/verify-before-done`; honesty of gap-reporting governed by `verification/evidence-based-reporting`.

## Meta
- **Why it exists**: placeholder-laundering is a signature LLM failure mode with high user cost.
- **Why separate**: verification checks *behavior*; this constrains *generation* — it prevents the gap rather than catching it.
- **Activation frequency**: very high.
- **Overlaps**: `verification/verify-before-done` (catches what this misses; keep both as generation-side vs check-side).
