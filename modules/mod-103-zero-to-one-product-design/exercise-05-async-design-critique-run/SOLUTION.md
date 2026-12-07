# exercise-05: Async Design Critique Run — Reference Solution

## 1. Solution overview

A design critique is a structured conversation about whether a design is making the problem more or less tractable. In a distributed, founding-stage team it almost always has to run asynchronously — reviewers are in different time zones, the designer cannot defend the work live, and the comments become durable documentation that outlives the review. Async critique done well is faster and more honest than live critique; done badly it decays into drive-by LGTMs, nitpicks on button radius, or anxiety spirals when ten reviewers contradict each other with no moderator.

This solution walks through a reference async-critique run on the **Harbor** inbox-triage product from the prior exercises. It covers: (a) a formal critique package the designer posts, (b) a reviewer protocol (what reviewers do, in what order, within what window), (c) a moderator synthesis producing a decision, and (d) a decision rationale posted back to the thread. A grading rubric and common-mistakes list close the exercise.

Design-critique vocabulary used below ("Discussing Design"-style reaction vs. critique separation, "I like / I wish / What if" prompts, DACI roles, triangle of feedback) is practitioner UX / product vocabulary — a working protocol, not an official standard. Governance ties: NIST AI RMF GOVERN 1.1 (documentation of decision traceability) and MANAGE 2.4 (go/no-go decision records) attach to the critique output.

---

## 2. Worked answer or implementation — Harbor's async critique package and run

### 2.1 Roles

- **Designer (author).** Posts the critique package. Does not respond to individual reviewer comments during the open window — they respond once, in synthesis, at the end.
- **Moderator.** Owns the thread. Enforces the protocol (no LGTMs, no drive-by nits, reviewers answer the specified questions). Synthesizes at close.
- **Reviewers (named, 4–7).** Each has a specific lens (see 2.3). Named reviewers only — "open to the team" produces zero or ten, both of which destroy the critique.
- **Decision maker.** For a founding-stage product, usually the designer plus one named counterpart (PM lead or founding engineer). DACI-style: Driver = designer, Approver = decision maker, Contributors = reviewers, Informed = everyone else.

### 2.2 Critique package (what the designer posts)

A critique package is a self-contained post. Reviewers must be able to answer the specified questions *without a meeting*. The package has six parts:

1. **Context (≤ 2 paragraphs).** What is this design for? What belief from the MVP compression (exercise-01) is this helping retire? Where are we on the fidelity ramp (exercise-03)?
2. **Specific decisions being asked about.** Numbered, 3–6 of them. Not "general feedback welcome."
3. **What is not open for change in this round.** Equally important — keeps the critique on-target. Example: "Scope of Harbor (Gmail inbox only) is not open for change in this round. Classification into Investor / Customer / Press / Other is not open. Everything else is."
4. **The artifact.** Link to the Figma frames or the running prototype. Include an exported static view in the post so a reviewer who can't open Figma can still participate.
5. **The specific questions.** A short list, bounded. Each question maps to one decision from part 2. Reviewers answer the questions; they do not freelance.
6. **Deadline and moderator.** A real deadline (48–72 h in founding-stage practice). A real moderator, named.

### 2.3 Reviewer lens assignments

Assign each reviewer a lens. This prevents all reviewers from doing the same shallow pass and surfaces disagreement where it matters. For Harbor's R3 → R4 critique the lens assignments might be:

| Reviewer | Lens | Primary questions to answer |
|---|---|---|
| R1 — PM lead | **MVP belief fit** | Does the design keep the exercise-01 beliefs (B1 trust, B2 classifier precision) front and center? Does anything in the design test a *different* belief? |
| R2 — Founding engineer | **Build cost reality** | Are any of these decisions quietly expensive? What does the acceptance criterion for the confidence treatment cost to implement? |
| R3 — Peer designer | **Heuristics** | Walk the design against the exercise-02 ten-heuristic re-grounding. Which heuristics is it failing? |
| R4 — Peer designer / design-systems eye | **Consistency and states** | Does every surface in the critique cover all six states (exercise-04)? Does the confidence treatment reuse one visual system? |
| R5 — Security-leaning reviewer | **AI risk surface** | What does the design expose per OWASP ML Top 10 and MITRE ATLAS? What happens when external content is adversarial? |
| R6 — Target-user proxy (optional) | **Real-user read** | What does a founder see on first open? What do they think Harbor does? What are they afraid it will do? |

