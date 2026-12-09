# exercise-02: Designer Interview Loop Build — Reference Solution

> Module: mod-112-design-program-leadership
> Exercise: Build the structured interview loop for the first design hire named in exercise-01, with per-stage rubrics, bias controls, and a go/no-go decision rule.

> Source policy note: this is a **design exercise**. Candidate names, work-sample anecdotes, and compensation references are labelled fixture. The structured-interviewing stance is anchored to the EEOC and NIST AI RMF sources in References.

## 1. Solution overview

The deliverable is the end-to-end interview loop Avery — Harbor's founding designer and interview-loop owner — will run to hire the first design addition named in exercise-01. Assume that pick is a **brand/content designer**: a generalist who can hold the model-scope story (continuous with mod-110), write for the product, and own the top of the brand funnel with Dani. The loop below is written around that role, but the scaffolding — rubrics, bias controls, decision rule — is deliberately role-agnostic so it adapts if exercise-01 selects a product designer or a design engineer instead.

Structured loops matter more at founding stage than at scale, not less. Small-N hiring is where bias has the most leverage: a single interviewer with a strong gut reaction can swing a 5-person panel, and a founding team has no historical hit rate to calibrate against. Structured interviewing — written prompts, anchored rubrics, rating-first debriefs, documented decisions — is the practice the EEOC explicitly endorses as reducing disparate-impact risk, and it is the same "define roles, document decisions" discipline NIST AI RMF GOVERN 2.1 asks of AI system development. Treat the interview loop as a governance artefact, not a sequence of conversations.

Deliverables in this document:

- **Sourcing note** — the post that goes to referral channels and the hiring board.
- **Screener** — a 30-minute phone call with three verbatim questions.
- **Portfolio walk** — a 45-minute trade-off interrogation, not a slide show.
- **Work sample** — a 2-hour live exercise (chosen over take-home; defended in §2.4).
- **Cross-functional panel** — three 45-minute slots with engineering, CEO, and growth.
- **Debrief + decision rule** — rating-first, 90 minutes, documented.
- **Bias controls and 5-candidate audit** — the maintenance protocol.

## 2. Implementation — Worked answer

### 2.1 Pass 1 — Loop topology

The full loop end-to-end. Total candidate time investment: ~6 hours over two weeks. Total panel time: ~9 person-hours per finalist.

| # | Stage                      | Duration | Interviewer(s)                       | Signal detected                                                                 | Gate to next stage                                                         |
|---|----------------------------|----------|--------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| 0 | Sourcing + inbound review  | async    | Avery                                | Minimum bar on role fit, portfolio exists, comp range aligns.                   | Portfolio-link resolves; candidate has shipped ≥1 end-to-end project.      |
| 1 | Screener (phone/video)     | 30 min   | Avery                                | Can name a specific decision, understands founding-stage scope, is honest.      | Score ≥ 9/15 across the three questions in §2.2 AND no 1-rated answer.     |
| 2 | Portfolio walk             | 45 min   | Avery                                | Process clarity, trade-off reasoning, self-authorship, craft.                   | Rubric total ≥ 14/20 AND self-authorship ≥ 3/5 (non-negotiable).           |
| 3 | Work sample                | 2 hr     | Avery observes; async notes          | Reads a brief, names assumptions, makes a call, treats scope as a constraint.  | All four rubric dimensions ≥ 3/5; no dimension at 1.                       |
| 4 | Cross-functional panel A   | 45 min   | Marcus (CTO) or lead eng             | Design-engineering partnership; can disagree without flinching.                 | Slot rubric ≥ 3/5 on "collaboration under disagreement."                    |
| 5 | Cross-functional panel B   | 45 min   | Priya (CEO)                          | Strategic conversation, founder-fit without "culture fit" vagueness.            | Slot rubric ≥ 3/5 on "strategic framing."                                   |
| 6 | Cross-functional panel C   | 45 min   | Dani (head of growth)                | Design-Growth collaboration (continuous with exercise-05).                      | Slot rubric ≥ 3/5 on "cross-functional contract literacy."                  |
| 7 | Debrief + decision         | 90 min   | All five + Avery as facilitator      | Aggregate signal; surface and resolve rating divergence.                        | Decision rule in §2.6.                                                      |
| 8 | Offer or structured decline | async   | Priya extends; Avery writes decline  | —                                                                               | —                                                                           |

