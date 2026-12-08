# exercise-06: Founding-Stage Brand-Scope Defence Note — Reference Solution

> Module: `mod-106-founding-stage-brand-identity`
> Exercise: Write a one- to two-page **scope defence note** that a founding
> designer can hand to a CEO, investor, or board member who asks "why
> don't we have a real brand book yet?" The note defends what is in
> scope for founding-stage brand work — and, more importantly, what has
> been explicitly deferred and under what re-entry conditions.

> Source policy note: this is a **design exercise**. The worked example
> uses the hypothetical *Harbor* brand (see earlier `mod-106` exercises)
> and inherits the identity brief, logo scope, typographic system,
> colour system, and motion signature from exercises 01 through 05. All
> team sizes, timelines, and budget figures are fixture.

---

## 1. Solution overview

Every founding designer at a seed-stage AI company will, at some point in
year one, get asked a variation of this question:

> *"Our competitors have a real brand book. When will we have one? Can we
> hire an agency?"*

The question is usually well-meaning (a founder noticing that brand
touches revenue) and almost always mis-scoped. A full brand system —
multi-page guidelines, illustration libraries, motion kits, voice
guides, brand portals — is an output that mid-stage design teams
produce *because* they have hit the problems a brand book solves (brand
drift across many contributors, regional variation, partner co-branding,
compliance). At founding stage, those problems do not yet exist. The
brand book, as a founding-stage deliverable, is a fossil of the
deliverable that would actually help.

The **scope defence note** is the founding designer's written answer to
the question — and a mechanism for the question to resolve to a
decision instead of a weekly re-litigation. It has six parts:

1. **The question and the context.** State the question honestly and
   name the scenario or stakeholder that prompted it. Written-down
   context makes the note re-usable.
2. **What is in scope now.** The 4–6 artifacts the brand has actually
   produced and committed to — the identity brief, the logo scope, the
   typographic system, the colour system, the motion signature. This
   grounds the "we don't have nothing" argument in evidence.
3. **What is explicitly deferred.** The artifacts commonly expected of
   a "real brand book" that have been consciously not produced,
   paired with a re-entry trigger (same mechanism as `exercise-02`'s
   deferral register).
4. **The reasoning.** Why deferral is the right call at this stage,
   anchored to constraints a non-designer stakeholder respects:
   headcount, cost of re-work, product-level risk (NIST AI RMF
   transparency themes), and accessibility floors that must not be
   traded away.
5. **The re-entry schedule.** When the question will be revisited —
   tied to funding or usage milestones, not to time alone.
6. **Signatures.** The note is co-signed by the founding designer, the
   founding PM (or CEO at this stage), and anyone with a realistic
   budget vote on brand.

The note is written to be read by someone who is *not* a designer. It
assumes the reader has thirty seconds of patience for the question
before wanting a clear recommendation.

---

## 2. Implementation — Worked answer (Harbor brand-scope defence note)

Delivered as a single artifact. The structure below is the deliverable.

