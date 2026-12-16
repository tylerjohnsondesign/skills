# Store pass

One walk through a WooCommerce store, in the order a customer sees it. Use it for `/tj-design:better-ui store`.

## Before you start

1. Find out whether cart and checkout use blocks or shortcodes. The CSS classes and templates differ, and a fix for one does not show on the other.
2. Work on a local or staging copy. Use a test product with variations, one on sale, and one out of stock.
3. Look at each page at 390px and 1280px wide, as a guest.
4. Never place an order on a live store.

Do all four pages even if the first has many problems. Mark each item **Pass**, **Fixed**, **Ask** or **Not checked**.

## 1. Category

- [ ] Product images share one ratio, and cards in a row line up
- [ ] Titles of one and three lines leave price and button aligned
- [ ] Sale price, old price and badge read in that order and use the store's colors
- [ ] Out of stock is clear without opening the product
- [ ] Button or link on each card looks the same on every product type
- [ ] Filters and sorting are easy to tap, and close without losing choices
- [ ] Photos on white have an edge (`1px` outline) if they need one

## 2. Product

- [ ] Price, options and add to cart are visible on a phone without hunting
- [ ] Variation choices show selected, unavailable and focus states
- [ ] Changing a variation does not make the page jump
- [ ] The button shows it is working, then that it worked, at the same width
- [ ] Quantity control is at least 44px tall on touch
- [ ] Gallery thumbnails, zoom and swipe match the site's radius and icons
- [ ] Tabs, reviews and related products use the same headings and spacing

## 3. Cart

- [ ] Product, options, quantity and price line up on a phone
- [ ] Updating a quantity gives feedback and does not shift the layout
- [ ] Remove is easy to find and hard to hit by accident
- [ ] The total is the clearest number on the page
- [ ] Checkout is the one primary button
- [ ] Empty cart has a message and a way back to the shop
- [ ] Notices are readable and use the store's colors

## 4. Checkout

Calm and conventional. Consistency only. No new look, no decorative motion.

- [ ] Labels stay visible while typing
- [ ] Every field shows a clear focus ring
- [ ] Errors sit beside the field, in words, not only in red
- [ ] Field heights, radius and borders match each other
- [ ] Place order matches the primary button used everywhere else
- [ ] The order summary is readable on a phone
- [ ] Payment logos and boxes line up

**Stricter here:** fix CSS only. Anything that touches fields, payment, order placement or a checkout template goes under "Needs your yes", whatever its severity. After any change, go through checkout again with a test payment method.

## Across all four

- [ ] Add to cart, Proceed to checkout and Place order are one button style
- [ ] One icon set
- [ ] One radius, one spacing scale

## Report

Open with a line per page, then the two tables from [SKILL.md](SKILL.md#reporting):

| Page | Pass | Fixed | Ask | Not checked |
|---|---|---|---|---|
