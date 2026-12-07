# exercise-03: Fidelity Ramp — Sketch to Prototype — Reference Solution

## 1. Solution overview

A fidelity ramp is a disciplined progression from the cheapest artifact that can answer a question to the most expensive artifact the question requires. Zero-to-one AI products burn weeks when designers skip rungs — jumping straight to a coded prototype to test an idea that a 10-minute sketch would have killed, or staying in low-fidelity artifacts long after the question has moved to interaction and model behavior.

This solution walks the **Harbor** inbox-triage product (introduced in exercise-01) through five fidelity rungs and specifies, for each rung, *what question it answers*, *what question it does not answer*, *the acceptance criteria to move up a rung*, *the risk of staying too long*, and *the risk of skipping to the next rung early*. It closes with a worked decision rationale for Harbor's ramp and a rubric for grading someone else's.

Fidelity terminology below (lo-fi, mid-fi, hi-fi, clickable, coded prototype, Wizard-of-Oz) is practitioner UX vocabulary, not a formal standard. Where the ramp touches AI behavior (model confidence treatment, streaming, error handling), the solution ties decisions to NIST AI RMF (MAP / MEASURE) functions; MITRE ATLAS and OWASP ML Security Top 10 become load-bearing at the coded-prototype rung.

---

## 2. Worked answer or implementation — Harbor's five-rung fidelity ramp

### 2.1 The five rungs

| Rung | Artifact | Time cost | Answers | Does not answer |
|---|---|---|---|---|
| R1 | Paper / whiteboard sketch | minutes | Does this interaction *make sense*? | How it looks; how it responds to real data |
| R2 | Wireframe (static, low-fi digital) | 1–2 h | Information architecture; flow between screens | Visual tone; interactivity; AI behavior |
| R3 | Clickable mid-fi (Figma linked frames) | 0.5–1 day | Flow + hierarchy + basic micro-copy | Model responses; latency; failure handling |
| R4 | Hi-fi + Wizard-of-Oz model | 1–3 days | Full visual + interaction, with a human in the loop acting as the model | Real-model behavior at scale; prompt injection; drift |
| R5 | Coded prototype against a real model | 3–10 days | Real model behavior, latency, confidence, failure modes | Multi-user eval, long-tail safety, production scale |

The ramp is a one-way ratchet in cost, not in information value. Every rung produces evidence the previous rung cannot. The job is to spend the minimum at each rung to answer the open question and then move up.

### 2.2 R1 — Paper / whiteboard sketch

- **Artifact**: hand sketches of (a) inbox view, (b) a mail with "Why I labeled this Investor" expansion, (c) the daily digest. Legend of chip states. Two or three alternate layouts stapled together.
- **Question it answers**: *Does the "three chip + why row" layout read as helpful, confusing, or threatening?* Tested by walking two internal stakeholders and one friendly target user through the sketches in person.
- **Acceptance to move up (R1 → R2)**:
  1. The target user can state the purpose of the product in one sentence, unprompted, by the end of the walkthrough.
  2. The "why" row is read as helpful, not surveillance-y. If two users react with "creepy," this is a Rung-1 finding — kill or re-sketch, do not move up.
  3. The team can agree on one dominant layout.
- **Risk of staying too long**: Sketches cannot answer flow-level questions (how do you get from inbox to digest and back). You will spend day 3 on sketches when one hour in Figma would answer it.
- **Risk of skipping R1**: You will build Figma layouts of a product users find creepy and only discover it two days in, when you have sunk cost.

### 2.3 R2 — Wireframes (low-fi digital, static)

- **Artifact**: 8–12 static frames in Figma covering inbox, mail detail with "why" row expanded, digest preview, reply draft preview, three error / empty states (empty inbox, Harbor offline, mail with "needs your eyes" low-confidence treatment). Grayscale. System font. No real copy for drafted replies — just "[drafted reply preview goes here]."
- **Question it answers**: *Is the information architecture right? Can a user navigate inbox → mail → digest → reply without instruction?*
- **Acceptance to move up (R2 → R3)**:
  1. At least two team members (not the author) can complete a dry-run walkthrough in under 90 seconds without asking which screen is next.
  2. The error / empty frames exist. Missing-state frames are the single most common reason wireframes "feel done" when they are not.
  3. The low-confidence treatment ("question-mark chip") is named and visible, not sketched over as "TBD."
