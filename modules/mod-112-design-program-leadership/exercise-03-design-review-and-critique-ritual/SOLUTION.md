# exercise-03: Design Review and Critique Ritual — Reference Solution

> Module: mod-112-design-program-leadership
> Exercise: Design the weekly ritual — attendees, agenda, feedback rules, decision log, skip conditions — that keeps design decisions legible to engineering and the founders.

> Source policy note: this is a **design exercise**. Meeting anecdotes and attendee commentary are labelled fixture. Governance and accessibility anchors are tied to the official sources in References.

## 1. Solution overview

Design REVIEW and design CRITIQUE are two different meetings with two different jobs, and conflating them is the single most common reason a founding team's design ritual decays into either theatre or avoidance. A review is closed-loop: a decision is expected to come out of the room, it gets logged, and the team moves. A critique is open-loop: the work is examined for craft, pattern, and taste, and no decision is required. Either one is defensible on its own. A ritual that pretends to be both will reliably fail at both — decisions never close because someone always has one more observation, and craft never deepens because the pressure to ship squeezes reflection out of the room.

At nine people, Harbor cannot afford two weekly meetings. The exercise is to pick ONE, call it by its actual job, and keep the other job from leaking in. The recommendation in this solution is a weekly 60-minute **design REVIEW** as the primary ritual, with a **quarterly** 90-minute open critique for the craft work. The review is the mechanism through which Avery's decisions stay legible to Marcus (CTO) and the ML engineer whose work intersects the inbox classification surface, and through which the founders stay roughly current on what the product is becoming. The quarterly critique is where Avery takes care of her own practice, which a solo designer otherwise has no venue for.

This solution delivers:
- A meeting spec (cadence, length, time slot) with the pick defended.
- An attendee list separating required, optional, and banned roles.
- A time-boxed agenda template, copy-pasteable.
- Six feedback rules, each tied to the anti-pattern it closes.
- Mandatory accessibility and model-scope check-ins before any decision is logged.
- A decision-log template with field definitions and a worked example.
- Three named skip conditions with a logging convention.
- A first-month warm-up plan and drift signals with interventions.

## 2. Implementation — Worked answer

### 2.1 Pass 1 — Which ritual, when, and why

**Pick: one weekly design REVIEW, 60 minutes, closed-loop.**

Defence of each parameter:

