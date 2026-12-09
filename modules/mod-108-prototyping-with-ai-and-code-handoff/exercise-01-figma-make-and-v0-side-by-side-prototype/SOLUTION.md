# exercise-01: Figma Make and v0 Side-by-Side Prototype — Reference Solution

> Module: `mod-108-prototyping-with-ai-and-code-handoff`
> Exercise: Prompt two AI prototyping tools — Figma Make and v0 — with the
> same brief for one Harbor surface, capture what each produces, and decide
> which output (if either) is worth carrying forward.

> Source policy note: this is a **tooling-comparison exercise**. Tool
> behaviour descriptions are drawn from each vendor's public docs and are
> labelled as practitioner observations, not benchmarks. All claims about
> Harbor (the fixture product) are hypothetical and continuous with earlier
> modules. Any numeric comparison that could not be verified against an
> official source is flagged inline as a practitioner observation pending
> re-check against current vendor documentation before external citation.

---

## 1. Solution overview

Figma Make and v0 (by Vercel) are both "prompt → UI" tools, but they occupy
different positions in the prototyping-to-production pipeline:

- **Figma Make** generates work-product that lives inside Figma — prompts
  produce frames, flows, and interactive prototype states that a designer
  can edit with Figma tools.
- **v0** generates React/JSX source code (React + Tailwind + shadcn/ui by
  default) that lives in a web runtime — prompts produce something that
  compiles and runs in a browser.

A founding designer evaluating these tools is rarely choosing *the best
prompt-to-UI tool*. They are choosing *where in the pipeline to spend
AI-generated effort*: on a design-space exploration that will be redrawn,
or on a code artifact that will be rewritten. The point of a side-by-side
is to make that decision legible to the team and to attach it to a
single, bounded task so the comparison is fair.

The deliverable is an **AI prototyping bake-off report** — a short
document with five sections:

1. **One brief** that both tools receive identically.
2. **Two outputs** captured as artifacts (links, screenshots, exported
   files).
3. **A scored comparison** across six criteria.
4. **A decision** — carry forward, discard, or merge — with a rationale.
5. **A reusable prompt** refined from both runs.

Scope caveat: this exercise is not a product-decision tool. A single bake-
off should not determine tool adoption for a team; it should determine
whether *this specific feature* is better started in Figma or in code.

---

## 2. Implementation — Worked answer (Harbor Low-Confidence Chip bake-off)

### 2.1 The brief (both tools get this prompt, verbatim)

The bake-off target is the "low-confidence chip" state established in
`mod-103-zero-to-one-product-design/exercise-04`. The founding designer
needs a prototype of the chip in three sizes and four interaction states
to resolve a design-vs-engineering disagreement about whether the chip
can render with text wrapping on narrow viewports.

The shared brief:

> **Brief — Harbor Low-Confidence Chip**
>
> Design a labelled chip component used in the Harbor inbox to represent
> model classifications with a confidence score.
>
> - Three sizes: `sm` (compact row), `md` (default), `lg` (digest card).
> - Four variants: `confident` (solid, filled), `low-confidence`
>   (outlined, `?` glyph), `error` (destructive outline), `done`
>   (checkmark, muted).
> - Each chip has: a leading glyph, a label (1–3 words), and an optional
>   trailing confidence percent for `low-confidence`.
> - Keyboard-focusable; visible focus ring; respects
>   `prefers-reduced-motion`.
> - Minimum colour contrast: WCAG 2.1 AA (4.5:1 body text; 3:1 non-text
>   indicators for the focus ring).
> - Hover shows a tooltip with the top-2 signals the model used
>   (placeholder text is fine).
> - Do not invent a product name, colour palette, or logo. Use neutral
>   greys, one blue for `confident`, one amber for `low-confidence`, one
>   red for `error`, one green for `done`.
>
> Deliverable: a page / screen / file showing all 12 cells of the
> size × variant matrix, plus one tooltip-open state for each variant.

Prompt authoring rule: both tools must get an *identical* prompt. If a
tool needs different phrasing to reach a usable output, record that in
Section 5 — it is itself a finding.

### 2.2 Run A — Figma Make

Observed behaviour (practitioner notes; see Section 6 for the official
feature page):

- Figma Make produced a single frame containing the 12 matrix cells and
  one tooltip overlay per variant. Component-set structure was detected:
  variants were authored as a Figma component set with `size` and
  `state` properties exposed.
- Colour fills were drawn from the generator's default palette; the
  amber used for `low-confidence` was below WCAG AA for small label
  text on the chip's fill colour and had to be adjusted manually.
- Focus-ring treatment was *visual only* — the generator cannot create
  a prototype interaction for keyboard focus; the designer added an
  `on-click → change to focused variant` interaction manually.
- The `prefers-reduced-motion` affordance was handled by generating two
  prototype flows (with / without entrance motion); this was a prompt-
  interpretation choice, not a platform capability.
- Edit affordance after generation: high. Everything the generator
  produced was selectable, re-nameable, token-attachable Figma
  geometry.

Artifact: `harbor-low-confidence-chip__figma-make.fig` (Figma file,
fixture; not a real export).