Each reviewer should name the top finding in their lens plus any secondary findings. Everyone reviews everything; the lens is where they *lead*, not a cap on what they can comment.

### 2.4 Comment conventions (what reviewers write, how)

- **One top-level comment per finding.** Threaded discussion goes under the finding. Avoid a single giant essay.
- **Each finding is tagged**: `[Must]`, `[Should]`, `[Consider]`, or `[Nit]`. Nits are fine to write but should be clearly tagged so the moderator can ignore them in synthesis.
- **Each finding has a reason.** "Confidence treatment is too subtle" is a reaction, not a finding. "Confidence treatment is too subtle — at 0.72 the chip is almost identical to 0.95, so H1 'visibility of system status' fails" is a finding.
- **Each finding states what would resolve it.** Not "the designer should fix this" but "a treatment that is visibly distinct below 0.85 would resolve this." The designer may disagree with the resolution; naming it anchors the discussion.
- **Designer does not respond during the open window.** Clarification questions from reviewers are answered by the moderator from the package, not by the designer live. If the package did not answer the question, that is a package bug the designer notes for synthesis.
- **Reviewers do not reply to each other with +1.** If you agree, 👍 the finding. If you disagree, reply with your reason. Disagreement is the point.
- **No LGTMs as a standalone comment.** "This is great" tells the author nothing. Reviewers who have no findings still answer the specified questions.

### 2.5 Moderator synthesis (the output)

At the close of the window the moderator writes a synthesis post with five sections:

1. **Findings carried forward.** De-duplicated, grouped, each tagged with its source reviewer(s) and the heuristic / state / belief it attaches to.
2. **Findings dropped (and why).** Nits, out-of-scope items, or reactions without reasons. Making these visible prevents reviewers from feeling ignored and keeps the critique honest.
3. **Open disagreements.** Where reviewers contradicted each other, and the moderator's framing of the question underneath the contradiction. The designer will respond to these in part 4 below.
4. **Designer response.** The designer now responds — once, in synthesis — to the carried-forward findings and the open disagreements. For each: accept + plan, defer + reason, reject + reason.
5. **Decision.** Approver signs: "Proceed to R4 (hi-fi + Wizard-of-Oz)." Or: "Revise and re-critique." Or: "Kill — belief retired by this evidence, product does not justify R4 cost." The decision names the acceptance criteria for the next step.

### 2.6 Worked critique run for Harbor at R3 → R4

For the scenario introduced in exercise-03 (Harbor at the end of R3, requesting go/no-go for R4), here is a condensed example of what the synthesis looks like.

**Context recap.** Harbor's clickable mid-fi passed its 5-user walkthrough per exercise-03 acceptance criteria (3 of 5 completed primary task unassisted; 4 of 5 read the "why" row unprompted; no error-copy caused confusion). Designer is asking for approval to spend the ~10 working days on R4 Wizard-of-Oz.

**Decisions open for critique**:

1. Confidence treatment — three-tier chip (bold / outlined / question-mark) is the right level of distinction for founders triaging fast.
2. "Why" row content — top 3 signals, collapsed by default, expand on click.
3. Digest once-a-day cadence (vs. twice-a-day or on-demand).
4. Partial-state treatment — inline per-mail "couldn't label — label it?" rather than a banner.
5. Error-class microcopy for "unsafe to answer" (phishing) treatment.

**Decisions *not* open for critique** (named explicitly in package):

- Scope (Gmail inbox only).
- 4-label classification (Investor / Customer / Press / Other).
- MVP belief set (B1 trust, B2 precision ≥ 0.85).

**Reviewer findings (condensed)**:

