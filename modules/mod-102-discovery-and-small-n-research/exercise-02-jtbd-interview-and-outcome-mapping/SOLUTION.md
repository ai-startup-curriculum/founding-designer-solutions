# exercise-02: JTBD Interview and Outcome Mapping — Reference Solution

> Module: `mod-102-discovery-and-small-n-research`
> Exercise: Run a Jobs-to-be-Done (JTBD) interview and map the output to desired outcomes.

---

## 1. Solution overview

Jobs-to-be-Done is a research lens that asks: *what progress is the customer trying to make, and in what circumstances?* Two closely related but distinct schools:

- **The "switch interview"** popularized by Bob Moesta and Chris Spiek (adopted by Clayton Christensen in *Competing Against Luck*, HarperBusiness, 2016): reconstruct the timeline of a real recent switch to a product, from first thought to habit.
- **Outcome-Driven Innovation (ODI)** by Tony Ulwick (*Jobs to be Done: Theory to Practice*, Idea Bite Press, 2016): decompose a job into desired outcomes phrased in a structured template (*direction of improvement + metric + object of control + contextual clarifier*), then ask customers to rate each on importance and current satisfaction to find underserved outcomes.

A founding designer rarely has time for a full ODI study (which traditionally needs n ≥ 100 for outcome rating). The founding-stage move is a **hybrid**: run a small number (4–8) of Moesta-style switch interviews, then translate their "forces of progress" into ODI-style outcome statements so the engineering team has something testable.

This exercise is a **design artifact** exercise. A passing solution contains:

1. A **discussion guide** suitable for a 45–60 minute switch interview.
2. **One full worked transcript synthesis** of a single interview, broken into the four JTBD forces.
3. **An outcome map** of at least 6 outcome statements written in the ODI template, each tagged with importance (as expressed by the interviewee) and current satisfaction.
4. **Named cross-cutting pattern(s)** — e.g., "all interviewees mentioned fear of hallucination before mentioning tone."
5. A **recommendation** of which 1–2 underserved outcomes become inputs to the Opportunity Solution Tree (exercise-01).

---

## 2. Implementation — Worked Example

Scenario (hypothetical, for illustration only): same "Draftline" AI drafting assistant for independent financial advisors introduced in exercise-01.

### 2.1 Discussion guide (45–60 min)

Timing is aggressive; the interviewer should feel comfortable skipping any section rather than rushing.

**Opening (2 min)**

> "Thanks for making time. I'm going to ask you about the last time you changed how you draft client emails. I'm not going to demo anything or show screens. I'd rather you do the talking — I'll mostly listen. Is it OK if I record so I don't have to take notes?"

Confirm recording consent on the record. Confirm that no client PII should be read aloud.

**Timeline reconstruction (25–30 min)**

The "four forces" are reconstructed by walking the timeline in both directions from the *purchase moment* (the first time they used Draftline in anger, not the first time they tried it).

- **First thought** — "Take me back to the first time you thought: there has to be a better way to draft these emails. What was happening that day?"
- **Passive looking** — "Between that first thought and the day you actually tried Draftline, what did you notice? What did you try? What made you keep going instead of stopping?"
- **Active looking** — "What finally made you decide you *had* to try something? What was the event?"
- **Deciding** — "Walk me through the day you first used Draftline on a real client email. What were you doing in the hour before? What did you do in the hour after?"
- **First use** — "What was the moment you thought 'this is actually working' or 'this is not going to work'?"
- **Habit or abandonment** — "Thirty days later, what did a typical Thursday look like?"

The four forces of progress (Moesta) are then mapped from the timeline:

1. **Push of the current situation** — what made the old way painful enough to look?
2. **Pull of the new solution** — what did they imagine the new world looking like?
3. **Anxiety of the new solution** — what worried them about switching?
4. **Habit of the present** — what inertia kept them from switching sooner?

**AI-specific probes (5–10 min)**

(These probes exist because the "neutral" JTBD guide underestimates AI-specific anxieties; this is the practitioner adaptation.)

- "Was there a moment you worried the draft was wrong? Walk me through that moment."
- "If the draft said something your client would find odd, who do you think would be at fault — you, or the tool, or the platform?"
- "Have you ever not sent a draft because you were worried about something you couldn't quite point at?"

These anxieties map to risks catalogued by MITRE ATLAS and the OWASP Machine Learning Security Top 10 (grounding / output-trust failure modes); surfacing them in interview form is how designer research feeds the **MAP** and **MEASURE** functions of NIST AI RMF (see references).

**Close (3 min)**

- "If I built a different version of this that solved exactly the thing that still bothers you, what would have to be true about it?"
- "Who else should I talk to? Anyone whose situation looks different from yours?"

