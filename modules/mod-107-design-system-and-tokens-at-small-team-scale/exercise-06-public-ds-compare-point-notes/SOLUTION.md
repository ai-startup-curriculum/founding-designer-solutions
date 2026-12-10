# exercise-06: Public Design-System Compare-Point Notes — Reference Solution

> Module: `mod-107-design-system-and-tokens-at-small-team-scale`
> Exercise: Study a small set of mature public design systems, pick compare points relevant to a founding-stage team, and produce short notes that inform your own system's decisions.

---

## 1. Solution overview

Mature public design systems — produced by large organizations with large design-system teams — are the most legible public evidence of what decisions matter at scale. Reading them is not about copying; a founding-stage team should copy very little from them. It is about **finding the compare points**: the specific decisions each system commits to in public documentation, so a smaller team can decide intentionally where to converge and where to deviate.

This solution:

1. Picks three well-documented public systems with different philosophies (**Material Design 3**, **IBM Carbon**, **GitHub Primer**). The choice is deliberate: Material 3 is a tokens-first system, Carbon is the long-running enterprise example of W3C-token adoption, Primer is the most "shipped product" of the three. All three publish their documentation in open form.
2. Defines a **compare-point grid** — the dimensions along which these systems are usefully comparable (token taxonomy, component surface area, accessibility documentation, theming / modes, contribution model, release cadence).
3. Fills the grid with claims traceable to each system's public documentation.
4. Extracts **implication notes** — what a founding-stage team should do with the observation.
5. Lists the rubric for grading a submitted compare-point document.

The entries below are deliberately short; the goal is a useful one-page artifact a founding designer can present to engineering, not a dissertation.

> **Sources policy.** All claims below are tied to the official project documentation listed in section 6, and are described at a level that stays stable across minor documentation revisions. Anywhere a specific detail cannot be reproduced from the official docs at time of writing, the solution flags it with `<!-- needs-research: ... -->` rather than invent. Treat every entry as a pointer to re-verify in the actual docs before quoting in team material.

---

## 2. Worked answer or implementation

### 2.1 Compare-point grid (dimensions to look at)

| # | Dimension | What to record for each system |
|---|---|---|
| 1 | **Token taxonomy** | Primitive vs. semantic vs. component layering; names; alias support |
| 2 | **Modes / theming** | Light/dark; density; brand; how they are mechanically applied |
| 3 | **Component surface area** | Approximate component count; which domains are covered; which omitted |
| 4 | **Accessibility documentation** | Where it lives per-component; what WCAG SCs are cited; keyboard interactions |
| 5 | **Framework / code delivery** | React? Web Components? CSS-only? Figma library parity? |
| 6 | **Contribution model** | Open to external PRs; RFC process; versioning / release cadence |
| 7 | **AI-specific patterns** | Is there any; where does the system place them; what are the decisions |

### 2.2 System-by-system notes

#### 2.2.1 Material Design 3 (Google)

- **Token taxonomy.** Material 3 documents a three-tier token model: **reference** (primitives, e.g. `md.ref.palette.primary40`), **system** (semantic roles, e.g. `md.sys.color.primary`), and **component** (per-component overrides). Reference → system → component is enforced by naming convention; system tokens are what components consume by default.
- **Modes / theming.** Material 3 ships a **dynamic color** system — a palette generator that derives tonal palettes from a source color, producing light-scheme and dark-scheme variants from the same palette source. The published spec defines the tone stops (0, 10, 20, … 100) and role bindings.
- **Component surface.** Large (dozens of components), spanning action/communication/containment/navigation/selection/text-input categories; a published catalogue is on the docs site.
- **Accessibility.** Material 3 publishes per-component guidelines including minimum contrast and touch target recommendations, aligned with WCAG. Explicit per-component "accessibility" subsections.
- **Framework / code delivery.** Material Design is the design system; Google ships separate implementations: Material Web (web components), Jetpack Compose (Android), SwiftUI-side patterns for Apple platforms are discussed but Material is Google's stack.
- **Contribution model.** Documentation is editorial; code is open-source per implementation. RFCs are internal to Google. Versioning is rolling through documentation updates.
- **AI-specific patterns.** Material 3 does not publish a dedicated top-level "AI design" pattern area comparable to Carbon for AI; public M3 guidance on AI surfaces appears mainly in blog posts (e.g. "Using the Gemini app with Material Design 3" at m3.material.io/blog) rather than as first-class pattern pages, and the exact set shifts — verify against m3.material.io before quoting specifics.
- **Implication for a founding team.** The three-tier taxonomy is *the* reference for token layering — adopt the layering concept (not the specific names). Dynamic color is likely overkill at founding-stage scale; a two-brand/two-mode system is enough. Per-component accessibility subsections are a *format to copy*: your own component docs should have one.

