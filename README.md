# Design skills for Claude Code

A set of `SKILL.md` files covering design systems, frontend implementation, and delivery workflow. Claude Code loads them automatically when a task matches a skill's description.

**Status: all 15 written** — 2,025 lines. First draft; not yet revised against real use. See [ROADMAP.md](ROADMAP.md).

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

**The directory layout is not negotiable.** Each skill must be a directory directly under `skills/`, containing a file named `SKILL.md`. Grouping them under `tier-1/`, `tier-2/` etc. prevents discovery — the tiers in ROADMAP.md are a reading order, not a folder structure.

## What's written

### Tier 1 — Foundations ✅

| Skill | Covers |
|---|---|
| **design-tokens-system** | Three-layer token architecture, theming and dark mode, when a token is justified, Tailwind/shadcn wiring, auditing hardcoded values |
| **design-fundamentals** | Visual hierarchy, spacing and proximity, type scales, color roles, a procedure for critiquing a design |
| **responsive-universal-design** | Intrinsic layout before breakpoints, container queries, fluid type with `clamp()`, touch targets, mobile viewport-unit traps |
| **web-accessibility-ally** | Semantic HTML before ARIA, focus management, accessible forms, live regions, manual audit procedure |

### Tier 2 — Advanced ✅

| Skill | Covers |
|---|---|
| **design-systems-architecture** | Layering, what belongs in the system, escape hatches, versioning, governance, adoption metrics |
| **component-library-mastery** | Prop API design, composition vs configuration, controlled/uncontrolled, ref forwarding, packaging |
| **css-styling-pixel-perfect** | Cascade layers and specificity, layout debugging, compositor-safe animation, matching a mockup |
| **figma-expert-workflows** | Auto layout → CSS (and where it diverges), variables as tokens, handoff review, limits of generated code |
| **frontend-framework-guide** | Where state belongs, server/client boundary, re-render diagnosis, effects, forms |
| **anti-ai-design-patterns** | Why client-side obfuscation fails, server-side controls, progressive friction, accessibility cost |
| **inclusive-design-patterns** | Cognitive load, permanent/temporary/situational constraints, identity fields, i18n, bandwidth |

### Tier 3 — Workflow ✅

| Skill | Covers |
|---|---|
| **design-to-dev-workflow** | What a handoff must specify beyond the happy path, reuse before building, review order, closing the loop |
| **deployment-devops-workflow** | Pipeline ordering and speed, environments, secrets, release automation, safe rollout and rollback |
| **qa-testing-visual-regression** | What to test at which level, role-based queries, the five causes of flake, keeping visual diffs useful |
| **web-performance-optimization** | LCP/INP/CLS with their specific causes, bundle reduction, fonts and images, budgets in CI |

## How these are written

These are **instructions to an agent**, not course material. Each skill is written to answer "how do I decide this?" during a task, rather than to teach a topic from scratch. That shapes the content:

- Decision rules and diagnostic procedures over conceptual overviews
- Specific failure modes and their causes, since recognizing a symptom is what triggers a fix
- Concrete numbers where standards define them (contrast ratios, target sizes), with the criterion cited so it can be verified
- No target length — each skill is as long as its content requires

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

## Files

```
.
├── README.md      — this file
├── ROADMAP.md     — what's written, what's next, and why certain metrics aren't tracked
└── .claude/
    └── skills/
        ├── design-tokens-system/SKILL.md
        ├── design-fundamentals/SKILL.md
        ├── responsive-universal-design/SKILL.md
        ├── web-accessibility-ally/SKILL.md
        └── …11 more
```
