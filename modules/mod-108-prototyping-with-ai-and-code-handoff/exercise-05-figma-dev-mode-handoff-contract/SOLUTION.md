# exercise-05: Figma Dev Mode Handoff Contract — Reference Solution

> Module: `mod-108-prototyping-with-ai-and-code-handoff`
> Exercise: Author the handoff contract that governs how design files
> move from Figma into production code via Figma's Dev Mode, scoped to
> a founding-stage team.

> Source policy note: Figma Dev Mode is a practitioner surface whose
> capabilities are drawn from Figma's public documentation (see
> [References](#6-references)). Standards (W3C Design Tokens, WCAG,
> NIST AI RMF) are cited to their official sources. Harbor content is
> hypothetical fixture.

---

## 1. Solution overview

Every design-to-code handoff has an implicit contract. In a scrappy
team the contract is "I asked Priya." That works for a week, then it
breaks: a new engineer joins, a contractor takes a task, the founding
designer is on PTO, and the surface ships with a detail nobody was
asked to approve.

A **handoff contract** is the smallest written agreement that keeps
the design → code path honest without turning into guidelines
overhead. For a founding team, it has to fit on one page and answer
six questions:

1. **What is the source of truth?** For each design concept (token,
   component, flow, copy, motion) — where does the final value live?
2. **How is a handoff triggered?** What has to be true for a surface
   to be "ready for code"?
3. **What does Dev Mode expose, and what does it not?** The contract
   must distinguish between what Dev Mode shows and what it cannot
   infer — especially for AI products.
4. **Who owns each decision in a dispute?** Token values, component
   names, copy, motion.
5. **What is the review loop after ship?** The handoff does not end
   at merge.
6. **What escalation path handles the "AI surface" exceptions?**
   Confidence treatments, model error copy, data-use affordances.

Deliverable: a single `HANDOFF-CONTRACT.md` for the Harbor team,
version-stamped and signed by the founding designer and founding
engineer.

Scope caveat: this contract is for a two- to five-person team. At
scale the contract becomes a design-ops document; see
`mod-112-design-program-leadership`.

---

## 2. Implementation — Worked answer (Harbor Design → Code Handoff Contract v0.3)

The complete contract follows. It lives at
`docs/design/HANDOFF-CONTRACT.md` in the Harbor product repository.

---

### Harbor — Design → Code Handoff Contract v0.3

> *This document is the agreement between the founding designer and
> the engineering team on how design decisions move into code. It
> supersedes any prior informal handoff practice. It is a living
> document; update by PR, not by Slack.*

#### A. Sources of truth

| Design concept | Source of truth | Where it lives |
|---|---|---|
| **Design tokens** (colour, spacing, radius, type, motion) | The W3C Design Tokens Format Module JSON file | `design-tokens/harbor.tokens.json` |
| **Component spec** | The component's `SPEC.md` next to its source | `src/components/<Name>/SPEC.md` |
| **Component visuals** | Figma library "Harbor Core" (file key tracked in `.design-system/figma-libraries.yaml`) | Figma |
| **Interactive prototype** | Figma prototype flow linked from the Jira / Linear ticket | Figma |
| **Copy (UI strings)** | `src/copy/en.json`, keyed per surface | repo |
| **Brand copy (marketing)** | `mod-111` site repo | separate repo |
| **Motion specs** | Tokens (`motion.duration.*`, `motion.ease.*`) + the component's `SPEC.md` | repo |
| **Accessibility guarantees** | The component's `SPEC.md` **and** the token-layer contrast tests | repo + CI |
| **AI capability promises** | The Harbor brand brief's capability sentence (see `mod-106-exercise-01`) | brand brief |

Rule: if two sources disagree, the repo wins; the Figma library is
updated to match. Figma is the source of *visual proposal*, not of
*final value*. The one exception is the component inventory from
`mod-107-exercise-01`, where Figma is authoritative for component
*existence*.

#### B. Handoff trigger — "ready for code"

A design is "ready for code" when **all** of the following are true.
An engineer should refuse the ticket if any are missing.

1. **Spec file.** `SPEC.md` is present, references only tokens that
   exist in `harbor.tokens.json`, and names every variant, size, and
   state.
2. **Design covers all six states.** Ideal, empty, loading, partial,
   error, and low-confidence (per `mod-103-exercise-04`). Any state
   intentionally omitted is named in the spec with a dated review.
3. **Accessibility pre-flight.** Contrast and focus-ring are checked
   against WCAG 2.1 AA; reduced-motion treatment is specified.
4. **AI-surface pre-flight.** If the surface shows model output, the
   spec answers three questions: how is confidence shown, how is
   model error shown, and what does the surface say about what the
   model does and does not do (see brand brief capability sentence).
5. **Prototype linked.** A Figma prototype URL is linked from the
   ticket. A static frame is not enough.
6. **Fixture data.** Any mock content in the prototype is explicitly
   labelled as fixture (no real sender names, no real inbox strings).
7. **Open questions list.** The ticket includes an "open questions"
   list with a due date and an owner.

#### C. What Dev Mode exposes — and what it cannot

