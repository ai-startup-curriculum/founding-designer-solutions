# exercise-05: Evidence-to-Design-Brief Handoff — Reference Solution

> Module: `mod-102-discovery-and-small-n-research`
> Exercise: Compress the research from exercises 01–04 into a single design brief that can be handed off to design + engineering + leadership without re-litigating the research.

---

## 1. Solution overview

A **design brief** is the compression step that turns a pile of research artifacts into *one page* (or close to it) that:

- States the **problem** in the customer's language.
- States the **bet** the team is making.
- States the **evidence** that supports the bet, with named sources.
- States the **assumptions still at risk** and what will be measured to resolve them.
- States the **non-goals**.
- States the **success criteria**, **failure criteria**, and **review date**.

The brief is a *decision artifact*, not a research artifact. It is deliberately short so that:

- Leadership can make a go/no-go call in one read.
- Engineering can scope.
- The next designer who inherits this work can re-enter the problem space without reading all upstream artifacts first.

For an AI product, the brief must *also* carry one extra section — a **responsible-AI commitment** — that names the AI-specific risks and the controls that will travel with the design. This is the handoff surface for NIST AI RMF **MANAGE** (the function that handles risks on an ongoing basis after they are identified).

This exercise is a **design artifact** exercise. A passing solution contains:

1. A **filled design brief** (worked example in §2).
2. A **traceability table** that maps every claim in the brief back to an upstream artifact (OST from exercise-01, JTBD from exercise-02, 5-user test from exercise-03, triangulation from exercise-04).
3. A **non-goals** section with at least three items.
4. A **responsible-AI commitment** section.
5. A **review date and trigger list** (what would cause us to reopen this brief).

---

## 2. Implementation — Worked Example

### 2.1 The brief itself (one-page target)

---

**Design Brief — "Trust the Draft"**

- **Owner:** Founding designer (you).
- **Co-signers:** PM/CEO, founding engineer, head of compliance (if present).
- **Date:** YYYY-MM-DD.
- **Review date:** 6 weeks from date.
- **Related artifacts:** OST ex-01, JTBD outcome map ex-02, 5-user test ex-03, triangulation ex-04.

**Problem (in advisor voice).**
"I'm scared the draft will make something up about my client, and I can't tell what it used — so I either rewrite the whole thing or stop using it on the clients who matter most." (From JTBD interviews 4, 6, 7; moderated test P2, P5.)

**Bet.**
Ship **inline provenance chips** with a **degraded-source state** on drafts in the advisor flow. Gate rollout behind a feature flag with a 4-week measurement window.

**Why this bet, now.**

- Hallucination anxiety is the strongest switch-time *and* in-use anxiety force in JTBD (exercise-02, Pattern A).
- Session replay found both `C5` (caught via chip) and `C4` (over-trusted-chip) at non-zero rates. The degraded-source state is the mitigation that addresses `C4` directly (exercise-04).
- Pooled error-catch lift (+30%) passes the pre-committed band; median lift (+18%) does not. The brief ships with a measurement commitment to close the median gap, not on the pooled number alone (exercise-04).
- Unblocks the compliance-review opportunity (OST O5) by making sources inspectable (exercise-01).

**Success criteria (what "done" looks like).**

- Treatment error-catch rate at the **median** advisor rises ≥ 20% from pre-rollout baseline **and** `C4` (over-trusted) incidence does not rise in session-replay sampling.
- No increase in 72h recall rate.
- Advisor-reported trust (via a 2-question in-product prompt) does not move in the *wrong* direction (inflation without accuracy gain).

**Failure criteria (what causes us to roll back).**

- Median error-catch rate flat or down after 4 weeks.
- `C4` incidence doubles in session replay.
- Any one compliance-sensitive incident where a sourced-but-wrong claim is sent and causes a client-facing correction.

**Scope / non-goals.**

- Not changing the model.
- Not changing tone work (deferred — OST O3).
- Not expanding to compliance-officer workflow (separate n=3 study pending).
- Not instrumenting a separate A/B against "no chips at all" (we already shipped chips to 50% in beta; reversing adds confound risk).
- Not building a provenance export for compliance filing (phase 2).