Two structural notes. First, Avery runs stages 1-3 alone deliberately: the founding designer must own the top of funnel for the design hire, and panel time is the scarce resource. Second, the three panel slots (stages 4-6) are run in parallel-schedulable 45-minute blocks on a single onsite day; splitting them across days gives the candidate time to recover and the panel time to compare notes before locking in ratings.

### 2.2 Pass 2 — Screener: the three questions

Thirty minutes. Avery opens with two minutes of context on Harbor and the role, then runs the three questions back-to-back. No small talk at the end; the last five minutes are candidate questions. Written notes in a shared doc with the rubric below.

**Q1 — The decision question.** *"Walk me through a specific design decision you made in the last 12 months where two reasonable people could have disagreed with you. What did you choose, why, and what did you give up?"*

Signal: can the candidate name a decision at all (not a project, a decision), and can they articulate the trade-off? Most candidates default to "we did X and users loved it." The question is designed to make that answer fail.

| Score | Behaviour                                                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------------------------------------|
| 1     | Describes a project, not a decision. No trade-off named. Treats the decision as inevitable.                                       |
| 3     | Names a decision and a plausible alternative. Trade-off is stated but shallow ("we picked speed over polish").                    |
| 5     | Names the decision, the alternative, the trade-off, the constraint that forced it, and what they would do differently in hindsight. |

**Q2 — The founding-stage mental-model question.** *"At Harbor, 'ship' can mean a 2-hour Figma handoff for a bug fix or a 6-week push on model-scope copy across the product. How do you think about picking which of those a given week looks like?"*

Signal: does the candidate have a working mental model of founding-stage pace and scope, or do they describe a process (sprint planning, design critiques) that assumes a 30-person org?

| Score | Behaviour                                                                                                                             |
|-------|---------------------------------------------------------------------------------------------------------------------------------------|
| 1     | Describes a process from a mid-stage company. Mentions "sprints," "design reviews," "design ops." Cannot adapt when pressed.          |
| 3     | Acknowledges that pace varies. Describes a reasonable way to triage but defaults to "I'd sync with the PM."                           |
| 5     | Gives a concrete heuristic ("if it blocks a customer this week it jumps the queue"), names the forcing function, admits the ambiguity. |

**Q3 — The truth-telling question.** *"Tell me about a project you shipped that did not work. Not something you killed in design review — something that made it to users and failed. What did you learn?"*

Signal: honesty, and specifically the ability to describe failure in operational terms rather than as a learning narrative. Candidates who have never shipped anything that failed have either not shipped enough or are editing. Both are disqualifying for a founding-stage hire.

| Score | Behaviour                                                                                                                                 |
|-------|-------------------------------------------------------------------------------------------------------------------------------------------|
| 1     | Deflects — "I can't think of one," or names something trivial ("the button colour was wrong"). Reframes failure as "a learning moment."   |
| 3     | Names a real failure. Attribution is mostly external ("the team wasn't aligned"). Learning is generic.                                    |
| 5     | Names a real failure with a specific user-visible consequence. Owns their part. The learning is concrete and transferable.                |

**Screener gate.** Advance if total ≥ 9/15 AND no single answer scored 1. A single 1-score on Q3 is an automatic no-advance — the loop cannot recover from a candidate who cannot name a failure.

### 2.3 Pass 3 — Portfolio walk

Forty-five minutes with Avery, video. The structure is fixed.