- **Weekly, not bi-weekly.** Harbor's engineering cadence ships every one to two weeks (fixture). A bi-weekly review introduces a latency the team cannot absorb: at any given moment, something is already in build against a design the room has not seen. Weekly keeps the review ahead of the build queue rather than chasing it.
- **60 minutes maximum, hard stop.** If the agenda is light, the meeting ends early and the time is returned. The meeting is never extended "because we have time" — extension is the first drift signal (see §2.8).
- **Tuesday 10:30-11:30 (fixture).** Placed after Monday engineering standup (so the eng roadmap for the week is known when design items are prioritised) and well before Friday demo (so review decisions can hit a demo if they're meant to).
- **Closed-loop by default.** A review that routinely ends without a logged decision is a critique in disguise. See §2.6 for the log and §2.4 rule 6 for how prior decisions are protected.

**Quarterly critique, 90 minutes, no decisions.** Avery picks the work — explicitly not shipping work. This can be a competitor teardown, a pattern she's unsure about, a dead end she wants to post-mortem, or a sketch for something two quarters out. The founders are invited but not required. The rule that distinguishes it from the review: nothing said in critique becomes a change order. If an idea from critique deserves to ship, it enters the review queue next week like any other item.

### 2.2 Pass 2 — The attendee list

| Role | Required | Optional | Banned | Rationale |
| --- | --- | --- | --- | --- |
| Avery (founding designer) | yes (host) | — | — | Owns the agenda, the walkthrough, the log entry, and the skip call. |
| Engineer(s) on the surface | yes | — | — | The build happens against their understanding. If they weren't in the room, the decision does not bind their code. |
| Priya (CEO) **or** Marcus (CTO) | yes (one, alternating) | — | — | A single founder keeps the review connected to strategy without turning it into a founder forum. Alternating prevents founder-capture of design direction. |
| Dani (head of growth) | — | yes, if the surface is activation / onboarding / pricing | — | Growth-adjacent surfaces need Dani's experiment context (fixture: continuous with mod-110). Not a standing seat. |
| Rafi (CS contractor, 0.5 FTE) | — | yes, if a support signal triggered the surface | — | Brings the user-voice that engineered a design brief; stays in only for the item they informed. |
| ML engineer | yes, if the surface renders model output | — | — | Classification, digest, and summary surfaces are design-ML joint artefacts. Reviewing them without the ML engineer invites copy that overstates model capability. |
| Anyone else ("I'd like to sit in") | — | — | **banned** | Observer presence turns critique into performance. If someone has a stake, they're on the list by role; if they don't, they can read the log. |

The banned-observer rule is explicit because it is the easiest one to violate socially ("I just want to learn"). The cost is paid by the designer, who adjusts her walkthrough for the audience she doesn't know. The remedy: Avery publishes the log to the whole team; the ritual stays small.

### 2.3 Pass 3 — Agenda template (time-boxed)

The agenda below is copied verbatim into every weekly invite. Minutes are not approximate.

> **Design Review — Tuesday 10:30-11:30**
>
> **0:00-0:05 — Context (Avery).** Problem one-liner. The decision being requested. What is fixed (scope, constraint, prior decision) and what is open.
>
> **0:05-0:25 — Walkthrough (Avery, uninterrupted).** Designer presents the artifact end-to-end. Attendees hold feedback. Only clarifying interjection permitted: "I'm lost on X" — then the walkthrough resumes.
>
> **0:25-0:45 — Structured critique and clarifying questions.** First 5 minutes: questions only ("Why did you...", "What happens if..."). Remaining 15 minutes: judgements, framed per §2.4 rules.
>
> **0:45-0:55 — Decision.** Host calls one of: **go** (ship as reviewed), **revise** (named revisions, re-review not required unless specified), **hold** (named blocker, re-review scheduled). Dissent recorded by name and reason.
>
> **0:55-1:00 — Log and follow-ups.** Avery writes the log entry live. Follow-up owner named. Accessibility and model-scope check-ins closed (see §2.5). Meeting ends.

Two disciplines encoded here:

- **The 5-minute questions-before-judgements window** at the start of critique. Judgements before questions reliably produce feedback that attacks a strawman of the design because the critic has not yet seen what the designer actually did.
- **The "revise" verdict is not a re-review trigger by default.** Most revisions are small and don't need another hour of eight people's time; they get verified by Avery and the engineer on the surface. Re-review is only scheduled when the host explicitly calls it. This prevents the ritual from becoming a loop that never closes.

### 2.4 Pass 4 — Feedback rules

Six rules. Each is paired with the anti-pattern it exists to close.

1. **Questions before judgements for the first 5 minutes of critique.** Phrase "Why did you ___?" before "You should ___." Closes: *the strawman critique* — attacking a design the designer didn't actually make.
2. **Specific over global.** "The CTA label reads as ambiguous between 'start' and 'resume'" beats "the CTA is weird." If feedback can't be made specific, it's an impression, not a critique — acknowledge it and move on. Closes: *vibes-based review* — feedback that cannot be acted on and so poisons the next twelve decisions.
3. **Hold feedback until the designer finishes the walkthrough.** No mid-walkthrough interjection except the single permitted clarifier "I'm lost on X." Closes: *the derailment* — the first comment at minute six redirecting the entire discussion away from the decision on the table.
4. **Attack the decision, not the designer.** Feedback is on the artifact. "This flow mis-handles the empty state" never becomes "you always mis-handle empty states." Closes: *designer-as-defendant* — the dynamic where the designer spends the back half of the hour defending themselves rather than the work.
5. **Aesthetics are not a gate.** Colour and type preferences do not block ship unless they fail a named criterion — WCAG 1.4.3 (contrast) or 1.4.1 (use of colour) being the usual two. "I'd have picked a different green" is noted and discarded. Closes: *the aesthetic drive-by* — a founder's taste overriding a design decision for which taste was not the brief.
6. **No re-opening a logged decision without new information.** If a decision was logged in a prior week, dissent in a later week must name the new signal (a user interview, a metrics shift, a shipped experiment, an engineering constraint that emerged). Closes: *scope creep via re-opening* — the decision that gets relitigated every six weeks because someone changed their mind in the shower.

These rules are read aloud by the host at the first review of each quarter. Avery does not negotiate them mid-meeting.

### 2.5 Pass 5 — Accessibility and model-scope check-ins

Every review closes with two mandatory check-ins **before** the decision is logged. Both are one-line log entries, not debates. If either is unknown, the default decision is **revise**, not **go**.

**Accessibility check-in.** The surface under review has been checked against the following WCAG 2.1 success criteria (W3C Recommendation, 2018):

- **1.3.1 Info and Relationships** — semantic structure is present and correct (headings, landmarks, lists, form labels). Not a visual style question.
- **1.4.3 Contrast (Minimum)** — text and meaningful graphics meet the 4.5:1 / 3:1 ratios as applicable.
- **2.1.1 Keyboard** — every interactive element on the surface is reachable and operable without a pointing device.
- **4.1.2 Name, Role, Value** — components have the name, role, and value that assistive tech needs to describe them.

If any of these four is **unknown**, the surface is not shipped. The log entry is `pass`, `revise`, or `unknown`. There is no `we'll handle it in QA` option. Cross-reference mod-109 for how the checks themselves are run; the review is the forcing function, not the test itself. (WCAG 2.2, W3C Recommendation 2023, adds criteria Harbor should adopt as it matures; the review floor stays at the four above for now.)

**Model-scope check-in.** If the surface describes what Harbor does — a landing page section, an in-product tooltip, an onboarding step, an empty state — the copy has been checked against the model-scope block from mod-110 exercise-01 §2.5. Harbor classifies, digests, and summarises; Harbor does not send. If any copy on the surface introduces a new verb Harbor could be read as doing — replies, schedules, drafts, sends, responds, follows up — the copy is rewritten before ship. The check-in is logged `pass`, `revise`, or `N/A` (for surfaces with no product-description copy).

These two check-ins are not up for debate in the room. They are checklist items. The debate, if any, is on the fix.

### 2.6 Pass 6 — Decision log format

The log is a single markdown file in the repo at `/design/decisions.md`, append-only, one entry per decision. Recommended over Linear or Notion because:
- Repo files are grep-able (`grep "model-scope" design/decisions.md` surfaces every related decision).
- Repo files survive tool churn (Harbor is 18 months in; the PM tool may change).
- Repo files are reviewable in PRs, which means the engineering team sees them whether or not they attend.

Linear or Notion are acceptable fallbacks if the team is not markdown-fluent; the pattern is what matters, not the venue.

**Entry template:**

```
### YYYY-MM-DD — <surface short name>

- **Surface:** <Figma frame link OR Linear ticket link>
- **Problem:** <one line>
- **Decision:** go | revise | hold
- **Revisions (if revise):** <named changes, bulleted>
- **Blocker (if hold):** <one line + who unblocks>
- **Dissent:** <name — one-line reason> | none
- **Follow-up owner:** <name>
- **Review-trigger for revisit:** <condition, e.g. "after the next activation metrics cycle"> | none
- **Accessibility check (WCAG 2.1 1.3.1 / 1.4.3 / 2.1.1 / 4.1.2):** pass | revise | unknown
- **Model-scope check:** pass | revise | N/A
```

**Worked example (fixture, labelled):**

```
### 2026-10-13 — Digest card empty state

- **Surface:** Figma frame /harbor/digest/empty-v3 (fixture link)
- **Problem:** New users with <5 classified messages see a blank digest and bounce.
- **Decision:** revise
- **Revisions:** Replace generic empty state with a 3-step "while Harbor learns your inbox" sequence; remove the "Harbor will reply to important messages" placeholder copy (model-scope violation).
- **Blocker (if hold):** —
- **Dissent:** Marcus — prefers deferring the 3-step sequence until after ML confidence metric lands; accepts revise.
- **Follow-up owner:** Avery
- **Review-trigger for revisit:** after next activation cohort (fixture)
- **Accessibility check (WCAG 2.1 1.3.1 / 1.4.3 / 2.1.1 / 4.1.2):** revise — 1.4.3 contrast failed on secondary CTA.
- **Model-scope check:** revise — "reply" verb removed.
```

A revise decision with two revise check-ins is still one decision. The revisions are enumerated and owned.

### 2.7 Pass 7 — "When we skip it" conditions

Three named skip conditions. Every skip is logged — silent skips are the failure mode, because they let the ritual die without anyone noticing.

1. **No in-flight design work ready for review.** Log entry: `YYYY-MM-DD — skipped: nothing to review — Avery`. Prevents ritual theatre (a 60-minute meeting conjuring an agenda out of nothing, which trains the team to see the meeting as make-work).
2. **Avery OOO.** Do not reassign host. Skip the week. Log entry: `YYYY-MM-DD — skipped: host OOO`. Reviewing without the designer present invites ungrounded feedback that calcifies into expectations by the time she returns.
3. **Founders all heads-down on a critical ship.** Named exception, no more than twice per quarter. Log entry: `YYYY-MM-DD — skipped: founder availability (critical ship: <name>)`. If this skip is logged three times in a quarter, the ritual is being treated as dispensable; the intervention is to re-charter with Priya and Marcus, not to keep quietly skipping.

A skip is not a cancellation of that week's decisions. If a design was going to be reviewed and the meeting is skipped, Avery writes a short written review request to the engineer(s) on the surface and the rotating founder; async decisions get logged with the tag `async` and the same required fields.

### 2.8 Pass 8 — First-month warm-up and drift signals

**Week 1.** Avery sends the calendar invite with the agenda pasted into the description (not a link). Attachments: this document, the decision-log file, the WCAG 2.1 success-criteria links. First agenda item: a 10-minute read-through of the feedback rules, aloud, as a group.

**Week 2.** Avery brings a small, low-stakes artifact (a tooltip, a toast, a single empty state) as the first review item. The point is not the artifact; the point is to set the shape of the meeting while the stakes are low. The log entry is written live, projected on the screen, so the team sees how the field template fills out.

**Week 3.** Normal agenda. Avery introduces the accessibility and model-scope check-ins explicitly for the first time.

**Week 4.** Avery runs a 5-minute retrospective at the end: "What's working? What's not?" One adjustment permitted, logged as a ritual-change note at the top of the decision-log file.

**Drift signals and interventions:**

| Signal | What it means | Intervention |
| --- | --- | --- |
| Meeting runs under 20 minutes for 3 consecutive weeks | Agenda is thin; ritual is becoming theatre | Combine with a bi-weekly cadence for one month, re-evaluate; or raise the bar for what enters the queue. |
| Dissent field blank for 3 consecutive weeks | Disagreement has gone underground, or the group is agreeing without engaging | Host asks explicitly "who disagrees?" at the decision step; log "no dissent after prompt." |
| Priya or Marcus misses 3 of the last 4 reviews | Founder presence is eroding; design is drifting out of strategy | Avery raises in 1:1; re-charter if needed. |
| A decision gets re-opened without new information | Rule 6 is being violated | Host declines the re-open in the room; cite the prior log entry. |
| Accessibility check-in logs `unknown` for 2+ consecutive weeks | Check is being waved through | Pause the review for one week; Avery runs the audit herself and comes back with a baseline. |
| Model-scope check logged `N/A` on surfaces that clearly describe Harbor | Check is being skipped | Host runs through recent copy with the team; re-anchor the "never sends" commitment. |
| Someone adds themselves to the invite without a stated role | Observer creep | Host removes them with a one-line note; publishes the log as the substitute. |

## 3. Validation steps

A reviewer should be able to walk this in about 15 minutes.

1. Is the ritual named as REVIEW or CRITIQUE, not both?
2. Is there exactly one weekly ritual, with critique scheduled separately (quarterly) and explicitly without decisions?
3. Is the agenda time-boxed with specific minutes, not "about an hour"?
4. Does the attendee list distinguish required, optional, and banned, with rationale per row?
5. Is the banned-observer rule explicit?
6. Are the six feedback rules each paired with the anti-pattern they close?
7. Is dissent a logged field, not an oral mention?
8. Is the decision verdict exactly one of go / revise / hold, with revise defaulting to no re-review?
9. Does every review close with an accessibility check-in tied to specific WCAG 2.1 success criteria (not "it looks accessible")?
10. Is the model-scope check-in named for surfaces that describe Harbor's behaviour?
11. Are skip conditions explicit, numbered, with a log convention and a maximum-frequency rule for the founder-availability skip?
12. Are drift signals paired with named interventions, not just observed?

## 4. Rubric or review checklist

Scored 0 (absent) / 1 (present but weak) / 2 (present and sharp). Starred items must score 2; a 0 or 1 on a starred item is a fail regardless of total.

| # | Criterion | Score |
| --- | --- | --- |
| 1\* | Ritual is named as review OR critique, not both; the other is scheduled separately. | 0 / 1 / 2 |
| 2 | Cadence (weekly) and length (60 min) are defended against bi-weekly and 90-min alternatives. | 0 / 1 / 2 |
| 3\* | Attendee list separates required, optional, and banned, with per-row rationale. | 0 / 1 / 2 |
| 4 | Banned-observer rule is explicit. | 0 / 1 / 2 |
| 5\* | Agenda is time-boxed to specific minutes with a hold-feedback window during walkthrough. | 0 / 1 / 2 |
| 6\* | Six feedback rules, each tied to a named anti-pattern. | 0 / 1 / 2 |
| 7\* | Accessibility check-in references specific WCAG 2.1 success criteria (1.3.1, 1.4.3, 2.1.1, 4.1.2) and is a gate, not a note. | 0 / 1 / 2 |
| 8\* | Model-scope check-in named for surfaces describing Harbor's behaviour, cross-referencing mod-110. | 0 / 1 / 2 |
| 9\* | Decision-log template has dissent, follow-up owner, and revisit trigger as explicit fields. | 0 / 1 / 2 |
| 10 | Log venue chosen with reasoning (repo file recommended for grep-ability and durability). | 0 / 1 / 2 |
| 11\* | Skip conditions explicit, numbered, with log convention and frequency cap for founder skips. | 0 / 1 / 2 |
| 12 | Drift signals paired with interventions. | 0 / 1 / 2 |

**Scoring rule.** Any starred criterion at 0 or 1 is a fail. Otherwise: 20-24 pass, 16-19 revise, below 16 rebuild.

## 5. Common mistakes

1. **Review and critique collapsed into one meeting.** Decisions never close because there's always one more observation; craft never deepens because the pressure to ship squeezes reflection out.
2. **Open invite list.** Observer presence turns critique into performance; the designer adjusts her walkthrough for the audience she doesn't know and the decision in the room is quietly biased by it.
3. **No decision log, or a log without a dissent field.** The same decision gets revisited every six weeks; disagreements that were suppressed in the room become cold resentment later.
4. **Aesthetic drive-bys block ship unrelated to any stated criterion.** A founder's colour preference overrides a design decision for which colour was not the brief; the designer starts defending defensive choices.
5. **Accessibility check-in waved through as "we'll handle it in QA".** QA is not accessibility; by the time the surface reaches QA, the semantic structure is baked into the components and the fix is 10x more expensive.
6. **Model-scope drift.** Copy is reviewed for voice only, not for the "never sends" commitment, and over six weeks the product page accumulates verbs Harbor cannot back up.
7. **Skip conditions silent.** The ritual quietly dies — three missed weeks in a quarter and the team stops expecting it, and the design function loses its forcing function.
8. **Designer defends rather than demonstrates.** The back half of the hour becomes a trial of the designer rather than a critique of the artifact; feedback rules 3 and 4 exist to prevent exactly this.
9. **"Revise" verdict triggers automatic re-review.** The ritual becomes a loop that never closes; six-person-hours spent to verify a copy change that the designer and engineer could have handled in ten minutes.
10. **Dissent noted orally, never logged.** Marcus says "I don't love it but let's try it" and six weeks later the decision gets re-opened because the dissent was never written down and so never got a review-trigger.

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. GOVERN 1.3 (practices for organisation-wide risk) and GOVERN 2.3 (documentation of decisions and accountability) anchor the decision-log and skip-condition discipline in this solution. The AI RMF treats documentation of decisions as a precondition for accountability; the per-review log in §2.6 is the smallest version of that discipline a founding team can run. https://www.nist.gov/itl/ai-risk-management-framework
- **W3C Web Content Accessibility Guidelines (WCAG) 2.1**, W3C Recommendation, 5 June 2018. The accessibility check-in in §2.5 cites 1.3.1 Info and Relationships, 1.4.3 Contrast (Minimum), 2.1.1 Keyboard, and 4.1.2 Name, Role, Value as the floor every review closes against. https://www.w3.org/TR/WCAG21/
- **W3C WCAG 2.2**, W3C Recommendation, 5 October 2023. Harbor should adopt the additional 2.2 criteria as it matures beyond founding stage; the review floor in this document stays at the four 2.1 criteria above so the gate is operable by a solo designer today. https://www.w3.org/TR/WCAG22/

### Local exercise context (practitioner, not official standard)

- Harbor fixture (18 months, ~120 paying customers, ~$4M seed, team of 9). Continuous with mod-103, mod-106, and mod-110.
- Meeting day and time (Tuesday 10:30-11:30) is labelled fixture.
- The review / critique distinction is working practitioner vocabulary, not a standard.
- Cross-references: exercise-04 (design ops), exercise-05 (contracts and working agreements), mod-109 (accessibility review mechanics), mod-110 exercise-01 §2.5 (model-scope block).
