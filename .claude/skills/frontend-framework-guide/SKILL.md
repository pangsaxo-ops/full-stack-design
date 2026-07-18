---
name: frontend-framework-guide
description: Framework-level decisions — where state belongs, server vs client components, data fetching, and the re-render problems that follow from getting those wrong. Use when structuring an app, deciding on state management, or diagnosing unnecessary re-renders.
---

# Frontend frameworks

Framework choice matters less than **where state lives**. Most performance and complexity problems in React, Vue, and Svelte apps trace to state placed at the wrong level, and no framework rescues that.

## Where state belongs

Work down this list and stop at the first that fits. Each step down costs more complexity:

1. **Derived from existing state** — compute it during render. A `useState` that's kept in sync with a prop via `useEffect` is a bug waiting to happen; just compute it.
2. **Local component state** — `useState`. The default.
3. **Lifted to the nearest common parent** — when siblings need it.
4. **URL** — filters, tabs, pagination, search queries, selected item. Underused, and usually correct: the URL makes state shareable, bookmarkable, and back-button-correct for free.
5. **Server cache** — TanStack Query, RTK Query, SWR. For anything that came from a server.
6. **Global client store** — Zustand, Redux, Pinia. For genuinely global client-only state: theme, auth session, feature flags.

### The most common mistake

Putting server data in a global store. Server data isn't state — it's a **cache of something you don't own**, with staleness, refetching, race conditions, and invalidation. A store treats it as owned truth, and you end up hand-writing cache logic.

```tsx
// reimplements caching, badly
const [users, setUsers] = useState([]);
useEffect(() => { fetch('/api/users').then(r => r.json()).then(setUsers); }, []);

// the actual problem, solved
const { data: users } = useQuery({ queryKey: ['users'], queryFn: fetchUsers });
```

The `useEffect` version has no request deduplication, no cancellation on unmount, no error retry, no staleness, and a race condition if the dependency changes mid-flight. This isn't about library preference — it's that fetching in an effect is a hand-rolled cache with the hard parts missing.

**After adopting a server-cache library, most apps need very little global state.** Try removing the store; often what remains is theme and auth.

## Server and client components

In the RSC model (Next.js App Router and equivalents), the boundary decision:

- **Server by default.** No JS shipped, direct data access, secrets stay server-side.
- **Client (`'use client'`) only for interactivity** — event handlers, state, effects, browser APIs.

Rules that avoid the common damage:

- **Push `'use client'` down the tree, not up.** Marking a layout as client makes its entire subtree client. Put the directive on the small interactive leaf.
- **Server components can render client components; the reverse needs `children`.** A client component can't import a server component, but it can *receive* one as a prop — that's how you keep an interactive wrapper around server-rendered content.
- **Props crossing the boundary must be serializable.** No functions, no class instances, no `Date` in some configurations. The error message is unhelpful; recognize the cause.

Don't over-apply this. For an app that's mostly interactive (a dashboard, an editor), the RSC boundary adds ceremony for little gain — a client-rendered SPA with a good data layer is a legitimate choice.

## Re-renders

React re-renders a component when its state or its parent re-renders. **Default to not optimizing** — most re-renders are cheap, and premature memoization adds cost and bugs.

When there is a measured problem, fix the cause before reaching for `memo`:

**1. New object/array/function identity every render.** The most common cause:

```tsx
// new array identity each render → every consumer re-renders
<List items={data.filter(x => x.active)} />

// stable
const active = useMemo(() => data.filter(x => x.active), [data]);
```

**2. Context that changes too often.** Every consumer re-renders on any context change. Split contexts by update frequency — a single context holding both `user` (rarely changes) and `mousePosition` (constantly) re-renders every consumer of `user` on every mouse move.

**3. State too high in the tree.** State in a root layout re-renders the whole app. Move it down to the subtree that needs it — this fixes more performance problems than memoization does.

With **React Compiler**, most manual `useMemo`/`useCallback` becomes unnecessary — it inserts memoization automatically. Check whether the project has it enabled before adding manual memoization; doing both is noise.

Vue and Svelte largely avoid this class of problem via fine-grained reactivity (`ref`/`computed`, runes) — the tradeoff is a compiler and reactivity rules to learn instead.

## Effects

`useEffect` is for **synchronizing with something outside React** — subscriptions, DOM measurement, non-React libraries. It is not a lifecycle hook.

Things that should not be effects:

| Instead of an effect | Do this |
|---|---|
| Transforming data for render | Compute during render |
| Resetting state when a prop changes | `key` prop to remount |
| Fetching data | Server cache library, or the framework loader |
| Responding to a user event | Handle it in the event handler |

Each of these in an effect causes an extra render pass, and effect-based fetching adds race conditions.

## Forms

Uncontrolled by default. Controlling every keystroke re-renders the form on each character, which is why large forms feel laggy.

```tsx
// uncontrolled — no re-render per keystroke
<form action={submitAction}>
  <input name="email" type="email" required defaultValue={user.email} />
</form>
```

Reach for React Hook Form (or equivalent) when you need cross-field validation or complex conditional fields — it's uncontrolled internally, which is the point. Reach for a controlled input only when you need the value *during* typing (live search, character count, input masking).

Keep native validation attributes (`required`, `type`, `pattern`) even with a validation library — they give browser-level accessibility support for free. See [[web-accessibility-ally]] for the error-announcement wiring.

## Framework choice

| | Choose when |
|---|---|
| **React** | Default for team-scale apps. Largest ecosystem, most hiring, RSC. Cost: most footguns. |
| **Vue** | Similar scope, gentler reactivity model, excellent defaults. Smaller ecosystem. |
| **Svelte** | Smallest bundles, least boilerplate, compiler-based reactivity. Smallest ecosystem. |
| **No framework** | Content sites, marketing pages. Astro with islands ships near-zero JS. |

The honest guidance: **existing team expertise outweighs technical differences** for most projects. All three are capable; a team fluent in one will build better software with it than with a marginally better tool they're learning.

## Diagnosing a slow app

1. **Measure first.** React DevTools Profiler, or the browser Performance panel. Optimizing unprofiled code wastes effort on the wrong component.
2. **Check bundle size** before runtime performance — see [[web-performance-optimization]]. A 2MB bundle is usually the bigger problem.
3. **Look for state too high in the tree** — cheapest structural fix.
4. **Check for waterfalls** — sequential dependent fetches. Parallelize or hoist to a loader.
5. **Only then** consider memoization, and only where the profiler pointed.

## Related

- [[component-library-mastery]] — component-level API and composition
- [[web-performance-optimization]] — bundle size, loading, Web Vitals
- [[web-accessibility-ally]] — focus management on route changes
- [[css-styling-pixel-perfect]] — styling approach within the framework
