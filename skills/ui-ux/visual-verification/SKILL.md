---
name: visual-verification
description: Verify UI changes by rendering and looking — screenshots at relevant viewports, real interaction, comparison against intent — not by code inspection or DOM assertions alone. Use after any change that affects what users see: layout, styling, components, themes, responsive behavior.
---

# Visual Verification

## Purpose
UI code has a property backend code doesn't: it can be 100% logically correct and still look broken — overflow, overlap, invisible-on-dark, 4px misalignment that reads as sloppy. The only test for "looks right" is looking. An agent that ships UI it never rendered is guessing in public.

## Workflow
1. **Render the real thing**: run the dev server / simulator and load the actual screen changed — not a Storybook story of an unrelated state, not a unit test of the component's props.
2. **Screenshot at the sizes that matter**: the primary target first (mobile viewport for a mobile app), then the breakpoints the change could plausibly break. Set the viewport explicitly; a desktop-sized screenshot of a mobile app verifies nothing.
3. **Compare against intent, element by element**: the mockup/description vs the render — spacing, alignment, type scale, color, image aspect. Name each delta; "looks close" is not a comparison.
4. **Exercise the states, not just the default**: hover/press, loading, empty, error, long-content (the 40-character name), dark mode if the app has one. Most visual bugs live in non-default states.
5. **Scroll**: verify the element in its page context — above-the-fold screenshots miss the broken thing at 900px.
6. **Check the console while you're there**: render-loop warnings, failed asset loads, layout-thrash logs are visual bugs in incubation.
7. **Attach the evidence**: the screenshot(s) demonstrating the result are part of the completion report.

## Example
Changed a dashboard card's aspect ratio: render at 390×844, screenshot the card in page context, confirm the card is ~227px not 717px (measure, don't eyeball, when the bug was quantitative), then dark mode, then one long-username state. Three screenshots in the report.

## Anti-patterns
- "The styles are correct so it renders correctly" — the exact inference this skill exists to ban.
- Verifying a mobile app only in a desktop browser window.
- Screenshotting the wrong region and reporting success (verify the screenshot actually shows the changed element).
- Fixing blind: making CSS changes in a loop without re-rendering between iterations.

## Failure modes
- **Stale bundle**: the screenshot shows the old code — confirm the dev server picked up the change (touch a visible sentinel if unsure).
- **Environment-only rendering differences** (web vs native, browser vs webview): verify on the platform the users use, or state which platform the evidence covers.

## Verification
Every claimed visual outcome has a screenshot showing it; quantitative claims (heights, spacing) were measured.

## Success criteria
The report's screenshots would convince a designer who can't run the code.

## Exit criteria
Target states verified and evidence attached → `verification/evidence-based-reporting`. Aesthetic *quality* judgments (is it good, not just as-specified) → `ui-ux/design-intent`.

## Related skills
- The UI branch of `verification/verify-before-done`; bugs found route to `debugging/reproduce-first`; taste → `ui-ux/design-intent`.

## Meta
- **Why it exists**: skipping the render is the dominant failure mode of agent-built UI.
- **Why separate**: verification machinery (viewports, states, evidence) is substantial and irrelevant to non-UI work.
- **Activation frequency**: high in frontend work.
- **Overlaps**: none requiring merge; design-intent judges what this observes.
