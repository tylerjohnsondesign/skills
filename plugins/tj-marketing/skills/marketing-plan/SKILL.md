---
name: marketing-plan
description: "Writes a marketing plan a client can act on: a 90-day plan by default, a full 12-month plan on request. Use when someone needs channels, budget, owners and goals in one document, or to sequence several initiatives. Built for WooCommerce stores and service businesses, with a SaaS mode for funded apps. Also picks 3-5 ideas from a library of 139 when someone asks what to try next or how to get more orders or leads. Run product-marketing first if positioning is unclear."
argument-hint: "[client or goal] | ideas [goal]"
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "marketing-plan and marketing-ideas from coreyhaines31/marketingskills (MIT), modified by Tyler Johnson"
---

# Marketing Plan

A plan is a set of decisions: what we fix first, who does it, what it costs, and what we're not doing. If it could be sent to another client with the name changed, it failed.

## Who this is for

Default: agency work for a client, either a WooCommerce store or a service business.

1. Read `.agents/brands/<slug>/product-marketing.md` first, then `.agents/product-marketing.md`, then the legacy `.claude/product-marketing.md`.
2. Several clients exist and none was named? Ask which one.
3. No context file at all? Run `product-marketing` first. A plan without positioning is a list of chores.

The client is the reader. Write in their words, not in agency language.

## Pick the mode

**Wants something to try, not a plan?** That is `ideas` mode. Read [ideas.md](references/ideas.md), give 3-5 ranked picks, and stop there. "What should we try next?" and "how do we get more orders with no budget?" are ideas. "What's our plan for the quarter?" is a plan.

| | 90-day plan (default) | 12-month plan |
|---|---|---|
| **Use when** | Retainer kickoff, quarterly planning, "what should we do?" | They asked for a year, a board or investors will read it, or there are several channels and a team |
| **Length** | 1,500-2,500 words | 8,000-12,000 words |
| **Shape** | 10 short sections, three bets | 13 sections by AARRR stage |
| **Template** | [client-90-day-plan.md](references/client-90-day-plan.md) | [plan-template.md](references/plan-template.md) |

Don't offer the long one because it looks more impressive. Say which mode you picked and why, in one line.

**SaaS switch.** Off unless the client sells subscription software or is raising money. When it's on, also read:
- [funding-stage-unlocks.md](references/funding-stage-unlocks.md): what each round makes possible
- [growth-patterns.md](references/growth-patterns.md): S-curves, plateaus, 70/20/10, 3-3-2-2-2
- [budget-planning.md](references/budget-planning.md): revenue-based and goal-based budgets, CAC

When it's off, leave ARR, funding rounds, paywalls and NRR out of the plan.

**Don't use this skill** for one channel (`seo-audit`, `content-strategy`).

## Workflow

Full detail: [methodology.md](references/methodology.md).

1. **Research.** Read what the client gave you. Pull store, GA4 and Search Console data if it's connected. Check, don't assume.
2. **Ask.** One round for the gaps. Never ask for a number you could have pulled.
3. **Diagnose.** Name the bottleneck before any tactic.
4. **Draft and review.** 90-day: show the bottleneck and three bets first, get a yes, then write the rest. 12-month: section by section, saving each approved one.
5. **Check.** Run the checklist for the mode. Fix what fails.
6. **Deliver.** Save the file, say where it is, list the open decisions.

### Files

```
~/marketing-plans/{client-slug}/
  materials/      what the client sent
  research.md     facts, with sources
  progress.md     mode, phase, approved sections
  sections/       approved sections
  final_plan.md   the deliverable
```

- Resume from `progress.md` if it exists. Never overwrite a finished plan. Ask: revise, start fresh, or reopen a section.
- Build `{client-slug}` from lowercase `[a-z0-9-]` only. Reject `..`, `/` and absolute paths. Keep plan files inside `~/marketing-plans/`. One client's plan must never show up in another's.
- Plans hold budgets and margins. Keep them local unless the client has approved sharing **and** you've confirmed the destination repo is private. If either is missing, stop and say so.

## Find the bottleneck first

Work down and stop at the first "no":

1. Can you trust the numbers?
2. Does checkout, the form and the phone work, on mobile?
3. Does the traffic you have convert?
4. Do customers come back or refer?
5. Is there enough of the right traffic?

That answer is the plan. If a client asks for number 5 and the problem is at 1, 2 or 3, tell them.

## Rules for every plan

