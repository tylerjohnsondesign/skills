# AI search

SEO gets a page ranked. This gets it cited. It sits on top of SEO, it doesn't replace it. If the site can't be crawled or doesn't rank for anything, stop and do the main audit in [SKILL.md](../SKILL.md) first.

What is true and what isn't:

- **Google says you don't need special markup, AI files, or separate AI content** for AI Overviews or AI Mode.
- **Other engines do reward clear structure:** direct answers, tables, dated facts, named sources.
- **Cited is not recommended.** Your page can be the source for an answer that recommends someone else.
- **Nobody can guarantee a citation.** Answers change between runs. Don't promise a client a number.

## Who this is for

Default: agency work for a client, either a WooCommerce store or a service business.

Read `.agents/brands/<slug>/product-marketing.md` first, then `.agents/product-marketing.md`, then the legacy `.claude/product-marketing.md`. Don't ask for anything already in there. If several clients exist and none was named, ask which one. SaaS and developer-tool guidance is in the files below for when it fits.

## Load what you need

Read [how-ai-search-works.md](ai-search/how-ai-search-works.md) once at the start. Open the rest only when the question needs them.

| Question | Reference |
|---|---|
| How do I set this up on WordPress, WooCommerce, Laravel or React? | [stack-implementation.md](ai-search/stack-implementation.md) |
| How do I handle product, category, blog, docs, or local pages? | [content-types.md](ai-search/content-types.md) |
| How should an answer block, comparison, or definition be written? | [content-patterns.md](ai-search/content-patterns.md) |
| Can agents reach and read the site? Can they buy? | [agent-readiness.md](ai-search/agent-readiness.md) |
| Is llms.txt, a pricing file, or OKF worth it? | [machine-readable-files.md](ai-search/machine-readable-files.md), [okf.md](ai-search/okf.md) |
| Where do I start for one engine? Which crawlers are which? | [platform-ranking-factors.md](ai-search/platform-ranking-factors.md) |
| Why are we cited but never recommended? | [citations-vs-recommendations.md](ai-search/citations-vs-recommendations.md) |
| AI says something wrong about us | [answer-accuracy.md](ai-search/answer-accuracy.md), [fact-consistency.md](ai-search/fact-consistency.md) |
| AI describes us as the wrong kind of business | [positioning-and-consensus.md](ai-search/positioning-and-consensus.md) |
| Which prompts do we track, and how often? | [prompt-portfolio.md](ai-search/prompt-portfolio.md) |
| Did an engine change what it cites, or is this noise? | [format-volatility.md](ai-search/format-volatility.md) |
| How do we measure visits and sales from AI answers? | [ai-attribution.md](ai-search/ai-attribution.md) |
| Is ChatGPT Shopping worth it? Other languages? | [multilingual-and-commerce.md](ai-search/multilingual-and-commerce.md) |
| Do LinkedIn or YouTube help? | [linkedin-ai-citations.md](ai-search/linkedin-ai-citations.md), [youtube-ai-citations.md](ai-search/youtube-ai-citations.md) |
| Which tool does a coding agent pick? | [agent-defaults.md](ai-search/agent-defaults.md) |

**Weigh evidence in this order:** official documentation, controlled experiments, large datasets (often from vendors selling tracking), then case studies. Documentation wins on eligibility and crawler rules. Check the date on any statistic, and never turn a study's percentage into a client forecast.

## Step 1: See where they stand

Ask which engines matter, which questions make money, and who the client loses to. Then test 10–20 prompts, written the way people type into a chat box.

| Stage | Store | Service business |
|---|---|---|
| Problem | "my feet hurt after hiking, what do I need" | "water stain on ceiling, who do I call" |
| Options | "best waterproof boots for wide feet" | "best roofers in Roanoke" |
| Comparison | "[brand A] vs [brand B] boots" | "[company] vs [company]" |
| Check | "is [store] legit" | "[company] reviews, are they licensed" |
| Buy | "[product] price and return policy" | "how much does [company] charge" |

