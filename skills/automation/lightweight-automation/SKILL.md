---
name: lightweight-automation
description: Automate recurring chores with the easiest, cheapest (preferably free), most maintainable mechanism that works — shell scripts, cron, CI schedules, free-tier webhooks — chosen by frequency×cost math. Use when a task is done repeatedly by hand or the user asks to "automate X". Enterprise pipelines and paid tools are last resorts, not defaults.
---

# Lightweight Automation

## Purpose
The best automation is the smallest thing that removes the chore: a 20-line script beats a workflow platform you must babysit. But automation is a liability with a maintenance tail — silent failures, credential expiry, API drift — so the discipline is: automate what earns it, with the least machinery, and make failure loud.

## Workflow
1. **Do the frequency×time math first**: task minutes × runs/month vs build+maintenance hours. A 2-minute weekly chore (~1.5h/year) earns a 30-minute script, not a day of platform setup. Below break-even: write a runbook note instead.
2. **Automate a task you've done manually at least twice** — the manual runs ARE the spec (inputs, outputs, the weird step 3). Automating an unpracticed process automates your misunderstanding of it.
3. **Choose the cheapest sufficient tier**, in order:
   - **A script in the repo** (bash/node/python) runnable by hand — automation level 0, already valuable.
   - **A scheduler on it**: cron locally, or better, a scheduled CI job (GitHub Actions cron is free, versioned, logged, and doesn't depend on your laptop being awake).
   - **Event-driven glue**: webhooks, store/platform APIs, free tiers of Zapier/Make/n8n — only when a schedule genuinely can't work.
   - **Paid/self-hosted platforms**: only with recurring proof the free tier is the bottleneck.
4. **Make it observable and loud-on-failure**: exit non-zero on error; notify on failure (CI already emails; a free Slack/Telegram webhook covers the rest). A silent failed automation is worse than no automation — the chore stops happening and nobody knows.
5. **Make it idempotent and re-runnable**: safe to run twice, resumable after a crash — because schedulers double-fire and networks die (same rules as `backend/safe-data-migration` backfills, smaller stakes).
6. **Secrets via the platform's secret store** (`security/secrets-hygiene`), never in the script — the #1 way automations leak credentials.
7. **Write the 5-line README**: what it does, when it runs, how to run manually, how you know it's broken, how to turn it off. Future-you is the maintainer.

## Example
"Post our App Store rating to the team chat weekly": level 0 = 15-line script hitting the iTunes lookup API (free, no auth) → GitHub Actions cron, Monday 9am → failure = Actions' built-in red-run email → README in the repo. Total cost: ~40 minutes, $0, no new platform.

## Anti-patterns
- Reaching for a workflow platform because the word "automation" appeared — the tier ladder exists to be climbed from the bottom.
- Automating a process still changing weekly; you'll maintain the automation more than the task cost.
- The cron job on a laptop that sleeps.
- Success-only design: no alerting path, discovered broken three months later.
- A "free" tool that costs hours/month of babysitting — maintenance is the real currency.

## Failure modes
- **API/UI drift breaks it silently**: prefer stable official APIs over scraping; the loud-failure rule catches the rest.
- **Free-tier limits hit at the worst time**: know the quota before depending on it; the README notes the ceiling.
- **Automation does damage at machine speed** (mass-emails, bulk-deletes): anything destructive gets a dry-run mode and starts its life running in dry-run.

## Verification
Run it manually once (works), force a failure once (alert actually arrives), run it twice in a row (idempotent), confirm the schedule fired once unattended.

## Success criteria
The chore stops consuming human time; failures announce themselves; total upkeep is minutes/month.

## Exit criteria
Running on schedule with alerting verified and README written. Revisit only when it breaks or the underlying task changes.

## Related skills
- Secrets → `security/secrets-hygiene`. Destructive-safety → `backend/safe-data-migration` principles. Scheduled agent work → `orchestration/subagent-delegation`. Recurring marketing ops (post scheduling, metrics pulls) → serves `marketing/social-media-marketing` and `marketing/app-store-optimization`.

## Meta
- **Why it exists**: "automate it" defaults to either over-tooling or fragile hacks; the tier-ladder + loud-failure discipline is the repeatable middle.
- **Why separate**: cross-domain utility (dev, marketing, ops) with its own cost math; belongs to no existing category.
- **Activation frequency**: medium.
- **Overlaps**: none requiring merge.
