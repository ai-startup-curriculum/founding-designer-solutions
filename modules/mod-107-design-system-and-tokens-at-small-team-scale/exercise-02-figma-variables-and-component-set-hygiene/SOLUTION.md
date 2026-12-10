# exercise-02: Figma Variables and Component-Set Hygiene — Reference Solution

> Module: `mod-107-design-system-and-tokens-at-small-team-scale`
> Exercise: Organize Figma Variables (collections, modes, scoping) and apply component-set hygiene (properties, variant grid, canonical defaults).

---

## 1. Solution overview

Figma Variables and component properties are the Figma-native way to make a component set behave like real code: one source, many modes, orthogonal properties, no inflated variant explosion. For a founding-stage team, "hygiene" means **the Figma library looks like the code it will become** — same taxonomy, same variant axes, same defaults, same accessibility annotations — so that handoff is read-only, not a reinterpretation step.

This solution covers four decisions a founding designer must make in Figma before the library is worth sharing:

1. **Collections** — how to split variables (primitives, semantics, component-specific).
2. **Modes** — what varies across contexts (light/dark, density, platform) and what does not.
3. **Scoping and aliasing** — which variables may be applied to which properties (and why misuse is caught at author time, not at review).
4. **Component-set hygiene** — properties, variant naming, state coverage, default variant, and preview grids.

A worked example (hypothetical founding-stage product "Lumen") illustrates each decision. A rubric and a common-mistakes list follow.

---

## 2. Worked answer or implementation

### 2.1 Variable collections — one-page map

Three collections, nothing more at founding-stage scale:

- **`Primitives`** — raw values with no semantic meaning. Mode-less.
  Examples: `gray/50 … gray/950`, `blue/50 … blue/900`, `space/1 … space/12`, `radius/sm/md/lg`.
- **`Semantic`** — roles that components consume. Modes: `Light`, `Dark`.
  Examples: `bg/surface`, `bg/surface-hover`, `text/primary`, `text/muted`, `border/input`, `border/input-focus`.
- **`Component` (optional, use sparingly)** — values only one component ever consumes. Modes: match `Semantic`.
  Examples: `button/primary/bg`, `button/primary/bg-hover`. Create one only when a semantic variable would be miscategorized.

Rules of thumb:

- A component may only consume variables from `Semantic` or `Component`. Primitives are off-limits inside components — they exist only to feed semantics.
- A semantic variable may only alias primitives, never another semantic (in a founding-stage system the extra indirection costs more than it saves).
- Every semantic variable has an entry in every mode. Missing-mode values are a hygiene failure, not a style question.

This layering matches the W3C Design Tokens Community Group pattern used in exercise-03 (raw → semantic alias with `{token.path}` syntax). Keeping Figma collections 1:1 with the token layers means Style Dictionary (exercise-04) consumes them with no renaming step.

### 2.2 Modes — what belongs and what does not

A mode is a context switch that changes values without changing names. Decide by asking: *does every variable in this collection change across this axis, or only some?* If "only some," it is not a mode — it is a semantic distinction.

For Lumen (hypothetical):

| Mode axis | In Semantic? | Rationale |
|---|---|---|
| `Light` / `Dark` | Yes | Every color-role variable has a light and a dark value. Theme switch is a clean cut. |
| Density (`Comfortable` / `Compact`) | **No** | Only spacing and some sizes change. Handle via a separate size prop on components. Mixing density into color-value modes is a classic Figma Variables antipattern. |
| Platform (`Web` / `iOS`) | **No** | Different components, not just different values. Separate libraries. |
| Brand (`Lumen` / `LumenEnterprise`) | Deferred | Only introduce when the second brand actually ships. |

The resulting `Semantic` collection has exactly 2 modes (`Light`, `Dark`). The `Primitives` collection has 1 mode. Keeping mode count small is the single biggest lever on library maintainability.

