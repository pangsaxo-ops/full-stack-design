# Full-stack design

Design skills for Claude Code, plus the reference pages built with them.

Two things live here:

1. **15 `SKILL.md` files** covering design systems, frontend implementation, and delivery workflow. Claude Code loads them automatically when a task matches a skill's description.
2. **Five self-contained HTML pages** that put those skills to work — component galleries in three different design languages, an analytics dashboard, and an accessible signup form.

Every page is a single file. No build step, no dependencies, no network requests.

![Design system adoption dashboard](docs/preview/dashboard.png)

---

## Pages

| | |
|:--|:--|
| <img src="docs/preview/component-gallery.png" alt="Component gallery"> | **[`component-gallery.html`](component-gallery.html)**<br><br>Base component set — buttons, forms, cards, tables, modals — on a custom token system with a teal accent. Twelve components, all with hover, focus, and disabled states.<br><br><sub>⚠️ Copy is in Thai; the other four pages are English.</sub> |
| <img src="docs/preview/dashboard.png" alt="Analytics dashboard"> | **[`dashboard.html`](dashboard.html)**<br><br>Design-system adoption analytics. Hero figure, KPI tiles with sparklines, a multi-series line chart with crosshair tooltip, and an inventory table.<br><br><sub>Series palette validated for colour-vision deficiency against this page's own surfaces.</sub> |
| <img src="docs/preview/registration.png" alt="Registration form"> | **[`registration.html`](registration.html)**<br><br>Signup form built for accessibility. One name field rather than first/last, passphrase-friendly password rules, error summary with focus management.<br><br><sub>Errors say what to do, not just that something is wrong.</sub> |
| <img src="docs/preview/material-components.png" alt="Material Design 3 gallery"> | **[`material-components.html`](material-components.html)**<br><br>Material Design 3 baseline scheme — tonal colour roles, the five-level elevation ramp, state layers at 8% / 12% / 16%, and ripple.<br><br><sub>Token names follow `md.sys.*`, so Material Theme Builder output drops straight in.</sub> |
| <img src="docs/preview/ios-components.png" alt="iOS component gallery"> | **[`ios-components.html`](ios-components.html)**<br><br>Apple HIG — system colours that shift between appearances, Dynamic Type text styles, grouped lists with inset separators, native alert and action-sheet patterns.<br><br><sub>Laid out at phone width, because iOS components are specified for it.</sub> |

### Three design languages, side by side

The same problem — "show a set of UI components" — solved three times, each following its own system's rules rather than a shared house style.

| | Custom tokens | Material Design 3 | iOS / HIG |
|:--|:--|:--|:--|
| **Accent** | Teal `#0B6E7F` | Purple `#6750A4` | System Blue `#007AFF` |
| **Press feedback** | Background shift | Ripple + state layer | Dim to 40% opacity |
| **Corners** | 6px | Shape scale, 4→28px | Squircle (approximated) |
| **Type** | System sans | Roboto | SF Pro |
| **Elevation** | Two shadow steps | Five-level ramp | Hairlines + vibrancy |

### Light and dark

Both themes are designed, not inverted. Dark mode re-steps its values against the dark surface — Material ships a separate scheme, and iOS System Blue moves from `#007AFF` to `#0A84FF` to hold contrast on black.

| Light | Dark |
|:--|:--|
| <img src="docs/preview/material-components.png" alt="Material gallery, light"> | <img src="docs/preview/material-components-dark.png" alt="Material gallery, dark"> |

Every page respects `prefers-color-scheme` and carries an explicit toggle that overrides it in both directions.

---

## Skills

Fifteen skills, grouped by reading order. Tiers are a reading order for humans, **not** a folder structure — all 15 live flat in `.claude/skills/`.

### Tier 1 — Foundations

| Skill | Covers |
|---|---|
| **design-tokens-system** | Three-layer token architecture, theming and dark mode, when a token is justified, Tailwind/shadcn wiring |
| **design-fundamentals** | Visual hierarchy, spacing and proximity, type scales, colour roles, a procedure for critiquing a design |
| **responsive-universal-design** | Intrinsic layout before breakpoints, container queries, fluid type, touch targets, mobile viewport traps |
| **web-accessibility-ally** | Semantic HTML before ARIA, focus management, accessible forms, live regions, manual audit procedure |

