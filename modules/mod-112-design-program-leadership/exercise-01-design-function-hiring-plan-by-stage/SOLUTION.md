# exercise-01: Design Function Hiring Plan by Stage — Reference Solution

> Module: mod-112-design-program-leadership
> Exercise: Author a stage-triggered design-function hiring plan with named roles, budgets, interview-loop owners, and "when we do not hire" tripwires.

> Source policy note: this is a **design exercise**. All people-names, salary bands, and anecdotes are labelled fixture. Governance anchors are tied to the official sources in the References section.

---

## 1. Solution overview

The deliverable is a one-page hiring plan Avery — Harbor's founding designer — hands to Priya (CEO) that names the next design hire, sketches two stage-triggered hires behind it, and lists the explicit conditions under which Harbor does **not** hire a second designer at all. It is the artifact a founding designer produces to argue that design headcount is a *consequence of what the company is doing*, not a line item defended on vibes.

Stage-triggered hiring matters at founding stage because calendar-based plans rot the moment reality diverges from the roadmap. Harbor is 18 months in, 120 paying customers, with a fresh $4M seed. The temptation to "just hire a second designer because we can afford one now" is the exact failure mode a founding designer must resist. The plan instead binds each hire to a signal the company is already producing — marketing-site conversion, engineering throughput, support load — so that the decision to extend an offer is a readout of the organisation, not an act of faith. This also gives Priya a crisp mechanism: if the signal does not fire, the slot does not open, and the money stays in the bank.

Non-goals are explicit. This document is not a five-year workforce plan. It is not a DEI-strategy document — those principles are embedded in the structured-interview loop (exercise-02) rather than sloganised here. It is not a hiring-committee charter; at team-of-nine scale a committee is theatre. The deliverables are:

- A hiring plan document (Slot 1, Slot 2, Slot 3) with stage triggers, not dates.
- Role scope at day 1 / day 30 / day 90 for the first hire.
- Budget band (base + equity %) labelled fixture for every slot.
- Named interview-loop owner per slot (cross-ref exercise-02).
- A 12-month review trigger per slot (what signal confirms this was the right call).
- An explicit "when we do not hire" tripwire list.

---

## 2. Implementation — Worked answer

### 2.1 Pass 1 — The decision frame

Avery is staring at one slot and three archetypes. The decision is not "which role sounds most senior" but "which role closes the largest hole in what Harbor is already failing to do." The three candidates:

| Role candidate | Strongest argument FOR | Strongest argument AGAINST | Harbor signal that tilts the decision |
|---|---|---|---|
| **(a) Second generalist product designer** | Doubles design throughput on the product surface; gives Avery leverage on classify / digest / summary iterations. | Product scope is deliberately frozen at classify + digest + summary — doubling throughput on a frozen surface is low marginal value. Risk of inventing work. | Backlog of product design tickets older than 4 weeks with no owner. If the queue is short, the hire is premature. |
| **(b) Brand / content designer** | Marketing site is the current conversion bottleneck. Weekly "what Harbor saw" summary is a content surface the founding designer cannot sustain alone. Press, investor, and customer-facing voice are ad-hoc. | Narrower craft — if the marketing site stabilises in a quarter, the role compresses into part-time work. Hiring a specialist too early can starve them. | Marketing-site conversion rate flat or declining; Dani (head of growth) spending >30% of her week on copy and visuals Avery would normally own. |
| **(c) Design engineer** | Collapses the design-to-prod loop. ML-eng and product-eng throughput is the live constraint, not design throughput. Prototype-to-code handoff (see mod-108) still leaks. | Rare hire, long time-to-fill, overlaps with product-eng charter. If the eng team is already shipping cleanly, this slot duplicates. | Eng cycle time on front-end work >2 weeks per surface; Marcus (CTO) flagging design-handoff rework as a recurring post-mortem theme. |

**Recommended first hire: brand / content designer.**

The pick is defensible because Harbor's product surface is deliberately bounded — classify, digest, summary, no sending — and the growth motion is the active frontier. The marketing site, the weekly summary artifact, and the voice Harbor uses when it classifies a message as `Investor` or `Press` are all under-owned. Avery is the only person who has written them so far, and the work is cannibalising hours that should go to product craft. A brand/content designer closes that gap, lets Avery stay on the product surface, and gives Dani a partner on the growth motion. If instead the engineering throughput signal fires harder in the next month, Avery should swap to a design engineer — the decision is bound to the signal, not to Avery's preference.

