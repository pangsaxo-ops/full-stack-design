# Roadmap

Planning document for the design skills set. **Nothing reads this file** — it's for humans deciding what to write next. The only files that affect behavior are `.claude/skills/*/SKILL.md`.

Replaces the former `config.json`, which was named and presented as if it were runtime configuration but was never read by anything.

## Status

| Skill | Tier | Status | Lines |
|---|---|---|---|
| design-tokens-system | 1 | ✅ written | 174 |
| design-fundamentals | 1 | ✅ written | 145 |
| responsive-universal-design | 1 | ✅ written | 188 |
| web-accessibility-ally | 1 | ✅ written | 172 |
| design-systems-architecture | 2 | ✅ written | 129 |
| component-library-mastery | 2 | ✅ written | 179 |
| css-styling-pixel-perfect | 2 | ✅ written | 141 |
| figma-expert-workflows | 2 | ✅ written | 94 |
| frontend-framework-guide | 2 | ✅ written | 131 |
| anti-ai-design-patterns | 2 | ✅ written | 101 |
| inclusive-design-patterns | 2 | ✅ written | 108 |
| design-to-dev-workflow | 3 | ✅ written | 87 |
| deployment-devops-workflow | 3 | ✅ written | 109 |
| qa-testing-visual-regression | 3 | ✅ written | 125 |
| web-performance-optimization | 3 | ✅ written | 142 |

**All 15 written — 2,025 lines total.**

Update this table by hand when a skill is written. Line counts: `wc -l .claude/skills/*/SKILL.md`.

### Metrics deliberately not tracked

The previous `config.json` carried `coverage`, `quality`, and target `lines` per skill. These are dropped, not moved:

- **`coverage: 92`** — coverage of what? No denominator existed, and nothing measured it.
- **`quality: 9.2`** — a self-assigned score with no rubric.
- **`lines: 824`** — a target, which is an incentive to pad. A skill should be as long as its content requires. Summing these targets is what produced the "4,226 lines of content" claim for files that did not exist.

If a completeness signal is wanted later, use one that can be checked: does the skill cover the decisions someone actually faces in that area, judged by using it on a real task.

## Tiers

Tiers describe **reading order for humans**, not folder structure. All 15 skills live flat in `.claude/skills/` — nesting them under `tier-*/` directories breaks discovery.

- **Tier 1 — Foundations.** Tokens, visual fundamentals, responsive, accessibility. Everything else assumes these.
- **Tier 2 — Advanced.** Systems architecture, component libraries, CSS, Figma, frameworks, inclusive design, anti-AI patterns.
- **Tier 3 — Workflow.** Handoff, CI/CD, QA and visual regression, performance.

## Relationships

Skills reference each other with `[[wiki-links]]` in a **Related** section at the end of each `SKILL.md`. This replaces the `dependencies` / `prerequisite` fields from `config.json` — those were never enforced by anything, whereas an in-file link is read when the skill is used.

Broad shape of the dependency graph:

```
design-fundamentals ─┬─> design-tokens-system ─┬─> design-systems-architecture
                     │                         │        └─> component-library-mastery
                     │                         ├─> css-styling-pixel-perfect
                     │                         └─> figma-expert-workflows
                     └─> web-accessibility-ally ──> inclusive-design-patterns
                                                └─> anti-ai-design-patterns
```

## Next

The first draft of all 15 is done. What's worth doing now, in order:

1. **Use them on real tasks and revise.** This is the only real completeness test. A skill that doesn't change what you'd have done anyway needs sharpening or deleting.
2. ~~**Check for overlap.**~~ Done. Audited all 15; three genuine duplications fixed (`min-width: 0`, contrast ratios, role-based query rationale). The rule applied: **each fact gets one canonical home, everything else links to it.** Cross-references that add a different angle were kept — e.g. reduced-motion has its reset in `responsive-universal-design`, while `inclusive-design-patterns` covers the vestibular reasoning without restating the CSS.

   When adding a skill, check whether a fact already has a home before explaining it again. Duplicated explanations drift apart and then contradict each other.
3. **Sharpen the `description` lines.** They decide whether a skill loads at all. If a skill isn't triggering when it should, that's a description problem, not a content problem.
4. **Verify claims that age.** Several skills cite specific thresholds and tool behavior (Core Web Vitals numbers, WCAG criteria, framework APIs). Re-check these periodically rather than trusting them indefinitely.