### 2.2 Worked synthesis of one interview

Interviewee: "P-4" (a hypothetical participant; not a real person).

**Timeline (reconstructed in the interviewer's words after the call):**

- Week −8: bad Monday, 40 unread CRM notes, two clients unhappy about silence.
- Week −6: Googles "ChatGPT for financial advisors," finds blog posts, bookmarks two tools.
- Week −4: colleague mentions Draftline at a conference. Signs up that night.
- Day 0: sends one real email after three test drafts. Takes ~12 min instead of ~35 min.
- Day +14: stops using the tool for high-value clients because "I don't trust it enough and I don't know what it used."
- Day +30: uses it only for check-ins, not for anything regulated.

**Four forces:**

| Force | Quote (verbatim, local exercise context) | Interpretation |
|---|---|---|
| Push | "I was writing the same four emails over and over and still falling behind." | Admin volume → worse client experience. |
| Pull | "I thought: if a draft is 80% there, I just polish it and I'm done." | Imagined a *co-author*, not an *author*. |
| Anxiety | "I kept thinking: what if it makes up a number about their portfolio?" | Hallucination / grounding anxiety. AI-specific. |
| Habit | "My phone is where I write to clients. The tool is in a browser tab I forget about." | Surface / workflow inertia. |

**AI-specific anxiety signal:** P-4's anxiety was *not* resolved by trying the tool. It got *stronger* as they used it, because they could not see what the draft used as source material. This matches two other interviews and shows up in session replay as hover-and-cancel on the "Send" button on compliance-sensitive drafts.

### 2.3 Outcome map (ODI-template outcomes)

Template: **"Minimize / Maximize the [metric] [object] when [context]."**

Each outcome is tagged with the interviewee's expressed *importance* (High / Medium / Low) and *current satisfaction* with Draftline (High / Medium / Low). An outcome is **underserved** when Importance ≥ High and Satisfaction ≤ Medium.

| # | Outcome statement | Importance | Satisfaction | Underserved? |
|---|---|---|---|---|
| OC1 | Minimize the time to go from "client note exists" to "email sent" when the note is routine. | High | High | No |
| OC2 | Minimize the likelihood of sending a factual claim that is not supported by the client's own notes when drafting a compliance-sensitive email. | High | Low | **Yes** |
| OC3 | Minimize the time spent verifying a drafted claim against the source note when preparing a draft for compliance review. | High | Low | **Yes** |
| OC4 | Maximize the interviewer's confidence that the tone of the draft sounds like them when sending to long-term clients. | High | Medium | **Yes** |
| OC5 | Minimize the number of context switches between email client and the tool when writing a short reply. | Medium | Low | — |
| OC6 | Minimize the time between a client note being added to CRM and the drafter being prompted that a draft could be generated. | Low | Low | — |
| OC7 | Minimize the risk that the AI draft learns the advisor's voice from data the advisor did not consent to share. | High | (not asked) | **Needs follow-up** |

OC7 is the designer's responsibility to put on the map even if the interviewee did not raise it; it tracks a documented AI-system risk (training-data consent / membership inference risk — see OWASP ML Top 10 ML04) and belongs in the outcome layer so it is not forgotten later.

### 2.4 Cross-cutting patterns (from ≥ 3 interviews)

- **Pattern A — Anxiety grows with use, not down.** Three of four hypothetical interviewees reported being *more* worried about accuracy at week 4 than at week 1. This contradicts the designer's prior assumption that "trust compounds with exposure."
- **Pattern B — Compliance is the second shoe.** Interviewees who stopped using Draftline for high-value clients all cited compliance review burden, not draft quality.
- **Pattern C — Surface over substance.** Three of four said they'd use the tool more if it lived where they already wrote email, independent of any quality change.

### 2.5 Recommendation into the OST

Feed these two underserved outcomes into exercise-01's Opportunity Solution Tree as opportunities:

- OC2 / OC3 ("show me what the draft used, so I can trust it and so compliance can review it faster") → appears in the OST as **O4** ("I'm scared it will hallucinate") and **O5** ("compliance review is slow"). This is why the OST in exercise-01 picked the inline-provenance-chips bet: the JTBD evidence pointed there first.
- OC7 (consent / training data) → appears as an **assumption test** (ethics / responsible-AI row) on whatever bet ships, not as a feature-level opportunity.

---

## 3. Validation steps

1. **Consent and PII.** Confirm on the record that the participant consented to recording and that no third-party PII will be read aloud. Without this, the research artifact is unusable regardless of quality.
2. **Timeline test.** For the worked interview synthesis, can a reader place every quote on the timeline with a specific "day ±N"? If quotes are untethered from time, the synthesis is a theme summary, not a JTBD switch interview.
3. **Four-forces test.** Each of the four forces has at least one direct quote from the interview. If any force has zero quotes, the interviewer failed to explore it — note the gap explicitly rather than confabulate.
4. **Template adherence.** Every outcome statement matches the ODI template (direction of improvement + metric + object of control + context). Rewrite outcomes that do not.
5. **Underserved-flag integrity.** An outcome is marked "underserved" only when Importance ≥ High and Satisfaction ≤ Medium. Do not promote outcomes to "underserved" based on the designer's own hunch.
6. **AI-specific anxiety named.** At least one outcome in the map names an AI-specific failure mode (grounding, data consent, bias, misuse). If none, re-interview or note the gap before moving on.
7. **Traceability.** Each row in the outcome map traces back to at least one quote or timeline event. "Inferred" is acceptable only if labeled as such.

---

## 4. Rubric or review checklist

Score each criterion 0–2. Passing solution: **≥ 14/20**, with no zero on starred (★) criteria.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| R1 ★ | Discussion guide reconstructs a real **timeline**, not a list of opinion questions | opinion survey | mixed | pure timeline |
| R2 ★ | Four forces (push, pull, anxiety, habit) are each explored with specific probes | <2 forces | 3 forces | all 4 |
| R3 | **Consent + PII** handling explicit in the guide | absent | mentioned | on-record + PII guidance |
| R4 ★ | Worked synthesis contains a timeline **with dated events** and **verbatim quotes** mapped to each force | neither | one of the two | both |
| R5 | Outcome statements follow **ODI template** consistently | mixed shapes | mostly | all |
| R6 ★ | **Underserved outcomes** flagged via Importance × Satisfaction, not designer hunch | hunch-based | mixed | rule-based |
| R7 | At least one outcome names an **AI-specific risk** (grounding, consent, bias, misuse, drift) | absent | named but not sourced | named + sourced to interview or standard |
| R8 | **Cross-cutting patterns** named across ≥ 3 interviews (or explicit note that only one interview was run) | not attempted | asserted | supported |
| R9 | Clear **recommendation** on which outcomes become OST inputs | absent | implied | explicit + tied to a specific OST branch |
| R10 | Synthesis would survive an **audit** — every claim is traceable to a quote, a timeline event, or a cited standard | opaque | partial | fully traceable |

---

## 5. Common mistakes

- **Running an opinion interview instead of a switch interview.** "What features would you like to see?" is not JTBD. JTBD reconstructs a timeline.
- **Interviewing current, happy users only.** The richest JTBD data comes from recent switchers and recent *abandoners*. If every interviewee is a power user, you are studying ceiling behavior, not demand.
- **Writing outcomes in feature language.** "Add a provenance panel" is not an outcome. "Minimize the time spent verifying a drafted claim" is.
- **Skipping AI-specific anxieties.** A generic JTBD guide lifted from Christensen or Ulwick will not elicit hallucination / grounding / consent anxieties on its own. Add AI-specific probes.
- **Letting importance and satisfaction be rated by the designer.** The interviewee rates them, implicitly in a switch interview or explicitly on a Likert scale. The designer records.
- **Collapsing the switch to a single moment.** The timeline runs from *first thought* to *habit*. Early anxieties are on the left of the timeline, post-use anxieties are on the right; they are different outcomes.
- **No "who else should I talk to" at the end.** Snowball recruiting is how small-n discovery stays efficient. Not asking is the single highest-cost small mistake.

---

## 6. References

Official standards and project documentation:

- NIST AI Risk Management Framework (AI RMF 1.0) — **MAP** function (characterize context of use, including user populations and failure modes the system might create) and **MEASURE** function (identify, assess, and track AI risks). JTBD outcome maps feed both. <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — used in OC7 to justify naming a training-data-consent / membership-inference outcome even when interviewees do not raise it unprompted (ML04 Membership Inference Attack, ML02 Data Poisoning Attack, ML06 AI Supply Chain Attacks). <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — tactic / technique catalog for ML threats; useful for drafting AI-specific anxiety probes in the interview guide (output integrity, model evasion, model inversion, etc.). <https://atlas.mitre.org/>

Local exercise context (clearly labeled, not official standards):

- Clayton Christensen, Taddy Hall, Karen Dillon, David Duncan, *Competing Against Luck: The Story of Innovation and Customer Choice* (HarperBusiness, 2016) — Jobs-to-be-Done framing.
- Tony Ulwick, *Jobs to be Done: Theory to Practice* (Idea Bite Press, 2016) — ODI outcome statement template.
- Bob Moesta and Chris Spiek's "switch interview" method — the four-forces framing used in §2.1 is from their practitioner corpus.
- Interviewee "P-4" and the Draftline scenario are **hypothetical**, invented only for illustration.
