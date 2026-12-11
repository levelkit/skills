---
name: responsive-pass
description: Check a screen at phone, tablet and desktop widths and fix overflow, cramped layouts and touch problems. Use after building any page or component, when asked to "make it mobile friendly" or "fix mobile", and before shipping.
---

# Responsive pass

Most layout bugs only appear at one width. Check the real widths people use and fix the layout, not the symptom.

## Widths

Check at **390px** (phone), **768px** (tablet), **1024px** (small laptop) and **1440px** (desktop). If you can run the app, load each width and look; also check `document.documentElement.scrollWidth` equals the viewport width.

## Rules

- **No horizontal page scroll** at any width. Find the element that overflows (usually a long word, a fixed width, a table or a flex child without `min-width: 0`) and fix it there.
- **Tables:** on narrow screens, either stack each row into a labeled block or put the table in its own horizontal scroller with a visible edge. Never let a table widen the page.
- **Grids:** use `minmax(0, 1fr)` columns and reduce the column count at breakpoints; don't shrink cards below their content.
- **Type:** headlines scale down with `clamp()`; body text stays at least 16px on phones (also stops iOS zooming into inputs).
- **Touch:** tap targets at least 44×44px on phones with space between them. Hover-only actions need a visible alternative on touch.
- **Navigation:** the menu collapses to a button before links start wrapping or overlapping.
- **Fixed and sticky elements** don't cover content or the on-screen keyboard; account for `env(safe-area-inset-*)`.
- **Images and embeds** keep their aspect ratio and never exceed their container.

## Report

Per width: what broke and the fix (`file:line`). Then re-check every width, since a fix at one width often breaks another.
