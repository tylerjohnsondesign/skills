# Tracking health check

Four checks, read-only. Use it monthly, after a plugin or theme update, or when someone says the numbers look off. It finds trouble. It is not the full audit.

Use 28 closed days. Skip the most recent two, because GA4 may still be filling them in.

| # | Check | How | Fail when |
|---|---|---|---|
| 1 | **Double tags** | View source and the network tab on home, a product and the thank-you page. Count `/g/collect` requests per event. List each `G-` and `GTM-` ID and where it loads from | One event goes to the same GA4 property twice, or two tools both own `purchase` |
| 2 | **Missing purchases** | Match GA4 `transaction_id` values to paid WooCommerce order numbers. Count both ways | GA4 has more than the store, or the gap jumped from its usual level |
| 3 | **Consent** | Fresh private window. Try accept, reject and ignore | Tags that need consent fire before a choice or after reject, or nothing fires after accept |
| 4 | **Gateway referrals** | GA4 traffic acquisition, purchases by session source. Look for the payment providers the store uses, such as `paypal.com` or `klarna.com` | Any of them is credited with purchases |

**Check 2 in numbers.** Some gap is normal, because of consent and ad blockers. There is no universal good figure, so compare with this store's past months. With no history, report the number and call it the baseline. Split missing orders by payment method and device. If they cluster on one, start there.

**Service business?** Swap 2 for leads: with the client's OK, send one test form, confirm one `generate_lead`, then compare the month's count with the inbox or CRM. Swap 4 for the booking or form tool's domain.

No access to GA4 or orders? Checks 1 and 3 need only a browser. Mark the others **Not checked**. Never place a test order on a live store. Check the thank-you page on staging.

Work from order numbers and counts. No names or emails.

## Output

```markdown
**Tracking: trust it / trust it with care / don't trust it** | [dates]

| Check | Result | What I saw |
|---|---|---|
| Double tags | Pass / Fail / Not checked | |
| Missing purchases | | [store n, GA4 n, gap n%, last month n%] |
| Consent | | |
| Gateway referrals | | |

**Fix first:** [one thing, and where]
```

Any fail on 1 or 2 means revenue in GA4 can't be trusted until it is fixed. Say that plainly. Causes and fixes are in [woocommerce-ga4.md](woocommerce-ga4.md).
