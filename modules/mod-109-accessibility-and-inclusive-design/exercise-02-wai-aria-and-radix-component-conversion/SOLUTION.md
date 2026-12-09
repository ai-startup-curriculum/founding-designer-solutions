# exercise-02: WAI-ARIA and Radix Component Conversion — Reference Solution

> Module: `mod-109-accessibility-and-inclusive-design`
> Exercise: Take an inaccessible custom component used in the product and
> convert it two ways — once by hand using WAI-ARIA 1.2 primitives, once
> by composing Radix UI primitives — and defend which version ships.

> Source policy note: this is an **implementation exercise**. The ARIA
> semantics below are canonical per the W3C WAI-ARIA 1.2 Recommendation
> and the ARIA Authoring Practices Guide (APG); see
> [References](#6-references). Radix UI is a practitioner library (not a
> W3C standard); it is used here as an implementation example, with the
> ARIA semantics it produces traceable to the APG patterns. The *Harbor*
> UI context is a hypothetical fixture.

---

## 1. Solution overview

Most "accessible component libraries" ship either:

- **Primitives you assemble** (Radix UI, React Aria, Headless UI): give
  you keyboard, focus management, ARIA wiring; you own the markup and
  the styling.
- **Full components with styles** (shadcn/ui on top of Radix; Chakra,
  Mantine): give you the primitive plus a styled shell.

Writing ARIA by hand is still a required founding-designer skill —
primitives cover ~80% of patterns, but AI product surfaces (streaming
output, confidence chips, model-action approvals) frequently lack a
drop-in primitive and must be composed. This exercise forces that
conversion both ways so the learner understands what the library is
doing underneath.

**Deliverable: three artefacts for one target component.**

1. **Before (inaccessible original)** — the shipping component as-is,
   with annotated accessibility failures mapped to WCAG success criteria.
2. **After, hand-authored ARIA** — same component, rebuilt with WAI-ARIA
   1.2 attributes, keyboard interaction, and focus management by hand.
3. **After, Radix-based** — same component, rebuilt by composing Radix
   UI primitives.
4. **Ship decision note** — which version ships, why, and the review
   trigger that would reopen the decision.

**Target component in the worked example:** the **classification filter
chip group** on Harbor's inbox view. Users toggle "Needs your eyes,"
"Digest," and "Archive" to filter mail; multiple filters can be active.
The shipping version is a `<div>` of clickable `<span>` chips with
colour-only selected state. It fails `2.1.1`, `1.4.1`, `4.1.2`, and
`4.1.3`.

**ARIA pattern selected:** **Toolbar** with **toggle buttons**
(APG `toolbar` pattern + `button` with `aria-pressed`). Rationale in
§2.1.

---

## 2. Implementation — Worked answer (filter chip group)

### 2.1 Choosing the ARIA pattern

Options considered:

| Pattern | Fits? | Rejected because |
|---|---|---|
| **Listbox** (single/multi-select) | Partial | Listbox is for selecting from a set of options that are then *consumed* (form submission, read-back). Filter chips mutate a view directly; the listbox semantic reads as "waiting for commit" to screen-reader users. |
| **Tablist** | No | Tabs show one panel at a time; multiple filters can be active. Tabs are a single-selection pattern. |
| **Checkbox group** | Candidate | Semantically correct for "0..n of these are on" with no commit step. Readable by screen readers. Loses the "chip" visual affordance that marketing wants. |
| **Toolbar with toggle buttons** | **Selected** | Multiple independent toggles; each button announces pressed/unpressed state via `aria-pressed`; arrow-key navigation is a toolbar convention; chip affordance is preserved. |

The hand-authored and Radix versions both implement **toolbar + toggle
buttons**.

### 2.2 Before (inaccessible)

```tsx
// Before.tsx — the shipping version. Fails 2.1.1, 1.4.1, 4.1.2, 4.1.3.
export function FilterChips({ filters, active, onChange }) {
  return (
    <div className="chip-row">
      {filters.map((f) => (
        <span
          key={f.id}
          className={`chip ${active.has(f.id) ? "chip--on" : ""}`}
          onClick={() => onChange(f.id)}
        >
          {f.label}
        </span>
      ))}
    </div>
  );
}
```

