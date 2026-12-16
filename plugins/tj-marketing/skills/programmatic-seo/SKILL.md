---
name: programmatic-seo
description: "Plans and builds SEO pages at scale from templates and real data on WordPress (custom post types, ACF), WooCommerce (attributes, categories), Laravel or React. Use for location, service-area, comparison, compatibility, directory or '[X] for [Y]' page sets, or to judge whether a set will rank or look thin. Includes a thin-page gate before anything is indexed. For audits use seo-audit, for editorial planning use content-strategy."
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "programmatic-seo from coreyhaines31/marketingskills (MIT), modified by Tyler Johnson"
---

# Programmatic SEO

The template is the easy part. If you don't have data that makes each page different, you don't have a programmatic SEO project. You have a spam problem waiting to happen.

100 good pages beat 10,000 thin ones. Say so when the client asks for 10,000.

## Who this is for

Default: agency work for a client, either a WooCommerce store or a service business.

Read `.agents/brands/<slug>/product-marketing.md` first, then `.agents/product-marketing.md`, then the legacy `.claude/product-marketing.md`. Don't ask for anything already in there. If several clients exist and none was named, ask which one. SaaS patterns such as integration pages still apply when the client is SaaS.

## Step 1: Should this exist?

Answer these before designing anything:

1. **Demand.** Do people search the pattern? Check real volume for 10–20 sample combinations, not just the biggest one.
2. **Data.** What do you know per page that a competitor can't copy by swapping a word?
3. **Business fit.** Can the client sell, ship, or serve every page in the set?
4. **Competition.** Who ranks now? If it's all national brands and directories, pick a narrower pattern.

Any "no" on 1–3 kills that pattern. Say it plainly and offer the smaller version: a dozen strong hand-built pages is often the right answer.

**Data, strongest to weakest:**

1. Proprietary: jobs done, test results, fitment data, measurements
2. Product-derived: orders, usage, what's bought together
3. User-generated: reviews, photos, questions
4. Licensed
5. Public: anyone can use it, so it can't carry a page alone

Clients usually own more than they think. Ask for job records, the supplier spec sheet, and the support inbox. Strip personal details before any of it goes on a page.

## Step 2: Pick the pattern

| Client | Pattern | Needs |
|---|---|---|
| **Store** | "[attribute] [category]": waterproof hiking boots | Enough matching stock, real selection advice |
| **Store** | "[part] for [make/model]" | Verified compatibility data |
| **Store** | "[product] vs [product]" | Real spec differences, a clear pick |
| **Store** | "best [category] for [use]" | First-hand reasoning, not a sorted grid |
| **Service** | "[service] in [city]" | Real work there: jobs, photos, crew, local rules, reviews |
| **Service** | "[service] cost" by type or size | The client's actual price ranges |
| **App** | Directory, profile, or listing pages | Public records with enough fields each |
| **SaaS** | Integrations, templates, "[product] for [audience]" | A working integration, a usable template, real customer proof |

All 12 patterns, with requirements and URL structures, are in [playbooks.md](references/playbooks.md). Patterns can combine, such as "[service] for [property type] in [city]", but every variable you add multiplies thin pages.

**City pages deserve extra suspicion.** A page for a city the business has never worked in is a doorway page. It must never imply an office that doesn't exist.

## Step 3: Design the template

Every page needs:

- A title and H1 that read naturally for every row, including the longest and strangest values
- An opening that answers the query with this page's own facts
- At least two sections driven by data that differs between pages
- Sections that **disappear** when their data is missing. No "0 results" and no empty headings
- Links: up to the hub, across to genuinely related pages
- One next step that matches the intent: buy, quote, book, or call

**The swap test:** cover the variable in the title. If you can't tell which page you're on from the body, it's thin.

URL rules: subfolder over subdomain, readable slugs, no IDs, no dates. Decide URLs once. Changing 500 later is a migration.

## Step 4: Pass the thin-page gate

**No page gets indexed until it passes.** Build the gate into the template so it runs per page, not once at launch. New pages start as `noindex` and out of the sitemap.

