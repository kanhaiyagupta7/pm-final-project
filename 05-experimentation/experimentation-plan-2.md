# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | · |
| Persona | Based on She browses for about 20 minutes, finds nothing worth watching, closes the app, and goes back to watching DVDs., we believe that solving streaming viewser for A streaming viewer who enjoys exploring content but struggles to decide what to watch from a large library. will result in User should start view the movie when they browser they should not deviate, as measured by user able to view the film that they want to view. We will protect member should not drop and deviate away from the streaming app and make a go/no-go decision after 2 weeks and should continue watching. |
| Expected outcome | User should start view the movie when they browser they should not deviate |
| Primary success metric | user able to view the film that they want to view |
| Baseline rate | 85 |
| Guardrail metric | member should not drop and deviate away from the streaming app |
| Guardrail boundary | 2 weeks and should continue watching |
| Second guardrail | · |
| Minimum Detectable Effect | 50 |
| Sample size per arm | The process, the 3 to 5 manual steps the user takes to get the job done |
| Traffic split | Priya spends 20 minutes browsing, cannot find anything worth watching, closes the app, and goes back to watching DVDs |
| Test duration | 2 weeks |
| Significance threshold | 50 |

## Control vs. Variant
- **Control (A):** Priya spends 20 minutes browsing, cannot find anything worth watching, closes the app, and goes back to watching DVDs
- **Variant (B):** A card shows the badge only if quality score ≥ 4.0 and view count < 10,000. Both are hardcoded values in the mock data.
No more than 20% of mock titles are badged (2 of 10).
100% of flagged cards show the badge, with an icon and the text "Hidden Gem," visible without hover or tap. 0% of unflagged cards show it.
Tapping any card, badged or not, reaches the Now Playing screen in exactly 1 tap, with no modal or interstitial.
Entry to playback takes ≤ 3 taps (Home → Spotlight → card).
Three events are logged to an on-screen counter: badge impression (once per badged card on render), title selected, and playback started. Each tags whether the title was badged.
A "Holdout" toggle hides all badges instantly (0 visible) without changing card order, layout, or content.
The counter shows selection and playback counts split by badged and unbadged titles.
- **Held constant (isolation check):** N/A

## Hypothesis
> I believe that _(not filled in)_ for Based on She browses for about 20 minutes, finds nothing worth watching, closes the app, and goes back to watching DVDs., we believe that solving streaming viewser for A streaming viewer who enjoys exploring content but struggles to decide what to watch from a large library. will result in User should start view the movie when they browser they should not deviate, as measured by user able to view the film that they want to view. We will protect member should not drop and deviate away from the streaming app and make a go/no-go decision after 2 weeks and should continue watching. will result in User should start view the movie when they browser they should not deviate, as measured by a 50 change in user able to view the film that they want to view within 2 weeks. We will protect member should not drop and deviate away from the streaming app throughout the test.

## Shipping criteria
> We will **ship** if user able to view the film that they want to view improves by ≥ 50 at 50 and member should not drop and deviate away from the streaming app does not reach 2 weeks and should continue watching after 2 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 2 weeks, no results reviewed before this date.
