# exercise-06: AI-Prototype Quality Audit Rubric — Reference Solution

> Module: `mod-108-prototyping-with-ai-and-code-handoff`
> Exercise: Author the single rubric a founding designer uses to audit
> any AI-generated prototype — regardless of which tool produced it —
> before it enters the handoff pipeline from `exercise-05`.

> Source policy note: this rubric is a practitioner synthesis. Where it
> cites capability or accessibility floors, those floors are grounded
> in official standards (W3C, NIST, OWASP, MITRE). Where it cites
> founding-stage practice, it is labelled as practitioner vocabulary.
> All Harbor content is hypothetical fixture. Any statement that
> cannot be grounded is flagged inline as a practitioner observation
> pending re-check against the source's current material.

---

## 1. Solution overview

Exercises 01 through 04 each produce a prototype. Exercise 05 governs
how a design moves into code. This exercise supplies the **audit
rubric** that gates the transition — the one tool a founding designer
uses to decide whether an AI-generated prototype is good enough to
hand off, and if not, exactly why it isn't.

The rubric has three design goals:

1. **Tool-agnostic.** It works on a Figma Make frame, a v0 React
   file, a Lovable deployment, a Framer page, a Cursor-generated
   component, or a napkin sketch. If the rubric reads differently
   depending on the tool, it is pandering to the tool.
2. **AI-specific.** It explicitly scores the surfaces where AI
   products fail — capability honesty, confidence treatment, error
   repair, data-use affordances, trust-amplification anti-patterns.
   A generic UX rubric will miss these.
3. **Short.** A rubric that does not fit on one page is not used.
   Everything below fits in roughly 20 scored criteria across 7
   dimensions.

Deliverable: the full rubric as a worked audit of a Harbor prototype,
plus the blank auditor template and the gap-finding heuristics.

Scope caveat: this rubric is not a product-quality rubric. It judges
*prototype readiness for handoff*. A prototype can pass this rubric
and still be the wrong feature; that is upstream (`mod-102`,
`mod-103`).

---

## 2. Implementation — Worked answer (the rubric and a Harbor audit)

### 2.1 The rubric (one page)

Seven dimensions. Each dimension has 2–4 scored criteria. Each
criterion scores 0–2 (0 absent / wrong, 1 present but weak, 2
defensible). Criteria marked (★) are **must-pass**: any 0 on a
starred criterion is a failing audit, regardless of total.

| # | Dimension | Criterion | Score (0/1/2) |
|---|---|---|---|
| 1 | **Scope & framing** | 1a. Prototype's purpose is one sentence, naming the audience and the question answered | |
| | | 1b. Out-of-scope items listed | |
| | | 1c. Fixture / mock content labelled as fixture | |
| 2 | **State coverage** | ★2a. Six states covered (ideal / empty / loading / partial / error / low-confidence) or omissions are explicitly dated | |
| | | 2b. "Done" sub-state of ideal present where any action is possible | |
| 3 | **Capability honesty** | ★3a. Capability sentence from brand brief appears verbatim where capability is claimed | |
| | | ★3b. No marketing / UI copy overclaims model behaviour (no "understands," "learns," "intelligent," "magic" unless Harbor demonstrably does) | |
| | | 3c. Fake-signal mock data flagged — mock inputs representative of real input | |
| 4 | **Trust affordances** | ★4a. Confidence treatment present and threshold-mapped (≥ 0.85 / 0.70–0.85 / < 0.70 or equivalent, documented) | |
| | | 4b. Repair affordance present for "I misread this" scenario | |
| | | 4c. Low-confidence path shows top signals used in the decision (interpretability) | |
| 5 | **Accessibility** | ★5a. WCAG 2.1 AA contrast on every text and non-text indicator | |
| | | ★5b. Keyboard-only run of primary flow completes | |
| | | 5c. `prefers-reduced-motion` respected on every animation | |
| | | 5d. Screen-reader labels present for status/error chips, toasts, and model-output surfaces | |
| 6 | **Handoff shape** | 6a. Tokens / spec / artifact locations named per handoff contract (`exercise-05`) | |
| | | 6b. Every dangling affordance (unimplemented button, 404 link) disabled + explained, not left live | |
| | | 6c. Vendor-lock items identified (generator-specific utils, runtime-specific routing) | |
| 7 | **Governance hooks** | 7a. NIST AI RMF touch-points named (MAP 1.1 intended purpose; MEASURE 2.9 interpretability; MANAGE 4.1 monitoring) | |
| | | 7b. OWASP ML / ATLAS pointers on any user-text-into-prompt surface | |

