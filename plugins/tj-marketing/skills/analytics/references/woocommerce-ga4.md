# WooCommerce and GA4

Plugin settings and hook behavior change between versions. Where this says "verify on the site", do that before you report it as fact.

## 1. Find every source

Search the rendered page and the code for `gtag(`, `GTM-`, `G-`, `fbq(`, and active plugins that mention analytics, pixels or tag manager. Then place a test order on staging and watch the network tab for requests to `/g/collect` with `en=purchase`.

Rule: **one system owns ecommerce events.** Either a GA4 plugin or GTM with a data layer. Not both. Turning one off beats trying to de-duplicate two.

## 2. Stop duplicate purchases

The classic thank-you page runs `woocommerce_thankyou` every time it loads. Customers reload it, bookmark it, and reopen it from their phone. Each load can send another `purchase`.

GA4 drops repeated purchases with the same `transaction_id` from the same user. Treat that as a backstop:
- It doesn't help when the ID is missing.
- An empty string counts as an ID, so every purchase sharing it can collapse into one.
- A second device can look like a second user.
- Ad pixels have their own separate rules.

Fix it at the source with a flag on the order. Use WooCommerce's order methods, not post meta, so it works with High-Performance Order Storage (HPOS):

```php
add_action( 'woocommerce_thankyou', function ( $order_id ) {
	$order = wc_get_order( $order_id );

	if ( ! $order || ! $order->is_paid() || $order->get_meta( '_ga4_purchase_sent' ) ) {
		return;
	}

	$items = array();
	foreach ( $order->get_items() as $item ) {
		$product = $item->get_product();
		$items[] = array(
			'item_id'   => $product ? ( $product->get_sku() ?: (string) $product->get_id() ) : (string) $item->get_product_id(),
			'item_name' => $item->get_name(),
			'price'     => (float) $order->get_item_total( $item, false ),
			'quantity'  => $item->get_quantity(),
		);
	}

	$data = array(
		'event'     => 'purchase',
		'ecommerce' => array(
			'transaction_id' => $order->get_order_number(),
			'currency'       => $order->get_currency(),
			'value'          => (float) $order->get_total() - (float) $order->get_total_tax() - (float) $order->get_shipping_total(),
			'tax'            => (float) $order->get_total_tax(),
			'shipping'       => (float) $order->get_shipping_total(),
			'items'          => $items,
		),
	);

	printf(
		'<script>window.dataLayer=window.dataLayer||[];dataLayer.push({ecommerce:null});dataLayer.push(%s);</script>',
		wp_json_encode( $data, JSON_HEX_TAG | JSON_HEX_AMP )
	);

	$order->update_meta_data( '_ga4_purchase_sent', time() );
	$order->save();
} );
```

Know its limits before shipping it:
- The flag means "we printed it", not "GA4 received it". A blocked script still sets the flag.
- `is_paid()` skips bank transfer, check and similar orders, and gateways that confirm payment later by webhook. If those matter, use the server-side route below.
- It is a pattern, not a drop-in. Adapt it, put it in the site's small tracking plugin, never the theme, and test it.

## 3. Classic or block checkout

Check which one the site uses before writing anything. Many PHP hooks and jQuery events from classic checkout don't run in the Cart and Checkout blocks. A tracker built for one can go silent after a switch to the other.

| Step | Classic | Blocks |
|---|---|---|
| Add to cart, archive AJAX | jQuery `added_to_cart` on `document.body` | Verify on the site |
| Add to cart, product page | Form submit and page reload | Same when the classic form is used |
| Variation chosen | jQuery `found_variation` on the form | Verify on the site |
| Checkout steps | Checkout form events | Verify on the site |
| Thank-you | `woocommerce_thankyou` | Verify it fires with the order confirmation template in use |

Use one product ID scheme in every event, and put the chosen variation in `item_variant`. Match the product feed, or dynamic ads won't connect views to products.

## 4. Value policy

Write it down once and apply it to GA4, ad platforms and reports:
- `value` excludes tax and shipping in the snippet above. If ad platforms get the order total instead, the two will never agree.
- Coupons: report the discounted price, and the code in `coupon`.
- Subscriptions: decide whether renewals send `purchase`. Renewals have no browser session, so they need the server route and a separate label.
- Multi-currency: send the currency the customer paid in.

## 5. Refunds

GA4 doesn't know about a refund unless you send `refund` with the original `transaction_id`. WooCommerce fires `woocommerce_order_refunded` with the order ID and refund ID. Refunds happen in the admin, away from the customer's browser, so this has to be server-side or an import.

If the client won't build it, label every GA4 revenue figure **gross, before refunds**, and take net revenue from WooCommerce.

## 6. Off-site payment

- **Gateway as referrer.** PayPal, Klarna and similar can take credit for the sale. Add their domains to the data stream's unwanted referrals list.
- **Customer never comes back.** They pay and close the tab. The thank-you page never loads. Only a server-side event catches this.

## 7. Server-side purchases

Worth it when the gap between orders and GA4 is large enough to change decisions. Otherwise it is extra code to maintain.

How it works, using GA4's Measurement Protocol:
1. At checkout, with consent, save the visitor's GA4 `client_id` and session ID to the order.
2. When payment is confirmed, queue a job. WooCommerce ships with Action Scheduler; use it so checkout never waits on Google.
3. The job sends `purchase` with that `client_id`, `session_id` and the same `transaction_id`.
4. Flag the order after it is sent. Keep the flag separate from the browser one.

Hard rules:
- The API secret stays on the server, outside the repo.
- Check consent before saving the ID and before sending.
- Pick one sender for `purchase`, browser or server. If both run, the shared `transaction_id` is your only protection.
- The endpoint returns success even for bad payloads. Test against the debug endpoint, `/debug/mp/collect`.
- Events without the right `client_id` and `session_id` can't be tied to a traffic source.
- GA4 accepts backdated events only within a limited window. Check the current limit in Google's docs before replaying old orders.

`woocommerce_payment_complete` covers most card gateways. Manual methods move through order status changes instead.

## 8. Caching and optimization

- Never page-cache cart, checkout, my account or order received.
- "Delay JavaScript until interaction" settings can hold back GA4 and the data layer. A buyer who lands on the thank-you page and leaves never triggers them. Exclude the tracking scripts and retest.
- Price or stock baked into cached HTML sends stale values.

## 9. Reconcile

1. Pick a closed range that ended at least 3 days ago, so GA4 has finished processing.
2. Match time zones between GA4 and WooCommerce.
3. Export paid orders from WooCommerce and transaction IDs from GA4.
4. Join on order number with a script.
5. Report three lists: in both, only in WooCommerce, only in GA4.
6. Break "only in WooCommerce" down by payment method, device and browser. A gap concentrated in one gateway points to a bug. A gap spread evenly is more consistent with consent and blockers.
