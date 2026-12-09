# exercise-01: PAIR + HAX Heuristic Audit of One AI Product — Reference Solution

## 1. Solution overview

Google's **People + AI Research (PAIR) Guidebook** and Microsoft's **Guidelines for Human-AI Interaction (HAX)** are the two best-known practitioner frameworks aimed specifically at AI-product UX. They overlap in intent but cover different ground: PAIR is a chapter-structured workbook organized around user mental models, data, explainability, feedback, errors, and trust; HAX is a numbered list of 18 guidelines empirically derived from a review of prior work and consolidated by Amershi et al., with each guideline tied to a time in the interaction (initially / during interaction / when wrong / over time). A thorough audit uses *both* — PAIR for depth on explainability, feedback, and trust architecture; HAX for a clean checklist you can walk a product against in a single sitting.

This solution audits the hypothetical **Harbor** inbox-triage product (carried over from mod-103 exercises) against both frameworks, produces a merged finding register with owners and severity, and lands a grading rubric for scoring someone else's audit.

Framework attribution is kept explicit. PAIR is Google's People + AI Research practitioner guidebook (pair.withgoogle.com/guidebook). HAX is Microsoft's Human-AI eXperience toolkit (aka.ms/hax). Both are practitioner artifacts. The official-standard ties below are to NIST AI RMF, OWASP ML Security Top 10, and MITRE ATLAS.

Worked example scenario: **Harbor**, the hypothetical AI inbox-triage product from mod-103. All metrics, cohort sizes, quotes, and incidents in the worked example are hypothetical and labeled as such.

---

## 2. Worked answer or implementation — audit of Harbor

### 2.1 Audit method

- **Scope**: the Harbor MVP — Gmail connection, 3-label classifier (Investor / Customer / Press / Other), inbox view with "why" row, daily digest for the Other bucket, operator-drafted replies for the first cohort.
- **Procedure**: walk the product through two passes.
  - **Pass A — HAX 18 checklist.** For each of the 18 HAX guidelines, record Observed / Partial / Missing and a one-line evidence note.
  - **Pass B — PAIR chapter audit.** For each PAIR chapter relevant to Harbor (User Needs + Defining Success, Data Collection + Evaluation, Mental Models, Explainability + Trust, Feedback + Control, Errors + Graceful Failure), record a short diagnosis and the most critical gap.
- **Output**: merged finding register (Pass A + Pass B) with severity (S1 ship-blocker / S2 pre-GA / S3 post-GA), owner (Design / PM / ML / Ops), and a repro / verification note.
- **Timebox**: 2–3 hours for a single reviewer; ~1 hour each for Pass A and Pass B, ~30 minutes for merge + prioritization.

### 2.2 Pass A — HAX 18 checklist walkthrough of Harbor

The 18 HAX guidelines are grouped by Amershi et al. into four phases: **Initially**, **During interaction**, **When wrong**, **Over time**.

#### Initially

| # | HAX guideline (practitioner phrasing) | Harbor observation | Status |
|---|---|---|---|
| G1 | Make clear what the system can do | Onboarding shows a 3-sentence scope statement: "Harbor labels Gmail into Investor / Customer / Press / Other, hides Other in a daily digest, and drafts replies for your review." Visible in-app badge "Harbor sees: Gmail inbox only." | Observed |
| G2 | Make clear how well the system can do what it can do | No surfaced accuracy stat. Users do not know the current precision bar (0.85 target) or that classification can fail silently when confidence is low. | **Missing — S2** |

#### During interaction

| # | HAX guideline | Harbor observation | Status |
|---|---|---|---|
| G3 | Time services based on context | Classifier runs on arrival, not on open — the user never sees an "analyzing…" interruption while reading. | Observed |
| G4 | Show contextually relevant information | "Why" row under each mail shows top-3 signals used (sender, subject keywords, thread age). | Observed |
| G5 | Match relevant social norms | Drafted replies retain the user's sign-off and avoid "As an AI…" phrasing (post-processing step). | Observed |
| G6 | Mitigate social biases | No audit of classifier bias by sender gender / name origin. Not in-scope for MVP; tracked. | **Partial — S3** |

