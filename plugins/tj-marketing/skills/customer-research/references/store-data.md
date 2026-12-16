# Mining store and business data

Order data says what happened. It never says why. Use it to find the question, then use reviews, tickets and interviews to answer it.

## 1. Get the data safely

In order of preference:
1. A CSV export the client sends, or WooCommerce > Analytics exports.
2. A staging copy.
3. The live database, read-only, and only with a clear yes.

Before anything is analyzed:
- Keep only the columns you need. Not collecting a field beats removing it later.
- Drop names, emails, phones, addresses, IP addresses, and payment and card fields.
- Swap customer ID or email for a random key. A plain hash of an email can be reversed by guessing, so use a random mapping or a salted hash and throw the mapping away when finished.
- Free text hides personal data. Scan reviews, order notes and tickets for emails, phone numbers, names and addresses, and redact them.
- Watch small groups. "The one customer in [small town] who bought X" is identifiable.
- Keep raw files out of the repo. Add the folder to `.gitignore` before the first export. Delete raw files when the work is done.
- Health, children's and similar sensitive purchases: stop and ask the client how they want it handled.

## 2. Know where WooCommerce keeps things

- Orders may live in High-Performance Order Storage tables (`wp_wc_orders` and related) or in the older `wp_posts` and `wp_postmeta`. Check WooCommerce > Settings > Advanced > Features first. Querying the wrong one returns stale or empty results with no error.
- In code, use `wc_get_orders()`. It works with both.
- For analysis, the lookup tables are faster: `wp_wc_order_stats` (order totals and status), `wp_wc_order_product_lookup` (line items). They can lag or need a rebuild, so check totals against the orders screen.
- The table prefix may not be `wp_`.
- Reviews are WordPress comments on products. The rating is in comment meta.
- WooCommerce doesn't log site searches by default. Use GA4 `view_search_results` or the search plugin's report.

Exclude failed, cancelled, pending, test and staff orders. Say which statuses you counted.

## 3. Questions worth answering

**First product.** What do new customers buy first, and which first product leads to a second order most often? Promote that one, even if it isn't the best seller.

**Repeat.** What share of first-time buyers order again within 90, 180 and 365 days? Count only customers whose window has closed. Someone who bought last week isn't a failure.

**Bought together.** Pairs that show up more than their popularity alone explains. Ignore pairs with only a handful of orders.

**Refunds.** Rate by product and by variation, then read the reasons. One size or color with a high rate is usually a photo or size-chart problem.

**Gifts.** Different billing and shipping names, gift notes, December timing. They need different copy. Work this out before you remove the name fields, keep only yes or no, then drop the names.

**Search.** Zero-result searches (stock it, rename it or redirect it), and searches for things the store does sell (navigation or naming problem).

**Tickets before purchase.** Every one is a missing sentence on a page. Count by question, then list the page that should have answered it.

**Discounts.** Share of orders with a coupon, and whether coupon buyers come back.

## 4. Service businesses

No cart, same method:
- Quotes sent, won and lost, by service and job size. Where do they lose?
- Time from inquiry to first reply, against win rate.
- The first sentence of each inquiry. That is the trigger, in the customer's words.
- Review text for the client and three competitors, tagged by what is praised. "Showed up on time" praised everywhere means the bar is low.
- Why past customers came back or referred someone.

## 5. Report it honestly

- Compute with a script. Never total rows by eye.
- Give the count, the total and the date range with every claim.
- Small numbers: 3 refunds out of 9 orders isn't a 33% refund rate. It is three refunds.
- Compare the same season year over year, not December with January.
- A pattern in orders is a correlation. Write "customers who bought X first came back more often," not "X makes customers come back."
