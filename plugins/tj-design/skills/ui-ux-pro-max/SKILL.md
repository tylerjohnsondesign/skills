---
name: ui-ux-pro-max
description: "Searchable UI/UX reference: palettes, font pairings, styles, UX and accessibility rules, charts, icons and stack guidelines, plus a design-system generator. Use to look up a specific UI answer, pick colors or fonts, or generate design tokens for WordPress, WooCommerce, Laravel or React work."
argument-hint: "[what you need to look up or generate]"
metadata:
  maintainer: Tyler Johnson
  version: "1.0.0"
  based-on: "ui-ux-pro-max by Next Level Builder (MIT), modified by Tyler Johnson"
---

# UI/UX Pro Max

A local database with a search script. Use it to get specific answers fast: a palette, a pairing, a contrast rule, a chart type. It suggests. You decide.

**Not this skill:** choosing a creative direction (`frontend-design`), running a full design build or critique (`impeccable`), polishing details (`better-ui`), building motion (`animate`). Skip it for backend work.

## Tyler's defaults

The script knows nothing about these, so **you** apply them to every result. The client's brief beats all of them.

1. **No gradient, glass or glow looks unless asked.** Reject Glassmorphism, Liquid Glass, Spatial UI, Aurora, Gradient Mesh, Neumorphism, Cyberpunk, Vaporwave, HUD and the dark cinema styles. The generator picks these often, above all for SaaS.
2. **No default display face.** Reject a pairing whose *heading* font is Inter, Roboto, Open Sans or a system stack. They are fine for body text, and in admin screens.
3. **No brand direction means bold and graphic.** Start from Vibrant & Block-based, Exaggerated Minimalism, Neubrutalism, Bauhaus or Kinetic Typography.
4. **wp-admin, dashboards, cart and checkout stay calm.** Use `--density 8` for admin. Do not run the generator for checkout. Use the site's existing tokens.

When a result breaks a rule, rerun with the style named, such as `"outdoor store vibrant block-based" --design-system --variance 8`, or look up the one part with `--domain style` or `--domain typography`. Say what you replaced. Never pass a rejected style along because the script returned it, and never `--persist` one.

## What to check, in order

Work from 1 down. Query a row with `--domain`. The full text is in [references/quick-reference.md](references/quick-reference.md), so open the section you need and not the whole file.

| Priority | Category | Impact | Domain | Key Checks (Must Have) | Anti-Patterns (Avoid) |
|----------|----------|--------|--------|------------------------|------------------------|
| 1 | Accessibility | CRITICAL | `ux` | Contrast 4.5:1, Alt text, Keyboard nav, Aria-labels | Removing focus rings, Icon-only buttons without labels |
| 2 | Touch & Interaction | CRITICAL | `ux` | Min size 44×44px, 8px+ spacing, Loading feedback | Reliance on hover only, Instant state changes (0ms) |
| 3 | Performance | HIGH | `ux` | WebP/AVIF, Lazy loading, Reserve space (CLS &lt; 0.1) | Layout thrashing, Cumulative Layout Shift |
| 4 | Style Selection | HIGH | `style`, `product` | Match product type, Consistency, SVG icons (no emoji) | Mixing flat & skeuomorphic randomly, Emoji as icons |
| 5 | Layout & Responsive | HIGH | `ux` | Mobile-first breakpoints, Viewport meta, No horizontal scroll | Horizontal scroll, Fixed px container widths, Disable zoom |
| 6 | Typography & Color | MEDIUM | `typography`, `color` | Base 16px, Line-height 1.5, Semantic color tokens | Text &lt; 12px body, Gray-on-gray, Raw hex in components |
| 7 | Animation | MEDIUM | `ux`, `gsap` | Context-aware timing, Motion conveys meaning, Spatial continuity | One duration for every transition, Animating width/height, No reduced-motion |
| 8 | Forms & Feedback | MEDIUM | `ux` | Visible labels, Error near field, Helper text, Progressive disclosure | Placeholder-only label, Errors only at top, Overwhelm upfront |
| 9 | Navigation Patterns | HIGH | `ux` | Predictable back, Bottom nav ≤5, Deep linking | Overloaded nav, Broken back behavior, No deep links |
| 10 | Charts & Data | LOW | `chart` | Legends, Tooltips, Accessible colors | Relying on color alone to convey meaning |