#### When wrong

| # | HAX guideline | Harbor observation | Status |
|---|---|---|---|
| G7 | Support efficient invocation | "Reclassify this mail" is a single click from the mail row. | Observed |
| G8 | Support efficient dismissal | A user can dismiss a suggested reply with Esc; dismissed suggestions do not re-surface in the same thread. | Observed |
| G9 | Support efficient correction | User can type a correct label inline; correction logged to operator review set. | Observed |
| G10 | Scope services when in doubt | Below 0.70 confidence, mail stays in "Needs your eyes" and is *never* placed in Other. | Observed |
| G11 | Make clear why the system did what it did | "Why" row covers classification; **drafted replies have no "why"** — user cannot see which thread segments or prior sent-mail examples informed the draft. | **Partial — S2** |

#### Over time

| # | HAX guideline | Harbor observation | Status |
|---|---|---|---|
| G12 | Remember recent interactions | Harbor does not remember a user's recent reclassifications within a session — the same sender can be mislabeled twice in a day. | **Missing — S2** |
| G13 | Learn from user behavior | Operator corrections feed the weekly fine-tune set; no per-user personalization layer. Acceptable at MVP; flagged for GA. | **Partial — S3** |
| G14 | Update and adapt cautiously | Weekly model updates. No user-visible changelog. | **Partial — S3** |
| G15 | Encourage granular feedback | Thumbs up/down on each classification plus free-text field. | Observed |
| G16 | Convey the consequences of user actions | A user who marks a mail as "Harbor got this wrong" does not see what happens next — is the model updated? When? | **Missing — S3** |
| G17 | Provide global controls | A master "pause Harbor for 7 days" switch exists. Per-category mute does not. | **Partial — S3** |
| G18 | Notify users about changes | No in-app surface for "Harbor's model was updated; here's what changed." | **Missing — S3** |

**Pass A totals**: 10 Observed, 6 Partial, 2 Missing. Two S2 findings (G2 accuracy transparency, G11 reply "why", G12 session memory) are the HAX-driven work to land before expanding the cohort.

### 2.3 Pass B — PAIR chapter audit of Harbor

PAIR's published guidebook organizes practitioner guidance by chapter. We walk Harbor through the chapters most load-bearing on a founding-stage AI product.

#### Chapter: User Needs + Defining Success

- **Audit**: the primary outcome ("founder reads and responds to high-signal mail within one business day") is stated and measurable. Reward function is implicit (precision on top-3 buckets).
- **Gap**: no written statement of what Harbor is *optimizing against* when precision and recall trade off — do we prefer missing an Investor mail (false negative) or landing a Press release in Investor (false positive)? Without a stated preference, the model team is making this call implicitly. **S2 — owner PM.**

#### Chapter: Data Collection + Evaluation

- **Audit**: ground-truth fixture is each founder's own hand-labeled last 2 weeks of mail. Weekly eval reruns precision/recall.
- **Gap**: eval set is per-user; no cross-cohort holdout to detect regressions. The first-time correction flow writes to eval fixtures without reviewer signoff, which lets a mislabeled correction poison ground truth. **S2 — owner ML + Ops.**

#### Chapter: Mental Models

- **Audit**: scope badge ("Gmail inbox only") and "why" row set a usable mental model of the classifier. Drafted replies have no visible provenance — the user's mental model of "where this draft came from" is incorrect (they think it was generated from the thread alone; it was actually generated from the thread + the user's sent-mail history).
- **Gap**: reply provenance missing. **S2 — owner Design.**

#### Chapter: Explainability + Trust

- **Audit**: classification explanations present (3 signals). No calibration surface — the user has no way to know whether "0.90 confidence" historically converted to ~90% accuracy, or to something worse.
- **Gap**: calibration not surfaced. Add a per-user "Harbor was right on 93 of your last 100 Investor labels" trailing-30 stat visible on the Investor chip. **S2 — owner Design + ML. Ties: NIST AI RMF MEASURE 2.9 (explainability) and MEASURE 2.3 (model calibration and monitoring).**

