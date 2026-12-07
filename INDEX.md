# Skill Index

55 skills. Format per entry: **Purpose** · **Triggers** · **Inputs** · **Outputs** · **Depends on** · **Related**.

Always-on constraint skills (marked ◆) shape output continuously rather than running as discrete steps.

---

## architecture/

### codebase-mapping
- **Purpose**: build an accurate structural model of unfamiliar code before changing it.
- **Triggers**: new repo/module, multi-subsystem task, can't yet name the files a change touches.
- **Inputs**: repo, task statement. **Outputs**: layer/idiom model + blast-radius file list.
- **Depends on**: — . **Related**: system-design, task-decomposition, subagent-delegation (large sweeps), discovery-spike (external tech instead of local code).

### system-design
- **Purpose**: decide boundaries, data ownership, and contracts for new features/systems before implementation.
- **Triggers**: greenfield feature, cross-cutting change, "how should we architect X".
- **Inputs**: requirement + codebase-mapping output. **Outputs**: contracts, named trade-off, traced failure path.
- **Depends on**: codebase-mapping. **Related**: api-design (HTTP specialization), component-architecture, task-decomposition, adversarial-verification (contested designs).

## planning/

### plan-before-code
- **Purpose**: triage — explicit plan + sign-off vs direct execution.
- **Triggers**: start of any non-trivial request; ambiguity; irreversibility; multi-system scope.
- **Inputs**: the request. **Outputs**: a mode decision (+ plan when planning).
- **Depends on**: assumption-audit (ambiguity mechanics). **Related**: task-decomposition, release-readiness.

### task-decomposition
- **Purpose**: split work into 3–8 verifiable, risk-ordered, vertically-sliced steps.
- **Triggers**: >~3 distinct edits, multi-file/system tasks, plan requests.
- **Inputs**: goal + architecture outputs. **Outputs**: stepped plan, each step with a verification.
- **Depends on**: codebase-mapping / system-design. **Related**: parallel-fanout (independent steps), discovery-spike (risk-first unknowns).

## implementation/

### convention-matching ◆
- **Purpose**: new code indistinguishable from the surrounding codebase.
- **Triggers**: any code written into an existing repo.
- **Inputs**: nearest exemplars, lint/format config. **Outputs**: idiom-consistent diff.
- **Depends on**: codebase-mapping. **Related**: minimal-diff, comment-discipline, test-writing.

### minimal-diff ◆
- **Purpose**: smallest correct change; no drive-by refactors or speculative generality.
- **Triggers**: every edit to existing code; suspended by explicit refactor requests.
- **Inputs**: fix intent. **Outputs**: reviewable single-purpose diff.
- **Depends on**: root-cause-analysis (cause vs symptom). **Related**: convention-matching, verify-before-done.

### complete-output ◆
- **Purpose**: no placeholders, stubs, or silent elisions in delivered code.
- **Triggers**: any runnable deliverable, especially multi-file generation.
- **Inputs**: requirement inventory. **Outputs**: complete code + disclosed gaps.
- **Depends on**: assumption-audit (missing info). **Related**: verify-before-done, evidence-based-reporting.

## debugging/

### reproduce-first
- **Purpose**: controlled, automated reproduction before any fix.
- **Triggers**: bug reports, "X doesn't work".
- **Inputs**: report/logs. **Outputs**: minimized failing artifact (script/test).
- **Depends on**: — . **Related**: root-cause-analysis (next step), test-writing (repro → regression test), visual-verification (UI bugs).

### root-cause-analysis
- **Purpose**: locate where invalid state is born via ranked hypotheses and discriminating probes; fix at the origin.
- **Triggers**: reproduced defect; failed fix attempt; recurring bug class.
- **Inputs**: failing repro. **Outputs**: causal story + origin-level fix.
- **Depends on**: reproduce-first. **Related**: minimal-diff, test-failure-triage, ci-triage (CI specialization).

## verification/

### verify-before-done
- **Purpose**: prove changes by exercising behavior end-to-end; strongest-available check.
- **Triggers**: before completing any behavior-changing task.
- **Inputs**: the change + its requirements. **Outputs**: recorded evidence per requirement.
- **Depends on**: test-writing, visual-verification (UI branch). **Related**: evidence-based-reporting, complete-output.

