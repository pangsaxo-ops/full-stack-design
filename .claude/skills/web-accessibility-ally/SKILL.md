---
name: web-accessibility-ally
description: WCAG 2.2 AA in practice — semantic HTML first, ARIA only when needed, keyboard and focus management, accessible forms, and live regions. Use when building interactive components, auditing for a11y, or fixing keyboard/screen-reader bugs.
---

# Accessibility

The highest-leverage rule: **use the right HTML element**. A `<button>` arrives with keyboard activation, focus, a role, and correct screen-reader announcement. A `<div role="button">` requires you to reimplement all four, and you will miss one.

> **First rule of ARIA: don't use ARIA.** Bad ARIA is worse than none — it overrides what the browser already told assistive tech correctly.

Reach for tools in this order: **semantic HTML → native attributes → ARIA**.

## What most audits find

In roughly frequency order — check these first:

1. **Insufficient contrast**
2. **Missing alt text**
3. **Unlabeled form inputs**
4. **Empty links and buttons** (icon-only, no accessible name)
5. **Missing page language** (`<html lang>`)

None require deep expertise. Fixing these five clears most of a typical audit.

## Contrast

| Content | Ratio |
|---|---|
| Body text | **4.5:1** |
| Large text (≥24px, or ≥18.66px bold) | **3:1** |
| UI components, focus indicators, icons conveying meaning | **3:1** |
| Decorative, disabled, or inactive elements | exempt |

Non-obvious points:

- **Placeholder text must pass 4.5:1** if it conveys information. It usually doesn't pass — and placeholders should never replace labels anyway.
- **Focus indicators need 3:1** against the adjacent background (WCAG 2.2 §1.4.11).
- **Verify each theme separately.** A passing light-mode pair says nothing about its dark inverse.
- **Text over images needs a guaranteed floor** — a scrim or solid backing, not a hope about the photo.

## Color independence

Color must never be the sole carrier of meaning (WCAG §1.4.1). ~8% of men have a color vision deficiency.

```html
<!-- fails: red/green is the only difference -->
<span class="text-red-600">Failed</span>

<!-- passes: icon + text carry it; color reinforces -->
<span class="text-red-600"><Icon name="x-circle" aria-hidden="true" /> Failed</span>
```

Same for required fields (a red asterisk needs `aria-required` and visible "required" text), chart series (pattern or direct labels), and links in body text (underline them — color alone fails).

## Keyboard

Every interactive element must be reachable and operable by keyboard. Test by unplugging the mouse and completing the primary task.

- **Never remove focus outlines** without replacing them. `outline: none` with no substitute is one of the most damaging one-line accessibility bugs.
- **`:focus-visible` over `:focus`** — shows the ring for keyboard users, suppresses it for mouse clicks. This is the right way to satisfy the designer who dislikes rings on click.
- **Don't set positive `tabindex`.** `tabindex="1"` hijacks the order of the entire page. Only `0` (focusable, in DOM order) and `-1` (focusable by script only) are legitimate.
- **DOM order must match visual order.** CSS `order` and `grid-area` can visually reorder without moving the DOM, producing a tab sequence that jumps around the screen.

```css
.button:focus-visible {
  outline: 2px solid var(--color-border-focus);
  outline-offset: 2px;    /* offset keeps it visible on same-colored elements */
}
```

### Focus management

Focus is state, and moving it is a decision:

- **Opening a modal** → move focus into it, trap it there, and restore to the trigger on close. A modal you can tab out of into the frozen page behind it is broken for keyboard and screen-reader users.
- **Deleting a row** → focus doesn't vanish; move it to a sensible neighbor, or it falls back to `<body>` and the user loses their place.
- **Client-side route change** → focus the new page's `<h1>` (with `tabindex="-1"`) and announce the change. Otherwise nothing tells a screen-reader user the page changed.

## Forms

```html
<div>
  <label for="email">Email address</label>
  <input
    id="email"
    type="email"
    autocomplete="email"
    aria-describedby="email-hint email-error"
    aria-invalid="true">
  <p id="email-hint">We'll only use this for order updates.</p>
  <p id="email-error" role="alert">Enter an email address including @.</p>
</div>
```