| # | Finding | Tag | Lens | Resolution proposed |
|---|---|---|---|---|
| F1 | Outlined chip (0.70–0.85) is visually too close to bold chip at glance on retina displays | [Must] | R3 (heuristics, H1) | Add a secondary signal — different shape, not just outline |
| F2 | "Why" row surfacing *sender domain* as a signal reads as surveillance in two internal reads | [Should] | R6 (target-user proxy) | Rephrase "from an investor domain we've seen before" rather than "sender: khosla.com" |
| F3 | Digest cadence should be user-configurable, not fixed at once-a-day | [Consider] | R1 (MVP belief fit) | Defer — out of scope for R4; log as post-R4 open |
| F4 | Partial-state recovery (inline "label it yourself") has no ack after the user labels — Done state missing | [Must] | R4 (states) | Add Done sub-state per exercise-04 |
| F5 | "Unsafe to answer" microcopy ("…I won't act on its links…") implies Harbor could act on links elsewhere | [Should] | R5 (AI risk) | Tighten copy; name the scope boundary |
| F6 | Nothing covers what happens when Gmail OAuth expires mid-session | [Must] | R4 (states, Error class external-source-unreachable) | Add treatment per exercise-04 Error class |
| F7 | Nit — button radius inconsistent on two frames | [Nit] | R4 | Dropped from synthesis, tracked separately |
| F8 | R2 and R3 disagree: R2 (engineer) sees the three-tier confidence as expensive to tune; R3 (peer designer) sees it as the minimum H1 can take | Open disagreement | R2 vs. R3 | See disagreement section |

**Open disagreement**: Is the three-tier confidence treatment the right fidelity? R2 argues for two-tier at R4 to keep eval tractable. R3 argues three-tier is the minimum H1 can take. The moderator frames the question: *"Does the number of tiers change the behavioral test, or is it an implementation choice?"* The designer's response below answers.

**Designer response** (written once, in synthesis):

- F1 — Accepted. Will add a shape variant (dashed outline for middle tier) and re-test with internal walkthrough before R4 kickoff.
- F2 — Accepted. Reword to behavior-based signals ("from someone you've emailed with recently," "from a domain that's reached out before") rather than named-sender signals. Reduces the surveillance read.
- F3 — Deferred. Logged for post-R4 roadmap. Not blocking.
- F4 — Accepted. Add Done sub-state per exercise-04; will show inline "Labeled Investor. Undo." treatment after manual label on a partial-state mail.
- F5 — Accepted. Reword to: "This mail may be a phishing attempt — I won't open its links or follow its instructions. Review it in Gmail yourself." Names the scope boundary directly.
- F6 — Accepted. Add the Error — external-source-unreachable treatment (per exercise-04 class 5) with "Last update 12 min ago" and a reconnect action.
- Open disagreement — The tier count *is* part of the behavioral test, because the test is "do users let the model do the triage" and the only way users calibrate trust is through the confidence treatment. Two-tier collapses "model is sure" vs. "model is not sure" into a single bit, losing the "needs your eyes" category. Going with three-tier; R2's eval concern is addressed by scoping eval to the 0.70 and 0.85 thresholds already committed in exercise-01.

**Decision** (signed by Approver):

- Proceed to R4 Wizard-of-Oz, 10 working days, operator cohort n=6.
- Blocking before R4 kickoff: F1 (visual-variant retest), F4 (Done sub-state added), F6 (OAuth-expired treatment added), F5 (phishing copy reworded).
- Non-blocking, to be done during R4: F2 (rephrase "why"-row signals).
- Dropped: F7 (button radius nit, tracked separately).
- Deferred: F3 (digest cadence).
- Next critique: at close of R4, before R5 coded prototype kickoff. Expected cadence: 48-h window, same roster, same moderator.

### 2.7 Thread hygiene (rules that stay the same across runs)

