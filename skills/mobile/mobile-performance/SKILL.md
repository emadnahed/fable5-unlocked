---
name: mobile-performance
description: Make React Native apps fast where users feel it — cold start, list scrolling, navigation transitions, memory, bundle size, and battery — using measurement-first veteran discipline on real devices. Use when an app feels slow, before launch hardening, or when building known hot paths (large lists, heavy screens). Animation-specific jank lives in animation/react-native-animation.
---

# Mobile Performance

## Purpose
Mobile performance is felt in four moments: app open, list scroll, screen transition, and typing. Users forgive none of them, and app-store reviews price them in. The veteran discipline is: measure on a cheap Android in release mode, fix the biggest felt problem, re-measure — never optimize from vibes or from an M-series simulator.

## Workflow
1. **Establish the measurement rig first**: mid/low-tier Android (the honest device), release build, and the toolkit — RN DevTools/profiler for JS, Android Studio Profiler / Xcode Instruments for native, `react-native-performance` marks for startup metrics. A number you can't reproduce isn't a baseline.
2. **Cold start — the first impression budget** (~<2s felt as fast):
   - Defer everything deferrable: heavy SDK inits (analytics, IAP) after first frame, not before; lazy-require heavy screens; inline-requires enabled (Hermes default posture).
   - Hermes on (startup + memory is its whole point); measure TTI with performance marks, not stopwatch feel.
   - The splash-to-interactive gap is where apps lie to themselves — measure to *interactive*, not to first pixel.
3. **Lists — where RN reputations die**: FlashList (or FlatList tuned) for anything over a screenful; stable `keyExtractor`, memoized row components with tight prop surfaces, `getItemLayout`/estimated sizes so the list never measures mid-scroll; images in rows sized+cached (`expo-image`/FastImage); no anonymous closures re-created per row per render. Blank-cell-on-fling is the metric: eliminate it on the honest device.
4. **Re-render hygiene — the JS-thread tax**: profile which components render on each interaction (React DevTools highlight); fix with memoization *where measured*, selector-based state reads (subscribe to slices, not stores), and context splitting (one giant context = every consumer renders on any change). Rule: fix the architecture causing 200 renders before memoizing 200 components.
5. **Navigation transitions**: heavy screens mount lazily; defer data-fetch-triggered renders until after the transition (`InteractionManager`/`useAfterInteractions`) so the push animation never competes with mounting; freeze offscreen screens (react-freeze via React Navigation) in deep stacks.
6. **Memory and leaks**: subscriptions/listeners cleaned on unmount (the #1 RN leak); image cache bounded; profiler-verified stable memory across a 10-minute session and repeated mount/unmount cycles — mobile OSes kill leaky apps silently, which users experience as "the app forgot everything."
7. **Bundle and asset weight**: audit with source-map-explorer; kill duplicate/heavy deps (moment → date-fns/dayjs class of swaps); compress and correctly-size images (the 3MB onboarding PNG is a classic); app-size budget tracked per release — download size is a conversion metric on Play.
8. **Battery/background**: no timers/location/sockets running beyond need; background work batched; the overheating-phone bug class from `animation/react-native-3d-animation` applies to any always-running work.

## Example
"App feels sluggish" on the comedy app: rig = Moto G-class, release build. Measured: TTI 4.1s (analytics + IAP init before first frame → deferred: 2.3s); lesson list blanks on fling (FlatList unmemoized rows → FlashList + memo + expo-image: clean); typing lag in the joke editor (draft synced to global store per keystroke → local state, debounced persist: fixed). Each fix has a before/after number on the same device.

## Anti-patterns
- Optimizing from the iOS simulator on an M3 — it hides every problem this skill exists for.
- Blanket `React.memo`/`useCallback` on everything as prophylaxis — complexity tax without measurement, and often no effect.
- "It's RN, it's just slow" — a tuned RN app is indistinguishable to users; unmeasured resignation is the actual bottleneck.
- Pagination-free screens that load 2,000 rows because the API allowed it.
- Perf sprint once, never watched again — budgets without regression tracking decay in one quarter.

## Failure modes
- **Fixed the profile, not the feeling**: you optimized a hot function users never wait on — always start from the four felt moments, work backward to the code.
- **Perf regression smuggled in by a dependency update**: startup/size budgets checked in CI (bundle-size diff per PR) catch what review can't.
- **Android-only jank ignored because the team carries iPhones**: the honest-device rule is organizational, not technical — put the cheap Android in the definition of done.

## Verification
Before/after numbers on the honest device in release mode for each fix; the four felt moments pass (TTI < budget, fling without blanks, transitions un-stuttered, typing latency imperceptible); memory stable over a 10-minute session; bundle-size delta reported per release.

## Success criteria
Users on median hardware describe the app as fast; the budgets live in CI; no optimization exists without its measurement.

## Exit criteria
Felt problems fixed and budgeted; ongoing regression watch is `lightweight-automation`-grade CI work, not a standing project.

## Related skills
- Animation-frame jank → `animation/react-native-animation` (UI-thread discipline). Architecture causes (state design, context shape) → `mobile/react-native-architecture` + `frontend/component-architecture`. Startup work deferral interacts with `mobile/offline-first-data` hydration. Measurement honesty → `verification/evidence-based-reporting`.

## Meta
- **Why it exists**: mobile perf is the top review-score driver and the domain where veteran measurement discipline most separates outcomes.
- **Why separate**: felt-moment budgets, device rigs, and list/startup mechanics are mobile-specific; neither animation nor architecture skills own them.
- **Activation frequency**: high — hot paths during build, hardening before launch.
- **Overlaps**: thread rules referenced from react-native-animation, not restated.
