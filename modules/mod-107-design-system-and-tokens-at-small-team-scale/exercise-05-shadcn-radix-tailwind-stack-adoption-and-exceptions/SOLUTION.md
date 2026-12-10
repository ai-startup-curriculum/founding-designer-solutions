# exercise-05: shadcn + Radix + Tailwind Stack Adoption and Exceptions — Reference Solution

> Module: `mod-107-design-system-and-tokens-at-small-team-scale`
> Exercise: Decide how a founding-stage team adopts the shadcn + Radix + Tailwind stack, write the adoption contract, and specify the exception policy for when to deviate.

---

## 1. Solution overview

The stack this exercise names — **Tailwind CSS** (utility classes bound to design tokens), **Radix UI Primitives** (headless, accessible component logic), and **shadcn/ui** (a library of unstyled component recipes copied into the repo as source code, built on Radix + Tailwind) — has become a widely-adopted path for founding-stage teams shipping React web apps. It offers two unusual properties that matter at small-team scale:

1. **Accessibility is inherited, not built.** Radix primitives implement the keyboard, focus, and ARIA semantics required by WAI-ARIA 1.2 and WCAG 2.2. A team adopting Radix does not re-derive focus trapping, dialog roles, or roving tab index.
2. **The component library is source-in-repo, not an npm dependency.** shadcn's distinguishing feature is that its CLI copies component source files into your project. The team owns those files and can edit them — but ownership comes with a maintenance obligation.

This solution delivers:

- An **adoption contract** (what the team commits to, what it does not).
- A **component source-of-truth matrix** (which layer owns which concern).
- An **exception policy** (when to deviate from the stack, and how).
- A **worked example** of adopting a shadcn Dialog, token-binding it, and logging one legitimate exception.
- A rubric and common-mistakes list.

Worked scenario (hypothetical): **Lumen**, a founding-stage AI coding-assistant product on React/Next.js.

---

## 2. Worked answer or implementation

### 2.1 Adoption contract — the commits the team is making

A one-page contract reviewed by designer + engineer at adoption time and re-reviewed every 6 months. All entries are explicit — "we will" or "we will not."

**Scope.**

- The stack applies to the web application and the marketing site. Not to transactional email templates (plain HTML + inline CSS) or the brand print pack.

**Tailwind.**

- We will configure Tailwind via the generated preset from exercise-04 (`@lumen/design-tokens/build/tailwind/preset.cjs`).
- We will **not** declare colors, spacing, radii, font sizes, font weights, or shadows in the app's `tailwind.config.js`. The preset is the only source.
- We will enable `@tailwindcss/forms` and `@tailwindcss/typography` only after reviewing their default output against our tokens. Overrides go in the preset, not the app config.
- We will not use arbitrary values (`bg-[#2563EB]`) in product code. Arbitrary values in marketing code require a comment linking to the Jira / Linear ticket and a date at which the arbitrary value gets promoted to a token.

**Radix UI Primitives.**

- We will use Radix primitives for: Dialog, AlertDialog, Popover, Tooltip, DropdownMenu, Select, Checkbox, RadioGroup, Switch, Tabs, Toast, Accordion, Toggle, ToggleGroup, Slider, Progress, AspectRatio.
- We will not re-implement accessibility behavior that a Radix primitive already provides.
- We will not consume Radix's styled distribution; only the headless `@radix-ui/react-*` primitives.

**shadcn/ui.**

- We will copy shadcn recipes into `src/ui/` using the shadcn CLI, and we will edit them freely.
- We will replace every raw Tailwind color / spacing / radius in the shadcn recipe with a token-bound Tailwind utility before the file is merged. (A shadcn recipe out of the box uses `bg-primary`, `text-primary-foreground`, etc.; those names stay but their values come from our preset.)
- We will write component tests before merging a shadcn-based component (see 2.4 for the minimum coverage).
- We will treat shadcn's upstream updates as *reference*, not as pullable. We apply them by diff, not by overwrite.

**Out-of-stack UI.**

- Drag-and-drop: `dnd-kit` (Radix has no DnD primitive).
- Rich text editing: `Tiptap` (Radix has no editor primitive).
- Charts: `visx` or `Recharts` (Radix has no chart primitive).
- Any other library introduction requires a written exception (see 2.3).

### 2.2 Source-of-truth matrix

