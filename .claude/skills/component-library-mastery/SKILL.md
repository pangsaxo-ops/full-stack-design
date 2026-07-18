---
name: component-library-mastery
description: Component API design, composition over configuration, controlled/uncontrolled state, forwarding refs, and packaging. Use when designing a component's props, refactoring one that grew too many booleans, or setting up a library for distribution.
---

# Component library

A component's **props are its API**, and props are far harder to change than internals. Most component libraries fail at the prop layer, not the implementation.

The recurring failure has a name: **boolean explosion**.

```tsx
// after a year of requests
<Button primary secondary danger small large outlined ghost loading fullWidth />
```

Eight booleans is 256 states, most nonsensical, none prevented by the type system. What went wrong is that each request was answered with a new boolean instead of a question about the model.

```tsx
// mutually exclusive things belong in one prop
<Button variant="primary" size="sm" loading />

type ButtonProps = {
  variant?: 'primary' | 'secondary' | 'danger' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;   // genuinely independent — stays a boolean
};
```

**Rule: if two props can't be true at once, they're one prop.** A union makes the invalid states unrepresentable rather than merely discouraged.

## Composition over configuration

When a component accumulates props describing *parts* of itself, it wants to be several components.

```tsx
// configuration — every new need adds a prop
<Card title="…" subtitle="…" image="…" imagePosition="top"
      footerAction={…} headerBadge={…} />

// composition — new needs require no library change
<Card>
  <Card.Header>
    <Card.Title>…</Card.Title>
    <Badge>New</Badge>
  </Card.Header>
  <Card.Body>…</Card.Body>
  <Card.Footer><Button>Save</Button></Card.Footer>
</Card>
```

The composed version stops the prop list growing without bound, and callers can put anything in the header without asking permission.

The tradeoff is real: composition allows invalid arrangements, and requires more from the caller. **Use configuration for tightly-constrained components** (Button, Badge, Input) and **composition for containers** (Card, Dialog, Table). The signal to switch is a prop that takes JSX — `headerBadge={<Badge/>}` is composition wearing a configuration costume.

## Controlled and uncontrolled

Support both. Uncontrolled for the common case, controlled when the caller needs the value.

```tsx
function Toggle({ checked, defaultChecked, onChange }: ToggleProps) {
  const isControlled = checked !== undefined;
  const [internal, setInternal] = useState(defaultChecked ?? false);
  const value = isControlled ? checked : internal;

  const handleChange = (next: boolean) => {
    if (!isControlled) setInternal(next);
    onChange?.(next);
  };
  // …
}
```

Rules that prevent the classic bugs:

- **`checked !== undefined` decides control**, and that decision must not change over a component's lifetime. Passing `checked={maybeUndefined}` flips a component between modes mid-life, which silently loses state.
- **Always call `onChange`**, in both modes. Callers often need the event even when they don't own the state.
- **Never write to internal state when controlled** — the caller is the source of truth, and writing both places causes the value to fight itself.

## Forwarding refs and props

A component that swallows refs and unknown props can't be composed with anything — tooltips, popovers, form libraries, and testing utilities all need the underlying element.

```tsx
export const Input = forwardRef<HTMLInputElement, InputProps>(
  function Input({ className, size = 'md', ...rest }, ref) {
    return (
      <input
        ref={ref}
        className={cn(styles.base, styles[size], className)}
        {...rest}          // spread last so callers can override
      />
    );
  }
);
```

Three details that matter:

- **Spread `...rest` last.** Spreading first means the component silently overrides everything the caller passed, including `aria-*` and `data-*` attributes.
- **Merge `className`, don't replace it.** `cn()` (clsx + tailwind-merge) resolves Tailwind conflicts so `<Input className="px-8">` actually wins over the default padding.
- **Extend the native element's types** — `interface InputProps extends ComponentPropsWithoutRef<'input'>` — so every standard attribute is typed for free.

## Polymorphism, sparingly

`as` props are useful (a Button that renders an `<a>`) but the types get expensive quickly.

Prefer **Radix's `asChild`** pattern where available — it merges props onto a passed child instead of reimplementing every element's types:

```tsx
<Button asChild>
  <Link href="/settings">Settings</Link>
</Button>
```

Only reach for a fully generic `as` prop when a component genuinely needs to render arbitrary elements. For most libraries, two or three purpose-built variants beat one generic component whose type errors nobody can read.

## Accessibility belongs in the library

This is the strongest argument for a component library existing at all: solve it once, correctly.

Each interactive component should own its focus management, keyboard handling, and ARIA wiring — see [[web-accessibility-ally]] for the specifics. Then document the boundary explicitly:

> **Dialog** traps focus, restores it to the trigger on close, closes on Escape, and wires `aria-modal`. **You must provide** a `title` — it becomes the accessible name.

Without that boundary written down, consumers assume the component handles everything and ship dialogs with no accessible name.

**Don't build these from scratch.** Dialog, Select, Combobox, Menu, and Tooltip have deep keyboard and focus requirements plus years of browser quirks. Build on Radix UI, React Aria, or Ark UI and style them. A hand-rolled Select is a multi-month accessibility project that looks like a two-day task.

## Packaging

```json
{
  "type": "module",
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./styles.css": "./dist/styles.css"
  },
  "sideEffects": ["*.css"],
  "peerDependencies": { "react": ">=18" }
}
```

- **React goes in `peerDependencies`**, never `dependencies` — bundling a second copy of React breaks hooks with errors that point nowhere near the cause.
- **`sideEffects`** must list CSS files, or bundlers tree-shake your stylesheet away and the library ships unstyled.
- **`exports`** with a `types` condition first; getting the order wrong breaks TypeScript resolution in ways that vary by `moduleResolution` setting.

## Testing

Test **behavior through the accessible interface**, not implementation:

```tsx
// brittle — breaks on any refactor
expect(wrapper.find('.btn-primary')).toHaveLength(1);

// durable — and fails if the component becomes inaccessible
await user.click(screen.getByRole('button', { name: 'Save' }));
expect(onSave).toHaveBeenCalled();
```

For a component library this matters twice over: the tests survive refactors, **and** they fail if a component stops being accessible.

Query priority, flake, and visual regression are covered in [[qa-testing-visual-regression]] — for a library, add visual tests, since appearance is part of the contract you're publishing.

## Reviewing a component API

1. **Count booleans.** More than two or three usually means a missing union.
2. **Look for JSX-valued props** — a signal that composition is wanted.
3. **Check ref forwarding.** No `forwardRef` on a component wrapping a DOM element is a defect.
4. **Check `...rest` spreading** and its position.
5. **Try composing it** with a tooltip or form library. Components that can't be composed usually swallow refs or props.
6. **Tab through it.** If the library's own components aren't keyboard-operable, nothing built on them will be.

## Related

- [[design-systems-architecture]] — what belongs in the library at all
- [[design-tokens-system]] — what components should reference for style
- [[web-accessibility-ally]] — the behavior each component must own
- [[frontend-framework-guide]] — framework-level composition patterns
