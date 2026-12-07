# Exercise 04 — Weekly Design Rhythm Plan — Reference Solution

> Source policy note: the weekly schedule below is an illustrative local
> template, not a factual claim about any specific company's practice.
> It instantiates exercises 01–03: the **Own** surfaces from the scope
> contract, the rituals from the cadence map, and the current stage from
> the mandate matrix. Governance-adjacent claims (safety-UX, risk review)
> cite the official sources in [References](#6-references).

## 1. Solution overview

Exercises 01–03 define *what* the founding designer is on the hook for,
*which* rituals govern the team's decision flow, and *where* the company
is in its stage mandate. Exercise 04 translates all of that into a
concrete 5-day schedule that:

1. Allocates **deep-work blocks** of ≥ 3 hours on the surfaces marked
   **Own** in exercise 01.
2. Hosts the rituals from exercise 02 at their stated cadence.
3. Enforces the stage-appropriate quality bar from exercise 03.
4. Protects a **research loop** (sessions + readout) every week.
5. Carves out a **safety-UX pass** at least once per week on agentic
   surfaces.
6. Leaves 10–15% of the week as **slack** for the inevitable interrupts
   (recruiting, investor requests, incident).

The artifact is a one-page weekly grid plus an explicit **"what gets cut
when the week breaks"** priority ladder. The grid is reviewed at the
Friday readout; drift of > 1 ritual / week triggers a rebuild.

## 2. Worked answer / Implementation

### 2.1 Target week shape (illustrative, seed-stage agentic product)

Assumes a founding designer at a seed-stage AI startup with the
exercise-01 **Own** surfaces: core product UX, agent-safety UX, research,
design-system-minimal, marketing site above-the-fold + pricing.
Note: adjust blocks if your Own set or stage differs.

Block legend:

- **DEEP**: 3h+ heads-down block, DND on, Figma/code only.
- **SYNC**: scheduled meeting from exercise 02.
- **RESEARCH**: user sessions or readout.
- **INTAKE**: triage, Slack, email, PR reviews, interviews.
- **SLACK**: deliberately unscheduled buffer.

| Time | Monday | Tuesday | Wednesday | Thursday | Friday |
|---|---|---|---|---|---|
| 9:00 | SYNC: prototype review (45m) | DEEP: product UX (3h) | DEEP: product UX (3h) | DEEP: safety UX (2h) | RESEARCH: 2 user sessions (2× 45m) |
| 10:00 | SYNC: team sync (30m) | ⬆ | ⬆ | ⬆ | ⬆ |
| 10:30 | INTAKE: Slack + PR reviews (60m) | ⬆ | ⬆ | SYNC: designer ↔ CEO 1:1 (30m) | INTAKE: notes write-up (30m) |
| 11:30 | SYNC: design-partner call (60m) | SYNC: product triage (15m) | SYNC: product triage (15m) | SYNC: product triage (15m) | SYNC: product triage (15m) |
| 12:30 | lunch | lunch | lunch | lunch | lunch |
| 13:30 | DEEP: write the week's bet brief (90m) | RESEARCH: 2 user sessions (2× 45m) | DEEP: marketing / pricing page (2h) | DEEP: safety UX review + audit (2h) | SYNC: 5-user readout (45m) |
| 15:00 | DEEP: product UX (90m) | DEEP: synthesis (90m) | ⬆ | SYNC: optional design review (30m) | SYNC: designer ↔ CEO 1:1 (30m) |
| 16:30 | INTAKE: inbox zero + end-of-day Loom (30m) | INTAKE: end-of-day Loom (30m) | INTAKE: end-of-day Loom (30m) | INTAKE: end-of-day Loom (30m) | SLACK + end-of-week shutdown |
| 17:00 | SLACK (30m) | SLACK (30m) | SLACK (30m) | SLACK (30m) | ⬆ |

Block totals (approx):

- DEEP work on **Own** surfaces: ~15 hours
- Rituals (SYNC + RESEARCH): ~8.5 hours
- Intake / admin: ~3 hours
- Slack / buffer: ~3 hours

### 2.2 How the week maps to exercises 01–03

- **Exercise 01 surfaces → DEEP blocks.** Each **Own** surface gets a named
  block on the grid (product UX, safety UX, marketing/pricing, research,
  design system folded into product-UX hours). No **Own** surface is
  without time on the grid; if that happens, re-open exercise 01.
- **Exercise 02 rituals → SYNC blocks.** Every ritual with its named
  decision output sits at the cadence and day stated in the cadence map.
- **Exercise 03 stage → quality bar.** At seed, Monday's bet brief and
  Friday's readout exist; a published design-system and formal brand
  reviews do not. If they appear, you are running the next column's
  playbook (see exercise 03 anti-patterns).

### 2.3 Deliberate structural choices

- **Monday prototype review at 9am, team sync at 10am.** The verdict
  shapes the team sync's goal statement, not the other way around.
- **Product triage at 11:30 daily.** Consistent; replaces ad-hoc Slack
  pings. Non-negotiable.
- **Research clustered Tuesday / Friday.** Two sessions Tuesday afternoon,
  two Friday morning, synthesis mid-Tuesday evening, readout Friday
  afternoon. Fits a 5-user weekly cadence without bleeding into other
  days.
- **Safety-UX block on Thursday.** Explicit, recurring. Prevents safety
  work from becoming "whenever there's time" — which is never. This is
  the weekly instance of the NIST AI RMF `MANAGE` function on applied
  risk treatment; the monthly safety review (exercise 02) pulls from the
  backlog this block maintains.
- **End-of-day Loom (≤ 5 min) Mon–Thu.** Replaces end-of-day Slack
  updates; higher-bandwidth, lower interruption. Founders can watch on
  2× while fundraising.
- **Protected Friday afternoon.** After the readout, the designer is on
  shutdown: no new decisions, only weekly wrap-up. Prevents the
  weekend from being eaten by Thursday-evening "quick asks."

### 2.4 Priority ladder when the week breaks

Things *will* break — fundraising, launch, incident, team member out.
When a block gets displaced, cut in this order (top = cut first):

1. **SLACK blocks.** They exist to be cut.
2. **Optional design review (Thu 15:00).** Replace with async comments.
3. **Marketing/pricing DEEP block (Wed 13:30).** Shift to next week.
4. **Second 1:1 of the week (Fri 15:00).** Keep Thursday's as the
   minimum.
5. **Product UX DEEP blocks.** Preserve at least 6 hours / week. Below
   that, the week is a loss and exercise 01 should be re-opened.
6. **Protected (do not cut)**: Monday prototype review, daily product
   triage, Friday research readout, Thursday safety-UX block. These are
   the load-bearing rituals; cutting them breaks the whole cadence.

### 2.5 Deliberate exclusions

Things the week deliberately does *not* contain:

- **Daily standup separate from product triage.** The triage is the
  standup.
- **Weekly "design all-hands".** There is one designer.
- **Standing cross-functional reviews with marketing.** Replace with
  a 48-hour async Loom + comment cycle.
- **Open calendars for external meetings.** No Calendly links published
  during product sprints.
- **"Deep-work time" announced but not DND-protected.** A DEEP block
  that answers Slack is not a DEEP block.

## 3. Validation steps

1. **Own-surface coverage.** Every surface in your exercise-01 **Own**
   column has ≥ 1 DEEP block this week. Enumerate them; any missing?
2. **Deep-work floor.** ≥ 12 hours of uninterrupted DEEP blocks (3h or
   longer) on your calendar. Below 12h, the role is drowning in meetings.
3. **Research weekly.** ≥ 4 user sessions scheduled OR explicit written
   note that this week's research is intentionally paused (with reason
   and next date).
