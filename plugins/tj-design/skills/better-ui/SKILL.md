---
name: better-ui
description: "Polishes surfaces, icons and motion with exact values: radius, optical alignment, shadows, image outlines, icon states and transitions. Use when a UI works but looks slightly off, for a final polish pass, or to walk a whole store from category to checkout. WordPress, WooCommerce, Blade, Livewire or React templates."
argument-hint: "[file, component or page] | store"
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "better-ui by Jakub Krehel (MIT), modified by Tyler Johnson"
---

# UI polish

The last 10%. Use it once the interaction works. A polish finding never outranks a broken control.

## Before you touch anything

1. **Detect the stack and where styles live.** Look for `theme.json`, a Tailwind config or `@theme`, SCSS partials, or one large `style.css`.
2. **Find the project's tokens** and use them. Match its density and motion.
3. **Only edit files the project owns.** In WordPress that means the child or custom theme and custom plugins. To restyle WooCommerce or another plugin, override from the theme.
4. **A consistent choice is not a bug.** A site with square corners and no shadows is a style. The same detail done two ways on one site is a finding.

## Tyler's defaults

With no brand direction, lean bold and graphic: hard edges or one confident radius, solid color, real contrast. Shadows do a job or they go.

Never, unless the brief asks: gradient fills as decoration, gradient text, glass, glow. On wp-admin, dashboards, cart and checkout, stay quiet and conventional.

## What you fix and what you ask about

| Severity | Do |
|---|---|
| **Low, Medium** | Fix it now. List it afterward |
| **High** | Do not touch it. Explain it and ask |

Severities are defined under [Reporting](#reporting). High ones change how something behaves, so they need a yes. Also ask first when a fix would:

- change a shared token or component used outside the pages you were given
- add a template override or a dependency
- change the look on purpose instead of making it consistent

Asked only to review? Then change nothing and report everything.

## Store mode

For `store`, read [store-pass.md](store-pass.md) and walk category, product, cart and checkout in that order. The same fix rules apply, and cart and checkout are stricter.

## Surfaces

Recipes: [surfaces.md](surfaces.md)

- **Nested radius.** Outer radius = inner radius + padding + border. Past `24px` of padding, treat them as separate surfaces.
- **Optical alignment.** Give a button `2px` less padding on its icon side. Shift a play triangle toward its point. These are starting points, so judge by eye.
- **Shadows lift, borders separate.** If a border exists only to fake depth, use a layered transparent shadow. Keep borders on dividers, table cells, selected states and form inputs. An input's edge needs 3:1 contrast with its background.
- **Keep a transparent border under a shadow ring.** `border: 1px solid transparent`. Forced-colors mode removes every shadow.
- **Outline photos in pure black or white.** `1px`, inset `1px`, at 10% opacity. A tinted outline shows as a colored fringe. Skip logos and cutouts. On white product photos, it defines the edge without a card around it.
- **Contain scroll in overlays.** `overscroll-behavior: contain` on drawers, dialogs and menus.

## Motion

Values: the shared [motion scale](../animate/MOTION.md). Recipes: [animations.md](animations.md), [enter-exit.md](enter-exit.md), [performance.md](performance.md). To build something new, use the `animate` skill.

- **Press scales to `0.97` over `160ms`.** Never on a disabled button.
- **Transitions for state, keyframes for things that run once.** Keyframes cannot reverse.
- **Seen constantly means no animation.** Row hovers, tabs and typing get an instant change, or 100–150ms on color or opacity.
- **Enter in 300ms, leave in 150ms.** 60ms stagger on rare entrances only.
- **Skip the first render.** A default state should not animate in on load.
- **Name the properties.** Never `transition: all`.
- **`will-change` only after you see a stutter,** and name the property.
- **Hover styles sit behind `@media (hover: hover)`.** Tailwind 4 does this for you, Tailwind 3 does not.
- **Movement, scale and blur need `prefers-reduced-motion: no-preference`.** Fade instead when it is set.
- **Motion is never the only signal.** Every state change also leaves a color, icon or label.
- **Turn transitions off during a theme switch,** or every color smears at once.

## Icons

Recipes: [icons.md](icons.md), [icon-transitions.md](icon-transitions.md)

- **Stroke matches the text beside it:** `1.5px` at weight 400, `2px` at 500–600, `2.5px` at 700.
- **One library per surface.** WordPress sites collect them: the theme's, the builder's, Dashicons, Font Awesome. Pick one.
- **`currentColor`, always.** State comes from CSS, not from a second file.
- **Outline is default, filled is active.**
- **Cross-fade only rare swaps,** such as copy to copied. Tabs swap instantly.
- **Mirror only directional icons** in right-to-left layouts.

## What to search for

| Look for | Fix |
|---|---|
| Padded parent and child with the same `rounded-*` or `border-radius` | Add the padding to the outer radius |
| `box-shadow: 0 0 0 1px` with no `border` | Add `border: 1px solid transparent` |
| `outline-slate-*`, `outline-zinc-*` or a hex outline on `img` | `outline-black/10`, and `outline-white/10` in dark |
| `transition-all`, `transition: all` | Name the properties |
| `animation:` on `:hover`, `.open` or a toggled class | A transition |
| `scale(0.9)` or `active:scale-95` on press | `0.97` |
| `:active` scale that also hits `:disabled` | `enabled:active:` or `:not(:disabled):active` |
| `opacity: 0` in a base rule that only JS or an animation undoes | Put the hidden state in the `from` keyframe |
| Movement with no reduced-motion guard | Guard it and fade |
| `will-change: all` | Name it or delete it |
| `fill="#..."` inside an icon SVG | `currentColor` |
| `:hover` outside a hover query | Wrap it |
| Scrolling drawer or dialog with no `overscroll-behavior` | `contain` |
| `outline: none` with no `:focus-visible` style | Put a visible focus style back |

**Stack-specific**

| Stack | Look for | Fix |
|---|---|---|
| WordPress | `!important` stacks, hex values repeated outside `theme.json` | One preset, referenced as `var(--wp--preset--color--*)` |
| WordPress | Inline `style=""` in block markup repeated across posts | A block style or a preset |
| WordPress | jQuery `.animate()`, `.fadeIn()`, `.slideToggle()` | A class and a CSS transition |
| WooCommerce | Add to cart, Proceed to checkout and Place order styled three ways | One primary button style covering `.button.alt` and `.wc-block-components-button` |
| WooCommerce | Product card heights or image ratios that differ in a grid | Fixed `aspect-ratio`, and the price and button aligned to the bottom |
| WooCommerce | Sale badge, stock text and notices still in plugin default colors | Map them to the theme's tokens |
| Blade | The same button classes pasted across views | One `<x-button>` component |
| Livewire | `wire:loading` that changes the button's size | Hold the width and swap the content |
| React | Arbitrary values such as `rounded-[13px]` beside tokens | The token |

## Reporting

| Severity | Means |
|---|---|
| **High** | It breaks use: a toggle that cannot reverse, hover stuck on touch, motion that ignores reduced motion, or a state shown by motion alone |
| **Medium** | A visible inconsistency |
| **Low** | Isolated polish |

One row per cause, listing every place it appears, worst first. Two tables with the same columns: **Changed** and **Needs your yes**. Leave out an empty one.

| Severity | Location | Before | After | Why |
|---|---|---|---|---|

`Location` is `path/to/file:line`.

First line is the verdict: **Block** if any High remains, otherwise **Ship**. Last line is **Not verified**: the states, sizes and browsers you did not check. If anything is High, end by asking which of those to fix. If nothing needs work, say so and stop.