What changes about Avery's role once the hire joins: Avery stops being the person-of-last-resort for marketing-site copy and weekly-summary voice, retains ownership of the product surface, and picks up a one-hour-a-week craft-review session with the new hire. Avery is **not** suddenly a manager; the first design hire reports into Priya as a peer of Avery, and management structure is deferred until Slot 2 or Slot 3 opens.

### 2.2 Pass 2 — The hiring plan document (handed to Priya)

> **Harbor — Design Function Hiring Plan**
> Owner: Avery (founding designer)
> Dated: Q1, year 2 (18 months post-founding)
> Reviewed by: Priya (CEO), Marcus (CTO)
> Next scheduled review: 6 months from date, or earlier if any stage trigger fires.
>
> ---
>
> **Slot 1 — Brand / Content Designer** *(recommended next hire)*
>
> - **Stage trigger (not a date):** marketing-site conversion rate flat or declining over two consecutive monthly readouts AND Dani is spending >30% of her weekly hours on copy/visual work. Both conditions must hold. If only one fires, re-evaluate instead of hiring.
> - **Budget band (fixture — validate at role-open time):** $140-170k base, 0.15-0.35% equity, 4-year vest with 1-year cliff. <!-- needs-research: Harbor-stage brand/content designer comp band in the relevant geography at role-open time; validate against Pave or Levels.fyi comps before posting role. -->
> - **Interview-loop owner:** Avery. Panel includes Priya (culture + voice), Dani (growth partnership), one external brand designer as a craft reviewer (paid honorarium, fixture arrangement). Structured loop per exercise-02.
> - **12-month review trigger:** marketing-site conversion rate up by a stated delta (set at offer time, labelled fixture: e.g., +25% relative), Harbor voice guidelines shipped and adopted by eng and growth, weekly summary artifact owned without Avery editing every issue. If any of the three is missing at 12 months, the hire is in scope-mismatch and the plan is re-examined.
> - **Day 1:** owns the Harbor voice guide (even if it starts as a one-pager). Owns the next marketing-site copy pass.
> - **Day 30:** owns the weekly "what Harbor saw" summary artifact end-to-end. Owns investor-update visual template.
> - **Day 90:** owns marketing-site information architecture refresh. Co-owns press/launch comms with Priya. Leads first external brand audit.
> - **Does NOT own:** product-surface IA, classify/digest/summary UI, pricing-page conversion experiments (that stays with Avery + Dani), hiring decisions for Slot 2 or Slot 3.
>
> ---
>
> **Slot 2 — Second Generalist Product Designer** *(contingent; 18-36 months out)*
>
> - **Stage trigger:** product scope unfrozen (Harbor ships a second verb beyond classify/digest/summary — e.g., scheduling or reply-draft) AND product design backlog >8 unowned tickets older than 4 weeks for two consecutive months. Both must hold.
> - **Budget band (fixture):** $150-185k base, 0.1-0.25% equity, 4-year vest / 1-year cliff. <!-- needs-research: product designer comp band at Series A equivalent; validate at role-open time. -->
> - **Interview-loop owner:** Avery (now functioning as design lead by this point, not "founding designer #2" — see Common Mistakes). Panel includes a product engineer, Priya, and one external senior designer for craft calibration.
> - **12-month review trigger:** at least one product surface shipped end-to-end under their ownership with measurable adoption; Avery's calendar freed for roadmap and craft stewardship rather than ticket execution.
> - **Day 1 / 30 / 90:** owns one product surface (TBD at hire time); by day 90 has shipped at least one iteration independently.
> - **Does NOT own:** brand surfaces (that stays with Slot 1), hiring, roadmap prioritisation, cross-functional negotiation with Marcus's eng org.
>
> ---
>
> **Slot 3 — Design Engineer** *(contingent; 24-36 months out)*
>
> - **Stage trigger:** eng front-end cycle time >2 weeks per surface for two consecutive quarters AND at least two post-mortems cite design-to-code handoff as a contributing factor. Both must hold.
> - **Budget band (fixture):** $170-210k base, 0.1-0.25% equity, 4-year vest / 1-year cliff. <!-- needs-research: design engineer comp band; this role is rare and poorly indexed in standard comp tools — expect a wider range. -->
> - **Interview-loop owner:** Marcus (CTO), co-owned with Avery. This is the one slot where the loop owner is not the design lead, because the role's day-to-day is coupled to eng infrastructure.
> - **12-month review trigger:** measurable reduction in design-to-prod cycle time; at least one shared component library owned jointly with eng; design-handoff rework no longer appearing in post-mortems.
> - **Day 1 / 30 / 90:** by day 90 has shipped one component system or prototype-to-prod pipeline improvement, with eng and design both signing off.
> - **Does NOT own:** visual craft decisions (that stays with Avery / Slot 1), product scope decisions, hiring loops outside their own discipline.
>
> ---
>
> **When we do NOT hire (tripwires)**
>
> 1. **Burn-rate tripwire.** If monthly net burn rises above a stated threshold (fixture: 65% of the monthly envelope set against the seed) for two consecutive months, all open design slots pause regardless of stage triggers until burn normalises. Hiring a designer into a company running too hot is unfair to the hire.
> 2. **Scope-shrink tripwire.** If the Harbor product scope narrows further (e.g., digest is deprecated, or classify becomes the only shipped surface), Slot 1 is deferred and Slot 2 is cancelled outright. A smaller surface needs fewer designers, not more.
> 3. **Avery skill-growth tripwire.** If Avery closes the brand/content gap personally within two quarters — measurable as the weekly summary shipping on-cadence without founder edits, and marketing-site conversion improving — Slot 1 is deferred by six months and re-triggered only if the signal returns.
> 4. **Hiring-market tripwire.** If after 60 days of an open requisition the loop has not produced a single candidate who clears the structured bar from exercise-02, we close the role and re-open at the next stage trigger rather than lowering the bar.
>
> ---
>
> **Open questions**
>
> - Does the first hire carry title "founding designer" or "senior brand designer"? Avery's recommendation: senior brand designer. "Founding" is for the first-of-a-function, and Avery already holds it.
> - Should Slot 2 and Slot 3 ordering be set now, or decided at the time Slot 1's trigger clears? Avery's recommendation: decided at the time, because the signal that fires will determine order.
> - Do we commit to publishing the Harbor voice guide externally? Deferred to Slot 1's first 90 days.

