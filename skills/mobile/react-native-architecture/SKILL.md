---
name: react-native-architecture
description: Structure React Native apps the way a 12+-year mobile veteran would — Expo vs bare judgment, navigation architecture, native module boundaries, New Architecture readiness, project layout, and the platform-split decisions that keep a codebase healthy for years. Use when starting, restructuring, or making stack decisions in an RN app. Screen-level component design lives in frontend/component-architecture.
---

# React Native Architecture

## Purpose
RN's expensive mistakes are architectural and made in week one: the wrong Expo/bare call, navigation state married to business state, native code smeared through JS, platform forks everywhere. A veteran's value is knowing which decisions are reversible (most) and which will be excavated years later (these). This skill encodes those calls.

## Core decisions
1. **Expo vs bare — decide by native-code reality, not fashion**: modern Expo (dev clients + config plugins + EAS) covers most apps including ones with custom native modules; going bare is justified by deep native integration (custom SDKs with intricate build steps, brownfield embedding in an existing native app). The veteran default is Expo with dev clients, escaping via `prebuild` only when a config plugin genuinely can't express the need — and knowing that ejecting is one-way in practice.
2. **Navigation is infrastructure — treat it like one**: React Navigation (or expo-router on top of it) with: typed route params from day one (untyped params are runtime crashes deferred); deep links designed with the nav tree, not bolted on (every screen reachable by URL = every screen restorable, testable, shareable); auth as a top-level state switch, not `navigate('Login')` sprinkled everywhere; navigation state never used as app-state storage.
3. **Layered project structure by feature, not by file type**: `features/<domain>/` holding its screens/hooks/api/state together beats `screens/ + components/ + utils/` piles — features stay deletable, teams stay unblocked. Shared kernel (`ui/`, `lib/`, design tokens) extracted only when 2+ features prove the need (the second-use rule).
4. **Native modules behind a JS boundary you own**: every native capability (camera, IAP, health data) gets a thin app-owned wrapper module — the app imports `lib/purchases`, never `react-native-iap` directly. Swapping vendors, mocking in tests, and surviving library abandonment (an RN fact of life) all live in that seam.
5. **New Architecture posture**: new apps start Fabric/TurboModules-enabled (the ecosystem default now); existing apps migrate deliberately — audit dependencies for compatibility first (the blocker is always a lagging library, not your code). Interop layers exist; plan the migration as `planning/task-decomposition` work, not a version-bump gamble.
6. **Platform splits, minimized and centralized**: prefer one codepath with platform-aware tokens (spacing, shadows, haptics) over `Platform.OS` conditionals scattered through screens; `.ios.tsx`/`.android.tsx` files for genuinely divergent UI; a documented list of *why* each split exists. Every fork doubles test surface — forks are debt, budget them.
7. **State architecture by lifetime** (mobile-specific layer on `frontend/component-architecture`): server cache (react-query etc.) / persistent local (MMKV/SQLite via a storage abstraction) / session UI state — each with an owner. AsyncStorage for anything hot or large is a veteran red flag (slow, unencrypted, size-limited).
8. **Version discipline**: RN upgrades are projects, not chores — track the upgrade-helper diff, upgrade one minor at a time, never ride more than ~2 versions behind (the compounding cost curve is brutal). Lockstep the trio: RN ↔ key native libs ↔ Expo SDK where applicable.

## Example
Comedy-learning app, greenfield: Expo + dev client + EAS (needs audio recording — covered by config plugin); expo-router with typed params and deep links to every lesson (`app://lesson/42` works from day one); `features/lessons`, `features/drills`, `features/profile`; recording behind `lib/recorder` wrapper; New Architecture on; MMKV for streak/progress persistence behind `lib/storage`; two platform splits total, both documented (haptics API, audio session config).

## Anti-patterns
- Ejecting to bare in week one "for flexibility" nobody has needed yet — you just hired yourself as a full-time native build engineer.
- Navigation params carrying whole objects (stale data + non-serializable = broken state restore); pass IDs, look up data.
- Vendor imports scattered across 40 files, discovered the day the library is abandoned.
- The `utils/` landfill and `components/` flea market as the entire architecture.
- Riding RN 0.68 in a 0.7x world because "upgrades are risky" — the risk was compounding while you waited.

## Failure modes
- **A dependency blocks the New Architecture / SDK upgrade**: the wrapper seam (rule 4) is the mitigation — swap or fork behind it; without the seam, this failure rewrites your app.
- **Deep links added late** collide with an unplanned nav tree: retrofit = redesigning navigation; this is why links are designed with the tree (rule 2).
- **Expo constraint discovered mid-project**: check the specific native need against config-plugin coverage during `unknowns/discovery-spike`, before committing — not after three months of Expo-shaped code.

## Verification
Architecture review checklist: every native lib behind an owned wrapper; routes typed and deep-linkable; features deletable without cross-feature surgery; platform-split inventory ≤ handful, each justified; dependency audit green for the current RN/Expo target; fresh clone → running app in documented steps.

## Success criteria
Two years in: upgrades are routine, vendors have been swapped without screen changes, new features land as new folders, and no decision from week one requires excavation.

## Exit criteria
Decisions made, seams in place, structure documented in the repo. Screen-level composition → `frontend/component-architecture`; performance → `mobile/mobile-performance`; shipping → `mobile/mobile-release-engineering`.

## Related skills
- `frontend/component-architecture` (this skill is the app-level layer above it), `mobile/mobile-performance`, `mobile/offline-first-data`, `mobile/mobile-release-engineering`, `animation/react-native-animation`, `unknowns/discovery-spike` (Expo-constraint checks), `architecture/system-design` (backend boundaries).

## Meta
- **Why it exists**: RN's costliest failures are week-one structural calls that generic frontend skills don't cover — the veteran judgment layer.
- **Why separate**: app-level architecture (navigation, native seams, Expo posture) vs screen-level component design are different altitudes.
- **Activation frequency**: high at project start / restructure; consulted throughout.
- **Overlaps**: state-lifetime rules extend (not restate) component-architecture's; boundary noted.
