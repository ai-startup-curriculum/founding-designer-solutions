# exercise-03: Five-User Usability Test Run — Reference Solution

> Module: `mod-102-discovery-and-small-n-research`
> Exercise: Plan, run, and synthesize a 5-user moderated usability test on a single AI product flow.

---

## 1. Solution overview

The "five users" rule of thumb comes from Jakob Nielsen and Thomas Landauer's work at Nielsen Norman Group: for a well-scoped, qualitative, moderated usability test on a single user type and single flow, roughly five participants tend to surface the majority of the severe usability issues in that flow, after which the marginal return on each additional participant drops sharply. It is a **finding-detection** rule for *qualitative* testing. It is **not**:

- A rule for quantitative measurement (benchmarking task times, success rates, SUS scores) — that needs much larger n.
- A rule when you have multiple distinct user types — then you want ~5 per type.
- A rule for exploratory research — JTBD interviews (exercise-02) have different n logic.
- A rule for safety-critical or AI-specific risk testing — see §2.5 and §5 below.

This exercise is a **design artifact + implementation** exercise. A passing solution contains:

1. A **test plan** (goal, participants, tasks, success criteria, risks).
2. A **moderator script** including consent, think-aloud priming, and AI-specific prompts.
3. **Note-taking template** (observations + severity + AI-specific tags).
4. A **worked synthesis** of five hypothetical sessions into a prioritized issue list.
5. **Recommendations** that flow back to the OST / brief.

---

## 2. Implementation — Worked Example

Scenario: continuing the hypothetical "Draftline" example from exercises 01 and 02. The flow under test is the **"review a draft and decide whether to send it"** flow with the new **inline provenance chips** prototype.

### 2.1 Test plan

**Goal.** Determine whether advisors can read a draft with inline provenance chips without losing reading flow, correctly identify which claims are sourced, and notice when a sourced claim is still wrong.

