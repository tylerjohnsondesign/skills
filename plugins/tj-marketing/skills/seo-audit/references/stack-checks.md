# Stack Checks and Fix Locations

What breaks on each stack, how to confirm it, and where the fix goes. Plugin menus move between versions, so confirm the screen on the site before sending a client to it.

## Contents
- [WordPress](#wordpress)
- [WooCommerce](#woocommerce)
- [Laravel](#laravel)
- [React](#react)

## WordPress

### Check first

| Check | How | Fix location |
|---|---|---|
| **Site set to discourage search engines** | Settings > Reading, or `wp option get blog_public` (`0` means discouraged). Common after a staging push | Settings > Reading |
| **Two SEO plugins active** | `wp plugin list --status=active`. Yoast, Rank Math, AIOSEO and SEOPress all print titles, canonicals and schema. Look for two canonicals or two descriptions in the HTML | Keep one. Migrate its data with the plugin's importer, then deactivate the other |
| **Theme prints its own SEO tags** | View source: a `<title>` or description outside the plugin's comment block | Child theme. Remove the duplicate, keep `add_theme_support( 'title-tag' )` |
| **Wrong domain in canonicals** | `wp option get home` and `wp option get siteurl`. Check for staging or `http://` | `wp search-replace` with `--dry-run` first, after a backup and with approval |
| **Physical robots.txt overriding settings** | WordPress serves a virtual file. A real `robots.txt` in the web root wins, so plugin edits appear to do nothing | Delete or edit the file in the web root |
| **Two sitemaps** | Core serves `/wp-sitemap.xml`. Yoast and Rank Math use `/sitemap_index.xml` and normally switch core's off | Submit one in Search Console, usually the plugin's |

### Thin archives

WordPress creates pages nobody asked for. Decide on each one:

| Page type | Default call |
|---|---|
| Category | Index when it has a purpose and real content |
| Tag | Noindex unless curated. Tags usually duplicate categories |
| Author | Noindex on single-author sites |
| Date | Noindex or disable |
| Internal search `/?s=` | Noindex |
| Attachment pages | Redirect to the file or parent. New installs since WordPress 6.4 have them off. Older sites often still have them on (`wp option get wp_attachment_pages_enabled`) |
| Custom post type archives | Only if someone would land there. Set `has_archive` and the plugin's setting to match |
| Page-builder templates, sliders, testimonials | Make the post type non-public. Check the sitemap for these, it's where they show up |

Fix location: the SEO plugin's content type and taxonomy settings. For post types, the `register_post_type()` call in the site's own plugin or child theme.

### Speed

- Find the plugin loading assets everywhere: forms, sliders, page builders, chat widgets. Dequeue them on pages that don't use them.
- The largest image above the fold must not be lazy-loaded. WordPress tries to skip it, but page builders and lazy-load plugins often undo that.
- One caching layer, one image optimizer. Two of either causes faults that look like SEO problems.
- Slow TTFB with caching on usually means the page is bypassing cache. Check for cookies set on every request.

## WooCommerce

### Faceted and parameter URLs

The biggest crawl problem on most stores. Look for these in a crawl and in Search Console:

| Pattern | Source | Treatment |
|---|---|---|
| `?add-to-cart=` | Loop buttons | Never indexable. Block in robots.txt. Recent WooCommerce versions may add this rule themselves: check the live file |
| `?orderby=` | Sort dropdown | Canonical to the unsorted category |
| `?filter_*=`, `?min_price=`, `?max_price=`, `?rating_filter=` | Layered navigation | Canonical to the category, and don't output crawlable links for combinations |
| Plugin filter paths such as `/color/blue/size/m/` | Filter plugins | Same call, set in the filter plugin. Harder to spot since there's no `?` |
| `?attribute_pa_*=` | Links to a variation | Canonical to the parent product |

Pick one control per pattern. A URL blocked in robots.txt can't be crawled, so Google never sees its `noindex` or canonical. For URLs already indexed: noindex, let them drop out, then block.

**When a filter deserves a page:** people search for it ("waterproof hiking boots") and stock supports it. Then build a real category or attribute page with its own title and copy. Use the programmatic-seo skill for a set of them.

### Products

| Situation | Do this |
|---|---|
| Out of stock, coming back | Keep it at 200. Show the status, a notify option, and alternatives. Schema availability must say `OutOfStock` |
| Discontinued, has a replacement | 301 to the replacement |
| Discontinued, no replacement, has links or traffic | Keep the page, say it's discontinued, link to alternatives. Or 301 to the closest category |
| Discontinued, no links or traffic | 404 or 410 |

Never redirect dead products to the home page in bulk. Google treats that as a soft 404.

"Hide out of stock items from the catalog" (WooCommerce > Settings > Products > Inventory) removes them from category pages, which orphans product pages that still rank. Check before turning it on.

- **Variations:** one product page covers them by default. Split into separate products only when people search for that variant by name.
- **Descriptions:** paste a sentence into Google in quotes. If twenty shops share it, rewrite the top sellers first, not the whole catalog.
- **Short descriptions** show beside the price. The long one sits in a tab. Put the buying facts in both places they're needed, not copied.

### Categories

- Intro copy goes in the category's Description field (Products > Categories). Confirm the theme prints it, some don't.
- Page 2 and onward: self-canonical, not canonical to page 1. Keep the description on page 1 only.
- Empty categories: noindex or remove from navigation until stocked.
- Products in several categories must resolve to one URL. Test when the permalink uses `%product_cat%`.

### Schema

WooCommerce prints `Product` JSON-LD itself. SEO plugins extend or replace it. Check the rendered page for:

- One `Product`, not two
- Price and currency matching what's on screen, including sale and tax display
- `availability` matching stock
- Ratings only when real reviews are visible on the page
- `brand` and `gtin` when the client has them. Merchant Center needs them too

Fix location: SEO plugin settings first, then the `woocommerce_structured_data_product` filter in the site plugin or child theme.

### Cart, checkout, account

Should be noindexed and out of the sitemap. WooCommerce handles the noindex on its assigned pages. Duplicated or custom checkout pages don't get that, so check them. Never full-page cache them.

## Laravel

Laravel ships with no SEO layer. Assume nothing is there.

| Check | How | Fix location |
|---|---|---|
| **Titles and descriptions per page** | Compare source on three routes | `@section`/`@yield` or a component in the Blade layout. Inertia: the `<Head>` component |
| **Inertia without SSR** | `curl` the URL. If content sits only in the `data-page` JSON, it isn't rendered HTML | Enable Inertia SSR, or serve public pages from Blade |
| **Canonical** | Missing, or echoing the full URL with its query string | Layout: `url()->current()` drops the query. Add back only parameters that define a page, such as `page` |
| **Wrong host or scheme** | `http://` or an internal host in links behind a load balancer | `APP_URL`, and trusted proxy settings |
| **Staging indexed** | Search `site:staging.example.com` | Password on staging. Middleware sending `X-Robots-Tag: noindex` outside production as a second layer |
| **robots.txt** | Static file at `public/robots.txt`, the same in every environment | Replace with a route if environments need different rules, and delete the file so the route is reached |
| **Sitemap** | Usually missing | Generate on a schedule. `spatie/laravel-sitemap` is the common choice. Ask before adding it |
| **Soft 404s** | Request a made-up slug | Route model binding or `firstOrFail()`, so a missing record is a real 404 |
| **Redirect status** | `Route::redirect()` sends 302 by default | `Route::permanentRedirect()` for moved pages |
| **Duplicate URLs** | `/Page`, `/page/`, `/index.php/page` | Web server rules. The default `.htaccess` strips trailing slashes, Nginx configs often don't |

Livewire renders its first response on the server, so initial content is normally in the HTML. Lazy-loaded components aren't. Check anything marked lazy.

## React

**The question that decides everything:** is the content in the HTML the server sends?

```bash
curl -s https://example.com/page | grep -c "a sentence you can see on the page"
```

Zero means it's rendered in the browser. Google can usually render it, with delay and more ways to fail. Many AI crawlers won't.

| Setup | Expect | Fix |
|---|---|---|
| **Vite single-page app** | Empty root element, one title for every route | Prerender public routes, or move them to a framework that renders on the server. Leave the logged-in app alone |
| **Next.js, App Router** | Server-rendered. Metadata from the `metadata` export or `generateMetadata` | Check `metadataBase`, canonical per route, `sitemap.ts`, `robots.ts`, and `notFound()` for missing records |
| **Next.js, Pages Router** | Fine with `getStaticProps` or `getServerSideProps`, not with fetch-in-effect | Move the fetch to the server |
| **React blocks inside WordPress** | Static blocks save HTML. A block that mounts an app on the front end doesn't | Render the content in PHP with a `render` file, then hydrate |

Also check:

- Navigation uses real `<a href>`. A `<div onClick>` isn't a link to a crawler.
- Unknown routes return a 404 status. A single-page app host that rewrites everything to `index.html` returns 200 for anything.
- "Load more" has crawlable paginated URLs behind it.
- Titles set in an effect appear only after JavaScript runs. Verify against raw HTML.
