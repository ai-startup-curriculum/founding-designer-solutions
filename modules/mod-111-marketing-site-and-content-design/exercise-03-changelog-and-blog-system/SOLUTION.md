# exercise-03: Changelog and Blog System — Reference Solution

> Module: `mod-111-marketing-site-and-content-design`
> Exercise: Design the smallest defensible changelog and blog system a
> founding-stage team can commit to publishing consistently — including
> entry templates, publishing cadence, authorship model, and the
> AI-specific honesty rules the content must pass.

> Source policy note: this is a **design exercise**. The worked example
> uses the hypothetical *Harbor* product (continuous with prior
> exercises). All entry counts, cadence numbers, and sample entries are
> fixture — illustrative, not measured. The RSS and Atom markup used in
> the templates is grounded in published specifications cited in
> [References](#6-references).

---

## 1. Solution overview

A founding-stage changelog is a trust artifact first and a growth
artifact second. If a user cannot find out what you changed last
week, they cannot trust that you will tell them what you change next
week. This is especially acute for AI products: model updates,
confidence-floor adjustments, and scope changes affect user
expectations in a way a static SaaS product's shipping cadence does
not.

A blog, by contrast, is a *discretionary* artifact at founding stage.
A changelog you cannot skip. A blog you can. The exercise treats them
together because they share infrastructure (RSS, authorship, review),
not because they share importance.

The deliverable has five parts:

1. **A changelog entry template** — the fixed shape every entry
   takes, including the AI-specific fields that generic SaaS
   changelog templates omit.
2. **A cadence and authorship contract** — how often you publish,
   who writes, who reviews, who approves.
3. **A blog taxonomy and post template** — the small set of blog
   post shapes the team commits to, with a template for each.
4. **A feed and syndication plan** — RSS / Atom / email, with
   working template markup.
5. **Honesty rules for AI-product content** — the three content-
   governance checks every changelog entry and blog post must pass
   before publish.

Non-goals for founding stage:

- A full CMS with per-author permissions and scheduled drafts.
- A blog that aims to drive SEO traffic as a primary channel — that
  is a growth-stage play (`mod-110` and `mod-111 exercise-05`
  address SEO baseline, not content strategy).
- A newsletter that is not literally "we posted a changelog entry."
  Separate newsletters require separate content, which requires
  separate staffing you do not have.

---

## 2. Implementation — Worked answer (Harbor)

### 2.1 Pass 1 — Changelog entry template

Every entry on `harbor.example/changelog` follows the same shape. The
template is deliberately opinionated to keep the cost of publishing
low and the quality floor consistent.

```markdown
---
title: {{ one short clause, verb-first }}
date: {{ YYYY-MM-DD }}
type: {{ model | feature | fix | breaking | security | infra }}
affects:
  - {{ product surface or endpoint }}
  - ...
model_change: {{ true | false }}
model_change_details:                         # omit if model_change: false
  component: {{ e.g. triage classifier, confidence scorer }}
  previous_behavior: {{ one sentence }}
  new_behavior: {{ one sentence }}
  measured_impact: {{ "9/10 → 9/10 on pilot set, 2026-11-28", or "not measured" }}
authors:
  - {{ name, role }}
reviewed_by:
  - {{ name, role (required for `breaking`, `security`, and `model_change: true`) }}
---

## What changed
{{ 2–5 sentences in plain language. Name the behavior, not the
   implementation. Write for the user, not for your changelog. }}

## Why
{{ 1–2 sentences. Why we changed it. Skip only for `fix` entries
   where the "why" is self-evident. }}

## What to do
{{ If the entry requires any user action, put it here. If no action
   is required, write "No action required." Do not omit this
   section. }}

## Known limits
{{ Required for `model` and `feature` entries. Name what the change
   does *not* cover, especially if adjacent behavior looks similar.
   Example: "Does not change how marketing mail is classified." }}
```

Decisions:

- **`type`** is a closed set. Six types are enough for a founding-
  stage product; `model` is separated from `feature` because model
  changes have different user-communication obligations (NIST AI
  RMF `MEASURE 2.6`, `MANAGE 2.2`).
- **`model_change_details`** block is required when `model_change`
  is `true`. It is the AI-specific addition that generic
  changelog templates omit. The fields correspond to NIST AI RMF
  `MEASURE 2.3` (performance evaluated on representative data) and
  `MAP 2.3` (scientific integrity of claims).
- **`reviewed_by`** is required for `breaking`, `security`, and
  `model_change: true`. This is a governance gate, not a courtesy —
  model behavior changes without a second reader are the common
  source of on-brand but off-truth copy.
- **`What to do`** is never omitted. Entries that say "No action
  required" explicitly are better than entries that leave users
  guessing.
- **`Known limits`** is a first-class section, not a footnote. This
  is where the AI-specific honesty load sits.

### 2.2 Pass 2 — Cadence and authorship contract

The founding-stage changelog commits to the smallest cadence the
team can hold. "Weekly on Thursdays" is better than "daily if
anything shipped" because the latter is never enforced and the
pattern breaks within a month.

| Element | Commitment |
|---|---|
| Publishing cadence | One digest entry per Thursday at 14:00 Pacific. If nothing shipped, publish a one-line entry: *"No user-facing changes this week."* The habit matters more than the content. |
| Significant-change cadence | `breaking`, `security`, and `model_change: true` entries publish on the day of change, not in the Thursday digest. Backdating is not allowed. |
| Primary author | The engineer who shipped the change writes the first draft of the entry. |
| Primary reviewer | The founding designer reviews every entry for voice, honesty, and accessibility. |
| Governance reviewer | For `breaking`, `security`, and `model_change: true`, a second reviewer (founder or designated governance owner) signs off before publish. |
| Freeze policy | During a release freeze (e.g., end-of-quarter demos), only `security` and `fix` entries publish; everything else queues. |
| Retention | All entries are permanent. Corrections are a new entry (`fix` or `security`) that links back to the one being corrected; the original is not edited silently. |
| Edit log | Entries that are edited post-publish carry an `edited:` line at the bottom with a date and one-sentence reason. |

Authorship model rationale: the engineer-writes / designer-reviews
split costs the designer ~30 minutes per week (fixture — verify
against actual workflow) and produces entries whose technical
content is grounded and whose voice is consistent with the rest of
the brand (`mod-106 exercise-01`). A changelog written only by
marketing drifts from truth; a changelog written only by
engineering drifts from readability.

### 2.3 Pass 3 — Blog taxonomy and post template

The blog has four shapes at founding stage. Every post is one of
these four; no "miscellaneous" category.

| Shape | What it is | How often |
|---|---|---|
| **Changelog digest** | Monthly summary of the month's changelog entries, written in prose. Not a replacement for the changelog; a reading affordance. | Monthly. |
| **How-we-think** | A short essay explaining a non-obvious design decision. Grounded in a specific decision, not a general-purpose "philosophy." | Opportunistic; target ~1 per quarter. |
| **Model-behavior update** | Deep dive on a model change the changelog could not fully explain in its `Known limits` section. Always paired with a specific changelog entry. | Opportunistic; publishes alongside the related changelog `model` entry. |
| **Pilot report** | Named-user report of what happened when the product met a real workflow. Requires the user's written opt-in; no anonymous composite-user fictions. | Opportunistic; target 1–2 per quarter after the first paid customer. |

Non-shapes (explicitly excluded at founding stage):

- **Thought leadership posts** that are not grounded in a product
  decision or a specific user. These read as marketing even when
  they are not; cost is high; return is low at < 1,000 readers.
- **SEO-chasing listicles** ("Top 10 AI inbox tools in 2026").
  Cost to write honestly is high; cost to write dishonestly is
  the whole brand.

Blog post template (used by all four shapes):

```markdown
---
title: {{ sentence-case, ≤ 70 characters }}
date: {{ YYYY-MM-DD }}
shape: {{ changelog-digest | how-we-think | model-behavior | pilot-report }}
authors:
  - {{ name, role }}
reviewed_by:
  - {{ name, role (required for model-behavior and pilot-report) }}
summary: {{ 1 sentence, used in OG description (see exercise-05) }}
related_changelog:                          # required for model-behavior
  - {{ changelog slug }}
cohort_opt_in: {{ true | false }}           # required for pilot-report
---

## TL;DR
{{ 2–3 sentences. A reader who stops here should have the main point. }}

## {{ shape-specific body }}

## What this does not claim
{{ Required for model-behavior and pilot-report posts. Names the
   scope of the claim and what is explicitly out of scope. }}

## References
{{ Links to the changelog entries, standards, or prior posts
   referenced in the body. }}
```

### 2.4 Pass 4 — Feed and syndication plan

Every entry lives at a permanent URL:

- `/changelog/2026-12-04-confidence-floor-calibration`
- `/blog/2026-12-04-why-confidence-floors-moved`

The team publishes two feeds, machine-readable and honest:

**`/changelog.xml`** (Atom):

```xml
<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <title>Harbor Changelog</title>
  <link href="https://harbor.example/changelog" />
  <link rel="self" href="https://harbor.example/changelog.xml" />
  <id>https://harbor.example/changelog</id>
  <updated>2026-12-04T22:00:00Z</updated>
  <author><name>Harbor Team</name></author>

  <entry>
    <title>Confidence floor recalibration for low-signal senders</title>
    <link href="https://harbor.example/changelog/2026-12-04-confidence-floor-calibration" />
    <id>https://harbor.example/changelog/2026-12-04-confidence-floor-calibration</id>
    <updated>2026-12-04T22:00:00Z</updated>
    <category term="model" />
    <summary>
      Harbor now defers to "Needs your eyes" more often for senders
      it has seen fewer than three times. Measured on the 10-founder
      pilot set 2026-11-28; no change on frequent senders.
    </summary>
  </entry>
</feed>
```

**`/blog.xml`** (Atom): same shape as above. Separate feeds are
intentional: readers who only want model and feature changes should
not have to subscribe to the blog.

Email syndication is a thin wrapper, not a separate product:

- Readers opt in to a *Changelog* list, a *Blog* list, or both.
- The email for each is the entry's HTML, not a rewritten
  marketing version. Divergence between the site entry and the
  email breaks trust.
- One-click unsubscribe is in every email (CAN-SPAM Act §5(a)(5),
  GDPR Article 7(3) if EU subscribers are in scope).

### 2.5 Pass 5 — Honesty rules

Every changelog entry and every blog post must pass these three
checks before publish. The founding designer's review is the gate.

1. **Measured claims are measured.** Any entry that names an accuracy,
   latency, confidence, or cost number must identify the measurement
   window, dataset, and model version in the entry itself, not in
   "a linked post." NIST AI RMF `MEASURE 2.3`. Entries that cannot
   name the measurement name it: *"Not measured — pending pilot."*
2. **Capability changes name their floor.** Any `model` or `feature`
   entry that touches sending, deleting, or sharing behavior
   restates the capability floor in the entry body. The floor
   sentence is the one defined in `mod-106 exercise-01` / `exercise-01`
   / `exercise-02`; it does not get a new phrasing per entry.
3. **Corrections are entries, not edits.** If a prior entry turns
   out to have been wrong, the correction is a new entry of type
   `fix` or `security` that links to the one being corrected. The
   original is not silently edited. This is a trust rule, not a
   process rule; silently rewriting history is the single fastest
   way to destroy a changelog's value.

---

## 3. Validation steps

A reviewer can validate a changelog and blog system in ~20 minutes
using this sequence:

1. **Template conformance.** Pick five recent entries. Do they
   match the template exactly (front-matter fields, section
   order)? Drift is a signal that the template is wrong, not that
   the author is wrong — fix the template.
2. **Cadence honesty.** Over the last 12 weeks, did the team
   publish a Thursday entry every week, even if it was
   *"No user-facing changes this week"*? Missed weeks without a
   placeholder are the single strongest signal that the cadence is
   aspirational.
3. **Measured-claim check.** Grep every entry for a percentage,
   accuracy, or latency number. For each, is the measurement
   window, dataset, and model version named *in the entry*? If
   not, either add it or change the number to a qualitative
   phrase.
4. **Capability-floor consistency.** Does the capability-floor
   sentence appear verbatim in every entry that touches sending /
   deleting / sharing behavior? Divergence is a bug.
5. **Correction audit.** Are there any entries whose current
   content contradicts prior entries, with no `fix` entry linking
   them? If yes, write the missing `fix` entry; do not edit the
   original silently.
6. **Feed validation.** Validate `/changelog.xml` and `/blog.xml`
   with a W3C Feed Validator or equivalent. Both must parse; feed
   readers' tolerance for minor spec violations has been dropping.
7. **Accessibility pass.** Entries inherit the WCAG floor from
   `exercise-01` and `exercise-02`. Run axe-core on one changelog
   entry page and one blog post page.
8. **Governance-review check.** Every `breaking`, `security`, and
   `model_change: true` entry has a named `reviewed_by:`. Missing
   reviewer signatures are governance failures, not
   formatting failures.
9. **Blog shape discipline.** Pick five recent blog posts. Does
   each fall cleanly into one of the four shapes? Posts that fit
   none belong in a different artifact (docs guide, changelog
   entry, or trash).
10. **Email parity.** Open the most recent changelog email and
    compare word-for-word with the entry page. Any divergence?

A system that passes 1–5 and 8 is defensible to ship. Test 2 is the
one that tends to decay silently over time.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass — a 0
on a starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Changelog template** has required AI-specific fields (`type`, `model_change`, `model_change_details`, `Known limits`) and a `What to do` section on every entry | |
| ★2 | **Cadence** is explicit, held for ≥ 8 consecutive weeks with no gaps, and backed by a weekly "no changes" placeholder when needed | |
| 3 | **Authorship model** names engineer-as-author, designer-as-reviewer, and governance-reviewer for high-stakes entries | |
| ★4 | **Measured-claim rule** — every quantitative claim in every entry names its window, dataset, and model version | |
| ★5 | **Capability-floor sentence** is restated verbatim in every entry that touches sending / deleting / sharing | |
| 6 | **Correction policy** — corrections are new entries linking back, not silent edits; retention is permanent | |
| 7 | **Blog taxonomy** has exactly 4 shapes (or a justified alternative count), with templates; no "miscellaneous" shape | |
| 8 | **Feeds** at `/changelog.xml` and `/blog.xml`, both valid Atom / RSS, both separate | |
| 9 | **Governance review** is documented via `reviewed_by:` for all `breaking`, `security`, and `model_change` entries | |
| 10 | **Email syndication** is a thin wrapper over the entry; no divergence between page and email | |
| ★11 | **Accessibility floor** inherited from `exercise-01` / `exercise-02`; entry pages pass axe-core "serious" severity gate | |
| 12 | **Non-goals** — no thought-leadership posts, no SEO listicles, no anonymous composite-user fictions in pilot reports | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 13–17 revise, ≤ 12 rework.

---

## 5. Common mistakes

1. **Marketing-rewritten changelog.** The engineer writes *"We
   changed the classifier threshold from 0.62 to 0.71."* Marketing
   rewrites it to *"We made Harbor smarter."* Fix: designer reviews
   for voice and honesty; engineering content is not softened past
   recognition.
2. **Missing `Known limits`.** Every entry claims a new capability
   but none name its scope. Fix: `Known limits` is a required
   section, not a footer.
3. **Un-dated accuracy numbers.** "95% accuracy" with no window.
   Fix: "95% accuracy on the 10-founder pilot set, 2026-11-28."
   If the measurement does not exist, use a qualitative phrase or
   omit.
4. **Silent edits.** Entries get rewritten in place when they
   turn out to be wrong. Fix: new `fix` entry, linked back; the
   original stays.
5. **Shipping cadence drift.** The team publishes weekly for a
   quarter, then quarterly for a quarter, then not at all. Fix:
   weekly placeholder entries ("No user-facing changes this
   week") protect the habit.
6. **Email that is prettier than the page.** Marketing creates a
   designed email that reads differently from the entry. Fix: the
   email is the entry, minus navigation chrome.
7. **Blog as content marketing.** The blog becomes listicles and
   thought-leadership posts, drifting from product truth. Fix:
   the four shapes above are a hard constraint; posts that fit
   none do not publish.
8. **Pilot reports without opt-in.** A composite user ("one of
   our founders") speaks a quote nobody said. Fix: no composite
   users; named users with written opt-in or no pilot report.
9. **No `reviewed_by` on model changes.** A model behavior change
   shipped with one author and one reviewer; the entry ships
   with no governance signature. Fix: second reviewer required
   for `model_change: true`.
10. **RSS not validated.** The feed looks fine; a validator shows
    three errors. Modern feed readers drop malformed feeds. Fix:
    validate at ship time, re-validate after any template change.
11. **Capability-floor phrasing drift.** Entries each use a
    slightly different phrasing of "never sends." Fix: the
    sentence is a constant, not a creative-writing exercise.
12. **Newsletter capture on changelog pages.** A reader trying to
    find out what changed is confronted with a modal asking for
    their email. Fix: email opt-in is a static footer link.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. Used above for `MAP 2.3` (scientific integrity of
  claims), `MEASURE 2.3` (performance claims grounded in a named
  dataset and window), `MEASURE 2.6` (users are informed of
  limits), and `MANAGE 2.2` (user-trust mechanisms). Every
  changelog entry that touches model behavior is a surface for
  these functions. <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 / 2.2.
  Changelog and blog pages inherit the full accessibility floor
  from `exercise-01` and `exercise-02`.
  <https://www.w3.org/TR/WCAG21/> · <https://www.w3.org/TR/WCAG22/>

- **Atom Syndication Format (RFC 4287)**. IETF Standards Track
  specification used for the `/changelog.xml` and `/blog.xml`
  feeds above. <https://datatracker.ietf.org/doc/html/rfc4287>

- **RSS 2.0 specification** (RSS Advisory Board). Acceptable
  alternative to Atom; the exercise uses Atom above because its
  date, author, and category semantics are tighter.
  <https://www.rssboard.org/rss-specification>

- **OWASP Machine Learning Security Top 10**. Referenced for
  `security`-type changelog entries: the `What to do` section of
  a security entry is the user-facing half of what OWASP
  cataloguing is for internally.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS**. Referenced for `model_change_details`: changes
  to model behavior that are not documented become reconnaissance
  surface. Honest changelogs reduce, not expand, that surface.
  <https://atlas.mitre.org/>

- **U.S. CAN-SPAM Act** (15 U.S.C. §7701 et seq.); **EU GDPR**
  Article 7(3). Both impose unsubscribe and consent-withdrawal
  obligations on commercial email, including the changelog and
  blog syndication emails described in §2.4.

### Local exercise context (practitioner, not official standard)

- "Changelog shape," "cadence contract," and the four blog
  shapes are founding-stage practitioner conventions. The exercise
  treats them as working tools.
- The *Harbor* scenario, cadence numbers, pilot-set sizes, and
  entry text are hypothetical fixtures continuous with the
  `mod-103` and `mod-106` worked examples. They are not claims
  about a real company.