### 2.3 Pass 3 — Role scope: day 1 / 30 / 90 for the first hire

For the recommended **brand / content designer**, the ownership gradient is:

| Horizon | Owns | Does NOT own | Why this cut |
|---|---|---|---|
| **Day 1** | Harbor voice one-pager (inheriting Avery's drafts), next marketing-site copy pass, intro conversations with Priya, Dani, Marcus, and Rafi. | Any live launch, any customer-facing comms sent in week 1, product-surface decisions. | Scope-limited enough that failure is survivable. Hire ships one small artifact, meets the team. |
| **Day 30** | Weekly "what Harbor saw" summary artifact end-to-end, investor-update visual template, voice guide v1 shared internally. | Marketing-site IA refresh (still in discovery), press comms (still Priya-owned), product-surface work. | First real artifact under their name. Weekly summary is the forcing function — it ships every week whether or not the hire is ready. |
| **Day 90** | Marketing-site IA refresh, Harbor press/launch comms (co-owned with Priya), first external brand audit, voice guide v2. | Hiring decisions for Slot 2 or Slot 3, pricing-page experiments (co-owned with Avery + Dani, not solo), product-surface IA. | First moment of real stewardship. The hire is now the person Priya goes to for brand questions. If this horizon is missed, the 12-month review trigger will flag it. |

The deliberate asymmetry: day 1 is almost embarrassingly small, day 90 is a real stewardship moment. Hires absorb context faster than most hiring plans assume, and under-scoping day 1 is cheaper than over-scoping it.

### 2.4 Pass 4 — Budget and the explicit no-hire tripwires

Budget is set against the seed-round envelope. A $4M seed at 18 months of runway implies roughly $220k/month blended burn; one senior design hire fully loaded (base + equity dilution + benefits + onboarding) consumes approximately 8-10% of monthly burn. Avery's job is to argue that this 8-10% buys a stated outcome (marketing-site conversion delta, weekly summary off Avery's plate, voice guide shipped) and that if the outcome does not materialise, the headcount decision was wrong and must be reversed — not rationalised.

Defending equity grants at this stage is a function of two things: the hire's seniority (a senior brand designer is not a staff-level hire and should not be bracketed as one) and the hire's position in the cap table relative to the founding engineers. Avery's recommendation is to set the band at 0.15-0.35% for Slot 1, below founding-engineer grants but above typical IC-3 ranges, with a 4-year vest and a 1-year cliff as a non-negotiable. The cliff protects both sides: Harbor is not giving equity to a hire who leaves at month 10, and the hire is given an explicit horizon over which their contribution is measured.

Why stage triggers beat calendar dates: calendar dates compound two uncertainties — "when will the money arrive" and "when will the need arrive." Stage triggers collapse those into one — "has the need arrived" — and let the money question be answered by the burn tripwire. A date-based plan will either hire too early (signal not yet there) or too late (signal has been there for a quarter and no-one actioned it). A trigger-based plan is self-synchronising.

