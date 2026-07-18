---
name: design-systems-architecture
description: Structuring a design system that survives contact with real teams — layering, what belongs in the system vs the product, versioning, and adoption. Use when starting a design system, deciding whether something belongs in it, or diagnosing why an existing one is being bypassed.
---

# Design systems architecture

Design systems fail for organizational reasons far more often than technical ones. The common ending isn't a bad API — it's a system nobody uses because shipping around it was faster than shipping through it.

So the governing question for every decision: **does this make the correct path the fastest path?** If using the system costs more than forking it, developers fork it, and no amount of documentation reverses that.

## Layers

```
Tokens        → decisions        (see [[design-tokens-system]])
Primitives    → unopinionated building blocks   (Box, Stack, Text)
Components    → solved interactions             (Button, Select, Dialog)
Patterns      → compositions                    (empty state, data table, form)
Templates     → whole page shapes
```

Each layer may only depend **downward**. A Button reaching into a page template is the inversion that makes systems unmaintainable — it means the system now depends on the product.

Layers are not equally valuable. Most of the return comes from **tokens and components**. Patterns and templates are worth building only after real duplication shows up across products — building them speculatively is the most common way to waste a system team's first year.

## What belongs in the system

The hardest ongoing question. A workable test — it belongs in the system when:

1. **It appears in three or more places** across at least two products or teams. Two occurrences is a coincidence; three is a pattern.
2. **Its behavior should be identical everywhere.** If teams legitimately need it to differ, it's a product concern.
3. **Getting it wrong is expensive.** Focus management, keyboard handling, and contrast are worth centralizing precisely because each team re-implementing them will get them wrong differently.

It does **not** belong when:

- It encodes a business rule (`<CheckoutButton>` knows about checkout — the system shouldn't)
- One team wants it and no one else has asked
- It's a layout specific to one screen

**Rule of three.** Wait for the third occurrence before promoting something. Abstracting from two examples produces an API shaped by coincidence, and the third use case then arrives and breaks it. The cost of duplicating twice is far lower than the cost of a wrong abstraction that ten teams depend on.

## The escape hatch problem

Every system will fail to anticipate a legitimate need. What happens then determines whether the system survives.

- **No escape hatch** → the team forks the component, and you now have two Buttons diverging forever.
- **Unrestricted escape hatch** (arbitrary `className`/`style` on everything) → the system provides no guarantees; it's a suggestion.

The workable middle:

```tsx
// Allow style extension at the boundary, not into internals
<Button className="w-full">Save</Button>          // ok — layout is the caller's concern
<Button internalLabelClassName="…">Save</Button>  // not ok — leaks internals
```

Let callers control **layout and placement** (width, margin, grid position) — those are genuinely the caller's business. Keep **appearance and behavior** (color, padding, focus handling, ARIA) in the system, since that's the consistency you're selling.

When a team needs an escape hatch, treat it as a bug report about the system. Track it; three teams needing the same hatch means the API is wrong.

## Versioning

Use semver, and be strict about what's breaking — the system's credibility depends on upgrades being safe:

- **Major** — removing or renaming a prop, changing default appearance, changing DOM structure that consumers might be styling
- **Minor** — new component, new optional prop
- **Patch** — bug fix with no API change

Visual changes are underestimated. Changing a Button's default padding is **breaking** even though the types still compile — it shifts layouts in every consuming product. Type-checking is not the boundary; observable behavior is.

Deprecate before removing:

```tsx
/** @deprecated Use `variant="subtle"`. Removed in v3. */
ghost?: boolean;
```

Ship the deprecation in a minor, keep it working for at least one major, then remove. Removing in the same release as the warning gives teams no window to act.

## Documentation

Documentation is part of the product, not an artifact produced afterward. What consumers actually need, in order:

1. **When to use this, and when not to** — the most-needed and most-omitted section. "Use Dialog for decisions requiring a response; use Drawer for supplementary content" prevents more misuse than any prop table.
2. **A copy-pasteable example** that works unmodified.
3. **Props**, generated from types so they can't drift.
4. **Accessibility notes** — what the component handles, and what the consumer must still provide (e.g. "you must supply an accessible name via `aria-label` when using icon-only").

Hand-written prop tables go stale within two releases. Generate them.

## Governance

Pick a model deliberately:

- **Centralized** — one team owns everything. Consistent, high quality, becomes a bottleneck as adoption grows.
- **Federated** — contributors from product teams, core team reviews. Scales; needs real review capacity and clear standards or quality drifts.
- **Open** — anyone contributes freely. Fast, and reliably produces three subtly different Dropdowns.

Most organizations should start centralized and move to federated once the request backlog exceeds the core team's capacity. Whichever you pick, the contribution path must be **documented and genuinely open** — a "federated" system where PRs sit unreviewed for a month is centralized with extra steps and resentment.

## Measuring adoption

Track adoption, not output. "We shipped 40 components" says nothing about whether they're used.

Useful signals:

- **Component adoption rate** — share of UI built from system components vs bespoke. Measurable by scanning imports across consuming repos.
- **Hardcoded values** — count of raw hex and spacing values in product code, trending over time. See the audit procedure in [[design-tokens-system]].
- **Fork count** — how many teams copied a component out to modify it. Every fork is a design brief for the system.
- **Time-to-first-component** — how long a new developer takes to ship UI with the system. If it's over a day, the setup or docs are the bottleneck.

Vanity metrics to avoid: component count, Figma file views, Storybook page views.

## Diagnosing a system nobody uses

In order of likelihood:

1. **It's slower than not using it.** Check install friction, bundle cost, docs quality. Teams are rational.
2. **It doesn't cover what teams actually build.** Look at what they built bespoke — that list is the real backlog.
3. **It's too rigid.** Count forks. Many forks means missing escape hatches.
4. **Upgrades hurt.** If a minor bump has ever broken layouts, teams pin the version and drift away permanently.
5. **Nobody knows it exists.** Real, and the easiest to fix — but check the other four first, because "we need better evangelism" is the comfortable wrong answer to problems 1–4.

## Related

- [[design-tokens-system]] — the layer everything else builds on
- [[component-library-mastery]] — implementing and shipping the components
- [[design-to-dev-workflow]] — how designs reach the system
- [[web-accessibility-ally]] — the guarantees worth centralizing