| Concern | Owner (layer) | Why |
|---|---|---|
| Color values, spacing scale, radii, font sizes | `tokens.json` (DTCG) | Single source; feeds Figma, CSS, Tailwind |
| CSS variable declarations | Style Dictionary pipeline → `tokens.css` | Generated, not hand-written |
| Tailwind theme (colors, spacing, radius, font) | Style Dictionary preset → `preset.cjs` | Generated from tokens |
| Component DOM structure | shadcn recipe in `src/ui/*.tsx` | Owned in-repo; editable |
| Component keyboard/ARIA behavior | Radix primitive | Inherited; do not re-implement |
| Component visual state (hover/focus/active/disabled) | `src/ui/*.tsx` using Tailwind utilities bound to tokens | Edited in one place |
| Interaction choreography (open/close, mode switch) | shadcn/Radix primitive | Inherited; override only via Radix-provided APIs |
| Icon set | `lucide-react` (shadcn default) | Already integrated; swap requires exception |

### 2.3 Exception policy — when to deviate, and how

Adoption contracts without exception policies turn into shadow policies. The team deviates anyway; nobody writes it down. The exception policy makes deviation legitimate but legible.

**When an exception is justified (any one of):**

1. **Primitive gap.** No Radix primitive exists for the pattern (e.g., color picker, DnD, Mentions). Use a vetted alternative; the choice is documented.
2. **Primitive mismatch.** Radix primitive exists but its behavior does not cover the product's workflow (e.g., needs non-standard keyboard semantics tied to AI workflow — see 2.5).
3. **Accessibility requirement cannot be met by the stack.** This should be rare; log it loudly if encountered.
4. **Performance budget.** The Radix / shadcn pattern exceeds a measured budget (bundle size or render cost). Measurement precedes the exception.
5. **Brand / interaction requirement.** The stack can meet the requirement but only at higher cost than a custom build. Rare at founding stage; requires explicit sign-off.

**What an exception must include (filed as an ADR in `docs/adr/`):**

- **Primitive or rule being deviated from.** ("We are not using Radix Dialog for the AI chat message detail view.")
- **Reason (one of the five above).** With evidence — not opinion.
- **Alternative chosen.** Library name + version, or custom implementation plan.
- **Accessibility coverage plan.** Which WCAG SCs the alternative must meet; how they will be tested. For an interactive primitive: keyboard trap behavior, focus management on open/close, ARIA labelling, dismissal behavior.
- **Re-entry trigger.** What would cause us to return to the stack. ("When Radix ships a stable `Mentions` primitive, we re-evaluate within 2 sprints.")
- **Owner + date.**

**Approval.** One founding designer + one engineer. Not a committee.

### 2.4 Minimum test coverage for a shadcn-based component

Every shadcn-based primitive in `src/ui/` ships with:

- **Render test.** Mounts with default props.
- **Prop surface test.** Each variant / size renders without errors.
- **Keyboard test.** Interactive primitives: Tab navigates in, Shift+Tab out; Space / Enter activates; Escape dismisses (for overlays); Arrow keys navigate (for menus / tabs / radiogroups). Use `@testing-library/user-event`.
- **ARIA state test.** Open/close transitions flip `data-state` on the right element (Radix does this; the test asserts we did not remove it).
- **Focus test.** Opening an overlay moves focus into the overlay; closing returns focus to the trigger.

If Radix already provides the behavior, the test asserts it; the test is still ours.

### 2.5 Worked example — adopting the shadcn Dialog

**Step 1: Install.** Run the shadcn CLI to copy `dialog.tsx` into `src/ui/`. The file imports from `@radix-ui/react-dialog`.

**Step 2: Token-bind.** Replace shadcn's default Tailwind utilities with our token-backed utilities:

| Default shadcn class | Replaced with | Reason |
|---|---|---|
| `bg-background` | `bg-surface` | Our token names use `bg-surface`, not `bg-background`, per exercise-01 naming |
| `text-foreground` | `text-primary` | Same |
| `border-border` | `border-default` | Same |
| `rounded-lg` | `rounded-surface` | Rounded surface is a semantic radius in our tokens |
| `shadow-lg` | `shadow-lg` | Our preset emits `shadow-lg` from the `shadow.lg` composite |

No raw hex, no un-tokened radius, no shadow value inline.

**Step 3: Test.**

```tsx
// src/ui/__tests__/Dialog.test.tsx
test('opens with Enter on trigger and traps focus', async () => {
  const user = userEvent.setup();
  render(<Example />);
  const trigger = screen.getByRole('button', { name: /open/i });
  trigger.focus();
  await user.keyboard('{Enter}');
  expect(screen.getByRole('dialog')).toBeInTheDocument();
  expect(screen.getByRole('dialog')).toHaveFocus();
  await user.tab();
  expect(screen.getByRole('button', { name: /close/i })).toHaveFocus();
});

test('closes on Escape and returns focus to trigger', async () => {
  const user = userEvent.setup();
  render(<Example />);
  const trigger = screen.getByRole('button', { name: /open/i });
  await user.click(trigger);
  await user.keyboard('{Escape}');
  expect(screen.queryByRole('dialog')).not.toBeInTheDocument();
  expect(trigger).toHaveFocus();
});
```

