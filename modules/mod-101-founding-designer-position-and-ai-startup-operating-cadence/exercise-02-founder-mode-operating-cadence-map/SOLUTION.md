# Exercise 02 — Founder-Mode Operating Cadence Map — Reference Solution

> Source policy note: "founder mode" is used here as a widely-circulated
> operating-style label for small, founder-led companies that deliberately
> keep short feedback loops and direct founder-to-individual-contributor
> contact. Specific attributions about any named person or company are **not**
> made in this solution; the cadence below is an illustrative template. Do
> not attach this template to any specific founder's documented practice
> without source verification.

## 1. Solution overview

A **founder-mode operating cadence map** is a one-page document that lays out,
on a weekly grid, every recurring ritual that touches the founding designer
plus the decisions those rituals are supposed to produce. The point is not to
schedule the designer's week — that's exercise 04. The point is to:

1. Make every ritual's **decision output** explicit (not "sync" but "ship/not-ship
   decision for feature X").
2. Identify which rituals keep *founder-to-designer* information flowing at
   high bandwidth, and which have decayed into status theater.
3. Name the **fast-loop** rituals (< 48h) that founder-mode companies depend
   on, versus the **slow-loop** rituals (weekly/monthly) that are allowed to
   be heavier.
4. Tag each ritual with the design artifact that enters it and the design
   artifact that leaves it.

The deliverable is a single table plus a short "why this shape" narrative.
It is reviewed monthly; any ritual that has gone three cycles without
producing its named decision is removed or restructured.

## 2. Worked answer / Implementation

### 2.1 Cadence map (illustrative fixture)

| Ritual | Cadence | Attendees | Decision output | Design input | Design output | Loop class |
|---|---|---|---|---|---|---|
| Founder ↔ designer 1:1 | 2× / week, 30 min | CEO + founding designer | Scope locks or reversals for the current bet | Notes from research + prototype state | Written scope delta (1 paragraph) | Fast |
| Product triage | Daily, 15 min, standing | CEO, PM, lead eng, designer | What ships to internal dogfood today | Current prototype / PR | Figma link or Loom with 1 decision ask | Fast |
| Weekend prototype review | Weekly, Monday 9am, 45 min | CEO, designer, 1 eng | "Is this the shape?" — keep / pivot / kill | End-of-week prototype | Written verdict + next bet | Fast |
| 5-user research readout | Weekly, Friday 3pm, 45 min | Designer, PM, CEO, 1 eng | Which insight becomes next week's bet | 5 session recordings + themes | 1-page brief with the bet | Fast |
| Design partner call (rotating) | Weekly, 60 min | Designer, PM, 1 founder | Does the partner trust the current flow? | Latest build / prototype | Transcript + 3 flagged quotes | Fast |
| Weekly team sync | Weekly, Mon 10am, 30 min | Everyone | Alignment on the week's single bet | Monday verdict | Written goal statement | Slow |
| Design review (optional) | Weekly, Thu 2pm, 30 min | Designer + optional eng/PM | External eyes on in-flight work | WIP Figma | Comment list, no decisions | Slow |
| Monthly metric review | Monthly, 60 min | Full team | Which surfaces to invest in next month | Dashboard + qualitative themes | Prioritized surface list | Slow |
| Safety / risk review | Monthly, 45 min | CEO, CTO, designer, external advisor | Which agent affordances need hardening | Incident log + user complaints | Updated safety-UX backlog | Slow |
| Quarterly re-sign of scope contract | Quarterly, 60 min | CEO + designer | Re-sign scope + deferral contract (ex. 01) | Current scope + deferral contract | Signed, dated contract | Slow |

### 2.2 "Why this shape" narrative

- **Two founder ↔ designer 1:1s per week.** Founder-mode companies rely on
  direct contact between the founder and the owner of a surface. One meeting
  per week is enough to miss a bad week entirely; two meetings close the loop
  within 48 hours of a wrong turn.
- **Daily product triage (standing, 15 min).** Short, public, mandatory.
  Replaces Slack-DM decision-making, which founder-mode companies can get
  trapped in because it rewards whoever pings loudest. The ritual exists so
  the *founder* is the one with the decision ask in front of them, on the
  same cadence as everyone else.
- **Monday prototype review as the week's pivot point.** Deliberately before
  the team sync so the goal statement at 10am reflects the Monday 9am verdict.
  If the two are swapped, the team sync fossilises last week's bet.
- **Friday research readout is non-negotiable.** 5-user research only works
  if the data is reviewed every week with a decision attached; otherwise it
  degrades into "we're doing research" theater.