**Scoring:**

- 0 on any starred (★) criterion → **fail**, regardless of total.
- Total out of 36 (18 criteria × 2):
  - 30–36 — **ready for handoff**.
  - 22–29 — **revise** (list top 3 findings; set a 48-hour re-audit).
  - ≤ 21 — **rework** (prototype is not at handoff altitude; return
    to the design tool).

### 2.2 Worked audit — Harbor Low-Confidence Chip prototype

The audit target is the `low-confidence chip` prototype produced in
`exercise-01` and shipped as a component in `exercise-04`. The audit
is performed *as if* the component were being brought in from a
generator, so scoring reflects what the rubric would say to a team
that handed over the output of `exercise-01` directly.

Scoring the version carried forward from exercise-01 before the
exercise-04 rebuild.

| # | Criterion | Score | Finding |
|---|---|---|---|
| 1a | Purpose, audience, question | 2 | Stated in `exercise-01`'s brief |
| 1b | Out-of-scope | 2 | Right-to-left and chip stacks explicitly deferred |
| 1c | Fixture labelling | 2 | All sender names and signals labelled fixture |
| ★2a | Six-state coverage | 1 | Prototype covers 4 of 6; partial and error states missing from the v0 run |
| 2b | Done sub-state | 2 | Present |
| ★3a | Capability sentence verbatim | 0 | *Missing* from the chip tooltip; failing finding |
| ★3b | No overclaim copy | 1 | Tile 3 overclaimed "learns" (addressed in exercise-03 redo) |
| 3c | Fake-signal mock data | 1 | Mock inbox items embed urgency words implying the chip can sort by urgency |
| ★4a | Threshold-mapped confidence | 2 | Thresholds documented in exercise-04 spec |
| 4b | Repair affordance | 2 | "Re-label" present in exercise-02 run |
| 4c | Top signals shown | 2 | Tooltip exposes top-2 |
| ★5a | Contrast | 1 | Amber variant failed body-size AA in both exercise-01 runs; must be token-resolved |
| ★5b | Keyboard run | 1 | Tooltip only opened on hover in exercise-02 default output; fixed in exercise-04 |
| 5c | Reduced-motion | 2 | Gated in exercise-04 via motion-safe |
| 5d | Screen-reader labels | 2 | `role="status"`, composed `aria-label` |
| 6a | Tokens / spec locations | 2 | Named in exercise-05 contract |
| 6b | Dangling affordances | 2 | Lovable-run dangling "Continue with Google" called out; disabled + tooltip pattern adopted |
| 6c | Vendor-lock items | 1 | Lovable-specific util imported in exercise-02 output; flagged, not yet removed |
| 7a | NIST AI RMF touch-points | 2 | MAP 1.1 / MEASURE 2.9 / MANAGE 4.1 referenced in exercise-04 spec |
| 7b | OWASP / ATLAS pointers | 2 | Pointers in references of each exercise |

Fails on three starred criteria (**3a**, **5a**, **5b** before
exercise-04 rebuild). Score (ignoring the fail gate): **30 / 36**.
Verdict: **fail** — must-pass gating triggers. The exercise-04
rebuild explicitly closes all three fail items; that is the version
that enters the handoff pipeline.

The worked audit shows the rubric's two headline properties:

1. A high numeric score can still be a fail. The rubric is
   **asymmetric** — starred criteria gate on 0.
2. Findings route to specific exercises in the module, not into a
   generic backlog. 3a → brand brief surface; 5a → token layer; 5b →
   component interaction.

### 2.3 Auditor template (blank)