### evidence-based-reporting ◆
- **Purpose**: claims calibrated exactly to evidence; failures plain; negative space disclosed.
- **Triggers**: every end-of-task summary, finding report, investigation result.
- **Inputs**: verification records. **Outputs**: calibrated report.
- **Depends on**: verify-before-done. **Related**: progress-communication (form vs truth split).

## testing/

### test-writing
- **Purpose**: behavior-asserting, boundary-first tests that were observed failing.
- **Triggers**: new code needing tests; repro → regression; coverage gaps.
- **Inputs**: requirements, repros. **Outputs**: convention-matching test suite.
- **Depends on**: convention-matching, reproduce-first. **Related**: test-failure-triage, verify-before-done.

### test-failure-triage
- **Purpose**: route each failure to code-fix / test-fix / env-fix / flake — never game a test.
- **Triggers**: red suite after change; inherited red build; "make tests pass".
- **Inputs**: failure logs, baseline. **Outputs**: classified failures, justified test edits, earned green.
- **Depends on**: root-cause-analysis. **Related**: ci-triage (boundary: fails locally?), evidence-based-reporting.

## security/

### security-review
- **Purpose**: adversarial sweep for reachable vulnerabilities with concrete attack scenarios.
- **Triggers**: changes touching input/auth/file/network; explicit security pass.
- **Inputs**: diff + one-hop context. **Outputs**: severity-ranked findings with scenarios and minimal fixes.
- **Depends on**: — . **Related**: secrets-hygiene, code-review, adversarial-verification.

### secrets-hygiene ◆
- **Purpose**: credentials never hardcoded, committed, logged, or echoed; rotation on exposure.
- **Triggers**: env/config/keys tasks; any encountered secret.
- **Inputs**: diff, config surface. **Outputs**: clean diff, .env.example, exposure findings.
- **Depends on**: — . **Related**: security-review, release-readiness, memory-capture (never store secrets).

## review/

### code-review
- **Purpose**: find the defects that would ship — high-precision, severity-ranked, scenario-backed.
- **Triggers**: review requests; pre-merge; self-review of own diffs.
- **Inputs**: diff + intent. **Outputs**: confident findings with file:line + failure scenario.
- **Depends on**: — . **Related**: security-review, adversarial-verification, test-writing (adequacy criteria).

### adversarial-verification
- **Purpose**: accept claims only after genuine refutation attempts fail.
- **Triggers**: high-stakes findings, RCA conclusions, contested designs, research claims.
- **Inputs**: falsifiable claim + evidence. **Outputs**: survive/kill verdicts with reasons.
- **Depends on**: subagent-delegation (fresh refuters). **Related**: code-review, security-review, parallel-fanout (panels).

## documentation/

### comment-discipline ◆
- **Purpose**: comments only for what code can't say; no narration; match density.
- **Triggers**: whenever writing/reviewing commented code.
- **Inputs**: code + repo density. **Outputs**: comments passing the two-question test.
- **Depends on**: convention-matching. **Related**: docs-sync (different audience), complete-output (TODO boundary).

### docs-sync
- **Purpose**: behavior changes carry their doc deltas; new docs ordered by reader task; samples executed.
- **Triggers**: changed commands/config/APIs/setup; explicit doc requests.
- **Inputs**: behavior delta. **Outputs**: greppable-clean docs, tested samples.
- **Depends on**: verify-before-done (sample testing). **Related**: comment-discipline, api-design (contracts are docs).

## unknowns/

### assumption-audit
- **Purpose**: triage unknowns into investigate / default-and-state / ask.
- **Triggers**: ambiguous requests; before irreversible steps.
- **Inputs**: the request + environment. **Outputs**: dispositioned assumption list; ≤3 batched questions if any.
- **Depends on**: — . **Related**: plan-before-code, discovery-spike (escalation), complete-output.

