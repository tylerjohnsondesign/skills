# Stack Implementation

Where robots.txt, llms.txt, schema, and page facts live on each stack. Plugin features and menus change, so check the installed version before giving a client steps.

## Contents
- [robots.txt](#robotstxt)
- [llms.txt and other files](#llmstxt-and-other-files)
- [Schema](#schema)
- [Getting facts into the HTML](#getting-facts-into-the-html)
- [Blocks outside the site](#blocks-outside-the-site)

## robots.txt

Always read the live file first: `curl -s https://example.com/robots.txt`. Then find what makes it.

| Stack | Where to edit |
|---|---|
| **WordPress** | Virtual by default, built by core and the `robots_txt` filter. A physical file in the web root overrides it. Yoast and Rank Math both have an editor. Use one method only |
| **WooCommerce** | Adds its own rules to the virtual file. A physical file drops them, so copy across what you still need |
| **Laravel** | `public/robots.txt`. For different rules per environment, delete it and serve a route |
| **Next.js** | `app/robots.ts`, or `public/robots.txt`. Not both |
| **Vite single-page app** | `public/robots.txt` |
| **Cloudflare and some hosts** | Can add or manage AI crawler rules themselves. If the live file has lines nobody wrote, look there |

In code on WordPress:

```php
add_filter( 'robots_txt', function ( $output, $public ) {
	if ( ! $public ) {
		return $output;
	}
	return $output . "\nUser-agent: GPTBot\nDisallow: /\n";
}, 99, 2 );
```

That example opts out of one training crawler. Only add it when the client has asked for that. Put it in a site plugin or child theme.

A named group replaces the `*` rules for that bot. If `*` blocks `/cart/` and you add an open group for a bot, that bot may now crawl `/cart/`.

## llms.txt and other files

Optional. Do it last. See [machine-readable-files.md](machine-readable-files.md) for what goes in.

| Stack | How |
|---|---|
| **WordPress** | Yoast and Rank Math can generate it on current versions. Check the output: automatic files often list the wrong pages. A hand-written file in the web root gives control but goes stale |
| **Laravel** | `public/llms.txt` when static. A cached route when it lists products or services |
| **Next.js** | `public/llms.txt` or a route handler |

For a store, list: what it sells and to whom, top categories, buying guides, shipping, returns, contact. Not 4,000 products.

Link to it from a page agents already read, such as the footer. A file nothing links to rarely gets fetched.

## Schema

Look at the rendered page before adding anything. Duplicates with conflicting values are worse than a gap.

| Type | Usually printed by | Gaps to check |
|---|---|---|
| `Product`, `Offer` | WooCommerce, extended or replaced by the SEO plugin | `brand`, `gtin`, price tax display, availability, variation prices |
| `AggregateRating`, `Review` | WooCommerce, when native reviews exist | Third-party review apps may print their own. Keep one |
| `BreadcrumbList` | WooCommerce and the SEO plugin | Two lists on one page |
| `Organization` | SEO plugin settings | Logo, profile links, legal name |
| `LocalBusiness` | SEO plugin's local feature or add-on | Use the most specific subtype. Hours match the Business Profile |
| `Article` | SEO plugin | Real author with a bio page, honest `dateModified` |
| Shipping and returns | Varies by version and plugin | `OfferShippingDetails` and `MerchantReturnPolicy`, matching the policy page |

**Where to change it on WordPress:** plugin settings first, then a filter (`woocommerce_structured_data_product`, or the SEO plugin's schema filter). Don't paste a second JSON-LD block into a template.

**Laravel:** nothing is automatic. Build an array from the model and print it with `@json` in the layout. Keep the price, stock, and currency in one method that both the page and the schema call.

**React:** print it in server-rendered output. JSON-LD added in an effect isn't there for crawlers that don't run JavaScript.

Check with the Rich Results Test, then read the JSON and compare it with the page by eye. Valid isn't the same as true.

## Getting facts into the HTML

Test any fact that matters:

```bash
curl -s https://example.com/product/trail-boot/ | grep -i "return"
```

| Fact | WooCommerce | Laravel or React |
|---|---|---|
| **Who it's for, key spec** | Short description, beside the price | Field on the model, first paragraph |
| **Specs** | Attributes marked "Visible on the product page" print as a table. ACF fields for the rest | A real `<table>` |
| **Shipping and returns** | A line near the button, set once as a template part, linked to the policy | Shared component |
| **Reviews** | Native reviews are in the HTML. Many review apps load by script: check, then print a few server-side | Server-rendered |
| **Category advice** | Category Description field, plus an ACF field below the grid | Field on the category |
| **Questions and answers** | Visible text on the page. Accordions are fine when the text is in the HTML. Tabs loaded on click aren't | Same |

Themes often hide long descriptions in tabs. That's fine as long as the text is in the initial HTML.

**Variations:** WooCommerce puts variation data in an attribute on the form as JSON. An agent reading text won't see it. State the price range and the options in the copy or a table.

**Inertia:** without server-side rendering, the content sits in a `data-page` attribute, not in readable HTML.

## Blocks outside the site

When robots.txt allows a crawler and it still fails, check in this order:

1. CDN bot settings, including any "block AI bots" switch
2. Security plugin: Wordfence, Solid Security, and similar rate limits or country blocks
3. Host firewall or ModSecurity rules. Open a ticket and quote the user agent and the URL
4. Laravel `throttle` middleware on public routes
5. A cache serving a stored challenge page

Change the narrowest rule that fixes it. Verify the bot by the provider's published IP ranges or signature. A user agent alone can be faked. Don't turn the firewall off to get a citation. On a live site, ask before changing it.
