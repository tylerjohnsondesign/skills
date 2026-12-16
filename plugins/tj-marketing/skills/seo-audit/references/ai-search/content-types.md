# AI SEO by Content Type

Tactical guidance for optimizing specific content types for AI search citation. These tactics work for non-Google AI engines (ChatGPT, Claude, Perplexity, Copilot) and don't hurt Google AI Overviews / AI Mode.

For the cross-cutting strategy, see [ai-search.md](../ai-search.md).

---

## SaaS Product Pages

**Goal:** Get cited in "What is [category]?" and "Best [category]" queries. (Citation is the realistic goal here; being *recommended* in the answer depends on offsite consensus — see [citations-vs-recommendations.md](citations-vs-recommendations.md).)

**Optimize:**
- Clear product description in first paragraph (what it does, who it's for)
- Feature comparison tables (you vs. category, not just competitors)
- Specific metrics ("processes 10,000 transactions/sec" not "blazing fast")
- Customer count or social proof with numbers
- Pricing transparency (AI cites pages with visible pricing) — add a `/pricing.md` file so AI agents can parse your plans without rendering your page (see [machine-readable-files.md](machine-readable-files.md))
- FAQ section addressing common buyer questions

---

## Blog Content

**Goal:** Get cited as an authoritative source on topics in your space.

**Optimize:**
- One clear target query per post (match heading to query)
- Definition in first paragraph for "What is" queries
- Original data, research, or expert quotes
- "Last updated" date visible
- Author bio with relevant credentials
- Internal links to related product/feature pages

---

## Comparison / Alternative Pages

**Goal:** Get cited in "[X] vs [Y]" and "Best [X] alternatives" queries.

**Optimize:**
- Structured comparison tables (not just prose)
- Fair and balanced (AI penalizes obviously biased comparisons)
- Specific criteria with ratings or scores
- Updated pricing and feature data

---

## Industry / Segment Pages

**Goal:** Get recommended when a prompt names an industry or company size ("email marketing software for e-commerce," "RFP software for government," "enterprise [category]"). Models increasingly sort brands into segments and personalize answers, so a generic page can lose to a competitor's segment page.

**Optimize:**
- One page per core industry or segment you actually serve, with industry-specific workflows, integrations, compliance, and customer proof
- Start with core segments. Many pages are fine if each adds real, segment-specific value; templated pages that only swap the industry name are what the scaled-content policy targets (see the `programmatic-seo` skill)
- Match the segment language used on your third-party profiles (see [positioning-and-consensus.md](positioning-and-consensus.md))

---

## Documentation / Help Content

**Goal:** Get cited in "How to [X] with [your product]" queries.

**Optimize:**
- Step-by-step format with numbered lists
- Code examples where relevant
- Supported structured data matching visible content (Google retired HowTo rich results in September 2023)
- Screenshots with descriptive alt text
- Clear prerequisites and expected outcomes

---

## Store Product and Category Pages

**Goal:** Get cited for "best [product] for [use]", "[product] vs [product]", "does [product] work with [thing]", and store-policy questions.

**Product pages:**
- First paragraph says what it is, who it's for, and the one spec that decides the purchase
- Specs as an HTML table, not an image or a PDF
- Compatibility, sizing, and "not for" stated as text
- Price, stock, shipping cost, and return window visible in the initial HTML
- Your own product copy. A manufacturer description shared by every reseller gives an engine no reason to cite you
- Reviews rendered as text, not only through a third-party widget script

**Category pages:**
- A short buying answer above or below the grid: how to choose, with the deciding criteria
- A comparison table of the main options with real differences
- Links to the buying guide and to the top products by use case

Where each field lives in WooCommerce, Laravel, and React: [stack-implementation.md](stack-implementation.md).

---

## Local Business / Ecom (Google emphasis)

Google's AI features pull from product feeds and business profiles for local + ecom queries. Optimize:

- **Merchant Center feeds** kept current with accurate inventory, pricing, attributes
- **Google Business Profile** complete with hours, services, photos, posts, Q&A answered
- **Reviews** — recent + sufficient volume; respond to reviews to signal active management
- **Service area schema** for local services
- **Business Agent** (where available) for conversational customer engagement
