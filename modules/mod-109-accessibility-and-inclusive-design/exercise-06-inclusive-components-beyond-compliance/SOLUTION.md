# exercise-06: Inclusive Components Beyond Compliance — Reference Solution

> Module: `mod-109-accessibility-and-inclusive-design`
> Exercise: Pick three product surfaces that meet WCAG 2.2 AA today but
> still exclude real users, and redesign each so it is **inclusive**
> by its own definition — serving people AA conformance treats as
> edge cases. Produce the redesigns, the rationale, and the review
> criteria that distinguish inclusive design from compliance design.

> Source policy note: this is a **design exercise**. All inclusive-
> design references are to published W3C and Microsoft Inclusive Design
> material (practitioner/vendor documentation, cited where used). The
> *Harbor* surfaces, personas, and specific redesigns are hypothetical
> fixtures. See [References](#6-references).

---

## 1. Solution overview

**Compliance** says: does this product meet the WCAG 2.2 AA floor?
**Inclusive design** asks: who is still excluded — by this product,
in this moment, for this task — even when the floor is met?

The two are complements, not substitutes:

- A product can meet WCAG 2.2 AA and still fail users with cognitive
  disabilities, users on intermittent networks, users on 5-year-old
  low-end devices, users with chronic pain, non-native-language
  readers, and situationally-constrained users (one-handed, bright
  sun, in a meeting, low battery).
- A product can be designed inclusively and still fail an isolated
  WCAG criterion (and then needs a conformance plan from
  `exercise-05`).

The deliverable is **three surface redesigns**. Each redesign:

1. **Names the excluded user.** A real population, not an abstract
   "all users."
2. **Shows the before/after** of the surface, with the exclusion in
   the before.
3. **Names the inclusive-design principle** that explains the
   redesign (Microsoft IDT's *Recognize exclusion / Solve for one,
   extend to many / Learn from diversity*; W3C COGA guidance).
4. **Keeps the WCAG 2.2 AA floor** — nothing is sacrificed; the
   inclusive version still passes.
5. **States what it gives up.** No redesign is free; the tradeoff is
   explicit (density, discoverability, performance, complexity).

Three surfaces chosen for Harbor:

- **S-A.** Cognitive load of the first-run "AI is reading your inbox"
  screen for users with anxiety, ADHD, or time-pressured contexts.
- **S-B.** Reading an AI summary for users with low-English-literacy
  or non-native readers.
- **S-C.** Confirming a destructive action (unsubscribe, archive a
  thread) for one-handed, chronic-pain, and tremor users who struggle
  with "hold to confirm."

---

## 2. Implementation — Worked redesigns

### 2.1 Surface A — First-run "AI is reading your inbox"

**Excluded user:** founders who are **anxious about an AI touching
their inbox** — a population that overlaps with first-time buyers of
AI products, users with generalised anxiety, users with ADHD who
disassociate during long waits, and users in contexts where they
cannot afford to be "away" (customer calls, time-limited sessions).

WCAG 2.2 AA floor is met: all text has contrast, the progress
indicator is accessible, the screen is operable by keyboard and
screen reader (`4.1.3` live region for streaming progress).

**Before (compliant but anxious-making):**

A full-screen loader: *"Harbor is analysing your inbox… 32 messages."*
A spinner. No way to see what Harbor is actually doing. No way to
interrupt. Estimated completion: unknown.

**Excluded by:** the opacity. The user has no idea whether Harbor is
reading bodies vs. metadata, whether a third party is involved, how
long it will take, and what they can do if they need to step away.
The compliance audit cannot flag this — the screen is "perceivable,
operable, understandable, robust" (POUR); the failure is semantic.

**After (inclusive redesign):**

```
┌────────────────────────────────────────────────┐
│ Reading your inbox                             │
│ ████████░░░░░░░░░░░░░░░░░░░░░░░ 8 / 32         │
│                                                │
│ What Harbor is doing right now:                │
│ ✓ Connecting (done)                            │
│ ✓ Reading subject lines (done)                 │
│ ● Reading sender and message bodies (8 / 32)   │
│ ○ Classifying (Needs eyes / Digest / Archive)  │
│                                                │
│ Harbor reads and sorts. It never sends.        │
│                                                │
│ [ Pause and finish later ]  [ What is Harbor   │
│                               reading, exactly?]│
└────────────────────────────────────────────────┘
```

Changes:

- **Explicit sub-steps.** The user sees which phase they are in. For
  anxious users, this collapses *"what is happening"* to *"this
  particular known thing is happening."*
- **A specific count** (8 / 32), not a percentage, so the user can
  gauge remaining time.
- **A pause-and-finish-later button.** Walking away is a first-class
  path, not a browser-close.
- **An inline "what is Harbor reading" disclosure.** Opens an
  explanatory overlay without leaving the flow.
- **Restated capability sentence.** *"Harbor reads and sorts. It
  never sends."* appears verbatim, matching onboarding, mod-106
  identity brief, and the EAA / NIST AI RMF transparency anchor.

**Principle applied:** *Recognize exclusion → Solve for one, extend
to many* (Microsoft IDT). Designing for anxious / ADHD users
produces a calmer, more informative experience for all users, and
makes the AI's behaviour legible — which also serves the
transparency themes of the **NIST AI RMF (`MAP 3.4`, `MEASURE 2.9`)**.

**Tradeoff:** vertical density. The screen is taller. Fast users
will see more pixels. Accepted — the one-time cost of a clearer
first-run is low; the retention cost of a scared user is high.

**Does it still pass WCAG 2.2 AA?** Yes. Progress updates fire into
an `aria-live="polite"` region at phase-change milestones (not per
message); the step list is a semantic `<ol>`; disclosure button
follows the APG disclosure pattern; buttons meet target-size.

### 2.2 Surface B — AI summary readability

**Excluded user:** users with **lower reading proficiency, dyslexia,
or who read in English as a second language.** Also users on small
screens, in low light, in a hurry. WCAG 2.2 AA does not require a
reading-grade floor; `3.1.5 Reading Level` is AAA.

**Before (compliant but inaccessible to reality):**

```
Summary: Serena Pérez of Acme Capital sent an in-depth
diligence packet encompassing financial models, LTV/CAC
assumptions, cohort retention analyses, and preliminary
term-sheet materials in anticipation of the upcoming
Series A raise.
```

Readability analysis: single long sentence; multiple nested clauses;
specialised vocabulary ("LTV/CAC," "cohort retention"); passive
constructions; dense punctuation. US 11th-grade level or higher.

**After (inclusive redesign):**

```
Summary
Serena at Acme Capital sent a diligence packet for Series A.
It includes:
• Your financial model
• Your LTV and CAC numbers
• Cohort retention charts
• A draft term sheet

► Expand full summary          ► Open definitions pane
```

Changes:

- **Short sentences.** Max 15–18 words per sentence; 2 sentences
  before the list.
- **Bulleted structure.** Visual parsing instead of linear parsing.
- **Term definitions pane.** On-demand definition of "LTV", "CAC",
  "cohort retention," "term sheet" — in plain language. The pane is
  user-toggled; it does not patronise users who know the terms.
- **Original available via disclosure.** The expert phrasing is one
  click away.

**Principle applied:** *Inclusive design is not dumbing down.*
Microsoft IDT and W3C COGA both frame readable text as reducing the
**cognitive load required to comprehend**, not reducing the
information conveyed. The defaults serve the widest audience; the
expert view is a disclosure.

**Tradeoff:** two writing passes per summary (expert + plain). The
pattern is cheap if the plain summary is generated by the same model
pipeline with a different instruction; it is expensive if humans
write both.

**Does it still pass WCAG 2.2 AA?** Yes, with upside. `3.1.3 Unusual
Words` (AAA) and `3.1.5 Reading Level` (AAA) move from AAA
aspiration to "actually met in practice" — a meaningful quality
upgrade.

### 2.3 Surface C — Destructive action confirmation

**Excluded user:** users who **cannot easily perform a sustained
"hold to confirm" gesture.** Chronic pain, tremor, dexterity
differences, low-latency switch users, nerve damage, keyboard-only
users on a trackpad.

WCAG 2.2 AA floor is met: the "hold to confirm" has a keyboard
equivalent, target size is ≥ 24×24, no colour-only signal. It is
**compliant**. It is **exclusionary**.

**Before (compliant but painful):**

> Click **and hold** for 3 seconds to unsubscribe from this thread.
> Release to cancel.

The gesture is widely used because it reduces accidental
unsubscribes. For users with tremor or chronic pain, a 3-second
hold is a sustained micro-motion that can be physically impossible
or painful. For keyboard users, "hold Enter for 3 seconds" is
non-standard and poorly supported across AT.

**After (inclusive redesign):**

Two alternatives presented at the confirmation step:

```
┌───────────────────────────────────────────────────┐
│ Unsubscribe from "Weekly product memo"?           │
│                                                   │
│ This will move all future messages to Archive.    │
│ You can undo this within 15 days from Settings.   │
│                                                   │
│   [ Yes, unsubscribe ]     [ Cancel ]             │
│                                                   │
│   Need to confirm with more care?                 │
│   [ Type UNSUBSCRIBE to confirm ]                 │
└───────────────────────────────────────────────────┘
```

Changes:

- **Default: single-click confirm** with a prominent cancel.
  Explicit, discoverable, works for every input modality.
- **Reversibility stated inline.** "Undo within 15 days" is the
  real safeguard; a difficult gesture is not.
- **Opt-in high-care alternative.** For users who *want* extra
  friction (fear of mistakes in multi-tab work), typing a word is
  available — and it works without gesture duration.
- **No hold-to-confirm.** Removed entirely.

**Principle applied:** *Solve for permanent, address temporary and
situational* (Microsoft IDT). A one-handed user with a baby in the
other arm is temporarily in the same position as a user with a
permanent dexterity difference. A gesture that requires sustained
fine motor control excludes both.

**Tradeoff:** higher theoretical rate of accidental clicks on the
confirm button. Mitigated by (a) the undo window, (b) placement
(the button is on the right, destructive-styled, not pre-focused),
and (c) tracking the accidental-confirm rate in telemetry — if it
rises above baseline, revisit.

**Does it still pass WCAG 2.2 AA?** Yes, and improves on `2.5.7
Dragging Movements` (WCAG 2.2 AA) and `2.5.4 Motion Actuation`
(WCAG 2.1 AA) — neither technically applies to hold-to-confirm, but
the inclusive version is cleaner against both.

### 2.4 Review checklist and one-pager

> **Harbor — Inclusive Components Pass 1 v0.1**
>
> **Three surfaces redesigned:** first-run loader (S-A), AI summary
> (S-B), destructive-action confirmation (S-C).
>
> **Excluded populations named:** anxious / ADHD users during first
> run; non-native / dyslexic / low-reading-proficiency users on AI
> summaries; chronic-pain / tremor / one-handed users on
> confirmations.
>
> **Principles applied:** Microsoft IDT "Recognize exclusion," "Solve
> for one, extend to many," "Solve for permanent, address temporary
> and situational"; W3C COGA (readable text, low cognitive load).
>
> **Tradeoffs stated:** vertical density (S-A); two writing passes
> (S-B); accidental-click risk (S-C), mitigated by undo.
>
> **Floor preserved:** each redesign still passes the WCAG 2.2 AA
> audit from `exercise-01` — no AA regression.
>
> **Telemetry hooks:** completion rate on S-A loader screen;
> expand-definitions-pane rate on S-B; accidental-confirm rate on
> S-C.
>
> **Re-review trigger:** any new population surfaced in user research
> (`mod-102`) that is excluded by a currently-compliant surface.

---

## 3. Validation steps

A reviewer validates each redesign in ~15 minutes:

1. **Excluded user named** — a real population with named
   characteristics (anxiety / dyslexia / chronic pain / etc.), not
   "some users."
2. **Compliance baseline stated** — the before passes WCAG 2.2 AA;
   if not, this is a compliance fix, not an inclusive redesign.
3. **Specific principle cited** — Microsoft IDT or W3C COGA guidance
   named with the principle text.
4. **Before/after artefact** — a sketch, screen, or structured
   text that can be read against the before version.
5. **Tradeoff declared** — the redesign gives up something; "no
   tradeoffs" means the tradeoff has been hidden.
6. **AA preserved** — the inclusive version still passes
   `exercise-01` audit criteria; name the ones that matter.
7. **AI-specific lens applied** where relevant — redesigns on AI
   surfaces include a check against transparency / trust (NIST AI
   RMF `MAP 3.4`, `MEASURE 2.9`).
8. **Telemetry hook stated** — how will we know if the redesign
   works? A guess on behaviour is not evidence.
9. **Re-review trigger** — what new user-research or production
   signal would cause us to revisit this surface?
10. **No patronising defaults** — plain-language versions are the
    default, with expert versions on demand, not the other way
    around (treating plain language as a settings-page concession
    signals that the "real" product is for expert readers).

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Three distinct surfaces** chosen, each with a distinct exclusion | |
| ★2 | **Excluded user population** named for each (not "some users") | |
| ★3 | **Compliance baseline** stated: before passes WCAG 2.2 AA | |
| ★4 | **Inclusive-design principle** cited (Microsoft IDT or W3C COGA) with the principle text | |
| ★5 | **Before/after artefact** present per surface | |
| ★6 | **AA preserved** — redesigned version still passes relevant WCAG criteria | |
| 7 | **Tradeoff declared** per surface | |
| 8 | **AI-specific lens** applied on AI-output surfaces | |
| 9 | **Telemetry hook** named per surface | |
| 10 | **Re-review trigger** per surface | |
| 11 | **Plain-language default** — not an opt-in afterthought | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise:
18–22 pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Treating "inclusive" as a synonym for "accessible."** Fix:
   inclusive design starts where WCAG stops. A surface can meet AA
   and still exclude. Name the exclusion first.
2. **Universal design claims.** "This works for everyone." Fix: no
   single design works for everyone. Name who you are solving for
   and what you are giving up for other users.
3. **Patronising plain-language defaults.** "We added a simple
   mode for less-sophisticated users." Fix: plain language is the
   default; expert language is the disclosure. Microsoft IDT and
   W3C COGA agree.
4. **Adding complexity without evidence.** A three-panel disclosure
   on every screen "to help cognitive load." Fix: redesign is
   evidence-driven; each disclosure has a telemetry hook and a
   re-review cadence.
5. **AA regression.** The inclusive version breaks a compliance
   criterion the compliant version had. Fix: re-run the relevant
   `exercise-01` criteria after each redesign.
6. **Hold-to-confirm "for safety."** Fix: safety comes from
   reversibility (undo), confirmation state, and recoverable
   outcomes, not from exclusionary gestures.
7. **"Reading level should match our brand voice."** Brand voice
   and reading grade are different dimensions. Fix: brand voice
   (per `mod-106 exercise-01`) is *how*; reading grade is *at what
   literacy level*. Both can coexist.
8. **No telemetry.** Inclusive redesigns become decorative without
   measurement. Fix: completion rate, time-to-complete, error rate,
   opt-out rate — pick one and watch it.
9. **Solving for a persona nobody on the team represents.** Fix:
   schedule small-N research (`mod-102`) with people in the named
   excluded population; the designer is not their proxy.
10. **Treating inclusive-design work as a one-time project.** Fix:
    inclusive design is a continuous surface-by-surface practice.
    Each release should close at least one exclusion.

---

## 6. References

### Official standards and framework material

- **W3C WCAG 2.2** — the AA floor each redesign preserves.
  <https://www.w3.org/TR/WCAG22/>

- **W3C Cognitive Accessibility User Research and Issue Papers
  (COGA Task Force)** — guidance on cognitive and learning
  disabilities, reading levels, memory, attention.
  <https://www.w3.org/WAI/cognitive/> and the "Making Content Usable
  for People with Cognitive and Learning Disabilities" W3C Note
  <https://www.w3.org/TR/coga-usable/>.

- **W3C WAI "Accessibility, Usability, and Inclusion"** — W3C
  position paper distinguishing accessibility, usability, inclusion.
  <https://www.w3.org/WAI/fundamentals/accessibility-usability-inclusion/>

- **NIST AI Risk Management Framework (AI RMF 1.0)** — surfaces that
  reveal model behaviour (loader, summary) tie to the framework's
  transparency themes (`MAP 1.1` intended purpose; `MAP 3.4` and
  `MEASURE 2.9` traceable/explainable outputs).
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** —
  cross-module pointers; inclusive-design work does not invoke
  specific security rules, but surfaces that invite paste-arbitrary-
  content carry ML01–ML04 handling obligations referenced in
  mod-109 generally.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Practitioner / vendor material (not W3C standards)

- **Microsoft Inclusive Design Toolkit** — the three principles
  ("Recognize exclusion," "Solve for one, extend to many," "Learn
  from diversity") and the "permanent / temporary / situational"
  framing used above. Vendor practitioner material, not a W3C
  standard. <https://inclusive.microsoft.design/>

- **Google Material Design — Inclusive Design** — practitioner
  guidance consistent with the Microsoft IDT model.
  <https://m3.material.io/foundations/accessible-design>

### Local exercise context

- "Surface A/B/C," the telemetry hooks, the undo-window value, and
  the specific *Harbor* personas are hypothetical fixtures continuous
  with `mod-102`, `mod-103`, `mod-106`.
- "Beyond compliance," "plain-language default," and the three-surface
  structure are founding-stage practitioner conventions used here as
  working tools, not W3C vocabulary.
- Any population-prevalence claim (e.g., "X% of users have dyslexia")
  must be re-verified against a cited source before external use;
  none has been quoted in this reference solution to avoid
  unverified metrics.
