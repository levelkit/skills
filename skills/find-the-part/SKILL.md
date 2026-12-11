---
name: find-the-part
description: Before building any UI element, check whether the project or an installed design system already has it, and reuse or install that instead of writing a new one. Use when asked to add a component, screen, chart, form control or overlay, or before creating any new file under components/.
---

# Find the part

New UI code is the most expensive code in a project: it drifts from the rest, it needs its own states, and nobody reviews it as carefully as the original system. Before you write a component, look for one.

## Before writing anything

1. **Search the project.** Look in the components folder (`components/`, `src/components/`, `app/components/`) for a file whose name or exports match what you need. Read `components.json` for the configured aliases and registries.
2. **Search the registries.** If `components.json` lists registries (for example `@levelkit` or `@shadcn`), search them:
   - with the shadcn MCP server if it is connected (`search_items_in_registries`, `view_items_in_registries`), or
   - with the CLI: `npx shadcn@latest search @levelkit -q "<what you need>"`, then `npx shadcn@latest view @levelkit/<name>`.
3. **Check the installed skill of the design system.** If a design-system skill is present (for example `levelkit-datum`), it lists which component fits which job. Follow it.

## Decide

- **An exact match exists:** install or import it. Do not copy its code into a new file.
- **A close match exists:** use it and configure it through its props and variants. Only add a variant if the design system's rules allow it, and add it inside the existing component, not as a fork.
- **Several parts compose it:** build the new piece from those parts, in one small file, and name it for what it does in this product.
- **Nothing fits:** write it, using the design system's tokens and the closest existing component as the reference for structure, sizes and states. Say in your reply that it is new.

## Report

End with one line per part: `installed`, `reused`, `composed` or `new`, and the file path. If you wrote something new that a registry already had, say so and offer to replace it.

## Never

- Re-implement a date picker, combobox, dialog, menu, table or chart from scratch when the project already has one.
- Install a second UI library to get one component.
- Copy a component's source into a page file.
