# WooCommerce UI guidelines

*Added by Tyler Johnson. Not part of upstream UI/UX Pro Max, so `search.py --stack` does not cover it.*

Catalog, product, cart, checkout and account, WooCommerce 11.x. Read [wordpress.md](wordpress.md) too for tokens, escaping and images. The examples are patterns, not drop-in code. Match the project.

## Checkout

**Detect block or classic checkout before styling** (High). The two use different markup, hooks and templates.

- Do: Check the checkout page content first. `has_block( 'woocommerce/checkout', wc_get_page_id( 'checkout' ) )`
- Don't: Write classic template overrides for a block checkout. `woocommerce/checkout/form-checkout.php on a block checkout`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

**Keep checkout calm and conventional** (High). Shoppers are entering payment details and need a familiar form.

- Do: Plain labels, one column of fields, clear order summary. `.checkout{max-width:1100px} one primary button`
- Don't: Bold art direction, animation or promotions inside checkout. `Full-bleed color blocks and a countdown timer`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

**Show errors next to the field** (High). A notice at the top leaves people hunting on a phone.

- Do: Keep the inline error and move focus to the first invalid field. `aria-describedby="billing_email_error"`
- Don't: Show only a summary banner. `<ul class="woocommerce-error"> as the only message`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

**Keep one primary action** (High). Competing buttons split attention at the moment of payment.

- Do: One Place order button with express payments grouped above. `.wc-block-components-checkout-place-order-button`
- Don't: Style coupon and login links as primary buttons. `Three filled buttons in one column`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

**Show the full cost early** (High). Surprise shipping or fees cause abandonment.

- Do: Show shipping and tax estimates in the cart. `Shipping estimate in the cart totals`
- Don't: Reveal fees at the final step. `Handling fee first seen at payment`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

## Cart

**Design the empty cart** (Medium). An empty cart is a dead end by default.

- Do: Link to popular categories and recent products. `woocommerce_cart_is_empty hook or the empty cart block`
- Don't: Leave one line of text. `Your cart is currently empty.`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

**Confirm add to cart without blocking** (Medium). Shoppers adding several items do not want an interruption.

