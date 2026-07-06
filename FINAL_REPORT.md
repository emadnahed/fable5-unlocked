# Final Report — validation audit

## What was built

34 skills across the 16 required categories, plus README.md (overview, taxonomy, dependency graph, installation, usage), INDEX.md (per-skill purpose/triggers/inputs/outputs/dependencies), ROADMAP.md (gaps), and this report.

## Research summary

Sources synthesized:
- Anthropic Claude Code skills documentation and Agent Skills engineering guidance (progressive disclosure; frontmatter-as-trigger; reasoning-over-imperatives; conciseness; use-case-first authoring).
- Anthropic skill-authoring best practices (platform docs) and the public anthropics/skills repository conventions.
- Community Fable-5-era skill collections and write-ups: recurring themes were effort calibration, scope control, autonomous continuation, subagent orchestration, and "context/environment design over step-by-step instruction."
- Public engineering practice for the domain skills (expand/contract migrations, WCAG AA, OWASP-style review, CI differentials, test-gaming prohibitions).

No proprietary or leaked prompt material was used; observed public behavior and documentation were the only inputs. See README's sources note.

## Redundancy audit (performed across all 34)

Instruction-level dedup decisions, each with one canonical owner:

| Behavior | Canonical owner | Skills that reference instead of restate |
|---|---|---|
| Comment density / no diff-narration | comment-discipline | convention-matching, minimal-diff |
| No TODO/stub laundering | complete-output | comment-discipline, component-architecture |
| Claim calibration / honest failure reporting | evidence-based-reporting | all reporting-producing skills |
| Outcome-first readable form | progress-communication | evidence-based-reporting (form vs truth split) |
| Verify by running | verify-before-done | complete-output, docs-sync, api-design |
| UI rendering evidence | visual-verification | verify-before-done (branch), design-intent, accessibility-baseline |
| Refute-to-verify machinery | adversarial-verification | code-review, security-review, RCA |
| Work-order prompt writing | subagent-delegation | parallel-fanout, adversarial-verification |
| Secrets rules | secrets-hygiene | security-review, release-readiness, memory-capture |
| Migration mechanics | safe-data-migration | release-readiness (gates it, doesn't restate it) |
| Contrast requirement | accessibility-baseline (check) + design-intent (choice-time) | boundary stated in both |
| Cause-vs-symptom | root-cause-analysis | minimal-diff, test-failure-triage, ci-triage |

## Merges performed (relative to the candidate list)

- *Verification skills* + *"unknown discovery"* overlap resolved: discovery split into **assumption-audit** (triage) and **discovery-spike** (experiment) rather than one overloaded "handle unknowns" skill.
- *Agent orchestration* split into **subagent-delegation** (one handoff) / **parallel-fanout** (topology) / **context-budgeting** (resource policy) — originally one candidate skill, too overloaded.
- *Refactoring* as a standalone skill was **deferred to roadmap**: its non-duplicative core (seams, characterization tests) deserves a real skill; a thin version would have restated minimal-diff + test-writing.
- *Repository generation* merged into **complete-output** for v1 (the honesty core); scaffolding-specific workflow deferred to roadmap.
- *Deployment* candidates (deploy checklist, rollback planning, migration gating) merged into **release-readiness**, with data mechanics extracted to **safe-data-migration** because the consequence profile differs.

## Skills removed

None post-generation; removal decisions were made at design time (see merges). The dependency graph was drawn before generation and held with one change: `test-failure-triage` gained a direct edge to `ci-triage` (the "fails locally?" boundary) discovered while writing both.

## Inferred behaviors (public-behavior → skill mapping)

- Plan-vs-act triage, question-batching, default-and-state → plan-before-code, assumption-audit.
- Verification-before-completion and calibrated reporting → verify-before-done, evidence-based-reporting.
- Anti-test-gaming stance → test-failure-triage.
- Minimal-diff + convention-matching + no-placeholder norms → the implementation trio.
- Adversarial multi-agent verification, pipeline-vs-barrier topology, coverage ledgers → review/orchestration skills.
- Screenshot-driven UI iteration → visual-verification.
- Memory/context management patterns → context-budgeting, memory-capture.

## Assumptions made

1. Skill names are globally unique, so the category tree can flatten at install time.
2. Frontmatter descriptions of ~2–4 sentences with explicit "not for" clauses are the right activation-precision trade-off (per Anthropic guidance that metadata is always loaded).
3. Behavioral equivalence is achievable at the judgment layer only; harness-level behaviors (compaction, tool batching, effort knobs) are out of skill reach and are documented as such in ROADMAP.
4. Two skills per category (three for orchestration/implementation) is the right v1 grain — favoring maintainability over skill count, per the brief's final instruction.
5. Worked examples may be domain-flavored (web/mobile/API) without loss of generality.

## Remaining gaps where no public information exists

- Exact activation heuristics and any internal skill-selection ranking used by the original — approximated via description engineering.
- Internal effort-calibration thresholds (when the model chooses deep vs shallow verification) — encoded qualitatively ("cost tracks stakes") only.
- Proprietary multi-agent scheduling details — the public pipeline/barrier/budget concepts are covered; internal scheduling policy is not public.

## Validation checklist

- [x] Every workflow has exactly one canonical owner (table above).
- [x] Every activation description states triggers AND exclusions.
- [x] Every skill has: example, anti-patterns, failure modes, verification, success criteria, exit criteria, related-skills, and a Meta section (justification, separation, frequency, overlaps).
- [x] No duplicated instruction blocks across skills (cross-references used instead).
- [x] Dependency graph produced before generation (README) and reconciled after.
- [x] examples/checklist/references companion files: omitted by design — each SKILL.md is compact enough that splitting would hurt progressive disclosure rather than help; revisit for any skill that grows past ~150 lines.