```markdown
# AI-Prototype Audit — <surface or feature> — <date>

**Auditor:** <name>
**Prototype origin:** <tool / run / link>
**Spec:** <path to SPEC.md or brief>
**Fixture / real content mix:** <description>

## Scores

| # | Criterion | Score | Finding |
|---|---|---|---|
| 1a | Purpose | | |
| 1b | Out-of-scope | | |
| 1c | Fixture labelling | | |
| ★2a | Six-state coverage | | |
| 2b | Done sub-state | | |
| ★3a | Capability sentence verbatim | | |
| ★3b | No overclaim copy | | |
| 3c | Fake-signal mock data | | |
| ★4a | Threshold-mapped confidence | | |
| 4b | Repair affordance | | |
| 4c | Top signals shown | | |
| ★5a | Contrast (WCAG 2.1 AA) | | |
| ★5b | Keyboard run | | |
| 5c | Reduced-motion | | |
| 5d | Screen-reader labels | | |
| 6a | Tokens / spec locations | | |
| 6b | Dangling affordances | | |
| 6c | Vendor-lock items | | |
| 7a | NIST AI RMF touch-points | | |
| 7b | OWASP ML / MITRE ATLAS pointers | | |

**Total:** __ / 36
**Starred-fail items:** <list, or "none">

## Verdict
- [ ] Ready for handoff
- [ ] Revise (top 3 findings below, 48-hour re-audit)
- [ ] Rework (not at handoff altitude)

## Top findings (ordered)
1.
2.
3.

## Recommended routing
- Finding 1 → <exercise / spec / owner>
- Finding 2 →
- Finding 3 →
```

### 2.4 Gap-finding heuristics

Three questions the auditor asks to catch gaps the rubric alone
might miss:

1. **"What happens if the model is confident but wrong?"** If the
   prototype has no answer, something is missing from dimension 3
   (capability honesty) or dimension 4 (trust affordances).
2. **"What does a colour-blind keyboard-only user see on an
   amber-coded confidence state?"** If the answer is "the chip is
   indistinguishable from the ideal state," dimension 5 (accessibility)
   is failing even if contrast measurements pass — colour-alone is a
   WCAG 1.4.1 failure.
3. **"If a GTM contractor took this prototype to a marketing site
   tomorrow, what capability would they overclaim?"** If anything,
   dimension 3 (capability honesty) has a leak at the copy layer.

### 2.5 How to use the rubric in practice

- **At the end of every exercise-01 / 02 / 03 / 04 run**, run the
  rubric *on your own output* as a 15-minute self-audit before the
  pair review.
- **At the start of every handoff ticket** (exercise-05), the
  rubric is the "is it ready" gate. If the design-engineer pair
  disagrees about readiness, the rubric is the tie-breaker.
- **Weekly**, during the post-ship review loop (exercise-05 Section
  E), re-run the rubric on the shipped surface and compare scores —
  drift between prototype and shipped is a real signal.

---

## 3. Validation steps

A reviewer validates *the rubric itself* and a sample audit in
~15 minutes:

1. **Tool-agnostic.** Read the rubric. Does any criterion reference a
   specific vendor by name? It should not; the rubric is tool-agnostic
   by design.
2. **AI-specific dimensions present.** Dimensions 3, 4, and 7 cover
   capability honesty, trust affordances, and governance hooks
   respectively. If any of these collapses into a generic UX
   dimension, reject.
3. **Starred criteria exist on each AI-critical dimension.**
   Dimensions 3, 4, and 5 each have at least one starred criterion.
4. **One-page fit.** The whole rubric fits on one page of readable
   text. If it does not, it will not be used.
5. **Gap-finding heuristics present.** Three or more open questions
   that catch rubric blind spots.
6. **Worked audit demonstrates the fail-gate.** The sample audit
   contains at least one starred-fail case and shows the routing to
   a specific follow-up.
7. **Grounding in standards.** The rubric cites WCAG for
   accessibility and NIST AI RMF for governance. "Best practices"
   without an anchor is a finding.
8. **Routing explicit.** Each finding routes to a specific owner or
   exercise.

Tests 2, 3, and 6 are the most commonly failed.

---

## 4. Rubric or review checklist

The deliverable *is* a rubric; this section is the **meta-rubric** —
how to score a submitted audit rubric.

