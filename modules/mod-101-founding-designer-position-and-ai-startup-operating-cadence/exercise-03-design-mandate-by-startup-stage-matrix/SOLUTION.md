# Exercise 03 — Design Mandate by Startup Stage Matrix — Reference Solution

> Source policy note: stage labels (pre-seed → Series C) are industry-standard
> shorthand. The *content* of each cell in the matrix below is an illustrative
> template for an **AI startup**, not a factual claim about any specific
> company. Stage-specific team sizes and funding bands vary significantly
> by market and year — treat the ranges as rough priors.

## 1. Solution overview

A founding designer's mandate — what the role is *expected* to produce, what
quality bar is enforced, and what surfaces are explicitly out of scope —
changes as the company scales. Running "Series-A-style" design at pre-seed
burns time on design systems before there is a product. Running
"pre-seed-style" design at Series B accrues accessibility and brand debt
that a growth team cannot pay back with headcount.

The **design-mandate-by-stage matrix** maps:

- **Rows**: dimensions of the design mandate (research, product UX, brand,
  system, safety UX, hiring, design ops).
- **Columns**: company stages (pre-seed, seed, Series A, Series B+).
- **Cells**: what the founding/early designer is actually on the hook for
  at that stage, plus the **anti-pattern** for that cell (what not to do).

The matrix is used for two decisions: (a) when you join a company, you locate
yourself on it and align with the CEO on the current column; (b) as the
company matures, the row-by-row conversation about "what changes now" is
driven by this artifact rather than by whoever has the loudest opinion.

## 2. Worked answer / Implementation

### 2.1 Stage definitions used here

- **Pre-seed**: 2–5 people, no PMF, often no full-time designer yet; designer
  might be a co-founder or contractor. Funding typically < $2M.
  Note: these ranges are rough priors; adjust by market and year.
- **Seed**: 5–15 people, searching for PMF, usually the founding designer's
  first full-time quarter on the team. Funding typically $2–8M.
- **Series A**: 15–40 people, early PMF signals, scaling the product and
  GTM at the same time. Funding typically $8–20M.
- **Series B+**: 40+ people, scaling org not just product; design is a team
  of 2–6 and the founding designer is now a design lead or EM.

### 2.2 Mandate matrix

| Dimension | Pre-seed | Seed | Series A | Series B+ |
|---|---|---|---|---|
| **Product UX** | 1 end-to-end flow, hand-coded prototype OK. Ship ugly, ship weekly. | Full core product. One designer owns the whole app. Figma is the source of truth; code may still lead. | Core product + 1 new surface per quarter. Partner with a 2nd designer; split by surface, not role. | Portfolio of surfaces; each owned by a product designer. Founding designer transitions to lead/architect. |
| **Research** | Founder-led sales calls; designer rides along. 0 formal sessions. | 5-user cadence weekly; designer runs all of it. | Research ops emerging; designer owns protocol, delegates recruitment. | Dedicated researcher(s); designer consumes insights, doesn't collect them. |
| **Brand** | Wordmark + 3 colors + 1 font. Nothing more. | Minimal visual system: 1 logo, 2 fonts, ~6 colors, 3 illustration motifs. | Refreshed identity with external studio; founding designer briefs and reviews. | Brand team or agency owns identity; founding designer consulted on product-brand bridge. |
| **Design system** | None. Reuse an unstyled component kit (e.g., Shadcn/ui) with inline overrides. | Design tokens + 15–20 primitive components. Figma library mirrors code. | Proper component library, versioned, documented. Hire 1 systems-leaning designer. | Multi-platform system, governance, contribution model. Dedicated systems team. |
| **Safety UX (agentic / ML)** | At minimum: a visible "undo" and a "what will this do?" confirmation on any tool call. | Explicit affordances for approval, scope, undo, and trust signals. Follow NIST AI RMF `MANAGE` function on applied risk treatment. | Published safety-UX principles; audit of each new agent capability before release; red-team sign-off ties to MITRE ATLAS tactics where relevant. | Safety-UX is a team discipline with ownership shared across product, design, and research. |
| **Accessibility** | Shipped product passes a tab-through test and has visible focus states. Nothing more formal. | WCAG 2.2 AA on core product flows. Documented known gaps. | WCAG 2.2 AA audited on every major surface; roadmap for AAA where it applies. | Program-level accessibility ownership; designer-level training; procurement questions answered. |
| **Marketing site** | Single landing page, 1 CTA, hand-coded. | Home + pricing + 1 feature + 1 blog. Designer owns the whole site. | Site becomes a system (templates, CMS). Designer partners with content/marketing. | Marketing design is its own role or team. Founding designer is advisor. |
| **Design ops** | None. | A Figma file organization doc. Weekly backup. | Named rituals (critique, review, library updates). Rough handbook. | Dedicated ops person or formal program. |
| **Hiring** | Designer hiring is deferred. | Hire designer #2 in last trimester if revenue + headcount support it. | Hire 1–2 product designers; founding designer runs the loop. | Formal loops, calibration, levelling. |
| **Program leadership** | N/A | None yet — founding designer is IC. | Founding designer starts mentoring the second designer; is still ≥ 70% IC. | Lead / Head of Design role formalised. |

### 2.3 Anti-patterns per stage

These are the "don't do this" cells that make the matrix usable in real
arguments:

- **Pre-seed anti-pattern**: starting a design system. Any component you
  write will be deleted before PMF; tokens for colors that will change next
  month cost real days. Reuse someone else's.
- **Seed anti-pattern**: hiring designer #2 before you can describe what
  they'll own in one sentence. Hiring to "unblock the designer" with no
  owned surface produces churn.
- **Seed anti-pattern**: letting marketing-site design eat the core-product
  week. Marketing surfaces are time-boxed sprints, not a week-every-week.
- **Series-A anti-pattern**: shipping brand-refresh and new product surface
  in the same quarter. Pick one; the other waits.
- **Series-A anti-pattern**: hiring a design manager before there are three
  designers. One designer doesn't need a manager; two should be peered by
  the founding designer.
- **Series-B+ anti-pattern**: founding designer continuing to own the entire
  product UX. The IC → lead / architect transition must happen or the
  role becomes a single point of failure.

### 2.4 How to use the matrix in a real conversation

- **At hire**: lay the matrix on the table with the CEO. Circle the current
  column. Disagreements in the room are the real agenda for the first week.
- **At stage transition**: when the next round closes, re-circle one column
  to the right. Walk row by row: what changes, what doesn't, who the new
  owner is. Produce an explicit changelog from the old mandate to the new.
- **When told "we should just hire a manager / build a system / refresh the
  brand"**: look at the row. If the suggestion is a column to the right of
  your current column, it is pre-mature — surface that explicitly.

## 3. Validation steps

1. **Single-column pin.** For every dimension, exactly one cell must be
   active at a time. If two cells feel active, you are mid-transition and
   should name an end date for the old column.
2. **Anti-pattern surfacing.** For your current stage, read the three
   anti-patterns out loud. If any of them describes work you are *currently*
   doing or planning this quarter, stop and justify in writing why your
   case is different.
3. **Role-size sanity check.** Count the dimensions marked "designer owns
   this" in your current column. For pre-seed/seed, that count should fit
   inside ~ 40 hours / week with research included; if it doesn't, defer
   from the lower-leverage dimensions.
4. **Stage-transition dry-run.** With the CEO, walk one column to the right.
   For every row that changes, name the trigger that will cause the change
   (headcount, funding, incident, customer size). No trigger → no transition.
5. **AI-risk row check.** For agentic products, the "Safety UX" row's
   content must be at least one column ahead of the "Brand" row. If brand
   is at Series-A polish while safety UX is still pre-seed, you have your
   priorities backwards — see NIST AI RMF `MANAGE` and MITRE ATLAS in
   [References](#6-references).

## 4. Rubric / review checklist

| Dimension | Weight | Pass bar |
|---|---|---|
| Stage definitions | 10% | Each stage has team-size and funding-range priors, flagged as rough rather than cited when specific numbers are used. |
| Dimension coverage | 15% | ≥ 8 rows; includes product UX, research, brand, system, safety UX, accessibility, marketing, hiring. |
| Cell specificity | 20% | Each cell is a concrete expectation, not a vague mood ("ship ugly, weekly" > "move fast"). |
| Anti-patterns | 15% | ≥ 1 anti-pattern per stage; anti-patterns describe *real* failure modes. |
| Safety-UX progression | 10% | Safety-UX row explicitly references an AI-risk framework (AI RMF, OWASP ML Top 10, or MITRE ATLAS). |
| Usage protocol | 10% | Explicit procedure for using the matrix at hire + at stage transition. |
| Single-column-pin discipline | 10% | Rule that only one column is active per dimension at a time. |
| Trigger-based transitions | 10% | Transitions are tied to observable triggers (headcount, funding, incident), not calendar time. |

**Scoring**: 85%+ = adopt as team artifact; 70–84% = revise one dimension;
< 70% = rebuild.

## 5. Common mistakes

- **Running the next column's playbook at the current column.** The most
  common pattern: building a Series-A design system at seed, or hiring a
  Series-B design manager at Series A.
- **Running the previous column's playbook at the current column.** The
  reverse failure: founding designer still writing every pixel of every
  surface at Series B. The role never transitions.
- **Collapsing all rows to one level.** "We're a seed company" is not a
  mandate. Different rows live at different stages at the same time —
  safety UX and brand almost never co-progress.
- **Treating the matrix as prescriptive instead of a contract.** It is an
  artifact for alignment with the CEO, not a rule from a textbook. If you
  diverge from a cell, name the divergence in writing.
- **No anti-patterns.** Without the "don't do this" cells, every suggestion
  sounds reasonable in isolation. The anti-patterns are what make the
  matrix push back on bad ideas.
- **Forgetting safety UX for agentic products.** Agentic surfaces create
  new user-facing risk affordances; the Safety-UX row should never trail
  the Brand row for AI products. See references.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — defines `GOVERN`,
  `MAP`, `MEASURE`, `MANAGE` functions; the `MANAGE` function informs the
  Safety-UX row as a stage-progressing design responsibility.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — enumerates ML-specific risks
  that the Safety-UX row is partially designing against (input manipulation,
  output integrity, model inversion exposure in UX).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — adversarial-ML tactics; used here to motivate the
  Series-A sign-off step on new agent capabilities.
  <https://atlas.mitre.org/>

> Note: specific team-size and funding bands per stage vary by market,
> year, and vertical; the ranges above are rough priors, not authoritative
> figures. Verify against the paired learning file if these numbers appear
> in grading.
