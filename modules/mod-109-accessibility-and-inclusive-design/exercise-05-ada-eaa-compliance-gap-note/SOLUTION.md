# exercise-05: ADA / EAA Compliance Gap Note — Reference Solution

> Module: `mod-109-accessibility-and-inclusive-design`
> Exercise: Produce the one-page compliance gap note the founding team can
> hand to legal, sales, and the board — naming which accessibility
> standards apply to the product today, where the current build stands
> against them, which gaps are legal risks vs. product risks, and what
> the mitigation plan is before the thresholds that trigger
> enforcement.

> Source policy note: this is a **design / policy exercise**, not legal
> advice. The gap note is a *working artefact* that aligns the team on
> what they are committing to. A real pre-launch or pre-sale review
> must be read by qualified counsel; this note is the input to that
> review, not a substitute for it. All standards cited are the real,
> published standards (ADA Title III, Section 508 Refresh, European
> Accessibility Act, EN 301 549, WCAG 2.2) — see [References](#6-references).
> The *Harbor* facts and timelines are hypothetical fixtures.

---

## 1. Solution overview

At founding stage, an accessibility *compliance* conversation gets
confused with an accessibility *quality* conversation. They are
related but distinct:

- **Quality**: Can disabled users complete the journey? Measured by
  the audits, scans, and walkthroughs of `exercises 01–04`.
- **Compliance**: Do we meet the specific legal or contractual
  thresholds that apply to this product, in the markets where we
  sell, for the customers we sell to?

A compliance gap note answers the second question in writing. It is
the artefact that:

- Tells **legal** which standards actually apply, so they can plan
  the pre-launch review.
- Tells **sales** which accessibility statements they may make, which
  they may not, and which procurement questionnaires (VPAT/ACR, EN
  301 549 declaration) they can answer today.
- Tells **the board** what the exposure is if the team ships without
  closing specific gaps.
- Tells **engineering and design** which WCAG criteria must be at AA
  or higher before each milestone, with dates.

**Deliverable structure (one page, plus annexes):**

1. **Scope** — product surfaces, markets, customer types.
2. **Applicable regimes** — which laws / standards apply today, which
   are on the near horizon, which are out of scope.
3. **Current posture** — what has been done (audit, scans, walk) with
   references.
4. **Gap table** — per regime, the gaps and their severity.
5. **Mitigation plan** — what we fix before which date, triggered by
   which business event.
6. **Open questions for counsel** — the things the founding team
   cannot resolve without a lawyer.

**Important caveat:** this note is not an opinion about whether your
product is legally compliant. It is an input to that opinion. The
line "qualified counsel must review before any customer or
regulatory claim is made" belongs on every version of the note.

---

## 2. Implementation — Worked gap note (Harbor)

### 2.1 Scope

**Product surface in scope:**
- Marketing site (`harbor.com`, public).
- Web application (`app.harbor.com`, authenticated).
- iOS native app (planned Q1).
- Android native app (planned Q2).
- Inbound email receipts / out-of-product email flows.

**Markets in scope:**
- United States (sales today).
- Canada (small inbound, no active outbound sales).
- European Union (planned Q1 — triggered by the first EU customer, or
  28 June 2025 for any product offered to EU consumers under the EAA
  effective date, whichever comes first).
- United Kingdom (planned Q2).

**Customer types in scope:**
- Private-sector seed-stage founders (current customer base).
- Enterprise mid-market (planned Q3; requires VPAT/ACR).
- Public-sector pilots (not planned FY; triggers Section 508
  procurement scrutiny if entered).

### 2.2 Applicable regimes

| Regime | Who it covers | Requirement | Applies today? |
|---|---|---|---|
| **Americans with Disabilities Act (ADA) Title III** | "Places of public accommodation" — settled case law has extended this to many consumer-facing websites and apps serving US users | No codified technical standard; courts routinely use **WCAG 2.0 / 2.1 AA** as the de facto benchmark in enforcement actions and settlements | **Yes** — the product is sold to US users via `harbor.com` |
| **Section 508 Refresh (29 U.S.C. § 794d; 36 CFR Part 1194)** | US federal agencies, and contractors / vendors selling to them. Technical standard is **WCAG 2.0 AA** incorporated by reference, plus the 508 functional performance criteria | WCAG 2.0 AA plus hardware / software criteria in Chapters 4–6 of the Revised 508 Standards | **Not yet** — only applies if Harbor sells to US federal agencies |
| **European Accessibility Act (EAA) — Directive (EU) 2019/882** | Private-sector products and services placed on the EU market, including "e-commerce services" and "consumer banking." Many B2B SaaS products fall under *e-commerce services* when sold to EU consumers directly | Transposed into member-state law; harmonised technical standard **EN 301 549** (which incorporates WCAG 2.1 AA at the time of writing) | **Near horizon** — EAA enforcement began **28 June 2025**; applies when Harbor offers the service to EU consumers. First EU customer triggers active diligence |
| **EN 301 549 v3.2.1** | European harmonised accessibility standard; referenced by EAA, Web Accessibility Directive (public-sector), many EU procurement processes | ICT products: WCAG 2.1 AA for web (clause 9) and mobile (clause 11) + ICT-specific criteria (hardware, documentation, support services) | **Required for EAA scope** |
| **EU Web Accessibility Directive (Directive (EU) 2016/2102)** | **Public-sector** bodies (not private SaaS directly) | WCAG 2.1 AA via EN 301 549 | **Not in scope** unless Harbor sells to EU public-sector bodies |
| **UK Equality Act 2010 + Public Sector Bodies Accessibility Regulations 2018** | UK public-sector and private goods/services | Equivalent to WCAG 2.1 AA in enforcement practice for public sector; Equality Act framework for private sector | **Near horizon** — triggered by UK market entry |
| **Accessible Canada Act (ACA)** | Federally regulated entities in Canada | Standards being developed via Accessibility Standards Canada; WCAG 2.1 AA is a widely-used reference | **Low — not a federally regulated entity** |

**Standards Harbor is targeting as its working floor:** **WCAG 2.2
Level AA**, which is a superset of WCAG 2.1 AA. The EN 301 549 version
currently cited in the Official Journal of the EU is v3.2.1, which
incorporates WCAG 2.1 AA; ETSI published EN 301 549 v4.1.1 on 2
September 2026 which aligns to WCAG 2.2 AA, with citation in the
Official Journal expected to follow (see
<https://www.etsi.org/deliver/etsi_en/301500_301599/301549/>).
Section 508 Refresh still incorporates WCAG 2.0 AA by reference.
Meeting 2.2 AA puts the product ahead of the standards legally
incorporated today and aligns with the next EN 301 549 citation.

### 2.3 Current posture

Reference artefacts (stored in `audit/<date>/` tree):

- `exercise-01` — WCAG 2.2 AA journey audit: 6 FAIL, 4 AT RISK.
- `exercise-03` — WAVE + axe-core scan triage: 11 canonical findings
  (4 S1 blockers, 4 S2 serious).
- `exercise-04` — Manual screen-reader walkthrough: 4 findings (3 S2
  serious).
- `mod-106 exercise-04` — Colour-contrast audit: tokens meet AA
  (verified).

Deduplicated: ~ 14 open findings, of which 6 are S1/S2 blockers
against WCAG 2.2 AA.

### 2.4 Gap table

Format: one row per regime × severity bucket. "Risk level" is
**Business Risk** (product usability + reputational), **Contract
Risk** (procurement blockers, SaaS clauses), **Regulatory Risk**
(enforcement action, fines).

| Regime | Open gaps | Risk level | Time pressure |
|---|---|---|---|
| **ADA Title III** (US) | 6 S1/S2 WCAG 2.2 AA failures (F-01…F-06 per `exercise-01`). ADA case law typically targets 2.0/2.1 AA; any S1/S2 fail is exposure. | **Regulatory + Reputational** | **High** — product is live in US today |
| **Section 508 Refresh** | Not in scope today; VPAT / ACR template not produced; no 508 functional-performance-criteria coverage review | **Contract** — blocks US federal sales | Low unless federal pipeline opens |
| **EAA / EN 301 549** | WCAG 2.1 AA gaps same as above (6 blockers). No EN 301 549 clause-by-clause coverage. No accessibility statement published. Mobile (clause 11) not yet audited (apps in planning). | **Regulatory + Contract** | **Medium-High** — triggered by first EU customer or active EU go-to-market |
| **UK Equality Act** | Equivalent to ADA for private sector; WCAG 2.1 AA de facto target | **Regulatory + Reputational** | Medium — triggered by UK market entry |
| **ACA** | Not in scope | — | — |

**Specific blocker gaps (per `exercise-01` and `exercise-04`):**

- F-01 keyboard operability (`2.1.1`) — WCAG 2.0 AA. Exposure under
  ADA Title III and EAA.
- F-02 programmatic association (`1.3.1`) — same.
- F-03 colour as only signal (`1.4.1`) — same.
- F-04 status messages not announced (`4.1.3`) — WCAG 2.1 AA; EAA.
- F-05 drag-only interaction (`2.5.7`) — WCAG 2.2 AA; not yet
  incorporated by EN 301 549, but ADA case law has not yet settled on
  2.2 either — treat as approaching-standard.
- F-06 focus obscured (`2.4.11`) — WCAG 2.2 AA; same posture as F-05.

### 2.5 Mitigation plan

Dated by business trigger, not by calendar quarter — each item ships
*before* its triggering event.

| Milestone | Deliverables | Trigger date |
|---|---|---|
| **M1 — US-launch floor** | Close F-01, F-02, F-03, F-04. Re-run `exercise-01` audit; publish an internal accessibility statement. | Before next US paid launch milestone |
| **M2 — EAA readiness** | Close F-05, F-06. Produce accessibility statement conforming to EAA / EN 301 549 clauses. Publish `accessibility.html` with contact for complaints. | Before first EU customer or by 2025-06-28, whichever earlier |
| **M3 — VPAT 2.5 / ACR** | Author VPAT 2.5 using the ITI template (Section 508, WCAG 2.2, EN 301 549 variants). Qualified-counsel review. | Before first enterprise procurement questionnaire |
| **M4 — Mobile (EN 301 549 clause 11)** | Audit iOS and Android apps against clause 11; close blockers. | Before iOS/Android GA |
| **M5 — Ongoing** | Regression suite in CI (`exercise-03`); quarterly re-walk (`exercise-04`); annual full re-audit. | Rolling |

**Trigger-driven rationale:** we commit to a date only when a business
event forces the hand. This prevents the common pattern of
"compliance deferred forever because there is no trigger."

### 2.6 Open questions for counsel

The gap note is explicitly **not** a legal opinion. Items that require
qualified counsel:

1. Is the product an "e-commerce service" under EAA (in which case
   consumer-direct scope applies) or a B2B SaaS tool (in which case
   the commercial exclusion may apply)? This decides EAA applicability.
2. Does the UK Equality Act expose a product sold from the US via
   a UK website — and if yes, from what point of sale?
3. What is the exposure of a published VPAT that is subsequently
   invalidated by a shipped regression? (Standard contract-law
   question: misrepresentation vs. warranty.)
4. Can the team state "WCAG 2.2 AA conformant with known exceptions"
   while F-05 and F-06 remain open, or is the proper language
   "partially conformant" per the W3C conformance claim framework?
5. Are AI-specific disclosures (model uncertainty, "Harbor reads and
   sorts. It never sends.") part of the accessibility statement or
   part of the privacy / AI governance statement?

### 2.7 The one-pager

> **Harbor — Accessibility Compliance Gap Note v0.1**
>
> *Working document for the founding team, legal, sales, and the
> board. Not legal advice. Qualified counsel must review before any
> customer or regulatory statement is made.*
>
> **Working floor:** WCAG 2.2 AA (superset of WCAG 2.1 AA, which is
> what EN 301 549 and Section 508 Refresh incorporate).
>
> **In scope today:** ADA Title III (US). **Near horizon:** EAA /
> EN 301 549 (EU; enforcement began 2025-06-28). **On trigger:**
> Section 508 (federal sales), UK Equality Act (UK entry), VPAT/ACR
> (enterprise procurement).
>
> **Open against the floor:** 6 S1/S2 blockers (F-01…F-06 per
> `exercise-01`), 11 scanner-triaged items (`exercise-03`), 4
> screen-reader findings (`exercise-04`). Deduplicated to ~ 14 open
> items; 6 of which must close for US-launch floor.
>
> **Plan:** M1 US-floor (close F-01…F-04) → M2 EAA readiness (close
> F-05, F-06; publish statement) → M3 VPAT → M4 mobile → M5 ongoing.
>
> **Open to counsel:** EAA e-commerce-service classification; UK
> exposure; VPAT drift; conformance-claim language while gaps remain;
> AI disclosure placement.
>
> **Re-review trigger:** any of (a) EU customer signed, (b)
> enterprise procurement questionnaire received, (c) federal
> pipeline opened, (d) WCAG 2.2 incorporated by EN 301 549.
>
> *Signed: \[Founding Designer] / \[Head of Product] — 2026-01-26*

---

## 3. Validation steps

A reviewer validates the gap note in ~20 minutes:

1. **Scope explicit.** Does the note name surfaces (web, app),
   markets, and customer types? If scope is implicit, the applicable
   regime list is unreliable.
2. **Applicable regimes correctly identified.** US → ADA Title III +
   Section 508 (on trigger). EU → EAA / EN 301 549. Public-sector → WAD /
   PSBAR. Missing any regime in-scope means the plan is wrong.
3. **Standards cited at correct version.** EN 301 549 → WCAG 2.1 AA
   currently. Section 508 Refresh → WCAG 2.0 AA. ADA → de facto
   WCAG 2.0 / 2.1 AA via case law. If the note claims "ADA requires
   WCAG 2.2," it is inaccurate.
4. **"Not legal advice" caveat present** and the role of counsel
   named in open questions.
5. **Posture traceable** to the concrete artefacts from `exercise-01`,
   `-03`, `-04`. "We are 92% compliant" with no evidence → reject.
6. **Gaps mapped to specific findings** with WCAG criterion IDs.
7. **Mitigation plan trigger-driven,** not calendar-driven, with a
   named business event per milestone.
8. **Accessibility statement planned** before EAA or EU customer
   trigger.
9. **VPAT/ACR path** named for enterprise procurement scenarios.
10. **Re-review trigger** list present and specific.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Scope** names surfaces, markets, customer types | |
| ★2 | **Applicable regimes** lists ADA, Section 508, EAA / EN 301 549, UK, ACA with in/out-of-scope rationale | |
| ★3 | **WCAG version floor** stated (2.2 AA target, 2.1 AA minimum via EN 301 549 / case law) | |
| ★4 | **"Not legal advice"** caveat and open questions for counsel | |
| ★5 | **Posture** references concrete audit / scan / walk artefacts | |
| ★6 | **Gap table** maps each gap to a WCAG criterion and a regime | |
| ★7 | **Mitigation plan** trigger-driven with named business events | |
| 8 | **Accessibility statement** planned (and templated) before EAA / EU customer | |
| 9 | **VPAT/ACR** path identified for enterprise procurement | |
| 10 | **Mobile (clause 11)** called out even when apps are not yet launched | |
| 11 | **Re-review triggers** list present and specific | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise:
18–22 pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Writing a legal opinion.** The gap note becomes "we are ADA
   compliant" without counsel involvement. Fix: label the note
   explicitly as a working input, and reserve compliance claims for
   qualified counsel.
2. **"ADA requires WCAG 2.2 AA."** ADA Title III does not codify a
   technical standard; courts commonly use WCAG 2.0 / 2.1 AA as the
   benchmark, and WCAG 2.2 has not been uniformly adopted in
   settlements as of this writing. Fix: say "WCAG 2.0/2.1 AA is the
   de facto benchmark in ADA enforcement; we target 2.2 AA."
3. **Conflating EAA with EU Web Accessibility Directive.** The WAD
   covers public-sector bodies; the EAA covers private-sector
   products and services. A B2C SaaS vendor cares about the EAA, not
   the WAD. Fix: name them separately and draw the line.
4. **Missing Section 508 until the first federal RFP arrives.** A
   VPAT is not a weekend task. Fix: list Section 508 as "on trigger"
   with lead time called out.
5. **Treating VPATs as permanent.** A VPAT is a statement at a point
   in time. Regressions invalidate it. Fix: re-generate the VPAT
   after each release that touches the component inventory.
6. **Forgetting non-web surfaces.** iOS, Android, PDF, email all have
   accessibility floors. EN 301 549 clauses 10 and 11 cover documents
   and software respectively. Fix: name mobile and PDF explicitly in
   scope.
7. **Treating "accessibility statement" as marketing copy.** The
   statement is a required EAA artefact with specific content
   (conformance level, non-conformant items with justification,
   contact for complaints). Fix: template per EAA requirements, not
   PR voice.
8. **No open questions for counsel.** The team pretends to know the
   legal answers. Fix: list what you cannot answer and route them.
9. **Calendar-driven plan.** "We will be compliant by Q3" with no
   event trigger. Compliance deadlines slip without triggers. Fix:
   tie each milestone to a business event.
10. **No AI-specific disclosure.** AI-specific features (model
    uncertainty, consent, automated decisioning) interact with
    accessibility *and* privacy/AI-governance regimes. Fix: name the
    interaction and route the disclosure to the correct document.

---

## 6. References

### Official laws, standards, and frameworks

- **Americans with Disabilities Act (ADA), 42 U.S.C. §§ 12101 et
  seq.** — <https://www.ada.gov/>. Title III covers public
  accommodations. No codified technical standard for digital
  accessibility; WCAG 2.0 / 2.1 AA is the de facto benchmark in
  enforcement.

- **US DOJ ADA.gov guidance on web accessibility** — most recent
  guidance (2022 "Guidance on Web Accessibility and the ADA") and
  2024 Title II rulemaking.
  <https://www.ada.gov/resources/web-guidance/> and
  <https://www.ada.gov/law-and-regs/regulations/title-ii-2010-regulations/>

- **Section 508 of the Rehabilitation Act, 29 U.S.C. § 794d** and the
  **Revised Section 508 Standards (36 CFR Part 1194)** incorporating
  WCAG 2.0 AA. <https://www.section508.gov/> and
  <https://www.access-board.gov/ict/>

- **European Accessibility Act — Directive (EU) 2019/882** —
  <https://eur-lex.europa.eu/eli/dir/2019/882/oj>. Enforcement date
  28 June 2025. Covers specified private-sector products and
  services.

- **EU Web Accessibility Directive — Directive (EU) 2016/2102** —
  <https://eur-lex.europa.eu/eli/dir/2016/2102/oj>. Public-sector
  only.

- **EN 301 549 v3.2.1** — European harmonised accessibility standard
  for ICT. <https://www.etsi.org/standards#page=1&search=301%20549>
  (download from the ETSI public page). Clause 9 (web), clause 10
  (documents), clause 11 (software).

- **W3C WCAG 2.2** — W3C Recommendation 5 October 2023. The
  conformance claim framework (`Conformance Claims`) is the correct
  template for "partial conformance" statements.
  <https://www.w3.org/TR/WCAG22/> and
  <https://www.w3.org/TR/WCAG22/#conformance-claims-optional>

- **W3C WCAG 2.1** — W3C Recommendation 5 June 2018 (updated 2023).
  <https://www.w3.org/TR/WCAG21/>

- **VPAT / Accessibility Conformance Report (ACR) — ITI template** —
  current version 2.5. <https://www.itic.org/policy/accessibility/vpat>

- **UK Equality Act 2010** and **PSBAR 2018** —
  <https://www.legislation.gov.uk/ukpga/2010/15/contents> and
  <https://www.legislation.gov.uk/uksi/2018/952/contents/made>.

- **Accessible Canada Act** — <https://laws-lois.justice.gc.ca/eng/acts/A-0.6/>.

- **NIST AI Risk Management Framework (AI RMF 1.0)** — AI governance
  framework; the gap note's "AI-specific disclosure" open question
  routes through the framework's `GOVERN 1.4` and `MAP 1.1`
  guidance. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** —
  cross-module pointers; not accessibility-regime sources.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Local exercise context

- "Gap note," "regime table," "trigger-driven milestone" are
  practitioner conventions used here as working tools.
- The *Harbor* business triggers, customer types, and timeline are
  hypothetical fixtures continuous with `mod-103`, `mod-106`.
- Any claim about specific enforcement outcomes, settlement counts,
  or current EN 301 549 WCAG version should be re-verified against
  the primary source (ETSI, EUR-Lex, DOJ) before external use.