**Step 4: Annotate accessibility.** In `src/ui/Dialog.tsx`, keep (and extend) the header comment documenting:

- Underlying primitive: `@radix-ui/react-dialog`.
- WCAG: SC 2.1.2 No Keyboard Trap (focus trapping is correct — modal stays, Escape returns), SC 2.4.11 Focus Not Obscured, SC 1.4.11 Non-text Contrast on border tokens.
- Inherited `aria-labelledby` and `aria-describedby` wiring.

**Step 5: Log a legitimate exception for AI chat detail.**

AI chat has a message-detail panel that can be opened from within the chat. It is semantically a side-panel, not a modal (does not steal focus from the main chat input; must not scroll-lock the page; must allow continued streaming in the background). Radix Dialog, which locks focus and body scroll by default, is the wrong primitive. Exception ADR records:

```
# ADR-012: Use Radix Popover (not Dialog) for AI chat message detail panel

Context:
- Users open the AI message detail from a citation chip while streaming is ongoing.
- Focus must remain in the chat input; background streaming must be visible.
- Dialog locks focus into the dialog and scroll-locks the body. Wrong behavior here.

Decision:
- Use Radix Popover for the message detail panel.
- Pattern is an "interactive surface" not a modal.
- Accessibility:
  - Trigger is a focusable citation chip with `aria-haspopup="dialog"` deliberately NOT set.
  - Popover content has role="region" and aria-label="Citation detail".
  - Dismissal: Escape closes, click-outside closes, closing returns focus to the chip.

Re-entry: if the UX ever needs blocking modal behavior for this surface,
switch to Dialog — but re-test that streaming continues visibly in background.

Owner: J. Ferguson   Date: 2026-12-08
```

That ADR is not a defeat; it is the adoption policy working. The team deviates deliberately, with a reason that will survive personnel turnover.

---

## 3. Validation steps

A reviewer can validate the adoption in ~30 minutes:

1. **Contract exists.** `docs/design-system/stack-adoption.md` is checked in, dated, and signed by designer + engineer.
2. **Preset is the only Tailwind source.** `cat tailwind.config.js` references `@lumen/design-tokens/.../preset.cjs` and does not declare `theme.colors`, `theme.spacing`, etc.
3. **No raw palette in components.** `grep -rE "#[0-9A-Fa-f]{6}" src/ui src/components` returns zero (or every result is in a comment explaining why).
4. **No arbitrary Tailwind values in product code.** `grep -r "bg-\[" src/` returns zero in product directories.
5. **Radix is the overlay source.** Every Dialog/Popover/Tooltip/Menu in `src/ui/` imports from `@radix-ui/react-*`.
6. **Keyboard tests exist for every interactive primitive** in `src/ui/`.
7. **Focus tests exist for every overlay.**
8. **Token-bound classes used in shadcn recipes.** Spot-check one shadcn primitive; no `bg-background` or `rounded-lg` literal left from the upstream default — all replaced.
9. **Exception ADRs filed.** `ls docs/adr/` returns entries for every out-of-stack UI library.
10. **Upstream drift awareness.** The team has documented the shadcn commit/version they copied from, so future shadcn updates can be diffed rather than overwritten.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Adoption contract exists**, dated, signed by designer + engineer | |
| ★2 | **Tailwind preset is the only source** of colors / spacing / radii / font / shadow | |
| ★3 | **Radix primitives used** for every overlay, menu, toggle, tabs, slider, progress | |
| ★4 | **shadcn recipes token-bound** before merge (no raw palette, no un-tokened radius) | |
| 5 | **Exception policy** exists; every deviation has an ADR with the required fields | |
| ★6 | **Keyboard + focus tests** exist for every interactive primitive | |
| 7 | **Icons / DnD / rich text / charts** choices are explicit, not improvised | |
| 8 | **Upstream drift** — team records which shadcn / Radix / Tailwind version was used | |
| 9 | **Source-of-truth matrix** is checked in and current | |
| 10 | **Review cadence** (re-review contract every 6 months) is scheduled | |

