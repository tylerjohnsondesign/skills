---
name: public-relations
description: "Earns press for clients: local and trade media, product launches, client stories, journalist pitches, press releases, source requests such as HARO, podcast prep and newsjacking, plus crisis responses. Use when a client wants coverage, asks whether something is newsworthy, has to answer a reporter, or is in trouble. Public relations, not pull requests. Nothing is sent without the client's written approval."
metadata:
  maintainer: Tyler Johnson
  version: "1.0.0"
  based-on: "public-relations from coreyhaines31/marketingskills (MIT), modified by Tyler Johnson"
---

# Public relations

The product is never the story. The story is the person, the data, the fight or the place. The product is the evidence.

## Who this is for

Default: agency work for a client, a WooCommerce store or a service business. Start local, then trade, then national. Read `.agents/brands/<slug>/product-marketing.md` first, then `.agents/product-marketing.md`, then the legacy `.claude/product-marketing.md`. If several clients exist and none was named, ask which. SaaS and tech press lists are here for when they fit.

## Approval gate

You are speaking for someone else's company. **Nothing goes to a journalist, platform, wire or the public until the client approves the exact text.**

1. Draft it.
2. List every fact, number, name and quote, with its source. Mark anything unconfirmed.
3. Send the client the final text, who gets it, and when it goes.
4. Get written approval from the person named as approver. Silence isn't approval. "Looks good" on an earlier draft isn't either.
5. Anyone named, quoted or pictured has agreed to it, including the client's own customers. Get it in writing.
6. Any change after approval goes back to step 3.

Never invent a quote. Draft one for the named person to edit and approve, and mark it `DRAFT QUOTE, NOT APPROVED` until they do.

**Reactive stories move faster than approvals.** Agree in advance on the approver, a backup, a response time, and 3-5 pre-approved positions. Without that, skip newsjacking.

Once approved, the user or client sends it. Don't send anything yourself without a clear yes for that message.

## Is it worth it?

Say no when it's no.

**Yes, if there is:**
- A real story: own data, a strong opinion, a customer with a sharp before and after, a first, or a local angle on something in the news.
- A person who will talk. Journalists want the owner, not the agency.
- Somewhere for attention to land, such as a page, product or booking form that works on a phone.

**Not yet, if:**
- The whole story is "we exist" or "we redesigned our website."
- Nobody can answer a reporter the same day.
- The product is out of stock or checkout is broken.
- They expect sales by Friday. Press builds trust, links, search demand and AI citations. It rarely sells directly.

## Find the story

| Client | Angles that work |
|---|---|
| Store | Origin of an unusual product, order data that shows a trend, gift-guide fit, made here, a customer using it in a way nobody expected |
| Service business | What they see that the public doesn't, seasonal warnings, cost of getting it wrong, apprentices and hiring, community work that really happened |
| App or SaaS | Usage data, a founder with a reason, a broken system worth fighting |

Every story bends toward one of three shapes: founding story, David and Goliath, or an enemy. The enemy is a broken system, never a competitor. More in [references/story-angles.md](references/story-angles.md).

**Quick test:** would someone who will never buy this still read it? If not, keep digging.

## Where to pitch

1. **Local press.** The easiest yes. They need local stories every day.
2. **Trade press.** Fewer readers, the right readers.
3. **Niche podcasts and newsletters.** Often better than a newspaper.
4. **Gift guides and product roundups.** For stores. Long lead times.
5. **National press.** Only with a national story. Local coverage helps you get there.

Outlets, timing, gift guides and launch plans: [references/local-and-trade-press.md](references/local-and-trade-press.md). Tech, SaaS and AI outlets: [references/media-outlets.md](references/media-outlets.md).

## Which job is it?

| Job | Do this |
|---|---|
| Pitch a story | [references/journalist-pitching.md](references/journalist-pitching.md). Build a scored list from recent bylines, not from a bought database |
| Product or location launch | The launch plan in [references/local-and-trade-press.md](references/local-and-trade-press.md) |
| Client story or case study as news | Customer consent first, then numbers the customer confirms, then the pitch |
| React to the news | [references/newsjacking.md](references/newsjacking.md). Score it, draft 2-3 angles, pick one. Never attach a client to a tragedy |
| Answer HARO, Qwoted or Featured | [references/press-platforms.md](references/press-platforms.md). Under 200 words, answer first, real expert |
| Write a press release | [references/press-releases.md](references/press-releases.md). A release is a record, not a pitch |
| Prepare for a podcast | [references/podcast-guest-prep.md](references/podcast-guest-prep.md) |
| Something went wrong | Below |
| Get backlinks | Press earns the best links at the highest effort. Ask suppliers, partners and associations first. Never pay for a link dressed up as coverage |

## Pitch check

Every answer must be yes, or don't send:

- [ ] This person covered this subject recently. You read their last five pieces.
- [ ] Something just happened or is about to.
- [ ] They could write the story from this email: facts, a quote, a name, a phone number, a photo.
- [ ] The subject line could be the headline.
- [ ] Under 150 words.
- [ ] No "revolutionary," "game-changing," "disruptive" or "synergy."
- [ ] The ask is clear: interview, exclusive, embargo or quote.
- [ ] It says you work for the client. Never pose as a neutral source or a fan.
- [ ] **The client approved this exact text.**

Follow up once, with something new. Then stop.

## When something goes wrong

Breach, injury, viral complaint, recall, outage, staff conduct. Speed matters, accuracy matters more.

1. Set the severity.
2. Confirm what is known. Write down what isn't.
3. One spokesperson. Everyone else refers questions to them.
4. Pause scheduled posts, emails and ads.
5. Holding statement, approved, with the time of the next update.
6. Keep that promise, even if the update is "nothing new yet."

**Get the client's lawyer before saying anything about fault** in a breach, injury, lawsuit or regulator contact. Tell their insurer too. Breach notices have legal deadlines, and counsel decides them.

For a store, a breach also means the host, the payment provider and preserving logs. Don't wipe the site before someone has captured evidence.

Never delete honest bad reviews, threaten reviewers or post fake good ones.

Playbooks: [references/crisis-communications.md](references/crisis-communications.md). Templates: [references/statement-templates.md](references/statement-templates.md).

## Press page

Build it once, at `/press`. On WordPress a normal page is enough.

- One-paragraph description, ready to copy
- Owner bio and headshot, high resolution
- Logos in SVG and PNG, light and dark
- Product, team and location photos that press may use, with the credit line
- Facts: founded, location, size
- Past coverage
- A named person, an email and a phone number. Not a form

Promise a reply time only if someone will keep it.

## Measure it

| Track | Why |
|---|---|
| Placements, and whether they were on the target list | Activity |
| Links earned and from where | Search value |
| Referral visits and what they did next | Did anyone care |
| Brand searches before and after | Did anyone remember |
| Brand mentions in AI answers | See `ai-seo` |
| Customers who say they saw it | The one that counts. Add "How did you hear about us?" |

Ignore advertising value equivalency. It is a made-up number.

## Output

Verdict on newsworthiness first. Then the angle, the target list with a reason for each name, the draft, the fact table with sources, and the approval status. Keep the working media list in the client's folder, next to `product-marketing.md`.

## Related skills

`product-marketing` for positioning and proof. `customer-research` for customer stories. `content-strategy` to reuse coverage. `ai-seo` for citations in AI answers.