- Do: Update the cart count and button text. `body added_to_cart event updates .cart-count`
- Don't: Open a full-screen modal on every add. `alert('Added!')`
- [Docs](https://woocommerce.com/document/woocommerce-store-editing/customizing-cart-and-checkout/)

## Product

**Make the purchase panel obvious** (High). Price, options, stock and button belong together.

- Do: Group price, variations, quantity and add to cart. `price > options > quantity > button`
- Don't: Put a long description between price and button. `price > 600 words > button`
- [Docs](https://woocommerce.com/document/variable-product/)

**Explain a disabled add to cart** (High). Variable products start with a disabled button and no reason.

- Do: Show what to choose next to the button. `Choose a size to continue`
- Don't: Leave a grey button with no text. `<button disabled>`
- [Docs](https://woocommerce.com/document/variable-product/)

**Show which variations are sold out** (Medium). Shoppers should not learn it after selecting.

- Do: Mark unavailable options and keep them readable. `Size M (sold out)`
- Don't: Hide options with no explanation. `display:none on the option`
- [Docs](https://woocommerce.com/document/variable-product/)

**Reserve gallery space** (High). Gallery scripts resize images after load and shift the page.

- Do: Set width, height or aspect-ratio on the gallery. `.woocommerce-product-gallery{aspect-ratio:1}`
- Don't: Let the gallery collapse until the script runs. `opacity:0 with no reserved height`
- [Docs](https://woocommerce.com/document/variable-product/)

**Keep add to cart reachable on phones** (Medium). Long product pages push the button off screen.

- Do: Use a compact sticky bar after the main button scrolls away. `position:sticky;bottom:0 with price and button`
- Don't: Cover content with a tall sticky panel. `A sticky bar covering a third of the screen`
- [Docs](https://woocommerce.com/document/variable-product/)

## Catalog

**Use one image ratio in the grid** (Medium). Mixed product photos make rows uneven.

- Do: Set the thumbnail crop and an aspect-ratio. `.products img{aspect-ratio:4/5;object-fit:contain}`
- Don't: Let image height vary by upload. `height:auto with mixed photos`
- [Docs](https://woocommerce.com/document/adding-product-images-and-galleries/)

**Align price and button across cards** (Medium). Different title lengths push buttons out of line.

- Do: Use flex columns and push the button to the bottom. `.product{display:flex;flex-direction:column} .button{margin-top:auto}`
- Don't: Truncate names shoppers need to compare. `.title{height:20px;overflow:hidden}`
- [Docs](https://woocommerce.com/document/adding-product-images-and-galleries/)

**Make filters usable on a phone** (High). Sidebar filters fall below the products on small screens.

- Do: Open filters from a button with the active count. `Filters (3) opens a drawer`
- Don't: Stack the sidebar under 40 products. `Sidebar rendered after the grid`
- [Docs](https://woocommerce.com/document/adding-product-images-and-galleries/)

**Show active filters and a way out** (Medium). People forget what they filtered and see no results.

- Do: List active filters with remove and clear all. `Size: M x  Clear all`
- Don't: Show an empty grid with no explanation. `No products were found.`
- [Docs](https://woocommerce.com/document/adding-product-images-and-galleries/)

## Price

**Show sale prices in text as well as style** (Medium). A strikethrough alone is not announced clearly.

- Do: Include hidden text for original and current price. `<span class="screen-reader-text">Original price was $40</span>`
- Don't: Rely on color and strikethrough. `<del>$40</del> $30 with color only`
- [Docs](https://woocommerce.github.io/code-reference/namespaces/default.html)

**Format money with wc_price** (High). It respects currency, decimals and position.

- Do: Use wc_price or the product get_price_html method. `echo wp_kses_post( wc_price( $total ) );`
- Don't: Concatenate a dollar sign. `echo '$' . $total;`
- [Docs](https://woocommerce.github.io/code-reference/namespaces/default.html)

## Styling

**Style blocks and classic buttons together** (Medium). Stores mix both and end up with two button styles.

- Do: Target both sets of classes from one rule. `.button,.wp-element-button,.wc-block-components-button{}`
- Don't: Style only .button. `.woocommerce .button{}`
- [Docs](https://developer.woocommerce.com/docs/theming/theme-development/template-structure/)

**Prefer hooks and CSS over template overrides** (High). Overrides go stale when WooCommerce updates the template.

- Do: Use an action or filter first. `add_action( 'woocommerce_before_shop_loop_item_title', ... )`
- Don't: Copy a template to change one class. `theme/woocommerce/content-product.php for one class`
- [Docs](https://developer.woocommerce.com/docs/theming/theme-development/template-structure/)

**Track the version of every override** (Medium). WooCommerce flags outdated templates in System Status.

- Do: Keep the @version line and review after updates. `@version 9.4.0 kept in the override`
- Don't: Delete the header comment. `No @version comment`
- [Docs](https://developer.woocommerce.com/docs/theming/theme-development/template-structure/)

**Declare theme support** (High). Classic themes need support declared for gallery features and layout.

- Do: Add woocommerce and gallery supports. `add_theme_support( 'woocommerce' );`
- Don't: Rely on the fallback wrapper. `// nothing declared`
- [Docs](https://developer.woocommerce.com/docs/theming/theme-development/template-structure/)

## Trust

**Show real policies near the button** (Medium). Shipping and returns answer the last question before buying.

- Do: Link delivery time and returns beside add to cart. `Free returns within 30 days`
- Don't: Add unverified trust badges. `A fake security seal image`
- [Docs](https://woocommerce.com/document/managing-products/)

**Never fake urgency** (High). False scarcity harms trust and can break consumer law.

- Do: Show stock only when it is real. `Only 3 left from real stock`
- Don't: Reset a countdown timer on each visit. `Timer that restarts on reload`
- [Docs](https://woocommerce.com/document/managing-products/)

## Account

**Let guests check out** (High). Forced accounts stop first-time buyers.

- Do: Offer account creation after the order. `Create an account on the order received page`
- Don't: Require login before checkout. `Login wall at checkout`
- [Docs](https://woocommerce.com/document/configuring-woocommerce-settings/)
