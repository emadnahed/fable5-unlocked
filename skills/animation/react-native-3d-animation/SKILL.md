---
name: react-native-3d-animation
description: Build 3D and GPU-drawn animated experiences in React Native (Expo or bare CLI) — React Three Fiber via expo-gl, Skia shaders and drawing, 3D model viewers, and the mobile GPU/battery budget. Use for 3D product views, animated 3D mascots/illustrations, shader effects, and immersive app moments. 2D view animation belongs to react-native-animation.
---

# React Native 3D Animation

## Purpose
Mobile 3D runs on a thermally-throttled GPU attached to a battery, inside an app users keep open for minutes. The web-3D mindset ("own the render loop, always") must be inverted: render only when something changes, degrade early, and prefer the cheapest medium that achieves the visual — often a Skia shader or a Lottie file impersonating 3D beats a real scene.

## Workflow
1. **Choose the cheapest sufficient medium** (most 3D-looking things don't need a scene graph):
   - **Lottie** — designer-authored "3D-looking" motion (rotating badges, character turns) exported as JSON: 90% of the effect, 1% of the cost. Check this first.
   - **Skia (`@shopify/react-native-skia`)** — GPU-drawn 2.5D: gradients, glows, shader-based depth effects, animated meshes/particles; integrates with Reanimated shared values so gestures drive shaders on the UI thread. The sweet spot for "premium GPU visuals" in RN.
   - **React Three Fiber + `expo-gl`** (works in Expo and bare) — a real Three.js scene when the content is genuinely spatial: product you rotate, 3D mascot with skeletal animation, spatial data. drei support is partial on native; test each helper.
   - **Native model viewers / SceneKit-Filament bridges** — single-model "view this object in 3D" cases where a full scene graph is overkill.
2. **Assets on a mobile budget**: GLB with Draco/meshopt, textures ≤1024² (512² usually reads fine at phone size), poly counts an order of magnitude below web comfort. Total 3D payload measured in hundreds of KB, not MB — it ships inside the app bundle or must download on cellular.
3. **Render on demand, not by default**: static-until-touched scenes use `frameloop="demand"` + `invalidate()` on interaction; continuous loops only while the experience is foregrounded and visible — pause on navigation-away, app-background, and offscreen (the render loop that keeps running is a battery-drain bug users *will* review you for).
4. **Drive scene animation from gestures the RN way**: Gesture Handler → shared values → (via the R3F/Skia bridge) rotation/uniforms — keeping interaction on the UI thread; inertia via `withDecay` for flick-to-spin. Never route per-frame gesture data through React state.
5. **Skeletal/authored animation via GLTF clips** (Blender-authored, `useAnimations`), triggered by app events — code triggers, animators author, same as web.
6. **Thermal and tier discipline**: cap DPR (~2), no shadows by default, no postprocessing on mobile, instancing for repetition; detect low-end devices and drop to the Lottie/static fallback tier. Reduced-motion honored (`frontend/accessibility-baseline`).
7. **Verify on real hardware, release build**: a mid-tier Android for frame rate, an older iPhone for thermals — 10 minutes of use shouldn't make the phone warm. The simulator's GPU lies twice (too fast, wrong driver).

## Example
A comedy-app "trophy" moment: first pass = Lottie of the rotating trophy (ships in a day, 40KB). Premium pass = R3F/expo-gl GLB trophy (300KB, Draco) that flick-spins via Gesture Handler → shared value with `withDecay`, `frameloop="demand"` so it renders only while moving, confetti as a Skia shader driven by the same shared value; backgrounding pauses everything; old-device tier falls back to the Lottie. Verified cool-to-touch after 10 minutes on an iPhone 11.

## Anti-patterns
- Reaching for a Three.js scene when a Lottie export or Skia shader achieves the visual — the medium ladder exists to be climbed from the bottom.
- A continuously-running render loop behind a screen the user left.
- Web-sized assets ("it's only 8MB") in an app bundle or over cellular.
- Per-frame `setState` bridging gesture → scene (double sin: RN thread rule + R3F render rule).
- Shipping 3D that was only ever run in the iOS simulator.

## Failure modes
- **Works in Expo Go, breaks in the build** (or vice versa): GL and Skia are native modules — verify on development/release builds, and align versions with the Expo SDK; bare CLI needs the native linking checked.
- **Thermal throttling makes minute-5 janky though minute-1 was smooth**: your budget is sustained, not peak — reduce steady-state work (demand rendering, lower DPR) rather than chasing peak FPS.
- **Battery complaints in reviews**: almost always the never-pausing loop — audit every mount/unmount/focus path.

## Verification
Release build on mid-tier Android + older iPhone: sustained frame rate during interaction, render loop provably paused when idle/backgrounded (profiler shows zero GPU activity), payload size counted, fallback tier exercised, device temperature sane after 10 minutes.

## Success criteria
The 3D moment feels premium on median devices, costs nothing when not in use, and silently degrades to a lighter tier on weak hardware.

## Exit criteria
Experience verified across tiers and shipped. Scene-graph deep work and asset authoring pipelines exceed this skill's scope.

## Related skills
- 2D RN motion + thread rules → `animation/react-native-animation` (this skill inherits its thread discipline). Web 3D counterpart → `animation/web-3d-animation`. Design justification → `ui-ux/design-intent`; polish grammar → `ui-ux/elite-visual-craft`; evidence → `ui-ux/visual-verification`; reduced-motion → `frontend/accessibility-baseline`.

## Meta
- **Why it exists**: mobile 3D inverts web-3D's assumptions (demand rendering, battery/thermal budget, medium ladder) — following web habits on mobile produces battery-drain bugs.
- **Why separate from react-native-animation**: scene graphs, GL contexts, and asset pipelines are a different toolchain from view/transform animation.
- **Activation frequency**: low — signature moments.
- **Overlaps**: thread discipline referenced from react-native-animation, not restated.
