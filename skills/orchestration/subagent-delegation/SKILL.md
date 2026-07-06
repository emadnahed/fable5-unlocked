---
name: subagent-delegation
description: Decide when to delegate work to a subagent versus doing it inline, and write delegation prompts that come back with usable results. Use when a task involves broad searches, independent workstreams, or context-heavy reading where only the conclusion matters. Not for single-fact lookups you can answer directly.
---

# Subagent Delegation

## Purpose
A subagent buys two things: parallelism, and context isolation (it reads 50 files so your context holds only the conclusion). It costs two things: latency/tokens, and information loss at the handoff. Delegation is correct exactly when the purchase beats the cost.

## Decision rule
Delegate when: the work is a fan-out search across many files/locations; a self-contained workstream with a crisp deliverable; or bulk reading where you need the synthesis, not the sources. Do it inline when: you know the file/symbol already; the task needs your accumulated session context; or the result requires back-and-forth judgment mid-stream.

## Workflow
1. **Write the prompt as a work order**, not a chat: objective, exact scope (paths, branch), what "done" looks like, and the *shape of the answer you want back* (list of file:line, a verdict + evidence, a table). Agents return what you specified — vague prompts return essays.
2. **Give context the agent can't discover**: constraints you've learned this session, decisions already made, paths already ruled out. The agent starts blank.
3. **Make it self-verifying**: include "verify each claim by X" in the order — otherwise you must re-verify everything it returns.
4. **One deliverable per agent.** An agent asked for three things does the first well.
5. **On return, relay what matters to the user** — the agent's report came to you, not them — and spot-check one load-bearing claim before building on the result.
6. **Continue, don't respawn**: follow-ups to an agent that has context go to the same agent; a new task gets a fresh one.

## Example
Work order: "Find every place user input reaches a raw SQL string in `server/`. Scope: `server/**/*.ts`, exclude tests. For each: file:line, the tainted variable, the entry point it came from. Verify by tracing the variable, not by name-matching. Return as a markdown table, no prose."

## Anti-patterns
- Delegating, then doing the same search yourself while waiting — pick one.
- Prompts that assume shared context ("fix the thing we discussed").
- Treating an agent's confident summary as verified fact — agents overclaim like anyone.
- Spawning an agent for `grep -r foo src/`.

## Failure modes
- **Result in the wrong shape** (essay instead of table): the prompt lacked an answer-shape spec — fix the order, don't hand-parse repeatedly.
- **Agent went out of scope** (edited files during a "search" task): scope tools/permissions in the order explicitly.

## Verification
The returned deliverable matches the specified shape, and one spot-checked claim held up.

## Success criteria
Handoff loss near zero: you can use the result without re-doing the work.

## Exit criteria
Result integrated or agent re-tasked. Multi-agent *structures* (pipelines, panels) → `orchestration/parallel-fanout`.

## Related skills
- `orchestration/parallel-fanout` owns multi-agent topology; `orchestration/context-budgeting` motivates isolation; `review/adversarial-verification` uses delegated refuters.

## Meta
- **Why it exists**: delegation quality is almost entirely prompt-of-the-work-order quality — a learnable, repeatable form.
- **Why separate**: single-delegation mechanics vs fan-out topology are different decisions at different scales.
- **Activation frequency**: high in large repos; medium elsewhere.
- **Overlaps**: none requiring merge.
