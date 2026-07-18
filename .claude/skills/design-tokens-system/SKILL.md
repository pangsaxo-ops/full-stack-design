---
name: design-tokens-system
description: Design token architecture — three-layer naming, theming and dark mode, and the rules for when a new token is justified. Use when defining a token set, adding a token, reviewing hardcoded values in CSS, or wiring tokens to Tailwind/shadcn.
---

# Design tokens

A token is a **named decision**, not a named value. `--color-blue-500` names a value and is worth almost nothing. `--color-action-primary` names a decision — "this is what the user clicks" — and survives a rebrand.

The test for whether a token is pulling its weight: *if the brand changed tomorrow, would this token's value change while its name stayed correct?* If yes, it's a good token.

## The three layers

Every mature token system has these. Skipping the middle layer is the single most common failure.

```css
/* 1. PRIMITIVE — raw values. No meaning. Never used in components. */
--blue-500: #3b82f6;
--gray-900: #111827;
--space-4:  1rem;

/* 2. SEMANTIC — the decision. This is what components reference. */
--color-action-primary:   var(--blue-500);
--color-text-body:        var(--gray-900);
--space-inline-comfy:     var(--space-4);

/* 3. COMPONENT — only when a component genuinely diverges. */
--button-padding-inline:  var(--space-inline-comfy);
```

**Components reference layer 2 only.** A component that reaches for `var(--blue-500)` has hardcoded a brand decision into itself and will break during theming.

Layer 3 is optional and often skipped — add it only when a component needs to diverge from the semantic default, not preemptively for every component. A `--button-*` token for every CSS property is a rename of CSS, not a system.

### Why the middle layer is non-negotiable

Without it, dark mode requires editing every component. With it, dark mode is a remap of ~20 semantic tokens and zero component changes. That's the entire return on the system.

## Naming

Use a consistent slot order and never deviate:

```
--<category>-<role>-<variant>-<state>
     |         |        |         |
   color     action  primary    hover
```

```css
--color-action-primary;
--color-action-primary-hover;
--color-action-danger;
--color-surface-raised;
--color-border-subtle;
```

Rules that matter:

- **Name the role, not the appearance.** `--color-text-subtle`, not `--color-text-gray`. The gray one becomes a lie the moment someone themes it.
- **No numeric scales at the semantic layer.** `--color-action-1` tells a developer nothing about when to use it. Numbers belong in layer 1.
- **Encode state as a suffix**, not a separate token family: `-hover`, `-active`, `-disabled`.
- **Be boringly consistent.** `--space-inline-*` / `--space-block-*` (matching CSS logical properties) beats `--padding-x` / `--margin-top`, because it maps to how the values are actually consumed and it survives RTL.

## Theming

Theme by **overriding semantic tokens under a selector**. Primitives never change; only the mapping does.

```css
:root {
  --color-surface-base:   var(--white);
  --color-surface-raised: var(--gray-50);
  --color-text-body:      var(--gray-900);
  --color-border-subtle:  var(--gray-200);
}

:root[data-theme="dark"] {
  --color-surface-base:   var(--gray-950);
  --color-surface-raised: var(--gray-900);   /* raised = lighter in dark */
  --color-text-body:      var(--gray-50);
  --color-border-subtle:  var(--gray-800);
}
```

Note `--color-surface-raised` inverts direction: in light mode elevation reads as a *darker shadow*, in dark mode as a *lighter surface*. This is exactly why the semantic layer exists — the component says "raised" and stays correct in both.

### Dark mode is not an inversion

What breaks when you naively flip the scale:

- **Pure black and pure white both fail.** `#000` text on `#fff` at full contrast causes halation for many readers. Use `--gray-950` / `--gray-50` as the practical extremes.
- **Saturated colors vibrate on dark backgrounds.** A brand blue that reads well on white is usually too saturated against near-black; desaturate and lighten it for the dark map.
- **Shadows stop working.** Dark surfaces don't show shadows. Convey elevation with lighter surface values instead, or elevation reads as nothing.
- **Contrast must be re-verified, not assumed.** A passing pair in light mode tells you nothing about its inverse. Check both maps.

### Respecting the OS, with an override

```css
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) { /* dark values */ }
}
```

The `:not()` matters — without it, an explicit user toggle to light mode loses to the OS preference. An explicit choice must win over the system signal, in both directions.

## When a new token is justified

Adding tokens is cheap, and that is the danger. A system with 400 tokens is not more capable than one with 60 — it's harder to use, so people bypass it.

Add a token when:
- The value expresses a **decision that recurs** in three or more places
- A **theme would need to change it**
- It has a **name a designer would recognize** without being shown the value

Do **not** add a token for:
- A one-off value in a single component — just write the value
- Every step of a scale you might need someday
- A layout value specific to one screen (`--dashboard-sidebar-width` is a component concern)

Prefer **removing** an unused token over keeping it "for completeness". Unused tokens are how a system loses trust.

## Tailwind / shadcn wiring

shadcn's convention is CSS variables holding raw channel values, so Tailwind can apply opacity modifiers:

```css
:root {
  --background: 0 0% 100%;      /* channels only — no hsl() wrapper */
  --foreground: 240 10% 3.9%;
}
```

```js
// tailwind.config.js
colors: {
  background: 'hsl(var(--background) / <alpha-value>)',
}
```

The `<alpha-value>` placeholder is what makes `bg-background/50` work. Wrapping the variable in `hsl()` in the CSS instead breaks opacity modifiers entirely — a common and confusing bug.

When adopting shadcn into an existing token system, map its names onto yours rather than running two parallel vocabularies:

```css
--background: var(--color-surface-base);
--primary:    var(--color-action-primary);
```

## Auditing an existing codebase

When reviewing or migrating tokens, look for these in order:

1. **Hardcoded values in components** — `grep -rE '#[0-9a-fA-F]{3,8}|rgba?\(' src/`. Each hit is a theming bug waiting to happen.
2. **Primitives used directly** — components referencing layer 1. Same problem, subtler.
3. **Near-duplicate values** — `#3b82f6` and `#3b83f7` in one codebase means someone eyedropped instead of using the token.
4. **Tokens with no consumers** — dead weight; propose deletion.
5. **Semantic names that describe appearance** — `--color-text-gray` is a rename waiting to happen.

Report findings with counts and file locations **before** proposing a migration. A migration plan without a measured baseline is guesswork.

## Common failures

| Symptom | Cause |
|---|---|
| Dark mode requires touching every component | No semantic layer |
| Nobody uses the tokens | Too many, or names don't match how designers talk |
| `bg-primary/50` renders opaque | Variable wrapped in `hsl()` in CSS instead of in config |
| Two blues that are almost the same | No token for that role, so people improvised |
| Token names get renamed every quarter | Names describe appearance, not role |

## Related

- [[design-fundamentals]] — the color and type decisions the tokens encode
- [[responsive-universal-design]] — fluid scales and why they resist tokenizing
- [[web-accessibility-ally]] — contrast verification for both theme maps