#### 2.2.2 IBM Carbon Design System

- **Token taxonomy.** Carbon has pioneered W3C Design Tokens Community Group adoption in a mature system. Tokens are grouped by type (color, spacing, type) with semantic roles (`background`, `text-primary`, `support-error`, etc.) consumed by components. Primitives and semantics are distinct.
- **Modes / theming.** Carbon ships multiple named themes (including White, G10, G90, G100) and documents how components switch between them. Themes change semantic token values, not primitive values.
- **Component surface.** Large, built for enterprise applications; strong coverage of data-dense components (DataTable, Structured list, Notifications).
- **Accessibility.** Carbon publishes a documented accessibility stance (WCAG target, keyboard behavior, screen reader behavior per component). Per-component accessibility sections are the norm.
- **Framework / code delivery.** Multiple framework implementations maintained in the open — React, Web Components (Carbon Web Components), Vue (community), Angular (community). Figma library parity is actively maintained.
- **Contribution model.** Open-source, external contributions accepted through standard GitHub PR + RFC. Semantic versioning with changelogs; regular minor and major releases.
- **AI-specific patterns.** Carbon publishes a dedicated "Carbon for AI" guideline (carbondesignsystem.com/guidelines/carbon-for-ai/) with its own AI-specific primitives — notably an `AI label` component that marks AI-generated content and triggers an explainability popover — plus an AI chat framework and AI-styled variants of core components. Exact component names and accessibility details shift between releases, so verify against the current site before quoting.
- **Implication for a founding team.** Carbon is the strongest open example of a system that commits to W3C DTCG-shaped tokens and multi-theme operation. Study the token naming (role-based, not value-based) and borrow conventions. The multi-framework strategy is almost certainly wrong for founding stage — one framework, one source.

#### 2.2.3 GitHub Primer

- **Token taxonomy.** Primer uses a role-based color token scheme (`fg.default`, `fg.muted`, `canvas.default`, `canvas.subtle`, `border.default`, `accent.emphasis`, etc.). Tokens are exported in the DTCG JSON format via the Primer Primitives package.
- **Modes / theming.** Primer ships multiple themes (`light`, `dark`, `dark_dimmed`, `dark_high_contrast`, `light_high_contrast`, etc.), reflecting GitHub's long operational experience with contrast / vision-preference users. Themes switch semantic values; primitives are universal.
- **Component surface.** Focused on the surfaces GitHub actually ships (navigation, action lists, overlays, forms, labels, markdown). More compact than Material or Carbon.
- **Accessibility.** Primer documents accessibility per-component and publishes an accessibility checklist specifically used in Primer PR reviews. GitHub has committed engineering investment to this.
- **Framework / code delivery.** React (`@primer/react`), CSS-only (`@primer/css`), Figma library. All maintained in the open.
- **Contribution model.** Open-source. Primer uses RFCs for larger changes and ships via semantic-versioned npm packages.
- **AI-specific patterns.** Primer does not publish a dedicated AI-pattern area comparable to Carbon for AI; UX guidance for GitHub's Copilot surfaces lives largely in GitHub product documentation rather than in Primer-maintained design-system docs. Primer's AI-facing investment on primer.style is weighted toward agent/tooling surface — e.g. Copilot-oriented instruction files and MCP packages (`@primer/mcp`, `@primer/brand-mcp`) that let AI tools consume Primer components — rather than first-class visual patterns for AI features. Confirm against primer.style before quoting any claim as Primer-maintained guidance.
- **Implication for a founding team.** Primer is the closest public reference to the scale a founding team can realistically mirror — tight scope, strong per-component accessibility docs, DTCG token output, React + CSS parity. The `fg` / `bg` / `canvas` naming is a candidate for direct adoption (role-based, short, legible).

