# exercise-01: Component Inventory and Naming — Reference Solution

> Module: `mod-107-design-system-and-tokens-at-small-team-scale`
> Exercise: Build a component inventory for a founding-stage product and apply a consistent naming scheme.

---

## 1. Solution overview

A component inventory is a flat, auditable list of every reusable UI element currently in a product, together with where it lives in code and design, how many visual variants exist, and which "canonical" variant the team has agreed to keep. At founding-stage scale the inventory has one job: **make duplicates and near-duplicates visible so the team can collapse them before paying the cost of a design system build-out.**

Naming is the second half of the same job. A component cannot be reused if nobody knows what it is called; a token cannot be enforced if its name conflicts with a Tailwind utility. This solution combines both:

1. A worked inventory for a hypothetical founding-stage AI product.
2. A naming scheme covering components, variants, states, and tokens, with concrete do/don't examples.
3. A grading rubric for reviewing a submitted inventory.

Worked scenario (hypothetical, used only to make the exercise concrete): **Lumen**, a seed-stage AI coding-assistant marketing site + web app. All counts, component names, and "before" screenshots cited below are illustrative; they are not drawn from a real company.

---

## 2. Worked answer or implementation

### 2.1 Scoping the inventory

Scope the inventory before building it, or it will grow without bound:

- **In scope:** every reusable UI surface rendered to a shipping user (web app + marketing site + transactional email templates).
- **Out of scope:** admin-only internal tools, Storybook-only demo pages, screenshots used in blog posts.
- **Granularity:** stop at the component boundary a frontend engineer would import. Do not inventory raw HTML elements or one-off icons.

### 2.2 Inventory table — "Lumen" (hypothetical)

Columns: `Name` (final canonical name), `Category`, `Code location`, `Figma source`, `Variants`, `States`, `Status`, `Notes`.

| Name | Category | Code location | Figma source | Variants | States | Status | Notes |
|---|---|---|---|---|---|---|---|
| `Button` | Action | `src/ui/Button.tsx` | `Lumen / Primitives / Button` | primary, secondary, ghost, destructive | default, hover, focus-visible, active, disabled, loading | Canonical | Replaces 4 near-duplicates in older marketing pages |
| `IconButton` | Action | `src/ui/IconButton.tsx` | `Lumen / Primitives / IconButton` | primary, ghost | default, hover, focus-visible, active, disabled | Canonical | 24 / 32 / 40 size variants |
| `Input` | Form | `src/ui/Input.tsx` | `Lumen / Primitives / Input` | default, with-leading-icon, with-trailing-icon | default, hover, focus-visible, error, disabled, readonly | Canonical | |
| `Textarea` | Form | `src/ui/Textarea.tsx` | `Lumen / Primitives / Textarea` | auto-grow, fixed | default, focus-visible, error, disabled | Canonical | |
| `Select` | Form | `src/ui/Select.tsx` | `Lumen / Primitives / Select` | default, with-leading-icon | default, hover, focus-visible, open, error, disabled | Canonical | Built on Radix Select |
| `Checkbox` | Form | `src/ui/Checkbox.tsx` | `Lumen / Primitives / Checkbox` | single, indeterminate | default, hover, focus-visible, checked, disabled | Canonical | Built on Radix Checkbox |
| `RadioGroup` | Form | `src/ui/RadioGroup.tsx` | `Lumen / Primitives / RadioGroup` | vertical, horizontal | default, hover, focus-visible, checked, disabled | Canonical | Built on Radix RadioGroup |
| `Switch` | Form | `src/ui/Switch.tsx` | `Lumen / Primitives / Switch` | default | default, hover, focus-visible, checked, disabled | Canonical | Built on Radix Switch |
| `Dialog` | Overlay | `src/ui/Dialog.tsx` | `Lumen / Overlays / Dialog` | sm, md, lg | default, open | Canonical | Built on Radix Dialog; `aria-labelledby`/`aria-describedby` wired by primitive |
| `Popover` | Overlay | `src/ui/Popover.tsx` | `Lumen / Overlays / Popover` | default | closed, open | Canonical | Built on Radix Popover |
| `Tooltip` | Overlay | `src/ui/Tooltip.tsx` | `Lumen / Overlays / Tooltip` | default | hidden, visible | Canonical | Built on Radix Tooltip |
| `Toast` | Overlay | `src/ui/Toast.tsx` | `Lumen / Overlays / Toast` | info, success, warning, error | enter, visible, exit | Canonical | Built on Radix Toast |
| `Card` | Layout | `src/ui/Card.tsx` | `Lumen / Surfaces / Card` | default, interactive | default, hover (interactive only) | Canonical | |
| `Separator` | Layout | `src/ui/Separator.tsx` | `Lumen / Primitives / Separator` | horizontal, vertical | — | Canonical | |
| `Badge` | Status | `src/ui/Badge.tsx` | `Lumen / Primitives / Badge` | neutral, info, success, warning, danger | — | Canonical | Semantic variants only; no raw color props |
| `Avatar` | Identity | `src/ui/Avatar.tsx` | `Lumen / Primitives / Avatar` | image, initials, icon | default | Canonical | 24 / 32 / 40 / 64 size variants |
| `Tabs` | Navigation | `src/ui/Tabs.tsx` | `Lumen / Navigation / Tabs` | default | default, hover, focus-visible, active, disabled | Canonical | Built on Radix Tabs |
| `Breadcrumbs` | Navigation | `src/ui/Breadcrumbs.tsx` | `Lumen / Navigation / Breadcrumbs` | default | — | Canonical | |
| `EmptyState` | Pattern | `src/ui/EmptyState.tsx` | `Lumen / Patterns / EmptyState` | default, with-action | — | Canonical | |
| `AIStreamingText` | AI-specific | `src/ui/AIStreamingText.tsx` | `Lumen / AI / StreamingText` | default | streaming, complete, stopped, errored | Canonical | New since AI features; see notes in 2.4 |
| `AIMessage` | AI-specific | `src/ui/AIMessage.tsx` | `Lumen / AI / Message` | user, assistant, system | pending, streaming, complete, errored | Canonical | |
| `AICitationChip` | AI-specific | `src/ui/AICitationChip.tsx` | `Lumen / AI / CitationChip` | default | default, hover, focus-visible | Canonical | Links each model claim to a source |

