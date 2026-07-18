---
name: responsive-universal-design
description: Layouts that adapt without breakpoint sprawl — intrinsic layout, container queries, fluid type, touch targets, and viewport-unit traps on mobile. Use when building responsive layouts, fixing a layout that breaks at some width, or deciding where a breakpoint belongs.
---

# Responsive design

The goal is **fewer breakpoints, not more**. Every breakpoint is a width where you've promised the layout behaves — and a place it can break. Modern CSS lets most layouts adapt continuously, with breakpoints reserved for genuine structural changes.

Reach for tools in this order:

1. **Intrinsic layout** — `flex-wrap`, `auto-fit`, `minmax`, `clamp()`. Adapts continuously, zero breakpoints.
2. **Container queries** — component responds to its own space.
3. **Media queries** — only for structural change driven by the viewport itself.

## Intrinsic layout first

A responsive grid needing no breakpoints at all:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1.5rem;
}
```

Cards are at least `16rem`, as many per row as fit, growing to fill. One column on a phone, four on a desktop, correct at every width in between — including widths nobody tested.

`auto-fit` vs `auto-fill`: `auto-fit` collapses empty tracks so one item stretches full width; `auto-fill` keeps them, leaving the item at its minimum. Want a single card to fill the row? `auto-fit`.

The sidebar equivalent — flips to stacked on its own:

```css
.layout {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
}
.sidebar { flex: 1 1 18rem; }   /* wraps when it can't hold 18rem */
.main    { flex: 3 1 30rem; }
```

## Breakpoints: derive, don't inherit

Breakpoints belong where **your content breaks**, not at device widths. Chasing device sizes is a losing game — they change yearly, and 1024px isn't "iPad" to anyone but a spec sheet.

Method: widen the browser slowly from 320px. Where the layout first looks wrong, put a breakpoint there. Most interfaces need two or three.

```css
/* mobile-first: base styles are the small case, no media query */
.nav { display: grid; gap: 0.5rem; }

@media (min-width: 48em) {          /* em, not px */
  .nav { display: flex; gap: 2rem; }
}
```

**Mobile-first (`min-width`) over desktop-first**, because the small-screen case is the constrained one — getting it right first prevents shipping a desktop layout with things bolted off.

**Use `em` in media queries.** `em` respects the user's browser font-size setting; `px` ignores it, so a reader at 24px default gets a cramped desktop layout on a narrow window. (Inside the query, `rem` and `px` are fine — this is about the query condition only.)

## Container queries

A media query asks about the viewport. But a card in a sidebar and the same card in a main column have the same viewport and completely different space. That mismatch is what container queries fix — and it's what makes components genuinely reusable.

```css
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

.card { display: grid; gap: 1rem; }

@container card (min-width: 30rem) {
  .card { grid-template-columns: 8rem 1fr; }   /* image beside text */
}
```

The card now adapts to its slot, wherever you drop it. **For component libraries, prefer container queries over media queries** — a component that queries the viewport has assumed something about its placement that its consumer will eventually violate.

Two gotchas:

- `container-type: inline-size` makes the element a containment context, and **the container itself cannot be queried by its own rules** — query a child. Hence the wrapper above.
- Setting `container-type` establishes size containment on the inline axis, which can affect intrinsic sizing in unexpected ways. Apply it to a wrapper rather than a layout-critical element.

## Fluid type with `clamp()`

```css
h1 { font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3rem); }
```

Reads: never below `1.75rem`, never above `3rem`, scaling smoothly between.

The middle value **must include a `rem` term**. A pure viewport unit (`4vw`) doesn't respond to browser zoom, which breaks zoom for readers who depend on it — a WCAG 1.4.4 failure. The `rem` component keeps zoom working.

Fluid type replaces per-breakpoint font sizes entirely. Don't do both — you'll get a size that jumps at a breakpoint and slides between, which reads as a bug.

## Touch targets

**Minimum 44×44 CSS px** for anything tappable (Apple HIG; WCAG 2.2 §2.5.8 sets 24×24 as the AA floor, 44×44 as AAA — design to 44).

The visual element can be smaller than the target. Expand the hit area without changing appearance:

```css
.icon-button {
  position: relative;
  width: 24px;
  height: 24px;
}
.icon-button::after {           /* invisible 44px hit area */
  content: '';
  position: absolute;
  inset: -10px;
}
```

Also: **space adjacent targets ≥8px apart**. Two correctly-sized buttons touching each other still produce mistaps at the boundary.

## Viewport unit traps on mobile

`100vh` does not mean "the visible height" on mobile browsers — it excludes the collapsing URL bar, so a `100vh` element overflows the screen and its bottom content sits under the browser chrome. This is the single most common mobile layout bug.

Use the dynamic viewport units:

```css
.full-height {
  height: 100vh;    /* fallback for old browsers */
  height: 100dvh;   /* dynamic — tracks the visible area */
}
```

- `dvh` — tracks the chrome as it collapses/expands (usually what you want)
- `svh` — smallest viewport (chrome expanded); safe when content must never be occluded
- `lvh` — largest viewport (chrome collapsed)

For notches and home indicators, pair with `env()`:

```css
.bottom-bar { padding-bottom: max(1rem, env(safe-area-inset-bottom)); }
```

## Images

```html
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1600.jpg 1600w"
  sizes="(min-width: 48em) 50vw, 100vw"
  width="800" height="600"
  loading="lazy" decoding="async"
  alt="…">
```

- `srcset` + `sizes` lets the browser pick by viewport **and** device pixel ratio.
- **Always set `width` and `height`.** They give the browser an aspect ratio to reserve space, preventing the layout shift that tanks CLS. This holds even when CSS overrides the actual size.
- `loading="lazy"` on below-fold images only. On a hero image it *delays* LCP.

## Respecting user preferences

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Near-zero rather than `none` so `animationend` handlers still fire — killing animations outright breaks code that waits on them.

This is a **vestibular accessibility requirement**, not a nicety: parallax and large motion cause real nausea and dizziness. Also consider `prefers-contrast` and `prefers-reduced-transparency`.

## Debugging a broken layout

1. **Test at 320px.** Narrowest realistic device; most overflow bugs surface here immediately.
2. **Find the overflow culprit** — `* { outline: 1px solid red }`, or check for a fixed `width`/`min-width` that should be `max-width`.
3. **Zoom to 200%.** WCAG 1.4.4 requires usability at 200%. Reveals `px` media queries and non-`rem` clamps.
4. **Check `100vh` usage** on a real mobile browser, not a desktop emulator — emulators don't reproduce the URL-bar behavior.
5. **Test with a long string** — a 40-character unbroken word. Usually the flex `min-width: auto` default; see [[css-styling-pixel-perfect]] for the cause and fix.

## Related

- [[design-tokens-system]] — spacing scales; note fluid values often shouldn't be tokenized
- [[design-fundamentals]] — hierarchy and line length across viewports
- [[web-accessibility-ally]] — zoom, reflow, and target size as conformance requirements