**Responsible-AI commitment (see §2.3 for detail).**
Minimum-necessary logging, masked session replay, degraded-source state on stale sources, user-visible "unverified" state on unsupported claims, documented access list for replay data, retention cap of 30 days, no replay content flows to model retraining.

**Open assumptions (what we still need to learn).**

- Compliance-conservative vs permissive firm segmentation effect — may need a dedicated follow-up (JTBD Pattern C).
- Trust-decay-over-time — the 4-week window may not catch drift in month 3+ (exercise-04 next-step).
- Observer effect on chip use — moderated-test behavior may overstate chip engagement vs real-world (exercise-03 limitation).

**Decision asked of the room.**
Approve rollout to 100% of beta cohort with the above success/failure criteria, review at the date above.

---

### 2.2 Traceability table (every claim traces to a source)

| Claim in brief | Upstream artifact | Where in artifact |
|---|---|---|
| "I'm scared the draft will make something up…" (problem quote) | exercise-02 synthesis | Interviews 4, 6, 7; moderated P2, P5 |
| Hallucination is the strongest anxiety force | exercise-02 Pattern A | §2.4 cross-cutting patterns |
| `C4` and `C5` are both non-zero | exercise-04 triangulation table | §2.3 worked triangulation |
| Pooled +30% / median +18% | exercise-04 triangulation table | §2.3, illustrative figures |
| Degraded-source state addresses `C4` | exercise-04 next steps | §2.5 verdict and next steps |
| Compliance-review unblocked | exercise-01 OST | O5 branch + S4a viability assumption |
| Compliance-conservative vs permissive confounder | exercise-02 Pattern C; exercise-03 I5; exercise-04 confound list | cross-referenced |

A claim without a row in this table is an inference, not a finding, and must be labeled as such in the brief (or cut).

### 2.3 Responsible-AI commitment (detail)

The responsible-AI commitment is pre-written because it is a *default* that applies to any AI bet shipped by the team, not a bespoke paragraph. The brief inherits it and names only the per-bet specifics.

| Dimension (AI RMF) | Commitment on this bet |
|---|---|
| **GOVERN** — roles, data policy | Replay-data access limited to named list (designer, PM, founding engineer). No ad-hoc access via Mixpanel/Hotjar. Data-processing documented. |
| **MAP** — context of use | Advisor-to-client email; compliance-sensitive content possible; outputs may be read by third parties (clients, compliance officers). This context is named in the prototype test too. |
| **MEASURE** — what we track | Error-catch rate, recall rate, `C4` incidence, time-to-send; see exercise-04 schema. Re-measure at review date. |
| **MANAGE** — ongoing response | Pre-committed failure criteria trigger rollback. Any AI-specific incident (sourced-but-wrong claim sent) triggers an *incident review* before continuing. Incident-review cadence named. |

AI-specific threats to be monitored (drawn from MITRE ATLAS and OWASP ML Top 10 to keep our vocabulary aligned):

- **Impact / influence on user (ATLAS TA0040).** The dominant risk of this bet — provenance chips could inflate user trust without earning it. Monitored by `C4` incidence.
- **Membership inference / training-data concerns (OWASP ML04).** Keep replay content and draft content out of any retraining loop; documented above.
- **Output-trust drift.** Trust may decay or inflate over weeks. Re-measure at the review date, not only at rollout.

### 2.4 Review date and trigger list

The brief is reopened before its review date if any of the following happen:

- Any AI-specific incident of the type named in failure criteria.
- `C4` incidence doubles between two consecutive 2-week session-replay samples.
- Sales or support surfaces a recurring complaint pattern tied to the bet.
- A material change in the model's capabilities (model upgrade, prompt rewrite, retrieval change) — because the measured error-catch rate was taken under the current model.
- Legal or compliance surfaces a new constraint on AI-draft handling.

---

## 3. Validation steps

