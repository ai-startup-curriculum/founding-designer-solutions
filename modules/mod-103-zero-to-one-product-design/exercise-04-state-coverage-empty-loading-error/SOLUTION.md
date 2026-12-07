# exercise-04: State Coverage — Empty, Loading, Error, and the Full Six — Reference Solution

## 1. Solution overview

"State coverage" is the discipline of designing every state a surface can be in, not just the state in which the data is good and the model is confident. In zero-to-one AI products the omitted states — empty, loading, partial, error, low-confidence, and done — are where users form their trust judgment. A product that looks great on the ideal path and nothing-on-screen when empty, or spinner-forever when the model is slow, is not a product; it is a demo.

The "full six" states covered in this solution are a founding-designer practitioner synthesis of two widely-referenced UX frameworks:

- **Scott Hurff's five "UI stress cases"** from *Designing Products People Love* (2015): nothing (first use), one (sparse), some (nominal), too many, and error / incorrect.
- **The common "empty / loading / error / ideal" state matrix** that practitioner design systems use.

Neither is an official standard. For zero-to-one AI products this solution uses six states: **Ideal, Empty (first-use + sustained-empty), Loading (determinate + indeterminate), Partial (sparse, done-but-thin), Error (classified), and Low-confidence** — the state unique to AI products, where the model returned output but is not sure of it. The "Done" state (post-action acknowledgment) is treated as a sub-state of Ideal.

Worked example continues with **Harbor** (hypothetical AI inbox-triage) from the prior exercises.

Governance ties: NIST AI RMF MEASURE 2.6 (safety), MEASURE 2.9 (explainability / interpretability), MANAGE 4.1 (post-deployment monitoring and feedback) attach to the Low-confidence and Error states. OWASP ML Security Top 10 and MITRE ATLAS attach to the Error state's unsafe-input sub-case (prompt injection, untrusted content).

---

## 2. Worked answer or implementation — Harbor's full six-state coverage

### 2.1 State matrix for Harbor's inbox view

The inbox view is the primary surface. Each state below has a trigger, a visual treatment, user affordances, and a success definition.

| State | Trigger | Visual treatment | Affordance | Success definition |
|---|---|---|---|---|
| Ideal | 5–100 mails classified at ≥ 0.85 confidence, sync current | Three chip types visible, "why" row collapsed, digest-countdown shown | Click to open mail; one-click confirm/correct; keyboard j/k/l | User triages 5 mails in < 60 s |
| Empty — first use | Account connected, 0 mails processed yet | Brand illustration, 1-sentence what-happens-next, "Harbor is reading your last 24 h of mail now" | Progress hint; link to Scope / Data pane | User leaves on their own, returns to a populated inbox |
| Empty — sustained | Account connected, inbox genuinely empty | Calm illustration, "Inbox clear. Nothing to triage." | None | User closes tab satisfied, no ambiguity about "is Harbor broken" |
| Loading — determinate | Known-length operation (classifying 23 of 50) | Progress bar with counter | Cancel | User can tell work is finite |
| Loading — indeterminate | Unknown-length (first classification pass) | Shimmer + text ("Reading your last 24 h — usually 20–60 s") | Cancel | User does not feel abandoned past 5 s |
| Partial | Classifier returned chips for most, failed on 2 of 47 | Normal chips for 45; 2 mails shown with "Harbor couldn't label this — want to?" | Inline manual-label control | User trusts partial success is partial, not silent failure |
| Error — classified | One of the H9 error classes from exercise-02 | Plain-language banner + recovery action | Retry / Dismiss / Report / Human-escalate per class | User knows what broke and what to do |
| Low-confidence | Classification returned, confidence 0.50–0.70 | "Question-mark" chip variant (outlined, muted, "?" glyph) | One-click "Label it" / "Trust Harbor" / "Skip" | User makes the call; signal enters eval set |
| Done (sub-state of Ideal) | User-initiated action completed (reply sent, label applied, digest reviewed) | Soft confirmation toast (3 s) + undo link where reversible | Undo | User knows the action landed |

The nine rows above collapse into "six states" at the critique level: **Ideal, Empty, Loading, Partial, Error, Low-confidence**. First-use vs. sustained-empty and determinate vs. indeterminate loading are sub-states.

