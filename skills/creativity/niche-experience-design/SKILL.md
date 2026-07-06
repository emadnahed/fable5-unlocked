---
name: niche-experience-design
description: Translate an app's niche into its interface — derive a creative direction from the domain's emotional core (comedy, religion, wellness, finance...), then drive it through every component and screen so the UI itself convinces users they're in the right place. Use when designing or redesigning screens for a domain-flavored product. Generic ideation is creative-thinking; execution polish is elite-visual-craft.
---

# Niche Experience Design

## Purpose
A comedy-learning app that looks like a generic course platform has already told users it doesn't understand comedy. The niche must live *in the interface* — its rhythm, metaphors, color emotion, microcopy, and motion — not just in the content. This skill owns the pipeline from "what does this domain feel like" to "a shipped screen a user finds outstanding and unmistakably *of* the niche," composing the creativity and design skills into one flow.

## The pipeline
1. **Extract the niche's emotional core** (creative divergence via `creativity/creative-thinking`): what does the domain's best real-world experience feel like? Comedy = a live room: timing, anticipation, spotlight, laughter as reward. Religion = sanctuary: reverence, ritual, quiet, light. Write the core as 3 steering words + one scene ("a small comedy club, lights down, mic hot"). This scene is the design's source of truth.
2. **Mine the domain's native visual language**: every niche has one — comedy's marquees, stage spotlights, brick walls, cue cards, laugh meters; religion's arches, candlelight, gold-on-deep tones, geometric patterns, calligraphy. List 10+ artifacts, then *transpose, don't decorate*: borrow the structure and feeling (spotlight = focus states; cue card = lesson card), never paste clip-art of the artifact.
3. **Set the experiential rules the flow must obey** (this is where niche meets UX principles):
   - Map the user's journey and assign each step an emotional beat from the domain (comedy course: setup → anticipation → punchline → applause maps to lesson intro → drill → reveal → streak celebration).
   - The domain's own mechanics become interaction mechanics: a comedy app teaches timing, so *the UI itself has timing* — reveals that hold a beat, feedback that lands like a punchline. A religious app values ritual, so entry/exit moments get ceremonial pacing, not toast notifications.
4. **Craft the components from the direction** (with `frontend/component-architecture` for structure): every recurring component gets a niche-native answer — what is a progress bar in this world? (Comedy: a crowd-warmth meter. Faith: a candle filling with light.) What is an empty state? An error? Each component answers "how would this domain say it," including microcopy in the domain's voice.
5. **Compose the screen with hierarchy first, flavor second** (`ui-ux/design-intent` rules apply fully): one primary action, honest type ramp, spacing rhythm — the niche flavor rides ON a correct layout; flavor over broken hierarchy convinces no one. Usability principles are never traded for theme.
6. **Verify the conviction, not just the pixels**: alongside `ui-ux/visual-verification`, run the niche test — show the screen for 5 seconds to someone cold: can they name the app's domain AND its feeling? If they say "some course app," the transposition failed; return to step 2.
7. **Finish at flagship polish** (`ui-ux/elite-visual-craft`): the last 10% matters double in niche design — a spotlight effect with cheap edges reads as costume, not club.

## Example
Comedy-learning app, lesson screen: core scene = "open-mic night." Layout: dark stage-warm background (not black — bar-light amber), lesson card lit like a cue card in a spotlight ellipse; the drill's answer reveal *holds a beat* then snaps in (timing as interaction); correct answers get a rising laugh-meter with a short crowd-murmur haptic; streak = "nights on stage"; error state microcopy in the domain's voice ("Tough crowd. Same bit, new angle?"); hierarchy check passes (one primary CTA), 5-second cold test returns "comedy... something about performing?" — conviction verified.

## Anti-patterns
- **Theme-packing**: pasting domain clip-art (mic emoji, praying hands) onto a generic layout — decoration is not transposition, and users read it as pandering.
- Flavor that fights function: a "mystery reveal" pattern on the settings screen; ceremonial pacing on a 40-times-a-day action. Emotional beats map to the journey, not to every pixel.
- One steering scene, forgotten by screen four — the direction document exists to be re-read before each new screen (consistency IS the world-building).
- Borrowing another niche's premium look because it's proven (a meditation app's calm gradients on a comedy app kills the energy the domain needs).
- Testing conviction only on teammates who built it — they can no longer see it cold.

## Failure modes
- **The niche's native language is visually loud** (comedy's neon, religion's ornament) and swallows readability: cap flavor at the surface layers (background, accents, celebration moments) and keep the reading layer (type, contrast, spacing) strictly disciplined.
- **Multi-audience niches** (one religion app, many traditions; comedy spanning stand-up to satire): pick the *shared* emotional core, and let sub-flavors live in content and moments rather than forking the whole design language.
- **Novelty components confusing users** (the crowd-warmth meter nobody parses): niche-native components still need instant legibility — when the 5-second test says "beautiful but what is it," fall back one step toward convention and re-flavor.

## Verification
The 5-second cold test names domain + feeling; hierarchy audit passes independently of flavor; each screen traces its choices to the steering scene; every recurring component has a domain-voiced answer including empty/error states; polish pass done.

## Success criteria
Users describe the app as feeling "made for" the niche; screens are simultaneously outstanding (craft) and convincing (domain conviction); no screen would survive transplant into a generic app unnoticed.

## Exit criteria
Direction document + component vocabulary + screens shipped and conviction-tested. New screens reuse the established vocabulary — reopening the direction requires new information, not new mood.

## Related skills
- Divergence machinery → `creativity/creative-thinking` (this skill aims it at experience design). Layout/hierarchy law → `ui-ux/design-intent`. Final polish → `ui-ux/elite-visual-craft`. Structure → `frontend/component-architecture`. Motion beats → `animation/react-native-animation` / `animation/web-animation`. Evidence → `ui-ux/visual-verification`. (For a comedy-teaching product, the domain expertise itself lives in the `comedy/` set — this skill translates it into interface.)

## Meta
- **Why it exists**: the gap between "well-designed app" and "app that convinces users it owns its niche" is a distinct, repeatable pipeline (core → language → rules → components → conviction test) that neither pure ideation nor pure craft covers.
- **Why separate**: creative-thinking generates options domain-agnostically; design-intent enforces hierarchy; this skill owns the *domain-to-interface translation* and its conviction test.
- **Activation frequency**: high for product design work on domain-flavored apps.
- **Overlaps**: composes five other skills by reference; owns only the translation pipeline and the 5-second conviction test.
