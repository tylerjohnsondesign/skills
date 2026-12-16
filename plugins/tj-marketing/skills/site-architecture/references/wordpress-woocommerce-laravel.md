# Structure on WordPress, WooCommerce, Laravel and React

What each stack does with your page tree, and how to redirect when URLs change.

## Contents
- [WordPress](#wordpress)
- [WooCommerce](#woocommerce)
- [Laravel](#laravel)
- [React](#react)
- [Redirect map](#redirect-map)

## WordPress

### Permalinks

Settings > Permalinks. For a new site: **Post name** (`/%postname%/`), or a custom `/blog/%postname%/` when posts should sit under a section.

Custom structure affects posts and, unless told otherwise, custom post types too. If posts live under `/blog/`, register custom post types with `'with_front' => false`, or they become `/blog/services/x/`.

Changing the structure on a live site changes every post URL. Plan redirects first. WordPress can guess some old URLs and redirect them. Don't rely on it.

### Which content type

| Need | Use | URL |
|---|---|---|
| About, contact, one-off landing page | Page | Follows the parent: `/about/team/` |
| Articles and guides | Post | Permalink structure |
| Services, locations, projects, staff | Custom post type | `/services/roof-repair/` |
| Grouping posts by topic | Category | `/category/topic/` by default |
| Grouping a custom post type | Custom taxonomy | Set in its `rewrite` slug |

Registering both a page and a post type archive at `/services/` is a conflict. Choose one: a page at `/services/` with `has_archive` set to false, or the archive. The page is easier for clients to edit.

Flush rewrite rules once after changing a slug: visit Settings > Permalinks, or `wp rewrite flush`. Never on every page load.

### Taxonomies

- 5–10 categories with clear borders. A category with two posts isn't a category.
- Tags only with a rule for using them. Otherwise leave them off.
- One primary category per post where breadcrumbs depend on it. The SEO plugin usually sets this.

### Menus

Classic themes: Appearance > Menus, with locations registered in the theme. Block themes: the Navigation block in the Site Editor. Set up a menu that a client can maintain. A mega menu that needs a developer for every change will be out of date in a month.

## WooCommerce

### Category, attribute, tag

| | Category | Attribute | Tag |
|---|---|---|---|
| **Answers** | What is it? | Which version? | What else is it like? |
| **Examples** | Boots, jackets | Size, color, material | Gift idea, staff pick |
| **Hierarchy** | Yes | No | No |
| **Drives variations** | No | Yes | No |
| **Drives filters** | Sometimes | Yes | Rarely |
| **Index its archive** | Yes | Only with search demand and its own copy | Usually no |

Common mistakes:

- **"Red boots" as a category** when red is an attribute. Create the category only if people search for it.
- **Brand as a top-level category beside product types.** Use the Brands taxonomy if the store's version has it, or an attribute.
- **"Sale" and "New" as categories** that staff have to maintain. Use dynamic pages.
- **Local attributes typed on each product.** Use global attributes (Products > Attributes), or filters won't work across the catalog.

Aim for categories with enough products to be worth a visit. Merge the ones with two or three.

### Store URLs

Settings > Permalinks has the category base, tag base, and product base.

| Product base | Example | Call |
|---|---|---|
| `/product/` | `/product/trail-boot/` | **Default choice.** Stable when a product changes category |
| `/shop/` | `/shop/trail-boot/` | Fine |
| `/shop/%product_cat%/` | `/shop/boots/trail-boot/` | Shows hierarchy, but the URL changes with the category, and products in two categories need checking |

The product base must differ from any page slug or category base that could match the same path. Removing `/product/` or `/product-category/` takes a plugin or custom rewrites, adds risk of collisions, and has no proven ranking benefit. Don't do it on a live store.

### Pages that are fixed

Shop, Cart, Checkout, and My Account are assigned in WooCommerce > Settings > Advanced (Shop under Products). Keep one of each. Order confirmation and account sections are endpoints on those pages, not separate pages.

### Beyond the catalog

- **Guides** link to categories and products, and categories link back.
- **Shipping and returns** get real pages, linked from product pages, not only the footer.
- **Discontinued products** need a rule before launch. See the seo-audit skill's stack checks.

## Laravel

```php
Route::get('/services', [ServiceController::class, 'index'])->name('services.index');
Route::get('/services/{service:slug}', [ServiceController::class, 'show'])->name('services.show');

// Moved pages. Plain Route::redirect() sends a 302.
Route::permanentRedirect('/our-services', '/services');
```

- **Name by resource and action:** `services.index`, `services.show`. Match names to paths so either can be guessed from the other.
- **Always link with `route()`.** Hard-coded paths are how internal links end up pointing at redirects.
- **Bind by slug,** with a unique index. Missing records return 404.
- **Nested:** `/services/{service:slug}/{area:slug}` should confirm the child belongs to the parent. Use scoped bindings.
- **Order matters.** A catch-all `/{page:slug}` goes last, or it swallows everything.
- **Separate public and app routes.** Public pages at the root, the logged-in app under `/app` or a subdomain. It keeps caching, robots rules, and layouts simple.
- **Trailing slash:** Laravel's default `.htaccess` redirects to no slash. Check Nginx does the same.
- `php artisan route:list` is the real sitemap of an existing app. Start there.

## React

- Every public view has a URL that works when loaded directly, refreshed, and shared.
- Filters and tabs that people would share belong in the URL. Small interface state doesn't.
- Links are real anchors: `<Link>` or `<a href>`, not a click handler.
- Public pages need server-rendered or prerendered HTML. See the seo-audit skill's stack checks.
- **Inertia:** Laravel owns the routes. Don't add a second client-side router.

## Redirect map

One row per old URL. Keep it in the repo or a sheet the client can open.

| Old URL | New URL | Type | Clicks (90d) | Backlinks | Reason | Tested |
|---|---|---|---|---|---|---|
| `/blog/sizing/` | `/guides/hiking-boot-sizing/` | 301 | 1,240 | 18 | Moved to guides | Yes |
| `/product/old-boot/` | `/product/new-boot/` | 301 | 310 | 2 | Replaced | Yes |
| `/tag/misc/` | — | 410 | 0 | 0 | Removed, no equivalent | Yes |

(Example rows. Use real numbers.)

**Rules**
- Closest equivalent page, not the home page. No equivalent means 404 or 410.
- One hop. Update old redirects that now point at a moved URL.
- Include URLs from old migrations. They often still have the best links.
- Include image and PDF URLs that have links or traffic.
- Use patterns only where the mapping really is one to one.

**Where they go**

| Stack | Location |
|---|---|
| WordPress | A redirect plugin (Redirection, or the SEO plugin's manager), so the client can see them. Hundreds of rules belong at the server or CDN |
| WooCommerce | Same. WordPress remembers old slugs for posts and products and redirects them, but not category or attribute slug changes |
| Laravel | `Route::permanentRedirect()` for a few. A table with a fallback lookup for many |
| React, static host | The host's redirect file or config. Never a client-side redirect |
| Any | Nginx, Apache, or the CDN when there are many, or when the old system is going away |

**Test before launch:** request every old URL on staging and check status, destination, and hop count.

```bash
while IFS=, read -r old new; do
  printf '%s -> ' "$old"
  curl -s -o /dev/null -L --max-redirs 5 -w '%{num_redirects} hop(s), %{http_code}, %{url_effective}\n' "https://staging.example.com$old"
done < redirects.csv
```

Anything that isn't one hop, 200, and the expected URL gets fixed before the switch.