### 2.2 Why each state matters (worked rationale)

**Ideal.** The state most designers over-polish. Over-polishing Ideal without covering the other five produces beautiful demos and ugly products. Acceptance: the Ideal state's elements (chip, why-row, confidence treatment, digest countdown) must be reusable in Partial and Low-confidence states to avoid two separate visual systems.

**Empty — first use** (first-use blank state). The first impression of an AI product. Here the user asks three questions silently: *Is this broken? What is it going to do? When will I see anything?* Answer all three in the empty state or lose the user.

- "Harbor is reading your last 24 h of mail now" answers *What is it doing?*
- "Usually 20–60 s" answers *When?*
- Progress hint answers *Is it broken?*

This is also the state where NIST AI RMF GOVERN 1.1 (documentation) lives inline — the "Scope / Data" link exposes what Harbor is reading and not reading, at the moment the user cares most.

**Empty — sustained.** Rare but critical. An empty inbox shown as "0 items" with no illustration looks like Harbor is broken. The sustained-empty state must look *calm*, not *empty*. Design it once and use it across the product.

**Loading — determinate.** When the system knows how much work is left, show it. "Classifying 23 of 50" is more honest than a shimmer and lets the user step away.

**Loading — indeterminate.** AI operations frequently have unknown duration. Two rules of thumb (practitioner, not standard):

- Below ~1 s, no indicator needed.
- 1–10 s, indeterminate indicator with estimate ("usually 20–60 s"); must be cancellable at 5 s.
- Above 10 s, consider streaming partial output or committing to determinate progress.

**Partial.** The AI-era state most teams forget. The classifier processed 47 mails and failed on 2. The product must *not* silently skip the 2, *not* retry forever, and *not* show all 47 as if nothing was wrong. The Partial state shows success with visible holes and offers an inline recovery for each hole.

Partial-state failure is where trust leaks most invisibly. A user who sees 45 labeled mails and does not notice the 2 silent failures finds them later as missed-investor-mail — an incident, not a usability problem.

**Error — classified.** The error-class treatment from exercise-02 (H9) wires into this state. Harbor classifies errors into five categories; each has its own plain-language message and recovery action:

| Class | Example trigger | User-facing message | Primary action |
|---|---|---|---|
| Low confidence | Model < 0.70 on a classification | "I'm not sure how to label this — want to?" | Inline manual label |
| No result | Classifier returned nothing | "Harbor couldn't read this mail — it might be unusual formatting." | Retry / Skip |
| Unsafe to answer | Injected-content detected or policy-blocked | "This mail looks like a phishing attempt and I won't act on its links — review it yourself." | Open in Gmail / Report |
| Rate-limited / backend busy | Model backend 429 or similar | "Harbor is catching up — this will resolve in about a minute." | Retry later (auto) |
| External source unreachable | Gmail API 5xx | "Can't reach Gmail right now. Last update 12 min ago." | Reconnect / Open Gmail |

Each class is observable and must be instrumented separately — MANAGE 4.1 monitoring hinges on telling these apart in logs.

**Low-confidence.** Not "an error." The model returned something; the designer must surface the uncertainty. This is the state that exercise-02's H1 restatement demanded. Treatment used throughout Harbor: outlined "question-mark chip" replaces the solid bucket chip. Same shape, same position, different styling, so the user can learn it once.

The Low-confidence state is the AI-specific state the "full six" adds to the classical four. Omitting it is the dominant failure mode of early AI product design.

**Done (sub-state of Ideal).** The acknowledgement after user-initiated or model-initiated action. Short-duration toast (3 s) with undo affordance where reversible. Irreversible actions (send, delete) ack with a less-ignorable treatment and no toast.

### 2.3 Cross-surface coverage matrix (abbreviated)

| Surface | Ideal | Empty-FU | Empty-S | Loading-D | Loading-I | Partial | Error | Low-conf | Done |
|---|---|---|---|---|---|---|---|---|---|
| Inbox view | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mail detail | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Daily digest | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ | ✅ |
| Reply preview | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| Settings → Rules | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ |

An empty cell is a bug, not an omission. "n/a" is a documented non-applicability. The rule: no Harbor surface may ship to R5 (exercise-03) without an explicit treatment or a documented n/a for each column.