> ## Harbor — Founding-Stage Brand-Scope Defence Note v0.1
>
> **To:** Harbor founding team, hiring committee, board advisors
> **From:** Founding designer
> **Date:** 2026-02-02
> **Status:** For sign-off; supersedes any informal "the agency is coming"
> expectations.
>
> ---
>
> ### 2.1 The question
>
> At the January board advisor session, an investor asked why Harbor
> does not have a brand book and offered to introduce an identity
> agency. In the same week, a GTM contractor asked "where's the brand
> system?" when kicking off the marketing site. This note is a single
> written answer to both and is intended to end the recurring form of
> the question for the next two quarters.
>
> ### 2.2 What is in scope now (and why that is enough)
>
> Harbor has shipped five brand artifacts during the founding phase:
>
> 1. **Identity brief** (`mod-106/exercise-01`). One page. Positioning,
>    three voice attributes (calm, specific, candid), three visual
>    tone words (even-weighted, quiet-contrast, deliberate), central
>    metaphor (chief-of-staff), and an AI-specific voice rule for
>    model uncertainty, model error, and model capability framing.
> 2. **Logo scope decision** (`exercise-02`). One wordmark + one
>    lettermark, delivered as SVG + PNG in light and dark. Deferral
>    register signed.
> 3. **Typographic voice system** (`exercise-03`). Inter + JetBrains
>    Mono. A 7-step scale. Weight rules. Accessibility floors anchored
>    to WCAG 2.1 / 2.2.
> 4. **Colour system with contrast audit** (`exercise-04`). ~ 15
>    semantic tokens. Verified against WCAG `1.4.1`, `1.4.3`, and
>    `1.4.11` in both light and dark modes.
> 5. **Motion signature primitive set** (`exercise-05`). Five
>    primitives. Two easings. Four durations. Per-primitive
>    reduced-motion replacements anchored to WCAG `2.3.3` / `2.3.1`
>    and `prefers-reduced-motion`.
>
> Taken together, these artifacts give the team the following
> *operational* capabilities today:
>
> - A non-designer contractor can set a marketing-site headline, pick
>   a weight, and land in the right contrast token without asking the
>   founding designer.
> - An engineer can add a new in-product state (success / warning /
>   error) and know which signal token to use and which motion
>   primitive to attach.
> - A copywriter can draft a product toast and know whether it should
>   be "Moved to digest" or "✓ Successfully moved!" — the first
>   matches the identity brief, the second does not.
>
> Those are the day-to-day outcomes a brand system has to produce. A
> founding-stage brand that produces them is a working brand, not a
> missing brand.
>
> ### 2.3 What is explicitly deferred
>
> The following brand-book artifacts are **not** being produced this
> quarter. For each, there is a re-entry trigger.
>
> | Deferred artifact | Why not now | Re-entry trigger |
> |---|---|---|
> | Multi-page brand guidelines (PDF / web portal) | Nobody uses a multi-page guidelines document at a 9-person team; the one-page briefs are enforced because they are read. | Headcount reaches 25 **or** we have 3+ non-staff contractors contributing to brand surfaces simultaneously. |
> | Full illustration system | Illustration is a growth-stage brand lever; founding-stage illustrations are almost always redone within 12 months, at a 30–60k cost. | Series A funded **or** marketing-site conversion data shows illustration-heavy pages outperform type-only pages by a measurable margin for ≥ 2 months. |
> | Photography direction | We are not currently commissioning photography; using stock photography at founding stage is a brand risk larger than having no imagery. | We have a product surface that requires imagery (press, founder story, customer proof points) and a budget for an original shoot. |
> | Mascot / character | No GTM evidence that a character drives a funnel step. | A funnel experiment demonstrates a mascot moves a specific conversion metric. |
> | Multi-brand architecture (product line, sub-brands) | We have one product. | A second product, acquired brand, or verticalised offering appears on the roadmap. |
> | Co-branding guidelines | We have no partnerships that require co-branded surfaces. | First partnership closes that requires a co-branded surface (customer page, integration tile, event signage). |
> | Internationalisation of voice / brand for non-English markets | Our current cohort is English-only. | We ship a product surface in a second locale. |
> | Agency engagement for identity refresh | A pre-PMF rebrand is a premature optimisation; we risk refreshing an identity we have not yet lived in. | Series A closed **and** ≥ 6 months of brand usage have surfaced concrete, named limitations in the current system. |
>
> This list is the defence. "We don't have a brand book" is true;
> "we do not need a brand book this quarter" is the position.
>
> ### 2.4 The reasoning (what a stakeholder needs to hear)
>
> Four constraints justify the current scope.
>
> **A. Cost of re-work is the dominant cost at founding stage.** An
> identity shipped before the product has retained users, defined its
> market, or settled on its name-recognition story will almost always
> be refreshed at Series A. The hours spent on a comprehensive brand
> book in month 3 are hours that will be thrown away in month 15. The
> system we *have* shipped (identity brief, logo scope, type, colour,
> motion) is the subset most likely to survive — because it is
> grounded in things that change slowly (voice, accessibility floors,
> typographic fundamentals) rather than in things that change fast
> (illustration style, hero imagery, mascots, campaign kits).
>
> **B. Headcount cannot operate a brand book that is bigger than the
> team.** With one founding designer at 0.5 FTE on brand, the ratio
> of "pages of guidelines" to "people who can enforce the
> guidelines" has to stay small. The one-page briefs are the
> enforcement mechanism — longer docs are not read, and unread docs
> actively make consistency worse by giving everyone the illusion
> that someone else is reading them.
>
> **C. Product-level AI-governance risk cannot be traded for brand
> polish.** Harbor's product makes decisions about user-sensitive
> content. Voice, colour, and motion decisions that touch model
> output are governance decisions, not aesthetic ones. The current
> system commits — in writing, in the identity brief — to
> transparency rules aligned with NIST AI RMF `MAP 3.4` and
> `MEASURE 2.9` ("I'm not sure," "I misread this," "Harbor reads and
> sorts. It never sends."). A fast-moving agency rebrand in month 3,
> optimising for aesthetics, risks softening or removing those
> commitments to make the product feel "friendlier" — a trade we are
> not willing to make.
>
> **D. Accessibility is a floor, not a style.** The type, colour, and
> motion systems are explicitly anchored to WCAG 2.1 / 2.2 success
> criteria. A rebrand that trades 4.5:1 body-text contrast for a
> trendy low-contrast look is not a brand decision; it is a
> regression that affects every user with reduced vision. The scope
> defence note protects this floor by making WCAG anchoring a
> non-negotiable property of the system.
>
> ### 2.5 Re-entry schedule
>
> This note is revisited **at the Series A close** or **when any
> re-entry trigger in §2.3 fires**, whichever comes first. A
> calendar-only trigger (e.g., "every six months") is explicitly
> rejected: brand scope changes with product milestones, not with
> time.
>
> Interim check-in: the founding designer gives a one-slide "brand
> system state" update at each quarterly planning session. The slide
> answers three questions:
>
> 1. What brand decisions were made against the system this quarter?
> 2. Where did the system fail — what question came up that it could
>    not answer?
> 3. Which deferral triggers are closer to firing than they were last
>    quarter?
>
> ### 2.6 What this note is not
>
> - **Not** a prohibition on hiring an agency. If a specific, scoped
>   agency engagement (e.g., "design a Series A launch campaign")
>   makes sense at some milestone, the note supports it; the note
>   rejects an *unscoped* "give us a brand book" engagement.
> - **Not** a claim that the current system is finished. It is
>   `v0.1`. Open decisions are listed in each source document.
> - **Not** a response to hypothetical criticism. It is an answer to
>   the specific question raised at the January advisor session.
>
> ### 2.7 Signatures
>
> *This note is adopted by sign-off from the founding designer and
> the founding PM/CEO. It remains the team's position on brand scope
> until formally superseded.*
>
> \[Founding Designer] — 2026-02-02
> \[Founding PM / CEO] — 2026-02-02
> \[Board advisor sponsor] — optional co-sign

---

## 3. Validation steps

A reviewer validates a scope defence note in ~10 minutes:

1. **Question-named test.** Does the note name the specific question /
   scenario that prompted it? Scope defence notes written in the
   abstract are abandoned; concrete prompts give them anchoring.
2. **In-scope evidence.** Does the "in scope" section point to
   artifacts that *actually exist* (identity brief, logo, type,
   colour, motion), with cross-references? If the artifacts are
   described but not produced, the note has no foundation.
3. **Deferral honesty.** For each deferred artifact, is there a
   re-entry trigger stated as a measurable milestone (headcount,
   funding, usage data, partnership), not a date alone? If every
   trigger is "later," the note is procrastination dressed up.
4. **Reasoning depth.** Does the reasoning section cover (a) cost of
   re-work, (b) headcount capacity, (c) product-level AI governance,
   (d) accessibility floor? These four are the stakeholder-legible
   reasons; missing any weakens the note.
5. **AI-governance hook.** Does the note name at least one concrete
   governance rule that the brand system protects (e.g., "Harbor
   reads and sorts. It never sends.")? If not, the note is pure
   aesthetics and is harder to defend to a product-risk reviewer.
6. **Accessibility hook.** Does the note name accessibility as a
   floor that trumps brand aesthetics, with WCAG references? Without
   this, a future "let's make it edgier" request could silently
   regress users.
7. **Re-entry schedule.** Is the schedule anchored to milestones (not
   dates)? Time-only review schedules are usually ignored.
8. **Interim mechanism.** Is there a one-slide / quarterly update
   mechanism? If not, the note becomes stale and the question will
   re-surface.
9. **Tone test.** Could a founder without design background read it in
   under 5 minutes and defend it to an investor? If the note is
   designer-jargon-heavy, it will not survive its first stakeholder
   reading.
10. **Signatures named.** Is the note co-signed by the founding
    designer and a non-designer with budget authority? A note signed
    only by the designer is advisory; it needs a co-signer to be
    operative.

A note that passes 1–4, 7, and 10 is defensible to ship. Test 4 is the
most commonly weak criterion.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but
weak, 2 = present and defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Question and context** are named concretely (who asked, in what forum) | |
| ★2 | **In-scope artifacts** cross-referenced to existing deliverables (`exercise-01` through `exercise-05`) | |
| ★3 | **Deferral register** — each deferred artifact has a measurable re-entry trigger, not just a date | |
| ★4 | **Reasoning** covers cost-of-rework, headcount, AI governance, accessibility | |
| 5 | **AI-governance hook** — at least one concrete rule protected (NIST AI RMF transparency) | |
| 6 | **Accessibility hook** — WCAG floor named as non-negotiable | |
| ★7 | **Re-entry schedule** — milestone-anchored, not time-only | |
| 8 | **Interim mechanism** — quarterly update or equivalent cadence | |
| ★9 | **Non-designer readable** — under 5 minutes, stakeholder-facing language | |
| 10 | **Co-signed** by a non-designer with budget authority | |
| 11 | **"What this note is not"** — explicit limits (e.g., not a ban on scoped agency work) | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Writing the note as a design treatise.** Too long, too jargon-
   heavy, cites type theory and motion principles. Fix: write for the
   CEO, not for the design team.
2. **Defensiveness instead of defence.** The note reads as "stop
   asking me about brand." Fix: the note is pro-scope, not anti-
   question; it names what the team *did* ship and why it is enough
   for now.
3. **All deferrals, no scope.** The note enumerates what was deferred
   and forgets to state what was shipped. Fix: lead with shipped
   artifacts, then defer.
4. **Date-based re-entry triggers.** "Revisit in six months." Fix:
   anchor re-entry to measurable milestones (headcount, Series A,
   usage data).
5. **Missing AI-governance hook.** The note defends aesthetics but
   not the transparency rules the brand system protects. Fix:
   explicitly name the "Harbor reads and sorts. It never sends."-
   class rules as scope-protected.
6. **Missing accessibility hook.** The note is silent on WCAG. Fix: a
   rebrand cannot silently trade accessibility for style; call this
   out as a floor.
7. **No interim mechanism.** The note is adopted and then nothing
   happens until the re-entry trigger fires 12 months later. Fix:
   one-slide quarterly state update keeps the note alive.
8. **Blanket anti-agency framing.** Reads as "no agencies ever." Fix:
   the note rejects *unscoped* agency engagements; a scoped
   engagement (launch campaign, specific illustration set) can still
   be commissioned if it fires a deferral trigger.
9. **Signed by designer only.** Advisory, not operative. Fix: get a
   non-designer co-signer with budget authority.
10. **Pretending the note is final.** Marked "final" or "complete."
    Fix: version it (`v0.1`), list open decisions, schedule the
    review.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. Used as the anchor for transparency rules the brand
  system protects (`MAP 1.1` intended purpose, `MAP 3.4` / `MEASURE
  2.9` traceable and explainable output). A premature rebrand that
  softens the product's honesty about model capability regresses on
  this framework. <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 and 2.2.
  Used as the non-negotiable floor the brand system cannot trade
  away — specifically `1.4.1` (use of colour), `1.4.3` (contrast),
  `1.4.11` (non-text contrast), `1.4.12` (text spacing), `2.3.1`
  and `2.3.3` (motion). <https://www.w3.org/TR/WCAG21/> and
  <https://www.w3.org/TR/WCAG22/>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — not
  directly referenced in the defence note, but relevant when the
  deferred-artifact register is reopened and a new surface (illustration
  that implies agency / autonomy, mascot that implies capability) could
  increase automation-bias risk. Logged here as pointers for cross-
  module continuity. <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Scope defence note," "deferral register," and "re-entry trigger"
  are founding-stage design-leadership vocabulary used throughout
  this curriculum (see `mod-101 exercise-01` role scope / deferral
  contract). They are working tools, not standards.
- The *Harbor* scenario, timelines, budget framing, and investor-
  question prompt are hypothetical fixtures continuous with the
  `mod-103` and `mod-106` worked examples. They are not claims about
  a real company, a real investor, or a real agency.
