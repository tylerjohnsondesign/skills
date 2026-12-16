# Agency Loops

Ten loops for client retainers. Same nine parts as the [full catalog](loop-catalog.md), and not counted in its 37.

Two rules for all of them:
- State lives in `.agents/brands/<slug>/loops/`, one file per loop per client.
- WordPress setups vary. Where a step says "verify on the site," look before relying on it.

## Rollout

| | Store | Service business |
|---|---|---|
| **Month 1** | Checkout check, plugin-update SEO check | Form and call check, plugin-update SEO check |
| **Month 2** | Product feed check, order-email check | Review request, local profile check |
| **Month 3** | Abandoned-cart check, review request, out-of-stock page check | Tune what's running |
| **Always** | Monthly client report | Monthly client report |

---

### The checkout check loop
- **Check cadence**: Daily, plus after every deploy, plugin update or payment settings change
- **Acts when**: Any step from product page to payment fails, or orders fall well below normal for that weekday and hour.
- **Purpose**: Find a broken checkout before the client does.
- **Skills used**: `analytics`
- **Loop body**:
  1. In a browser: open a product, choose a variation, add to cart, go to checkout, fill in the fields. Stop before paying on the live site.
  2. Confirm shipping methods and payment methods both appear.
  3. Watch for console errors and failed requests.
  4. Compare recent order count and failed-order count with the same weekday over the last four weeks.
  5. On staging, with the gateway in test mode, complete a full test order after each update.
- **Self-check**: Repeat the failure in a clean browser session. Rule out a holiday, an ended promo, a paused ad, or caching that only affects you.
- **State / idempotency**: Last good run, open incident, weekday order baseline. Update an open incident; never file a second.
- **Stop / bail-out**: Confirmed failure: alert a person immediately and stop. Never edit settings, roll back plugins or place a live order without a yes.
- **Output**: One line when healthy. When broken: the failing step, a screenshot, the error, and what changed last.

### The form and call check loop
- **Check cadence**: Daily for reachability; weekly for a full test submission
- **Acts when**: A form fails, its notification doesn't arrive, a phone link is wrong, or leads stop for longer than normal.
- **Purpose**: No lead lost to a dead form.
- **Skills used**: `analytics`
- **Loop body**:
  1. Load every page with a lead form. Confirm the form renders and the spam check loads.
  2. Weekly, with the client's agreement, submit a clearly labeled test and confirm it reaches the inbox and the CRM.
  3. Check each phone link and tracking number against the client's real number.
  4. Compare lead count with the usual range.
- **Self-check**: Did the form fail, or only the email? Check stored entries, if the form plugin keeps them, before calling leads lost.
- **State / idempotency**: Last test ID and time. Exclude test leads from reports.
- **Stop / bail-out**: Failure: alert a person at once. Don't keep resubmitting.
- **Output**: Pass or fail per form, plus any stored leads nobody received.

### The plugin-update SEO check loop
- **Check cadence**: On every plugin, theme or core update, and on deploy
- **Acts when**: A page's SEO output differs from the snapshot taken before the update.
- **Purpose**: Catch silent SEO damage the same day.
- **Skills used**: `seo-audit`
- **Loop body**:
  1. Before updating, snapshot 10-20 key URLs: homepage, top categories, top products or services, top posts, one of each template.
  2. Record status code, title, meta description, canonical, robots meta, H1, structured data types and main content length. Save robots.txt and the sitemap index too.
  3. After updating, clear caches and take it again.
  4. Compare. Put these first: new `noindex`, changed canonical, missing title, missing Product schema, duplicate schema, blocked robots.txt, missing sitemap.
- **Self-check**: Is it a cached page or a real change? Recheck with the cache bypassed. Prices and dates change on their own, so ignore them.
- **State / idempotency**: Last approved snapshot and the version list. An approved change becomes the new baseline.
- **Stop / bail-out**: No "before" snapshot: say so, and compare with the last one on file. Site-wide `noindex`: alert immediately. Rollback needs a yes.
- **Output**: A diff by URL, worst first, with the updated plugin most likely responsible.

### The product feed check loop
- **Check cadence**: Daily
- **Acts when**: Products are newly disapproved, the feed is stale, or price or stock in the feed doesn't match the site.
- **Purpose**: Keep products eligible to show in Shopping.
- **Skills used**: `analytics`, `seo-audit`
- **Loop body**:
  1. Read product status from Merchant Center, or an export if there's no access.
  2. List new disapprovals and group them by reason.
  3. Sample 10 products. Compare price, sale price, availability and identifiers between feed, page and schema.
  4. Rank by recent revenue, not by product count.
- **Self-check**: Is it a mismatch or just delay between fetches? Check the last fetch time. Compare variations, not only the parent product.
- **State / idempotency**: Known disapprovals by product and reason. Report only new or resolved ones.
- **Stop / bail-out**: Account-level warning or suspension notice: alert a person immediately. Never change prices to clear an error.
- **Output**: Issues by reason, revenue affected, and where to fix each: product data, feed plugin or page.

### The abandoned-cart check loop
- **Check cadence**: Weekly
- **Acts when**: Emails stop sending, a recovery link or coupon breaks, or recovered orders fall clearly below normal.
- **Purpose**: Keep recovery working after the week it was set up.
- **Skills used**: `analytics`, `marketing-psychology`
- **Loop body**:
  1. Find which tool sends the emails. It varies, so verify on the site.
  2. Pull carts captured, emails sent, clicks and orders recovered.
  3. Test a recovery link on desktop and mobile. Confirm the cart refills and any coupon applies.
  4. Read the emails for expired offers and discontinued products.
  5. If a step underperforms, draft one change.