Figma Dev Mode gives engineers a measured, token-aware view of the
file: spacings, sizes, colours (with the team's design-variable names
when variables are used), and generated CSS / platform snippets. It
works well for:

- Static spacings and sizes.
- Colour / radius / spacing tokens when Figma Variables are used
  consistently.
- Component selection and property inspection.
- Code-connect links between a Figma component and a repo component.

Dev Mode is **not** the source of truth for, and engineers should
not infer from it:

- **Motion** — duration and easing live in tokens, not in Dev Mode
  overlays.
- **Semantics** — `role`, `aria-*`, focus order, live-region policy.
- **Behavioural contracts** — focus-visible vs. hover, keyboard
  shortcuts, mode-switching rules.
- **AI-specific affordances** — confidence thresholds and glyph
  rules (spec-governed).
- **Copy tone** — Dev Mode will happily show literal strings that
  are actually placeholder; copy ships from `src/copy/en.json`.

The rule of thumb: **if the answer is "measure it in Dev Mode,"
Dev Mode is the source; if the answer is "decide what the right
behaviour is," the spec is the source.**

#### D. Decision ownership (dispute resolution)

For each category, the role with final say in a disagreement:

| Category | Final-say role | Backstop |
|---|---|---|
| Token values (colour, spacing, radius, motion) | Founding designer | Design-system PR review |
| Component API shape (props, variants) | Pair — founding designer + founding engineer | Spec is the tie-breaker; if the spec is silent, pair decides and updates the spec |
| UI copy | Founding designer | PM / founder review for capability claims |
| Accessibility guarantees | Founding designer | WCAG 2.1 AA is the floor; no tradeoff below it |
| AI capability claims | Founding designer + founder | Brand brief capability sentence is the tie-breaker |
| Implementation details not visible in design | Founding engineer | — |
| Timing of ship | Founding engineer | — |

Procedural rule: a dispute is resolved by naming which column of this
table applies. If it isn't on this table, add it to the open-questions
list and resolve before merge.

#### E. Review loop after ship

The handoff does not end at merge. Within one week of a shipped
surface, the pair reviews:

1. **The merged code against the spec.** Any drift either updates
   the spec (if the drift was a good call) or opens a follow-up
   ticket (if the drift was a bug).
2. **The real surface against the Figma library.** If the
   implementation produced a visual that the Figma frame didn't, the
   Figma file is updated — Figma is a *proposal* in this contract,
   and the repo's render is what users see.
3. **Any new tokens introduced by the shipped code.** If the
   implementation added a token, it goes back to
   `mod-107-exercise-04`'s pipeline and the W3C Design Tokens JSON
   file is updated.

#### F. AI-surface exception path

Any surface that shows model output follows two additional rules:

1. **The capability sentence appears in the surface's spec and the
   test suite.** If the surface claims a capability outside the
   capability sentence, the spec must cite which product capability
   change (with ticket number) added it. Marketing-first additions
   are rejected.
2. **The low-confidence path is tested, not just the ideal path.**
   The component's test suite includes at least one assertion on
   confidence-threshold rendering and at least one assertion on
   model-error rendering.

The AI-surface exception path maps to the following external
frameworks:

- NIST AI RMF `MAP 1.1` (intended purpose) — the capability sentence
  is the public form of intended purpose.
- NIST AI RMF `MEASURE 2.9` (interpretability) — the confidence
  treatment is the inline form of interpretability.
- NIST AI RMF `MANAGE 4.1` (post-deployment monitoring) — the
  review loop collects signals on capability drift.
- OWASP ML Top 10 and MITRE ATLAS — pointers tracked in the
  module-level risk register; they do not block handoff but must be
  noted on surfaces that accept user text as input.

#### G. Versioning and signatures

- **Version:** v0.3 (fixture) — supersedes v0.2 (which added the
  AI-surface exception path).
- **Scheduled review:** 2027-02-01.
- **Signed by:** founding designer, founding engineer.
- **Updates:** by PR against this file.

---

### 2.1 How Dev Mode is actually used day-to-day

In practice the Dev Mode flow against this contract looks like:

1. Engineer opens the ticket, finds the Figma prototype link, opens
   the file in Dev Mode.
2. Engineer clicks a component on the canvas; Dev Mode shows
   Harbor's named tokens (via Figma Variables synced to
   `harbor.tokens.json`).
3. Engineer opens `SPEC.md` from the repo; cross-checks the variant
   list and state coverage.
4. Engineer implements against the spec, consulting Dev Mode only
   for measurements. Semantic decisions come from the spec.
5. On PR, the review checklist (see Section 4) runs; the design-
   engineer pair reviews the live component in Storybook rather than
   in Figma.
6. Within a week, the pair sweeps for drift (Section E of the
   contract).

---

## 3. Validation steps

A reviewer can validate the contract and a handoff instance in
~20 minutes:

1. **Contract exists and is signed.** The contract itself must be
   present, versioned, and signed by at least a founding designer
   and founding engineer.
2. **Source-of-truth table.** Every category from tokens to AI
   capability has one row. Blanks are findings.
