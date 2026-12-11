---
name: perf-pass
description: 'Find and fix front-end performance problems that users feel: slow first paint, layout shift, sluggish interactions and janky animation. Use when a page "feels slow", before launch, when Lighthouse or Core Web Vitals are poor, or when adding images, fonts, charts or heavy components.'
---

# Performance pass

Optimize what people feel, in this order: how fast the main content appears (LCP), whether it jumps (CLS), and how fast it answers a tap (INP). Targets: LCP under 2.5s, CLS under 0.1, INP under 200ms, on a mid-range phone.

## Measure first

If you can run the app, measure before and after (Lighthouse, the browser's Performance panel, or `web-vitals` in the console). If you can't, say the fixes are from reading the code and list what to measure.

## Largest contentful paint

- The hero image or heading must not wait on JavaScript. Server-render it.
- The LCP image: right size for the slot (`srcset`/`sizes`), modern format (AVIF/WebP), `fetchpriority="high"`, never `loading="lazy"`.
- Fonts: preload the one or two files used above the fold, `font-display: swap`, subset where possible.
- Nothing render-blocking that isn't needed for the first screen.

## Layout shift

- Every image, video, iframe and embed has `width`/`height` or `aspect-ratio`.
- Skeletons match the final size. Banners and cookie bars reserve their space or overlay.
- Web fonts: use a fallback with matched metrics (`size-adjust`) so text doesn't jump.

## Interaction

- Split long tasks over 50ms. Defer non-urgent work (`requestIdleCallback`, `startTransition` in React).
- Lazy-load below-the-fold and rarely used heavy parts: charts, editors, maps, 3D, syntax highlighters.
- React: stop re-rendering big trees on every keystroke (move state down, memoise expensive children, virtualize long lists).

## Animation

- Animate only `transform` and `opacity`. Pause canvas/WebGL loops when off screen (`IntersectionObserver`) and when the tab is hidden.
- `will-change` only on elements that are about to animate, removed afterwards.

## Bundle

- Check what ships: remove unused dependencies, import only the parts used (`lodash-es/debounce`, not `lodash`), and don't ship a second date or chart library.

## Report

A ranked list: the problem, where (`file:line`), the fix, and the expected effect on LCP/CLS/INP. Fix the top items, then measure again.