| Check | Pass |
|---|---|
| **Own data** | At least 3 populated facts that differ from sibling pages |
| **Substance** | Enough items or content to be useful. A category page with one product fails |
| **Demand** | The query, or its parent pattern, has evidence of searches |
| **Distinct intent** | No existing page already targets it |
| **True** | The client really sells it, ships it, or works there |
| **Swap test** | Passes on a read by a person |

The thresholds are starting points. Set them with the client, write them down, and don't lower them to hit a page count.

**When a page fails:** add data, merge it into its parent, or leave it noindexed. If most of the set fails, the pattern is wrong. Stop.

**When a live page stops passing** (stock sold out, data went stale), it drops back to noindex, or redirects if it's gone for good.

Pages must be crawlable for `noindex` to work. Don't also block them in robots.txt.

## Step 5: Build it

Use the stack the client already has. How to build the set and the gate on each one: [stack-builds.md](references/stack-builds.md).

| Stack | Build with |
|---|---|
| WordPress | Custom post type, ACF fields, WP-CLI or importer, one template |
| WooCommerce | Product categories or attribute archives with their own copy |
| Laravel | Eloquent models, slug-bound routes, Blade, a `published` scope tied to the gate |
| React | Next.js static generation, or pages served by the CMS or Laravel. Not a client-rendered app |

Choosing a new platform, or checking limits: [implementation-platforms.md](references/implementation-platforms.md).

## Step 6: Pilot, then batches

**The 10-page rule.** Build and publish 10 pages. Generate no more until the pilot passes. It applies even when the data for 2,000 is ready and the client is in a hurry.

1. **Pick the 10 on purpose.** Six with the fullest data and best demand, two typical, two with the thinnest data that still pass the gate. Ten perfect pages prove nothing about the rest.
2. **Link them** from the hub, put them in their own sitemap, and request indexing for the hub.
3. **Wait 3-4 weeks.** Check each URL with URL Inspection in Search Console.

| Pilot result | Do |
|---|---|
| 8 or more indexed, and impressions starting | Go to batches |
| 5 to 7 indexed | Compare the ones left out with the ones that got in. Fix the template or data, wait again |
| Fewer than 5, or "Crawled - currently not indexed" on most | Stop. Google has seen them and passed. Change the pattern or build fewer pages by hand |

The cut-offs are working rules, not Google's. A new domain is slower, so give it longer before you judge. Tell the client the date of the check when you publish.

**Then batches:**

1. **Ship the next best 20-50.**
2. **Wait for evidence.** Indexed? Impressions? Any orders or calls?
3. **Fix the template before adding rows.** Every flaw is multiplied by the page count.
4. **Expand** only while new pages index and earn impressions.

Put the set in its own sitemap file so Search Console reports it separately.

**Before the pilot and each batch:**
- [ ] Gate passed for every page in the batch
- [ ] Unique titles and descriptions, checked in a crawl
- [ ] Server-rendered HTML
- [ ] Self-referencing canonical
- [ ] Linked from a hub that is linked from the main site
- [ ] Structured data matches visible content
- [ ] Template tested with the longest, shortest, and emptiest rows

**Watch:** the share of pages indexed, "Crawled - currently not indexed" rising, impressions per page, and conversions. If Google declines to index most of a batch, that's a quality verdict. Don't resubmit, improve or prune.

## What gets sites hurt

- City-name swaps and doorway pages
- AI-written filler around a thin row. Google's scaled content abuse policy covers it however it was made
- Pages for combinations nobody searches or the client can't deliver
- Two patterns targeting the same query
- Publishing everything at once, then finding the template bug

## Deliver

1. **Verdict:** build, build smaller, or don't.
2. **Pattern:** variables, page count after the gate, demand evidence with its source.
3. **Data map:** each field, where it comes from, who updates it, how often.
4. **Template:** URL, title, description, sections, display conditions, schema, links.
5. **Gate:** the checks and thresholds for this set.
6. **Build plan:** stack, files, import method.
7. **Pilot:** the 10 URLs, why each was picked, the check date, and what must be true to continue. Then the batches.

## Hand off to

- **seo-audit:** the set is live and not performing
- **site-architecture:** where the set sits in navigation and URLs
- **customer-research:** finding the real phrases and questions
- **content-strategy:** when the answer is a few strong pages instead
