---
name: site-architecture
description: "Plans or restructures a website: which pages it needs, hierarchy, navigation, URLs, internal links, and redirect maps for migrations. Covers WordPress permalinks and taxonomies, WooCommerce categories vs tags vs attributes, Laravel routes and React apps. Use when asking where something belongs, changing URLs, or moving platforms. Not XML sitemaps (seo-audit) or choosing topics (content-strategy)."
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "site-architecture from coreyhaines31/marketingskills (MIT), modified by Tyler Johnson"
---

# Site Architecture

Decide what pages exist, where they live, and how people get to them. Do it before design and before anyone opens the menu editor.

Two opinions that settle most arguments:

- **Structure follows how customers shop or search,** not the client's org chart.
- **A URL that works stays where it is.** "Cleaner" is not a reason to change a ranking URL.

## Who this is for

Default: agency work for a client, either a WooCommerce store or a service business.

Read `.agents/brands/<slug>/product-marketing.md` first, then `.agents/product-marketing.md`, then the legacy `.claude/product-marketing.md`. Don't ask for anything already in there. If several clients exist and none was named, ask which one. SaaS and docs structures are covered in the templates for when they fit.

## Step 1: Get the facts

Pull what you can before asking. On an existing site: the sitemap, the menus, the permalink settings, top pages from Search Console, and the route list if you have the code.

Then ask only what's missing:

- New site, restructure, or platform move?
- The five pages that make the most money?
- What can't visitors find today? Support tickets and site search answer this better than the client does.
- Who adds pages after launch, and how often?

**Restructuring?** Export every live URL with its clicks, links, and conversions first. You can't protect what you haven't listed.

## Step 2: Set the hierarchy

| Site | Depth | Core sections | URL pattern |
|---|---|---|---|
| **Store** | 3–4 | Shop, categories, products, guides, help | `/product-category/boots/`, `/product/trail-boot/` |
| **Service business** | 2–3 | Services, areas, work, about, contact | `/services/roof-repair/`, `/areas/blacksburg/` |
| **Content** | 2–3 | Topics, posts, about | `/blog/post-name/` |
| **App or SaaS** | 2–3 | Features, pricing, docs, login | `/features/name`, `/docs/section/page` |

Full templates: [site-type-templates.md](references/site-type-templates.md).

Rules:

- **Important pages within three clicks of home.** A money page at four or more is a fault.
- **As flat as the navigation allows.** Past about 20 items under one parent, add a level.
- **One page per intent.** "Roof repair" and "roof replacement" are two pages. "Roof repair" and "roof fixing" are one.
- **A page needs a job.** No search demand, no nav need, and no sales use means no page.

Draft it as a tree, with URLs:

```
Home (/)
├── Shop (/shop/)
│   ├── Boots (/product-category/boots/)
│   │   └── Hiking (/product-category/boots/hiking/)
│   └── Care (/product-category/care/)
├── Guides (/guides/)
│   └── How to size hiking boots (/guides/hiking-boot-sizing/)
├── Help (/help/)
│   ├── Shipping (/help/shipping/)
│   └── Returns (/help/returns/)
├── About (/about/)
└── Contact (/contact/)
```

## Step 3: Fit it to the stack

The structure has to survive the CMS. Read [wordpress-woocommerce-laravel.md](references/wordpress-woocommerce-laravel.md) before promising any URL. The short version:

| Decision | Call |
|---|---|
| WordPress page, post, or custom post type | Page for one-offs. Post for dated articles. Custom post type for anything repeated with the same fields |
| WooCommerce category | What the product **is**. Drives navigation and URLs |
| WooCommerce attribute | A **property** shoppers filter or choose by: size, color, material |
| WooCommerce tag | Rarely needed. If you can't say how it differs from a category, skip it |
| Laravel | Name every route, bind by slug, and build links with `route()` so a URL can change in one place |
| React | Every public view needs its own URL that loads directly, not only state |

## Step 4: Navigation

