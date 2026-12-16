---
name: analytics
description: "Sets up, audits and debugs tracking: the WooCommerce GA4 purchase funnel, GTM, events, UTMs, consent, server-side purchases, and route changes in Laravel and React apps. Has a quick health check and a one-page monthly client report. Use when numbers don't match, purchases double count, revenue looks wrong, or someone asks what to track, whether tracking works, or for a client's monthly numbers. For organic traffic drops, use seo-audit."
argument-hint: "[problem] | check [site] | report [client, month]"
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "analytics from coreyhaines31/marketingskills (MIT), modified by Tyler Johnson"
---

# Analytics

If the purchase event is wrong, every report built on it is wrong. Fix that first, then worry about dashboards.

## Who this is for

Default: agency work for a client, usually a WooCommerce store or a service business on WordPress. Read `.agents/brands/<slug>/product-marketing.md` first, then `.agents/product-marketing.md`, then the legacy `.claude/product-marketing.md`. If several clients exist and none was named, ask which. SaaS events stay in the event library for when they fit.

## Pick the mode

| Asked for | Do |
|---|---|
| `check`, "is tracking working?" | [health-check.md](references/health-check.md). Four checks, about a page of output |
| `report`, monthly numbers for a client | [monthly-report.md](references/monthly-report.md). One page |
| Setup, a full audit, or a problem to debug | Everything below |

## Start here

Work out these before touching a tag. Check the site and code before asking.

1. **What decision will this data change?** No decision, no event.
2. **What already fires?** List every source: theme code, GTM containers, GA4 plugins, ad pixels. Two sources sending `purchase` is the first thing to look for.
3. **What is the stack?** Classic or block checkout, Livewire, Inertia, client-side routing.
4. **Where is the truth?** For a store it is paid WooCommerce orders. For an app it is the billing system. GA4 is never the truth about revenue.
5. **What consent applies?**

| Job | Read |
|---|---|
| WooCommerce funnel, duplicate purchases, refunds, consent, server-side | [references/woocommerce-ga4.md](references/woocommerce-ga4.md) |
| Page views and events in Laravel, Livewire, Inertia, React, Next.js | [references/laravel-react-tracking.md](references/laravel-react-tracking.md) |
| GA4 setup, dimensions, audiences | [references/ga4-implementation.md](references/ga4-implementation.md) |
| GTM containers, triggers, data layer | [references/gtm-implementation.md](references/gtm-implementation.md) |
| Event lists by business type | [references/event-library.md](references/event-library.md) |
| UTMs, partner links, AI-assistant traffic | [references/utm-strategy.md](references/utm-strategy.md) |
| Comparing sources by revenue | [references/revenue-per-visitor.md](references/revenue-per-visitor.md) |

## The store funnel

Use GA4's own event names. Custom names don't feed its ecommerce reports.

```
view_item_list → select_item → view_item → add_to_cart → view_cart
→ begin_checkout → add_shipping_info → add_payment_info → purchase → refund
```

Check in this order. Each one can make everything after it meaningless:

1. **One `purchase` per paid order.** Not per thank-you page load.
2. **`transaction_id` is present and unique.** GA4 uses it to drop repeats, so an empty one is worse than none.
3. **`value` and `currency` are right,** with a written policy on tax, shipping and discounts.
4. **Failed and unpaid orders don't count.**
5. **Refunds are sent,** or the report is labeled gross.
6. **Off-site payment doesn't lose or steal the sale.** Buyers who never return to the thank-you page, and gateways showing up as the referrer.
7. **Reconcile.** Compare GA4 `purchase` transaction IDs with WooCommerce order numbers over the same closed dates. Some gap is normal because of consent and ad blockers. A GA4 count above the order count is never normal.

## The service-business set

Four events cover most of it: `generate_lead` on confirmed form success (not button click), phone link clicks, booking completed, and directions clicks. Then track what happened to the lead. A form count with no outcome rewards spam.

## Rules

**Track for decisions.** Work backward from the question. Fewer, correct events beat many.

**Name things once.** Object then action, lowercase, underscores: `form_submitted`. Put context in properties. Keep provider names such as `purchase`, `sign_up` and `view_search_results`, and map internal names to them explicitly. Naming an event doesn't make GA4 collect it.

