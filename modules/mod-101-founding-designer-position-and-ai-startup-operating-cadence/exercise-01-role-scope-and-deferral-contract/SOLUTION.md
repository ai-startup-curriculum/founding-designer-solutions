# Exercise 01 — Role Scope and Deferral Contract — Reference Solution

> Source policy note: this is a **design exercise**. The worked example below is illustrative
> local exercise context, not a factual claim about any specific company. Governance
> language that cites AI-risk functions is anchored to the official sources in
> [References](#6-references).

## 1. Solution overview

The founding designer at an AI startup is the only design-dedicated person on the team,
so the role will be asked to absorb every ambiguous surface: product UX, research,
brand, marketing site, pricing pages, internal tooling, hiring content, design ops,
accessibility, safety UX, and "someone needs to own this thing." Without an explicit
written scope, this role expands until the designer is a diluted generalist with no
compounding leverage on any one surface.

A **role scope + deferral contract** is a short, signed artifact that does two things:

1. **Scope**: enumerates which surfaces/decisions the founding designer *owns*,
   which they *consult on*, and which they *do not touch* this quarter.
2. **Deferral contract**: names, for every "do not touch" surface, the explicit
   fallback owner, the trigger that would re-open the question, and the review date.

The contract is co-signed by the founding designer and the CEO/founding PM, then
lives in the team wiki next to the quarterly OKRs. The point is not to be rigid —
it is to force every "can you also…" conversation to go through an explicit
*re-negotiation*, so creep is visible instead of silent.

## 2. Worked answer / Implementation

### 2.1 Context (illustrative, treat as fixture)

- **Company**: 9-person seed-stage AI startup building an agentic coding assistant.
  Note: no specific company — fixture only; do not treat as fact.
- **Team**: 2 founders (CEO/CTO), 3 engineers, 1 founding designer, 1 founding PM,
  2 GTM.
- **Current quarter goal**: ship v1 of the product surface + a pricing/signup page
  that supports a design-partner → self-serve transition.
- **Known pressure points**: pitch deck visuals, recruiting landing page, Notion
  design, event booth graphics, internal admin tool UI.

### 2.2 Scope table

| Area | Owner mode | Rationale |
|---|---|---|
| Core product UX (agent chat, review, run surfaces) | **Own** | Primary leverage; directly drives activation and retention. |
| Agent-safety UX (tool-call approvals, undo, scope prompts) | **Own** | Directly tied to product risk; see NIST AI RMF `MANAGE` function on risk treatment in [References](#6-references). |
| User research / weekly 5-user sessions | **Own** | Only person on the team who can keep the discovery loop alive. |
| Design system tokens + Figma library | **Own** (minimal) | Just enough system to keep product velocity up; not a polished public system. |
| Marketing site above the fold + pricing page | **Own** | Converts pipeline; too high-leverage to delegate this quarter. |
| Brand identity (logo, wordmark, color) | **Consult** | Freelancer executes; founding designer approves. |
| Pitch deck visuals | **Consult** | CEO owns narrative; designer provides a 1-hour polish pass per revision. |
| Recruiting landing page | **Consult** | GTM writes copy; designer reviews layout only. |
| Event / booth graphics | **Defer** | Vendor template; re-open if we exhibit > 1 event/quarter. |
| Internal admin tool UI | **Defer** | Engineering uses an untokenized component library; re-open when > 3 non-eng roles use it daily. |
| Notion / internal doc design | **Defer** | Not a user-facing surface; default template is fine. |
| Swag, stickers, office decor | **Defer** | Out of scope all quarter. |

### 2.3 Deferral contract (illustrative wording)

> For every area marked **Defer** above, the founding designer is explicitly *not*
> on the hook this quarter. The fallback owner listed below is the person who
> will ship the surface using the stated default. If the trigger condition fires,
> the item re-opens for 15 minutes of synchronous re-scoping with the CEO; the
> outcome is written back into this document, dated, and signed.

| Deferred area | Fallback owner | Default tool / template | Re-open trigger | Next review |
|---|---|---|---|---|
| Event / booth graphics | GTM lead | Vendor template kit | > 1 event booked in a quarter | End of Q |
| Internal admin tool UI | CTO | Shadcn/ui unstyled components | > 3 non-eng daily users OR a security review flags the UI | End of Q |
| Notion / internal doc design | Chief of Staff (if hired) / CEO | Notion default theme | A deck or doc is shared with investors > weekly | End of Q |
| Swag, stickers | GTM lead | Vendor's house style | N/A — fully deferred | End of Q |

### 2.4 Decision rationale

Three principles drive the split:

1. **Protect the compounding surfaces.** Product UX and safety UX compound: every
   week they get better and users feel it. Swag does not compound. When forced
   to choose, defer the one-off.
2. **Make the deferral *contractual*, not vibes-based.** "I'll get to it later"
   fails. "GTM owns this with template X until trigger Y fires" survives.
3. **Trigger conditions are observable, not aspirational.** "If it feels
   important" is unusable. "If a security review flags the UI" is a concrete
   signal a non-designer can detect.

### 2.5 Re-negotiation protocol

- Any request that falls in a **Defer** cell is answered with a link to this
  document, not a yes/no.
- To flip a cell, the requester opens a 15-minute re-scope with the CEO and
  founding designer. One of three outcomes gets written back and dated:
  (a) stays deferred; (b) moves to **Consult** with a named fallback executor;
  (c) moves to **Own** and an equal-cost item is demoted to **Defer**.
- Zero-sum rule: if something moves *up* to Own, something else must move *down*.

## 3. Validation steps

A completed scope + deferral contract should survive these checks:

1. **Dry-run three real intercepts.** Have a founder ask the designer for:
   (a) "Can you do the pitch deck for Thursday?" (b) "Can you redesign the
   internal admin page?" (c) "We need a signup page by next Friday." The
   designer should answer each in ≤ 30 seconds using only the contract.
2. **Fallback owner acceptance.** Every fallback owner named in the deferral
   table has read the row with their name on it and verbally accepted. If they
   haven't, the row is fiction.
3. **Zero-sum check.** The total number of **Own** cells is ≤ the number of
   full design-weeks in the quarter. If you have 12 weeks and 14 **Own**
   surfaces, the contract is lying to you.
4. **Trigger clarity.** Read each trigger out loud to a non-designer. They
   must be able to detect it from observable events (a booking, a count, a
   review outcome), not from feelings.
5. **Signed and dated.** CEO and founding designer signatures, with a date,
   and a quarter boundary set for review.

## 4. Rubric / review checklist

| Dimension | Weight | Pass bar |
|---|---|---|
| Scope coverage | 20% | ≥ 10 distinct surfaces categorised; no obvious surface missing (product, safety UX, research, marketing site, pricing, internal, brand). |
| Own/Consult/Defer discipline | 20% | **Own** count is realistic for one person-quarter; every **Defer** has a fallback owner. |
| Deferral contract completeness | 20% | Every deferred row names fallback owner, default template/tool, trigger, review date. |
| Trigger observability | 15% | Triggers are externally detectable, not internal feelings. |
| Re-negotiation protocol | 10% | Explicit zero-sum rule or equivalent mechanism documented. |
| Alignment to quarter goal | 10% | **Own** surfaces visibly tie to the stated quarter goal. |
| Co-signed artifact | 5% | Signed by founding designer + CEO (or PM), dated, filed. |

**Scoring**: 85%+ = ship-ready; 70–84% = revise once; < 70% = rebuild.

## 5. Common mistakes

- **Owning everything "just for Q1."** The role never recovers; every surface
  gets 10% of the attention it needed.
- **Deferring without a fallback owner.** Nobody picks it up, and two weeks
  later it lands on the designer anyway at double the urgency.
- **Vibes-based triggers.** "If it starts to matter" is not a trigger. It is a
  guarantee the deferral will fail silently.
- **No zero-sum rule.** New **Own** items get added; nothing gets removed.
  This is the single most common failure mode.
- **Treating the contract as advisory.** If the CEO can override it in a
  Slack DM without opening the 15-minute re-scope, it is not a contract.
- **Forgetting safety UX.** Agentic products have user-facing risk surfaces
  (tool-call approvals, scope prompts, undo). These should be **Own**,
  consistent with the NIST AI RMF `MANAGE` function on applied risk treatment
  — see [References](#6-references).
- **Writing it once and never reviewing.** No quarterly re-sign → the
  contract becomes stale fiction by week 6.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — the `GOVERN` and `MANAGE`
  functions motivate why user-facing AI-risk surfaces (e.g., agent tool-call
  approvals) belong in the designer's **Own** column rather than being
  deferred. <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — context for why ML-specific user
  surfaces (model output, data inputs, feedback loops) need explicit design
  ownership rather than being treated as generic UI.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — adversary tactics against ML systems; used here only to
  motivate that *user-facing* safety affordances (approval, undo, scope) are
  part of the attack-surface conversation and therefore design-owned.
  <https://atlas.mitre.org/>

> Note: the specific scope/defer split above is a template informed by
> general founding-designer practice; verify against the paired learning file
> before treating specific percentages or counts as prescriptive.
