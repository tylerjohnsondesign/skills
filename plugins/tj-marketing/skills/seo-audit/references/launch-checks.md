# Launch checks

A fixed list for a new site, redesign or migration. Run **Before** on staging, **Launch hour** on the live site within the hour, and **Week one** on days 2 and 7. Run every item every time. Launches fail on the things everyone assumed someone else checked.

Mark each **Pass**, **Fail** or **Not checked**, with how you saw it. This skill checks and reports. Changing a live site needs a clear yes.

## Contents
- [Before](#before)
- [Launch hour](#launch-hour)
- [Week one](#week-one)
- [Where to fix it](#where-to-fix-it)
- [Report](#report)

## Before

Any fail in the first group blocks the launch.

**Blocks launch**
- [ ] The old site's URLs are exported, with clicks and links. Once it is gone, so is this list
- [ ] Every old URL with clicks or links has a redirect or a decision. `site-architecture` makes the map
- [ ] Redirects tested on staging: one hop, right page, right code
- [ ] Forms arrive in a real inbox. Send one of each
- [ ] Store: a full test order works with the gateway in test mode, as a guest, on a phone
- [ ] Order and form emails are delivered and not in spam
- [ ] A backup and a way back are ready, and someone owns that decision

**Fix before or soon after**
- [ ] Each template has its own title, description and one H1
- [ ] Canonicals are built from the site address, not typed in with the staging domain
- [ ] Main content is in the raw HTML
- [ ] A missing page returns 404, not 200 or a jump to the home page
- [ ] Analytics and ad tags are installed once, with consent working
- [ ] Baseline saved: Search Console clicks by page, rankings, orders or leads for the last 28 days
- [ ] Staging is behind a password, so it can't be indexed

## Launch hour

In this order. The first two undo everything else.

1. [ ] **noindex is off.** Check the HTML **and** the `X-Robots-Tag` header on home and one page per template
2. [ ] **robots.txt** is the live one, and blocks nothing it shouldn't
3. [ ] HTTPS works, and all four versions (http, https, www, non-www) end at one address in one hop
4. [ ] Canonicals name the live domain
5. [ ] No staging addresses in the HTML, links, images, sitemap or structured data
6. [ ] Redirect test run again on live, all rows
7. [ ] The sitemap loads, lists live URLs only, and is submitted in Search Console
8. [ ] Top 20 old URLs each land on the right page
9. [ ] One real form sent and received
10. [ ] Store: payment is in live mode, and the owner has approved how it gets tested. Never place an order on a live store without a yes
11. [ ] Analytics shows your visit once, not twice
12. [ ] Cart, checkout and account are not cached
13. [ ] Phone check: menu, search, buy or call

```bash
url="https://www.example.com/"
curl -sI "$url" | grep -iE '^(HTTP|location|x-robots-tag)'
curl -s "$url" | grep -ioE '<meta[^>]*robots[^>]*>|<link[^>]*canonical[^>]*>'
curl -s "${url%/}/robots.txt"
curl -s "$url" | grep -ioE 'staging[^"'"'"' <]*' | sort -u
curl -s -o /dev/null -w '%{http_code}\n' "${url%/}/this-page-should-not-exist"
```

Change `staging` to the real staging domain. An empty result only means that page is clean, so repeat it per template.

## Week one

**Day 2 and day 7**
- [ ] 404s: read the server log or redirect plugin log. Redirect any with real visits
- [ ] Search Console: page indexing and sitemap errors
- [ ] Orders or leads against the baseline, same weekdays
- [ ] Analytics purchases against real orders
- [ ] Search Console clicks by page. Search Console runs a couple of days behind, so day 2 shows little

**Day 28**
- [ ] Clicks by page against the baseline. Look at the top 20 pages one at a time, not only the total

Some movement after a migration is normal while Google recrawls. A single template falling, or a page that lost its redirect, is not. Don't promise a recovery date.

## Where to fix it

| Problem | WordPress | Laravel or React |
|---|---|---|
| noindex left on | Settings > Reading, "Discourage search engines". Then the SEO plugin, then the host's staging setting | Middleware, env setting, meta component, host header |
| Staging addresses | WP-CLI `search-replace`, dry run first, after a backup | `APP_URL`, build-time variables, rebuild |
| Wrong canonical | Site address setting, then the SEO plugin | `APP_URL` or the meta component |
| Old sitemap | SEO plugin, then clear the cache | The sitemap job or route |
| Emails missing | SMTP plugin or mail service, and the domain's SPF and DKIM records | Mail config and the queue worker |

More places to look: [stack-checks.md](stack-checks.md).

## Report

First line: **Clear to launch**, **Do not launch**, or after launch **Healthy** or **Fix now**. Then the fails, worst first, with location and owner. Then everything not checked. Use the two files in [report-templates.md](report-templates.md) only if the client needs a write-up.