### 2.3 Scoping — where each variable may be applied

Figma Variables supports scoping: a variable can be restricted to specific property types (e.g., a color variable restricted to Fills only). Use scoping as the first line of defense against misuse.

| Variable family | Scope |
|---|---|
| `Semantic / bg / *` | Frame fills, shape fills |
| `Semantic / text / *` | Text color |
| `Semantic / border / *` | Strokes |
| `Semantic / space / *` | Padding, gap, position (numeric) |
| `Semantic / radius / *` | Corner radius |
| `Primitives / color / *` | Collection-local only — never applied directly inside components |
| `Primitives / space / *` | Collection-local only |

Scoping makes misuse a visible warning at author time instead of a code-review finding later.

### 2.4 Component-set hygiene — the five rules

**Rule 1: One concept per property.** Visual kind, size, and state are separate properties. If a single variant must be pinned to achieve the look, the properties are not orthogonal.

For a Button:

- `Variant` (instance swap): `Primary | Secondary | Ghost | Destructive`
- `Size`: `sm | md | lg`
- `State`: `Default | Hover | FocusVisible | Active | Disabled | Loading`
- `IconLeading` (boolean): toggles a leading icon slot
- `IconTrailing` (boolean): toggles a trailing icon slot
- `Text` (text property, exposed): label

The variant grid is the Cartesian product of `Variant × Size × State` (4 × 3 × 6 = 72 cells). Icon toggles are booleans, not variants — they do not multiply the grid.

**Rule 2: Name variants in kebab-case or PascalCase, consistent across the library.** Match the code. If engineering uses `primary`, Figma uses `primary` — not `Primary Button` or `Btn/Primary`.

**Rule 3: Pick the default variant deliberately.** Figma uses the top-left cell of the grid as the component's instance default. Order properties so the default is the most common real usage: `Primary / md / Default`. Not `Destructive / lg / Disabled`.

**Rule 4: Cover every interactive state.** Each interactive component must have variants for `Default`, `Hover`, `FocusVisible`, `Active`, `Disabled`. Overlays additionally need `Open` / `Closed`. Toggles additionally need `Checked` / `Unchecked` / `Indeterminate`. State names must match exercise-01's state vocabulary and Radix `data-state` where applicable.

**Rule 5: Annotate accessibility properties in the component itself.** For every interactive component, add text annotations in the component frame (not in a sibling doc) naming:

- The ARIA role or Radix primitive it maps to.
- The minimum touch target (24×24 CSS pixels per WCAG 2.2 SC 2.5.8 Target Size (Minimum); 44×44 is a stronger practitioner default).
- The focus-ring token and its minimum contrast against adjacent colors (WCAG 2.2 SC 1.4.11 Non-text Contrast requires 3:1 for UI components and focus indicators).

### 2.5 Worked example — `Button` component set (Lumen)

Properties on the component set:

| Property | Type | Values | Default |
|---|---|---|---|
| `Variant` | Variant | `primary`, `secondary`, `ghost`, `destructive` | `primary` |
| `Size` | Variant | `sm`, `md`, `lg` | `md` |
| `State` | Variant | `default`, `hover`, `focus-visible`, `active`, `disabled`, `loading` | `default` |
| `IconLeading` | Boolean | — | `false` |
| `IconTrailing` | Boolean | — | `false` |
| `Label` | Text | — | `"Button"` |
| `LeadingIcon` | Instance swap | icon library | first icon |
| `TrailingIcon` | Instance swap | icon library | first icon |

Variable bindings per variant (abbreviated; semantic variables resolve differently in Light vs Dark mode):

