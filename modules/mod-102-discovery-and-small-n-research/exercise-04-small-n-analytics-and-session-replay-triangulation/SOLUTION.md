# exercise-04: Small-N Analytics and Session-Replay Triangulation — Reference Solution

> Module: `mod-102-discovery-and-small-n-research`
> Exercise: Use small-N product analytics + session replay to triangulate a research finding.

---

## 1. Solution overview

Triangulation is the practice of using **two or more independent methods** to converge on (or disconfirm) the same claim. In founding-stage research you rarely have the sample sizes to make any single method load-bearing, so the job is to layer:

1. A **qualitative claim** from interviews or moderated testing (from exercises 01–03).
2. A **behavioral signal** from product analytics (small-N — often only dozens of users).
3. A **mechanistic explanation** from session replay (what the user actually saw and did at the moment the signal appeared).

A claim is **triangulated** when all three independent methods point the same direction, and **disconfirmed** when any one of them clearly contradicts the others. A claim supported by only one is still a hypothesis.

For AI products, triangulation is also a responsible-AI practice: NIST AI RMF's **MEASURE** function requires that AI-system risks be *tracked*, not just assessed once; analytics + session replay is how you detect behavioral drift (e.g., trust in output fading over time) between formal research rounds.

This exercise is an **implementation + design artifact** exercise. A passing solution contains:

1. The **claim under test**, phrased as a falsifiable statement.
2. An **analytics plan**: event schema, cohorts, the one metric that moves if the claim is true, and the pre-committed decision rule for small-N.
3. A **session-replay sampling plan**: which sessions to review, in which order, and the coding scheme for what you observe.
4. A **worked triangulation table** showing where interview / analytics / replay converge and diverge.
5. A **verdict**: supported, disconfirmed, or still a hypothesis — with named next steps.
6. A **privacy and consent plan** for session replay, because session replay is the single highest-risk small-N method a founding designer runs without a legal team.

---

## 2. Implementation — Worked Example

Scenario (continuing the hypothetical "Draftline" example): the team shipped **inline provenance chips** (S4a from exercise-01) to a cohort of 40 advisors behind a feature flag. We need to decide in 2 weeks whether to roll the chips to 100%.

**Claim under test.** "When inline provenance chips are visible, advisors are more likely to catch factual errors in a draft before sending."

This claim is deliberately falsifiable: it names an observable behavior (catching errors), a comparison condition (chips vs. no chips), and a direction (more likely).

### 2.1 Analytics plan

**Event schema (minimal, named for clarity):**

| Event name | When fired | Properties |
|---|---|---|
| `draft_generated` | Model returns a draft to the client. | `draft_id`, `advisor_id`, `has_chips` (bool), `n_claims`, `n_sourced_claims` |
| `chip_clicked` | Advisor clicks a provenance chip. | `draft_id`, `chip_index`, `chip_state` (fresh / stale / unsupported) |
| `draft_edited` | Advisor modifies a claim after generation. | `draft_id`, `claim_index`, `edit_type` (text / number / tone) |
| `draft_sent` | Send-click confirmed. | `draft_id`, `time_to_send_sec`, `n_edits`, `any_chip_clicked` (bool) |
| `draft_recalled` | Advisor recalls or corrects a sent draft within 72h (via CRM integration). | `draft_id`, `reason_tag` |

Notes:

- No message body content is logged. Only counts and flags. This is the privacy floor; see §2.4.
- `chip_state="stale"` is the fingerprint of the exact AI-specific failure mode planted in exercise-03 (a chip links to a source that is itself outdated).

**Cohorts.**

- **Treatment (chips on):** 20 advisors from the flagged cohort who have drafted at least 3 emails in the last 14 days.
- **Control (chips off):** 20 advisors matched on tenure + firm-size posture (compliance-conservative / permissive).
- Explicitly **not a randomized trial** at this n. It is a *matched small cohort* comparison, and the writeup must say so.