- **Monthly safety / risk review.** This ritual exists because agentic
  products accumulate risk-surface debt (new tool integrations, new scopes)
  faster than a weekly cadence can process. The NIST AI RMF `MEASURE` and
  `MANAGE` functions motivate explicitly tracking risk between releases
  rather than only at major version cuts — see [References](#6-references).
- **Quarterly re-sign of the scope contract.** Keeps exercise 01's artifact
  from going stale. If this ritual is missed, every subsequent "can you also"
  ratchets the scope with no counter-force.

### 2.3 Fast-loop vs slow-loop balance

- Target: every surface the designer owns should appear in ≥ 1 fast-loop
  ritual per week. If a surface shows up only in slow-loop rituals, either
  demote it (should not be an **Own** surface) or add a fast-loop touch.
- Rule of thumb: ≥ 60% of the designer's ritual time should be in fast loops
  (< 48h decision cycle). Below that, the company is running "large-company
  mode" and will lose its small-team speed advantage.

### 2.4 Anti-rituals to remove

The map is as much about what is *not* on it. These are the rituals the
founding designer should push back on when they appear:

- **Weekly design all-hands.** Not enough designers to warrant it; the Monday
  review already covers it.
- **Formal design reviews with sign-off gates.** Replace with lightweight
  comments on the WIP Figma; sign-off happens in the product triage.
- **Standing cross-functional "design review" with marketing.** Replace with
  async Loom + a 48h comment window.
- **Any recurring meeting without a named decision output.** If you cannot
  write the decision this meeting is supposed to produce in one sentence,
  the meeting is theater.

## 3. Validation steps

1. **Decision-output test.** For every row, read the "Decision output" cell.
   If it starts with "discuss," "review," "sync on," or "align on," rewrite
   it or delete the row.
2. **Fast-loop coverage test.** List the designer's **Own** surfaces from
   exercise 01. Each one should appear in at least one weekly (or more
   frequent) ritual. Any surface that doesn't is either mis-owned or at
   risk of silent decay.
3. **48-hour pivot test.** Walk through: "A design partner says the core
   flow is wrong on Tuesday. How many days until that triggers a bet change?"
   If the answer is > 5 days, the cadence is too slow.
4. **Theater sweep.** For every ritual, ask the last three instances: "Did
   this meeting produce the decision in column 4?" If < 2/3 produced it,
   restructure or cut.
5. **Founder bandwidth test.** Total CEO time across all design-facing
   rituals ≤ 5 hours / week. If > 5h, the designer is pulling the CEO away
   from fundraising / recruiting / product work; shift to async.

## 4. Rubric / review checklist

| Dimension | Weight | Pass bar |
|---|---|---|
| Decision-output clarity | 25% | Every row names a concrete decision; no "sync/align/discuss" wording. |
| Fast/slow balance | 20% | ≥ 60% of ritual hours are in fast loops (< 48h decision cycle). |
| Design artifact labels | 15% | Each row names what design artifact enters and what leaves. |
| Coverage of **Own** surfaces | 15% | Every surface marked **Own** in exercise 01 is touched in ≥ 1 weekly ritual. |
| Safety / risk cadence | 10% | Explicit recurring touchpoint for agent-safety / AI-risk surfaces; references AI RMF `MEASURE`/`MANAGE` or equivalent. |
| Anti-ritual list | 5% | ≥ 3 rituals explicitly removed with reasoning. |
| Founder bandwidth | 5% | CEO is in ≤ 5h / week of design-facing rituals. |
| Review cadence | 5% | Map itself has a stated monthly review date. |

**Scoring**: 85%+ = adopt as-is; 70–84% = revise one dimension; < 70% = rebuild.

## 5. Common mistakes

- **Rituals without decision outputs.** The single most common failure.
  "Weekly design sync" with no row-level output becomes a slow vampire.
- **Fast-loop dilution.** Everything shifts to weekly because "that's
  reasonable." The company loses the small-team speed advantage and still
  has the small-team resource constraint — worst of both worlds.
- **Research readout scheduled but not acted on.** The 5-user sessions
  happen, the readout happens, but no "next bet" is committed. Two cycles
  of this and the designer loses the mandate to run research.
- **CEO over-indexed into design rituals.** Looks like good founder-mode
  behavior; actually starves fundraising and recruiting. Cap the hours.
- **No ritual for AI-risk / safety UX.** Risk accumulates faster than it
  shows up in metric reviews. The monthly safety review is non-negotiable
  for agentic products — see the NIST AI RMF `MEASURE` function.
- **Map never reviewed.** Rituals outlive their purpose silently. Without
  a monthly sweep, the map calcifies and starts producing theater again.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — the `MEASURE` and
  `MANAGE` functions motivate a recurring, cross-functional cadence for
  tracking AI risk between releases rather than only at launch gates.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — the ML-specific risk categories
  (e.g., input manipulation, output integrity) are the kind of risk surface
  that a monthly safety ritual should sweep.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — adversary tactics against ML systems; informs the content
  of the monthly safety / risk review ritual.
  <https://atlas.mitre.org/>

> Note: the two-per-week 1:1 cadence, 5-hour CEO cap, and 60% fast-loop
> target are illustrative defaults for a seed-stage agentic-product team;
> verify against the paired learning file and your actual team shape before
> adopting these as prescriptive numbers.