### Tier 2 — Advanced

| Skill | Covers |
|---|---|
| **design-systems-architecture** | Layering, what belongs in the system, escape hatches, versioning, governance, adoption metrics |
| **component-library-mastery** | Prop API design, composition vs configuration, controlled/uncontrolled, ref forwarding, packaging |
| **css-styling-pixel-perfect** | Cascade layers and specificity, layout debugging, compositor-safe animation, matching a mockup |
| **figma-expert-workflows** | Auto layout → CSS (and where it diverges), variables as tokens, handoff review |
| **frontend-framework-guide** | Where state belongs, server/client boundary, re-render diagnosis, effects, forms |
| **anti-ai-design-patterns** | Why client-side obfuscation fails, server-side controls, progressive friction, accessibility cost |
| **inclusive-design-patterns** | Cognitive load, permanent/temporary/situational constraints, identity fields, i18n, bandwidth |

### Tier 3 — Workflow

| Skill | Covers |
|---|---|
| **design-to-dev-workflow** | What a handoff must specify beyond the happy path, reuse before building, review order |
| **deployment-devops-workflow** | Pipeline ordering and speed, environments, secrets, release automation, rollback |
| **qa-testing-visual-regression** | What to test at which level, role-based queries, the five causes of flake |
| **web-performance-optimization** | LCP/INP/CLS with their specific causes, bundle reduction, fonts and images, budgets in CI |

## Install

Skills are discovered at exactly two locations:

```bash
# Project-scoped — available in this project only
.claude/skills/<skill-name>/SKILL.md

# User-scoped — available everywhere
~/.claude/skills/<skill-name>/SKILL.md
```

To install these globally:

```bash
cp -r .claude/skills/* ~/.claude/skills/
```

Then run `/doctor` in Claude Code, or start a new session, to confirm they load.

**The directory layout is not negotiable.** Each skill must be a directory directly under `skills/`, containing a file named `SKILL.md`. Grouping them under `tier-1/`, `tier-2/` etc. prevents discovery.

## Writing a new skill

```markdown
---
name: my-skill                    # must match the directory name
description: What it covers and when to use it.
---

# My skill

…
```

The `description` is what Claude reads when deciding whether to load the skill, so it should name **both** the subject and the triggering situation. "CSS guidance" is too vague to match against; "CSS architecture and specificity — use when styles are being overridden unexpectedly or when structuring a stylesheet" is matchable.

Keep `name` identical to the directory name. A mismatch means the skill silently fails to load.

## How these are written

These are **instructions to an agent**, not course material. Each skill answers "how do I decide this?" during a task, rather than teaching a topic from scratch:

- Decision rules and diagnostic procedures over conceptual overviews
- Specific failure modes and their causes, since recognising a symptom is what triggers a fix
- Concrete numbers where standards define them (contrast ratios, target sizes), with the criterion cited so it can be verified
- No target length — each skill is as long as its content requires

## Status

All 15 skills are written (~2,000 lines). `web-accessibility-ally` and `inclusive-design-patterns` have now been exercised on a real task — they shaped the registration form's single name field, its passphrase rules, and its error handling. The remaining 13 are still first drafts, unrevised against real use.

The pages were verified by rendering them and inspecting the output, not by automated checks alone. Known gaps are documented inline in each file. See [ROADMAP.md](ROADMAP.md).

## Files

```
.
├── README.md
├── ROADMAP.md                    — what's written, what's next
├── component-gallery.html        — custom token system
├── dashboard.html                — analytics
├── registration.html             — accessible form
├── material-components.html      — Material Design 3
├── ios-components.html           — iOS / HIG
├── docs/preview/                 — screenshots used above
└── .claude/skills/
    ├── design-tokens-system/SKILL.md
    ├── design-fundamentals/SKILL.md
    └── …13 more
```
