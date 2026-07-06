---
name: web-animation
description: Build performant, purposeful animations on websites — CSS transitions/keyframes, the Web Animations API, scroll-driven effects, GSAP/Motion for orchestration, and compositor-only discipline. Use for landing-page motion, micro-interactions, page transitions, and scroll storytelling. React Native has its own skill.
---

# Web Animation

## Purpose
Web motion has a hard budget (16ms/frame, shared with everything else) and a soft one (user patience). The craft is spending both deliberately: compositor-only properties so frames are cheap, and purposeful choreography so motion explains the interface instead of decorating it.

## Workflow
1. **Escalate tooling only as needed**:
   - **CSS transitions**: the default for state changes (hover, open/close, theme) — declarative, interruptible, zero JS.
   - **CSS keyframes**: looping/ambient motion (pulses, spinners, hero accents).
   - **Web Animations API (WAAPI)**: JS-triggered one-shots needing playback control without a library.
   - **Scroll-driven**: CSS scroll-timelines where supported / `IntersectionObserver` for enter-once reveals; GSAP ScrollTrigger when you need pinning, scrubbing, or staged scroll narratives.
   - **GSAP or Motion (Framer Motion)**: multi-element orchestration, layout/FLIP transitions, spring physics, exit animations in React. A library is justified by *choreography*, not by a single fade.
2. **Animate compositor properties only**: `transform` and `opacity` (plus `filter`/`clip-path` with testing). Animating width/top/margin/box-shadow forces layout/paint per frame — fake it with transforms, or FLIP it (measure → invert with transform → play).
3. **Choreograph with intent**: motion should answer "where did this come from / what changed / what can I do" — enter/exit direction consistent with information hierarchy; stagger lists 20–50ms per item (capped: the 30th item doesn't wait 3s); one thing at a time carries attention.
4. **Timing grammar**: 150–250ms micro-interactions, 300–500ms page-level, ease-out on entrance, ease-in on exit, springs for draggable/dismissable. Nothing linear except progress indicators. Hover effects fully reversible mid-flight (CSS transitions give this free; JS must handle it).
5. **Scroll storytelling with restraint**: reveal-on-scroll for rhythm is fine once per section; pinned scrub sequences only when the content *is* the narrative (product tours). Never hijack scroll speed; the wheel belongs to the user.
6. **Respect the floor**: `@media (prefers-reduced-motion: reduce)` swaps movement for opacity and kills parallax/autoplay — a site-wide rule, not per-component garnish (`frontend/accessibility-baseline`). No motion on content the user is trying to read.
7. **Measure before shipping**: DevTools Performance panel — no layout thrash (purple storms) during animation; frames under 16ms on a mid-range phone with CPU throttling; `will-change` only on elements about to animate, removed after (blanket `will-change` eats memory and defeats itself).

## Example
Landing page for a comedy-learning app: hero headline enters with a 400ms ease-out rise+fade; feature cards reveal once via IntersectionObserver with 40ms stagger; the "timing is everything" section uses one GSAP pinned scrub where a joke's beat marks light up as you scroll (content IS the narrative); reduced-motion collapses everything to fades; profiled at 60fps on a throttled mid-range phone.

## Anti-patterns
- Everything-animates syndrome: 14 elements sliding in from 5 directions — motion budget spent on noise, attention carried nowhere.
- jQuery-era `animate()` or per-frame `top/left` JS — layout thrash as a lifestyle.
- Scroll-jacking, autoplaying parallax soup, or animations that delay content the user came for (the 3s unskippable hero).
- `transition: all` — animates properties you never intended, including layout ones.
- Installing GSAP for one fade; conversely, hand-rolling FLIP math the library gives you.

## Failure modes
- **Smooth on your machine, janky on phones**: you profiled unthrottled — always test with 4–6x CPU throttle or real mid-range hardware.
- **Animation-on-mount storms** (SPA route change fires 40 entrance animations): gate by viewport intersection, animate only what's visible.
- **Layout shift disguised as animation** (content jumps when the animated element finally loads): reserve space; animate within reserved bounds (CLS is also an SEO metric).

## Verification
DevTools frame profile during each animation (no red/purple storms, <16ms frames, throttled); reduced-motion pass checked; mid-flight reversal (hover in/out fast) clean; CLS unaffected.

## Success criteria
Motion demonstrably explains the UI (direction/hierarchy consistent), holds 60fps on throttled hardware, and disappears gracefully under reduced-motion.

## Exit criteria
Target interactions verified in the profiler and shipped. Motion *direction* (what should move and why) is `ui-ux/design-intent` / `ui-ux/elite-visual-craft` territory.

## Related skills
- Motion grammar/timing → `ui-ux/elite-visual-craft`. Reduced-motion + no-motion-on-reading-content → `frontend/accessibility-baseline`. Evidence → `ui-ux/visual-verification`. Component structure for animated React UI → `frontend/component-architecture`. Mobile-native equivalent → `animation/react-native-animation`.

## Meta
- **Why it exists**: web motion has its own performance model (compositor, layout thrash, CLS) and tool ladder that neither RN animation nor general frontend skills cover.
- **Why separate from react-native-animation**: different runtimes, different failure physics (threads vs layout), different tools.
- **Activation frequency**: high in website work.
- **Overlaps**: choreography principles shared with elite-visual-craft by reference; scroll-narrative restraint echoes design-intent's usability-wins rule.