## Run it

```bash
python "${CLAUDE_SKILL_DIR}/scripts/search.py" "<query>" --domain <domain>
```

Stay in the project folder and call the script by its full path, as above. The examples below shorten it to `search.py`. If `python` is missing, try `python3`, then `py -3`. It needs no packages.

| You need | Use |
|---|---|
| Direction for a new site or app | `--design-system` |
| One concern or one broken component | `--domain` |
| How to build it on a known stack | `--stack`, or the WordPress files below |

**Query well.** One intent, 2–5 real words: `"keyboard focus modal"`, not a checklist. Check that the result fits this product before using it. If it is empty or off topic, retry once with a narrower query. Still nothing? Say there was no match, and label what follows as general guidance. Never present an empty search as data.

Keep client names and private details out of queries and saved files.

## 1. Detect the stack

| Found | Guidance |
|---|---|
| `theme.json`, theme `style.css`, plugin header, `wp-content/` | Read [references/wordpress.md](references/wordpress.md) |
| WooCommerce active, or a `woocommerce/` template folder | Also read [references/woocommerce.md](references/woocommerce.md) |
| `artisan`, `laravel/framework` | `--stack laravel`, and `--stack html-tailwind` if it uses Tailwind |
| `react` in `package.json` | `--stack react`, `--stack nextjs` or `--stack shadcn` |
| `three` | `--stack threejs` |

There is no `--stack wordpress`. Those two files are the source. If nothing is found, assume WordPress with WooCommerce and say so. The script also covers Vue, Svelte, mobile and desktop stacks if a project ever needs one. `--help` lists them.

## 2. Generate a design system (new sites and apps only)

```bash
search.py "<product> <industry> <style words>" --design-system -p "<Project>"
```

Check the result against Tyler's defaults before anyone sees it.

**Dials,** each 1–10 and optional:

| Dial | Low (1-3) | Mid (4-7) | High (8-10) |
|------|-----------|-----------|-------------|
| `--variance` | Centered / minimal (biases toward Minimalism-style categories) | Balanced / modern | Bold / asymmetric (biases toward Brutalism, Bento Grids) |
| `--motion` | Subtle micro-interactions | Standard scroll/stagger motion | Complex choreography (pin, Flip, SplitText) |
| `--density` | Spacious (24-96px spacing scale) | Standard (16-64px, current default) | Dense/dashboard (8-32px spacing scale) |

