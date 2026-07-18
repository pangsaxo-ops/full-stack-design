---
name: css-styling-pixel-perfect
description: CSS architecture, specificity and cascade control, layout debugging, and performant animation. Use when styles are being overridden unexpectedly, when choosing a styling approach, when a layout won't behave, or when animation is janky.
---

# CSS

Most CSS pain is one of three things: **specificity fought with more specificity**, **layout debugged by guessing**, or **animating properties that trigger layout**. Each has a mechanical fix.

## Specificity and the cascade

`!important` is almost never the answer — it wins the current fight and guarantees the next one is worse, since the only counter is another `!important`.

When a style is being overridden, find out *why* before adding weight. DevTools shows the winning rule and strikes through the losers; the answer is always visible there.

### Cascade layers

`@layer` controls precedence by **order of declaration, not selector weight** — which is the real fix for the framework-override problem:

```css
@layer reset, base, components, utilities;

@layer components {
  .card { padding: 2rem; }        /* 0,1,0 */
}
@layer utilities {
  .p-4 { padding: 1rem; }         /* 0,1,0 — but wins: later layer */
}
```

A utility in a later layer beats a component class regardless of specificity. This is how Tailwind v4 and modern frameworks stay overridable without `!important`.

Unlayered styles beat all layered styles — so a third-party stylesheet you can't modify can be tamed by wrapping your import:

```css
@import url('vendor.css') layer(vendor);
```

### `:where()` for zero specificity

```css
:where(.prose) h2 { margin-block-start: 2em; }   /* specificity 0,0,0 */
```

`:where()` contributes nothing to specificity, so anything overrides it. Ideal for defaults meant to be overridden. `:is()` is identical but *does* take the specificity of its most specific argument — a distinction that causes real confusion.

## Choosing an approach

| Approach | Use when |
|---|---|
| **Tailwind** | Product UI, team of any size. Locality of behavior; no naming burden; enforces a scale. |
| **CSS Modules** | You want plain CSS with scoping. Good for complex component styles that get unreadable as utility strings. |
| **Vanilla CSS + custom properties** | Small projects, or a design system's token layer. |
| **CSS-in-JS (runtime)** | Rarely worth it now. Runtime cost and RSC friction; prefer zero-runtime (vanilla-extract) if the API is needed. |

The choice matters less than **consistency**. Two approaches in one codebase means every developer decides per-file, and the cascade becomes unpredictable. Pick one; allow a second only with an explicit boundary (e.g. Tailwind for product, CSS Modules inside the design system).

With Tailwind, extract a component — not an `@apply` class — when a utility string repeats. `@apply` recreates the abstraction problems Tailwind exists to avoid, without the escape hatches.

## Layout debugging

Layout bugs are diagnosable, not mysterious. Work through this in order:

**1. What formatting context is this element in?** Flex and grid children behave differently from block children — `margin: auto`, percentage heights, and `align-self` all mean different things. Check the parent's `display` before anything else.

**2. Is a flex/grid child refusing to shrink?** The single most common flexbox bug:

```css
.flex-child {
  min-width: 0;      /* default is auto — refuses to shrink below content */
}
```

Flex and grid items default to `min-width: auto` / `min-height: auto`, so a long unbroken string or a wide child forces overflow no matter what `width` you set. `min-width: 0` (or `overflow: hidden`) is the fix.

**3. Is something creating a containing block?** `transform`, `filter`, `backdrop-filter`, `will-change`, `contain`, and `perspective` all make an element the containing block for its `position: fixed` descendants. This is why a fixed-position modal inside a transformed parent positions relative to that parent instead of the viewport — and it looks like a browser bug.

**4. Is a stacking context trapping z-index?** The same properties (plus `opacity < 1`, `isolation`, `position` + `z-index`) create stacking contexts. A child's `z-index: 9999` cannot escape its parent's stacking context — raising the number never helps. Raise the *parent*, or move the element out (a portal).

**5. Is it margin collapse?** Adjacent vertical margins collapse to the larger value; a parent's margin collapses with its first/last child's unless separated by padding, border, or a new formatting context. Using `gap` instead of margins avoids the entire category.

## Modern layout tools

```css
/* Center anything */
.center { display: grid; place-items: center; }

/* Sticky footer, no calc */
body { min-height: 100dvh; display: grid; grid-template-rows: auto 1fr auto; }

/* Overlap without absolute positioning */
.stack > * { grid-area: 1 / 1; }

/* Reserve space and prevent layout shift */
.media { aspect-ratio: 16 / 9; }

/* Break out of a constrained container, full-bleed */
.full-bleed { width: 100vw; margin-inline: calc(50% - 50vw); }
```

Prefer **logical properties** — `margin-inline`, `padding-block`, `inset-inline-start` — over physical ones. They cost nothing and make RTL support automatic instead of a rewrite.

## Animation

Only two properties animate without triggering layout or paint: **`transform`** and **`opacity`**. These run on the compositor.

```css
/* janky — each frame recalculates layout for the whole subtree */
.slide { transition: left 200ms; }

/* smooth — compositor only */
.slide { transition: transform 200ms; }
```

Animating `width`, `height`, `top`, `left`, `margin`, or `padding` forces layout every frame. On a complex page that's the difference between 60fps and visible stutter.

Practical guidance:

- **`will-change` is a last resort.** It promotes an element to its own layer, costing memory; leaving it on permanently is worse than not using it. Add it just before an animation, remove it after.
- **Duration: 150–300ms for UI transitions.** Under 100ms reads as instant (so why animate); over 400ms feels sluggish.
- **Ease-out for entrances, ease-in for exits.** Elements should arrive quickly and settle, leave slowly then accelerate away.
- **Animate `transform` for movement, `opacity` for presence** — combining both covers nearly every UI transition.

Always honor `prefers-reduced-motion`; see [[responsive-universal-design]] for the reset that keeps `animationend` handlers firing.

## Matching a design precisely

When implementation doesn't match the mockup, check in this order:

1. **Font rendering.** Figma and browsers rasterize differently; identical values will not look pixel-identical. Match metrics (size, line-height, weight, letter-spacing), not screenshots.
2. **Line-height units.** Figma often gives line-height in px, CSS defaults to unitless multipliers. Convert deliberately — unitless is usually right in CSS because it scales with inherited size.
3. **Box model.** Figma's auto-layout padding maps to `padding` with `box-sizing: border-box`. Without the border-box reset, every border adds to the size.
4. **Borders on the layout.** A 1px border adds 2px to width. Figma strokes can be inside, center, or outside; CSS borders are always outside the content box (`outline` and `box-shadow` don't affect layout, which is often what you want).
5. **Optical vs measured alignment.** Icons and circular shapes need optical centering — a nominally centered play triangle looks off-center. Trust the eye over the number here.

## Related

- [[design-tokens-system]] — what values these styles should reference
- [[responsive-universal-design]] — layout across viewports, container queries
- [[component-library-mastery]] — merging `className` without breaking the cascade
- [[web-performance-optimization]] — rendering cost of CSS at scale