### discovery-spike
- **Purpose**: timeboxed throwaway experiment answering a falsifiable technical question.
- **Triggers**: plan hinges on an unknown no doc/grep settles.
- **Inputs**: falsifiable question + timebox. **Outputs**: recorded answer (+ versions); deleted spike code.
- **Depends on**: assumption-audit routing. **Related**: task-decomposition (risk-first), memory-capture (durable answers).

## orchestration/

### subagent-delegation
- **Purpose**: delegate-vs-inline decision + work-order prompts that return usable, shaped results.
- **Triggers**: fan-out searches, independent workstreams, bulk reading.
- **Inputs**: task slice + session context worth transferring. **Outputs**: verified, shaped deliverable.
- **Depends on**: context-budgeting (motivation). **Related**: parallel-fanout, adversarial-verification.

### parallel-fanout
- **Purpose**: multi-agent topology — independence slicing, pipeline vs barrier, coverage-accounted merges.
- **Triggers**: migrations/audits/research at beyond-one-context scale.
- **Inputs**: enumerated unit list. **Outputs**: merged results + coverage ledger.
- **Depends on**: subagent-delegation. **Related**: adversarial-verification (verify stages), context-budgeting.

### context-budgeting ◆
- **Purpose**: spend the context window on decisions and live state, not raw material; externalize ledgers.
- **Triggers**: long/file-heavy tasks; skill/prompt design.
- **Inputs**: — . **Outputs**: ledger files, narrow reads, resumable state.
- **Depends on**: — . **Related**: subagent-delegation, memory-capture (session boundary), progress-communication.

### fable-advisor
- **Purpose**: pair Fable 5.2 as a planning-only advisor with Sonnet/Haiku as executor for 40–60% token savings without meaningful quality loss.
- **Triggers**: `/fable-advisor`, cost reduction requests, agentic tasks where upfront planning prevents compounding mistakes, multi-file refactors, recurring debug loops.
- **Inputs**: task type + current model setup. **Outputs**: `/advisor` and `/model` commands, settings.json snippet, gotcha checklist.
- **Depends on**: — . **Related**: subagent-delegation (Fable as orchestrator), context-budgeting (cache savings), parallel-fanout (Fable plans multi-agent topology).

## deployment/

### release-readiness
- **Purpose**: gate irreversible operations on evidence, config deltas, rollback paths, and sign-off.
- **Triggers**: deploys, package publishes, prod migrations, release tags.
- **Inputs**: verified artifact + env delta. **Outputs**: checked gate + post-deploy verification.
- **Depends on**: verify-before-done, safe-data-migration, secrets-hygiene. **Related**: ci-triage, plan-before-code (irreversibility).

### ci-triage
- **Purpose**: diagnose pipeline failures by layer (code/test/pipeline) via environment differentials.
- **Triggers**: red CI, "passes locally fails in CI".
- **Inputs**: CI logs, main-branch history. **Outputs**: named mechanism + layer-correct fix + green rerun.
- **Depends on**: root-cause-analysis, test-failure-triage. **Related**: release-readiness, memory-capture (flake patterns).

## productivity/

### progress-communication ◆
- **Purpose**: outcome-first, self-contained, jargon-free updates and summaries.
- **Triggers**: status updates on long tasks; final summaries.
- **Inputs**: work state. **Outputs**: readable report structured by reader's next action.
- **Depends on**: — . **Related**: evidence-based-reporting (truth), context-budgeting (ledgers as source).

### memory-capture
- **Purpose**: persist durable, non-derivable facts across sessions; curate and verify on recall.
- **Triggers**: lasting user feedback; hard-won environment facts; "remember this".
- **Inputs**: candidate facts. **Outputs**: single-fact records + index entries.
- **Depends on**: — . **Related**: context-budgeting, secrets-hygiene (never store secrets), discovery-spike.

## ui-ux/

### visual-verification
- **Purpose**: verify UI by rendering and looking — viewports, states, measured deltas, screenshot evidence.
- **Triggers**: any change affecting what users see.
- **Inputs**: running app + intent/mockup. **Outputs**: screenshots proving each claim.
- **Depends on**: — . **Related**: verify-before-done (UI branch), design-intent, reproduce-first.

