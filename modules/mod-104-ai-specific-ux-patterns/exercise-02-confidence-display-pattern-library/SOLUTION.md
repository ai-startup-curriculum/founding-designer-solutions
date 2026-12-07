# exercise-02: Confidence Display Pattern Library — Reference Solution

## 1. Solution overview

AI products expose confidence in one of four ways: badly (raw number — `0.83`), timidly (never — "the model just says what it thinks"), inconsistently (different vocabulary in every surface), or well (a small, named library of treatments with rules for when to use each). This exercise asks the designer to build the well-formed version: a pattern library of confidence displays, with named treatments, selection rules, accessibility notes, and anti-patterns.

The library below defines **eight confidence treatments** (with when-to-use rules), **three display dimensions** (visual weight, verbal register, interactive depth), and a decision tree for choosing the right treatment per surface. It covers categorical classifications, scalar predictions, ranked lists, generative text, and agentic action — five output shapes that need different treatments.

A founding designer owns three things in this library: calibration (does the number mean what we show it to mean?), vocabulary (does the user read "bold chip" and know what that means?), and action gating (what the UI *does* at each confidence band, not just what it *shows*). The library below is organized around those three.

Standards ties: NIST AI RMF MEASURE 2.3 (model calibration and monitoring) and MEASURE 2.9 (explainability) are the direct connections. OWASP ML Security Top 10 and MITRE ATLAS inform the anti-pattern list where miscalibrated confidence enables adversarial inputs to drive high-confidence wrong actions.

Worked example scenario: **Harbor**, the hypothetical AI inbox-triage product carried from mod-103 / mod-104 exercise-01. All metrics are hypothetical and labeled as such.

---

## 2. Worked answer or implementation — the confidence display pattern library

### 2.1 Core principles (the three things the library enforces)

1. **Calibration before display.** A confidence number that is not calibrated against outcomes is a stage prop. Before shipping any confidence surface, the product must show that displayed-confidence correlates with observed-accuracy at the shown band. NIST AI RMF MEASURE 2.3.
2. **Vocabulary before number.** Users read labels and shapes, not logits. The library defines a small vocabulary (Confident / Likely / Unsure / Won't guess) and a small shape set (bold / outlined / dashed / icon-only). Numbers may appear on hover, never as the primary surface for non-expert users.
3. **Action before display.** The UI's *behavior* at each confidence band is the real decision. What is shown is secondary to what is done — routed, gated, previewed, blocked. If the only thing confidence does is change a chip style, the library is cosmetic.

### 2.2 The eight treatments

Each treatment has: name, output shape it applies to, when to use, visual pattern, verbal pattern, action gating, accessibility note, calibration requirement.

#### T1 — Bold label (categorical, high confidence)

- **Applies to**: a single categorical output (classification, routing, tag).
- **When to use**: the model's confidence is above the production threshold (e.g., ≥ 0.85 for Harbor's Investor / Customer / Press labels) *and* the calibration curve shows observed accuracy ≥ the stated threshold in the trailing 30-day window.
- **Visual**: solid-fill chip, full-weight text, primary color.
- **Verbal**: bare label — "Investor." No hedging.
- **Action gating**: the label drives routing (hide in Other, surface in digest, etc.) without a user confirmation step.
- **Accessibility**: color is not the only signal — the solid-fill shape is itself the "confident" marker, so users who cannot distinguish the color still read the weight. Screen reader: "Investor label, confident."
- **Calibration requirement**: trailing-30 precision ≥ the threshold on live data; visible on hover for debug / admin.

#### T2 — Outlined label (categorical, moderate confidence)

- **Applies to**: same as T1.
- **When to use**: confidence is in the middle band (e.g., 0.70–0.85).
- **Visual**: outlined chip, medium-weight text, primary color.
- **Verbal**: label + hedge — "Likely Investor."
- **Action gating**: label drives routing *with* a reversibility window (24h undoable). Does not trigger irreversible downstream actions.
- **Accessibility**: shape change (outline vs. fill) is the primary signal; color is secondary.
- **Calibration requirement**: observed accuracy in this band ≥ 0.70 trailing-30.

#### T3 — Question mark (categorical, low confidence)

- **Applies to**: same as T1.
- **When to use**: confidence is below the production threshold (< 0.70 for Harbor).
- **Visual**: dashed chip, question-mark prefix, muted color.
- **Verbal**: "Not sure — want to label it?"
- **Action gating**: **no routing**. The item stays in a "Needs your eyes" queue. This is the safety floor; T3 never triggers an action the user did not explicitly take.
- **Accessibility**: dashed outline and ? prefix are both non-color signals.
- **Calibration requirement**: trailing-30 accuracy need not be reported here — the band is defined as "below the threshold at which we act."