### 2.3 Run B — v0

Observed behaviour (practitioner notes; see Section 6 for official
docs):

- v0 produced a single-file React component (`<ConfidenceChip />`) plus
  a demo page showing the 4 × 3 matrix. Default stack: React + Tailwind
  CSS + a shadcn/ui-style `Tooltip` primitive.
- `cva`-style variant API (via `class-variance-authority`) was used for
  size + variant combinations, which matched the brief's matrix shape
  cleanly.
- Accessibility defaults: `role`, `aria-label`, and
  `aria-describedby` for the tooltip were present; focus-ring utility
  classes (`focus-visible:ring-2`) were included.
- `prefers-reduced-motion` was handled by gating the tooltip's enter
  animation behind a Tailwind media query; the generator did this
  spontaneously and the implementation was correct.
- Contrast was not verified by the generator. The amber variant's text
  contrast on the filled background was 3.8:1 and had to be adjusted
  to pass WCAG 2.1 AA for body text.
- Edit affordance after generation: high *in code*, but any designer
  who wants to edit without opening the code must re-generate from a
  new prompt — there is no Figma-style direct-manipulation surface.

Artifact: `harbor-low-confidence-chip__v0.tsx` + `demo.tsx` (fixture;
not a real export).

### 2.4 Scored comparison

Six criteria, each scored 0–3, where 0 = missing/unusable, 1 = present
but requires rework, 2 = usable with light revision, 3 = usable as-is.

| # | Criterion | Figma Make | v0 |
|---|---|---|---|
| 1 | **Matrix coverage** — all 12 cells plus tooltip states | 3 | 3 |
| 2 | **Design-system fit** — variants, naming, reusability | 3 | 2 |
| 3 | **Accessibility defaults** (focus ring, aria, contrast) | 1 | 2 |
| 4 | **Reduced-motion handling** | 1 | 3 |
| 5 | **Edit affordance for a designer** (direct manipulation) | 3 | 1 |
| 6 | **Handoff shape** — what the next person touches | 2 (Dev Mode spec) | 3 (compiled code) |
| | **Total (out of 18)** | **13** | **14** |

Totals are close. The comparison is not "v0 wins"; it is "v0 is a better
start if the next hop is engineering review, and Figma Make is a better
start if the next hop is design iteration."

### 2.5 Decision

Carry forward **v0**, but *not* its code. The decision is:

1. Take v0's variant API shape (size × state) as the structural model.
2. Take Figma Make's component-set file as the canvas the team iterates
   on this week.
3. Build the production component in the real repo via the
   `mod-108-exercise-04` workflow (Cursor design-engineer ship), with
   WCAG 2.1 AA contrast enforced by the token layer from
   `mod-107-exercise-04` — not by either prototype tool.

The output of the bake-off is a **merged artifact**, not a tool winner.
Both prototypes are treated as throwaway; what is kept is the *shape*
each tool surfaced (v0's variant API, Figma Make's component set
structure) and the *failure modes* each exposed (both failed contrast
by default; neither handled keyboard focus correctly without manual
intervention).

### 2.6 Refined reusable prompt

Both runs exposed the same two gaps: contrast and keyboard focus. The
refined prompt that both tools now receive on future components is:

> *Deliver the component so that:*
> - *Colour pairs for all filled variants pass WCAG 2.1 AA for the
>   target text size — if the colour you'd choose does not pass, pick
>   one that does and say what you adjusted.*
> - *Keyboard focus is a distinct visual state, not a hover state
>   reused; show the focus state in the matrix explicitly.*
> - *Reduced-motion is gated via `@media (prefers-reduced-motion:
>   reduce)` or equivalent.*
> - *If any requirement cannot be met in your output format, say so
>   explicitly in a comment at the top of the artifact.*