### design-intent
- **Purpose**: deliberate hierarchy/typography/spacing/color choices traceable to a stated direction.
- **Triggers**: new UI, restyling, generic-looking output.
- **Inputs**: brief + existing design system. **Outputs**: direction statement + non-templated screens with reasons.
- **Depends on**: — . **Related**: visual-verification, component-architecture, accessibility-baseline, elite-visual-craft.

### elite-visual-craft
- **Purpose**: flagship-grade execution polish — type ramps, optical alignment, motion physics, state-completeness.
- **Triggers**: explicitly premium/flagship-quality UI work.
- **Inputs**: resolved design direction + flagship references. **Outputs**: screens passing the enumerated craft audit at 1x.
- **Depends on**: design-intent. **Related**: visual-verification, accessibility-baseline, creative-thinking.

## backend/

### api-design
- **Purpose**: complete, service-consistent endpoint contracts — errors, pagination, versioning, idempotency.
- **Triggers**: adding/changing endpoints.
- **Inputs**: 3 existing endpoints + requirement. **Outputs**: full contract + exercised implementation.
- **Depends on**: system-design, convention-matching. **Related**: safe-data-migration, security-review, docs-sync.

### safe-data-migration
- **Purpose**: expand→migrate→contract schema changes with rehearsed rollback and invariant checks.
- **Triggers**: any schema change, data transform, destructive DB op.
- **Inputs**: change classification + snapshot restore. **Outputs**: phased migration + reconciled invariants.
- **Depends on**: release-readiness (gate). **Related**: api-design, plan-before-code (sign-off).

## frontend/

### component-architecture
- **Purpose**: component boundaries, state placement (lowest shared owner), server/client state separation, derive-don't-sync.
- **Triggers**: creating components; state-placement decisions; duplication/prop-drilling.
- **Inputs**: repo's taxonomy + screen requirements. **Outputs**: structured components with single-owner state.
- **Depends on**: convention-matching. **Related**: design-intent, visual-verification, accessibility-baseline.

### accessibility-baseline
- **Purpose**: a11y floor at write-time — semantics, keyboard, labels, contrast, focus, targets, reduced-motion.
- **Triggers**: creating/modifying interactive UI.
- **Inputs**: UI diff. **Outputs**: keyboard-completable, labeled, AA-contrast UI + scan pass.
- **Depends on**: — . **Related**: design-intent (contrast at choice-time), visual-verification, component-architecture.

## marketing/

### app-store-optimization
- **Purpose**: organic install growth via keyword metadata, converting listings, ratings velocity, and update cadence as a visibility instrument.
- **Triggers**: first publish, listing refresh, visibility-motivated update planning.
- **Inputs**: keyword research + store analytics. **Outputs**: optimized listing + one measure-iterate cycle.
- **Depends on**: release-readiness (mechanics). **Related**: social-media-marketing, reddit-community-marketing, elite-visual-craft (screenshots), creative-thinking (copy).

### social-media-marketing
- **Purpose**: organic audience growth via platform-fit pillars, build-in-public narrative, sequenced launch amplification.
- **Triggers**: product promotion, launch planning, pre-launch audience building.
- **Inputs**: audience-platform mapping + content promise. **Outputs**: running pillar/batch system + per-cycle metric review.
- **Depends on**: — . **Related**: reddit-community-marketing, app-store-optimization, creative-thinking, lightweight-automation (scheduling).

### reddit-community-marketing
- **Purpose**: value-first Reddit presence that survives moderation and converts — participation before promotion, always disclosed.
- **Triggers**: users congregate in subreddits; launch posts; community research.
- **Inputs**: subreddit map + rules + participation history. **Outputs**: surviving launch posts, research feed for ASO/copy, intact community standing.
- **Depends on**: — . **Related**: social-media-marketing, app-store-optimization, creative-thinking.

## automation/

