---
name: a11y-pass
description: Run an accessibility pass on UI code and fix what fails. Use when finishing a screen or component, when asked about accessibility, WCAG, contrast, keyboard or screen readers, and before shipping forms, dialogs, menus or custom controls.
---

# Accessibility pass

Check the screen the way a keyboard user, a screen reader user and someone on a dim screen would meet it. Fix failures in code; don't just list them.

## Check

1. **Contrast, in every theme:** body text at least 4.5:1, large text and UI parts (borders of inputs, icons that carry meaning, focus rings) at least 3:1. Check muted and placeholder text too; they fail most often.
2. **Keyboard:** every action reachable with Tab, in a sensible order. Enter and Space activate buttons. Escape closes overlays and returns focus to the trigger. Arrow keys move inside menus, tabs, radio groups and listboxes.
3. **Focus visible:** a clear focus ring on every focusable element (`:focus-visible`), never `outline: none` without a replacement.
4. **Names:** every control has an accessible name: a `<label>`, `aria-label` on icon-only buttons, `alt` on meaningful images (`alt=""` on decorative ones).
5. **Semantics:** buttons are `<button>`, links are `<a href>`. A clickable `div` is a bug. Use headings in order, lists for lists, tables for tabular data.
6. **Custom widgets:** dialogs trap focus and have `aria-modal`; menus, tabs, comboboxes follow the WAI-ARIA patterns (roles, `aria-expanded`, `aria-selected`, `aria-controls`).
7. **Status:** errors are tied to their field (`aria-describedby`, `aria-invalid`); async results are announced with `role="status"` or `aria-live="polite"`.
8. **Targets:** touch targets at least 24×24px, 44×44px for primary actions on mobile.
9. **Motion:** honor `prefers-reduced-motion`.
10. **Zoom:** the page works at 200% zoom and 320px wide without horizontal scrolling.

## Report

For each failure: `file:line`, the rule, the fix you made. End with anything you couldn't verify from code (screen reader announcements, real contrast over images) so a person can check it.