The "when we do NOT hire" tripwires restated with reasoning:

1. **Burn-rate tripwire (quantified).** Burn above 65% of monthly envelope for two consecutive months pauses all design hiring. This is quantified because "burn is getting bad" is a vibes trigger and vibes triggers never fire until it is too late. The threshold is set jointly by Priya and Avery at plan-approval time; any revision requires both signatures.
2. **Scope-shrink tripwire.** If Harbor ships fewer surfaces, Harbor needs fewer designers. This feels obvious; founders routinely violate it by keeping heads budgeted against a scope that has quietly retreated. The tripwire forces the conversation.
3. **Avery skill-growth tripwire.** If Avery personally closes the brand gap within two quarters, Slot 1 is deferred. This is the honest version of "we might not need this hire." Founding designers often over-index on hiring to escape their own weakest areas; sometimes the better move is to improve.
4. **Hiring-market tripwire.** 60 days of open requisition without a candidate clearing the exercise-02 structured bar closes the role. Lowering the bar to fill the slot is the single most destructive hiring failure available at this scale; the tripwire makes "lower the bar" a conversation Priya has to authorise, not a drift.

### 2.5 Pass 5 — Governance hooks

This plan is not just an org-design artifact; it is a governance artifact. The mapping onto the NIST AI Risk Management Framework (AI RMF 1.0, NIST AI 100-1) is direct:

- **GOVERN 2.1 — Roles, responsibilities, and lines of communication related to AI risks are documented and are clear to individuals and teams throughout the organization.** Every slot in this plan names an interview-loop owner and a 12-month review trigger. That is the organisational-roles clause in miniature: Harbor's design function is not an undefined collection of headcount; it is a set of named roles with accountability for stated outcomes. When Harbor's AI surface (classify, digest, summary) produces a misclassification or a surfacing failure, the plan makes it clear which design role owns the remediation — Slot 1 for voice and comms, Avery and Slot 2 for product surface, Slot 3 for the handoff that caused the shipped bug.
- **GOVERN 2.2 — The organization's personnel and partners receive AI risk management training to enable them to perform their duties and responsibilities consistent with related policies, procedures, and agreements.** Day-1 / day-30 / day-90 scope tables make the training expectation explicit. A hire who reaches day 90 without owning the stated artifacts has not been trained-in properly, and the review trigger surfaces that.

EEOC structured-interviewing principles flow into every interview-loop owner named in the plan. The interview loop designed in exercise-02 — structured questions, scored rubrics, consistent panels, named decision-makers — only works if the hiring plan commits in advance to who owns the loop for each slot. That is why "interview-loop owner" is a first-class field on each slot, not a footnote. It also means the loop can be audited: if a candidate disputes a hiring decision, the named owner can produce the structured record EEOC guidance recommends.

Cross-references: exercise-02 (the structured interview loop implementing the EEOC principles cited here) and mod-101 (the founding-designer operating model that establishes the baseline for what Avery owns before any hire joins).

---

## 3. Validation steps

A reviewer should be able to walk this plan in ~15 minutes against the checks below. Each is a yes/no question.

1. Is every slot named with a stage trigger rather than a calendar date?
2. Is at least one "when we do not hire" tripwire quantified (not a vibes trigger)?
3. Is the interview-loop owner named per slot?
4. Does every slot have a 12-month review trigger that states what signal confirms the hire was correct?
5. Does the plan specify what the first hire does NOT own at day 90?
6. Does the plan avoid real-company compensation claims? (All salary bands labelled fixture, with a `needs-research` marker.)
7. Does the plan avoid conflating "founding designer #2" with "design lead"?
8. Is the vesting cliff stated explicitly for every equity grant?
9. Does the plan survive a 50% burn shock? (I.e., is the burn tripwire real, not performative.)
10. Does the governance section map explicitly onto NIST AI RMF GOVERN 2.1 and 2.2?
11. Does the interview-loop ownership field support an EEOC-auditable structured loop (per exercise-02)?
12. Would Priya be able to execute against this plan without a follow-up meeting?

---

## 4. Rubric or review checklist

★ = must-pass criterion. Score each 0 (missing), 1 (present but weak), 2 (sharp).

