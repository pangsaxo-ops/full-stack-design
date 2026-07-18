---
name: figma-expert-workflows
description: Working with Figma files as an implementation source — reading auto layout and variables correctly, translating constraints to CSS, and the limits of generated code. Use when implementing from a Figma file, syncing variables to tokens, or reviewing a file for handoff readiness.
---

# Figma workflows

When implementing from Figma, the file is a **specification, not a source of truth about CSS**. Figma's layout model resembles flexbox but diverges in ways that produce subtly wrong implementations if translated literally.

The MCP tools (`get_design_context`, `get_metadata`, `get_screenshot`, `get_variable_defs`) give structured access. Prefer them over eyeballing screenshots — but verify what they return against the rules below.

## Auto layout → CSS

Auto layout maps to flexbox, with important exceptions:

| Figma | CSS |
|---|---|
| Vertical/horizontal layout | `flex-direction: column` / `row` |
| Gap between items | `gap` |
| Padding | `padding` (with `box-sizing: border-box`) |
| Hug contents | `width: fit-content` / default |
| Fill container | `flex: 1` |
| Fixed | explicit `width`/`height` |
| Distribute spacing | `justify-content: space-between` |

Where literal translation goes wrong:

- **Figma has no wrapping** in older auto layout, and its wrap behavior differs from `flex-wrap`. A row of items that fits at the design width may need `flex-wrap` plus a `min-width` decision that the file simply doesn't express. This is a judgment call the implementer must make — the file cannot answer it.
- **"Fill container" is not always `flex: 1`.** With multiple filling siblings, Figma distributes by a model that doesn't match `flex-grow` defaults with differing content sizes. Check the intent, then set `flex-basis` explicitly.
- **Absolute-positioned children inside auto layout** map to `position: absolute` on a `position: relative` parent — and often indicate the designer worked around a layout they couldn't express. Worth a conversation rather than literal translation.
- **Text baseline alignment** doesn't exist in Figma's model. Text that looks aligned in the design may need `align-items: baseline` in CSS.

## Constraints ≠ responsive

Figma constraints describe how a layer resizes **within its frame**. They are not breakpoints and not media queries. A file with three frames at 375/768/1440 shows three snapshots — it says nothing about what happens at 500px, which is where implementations break.

Ask explicitly what happens between the frames. If the answer isn't available, apply intrinsic layout ([[responsive-universal-design]]) so the in-between widths work by construction rather than by luck.

## Variables and tokens

Figma variables are the closest thing to real tokens, and they support modes (light/dark, density, brand) that map cleanly onto the semantic layer in [[design-tokens-system]].

Use `get_variable_defs` to extract them rather than reading hex values off layers. Then check quality before syncing:

- **Are they semantic or primitive?** A file with only `blue/500` gives you primitives, and the semantic layer still has to be invented in code. Flag this — it's the same missing-middle-layer problem, upstream.
- **Do modes cover every semantic variable?** A variable defined only in the light mode silently falls back and produces an invisible dark-mode bug.
- **Does the naming match code?** Divergent vocabularies between design and code are a permanent translation tax. Agree on one set of names, in either direction.

Sync **design → code** as the default direction, with code as the consumer. Bidirectional sync sounds appealing and reliably produces conflicts nobody can resolve.

## Components and variants

A well-built Figma component set maps close to a component API:

```
Figma: Button / variant=primary, size=md, state=hover
Code:  <Button variant="primary" size="md" />   // hover is CSS, not a prop
```

Note the mismatch: **Figma models interaction states as variants; code models them as CSS pseudo-classes**. Don't create a `state` prop to mirror the Figma structure — `:hover` and `:focus-visible` belong in CSS. The exception is states with no CSS equivalent (`loading`, `disabled` beyond the native attribute), which are genuine props.

If the Figma component's variant axes don't map to sensible props, that's usually a signal the component's model needs work — see boolean explosion in [[component-library-mastery]]. The mismatch is worth raising with the designer rather than absorbing into a confusing API.

## Reviewing a file for handoff

Before implementing, check for these — each one costs hours later:

1. **Detached instances.** Layers detached from their component mean the design diverged from the system. Ask whether it's intentional (new pattern) or accidental (needs re-linking).
2. **Hardcoded colors alongside variables.** Mixed usage means the implementation has to guess which is authoritative.
3. **Missing states.** Hover, focus, disabled, loading, error, empty. Most files show only the default state; all of them need implementing regardless.
4. **Missing edge content.** What does this card look like with a 90-character title? Zero items? Design files show ideal content, production doesn't.
5. **Text styles vs one-off overrides.** Sizes that don't belong to a text style indicate the type scale isn't real — see [[design-fundamentals]].
6. **Contrast.** Verify against the actual values, both modes. Designers frequently miss this on secondary text and disabled states.

## Generated code

Figma's code output — and MCP-generated snippets — get **structure and values** roughly right and **semantics** wrong. Treat output as a starting reference, never a paste target.

What generated code reliably misses:

- **Semantic HTML.** Everything becomes a `div`. Buttons, headings, lists, and landmarks have to be reinstated by hand — and this is exactly what [[web-accessibility-ally]] depends on.
- **Accessible names, alt text, ARIA state.** Absent, because the design file doesn't contain them.
- **Existing components.** It generates new markup rather than reusing your Button. Always check the design system first.
- **Tokens.** Values arrive hardcoded unless variables are properly bound.
- **Behavior.** Focus management, keyboard handling, and loading states aren't in the file at all.

The practical workflow: use generated output to read the intended structure and values, then implement with your own components and semantics.

## Related

- [[design-tokens-system]] — where Figma variables should land
- [[design-to-dev-workflow]] — the handoff process around this
- [[component-library-mastery]] — mapping variants to props
- [[responsive-universal-design]] — filling the gaps between design frames
