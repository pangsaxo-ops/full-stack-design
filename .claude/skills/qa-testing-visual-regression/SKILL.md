---
name: qa-testing-visual-regression
description: Testing UI so the suite stays trustworthy — what to test at which level, queries that survive refactors, eliminating flake, and making visual regression usable rather than noisy. Use when writing UI tests, deciding test strategy, or fixing a flaky or noisy suite.
---

# Testing UI

A test suite has one job: **fail when the product breaks, pass otherwise**. Suites usually fail at this in one of two directions — brittle tests that fail on refactors (so people stop trusting failures) or shallow tests that pass while the feature is broken (so people stop trusting passes).

Both end the same way: the suite gets ignored.

## What to test where

| Level | Test | Don't test |
|---|---|---|
| **Unit** | Pure logic, formatting, validation, reducers | Rendering, styling |
| **Component** | Behavior through the accessible interface | Internal state, class names |
| **Integration** | A feature across several components with mocked network | Third-party internals |
| **E2E** | Critical user journeys against a real build | Every permutation — too slow |
| **Visual** | Appearance of components and key pages | Behavior |

The practical shape: **most tests at the component level**, a small set of E2E covering journeys that lose money if broken (signup, checkout, primary workflow), visual regression on the design system.

Don't chase a coverage percentage. Coverage measures lines executed, not behavior verified — a suite can hit 90% while asserting almost nothing. Ask instead: *if this broke, would a test fail?*

## Query by role, always

```tsx
// brittle — breaks whenever markup or styling changes
container.querySelector('.btn-primary');
wrapper.find('SubmitButton').prop('onClick')();

// durable — and fails if the component becomes inaccessible
await user.click(screen.getByRole('button', { name: 'Save' }));
expect(await screen.findByRole('alert')).toHaveTextContent('Saved');
```

Priority: **role → label → text → test-id**. Test-ids are a legitimate last resort for things with no accessible identity, but reaching for them first means the test can't detect an accessibility regression.

The reason this ordering matters beyond durability: a test that can only find an element by class name is describing an element the user's screen reader also can't find. **Role-based queries make the suite a free accessibility net.**

Use `userEvent` over `fireEvent` — it simulates the full interaction sequence (pointer, focus, keyboard) rather than dispatching one synthetic event, so it catches things `fireEvent` misses.

## Test behavior, not implementation

The question to ask about every assertion: *would this fail if I rewrote the internals without changing what the user experiences?* If yes, it's testing implementation.

```tsx
// implementation — fails on any refactor
expect(component.state.isOpen).toBe(true);

// behavior — survives rewrites, catches real breakage
expect(screen.getByRole('dialog')).toBeVisible();
```

This is what makes a suite an asset during refactoring rather than an obstacle to it.

## Flake

Flaky tests are worse than missing tests, because they train the team to re-run on red — and then real failures get re-run too.

Frontend flake has a small number of causes:

**1. Fixed waits.** `waitForTimeout(1000)` is a bet on machine speed that CI eventually loses.

```tsx
// flaky
await page.waitForTimeout(1000);
expect(page.locator('.result')).toBeVisible();

// deterministic — waits for the condition, not the clock
await expect(page.getByRole('listitem')).toHaveCount(3);
```

**2. Unmocked network.** Real requests bring real latency and real outages into your test results. Mock at the network boundary — MSW for component and integration tests, route interception for E2E.

**3. Animations.** An element mid-transition isn't where the test expects. Disable animations globally in the test environment rather than adding waits.

**4. Shared state between tests.** Tests that pass alone and fail in sequence are leaking — localStorage, a module-level cache, a database row, a mocked date. Each test must set up and tear down its own world.

**5. Time and timezone.** Tests asserting on dates break at midnight, at month boundaries, or on a machine in another timezone. Freeze the clock and pin `TZ`.

## Visual regression

Powerful and easy to make useless. A visual suite producing 40 diffs per PR gets approved blindly, at which point it's worse than nothing — it's a rubber stamp with infrastructure costs.

To keep signal high:

- **Test components, not full pages.** Full-page snapshots fail on any change anywhere. Component-level diffs point at the cause.
- **Use fixed, seeded content.** Real data, random IDs, and live timestamps guarantee false positives.
- **Freeze time and disable animations.**
- **Render in a consistent environment** — same browser and OS, which means containerized or hosted (Chromatic, Percy) rather than developer laptops. Font rendering differs across platforms enough to fail every diff.
- **Set a sensible threshold.** Zero-tolerance pixel matching flags antialiasing noise.

Add visual tests where appearance *is* the contract — the design system — and to key page layouts. Don't add them to every product screen; the maintenance exceeds the value quickly.

## Accessibility in the suite

```tsx
import { axe } from 'jest-axe';

it('has no detectable a11y violations', async () => {
  const { container } = render(<Dialog open title="Settings">…</Dialog>);
  expect(await axe(container)).toHaveNoViolations();
});
```

Worth having, with the caveat from [[web-accessibility-ally]]: automated checks catch roughly a third of issues. They cannot judge whether alt text is meaningful or focus order is logical. **Never let a green axe run be reported as "accessible"** — that's the most common misuse of these tools.

The role-based queries above cover more in practice than the axe assertion does.

## Diagnosing a suite nobody trusts

1. **Measure flake rate.** If more than ~1% of runs fail spuriously, fix that before writing any new tests — nothing else matters while the signal is noise.
2. **Check how many tests broke in the last refactor.** A high number means tests assert on implementation.
3. **Look at what escaped to production.** Those bugs describe the coverage gap far better than a coverage report.
4. **Time the suite.** Over ~10 minutes locally and people stop running it before pushing.
5. **Check whether failures are actionable.** "Expected true, got false" with no context gets ignored. Assertion messages should name what broke.

## Related

- [[component-library-mastery]] — testing components through their public API
- [[web-accessibility-ally]] — what automated checks can and cannot verify
- [[deployment-devops-workflow]] — where these run in the pipeline
- [[design-to-dev-workflow]] — the states that need test coverage