### 2.3 Side-by-side at a glance

| Dimension | Material 3 | Carbon | Primer |
|---|---|---|---|
| Token layering | reference / system / component | primitive / semantic | primitives / role-based semantics |
| Theme strategy | Dynamic color + light/dark | Named themes (White / G10 / G90 / G100) | Light / Dark + variants incl. high-contrast |
| Code delivery | Separate per-platform implementations | React, Web Components, others | React, CSS, Figma |
| Per-component a11y docs | Yes | Yes | Yes (with review checklist) |
| Publicly-versioned tokens | Yes | Yes (DTCG) | Yes (DTCG via `@primer/primitives`) |
| Contribution model | Documentation editorial; code OSS per impl | Open RFC + PR | Open RFC + PR |

### 2.4 What a founding designer should walk away with

1. **Layer tokens explicitly.** All three systems distinguish primitives from role-based semantics. Teams that skip this never get clean theming.
2. **Themes change semantics, not primitives.** Carbon and Primer both encode this. It is the correct default.
3. **Accessibility docs are per-component.** All three systems put accessibility *in the component's own page*. If your docs push a11y to a sibling page, learners will not find it.
4. **Component scope is a choice.** Material 3 and Carbon both run broad; Primer stays tight to what GitHub ships. Founding teams should resemble Primer's scope, not Material 3's.
5. **DTCG is the shared format.** The fact that Carbon and Primer have both committed to publishing DTCG tokens is the strongest market signal that DTCG is the right source format (exercise-03).
6. **Framework fan-out is a scale decision.** Material 3 and Carbon maintain multiple framework implementations because they must. A founding team maintains exactly one.
7. **AI-specific patterns are still being figured out, publicly.** No system has a mature, stable set yet. Your own team's AI patterns can be a *contribution to that public conversation* — but note what you adopt so you can update when the public systems converge.

### 2.5 Format — how to publish the notes

The compare-point artifact is a single markdown file in your docs repo (`docs/design-system/public-systems-notes.md`) that includes:

- The grid above (one section per system).
- A "verified against" date per claim.
- A link to the exact docs page cited.
- A one-sentence implication per observation.
- Open questions flagged with `<!-- needs-research: ... -->`.

Re-verify every 6 months. Public systems evolve; stale compare-point notes are worse than none.

---

## 3. Validation steps

A reviewer can validate the compare-point document in ~20 minutes:

1. **At least three systems covered**, with different philosophies (not three variants of the same thing).
2. **Every system entry links to a specific documentation page**, not the project home.
3. **Claims are current.** Click through the top 5 claims. Confirm the doc still says what the notes claim it says. (The exercise is review of *what the public system currently commits to*, not what it committed to three years ago.)
4. **Grid dimensions align** across systems — all three systems are described along the same compare points. If one system has a dimension the others do not address, that is itself a comparable observation.
5. **Implications are concrete** — each observation ends in "so our team should … / should not …" or an open question. Observations without implications are reading notes, not decision inputs.
6. **Needs-research markers used honestly.** Any uncertain detail is flagged, not papered over.
7. **Accessibility coverage is called out specifically.** A compare-point grid that omits accessibility is incomplete — all three major systems document it per-component.
8. **Token-naming comparison** is in the grid. Compare-points without a token-naming row miss the single most useful comparable artifact.
9. **Scope realism.** The implications match founding-stage scale. A note that says "we should build parity with Carbon" is a red flag unless the team is >50 people.
10. **Cadence.** The notes are dated and the next review date is set.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Three (or more) public systems** covered, with different philosophies | |
| ★2 | **Every claim traceable** to a specific official doc page | |
| ★3 | **Grid of compare points** is explicit and consistent across systems | |
| 4 | **Token-taxonomy row** present and accurate | |
| 5 | **Theme / mode strategy** row present | |
| ★6 | **Accessibility documentation** row present | |
| 7 | **Component scope** row present (count + categories, not just a tagline) | |
| 8 | **Framework / code delivery** row present | |
| 9 | **Implications for the team** written as concrete "do / do not" sentences | |
| ★10 | **Needs-research flags** used where appropriate; no invented facts | |
| 11 | **Date + next-review date** on the artifact | |
| 12 | **AI-specific patterns** considered; absence of them acknowledged | |