Log every run as you go, in the format under [The before and after log](#the-before-and-after-log):

| Prompt | Engine | Runs cited | Runs recommended | Who won | Source it used |
|---|---|---|---|---|---|

Rules:

- **Run each prompt 3–5 times per engine.** Report the rate with its sample: "cited 2 of 5." One run is an anecdote.
- **Track prompts that could change revenue.** A citation for a glossary question sells nothing.
- Merge wording variants into one prompt.

When a competitor wins, open the page it was cited from. Is it clearer, better sourced, fresher, or on someone else's site entirely?

- **AI states something wrong or vague:** the page that should own that fact doesn't say it plainly. Fix that page first.
- **The client is absent:** the cited sources are the target list for press, reviews, and directories.

## Step 2: Check access

Content work is wasted if the crawler gets a 403.

```bash
node <skill-dir>/scripts/check-ai-crawlers.mjs https://example.com --probe
```

This reads robots.txt rules per crawler and probes for CDN or firewall blocks. It sends each user agent from your own IP, so a CDN that verifies bots by IP can treat the real crawler differently. Confirm in the CDN's bot settings. Treat a block as a finding, never bypass it. A robots.txt 4xx means allow all. A 5xx means disallow all (RFC 9309).

**Crawlers do different jobs. Don't treat them as one switch.**

| Job | Agents |
|---|---|
| Search discovery | `OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`, `meta-webindexer`, plus `Googlebot` and `Bingbot` |
| Fetching for a user right now | `ChatGPT-User`, `Claude-User`, `Perplexity-User`, `meta-externalfetcher` |
| Possible model training | `GPTBot`, `ClaudeBot`, `meta-externalagent` |
| Google product control | `Google-Extended` covers certain training and grounding. Search Console separately controls inclusion in Search generative AI. Check the [EEA eligibility and scope](ai-search/platform-ranking-factors.md#eea-aggregator-and-supplier-features) before advising an opt-out |

- Default: one `User-agent: *` rule that allows agents. Add named groups only for deliberate exceptions.
- A named group **replaces** the `*` rules for that bot. Repeat any rules you still want.
- Blocking training is the client's call. It doesn't necessarily block citations. Ask, don't decide for them.
- The site's firewall, host, and security plugin can each block bots without robots.txt saying so.

Then confirm the pages are indexed. AI Overviews and Gemini draw on Google's index, ChatGPT and Copilot on Bing-based results, Claude on Brave's. A site missing from Bing Webmaster Tools is a common, cheap fix.

## Step 3: Fix the pages

Take the pages that should win Step 1's prompts. For each one:

- [ ] The first paragraph answers the question
- [ ] Each key passage makes sense when lifted out alone
- [ ] Headings match how people ask
- [ ] Comparisons are HTML tables, processes are numbered lists
- [ ] Facts have numbers, dates, and sources
- [ ] A named person with relevant experience stands behind it
- [ ] Price, stock, hours, and policies are text in the initial HTML, not images or widgets
- [ ] Schema matches what's visible
- [ ] Last meaningful update is real and recent

Around 40–60 words is a common target for an answer passage. No study has measured an optimum. Write normal paragraphs with headings. Google says plainly not to break content into tiny pieces for AI.

**What moved visibility in the Princeton GEO study** (KDD 2024, position-adjusted word count against an unoptimized baseline):

| Change | Effect |
|---|---|
| Add quotations from named experts | +41% |
| Add statistics with sources | +31% |
| Improve fluency | +28% |
| Cite sources | +27% |
| Use correct technical terms | +18% |
| Make it easier to understand | +14% |
| Authoritative tone | +10% |
| More varied vocabulary | +6% |
| Keyword stuffing | **-8%** |

It's a benchmark, not a promise. Citing sources lifted a 5th-ranked site's visibility 115% but cut top-ranked sites' by 30%. Never invent a quote or a number to get the effect.

**Freshness is substance.** Update the visible date and `dateModified` only when the content really changed. Swapping the year is misrepresentation. Keep the original `datePublished`. See Google's [byline date guidance](https://developers.google.com/search/docs/appearance/publication-dates).

### Store pages

This is where most client money is, and where most stores are weakest. They publish the manufacturer's text and hope.

- **Product pages:** who it's for, who it isn't for, specs as a table, compatibility, total cost with shipping, return window, reviews as text.
- **Category pages:** how to choose, then the grid. An engine can't cite a grid of thumbnails.
- **Feed:** Merchant Center data must match the page. Price, stock, and identifiers.
- **Agents that buy:** `/cart` and `/checkout` must not answer them with a bot challenge. See the store checks in [agent-readiness.md](ai-search/agent-readiness.md).

### Schema

Useful for helping engines parse a page. No well-documented study isolates a lift in AI citations, and [Google says it isn't required](https://developers.google.com/search/docs/appearance/ai-features) for its AI features. Use `Product`, `Organization` or `LocalBusiness`, `Article`, and `Review` or `AggregateRating` where the content is really there.

Don't add `FAQPage` or `HowTo` for Google. FAQ rich results ended May 7, 2026, HowTo in September 2023.

WooCommerce and the SEO plugin probably print most of this already. Check before adding more: [stack-implementation.md](ai-search/stack-implementation.md).

## Step 4: Get other people to say it

Engines cite company sites a lot (about 57% of citations in one large dataset, Profound, July 2026), but **recommendations** follow what everyone else says. A store or contractor can't fix that from its own blog.

| Client | Work on |
|---|---|
| **Store** | Independent product reviews, buying guides in niche press, YouTube reviews, genuine forum presence, marketplace ratings |
| **Service business** | Google reviews, Business Profile, trade associations, local press, chamber and licensing directories |
| **SaaS** | G2, Capterra, analyst lists, integration partners |

- Every profile describes the business the same way: same name, category, specialties, service area.
- Do it honestly. No fake reviews, paid-for "independent" lists, or forum spam. Fake or misleading reviews can break the FTC's 2024 rule.
- Don't bet on one channel. Reddit was nearly wiped from ChatGPT's citations by August 2026 retrieval changes.
- Self-ranked "best of" lists can backfire. In one 100-query B2B study, 69% of the AI Overview citations those lists earned came in answers recommending competitors.

Press and review outreach goes to real people in the client's name. The client approves every message before it is sent.

## Step 5: Choose formats with care

Formats go in and out of favor. When ChatGPT 5.6 shipped in August 2026, listicle citations fell 50.5% and comparison pages 32.1%, while official pages rose. Comparisons still work in Google, Gemini, and Perplexity.

Safe everywhere: original data, complete guides, and the client's own product, service, price, and policy pages written clearly.

Weak everywhere: generic posts, gated content, PDFs, anything undated with no author.

**llms.txt and friends:** cheap, optional, low priority. Not used by Google's AI features. Never sell it to a client as a fix.

## Step 6: Measure

| Metric | How |
|---|---|
| Cited and recommended rate by prompt topic | The Step 1 table, monthly, same prompts |
| Google AI features | Search Console's Generative AI reports: impressions, clicks, and CTR (clicks and CTR added [December 1, 2026](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)). Excludes the Gemini app |
| AI referral visits and orders | Analytics, AI referrers grouped into one channel |
| Visits that arrive later | Branded search and direct, plus "how did you hear about us" at checkout or on the quote form |

A missing Search Console report can mean too few impressions or that the property opted out. It says nothing about ChatGPT or Claude.

### The before and after log

Without a "before", nobody can tell whether the work helped. Save the first test before changing a single page.

File: `.agents/brands/<slug>/ai-search-log.csv`. Add rows. Never edit old ones.

```csv
date,round,prompt,engine,location,runs,cited,recommended,winner,sources,notes
2026-01-12,before,best waterproof boots for wide feet,ChatGPT,US,5,1,0,Example Outfitters,example.com/wide-boots,
```

(Example row.)

1. **Round `before`:** every prompt, each engine, 3-5 runs. Save the date, the location and whether you were signed in, because answers depend on them.
2. **List what changed** and when, in `notes` or the developer task list.
3. **Round `day-60`:** 60 days after the fixes go live, run the same prompts, word for word, on the same engines, the same number of times. Give the user that date, and offer to schedule a reminder.
4. **Compare only prompts in both rounds.** Report counts: "cited in 4 of 50 runs before, 11 of 50 after."
5. **Say what else could explain it.** Engines change on their own. Keep two or three control prompts you did nothing about. If they moved too, it was probably the engine.

When someone asks to rerun the test, read this file first and use its prompts.

### Monitoring

Manual is enough for most clients: 20 prompts, three engines, once a month, in a sheet. Pay for a tool when the client has hundreds of prompts or several markets.

| Tool | Suits |
|---|---|
| Otterly AI, ZipTie | Smaller sets across the main engines |
| Peec AI | Many prompts across the most engines |
| LLMrefs | Starting from an existing keyword list |
| Ahrefs Brand Radar, Semrush | Already paying for the suite |
| Profound | Larger programs |

Check current coverage and price before recommending one. Trackers sample differently, so don't compare numbers between them.

## Don't

1. Write separate pages "for AI." That risks Google's scaled content abuse policy.
2. Mass-produce thin variations.
3. Fake mentions, awards, reviews, or quotes.
4. Block or allow every AI bot as if they were the same.
5. Put the main content behind JavaScript that has to run first.
6. Hide prices where a visitor, or an agent, can't read them. If the client can't publish a price, publish a range and what changes it.
7. Report a single run as a result.

## Deliver

1. **Verdict:** are they visible, for what, and what's the main thing stopping them.
2. **Evidence:** the prompt table with sample sizes and dates.
3. **Blockers:** access or indexing faults.
4. **Page fixes:** page, change, reason, fix location.
5. **Off-site targets:** the specific sources the engines cite.
6. **Measurement:** the log file with the `before` round filled in, the day-60 rerun date, and who runs it.
7. **Not worth doing:** what the client may have heard about and should skip.

## Hand off to

- **content-strategy:** what to publish to cover the gaps
- **programmatic-seo:** the same page type across many products or places
- **analytics:** AI referral channels and conversion tracking