Scored 0 / 1 / 2 per criterion. Starred (★) are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Seven dimensions** covering scope, states, capability, trust, accessibility, handoff, governance | |
| ★2 | **Must-pass gating** — at least one starred criterion per AI-critical dimension | |
| ★3 | **Tool-agnostic** — no vendor-specific criteria | |
| 4 | **One-page fit** — rubric is a scannable single-page artifact | |
| ★5 | **Standards grounded** — WCAG, NIST AI RMF, and at least one of OWASP ML / MITRE ATLAS referenced | |
| 6 | **Gap-finding heuristics** — at least 3 open questions catching blind spots | |
| 7 | **Worked audit** demonstrates the fail-gate and routes findings | |
| 8 | **Routing to exercises / owners** is explicit | |
| 9 | **Weekly re-use** path named (drift tracking after ship) | |
| 10 | **Fixture labelling** — Harbor and sample audit content marked hypothetical | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise 16–20
pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **A generic UX rubric relabelled as an "AI" rubric.** The learner
   takes a Nielsen-style heuristic list and appends "for AI." Fix:
   dimensions 3 (capability honesty), 4 (trust affordances), and 7
   (governance) must do real work — the AI-specific failure modes
   are not covered by generic UX heuristics.
2. **No fail gate.** Every criterion is 0/1/2, every submission
   sums to 24 / 36, "pass." Fix: starred criteria must gate on 0.
3. **Tool-specific criteria.** "Figma Make component set structure
   is used." Fix: rubric must work equally well on a Lovable
   deployment or a napkin sketch.
4. **Rubric too long.** 60 criteria across 15 dimensions. Fix: cut
   to one page; what cannot be scored in 15 minutes is noise.
5. **Capability honesty collapsed into "copy quality."** Fix:
   capability sentence is a verbatim-check, not a vibe check.
6. **Accessibility treated as a single criterion.** One line, "a11y
   OK." Fix: contrast, keyboard, reduced-motion, and screen-reader
   labels are separate criteria.
7. **No governance hooks.** The rubric looks like a 2015 UX audit.
   Fix: NIST AI RMF touch-points are a scored criterion; absence is
   a finding.
8. **Rubric never used.** The learner authors the rubric and never
   runs it against their own exercise-01–04 outputs. Fix: include
   a worked audit in the deliverable.
9. **No routing.** Findings land in a drawer. Fix: every finding
   routes to a specific exercise, token, spec, or owner.
10. **Confusing prototype audit with product quality audit.** The
    learner starts scoring the product's business viability. Fix:
    the rubric scores *prototype readiness for handoff*; product
    viability is upstream.

---

## 6. References

### Official standards referenced in the rubric

- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.**
  Dimension 5 (accessibility) is grounded in SC 1.4.1 (Use of
  Color), SC 1.4.3 / 1.4.11 (Contrast), SC 2.1.1 (Keyboard),
  SC 2.3.3 (Animation from Interactions), SC 2.4.7 (Focus Visible).
  <https://www.w3.org/TR/WCAG21/>, <https://www.w3.org/TR/WCAG22/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI
  100-1, January 2023. Dimension 7 (governance) is grounded in
  `MAP 1.1` (intended purpose), `MEASURE 2.9` (interpretability),
  `MANAGE 4.1` (post-deployment monitoring).
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- **OWASP Machine Learning Security Top 10.** Dimension 7
  (criterion 7b) requires pointers to ML01–ML04 input-handling
  risks on any surface that accepts user text into a prompt.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- **MITRE ATLAS.** Dimension 7 (criterion 7b) requires pointers to
  the human-factor surface of ATLAS techniques when trust-
  amplifying UI affordances are present.
  <https://atlas.mitre.org/>.
- **W3C Design Tokens Format Module** — referenced by dimension 6
  (handoff shape): the rubric's "tokens / spec locations" criterion
  presumes the shared token JSON file from `mod-107`.
  <https://www.w3.org/community/design-tokens/>.

### Local exercise context (practitioner, not official standard)

- "Capability honesty," "trust affordances," "handoff altitude,"
  and "prototype readiness" are practitioner vocabulary used as
  working tools.
- The six-state framing in dimension 2 is a founding-stage
  practitioner synthesis of common UX "stress-case" vocabulary and
  the AI-product low-confidence state introduced in
  `mod-103-exercise-04`. It is not an official standard.
- The Harbor prototype audited in Section 2.2 is a hypothetical
  fixture continuous with `mod-103` through `mod-107`. Numeric
  scores in the worked audit are illustrative, not measurements of
  a real build.
  Before external citation, re-verify that cited OWASP ML Top 10
  category identifiers (ML01–ML04) match the current list on the
  official project page.
