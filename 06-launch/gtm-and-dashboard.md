# GTM Launch Plan, StreamLine (B2C)

| Field | Value |
|---|---|
| Feature | Hidden Gem Badge · StreamLine prototype |
| Goal | Awareness |
| Launch tier | XL, Full GTM |

## Goal & Audience
- **Goal:** Awareness, Find something genuinely interesting to watch without spending too much time browsing.
- **Target audience:** a streaming viewer who enjoys exploring content but struggles to decide what to watch from a large library. Her goal is to find something genuinely interesting without spending too much time browsing.

## Launch Tier
- **XL, Full GTM**, StreamLine Spotlight introduces a new content-discovery experience in a competitive streaming market. Although StreamLine already has an existing platform, the Spotlight experience needs awareness and adoption among current viewers.

The launch will focus on introducing the Hidden Gem Badge, which helps viewers discover highly rated, less-watched titles without spending excessive time browsing.

The goal is to demonstrate that StreamLine understands the frustration of viewers like Priya, who spend nearly 20 minutes searching for something interesting but often leave without watching anything.

A targeted multi-channel approach will help:
- Build awareness of Spotlight among existing StreamLine users.
- Encourage viewers to explore Hidden Gem titles.
- Increase confidence in selecting less-popular content.
- Convert content discovery into actual playback.
A full-scale XL campaign is unnecessary at this stage. We should validate adoption and playback conversion before increasing marketing investment.

## Channels
1. **Owned: n-app homepage promotion and onboarding - Introduce Spotlight through a dedicated homepage tile or curated content row. - Display the Hidden Gem Badge directly on qualifying content cards.**
2. **Earned: Micro-influencer partnerships and social mentions - Partner with movie reviewers, streaming enthusiasts, and micro-influencers who regularly recommend lesser-known movies. - Encourage creators to demonstrate how Hidden Gem helps viewers discover quality movies that are not necessarily popular.**
3. **Paid: Targeted Instagram, TikTok, and YouTube campaigns - Run short-form videos demonstrating the Hidden Gem Badge. - Show the difference between endlessly browsing and confidently selecting a movie.**

## Enablement & Assets
Find something worth watching without spending 20 minutes browsing.

## Ownership, Budget & Timeline
- **Ownership & budget:** PM	Owns the launch plan, coordinates all teams, and monitors post-launch metrics.
Marketing	Owns influencer outreach, paid-social creative, and the launch email. Budget required for paid-social activation and influencer-seeding fees.
Design	Owns the demo video, social visuals, and app-store assets.
Engineering	Owns app-store submission and performance monitoring on launch day.
Customer Support	Briefed on PulseAI coaching logic before launch. No additional budget required.
- **Timeline:** Week 1: Preparation and baseline measurement. Finalize Hidden Gem eligibility rules (quality score ≥ 4.0 and views below 10,000), validate the 20% badge limit, establish baseline selection-to-playback conversion, and prepare the holdout experiment. Finalize product messaging and onboarding visuals.

- Week 2: Prototype implementation and testing. Implement the Hidden Gem Badge on the Spotlight screen. Validate badge visibility, one-tap playback, and the holdout toggle. Test badge impressions, title selections, and playback-start events. Verify edge cases, including missing data, threshold boundaries, and the 20% cap.

- Week 3: Controlled launch and activation. Release the Spotlight experience to an initial user cohort. Compare users who see Hidden Gem badges against the holdout group. Monitor title selections, playback starts, and user engagement. Collect initial feedback and check that the experience does not introduce additional browsing steps.

- Week 4 onwards: Measurement and iteration. Analyze selection-to-playback conversion between the two groups, evaluate playback completion and time-to-first-playback, and review user feedback. Determine whether the badge improves discovery. Decide whether to expand the rollout, refine badge eligibility, or iterate on the experience.

## Success Metrics
- **Metrics:** Selection-to-playback conversion (Primary Metric): Measures the percentage of selected titles that result in playback for badged titles versus unbadged titles in the holdout group. The goal is to demonstrate a measurable improvement in users finding something worth watching.


Time to first playback: Measures how quickly Priya moves from entering Spotlight to starting a movie. A reduction indicates that the badge is helping users make faster viewing decisions.
- **Bad signal to watch for:** High title selections but low playback starts → Users are interested but encountering friction between selection and playback. Investigate the one-tap navigation flow.
- **Likely post-launch decision:** terate and gradually expand the feature if the experiment shows positive results.
