# 5 PPL · Weekly update, December 4, 2026

## Accountability

- **Build.** The native iPhone app now uses Apple's Screen Time. A student picks apps and block times. Opening a chosen app such as Instagram shows an UnlockDrill screen, "Get my question" opens one question, and the app then unlocks for a time the student chose. Skip and pause stay available. We added unit tests and web and iOS checks on every pull request, and uploaded TestFlight builds on December 3. No outside user has tried the blocking yet. [Product PRs #25 to #31](https://github.com/Tommylilinfeng/unlockdrill/pulls?q=is%3Apr+is%3Amerged)
- **Grow.** We messaged 15 early testers who had used UnlockDrill before it had accounts: 4 replied, and we entered 10 of them ourselves as backfilled accounts. One outside person signed up in the iPhone app on their own on December 3 and finished a lesson. The Meta ad from homework 8 was submitted on December 3 and was still in Meta's review on December 4, with $0 spent. [Homework 9](hw9-ad-result-and-cold-start/cold-start-strategy.md)
- **Analyze.** We audited our database against the class definition of a real user. Of 31 email addresses, 1 is a self-signup, 10 are backfilled early testers, and 20 are team accounts and October test rows. Our leaderboard endpoint went live on December 3 ([api-metrics.md](api-metrics.md)); its first version counted all 31, and we're changing it to report 11. We also found a tracking gap: only the web question page logs practice, so signed-out iPhone use isn't counted.
- **Research.** For pricing (homework 11), we compared what SAT prep providers pay to reach students elsewhere: native app ads, full-screen app ads and search clicks for SAT tutoring. We have no new interview or usability session count to report for this update.

## What changed in the demand strategy

Personal invites missed our bar: 27% replied against a 30% target, and nobody created an account on their own. We're changing the ask from "create an account" to "try one question." Our pricing choice also changes the plan: with an ad model, a user is worth about $1.35 to $4.50, so paid acquisition can't pay for itself. Growth has to come from channels that cost almost nothing per user: personal invites, tutors and teachers, and one SAT community post on December 18, when December SAT scores come out. The Meta ad stays a test of whether the landing page converts. [Demand strategy](demand_strategy.md) · [Business model](hw11/business-model.md)

## Next steps and blockers

- When Meta approves the ad, it runs seven days. We read the result once, against the card's pass/fail rule, and keep `/for/scrollers` and `/signin` unchanged until then.
- After the ad ends, ship "Try first": "Try a question" becomes the main button, and we ask for an account after the first explanation.
- Deploy the corrected leaderboard query so the endpoint reports 11, not 31.
- Move the iPhone app from TestFlight to the App Store, so invitees don't need a test link.
- Offer 3 SAT tutors a one-month sponsored line to test our $5 price.
- Pitch deck draft 1 is due December 11.

**Blockers:** the ad is waiting on Meta's review. The December 18 post has no owner or community yet.
