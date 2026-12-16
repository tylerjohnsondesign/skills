---
name: animate
description: "Builds an animation from scratch and writes the code: decides whether it should move at all, then the tool, properties, curve, duration, interruption and exit. Use when asked to animate something, add motion or a transition, or make a component feel alive, and to review the motion a site already has. WordPress, WooCommerce, Laravel (Blade, Livewire, Alpine) and React."
argument-hint: "[what to animate] | review [page or files]"
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
  based-on: "animate by Emil Kowalski (MIT), modified by Tyler Johnson"
---

# Animate

Turn a request for motion into code that survives a strict review. Asked to review existing motion? Go to [Review mode](#review-mode).

If invoked with no request, reply with one line: "What should move, and how often will people see it?"

Make the call. Never offer a menu of motion options. State the reason in one line, then write the code.

**Two ways to fail, and the first is worse:**

1. Animating something that should not move. Writing zero lines is sometimes the right result.
2. Animating the right thing with the wrong parts: `ease-in` on an entrance, `scale(0)`, keyframes on a toast, a dropdown that takes 400ms.

## Tyler's defaults

- **Marketing pages get one big moment.** When there is no brand direction, make it bold: a large type reveal, a hard wipe, a confident image move. One per page. Then everything else stays still or answers the user.
- **No fade-up on every section.** It is the template look.
- **Admin, dashboards, cart and checkout stay calm.** Feedback and state changes only.
- **Nothing delays money.** No animation may block or slow add to cart, payment or placing an order.
- **The brief wins** over all of these.

## Rules

1. Run the steps in order. Steps 1 and 2 decide whether there is a step 3.
2. Values come from [MOTION.md](MOTION.md). Do not invent a curve because it looks familiar.
3. Use the project's motion tokens if they exist.
4. Reduced motion and hover gating ship with the animation, not later.
5. Cheapest tool that works. Never add a library for a fade.

## 1. Should it move?

| Seen | Decision |
|---|---|
| 100+ times a day: keyboard shortcuts, command palette, admin list rows | **No animation.** Stop here |
| Tens of times a day: hovers, list navigation, quantity steppers | Nearly invisible, or nothing |
| Occasionally: modals, drawers, toasts, add to cart | Standard animation |
| Rarely or once: hero, onboarding, order confirmed | This is where delight goes |

**Anything started from the keyboard does not animate.** That is a rule, not a judgment call.

Count from the user's side. A shop manager opens the order screen 80 times a day. A shopper sees the cart drawer twice.

If it fails here, say so and offer the version without motion.

## 2. Name the purpose

Pick one or stop:

- **Feedback** – the interface heard you
- **Spatial consistency** – where it came from, where it went
- **State change** – something is now different
- **Softening a jump** – content that would otherwise teleport
- **Explanation** – how it works, on marketing or onboarding only
- **Delight** – only in the rare tier

"It looks cool" on something people see often is a reason to stop. Data someone is reading never moves for style.

## 3. Pick the tool

Stop at the first that fits.

| Need | Tool |
|---|---|
| Hover, press, color, a class or attribute toggle | **CSS transition** |
| Entry with no JS state | **CSS `@starting-style`** |
| Fixed motion that must stay smooth while the page loads | **CSS animation**, off the main thread for `transform` and `opacity` |
| JS control, no library | **WAAPI**: `element.animate()` |
| Springs, layout, exits, gestures in React | **Motion** |

Then fit it to the stack. Code for each is in [STACKS.md](STACKS.md).

| Project | Drive state with | Avoid |
|---|---|---|
| Classic WordPress theme or plugin | A class or `data-` attribute from small vanilla JS | New jQuery `.animate()` or `.slideDown()` |
| Blocks | The Interactivity API if the block already uses it, otherwise the same class toggle | Shipping React to the front end for one animation |
| Laravel with Livewire or Alpine | `x-transition` with explicit classes | A second Alpine copy. Livewire 3 includes it |
| Laravel with Inertia, or React | CSS first, Motion if it is installed or springs are needed | Adding Motion for a hover |

A toast, drawer, menu or dialog is a component first. Use what the project has, or a native `<dialog>` or `popover`. Animating a `<div>` pretending to be a dropdown polishes a broken control.

## 4. Pick the properties

- **`transform` and `opacity` only.** They skip layout and paint and run on the GPU. `width`/`height`/`margin`/`padding`/`top`/`left` trigger all three. (`clip-path` is the sanctioned fourth — see RECIPES.md. `height` is tolerated only for accordions, where there's no transform equivalent.)
- **Never `scale(0)`.** Start from `scale(0.9–0.97)` + `opacity: 0`. Nothing in the real world appears from nothing.
- **`transform-origin` at the trigger** for popovers, dropdowns, menus, tooltips — `var(--transform-origin)` in Base UI, a plain `top right` or similar in PHP and Blade templates. **Modals are exempt**; they're not anchored to a trigger, so they stay centered.
- **Percentages in `translate()`** are relative to the element's own size — `translateY(100%)` moves by its own height whatever the content. Prefer over hardcoded pixels.
- **In Motion, use the full transform string.** `x`/`y`/`scale` shorthands are not hardware-accelerated and drop frames under load:

```jsx
<motion.div animate={{ x: 100 }} />                          // drops frames under load
<motion.div animate={{ transform: "translateX(100px)" }} />  // hardware accelerated
```

- **Never drive a child's transform from a CSS variable on the parent** — it recalculates styles for every child. Set `transform` on the element directly.

## 5. Pick the curve and duration

| Situation | Curve |
|---|---|
| Entering or leaving | `--ease-out` |
| Moving or morphing on screen | `--ease-in-out` |
| Hover or color | `ease` |
| Constant motion: marquee, progress | `linear` |
| Not sure | `--ease-out` |

**Never `ease-in` on UI.** It starts slowly at the exact moment someone is watching, so it feels late.

Durations are in [MOTION.md](MOTION.md). Stay at or under 300ms for UI. A 180ms dropdown feels more responsive than a 400ms one.

**Use a spring** when the motion is a drag, an interruptible gesture or decorative mouse tracking. Keep bounce at 0 for UI, and 0.1–0.3 for drag and play.

## 6. Interruption and exit

- **Transitions, not keyframes, for anything people can trigger twice quickly.** Transitions retarget from where they are. Keyframes restart.
- **Springs for gestures.** They carry velocity through an interruption.
- **Leave the way it came in,** faster and over a shorter distance.
- **Slow where the user is deciding, fast where the system answers.** Hold to confirm fills over 2s and releases in 200ms.

## 7. Reduced motion and pointers

Every time:

```css
@media (prefers-reduced-motion: no-preference) {
  .panel { transition-property: opacity, transform; }
}

@media (hover: hover) and (pointer: fine) {
  .card:hover { transform: translateY(-2px); } /* touch fires a false hover on tap */
}
```

Reduced motion means gentler, not zero. Keep opacity and color. Drop movement, scale and blur. In Motion, use `useReducedMotion()` or `<MotionConfig reducedMotion="user">`.

## Recipes

[RECIPES.md](RECIPES.md) has button press, dropdown, tooltip, modal, drawer, toast, accordion, stagger, hold to confirm, tabs, scroll reveal and drag to dismiss. [STACKS.md](STACKS.md) has WordPress, WooCommerce, Alpine and Livewire. If the request matches one, start there.

## Review mode

For `review`, or any question about motion that already exists. It changes nothing.

1. **Find it all.** Search for `transition`, `animation`, `@keyframes`, `animate(`, `.fadeIn`, `.slideToggle`, `x-transition`, `<motion.`, and libraries such as GSAP or AOS. Include motion added by the theme, page builder and plugins. Look at the running page if you can.
2. **Judge each one** against steps 1 to 7 and the Never ship table. How often is it seen? What is it for?
3. **Give every one a verdict.** No "consider".

| Verdict | Means |
|---|---|
| **Cut** | Fails step 1 or 2, slows down buying, or repeats on every section |
| **Fix** | Earns its place, built wrong. Give the exact new value |
| **Keep** | Leave it alone |

| Motion | Where | Seen | Verdict | Change |
|---|---|---|---|---|

Cuts first, then fixes, then one line listing what to keep. `Where` is `path/to/file:line`. Open with the count: "14 found. Cut 8, fix 4, keep 2." If motion comes from a plugin, name its setting or the theme override, never the plugin's own file. End by asking which changes to make.

## Never ship

| Never | Instead |
|---|---|
| `transition: all` | Name the properties |
| `scale(0)` entrance | `scale(0.95)` with `opacity: 0` |
| `ease-in` on UI | `--ease-out` |
| Motion on a keyboard shortcut or a 100-a-day action | Nothing |
| UI over 300ms with no reason | 125–250ms |
| `transform-origin: center` on a popover with a trigger | The trigger's side. Modals stay centered |
| Keyframes on toasts and toggles | Transitions |
| Animating `width`, `margin`, `top`, `left` | `transform` and `opacity` |
| Hover motion with no pointer query | `@media (hover: hover) and (pointer: fine)` |
| No reduced-motion version | A gentler one |
| Content hidden until JS runs | Visible by default. JS adds the hidden state |
| Everything entering at once | 60ms stagger, 4 groups at most |

The "hidden until JS" row matters most on WordPress. Optimization plugins delay or defer scripts, and a hero stuck at `opacity: 0` is a blank page.

## Output

Write the code. Then a few lines at most:

- **Gate:** how often it is seen and the purpose. Name anything you refused, and why.
- **Parts:** tool, properties, curve, duration.
- **Check by feel:** what code cannot tell you. Say to slow it down in the DevTools Animations panel, or try it on a real phone.

When the honest answer is "this should not move", say that and stop.