3. **"Ready for code" checklist.** The seven triggers (spec, six
   states, a11y, AI pre-flight, prototype, fixture, open questions)
   are present.
4. **Dev Mode scope statement.** The contract names what Dev Mode is
   and is not the source of truth for. If "we measure everything
   from Dev Mode" is implied, reject.
5. **Decision-ownership table.** Each category has a final-say role
   and a backstop. Vague "we talk about it" entries are findings.
6. **Review loop defined.** A time-bound sweep exists after ship.
7. **AI-surface exception path present.** Capability sentence and
   low-confidence testing are named.
8. **An actual handoff instance passes the contract.** Pick one
   recent ticket; check each of the seven triggers against the
   contract. Gaps are either contract bugs or ticket bugs.

A contract that passes 1–5 is defensible for a founding team. Test
8 is the real test.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Source-of-truth table** — every design concept has a canonical home | |
| ★2 | **"Ready for code" triggers** — explicit, actionable, refusable | |
| ★3 | **Dev Mode scope statement** — what Dev Mode is and is not the source for | |
| ★4 | **Decision-ownership table** — final-say roles for disputes | |
| 5 | **Six-state coverage** required at handoff (empty / loading / partial / error / low-confidence / ideal) | |
| 6 | **Accessibility pre-flight** required against WCAG 2.1 AA | |
| ★7 | **AI-surface exception path** — capability sentence + low-confidence testing | |
| 8 | **Review-after-ship loop** — time-bound, concrete sweep | |
| 9 | **Versioning and signatures** — contract is version-stamped and signed | |
| 10 | **Grounding in standards** — the contract cites at least W3C Design Tokens, WCAG, and NIST AI RMF | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise 16–20
pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **"Figma is the source of truth."** The team then struggles when
   literal values in the repo diverge from Figma. Fix: the repo wins;
   Figma is updated to match.
2. **Dev Mode treated as a replacement for a spec.** The engineer
   picks up a ticket with only a Dev Mode link; semantics and
   behaviour are inferred. Fix: a spec file must accompany the
   handoff.
3. **No six-state coverage in the handoff trigger.** The ideal path
   ships; the empty state leaks a placeholder two weeks later. Fix:
   state coverage is a must-pass gate.
4. **"We'll sort it out on the PR."** The dispute path is a Slack
   thread. Fix: the decision-ownership table is the dispute path.
5. **No AI-surface exception.** The contract looks identical to a
   non-AI SaaS handoff contract. Fix: capability sentence enters
   both the spec and the test suite.
6. **Unsigned / unversioned contract.** The contract is a Notion
   page nobody updates. Fix: live in-repo, version-stamped, signed.
7. **Overgrown contract.** The contract runs to 20 pages. Fix: one
   page of operational rules, cite elsewhere for depth.
8. **Copy via Dev Mode.** Engineer copies placeholder strings from
   the Figma frame into production. Fix: copy ships from
   `src/copy/en.json`.
9. **Motion inferred from the Figma prototype.** The prototype's
   animation is approximated in code with made-up durations. Fix:
   motion is token-governed.
10. **No review-after-ship loop.** The handoff ends at merge, drift
    accumulates, Figma library and repo diverge. Fix: weekly sweep
    for one week post-ship.

---

## 6. References

### Official project / vendor documentation

- **Figma Dev Mode** — official feature documentation.
  <https://www.figma.com/dev-mode/> and
  <https://help.figma.com/hc/en-us/sections/15118257153175>.
- **Figma Variables** — the Figma primitive used to carry W3C
  design-token values into Dev Mode.
  <https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma>.
- **Figma Code Connect** — the Figma feature for linking component
  instances to source components.
  <https://www.figma.com/developers/code-connect>.
  Before external citation, verify Code Connect's current naming and
  feature set against Figma's live docs.

### Official standards referenced in the contract

- **W3C Design Tokens Format Module.** The canonical token shape
  the repo stores; the shared JSON file is the source of truth for
  token values in Section A of the contract.
  <https://www.w3.org/community/design-tokens/>.
- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.**
  Named as the accessibility floor in the "ready for code"
  checklist.
  <https://www.w3.org/TR/WCAG21/>, <https://www.w3.org/TR/WCAG22/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. `MAP 1.1` (intended purpose), `MEASURE 2.9`
  (interpretability), `MANAGE 4.1` (post-deployment monitoring)
  structure the AI-surface exception path.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- **OWASP Machine Learning Security Top 10** — pointer only.
  Surfaces that accept user text inherit ML01–ML04 input-handling
  risks; the contract requires the risk register to reference them.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- **MITRE ATLAS** — pointer only. Visual affordances that encourage
  over-trust in model output are tracked as adversarial-UX
  considerations and must appear in the AI-surface exception path.
  <https://atlas.mitre.org/>.

### Local exercise context (practitioner, not official standard)

- "Handoff contract" and "ready for code" are practitioner terms
  used as working tools.
- Harbor, the component names, the file paths, and the v0.3 version
  number are hypothetical fixtures continuous with `mod-103` through
  `mod-107`.
