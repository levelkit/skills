---
name: ship-check
description: A strict pre-ship review of a page, feature or whole app that runs every Levelkit pass (on-system, states, accessibility, performance, responsive, motion) and ends with a ranked report and a Ship or Hold verdict. Use before merging a UI pull request, before a launch, or when asked "is this ready?".
---

# Ship check

A single review that answers one question: can this ship? It runs the other Levelkit skills as checklists, ranks what it finds, and says Ship or Hold. It does not change code until the report is accepted.

## Scope

Ask for, or infer, the scope: the files in the current diff, one route, or the whole app. List the screens and components in scope before starting.

## Passes

Run each pass and collect findings. Use the matching skill if installed; otherwise apply its checklist from memory:

1. **stay-on-system:** raw colors, off-scale spacing, radius, type.
2. **every-state:** missing loading, empty and error states; worst-case data breaking layout.
3. **a11y-pass:** contrast, keyboard, focus, names, semantics.
4. **perf-pass:** LCP image, layout shift, heavy bundles, long tasks.
5. **responsive-pass:** overflow and touch at 390, 768 and 1440px.
6. **motion-feel:** slow or wrong easing, `transition: all`, hover on touch, reduced motion.

## Rank

- **High:** blocks a user, breaks a layout, fails WCAG AA, or ships a visible bug.
- **Medium:** inconsistent with the system or noticeably slow.
- **Low:** polish.

## Report

```
Ship check · <scope> · <n> screens, <n> components

HIGH
- file:line  what's wrong  →  the exact fix
MEDIUM
- ...
LOW
- ...

Verdict: HOLD (2 high) | SHIP
```

Any High finding means **Hold**. Be specific: every finding has a location and an exact fix, so a person or a cheaper model can apply it without re-reading the code. Then ask whether to apply the fixes.