**Totals (illustrative):** 22 canonical components, 7 of which are built on Radix primitives, 3 of which are AI-specific patterns new since the product added streaming features.

### 2.3 Duplicate / near-duplicate findings

An inventory earns its keep by surfacing the "wrong" entries. Example findings (hypothetical for Lumen):

- `PrimaryBtn`, `CTAButton`, `MarketingButton`, and `Button` all render a styled button; three can be collapsed into `Button variant="primary"` with marketing-specific size additions handled via the `size` prop.
- `Modal` (in `src/legacy/`) and `Dialog` (in `src/ui/`) are the same primitive. `Modal` predates the Radix migration; it should be deleted after call-sites are moved.
- `Toast` and `Snackbar` are the same thing with different names. Keep `Toast` to match Radix and shadcn vocabulary.
- `UserAvatar` and `Avatar` differ only in fetching user data vs. accepting props. Keep `Avatar` as the primitive; move the data-fetching layer into a non-UI hook.

Each finding has an action, an owner, and a ticket. An inventory that lists duplicates without ownership is a wall decoration.

### 2.4 Naming scheme

**A. Component names**

- PascalCase, singular, noun or noun phrase: `Button`, `IconButton`, `EmptyState`.
- No abbreviations outside widely-understood domain terms. `AI` is fine (consistent across the industry). `Btn`, `Hdr`, `Img` are not.
- No prefix for "which design system" (no `LumenButton`). The repo scope already provides that namespace.
- Composite names follow a `<Namespace><Primitive>` pattern only when the namespace is load-bearing: `AIMessage`, `AICitationChip` (these behave differently from generic chat UI and belong in a sub-folder).

**B. Variant and prop names**

- `variant` is reserved for *visual* variants that are mutually exclusive (`primary | secondary | ghost | destructive`). Not for size, not for state.
- `size` is reserved for *dimensional* variants (`sm | md | lg`). Never use `small / medium / large` and `sm / md / lg` in the same codebase.
- `state` is not a prop — it is reflected by the component's internal / ARIA state. React props like `isLoading`, `isDisabled` are allowed; `state="loading"` is not.
- Boolean props are prefixed `is`, `has`, or `can`: `isLoading`, `hasError`, `canDismiss`. Never negated: no `isNotEditable`; use `isReadOnly`.

**C. State names (design and code must agree)**

Canonical state vocabulary, matching WCAG focus / ARIA semantics and Radix data-state attributes:

