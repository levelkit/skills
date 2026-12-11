# Levelkit agent skills

Eight skills that keep your coding agent on your design system: reusing parts, handling every state, and checking
accessibility, speed and mobile before you ship. Free for any project, with or without a Levelkit kit.

Docs, with a demo of what each one changes: https://levelkit.co/docs/skills

## Install

All of them:

```bash
npx skills@latest add levelkit/skills
```

One of them:

```bash
npx skills@latest add levelkit/skills --skill every-state
```

## The skills

| When | Skill | What it does |
| --- | --- | --- |
| Before you build | [find-the-part](skills/find-the-part/SKILL.md) | Reuse or install the component that exists before writing a new one. |
| While you build | [stay-on-system](skills/stay-on-system/SKILL.md) | Tokens instead of raw values, so every screen reads from the same few. |
| While you build | [motion-feel](skills/motion-feel/SKILL.md) | Quick, interruptible motion with the right easing, and none where it doesn’t belong. |
| While you build | [every-state](skills/every-state/SKILL.md) | Loading, empty, error and worst-case data, before a user finds them. |
| Before you ship | [a11y-pass](skills/a11y-pass/SKILL.md) | Contrast, keyboard, focus and names, fixed in code. |
| Before you ship | [perf-pass](skills/perf-pass/SKILL.md) | Faster first paint, no layout shift, quick to respond. |
| Before you ship | [responsive-pass](skills/responsive-pass/SKILL.md) | Checked at 390, 768, 1024 and 1440, with nothing scrolling sideways. |
| The whole app | [ship-check](skills/ship-check/SKILL.md) | Every pass in one review, ranked, with a Ship or Hold verdict. |

## License

Free to use in any project, personal or commercial, under the [Levelkit license](https://levelkit.co/license).
Don’t resell or redistribute them as a kit. See [LICENSE](LICENSE).

Made by [Levelkit](https://levelkit.co).