- `--motion` attaches a ready-to-use GSAP snippet (with framework notes, Do/Don't, and performance notes) pulled from `--domain gsap`, matched to the resolved tier (Subtle/Standard/Complex).
- `--density` overrides the `--space-*` CSS variable table in the ASCII/markdown/MASTER.md output — use it for dashboards (high) vs. marketing pages (low) without hand-editing tokens. At `--density >= 7` (or for internal-tool queries such as admin/operations/ERP/back-office), it also selects an app-shell layout and excludes blur-heavy styles.
- Leaving a dial unset keeps that part of the output exactly as it was before (no behavior change).

For a marketing page with no brand direction, start at `--variance 8 --motion 5 --density 3`. `--motion` returns a GSAP snippet. Use it only if the project already has GSAP or asked for it, and take timing from the `animate` skill's motion scale.

**Save it:**

```bash
search.py "<query>" --design-system --persist -p "<Project>" --output-dir "<project-root>"
```

- Always pass `--output-dir`. Without it, files land wherever the command ran.
- Writes `design-system/<slug>/MASTER.md`. `--page "<name>"` adds `pages/<name>.md`, which overrides Master for that page.
- `--preview` adds a static `preview.html`.
- Existing files are skipped. Read them first. **Never use `--force` without asking.**
- If the project has a DESIGN.md, that is the authority. Do not create a second one.

**Export tokens:** add `--tokens css` for custom properties, or `--tokens dtcg` for W3C JSON. Then move the values to where the stack keeps them:

| Stack | Put them in |
|---|---|
| Block theme | `theme.json` palette and font families. Rename to slugs such as `primary` |
| Classic theme | `:root` in the main stylesheet |
| Laravel or React with Tailwind 4 | `@theme` in the CSS entry file |

## 3. Look up the details

```bash
search.py "<words>" --domain <domain> -n 5
```

| Need | Domain | Example |
|------|--------|---------|
| Product type patterns | `product` | `"entertainment social" --domain product` |
| More style options | `style` | `"glassmorphism dark" --domain style` |
| Color palettes | `color` | `"entertainment vibrant" --domain color` |
| Font pairings | `typography` | `"playful modern" --domain typography` |
| Individual Google Fonts | `google-fonts` | `"sans serif popular variable" --domain google-fonts` |
| Chart recommendations | `chart` | `"real-time dashboard" --domain chart` |
| UX best practices | `ux` | `"error summary validation" --domain ux` |
| Landing page structure | `landing` | `"hero social-proof" --domain landing` |
| Icon recommendations | `icons` | `"decorative icon aria hidden" --domain icons` |
| GSAP animation presets | `gsap` | `"scroll reveal stagger" --domain gsap` |
| React/Next.js performance | `react` | `"rerender memo list" --domain react` |
| App/native interface guidelines | `web` | `"accessibilityLabel touch safe-areas" --domain web` |
| RTL compatibility | `style`, `product` | `"dashboard" --domain style --rtl=full` |

Pass `--domain` yourself. The automatic guess confuses close terms such as `typography` and `google-fonts`.

### Query notes

For accessibility work, search one observable outcome at a time and use explicit accessibility outcome terms. Query the semantic outcome first (`"error summary validation" --domain ux`), then a component-specific domain if the `ux` results do not name the component semantics or element attributes (`"decorative icon aria hidden" --domain icons` or `"icon button accessible label" --domain icons`), and only then the implementation stack. Other useful outcome queries include `"focus not obscured" --domain ux`, `"dragging movements" --domain ux`, and `"accessible authentication" --domain ux`. Do not accept a generic accessibility result for a specific interaction or WCAG criterion.

For text-layout and compact-component bugs, search the **semantic UX outcome first, then the detected stack** for implementation details. Useful outcome queries include `"orphan heading line balance" --domain ux`, `"badge chip label wraps" --domain ux`, `"live badge count screen reader" --domain ux`, and `"rapid chip animation interrupted" --domain ux`. After choosing the applicable UX guidance, use a separate stack query such as `"chip badge overflow nowrap" --stack html-tailwind`; do not replace the outcome search with a framework keyword.

For right-to-left interfaces (Arabic, Hebrew, Persian, Urdu, or an explicit `dir="rtl"` / `rtl:` request), add `--rtl` to the `style` and `product` searches and respect the returned `rtl_level`: `full` needs no directional rework, `partial` mirrors but requires per-component checks (icons, carousels, motion paths, charts), and `caveats` means the style or product encodes reading direction — say so before recommending it, and propose a mirrorable alternative when the user needs a strict RTL build. `--rtl=full` restricts the search to the safest rows; `--rtl` alone keeps every level.

## Example

"Redesign the category page for a fishing tackle store." WooCommerce found, no brand guide.

```bash
search.py "fishing outdoor store vibrant block-based" --design-system --variance 8 -p "Tackle Store"
search.py "filter drawer mobile" --domain ux
```

Then read the Catalog section of `references/woocommerce.md`, check the result against the defaults, and put the tokens in `theme.json`.

## Before you hand over

- Contrast: 4.5:1 for text, 3:1 for large text and controls.
- Works at 360px, from the keyboard, and with reduced motion.
- Nothing on the never list slipped in.
- Say which choices came from the database, which are yours, and what you did not check.

For a native mobile app, also run the checklist in [references/pro-rules.md](references/pro-rules.md).