- `default`, `hover`, `focus-visible`, `active`, `disabled` (interactive)
- `open` / `closed` (disclosures, overlays — mirrors Radix `data-state="open"`)
- `checked` / `unchecked` / `indeterminate` (toggles — mirrors Radix `data-state="checked"`)
- `pending`, `streaming`, `complete`, `errored`, `stopped` (AI-specific; introduced only when needed)

Use `focus-visible`, not `focus`, for the keyboard-navigation ring. The CSS `:focus-visible` pseudo-class is the WCAG-conformant way to show focus only when the user is navigating by keyboard, avoiding focus rings on mouse click. (See WCAG 2.2 SC 2.4.11 Focus Not Obscured (Minimum) and SC 2.4.13 Focus Appearance for related guidance.)

**D. Token names (one-line preview; see exercise-03 for the full scheme)**

Token names are `category.role.variant.state` where `.state` is omitted if there is no state variance:

- `color.bg.surface.default`
- `color.bg.surface.hover`
- `color.text.primary.default`
- `color.border.input.default`
- `color.border.input.focus`
- `space.inset.sm`
- `radius.md`
- `font.size.body.md`

Semantic tokens reference raw tokens by W3C DTCG alias syntax (`{color.gray.900}`). Components consume semantic tokens, never raw tokens. See exercise-03 for the full token taxonomy.

**E. Do / Don't examples**

| Do | Don't | Reason |
|---|---|---|
| `Button variant="primary" size="md"` | `BigRedButton` | Visual properties belong in props, not names |
| `AIMessage role="assistant" state="streaming"` | `StreamingAssistantMessage` | Keep orthogonal props orthogonal |
| `color.bg.surface.default` | `gray50bg` | Semantic role, not raw value, in the name |
| `focus-visible` state | `keyboard-focus` state | Match CSS pseudo-class vocabulary |
| `data-state="open"` | `data-open="true"` | Match Radix convention — reduces friction when adopting primitives |

### 2.5 Inventory process (how to run it in ≤ 1 week)

1. **Day 1:** Snapshot every unique rendered element. Walk every top-level route, every modal, every email template. Export screenshots into a Figma frame or a Notion page. Include marketing pages.
2. **Day 2:** Group visually similar elements. Give each group a working name. Expect ~2× the final canonical count on first pass.
3. **Day 3:** Reconcile with code. For each group, find its component(s) in the codebase. Mark which group is multiple components (duplicate candidates) and which component is multiple groups (overloaded component).
4. **Day 4:** Draft the canonical table (section 2.2). Write down the deletion / merge plan for every duplicate.
5. **Day 5:** Review with engineering. Cut the plan to what will actually land this quarter. File tickets. Commit the inventory to the repo (`docs/components.md` or similar) so it stays versioned.

For a founding-stage product (<30 components) this fits one designer-week. Running it longer is a signal that scope is wrong.

---

## 3. Validation steps

A reviewer can validate a submitted inventory in ~20 minutes using this sequence:

1. **Coverage check.** Walk the shipping product's top 5 routes. For each UI element, is it in the inventory? Missing entries fail the exercise.
2. **Duplicate check.** Open a search for the top 3 most-used elements (usually Button, Input, Card). Count how many files declare a component with that role. If count > 1 and the inventory marks only one canonical, there must be a deletion plan.
3. **Name legality.** Every canonical name is PascalCase, singular, no visual descriptors, no stack-of-abbreviations. Grep for `Btn`, `Hdr`, `Img`, `Modal` to catch legacy names.
4. **Prop grammar.** No boolean name is negated. `variant` is used only for visual kind. `size` is used only for dimension. State is not a prop name.
5. **State vocabulary alignment.** Interactive components list `default / hover / focus-visible / active / disabled` at minimum. Disclosures list `open / closed`. Toggles list `checked / unchecked / indeterminate`. Names match Radix `data-state` where a Radix primitive is used.
6. **Canonical pointer.** Every canonical component points to one code file and one Figma source. Both exist; the Figma frame is linked, not just named.
7. **Deletion plan.** Every "duplicate" row has an owner, a target date, and a ticket.
8. **AI-pattern separation.** Any AI-specific component (streaming text, citation chip, agent message) is in its own category, not hidden inside `Message` or `Text`. If AI components share state names with generic components, they do so intentionally — not by accident.

