---
name: deployment-devops-workflow
description: CI/CD for frontend and design system packages — pipeline ordering, release automation, environment and secret handling, and safe rollout. Use when setting up CI, publishing a package, debugging a slow or flaky pipeline, or planning a rollback strategy.
---

# Deployment and CI/CD

Two properties determine whether a pipeline helps or gets ignored: **it must be fast**, and **it must be trustworthy**. A 25-minute pipeline gets bypassed. A flaky one gets re-run until green, which is the same as having no pipeline while costing more.

## Pipeline order

Order by **speed and failure likelihood**, cheapest first, so feedback is fast:

```yaml
jobs:
  check:                    # ~1 min — lint, format, typecheck
  test:      [check]        # ~3 min — unit tests
  build:     [check]        # parallel with test
  e2e:       [build]        # ~8 min — slowest, last
  deploy:    [test, e2e]
```

Run independent jobs in parallel. Typecheck and unit tests don't depend on each other, and serializing them doubles time-to-feedback for no benefit.

Speed levers, in order of payoff:

- **Cache dependencies** — `actions/setup-node` with `cache: 'npm'` is one line and usually the biggest single win.
- **Cache build artifacts** — Turborepo, Nx, or framework-native caching. Unchanged packages shouldn't rebuild.
- **Run only what changed** in a monorepo — path filters, or a task graph that knows the dependency edges.
- **Shard E2E tests** across parallel runners. Playwright's `--shard` splits cleanly.

## Flaky tests are a pipeline emergency

A test that fails randomly trains the team to re-run on red. Once that habit forms, real failures get re-run too, and the pipeline has stopped working as a gate.

Fix or quarantine promptly. Quarantine (mark as non-blocking, tracked, with an owner) is better than deleting — deleted tests never come back, quarantined ones sometimes do. Never leave a known-flaky test blocking.

Most frontend flake comes from timing: fixed `waitForTimeout`, unmocked network, animations, or shared state between tests. See [[qa-testing-visual-regression]].

## Environments

```
local → preview (per PR) → staging → production
```

**Preview deployments per PR are the highest-value piece of this.** They let a designer review the actual build before merge, which catches problems the diff cannot show. Vercel, Netlify, and Cloudflare Pages do this by default; on other hosts it's worth building.

Rules:

- **Staging must resemble production** in configuration, or it validates nothing. A staging environment on different Node versions and different feature flags is a false signal.
- **Never point preview or staging at production data.** Use seeded or anonymized data — preview URLs leak.
- **Configure by environment variable**, not by branching on hostname in code. `if (host.includes('staging'))` scattered through a codebase becomes untestable.

## Secrets

- **Never in the repo**, including in `.env` files that get committed. Add a `.env.example` with keys and dummy values instead.
- **Never in a client bundle.** Anything prefixed `NEXT_PUBLIC_`, `VITE_`, or `PUBLIC_` ships to the browser and is public. A secret placed there is disclosed to every visitor — this is one of the most common frontend security incidents.
- **Never echo secrets in CI logs.** Logs are frequently readable by more people than the secret store is.
- **Scope tokens narrowly** and rotate them. A CI token with org-wide write access is a large blast radius for a convenience.

If a secret is committed, **rotate it** — removing it from git history is not sufficient, since it may already be cloned, cached, or indexed.

## Releasing a package

For a design system or component library, automate versioning. Manual version bumps drift and produce releases nobody can trace to a change.

**Changesets** is the practical default for monorepos: contributors declare intent alongside the change, and release automation batches them.

```bash
npx changeset          # contributor declares patch/minor/major + summary
npx changeset version  # CI: bumps versions, writes CHANGELOG
npx changeset publish  # CI: publishes to npm, tags
```

What matters more than the tool:

- **A visual change is a breaking change.** Changing default padding shifts layouts in every consumer even though types still compile. See [[design-systems-architecture]].
- **Publish from CI, not from a laptop.** Local publishes skip checks and depend on one person's credentials and node version.
- **Use npm provenance** (`--provenance`) so consumers can verify what a published artifact was built from.
- **The changelog is the product** for consumers deciding whether to upgrade. "Bug fixes" tells them nothing; name the component and the behavior change.

## Rolling out safely

Deployment isn't a moment; it's a rollout with a plan for being wrong.

- **Instant rollback beats careful deploys.** The most valuable property is being able to revert in under a minute. Immutable deployments with atomic alias switching (the model most frontend hosts use) give this.
- **Decouple deploy from release** with feature flags. Ship code dark, enable for a fraction, expand. Then a bad feature is a flag flip, not a redeploy.
- **Long-lived flags become permanent complexity.** Give each a removal owner and date, or the codebase accumulates dead branches nobody dares delete.
- **Watch after deploying**, not just during. Error rate, Core Web Vitals, and the primary conversion path — a deploy that succeeds technically and breaks checkout is a failed deploy. See [[web-performance-optimization]].

### Frontend-specific rollback trap

Old JS chunks get requested by clients still running the previous version. If a deploy purges them, those clients hard-fail on navigation. Keep previous build artifacts available for a window (hours, not minutes), and handle chunk-load errors with a reload prompt.

## Branch protection worth having

- Require passing checks before merge
- Require one review — more than that slows delivery without proportional quality gain in most teams
- Prevent direct pushes to the default branch
- Require branches be up to date, if the test suite is sensitive to semantic conflicts

Keep required checks to the ones that actually gate quality. Marking every job required means one flaky lint rule blocks all merges.

## Related

- [[qa-testing-visual-regression]] — what the pipeline should run
- [[design-systems-architecture]] — versioning policy for the system
- [[component-library-mastery]] — package configuration being published
- [[web-performance-optimization]] — performance budgets enforced in CI
