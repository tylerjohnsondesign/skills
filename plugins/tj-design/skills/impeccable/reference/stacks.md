# Stacks: WordPress, WooCommerce, Laravel, React

*Added by Tyler Johnson. Not part of upstream Impeccable.*

Read this before the first edit on one of these stacks. It covers what you may change, where the tokens go and how to see the result.

## Find out what it is

| Check | Tells you |
|---|---|
| `theme.json` and `templates/*.html` | Block theme |
| `header.php`, `page.php`, no `templates/*.html` | Classic theme |
| `Template:` line in `style.css` | Child theme. The parent is not yours to edit |
| `elementor`, `bricks`, `divi` or similar in `wp-content/plugins` or `themes` | A page builder. Layout may live in the database, not in files |
| `woocommerce/` inside the theme | Template overrides exist. The store may depend on them |
| `<!-- wp:woocommerce/checkout` in the checkout page content | Block checkout. Classic checkout hooks and templates do nothing there |
| `artisan`, then `livewire/livewire` or `inertiajs/inertia-laravel` in `composer.json` | Laravel, and which frontend |
| `build/`, `dist/` or `public/build/` | Compiled output. Edit the source and rebuild |

If the layout lives in a page builder or the database, say so before starting. You can write CSS or a template, but you cannot change that layout from files.

## What you may edit

| Edit | Never edit |
|---|---|
| The child or custom theme | WordPress core |
| Custom plugins the project owns | Third-party plugins, WooCommerce included |
| `resources/`, `app/View` and the CSS entry file in Laravel | Parent themes, `vendor/`, `node_modules/`, compiled files |

To change plugin output, go in this order: theme CSS, then a hook or filter, then a template override. An override has to be maintained after every plugin update, so say so when you add one.

## Where tokens go

- **Block theme:** `theme.json`. They come out as `--wp--preset--color--{slug}`, `--wp--preset--font-size--{slug}` and `--wp--preset--spacing--{slug}`. Use those names in CSS. Styles saved in the Site Editor sit in the database and beat the file, so check there if a change does not show.
- **Classic theme:** custom properties on `:root` in one file.
- **Laravel and React with Tailwind 4:** `@theme` in the CSS entry file. With Tailwind 3: `tailwind.config.js`.

DESIGN.md names the tokens. The code file holds the values. Keep the names the same in both.

## See the page

`impeccable shot` needs something a browser can open. PHP and Blade files do not render alone.

1. Find the local URL: the project README, `.env` (`APP_URL`), `wp option get home`, `ddev describe`, or the Local app.
2. If nothing is running, ask for the URL or for permission to start the project. Do not use the production site for testing.
3. Clear caches when a change does not appear: page cache, `wp cache flush`, `php artisan view:clear`, the asset build. Check that the file you edited is the one being loaded.
4. WooCommerce pages need state. Put a product in the cart before judging cart or checkout, and check the empty cart too. Never place an order unless the gateway is in test mode.
5. Look logged out. The admin bar moves the layout and hides sticky header bugs.

## Detector

By default it scans JS frameworks, HTML and CSS. To include templates, add this to `.impeccable/config.json`, with the user's OK since it adds a file to the project:

```json
{
  "detector": {
    "extensions": [
      { "ext": ".blade.php", "engine": "html" },
      { "ext": ".php", "engine": "html" }
    ]
  }
}
```

Expect some false alarms from PHP mixed into markup. Check each finding against the rendered page. Scanning the live local URL is more reliable than scanning the template.

## Test what really happens

**WordPress:** a title twice as long, no featured image, one item and thirty items, editor content with headings, lists, tables and embeds, and the same block inside the editor.

**WooCommerce:**

| Surface | Check |
|---|---|
| Category | Uneven image shapes, long names, sale and out-of-stock badges, filters on a phone |
| Product | Variable with no choice made, one choice sold out, long description, no reviews |
| Cart | Empty, one line, many lines, coupon applied, error notice |
| Checkout | Guest and logged in, field errors, several shipping methods, express buttons, 360px wide |
| Emails | Only if asked. They use separate templates and need inline styles |

Style blocks and classic output together: `.button`, `.button.alt`, `.wc-block-components-button`, `.wp-element-button`.

**Laravel:** validation errors with old input, empty collections, long pagination, flash messages, Livewire loading states.

**React:** loading, empty, error and slow network, plus focus after route changes and dialogs.

## Accessibility on client sites

Headings in order, one `h1`, labels on every field, errors linked to their field, focus visible, menus that work from the keyboard. Accessibility overlay widgets are not a fix.
