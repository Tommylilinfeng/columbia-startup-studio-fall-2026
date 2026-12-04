# UnlockDrill (5 PPL): Cold start plan

> **Draft, December 2.** Lines marked **[Team to fill]** need facts only the person who did the work has. Don't fill them with guesses. This repo is public, so refer to people by initials or participant codes, not full names.

## 1. Cold start type: none

UnlockDrill has no network effect. One person, one phone, one question before Instagram. A new user gets the same value whether we have 5 users or 5,000, and nobody's experience is worse because the product is empty. We ran the class diagnostic:

| Question | Answer |
| --- | --- |
| Two distinct user groups? | No. One user: an adult SAT taker. |
| Empty without content? | No. The question bank ships with the product (25 original questions today). |
| Needs a whole group at once? | No. |
| Needs your users' data to work? | No. |

So UnlockDrill is a utility, and our problem is **distribution, not density**. Class 10 put us in the same place ("UnlockDrill: None. Hard side: takers who finish setup").

There is a second problem behind distribution. In homework 7, 5 of 6 testers reached the aha moment, but only 2 of 6 got through account, setup and first question without help, and every tester who stalled did so in Shortcuts setup. A signup who never finishes setup never sees a question at the moment they'd scroll. More traffic doesn't fix that. That's why our backlog's top items are about activation (see [backlog.md](backlog.md)).

## 2. Hard side: SAT takers aged 18+ who finish setup

With no network, the "hard side" is the user we struggle to get all the way to activation: an adult SAT taker with an iPhone who finishes setup and sees a question before they scroll.

Specific people, not demographics:

- **P2 and P3 from homework 7.** Both finished setup unaided and reached the aha moment (minutes 9 and 8). They're the profile we want more of: iPhone, already studying, comfortable following steps. **[Team to fill: did either keep the automation on after the session? Ask them this week.]**
- **P1 and P4 from homework 7.** Both reached the aha moment but needed help in setup. They're the test of our setup fix: if they can finish it alone after the prebuilt shortcut ships, setup is fixed.
- **The people Arjun and Cody are inviting this week.** **[Team to fill: how many people, how each one knows us (for example "4 friends retaking the SAT in March"), and how many have an iPhone. Initials only.]**
- **The teachers and tutors we contacted in November** (weekly update, November 13). They don't use the product themselves, but each one knows SAT takers. **[Team to fill: how many, and which ones work with students aged 18 and over.]**

Course rule: we recruit only people aged 18 and over. Retakers, gap-year students and transfer applicants are where adult SAT takers are.

## 3. Two strategies

From the Class 10 decision table, our row is **"Good product, no distribution"**:

| | Strategy | Why it fits us |
| --- | --- | --- |
| **Primary** | **Piggyback on existing networks** | Our first users came from people we already know: friends, family, and teachers who work with SAT students (November 13 update). Every tester in homework 7 came through a personal connection or a stranger we were introduced to. We go where adult SAT takers already talk (friends retaking, Columbia contacts with younger siblings or students aged 18+, subreddits that allow it) and give value there first: one real question with its explanation. |
| **Secondary** | **Event-driven launch** | The SAT calendar gives us a real, time-bounded moment. The December 5 SAT is the last one before most college deadlines, and **its scores come out on December 18** ([College Board](https://satsuite.collegeboard.org/scores/score-release-dates)). That same day, students who missed their target decide whether to retake on **March 6, 2027**, the next date. That decision is exactly when a "one question before you scroll" habit is worth starting. It's also our Demo Day. |

Honest "good product" caveat: we're not there until setup works without help (see section 1). The piggyback channel is also how we test that, because it puts the product in front of people who will tell us where they got stuck.

## 4. This week: one action per strategy

| Strategy | Action this week | Owner | What happened |
| --- | --- | --- | --- |
| Piggyback | Personal invites to friends and contacts who are SAT takers aged 18+. Each message follows the class four-part shape: something specific about them, who we are, one small ask ("try one question, 1 minute"), an easy out. Link tagged `utm_source=dm&utm_medium=personal&utm_campaign=5ppl_unlockdrill_dec2026`. | Arjun Joshi, Cody Wang | **[Team to fill by Friday: messages sent, replies, signups, how many finished setup.]** |
| Event-driven | Prepare a December 18 "scores are out, retaking in March?" message and post it the day scores release, in one community that allows it and in our personal channels, pointing to the "Try a question" flow. Write the message and pick the community this week; read that community's self-promotion rules before posting. | **[Team to fill]** | **[Team to fill: community picked, rule checked (link), draft written yes/no.]** |

What we will not do: offer discounts or rewards to get signups (Class 10 anti-pattern 4). We also won't post the same link in many places at once; one community at a time, rules read first.

## 5. Where our user count stands (December 4)

**We count 11 users: 1 who signed up on their own, and 10 early testers we backfilled.** Our database holds 31 email addresses:

| Count | What it is | Counted as a user? |
| --- | --- | --- |
| **1** | An outside person who created an account in the iPhone app on December 3 and finished one lesson. | **Yes.** Signed up on their own and did the core action. |
| **10** | **Backfilled early testers** (see below). | **Yes, labeled as backfilled.** |
| 8 | Our own accounts: team testing and the App Store review demo account. | No |
| 12 | Test rows from October 22, when we checked that the signup form saved to the database. | No |

**The backfill.** People were testing UnlockDrill before it had account creation, so their use left no account behind. When signup shipped, we messaged those testers to create accounts. Many didn't reply, so we entered their details ourselves, dated to when each one started testing, and marked the rows `manual-import` in the database. We count them because they used the product, but they did not sign up through the product themselves, and their earlier use isn't recorded in our database. **[Team to fill: how many testers we messaged, how many replied, how many we entered ourselves.]**

**Why our activity numbers look low.** Only one path records practice to our database: the web question page that the Shortcut opens. The iPhone app saves progress to the account only when the person is signed in. The backfilled testers' use and our own testing (simulator, signed-out, local builds) aren't recorded anywhere we can count. That's another reason backlog item 4 (funnel events) matters.

**Leaderboard.** Our endpoint ([api-metrics.md](../api-metrics.md)) returned `signups: 31` on December 4 because it counted every email in the database, including team and test rows. We're changing it to report the 11 above (1 self-signup + 10 backfilled) as signups, and only people with recorded activity in the last 30 days as active users (1 today).