- **Risk of staying too long**: You will make the wireframes pretty. Pretty wireframes are hi-fi in a trench coat.
- **Risk of skipping R2**: You will prototype interactions on a flow that does not work. The clickable mid-fi will look great and still be the wrong flow.

### 2.4 R3 — Clickable mid-fi

- **Artifact**: Figma prototype with linked frames so a user can click through inbox → mail → "why" expansion → send-reply → digest. Micro-copy is real, including the error-class messages drafted in exercise-02 (H9): low-confidence, no-result, unsafe-to-answer, rate-limited, external-source-unreachable. Visual tone close to final but not final.
- **Question it answers**: *Does the flow hold up under real clicking? Do micro-copy and affordances land? What do users do when they see the "why" row for the first time?*
- **Protocol**: 5-user walkthrough (Nielsen's 5-user heuristic is a widely-used practitioner rule of thumb for lo-fi testing, not an official standard — treat as a working protocol). Think-aloud; moderator does not help past the first 30 seconds. Record whether each user (a) reads the "why" row unprompted, (b) uses the "Harbor got this wrong" button when the test fixture deliberately misclassifies a mail, (c) notices the confidence treatment at all.
- **Acceptance to move up (R3 → R4)**:
  1. ≥ 3 of 5 users complete the primary task (triage 5 fixture mails + preview digest) without help past the 30-second mark.
  2. ≥ 3 of 5 users read the "why" row unprompted when asked why the model labeled a mail that way.
  3. Error-class micro-copy does not cause confusion in any user. (If "I'm not sure how to label this one" causes users to think Harbor is broken, re-copy.)
  4. The team agrees the open questions are now about *model behavior*, not about *flow*. If flow questions remain, you are not ready for R4.
- **Risk of staying too long**: You will mistake confident clicking for product-market fit. Clickable mid-fi cannot answer how the model behaves on their actual mail.
- **Risk of skipping R3**: Hi-fi + Wizard-of-Oz is expensive to redo if the flow turns out to be wrong. You will burn R4 cycles answering R3 questions.

### 2.5 R4 — Hi-fi + Wizard-of-Oz

- **Artifact**: Fully styled Figma prototype (or a lightly-coded static web app) with a human in the loop acting as the model. For Harbor: an operator receives each test user's inbox snapshot, hand-classifies the mail, writes "why" rows, and drafts replies. The user sees a product that behaves exactly like the planned final product except the "model" is a person.
- **Question it answers**: *When the model's output is high-quality, is the overall product valuable? Does the user actually let Other-bucket mail digest? Do they send drafted replies as-is?*
- **Protocol**: 5–8 users over 1–2 weeks. Pre-committed success criteria from exercise-01:
  - ≥ 60% of cohort users let Other-bucket fully digest for 7+ consecutive days.
  - ≥ 50% of operator-drafted replies sent as-is or with trivial edit.
- **What this rung is good for**: it separates the product-value question from the model-quality question. If people do not like the product when a human is doing a perfect job as the model, a better model will not save it. Conversely, if they love it, you have a go/no-go signal on the behavioral belief before committing to the full model stack.
- **Acceptance to move up (R4 → R5)**:
  1. Both pre-committed success criteria met (or team pre-commits to kill criteria if not).
  2. Operator log is sufficient to form the first eval set: ≥ 50 labeled examples spanning Investor / Customer / Press / Other.
  3. The team has written down what a *bad* model response looks like in each error class — because R5 is where model output starts being wrong, and you need the rubric before you see the first failure.
- **Risk of staying too long**: Operator time is expensive and does not scale. You will have months of ops, a small user cohort, and no model.
- **Risk of skipping R4**: Going to coded prototype first conflates product-value failure with model-quality failure. If the user hates it, you will not know whether to rework the product or the model.
- **Standards tie-in**: MAP 1.1 (context of use validated end-to-end); MEASURE 2.1 (performance baseline established before model enters the loop).

### 2.6 R5 — Coded prototype against the real model

- **Artifact**: a real app, connected to a real Gmail account, running the real classifier. Daily operator review still present but moves from "do the work" to "spot-check the model." Full error-class UX from exercise-02 (H9) wired up. Observability on classifier precision / confidence distribution / latency / cost per classification.
- **Question it answers**: *Does the model deliver the behavior at the quality floor committed in exercise-01? What do the actual failure modes look like? How does the product feel when confidence varies across a real inbox?*
- **Open scope** at this rung that was not in-scope earlier:
  - **Prompt-injection surface**: external mail content now flows into the model's context. Operator-review was the control before; R5 needs a real control. This is where the OWASP ML Top 10 and MITRE ATLAS tactics (TA0043 Reconnaissance, TA0006 Credential Access, TA0040 Impact, and prompt-injection techniques) move from "track" to "mitigate."
  - **PII handling and data retention**: logs, operator access, model-training opt-outs. NIST AI RMF GOVERN 1.1 (documentation) and MAP 4.1 (risk documentation).
  - **Failure recovery and incident paths**: NIST AI RMF MANAGE 2.2 (incident response) and MANAGE 4.1 (post-deployment monitoring).
- **Acceptance to graduate past R5 (ship to cohort GA)**:
  1. Classifier precision ≥ 0.85 on held-out eval set (from the exercise-01 floor), sustained across two weeks.
  2. Confidence distribution matches design assumptions — the "question-mark chip" rate (< 0.70 confidence) is between 10% and 25%. If > 25%, UI is swamped with uncertainty; if < 5%, the model is overconfident and the confidence treatment is misleading.
  3. No high-signal mail (Investor / Customer / Press) silently routed to Other over two weeks of monitoring, verified by weekly spot-check of 20 random mails per user.
  4. Prompt-injection-class risks (per OWASP ML Top 10 and MITRE ATLAS mappings) each have a named mitigation, owner, and incident-response path.
- **Risk of staying too long**: coded prototype is where founders hide from the market. The product can look polished and still be unused.
- **Risk of skipping R5**: shipping a model to users without ever having run it against real mail. Non-negotiable; this rung exists.

### 2.7 Decision rationale (one paragraph, stakeholder-facing)

> We are running Harbor through a five-rung fidelity ramp: whiteboard sketch (1 day), low-fi wireframes (1 day), clickable mid-fi with 5-user walkthroughs (3 days), hi-fi Wizard-of-Oz with an operator playing the model (10 working days), then coded prototype against the real classifier (5 working days to usable, 2 weeks to graduate). We expect two hard decisions during the ramp: a *kill / re-sketch* decision at the end of R1 if the "why" row reads as surveillance, and a *rework / proceed* decision at the end of R4 against the pre-committed behavioral criteria from exercise-01. Each rung has an explicit acceptance test and a named risk for staying too long. The ramp defers OWASP ML Top 10 and MITRE ATLAS threat-model work to R5 — before R5 the operator-review loop is the control; at R5 the risks need their own named mitigations. NIST AI RMF MAP/MEASURE functions are satisfied progressively across R4 and R5 rather than retrofit at launch.

### 2.8 Suggested artifacts at each rung (for review in critique)

- R1: scanned sketches + 1-paragraph note of what the walkthrough said.
- R2: Figma file with "flow" page + "states" page (must include empty / loading / error).
- R3: Clickable Figma + 5-user research memo (what landed, what did not, verbatim quotes).
- R4: Hi-fi + operator runbook + first 50-item eval set + success/kill criteria met-or-not.
- R5: Coded prototype + model card draft + observability dashboard + incident-response runbook.

---

## 3. Validation steps

A reviewer can validate a fidelity ramp proposal in roughly 20 minutes:

1. **Rung-count test** — Are there at least 4 named rungs with distinct questions? A ramp with "sketch → prototype" skipped rungs.
2. **Question-per-rung test** — Does every rung name *the specific question it answers*? If rungs are described by artifact only ("make wireframes"), the ramp is not a ramp — it is a task list.
3. **Non-question-per-rung test** — Does every rung name what it *cannot* answer? This is the most-skipped item and the one that justifies moving up a rung.
4. **Acceptance-criteria test** — Does every rung have a defined, observable condition to move up? If graduation is "when the team feels ready," there is no ramp.
5. **Overstay risk test** — Does each rung name the risk of staying too long? If missing, the team will overstay — almost always at R3 (clickable) or R5 (coded).
6. **Skip-risk test** — Does each rung name the risk of skipping to the next? If missing, the team will skip — almost always from R2 to R4.
7. **AI-specific test at R4/R5** — Is the fidelity ramp explicit that R4 is the first rung to test *product value* independent of model quality, and R5 is the first rung where OWASP / ATLAS surfaces enter scope? If both treat AI as "the model is magic," the ramp is not AI-aware.
8. **States-at-R2 test** — Do R2 artifacts include empty / loading / error states, or only the ideal path? Ramps that skip states at R2 ship broken states at R5. (See exercise-04 for the state matrix.)
9. **Research-plan test at R3** — Is there an explicit 5-user walkthrough plan at R3 with task scripts, or is R3 "Figma without research"? R3 without research is not R3.
10. **Standards tie-in test** — Does R4 reference NIST AI RMF MAP/MEASURE, and R5 reference OWASP ML Top 10 and MITRE ATLAS? Ramps that defer governance to "post-launch" are regressing to the mean.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **At least four rungs** named, each with distinct question answered | |
| ★2 | Every rung has a **"question it answers"** *and* a **"question it does not answer"** | |
| ★3 | Every rung has an **observable acceptance criterion** to move up | |
| 4 | Every rung has a named **risk of overstaying** and a named **risk of skipping** | |
| ★5 | Rung 4 is a **Wizard-of-Oz / human-in-loop** that tests product value **independent of model quality** | |
| 6 | R2 artifacts include **empty / loading / error states**, not only the ideal path | |
| 7 | R3 has a **named user-research protocol** (not "Figma alone") | |
| ★8 | R5 brings **OWASP ML Top 10 and MITRE ATLAS surfaces into scope** with named mitigations | |
| 9 | R5 has **observability** committed (precision / confidence distribution / latency) | |
| 10 | Ramp calls back to **MVP outcome and kill criteria** from exercise-01 | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Two-rung ramp.** Sketch → coded. The middle rungs do the research work. Skipping them is how teams spend a sprint building the wrong flow.
2. **Pretty wireframes.** R2 trending toward hi-fi before R3 has started. Fix: enforce grayscale and system font on R2. The job of R2 is to answer flow questions.
3. **Skipping states at R2.** Empty / loading / error frames are omitted; the ramp proceeds to R3 and R5 with only the ideal path. Users meet the empty state in production for the first time. (This is the subject of exercise-04.)
4. **Wizard-of-Oz as a hack.** R4 is sometimes dismissed as "cheating" or "not real." It is the rung that proves product-value independent of model quality — arguably the highest-leverage rung in a zero-to-one AI product. Fix: budget it explicitly.
5. **Coded prototype as proof of value.** R5 answers *does the model work?*, not *is the product valued?*. If the team skipped R4, R5 confounds the two signals.
6. **No acceptance criteria.** Team moves from one rung to the next because time has passed. Fix: pre-commit the acceptance criteria before the rung starts.
7. **Governance deferred to post-launch.** OWASP ML Top 10 and MITRE ATLAS enter scope at R5; teams that defer them to post-launch find the gap in incident review. Fix: name the mitigations before R5 goes to the cohort.
8. **Research-free R3.** Clickable Figma without a user protocol becomes self-review and over-indexes on team taste.
9. **No "risk of overstaying."** Teams staying at R3 because it is cheap and emotionally safe. The rung has a time budget; use it.
10. **Decoupling the ramp from exercise-01's MVP beliefs.** The ramp retires the beliefs. If R4's success criteria are different from the MVP's belief-retirement criteria, the ramp is answering a different question than the team committed to.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023 — four core functions. Referenced at R4 (MAP 1.1 context validated; MEASURE 2.1 performance baseline) and R5 (GOVERN 1.1 documentation; MAP 4.1 risk documentation; MANAGE 2.2 incident response; MANAGE 4.1 post-deployment monitoring). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks. Referenced at R5 as the point in the ramp where prompt-injection-class and data-manipulation-class risks move from "track" to "mitigate" because external content now flows directly into the model's context. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) — tactics / techniques / mitigations catalog. Referenced at R5 — TA0043 Reconnaissance, TA0006 Credential Access, TA0040 Impact are the tactic classes that attach to an inbox-reading AI in production. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Fidelity ramp," "Wizard-of-Oz," "concierge MVP," and the lo-fi → hi-fi progression are practitioner UX / prototyping vocabulary.
- The "5-user walkthrough" protocol used at R3 is a widely-used practitioner rule of thumb (associated with Nielsen Norman Group's early 2000s guidance); treat it as a working research protocol, not a formal standard.
- The "Harbor" scenario, all cohort sizes, time estimates, precision thresholds, and confidence ranges are hypothetical and labeled as such.
