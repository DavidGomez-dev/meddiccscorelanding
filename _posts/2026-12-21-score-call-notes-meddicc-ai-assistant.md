---
layout: single
title: "Can an AI Assistant Score Your Call Notes Against MEDDICC? Yes, If It Quotes the Evidence"
categories: blog
tags:
  - MEDDICC
  - AI agents
  - MCP
  - sales qualification
classes: wide
date: 2026-12-21 09:00:00 +0100
excerpt: Yes. An AI assistant can score call notes against MEDDICC, but the score is only useful if every element cites a quote from the notes and every gap is left as a gap.
header:
  overlay_image: /assets/images/posts/2026-12-21_score-call-notes-meddicc-ai-assistant.webp
  teaser: /assets/images/posts/2026-12-21_score-call-notes-meddicc-ai-assistant.webp
  caption:
---

Yes, an AI assistant can score your call notes against MEDDICC. The useful version does three things: it quotes the line in your notes that supports each element, it marks the elements with no evidence as gaps instead of guessing, and it tells you what to ask on the next call. A score without quotes is just another opinion on the deal.

Most sellers have already tried pasting notes into a chat and asking "is this deal qualified?". The answer usually comes back confident and complete, which is exactly the problem. Below is how to get a score you can defend in a pipeline review, whether you do it with a plain prompt or with a connector built for the job.

## Why "evidence or it didn't happen" is the whole point

MEDDICC fails in a familiar way: the fields get filled, the deal looks qualified, and nobody checks what is behind each field. An assistant makes that worse if it is allowed to fill the blanks with plausible text. "The economic buyer is probably the CFO" reads well and means nothing.

A recent post on the Siemens partner blog, [How to use AI to expose the gaps in your MEDDPICC qualification](https://blogs.sw.siemens.com/partners/expose-meddpicc-qualification-gaps/), puts it well: the AI should challenge the information it is given, not invent convincing answers for the gaps. It suggests sorting every finding into three buckets:

- **Confirmed customer evidence**: the buyer said or did it, and it is in the notes.
- **Reasonable inference**: it follows from what the buyer said, but nobody confirmed it.
- **Unsupported seller assumption**: the rep believes it, and nothing in the notes backs it up.

That split is more useful in a deal review than a red, amber or green label, because it tells the manager where to push.

## What a good MEDDICC score from call notes looks like

For each element, you want the same four things back:

| Element | What the assistant should return |
| --- | --- |
| Metrics | The measurable goal, quoted, or "no number given" |
| Economic Buyer | The named person and the line that shows they own the budget, or a gap |
| Decision Criteria | The criteria the buyer stated, in their words |
| Decision Process | The steps and dates the buyer described, not the ones you hope for |
| Identify Pain | The pain as the buyer framed it, with the quote |
| Champion | Evidence of action (an intro, an internal meeting), not just enthusiasm |
| Competition | Named alternatives, including "do nothing" |

Plus an overall score, the two or three weakest elements, and one question per gap for the next call. If your team runs MEDDPICC, add Paper Process; our [MEDDICC vs MEDDPICC](https://meddiccscore.com/blog/meddicc-vs-meddpicc/) guide covers when that extra P matters.

One rule worth setting explicitly: "unknown" is a valid answer. It should count as answered for completeness, but add nothing to the score. That keeps reps honest about what they know without punishing them for writing it down.

## Option 1: a plain prompt in your assistant

You can do a decent version today with any capable assistant and a careful prompt:

1. Paste the notes or transcript, and only that. Leave out your own summary of the deal, which is where assumptions sneak in.
2. Ask it to go element by element and quote the supporting line for each one.
3. Tell it to label each element confirmed, inferred or unsupported, and to write "no evidence" rather than guess.
4. Ask for one discovery question per gap.
5. Check two or three quotes against the notes yourself. If a quote isn't there, the whole review is suspect.

The weak points: every rep writes a different prompt, the rubric drifts, nothing is saved in a consistent format, and the result never reaches the deal record. Fine for one deal; hard to run across a team.

## Option 2: an MCP connector that holds the rubric

MCP (Model Context Protocol) is an open protocol that lets assistants such as Claude and ChatGPT connect to outside tools. Instead of you pasting a prompt, the assistant calls a tool that already knows the framework, the scoring rules and where the deal lives. The rubric is the same for every rep because it lives in the tool, not in each person's prompt.

This is what we built with Meddicc Score for Agents, a connector that works with Claude, ChatGPT and HubSpot Agent Builder (Breeze). It is free during early access and you start with an email; no CRM needed. What it does, as described in the [connection guide](https://app.meddiccscore.com/agents):

- **Without a CRM**, you paste notes or a deal summary. It returns the score with the supporting evidence quoted, the gaps, and what to ask next. A one-time review is not stored; if you turn on private history, it keeps the deal name, the assessment and the supporting quotes so you can compare revisions after the next call.
- **With HubSpot linked by an admin**, the assistant can find deals in the linked account and read their saved assessments. Starting, recalculating or refilling a qualification goes through a browser approval page that shows the portal, the deal and the action before anything is saved. Refills respect locked answers, so a manager's confirmed answer isn't overwritten.

A prompt from the guide gives the idea:

> Use Meddicc Score to review these notes: "The operations lead wants to cut invoice processing from five days to two." Quote the evidence and give me two questions for my next call.

That note gives you a clear metric and a pain, and nothing at all on the economic buyer or the decision process. A good review says so, and the next call has an agenda.

If you'd rather score deals inside HubSpot itself, with the score on every deal record and workflows across the pipeline, that is the [HubSpot app](https://meddiccscore.com/hubspot/); the [setup guide](https://meddiccscore.com/blog/setup-guide/) walks through it.

## Is it safe to paste call notes into an assistant?

Ask the same questions of any connector you plug into a sales assistant:

- **What does it read?** Meddicc Score for Agents reads the notes you send or, with HubSpot linked, deals in that account. It does not read your assistant's chat history, memory or files.
- **What does it store?** One-time reviews aren't saved; private history is opt-in. Tool-call audit logs leave out the notes and the response content.
- **Can it change the CRM on its own?** No. Every CRM change needs its own approval in the browser.
- **Where is the data?** The production database is in Frankfurt, Germany.
- **How do you sign in?** OAuth with PKCE, so the authorization is bound to the assistant that asked for it.

The details are on our [security page](https://meddiccscore.com/security/). Whatever tool you use, keep customer data you wouldn't put in the CRM out of the notes you paste.

## The limits

An assistant can only score what was captured. It cannot see the hallway conversation, the politics on the buyer's side, or the call where nobody took notes. Thin notes give a thin score, and that is the right result: the gaps are the useful part. Use the review to plan the next call, not to decide whether the deal will close.

## Frequently asked questions

### Do I need a transcript, or are written notes enough?

Notes work, as long as they record what the buyer said rather than your interpretation. Transcripts give the assistant more to quote, so expect more confirmed evidence and fewer gaps.

### Will the assistant fill in MEDDICC fields it can't find?

It shouldn't. Instruct it to write "no evidence" for missing elements, or use a tool that treats "unknown" as an answer worth zero points.

### Does saving a review update my HubSpot deal?

Not in Meddicc Score for Agents' email workspace: saving a review there keeps it in your private history and leaves the CRM deal unchanged. Changes to HubSpot deals happen only with HubSpot linked and an approval for each change.

### Which assistants can I use?

Meddicc Score for Agents documents Claude, ChatGPT and HubSpot Agent Builder (Breeze). The [connection guide](https://app.meddiccscore.com/agents) has the steps for each, and you can try it free during early access.