#### T4 — Range or interval (scalar prediction)

- **Applies to**: a scalar output (an ETA, a price estimate, a numeric prediction).
- **When to use**: the model emits a point estimate and the system can produce an interval (parametric, bootstrapped, quantile, or conformal).
- **Visual**: center number + range bracket — "3–7 min" or "~$42 (±8)."
- **Verbal**: the range *is* the hedge; no separate adjective needed.
- **Action gating**: downstream UI respects the range, not the midpoint — e.g., a scheduler using "3–7 min" must reserve 7 minutes of buffer, not 3.
- **Accessibility**: range is text, not just a visual bar.
- **Calibration requirement**: the stated interval must contain the observed value at approximately its nominal coverage rate (e.g., an 80% interval should contain truth ~80% of the time over the trailing window). This is standard interval-calibration, closely related to conformal-prediction coverage. NIST AI RMF MEASURE 2.3.

#### T5 — Ranked list with weights (top-K)

- **Applies to**: a ranked output (top-5 search results, suggested replies, candidate labels).
- **When to use**: the model emits a ranked list and the user will pick from it.
- **Visual**: ordered list, first item at higher visual weight, items below rendered at descending weight; each item carries a small relative-weight bar (not raw scores).
- **Verbal**: the first item carries no hedge; items below carry a comparative hedge if margin to the top is small — "close second."
- **Action gating**: single-click accepts any item in the list; accepting a non-top item is logged for ranking learning.
- **Accessibility**: order is semantically meaningful in markup (`<ol>`); weight bars have text-equivalent values.
- **Calibration requirement**: the top-1 is right at the stated top-1 accuracy rate on trailing-30 data; margin-of-top-1 vs. top-2 is predictive of top-1 correctness (if not, the margin signal is a stage prop).

#### T6 — Highlight-the-uncertain (generative text)

- **Applies to**: a generated paragraph, email draft, summary, or long-form answer.
- **When to use**: the model produces text that mixes high-confidence (verbatim-from-source) tokens with model-generated tokens that could be hallucination (names, numbers, dates, dollar amounts, claims).
- **Visual**: generated text is default-weight; model-introduced *entities* that do not appear verbatim in the source material are **lightly underlined**. Hover reveals source span or "No direct source — written by Harbor from context."
- **Verbal**: no inline hedging in the text itself (hedging-every-sentence is unreadable); hedging is in the underline and the hover.
- **Action gating**: before send, the preview shows an "N introduced entities, none traced to the source" counter. If the count is above zero, the Send control shows "Review N items" and the entities must be visited.
- **Accessibility**: underline is not color; screen reader announces "unsourced entity: 3pm Tuesday" when it encounters an underlined span.
- **Calibration requirement**: span-level hallucination detection must have an AUC above a documented floor; the library states the floor in a "known limits" surface so users know the underline is itself probabilistic.
- **Ties**: directly addresses mod-104 exercise-03 (hallucination and citation UX) — T6 is the display side of that pattern.

#### T7 — Confirm-before-act (agentic / tool-call)

- **Applies to**: an AI-initiated action (send a mail, book a meeting, modify a file, call an external API).
- **When to use**: whenever the model decides to *do* something in the world. This treatment is **not** optional for irreversible actions.
- **Visual**: a preview panel with the full action payload, the confidence of each parameter (sender, recipient, time, body), and an explicit "Send" control. No implicit accept-on-timeout.
- **Verbal**: "Harbor will send this reply to [recipient] with subject [X] at [when]. Review and send."
- **Action gating**: the gate itself *is* the treatment. High confidence shortens the review (fewer entities to verify); low confidence lengthens it (preview surfaces more parameters by default). Confidence never collapses the preview entirely.
- **Accessibility**: focus lands on the primary review region; the Send control is not reachable by Enter until focus has moved through the preview.
- **Calibration requirement**: parameter-level confidence is calibrated separately — a model that is well-calibrated on "label" may be poorly calibrated on "extracted time."
- **Ties**: NIST AI RMF MANAGE 2.2 (incident response); MITRE ATLAS tactics around model-mediated action. See exercise-05 (refusal and safe-completion) for the sibling case where the agent declines.

#### T8 — Silent downgrade (catastrophic uncertainty)

