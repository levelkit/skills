---
name: stay-on-system
description: Keep UI code on the project's design tokens and scales. Use when writing or reviewing styles, CSS, Tailwind classes or inline styles, and when asked to "match the design system", "clean up styles" or "fix inconsistencies". Flags raw colors, off-scale spacing, radii, font sizes and shadows, and replaces them with tokens.
---

# Stay on system

A design system only works if every screen reads from the same few values. Raw values look fine on the day they're written and drift apart within a month.

## Find the system first

Read the tokens before touching any style: CSS custom properties (`:root`, `[data-theme]`), a `tokens` file, `tailwind.config` / `@theme`, or the design system's skill. Note the scales for color, space, radius, type, shadow, duration and easing.

## Rules

- **Color:** semantic tokens only (`--text`, `--muted`, `--surface`, `--line`, `--accent`…). Never a hex, `rgb()`, `oklch()` or a primitive like `--gray-700` inside a component. Primitives belong in the token file.
- **Both themes:** if the project has light and dark, a token must exist in both. Never hard-code a color that only works on one background.
- **Space:** use the spacing scale. A value between two steps is a bug, not a choice. Snap it to the nearest step.
- **Radius, border width, shadow:** from the scale. Nested radii: inner radius = outer radius − padding.
- **Type:** sizes, weights and line heights from the type scale. Numbers in tables and stats use tabular figures.
- **Motion:** durations and easings from tokens, not inline numbers.
- **Components before classes:** if a component exists for the job (button, badge, card), use it instead of styling a `div` to look like one.

## When reviewing

List each off-system value as `file:line  value  →  token`. Group by kind. Fix them all in one pass, then re-run the search for raw values (`#[0-9a-f]{3,8}`, `rgb(`, `px` outside the token file) to confirm none are left.

## When a token is missing

Don't invent one inline. Add it to the token file in both themes, name it for its role (not its color), and say in your reply that you added it.