| Variant | State | Fill | Text | Border |
|---|---|---|---|---|
| `primary` | `default` | `bg/action-primary` | `text/on-action-primary` | — |
| `primary` | `hover` | `bg/action-primary-hover` | `text/on-action-primary` | — |
| `primary` | `focus-visible` | `bg/action-primary` | `text/on-action-primary` | `border/focus-ring` + outer `outline/focus-ring-offset` |
| `primary` | `active` | `bg/action-primary-active` | `text/on-action-primary` | — |
| `primary` | `disabled` | `bg/action-disabled` | `text/on-action-disabled` | — |
| `secondary` | `default` | `bg/surface-raised` | `text/primary` | `border/default` |
| `ghost` | `default` | `transparent` | `text/primary` | — |
| `destructive` | `default` | `bg/action-destructive` | `text/on-action-destructive` | — |

Note: no raw hex, no primitive variables inside the component. Every bound value is a semantic variable, so dark mode "just works" by switching the collection mode.

### 2.6 Preview grid for library consumers

In the published library page, pin a frame per component showing:

1. The default instance (one frame, actual size).
2. The full variant grid (one row per `Variant`, one column per `State`, one block per `Size`).
3. Three "usage in context" frames (inline in a form, in a dialog footer, in a toolbar).
4. The accessibility annotation block (role, target size, focus ring, state → `data-state` mapping).
5. A "do / don't" strip with 2 real examples.

Library consumers (engineers, marketing designers, contractors) land here first. If this page does not exist, the library has not shipped.

---

## 3. Validation steps

A reviewer can validate a submitted Figma library in ~30 minutes:

1. **Collections inventory.** Open the Variables panel. Count collections. More than 3 at founding-stage scale needs a defense.
2. **Mode legality.** For every variable in `Semantic`, both modes have a value. Zero empty cells.
3. **No primitives in components.** Pick a random component instance. Open its fill → `Apply variable`. The applied variable is from `Semantic` or `Component`, never `Primitives`. Repeat on 5 random instances.
4. **Scope compliance.** For a color variable, try to apply it to padding. Scoping should prevent it. For a space variable, try to apply it to fill. Scoping should prevent it.
5. **Property orthogonality.** Open the component set's Properties panel. No property smuggles two concerns (`variant="primary-disabled"` is a failure).
6. **Variant grid completeness.** `Default | Hover | FocusVisible | Active | Disabled` all exist for every interactive component. Missing `FocusVisible` is the most common fail.
7. **Default variant.** Instance-dropping the component produces `primary / md / default` (or equivalent "most common real use"). Not an exotic combination.
8. **Dark-mode correctness.** Switch the semantic collection to `Dark`. The component should re-render without any manual override. If a variant still shows the light background, a raw hex leaked in.
9. **Annotation presence.** Each interactive component has a visible annotation block (role, target size, focus ring, data-state mapping). Hidden annotations in a sibling doc do not count.
10. **Preview page.** The library has a published preview frame per component. Variant grid is complete; "usage in context" frames exist.

Pass: 1–8 green. 9–10 may be weak but present.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Collections** — Primitives / Semantic (/ Component) structure, documented | |
| ★2 | **Modes** — Light / Dark only in Semantic; density / platform not misused as a mode | |
| 3 | **Aliasing** — semantics alias primitives, components bind semantics only | |
| ★4 | **Scoping** — color variables restricted to fills/strokes/text; space to numerics | |
| ★5 | **Property orthogonality** — variant / size / state are separate properties | |
| ★6 | **Full state coverage** — `default / hover / focus-visible / active / disabled` for interactives | |
| 7 | **Default variant** is the most common real usage | |
| 8 | **Naming parity with code** — variant names match how engineering writes them | |
| 9 | **Accessibility annotations** — role, target size, focus ring documented on the component | |
| 10 | **Preview page** — grid, in-context frames, do/don't strip, data-state mapping | |

