# Motion scale

The one source for motion values in this plugin. `animate` and `better-ui` both use it. If the project already has motion tokens, use those and do not add a second set.

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* enter, exit, press */
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* moving or morphing on screen */
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* drawers and sheets */

  --motion-press: 160ms;
  --motion-tooltip: 125ms;
  --motion-popover: 200ms;
  --motion-modal: 250ms;
  --motion-enter: 300ms;
  --motion-exit: 150ms;
  --motion-drawer: 400ms;
  --motion-stagger: 60ms;
}
```

| Value | Setting |
|---|---|
| Press scale | `0.97` |
| Popover and modal start scale | `0.95` and `0.96` |
| Enter distance | `12px` with `4px` blur |
| Exit distance | `8px`, no larger |
| Stagger | `60ms` between groups, 4 groups at most. `40ms` between words in a short headline |
| High-frequency hover | `100ms` on color or opacity only |
| Spring | `{ type: "spring", duration: 0.3, bounce: 0 }` for UI. `duration: 0.5, bounce: 0.2` for drag and play only |

Exits are always faster than enters. UI stays at or under 300ms, with drawers the one exception. Marketing pages can run longer.

**Where the tokens live**

| Project | Put them in |
|---|---|
| Block theme | `theme.json` under `settings.custom.motion`, which WordPress prints as `--wp--custom--motion--*`, or the theme's main stylesheet |
| Classic theme or plugin | `:root` in the main stylesheet. Prefix the names in a plugin |
| Tailwind 4 (Laravel, React) | `@theme` in the CSS entry file. `--ease-*` tokens become `ease-*` utilities |
| Tailwind 3 | `transitionTimingFunction` and `transitionDuration` in `tailwind.config.js` |

**`x`, `y` and `scale` props in Motion.** Fine for occasional animation. When the main thread is busy, such as during page load or a large list render, animate the full `transform` string instead, because the shorthand props are not hardware accelerated.
