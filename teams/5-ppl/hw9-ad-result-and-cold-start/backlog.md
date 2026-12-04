# UnlockDrill (5 PPL): Backlog, ranked

**Framework:** RICE, with the Class 10 scales. Score = Reach × Impact × Confidence ÷ Effort.

**What "impact" means for us:** more people reach the aha moment (one question and its explanation at a moment they'd otherwise scroll) and come back to it. Signups alone don't count.

**Inputs:** where our 6 homework 7 testers got stuck, the four changes we committed to in our [usability synthesis](../hw7-usability-testing/usability_synthesis.md), and our own backlog (product repo issues and the native iPhone app in product PRs #24 to #28).

**Reach scale, for us:** 13 = every visitor to the site, 8 = every iPhone user who tries setup, 3 = non-iPhone visitors only.

## Ranked

| Rank | Item | Why (evidence) | R | I | C | E | Score | AI could help |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ★ 1 | **Try first.** Make "Try a question" the main button on the homepage and landing pages, with "Set it up on iPhone" second. After the first explanation, ask "Save this to your mistake log?" and open account creation directly, never "Welcome back." | 4 of 6 testers hesitated at the account step before seeing value. P1 read "Welcome back" as the wrong page. The fastest aha moment (P5, minute 6) came from the hidden preview link. Today "Try a question" is still the secondary button on every landing page. | 13 | 2 | 80% | 2 | **10.4** | |
| 2 | **Prebuilt shortcut.** Publish an iCloud shortcut that already contains the file logic. Setup goes from 8 manual steps to 3, with a 20-second video next to the automation step. | Every tester who stalled or quit (4 of 6) stalled in setup, at the file steps. Two asked for exactly this ("Give me a finished shortcut"). Confidence is 100% because every stall was in the same place. | 8 | 3 | 100% | 3 | **8.0** | |
| 3 | **Say it's safe, up front.** One line under each question: "Skip anytime. Right or wrong, you go straight back to {app}." Make "Every third open" the default. | P2 looked for Skip before reading and asked whether a wrong answer locked TikTok. P2 and P4 both lowered the frequency to avoid stress. | 8 | 1 | 80% | 1 | **6.4** | |
| 4 | **Funnel events.** Track demo answered → account created → setup completed in Google Analytics. | We can't tell whether items 1 and 2 work without it. From November 16 to 29, GA4 showed 22 sessions and 0 key events, so we have no funnel today. | 13 | 1 | 80% | 2 | **5.2** | Yes: once events flow, have AI read the funnel by UTM source and flag the biggest drop each week. We check its numbers against GA4. |
| 5 | **Non-iPhone banner.** Above the fold on home, landing pages and setup: automatic questions need an iPhone, but you can still practice here. | P5 (Android) signed up before finding out the automation was iPhone-only. One tester, but it's a hard blocker and a 1-point fix. | 3 | 1 | 100% | 1 | **3.0** | |
| 6 | **Native iPhone app through App Store review.** | Built and merged (product PR #24). On December 3 we added Apple Screen Time blocking (product PRs #25 to #28): opening a chosen app such as Instagram shows an UnlockDrill screen, "Get my question" opens one question, and the app then unlocks for a time the student picks. That delivers our core promise without the Shortcuts setup where testers stalled. TestFlight builds were uploaded December 3. Confidence is 50% because no outside tester has used it yet. | 8 | 2 | 50% | 5 | **1.6** | |
| 7 | **Grow the question bank past 25,** with a second person checking every item. | Someone who opens Instagram many times a day sees several questions a day even at "every third open," so 25 questions start repeating within days. No tester has used it long enough to run out, so this matters after activation is fixed. | 8 | 2 | 50% | 5 | **1.6** | Yes: AI drafts questions and explanations in our style guide; a teammate checks every answer and explanation before it ships. |

Items 6 and 7 tie. We put the App Store first because Kushaan is already doing it this week.

**#1 is starred:** it reaches every visitor, it's cheap, and it lets people who later get stuck in setup (like P6) see why setup is worth finishing. Item 2 has the biggest per-person impact; it's the next build after #1.

**Ad conflict, decided.** The [experiment card](../hw8-ad-experiment/experiment_card.md) freezes `/for/scrollers` and `/signin` for the 7 days the ad runs, and item 1 changes both pages. The ad was submitted December 3 (in Meta's review on December 4) and runs seven days once delivery starts, so item 1 ships after it ends.

## Committed outside the ranking

- **Public metrics endpoint for the class leaderboard** (Arjun Joshi, Cody Wang). Live since December 3. It's not a user feature, but it's a course requirement. Its first version counted every email in the database (31), including team and test rows; we're fixing it to report 11 (1 self-signup + 10 backfilled early testers). See [cold-start-strategy.md](cold-start-strategy.md), section 5.

## What we're not building, and why

- **An Android automation.** Android has no Shortcuts equivalent we can rely on. We make the limit visible instead (item 5).
- **Social features, leaderboards between users, referral rewards.** UnlockDrill has no network effect (see [cold-start-strategy.md](cold-start-strategy.md)). These add work without making the product better for user #1. No discounts or rewards for signing up (Class 10 anti-pattern 4).
- **Step-by-step explanations for every question** (P4). That's a content project across the whole bank, and only one tester needed it. We'll revisit once item 4 shows which explanations people reread.
- **Choosing the hours when questions appear** (P2). It adds setup steps, the opposite of item 2.
- **Renaming the product** (P2's "unlock" confusion). One tester raised it; we answer it with copy first (item 3).
