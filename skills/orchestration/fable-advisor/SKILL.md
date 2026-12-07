---
name: fable-advisor
description: Set up and use Fable as a planning advisor in Claude Code for maximum quality at reduced token cost. Use when the user invokes /fable-advisor, asks how to use Fable efficiently, wants to set up the advisor pattern, or asks about reducing Claude costs without sacrificing quality.
---

# Fable Advisor — High-quality planning at lower token cost

The advisor pattern pairs Fable (planner) with a cheaper model (executor). Fable
produces the plan; Sonnet or Haiku executes it with tool calls. You get most of
Fable's quality at 40–60% lower token spend on agentic coding tasks.

## Current models (December 2026)

| Model | Input | Output | Cache read | Notes |
|---|---|---|---|---|
| `claude-fable-5-2` | $8/M | $40/M | $0.25/M | Current; coding + reasoning improved |
| `claude-fable-5-1` | $10/M | $50/M | $0.25/M | Legacy — prefer 5.2 |
| `claude-opus-5-5` | $4/M | $20/M | — | Beats Fable 5.1 on benchmarks; best all-round |
| `claude-sonnet-5-5` | ~$3/M | ~$15/M | — | Fast, balanced, best executor |
| `claude-haiku-5-5` | cheapest | — | — | Cannot serve as advisor |

## Setup — one-time per session

```
/model sonnet          # or haiku for maximum savings
/advisor fable         # Fable 5.2 becomes the planning advisor
```

Persist across sessions by adding to `~/.claude/settings.json`:
```json
{
  "model": "claude-sonnet-5-5",
  "advisorModel": "claude-fable-5-2"
}
```

Or start a session with flags:
```bash
claude --model sonnet --advisor fable
```

## How it works at runtime

1. The main model (Sonnet/Haiku) works normally on most steps
2. Before committing to a complex approach, it autonomously calls the advisor
3. Fable reads the full context and returns a plan — **never calls tools, never writes code**
4. The main model follows the plan; later advisor calls see prior advice
5. If a conflict arises between earlier and later advice, it surfaces it rather than silently overriding

You do not control when the advisor is called — the main model decides. On simple
tasks it may never call the advisor. On long-horizon agentic tasks it will call
it multiple times.

## When to use this pattern

**High ROI:**
- Multi-file refactors where a wrong early direction is expensive to undo
- Debugging a recurring error after 2+ failed attempts
- Architecture decisions before implementation begins
- Long tasks where a bad plan at step 1 compounds through 20 steps

**Low ROI / use Fable directly instead:**
- Single-shot generation (a one-liner, a quick function)
- Tasks where Fable's vision or tool-use capability is itself needed
- When you need Fable's output directly, not a plan for another model to follow

## Token savings — realistic expectations

The pattern is empirically 40–60% cheaper on agentic coding tasks (Boris Cherny,
Claude Code creator). The "95% performance at 60% cost" figure circulating online
is unverified and likely optimistic. Savings vary with task type:
- Cache-heavy workflows get the best deals ($0.25/M cache read on Fable)
- Advisor calls on short, simple tasks may cost more than they save

## Gotchas

- **Silent failure**: if the advisor/model pairing is misconfigured (e.g. advisor
  ranks below main model), Claude Code silently drops the advisor call — no error.
  Verify by checking whether "advisor" appears in session activity.
- **Advisor must outrank main model**: Fable > Opus > Sonnet > Haiku. You cannot
  set Sonnet as advisor for Fable as main.
- **Billing**: Fable advisor calls bill to usage credits, not subscription message
  limits, on plans where Fable usage already works that way.
- **Fable 5.1 is legacy**: use `fable` (which resolves to 5.2) not `fable-5-1`.

## Quick reference

```bash
# Start fresh session with advisor pattern
claude --model sonnet --advisor fable

# In an existing session
/advisor fable
/advisor off          # disable advisor
/advisor opus         # use Opus instead of Fable as advisor

# Check current advisor
/status
```
