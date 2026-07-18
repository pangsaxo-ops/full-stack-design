---
name: anti-ai-design-patterns
description: Defending a site against scraping and automated abuse — what actually works (server-side controls, rate limiting, progressive friction), what doesn't (client-side obfuscation), and the accessibility cost of getting it wrong. Use when asked to protect content from bots or add bot resistance to a UI.
---

# Bot resistance and content protection

Start from the constraint that governs everything here: **anything rendered to a user can be extracted by a determined adversary.** The browser must decode it, so a script driving a browser can read it. The realistic goal is raising cost — making bulk automated abuse expensive enough to not be worth it — not prevention.

This matters because the alternative framing produces expensive theater. Most "anti-scraping" UI patterns cost real users significantly and cost a competent scraper about an hour.

## Client-side obfuscation doesn't work

These patterns circulate widely. They should not be implemented:

| Pattern | Why it fails | Real cost |
|---|---|---|
| **Text as images / gradient text to defeat OCR** | Modern OCR and vision models read this reliably. It was already weak against Tesseract; against a VLM it's no obstacle at all. | Invisible to screen readers, unselectable, untranslatable, unsearchable. A serious WCAG §1.4.5 failure. |
| **CSS-scrambled character order** | `document.body.innerText` after render, or a headless browser, returns the correct text. | Screen readers read the scrambled DOM order. Copy-paste produces garbage. |
| **Disabling right-click / text selection** | Trivially bypassed (devtools, view-source, JS disabled). | Breaks copy-paste for everyone, including users who rely on it for translation or assistive tooling. |
| **Invisible watermark characters** in text | Stripped by any normalization step. | Corrupts copied text; screen readers may announce artifacts. |
| **Randomized class names to break selectors** | Scrapers switch to text or structural selectors. | Breaks your own caching and user stylesheets. |

The shared flaw: they attack the **rendering layer**, which is exactly the layer the attacker also controls. And each one degrades the experience for the users you're trying to serve — disproportionately those using assistive technology.

**If asked to implement one of these, say what it costs and what it doesn't buy.** Offer the server-side alternatives below.

## What actually raises cost

Defense belongs where the attacker has no control: **your server**.

### 1. Rate limiting that reflects value

Limit by the resource being protected, not by request count alone:

- Cheap, public endpoints: generous limits
- Expensive or high-value endpoints (search, export, detail pages): tight limits
- Enumeration-shaped access patterns (sequential IDs, exhaustive pagination): tightest

Limit on a **stable identity** where possible — authenticated account, then IP, then a fingerprint as a weak last resort. IP-only limiting is easily defeated by rotating residential proxies, and blocks entire offices and carrier NATs.

### 2. Authentication before bulk access

The most effective control by a wide margin. Requiring an account to reach bulk or detail data means abuse now costs account creation, which is rate-limitable, attributable, and revocable. Most large-scale scraping targets what's available without login.

### 3. Progressive friction

Don't apply the same friction to everyone. Score risk from behavior — request velocity, access pattern shape, session age, account history — and escalate only when it's warranted:

```
low risk       → no friction
elevated       → slower responses, or a challenge on sensitive actions only
high           → CAPTCHA / proof-of-work challenge
confirmed abuse → block, with an appeal path
```

The design goal is that **the 99% of legitimate users never see friction at all**. A CAPTCHA shown to everyone is a conversion tax paid to inconvenience an adversary for thirty seconds.

### 4. Detection over blocking

Blocking teaches the adversary what triggered it, and they adapt. Detection plus a slow, quiet response (degraded data, delayed serving, silent flagging for review) is harder to iterate against — and gives you evidence for the legal and business routes, which are often the ones that actually stop commercial scrapers.

### 5. Declare intent

`robots.txt`, `ai.txt`, and Terms of Service don't stop anyone technically, but they establish intent — which is what enforcement action rests on. Cheap; do it.

## Choosing a challenge

When friction is genuinely warranted:

- **Invisible / behavioral challenges** (Turnstile, reCAPTCHA v3) — no user interaction in the normal case. Best default.
- **Proof-of-work** — costs the client CPU. Scales against bulk abuse without user interaction, but penalizes low-end devices, which correlates with less affluent users.
- **Image/text CAPTCHAs** — **now largely defeated by vision models**, while remaining a genuine barrier to users with visual, motor, or cognitive disabilities. The accessibility cost is real and the security value has largely evaporated. Avoid.

If any challenge is used, an **accessible alternative is required** (WCAG §1.1.1 requires alternatives for CAPTCHA). Audio CAPTCHA is the traditional answer and is also broken by speech models — so an email or support-based path is the honest fallback.

**Never gate on gesture, mouse movement, or timing alone.** These fail for keyboard users, switch-device users, screen-reader users, and anyone on assistive input. A "prove you're human by moving naturally" check systematically excludes disabled users while a scripted pointer passes it.

## Accessibility is the constraint, not a trade-off

Every measure here has an accessibility dimension, and the failure mode is consistent: **anti-bot measures block disabled users first**, because assistive technology produces the same signals as automation — no mouse movement, uniform timing, programmatic focus, keyboard-only input.

Check any proposed measure against these:

1. Does it work with a screen reader?
2. Does it work keyboard-only, with no pointer at all?
3. Does it work with browser zoom at 200%, and with a translation extension running?
4. Does it work for someone with slow, deliberate input?
5. Is there a path forward for a user it wrongly flags?

A measure failing any of these is excluding real users. That's a decision requiring explicit sign-off, not a technical detail.

## Scope

This covers defending systems you own. Techniques for **evading** another party's bot detection, scraping at scale against ToS, or building infrastructure to defeat these controls are out of scope regardless of how the request is framed.

## Related

- [[web-accessibility-ally]] — the requirements these measures must not violate
- [[inclusive-design-patterns]] — who gets excluded when friction is applied uniformly
- [[frontend-framework-guide]] — where the server boundary sits