- **Self-check**: Enough carts to judge? Would those orders have come in anyway? Say that recovered revenue is the tool's own count.
- **State / idempotency**: Weekly totals, last change date. One change at a time, with four weeks to read it.
- **Stop / bail-out**: Emails going to people who didn't agree or who unsubscribed: alert and ask to pause. Never edit live emails without a yes.
- **Output**: Four numbers, what broke, one staged change at most.

### The order-email check loop
- **Check cadence**: Weekly, and after email or plugin changes
- **Acts when**: An order email fails, lands in spam, or shows wrong content.
- **Purpose**: Customers get their confirmation. The client gets new-order notices.
- **Skills used**: none needed; the loop body is complete
- **Loop body**:
  1. On staging, trigger the customer and admin emails with a test order.
  2. Check delivery in two or three mailbox providers, including spam folders.
  3. Check that SPF, DKIM and DMARC pass in the message headers.
  4. Read the sending service's log for bounces and blocks.
- **Self-check**: Does staging send through the same service as production? If not, use the production log instead.
- **State / idempotency**: Last pass per email type, open problems.
- **Stop / bail-out**: No email log exists: report that as the finding and recommend adding one. DNS changes need a yes.
- **Output**: Pass or fail by email type, with the header result.

### The out-of-stock page check loop
- **Check cadence**: Weekly
- **Acts when**: A product with traffic, rankings, links or ad spend is out of stock or removed.
- **Purpose**: Don't waste the visit or the ad click.
- **Skills used**: `seo-audit`, `site-architecture`
- **Loop body**:
  1. List out-of-stock and unpublished products. Join them to traffic, backlinks and ad spend.
  2. Sort each one: **coming back** (keep the page, offer a notice or alternatives), **replaced** (redirect to the successor), **gone with a close match** (redirect to the category), **gone with none** (404 or 410).
  3. Flag ads still pointing at them.
  4. Check that schema availability matches the page.
- **Self-check**: Is stock really zero, or is stock management off, or is only one variation out?
- **State / idempotency**: The decision per product. Don't ask twice unless stock changes.
- **Stop / bail-out**: The client decides what's coming back. Redirects, deletes and paused ads need a yes.
- **Output**: A decision list sorted by traffic and spend.

### The review request loop
- **Check cadence**: Daily
- **Acts when**: An order was delivered, or a job finished, long enough ago to have an opinion, and nobody has asked yet.
- **Purpose**: A steady flow of honest reviews.
- **Skills used**: `customer-research`
- **Loop body**:
  1. Pull completed orders or jobs inside the window. WooCommerce "completed" often means shipped, not delivered, so add transit time.
  2. Remove refunded or cancelled orders, opt-outs and anyone asked recently. Hold open support tickets until they're resolved, then ask.
  3. Queue one request with a direct link, and one reminder at most.
  4. Draft replies to new reviews. Unhappy ones go to a person first.
- **Self-check**: Is everyone eligible being asked? Sending only happy customers to a public site is review gating, and it breaks Google's policy.
- **State / idempotency**: Order or job IDs already asked, cooldown per customer.
- **Stop / bail-out**: Sending needs a yes, once, with a daily cap. No rewards for positive reviews. Disclose any incentive, and check the platform allows one at all. Google doesn't.
- **Output**: Asked, received, average, and drafted replies.

### The local profile check loop
- **Check cadence**: Weekly
- **Acts when**: Hours, phone, address, category, website link or status changed, or a new review needs an answer.
- **Purpose**: Calls and directions keep working.
- **Skills used**: `seo-audit`
- **Loop body**:
  1. Compare the Google Business Profile with the client's facts file and the website footer.
  2. Look for suggested edits, suspension or verification notices, and upcoming holidays with no hours set.
  3. Check that the website link works and is tagged.
  4. Draft answers to new reviews.
- **Self-check**: Did the client change it on purpose? Ask before reverting.
- **State / idempotency**: Last approved facts. Reviews already answered.
- **Stop / bail-out**: Suspension: alert a person the same day. Profile edits and replies need a yes.
- **Output**: What changed, what's wrong, drafted replies.

### The monthly client report loop
- **Check cadence**: Monthly, once the month has fully closed
- **Acts when**: Always. It stops only when switched off or when data is bad.
- **Purpose**: Show what the retainer did and get the next decision made.
- **Skills used**: `analytics`, `marketing-plan`
- **Loop body**:
  1. Pull revenue and orders from WooCommerce, or leads and booked jobs for a service business. The store is the source of truth, not GA4.
  2. Compare with last month and the same month last year.
  3. List what shipped, what it was meant to do, and what happened.
  4. Pull the top two findings from the other loops.
  5. Write one recommendation that needs a yes or no.
- **Self-check**: Do store and GA4 totals differ more than usual? Find out why before sending. Are refunds taken out? Don't claim credit for a season.
- **State / idempotency**: One report per month. Store the numbers so later comparisons don't shift.
- **Stop / bail-out**: A source failed: send nothing and say which one. A person reads it before the client does.
- **Output**: One page: result, what we did, what we learned, the decision we need. Write it for the client, with no jargon. Use the monthly report template in the `analytics` skill.