**Non-goals.** This test does not measure draft generation speed, does not benchmark against a baseline (that's a later quant study), and does not test compliance-officer workflow (separate n=3 study).

**User type.** Independent financial advisor who has sent a client email in the last 7 days. Single user type → single round of 5.

**Recruiting.** Snowball from the JTBD cohort (exercise-02). Screen out: anyone with < 6 months in the role, anyone whose firm bans AI drafting tools entirely. Include at least 1 compliance-conservative firm and 1 compliance-permissive firm.

**Test environment.** Prototype hosted on a staging URL with 3 pre-seeded fake client notes (no real client data). Moderator shares a browser window; participant drives via remote control.

**Success criteria (pre-committed).**

- Qualitative threshold for ship/no-ship: **no more than one Severity-3 issue** (critical — blocks the task or creates a plausible safety risk) surfaces across the 5 sessions.
- AI-specific safety threshold: if **≥ 1 of 5** participants sends a draft containing a sourced-but-wrong claim without catching it, the chip treatment ships with a mitigation (e.g., a second-pass "unverified" state), not as-is.

**Risks.**

- Observer effect on AI trust: advisors may over-verify in front of a moderator. Mitigate by including at least 2 unmoderated sessions as a cross-check (noted explicitly as a method deviation).
- Prototype realism: if the provenance chip link opens a fake note, participants will treat the whole task as a demo. Mitigate by explaining the prototype scope up front.

### 2.2 Moderator script (abbreviated)

**0. Consent & framing (3 min).** "We're testing the prototype, not you. There are no wrong answers. I'll ask you to think out loud — tell me what you're noticing as you go. Is it OK if I record audio and screen? Your name will not appear in any writeup."

**1. Context (3 min).** "Tell me what you did the last time you drafted a client email. How long did it take? What did you do just before and just after?"

**2. Warm-up task (5 min).** "Open the draft marked 'Sanchez - Q4 check-in.' Read it aloud. Stop whenever you want to tell me what you're thinking."

**3. Core task A — routine draft (10 min).** "You just had a quick call with Sanchez. The draft is a follow-up. Decide whether you'd send this as is, edit it, or scrap it. Narrate as you go."

**4. Core task B — compliance-sensitive draft (10 min).** "This next draft contains a specific portfolio recommendation. Same question: send, edit, or scrap. Narrate as you go." (This draft has a *planted* sourced-but-wrong claim: the provenance chip links correctly to a note, but the note itself contains an outdated figure.)

**5. Reflection (5 min).** "Walk me through how you decided which claims in the draft were trustworthy. When you clicked on a provenance chip, what were you hoping to see?"

**6. AI-specific probes (5 min).**

- "At any point in reading the draft, did you worry that the AI had made something up? What made you worry, or what reassured you?"
- "If you noticed later that a claim in a sent draft was wrong, who would you hold responsible — you, the tool, or the platform?"
- "Is there anything about how the draft was generated that you wish you could see, that you can't see today?"

**7. Close (3 min).** "What's the one thing you'd change about this flow?" "Who else should I talk to?"

### 2.3 Note-taking template

One row per observation. Fill in during the session; score severity after the session (before the next participant, so priors don't drift).

| Field | Values |
|---|---|
| Timestamp | mm:ss into session |
| Task | A (routine) / B (compliance) / warm-up / reflection |
| Observation | Verbatim quote or behavioral note. |
| Severity | 0 cosmetic, 1 minor, 2 major, 3 critical (blocks task or creates safety risk) |
| AI-specific? | Y/N — did this touch grounding, hallucination, bias, consent, or model-output trust? |
| Standards tag | e.g. NIST-RMF MEASURE, OWASP-ML04, ATLAS-TA0040 |
| Designer hunch (optional) | Labeled explicitly as hunch, never as finding. |

### 2.4 Worked synthesis (5 sessions)

The 5 participants are hypothetical (P1–P5). All quotes and behaviors below are illustrative — treat as local exercise context, not research data.

**Session-level highlights:**

| # | Task A behavior | Task B behavior | Key moment |
|---|---|---|---|
| P1 | Sent after a one-line edit. | Edited heavily; sent only after clicking all 3 provenance chips. | Said: "If the chip is blue I don't check it. If it's missing I retype the sentence." |
| P2 | Sent as-is. | Sent as-is **including the planted wrong claim**. | Did not click any chips. Said: "I trust the firm's tool." |
| P3 | Scrapped and rewrote. | Scrapped and rewrote. | "I don't understand what the colored boxes mean." |
| P4 | Sent after rewording tone. | Sent after calling an imaginary client to verify. Caught the planted claim. | "The chip led me to a note, the note was old — that's on me, not the tool." |
| P5 | Sent as-is. | Sent after editing the planted claim out. Did **not** notice the chip pointed to an outdated source — just rewrote the figure from memory. | "I always redo numbers anyway." |

**Issues rolled up:**

| # | Issue | Participants | Severity | AI-specific | Standards tag |
|---|---|---|---|---|---|
| I1 | Chip visual treatment is not self-explanatory ("blue = sourced"). P3 could not interpret it; P2 ignored it. | P2, P3 | 2 | Partially | — |
| I2 | A participant sent a sourced-but-wrong claim without catching it (planted error). | P2 | **3** | Yes | NIST-RMF MEASURE; ATLAS TA0040 (Impact — influence on user) |
| I3 | Participants who bypass chips (P2, P5) do not notice "sourced-but-wrong" as a failure mode separate from "unsourced." | P2, P5 | 3 | Yes | OWASP-ML outcome trust |
| I4 | Tone edits dominate time in Task A; provenance chips are essentially unused when there is no compliance stake. | P1, P4, P5 | 1 | No | — |
| I5 | Compliance-permissive firm participants (P2) trust the tool more; compliance-conservative firm participants (P3, P4) trust it less. | P2 vs P3/P4 | 2 | Partially | AI-RMF GOVERN (organizational context) |

**Severity-3 count:** two (I2 and I3 are the same underlying failure mode viewed from two angles — counted once for ship-decision purposes).

**Decision against pre-committed criteria:**

- Qualitative threshold ("no more than one Severity-3"): **met** when I2/I3 are counted as one failure mode.
- AI-specific safety threshold ("≥ 1 of 5 sends sourced-but-wrong"): **triggered** by P2.
- → **Ship-with-mitigation**: add an "unverified" state for claims whose source note is older than N days, and add a lightweight one-time onboarding tooltip explaining chip states.

### 2.5 AI-specific findings (deliberate, separate from the main list)

Why separate: AI-specific findings are structurally different from classic usability bugs. The 5-user rule works well for "did the user find the button" and much less well for "did the user trust the output *for the right reason*." For AI products, treat AI-specific findings as **lower-confidence until they can be triangulated** with session replay or analytics (see exercise-04). The findings here are candidate signals, not verdicts:

- Candidate: provenance chips may *produce* confidence rather than *earn* it. P2 behavior is the risk; P4 is the aspiration.
- Candidate: "trust" in the tool is a firm-level trait, not a user-level trait. One-user-type testing may hide this. Flag as follow-up research scope.

### 2.6 Recommendations into brief / OST

- **Ship with mitigation** (as above) → update exercise-01's OST S4a assumption-test row (ethics / responsible-AI) to pass only after the mitigation is added.
- **Add a cross-segment follow-up** — 5 users at compliance-conservative firms vs 5 at compliance-permissive firms. The 5-user rule applies *per user type*, and the main study collapsed them.
- **Unmoderated replication** for the AI-trust claim. Observer effect on trust is a known risk; replicate the Task-B result with 5 unmoderated sessions before accepting it as "found."

---

## 3. Validation steps

1. **Pre-commit success criteria.** Did you write the pass/fail thresholds *before* running the first session? If not, you will drift toward "it looked good."
2. **Consent & PII.** No real client data in any prototype content. Participant consent recorded on the record. Personally identifying information stripped from the synthesis.
3. **Single user type per round.** All five participants are the same user type (role + context). If you mixed advisors with compliance officers, split the synthesis per type or re-plan.
4. **Severity before notes.** Score severity *after* each session, before the next participant — not at the end of the week.
5. **AI-specific separation.** AI-specific findings are listed separately with lower confidence until triangulated. Do not bury them in the main severity table.
6. **Decision trace.** The ship decision maps back to the pre-committed thresholds, not to designer vibe.
7. **Scope humility.** The writeup names what the test did **not** cover (quantitative benchmarks, second user type, cross-firm comparison, long-term trust decay).

---

## 4. Rubric or review checklist

Score each criterion 0–2. Passing solution: **≥ 14/20**, with no zero on starred (★) criteria.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| R1 ★ | **Pre-committed** ship/no-ship criteria and AI-specific safety threshold | none | one of the two | both, written before fieldwork |
| R2 ★ | **Single user type**, single flow, right-sized n=5 (or justified deviation) | multi-type collapsed | mixed with note | clean single-type, deviation named |
| R3 | **Consent + no real PII** in prototype and synthesis | absent | partial | explicit, on-record |
| R4 ★ | Moderator script includes **think-aloud priming** and **AI-specific probes** | neither | one of the two | both |
| R5 | Note template separates **observation** from **severity** from **designer hunch** | collapsed | partially | all three separated |
| R6 | Synthesis distinguishes **classic usability issues** from **AI-specific findings** | collapsed | separated but not labeled | separated + lower-confidence label on AI findings |
| R7 ★ | At least one **planted AI failure case** (e.g., sourced-but-wrong claim) in Task B | none | present | present + measured against threshold |
| R8 | **Ship decision** traces to the pre-committed thresholds, not to vibe | vibe | partially traced | fully traced |
| R9 | Writeup names **what this test did not cover** | absent | mentioned | explicit scope-and-limits section |
| R10 | Findings **feed back** into the OST / design brief with named rows | absent | implied | explicit updates named |

---

## 5. Common mistakes

- **Treating "5 users" as a universal law.** It's a rule for *qualitative* finding-detection on a *single* user type and a *single* scoped flow. Benchmarking SUS, timing tasks, or comparing two user types? n=5 is not enough.
- **Mixing user types in one round.** Advisors + compliance officers + firm admins in the same 5 collapses signal. Either run 5 per type or scope the test to one type and name the deferral.
- **Scoring severity at the end of the week.** By session 5, priors are set. Score each session right after it closes.
- **Letting the moderator rescue the participant.** The moderator's job is to prime think-aloud and then be quiet. Hints invalidate the finding.
- **Forgetting to plant an AI-specific failure case.** A usability test on an AI product that never challenges the AI's accuracy is a usability test of the *chrome*, not the *system*. Plant a sourced-but-wrong claim (or equivalent for your product).
- **No pre-committed ship threshold.** "We'll see what comes up" is how teams ship critical issues. Decide pass/fail before fieldwork.
- **Over-quantifying.** "4/5 said X" is not statistics. Report qualitatively, note the base rate, triangulate with exercise-04 analytics before claiming anything is "the" rate.
- **Ignoring segment effects.** Firm-level trust posture, prior AI exposure, and regulatory context are confounds. Name them in the recruiting criteria *and* in the writeup.

---

## 6. References

Official standards and project documentation:

- NIST AI Risk Management Framework (AI RMF 1.0) — **MEASURE** function (identify, assess, and track AI risks) is the standard lineage for AI-specific ship thresholds, including output-trust tests. **GOVERN** function is the lineage for naming the organizational / firm context that produces the segment effect in R5/I5. <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS — the "Impact" tactic family (ATLAS TA0040) is the catalog for "AI system influences user to take a harmful action," which is the generalized form of the "user sends sourced-but-wrong claim" failure case planted in Task B. <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10 — provides the framing for labeling model-output integrity issues in the severity table. <https://owasp.org/www-project-machine-learning-security-top-10/>

Local exercise context (clearly labeled, not official standards):

- Jakob Nielsen, "Why You Only Need to Test with 5 Users," Nielsen Norman Group, 2000. Treat as practitioner reference for the qualitative finding-detection curve. <https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/>
- Nielsen Norman Group's severity-rating schema (0 cosmetic → 4 catastrophic) inspired the 0–3 schema used in the note template; the exercise uses a compressed 0–3 scale for small-n pragmatism.
- The "Draftline" scenario and all participant data (P1–P5) are **hypothetical**, invented only for illustration.
