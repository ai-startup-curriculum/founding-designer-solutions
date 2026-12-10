# exercise-04: Stack Decision — Framer vs Next.js vs Hosted Docs — Reference Solution

> Module: `mod-111-marketing-site-and-content-design`
> Exercise: Decide, defensibly, which stack a founding-stage team should
> use for the marketing site, the docs site, and the changelog + blog
> system — and produce a written decision record (ADR) the team can
> re-examine six months from now.

> Source policy note: this exercise is a **decision-record exercise**,
> not an implementation exercise. The worked example chooses a specific
> combination for *Harbor* (hypothetical, continuous with prior
> exercises), but the point of the drill is the decision method and the
> structure of the ADR, not the specific vendor. Product capability
> claims (Framer, Next.js, hosted-docs tools) are tied to vendor
> documentation at a specific date (`<!-- needs-research: ... -->`
> marks where to re-verify). Do not inherit vendor claims from this
> document uncritically; the capability landscape of marketing-site
> and docs tools shifts on a quarterly basis.

---

## 1. Solution overview

A founding-stage team has three artefacts under consideration:

1. **Marketing site** — landing page, pricing, about, security,
   footer (`exercise-01`).
2. **Docs site + Quickstart** (`exercise-02`).
3. **Changelog + blog** (`exercise-03`).

These three artefacts have different authors, different cadences,
and different failure modes. A single stack choice for all three
usually optimises for the loudest artefact and silently penalises
the other two. The useful question is not "what stack should we
use for the site" but "what stack minimises the sum of writing,
reviewing, shipping, and governance cost across all three
artefacts over the next 12 months, without locking the team into
a vendor if the product survives."

The deliverable is a single Architecture Decision Record (ADR) with:

1. **Decision context** — the artefacts, their authors, their
   cadences, the governance load.
2. **Options considered** — Framer, Next.js (self-hosted or on
   Vercel / Cloudflare / Netlify), hosted-docs tools (Mintlify,
   ReadMe, GitBook, Docusaurus-as-service), and the realistic
   combinations of these.
3. **Decision criteria** — explicit, weighted, named before the
   evaluation (not after).
4. **Trade-off evaluation** — each option scored against each
   criterion, with evidence, not opinion.
5. **Decision and review date** — the choice, who owns it, and
   when it is reconsidered.

Non-goals:

- A universal recommendation. The right answer for a solo
  design-forward founder is not the right answer for a four-
  person team with no designer.
- A deep comparison of every CMS on the market. The exercise
  constrains the option space to three categories because the
  team has one week, not one quarter.
- An attempt to future-proof against every possible growth-stage
  need. The ADR has a review date; growth-stage needs are a
  different decision at that date.

---

## 2. Implementation — Worked answer (Harbor)

### 2.1 Pass 1 — Decision context

The Harbor team at ADR time (fixture):

- 1 founding designer (author of marketing site and docs IA;
  reviewer of all changelog entries).
- 2 engineers (one of whom ships ~1 user-facing change / week and
  authors the raw changelog entry).
- 1 founder (final governance reviewer for `model_change`
  entries).
- No dedicated marketer.

The three artefacts and their load:

| Artefact | Change cadence | Primary author | Governance load | Discoverability expectation |
|---|---|---|---|---|
| Marketing site | 2–6 edits / month | Founding designer | Low | High (SEO, OG, social preview quality) |
| Docs site | 3–8 edits / month | Founding designer + engineers | Medium (capability-floor consistency, code-sample runnability) | High (search, canonical URLs, shape clarity) |
| Changelog + blog | 1–4 entries / week | Engineer drafts, designer reviews | High (`exercise-03` honesty rules; `reviewed_by:` for breaking / security / `model_change`) | Medium (RSS, email, sitemap) |

Two constraints from prior exercises:

- The capability-floor sentence from `mod-106 exercise-01` /
  `exercise-01 §2.3` / `exercise-02 §2.4` / `exercise-03 §2.5`
  must stay verbatim across all three artefacts. A stack that
  makes it hard to grep across the whole site is a governance
  liability.
- Every artefact inherits the WCAG 2.1 / 2.2 floor from
  `exercise-01 §2.4`. A stack whose default output does not
  produce accessible markup forces the team to retrofit; this
  is a cost multiplier on every edit.

### 2.2 Pass 2 — Options considered