Scoring: 0 on any ★ → fail. Otherwise 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Treating shadcn as an npm dependency.** shadcn is explicitly a source-copy pattern. Adding `shadcn-ui` as a package dependency and importing from it misses the point — the team cannot evolve the component without a fork. Fix: use the CLI, commit the output, edit freely.
2. **Not token-binding shadcn defaults.** Upstream shadcn uses generic Tailwind class names (`bg-primary`, `text-primary-foreground`). They work out of the box only if the project's Tailwind config uses the same names. Fix: either match shadcn's name set in the preset, or replace the classes in the copied recipe at adoption time.
3. **Double-declaring Tailwind theme.** The preset says one thing; the app `tailwind.config.js` adds a sibling `theme.colors` block and silently overrides. Fix: the app config contains only `presets`, `content`, and app-specific plugins — nothing in `theme`.
4. **Re-implementing Radix behavior.** A team builds its own custom `Dropdown` because "Radix was too opinionated." Months later, keyboard tests reveal missing roving tab index, missing Escape handling, missing aria-activedescendant. Fix: start from the Radix primitive; override styles, not behavior.
5. **Skipping the exception policy.** The team adds Tiptap, dnd-kit, Recharts, Mantine (?!) one at a time with no ADR. Stack sprawls; the next hire cannot find authoritative patterns. Fix: one ADR per out-of-stack library, with a re-entry trigger.
6. **Overwriting the shadcn recipe on upstream update.** Teams `shadcn-ui add dialog --force` and blow away their customizations. Fix: treat upstream as reference; apply changes by diff.
7. **Arbitrary Tailwind values in product code.** `bg-[#2563EB]` means the color has escaped the token system. Fix: either promote the value to a token or pin it to a ticket + date.
8. **Forgetting the marketing site.** Marketing pages often adopt the stack last, develop their own patterns, and diverge. Fix: contract names marketing in scope on day one.
9. **Mixing Radix primitives with a different headless library.** Each headless library has its own event model; mixing causes subtle focus bugs. Fix: one headless layer per project.
10. **Not writing focus-return tests.** The most common Dialog / Popover bug is that focus goes to body on close instead of the trigger. WCAG 2.2 does not call this out by SC number, but it is a well-known keyboard-usability failure. Always test.
11. **Treating the exception ADR as paperwork.** Teams write the ADR, then stop re-reading it; the "re-entry trigger" never fires. Fix: put the review date on the team's quarterly design-system calendar.

---

## 6. References

### Official standards and specifications

- **WCAG 2.2** — W3C Recommendation, October 2023. Primary standard for the accessibility behaviors Radix primitives implement and the team inherits. <https://www.w3.org/TR/WCAG22/>
- **WAI-ARIA 1.2** — roles / states / properties referenced in overlay annotations and in Radix primitive behavior. <https://www.w3.org/TR/wai-aria-1.2/>
- **ARIA Authoring Practices Guide (APG)** — patterns referenced by Radix for Dialog, Combobox, Menu, Tabs, Accordion, etc. <https://www.w3.org/WAI/ARIA/apg/patterns/>

### Project documentation

- **Radix UI Primitives.** Authoritative for primitive APIs, `data-state` attributes, and accessibility behavior cited above. <https://www.radix-ui.com/primitives>
- **shadcn/ui.** Authoritative for the copy-into-repo adoption model and the component recipes. <https://ui.shadcn.com/>
- **Tailwind CSS.** Authoritative for presets, `theme.extend`, utility-class resolution. <https://tailwindcss.com/docs>
- **@testing-library/user-event.** Authoritative for keyboard test idioms. <https://testing-library.com/docs/user-event/intro>

### Relationship to AI-RMF / OWASP / ATLAS

- **NIST AI Risk Management Framework (AI RMF 1.0)** — MAP 3.4 (traceability) motivates the exception-ADR requirement: deviations from the stack must be legible to future reviewers, not implicit. GOVERN 3.2 (roles and authority) motivates the "one designer + one engineer approve" rule. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — informs AI-specific UI primitives (chat detail panel example) by surfacing that output-handling and provenance UI must not be bolted on to generic Dialog/Popover without testing the behavioral difference (modal vs. non-modal while streaming). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — referenced for threat-modeling of AI features that reach the UI. Not directly load-bearing on stack adoption, but relevant when deciding whether a custom AI widget needs its own accessibility and provenance test suite outside the shadcn recipe set. <https://atlas.mitre.org/>

### Local exercise context

- "Lumen" is a hypothetical founding-stage AI product used to make the adoption contract concrete. Library versions, directory names, and ticket conventions are illustrative.
- The "one designer + one engineer approve" rule, the 6-month contract re-review, and the specific out-of-stack library choices (dnd-kit, Tiptap, visx, Recharts, lucide-react) are practitioner recommendations widely used in founding-stage React teams, not standards.