Scoring: 0 on any ★ → fail. Otherwise ≥ 18 pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Marketing copy, not documentation.** Teams quote the system's hero page, not its tokens page or a11y page. Fix: every claim points to a docs page, not a landing page.
2. **Comparing on the wrong axis.** "Material feels corporate, Primer feels modern" is an aesthetic judgment, not a compare point. Fix: compare on token taxonomy, theming mechanism, component scope, a11y, contribution model — things the team will actually decide.
3. **No implication, just description.** A grid full of "Material uses X, Carbon uses Y, Primer uses Z" without a "so our team will…" line is not useful. The point of the exercise is to produce decisions.
4. **Copying scope.** "Material has 60 components, so our MVP should have 60." No. Match scope to team size and shipping surface.
5. **Ignoring accessibility.** Every mature system puts accessibility front and center. Omitting it from the comparison is a signal that the team will omit it from their own system.
6. **Stale claims.** Public systems evolve fast. A claim from 2019 may be wrong today. Fix: date every claim; require re-verification before quoting the note in a team doc.
7. **Over-sourcing to one system.** A compare-point doc that is 80% about Material and 20% about everything else is a Material survey, not a compare. Fix: equal depth per system.
8. **Picking three systems that agree.** Comparing three React-based, Figma-parity, DTCG-token systems hides the trade-space. Fix: pick systems with different philosophies on at least two dimensions.
9. **No needs-research markers.** A compare-point document that claims every uncertain detail without hedging is making up facts under pressure. Fix: it is better to flag ten uncertainties than invent one.
10. **Treating the artifact as one-time.** The notes are an input to a quarterly design-system review, not a historical document. Fix: schedule the re-read.

---

## 6. References

### Official project documentation

- **Material Design 3 (Google).** Token model (reference / system / component), dynamic color, per-component guidance. <https://m3.material.io/>
- **IBM Carbon Design System.** W3C-shaped tokens, named themes, open-source multi-framework implementations. <https://carbondesignsystem.com/>
- **GitHub Primer.** Role-based token naming, multiple named themes including high-contrast, DTCG primitives package, per-component accessibility documentation. <https://primer.style/>

### Official standards and specifications

- **W3C Design Tokens Community Group — format specification.** Shared format reference used when comparing token-layer taxonomies across systems. <https://tr.designtokens.org/format/>
- **WCAG 2.2 (W3C Recommendation, October 2023)** — the accessibility target referenced in each system's per-component a11y notes. <https://www.w3.org/TR/WCAG22/>
- **WAI-ARIA 1.2** — roles and states referenced by each system's component accessibility guidance. <https://www.w3.org/TR/wai-aria-1.2/>
- **ARIA Authoring Practices Guide (APG)** — pattern reference echoed by all three systems' overlay / menu / combobox documentation. <https://www.w3.org/WAI/ARIA/apg/patterns/>

### Relationship to AI-RMF / OWASP / ATLAS

- **NIST AI Risk Management Framework (AI RMF 1.0)** — not directly load-bearing on the compare exercise, but GOVERN 4.1 (accountability) and MAP 3.4 (traceability) echo the discipline of recording *what each system commits to in public* with citations and dates, rather than aggregating undocumented impressions. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — relevant to the "AI-specific patterns" row of the grid. None of the three public systems yet has mature, stable AI-feature primitives; observe what each ships as it stabilizes. <https://owasp.org/www-project-machine-learning-security-top-10/> <https://atlas.mitre.org/>

### Local exercise context

- The choice of Material 3, Carbon, and Primer as the three compared systems is a practitioner recommendation for *philosophical spread*. Equally valid alternatives include **Shopify Polaris**, **Atlassian Design System**, **Adobe Spectrum**, **Nord Health Design System** — any three systems that differ on at least two of the grid dimensions produce a usable artifact.
- Claims about each system are described at a level stable across minor doc revisions; before quoting any specific detail in team material, re-verify against the current documentation. Flagged uncertainties use `<!-- needs-research: ... -->` to block auto-merge per the module's sources policy.