- **Header:** 4–7 items, ordered by value. Cart and account are icons and don't count. The main action sits last and looks like a button.
- **Labels say what's behind them.** "Boots," not "Explore." Use the customer's word.
- **Mega menu:** only for a catalog that needs one. 3–4 columns at most.
- **Footer:** help, policies, contact, secondary links. Shipping and returns belong here on every store page.
- **Phone number in the header** for service businesses, tappable on mobile.
- **Breadcrumbs** on anything below the first level. They follow the hierarchy, and every item except the current page is a link.
- **Checkout:** cut the navigation to a logo, contact, and policies.

Design mobile first: the menu most people use is the one behind the icon. Search must be visible on a store with more than a few dozen products. More patterns: [navigation-patterns.md](references/navigation-patterns.md).

## Step 5: URLs

1. Readable: `/guides/boot-sizing/`, not `/?p=123`
2. Lowercase, hyphens, short
3. One trailing-slash policy, enforced by redirect. WordPress uses the slash by default, Laravel doesn't
4. No dates in post URLs
5. No parameters for real content
6. One pattern per type. Don't mix `/services/x` and `/our-services/y`
7. No price, year, or stock status in a slug that has to last

Breadcrumbs should follow the hierarchy even where the URL can't. WooCommerce product URLs often leave out the category, and that's fine.

## Step 6: Internal links

- **No orphans.** Every page has at least one link from a page that matters.
- **Link most to what earns most.** Count internal links to the top five pages. They're often beaten by the privacy policy.
- **Descriptive anchors.** "Boot sizing guide," not "click here."
- **Guides link to categories and products.** Categories link back to the guide. This is the link most stores are missing.
- **Service pages link to areas and finished work,** and back.
- **Hub and spoke** for topics: every spoke links to the hub, the hub links to every spoke, and spokes link to each other only where it helps.

Roughly 5–10 links per 1,000 words is a sanity check, not a target.

## Step 7: Moving or changing URLs

Don't change URLs during a redesign unless the gain is worth the risk. If you must:

1. Crawl and export every old URL
2. Map each to its closest new page, one to one
3. 301, no chains, live at the same moment as the switch
4. Update internal links to the new URLs
5. Watch 404s daily for two weeks

**Export it, don't just describe it.** Save `redirects.csv` plus one rules file for where the client's redirects will live: Nginx, `.htaccess` or a redirect plugin. Formats are in [redirect-exports.md](references/redirect-exports.md). Map rules and per-stack setup are in [wordpress-woocommerce-laravel.md](references/wordpress-woocommerce-laravel.md#redirect-map). Platform choice, reverse proxies, and the full migration checklist are in [platforms-and-migration.md](references/platforms-and-migration.md).

Launching redirects or changing permalinks on a live site needs explicit approval. Say what could break first.

## Deliver

1. **Verdict:** what's wrong with the structure now, or the plan in two sentences.
2. **Page tree** with URLs.
3. **URL map:**

| Page | URL | Parent | In nav | Built as | Status |
|---|---|---|---|---|---|
| Hiking boots | `/product-category/boots/hiking/` | Boots | Mega menu | Product category | New |
| Boot sizing | `/guides/hiking-boot-sizing/` | Guides | No | Post | Keep, moved from `/blog/sizing/` |

4. **Navigation:** header in order, footer columns, mobile menu, breadcrumbs.
5. **Link plan:** hubs, spokes, and the specific links to add.
6. **Redirect map,** if any URL changes: `redirects.csv`, the rules file, and the test result.
7. **Cut list:** pages to merge, redirect, or delete, with the reason. Restructures that only add pages are half done.

Add a Mermaid diagram when a client will look at it. Templates: [mermaid-templates.md](references/mermaid-templates.md).

## Hand off to

- **content-strategy:** what to publish inside the structure
- **programmatic-seo:** a section with hundreds of similar pages
- **seo-audit:** its `launch` checks before and after the switch, indexing, canonicals, sitemaps, or a migration that lost traffic
- **product-marketing:** nobody can say who the customer is, so the structure can't be decided
