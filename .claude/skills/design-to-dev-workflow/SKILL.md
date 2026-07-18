---
name: design-to-dev-workflow
description: Moving designs into working software — what a handoff must specify beyond the happy path, review that catches the right things, and closing the loop when implementation reveals design gaps. Use when receiving a design to build, preparing one for handoff, or when implementations keep drifting from designs.
---

# Design to development

The recurring failure isn't sloppy implementation — it's that **design files specify the ideal case and production is mostly non-ideal cases**. A mockup shows one card with a 40-character title and three items. Production has a 200-character title, zero items, a failed request, and a slow connection.

Most "the build doesn't match the design" arguments are actually about states nobody designed.

## What a handoff must answer

Before starting implementation, get answers to these. Missing answers are the actual cost driver — each one discovered mid-build is a context switch and a rework.

**States** — for every component:
- Loading (first load vs refetch — they usually differ)
- Empty (never used it yet vs no results for this filter — different copy, different action)
- Error (what recovery is offered?)
- Partial (some data arrived, some failed)
- Disabled, and *why* it's disabled — the reason usually needs surfacing

**Content extremes:**
- Longest realistic string per field, and what happens — wrap, truncate, or scroll?
- Zero items, one item, a thousand items
- Missing optional data (no avatar, no description)

**Behavior the file can't show:**
- What's clickable, and where does it go?
- Optimistic update or wait for the server?
- Validation timing — on blur, on submit, live?
- What persists across navigation?

**Responsive:** what happens *between* the designed breakpoints — see [[figma-expert-workflows]] and [[responsive-universal-design]].

### The 200-character title test

For any new design, ask one question first: *what does this look like with content three times longer than the mockup?* It surfaces more real problems than any other single question, and it's answerable in seconds.

## Reuse before building

Before implementing anything, check what already exists. The default failure mode is building a near-duplicate of an existing component because the mockup differed by 4px of padding.

1. **Does a component already cover this?** If yes, use it — and raise the visual difference with the designer rather than forking. Usually the difference was unintentional.
2. **Does it cover it with a small extension?** Propose the prop; see [[design-systems-architecture]] on what belongs in the system.
3. **Is this genuinely new?** Then ask whether it's product-specific or system-worthy. Rule of three applies.

**Report differences, don't silently absorb them.** A designer who used 20px padding where the system says 24px almost always did it by accident. Implementing the 20px encodes the accident permanently and starts the system's drift.

## Design review of an implementation

When reviewing a build against a design, check in this order — the list is ordered by how expensive the problem is to fix later:

1. **Structure and semantics** — is it the right HTML? Wrong element choice is expensive to fix once things are built on top. See [[web-accessibility-ally]].
2. **States** — do all the states above exist and work?
3. **Behavior at extremes** — long content, empty, slow network.
4. **Tokens** — hardcoded values instead of tokens? See the audit in [[design-tokens-system]].
5. **Responsive** — the between-breakpoint widths, not just the designed ones.
6. **Visual precision** — spacing, type, color. Last, deliberately: it's the cheapest to fix and the most tempting to review first.

Reviewing in reverse order is the common mistake. A pixel-perfect component with no empty state and a `<div>` where a `<button>` belongs is further from done than a slightly-off one with correct semantics.

## Closing the loop

Implementation is a design activity — it surfaces things the file couldn't. When it does, the finding has to go back, or the same gap recurs in the next feature.

Worth routing back to design:
- A state that wasn't designed and had to be invented
- A pattern implemented three times bespoke — a candidate for the system
- A design that couldn't be built as specified, and why
- Something that tested badly with real data

The mechanism matters less than it existing. A recurring short design/dev sync beats an elaborate process nobody runs.

## Reducing friction structurally

- **Shared vocabulary.** If design says "chip" and code says "tag", every conversation pays a translation tax. Pick one name per thing and rename on both sides.
- **Implement the system's components in code first**, then design against what exists. Designing freely and reconciling afterward guarantees drift.
- **Bring developers into design review early** — a five-minute "that's expensive to build, this is nearly free" comment before the design is finished saves days.
- **Design with real data.** Pull actual strings from the database into the mockup. This single practice eliminates most content-extreme surprises.

## Related

- [[design-systems-architecture]] — what gets promoted into the system
- [[figma-expert-workflows]] — reading the design file accurately
- [[component-library-mastery]] — building the components handed off
- [[qa-testing-visual-regression]] — catching drift automatically after handoff