- **0:00-0:05 — Context from Avery.** Harbor's state, what the role owns, what the hire's first 90 days look like. This mirrors what will appear in the sourcing note (§2.8).
- **0:05-0:30 — Candidate drives two pieces.** *Not five.* The candidate selects two pieces of work in advance and walks through each for ~12 minutes. Depth over breadth. Avery asks clarifying questions but does not interrupt the arc.
- **0:30-0:40 — Trade-off follow-up.** Avery picks the piece with the most interesting constraint and drills into it: "Why did you resolve it that way? What did you consider and reject? Who pushed back?"
- **0:40-0:45 — Candidate questions.** Avery answers plainly.

**Interviewer prompts (use verbatim or near-verbatim).**

- "Before you show me this piece — what was the thing you were trying to make true for the user that wasn't true before?"
- "Where in this project did you change your mind?"
- "What part of this was yours specifically, versus the rest of the team's?"
- "If you had one more week, what would you have cut, not what would you have added?"

**Rubric.** Four dimensions, 1-5 each, total out of 20. Advance at ≥ 14/20 AND self-authorship ≥ 3/5 (non-negotiable).

| Dimension            | 1                                                 | 3                                                             | 5                                                                            |
|----------------------|---------------------------------------------------|---------------------------------------------------------------|------------------------------------------------------------------------------|
| Process clarity      | Cannot describe steps between brief and ship.     | Describes a reasonable process generically.                   | Walks through the specific sequence; names the forks and the forcing functions. |
| Trade-off reasoning  | Treats the design as inevitable.                  | Names one trade-off when prompted.                            | Names multiple trade-offs unprompted; can defend the rejected alternatives.  |
| Self-authorship      | Cannot distinguish their work from the team's.    | Can say which parts they led when asked.                      | Proactively credits others and claims their own scope precisely.             |
| Craft                | Visibly low fidelity with no justification.       | Appropriate fidelity for the stage of work shown.             | Fidelity is a deliberate choice; written and visual craft both hold up.      |

**Banned behaviours.**

- **Brand-name pattern matching.** "Oh, you worked at [known company], you must be strong" is a disqualified reasoning path. The question is *what did you do there*, not *where did you do it*.
- **Polish-over-process.** A candidate who shows beautifully shipped work but cannot articulate decisions scores lower than a candidate with rougher artefacts and crisp reasoning.
- **Interrupting the arc.** Avery holds questions until the candidate hands off; otherwise fluency of presentation gets confused with quality of thought.

### 2.4 Pass 4 — Work sample

**Decision: 2-hour live exercise, not a take-home.**

Defence: for a brand/content designer, the signal we need is *thinking under a constraint*, not a polished artefact. A take-home optimises for the latter and selects against candidates with existing full-time jobs or care responsibilities — a known bias vector flagged in EEOC guidance on selection procedures. A live exercise also lets Avery see the move from brief → assumptions → first sketch, which is 80% of the role. Reserve take-homes for product-design roles where the deliverable itself is the signal (a Figma file with specs, a prototype). If a take-home is unavoidable, it is paid, and bounded to ≤ 4 hours.

**Sample live prompt (2 hours, with Avery observing on video for the first 20 minutes and the last 20 minutes; candidate works solo in the middle 80).**

> "You have 90 minutes of focused work time, bookended by two 15-minute conversations. Harbor needs a one-page 'about this model' page that tells a prospective Team-tier buyer what Harbor does and does not do. Here is our current model-scope block from the pricing page [link to mod-110 exercise-01 §2.5]. Produce the page as a sketch, a rough Figma frame, or a written outline — whichever lets you show your thinking fastest. Think out loud during the first and last 15 minutes. We are scoring your decisions, not your pixels."

**Scoring rubric.** Four dimensions, 1-5 each. Advance if all four are ≥ 3 AND no dimension is at 1.