1. **One page test.** Print the brief (§2.1) at 11pt. Does it fit on one page? If not, cut — not the evidence, but the prose around it.
2. **Problem is in customer voice.** Read the problem sentence aloud. Would an advisor recognize it? If it is in product-manager voice, rewrite.
3. **Traceability test.** Every claim in the brief has a row in the traceability table. No orphan claims.
4. **Non-goals present and specific.** At least three concrete non-goals, not "we won't boil the ocean."
5. **Success *and* failure criteria.** Both are numeric and pre-committed. "We'll know it when we see it" is not a criterion.
6. **Responsible-AI section present.** For an AI product, a brief without a responsible-AI commitment is incomplete regardless of quality.
7. **Review date and trigger list present.** The brief names when it expires and what would make it expire early.
8. **Decision asked explicitly.** The brief ends with a single, named decision that the room is asked to make.
9. **Audit-passable.** A reader who has read none of the upstream artifacts can still (a) understand the bet, (b) find any claim's source, (c) see what would make this decision wrong.

---

## 4. Rubric or review checklist

Score each criterion 0–2. Passing solution: **≥ 14/20**, with no zero on starred (★) criteria.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| R1 ★ | Brief fits on **one page** (or close) and is scannable in a single sitting | sprawling | long but structured | one page, scannable |
| R2 ★ | **Problem** is stated in **customer voice**, with at least one traceable quote | abstract | voice-shaped | verbatim + traceable |
| R3 ★ | **Bet** is one named action, not a portfolio | several bets | one with ambiguity | one, scoped |
| R4 | **Success criteria** are numeric and pre-committed | vibe | one-sided | success + failure, both numeric |
| R5 | **Non-goals** list ≥ 3 concrete items | 0–1 | 2 | 3+ |
| R6 ★ | **Traceability table** maps every claim to an upstream artifact | missing | partial | complete |
| R7 ★ | **Responsible-AI commitment** present with GOVERN/MAP/MEASURE/MANAGE framing (or equivalent) | missing | mentioned | all four named with specifics |
| R8 | **Open assumptions** named, each with a resolution plan | hidden | listed | listed + resolution |
| R9 | **Review date + trigger list** present | missing | date only | date + trigger list |
| R10 | **Decision asked** of the room is explicit and bounded | implicit | directional | explicit, go/no-go, scope-named |

---

## 5. Common mistakes

- **Writing a book, not a brief.** The brief's value is compression. If it reads like a research report, it is one.
- **Burying the bet.** If the reader cannot answer "what are we shipping?" after one read, rewrite until they can.
- **Success without failure.** Teams that write only success criteria are preparing to rationalize weak results. Fail criteria are the discipline.
- **Vague non-goals.** "We won't over-engineer" is not a non-goal. "We will not change the model" is.
- **Problem written in internal voice.** "Advisors fail to verify AI-generated content" is you talking. "I can't tell what it used" is them talking. Use their words.
- **Skipping the responsible-AI section.** For an AI product this is the surface that connects design to risk. Skipping it means the next shipped bet inherits no risk posture.
- **No review trigger list.** A review date alone is weak; triggers are how you catch drift between review dates.
- **Orphan claims.** A claim without a traceability row is an opinion. Remove it, label it as inference, or add the source.
- **Confusing the brief with the OST or the research report.** The brief is the decision artifact. The OST is the discovery map. The research report is the appendix. Keep them separate.

---

## 6. References

Official standards and project documentation:

- NIST AI Risk Management Framework (AI RMF 1.0) — the GOVERN / MAP / MEASURE / MANAGE structure is the lineage for the responsible-AI commitment section (§2.3). The brief is where **MANAGE** gets operationalized for a specific bet (pre-committed failure criteria, incident-review cadence, re-measurement schedule). <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS — Impact tactic family (TA0040) is the vocabulary used for naming the "AI output influences user behavior" risk in the responsible-AI section. <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10 — ML04 Membership Inference is the risk that drives the "replay content stays out of retraining" clause in the responsible-AI commitment. <https://owasp.org/www-project-machine-learning-security-top-10/>

Local exercise context (clearly labeled, not official standards):

- The "Trust the Draft" brief, its numeric success/failure criteria, and the illustrative +30% / +18% figures are **hypothetical**, invented only for illustration. No real company, cohort, or incident is referenced.
- The one-page design brief format is a practitioner convention common across founding-stage teams; the specific section ordering here is the author's compilation, not a published template.
