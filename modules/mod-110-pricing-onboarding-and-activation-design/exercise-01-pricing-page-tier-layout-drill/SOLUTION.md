# exercise-01: Pricing Page Tier Layout Drill — Reference Solution

> Module: `mod-110-pricing-onboarding-and-activation-design`
> Exercise: Design a founding-stage, three-tier pricing page for an AI product
> where the tier layout, feature matrix, and CTA treatment can be defended on
> both conversion and transparency grounds.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* AI inbox assistant (continuous with `mod-103`,
> `mod-106`) and all plan prices, cohort sizes, and conversion numbers are
> labelled as fixture. Accessibility, model-transparency, and consumer-
> protection anchors are tied to the official sources in
> [References](#6-references).

---

## 1. Solution overview

A founding-stage pricing page has three jobs it cannot outsource:

1. **Let a qualified visitor self-select a tier in under 60 seconds** without
   reading prose. If a prospect has to parse paragraphs, the page is a
   landing-page draft wearing a pricing page's clothes.
2. **Make the model's scope legible.** For an AI product, pricing is the
   first place a prospect asks *what will this actually do, and what is the
   human still on the hook for.* A tier page that hides model behavior behind
   marketing copy wastes the honest surface the prospect already opened.
3. **Pre-commit to an accessible, non-deceptive layout** before scale
   pressure invites dark patterns — hidden CTAs, manipulated comparisons,
   confusingly-labelled defaults. WCAG, FTC guidance on dark patterns, and
   NIST AI RMF MAP 1.1 (intended purpose) all converge on the same discipline
   at founding stage: the honest tier is the small tier.

The deliverable is a single pricing-page layout with four artifacts:

1. **Tier structure decision** — how many tiers, how they are ordered, how
   the "recommended" tier is marked without being coercive.
2. **Feature matrix** — rows are features, columns are tiers; the row
   ordering and the "included / limited / not included" vocabulary are part
   of the design, not an afterthought.
3. **CTA treatment** — which tier owns the primary CTA, how free-tier
   visitors are treated, how the "contact us" tier does not steal the page.
4. **Model-scope disclosure block** — the AI-specific section that names
   what the model does on each tier, what it does not do, and where the
   human control stays.

Non-goals for founding stage:

- A fully localised, currency-switching, VAT-aware page (deferred until
  there are paying customers outside the home currency).
- Annual vs. monthly toggles with persisted selection (nice to have; not
  required for the first version — a single annual-discount label line is
  enough).
- Add-on / marketplace shelving (adds dimensions the small team cannot yet
  defend).

The tier layout is anchored to the identity brief from `mod-106 exercise-01`
(quiet-contrast, calm, specific, candid) and to the colour and contrast
tokens from `mod-106 exercise-04` — this exercise does **not** re-pick
colours; it uses the semantic tokens the brand already committed to.

---

## 2. Implementation — Worked answer (Harbor pricing page)

### 2.1 Input: what the founding team walks in with

Harbor has (fixture) finished its first paid cohort, 24 founder-operators
on hand-priced annual deals. The founding team walks into the pricing-page
exercise with the following inputs:

- One primary persona (seed-stage founder, team size ≤ 20, from
  `mod-103`), already paying between $29 and $99/month in the hand-priced
  cohort.
- A product scope that still intentionally stops at *classify + digest + a
  weekly "what Harbor saw" summary*. No sending on the user's behalf.
- Three model behaviors the prospect must understand before they pay:
  classification, digest, and summary — in that order.
- One known enterprise ask surfaced in the cohort: "can we buy this for the
  whole founding team, with shared visibility into who Harbor saw what for."

That input shapes the tier decision below.

### 2.2 Pass 1 — Tier structure decision

Three tiers is the right count for Harbor's stage. Four tiers invites a
"Pro Plus" confusion that founding-stage prospects will not parse in 60
seconds; two tiers hides the enterprise ask and forces hand-pricing calls
to continue forever.

| Tier | Name | Audience | Price (fixture) | Primary job of this tier |
|---|---|---|---|---|
| 1 | **Starter** | Solo founders trying Harbor against their own inbox | $0 for 14 days, then $19/mo | Prove the activation story is real; lose nothing if the prospect disqualifies themselves |
| 2 | **Founder** | Seed-stage founders paying individually (the paid cohort) | $39/mo billed annually, $49/mo monthly | Capture the self-serve segment at a price the cohort already validated |
| 3 | **Team** | Founding teams of 2–20 who want shared visibility | $99/mo per admin seat + $19/mo per additional seat; billed annually only | Serve the one enterprise ask the cohort surfaced, without opening sales motion |

Ordering is **ascending** left-to-right (Starter → Founder → Team). Research
on choice sets (Hick's law, framed in `mod-103 exercise-02` under Nielsen's
recognition-over-recall heuristic) and on anchoring effects both support
left-to-right ascending: the first tier primes the decision frame, the
middle tier gets the "recommended" treatment, the last tier anchors the
upper bound.

**Recommended-tier treatment.** The middle tier (`Founder`) is marked with a
`Most chosen` label, not `Best value` or `Most popular`. Reasoning:

- `Most chosen` is a **factual** claim grounded in paid-cohort data. If the
  claim stops being true, we remove the label — it has a maintenance
  contract.
- `Best value` is a **judgement** the page cannot earn in a label. It also
  implies the other tiers are worse value for everyone, which is false for
  the Starter cohort testing against their own inbox.
- `Most popular` sounds like social proof but, for a 24-customer cohort, is
  a thin claim; `Most chosen` lets the designer specify "among paid
  customers" if challenged.

**Visual treatment of the recommended tier.** The column gets a 1px border
in `signal/brand` (from `mod-106 exercise-04`), a small `Most chosen` label
above the tier name, and nothing else. We do not inflate the column size,
scale the tier name larger, or pull the column forward with a shadow. Those
pulls read as pressure and read as pressure to screen-reader users as well
— a visually-promoted tier with no programmatic equivalent is an
accessibility anti-pattern (WCAG 2.1 `1.3.1 Info and Relationships`).

### 2.3 Pass 2 — Feature matrix

Row ordering is not alphabetical, not price-order, and not feature-count
order. It is **outcome-ordered**: the rows a Starter visitor needs to
satisfy themselves on come first; the rows the Team visitor needs come
last. A Starter visitor who sees `SAML SSO` in row 1 has already closed the
tab.

Row vocabulary is a closed set of four values: **Included**, **Limited
(details on hover)**, **Not included**, and **Add-on**. "Coming soon,"
"Beta," and "On request" are explicitly banned from the matrix: they move
the burden of verification onto the prospect and are a prime vector for
unclear-expectation complaints the FTC calls out under deceptive design
practices (see [References](#6-references)).

| Row | Starter | Founder | Team |
|---|---|---|---|
| Connect your Gmail inbox | Included | Included | Included (per seat) |
| Classify Investor / Customer / Press mail | Included | Included | Included |
| Daily digest of low-signal mail | Included | Included | Included |
| Classification history and corrections | Limited (last 7 days) | Included | Included |
| Weekly "what Harbor saw" summary | Not included | Included | Included (per seat + team roll-up) |
| Shared Team roster ("who is in our investor list") | Not included | Not included | Included |
| Admin audit log of Harbor's classifications | Not included | Not included | Included |
| Export your classifications as CSV | Not included | Included | Included |
| Priority support (next business day) | Not included | Included | Included |
| Security review packet (SOC 2 roadmap, DPA) | Not included | Add-on | Included |
| Custom retention windows | Not included | Not included | Add-on |

Hover and inline affordances:

- Every `Limited` cell has a short, specific tooltip. Starter row 4 reads
  "Starter keeps the last 7 days of classifications and corrections.
  Founder keeps the full history." Tooltip content must be duplicated as a
  visually-hidden description for assistive tech (WCAG `1.3.1`); a tooltip
  that only exists on hover fails keyboard users.
- The matrix is a `<table>` with `<thead>` tier headers, not a stack of
  divs. Screen readers must be able to announce "Starter, row 5, Not
  included" to make a tier-comparison decision.
- There is **no "learn more" link** inside any cell. If a feature needs a
  page, it does not belong in the matrix at this stage.

### 2.4 Pass 3 — CTA treatment

Each tier has exactly one CTA. The copy is tier-specific and action-first.

| Tier | CTA label | What it does | Secondary link |
|---|---|---|---|
| Starter | **Start 14-day trial** | Launches the activation funnel (see `exercise-02`); no credit card required | — |
| Founder | **Start 14-day trial** | Same entry point; the paid tier is selected at the end of the trial | "Compare plans in detail" (scrolls to the FAQ) |
| Team | **Talk to the founder** | Opens a scheduling link to a Harbor founder (fixture: 20-minute call) | "Download the security packet" |

Design discipline:

- **Primary button style is identical across tiers.** All three CTAs are
  the same pixel height, same colour, same border radius. Visually
  promoting one CTA over the others puts the thumb on the scale for a
  specific tier regardless of whether the prospect's needs match.
- **No pre-selected tier.** The page does not scroll a specific tier into
  view on load or mark one radio as checked by default. Nielsen heuristic
  `#3 User control and freedom` and the FTC's dark-pattern guidance both
  flag pre-selected defaults in commerce flows as a high-risk pattern
  (`Confirmshaming` and `Pre-selection` are enumerated under the FTC's
  2022 staff report; see [References](#6-references)).
- **Free trial does not require a credit card.** Requiring a card for a
  free trial is a dark pattern well above the founding-stage trust
  budget — the ensuing "forgot to cancel" complaints burn weeks the team
  does not have.
- **The Team CTA says "Talk to the founder," not "Contact sales."** This
  is honest (there is no sales team yet), and it sets expectations about
  who answers the call.

### 2.5 Pass 4 — Model-scope disclosure block

This is the AI-specific section that a non-AI pricing page does not need.
It lives below the matrix and above the FAQ.

> **What Harbor does on every tier**
>
> Harbor reads your mail, classifies it into Investor, Customer, or Press,
> and moves everything else into a once-a-day digest. **Harbor never sends
> mail on your behalf.** When Harbor is unsure, it leaves the mail in your
> inbox and labels it "Needs your eyes." When Harbor is wrong, you can
> correct it in one click and Harbor will use the correction on similar
> mail going forward.
>
> **What Harbor does not do:**
>
> - Harbor does not reply for you.
> - Harbor does not attach files, schedule meetings, or take actions
>   outside your inbox.
> - Harbor does not train a shared model on your mail. Your corrections
>   adjust Harbor's behaviour on your mailbox only.
> - Harbor does not read mail stored in other users' inboxes, even on the
>   Team plan. Team visibility is restricted to the mail each user has
>   explicitly shared with Harbor.
>
> *Harbor's data handling is covered in our DPA (available on request on
> Founder, included on Team) and in our security packet.*

This block is required by the brand voice rule from `mod-106 exercise-01`
("Harbor reads and sorts. It never sends.") and maps directly onto the
NIST AI RMF MAP 1.1 affordance of *establishing intended purpose and
specific use*. It is placed above the FAQ because the FAQ is where
prospects who already trust the scope go — the scope block is for the
prospects deciding whether to trust it at all.

### 2.6 Page skeleton (semantic markup sketch)

```
<main id="main" aria-labelledby="pricing-heading">
  <header>
    <h1 id="pricing-heading">Pricing</h1>
    <p>Three plans. Start free. Keep your inbox.</p>
  </header>

  <section aria-labelledby="tiers-heading">
    <h2 id="tiers-heading" class="visually-hidden">Plans</h2>
    <div role="group" aria-label="Pricing tiers">
      <article aria-labelledby="t-starter">
        <h3 id="t-starter">Starter</h3>
        <p class="price">Free for 14 days, then $19/mo</p>
        <p class="audience">Trying Harbor against your own inbox.</p>
        <a class="cta" href="/trial?plan=starter">Start 14-day trial</a>
      </article>

      <article aria-labelledby="t-founder" data-recommended="true">
        <p class="recommended-label" aria-label="Most chosen by paid customers">Most chosen</p>
        <h3 id="t-founder">Founder</h3>
        <p class="price">$39/mo billed annually · $49 monthly</p>
        <p class="audience">For seed-stage founders paying individually.</p>
        <a class="cta" href="/trial?plan=founder">Start 14-day trial</a>
      </article>

      <article aria-labelledby="t-team">
        <h3 id="t-team">Team</h3>
        <p class="price">$99/mo per admin seat + $19/mo per additional seat</p>
        <p class="audience">For founding teams of 2–20.</p>
        <a class="cta" href="/schedule">Talk to the founder</a>
      </article>
    </div>
  </section>

  <section aria-labelledby="features-heading">
    <h2 id="features-heading">What is included</h2>
    <table>
      <thead>
        <tr>
          <th scope="col">Feature</th>
          <th scope="col">Starter</th>
          <th scope="col">Founder</th>
          <th scope="col">Team</th>
        </tr>
      </thead>
      <tbody>
        <!-- rows ordered outcome-first, per §2.3 -->
      </tbody>
    </table>
  </section>

  <section aria-labelledby="model-scope-heading">
    <h2 id="model-scope-heading">What Harbor does on every tier</h2>
    <!-- content from §2.5 -->
  </section>

  <section aria-labelledby="faq-heading">
    <h2 id="faq-heading">Common questions</h2>
    <!-- FAQ accordion -->
  </section>
</main>
```

The skeleton is deliberately boring: real `<table>`, real `<article>` per
tier, real `<h3>` for each tier name, visually-hidden labels used only
where a sighted prospect gets context from adjacency that a screen-reader
user does not. No `<div role="table">`, no custom-rolled focus traps, no
`aria-labelledby` that points at a label that is itself hidden by CSS
default. (See `mod-109 exercise-02` for the ARIA-conversion discipline
this inherits.)

### 2.7 Decision rationale (one page the founding designer hands to the team)

> **Pricing page v0.1 — design rationale**
>
> *This note explains the decisions behind the pricing page the engineering
> team is building this sprint. If you want to change something, change it
> explicitly against one of the rationale lines below; do not quietly
> swap a value.*
>
> **Three tiers, not two, not four.** Two hides the Team ask surfaced in
> the paid cohort; four invites a "Pro Plus" the cohort has not asked for.
>
> **Starter is $0 for 14 days, then $19/mo — no credit card to start.**
> This retires one deception risk (forgotten-trial billing) at a measurable
> cost (fewer trials convert if they haven't entered a card). We prefer
> that cost at this stage.
>
> **Middle tier marked "Most chosen," not "Most popular."** Factual claim
> with a maintenance contract; we remove the label if the claim stops
> being true.
>
> **CTA style identical across tiers.** No colour, size, or shadow
> promotion of one CTA.
>
> **Model-scope block above the FAQ.** Required by the identity brief and
> by NIST AI RMF MAP 1.1. Prospects deciding whether to trust the scope
> are the audience; prospects who already trust it skip this block.
>
> **No annual/monthly toggle yet.** We will add it when billing supports
> both cleanly; until then the annual-discount price lives on the tier
> card.
>
> **Open decisions, dated for review 2026-02-15:** add-on pricing for the
> security packet; whether to split the Team CTA into "Talk to the
> founder" and "Self-serve Team" once self-serve Team billing works.
>
> **Governance notes:** this page is a surface where misread model scope
> becomes refunded revenue. Any copy edit that changes what Harbor is
> described as doing must be reviewed against the model-scope block; any
> layout change that makes one tier more visually prominent than the
> others must be reviewed against the FTC dark-pattern guidance.
>
> *Signed: \[Founding Designer] / \[Founding PM] — 2026-02-01*

---

## 3. Validation steps

A reviewer can validate a founding-stage pricing page in roughly 15 minutes
using this sequence:

1. **60-second read.** Can a qualified prospect pick a tier in 60 seconds
   without reading any paragraph outside the tier cards? If no, the page
   is a landing-page draft.
2. **Dark-pattern sweep.** Walk the FTC enumerated patterns (`Confirmshaming`,
   `Pre-selection`, `Hidden information`, `Manipulated comparison`,
   `Nagging`) against the page. Each flagged item must be resolved or
   justified in the rationale note. ([References](#6-references))
3. **Accessibility pass.**
   - Does the feature matrix render as a real `<table>` with semantic row
     and column headers?
   - Do `Limited` cells have programmatic descriptions, not just hover
     tooltips?
   - Is contrast on CTAs ≥ WCAG 2.1 `1.4.3` 4.5:1 for text and `1.4.11`
     3:1 for non-text UI? (Verify against the tokens from
     `mod-106 exercise-04`.)
   - Is any meaning (e.g. "recommended") conveyed by colour or outline
     alone, or is there a text label too? (`1.4.1 Use of Color`.)
4. **Model-scope presence.** Is there a dedicated block that names what
   the AI does and does not do? If the only mention of the model is in
   row 2 of the feature matrix, the page is doing a non-AI product's job.
5. **CTA parity.** Place a ruler over the three CTA buttons. Same height,
   same width, same colour, same radius? If one is visually larger, the
   page is tilting the choice regardless of visitor need.
6. **Credit card gate on the free trial.** Is a credit card required to
   begin a free trial? If yes, the page has imported a dark pattern.
7. **"Recommended" label has a maintenance contract.** Is there a named
   data condition under which the label will be removed? If it is a vibes
   call, the label becomes permanent regardless of truth.
8. **Rationale note exists.** Is there a one-page note that engineering,
   GTM, and a future contractor can read to understand *why* this layout?
   If not, the page will quietly drift.
9. **Governance hooks.** Does the page or its rationale cite at least one
   WCAG criterion and one AI-governance anchor (NIST AI RMF function)? If
   not, later modules cannot inherit from this one.
10. **Non-goals explicit.** Are localisation, currency switching, and
    add-on marketplace deferred explicitly, or implicitly by absence? The
    rationale note must defer them by name.

A page that passes 1–6 is defensible to ship to a small team; 7–10 catch
the drift the first iteration usually survives.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Three tiers**, ordered ascending, each with exactly one CTA | |
| ★2 | **CTA styling is identical** across tiers — no visual-pressure promotion | |
| ★3 | **Free trial without credit card** OR a defended rationale for requiring one | |
| ★4 | **Model-scope disclosure block** present, listing what the AI does and does not do | |
| ★5 | **Feature matrix is semantic markup** (`<table>` + headers + programmatic descriptions for `Limited`) | |
| 6 | **Recommended-tier label** is factual and has a named condition under which it is removed | |
| 7 | **Feature-matrix row order is outcome-first**, not alphabetical or feature-count | |
| 8 | **Row vocabulary is a closed set** (no "Coming soon" / "Beta" / "On request") | |
| 9 | **Decision rationale note** exists, one page, dated, with open decisions | |
| 10 | **Governance anchor** — at least one WCAG criterion and one NIST AI RMF function cited | |
| 11 | **Dark-pattern sweep** performed against the FTC enumerated list | |
| 12 | **Non-goals explicit** in the rationale (localisation, toggles, add-ons) | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 19–24 pass,
14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Four tiers because "we need Enterprise."** The fourth tier burns the
   60-second read budget for 100% of visitors to serve < 5% of them. Fix:
   collapse "Enterprise" into the Team tier's CTA until self-serve Team
   works.
2. **"Most popular" badge without evidence.** The label becomes decoration
   and loses its signal. Fix: use `Most chosen` with a named condition
   and a maintenance contract, or omit the label.
3. **Visually inflated middle column.** A larger font, drop shadow, or
   "pulled forward" column promotes a tier on grounds no prospect
   consented to. Fix: hold the column widths equal; the recommendation is
   a label, not a size.
4. **Credit card required for free trial.** Framed as a conversion
   optimisation; shows up as refund volume and FTC-letter risk within
   6 months. Fix: remove the card requirement and accept the up-front
   conversion hit.
5. **Feature matrix with "Coming soon" cells.** Unverifiable claims the
   prospect inherits. Fix: closed vocabulary — `Included`, `Limited`,
   `Not included`, `Add-on`. Features not shipping yet do not appear in
   the matrix.
6. **Tooltips without programmatic descriptions.** Hover-only "details"
   fail keyboard and screen-reader users. Fix: every `Limited` cell has
   both an inline affordance and an `aria-describedby` target, or the
   cell's content is complete on its own.
7. **No model-scope block.** The page relies on marketing-site copy for
   trust. Fix: a dedicated block above the FAQ naming what the AI does
   and does not do, with the "never sends" style of hard commitment.
8. **CTA colour used to promote a tier.** The recommended-tier CTA is a
   different colour, which reads as pressure and as a WCAG `1.4.1`
   issue if the colour is the only signal. Fix: identical CTA style;
   promote with a text label if at all.
9. **No rationale note.** The next person to touch the page silently
   drifts a number, label, or row order with no record of what trade the
   original design made. Fix: a dated, one-page rationale shipped
   alongside the page.
10. **Pretending the page is final.** v1 is not the long-term pricing
    page; open decisions should be named. Fix: dated "open decisions"
    section in the rationale.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. The MAP function — especially `MAP 1.1` (establish and
  understand context, intended purpose, and specific use) — anchors the
  model-scope disclosure block in §2.5.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C
  Recommendation, 2018) and 2.2 (W3C Recommendation, 2023). Used above
  for `1.3.1 Info and Relationships` (semantic matrix markup), `1.4.1
  Use of Color` (recommended-tier signalling must not be colour-only),
  `1.4.3 Contrast (Minimum)` and `1.4.11 Non-text Contrast` (CTA and
  focus-indicator contrast floors).
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **U.S. Federal Trade Commission, *Bringing Dark Patterns to Light*
  (FTC Staff Report, September 2022).** Enumerates the manipulation
  patterns referenced in the dark-pattern sweep (§3 validation step 2
  and §5 common mistake #4): disguised ads, comparison manipulation,
  hidden information, pre-selection, confirmshaming, and nagging.
  <https://www.ftc.gov/reports/bringing-dark-patterns-light>

- **OWASP Machine Learning Security Top 10** — community project. A
  pricing page is not a direct ML-security surface, but the "Team plan
  shared visibility" decision in §2.5 ties to data-handling controls that
  inherit input-security concerns from `ML01` (input manipulation) and
  `ML04` (membership inference) and are tracked in the module-level
  risk register, not resolved here.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-
  Intelligence Systems). Pointer only: pricing-page copy that invites
  over-trust in the model ("Harbor handles your inbox for you") amplifies
  the human-factor surface and is called out as a "we are not" line in
  the model-scope block.
  <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Tier structure," "anchoring," "Hick's law," and "dark pattern" are
  working practitioner vocabulary; the exercise treats them as tools,
  not standards.
- The *Harbor* scenario, the 24-customer paid cohort, the plan prices,
  and the team composition are hypothetical fixtures continuous with the
  `mod-103` and `mod-106` worked examples. They are not claims about a
  real company.
