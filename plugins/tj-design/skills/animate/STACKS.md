# Stack recipes

Motion for WordPress, WooCommerce, Alpine and Livewire. Values come from [MOTION.md](MOTION.md). React recipes are in [RECIPES.md](RECIPES.md).

## Classic WordPress theme or plugin

CSS owns the motion. JS only flips an attribute.

```css
.site-menu {
  opacity: 0;
  visibility: hidden;
  transition: opacity 150ms var(--ease-out), visibility 0s 150ms;
}
.site-menu[data-open="true"] {
  opacity: 1;
  visibility: visible;
  transition: opacity 200ms var(--ease-out), visibility 0s;
}
@media (prefers-reduced-motion: no-preference) {
  .site-menu { transform: translateY(-8px); transition-property: opacity, transform, visibility; transition-duration: 150ms, 150ms, 0s; transition-delay: 0s, 0s, 150ms; }
  .site-menu[data-open="true"] { transform: none; transition-property: opacity, transform, visibility; transition-duration: 200ms, 200ms, 0s; transition-delay: 0s; }
}
```

```js
const button = document.querySelector('.menu-toggle');
const menu = document.querySelector('.site-menu');

button?.addEventListener('click', () => {
  const open = menu.dataset.open !== 'true';
  menu.dataset.open = String(open);
  button.setAttribute('aria-expanded', String(open));
});
```

`visibility: hidden` keeps closed links out of the tab order. Opacity alone does not.

Enqueue with `wp_enqueue_script()` and the `defer` strategy, only on pages that use it.

## Block with the Interactivity API

Needs WordPress 6.5 or later. The CSS is the same. The directives flip the class.

```php
<div
  <?php echo get_block_wrapper_attributes(); ?>
  data-wp-interactive="tj/disclosure"
  <?php echo wp_interactivity_data_wp_context( array( 'isOpen' => false ) ); ?>
  data-wp-class--is-open="context.isOpen"
>
  <button data-wp-on--click="actions.toggle" data-wp-bind--aria-expanded="context.isOpen">
    <?php esc_html_e( 'Details', 'textdomain' ); ?>
  </button>
  <div class="panel"><?php echo $content; ?></div>
</div>
```

```js
import { store, getContext } from '@wordpress/interactivity';

store( 'tj/disclosure', {
  actions: {
    toggle() {
      const context = getContext();
      context.isOpen = ! context.isOpen;
    },
  },
} );
```

Load the script with `viewScriptModule` in `block.json`, and set `"supports": { "interactivity": true }`.

For a plain show and hide, the core Details block already works with no script.

## WooCommerce

Check whether the page uses blocks or classic templates first. The events below are classic, and need jQuery because WooCommerce fires them through it.

### Add to cart

The shopper needs to know it worked. Change the button at once and do not wait for the drawer.

```css
.add_to_cart_button { transition: transform 160ms var(--ease-out), background-color 150ms ease; }
.add_to_cart_button:active { transform: scale(0.97); }
.add_to_cart_button.loading { opacity: 0.7; }
.cart-count[data-bump] { animation: bump 250ms var(--ease-out); }
@keyframes bump { 40% { transform: scale(1.2); } }
@media (prefers-reduced-motion: reduce) {
  .add_to_cart_button:active { transform: none; }
  .cart-count[data-bump] { animation: none; }
}
```

```js
jQuery( document.body ).on( 'added_to_cart', () => {
  const count = document.querySelector( '.cart-count' );
  if ( ! count ) return;
  count.removeAttribute( 'data-bump' );
  void count.offsetWidth; // restart the animation on a second add
  count.setAttribute( 'data-bump', '' );
} );
```

WooCommerce adds `loading` and `added` to the button itself. Style those instead of adding your own. Cart fragments can replace the count element, so query it inside the handler.

The text change or cart count carries the message. Motion supports it and is never the only signal. No product image flying to the cart.

### Cart drawer

- Slide from the side the cart icon is on: 400ms in on `--ease-drawer`, 200ms out on `--ease-out`.
- Open it on add to cart only if the client wants that. It interrupts someone adding several items.
- Move focus in when it opens and back to the trigger when it closes. `<dialog>` with `showModal()` does most of this.
- Give the scrolling area `overscroll-behavior: contain`.
- The checkout link works from the first frame.

### Variation swap

```css
.woocommerce-variation-price, .product-gallery img { transition: opacity 120ms ease; }
.is-swapping .woocommerce-variation-price, .is-swapping .product-gallery img { opacity: 0.4; }
```

Cross-fade image and price together. Never slide the price: someone is reading it. Hold the price area's height so the add to cart button does not move under a thumb. Hook classic forms with `found_variation` and `reset_data` on `.variations_form`.

### Cart and checkout

Allowed: field error appearing, a section opening, a spinner on Place order. 150–200ms, opacity first.

Not allowed: page transitions, staggered fields, confetti before the order is confirmed, or anything that moves the Place order button.

## Alpine

`x-transition` alone uses Alpine's own defaults. Set the classes so it matches the scale:

```html
<div x-data="{ open: false }" @keydown.escape.window="open = false">
  <button @click="open = !open" :aria-expanded="open">Options</button>
  <div
    x-show="open" x-cloak @click.outside="open = false"
    class="origin-top-right"
    x-transition:enter="transition-[opacity,transform,scale] duration-200 ease-out"
    x-transition:enter-start="opacity-0 motion-safe:scale-95"
    x-transition:enter-end="opacity-100 scale-100"
    x-transition:leave="transition-[opacity,transform,scale] duration-150 ease-out"
    x-transition:leave-start="opacity-100 scale-100"
    x-transition:leave-end="opacity-0 motion-safe:scale-95"
  >…</div>
</div>
```

Put `[x-cloak] { display: none !important; }` in the CSS, or the panel flashes on load.

## Livewire

- Livewire 3 ships Alpine. Do not install it again.
- Keep open and closed state in Alpine. Sending it to the server puts network delay before every animation.
- Show `wire:loading.delay` for slow actions, so fast ones do not flash a spinner.
- Give list items a `wire:key`. Without it, updates reuse the wrong element and the wrong row animates.
- A server update can re-render an element mid-animation. Put `wire:ignore.self` on the animated wrapper if that happens.