Annotated failures:

- **`2.1.1 Keyboard`** (Level A) — `<span>` is not focusable; no Tab
  entry, no Enter/Space activation.
- **`4.1.2 Name, Role, Value`** (Level A) — No role: screen readers
  announce "Needs your eyes" as text, not as a control; no on/off state.
- **`1.4.1 Use of Color`** (Level A) — `chip--on` differs from `chip`
  only by background hue; no icon, no label change.
- **`4.1.3 Status Messages`** (Level AA) — Toggling a filter changes
  the mail list; no `aria-live` region announces the resulting count.
- **`2.4.7 Focus Visible`** (Level AA) — No focus style (because the
  element can't be focused).
- **`2.5.8 Target Size (Minimum)`** (Level AA, WCAG 2.2) — Chips render
  at 20×24 with 4px gaps; below the 24×24 minimum.

### 2.3 After, hand-authored ARIA

```tsx
// After.hand.tsx
import { useRef, useState, useCallback, useId } from "react";

type Filter = { id: string; label: string };

export function FilterChipsHand({
  filters,
  active,
  onChange,
  onResultCountChange,
}: {
  filters: Filter[];
  active: Set<string>;
  onChange: (id: string) => void;
  onResultCountChange?: (count: number) => void;
}) {
  const toolbarId = useId();
  const btnRefs = useRef<Array<HTMLButtonElement | null>>([]);
  const [focusIdx, setFocusIdx] = useState(0);

  // Roving tabindex: one toggle at tabindex=0, others at -1. Arrow keys move.
  const onKeyDown = useCallback(
    (e: React.KeyboardEvent, i: number) => {
      const last = filters.length - 1;
      let next = i;
      if (e.key === "ArrowRight") next = i === last ? 0 : i + 1;
      else if (e.key === "ArrowLeft") next = i === 0 ? last : i - 1;
      else if (e.key === "Home") next = 0;
      else if (e.key === "End") next = last;
      else return;
      e.preventDefault();
      setFocusIdx(next);
      btnRefs.current[next]?.focus();
    },
    [filters.length]
  );

  return (
    <div
      role="toolbar"
      aria-label="Mail filters"
      aria-controls={`${toolbarId}-results`}
      className="chip-row"
    >
      {filters.map((f, i) => {
        const pressed = active.has(f.id);
        return (
          <button
            key={f.id}
            ref={(el) => (btnRefs.current[i] = el)}
            type="button"
            aria-pressed={pressed}
            tabIndex={i === focusIdx ? 0 : -1}
            onClick={() => onChange(f.id)}
            onKeyDown={(e) => onKeyDown(e, i)}
            className={`chip ${pressed ? "chip--on" : ""}`}
          >
            <span aria-hidden="true" className="chip__icon">
              {pressed ? "●" : "○"}
            </span>
            {f.label}
          </button>
        );
      })}
    </div>
  );
}

// Elsewhere in the inbox view: a persistent status region that receives
// the count update after filtering. Rendered once per page, text updated.
export function FilterStatus({ id, count }: { id: string; count: number }) {
  return (
    <div id={id} role="status" aria-live="polite" className="sr-only">
      {count === 0
        ? "No mail matches the selected filters."
        : `${count} mail items match.`}
    </div>
  );
}
```

Key decisions:

- **`role="toolbar"`** on the container with `aria-label`. Toolbar is the
  APG pattern for a group of controls that act as a unit.
- **`<button type="button">`** instead of `<div>` — native keyboard and
  role.
- **`aria-pressed`** carries toggle state. On/off is announced on every
  focus and state change.
- **Roving tabindex** so Tab moves past the whole toolbar; arrow keys
  move within. This is the APG recommendation for toolbar.
- **Visible affordance** (filled vs. hollow dot) that is not colour,
  marked `aria-hidden` because the state is already carried by
  `aria-pressed`.
- **`role="status" aria-live="polite"`** region (persistent, rendered
  once) announces the result count without stealing focus. The toolbar
  references it via `aria-controls`.
- **CSS floor:** each button must render ≥ 24×24 CSS pixels for
  `2.5.8`, and the focus outline must have 3:1 contrast against the
  surface for `1.4.11`.

### 2.4 After, Radix-based

```tsx
// After.radix.tsx
import * as Toolbar from "@radix-ui/react-toolbar";
import { useId } from "react";

export function FilterChipsRadix({
  filters,
  active,
  onChange,
  resultCount,
}: {
  filters: { id: string; label: string }[];
  active: Set<string>;
  onChange: (next: string[]) => void;
  resultCount: number;
}) {
  const statusId = useId();
  return (
    <>
      <Toolbar.Root
        aria-label="Mail filters"
        aria-controls={statusId}
        className="chip-row"
      >
        <Toolbar.ToggleGroup
          type="multiple"
          value={Array.from(active)}
          onValueChange={onChange}
        >
          {filters.map((f) => (
            <Toolbar.ToggleItem key={f.id} value={f.id} className="chip">
              <span aria-hidden="true" className="chip__icon">
                {active.has(f.id) ? "●" : "○"}
              </span>
              {f.label}
            </Toolbar.ToggleItem>
          ))}
        </Toolbar.ToggleGroup>
      </Toolbar.Root>

      <div id={statusId} role="status" aria-live="polite" className="sr-only">
        {resultCount === 0
          ? "No mail matches the selected filters."
          : `${resultCount} mail items match.`}
      </div>
    </>
  );
}
```

What Radix does for you (verifiable by inspecting the rendered DOM):

- Applies `role="toolbar"` and the `aria-label` you pass through.
- `Toolbar.ToggleGroup type="multiple"` wires each child as a toggle; on
  item render, Radix emits `aria-pressed` (actually implemented via
  `data-state` + `[aria-pressed]` on the underlying button element,
  matching APG semantics).
- Manages roving tabindex and arrow-key navigation (orientation-aware,
  Home/End).
- Preserves `onKeyDown` composability if you need to layer additional
  handlers.
- Delegates visual styling to you entirely — Radix ships zero styles.

What Radix does **not** do:

- Guarantee `2.5.8 Target Size (Minimum)` — that is a CSS obligation
  on your chip class.
- Guarantee `1.4.1 Use of Color` — you still have to render a non-colour
  affordance; the filled/hollow dot is your responsibility.
- Guarantee `4.1.3 Status Messages` — Radix does not render the live
  region for you; you render it and update its text.
- Guarantee `1.4.11` focus-outline contrast — again, your CSS.

### 2.5 Ship decision note

> **Decision:** Ship the **Radix version**.
> **Rationale:**
> 1. **Correctness surface area.** Hand-authored toolbar + roving
>    tabindex is a known-tricky pattern. Radix's implementation is
>    tested against the APG and used by many production apps; our
>    one-off version will regress the first time a junior engineer
>    changes the keyboard handler.
> 2. **Composability with other components.** Harbor's command bar,
>    quick-action menu, and settings panel also need toolbar / menu /
>    dialog primitives. Standardising on Radix pays off across
>    components.
> 3. **Zero styling surface.** Radix emits no styles; we keep full
>    control over the chip look-and-feel and the mod-106 colour
>    tokens.
> 4. **Testing.** Our Playwright accessibility tests exercise the
>    APG keyboard model; Radix's implementation passes it today.
>
> **Reopen trigger:** If we need a chip behaviour Radix does not
> expose (e.g., chip reordering via drag+drop), revisit whether we
> wrap Radix or hand-author that specific variant.
>
> **Non-negotiable in either case:** the `role="status"` live region
> and the filled/hollow dot icon ship with the chip — neither is
> provided by Radix, both are required by WCAG.

---

## 3. Validation steps

Keyboard-and-AT walkthrough for either version. The identical pass
expectations apply.

1. **Keyboard reach.** `Tab` from the preceding control. Focus lands
   on the first chip (the one with `tabIndex={0}`). The whole toolbar
   is one Tab stop.
2. **Keyboard navigation within.** `ArrowRight` / `ArrowLeft` move
   focus between chips; `Home` / `End` jump to first / last. `Tab`
   moves past the toolbar.
3. **Toggle.** With focus on a chip, `Space` and `Enter` toggle its
   pressed state. The chip's visible dot flips filled ↔ hollow.
4. **Screen-reader announce.** NVDA + Firefox: focus on chip →
   *"Mail filters toolbar, Needs your eyes, toggle button, not
   pressed"*. Press Space → *"pressed"* (NVDA will often say "on" /
   "off" depending on speech dictionary).