4. **Safety-UX block exists.** ≥ 1 named weekly block for safety UX /
   agentic-risk design work. Non-negotiable for agent products.
5. **Shutdown test.** Friday 17:00, you can stop. If you can't, the
   week's priority ladder failed.
6. **Interrupt dry-run.** Walk a scenario: "Investor demo requested for
   Wednesday 3pm." Does the ladder give you an unambiguous answer about
   what to cut?
7. **Theater sweep.** For each SYNC on the grid, confirm its last three
   instances produced the exercise-02 decision output. If < 2/3 did,
   the block is wrong.

## 4. Rubric / review checklist

| Dimension | Weight | Pass bar |
|---|---|---|
| Alignment with exercise 01 | 15% | Every **Own** surface has ≥ 1 DEEP block; no DEEP time on **Defer** surfaces. |
| Alignment with exercise 02 | 15% | Every ritual on the cadence map is on the grid at the stated cadence. |
| Alignment with exercise 03 | 10% | Quality bar on each block is stage-appropriate; no next-column anti-patterns scheduled. |
| Deep-work floor | 15% | ≥ 12 hours of 3h+ uninterrupted DEEP blocks. |
| Research loop | 10% | ≥ 4 sessions + 1 readout, or explicit documented pause. |
| Safety-UX block | 10% | Weekly block explicitly scheduled; references NIST AI RMF `MANAGE`. |
| Priority ladder | 10% | Explicit written cut-order for when the week breaks; names which rituals are protected. |
| Slack / buffer | 5% | 10–15% of the week left unscheduled. |
| Shutdown discipline | 5% | Friday evening is unscheduled; week has a definite end. |
| Deliberate exclusions | 5% | ≥ 3 anti-rituals explicitly listed as "not on the grid, and why." |

**Scoring**: 85%+ = adopt this week; 70–84% = revise and re-check at
Friday readout; < 70% = rebuild from exercises 01/02.

## 5. Common mistakes

- **Shipping a Google-calendar screenshot as the answer.** The week plan
  is a *decision document* — DEEP vs SYNC classification, priority ladder,
  deliberate exclusions — not just a timetable.
- **Deep-work blocks that aren't deep.** Slack notifications on, Figma
  comments feeding your inbox, interview-slot DMs. A DEEP block without
  DND is interrupted-work theater.
- **No safety-UX block.** For agentic products, risk work gets starved
  unless it has a weekly recurring block. See NIST AI RMF `MANAGE` in
  [References](#6-references).
- **Full calendar, no slack.** 100% booked means every unplanned event
  is a crisis. Keep 10–15% unscheduled.
- **No priority ladder.** When the week breaks (and it will), ad-hoc
  triage cuts the wrong things. The ladder has to exist before the
  crisis, not during it.
- **Scheduling research but not readout.** Sessions without a decision
  readout are pure cost; the Friday readout is the whole point of the
  loop.
- **Running the week without Monday verdict → team-sync coupling.**
  Prototype review after team sync means the team goal is last week's
  theory, not this week's evidence.
- **Not reviewing the grid.** The schedule should be revisited at
  Friday shutdown; drift of > 1 ritual per week triggers a rebuild.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — `MANAGE` function
  motivates a recurring, weekly cadence for applied risk treatment on
  user-facing AI surfaces (the Thursday safety-UX block).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — defines ML-specific risks
  the weekly safety-UX block is partially designing against.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — adversary tactics against ML; used as the source
  taxonomy for threats the safety-UX block should design affordances
  around (approval, scope, undo, trust signals).
  <https://atlas.mitre.org/>

> Note: the 12-hour DEEP-work floor, 4-session research cadence, and
> 10–15% slack target are illustrative defaults for seed-stage
> agentic-product work. Verify against the paired learning file before
> treating specific hour counts as prescriptive.
