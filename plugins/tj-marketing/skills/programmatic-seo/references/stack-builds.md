# Stack Builds

How to build a page set, and enforce the thin-page gate, on each stack. Snippets are starting points: match the project's prefixes and conventions, and test on staging.

## Contents
- [WordPress](#wordpress)
- [WooCommerce](#woocommerce)
- [Laravel](#laravel)
- [React](#react)

## WordPress

**Structure:** one custom post type per pattern, fields for data, one template.

1. Register the post type in a small site plugin, not the theme. A theme change must not delete the pages.
2. Add fields with ACF (or registered post meta). Use real field types: numbers, dates, relationships. Don't put everything in one text area.
3. Commit ACF field groups as local JSON so they deploy with the code.
4. One template: `single-{post_type}.php`, or the block theme's `single-{post_type}.html` with block bindings or a dynamic block.
5. Load rows with WP-CLI or an importer such as WP All Import. Store a unique source ID on each post so a second import updates instead of duplicating.

**"Service in city" sets:** use a relationship between a Service and a Location, and create a post only for pairs the client really serves. Don't generate the full grid.

**The gate.** Compute it when data changes, store the result, and use it for both robots and the sitemap:

```php
add_filter( 'wp_robots', function ( $robots ) {
	if ( is_singular( 'tj_location' ) && ! get_post_meta( get_queried_object_id(), '_tj_gate_passed', true ) ) {
		unset( $robots['index'] );
		$robots['noindex'] = true;
	}
	return $robots;
} );
```

This is WordPress core's filter. Yoast and Rank Math print their own robots tag and have their own filters, so with one of those active, hook the plugin's filter instead and confirm in the page source that only one robots tag prints. Exclude failed posts from the sitemap through the same plugin.

**Performance:** querying by meta value gets slow at thousands of posts. Use taxonomies for anything you filter or relate by.

## WooCommerce

Choose the page type before building:

| Page | Use when | Note |
|---|---|---|
| **Category** | A lasting product group people search for | Best default. Own URL, description field, menu support |
| **Attribute archive** (`pa_*`) | One attribute has demand by itself, such as a brand or material | Turn on "Enable archives?" for that attribute only. Each term gets a description |
| **Attribute within category** | "Waterproof hiking boots" | A subcategory is simplest. Assign products by rule or script so it stays current |
| **Brand** | Shoppers search by brand | WooCommerce has Brands built in on recent versions. Check before adding a plugin |
| **Custom post type** | Compatibility, comparison, or buying-guide pages | Link products through a relationship field |

Don't index layered navigation URLs to get these pages. You can't give them their own copy, and you get every combination.

**Copy per term:** the term Description field prints above the grid in most themes. Add a second ACF field on the term for buying advice below the grid, output on `woocommerce_after_shop_loop` or in the child theme. Show it on page 1 only.

**The gate for a store:** minimum visible, in-stock products, plus a filled description. Run it on a daily scheduled action, so a category that sells out drops to noindex without anyone noticing it first.

**Compatibility pages** ("[part] for [model]") must come from verified fitment data. A wrong one is a return and a bad review, not just a thin page.

## Laravel

```php
// routes/web.php
Route::get('/services/{service:slug}/{location:slug}', [ServiceAreaController::class, 'show'])
    ->name('service-areas.show');
```

- **One record per page.** Use a `service_areas` table with its own facts, not a cross join of services and locations. The controller looks up that record and returns 404 when there isn't one.
- **The gate:** an `indexable` column set by one class that runs the checks. Use a model scope for it in the sitemap, the hub page, and related links. One definition, used everywhere.
- **Robots:** pass it to the layout: `<meta name="robots" content="noindex, follow">` when the record fails.
- **N+1 queries:** related links and reviews on a template need eager loading. Crawlers will hit every page.
- **Caching:** cache the response or the view data, and clear it when the record changes.
- **Slugs:** store them. Don't build them from the name on each request, or a rename changes the URL. Keep old slugs in a table and 301 them.
- **Sitemap:** build from the same scope on a schedule. Split at 50,000 URLs.
- **Imports:** an idempotent command using `upsert` on the source ID, queued in chunks.

## React

- **Next.js App Router:** `generateStaticParams` for the first batch, on-demand rendering for the rest, `generateMetadata` for titles, canonical, and robots. Call `notFound()` for missing rows.
- **Build time** grows with page count. Pre-build the top pages only and revalidate on a timer or when data changes.
- **Vite single-page app:** don't build a page set in it. Serve the set from WordPress, Laravel, or a prerender step on the same domain.
- **Headless WordPress:** the gate result must travel in the API response. The front end owns the robots tag, and the WordPress copy of each page must not be indexed.
