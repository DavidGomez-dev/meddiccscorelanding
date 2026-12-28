---
layout: single
title: "What Is a Good Deal Score in HubSpot? How to Set a Number You Can Trust"
categories: blog
tags:
  - HubSpot
  - deal scoring
  - sales qualification
classes: wide
date: 2026-12-28 09:00:00 +0100
excerpt: "There is no universal good deal score in HubSpot. Find out which score you are reading, compare it with your closed deals, and set one threshold per stage."
header:
  overlay_image: /assets/images/posts/2026-12-28_good-deal-score-hubspot.webp
  teaser: /assets/images/posts/2026-12-28_good-deal-score-hubspot.webp
  caption:
---

There is no universal "good" deal score in HubSpot. A 70 can mean a 70% estimated chance of winning, 70 points out of a limit you set yourself, or a deal with most of its qualification questions answered. First find out which score you're reading. Then compare it with your own closed deals and set one threshold per stage.

Here is how to do that without a data team.

## Three different scores that all look like a number out of 100

| Score | What it tells you | Where the number comes from |
|---|---|---|
| HubSpot's AI deal score | Estimated chance that the deal is won, from 0 to 100 | HubSpot's model |
| A score you build in HubSpot | How well the deal matches rules you chose | Points you assign to properties and events |
| A qualification score (MEDDICC, BANT and others) | How much you know about the deal, and how solid it is | Answers to the framework's questions |

**HubSpot's AI deal score.** According to [HubSpot's documentation](https://knowledge.hubspot.com/records/use-deal-scores) (updated November 9, 2026), a score of 85 predicts an 85% likelihood of winning. It looks at deal properties such as amount, close date and stage, at rep activity, at buyer engagement such as email replies, and at whether the deal is progressing. HubSpot also says the scores are for information only and shouldn't be the only factor in a business decision.

**A score you build.** With Sales Hub Professional or Enterprise you can [create your own deal score](https://knowledge.hubspot.com/scoring/build-lead-scores) from property values and events (documentation updated November 18, 2026). The default maximum is 100 points, but you can change it, and you decide the thresholds. A 60 here means whatever your rules say it means.

**A qualification score.** This one asks a different question: do we know who signs, how they decide, and why they would act now? A deal can have a lot of activity and still score low, because nobody has asked about the budget.

These scores can disagree, and that is useful. Plenty of email replies with a weak qualification score often means the rep has a friendly contact who doesn't decide.

## How to find your own threshold

You need closed deals and about an hour.

### 1. Pull your last 30 to 50 closed deals

Take won and lost, from the same pipeline. Leave out renewals and very small deals if you sell those differently. With fewer than 30, still do it, but treat the result as a first guess.

### 2. Use the score from the middle of the deal

This is where most teams go wrong. A deal that was won has a complete record by the time it closes, so its final score is always flattering. You want the score it had when you still had to decide whether to invest more time, for example when it entered the proposal stage.

If you haven't stored that score, start today: copy it to a property when the deal changes stage, and repeat this exercise in a quarter.

### 3. Compare the win rate by band

Here is an invented example with 40 deals, using the score at the proposal stage:

| Score at proposal | Deals | Won | Win rate |
|---|---|---|---|
| 0 to 39 | 12 | 1 | 8% |
| 40 to 59 | 13 | 4 | 31% |
| 60 to 79 | 10 | 6 | 60% |
| 80 to 100 | 5 | 4 | 80% |

In this example the jump comes at 60. That's a reasonable first threshold for sending a proposal. With numbers this small, one deal moves a band a lot, so review it every quarter.

If the win rate barely changes from one band to the next, the score isn't measuring anything that matters to your buyers. Change the questions or the rules before you argue about the threshold.

### 4. Set one threshold per stage

A 35 after the first call can be excellent. A 35 in contract review is a problem. Asking for 70 on every deal only teaches reps to fill in boxes early.

A simple starting point is to write down what must be true at each stage, and let the number follow:

- **After discovery:** the problem and its cost are written in the buyer's words.
- **Before the proposal:** you know who approves the money and how they will compare options.
- **Before commit:** the steps to signature have names and dates that the buyer has agreed.

### 5. Decide what happens below the line

A threshold without a consequence is a colour on a dashboard. Pick one:

- The deal can move forward, but the rep names the missing piece and the date they'll ask about it.
- The deal stays out of the commit forecast.
- The stage requires the score, so the deal can't move without it. We explain that setup in [how to create a gate for pipeline stages](https://meddiccscore.com/blog/gated-meddicc/).

I'd start with the first. Hard gates work better once people trust the number.

## Read the gap before the number

Two deals can both score 55. In the first, everything is solid except the paperwork. In the second, there is a bit of everything and nobody knows who signs. The first needs a call with legal. The second may not be a deal yet.

So in a pipeline review, skip "why is this a 55?" and ask "which answer is missing, and who can give it to us?" The score helps you choose which deals to talk about. The gap tells you what to do on Monday.

## Where Meddicc Score fits

We build [Meddicc Score for HubSpot](https://meddiccscore.com/hubspot/), so this is our view of the third kind of score. It adds MEDDICC, MEDDPICC, BANT and other frameworks to the deal record and gives each deal a score from 0 to 100, with the gaps and next steps behind it. The score can be a HubSpot deal property, so you can use it in the exercise above, in reports and in workflows. You can also lock it when a deal reaches a stage you choose, which keeps the mid-deal number for later.

It's an AI score based on what your CRM knows about the deal, so review the answers behind it. The threshold still has to come from your own closed deals. You can try it with 5 deals for free, and the [setup guide](https://meddiccscore.com/blog/setup-guide/) covers the installation.

## Frequently asked questions

### Is 70 a good deal score in HubSpot?

With HubSpot's AI deal score, 70 means an estimated 70% chance of winning. With a score you built or a qualification framework, it depends on your rules and on the stage. Compare it with deals you've already closed.

### Why did my HubSpot deal score change when nobody touched the deal?

HubSpot's AI score also reacts to things like overdue tasks, buyer engagement and time without progress. Its documentation says deals with no relevant updates for two weeks are rescored automatically.

### Should reps see the score?

Yes, together with the reasons. A number without its reasons feels like a grade, and people learn to improve the grade instead of the deal.

### Can I use a qualification score and HubSpot's AI score together?

Yes. Use the AI score as a second opinion on momentum and the qualification score to see what you don't know. When they disagree, that's a good deal to review first.