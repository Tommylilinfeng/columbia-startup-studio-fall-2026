# UnlockDrill (5 PPL): Business model

**In one line:** students use UnlockDrill free; SAT prep providers pay to put one sponsored line on the explanation screen, which a student sees right after answering a question.

Numbers marked **assumption** are ours, not measured. We have no revenue and no retention data yet, so the CAC and LTV below are a model for deciding what to test, not a forecast.

## 1. Business model card

| | |
| --- | --- |
| **Who pays** | SAT prep providers: tutors, tutoring companies, prep courses and question-bank apps. They pay to reach students who are studying for the SAT at that moment. |
| **Who uses it** | SAT takers. They pay nothing. |
| **The model** | **Ads and sponsorship** (Class 11 model 6 of 8). The payer is not the user. |
| **What the payer gets** | One sponsored line under the explanation, after the student has answered: for example, "Stuck on comma rules? [Tutor name] runs a free 20-minute review." Never before the question, never blocking the way back to the app, and only from SAT prep providers. |
| **Price** | **$5 per 1,000 sponsored-line views (CPM)**, sold directly to prep providers. Proposed; see section 2. |
| **Test** | Offer 3 SAT tutors a one-month sponsorship and see whether any say yes (section 4). |

### Why ads and not a subscription

- **Students already have a free option they trust.** Khan Academy's Official SAT Practice is free, and "doing nothing" is free too. Our product is one question at a time, a small slice of what UWorld ($299 to $449) or PrepScholar ($397) sell (prices from the Class 11 slides).
- **Our interviews show spending is uneven.** One interviewee's family spent about $2,000 on tutors, books, apps and courses; another spent about $800 on a class; another spent nothing ([homework 3 interviews](../hw3-interviews/interviews.md)). None of our personas has evidence that they would pay for UnlockDrill itself ([homework 4 personas](../hw4-synthesis-brand-position/personas/)).
- **Asking for money adds a step where we already lose people.** In homework 7, 4 of 6 testers hesitated at the account step before seeing value. A paywall would be another gate in front of the aha moment.
- **The money in this market is on the prep-provider side.** SAT tutors already pay for students' attention: tutoring-marketing guides put Google search clicks for SAT tutoring at $10 or more each ([Graphed](https://www.graphed.com/blog/google-ads-for-sat-tutoring), [Tutors' Substack](https://tutors.substack.com/p/are-google-ads-worth-it)).

### What we won't do

- No ads before the question or between the student and the app they opened. The product promise is one question, then straight back.
- No behavioral targeting and no selling user data. The sponsored line depends only on the question's topic, so it needs no tracking.
- Only SAT prep sponsors, reviewed by us. Nothing that implies College Board endorsement.
- Some students may be under 18, so we keep ads contextual and avoid categories that can't be shown to minors.

## 2. Pricing study: three lenses

### Cost: what one user costs us

| Item | Cost |
| --- | --- |
| Hosting (GitHub Pages), database (Supabase free tier), analytics (GA4) | $0 today ([homework 5 MVP doc](../hw5-mvp-doc-and-pages/mvp_doc.md)) |
| Questions | Written once and shipped with the app; no AI calls per question |
| Domain | $20 a year (fixed) |
| Apple Developer Program | $99 a year (fixed) |
| **Cost per active user per month** | **About $0** at our scale. **Assumption:** under $0.01 even past the free tiers, since each question is a static page and a few small database writes. |

Selling sponsorships directly has a real cost the table leaves out: our time to find, review and serve sponsors. That's why we price above what an ad network would pay us (next lens).

### Competitors: what advertisers pay elsewhere

| Where an SAT prep provider could spend instead | Rough price |
| --- | --- |
| Native ads in mobile apps (through an ad network) | About $2.50 to $3.80 per 1,000 views ([MonetizeMore](https://www.monetizemore.com/blog/how-much-ad-revenue-can-apps-generate/), [RevenueFlex](https://revenueflex.com/blog/app-ad-revenue-benchmarks-2026)) |
| Full-screen (interstitial) ads in US apps | About $10 to $15 per 1,000 views (Appodeal data via [Statista](https://www.statista.com/statistics/1394672/ecpm-interstitial-ads-ios-usa), 2023) |
| Google search ads for SAT tutoring | $10 or more per click ([Graphed](https://www.graphed.com/blog/google-ads-for-sat-tutoring)) |
| Doing nothing | Free |

These are vendor benchmarks that disagree with each other, so we treat them as ranges, not facts.

### Value: what a view is worth to the payer

- A sponsored line sits next to a question the student just got right or wrong, on the exact SAT skill. That's closer to a search for "SAT tutor" than to a generic app banner.
- **Assumption:** 1 in 200 views turns into a click (0.5%). At $5 per 1,000 views, a sponsor pays $1 per click, a tenth of the $10+ they pay per search click.

### Our price

**$5 per 1,000 views.** Above generic native app ads ($2.50 to $3.80), because the audience is narrower and is studying right then. Well below interstitial rates ($10 to $15), because ours is one quiet line, not a full-screen ad. At our assumed click rate, it's still far cheaper per click than search ads. It's a starting number to test, not a final one.

## 3. CAC and LTV

### LTV

We use the class formula: LTV = ARPU × gross margin ÷ monthly churn.

| Input | Value | Where it comes from |
| --- | --- | --- |
| Questions answered per active user per day | 3 | **Assumption.** With the default "every third open" and about 10 opens a day of the chosen app. |
| Sponsored-line views per month | 3 × 30 = 90 | One view per answered question |
| ARPU (ad revenue per active user per month) | 90 × $5 ÷ 1,000 = **$0.45** | |
| Gross margin | 90% | **Assumption.** Hosting is near $0; we leave room for payment fees and sponsor review time. |
| Monthly churn | 30% | **Assumption.** We have no retention data. "Churned" = no answered question in 30 days. |
| **LTV** | $0.45 × 0.90 ÷ 0.30 = **$1.35** | |

If people answer 5 questions a day and only 15% churn each month: ARPU = $0.75, LTV = $0.75 × 0.90 ÷ 0.15 = **$4.50**. That's our optimistic case.

### CAC

| | Spend | New users | CAC |
| --- | --- | --- | --- |
| **So far (blended, cash only)** | $0 | 11 (1 self-signup, 10 backfilled early testers; see [homework 9](../hw9-ad-result-and-cold-start/cold-start-strategy.md)) | **$0** in cash. Fully loaded, it's our team's time on personal messages, which we haven't costed. |
| **Planned paid test (homework 8 card)** | $100 on Meta | 5 signups, our prediction | **$20** per signup |

### LTV : CAC

| | LTV | CAC | Ratio |
| --- | --- | --- | --- |
| Base case, paid | $1.35 | $20 | **0.07 : 1** |
| Optimistic case, paid | $4.50 | $20 | **0.23 : 1** |
| Personal invites | $1.35 to $4.50 | about $0 in cash | Positive in cash, but limited by how many people we know |

**What this tells us:** with ad revenue, paying to acquire users loses money at any plausible numbers. Paid ads would have to get a signup for under $1.35 to $4.50 to break even. So under an ad model, growth has to come from channels that cost almost nothing per user: personal invites, tutors and teachers who pass it on, and posts in SAT communities ([cold start plan](../hw9-ad-result-and-cold-start/cold-start-strategy.md)). Ads also only add up at scale: 100 active users at $0.45 is $45 a month. Our Meta ad stays what it was designed to be, a test of whether the landing page converts, not a growth channel.

## 4. How we'll test the price (optional part)

- **Ask the payer, not the user.** Arjun works with SAT students, so we can reach tutors through him. Offer 3 tutors a one-month sponsored line at $5 per 1,000 views, with a cap they choose. A yes, or a counteroffer with a number, tells us more than a survey.
- **Don't ask "would you pay $5?"** (Class 11). Ask what they spend now to reach students and what a booked session is worth to them.
- **Measure the click rate** on a test line (our own "Ask a tutor" link) before selling anything, to replace the 0.5% assumption.