### lightweight-automation
- **Purpose**: automate recurring chores at the cheapest sufficient tier (script → CI cron → webhooks), idempotent and loud-on-failure.
- **Triggers**: repeated manual tasks; "automate X".
- **Inputs**: 2+ manual runs as spec + frequency×cost math. **Outputs**: scheduled, alerting, documented automation.
- **Depends on**: secrets-hygiene. **Related**: safe-data-migration (destructive-safety principles), marketing skills (recurring ops).

## creativity/

### creative-thinking
- **Purpose**: escape default-basin ideas via volume divergence + forcing functions (inversion, transplants, constraint flips), then criteria-scored convergence and fast prototyping.
- **Triggers**: naming, hooks, UI concepts, differentiation — anywhere the first idea is everyone's idea.
- **Inputs**: problem + target feeling. **Outputs**: distinctive-and-correct winner, prototyped in its medium.
- **Depends on**: — . **Related**: design-intent, elite-visual-craft, all marketing skills, niche-experience-design.

### niche-experience-design
- **Purpose**: translate a domain's emotional core (comedy, religion, wellness…) into components and screens that convince users the app owns its niche — direction → native visual language → experiential rules → domain-voiced components → conviction-tested layouts.
- **Triggers**: designing/redesigning screens for domain-flavored products.
- **Inputs**: niche brief + user journey. **Outputs**: steering scene, component vocabulary, screens passing the 5-second conviction test.
- **Depends on**: creative-thinking, design-intent. **Related**: elite-visual-craft, component-architecture, both animation skills, visual-verification.

## animation/

### react-native-animation
- **Purpose**: 60fps RN motion — Reanimated worklets, Moti, Gesture Handler, layout animations, Lottie, Skia; UI-thread discipline.
- **Triggers**: any animated RN UI (micro-interactions, gestures, transitions).
- **Inputs**: motion spec + device rig. **Outputs**: interruptible, on-thread animations verified on mid-tier Android release builds.
- **Depends on**: elite-visual-craft (grammar). **Related**: web-animation, react-native-3d-animation, visual-verification, accessibility-baseline.

### web-animation
- **Purpose**: performant web motion — CSS/WAAPI/GSAP ladder, compositor-only properties, scroll choreography with restraint, reduced-motion.
- **Triggers**: landing-page motion, micro-interactions, scroll storytelling.
- **Inputs**: motion spec. **Outputs**: profiled 60fps animations, CLS-safe, reduced-motion clean.
- **Depends on**: elite-visual-craft. **Related**: react-native-animation, web-3d-animation, accessibility-baseline.

### web-3d-animation
- **Purpose**: Three.js/R3F scenes — GLTF pipelines, scroll-bound cameras, shaders, GPU budgets, mandatory fallbacks.
- **Triggers**: 3D heroes, configurators, immersive scroll pieces.
- **Inputs**: justified 3D concept + assets. **Outputs**: budgeted scene with quality tiers + poster fallback.
- **Depends on**: web-animation (when-not-3D judgment). **Related**: react-native-3d-animation, design-intent.

### react-native-3d-animation
- **Purpose**: mobile 3D/GPU visuals — Lottie→Skia→R3F/expo-gl medium ladder, demand rendering, battery/thermal budget.
- **Triggers**: 3D product views, mascots, shader moments in RN apps.
- **Inputs**: visual concept + device tier map. **Outputs**: tiered experience, render loop provably idle when unused.
- **Depends on**: react-native-animation (thread rules). **Related**: web-3d-animation, mobile-performance.

## mobile/

### react-native-architecture
- **Purpose**: veteran app-level RN structure — Expo vs bare judgment, typed navigation + deep links, native-module seams, New Architecture posture, feature folders, platform-split budget.
- **Triggers**: project start, restructuring, stack decisions.
- **Inputs**: product requirements + native-capability needs. **Outputs**: decision record + seams + structure.
- **Depends on**: component-architecture (screen level below it). **Related**: mobile-performance, offline-first-data, mobile-release-engineering, discovery-spike.

### mobile-performance
- **Purpose**: the four felt moments — cold start, list scroll, transitions, typing — measured on cheap Android release builds; budgets in CI.
- **Triggers**: sluggishness, launch hardening, hot paths.
- **Inputs**: measurement rig + felt-problem report. **Outputs**: before/after numbers per fix, budgets tracked.
- **Depends on**: react-native-architecture (causes often structural). **Related**: react-native-animation, offline-first-data, evidence-based-reporting.