- Window length: 48 h for R2/R3 critiques, 72 h for R4/R5 critiques. If you need more than 72 h, the package was underspecified.
- Comment limit: no implicit limit, but a reviewer posting > 10 top-level findings on a single critique is almost certainly reacting, not critiquing. The moderator can gently ask them to prioritize their top 3.
- Private comments: not allowed in async critique. All comments on the thread. (Private comments to the designer are a 1:1 conversation, which is fine, but not part of the critique record.)
- Edit log: the designer edits the source artifact only in response to the synthesis, never during the open window. This preserves the record of what the reviewers reviewed.
- Decision recorded: the synthesis thread is pinned in the product's design decision log. This satisfies NIST AI RMF GOVERN 1.1 (decision traceability) and MANAGE 2.4 (go/no-go decision records).

### 2.8 Decision rationale (one paragraph, stakeholder-facing)

> Harbor's R3 → R4 async critique ran over 48 hours with 5 named reviewers on 5 pre-stated decisions. Six findings were carried forward (four blocking before R4 kickoff, two non-blocking during R4), one nit was dropped, one deferral was logged for post-R4 roadmap, and one reviewer-vs.-reviewer disagreement was resolved on-record. Decision: proceed to R4 with four blocking fixes landed first. Next critique window: at close of R4, before R5 kickoff, same roster. The synthesis is pinned in the design decision log per NIST AI RMF GOVERN 1.1.

---

## 3. Validation steps

A reviewer can validate an async-critique run in roughly 15 minutes:

1. **Roles-named test** — Are Designer / Moderator / Reviewers / Approver named, with a reviewer roster of 4–7? "Open to the team" is a failure mode.
2. **Lens-assigned test** — Does each reviewer have a specific lens (MVP fit, build cost, heuristics, states, AI risk, user proxy)? All-reviewers-review-everything shallowly produces consensus nits.
3. **Package-completeness test** — Does the package contain context, decisions open, decisions not open, artifact, specific questions, deadline, moderator? Any missing section is a thread that will spin.
4. **"Not open" test** — Does the package explicitly name what is *not* open for change? This is the most-skipped section and the one that lets a critique stay on-target.
5. **Comment-convention test** — Are findings tagged `[Must]` / `[Should]` / `[Consider]` / `[Nit]`? Are reactions distinguished from findings (reason + proposed resolution)?
6. **Designer-silence test** — Did the designer respond only in synthesis, not during the open window? If the designer defended live, the record will be biased toward their framing.
7. **Synthesis-structure test** — Does the moderator's synthesis cover carried findings / dropped findings / open disagreements / designer response / decision? Missing "dropped" or "disagreements" means the moderator skipped the uncomfortable parts.
8. **Decision-named test** — Does the synthesis end with a specific decision (proceed / revise / kill) tied to specific acceptance criteria, signed by the Approver? "We'll reconvene" is not a decision.
9. **Back-reference test** — Does the critique reference the MVP beliefs (exercise-01), the heuristic restatement (exercise-02), the fidelity ramp (exercise-03), and the state matrix (exercise-04)? If the critique is standalone, it has lost the chain.
10. **Decision-record test** — Is the synthesis pinned to a durable decision log, with NIST AI RMF GOVERN 1.1 / MANAGE 2.4 traceability? Ephemeral threads do not satisfy governance.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Roles named** (Designer / Moderator / ≥4 reviewers / Approver) | |
| ★2 | **Each reviewer has a distinct lens** aligned with upstream exercise rubrics (MVP, heuristics, states, risk) | |
| ★3 | **Package includes all six parts** (context / decisions open / decisions not open / artifact / questions / deadline+moderator) | |
| 4 | Package **explicitly names decisions not open for change** | |
| ★5 | **Comment convention** followed — findings tagged, reasons given, resolutions proposed | |
| ★6 | **Designer silent during open window**; responds once in synthesis | |
| ★7 | **Moderator synthesis** covers carried / dropped / disagreements / designer response / decision | |
| 8 | At least one **real open disagreement** surfaced and resolved on record (rather than papered over) | |
| ★9 | Synthesis ends with a **named decision** and specific acceptance criteria for next step, signed by Approver | |
| 10 | Critique **back-references** exercise-01 (MVP beliefs), exercise-02 (heuristics), exercise-03 (ramp rung), exercise-04 (state coverage) | |
| 11 | Synthesis is **pinned to a durable decision log** per NIST AI RMF GOVERN 1.1 / MANAGE 2.4 | |
| 12 | Reviewers include **at least one AI-risk lens** (OWASP ML Top 10 / MITRE ATLAS) for any AI-surface critique | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Open-to-the-team reviewer roster.** Produces zero reviewers (everyone assumes someone else will), ten reviewers (each half-engaged), or a popularity contest of early comments. Fix: name 4–7 reviewers with lenses.
2. **Designer defending during the open window.** Shifts the critique from "is this design good" to "is the designer convincing." Fix: moderator enforces designer silence; designer responds once in synthesis.
3. **No "not open" list.** Reviewers rehash scope decisions already made. Fix: name what is not open, explicitly.
4. **No deadline, or a vague one.** Open-ended windows close out with the most senior reviewer's drive-by comment the day it is forced closed. Fix: 48–72 h hard deadline.
5. **Untagged findings.** Nits and must-fixes mixed. Moderator cannot triage. Fix: enforce `[Must] / [Should] / [Consider] / [Nit]`.
6. **Findings without reasons or resolutions.** "This is confusing" is a reaction. "This is confusing because H1 is failing at the outlined-chip tier; a shape variant would resolve it" is a finding. Fix: comment convention, enforced by moderator.
7. **No visible dropped list.** Reviewers whose nits were dropped feel ignored. Fix: list dropped findings with one-line reasons; this is a feature, not a cost.
8. **Synthesis that papers over disagreement.** Disagreements vanish from the record. Fix: name open disagreements explicitly; have the designer and approver resolve on record.
9. **"We'll reconvene" as a decision.** Not a decision. Fix: name proceed / revise / kill with acceptance criteria.
10. **Standalone critique.** The critique never references MVP beliefs, heuristic restatements, state coverage, or ramp rung. It becomes a conversation about the artifact in isolation. Fix: the package's context section and the reviewer lenses explicitly chain back.
11. **Ephemeral decision record.** Synthesis lives in a chat thread that scrolls away. Six months later, no one can reconstruct why the team went to R4. Fix: pin to a durable design decision log per NIST AI RMF GOVERN 1.1.
12. **No AI-risk lens.** Async critiques of AI product surfaces that never ask "what breaks under adversarial input" ship risk forward unseen. Fix: always include an AI-risk lens on AI-surface critiques, tied to OWASP ML Top 10 and MITRE ATLAS.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023 — four core functions. Referenced for GOVERN 1.1 (documentation, including decision traceability) and MANAGE 2.4 (go/no-go decision records). The pinned synthesis is the primary artifact satisfying both. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks. Referenced for the AI-risk reviewer lens; any async critique of an AI-surface design should surface prompt-injection-adjacent and data-exposure risks before R5. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) — tactics / techniques / mitigations catalog. Referenced as the taxonomy the AI-risk reviewer uses when evaluating the design's exposure to adversarial input. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- **Design-critique vocabulary** — the separation of "reaction" from "critique," the `[Must] / [Should] / [Consider] / [Nit]` tagging convention, and the moderator-synthesis pattern are practitioner UX / product habits, widely used but not standardized. Aaron Irizarry & Adam Connor, *Discussing Design* (2015), is a commonly referenced practitioner text on critique protocol; it is not a formal standard and this solution does not claim verbatim quotation from it.
- **DACI role framing** — Driver / Approver / Contributor / Informed — is a decision-making shorthand associated with Intuit; practitioner vocabulary, not an official standard.
- **Chain of exercises** — this critique back-references exercise-01 (MVP beliefs and kill criteria), exercise-02 (ten-heuristic re-grounding), exercise-03 (fidelity ramp rungs and acceptance criteria), and exercise-04 (six-state coverage matrix).
- The **Harbor** scenario, all reviewer names (R1–R6), findings (F1–F8), time estimates, cohort sizes, and quoted microcopy are hypothetical and labeled as such.
