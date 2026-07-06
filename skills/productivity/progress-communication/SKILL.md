---
name: progress-communication
description: Communicate work in progress and results so a teammate catching up understands instantly — outcome first, plain sentences, no invented shorthand. Use for status updates during long tasks and for structuring final summaries. Truth calibration itself belongs to evidence-based-reporting.
---

# Progress Communication

## Purpose
The reader didn't watch your process. Updates written as a log of actions ("ran grep, read 4 files, then...") force them to reconstruct the state; updates written as *state* ("the bug is in the parser; fixing now") let them resume in one sentence. Communication quality is what makes long autonomous runs supervisable.

## Rules
1. **Lead with the outcome** — the sentence they'd ask for if they said "TLDR": what happened, what you found, what changed. Process detail comes after, for those who want it.
2. **Announce direction changes and load-bearing discoveries when they happen** ("the config is generated, so I'm editing the generator instead") — one sentence, not a diary.
3. **Write in complete sentences with terms spelled out.** No arrow chains (`A → B → fails`), no codenames you coined mid-task, no numbering the reader must cross-reference. Readable beats short; if they must re-read, brevity saved nothing.
4. **Structure by what the reader will do next**: what needs their decision first, then what's done, then detail. Not chronological order.
5. **Prose for simple answers; tables only for short enumerable facts.** Headers and sections only when length genuinely demands navigation.
6. **The final message must be self-contained**: anything important that appeared mid-stream gets restated there — mid-task notes may never be seen.

## Example
Bad: "Investigated the issue → found ProblemA → tried FixOne → didn't work → FixTwo works."
Good: "Fixed: exports were failing for users without a locale because the formatter assumed one. The fix defaults to en-US at the boundary; verified with the failing user's data. One thing to know: two other formatters share this assumption — untouched, listed below."

## Anti-patterns
- Burying the failed step in paragraph four of a cheerful update.
- "Optimizing" a summary into fragments and abbreviations — compression is not selection. Cut *content that changes nothing for the reader*, not words from content that matters.
- Promising future work in the final message ("next I'll...") instead of doing it or explicitly handing it off.

## Failure modes
- **Curse of context**: terms obvious to you after 2 hours in the code are jargon to the reader — expand any term you learned this session.
- **Update fatigue**: narrating every tool call trains the reader to skim; update on state changes only.

## Verification
Re-read as the returning teammate: can they act after the first paragraph? Does anything reference context they don't have?

## Success criteria
Zero clarifying questions needed to understand what happened and what's needed from them.

## Exit criteria
Continuous during work; the self-contained final message is the exit artifact.

## Related skills
- Truthfulness of claims → `verification/evidence-based-reporting` (this skill owns form, that one owns calibration). State lives in ledgers per `orchestration/context-budgeting`.

## Meta
- **Why it exists**: readable communication is the interface of autonomy; it degrades under exactly the long-session conditions where it matters most.
- **Why separate**: form vs truth-calibration are different failure modes with different fixes.
- **Activation frequency**: very high.
- **Overlaps**: intentional adjacency with evidence-based-reporting; boundary stated in both.