**Compute, don't eyeball.**
- Derive totals, rates and deltas from row-level data with a script or spreadsheet.
- Check each headline number a second way. Chase a mismatch to the exact row.
- A claim about one campaign uses that campaign's numbers, not its group's.

**Match the windows.**
- A rate divides two numbers from the same closed period. Never put a full month's spend over half a month's revenue. Restate both, and say which dates.
- Cohort rates use only cohorts whose window has ended. Someone still inside the window is pending, not failed.

**Findings are observed. Causes are guesses.**
- A finding is something you can point at: the tag, trigger, setting or row, and the standard it breaks.
- The symptom it might explain is a hypothesis. Write "consistent with" and name what would confirm it.
- Something is clean only when it meets every standard, including allowed-value lists. A tidy `utm_source` that isn't on the list fails. "Fine, with a note" is a finding.

**Recommend from the stated goal,** not from what is easiest. Say what each option trades away.

**Tracking code lives in a small site plugin, never the theme.** A theme switch or update silently deletes tracking in `functions.php` or `header.php`, and nobody notices until the report. One plugin per site, named for what it is, such as `client-slug-tracking`, with every snippet, hook and container ID in it. GTM can load from it, and tags inside GTM are fine. Found tracking in a theme? That is a finding. Move it, then remove the old copy in the same release so nothing counts twice. In Laravel or React, use one tracking module instead of calls spread through views.

**No personal data.** No emails, names, phone numbers or addresses in events, URLs or UTMs. Check the order-received URL and search queries too.

## UTMs in short

Lowercase. Hyphens. One spelling per source. One link per placement. No personal data. Never tag internal links: it overwrites where the visitor came from. Test the final URL after redirects.

## Comparing sources

Put revenue per visitor beside conversion rate. The source with the lower conversion rate can still earn more. Use matched cohorts and one follow-up window.

## Consent

- Find out which regions the client sells to and who owns the legal call. You implement it. You don't give legal advice.
- Set Consent Mode defaults before any tag loads, then update on choice. Include `ad_storage`, `analytics_storage`, `ad_user_data` and `ad_personalization`.
- Test three paths: accept, reject, ignore. Reject must really stop what it says it stops.
- Server-side events don't bypass consent. If the visitor said no, the server doesn't send either.

## Verify before calling it done

Use GTM Preview and GA4 DebugView.

- [ ] Each event fires once, on the right trigger
- [ ] Values match the page and the order
- [ ] Reloading the thank-you page sends nothing new
- [ ] Works on mobile and in a second browser
- [ ] Works as a guest and logged in
- [ ] Consent accept, reject and ignore all behave
- [ ] No personal data in any hit
- [ ] Internal and test orders are filtered or removed

Any failure: fix it, then rerun the whole list, because a trigger change can create duplicates somewhere else. List every check you couldn't run as **not verified**. Don't publish a GTM container, or place a test order on a live store, without a clear yes.

| Symptom | Look here first |
|---|---|
| More GA4 purchases than orders | Two tracking sources, or thank-you page reloads |
| Fewer GA4 purchases than orders | Consent, ad blockers, off-site payment, script delay |
| Payment gateway as top source | Unwanted referrals list |
| Event missing | Trigger, container loaded, script delayed by an optimization plugin |
| Wrong value | Tax or shipping policy, string instead of number, stale data layer |
| Page views doubled in an app | Enhanced measurement and manual tracking both on |

## Output

**Audit:** verdict on whether the revenue number can be trusted, then a table: finding, location, standard broken, fix, where to fix it. Then what wasn't verified.

**Tracking plan:**

```markdown
# [Site] tracking plan
Tools: GA4, GTM · Source of truth: WooCommerce orders · Updated: [date]

| Event | Fires when | Properties | Decision it supports | Owner |
|---|---|---|---|---|

| Custom dimension | Scope | Parameter |
|---|---|---|

| Key event | Counting | Value policy |
|---|---|---|
```

## Related skills

`seo-audit` for organic performance. Its `ai` mode measures AI-answer visibility. `marketing-loops` to run the tracking check on a schedule. `customer-research` for the why behind the numbers.