| Dimension                                           | What a 5 looks like                                                                                           |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Reads the brief                                     | Repeats the problem back in their own words before picking up a pen. Asks what "Team-tier buyer" means.       |
| Names assumptions                                   | Writes down 3-5 assumptions in the first 10 minutes. Flags which are load-bearing.                            |
| Makes a call and defends it                         | Picks an angle (e.g. "lead with what Harbor doesn't do") and holds it under gentle pushback.                  |
| Treats model-scope commitment as a design constraint | Carries the "never sends on your behalf" promise from mod-110 into the page as a first-class message, not a disclaimer at the bottom. |

**Compensation policy.** Live exercises are unpaid — they are short, interactive, and the candidate leaves with their artefact. Take-homes longer than 2 hours are paid at **$150-200 flat for a 4-hour exercise** <!-- needs-research: confirm compensation range at role-open time against local market comparables; rate is fixture --> and the candidate retains rights to anything they produce. Payment is sent whether or not they advance.

### 2.5 Pass 5 — Cross-functional panel

Three 45-minute slots on a single onsite day. Each interviewer owns a distinct signal and has 2-3 pre-written starter questions; follow-ups are open, but the openers are fixed to reduce drift.

**Panel A — Marcus (CTO) or the lead ML engineer.** *Signal: design-engineering partnership, especially the ability to disagree about scope without flinching.*

- "Describe a time an engineer told you something was infeasible. What did you do next?"
- "Harbor's classifier is right ~85% of the time. How does that number shape what you'd put in the UI?"
- "When have you shipped something you disagreed with? What happened?"

Rubric focus: *collaboration under disagreement* (1-5). 1 = defers or escalates immediately. 3 = negotiates reasonably. 5 = reframes the constraint and brings the engineer back to the design intent without posturing.

**Panel B — Priya (CEO).** *Signal: strategic framing and founder-fit without "culture fit" as a shorthand.*

- "If Harbor had to pick one story to tell investors next quarter — classifier accuracy, user love, or Team-tier revenue — which do you pick and why?"
- "What is one thing you would tell our customers that we are not telling them yet?"
- "Where do you want to be in three years, and does founding-stage work get you there?"

Rubric focus: *strategic framing* (1-5). 1 = defaults to tactics. 3 = can zoom out when prompted. 5 = zooms out and in without being asked, and asks Priya a sharper question back.

**Panel C — Dani (head of growth).** *Signal: Design-Growth collaboration, continuous with exercise-05.*

- "When has a growth experiment forced you to redesign something you had just shipped?"
- "How do you think about the handoff between the landing page and the first-run experience?"
- "Harbor's TTFV is currently 7 minutes. What would you want to measure before you touched the onboarding?"

Rubric focus: *cross-functional contract literacy* (1-5). 1 = treats growth as marketing. 3 = acknowledges the shared surface. 5 = names the contract explicitly (who owns what, where the handoff is, how to resolve conflict) — the language from exercise-05.

**Banned behaviours across all three panels.**

- "Culture fit" as a stated criterion, written or verbal. If an interviewer wants to say it, they must translate it into a specific behaviour and score that.
- Interrupting while the candidate is thinking. Silence is a signal, not a gap to fill.
- Leading questions that invite agreement ("you'd agree that X, right?"). The candidate will agree whether or not they believe it.
- Questions that probe protected characteristics (family status, origin, age, health) — EEOC-prohibited and operationally useless.

### 2.6 Pass 6 — Debrief and decision rule

Ninety minutes, scheduled within 24 hours of the final panel slot. The structure is **rating-first** — the single most important bias control in the loop.

**Step 1 — Written ratings before the meeting (async, 20 min each).**
Every interviewer submits their rubric scores and a 3-sentence written rationale into a shared debrief doc **before** the meeting starts. Ratings submitted after the meeting opens are discarded. No one reads anyone else's ratings yet.

**Step 2 — Ten minutes of silent re-reading at the top of the meeting.**
Avery opens the doc. Every interviewer reads every other interviewer's ratings and rationales silently. No discussion.