| # | Criterion | Score (0/1/2) | ★ |
|---|---|---|---|
| 1 | Each slot bound to a stage trigger, not a date | | ★ |
| 2 | First hire has day 1 / 30 / 90 scope table with "does NOT own" column | | ★ |
| 3 | Budget band labelled fixture with `needs-research` marker | | |
| 4 | Interview-loop owner named per slot | | ★ |
| 5 | 12-month review trigger specifies a readable signal per slot | | ★ |
| 6 | At least one "when we do not hire" tripwire quantified | | ★ |
| 7 | Scope-shrink tripwire present | | |
| 8 | Skill-growth tripwire present | | |
| 9 | Vesting cliff stated for every equity grant | | |
| 10 | Governance section cites NIST AI RMF GOVERN 2.1 and 2.2 by name | | ★ |
| 11 | Interview-loop ownership supports EEOC-structured loop in exercise-02 | | |
| 12 | Plan distinguishes "founding designer #2" from "design lead" | | |

Scoring rule: every ★ criterion must score 2. Non-starred criteria averaging below 1.5 means the plan is weak enough to need a second pass before Priya sees it.

---

## 5. Common mistakes

1. **Hiring on a calendar date, not a stage trigger.** Why it happens: budgeting software asks for a quarter. Fix: translate every date into the signal that would make the hire correct, and let the signal gate the offer.
2. **Role scope that reads like a manager job with no reports.** Why it happens: founders write JDs by copying senior-designer templates from larger companies. Fix: strip every mention of "lead a team" from Slot 1; this hire is an IC.
3. **No "when we do not hire" tripwires — the plan becomes an entitlement.** Why it happens: writing down a hire implies it will happen. Fix: every slot must have at least one tripwire that could legitimately cancel it.
4. **Single-interviewer loop.** Why it happens: fast-moving founders shortcut panels. Fix: exercise-02 defines the structured panel; this document names its owner. No interview is run by one person.
5. **Equity grant without a vesting-cliff commitment stated.** Why it happens: offer letters hide the cliff in boilerplate. Fix: state the cliff on the hiring-plan line, not just in the offer.
6. **Conflating "founding designer #2" with "design lead."** Why it happens: the second designer joining a company feels symbolically important. Fix: founding-title is reserved for Avery. Slot 1 is a senior IC. Slot 2 or Slot 3 may trigger a design-lead conversation — that is a separate decision.
7. **Picking the hire Avery enjoys most rather than the hire Harbor most needs.** Why it happens: founding designers love the idea of a craft peer. Fix: tie the pick to the Harbor signal (section 2.1 table), not to Avery's preference.
8. **Treating "generalist" as a scope rather than a skill profile.** Why it happens: the word is overloaded. Fix: define the surface the generalist will own (one product surface) and the ones they will not (brand, systems, eng).
9. **Over-scoping day 1.** Why it happens: eagerness to prove the hire was correct. Fix: day 1 is deliberately small; the first week should be joinable, not survivable.
10. **No 12-month review trigger — the hire becomes unreviewable.** Why it happens: performance review feels like something HR owns, not design. Fix: the hiring plan states the signal that defines "correct hire," and the 12-month mark is when that signal is read.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0), NIST AI 100-1, January 2023** — GOVERN 2.1 (documented roles, responsibilities, and lines of communication for AI risks) and GOVERN 2.2 (personnel trained to perform duties consistent with policies and procedures). This plan operationalises both by naming interview-loop owners and 12-month review triggers per slot, and by making day 1 / 30 / 90 scope explicit. https://www.nist.gov/itl/ai-risk-management-framework
- **U.S. Equal Employment Opportunity Commission (EEOC)** — structured-interviewing and non-discrimination guidance. The hiring plan names an interview-loop owner per slot so that the structured loop designed in exercise-02 can be audited against EEOC principles; without a named owner, structured interviewing devolves into whichever founder was in the room. https://www.eeoc.gov/

### Local exercise context (practitioner vocabulary, not official standard)

- The **Harbor** fixture (AI inbox assistant classifying Investor/Customer/Press, daily digest, weekly summary; never sends mail) is continuous with mod-103, mod-106, and mod-110. HYPOTHETICAL FIXTURE.
- The **~120 paying customer** figure, **~$4M seed round**, **9-person team**, and all named individuals (Priya, Marcus, Avery, Dani, Rafi) are HYPOTHETICAL FIXTURE for the module.
- All **salary bands** in this document are HYPOTHETICAL FIXTURE. Marked `needs-research` and must be validated against live comp data (e.g., Pave, Levels.fyi) at the moment a requisition is opened.
- **Stage trigger**, **day 1 / 30 / 90**, **founding designer #2 vs. design lead**, and **tripwire** are working practitioner vocabulary. They have no normative force outside this exercise.
- Cross-references: **exercise-02** (structured interview loop; the implementation surface for the EEOC principles cited above) and **mod-101** (founding-designer operating model; the baseline for what Avery owns before any hire joins).