#### Chapter: Feedback + Control

- **Audit**: thumbs + free-text feedback exists. Global pause exists. No per-category mute, no per-sender rule editor (user rules exist only as "always route this sender to Other," not editable afterwards).
- **Gap**: user rules are write-once; no edit / delete surface. **S2 — owner Design + Eng.**

#### Chapter: Errors + Graceful Failure

- **Audit**: low-confidence path (stay in "Needs your eyes") is correct. Phishing / injected-content path (treat external content as untrusted, do not let it trigger tool calls) is correct. Hallucination path on drafted replies has no treatment.
- **Gap**: drafted replies can fabricate meeting times, numbers, or names from thread context. No surface warns the user when a draft contains numbers, dates, or names not present verbatim in the thread it is replying to. **S1 — owner Design + ML. Ties: OWASP ML Security Top 10 — output-manipulation / data-leakage classes; MITRE ATLAS tactics around model-mediated information disclosure.**

### 2.4 Merged finding register

| ID | Source | Finding | Severity | Owner | Verification |
|---|---|---|---|---|---|
| F-01 | PAIR (Errors) | Drafted replies can fabricate dates / numbers / names not in the thread; no warning surface | S1 | Design + ML | Reply preview highlights any numeric or named-entity not present verbatim in the source thread; red-flag count visible |
| F-02 | HAX G2 | No surfaced accuracy stat; users can't calibrate trust | S2 | Design + PM | Chip tooltip shows "Right on 93 of last 100 in this bucket" (trailing-30) |
| F-03 | HAX G11 | Drafted replies have no "why" surface | S2 | Design | Draft preview includes collapsible "based on: [thread segment N], your prior reply to [X]" |
| F-04 | HAX G12 | No session memory of recent corrections | S2 | Eng + ML | Same sender mislabeled twice in 24h is impossible; recent corrections update session routing |
| F-05 | PAIR (User Needs) | No stated precision/recall trade preference | S2 | PM | Written preference ("prefer false-negative to false-positive on Investor") in PRD and model card |
| F-06 | PAIR (Data) | Correction flow writes to eval fixtures without reviewer signoff | S2 | ML + Ops | Corrections enter a review queue; only reviewed corrections become eval truth |
| F-07 | PAIR (Mental Models) | Reply provenance invisible; user has wrong mental model of draft source | S2 | Design | Draft preview names the source material: "Drafted from this thread + 4 of your prior replies to this sender" |
| F-08 | PAIR (Explainability) | No calibration surface for confidence scores | S2 | Design + ML | Confidence chip exposes rolling-window accuracy |
| F-09 | PAIR (Feedback) | User rules are write-once; no edit/delete | S2 | Design + Eng | Settings pane lists all user rules with per-row edit/delete |
| F-10 | HAX G6 | No bias audit by sender name / gender | S3 | ML | Pre-GA bias audit on hand-labeled sample; tracked in model card |
| F-11 | HAX G13/G14 | Model updates are opaque to users | S3 | PM + Design | Weekly in-app "What Harbor learned this week" surface with 2–3 example corrections and rollout notes |
| F-12 | HAX G16 | Consequences of "Harbor got this wrong" not conveyed | S3 | Design | After-correction toast: "Added to the operator review queue — Harbor will see this in the next model update" |
| F-13 | HAX G17 | No per-category mute | S3 | Design | Settings pane lets a user mute any one bucket independent of global pause |
| F-14 | HAX G18 | No changelog surface | S3 | PM + Design | In-app release notes accessible from the About panel |

### 2.5 Decision rationale (one paragraph, stakeholder-facing)