### 2.4 Microcopy library (reusable across surfaces)

Reused across inbox, digest, and reply preview — so that the vocabulary is consistent (exercise-02, H4).

- Empty, first-use: *"Harbor is reading your last 24 h of mail now. Usually 20–60 s."*
- Empty, sustained: *"Inbox clear. Nothing to triage."*
- Loading, indeterminate: *"Reading — usually 20–60 s."* with 5-second "Cancel" reveal.
- Partial: *"Harbor couldn't label 2 of these. Want to label them yourself?"*
- Error — low confidence: *"I'm not sure how to label this — want to?"*
- Error — unsafe-to-answer: *"This mail looks like a phishing attempt and I won't act on its links — review it yourself."*
- Error — rate-limited: *"Harbor is catching up — this will resolve in about a minute."*
- Error — external source unreachable: *"Can't reach Gmail right now. Last update 12 min ago."*
- Done — reversible: *"Labeled Investor. Undo."* (toast, 3 s)
- Done — irreversible: *"Reply sent."* (persistent for 10 s, no toast)

### 2.5 Observability per state (what to log, what to alert on)

Because the states show up in logs, not just in the UI, each state has an observability requirement.

| State | Log event | Alert condition (production) |
|---|---|---|
| Loading | `load.started`, `load.completed`, `load.cancelled` | P95 indeterminate load > 15 s for > 5% of sessions |
| Partial | `partial.count=N of M` | Partial-rate > 10% of batches, or > 1% of mails silently skipped |
| Error — classified | `error.class=<one of 5>` | Any error class > 2% of relevant volume; prompt-injection detection > 0 |
| Low-confidence | `lowconf.count` with histogram | Overall below-0.70 rate > 25% (UI swamp) or < 5% (overconfidence risk) |
| Done — irreversible | `action.committed.irreversible` | Any undo-requested-after-irreversible event |

These map directly to NIST AI RMF MEASURE 2.9 (explainability), MANAGE 2.2 (incident response), and MANAGE 4.1 (post-deployment monitoring). The confidence-distribution alert is the single most informative production signal for a classifier product.

### 2.6 Decision rationale (one paragraph, stakeholder-facing)

> We expanded the classic four-state matrix (Ideal / Empty / Loading / Error) to six states for Harbor by splitting Empty into first-use and sustained, adding a Partial state that handles the mixed-success case AI products create, and adding a Low-confidence state unique to probabilistic products. Every surface in Harbor is expected to have a treatment — or a documented non-applicability — for each of the six, before it can graduate from R3 of the fidelity ramp. The Error state is sub-classified into five named categories tied to the exercise-02 H9 restatement, each with its own message, recovery, and alert condition. Low-confidence gets its own visual treatment — outlined "question-mark chip" — rather than being folded into Error, because the model succeeded; it just did not succeed with conviction, and that is a different user story. Observability per state is wired into NIST AI RMF MEASURE / MANAGE calls.

---

## 3. Validation steps

A reviewer can validate state coverage in roughly 25 minutes:

