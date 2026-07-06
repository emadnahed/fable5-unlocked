---
name: react-native-animation
description: Build smooth, native-feeling animations in React Native (Expo or bare CLI) — Reanimated worklets, gesture-driven motion, layout transitions, Lottie/Skia, and 60fps discipline on the UI thread. Use for any animated RN UI: micro-interactions, screen transitions, gesture interactions, animated illustrations. Web animation has its own skill.
---

# React Native Animation

## Purpose
RN animations fail differently than web ones: the JS thread is busy, so anything animated *from* it stutters the moment the app does real work. The entire craft reduces to one law — **animations run on the UI thread, driven by native values, never by re-renders** — plus knowing which tool implements that law for each job.

## Workflow
1. **Pick the tool by job, not habit**:
   - **Reanimated** (v3+): the default for everything interactive — shared values + worklets run on the UI thread; `withSpring`/`withTiming` for transitions; works identically in Expo and bare CLI.
   - **Moti**: declarative sugar over Reanimated (`<MotiView from/animate/exit>`) — the fastest way to ship mount/unmount/state animations with Reanimated's performance; ideal for skeleton loaders and presence transitions. Drop to raw Reanimated when gestures or derived values enter.
   - **Gesture Handler + Reanimated**: anything finger-driven (drag, swipe-to-dismiss, pull-to-refresh, bottom sheets) — gesture events feed shared values directly, zero JS-thread round-trips.
   - **Layout animations** (Reanimated's `entering`/`exiting`/`layout` or `LayoutAnimation`): list insertions/removals and size changes — declare, don't hand-animate.
   - **Lottie**: designer-authored vector animations (onboarding, success states, mascots) — a JSON file, not weeks of code.
   - **Skia (`@shopify/react-native-skia`)**: custom drawn/shader animations (charts, breathing visualizations, particle effects) beyond what views can express.
   - **Core `Animated` with `useNativeDriver: true`**: acceptable for simple opacity/transform when adding Reanimated isn't warranted — but native driver only supports transform/opacity, which is a hint about what's cheap.
2. **Animate only compositor properties**: `transform` (translate/scale/rotate) and `opacity`. Animating width/height/top/left/padding triggers layout every frame — reach for transforms that fake it, or layout animations that batch it.
3. **Keep worklets pure and on-thread**: no `console.log`-driven logic, no JS-object access inside worklets; cross the bridge deliberately via `runOnJS` only at interaction endpoints (e.g. commit the dismissal after the swipe completes).
4. **Derive, don't duplicate**: one shared value (gesture position, scroll offset) drives many properties via `useDerivedValue`/`interpolate` — parallax, header collapse, and fade all reading one scroll offset stays perfectly in sync.
5. **Respect motion grammar** (timings from `ui-ux/elite-visual-craft`): springs for gesture-released motion (velocity carries through — pass the gesture velocity into `withSpring`), timing curves for choreographed transitions; everything interruptible — a new gesture mid-animation retargets, never queues.
6. **Honor `prefers-reduced-motion`** (`useReducedMotion` in Reanimated) — replace large movements with fades; keep tiny functional feedback.
7. **Profile on a low-end Android device, release build**: the perf monitor's UI-thread FPS is the number that matters. Dev-mode + iOS simulator hides every problem users will feel.

## Example
Respira's breathing circle: one shared value looping 4s-in/4s-out via `withRepeat(withTiming)`; scale and glow-opacity both derived from it via `interpolate`; the "hold" gesture pauses by canceling into `withSpring` at current value (interruptible); reduced-motion swaps scale for opacity pulses; verified at 60fps UI-thread on a mid-range Android in release mode.

## Anti-patterns
- Driving animation with `useState`/`setInterval` — a re-render per frame is the canonical RN jank generator.
- `useNativeDriver: false` on transform/opacity animations "because it errored" — the error was telling you the property choice is wrong.
- Animating layout properties frame-by-frame instead of transforms or declared layout transitions.
- Chained `setTimeout` choreography — use `withDelay`/`withSequence`; timeouts drift and die on the JS thread.
- Judging smoothness in dev mode on an iPhone 15 Pro.

## Failure modes
- **Jank only under load** (animation smooth until data fetch lands): confirms JS-thread contamination — audit what's crossing threads per frame; move it into worklets or derived values.
- **Gesture and animation fighting** (jump on release): the spring didn't receive the gesture's velocity, or the gesture didn't start from the animated current value.
- **Expo vs bare drift**: Reanimated/Gesture Handler need version alignment with the Expo SDK; on bare CLI, the babel plugin and (pre-Fabric) native setup are the classic silent-failure install steps.

## Verification
Release build on a low/mid-tier Android: UI-thread FPS ≥ 55 during the animation *while* triggering JS work (navigation, fetch); gesture interruption mid-animation retargets cleanly; reduced-motion path checked. Screenshot/screen-record evidence per `ui-ux/visual-verification`.

## Success criteria
Motion indistinguishable from a native flagship app on mid-tier hardware — no first-run stutter, no gesture-release jumps, no dropped frames under load.

## Exit criteria
Target interactions verified at frame-rate on device. Motion *design* questions (what should move, how it should feel) belong to `ui-ux/elite-visual-craft` / `ui-ux/design-intent`.

## Related skills
- Motion grammar and timing values → `ui-ux/elite-visual-craft`. Evidence loop → `ui-ux/visual-verification`. Reduced-motion floor → `frontend/accessibility-baseline`. State/ownership of animated components → `frontend/component-architecture`. Web equivalent → `animation/web-animation`. 3D scenes → `animation/react-native-3d-animation`.

## Meta
- **Why it exists**: RN animation is a specialized toolchain (worklets, thread discipline, tool selection) that general frontend skills can't carry without bloating.
- **Why separate from web-animation**: the constraint sets don't transfer — threads/worklets/native-driver vs compositor/rAF/scroll-timelines.
- **Activation frequency**: high in RN app work.
- **Overlaps**: timing/easing values shared with elite-visual-craft by reference.