Pass: criteria 1–3, 5, 7 must be green. Any 2 of the remaining may be weak.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak, 2 = present and defensible). Starred (★) criteria are must-pass — a 0 on any starred criterion fails the submission.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Scope statement** — in/out of inventory is written down | |
| ★2 | **Canonical table** — every component has code location, Figma source, variants, states | |
| ★3 | **Duplicate findings** — at least one duplicate or near-duplicate is identified with a merge plan | |
| 4 | **Variant / size / state separated** — no prop smuggles two concerns | |
| ★5 | **Naming legality** — PascalCase components, kebab-case states; no abbreviations outside domain terms | |
| ★6 | **State vocabulary** matches WCAG / Radix conventions (`focus-visible`, `data-state`) | |
| 7 | **Ownership** — every merge / deletion has an owner and a ticket | |
| 8 | **AI-specific components** are categorized, not hidden | |
| 9 | **Token-naming preview** — component states map to a token scheme, not raw colors | |
| 10 | **Process** — the inventory is a versioned repo artifact, not a one-time doc | |

Scoring: 0 on any starred → fail. Otherwise 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Inventorying design, not product.** The Figma file has 40 Button variants; the product ships 4. Walk the product first, Figma second. Mismatches surface deletion candidates in Figma, not shipping work.
2. **Letting the inventory grow forever.** A founding-stage product has <30 reusable components. If yours has 80, you are inventorying page layouts, not primitives.
3. **Smuggling state into variants.** `variant="loading"` makes the component unable to compose state with variant. Keep `variant`, `size`, and state orthogonal.
4. **Inventing new state vocabulary.** `pressed`, `tapped`, `engaged` are all names for `active`. Converge to one. Pick the one Radix uses so adopting more primitives later is zero-cost.
5. **No ownership column.** An inventory with duplicates listed but no owner for each row will not drive change. Each row either has a canonical pointer or a merge ticket; nothing floats.
6. **Prefixing every component with the product name.** `LumenButton`, `LumenInput` adds no information inside the repo. Namespace is the folder, not the symbol.
7. **Treating AI components as "chat UI."** AI streaming text, citation chips, and agent messages have state machines (`pending / streaming / complete / errored / stopped`) that generic UI does not. If they share a file with `Text`, their failure modes get lost.
8. **Skipping focus-visible.** Shipping interactive primitives without `:focus-visible` styling is a WCAG violation and silently excludes keyboard users. The inventory column for states is where that gets caught.
9. **Treating the inventory as documentation.** It is a working backlog of debt plus a canonical contract. Publish it where engineers read code, not where PMs read specs.
10. **One-shot inventories.** The inventory runs quarterly, not once. Without a scheduled re-inventory, a six-month-old inventory is worse than none — it encodes decisions the team has quietly abandoned.

---

## 6. References

### Official standards and specifications

- **W3C Design Tokens Community Group — format specification.** Governs token names, aliasing (`{token.path}`), and categorical types used throughout this module. <https://tr.designtokens.org/format/> and community group home: <https://www.w3.org/community/design-tokens/>.
- **WCAG 2.2** — Web Content Accessibility Guidelines, W3C Recommendation, October 2023. Specifically SC 2.4.7 Focus Visible, SC 2.4.11 Focus Not Obscured (Minimum), SC 2.4.13 Focus Appearance. <https://www.w3.org/TR/WCAG22/>
- **WAI-ARIA 1.2** — authoring states and properties used by component state vocabularies. <https://www.w3.org/TR/wai-aria-1.2/>

### Project documentation (treated as authoritative for naming / data attributes referenced above)

- **Radix UI Primitives** — `data-state` attribute conventions and accessibility behavior for Dialog, Popover, Checkbox, Switch, Tabs, Toast. <https://www.radix-ui.com/primitives>
- **shadcn/ui** — the copy-into-your-repo component pattern this module's exercise-05 explores. <https://ui.shadcn.com/>

### Relationship to AI-RMF / OWASP / ATLAS (for AI-specific components in the inventory)

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023 — MAP 1.1 (context) and MAP 3.4 (traceability) motivate the `AICitationChip` pattern: when a component renders model output as fact, the UI must surface provenance. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — prompt-injection and output-handling risks inform why AI message components carry their own state machine (`pending / streaming / complete / errored / stopped`) separate from generic text. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat landscape catalog. Referenced in design-system scope because AI-specific primitives are often the first user-visible contact point with model output, and risks logged against those primitives (hallucinated citations, injected tool-call payloads) need a UI slot to live in. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Lumen" is a hypothetical founding-stage AI product used only to make the inventory worked example concrete. Counts, variant totals, legacy names, and merge-plan ticket references are illustrative.
- The 5-day inventory timebox is a practitioner recommendation, not a standard.