**The one metric that moves if the claim is true.**

> **Error-catch rate per 100 drafts** = `draft_edited (claim)` **or** `draft_recalled` **or** `draft scrapped before send`, divided by `draft_generated / 100`.

This is the integrated behavioral signal that corresponds to "catching an error" without requiring us to inspect message content.

**Pre-committed decision rule for small-N.**

Because n=20 per arm is too small for frequentist significance, we pre-commit a **band rule** instead:

- If treatment error-catch rate is **≥ 25% higher** than control, we treat the claim as *supported* and proceed to roll out, pending session-replay confirmation.
- If treatment is within **±10%** of control, we treat the claim as *not supported* and extend the test or redesign.
- If treatment is **lower** than control, we treat the claim as *disconfirmed* and investigate for a trust-inflation effect.
- A single anomalous advisor can swing the small cohort. We also report the **median per-advisor error-catch rate**, not just the pooled rate, and require both to move in the same direction.

**Confounds to pre-name (written down before looking at data):**

- Treatment advisors self-selected into the beta → treatment-group selection bias.
- Chips visible → advisors may slow down from awareness alone (Hawthorne-like effect on behavior).
- Compliance-conservative firms will edit more regardless of chips.
- "Catching an error" via `draft_edited` is a proxy; some edits are tone changes, not corrections.

### 2.2 Session-replay sampling plan

**Target: review ~15 sessions**, not all 40. The founding designer's time is the scarcest resource; sample on the moments most likely to disconfirm.

**Sampling priority order:**

1. **Sent-then-recalled drafts** from both arms (highest signal — the behavior we most want to prevent).
2. **Treatment-arm drafts with `chip_state="stale"` where `any_chip_clicked=true` and the draft was sent** (did provenance signal get *ignored*?).
3. **Treatment-arm drafts where `any_chip_clicked=false` and the draft was sent** (did provenance signal get *bypassed*?).
4. **Control-arm drafts where the advisor edited a factual claim** (what cue triggered the catch *without* chips?).
5. **Treatment-arm drafts where the advisor scrapped the draft entirely** (unintended consequence?).

**Coding scheme (apply to every replay):**

| Code | Definition |
|---|---|
| `C1` Noticed chip | Hovered or clicked at least one chip while reading. |
| `C2` Used chip | Expanded source or used the chip to make an edit. |
| `C3` Bypassed chip | Chips visible, no hover, no click, sent as-is. |
| `C4` Over-trusted | Sent a draft with a visible `stale` or `unsupported` chip without editing. |
| `C5` Caught via chip | Edit or scrap directly follows a chip click (within ~5s). |
| `C6` Caught via other cue | Edit or scrap not preceded by a chip click; note the cue (tone? number? name?). |
| `C7` Non-event | No factual edit, no chip interaction; normal routine send. |

Codes `C4` and `C5` are the two codes that most directly inform the claim: `C5` supports it, `C4` disconfirms it.

**Observer discipline.** One coder codes blind to the arm (treatment / control) wherever technically possible; a second coder re-codes 3 of the 15 sessions as an inter-rater sanity check. If codes disagree on `C4`/`C5` more than once, pause and re-define the codes rather than press on.

### 2.3 Worked triangulation (illustrative result)

The numbers below are **hypothetical illustrations**, not real research results.

| Method | Finding | Direction |
|---|---|---|
| Interviews (exercise-02) | Hallucination anxiety was the dominant anxiety force. Advisors imagined provenance would lower it. | Supports claim |
| Moderated 5-user test (exercise-03) | 1 of 5 participants (P2) sent a sourced-but-wrong claim without catching it; 1 of 5 (P4) caught it via the chip. | Mixed; raises risk of trust inflation. |
| Analytics (this exercise) | Treatment error-catch rate = 7.8 per 100 drafts; control = 6.0 per 100 drafts (+30% pooled; +18% at median). | Pooled rate passes threshold; median rate does not. |
| Session replay | Of 15 sampled sessions, `C5` (caught via chip) appeared in 4; `C4` (over-trusted) appeared in 3; `C3` (bypassed) appeared in 5. | Mixed. |
| Recalls (72h behavior) | Treatment recalls per 100 drafts = 1.1; control = 0.9. Within noise at this n. | No signal. |