**Step 3 — Round-robin, 45 minutes.**
Avery facilitates. Each interviewer speaks for ~5 minutes: their rating, where they are most confident, where they are least confident, what they would need to hear from others to update. No one interrupts. Avery goes last to avoid anchoring.

**Step 4 — Divergence resolution, 20 minutes.**
Avery names the places where ratings diverge by ≥ 2 points and asks the diverging interviewers to argue it. No interviewer is required to concede; the goal is surfacing, not consensus theatre.

**Step 5 — Decision, 15 minutes.**
Decision rule, applied in order:

1. **Unanimous hire** → extend offer.
2. **Any single "strong no" with a concrete, bias-free, rubric-anchored reason** → veto. The dissenter writes the reason into the debrief doc; the loop records why.
3. **4/5 "hire," 1 "no" without a strong-no veto** → CEO (Priya) tiebreaker, with Avery's recommendation on record.
4. **3/5 or lower on "hire"** → no-hire. Avery drafts a structured decline.
5. **Rubric scores ≥ bar but written rationales are shallow or contradictory** → extend loop with one additional 45-minute reference-grounded conversation before deciding.

A "strong no" is not a feeling. It is: (a) a specific behaviour observed in the loop, (b) tied to a specific rubric dimension, (c) not reducible to a protected characteristic or "culture fit."

**Debrief doc template.** Create one per finalist. Fields:

- Candidate name and loop dates.
- Per-stage rubric scores (filled before the meeting).
- Per-stage 3-sentence rationale (filled before the meeting).
- Divergence notes (filled during the meeting).
- Final decision and reason (filled at the end).
- Follow-up actions (reference check, additional conversation, decline draft owner).
- Retention: kept for ≥ 2 years as part of the 5-candidate audit record (§2.7), per EEOC record-keeping expectations.

### 2.7 Pass 7 — Bias controls and the 5-candidate audit

**Controls baked into the loop.**

- Structured prompts: every stage has pre-written openers (§§2.2, 2.3, 2.5).
- Anchored rubrics: every score has a 1/3/5 behavioural description, not just an adjective.
- Rating-first debrief: written scores precede discussion (§2.6).
- Banned-behaviours list: written, not implied (§§2.3, 2.5).
- Fixed decision rule: documented before the first candidate enters the loop (§2.6).
- Record retention: debrief docs kept for the audit.

**The 5-candidate audit.** Every time five candidates complete the full loop (not just the screener), Avery runs a one-hour audit. Three questions:

1. **Pipeline composition.** Has the inbound pipeline skewed by background (bootcamp vs. degree vs. self-taught), by geography, by seniority, by prior-employer tier? Any dimension where one category is > 2x the next triggers a sourcing review — not a change to the bar.
2. **Loop drop-off.** At which stage are candidates dropping out, and does the drop-off cluster by any demographic signal Avery can observe? If the screener-to-portfolio conversion rate differs by > 20 percentage points across any visible category, the screener prompts get re-reviewed.
3. **Rubric calibration.** Are any rubric dimensions clustering at 3? If so, the anchors are too generic and get rewritten before the next five candidates.

The audit output is a one-page memo appended to the loop's governance doc. This maps directly to NIST AI RMF GOVERN 2.1: named owner (Avery), defined roles, documented decisions, retained records.

### 2.8 Pass 8 — The sourcing note

The post that goes to referral channels, hiring boards, and the design-community networks Avery already operates in. Short, transparent, and explicit about the loop.