- **Applies to**: any output shape where confidence collapses below usable (model refused, model errored, calibration drifted, upstream data missing).
- **When to use**: when the system cannot meet even the T3 floor — not that confidence is low, but that confidence is unreliable.
- **Visual**: no chip, no label. The surface reverts to pre-AI state. A small, persistent "Harbor is not labeling [reason]" banner appears above the affected region.
- **Verbal**: honest cause — "Harbor hasn't labeled new mail since 10:14 — model is updating. You'll get labels back within an hour."
- **Action gating**: AI-driven affordances are disabled, not hidden. The user sees that something is off.
- **Accessibility**: banner is announced to screen readers on appearance (`role="status"`, polite).
- **Calibration requirement**: the trigger conditions for silent downgrade are themselves a monitored metric — latency, calibration drift, upstream data staleness. NIST AI RMF MANAGE 4.1 (post-deployment monitoring).

### 2.3 Dimensional model — pick a treatment by three axes

| Axis | Values | Notes |
|---|---|---|
| **Output shape** | Categorical / Scalar / Ranked / Generative / Agentic | Drives the choice between T1–T3, T4, T5, T6, T7. |
| **Confidence band** | High (above production threshold) / Mid (reversibility OK) / Low (do nothing) / Collapsed (silent downgrade) | Drives the choice *within* the output shape (T1 vs. T2 vs. T3; T7 payload depth; T8 trigger). |
| **Reversibility of downstream action** | Reversible / Reversible within window / Irreversible | Drives whether T1 can auto-act, or whether T7 is mandatory regardless of confidence. Irreversible actions always require T7. |

### 2.4 Decision tree (when a designer is choosing)

```
Is the output acted on autonomously?
├─ No, user picks from alternatives     → T5 (ranked list with weights)
└─ Yes
   Is the output text (generative)?
   ├─ Yes                               → T6 (highlight the unsourced)
   └─ No
      Is the output a number / scalar?
      ├─ Yes                            → T4 (range / interval)
      └─ No
         Is the output a categorical label?
         ├─ Yes
         │  ├─ Above production threshold  → T1 (bold)
         │  ├─ Reversibility OK            → T2 (outlined)
         │  └─ Below threshold             → T3 (question mark, do not route)
         └─ Is it an action (tool call, send, book)?
            ├─ Yes                        → T7 (confirm before act)
            └─ System cannot meet T3 floor → T8 (silent downgrade with reason)
```

### 2.5 Worked example — the Harbor inbox applied

- **Inbox classification** (categorical, reversible within 24h): T1 / T2 / T3 by confidence band. T3 holds the mail in "Needs your eyes."
- **Digest "N mails summarized" counter** (scalar): T4 counter with a `±` only if the digest is still building.
- **Suggested replies** (ranked list, user picks): T5 — three candidate drafts with a thin weight bar, top candidate pre-focused.
- **Reply draft preview** (generative): T6 — unsourced entities (dates, numbers, names) underlined with hover source; "N introduced entities" counter on the Send control.
- **Send reply** (agentic, irreversible): T7 — full preview, Send gated; T7 is required *regardless* of model confidence because sending mail is irreversible.
- **Model update window** (catastrophic uncertainty): T8 — banner, affordances disabled, honest cause.

### 2.6 Design-system entry — how this ships

- A single `Confidence` component in the design system exposes `treatment: T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8`, `score`, `band`, `reason`.
- Products choose a treatment by shape + band + reversibility — the library enforces that `onlyCalibrated` treatments cannot render until a calibration check passes.
- All verbal strings are in a single `confidence.strings.json` file so the vocabulary is unified across surfaces.
- All treatments have a storybook / gallery entry with example data and the calibration-requirement note visible to engineering.

### 2.7 Decision rationale (stakeholder-facing paragraph)

> We built a confidence library of eight treatments covering five output shapes (categorical, scalar, ranked, generative, agentic) and four confidence bands (high, mid, low, collapsed). The library enforces three invariants: confidence must be calibrated before it is shown (NIST AI RMF MEASURE 2.3), it must be expressed in a vocabulary the user reads (chip style, hedge word, underline — not a raw number as the primary surface), and it must gate the action, not just the display. T7 (confirm-before-act) is mandatory for any irreversible action regardless of confidence, which is the single most important rule in the library because it is where high-confidence model error does the most harm. T8 (silent downgrade) is the other mandatory treatment and it exists so that the product can honestly say "I don't know" rather than guess with no label at all.

---

## 3. Validation steps

A reviewer validates a confidence library in ~45 minutes:

1. **Calibration test.** Does the library require a calibration check *before* a treatment renders? If a `Confident` chip can appear when the underlying model's trailing-30 accuracy is 0.62, the chip is a stage prop.
2. **Output-shape coverage.** Does the library cover all five output shapes (categorical, scalar, ranked, generative, agentic)? Libraries that cover only categorical miss the shapes where the biggest failure modes live (T6 generative, T7 agentic).
3. **Band coverage.** For each shape, are the four bands (high, mid, low, collapsed) handled? Missing "collapsed" (T8) is the most common gap.
4. **Vocabulary test.** Is there a single vocabulary (words + shapes) applied across surfaces, or does each surface invent its own words?
5. **Action-gating test.** Does each treatment specify what the system *does* at that band, not only what it shows? A library where confidence only changes styling is cosmetic.
6. **Irreversibility rule.** Is there a rule that T7 (confirm-before-act) is mandatory for irreversible actions regardless of confidence? If not, the library permits auto-send on high-confidence hallucination.
7. **Accessibility test.** Is color never the only signal? Does each treatment have a shape, a verbal hedge, and a screen-reader announcement?
8. **Hover vs. primary.** Are raw numbers kept to hover / admin, never promoted to the primary surface for non-expert users?
9. **Standards tie-in.** Does the library cite MEASURE 2.3 / 2.9, and connect T7 and T8 to incident response and post-deployment monitoring (MANAGE 2.2 / 4.1)?
10. **Component / design-system fit.** Is there a single component with a prop API that engineers can adopt, not a loose list of CSS patterns?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Calibration is a gate** — treatments cannot render without a documented calibration requirement | |
| ★2 | **All five output shapes** covered (categorical, scalar, ranked, generative, agentic) | |
| ★3 | **Collapsed band (T8)** covered — the library can say "I don't know" | |
| 4 | **Vocabulary is unified** — chip styles and hedge words are defined once and reused | |
| ★5 | **Action gating is specified** per treatment, not only visual style | |
| ★6 | **Irreversible actions require T7** regardless of confidence | |
| 7 | **Accessibility** — color is never the only signal; each treatment has non-color encoding | |
| 8 | **Raw numbers** are hover / admin only, not primary surface for non-expert users | |
| 9 | **Standards tie-in** — NIST AI RMF MEASURE 2.3 / 2.9 and MANAGE 2.2 / 4.1 referenced | |
| 10 | **Design-system entry** — a component API, not a collection of CSS patterns | |
| 11 | **Hallucination treatment (T6)** present for generative outputs with unsourced-entity marking | |
| 12 | **Decision tree** or equivalent selection rule lets a designer pick a treatment without asking the author | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Shipping the number.** `0.87` is not a confidence display; it is a reveal of a model internal. Non-expert users do not calibrate against decimals. Translate to chip style + hedge word; keep the number on hover.
2. **Styling without gating.** Chip changes color but the system still routes the mail. The treatment is cosmetic; users will learn to ignore the color.
3. **Missing the collapsed band.** When the model is down, the UI often shows "Confident" chips on stale data. T8 exists to fail honestly.
4. **Color-only encoding.** Green / yellow / red fails for color-vision-deficient users. Combine with shape (fill / outline / dashed) and verbal hedge.
5. **Over-hedging generative text.** Underlining every sentence or inserting "possibly" before every clause destroys readability. T6 marks the *entities* (dates, numbers, names) that would not appear verbatim in the source; the prose stays unhedged.
6. **Auto-accept on high confidence.** "Above 0.95 we just send it." A high-confidence hallucination is still a hallucination; irreversible actions require T7 regardless of the score.
7. **Different vocabulary per surface.** "Confident" in the inbox, "High" in the digest, "Strong" in the reply preview. Pick one vocabulary and apply it everywhere.
8. **Scalar point estimates with no interval.** A number without an interval is overstated confidence. T4's interval is the hedge.
9. **Ranked list with raw scores next to items.** "0.42, 0.38, 0.11" is noise. A thin weight bar or a comparative word is enough.
10. **Treating calibration as a one-time ship.** Calibration drifts. The library must tie confidence rendering to a live calibration monitor (MANAGE 4.1). A once-calibrated treatment becomes a once-honest treatment.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used above for MEASURE 2.3 (model calibration and monitoring), MEASURE 2.9 (explainability and interpretability), MANAGE 2.2 (incident response — T7 action gating), and MANAGE 4.1 (post-deployment monitoring — T8 trigger conditions and calibration drift). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks. Referenced for the anti-pattern where a miscalibrated high-confidence output becomes the vector by which adversarial or injected inputs drive wrong actions. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems). Referenced for the model-mediated action threat classes that T7 (confirm-before-act) is designed to gate. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- T1–T8 are the library's working treatment names, used to give engineers a shared vocabulary; they are not an industry taxonomy.
- The decision tree, the dimensional model (shape × band × reversibility), and the "calibration as a gate" invariant are design patterns introduced here, not referenced standards.
- The Harbor scenario and all metrics, bands, and worked thresholds are hypothetical and labeled as such.