> We ran a two-pass heuristic audit of Harbor — HAX 18 guidelines against the surface, PAIR chapters against the deeper trust architecture. The audit surfaced one ship-blocker (F-01: drafted replies can fabricate numbers and names with no warning surface), six pre-GA fixes centered on calibration, provenance, and governance of the correction pipeline, and seven post-GA improvements around personalization and change communication. F-01 is the only S1 because it is where a confidently-presented model output can inject incorrect information into a sent email; it is a hallucination-mediated information-integrity failure and it attaches to OWASP ML Security Top 10 and MITRE ATLAS as an output-manipulation class risk, not a UX polish item. We will land F-01 before expanding beyond the pilot cohort, batch F-02 through F-09 for the GA gate, and schedule the HAX "over time" findings (F-10 through F-14) for the first quarter after GA when we will have enough interaction data for personalization to be meaningful.

### 2.6 Framework overlap and where they diverge

Where PAIR and HAX agree, treat the finding as high-confidence. Where they disagree, use the disagreement to reveal a gap in your mental model of the product.

- **Both frameworks agree** on: capability disclosure (HAX G1 / PAIR User Needs), explanations for model decisions (HAX G11 / PAIR Explainability), graceful failure (HAX G10 / PAIR Errors), user feedback (HAX G15 / PAIR Feedback).
- **PAIR covers deeper than HAX** on: reward specification, data curation and eval governance, mental-model work. HAX treats these at surface level (e.g., G2 "make clear how well the system can do it"); PAIR asks you to write the reward trade-off down.
- **HAX covers deeper than PAIR** on: time-of-interaction behavior (G3 timing, G7 invocation, G8 dismissal), "over time" behavior (G12 memory, G13 learning, G18 change notification). These are interaction-choreography concerns that PAIR largely delegates to designer judgment.
- **Overlap matters because** a finding surfaced by both frameworks is almost always correctly scoped. A finding surfaced by only one deserves a second look — is the other framework silent because the concern is actually minor, or because its scope does not reach it? F-01 (reply hallucination) is a PAIR-only finding because HAX treats "wrong output" as a single guideline (G11) and does not specialize for generative content. That does not make it lower severity.

---

## 3. Validation steps

A reviewer can validate a PAIR+HAX audit in roughly 45 minutes:

1. **Both-frameworks test** — Was the audit run against *both* PAIR and HAX? Running one is common; the overlap signal is lost if you run only one.
2. **Checklist completeness test** — Were all 18 HAX guidelines addressed, each with Observed / Partial / Missing and a one-line evidence note? Guidelines dropped as "not relevant" are usually the ones that would have surfaced the hard findings (G12 memory, G16 consequences, G18 change).
3. **PAIR chapter coverage test** — At minimum the Explainability + Trust, Feedback + Control, and Errors + Graceful Failure chapters must be audited. The Data Collection + Evaluation chapter is frequently skipped and is where S1 findings hide (poisoning the eval fixture from a correction flow, as in F-06).
4. **Severity triage test** — Is there a severity scale (S1 / S2 / S3) applied consistently? Audits without severity produce lists that are unactionable.
5. **Owner test** — Does every finding have a named owner (Design / PM / ML / Ops)? A finding without an owner will not ship.
6. **Verification criterion test** — Does every finding have a verification criterion that is specific and observable? "Improve clarity" is not a criterion; "chip tooltip shows rolling-30 accuracy" is.
7. **Overlap reconciliation test** — Did the reviewer compare where PAIR and HAX agree vs. where they diverge? The divergence is where the mental-model gaps live.
8. **Standards tie-in test** — Does the writeup reference NIST AI RMF MEASURE / MANAGE functions, OWASP ML Top 10, or MITRE ATLAS where relevant? S1 findings in particular should connect to the threat taxonomy.
9. **S1 defensibility test** — If the audit names an S1, is it genuinely integrity-of-output or safety-of-action, not UX polish? S1 inflation is the most common failure.
10. **Timebox test** — Did the audit complete inside the 2–3 hour window? An audit that takes a week is a design project, not an audit.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Both PAIR and HAX** applied, not one | |
| ★2 | **All 18 HAX guidelines** scored with Observed / Partial / Missing + evidence | |
| ★3 | **At least 3 PAIR chapters** audited (Explainability, Feedback, Errors required) | |
| 4 | **Severity scale (S1 / S2 / S3)** applied consistently to every finding | |
| ★5 | Every finding has a **named owner** (Design / PM / ML / Ops) | |
| 6 | Every finding has a **specific, observable verification criterion** | |
| 7 | **Framework overlap** explicitly reconciled — where PAIR and HAX agree vs. diverge | |
| 8 | **S1 findings are genuinely integrity/safety** issues, not UX polish | |
| 9 | Audit **ties to at least one official framework** (NIST AI RMF / OWASP ML Top 10 / MITRE ATLAS) | |
| 10 | **Stakeholder-facing rationale paragraph** present and defensible | |
| ★11 | **Hallucination** / confident-wrong output class is explicitly audited (not left out) | |
| 12 | Completed within a **2–3 hour** timebox (audits are cheap by design) | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Running one framework, not both.** HAX alone misses reward specification and eval governance; PAIR alone misses the "over time" interaction choreography. The overlap is the point.
2. **Dropping HAX guidelines as "not applicable."** G6 (bias), G12 (memory), G16 (consequence), G18 (change notification) are the four most frequently skipped guidelines and three of the four in this audit are post-GA findings. Dropping them means they never surface.
3. **Interpreting "explainability" as a confidence number.** Surfacing `0.87` is not explainability. Translation to the user's vocabulary (chip treatment, "why" row, rolling accuracy) is.
4. **Skipping the Data Collection + Evaluation chapter.** It is where correction-pipeline findings like F-06 (unreviewed corrections poisoning the eval fixture) live. S1 findings hide here.
5. **Confusing severity with timeline.** S1 is "cannot ship as-is," not "we will fix it this sprint." Inflating S2 to S1 to force a fast fix destroys the signal of what is actually ship-blocking.
6. **No owner.** A finding without an owner is a wish. Design / PM / ML / Ops is the minimum column set.
7. **No verification criterion.** "Improve explainability" is not actionable. The criterion must be observable in a walkthrough — "chip shows rolling-30 accuracy on hover."
8. **Treating drafted / generated content like classification.** A classification error is a label swap; a generation error can invent a date, a name, a number, a dollar amount. F-01's severity comes from that difference. HAX's single "when wrong" guideline (G11) under-specifies this; PAIR's Errors chapter does better.
9. **No standards tie-in.** Audits that never cite NIST AI RMF MEASURE 2.3 (calibration), 2.6 (safety), 2.9 (explainability) leave the governance connection off the table.
10. **Going long.** A 3-day audit is a design project. The point of HAX+PAIR is cheap, repeatable coverage — timebox at 2–3 hours and re-run quarterly.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used above for MEASURE 2.3 (model calibration), MEASURE 2.6 (safety), MEASURE 2.9 (explainability and interpretability), and MANAGE 4.1 (post-deployment monitoring and user feedback loops). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks. Referenced for F-01 (output-manipulation / integrity-of-generated-content class). <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems). Referenced for the threat taxonomy that frames F-01 as an output-integrity class concern rather than UX polish. <https://atlas.mitre.org/>

### Practitioner frameworks (used because the exercise names them)

- **PAIR Guidebook** — Google's People + AI Research practitioner guidebook, organized by chapter around user needs, data, mental models, explainability, feedback, and errors. <https://pair.withgoogle.com/guidebook/>
- **HAX Toolkit — Guidelines for Human-AI Interaction** — Microsoft Research's 18-guideline set, derived by Amershi et al. and consolidated into a reviewable checklist. <https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/>

### Local exercise context (practitioner, not official standard)

- "HAX 18 guidelines," "PAIR chapters," "S1/S2/S3 severity scale," and "finding register" are the audit's working vocabulary.
- The Harbor scenario and all metrics, cohort sizes, quotes, and hypothetical observations in the walkthrough are hypothetical and labeled as such.