> **Harbor is hiring our second designer — a brand/content designer.**
>
> Harbor is a founding-stage AI inbox assistant (classify, digest, summary; we don't send on your behalf). We're 18 months in, ~120 paying customers, closed a ~$4M seed, team of 9. Avery is our founding designer; this role partners with Avery and reports to Priya (CEO).
>
> **What success looks like at 90 days.** You own the model-scope story end-to-end — the pricing page, the "about this model" page, the first-run copy, the top of the brand funnel. You've shipped at least one piece of writing that survived a sceptical-customer call unchanged.
>
> **What the loop entails.**
> - 30-minute screener with Avery
> - 45-minute portfolio walk with Avery (two pieces, deep)
> - 2-hour live exercise (on-site or remote; unpaid, but you keep what you make)
> - Three 45-minute panels: engineering, CEO, head of growth
> - 90-minute debrief; decision within 48 hours
>
> We publish our rubrics in advance; you'll see them before each stage. We rate before we debrief. If we say no, we'll tell you why in writing.
>
> **Compensation.** $140k-$175k base, 0.4-0.8% equity, standard founding-team benefits. Range is real; we'll place you in it based on scope and experience, not negotiation stamina. <!-- needs-research: confirm compensation range at role-open time against local market comparables; rate is fixture -->
>
> **Apply.** [link]

**Banned sourcing language.** "Rockstar," "ninja," "wear many hats," "work hard play hard," "fast-paced," "scrappy" (unqualified), "A-player," "unicorn." These phrases filter against candidates who read them as either aggression or chaos signalling — a known pipeline-composition vector. Replace with specific behaviours ("you'll own the model-scope story end-to-end") or specific stage context ("founding-stage pace means your week will swing between 2-hour fixes and 6-week pushes").

## 3. Validation steps

1. Does every stage in §2.1 have a named owner, a duration, and a go/no-go gate?
2. Are all three screener questions written verbatim, with 1/3/5 anchors per question, not just adjectives?
3. Does the screener gate require a floor on the truth-telling question specifically?
4. Is the portfolio walk structured as a trade-off interrogation (two pieces, deep) rather than a slide show (five pieces, shallow)?
5. Is the work sample bounded to ≤ 2 hours live, or paid if a take-home exceeds that bound?
6. Does the work-sample rubric explicitly score "treats model-scope as a constraint"?
7. Does each of the three cross-functional panels have 2-3 verbatim starter questions and a named signal?
8. Is "culture fit" written down as a banned criterion, not just implied?
9. Is the debrief rating-first — written scores submitted before the meeting opens?
10. Is the decision rule unambiguous, with the strong-no veto defined operationally (behaviour + rubric dimension + no protected characteristic)?
11. Is the 5-candidate audit scheduled and its three questions documented?
12. Does the sourcing note publish the compensation range and the loop structure up-front?

## 4. Rubric or review checklist

Score each 0/1/2. Starred items are must-pass; any starred item at 0 blocks the solution.

| # | Criterion                                                                                                   | 0                                             | 1                                     | 2                                                              |
|---|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------------------------------|----------------------------------------------------------------|
| 1*| Every stage has a named owner, duration, and gate.                                                          | Missing fields.                               | Partial; one stage ambiguous.         | Full topology table.                                           |
| 2*| All rubrics are anchored with 1/3/5 behaviours, not adjectives.                                             | Adjectives only.                              | Mixed.                                | Behaviourally anchored throughout.                             |
| 3 | Screener has three questions and the truth-telling question is non-negotiable.                              | Fewer or missing truth question.              | Present but not gated.                | Present and gated.                                             |
| 4 | Portfolio walk caps pieces at two and drives trade-off follow-up.                                           | Five-piece slide show.                        | Two pieces, no follow-up.             | Two pieces with explicit trade-off interrogation.              |
| 5*| Work sample is ≤ 2 hours live or paid.                                                                      | Unpaid, >2 hours.                             | Partially bounded.                    | Fully bounded or paid.                                         |
| 6 | Cross-functional panels have pre-written openers and a signal per slot.                                     | Freeform.                                     | Signal without openers.               | Both present per slot.                                         |
| 7*| Debrief is rating-first with written submissions before the meeting.                                        | Discussion then rating.                       | Rating during meeting.                | Rating async before meeting.                                   |
| 8*| Decision rule is written, including the strong-no veto definition.                                          | Absent.                                       | Present but vague.                    | Operational: behaviour + rubric + no protected characteristic. |
| 9 | Banned behaviours are written down for each stage that needs them.                                          | Absent.                                       | Mentioned.                            | Enumerated.                                                    |
| 10| 5-candidate audit is scheduled with specific questions.                                                     | Absent.                                       | Mentioned.                            | Scheduled with three specific questions and output.            |
| 11| Sourcing note publishes compensation range and loop structure.                                              | Neither.                                      | One of the two.                       | Both, with named banned language.                              |
| 12| References cite EEOC and NIST AI RMF; fixture material is labelled.                                         | Neither cited.                                | One cited.                            | Both cited and fixture labelled.                               |

**Scoring rule.** Max 24. Pass at ≥ 19 AND all starred items at 2.

## 5. Common mistakes

1. **Panel is all engineers.** No cross-functional signal; the designer is evaluated as if they are a visual-only IC. Harbor needs the Dani slot (Design-Growth) and the Priya slot (strategic framing).
2. **Portfolio walk is a slide show, not a trade-off interrogation.** Candidate presents five pieces at eight minutes each, nobody drills in. Avery leaves with no new information.
3. **"Culture fit" is a stated criterion.** Either translate it into a specific behaviour and score that, or strike it.
4. **Take-home work is unpaid and >2 hours.** Filters against candidates with full-time jobs and care responsibilities. A known EEOC-relevant pipeline-composition risk.
5. **Debrief rating happens after discussion.** The most confident voice in the room sets the anchor and everyone else tunes to it. Rating-first is non-negotiable.
6. **No bias audit scheduled.** The loop has controls but no feedback mechanism; drift goes undetected until it's a pattern.
7. **Single-interviewer veto with no documented reason.** A "strong no" without a behaviour, rubric dimension, and bias-free rationale is a gut call, not a veto.
8. **Compensation range withheld from the sourcing note.** Selects for candidates willing to negotiate against an invisible number; a known gender-pay-gap contributor.
9. **Rubric anchors are adjectives ("strong," "excellent," "great")** rather than behaviours. Interviewers calibrate to their own gut; cross-interviewer scores don't compare.
10. **No cross-reference to the shipped product.** The work sample does not use Harbor's actual model-scope commitment from mod-110 — so the loop cannot test whether the candidate will honour it in writing.

## 6. References

### Official standards and frameworks

- U.S. Equal Employment Opportunity Commission (EEOC) — structured-interviewing and non-discrimination principles; the rating-first debrief, written rubrics, the strong-no veto definition, and the 5-candidate audit are the practices this exercise uses to reduce disparate-impact risk and support consistent, documented hiring decisions. https://www.eeoc.gov/
- NIST AI Risk Management Framework (AI RMF 1.0), GOVERN 2.1 on organisational roles and responsibilities — the loop defines a named owner (Avery), the role each interviewer plays, and the debrief doc as a decision record retained for audit. https://www.nist.gov/itl/ai-risk-management-framework

### Local exercise context (practitioner, not official standard)

- Harbor fixture: company stage, team composition, candidate scenarios, portfolio anecdotes, and all compensation figures are HYPOTHETICAL FIXTURE. Any dollar range marked with `needs-research` must be re-validated against the local market before the role is opened.
- "Portfolio walk," "work sample," "rating-first debrief," and "disparate impact" are working practitioner vocabulary; the last term is borrowed from EEOC usage.
- Cross-references:
  - **exercise-01** of this module — the role being hired (assumed brand/content designer here; adjust Dani/Priya/Marcus panel emphases if exercise-01's pick differs).
  - **exercise-05** of this module — cross-functional contracts, which Panel C explicitly tests through Dani's slot.
  - **mod-110 exercise-01 §2.5** — the model-scope block referenced in the work-sample prompt (§2.4); the candidate must treat it as a design constraint, not a footnote.