**Numbers**
- Every number has a source. Unknown means `[TBD]` and an entry in open decisions, never a guess dressed as a fact.
- Store revenue comes from WooCommerce. GA4 is for behavior, not accounting.
- Cost per customer includes agency fees, tools and content, not only ads.
- A rate only counts customers whose window has closed. Last week's buyers haven't failed to reorder yet, so mark them pending and leave them out of the denominator.

**Budget**
- If the client fixed the total or the number of channels, the lines match it exactly. Testing money sits inside a channel's line ("$800 of the $5,000 paid-social line is for creative tests"), not in an extra row.
- If the total is yours to set, hold 10-20% for experiments.
- Hours are a budget too. If the actions need more than the retainer, cut actions.

**Actions**
- Each one names an owner, a cost, a target and the point where you'd stop.
- Each one names what it depends on. The last phase too.
- Each one names the skill or tool that does it. No skill for it? Name the person.
- "Improve SEO" isn't an action. "Rewrite the 8 category pages that rank 8-20" is.

**Words**
- If the client gave you a positioning line, quote it once in full and reuse its terms. Label any deliberate departure as the challenger.
- Credit work they've already done. Don't recommend what they shipped in March.
- Say the uncomfortable thing plainly: high refunds, slow replies, a product with no margin.

## The 12-month plan

Thirteen sections. Draft 2 to 13 in order, then write 1 last.

1. **Executive summary**: three bets, first 90 days, the 12-month result
2. **Strategic frame**: category, customer, business model, voice rules
3. **Current state**: scored with the [17-section rubric](references/current-state-rubric.md)
4. **Acquisition**: how strangers find them
5. **Activation**: first order, booked job or first real use
6. **Retention**: repeat orders, repeat jobs, renewals
7. **Referral**: customers who bring customers
8. **Revenue**: pricing, bundles, order value
9. **90-day roadmap**: Unblock (1-2), Foundation (3-4), Velocity (5-8), Compound (9-12)
10. **12-month outlook**: quarter by quarter, tied to budget tiers, or funding stage when the SaaS switch is on
11. **Operations stack**: skills, tools and people per stage
12. **Idea bank**: all 139 from the [ideas library](references/ideas-by-category.md), each Now / Q2 / Q3+ / Q4+ / Skip
13. **Measurement, RACI, open decisions, appendix**

Every action is tagged with its AARRR stage. Brand and content serve all five, so they aren't a stage.

| Read this | For |
|---|---|
| [aarrr-framework.md](references/aarrr-framework.md) | Which stage to fix first |
| [client-types.md](references/client-types.md) | What changes for a store, service business, SaaS, marketplace and others |
| [strategy-principles.md](references/strategy-principles.md) | Portfolio thinking and the market-quality gate |
| [market-sizing.md](references/market-sizing.md) | "Is this market big enough?" |
| [measurement-framework.md](references/measurement-framework.md) | North star and leading indicators |
| [team-and-agency-model.md](references/team-and-agency-model.md) | Who to hire, what to outsource |
| [ops-stack-mapping.md](references/ops-stack-mapping.md) | Section 11 |
| [idea-cross-reference.md](references/idea-cross-reference.md) | Section 12 |
| [quality-bar.md](references/quality-bar.md) | The final check |
| [ideas-by-category.md](references/ideas-by-category.md), [guerrilla-marketing.md](references/guerrilla-marketing.md) | The 139 ideas, and offline tactics |

**A finished example:** [example-store.md](references/example-store.md) is a 90-day plan for a made-up WooCommerce store. Copy how specific it is, not its numbers.

Dense, not padded. If a section has nothing to say, write one honest line and move on.

## Questions that matter most

1. What has to be true in 90 days for this to have been worth it?
2. What's the margin on a typical order or job?
3. How many hours a month can your own team really give?
4. What's working today that we shouldn't touch?
5. What did you try that failed, and how was it run?
6. What's started and stuck, and who is it waiting on?
7. When are you busiest, and when are you quiet?
8. What looks urgent but isn't?

SaaS switch on, add: funding round and runway, churn, beta or live, and what budget unlocks when.

## Output

The plan is the file. In chat, give:

1. The bottleneck, in one sentence.
2. The three bets.
3. The file path.
4. Decisions needed before week one.

## Where to go next

- **product-marketing**, **customer-research**: the inputs are weak.
- **analytics**: question 1 was a "no."
- **seo-audit**, **programmatic-seo**, **content-strategy**, **site-architecture**: the deep work inside a bet.
- **marketing-psychology**: pages that don't convert.
- **marketing-loops**: what keeps running after day 90.
