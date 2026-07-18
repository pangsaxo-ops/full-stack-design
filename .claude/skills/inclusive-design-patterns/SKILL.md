---
name: inclusive-design-patterns
description: Design decisions beyond WCAG conformance — cognitive load, temporary and situational constraints, internationalization, and inclusive content. Use when a design passes accessibility checks but is still hard to use, or when building for a wide or international audience.
---

# Inclusive design

Accessibility conformance and inclusive design are different problems. A form can satisfy every WCAG success criterion and still be unusable for someone with ADHD, someone on a slow connection, or someone whose name doesn't fit the field validation.

[[web-accessibility-ally]] covers conformance — the measurable floor. This covers the decisions above it.

## Permanent, temporary, situational

The framing that makes this concrete: every constraint has a much larger population than the permanent-disability figure suggests.

| Constraint | Permanent | Temporary | Situational |
|---|---|---|---|
| Vision | blind | eye infection, dilation | bright sunlight, cracked screen |
| Motor | limb difference | broken arm, sprain | holding a baby, on a train |
| Hearing | deaf | ear infection | loud café, no headphones |
| Cognitive | learning disability | concussion, medication | exhausted, distracted, stressed |

Designing for one-handed use serves people with a permanent limb difference **and** everyone holding a phone on a crowded bus. This is why inclusive design isn't a minority accommodation — the situational population is nearly everyone, some of the time.

The practical consequence: **design for the constrained case as the default**, not as an alternate mode.

## Cognitive load

The most under-addressed area, and it affects everyone — more acutely for people with ADHD, dyslexia, anxiety, autism, or simply someone using your product while tired.

Design decisions that reduce it:

- **One primary action per screen.** Multiple competing calls to action force a decision that costs energy. See hierarchy in [[design-fundamentals]].
- **Never rely on memory across steps.** Show the previously entered value; don't ask the user to recall it. A checkout that hides the address on the payment step forces recall for no reason.
- **Chunk long forms**, showing progress. Fourteen fields at once reads as overwhelming; the same fourteen across three labeled steps does not.
- **Make consequences legible before commitment.** "Delete" should say what will be deleted and whether it's recoverable.
- **Allow undo instead of demanding confirmation.** Confirmation dialogs get dismissed reflexively and interrupt everyone; undo protects the person who erred without taxing the person who didn't.
- **Don't impose time limits.** Where unavoidable (security), allow extension. Someone using switch access or a screen magnifier can need many times longer for the same task.

### Language

- Target roughly a **grade 8–9 reading level** for interface copy. This isn't condescension — it's what a stressed expert also reads fastest.
- **Front-load the point.** "Payment failed — update your card" beats "Due to an issue processing your payment method, we were unable to…"
- **Avoid idiom and metaphor.** They're a barrier for non-native speakers, some autistic users, and machine translation simultaneously.
- **Say what to do**, not just what happened. Every error should contain the next action.

## Dyslexia and reading

- **Left-align body text.** Justified text creates uneven word spacing and vertical "rivers" that break tracking.
- **Line length 45–75 characters** — the single biggest readability lever.
- **Line height ~1.5** for body text.
- **Never all-caps for long text.** It removes word-shape cues that fluent readers rely on.
- **Don't ship a "dyslexia font" toggle.** Research doesn't support specialized fonts outperforming a well-set standard sans-serif. Effort is better spent on spacing, contrast, and line length — which help everyone.

## Motion and vestibular

Beyond honoring `prefers-reduced-motion` ([[responsive-universal-design]]):

- **Parallax and large background motion** trigger nausea and dizziness in people with vestibular disorders. Treat as opt-in, never default.
- **Autoplaying video and carousels** must be pausable (WCAG §2.2.2 for anything over 5 seconds).
- **Avoid motion that fills much of the viewport.** Large-area movement is the trigger; small transitions rarely are.
- **Nothing may flash more than three times per second** (§2.3.1) — this is a seizure risk, not a preference.

## Names, addresses, and identity

Validation is where systems most often tell people they don't exist:

- **Names**: allow apostrophes, hyphens, spaces, accents, non-Latin scripts, single-word names, and very long names. Don't require a "last name". Don't enforce a minimum length above 1.
- **Don't split into first/last** unless you genuinely need them separately — many cultures don't order names that way. One "full name" field plus an optional "what should we call you?" covers more people and asks less.
- **Addresses**: don't require a postcode or "state" — many countries have neither. Avoid US-shaped forms for a global audience.
- **Gender**: don't ask unless it's needed for a stated purpose. If asked, include options beyond binary and a prefer-not-to-say.
- **Phone numbers**: accept any format and normalize server-side. Rejecting a valid number over spaces or a `+` is a self-inflicted failure.

## Internationalization

Decisions that are cheap upfront and expensive to retrofit:

- **Text expands.** German and Finnish commonly run 30–40% longer than English. Fixed-width buttons designed to English copy will overflow or truncate.
- **Use logical CSS properties** (`margin-inline-start`, not `margin-left`) — RTL support becomes near-free instead of a rewrite. See [[css-styling-pixel-perfect]].
- **Never concatenate translated strings.** Word order differs across languages; `"You have " + n + " items"` is unlocalizable. Use full parameterized strings with plural rules (ICU MessageFormat) — plural forms range from one form to six by language.
- **Don't encode meaning in color alone across cultures.** Red means loss in Western markets and gain in several East Asian ones.
- **Format dates, numbers, and currency with `Intl`**, never by hand. `03/04` is ambiguous across locales; `Intl.DateTimeFormat` isn't.

## Bandwidth and device

Assumptions worth removing:

- **Test on a throttled connection** (Slow 4G) and a mid-range Android device, not just a fast laptop. This is often the median user, not an edge case.
- **Make the core task work before all JS loads.** A page that shows nothing until a large bundle parses is broken on a slow connection.
- **Watch data cost.** Autoplay video and high-resolution imagery are expensive on metered plans.

## Reviewing for inclusion

Beyond the conformance audit:

1. **Read the copy aloud.** Jargon, idiom, and buried leads become obvious.
2. **Complete the main task one-handed on a phone**, thumb only.
3. **Try to enter awkward-but-real data** — a one-word name, an apostrophe, a non-US address, a 60-character surname.
4. **View at 200% zoom on a phone-sized viewport.**
5. **Throttle to Slow 4G** and check the task is still completable.
6. **Count the decisions** the user must make to finish. Ask which are actually necessary.

## Related

- [[web-accessibility-ally]] — the conformance floor beneath this
- [[design-fundamentals]] — hierarchy and reducing what competes for attention
- [[responsive-universal-design]] — reduced motion, zoom, touch targets
- [[anti-ai-design-patterns]] — who gets excluded when friction is applied uniformly
