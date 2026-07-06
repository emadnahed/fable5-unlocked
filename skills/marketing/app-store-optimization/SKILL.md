---
name: app-store-optimization
description: Grow organic app installs on the Apple App Store and Google Play — keyword-driven metadata, conversion-optimized listings, ratings velocity, and deliberate update cadence for visibility. Use when publishing an app for the first time, refreshing a listing, or planning updates partly for discoverability. Paid UA campaigns are out of scope.
---

# App Store Optimization (ASO)

## Purpose
Store search is the largest free install channel, and it's an algorithm you can address deliberately: keywords you rank for, a listing that converts impressions, and freshness/ratings signals you control. Most indie listings lose installs to fixable metadata, not to product quality.

## Workflow
1. **Keyword research before writing a word of metadata**: list the problems users type ("quit smoking", "breathing exercises", "smoke free tracker"), check autocomplete on both stores, note competitor title keywords. Rank candidates by relevance × volume × winnability (a small app can win "quit smoking coach", not "health").
2. **Place keywords where each store weighs them**:
   - **iOS**: title (30 chars, heaviest) → subtitle (30) → keyword field (100 chars, no spaces after commas, no duplicates of title words, no plurals of included words).
   - **Play**: title (30) → short description (80, indexed + conversion-critical) → long description (natural 2–3x repetition of core terms; keyword-stuffing is penalized).
3. **Design the listing for the 3-second decision**: first two screenshots carry the value proposition as short overlay copy readable at thumbnail size — outcome first ("30 days smoke-free"), features later. First screenshot ≠ login screen, ever.
4. **Ratings are a ranking input, so engineer the ask**: trigger the native review prompt at a moment of achieved value (streak milestone, completed session), never at first launch or after a crash. Respond to negative reviews — on Play, replies visibly convert 1-stars into edits.
5. **Use update cadence as a visibility instrument**: stores favor freshness; a meaningful update every 2–4 weeks (with real release notes humans read — lead with the user-visible change) beats a perfect release twice a year. First-time publishing and major updates are also your window for feature/editorial consideration — submit the store's featuring form with strong artwork when you genuinely have something new.
6. **Localize the metadata for your top 3–5 store countries** even before localizing the app — metadata localization alone shifts ranking in those stores.
7. **Measure, then iterate one variable at a time**: store analytics (impressions → product page views → installs) tells you whether the problem is ranking (impressions low) or conversion (views high, installs low). Change screenshots OR title, not both, per cycle. On Play, use built-in listing experiments.

## Example
Quit-smoking app first publish: title "Respira: Quit Smoking Tracker"; subtitle "Breathe, track smoke-free days"; iOS keyword field targets craving/cigarette/nicotine/habit variants; screenshot 1 = day-counter hero with "Your smoke-free streak, beautifully tracked"; review prompt fires at the 7-day milestone; a real update ships every 3 weeks with human release notes; keyword rank + conversion checked per cycle.

## Anti-patterns
- Writing metadata from your feature list instead of user search language.
- Screenshot decks that are unreadable UI miniatures with no copy.
- Begging for ratings in-app with custom dialogs before the native prompt (policy risk on both stores).
- Shipping empty "bug fixes and improvements" updates purely to game freshness — stores and users both notice; the cadence rule requires *meaningful* changes.
- Changing five listing variables at once, learning nothing.

## Failure modes
- **Ranking without converting** (impressions high, installs flat): the keyword promised something the screenshots don't show — align them.
- **A keyword you can never win**: if a top-10 slot is all big brands after 2–3 cycles, retreat to a longer-tail phrase you can own.
- **Review-prompt fatigue**: iOS caps prompts at 3/year — spend them on your best moments only.

## Verification
Before submit: metadata character limits validated, screenshots proofed at thumbnail size, review-prompt trigger tested, store-compliance items (privacy labels, data safety) done. After: track keyword rank and conversion per iteration cycle with store analytics — claims of "improved" require the numbers.

## Success criteria
Measurable organic movement: target keywords ranking and improving, page-view→install conversion trending up across iterations.

## Exit criteria
Listing shipped and one full measure-iterate cycle completed; ASO then becomes a recurring per-release ritual, not a one-off task.

## Related skills
- Release mechanics and store compliance → `deployment/release-readiness`. Screenshot/artwork quality → `ui-ux/elite-visual-craft` and `ui-ux/design-intent`. Announcement amplification → `marketing/social-media-marketing`, `marketing/reddit-community-marketing`. Copy creativity → `creativity/creative-thinking`.

## Meta
- **Why it exists**: organic store growth is a repeatable, measurable workflow that developers ship apps without ever running.
- **Why separate**: store algorithms + listing conversion are a distinct domain from social/community channels.
- **Activation frequency**: medium — every publish and listing refresh.
- **Overlaps**: update-cadence guidance touches release-readiness (that skill gates *safety*, this one times *visibility*); boundary stated.