1. **Six-state coverage test** — Is every surface audited against all six states (Ideal, Empty, Loading, Partial, Error, Low-confidence)? Missing columns are bugs, not omissions.
2. **Empty-split test** — Is Empty split into first-use and sustained? If not, the first-use state is probably doing double duty and failing both jobs.
3. **Loading-split test** — Is Loading split into determinate and indeterminate, with time guidance on indeterminate? "Spinner forever" is the default omission.
4. **Partial-state test** — Does the audit distinguish Partial from Error? Partial is success with holes; Error is no success. Conflating them hides silent failures.
5. **Low-confidence-state test** — Is Low-confidence its own state with its own visual treatment, not a variant of Error? AI products that fold low-confidence into Error ship either over-alarming or silent UX.
6. **Error-class test** — Is Error sub-classified into named user-facing categories (at least 3), each with a specific message and recovery action? Generic "something went wrong" is a failure.
7. **Microcopy-consistency test** — Do states share a vocabulary library across surfaces? Different wording for the same state on two surfaces is a consistency bug (exercise-02 H4).
8. **Done-split test** — Are reversible and irreversible Done states treated differently? Toast-for-everything is a common anti-pattern; irreversible actions deserve more weight.
9. **Observability test** — Does each state have a log event and an alert condition? If not, production will tell you about only Ideal.
10. **Standards tie-in test** — Does the state audit reference NIST AI RMF MEASURE / MANAGE for error and low-confidence treatments? If not, the product is not auditable against the risk framework the team committed to at MVP.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **All six states covered** per surface (Ideal / Empty / Loading / Partial / Error / Low-confidence) | |
| 2 | Empty is **split into first-use and sustained** | |
| 3 | Loading is **split into determinate and indeterminate** with time guidance | |
| ★4 | **Partial state** exists and is distinct from Error | |
| ★5 | **Low-confidence state** exists as its own state with its own visual treatment | |
| ★6 | Error is **sub-classified** into ≥ 3 named user-facing categories with distinct messages and recovery | |
| 7 | **Reusable microcopy library** exists across surfaces | |
| 8 | **Done state** distinguishes reversible vs. irreversible actions | |
| ★9 | **Observability per state** — each state has a log event and an alert condition | |
| 10 | **Coverage matrix** exists (surfaces × states), with explicit n/a or treatment per cell | |
| 11 | **Standards tie-in** — NIST AI RMF MEASURE / MANAGE referenced in error and low-confidence treatments | |
| 12 | Unsafe-input / prompt-injection error class **references OWASP ML Top 10 and/or MITRE ATLAS** | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Shipping only the Ideal state.** Classic over-polish of the demo screen. Fix: enforce the six-state audit as a gate before leaving R3 of the fidelity ramp (exercise-03).
2. **Treating Empty as "0 items."** Empty is not a null-render. Both first-use empty and sustained empty need their own designs. First-use empty is often the first impression.
3. **Spinner-forever for indeterminate loads.** No duration guidance, no cancel affordance. Fix: time hints on indeterminate loads; cancel after 5 s.
4. **Conflating Partial and Error.** 45 of 47 mails classified is Partial. If it is shown as "all 47 classified" or as "Error — try again," both are wrong. Fix: distinct state with per-item recovery.
5. **Folding Low-confidence into Error.** The model answered — it just was not sure. Showing an error banner for low confidence trains the user to ignore errors. Fix: separate state, separate visual.
6. **Generic error messages.** "Something went wrong" is the signature of unclassified error handling. Fix: five named classes with specific recovery, per exercise-02 H9.
7. **No microcopy reuse.** Two surfaces, three different wordings for "Loading." Users read the delta as inconsistency. Fix: shared library.
8. **Toast for irreversible actions.** A soft 3-s toast for "Reply sent" trains users that they can skim past the ack. Fix: weight treatment with reversibility.
9. **No observability per state.** The Partial and Low-confidence states are invisible in production without their own log events. Fix: state-aware instrumentation.
10. **Coverage matrix as an afterthought.** Teams build the matrix after the design is "done" — at which point it becomes a checklist of debt. Fix: build the matrix at R2 (wireframes) and keep it green through R5.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023 — four core functions. Referenced for MEASURE 2.6 (safety), MEASURE 2.9 (explainability / interpretability), MANAGE 2.2 (incident response), MANAGE 4.1 (post-deployment monitoring and feedback). Attaches to the Low-confidence and Error states' instrumentation, alerting, and feedback loops. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks. Referenced for the Error — unsafe-to-answer sub-class, which is where prompt-injection-adjacent risks surface in the UI. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) — tactics / techniques / mitigations catalog. Referenced for the same Error — unsafe-to-answer sub-class; the "I won't act on its links" treatment is a UI-level manifestation of the ATLAS mitigation posture for prompt-injection and untrusted-content tactics. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- **Scott Hurff, "Designing Products People Love" (2015)** — the "UI stress cases" framing (nothing / one / some / too many / incorrect) that this solution extends.
- **"Six states" framing** is a founding-designer practitioner synthesis of Hurff's stress cases and the empty/loading/error/ideal state matrix from common design-system practice. The addition of Low-confidence as a sixth is specific to probabilistic (AI) products; not a formal standard.
- **Exercise-02 H9** (error-class treatment) is the upstream rubric for the Error state's sub-classification used here.
- The **Harbor** scenario, all metrics (confidence thresholds, time windows, alert thresholds, cohort sizes), and microcopy examples are hypothetical and labeled as such.
