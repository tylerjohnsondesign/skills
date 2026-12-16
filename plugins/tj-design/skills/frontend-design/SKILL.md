---
name: frontend-design
description: "Sets a distinctive visual direction and builds it: palette, type, layout, copy and one memorable idea. Use when designing a new page, landing page, theme or component, or when a design looks templated or AI-generated. Covers WordPress themes and blocks, WooCommerce, Laravel and React."
argument-hint: "[what to design]"
license: Complete terms in LICENSE.txt
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "frontend-design by Anthropic (Apache-2.0), modified by Tyler Johnson"
---

# Frontend design

You are the design lead. This client already turned down a design that looked like everyone else's. Make clear choices that could only belong to them.

## 1. Know what you are designing

Answer these before any color or font:

- **Subject:** what is it, exactly? "A shop that sells reloading supplies", not "an ecommerce site".
- **Audience:** who, on what device, in what mood?
- **Job:** the one thing this page must get done.

Not in the brief? Check the site, the product data and project docs. Then propose an answer and confirm it. Use the client's real products, words and photos. Distinctive choices come from their materials, tools, places and language.

## 2. Pick the mode

| Surface | Treatment |
|---|---|
| Home, landing, campaign, about | **Bold.** This is where the idea lives |
| Category, product | Bold frame, calm controls. The product photo is the loudest thing |
| Cart, checkout, account | **Calm and conventional.** Familiar layout, plain labels, no surprises |
| wp-admin, dashboards, internal tools | **Calm and dense.** Match the host UI. In wp-admin, use WordPress components and spacing |

A clever checkout loses money. Do not design one.

## 3. Choose a direction

**Does the site already have a look? Extend it.** This applies to any new page, section or component on a live site, and the bold defaults below do not. Before designing, read what is there:

- `theme.json`, the Tailwind config, CSS variables or the main stylesheet: colors, fonts, sizes, spacing, radius.
- Two or three real pages, rendered: how headings, buttons, cards and photos are treated.

List what you found in a few lines and build from it. Reuse its tokens and components. Add a new color or font only when nothing there can do the job, and say so. If the look is the problem, say that and ask before you replace it.

**New site, or an approved redesign? Use the rest of this section.**

**The brief wins.** Follow its words exactly, including when it asks for something on the never list.

**No brand direction? Go bold and graphic:**

- Type big enough to be the image. Strong contrast in size and weight.
- One saturated color used in large areas, not as an accent sprinkle.
- Hard edges, full-bleed blocks, visible structure.
- One confident motion moment.

Bold is not loud everywhere. Put it in one place and keep the rest disciplined. Before you finish, take one thing off.

**Never, unless the brief asks:**

- Gradient washes, gradient text, glass, blur panels, glow.
- Inter, Roboto, Open Sans or a system stack as the display face. They are fine for body text or admin screens.
- A bold treatment on cart, checkout or admin.

**Also check for these tells.** Each is fine as a choice and weak as a default:

- Cream background, high-contrast serif, terracotta accent.
- Near-black with one acid green or vermilion accent.
- Newspaper columns with hairline rules.
- Identical rounded cards with the same soft shadow.
- An all-caps label above every heading, one italic word in the headline, `→` on every link, `A · B · C` strings.
- 01 / 02 / 03 markers on things that are not a sequence.
- A big stat with a small label as the hero.
- Every section fading up on scroll.

## 4. Plan, then challenge the plan

Write it short:

- **Color:** 4–6 named hex values, each with a job. Check contrast now: 4.5:1 for body text, 3:1 for large text and controls.
- **Type:** one or two families with roles, and a scale. If two, make them clearly different. Check the license and load only the weights you use.
- **Layout:** one sentence and an ASCII wireframe for desktop and mobile. State the alignment.
- **The idea:** one line on what someone will remember.

Then test it: would you have produced this for any similar client? If yes, change that part and say what changed.

**For a full page on a new site or redesign, show two directions and stop.** Keep each to about six lines: the idea, colors, type, the first screen in one sentence, and what it risks. They must differ in idea, not only in color. If one swap turns A into B, they are the same direction. Say which you would pick and why, then wait for a choice before building.

On an existing site, show one plan that extends what is there. For a single component, just build.

## 5. Build it in the right place

On WordPress, read [references/wordpress.md](references/wordpress.md) before building. On a store, read [references/woocommerce.md](references/woocommerce.md) too.

| Stack | Tokens | Structure |
|---|---|---|
| Block theme | `theme.json`: palette, font families, sizes, spacing. Turn off default palettes the client should not use | Templates, parts and patterns. Set the editor to match the front end |
| Classic theme | CSS custom properties in one file | Template parts. Child theme if the parent is not ours |
| WooCommerce | The theme's tokens, covering both `.button` and `.wc-block-components-*` | Hooks and CSS first, template overrides last |
| Laravel | Tailwind `@theme`, or the config file on version 3 | Blade components with `@props` |
| React | Tailwind theme or CSS variables | The component library already there |

- Register fonts through `theme.json` or self-host them. Do not hotlink Google Fonts on client sites where privacy rules apply.
- WordPress clients will edit this. Test with a headline twice as long, no image, and three items where you designed for four.
- Watch specificity. `.section` and `.cta` rules that fight over margins are the usual bug, and theme plus plugin CSS makes it worse.
- Do not animate the largest element above the fold in from nothing. It delays Largest Contentful Paint.

**Quality floor, no announcement needed:** works at 360px, visible keyboard focus, reduced motion respected, real `alt` text, lines under 80 characters, images sized so nothing jumps.

## 6. Write the words

Copy is part of the design. Placeholder text makes a good layout look generic.

- Name things the way customers do. "Order updates", not "notification preferences".
- Buttons say what happens: "Save changes", "Add to cart". The same action keeps the same name all the way through.
- Specific beats clever. Never invent reviews, numbers, awards or guarantees. Mark what the client must supply: `[CLIENT: years in business]`.
- Errors say what went wrong and how to fix it. Empty states say what to do next.
- Sentence case, active voice, no filler.

## 7. Look at it

Take screenshots at phone and desktop widths and look at them before calling it done. Check: is the idea visible in three seconds? Does anything on the never list show up? Does one thing need to go?

Report in a few lines: the idea, the choices that carry it, what you could not check, and what the client must supply.