5. **Status announce.** After toggling, NVDA reads the live region:
   *"12 mail items match."* VoiceOver + Safari will echo the same.
6. **Non-colour affordance.** Open Chrome DevTools → Rendering →
   "Emulate vision deficiencies: Achromatopsia." Pressed vs. unpressed
   is still distinguishable (filled vs. hollow dot).
7. **Target size.** Inspect each chip; `getBoundingClientRect()`
   reports ≥ 24×24 CSS px.
8. **Focus outline.** Tab to chip; outline is drawn and meets 3:1
   against the adjacent surface (check with DevTools Color inspector).
9. **High contrast.** Enable Windows High Contrast Mode (or
   `forced-colors: active` in DevTools emulation); chip outlines and
   state markers remain visible.
10. **No reduced-motion regression.** With `prefers-reduced-motion:
    reduce`, chip press-animations are suppressed or minimal; no
    content starts or stops moving unexpectedly.

### Automated check (both versions)

```tsx
// vitest + testing-library + @axe-core/react
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { axe } from "jest-axe";
import { FilterChipsRadix } from "./After.radix";

test("filter chips meet APG toolbar semantics and axe rules", async () => {
  const user = userEvent.setup();
  const onChange = vi.fn();
  render(
    <FilterChipsRadix
      filters={[
        { id: "eyes", label: "Needs your eyes" },
        { id: "digest", label: "Digest" },
        { id: "archive", label: "Archive" },
      ]}
      active={new Set(["eyes"])}
      onChange={onChange}
      resultCount={12}
    />
  );
  const toolbar = screen.getByRole("toolbar", { name: "Mail filters" });
  expect(toolbar).toBeInTheDocument();

  const btns = screen.getAllByRole("button");
  expect(btns).toHaveLength(3);
  expect(btns[0]).toHaveAttribute("aria-pressed", "true");

  await user.tab();
  expect(btns[0]).toHaveFocus();
  await user.keyboard("{ArrowRight}");
  expect(btns[1]).toHaveFocus();
  await user.keyboard(" ");
  expect(onChange).toHaveBeenCalled();

  const results = await axe(document.body);
  expect(results.violations).toEqual([]);
});
```

