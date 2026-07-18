---
name: design-fundamentals
description: Visual hierarchy, spacing, type scales, and color decisions — the judgment calls behind a UI that reads well. Use when a layout feels wrong but the cause isn't obvious, when critiquing a design, or when establishing type and color from scratch.
---

# Design fundamentals

Most "this looks off" reactions trace to one of four causes: **weak hierarchy**, **inconsistent spacing**, **too many type sizes**, or **color carrying no meaning**. Diagnose in that order — it's roughly the order of impact.

## Hierarchy: one winner per screen

A user should know where to look first without deciding. If two elements compete for that position, neither wins and the screen feels noisy.

Rank the elements of a view before styling anything:

1. **Primary** — the one thing this screen is for. Exactly one.
2. **Secondary** — supports the primary action or explains it.
3. **Tertiary** — present but recessive: metadata, timestamps, help text.

Then express rank with the cheapest tool that works, in this order:

**Position → size → weight → color → decoration**

Position is free and the strongest signal. Color is weaker than people assume, and using it first is the usual cause of a "loud but unreadable" screen.

```
Weak: three buttons, all filled, all brand blue
      → user has no idea which is intended

Strong: one filled, one outlined, one plain text link
      → rank is obvious before reading a word
```

### Diagnosing hierarchy

Squint at the screen, or blur it. Whatever still stands out *is* your hierarchy, regardless of intent. If the "Cancel" button survives the blur and "Save" doesn't, that's the bug.

## Spacing: proximity is the message

Gestalt proximity is the strongest grouping cue there is — stronger than borders, boxes, or background color. Elements near each other are read as related, and no amount of bordering overrides it.

The most common spacing bug:

```
Label
                    ← 4px
Input
                    ← 4px
Label               ← the label now looks like it belongs to the input above
Input
```

Fix by making **inter-group space larger than intra-group space**, usually 2–3×:

```
Label
                    ← 4px   (tight: these two are one unit)
Input
                    ← 24px  (loose: new unit starts)
Label
Input
```

Rules:

- Use a **spacing scale**, not arbitrary numbers. A 4px base with steps of `4, 8, 12, 16, 24, 32, 48, 64` covers nearly everything. Arbitrary values (`13px`, `27px`) are how a layout stops feeling deliberate.
- **Whitespace is not wasted.** Cramming more onto a screen lowers how much gets read, not raises it.
- **Apply space in one direction.** Pick margin-bottom (or `gap`) and stay consistent; mixing top and bottom margins produces collapse bugs and unpredictable rhythm. `gap` in a flex/grid container is the modern default and avoids the problem entirely.

## Type: fewer sizes than you think

A full interface needs about **five type sizes**. More than seven means the extra ones are indistinguishable and are being chosen at random.

Build a scale by ratio, not by hand:

```css
/* 1.25 (major third) — comfortable for dense UI */
--text-xs:   0.8rem;    /* metadata, captions */
--text-sm:   0.9rem;    /* secondary text, labels */
--text-base: 1rem;      /* body — the anchor, set this first */
--text-lg:   1.25rem;   /* subheads */
--text-xl:   1.563rem;  /* section titles */
--text-2xl:  1.953rem;  /* page title */
```

Larger ratios (1.333, 1.5) give dramatic editorial contrast but waste vertical space in dense product UI. Set `--text-base` first from reading comfort, then derive the rest.

Other type decisions that matter more than font choice:

- **Line length: 45–75 characters.** Set `max-width: 65ch` on body text. Long lines are the most common readability failure on desktop, and it's invisible until you measure it.
- **Line height scales inversely with size.** Body text wants ~1.5; a 2xl heading wants ~1.2. A single global `line-height` makes headings look airy and broken.
- **Weight beats size for emphasis in dense UI.** Going 400 → 600 signals importance without disturbing the layout.
- **Never letter-space lowercase body text.** It's an all-caps fix (`0.05em`), not a general one.

## Color: meaning first, palette second

Assign roles before picking hues. A palette chosen for beauty and then mapped to meaning will contradict itself somewhere.

Roles a product UI actually needs:

| Role | Purpose |
|---|---|
| Action | interactive and clickable |
| Danger | destructive or irreversible |
| Success / Warning / Info | state feedback |
| Surface | backgrounds, elevation |
| Text | body, subtle, inverse |
| Border | subtle, strong, focus |

That's it. Extra hues create ambiguity — a fifth accent color is a question ("what does this one mean?") with no answer.

Rules:

- **Color must never be the only signal.** ~8% of men have a form of color vision deficiency. Red/green status needs an icon or a label too — this is also a WCAG requirement, see [[web-accessibility-ally]].
- **Reserve saturation for action.** If everything is saturated, nothing reads as clickable. Muted surfaces plus one saturated action color is why well-designed products feel calm.
- **Perceptual lightness ≠ numeric lightness.** Yellow at 50% HSL lightness looks far brighter than blue at 50%. Prefer OKLCH when building scales — equal lightness steps actually look equal, which HSL does not deliver.
- **Verify contrast, don't estimate it.** Eyeballing fails, especially on mid-tone grays and brand colors. [[web-accessibility-ally]] has the required ratios and the cases people miss.

## Reviewing a design

When asked to critique, go in this order and stop at the first real problem — fixing hierarchy often dissolves the rest:

1. **Blur test** — does the intended primary element survive?
2. **Spacing groups** — do the gaps match the actual relationships?
3. **Count type sizes** — more than seven means the scale isn't real.
4. **Remove all color** — does the screen still work in grayscale? If not, color is carrying meaning it shouldn't carry alone.
5. **Measure line length** — over ~75 characters is a readability bug regardless of how it looks.

Give the diagnosis, not just the symptom. "The card feels cluttered" is not actionable; "the 8px gap between the title and the body text is the same as the gap between cards, so the grouping reads wrong" is.

## Emotional design (Norman)

Useful as a framing device when deciding *where* to invest polish:

- **Visceral** — the instant impression, before any interaction. Governed by color, spacing, and typography. First-run and marketing surfaces earn investment here.
- **Behavioral** — how it feels to use. Governed by responsiveness, feedback, and predictability. **This is where product UI lives** — an interface used daily wins on behavioral quality, not visceral appeal.
- **Reflective** — how the user narrates the experience afterward. Governed by whether it made them effective.

The practical takeaway: a delightful animation cannot rescue a form that loses data. Fix behavioral problems before visceral ones.

## Related

- [[design-tokens-system]] — encoding these decisions so they hold
- [[responsive-universal-design]] — how hierarchy and scale shift across viewports
- [[web-accessibility-ally]] — contrast and color-independence as hard requirements