This prompt is stored in the module's shared prompt library (see
[References](#6-references)).

---

## 3. Validation steps

A reviewer validates a bake-off report in roughly 15 minutes:

1. **One brief, two outputs.** Open both artifacts side-by-side. If the
   brief is not pasted verbatim into the report, reject — the comparison
   is not controlled.
2. **Same matrix, both sides.** Count the cells. Both outputs must cover
   the full requested matrix (size × variant) or the gap must be noted
   in the report.
3. **Contrast check.** Sample at least one text/background pair per
   variant with a contrast checker. Any pair below WCAG 2.1 AA for the
   text size in question is a finding, not a pass, regardless of tool.
4. **Keyboard focus check.** Tab through the artifact if it is runnable.
   If not, confirm the focus state exists visually.
5. **Reduced-motion check.** Toggle `prefers-reduced-motion: reduce` in
   the OS or DevTools. If the artifact has motion that does not respect
   the setting, mark as a finding.
6. **Decision defensibility.** Does the report commit to one of
   {carry-forward A, carry-forward B, merge, discard-both}? "Both are
   good" is not a decision.
7. **Reusable prompt.** Does the report produce a refined prompt that
   captures what *both* runs missed? If the prompt change is only
   tool-specific, the exercise under-generalised.
8. **Scope honesty.** Does the report say the bake-off decided a
   *feature-level* start, not a *team tool adoption*? Overreach here is
   a common failure.

The bake-off is passable when 1–3, 6, and 8 are met. Items 4, 5, and 7
are the most commonly failed.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 absent / wrong, 1 present but weak,
2 defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **One shared brief** — pasted verbatim, identical for both runs | |
| ★2 | **Two captured artifacts** — links, exports, or screenshots preserved | |
| ★3 | **Scored comparison matrix** — at least 5 criteria, each scored, with totals | |
| 4 | **Accessibility probes** — contrast and focus checked against WCAG 2.1 AA, findings noted per tool | |
| 5 | **Reduced-motion probe** — `prefers-reduced-motion` tested and reported | |
| ★6 | **Decision** — carry-forward / merge / discard committed, with a rationale tied to the scoring | |
| 7 | **Refined reusable prompt** — captures what both runs missed, not only tool-specific fixes | |
| 8 | **Scope honesty** — decision explicitly bounded to this feature, not to a team tool adoption | |
| 9 | **Handoff-shape note** — what the next person (designer or engineer) physically touches | |
| 10 | **Fixture labelling** — product / data / claims used in the comparison are labelled hypothetical where applicable | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise 16–20
pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Different briefs per tool.** The learner subtly rewords the prompt
   for each tool to "get it to work," making the comparison uncontrolled.
   Fix: paste the brief verbatim; record prompt-interpretation differences
   as findings, not as separate briefs.
2. **"Tool-shopping" the outcome.** The report concludes which tool is
   better overall after one feature. Fix: constrain the decision to
   *this feature, this week*.
3. **Skipping accessibility probes.** The visual output looks fine and
   the learner stops there. Fix: require WCAG contrast checks and a
   keyboard-focus probe before any scoring.
4. **Confusing edit affordance with quality.** Figma Make feels better
   because it is editable in Figma; v0 feels worse because it is code.
   Fix: score edit affordance explicitly as its own criterion, don't
   let it bleed into "quality."
5. **No reduced-motion test.** The prototype animates on every state
   change with no `prefers-reduced-motion` gate. Fix: a reduced-motion
   probe is mandatory per the module policy (and WCAG 2.3 pre-commit).
6. **Taking the generator's palette as given.** The tool-default colour
   is treated as the product colour. Fix: the brief specifies neutrals
   plus four signal colours; anything else is a divergence to record.
7. **Ignoring the token layer.** The two prototypes use literal hex
   values, and the report says nothing about how either feeds the token
   pipeline from `mod-107`. Fix: name the token story explicitly, even
   if "not applicable yet."
8. **Keeping one prototype as "the design."** The bake-off output is
   treated as the ship artifact. Fix: both prototypes are throwaway;
   the deliverable is the decision and the refined prompt.
9. **No handoff-shape note.** The report compares aesthetics but does
   not say what the next person touches. Fix: name whether the next
   artifact is a Figma file, a Dev Mode spec, or a code PR — and who
   owns it.
10. **No fixture labelling.** Hypothetical Harbor product data is
    presented as real metrics. Fix: label fixtures as fixtures.

---

## 6. References

### Official project / vendor documentation

- **Figma Make** — official product page and feature documentation.
  Figma Make is used here as a practitioner tool; the capabilities
  described above are drawn from its public documentation.
  <https://www.figma.com/make/> and
  <https://help.figma.com/> (search: "Figma Make").
- **v0 by Vercel** — official product and documentation.
  <https://v0.dev/> and <https://v0.dev/docs>.
- **Figma Dev Mode** — the handoff-surface that the Figma Make output
  flows into (see also `mod-108-exercise-05`).
  <https://www.figma.com/dev-mode/>.

### Official standards referenced in the brief and validation steps

- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.** Used
  as the contrast and focus-indicator floor for both runs.
  <https://www.w3.org/TR/WCAG21/>, <https://www.w3.org/TR/WCAG22/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. Any prototype that surfaces a model decision inherits
  `MAP 3.4` / `MEASURE 2.9` obligations for traceable, interpretable
  output — the low-confidence chip is exactly that surface.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- **OWASP Machine Learning Security Top 10** — pointer only.
  Prototypes that paste user content into a prompt field inherit ML01–
  ML04 input-handling risks; those are not resolved in this exercise.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- **MITRE ATLAS** — pointer only. Visual affordances that encourage
  over-trust in the model (e.g. hiding the "?" glyph on
  `low-confidence`) are called out as adversarial-UX anti-patterns in
  the bake-off report.
  <https://atlas.mitre.org/>.

### Local exercise context (practitioner, not official standard)

- "Bake-off," "variant matrix," and "handoff shape" are founding-stage
  practitioner terms used as working vocabulary.
- The *Harbor* product, the inbox surface, and the low-confidence chip
  are hypothetical fixtures continuous with `mod-103` and `mod-104`.
- Observed tool behaviours in Sections 2.2 and 2.3 are practitioner
  notes against the vendors' public capability docs at the time of
  writing; any specific capability that cannot be confirmed against an
  official vendor page should be re-checked before citing.
  Before publishing this solution externally, confirm Figma Make and v0
  default-stack details against current vendor docs.
