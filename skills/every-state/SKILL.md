---
name: every-state
description: Give every data-driven screen its empty, loading, error and edge-case states, and test it with realistic worst-case data. Use when building or reviewing lists, tables, dashboards, cards, forms or anything that renders fetched or user data, and before calling a screen done.
---

# Every state

Screens are designed with perfect sample data and break on the first real account. A screen isn't done until it handles the states real data produces.

## The states

For each component that renders data, check and implement:

1. **Loading:** a skeleton with the same layout and size as the loaded content, so nothing jumps when data arrives. No spinner for content that has a known shape.
2. **Empty:** say what will appear here and give the one action that fills it ("No invoices yet. Create invoice"). Never a blank area.
3. **Error:** say what failed in plain words and offer a retry. Keep the rest of the page working.
4. **Partial:** some items failed or are missing fields: show what you have, mark what's missing with an em dash, don't hide the row.
5. **One item and many items:** one item shouldn't look broken; a thousand shouldn't freeze the page (paginate or virtualize past ~200 rows).

## Worst-case data

Render the screen with:

- a 60-character name with no spaces, and a name in Arabic, Japanese and with emoji
- a 0, a negative number, a 12-digit number and a missing value
- a long email address and a long URL
- a date far in the past and today

Then fix what breaks: truncate with an ellipsis and a full-text tooltip, wrap where wrapping is right (`overflow-wrap: anywhere` for URLs), use `min-width: 0` on flex and grid children, format numbers with the locale and tabular figures.

## Report

A short table: component, state, `ok` / `fixed` / `missing`. Don't stop at the first screen; cover every list, table and stat on the page.
