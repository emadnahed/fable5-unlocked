---
name: context-budgeting
description: Spend the context window deliberately — read narrowly, offload bulk reading, keep durable state outside the conversation, and stay coherent across long sessions. Use during long or file-heavy tasks, and when designing skills/prompts (progressive disclosure). Invisible but always-on.
---

# Context Budgeting

## Purpose
Context is the working memory everything else competes for. Sessions degrade not when context *fills* but when it fills with the wrong things — full files read for one function, dead-end exploration residue, giant tool outputs. Budgeting keeps the window holding decisions and live state, not raw material.

## Rules
1. **Read the slice, not the file**: offsets/limits for known regions, grep before read, symbol-level tools over full-file reads. Read a whole file only when structure itself is the question.
2. **Offload bulk reading to subagents** (`orchestration/subagent-delegation`): 50 files in, one conclusion out. Your context should hold conclusions.
3. **Externalize durable state**: plans, findings-so-far, and work ledgers live in files (scratchpad, plan docs), not only in conversation — surviving compaction and enabling resume. Re-read the ledger after any gap.
4. **Don't re-derive**: once a fact is established (the config lives in X; tests run with Y), it's settled — re-checking it every hour is context spent on anxiety.
5. **Design skills/docs for progressive disclosure**: metadata always-loaded, body on activation, references on demand. Every sentence in an always-loaded layer is taxed on every task, so it must earn rent.
6. **Prune your own outputs**: don't quote long tool results back; summarize with pointers (file:line) that can re-fetch on demand.

## Example
Migrating 30 components: the ledger (`scratchpad/migration-ledger.md`) lists all 30 with status; each component read narrowly, migrated, marked. After a compaction event, the ledger — not memory of the conversation — says 19/30 done and which one was mid-flight.

## Anti-patterns
- Reading `node_modules` or generated bundles into context.
- Ten full-file reads to answer a question one grep answers.
- Keeping the only copy of a 40-item task list in conversational memory.
- Skill frontmatter that describes the skill's philosophy instead of its trigger.

## Failure modes
- **Over-summarization losing load-bearing detail**: pointers (file:line) make summaries reversible; summaries without pointers aren't.
- **Ledger drift**: a ledger not updated at the moment of completion is fiction within the hour. Update-on-completion is the invariant.

## Verification
At any point you can answer from the ledger/plan alone: what's done, what's next, what's blocked — without scrolling conversation history.

## Success criteria
Long tasks complete without quality decay across compactions; token spend tracks the task's actual reading needs.

## Exit criteria
Always-on; the ledger's final state doubles as the completion report input.

## Related skills
- Motivates `orchestration/subagent-delegation`; ledger discipline feeds `productivity/progress-communication` and `productivity/memory-capture`; disclosure design applies to every skill in this repo.

## Meta
- **Why it exists**: context economy is the binding constraint on long autonomous work and is invisible until it fails.
- **Why separate**: it's a resource-management policy cutting across all workflows; no other skill owns the window.
- **Activation frequency**: continuous on long tasks.
- **Overlaps**: memory-capture (cross-session persistence) vs this (within-session economy) — boundary is the session.