What each part does:

- **`<label for>` matched to `id`** — the only reliably-supported labeling method. It also makes the label a click target, which helps motor-impaired users.
- **`aria-describedby`** takes multiple space-separated IDs; hint and error are both announced after the label.
- **`aria-invalid="true"`** conveys the error state itself — visual red border alone doesn't.
- **`role="alert"`** announces the error when it appears without moving focus.
- **`autocomplete`** (WCAG 2.1 §1.3.5) lets browsers autofill — significant for users with motor or cognitive disabilities.

Error messages must **say what to do**, not just that something is wrong. "Invalid input" is useless; "Enter an email address including @" is actionable.

**Placeholders are not labels.** They vanish on typing, fail contrast, and aren't announced reliably.

## Images and icons

```html
<img src="chart.png" alt="Revenue rose 40% between January and June">
<img src="divider.png" alt="">                    <!-- decorative: empty alt -->
<button aria-label="Close dialog"><XIcon aria-hidden="true" /></button>
```

- **Decorative images get `alt=""`**, never a missing `alt` — omitting it makes some screen readers read the filename aloud.
- **Alt text conveys the *purpose*.** For a chart, that's the finding, not "chart".
- **Icon-only buttons need an accessible name** via `aria-label`, with the icon itself `aria-hidden="true"` so it isn't double-announced.

## ARIA, when it's actually needed

Legitimate uses: state the DOM can't express (`aria-expanded`, `aria-current`), relationships (`aria-describedby`), live regions, and roles for widgets HTML lacks (`role="tablist"`).

```html
<button aria-expanded="false" aria-controls="menu-1">Menu</button>
<ul id="menu-1" hidden>…</ul>

<a href="/settings" aria-current="page">Settings</a>
```

Rules that prevent the common damage:

- **`aria-label` overrides the visible text** for screen-reader users. If they differ, a voice-control user saying the visible label can't activate the element (WCAG §2.5.3 requires the accessible name to contain the visible text).
- **`role` doesn't add behavior.** `role="button"` on a `<div>` gives it the *announcement* of a button but no keyboard activation — you must add `tabindex="0"` plus Enter and Space handlers. Just use `<button>`.
- **`aria-hidden="true"` must never be on a focusable element** — that creates an element the keyboard reaches but the screen reader can't describe.
- **`hidden` / `display: none` already remove from the accessibility tree.** Adding `aria-hidden` there is redundant.

## Live regions

For content that updates without a page load:

```html
<div aria-live="polite" aria-atomic="true">3 results found</div>
```

- **`polite`** waits for a pause. Use for nearly everything.
- **`assertive`** interrupts immediately. Reserve for genuine urgency — session expiry, payment failure. Overuse makes an interface unusable.
- **The container must exist in the DOM before the content changes.** Injecting an already-populated live region announces nothing — a frequent and hard-to-spot bug. Render the empty container, then update its text.

## Auditing

Automated tools catch **roughly a third** of issues. They cannot judge whether alt text is *meaningful*, whether focus order is *logical*, or whether an error message is *useful*. Never report an automated pass as "accessible".

```bash
npx @axe-core/cli http://localhost:3000
```

Then do the manual pass that actually matters:

1. **Unplug the mouse.** Complete the primary task with the keyboard alone.
2. **Tab through the page.** Is focus always visible? Does the order follow the visual layout? Any traps?
3. **Zoom to 200%** (WCAG §1.4.4) and reflow at 320px (§1.4.10). No horizontal scrolling, no lost content.
4. **Screen reader on one real flow** — VoiceOver (⌘F5 on macOS) or NVDA on Windows. Test the flow that matters most, not the whole site.
5. **Grayscale the page.** Any meaning that disappears was color-only.

Report findings with the **specific success criterion** (e.g. "§1.4.3 Contrast — `.btn-secondary` is 3.1:1, needs 4.5:1"). A criterion reference makes a finding verifiable and prioritizable; "improve accessibility" does not.

## Related

- [[design-tokens-system]] — verify contrast in every theme map
- [[design-fundamentals]] — hierarchy and color-role decisions upstream of these rules
- [[responsive-universal-design]] — zoom, reflow, target size, reduced motion
