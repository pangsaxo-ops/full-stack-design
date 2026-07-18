---
name: web-performance-optimization
description: Core Web Vitals and the specific causes behind each — LCP, INP, CLS — plus bundle reduction, font and image loading, and enforcing budgets. Use when a site is slow, when Web Vitals fail, or when setting performance budgets in CI.
---

# Web performance

Measure before optimizing. Performance intuition is unreliable, and the bottleneck is rarely where it feels like it is — most "let's optimize React re-renders" efforts should have been "let's ship 800KB less JavaScript".

**Field data over lab data.** Lighthouse on a developer laptop measures a fast machine on fast wifi. Real users are on mid-range Android over cellular. Use Chrome UX Report (CrUX) or RUM for the truth; use Lighthouse for diagnosing *why*.

## The three metrics

| Metric | Measures | Good |
|---|---|---|
| **LCP** | Largest Contentful Paint — when main content appears | ≤ 2.5s |
| **INP** | Interaction to Next Paint — responsiveness to input | ≤ 200ms |
| **CLS** | Cumulative Layout Shift — visual stability | ≤ 0.1 |

Thresholds are assessed at the **75th percentile** of real users. A good median with a bad p75 fails, which is why lab testing on fast hardware misleads.

## LCP

The LCP element is almost always a hero image or a large heading. Find it in DevTools (Performance panel marks it) rather than guessing.

LCP breaks into four parts. Diagnose which dominates before acting:

1. **TTFB** — server or CDN slow. Cache, move rendering closer, fix slow queries.
2. **Resource load delay** — the browser didn't *know* about the resource early. Usually the largest and most fixable share.
3. **Resource load time** — the asset is too big.
4. **Render delay** — render-blocking CSS/JS, or a font swap.

Highest-leverage fixes:

```html
<!-- Discoverable immediately, not after CSS parses -->
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high">
<img src="/hero.webp" fetchpriority="high" width="1200" height="600" alt="…">
```

- **Never `loading="lazy"` on the LCP image.** It delays exactly the thing being measured. This is a frequent self-inflicted regression from applying lazy loading uniformly.
- **A CSS `background-image` hero is discovered late** — the browser must download and parse CSS first. Use `<img>` for anything that could be the LCP element.
- **Server-render the LCP content.** If it requires JS to appear, LCP waits for bundle download, parse, and hydrate.

## INP

INP replaced FID and is much stricter — it measures the full interaction through to the next paint, across the whole session, not just the first input.

Main-thread blocking is the cause. Fixes:

- **Break up long tasks.** Anything over 50ms blocks input. Yield with `await scheduler.yield()` where available, or `setTimeout(0)`.
- **Mark non-urgent updates.** React's `useTransition` / `startTransition` keeps typing responsive while an expensive list re-renders.
- **Move heavy work off-thread** — Web Workers for parsing, filtering, or crunching large datasets.
- **Virtualize long lists.** Rendering 5,000 rows blocks everything; render the visible window.
- **Debounce expensive handlers**, but never the visual feedback — update the input immediately, debounce the search.

Hydration is a common INP culprit: the page looks ready and doesn't respond because the framework is still attaching handlers. Shipping less client JS is the fix — see [[frontend-framework-guide]] on the server/client boundary.

## CLS

Almost entirely preventable, and the cheapest of the three to fix.

- **Always set `width`/`height` on images and video** — gives an aspect ratio to reserve space. Also applies to CSS-sized images.
- **Reserve space for anything injected late** — ads, embeds, banners. `min-height` on the container.
- **Never insert content above existing content** after load. A cookie banner pushing the page down is a large CLS hit.
- **Fonts**: `font-display: swap` plus `size-adjust` on the fallback, so the swap doesn't reflow.
- **Animate `transform`, not layout properties** — see [[css-styling-pixel-perfect]].

## JavaScript

Usually the largest single lever, and the most often skipped because it's structural rather than a config flag.

**Measure first:**

```bash
npx source-map-explorer 'dist/**/*.js'   # what's actually in the bundle
npx bundlejs <package>                    # cost of a dependency before adding it
```

Then, in order of payoff:

1. **Remove dependencies.** Frequent wins: `moment` → `date-fns`/`Temporal`, `lodash` → native or per-method imports, a chart library used for one sparkline. Check for duplicate copies of the same package at different versions — common in monorepos.
2. **Route-based code splitting.** Nearly free with any modern framework; ship the current route only.
3. **Lazy-load below-fold and interaction-triggered components** — modals, editors, date pickers. `React.lazy` with a real fallback that reserves space (or CLS regresses).
4. **Server-render or eliminate.** The fastest JavaScript is the JavaScript not shipped.

## Fonts

Web fonts commonly cost more than any image.

```html
<link rel="preload" as="font" type="font/woff2" href="/inter.woff2" crossorigin>
```

```css
@font-face {
  font-family: 'Inter';
  src: url('/inter.woff2') format('woff2');
  font-display: swap;
  unicode-range: U+0000-00FF;   /* subset — don't ship glyphs you don't use */
}
```

- **`crossorigin` is required on font preload** even for same-origin. Without it the font downloads twice — a silent, common waste.
- **Self-host.** Third-party font CDNs add a connection and are no longer shared-cached across sites (cache partitioning removed that benefit).
- **Subset aggressively.** A full multilingual font is often 10× the size needed for a Latin-only site.
- **Variable fonts** win when three or more weights are used; below that, static files are usually smaller.

## Images

- **Modern formats**: AVIF, then WebP, then JPEG fallback via `<picture>`.
- **`srcset` + `sizes`** so devices download an appropriately sized file — see [[responsive-universal-design]].
- **`loading="lazy"` below the fold only.**
- **`decoding="async"`** to keep decode off the critical path.
- Use the framework's image component where one exists — it handles most of the above and is easy to get wrong by hand.

## Budgets in CI

Performance regresses gradually, one reasonable-seeming addition at a time. The only durable defense is an automated limit.

```yaml
- uses: treosh/lighthouse-ci-action@v11
  with:
    budgetPath: ./budget.json    # fails the build when exceeded
```

Set budgets on **bundle size per route** and **Core Web Vitals**. Make them blocking — a warning that doesn't fail the build is a warning nobody reads. See [[deployment-devops-workflow]].

## Diagnosing a slow page

1. **Get field data.** Which metric fails, at p75, for which pages and devices? Optimizing a metric that already passes is wasted effort.
2. **Reproduce with throttling** — Slow 4G, 4× CPU slowdown. Without throttling most problems are invisible.
3. **Record a Performance trace.** Identify the LCP element and the long tasks.
4. **Check the bundle** before micro-optimizing runtime code.
5. **Fix the largest contributor, then re-measure.** Changing several things at once makes it impossible to know what worked — and some "optimizations" make things worse.

## Related

- [[frontend-framework-guide]] — shipping less client JavaScript
- [[responsive-universal-design]] — responsive images, layout stability
- [[css-styling-pixel-perfect]] — compositor-safe animation
- [[deployment-devops-workflow]] — enforcing budgets and watching after deploy
