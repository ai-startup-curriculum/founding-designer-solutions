# exercise-01: Landing Page Hero and Conversion Pattern — Reference Solution

> Module: `mod-111-marketing-site-and-content-design`
> Exercise: Design a founding-stage landing page hero and the conversion
> pattern beneath it — the smallest surface that lets a stranger decide in
> ~15 seconds whether to keep reading, and the smallest set of decisions a
> founding designer can defend to the team on day one.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* product (continuous with `mod-103` and
> `mod-106`). All quoted copy, cohort sizes, and funnel numbers are
> fixture — they are illustrative, not measured, and the exercise is to
> reproduce the reasoning, not to inherit the numbers. Accessibility
> and AI-honesty constraints are tied to the official sources in
> [References](#6-references).

---

## 1. Solution overview

A founding-stage landing hero has one job: in the first viewport, a visitor
who has never heard of the product must be able to tell

1. **what it is** (category and shape — "an AI inbox assistant," not "a
   platform"),
2. **who it is for** (so the wrong visitor can leave with dignity), and
3. **what happens next** if they want it (one primary action, one
   secondary).

Everything else — social proof, feature teasers, pricing, logos — is a
*conversion pattern* that sits beneath the hero. The hero is a single
promise; the conversion pattern is the scaffolding that makes the promise
checkable without demanding the visitor's email.

For an AI product, the hero carries one more load-bearing constraint:
**it must not overclaim capability**. A landing page that implies the
model can do more than it can will burn trust with the first user who
tries the demo, and it will fail NIST AI RMF `MAP 1.1` (intended purpose
is understood and documented) and `MEASURE 2.6` (users are informed of
model limits) — see [References](#6-references). Marketing copy is a
model-governance surface, not a cosmetic surface.

The deliverable for this exercise is a **landing page hero + conversion
pattern design brief** with four parts:

1. **The hero block** — above-the-fold headline, subhead, primary CTA,
   secondary CTA, visual, and a one-line audience disqualifier.
2. **The conversion pattern** — the ordered set of sections that follow
   the hero and let a visitor verify the hero promise without talking to
   sales.
3. **A honesty rubric** — the three AI-specific guardrails every piece of
   copy on the page must pass.
4. **An accessibility and performance floor** — the pre-committed
   non-negotiables (WCAG 2.1 / 2.2, Core Web Vitals, motion-reduction)
   the page must meet at ship time, not as a post-launch audit.

This brief is the single page a founding designer hands to the rest of
the team (founder, engineer, copywriter, contractor) so that they can
build and iterate on the landing page without re-arguing the frame every
week.

---

## 2. Implementation — Worked answer (Harbor)

### 2.1 Pass 1 — The hero block

Input: the positioning paragraph from `mod-106 exercise-01`.

> *For seed-stage founders who lose two hours a day to inbox triage, Harbor
> is an AI inbox assistant that reads mail the way a trusted chief-of-staff
> would: it shows you only what needs your eyes today and quietly handles
> the rest. Unlike full-automation tools, Harbor never sends on your
> behalf without your read.*

Translated into a hero block:

| Hero element | Content | Decision rationale |
|---|---|---|
| **Eyebrow** (optional) | *AI inbox assistant for founders.* | Names the category and the audience in six words. Lets a wrong-fit visitor leave at the top of the page. |
| **Headline** | *Only the mail that needs your eyes today.* | One promise, seven words, past the "is this another AI inbox" filter in a glance. Avoids feature vocabulary ("summarizes," "prioritizes") that invites comparison shopping. |
| **Subhead** | *Harbor reads your inbox, hands you a short list, and quietly handles the rest. It never sends on your behalf.* | Carries the *chief-of-staff* metaphor (mod-106 exercise-01), names the capability floor ("never sends"), and sets the trust contract before a CTA click. |
| **Primary CTA** | *Try Harbor with your own inbox* (button, `signal/brand`). | High-intent, specific, and reversible — a founder knows exactly what they are agreeing to. Avoids "Get Started" (generic) and "Request a demo" (sales friction before value). |
| **Secondary CTA** | *See how it decides →* (text link, `ink/body`). | Low-commit route to the "how it decides" section — the honesty surface. Visitors who are skeptical of AI products need this path first; forcing them into a trial is worse conversion, not better. |
| **Visual** | A single still frame of the triage view: four mail cards with a one-line "why" under each. No video autoplay. | Shows the product, not a glowing abstract concept. Autoplaying video fights `prefers-reduced-motion` (WCAG 2.3.3) and Core Web Vitals (CLS/LCP). |
| **Disqualifier line** (one small line below CTA) | *Built for seed-stage founders (team ≤ 20). Not an enterprise mail gateway.* | Lets the wrong-fit visitor leave in the first 15 seconds. Saves sales time and prevents a cohort of wrong-fit trial accounts from skewing activation metrics. |

Notes:

- The hero does **not** include logos of VC firms or press mentions.
  Founding-stage trust is built on *what the product does*, not on
  "As seen in." Logos go into the conversion pattern below, not above
  the fold.
- The hero does **not** use the word *"intelligent"*. It names a
  concrete behavior (*reads*, *hands*, *handles*, *never sends*).
- Headline length target: ≤ 10 words, ≤ 60 characters. The subhead
  carries the nuance.

### 2.2 Pass 2 — The conversion pattern (sections below the hero)

A visitor who scrolls past the hero is asking one of three questions:
*how does this actually work*, *is this real*, or *is this for me*.
The conversion pattern answers those questions in order, before pricing
or signup is asked for again.

| Order | Section | Load-bearing content | Why it is in this position |
|---|---|---|---|
| 1 | **How it decides** | Three mail examples with the signals Harbor used. Each example shows the *why* string ("Flagged because Serena (Acme Capital) is marked as an investor") and the confidence label. | Directly answers the skeptical-visitor question. Earns the right to show features next. Also the honesty surface — if the page were only going to have one section below the hero, this would be it. |
| 2 | **Who it is for** | One paragraph naming the cohort (seed-stage founders, team ≤ 20, inbox volume ≥ 80/day) plus a short "if this is not you" line. | Doubles the disqualifier. A visitor who read past the hero has invested attention; now is the point to tell them explicitly whether to keep going. |
| 3 | **What Harbor will not do** | Four short bullets — never sends on your behalf; does not train on your mail; does not integrate outside Gmail/Google Workspace on day one; is not a CRM. | The negative-space section. For an AI product it is a conversion tool, not a hedge. Visitors who have been burned by overclaiming AI tools convert here. |
| 4 | **How it works** (mechanics) | Three steps with illustrations — connect, train on a week, triage. One sentence per step. | Mechanics after story, not before. The visitor already believes the promise; this just makes the ask concrete. |
| 5 | **Social proof** | Two-to-four short quotes from pilot users (named, with role and company). Not a wall of VC logos. | Named, specific quotes outperform logo walls for founder-targeted products. Fixture quotes here are placeholders; real quotes require written opt-in. |
| 6 | **Pricing preview** | A single plan at this stage, flat monthly price, 14-day trial, one-click cancel. One line about what is not included. | Founding-stage pricing is a decision, not a page. Full pricing is `mod-110 exercise-02`; here we preview to remove ambiguity, not to upsell. |
| 7 | **Final CTA + honest footer** | Same primary CTA as the hero; footer with the capability-floor sentence *"Harbor reads and sorts. It never sends."* and links to Security, Privacy, Status, Changelog. | Repeats the trust contract at the bottom; keeps the capability-floor sentence consistent between onboarding, settings, footer, and OG card (see `exercise-05`). |

Fixture numbers used above (~80 mail/day, two-hour triage loss,
14-day trial) are illustrative. Replace with measured numbers from
your own cohort research (mod-102) before shipping.

### 2.3 Pass 3 — The AI-honesty rubric

Every headline, subhead, CTA, and section header on the page must pass
these three checks. If any single string fails, rewrite the string
before shipping.

1. **Capability honesty.** The copy must not state or imply a capability
   the product does not have. Test: can you point at the model behavior
   that implements the claim? If "Harbor understands your priorities"
   is written but the model only looks at sender identity and a
   recency rule, rewrite it to "Harbor learns who you reply to."
   Grounded in NIST AI RMF `MAP 1.1` (intended purpose) and `MEASURE 2.6`
   (users are informed of system limits).
2. **Uncertainty honesty.** Any claim about accuracy must either name
   the measurement window and dataset, or be phrased qualitatively
   without a number. *"Correctly categorizes 98% of founder mail"* with
   no dataset named is a NIST AI RMF `MEASURE 2.3` violation. Rewrite
   to *"Correctly categorizes ~9 of 10 mails in our 10-founder
   pilot"* (if that is the measured number), or omit the claim.
3. **Error-recovery honesty.** The page must acknowledge, at least
   once, what happens when the model gets it wrong. The *"How it
   decides"* or *"What Harbor will not do"* section is the natural
   home; the footer is a backup. Visitors who have been burned by
   over-confident AI products look for this section; its absence is
   itself a signal. Grounded in NIST AI RMF `MANAGE 2.2` (mechanisms
   to maintain user trust) and OWASP ML Top 10 `ML01`
   (input-manipulation surface that users should be told about).

### 2.4 Pass 4 — Accessibility and performance floor

These are pre-committed before layout and copy decisions; the team
treats them as constraints, not QA checks.

- **Contrast (WCAG 2.1 SC 1.4.3 / 1.4.11).** Body text ≥ 4.5:1
  against its surface; large text ≥ 3:1; non-text UI (CTA borders,
  focus rings) ≥ 3:1. Inherit the `ink/*` and `surface/*` token
  pairings from `mod-106 exercise-04`.
- **Keyboard order (WCAG 2.1 SC 2.4.3).** Tab order follows reading
  order: skip-to-content → primary CTA → secondary CTA → section 1
  → ... → final CTA → footer. Verify by tabbing through with no
  mouse.
- **Reduced motion (WCAG 2.1 SC 2.3.3).** No autoplay video or
  scroll-triggered animation when `prefers-reduced-motion: reduce`
  is set. The hero visual must be a still frame in that mode.
- **Focus visibility (WCAG 2.1 SC 2.4.7, WCAG 2.2 SC 2.4.11).** All
  CTAs and links have a visible focus ring; the ring is not hidden
  by a custom `outline: none` reset. WCAG 2.2 raises this to focus
  *appearance* (`2.4.11`) — the visible focus indicator must not be
  entirely obscured by other content.
- **Alt text.** Every informative image has alt text; the hero
  product-screenshot alt is the same sentence as the subhead (so a
  screen-reader user gets the hero promise even if the image fails
  to load). Decorative images use `alt=""`.
- **Performance budgets.** Largest Contentful Paint (LCP) ≤ 2.5s on
  4G; Interaction to Next Paint (INP) ≤ 200ms; Cumulative Layout
  Shift (CLS) ≤ 0.1. The hero image is `width`/`height` attributed
  and uses `loading="eager"` (it is the LCP element); below-the-fold
  images are `loading="lazy"`. These are the Google Core Web Vitals
  thresholds — see [References](#6-references).
- **Language and semantics.** `<html lang="en">`, one `<h1>` (the
  hero headline), landmarks (`<header>`, `<main>`, `<footer>`),
  `<button>` for the CTA (not a `<div>` with a click handler).

---

## 3. Validation steps

A reviewer can validate a landing page hero + conversion pattern brief
in ~20 minutes using this sequence:

1. **Fifteen-second test (hero).** Show the hero block to someone who
   has never seen the product. Can they answer *what is it*, *who is
   it for*, and *what happens if I click*? If any one answer is
   wrong or missing, rewrite the hero before touching the sections
   below.
2. **Disqualifier test.** Is there one sentence on the hero that
   lets the wrong-fit visitor leave with dignity? If not, add it.
3. **Honesty rubric pass.** Walk every string on the page through
   the three AI-honesty checks (§2.3). Rewrite any failing string.
4. **Capability-floor consistency.** The capability-floor sentence
   ("*Harbor reads and sorts. It never sends.*") appears verbatim in
   onboarding, settings, footer, and OG card (`exercise-05`). Check
   all four surfaces; divergence is a bug.
5. **Section-order check.** Is *How it decides* the first section
   below the hero? If features or logos come first, reorder. The
   honesty surface outranks the feature surface at founding stage.
6. **Accessibility floor.** Run an axe-core / Lighthouse accessibility
   scan; verify contrast via WebAIM Contrast Checker or Figma's
   Contrast plugin. All issues of severity ≥ "serious" are fix-before-
   ship.
7. **Reduced-motion check.** Toggle `prefers-reduced-motion: reduce`
   in DevTools and reload. Any autoplay or scroll-triggered animation
   in that mode is a WCAG 2.3.3 violation.
8. **Keyboard-only run.** Navigate the whole page with Tab / Shift-Tab
   / Enter only. If the primary CTA cannot be activated without a
   mouse, fail.
9. **Core Web Vitals.** Run Lighthouse on mobile; LCP / INP / CLS must
   each sit at or under the thresholds in §2.4.
10. **Non-goals test.** Point at three sections that are *not* on the
    page (typical bloat: a wall of VC logos, a comparison table versus
    competitor X, a mid-page newsletter capture). Each omission should
    be explainable; silent omission is fine, silent *inclusion* of
    feature cruft is the common failure mode.

A hero + conversion pattern that passes tests 1–4 and 6–8 is defensible
to ship. Test 3 is the most commonly failed criterion for AI products.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass — a 0
on a starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Hero headline** names the product shape in ≤ 10 words, without feature vocabulary or empty intensifiers ("intelligent," "powerful," "next-gen") | |
| ★2 | **Audience disqualifier** is present in the hero and in the first section below it | |
| ★3 | **Primary CTA** is specific and reversible; a visitor knows what they are agreeing to before they click | |
| ★4 | **Capability-floor sentence** is present verbatim in hero/subhead, footer, and OG card, and names what the product *will not do* | |
| 5 | **Conversion pattern** opens with *How it decides* (the honesty surface) before features, logos, or pricing | |
| ★6 | **AI-honesty rubric** — every string on the page passes capability, uncertainty, and error-recovery checks | |
| 7 | **Social proof** is named-quote, not logo-wall; quotes have role, company, and opt-in traceability | |
| 8 | **Pricing preview** is one plan, one price, one line of exclusions; full pricing deferred to `mod-110 exercise-02` | |
| ★9 | **Accessibility floor** — contrast, focus, keyboard, reduced-motion, alt-text all meet WCAG 2.1 / 2.2; the brief names the specific SC numbers it inherits | |
| 10 | **Performance budget** — LCP / INP / CLS targets named, hero image dimensioned and eager-loaded, below-fold images lazy-loaded | |
| 11 | **Non-goals** — the brief names which sections are intentionally *not* on the page | |
| 12 | **Metaphor discipline** — the central metaphor from `mod-106 exercise-01` is used to decide one or more copy / layout choices here, not re-introduced as a theme | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 20–24
pass, 14–19 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Feature-headline.** The hero says "Automate your inbox with AI."
   Fix: name a specific promise ("Only the mail that needs your eyes
   today"), not a category sentence anyone could write.
2. **Overclaim without a measurement.** "99% accurate" with no dataset,
   model version, or evaluation window named. Fix: either name the
   measurement or drop the number. NIST AI RMF `MEASURE 2.3`.
3. **No disqualifier.** The page tries to be for everyone, so no
   visitor identifies strongly. Fix: name the cohort in the hero and
   the "who it is for" section; let the wrong-fit visitor leave.
4. **Logo wall above the fold.** VC / press logos before the product
   shows what it does. Fix: logos (if any) go in the social-proof
   section, not above the fold; named user quotes outperform logos
   for founder-targeted products.
5. **Autoplay video for the hero.** Catches the eye, fails `prefers-
   reduced-motion`, blows up LCP, and prevents a screen-reader user
   from understanding the promise. Fix: use a still frame with alt
   text, link an optional short demo video below.
6. **Generic CTAs.** "Get Started," "Learn More," "Sign Up Free." Fix:
   the CTA is a sentence a visitor can agree to — *Try Harbor with
   your own inbox*; *See how it decides*.
7. **No honesty surface.** The page has features, pricing, social
   proof, but no section that says how the model makes a decision and
   what happens when it is wrong. Fix: make *How it decides* the first
   section below the hero.
8. **Capability-floor drift.** The footer says *"It never sends,"* but
   the hero subhead says *"Harbor replies for you."* Fix: pick one
   capability floor and repeat it verbatim across all surfaces
   (hero, footer, onboarding, OG card).
9. **Contrast failure in dark-mode hero gradient.** Designers often
   build the hero in light mode, then recolor for dark mode and lose
   ink-on-surface contrast. Fix: run the dark-mode hero through the
   same WCAG 1.4.3 check before shipping; use the token pairings from
   `mod-106 exercise-04`.
10. **Missing alt on the hero screenshot.** A screen-reader user lands
    on the page and hears "image." Fix: the hero screenshot's alt text
    is a sentence that carries the hero promise.
11. **Pricing hidden behind a sales call.** "Contact us for pricing."
    At founding stage, this costs far more conversions than it saves
    in deal size. Fix: surface a single flat price; "contact sales"
    is a growth-stage affordance.
12. **Comparison-table bait.** A big table comparing the product
    against two named competitors. Fix: comparison is a GTM artifact,
    not a landing page artifact at founding stage; it invites
    feature-matching and wrong-fit visitors.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. Used above for `MAP 1.1` (intended purpose is
  understood), `MEASURE 2.3` (performance is evaluated on representative
  data), `MEASURE 2.6` (users are informed of system limits), and
  `MANAGE 2.2` (mechanisms to maintain user trust). Relevant to every
  claim on an AI product landing page.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C
  Recommendation, 2018) and 2.2 (W3C Recommendation, 2023). Specific
  success criteria referenced: `1.4.3` (contrast minimum), `1.4.11`
  (non-text contrast), `2.3.3` (animation from interactions), `2.4.3`
  (focus order), `2.4.7` (focus visible), and WCAG 2.2 `2.4.11`
  (focus not obscured). <https://www.w3.org/TR/WCAG21/> and
  <https://www.w3.org/TR/WCAG22/>

- **Core Web Vitals** (Google / web.dev / Chrome team). LCP ≤ 2.5s,
  INP ≤ 200ms, CLS ≤ 0.1 are the "good" thresholds. These are
  documented thresholds, not the exercise's invention; verify the
  current numbers against web.dev before shipping, as thresholds have
  been revised (INP replaced FID in March 2024).
  <https://web.dev/articles/vitals>

- **OWASP Machine Learning Security Top 10** — community project
  cataloguing ML-specific security risks. Referenced for `ML01`
  (input-manipulation surface) as context for why the "What Harbor
  will not do" section explicitly names data-handling scope.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for AI Systems).
  Referenced here as context: marketing copy that invites users to
  paste unbounded content into an AI product inherits reconnaissance /
  prompt-injection surface from ATLAS tactics; the "What Harbor will
  not do" section is the brand-side pre-commitment that constrains
  what that surface looks like. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Hero," "subhead," "conversion pattern," and "disqualifier" are
  practitioner marketing-site vocabulary. The exercise treats them as
  working tools, not standards.
- The *Harbor* scenario, the quoted positioning paragraph, cohort
  sizes, team composition, and pilot-user quotes are hypothetical
  fixtures continuous with the `mod-103` and `mod-106` worked
  examples. They are not claims about a real company.
- Illustrative conversion-funnel numbers (two-hour triage loss, 80
  mails/day, 14-day trial) are placeholders, not measurements.
  Replace with cohort-research numbers from `mod-102` before
  shipping.