`axe` will not catch `1.4.1` by itself (axe cannot see "colour is the
only signal") — the filled/hollow dot is a manual concern. `axe` **will**
catch missing `aria-label` on the toolbar, missing `aria-pressed`, and
target-size violations at browser rendering time.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **ARIA pattern explicitly chosen** from the APG with a rejection note on alternatives | |
| ★2 | **Hand-authored version** uses the correct role and attributes (`role="toolbar"`, `aria-label`, `aria-pressed`, roving `tabindex`) | |
| ★3 | **Radix version** composes the correct primitives (`Toolbar.Root` + `Toolbar.ToggleGroup type="multiple"`) and surfaces the ARIA attributes in the DOM | |
| ★4 | **Keyboard model** implemented: Tab in/out, arrow navigation, Home/End, Space/Enter toggle | |
| ★5 | **Non-colour affordance** present for toggle state (icon shape, text, or glyph) — `1.4.1` | |
| ★6 | **`role="status"` live region** rendered persistently and updated on filter change — `4.1.3` | |
| 7 | **Target size ≥ 24×24** in CSS — `2.5.8` | |
| 8 | **Focus outline contrast ≥ 3:1** against the surface — `1.4.11` | |
| 9 | **High-contrast mode** retains all state affordances | |
| 10 | **Automated test** asserts role, `aria-pressed`, keyboard, and axe | |
| 11 | **Ship decision note** names the chosen version, the rationale, and a reopen trigger | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Using `role="radiogroup"` for multi-select filters.** Radiogroup
   is single-selection; multi-filter chips need checkboxes or toggle
   buttons. Fix: toolbar + `aria-pressed` (what we did) or
   `role="group"` + `role="checkbox"` children.
2. **`role="button"` on a `<div>` without keyboard handling.** Role
   without behaviour is worse than no role — AT promises it works, and
   it doesn't. Fix: use `<button>`, or if a `<div>` is unavoidable,
   add `tabindex`, `onKeyDown` for Enter/Space, and preventing default.
3. **Creating a new `aria-live` region on each toast.** The first
   announcement is often dropped because the region did not exist when
   the AT snapshot was taken. Fix: render the region once; update its
   text content.
4. **`aria-live="assertive"` by default.** Assertive interrupts the
   user. Reserve for genuine urgencies. Fix: use `polite` unless the
   message is time-critical (destructive action, security warning).
5. **Relying on Radix for colour/target-size.** Radix handles roles
   and keyboard; it does **not** cover `1.4.1`, `1.4.11`, `2.5.8`.
   Fix: your CSS and icon layer must still do its job.
6. **Over-specifying ARIA when a native element exists.** `<button
   role="button" aria-label="Save">Save</button>` is noise. Fix: if a
   native element fits, use it bare.
7. **Breaking roving tabindex when the list changes.** When the
   filter list is dynamic, failing to recompute `focusIdx` leaves
   focus on a removed element. Fix: clamp `focusIdx` into range on
   every render.
8. **Hiding focus outlines with `outline: none` on hover.** Returning
   from keyboard to mouse mid-interaction drops the outline entirely.
   Fix: style focus via `:focus-visible`; never remove the outline
   wholesale.
9. **Using `aria-selected` on toggle buttons.** `aria-selected` belongs
   to listbox / grid / tab. Toggle buttons use `aria-pressed`. Fix:
   check the APG for your pattern.
10. **Shipping the hand-authored version "because we understand it
    better."** Understandability is good; correctness and maintenance
    are better. Fix: ship the library version unless you have a
    specific reason not to, and keep the hand-authored version as the
    learning artefact.

---

## 6. References

### Official standards and frameworks

- **W3C WAI-ARIA 1.2** — W3C Recommendation 6 June 2023. Authoritative
  for `role`, `aria-pressed`, `aria-label`, `aria-controls`, and
  `aria-live`. <https://www.w3.org/TR/wai-aria-1.2/>

- **W3C ARIA Authoring Practices Guide (APG)** — non-normative but the
  canonical source for the Toolbar, Toggle Button, and Roving Tabindex
  patterns used above.
  - Toolbar pattern:
    <https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/>
  - Button (incl. toggle button):
    <https://www.w3.org/WAI/ARIA/apg/patterns/button/>
  - Roving tabindex guidance in "Developing a Keyboard Interface":
    <https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/>

- **W3C WCAG 2.2** — the success criteria validated above (`2.1.1`,
  `1.4.1`, `4.1.2`, `4.1.3`, `2.5.8`, `2.4.7`, `1.4.11`).
  <https://www.w3.org/TR/WCAG22/>

- **W3C Accessible Name and Description Computation 1.2** — the spec
  that governs how `aria-label` / `aria-labelledby` / associated text
  resolve to the accessible name. <https://www.w3.org/TR/accname-1.2/>

- **NIST AI Risk Management Framework (AI RMF 1.0)** — conversion
  decisions that affect how AI classification output is presented
  inherit the framework's transparency themes (`MAP 3.4`, `MEASURE
  2.9`). For this exercise the connection is: the chip's accessible
  name must include the classification label even when the user
  perceives only the dot. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** —
  logged as cross-module pointers; neither governs component ARIA
  directly. <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Practitioner implementation (not official standard)

- **Radix UI** — headless component library used as the implementation
  example. Its Toolbar primitives implement the APG toolbar + toggle
  button patterns. <https://www.radix-ui.com/primitives>
- **jest-axe / @axe-core/react** — Deque's axe engine wrapped for
  unit-test usage. <https://github.com/dequelabs/axe-core>

### Local exercise context

- The *Harbor* UI, the filter chip list, and the shipping-version
  defects are hypothetical fixtures continuous with `mod-103`,
  `mod-106`, and the audit example in `exercise-01`.
- "Ship decision note" is a founding-stage practitioner artefact used
  here as a working tool; not a standard.