Scoring: 0 on any ★ → fail. Otherwise 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Using modes for non-mode axes.** Density, platform, or brand jammed into modes creates N× the maintenance cost because most variables do not actually change across those axes. Density belongs on component props; platform belongs in a separate library; brand belongs in a separate collection with its own semantic set.
2. **Components binding primitives directly.** `Button` fill = `gray/900` ties the library to one palette. The component must bind `bg/action-primary`, whose value resolves to `gray/900` *in this mode* and something else in another.
3. **Missing focus-visible variant.** Teams ship Default/Hover/Active/Disabled and forget FocusVisible. Result: keyboard users have no visible indication of focus. WCAG 2.2 SC 2.4.7 Focus Visible is a Level AA requirement.
4. **State smuggled into variant.** `Variant: PrimaryDisabled` is unreachable composition — you cannot be "Primary and Hover" without duplicating the whole axis. Keep `Variant` and `State` as separate properties.
5. **Default variant is exotic.** Instance-dropping a Button should give a sensible primary medium default. If it gives Destructive lg Loading, the component set grid order is wrong.
6. **Naming drift from code.** Figma `Btn / Primary / Large` + code `Button variant="primary" size="lg"` means handoff is a translation step. Choose one spelling; use it in both places.
7. **Annotations in a sibling doc.** The role / target size / focus ring belong *in the component frame* where the next designer sees them. A separate Notion doc rots inside a quarter.
8. **Variable name salad.** `btn-primary-background-color-default` is not a semantic variable — it is a value with a long name. Cut: `bg/action-primary` (role) + variant + state lookup does the rest.
9. **Unscoped variables.** A color variable scoped to "All" will be offered on padding dropdowns. Users will apply it. Scope at creation; do not fix it later.
10. **"We'll clean this up before engineering adopts it."** Hygiene debt compounds on every added component. Clean per-component as it is published, not in a Q3 remediation project.
11. **Treating the Figma library as the source of truth for tokens.** The repository of record is the W3C-format tokens file (exercise-03). Figma Variables mirror that file. If Figma and the tokens file disagree, the file wins.

---

## 6. References

### Official standards and specifications

- **W3C Design Tokens Community Group — format specification.** Collection / alias / value semantics mirrored by the Figma collection structure above. <https://tr.designtokens.org/format/>
- **WCAG 2.2** — W3C Recommendation, October 2023. SC 1.4.11 Non-text Contrast (3:1 for UI components and focus indicators), SC 2.4.7 Focus Visible, SC 2.5.8 Target Size (Minimum) — all applied directly in the component annotation block. <https://www.w3.org/TR/WCAG22/>
- **WAI-ARIA 1.2** — authoring states referenced in annotation blocks. <https://www.w3.org/TR/wai-aria-1.2/>

### Project documentation

- **Figma — Variables, modes, and scoping.** Consult Figma's Help Center documentation for the current UI around collections, modes, and variable scoping. Figma documentation is authoritative on what Figma supports. <https://help.figma.com/>
- **Figma — Component properties and variants.** Figma's Help Center is authoritative on variant properties, instance swap, and boolean properties used throughout this solution.
- **Radix UI Primitives** — `data-state` attribute conventions referenced in annotation blocks. <https://www.radix-ui.com/primitives>

### Relationship to AI-RMF / OWASP / ATLAS

- **NIST AI Risk Management Framework (AI RMF 1.0)** — MAP 3.4 (traceability) motivates the "annotation in the component frame" rule: downstream review of AI products needs to see the accessibility and semantic contract next to the artifact, not in a parallel document that drifts. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — not primary drivers of Figma Variables hygiene, but referenced for the AI-specific components (`AIMessage`, `AICitationChip`) whose variant grids must cover streaming, error, and stopped states. <https://owasp.org/www-project-machine-learning-security-top-10/> <https://atlas.mitre.org/>

### Local exercise context

- "Lumen" is a hypothetical founding-stage product used only to make the example concrete. Variable names, token roles, and grid sizes are illustrative patterns, not product-specific recommendations.
- The "3 collections at founding-stage scale" rule-of-thumb is a practitioner recommendation to keep maintenance tractable; larger systems split further.