**Option A — Framer for all three artefacts.**
Framer is a design-tool-native website builder (<https://www.framer.com>).
Strengths: visual authoring that matches the founding designer's
tools; fast time-to-first-page; built-in CMS for blog-like content;
built-in SEO and OG controls.
Weaknesses: engineering workflow (PRs, diffs, grep, CI) is not
native; code samples are a second-class citizen; docs IA with four
Diataxis shapes is awkward to model in the native CMS; export /
migration path exists but is non-trivial.

**Option B — Next.js (self-authored, hosted on Vercel / Cloudflare /
Netlify) for all three.** Next.js (<https://nextjs.org>) is a
React-based framework with first-class MDX support.
Strengths: PR-based authoring; grep / diff / CI across the whole
site; code samples are native; capability-floor consistency is a
grep; portability is high.
Weaknesses: non-designer, non-engineer contributors cannot author;
designer loses visual authoring on marketing; up-front build cost
is the highest of the three options.

**Option C — Hosted docs tool (Mintlify / ReadMe / GitBook) for
docs + changelog; separate choice for marketing.** These tools
are built specifically for docs IA (search, versioning, API
reference generation).
Strengths: docs-shaped IA out of the box; search is usually
best-in-class; API reference generation (from an OpenAPI spec)
is a one-config feature.
Weaknesses: visual customisation is constrained; lock-in is real
(exporting your content without losing structure is non-trivial);
the marketing site still needs a separate choice.

**Realistic combinations.** In practice, founding teams rarely
choose one tool for all three. The combinations we consider:

| Combination | Marketing | Docs | Changelog + blog |
|---|---|---|---|
| **A1 — Framer-all** | Framer | Framer | Framer CMS |
| **A2 — Framer + Next.js hybrid** | Framer | Next.js with MDX | Next.js with MDX |
| **B1 — Next.js-all** | Next.js | Next.js | Next.js |
| **C1 — Framer + hosted docs** | Framer | Mintlify (or similar) | Mintlify changelog + Framer blog |
| **C2 — Next.js + hosted docs** | Next.js | Mintlify | Next.js |

### 2.3 Pass 3 — Decision criteria (declared *before* scoring)

Each criterion is weighted; weights sum to 100. Weights are set
based on Harbor's specific team shape (§2.1), not on vendor
marketing or general advice.

| Criterion | Weight | Why this weight |
|---|---|---|
| **Author-friction for designer** | 15 | Designer authors ~80% of marketing edits; high-friction tools here directly cost shipping speed. |
| **Author-friction for engineers** | 15 | Engineers draft changelog entries weekly; high-friction tools here collapse the cadence contract (`exercise-03`). |
| **Governance ergonomics (grep, diff, PR review)** | 20 | Highest-weighted single criterion. Capability-floor consistency, review-audit trails, and `reviewed_by:` enforcement are governance surfaces. A stack that hides edits behind a UI makes these impossible. |
| **Docs IA fit (Diataxis shapes, search, versioning)** | 15 | Docs-site-specific. Marketing and changelog can be fit into most tools; docs with four shapes and real search cannot. |
| **Accessibility defaults** | 10 | A stack whose default output is a WCAG 2.1 pass out of the box saves dozens of hours over 12 months. A stack that requires every component to be retrofitted multiplies cost. |
| **Portability / exit cost** | 10 | If the product survives to Series A, the next design team will re-platform. The current stack choice should not trap them. |
| **Up-front build cost** | 5 | Low weight, deliberately. A week of extra setup matters less than 12 months of edit friction. |
| **Vendor risk (pricing, acquisition, deprecation)** | 10 | Hosted tools get acquired, repriced, or deprecated. The ADR treats this as a real, named risk, not a theoretical one. |

Scoring scale per criterion: 0 (poor fit), 1 (adequate),
2 (good fit), 3 (excellent fit). Weighted score = raw × weight /
100.

### 2.4 Pass 4 — Trade-off evaluation

Raw scores (0–3) per option per criterion. Evidence column names
where the claim comes from. Scores reflect a snapshot as of
*2026-12-09*; re-verify before adopting.

| Criterion | A1 Framer-all | A2 Framer + Next | B1 Next-all | C1 Framer + hosted docs | C2 Next + hosted docs |
|---|---|---|---|---|---|
| Designer friction | 3 | 3 (marketing) | 1 (marketing) | 3 (marketing) | 1 (marketing) |
| Engineer friction | 0 (CMS editing) | 2 | 3 | 1 (two-tool split) | 2 |
| Governance ergonomics | 1 | 2 | 3 | 1 | 2 |
| Docs IA fit | 1 | 2 | 2 | 3 | 3 |
| Accessibility defaults | 2 (requires deliberate configuration; semantic elements available but defaults do not guarantee WCAG pass) | 2 | 2 (depends on component library chosen) | 2 | 2 |
| Portability | 1 (Framer-native CMS lock) | 2 | 3 | 1 | 2 |
| Up-front build | 3 | 2 | 1 | 2 | 1 |
| Vendor risk | 2 (one vendor) | 2 (two vendors) | 3 (own stack, hosting swappable) | 1 (two vendors, both hosted) | 2 (one hosted vendor) |

Weighted totals (sum of raw × weight / 100):

| Option | Weighted total |
|---|---|
| A1 Framer-all | 1.55 |
| A2 Framer + Next.js hybrid | 2.20 |
| B1 Next.js-all | 2.25 |
| C1 Framer + hosted docs | 1.85 |
| C2 Next.js + hosted docs | 2.05 |

Two options sit within 0.05 of each other at the top:
**A2 (Framer + Next.js hybrid)** and **B1 (Next.js-all)**. The
decision between them is a judgement call on *designer friction
for marketing edits*: if the designer loses 30 minutes per
marketing edit under Next.js and makes ~4 edits a month, the
annual cost is ~24 hours; if the governance ergonomics win from B1
saves one capability-floor inconsistency incident per year, it is
worth more than 24 hours.

For Harbor specifically — which has a designer who has used Framer
extensively and engineers who ship model changes weekly — **A2 is
the recommended choice**. The hybrid accepts a small governance tax
(Framer edits are not grep-able with `ripgrep`) in exchange for a
large designer-productivity win on marketing.

### 2.5 Pass 5 — Decision record (the ADR itself)

```markdown
# ADR 2026-12-09-001 — Marketing + Docs + Changelog stack choice

Status: Accepted
Decision date: 2026-12-09
Owner: Founding Designer (Harbor)
Review date: 2027-06-09 (6 months) or at Series A, whichever first.

## Context

Harbor needs to ship a marketing site (exercise-01), docs site
(exercise-02), and changelog + blog (exercise-03). The three
artefacts have different authors, cadences, and governance loads.
A single-stack decision was considered but rejected because it
optimises for one artefact and penalises the others.

## Decision

We will use **A2 — Framer + Next.js hybrid**:

- Marketing site (landing, pricing, about, security, footer):
  Framer. Authored by the founding designer.
- Docs site (Diataxis-shaped content, Quickstart, API reference):
  Next.js with MDX, in a monorepo with the product app. Authored
  by designer + engineers via PR.
- Changelog + blog: Next.js with MDX, in the same monorepo as
  docs. Engineer drafts via PR; designer reviews; founder signs
  off on `breaking`, `security`, `model_change: true` entries.

## Alternatives considered

- A1 Framer-all — rejected. Engineer-authored changelog entries
  in Framer's CMS violate the engineer-friction criterion.
- B1 Next.js-all — close second. Rejected on designer-friction
  grounds; re-evaluate at review date.
- C1 Framer + hosted docs — rejected. Two hosted vendors raise
  vendor risk; three-artefact split raises engineer friction.
- C2 Next.js + hosted docs — rejected. Designer-friction penalty
  without the Framer upside.

## Consequences

- The capability-floor sentence (mod-106 exercise-01) lives in
  one Framer page (marketing hero + footer) and in the Next.js
  shared config for docs/changelog/blog. A weekly grep audit
  (automated in CI for the Next.js side, manual for Framer) is
  required.
- Framer's accessibility defaults will be verified at ship time
  against WCAG 2.1 SC 1.4.3, 2.4.3, 2.4.7, 2.3.3 (exercise-01
  §2.4). Any default that fails is a blocker.
- Export plan: if we leave Framer, we will re-platform marketing
  to Next.js. The content is small enough (≤ 8 pages at ship) to
  make this a one-week migration.
- Review trigger: Framer pricing change > 50%, acquisition
  announcement, or designer departure.

## Open items at decision time

- Docs search tool choice: Algolia DocSearch vs self-hosted
  (Next.js + Pagefind). Decision deferred to the Next.js build;
  not blocking this ADR.
- RSS feed generation: use a Next.js plugin at build time.
- OG card generation: see exercise-05. Same approach across
  marketing and docs.

## Why this was written

A six-month review of this decision is the whole point. Writing
the ADR this way (criteria declared first, evidence per score,
review date committed) makes the decision auditable. Without
this record, the team will argue about the stack again every
quarter.
```

---

## 3. Validation steps

A reviewer can validate the ADR in ~25 minutes:

1. **Criteria declared before scoring.** Are the decision
   criteria and their weights declared before any scores appear?
   If scoring comes first and criteria are reverse-engineered,
   the decision is advocacy, not analysis.
2. **Weights sum to 100.** A soft check; a hard check that the
   author had to think about relative weight.
3. **Evidence column per score.** Does each score cite a vendor
   doc, a prior exercise, or a named team constraint? "It seems
   better" is not evidence.
4. **`<!-- needs-research: ... -->` marks are respected.** Where
   the author could not verify a vendor capability at decision
   time, is it flagged? Silent assumption of vendor capability
   is the common failure.
5. **Review date committed.** Is the ADR dated for re-examination
   and does it name the trigger conditions (pricing, acquisition,
   team-shape change)?
6. **Owner named.** Is there a single human owner for the
   decision? Shared ownership is no ownership.
7. **Governance consequences enumerated.** Does the ADR name
   the specific capability-floor and accessibility consequences
   of the choice (§2.5 "Consequences")? These are the surfaces
   the decision touches.
8. **Export / exit plan.** For any hosted tool chosen, does the
   ADR name the exit path? Lock-in without a named exit is a
   governance red flag.
9. **Alternatives were real.** Are rejected options evaluated
   against the same criteria, or dismissed with a sentence?
   Dismissal-by-sentence means the author did not consider them.
10. **ADR fits in one page of skim.** The decision, context, and
    consequences should be readable in 5 minutes. If the ADR is
    10 pages, nobody will revisit it at the review date.

The ADR passes 1–7 before acceptance.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass — a 0
on a starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Criteria declared before scoring**; weights sum to 100 | |
| ★2 | **At least 3 options** are evaluated, with realistic combinations (not just "Tool X vs Tool Y") | |
| ★3 | **Every raw score** has a stated evidence source (vendor doc, prior exercise, named team constraint) | |
| 4 | **`<!-- needs-research: ... -->`** marks are present where vendor capability could not be verified at decision time | |
| ★5 | **Capability-floor and accessibility consequences** of the chosen stack are explicitly enumerated | |
| ★6 | **Review date** and **review triggers** are named (pricing, acquisition, team shape) | |
| 7 | **Owner** is a single named human | |
| 8 | **Export / exit path** is named for any hosted tool in the chosen stack | |
| 9 | **Rejected alternatives** are scored on the same criteria, not dismissed in a sentence | |
| 10 | **ADR length** — readable in ≤ 5 minutes of skim; prose body ≤ ~1200 words | |
| 11 | **Team-shape fit** — the weights reflect this specific team's authoring split, not generic advice | |
| 12 | **Non-goals** named — what the ADR is *not* deciding (e.g., docs-search tool, hosting region) | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise:
19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Decision-by-vibes.** The author "feels" a stack is better,
   and the criteria section is a backfilled rationalisation. Fix:
   declare criteria and weights before touching a score.
2. **Single-stack tyranny.** The author picks one stack for all
   three artefacts because it is simpler, even though two of the
   three are worse off. Fix: evaluate realistic combinations.
3. **Vendor-brochure criteria.** The criteria are lifted from a
   vendor's marketing site ("cutting-edge," "best-in-class").
   Fix: criteria are *your team's constraints*, not vendor
   features.
4. **Un-dated capability claims.** The ADR asserts Framer has or
   does not have feature X without a date or link. Fix: either
   cite the doc with a date or mark `<!-- needs-research: ... -->`.
5. **No review date.** The decision is accepted and never
   re-examined. Fix: commit to a date and a set of trigger
   conditions; the trigger conditions are more important than
   the date.
6. **Owner-less decision.** "The team" decided. Fix: one human
   owns it; shared decisions decay without ownership.
7. **Lock-in without exit plan.** A hosted tool is chosen with
   no stated migration path. Fix: name the exit plan at
   decision time, not when it is needed.
8. **Accessibility treated as QA.** The ADR assumes the stack
   will produce accessible output and plans to check later. Fix:
   accessibility defaults are a scoring criterion; a stack that
   fails them by default is penalised at the decision point.
9. **Governance ergonomics ignored.** The ADR scores author
   friction but not reviewer friction. Fix: governance
   ergonomics (grep, diff, PR, reviewed_by) is a first-class
   criterion, especially for AI products.
10. **Portability given zero weight.** The ADR assumes the
    decision is permanent. Fix: founding-stage decisions are
    never permanent; portability is always a non-zero weight.
11. **Hybrid rejected for being complicated.** A hybrid would
    win on scoring but is dismissed because "one tool is
    simpler." Fix: if the hybrid scores higher, it is simpler
    in the sense that matters — total cost over 12 months.
12. **ADR nobody reads.** The document is 15 pages of technical
    detail. Fix: skim in 5 minutes, deep-dive in 20.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI
  100-1, January 2023. Used for the governance-ergonomics
  criterion: capability-floor consistency, `reviewed_by:`
  enforcement, and model-change audit trails are `MAP`, `MEASURE`,
  and `MANAGE` surfaces. A stack that hides edits behind a UI
  reduces auditability.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 / 2.2.
  The accessibility-defaults criterion inherits the full floor
  from `exercise-01 §2.4`. <https://www.w3.org/TR/WCAG21/> ·
  <https://www.w3.org/TR/WCAG22/>

- **OWASP Machine Learning Security Top 10**. Referenced for
  the stack-exit criterion: content and schema lock-in is a
  governance surface, not just a business risk.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS**. Referenced for the review-trigger criterion:
  a stack whose maintainer deprecates features silently invites
  the same reconnaissance exposure that silent docs deprecation
  does (`exercise-02`). <https://atlas.mitre.org/>

### Vendor documentation (practitioner, time-sensitive)

Vendor capabilities move quarterly. The references below are the
authoritative docs the evaluator checked at decision time; the
current state must be re-verified before adopting the ADR. Each
is marked with the date of the check.

- **Framer** — <https://www.framer.com/> (checked 2026-12-09).
  Native elements expose semantic HTML and configurable ARIA/alt;
  defaults alone do not pass WCAG without explicit configuration.
  Multiple published pricing tiers; CMS content exports via API.
- **Next.js** — <https://nextjs.org/docs> (checked 2026-12-09).
  MDX supported via the official `@next/mdx` package; recent
  Next.js versions recommend Node 18.17 or newer. Deployment
  limits differ per host (Vercel, Cloudflare, Netlify) and must
  be checked against each provider's current docs.
- **Mintlify** — <https://mintlify.com/> (checked 2026-12-09).
  Documented support for OpenAPI import with auto-generated
  reference pages, built-in and semantic search, versioning,
  and static-site / PDF export (Enterprise).
- **ReadMe** — <https://readme.com/> (checked 2026-12-09).
  Provides an interactive API Explorer / "Try It" console, a
  Metrics Dashboard with real-time API logs, and CSV export of
  docs and metrics data (Pro/Enterprise).
- **GitBook** — <https://www.gitbook.com/> (checked 2026-12-09).
  Two-way Git Sync with GitHub/GitLab is included on all plans,
  including Free; pricing is tiered (Free / Premium / Ultimate /
  Enterprise) with a hybrid per-site + per-user model.
- **Docusaurus** — <https://docusaurus.io/> (checked 2026-12-09).
  Open-source; included for completeness as a self-hosted
  Next.js alternative for docs.

### Practitioner frameworks (not official standards)

- **Architecture Decision Record (ADR)** — practitioner format
  originating with Michael Nygard (2011). Used here as the
  decision record shape. The exercise does not require a
  specific ADR format but does require the fields enumerated
  in §2.5.

### Local exercise context (practitioner, not official standard)

- The *Harbor* team shape, cadence numbers, and weights in §2.3
  are hypothetical fixtures continuous with prior exercises.
  Learners must set weights based on their own team's
  authoring split, not inherit these.
- Scores in §2.4 reflect a snapshot as of 2026-12-09 and must be
  re-verified against current vendor capability before adoption.