**Where methods converge:** chips *do* help some advisors catch errors (interviews imagined it, moderated test showed one clear case, replay found `C5` in 4/15, analytics shows a pooled lift).

**Where methods diverge:** the median advisor's error-catch rate did not move even though the pooled rate did. Session replay shows `C4` (over-trust) is real at 3/15 — small but non-zero. This is the AI-specific risk pattern that the pooled analytics alone would have hidden.

### 2.4 Privacy, consent, and session-replay guardrails

Session replay captures *user behavior on real client-facing drafts*. It is the highest-risk small-N method for founding designers. Guardrails before you turn it on:

- **Legal basis and consent.** Advisors must be informed in-app and have consented (or a lawful basis equivalent in jurisdiction). No session replay on anyone who declined. Track the opt-out in the schema.
- **PII masking.** By default, mask all text input and output in the replay; record pointer/scroll/click events only. If a specific research question requires unmasked content, document the scope and get a separate consent.
- **Retention.** Replays retained only as long as needed for this triangulation window (default 30 days in the exercise), with a documented deletion step.
- **Access list.** Who can view replays is a named, auditable list, not "everyone with a Mixpanel login."
- **Minimum necessary data.** The event schema in §2.1 deliberately records counts and flags, not message content. Combine this with masked replay to meet a minimum-necessary standard.
- **AI-specific extras.** If the replay captures the model's output (even masked), treat it as training-data-scope material: it cannot flow into model retraining without a separate consent, and it cannot leave the research environment without logging.

These guardrails map to the **GOVERN** and **MAP** functions of NIST AI RMF (data-governance and context-of-use controls) and to the OWASP Machine Learning Security Top 10 (ML04 Membership Inference — minimizing retained user interaction data reduces this risk surface).

### 2.5 Verdict and next steps

Verdict on the claim "chips help advisors catch errors": **conditionally supported.**

- Supported for the *average* advisor (pooled lift passes band).
- Not supported for the *median* advisor.
- Over-trust (`C4`) is a real counter-signal at 3/15 sessions.

Next steps:

- Keep the chips; add a *degraded-source* state ("this source is more than 30 days old — verify") rather than only differentiating "sourced vs unsourced." This is the mitigation from exercise-03 made concrete.
- Repeat the measurement in 4 weeks with a bigger cohort (n ≥ 100 per arm) to move from "small-N triangulation" to something closer to an A/B.
- Open a follow-up exercise: compliance-conservative vs permissive firm segmentation, since that is the suspected mediating variable.

---

## 3. Validation steps

1. **Claim is falsifiable.** The claim names a behavior and a direction. If "chips help advisors feel confident" is your claim, rewrite into something observable.
2. **Decision rule pre-committed.** The band rule (±10% / ≥25%) is in writing before you look at numbers.
3. **Confounds pre-listed.** You wrote down what could fool you *before* you ran the analysis, not after.
4. **Minimum-necessary data.** Event schema records flags/counts, not message content, unless scoped and consented separately.
5. **Session-replay consent.** Consent is informed, opt-in or lawful-basis equivalent, and tracked per user; replay is masked by default.
6. **Blind coding where feasible.** Replay codes are applied without the coder seeing the treatment/control tag, with a second-coder sanity check on a subset.
7. **Median *and* pooled.** Report both aggregates; divergence is often the most useful finding at small-N.
8. **One line that could disconfirm the claim.** Your writeup names at least one observation that *would have* changed the verdict. If everything lines up too cleanly, re-audit for confirmation bias.
9. **Next-research step is named.** Triangulation closes with "we will measure X again when Y," not "we're done."

