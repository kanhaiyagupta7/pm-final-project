# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on She browses for about 20 minutes, finds nothing worth watching, closes the app, and goes back to watching DVDs., we believe that solving streaming viewser for A streaming viewer who enjoys exploring content but struggles to decide what to watch from a large library. will result in User should start view the movie when they browser they should not deviate, as measured by user able to view the film that they want to view. We will protect member should not drop and deviate away from the streaming app and make a go/no-go decision after 2 weeks and should continue watching.
- **From M3, your primary success metric & guardrail metric:** Success metric: Spotlight selection-to-playback conversion for badged titles versus the holdout group (target: [X]% lift, to be set once baseline is measured).
Guardrail: Sessions staying within StreamLine (no increase in drop-off), and no decline in playback completion for badged titles, which would signal a badge that over-promises.
- **From M4, the feature you scoped in your PRD this is what you're testing:** Hidden Gem Badge, Simplified PRD

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Hidden Gem Badge, Simplified PRD
- **Persona pull your M2 persona:** A streaming viewer who enjoys exploring content but struggles to decide what to watch from a large library.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** User should start view the movie when they browser they should not deviate
- **Primary success metric the one number that defines success, from M3:** user able to view the film that they want to view
- **Baseline rate today's rate of your primary metric, from your M3 data:** this should be not less than 85%
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Guardrail: Sessions staying within StreamLine (no increase in drop-off), and no decline in playback completion for badged titles, which would signal a badge that over-promises.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 50%
- **Sample size per arm use the calculator in the builder, baseline + MDE:** The process, the 3 to 5 manual steps the user takes to get the job done
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 2 weeks
- **Significance threshold p < 0.05 is standard, explain any deviation:** 50%

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Priya spends 20 minutes browsing, cannot find anything worth watching, closes the app, and goes back to watching DVDs
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** A card shows the badge only if quality score ≥ 4.0 and view count < 10,000. Both are hardcoded values in the mock data.
No more than 20% of mock titles are badged (2 of 10).
100% of flagged cards show the badge, with an icon and the text "Hidden Gem," visible without hover or tap. 0% of unflagged cards show it.
Tapping any card, badged or not, reaches the Now Playing screen in exactly 1 tap, with no modal or interstitial.
Entry to playback takes ≤ 3 taps (Home → Spotlight → card).
Three events are logged to an on-screen counter: badge impression (once per badged card on render), title selected, and playback started. Each tags whether the title was badged.
A "Holdout" toggle hides all badges instantly (0 visible) without changing card order, layout, or content.
The counter shows selection and playback counts split by badged and unbadged titles.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** N/A

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** Based on She browses for about 20 minutes, finds nothing worth watching, closes the app, and goes back to watching DVDs., we believe that solving streaming viewser for A streaming viewer who enjoys exploring content but struggles to decide what to watch from a large library. will result in User should start view the movie when they browser they should not deviate, as measured by user able to view the film that they want to view. We will protect member should not drop and deviate away from the streaming app and make a go/no-go decision after 2 weeks and should continue watching.
- **Your shipping criteria (filled in):** Browse-to-play rate	% of sessions that reach a play event of at least 2 minutes	+10–15% relative vs. control
Time to first play	Median time from app open to play start	−30% (e.g. 20 min toward about 10 min or less)
Browse abandonment	% of sessions closed with no play	−15–20% relative
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** the success metric, specifically defining "found what they want."

My first draft said users should "view the film they want" and "not deviate." Neither can be measured directly, because I can't see intent. I could only see behavior. Faster plays can also look like success when people are really settling for the first thing they see, then dropping off a few minutes in.