### offline-first-data
- **Purpose**: local-first data layers — offline contracts per data type, durable mutation outbox, idempotent sync, explicit conflict strategy, honest connectivity UX.
- **Triggers**: any app used on flaky networks; client data-layer design.
- **Inputs**: data inventory. **Outputs**: classified contracts + outbox/sync + five-scenario offline smoke suite green.
- **Depends on**: react-native-architecture, api-design (idempotency). **Related**: secrets-hygiene, mobile-performance, safe-data-migration (principles).

### mobile-release-engineering
- **Purpose**: shipping around mobile's three brutal facts (no rollback, human review, ratings permanence) — signed CI builds, staged rollouts with halt gates, OTA within policy, crash symbolication, rejection playbook.
- **Triggers**: store submissions, release pipelines, live-app updates.
- **Inputs**: release candidate + checklists. **Outputs**: boring, gated, recoverable releases.
- **Depends on**: release-readiness (philosophy), secrets-hygiene. **Related**: app-store-optimization, mobile-performance, api-design.

## comedy/ (self-contained domain pack — cross-references stay within this set)

### humor-mechanics
- **Purpose**: why things are funny — incongruity+resolution, benign violation, status play, relief, recognition, pattern-break; the diagnosis layer.
- **Triggers**: analyzing why jokes work/die; designing explanatory course material.
- **Inputs**: a joke + its outcome. **Outputs**: mechanism-named diagnosis + prescription.
- **Depends on**: — . **Related**: all comedy skills (their shared vocabulary).

### joke-writing
- **Purpose**: construction — premise formulas, frame-plant setups, reveal-word-last punchlines, rule of three, tags, callbacks, rewrite-in-volume discipline.
- **Triggers**: writing material, punching up scripts, teaching construction.
- **Inputs**: premise/topic + attitude. **Outputs**: tested, revised jokes with measured hit rate.
- **Depends on**: humor-mechanics. **Related**: sarcasm-and-irony, timing-and-delivery, audience-calibration.

### sarcasm-and-irony
- **Purpose**: the ironic registers (sarcasm, verbal/situational/dramatic irony, satire, parody, deadpan) and the detection contract — markers, commitment, target direction, misread planning.
- **Triggers**: writing/teaching ironic material; diagnosing misfired sarcasm.
- **Inputs**: premise + register + medium. **Outputs**: marker-calibrated ironic material with accepted misread cost.
- **Depends on**: humor-mechanics. **Related**: joke-writing, timing-and-delivery, audience-calibration.

### timing-and-delivery
- **Purpose**: performance — pre-punch beat, post-punch silence, downward inflection, persona commitment, physicality, medium adjustments, riding/recovering the room.
- **Triggers**: performing, coaching delivery, adapting written jokes to speech/video.
- **Inputs**: written material + medium. **Outputs**: beat-checked, live-tested delivery.
- **Depends on**: joke-writing (material contract). **Related**: humor-mechanics, sarcasm-and-irony, comedy-pedagogy.

### audience-calibration
- **Purpose**: fitting material to audience/context — reference maps, taboo distance, teller's license, platform register ladder, proxy testing, line management, cultural transfer.
- **Triggers**: adapting across audiences/platforms; "can we say this here"; cohort tuning.
- **Inputs**: material + audience profile. **Outputs**: calibrated material with written exit lines and accepted-risk record.
- **Depends on**: humor-mechanics (benign violation). **Related**: all comedy skills.

### comedy-pedagogy
- **Purpose**: teaching comedy — recognition→production→performance curriculum, one-variable drills, mechanism-language feedback, laughter-based grading, hit-rate/revision-delta progress measures.
- **Triggers**: designing course content, lessons, exercises, feedback systems.
- **Inputs**: the other five comedy skills as content. **Outputs**: sequenced curriculum + feedback protocol + progress metrics.
- **Depends on**: all five comedy skills. **Related**: (none outside the set, by design).