---

## 4. Rubric or review checklist

Score each criterion 0–2. Passing solution: **≥ 14/20**, with no zero on starred (★) criteria.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| R1 ★ | Claim under test is **falsifiable** (observable behavior + direction) | opinion-shaped | partially falsifiable | clean, named direction |
| R2 ★ | **Pre-committed decision rule** for small-N (band rule, median + pooled, etc.) | none | directional | fully specified before data |
| R3 | **Event schema** records minimum necessary data (flags/counts, not content) by default | content-heavy | partial | minimum-necessary by default |
| R4 ★ | **Session-replay consent + masking** policy explicit | missing | mentioned | informed consent + masking + retention + access list |
| R5 | Sampling plan **prioritizes disconfirming moments** (recalls, bypassed chips, over-trust) | random only | some priority | explicit priority order |
| R6 | **Coding scheme** separates "caught via chip" from "caught via other cue" and from "bypassed" | collapsed | partial | distinct codes |
| R7 ★ | **Triangulation table** compares at least 3 independent methods and names where they diverge | 1–2 methods | 3+ methods | 3+ methods **and** divergence named |
| R8 | Both **pooled and median** reported; small-N artifacts flagged | pooled only | both, no flag | both + flagged |
| R9 | **Confounds** are pre-listed (selection bias, Hawthorne-ish, segment effects) | missing | partial | full list |
| R10 | Verdict is **conditional** and names the next research step | binary and unconditional | conditional but no next step | conditional + explicit next step |

---

## 5. Common mistakes

- **Running t-tests on n=20.** The band rule exists because frequentist tests on small cohorts are theatre. Pre-commit a direction + magnitude threshold instead.
- **Reporting only pooled rates.** At small-N, one atypical advisor can swing the pooled rate 20%. Report the median too.
- **Session replay with no consent.** This is a legal and ethical problem, not a UX problem. Consent before data.
- **Logging full message content.** "We might need it later" is how training-data-leak incidents start. Record flags and counts; escalate to content capture only with a separate scope and consent.
- **Coding replays with knowledge of the treatment arm.** Blind where feasible; expect inter-rater disagreement on the ambiguous codes and resolve by redefining, not by averaging.
- **Treating analytics as ground truth over interviews.** Behavioral data without a mechanism is just numbers. Interviews give you the mechanism; replay gives you the micro-evidence.
- **Calling a claim "proven" after one triangulation.** The strongest honest verdict at this scale is "conditionally supported, next measurement in N weeks."
- **Confirming the claim and stopping.** Triangulation is at its most useful when it *disconfirms*. If every triangulation confirms the designer's prior, re-audit the method.

---

## 6. References

Official standards and project documentation:

- NIST AI Risk Management Framework (AI RMF 1.0) — **MEASURE** function (identify, assess, and *track* AI risks over time; triangulation is the operationalization of "track"), **MAP** function (characterize context, including segment effects by firm posture), and **GOVERN** function (data governance for session-replay content). <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — ML04 Membership Inference and ML02 Data Poisoning both argue for minimum-necessary user-interaction logging, which drives the event schema in §2.1. <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — Impact (TA0040) is the ATLAS tactic family that most directly maps to "AI output causes a user to take a harmful action"; session-replay codes `C4` (over-trusted) and recall events are the measurable surface of this tactic in a product. <https://atlas.mitre.org/>

Local exercise context (clearly labeled, not official standards):

- The "Draftline" cohort, event counts, and session-replay coding examples are **hypothetical**, invented only for illustration. None of the numbers (7.8 vs 6.0, 4/15, 3/15) are empirical findings.
- The ±10% / ≥25% band rule is a reasonable practitioner heuristic for small-N decision making; it is not drawn from a published standard. Teams should tune it to their own risk appetite.
