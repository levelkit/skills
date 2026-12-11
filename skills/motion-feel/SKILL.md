---
name: motion-feel
description: Make interface motion feel quick and intentional. Use when adding or reviewing transitions, hover and press states, enter and exit animations, toasts, menus, dialogs or loading states, and when something "feels slow", "feels janky" or "feels cheap".
---

# Motion feel

Interface motion should explain what changed and then get out of the way. Most bad motion is too slow, eases the wrong way, or animates things that should simply appear.

## Defaults

- **Duration:** 150–250ms for UI (menus, popovers, toggles, hovers). Up to 300ms for large surfaces entering (drawers, dialogs). Exits are faster than entrances.
- **Easing:** ease-out for things entering or responding to the user, e.g. `cubic-bezier(0.23, 1, 0.32, 1)`. Never `linear` for movement, never `ease-in` for something the user triggered.
- **Press:** buttons scale to `0.97` on `:active` over ~160ms. Not lower than `0.95`.
- **Origin:** popovers and menus grow from the element that opened them (`transform-origin` at the trigger), starting at `scale(0.96–0.98)` plus opacity, never from `scale(0)`.

## Rules

- Animate only `transform` and `opacity` (and `filter` sparingly). Never `width`, `height`, `top`, `left` or `margin` for movement.
- Never `transition: all`. List the properties.
- Hover effects only under `@media (hover: hover) and (pointer: fine)`, so touch devices don't get stuck hover states.
- No hover lift (`translateY`) or zoom on cards and images by default; a border or background change is enough.
- Keyboard-triggered and high-frequency actions (typing, command palette results, tab switches) get no animation, or under 100ms.
- Respect `prefers-reduced-motion: reduce`: keep opacity fades, drop movement and scale.
- Interruptible: a second click mid-animation must reverse or retarget from the current state, not jump.

## Review checklist

For each animated element, report: what animates, duration, easing, and whether it passes the rules above. Fix the failures with exact values.
