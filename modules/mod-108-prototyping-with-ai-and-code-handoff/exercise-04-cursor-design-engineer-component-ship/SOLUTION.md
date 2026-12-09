# exercise-04: Cursor Design-Engineer Component Ship — Reference Solution

> Module: `mod-108-prototyping-with-ai-and-code-handoff`
> Exercise: Ship one production-grade React component — the Harbor
> `ConfidenceChip` — through a design-engineer pairing session in
> Cursor, using tokens from `mod-107` and a brand brief from `mod-106`,
> and produce a PR-ready artifact.

> Source policy note: Cursor is a practitioner tool; its capabilities
> are drawn from the vendor's public docs. All Harbor content is
> hypothetical fixture. Standards (W3C design tokens, WCAG, NIST AI RMF)
> are cited to their official sources. Any statement that cannot be
> grounded is flagged inline as a practitioner observation pending
> re-check against the vendor's current documentation.

---

## 1. Solution overview

Cursor is an AI-native code editor; in a design-engineer context, its
value is not that it writes components, but that the design-engineer
pair can **negotiate spec, tokens, and tests in the same surface**
rather than ferrying artifacts across tools. The pairing pattern this
exercise codifies is:

1. **Spec first.** A short written spec is the first file in the PR.
   Cursor is asked to generate the component *against the spec*, not
   against an image or a prototype.
2. **Tokens, not literals.** Every colour, radius, spacing and motion
   value is a token reference; literal hex / px values are not allowed
   in the component.
3. **Tests shipped with the component.** Visual-regression stories, a
   contrast test, and a keyboard-interaction test are in the same PR.
4. **Review as collaboration, not handoff.** The design-engineer pair
   reviews the model's output together; the human-authored commit is
   the final step.

Deliverable: a PR-shaped bundle in the exercise directory with:

- `SPEC.md` — the component spec.
- `ConfidenceChip.tsx` — the implementation.
- `ConfidenceChip.stories.tsx` — Storybook stories.
- `ConfidenceChip.test.tsx` — tests.
- `CHANGELOG-fragment.md` — a one-line changelog entry.

In this reference solution all five artifacts are inlined in Section 2
so the module repo stays single-file per exercise; a real PR would
split them.

Scope caveat: this is one component. The exercise rehearses the
discipline; the team's full design-system ship pipeline is
`mod-107-exercise-04`'s pipeline (tokens → platform targets).

---

## 2. Worked answer — ConfidenceChip ship

### 2.1 SPEC.md

```markdown
# ConfidenceChip — Spec v0.2

## Purpose
Represent a Harbor classification decision inline, including the model's
confidence. One of the surfaces where Harbor's capability honesty (NIST
AI RMF MAP 1.1, MEASURE 2.9) is expressed as UX.

## Variants
- confident (confidence >= 0.85): filled, solid chip, no glyph.
- outlined (0.70 <= confidence < 0.85): outlined chip, no glyph.
- low-confidence (confidence < 0.70): outlined chip, "?" leading glyph,
  amber accent. The "?" glyph is required.
- error: outlined, destructive accent, triangle glyph.
- done: outlined, success accent, checkmark glyph.

## Sizes
- sm: 24px height, body-sm label, padding 8/4.
- md: 32px height, body label, padding 12/6. (default)
- lg: 40px height, body-lg label, padding 16/8.

## Content
- Required: leading glyph (per variant), label (1–3 words).
- Optional: trailing confidence percent (shown only on low-confidence).

## Accessibility
- role="status" for live-region announcement when the chip appears for
  the first time (not for every re-render).
- aria-label composes variant + label + optional percent.
- Visible focus ring via :focus-visible, token: color.focus.ring.
- Contrast: WCAG 2.1 AA for body text against chip fill in every
  variant. Non-text indicators pass 3:1.
- Tooltip (hover + keyboard focus) shows the top-2 model signals.

## Motion
- Enter: opacity 0 -> 1 over motion.duration.sm, motion.ease.out.
- Reduced-motion: no fade; chip appears instantly. Gated by
  @media (prefers-reduced-motion: reduce).

## Tokens used (W3C Design Tokens Format Module reference set)
- color.chip.confident.bg / fg
- color.chip.outlined.border / fg
- color.chip.low-confidence.border / fg / accent
- color.chip.error.border / fg / accent
- color.chip.done.border / fg / accent
- color.focus.ring
- radius.chip
- space.chip.sm / md / lg (pairs)
- type.body.sm / body / body.lg
- motion.duration.sm
- motion.ease.out

## Out of scope for this spec
- Right-to-left text layouts (planned, mod-109).
- Chip stacks and overflow (planned, next spec).
- Any colour that is not drawn from the token set (strictly rejected).
```

### 2.2 ConfidenceChip.tsx

The implementation uses `class-variance-authority` for the variant
matrix. Every value originates in the token set exposed via Tailwind's
theme (built by `mod-107-exercise-04`'s Style Dictionary pipeline).

```tsx
import * as React from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../../lib/cn";
import { Tooltip } from "../primitives/Tooltip";

const chip = cva(
  [
    "inline-flex items-center gap-1 rounded-chip select-none",
    "font-sans",
    "transition-opacity motion-safe:duration-150 motion-safe:ease-out",
    "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-focus",
  ],
  {
    variants: {
      variant: {
        confident:
          "bg-chip-confident-bg text-chip-confident-fg border border-transparent",
        outlined:
          "border border-chip-outlined-border text-chip-outlined-fg bg-transparent",
        "low-confidence":
          "border border-chip-low-confidence-border text-chip-low-confidence-fg bg-transparent",
        error:
          "border border-chip-error-border text-chip-error-fg bg-transparent",
        done:
          "border border-chip-done-border text-chip-done-fg bg-transparent",
      },
      size: {
        sm: "h-6 px-2 text-body-sm",
        md: "h-8 px-3 text-body",
        lg: "h-10 px-4 text-body-lg",
      },
    },
    defaultVariants: { variant: "confident", size: "md" },
  }
);

type Variant = NonNullable<VariantProps<typeof chip>["variant"]>;
type Size = NonNullable<VariantProps<typeof chip>["size"]>;

export interface ConfidenceChipProps
  extends Omit<React.HTMLAttributes<HTMLSpanElement>, "aria-label"> {
  variant: Variant;
  size?: Size;
  label: string;
  confidence?: number;
  topSignals?: [string, string];
}

const glyphFor = (variant: Variant) => {
  switch (variant) {
    case "low-confidence":
      return (
        <span aria-hidden="true" className="opacity-80">
          ?
        </span>
      );
    case "error":
      return (
        <span aria-hidden="true" className="opacity-80">
          !
        </span>
      );
    case "done":
      return (
        <span aria-hidden="true" className="opacity-80">
          ✓
        </span>
      );
    default:
      return null;
  }
};

const computeAriaLabel = (
  variant: Variant,
  label: string,
  confidence?: number
) => {
  const pct =
    typeof confidence === "number" && variant === "low-confidence"
      ? `, confidence ${Math.round(confidence * 100)} percent`
      : "";
  const kind =
    variant === "confident"
      ? "classification"
      : variant === "outlined"
      ? "tentative classification"
      : variant === "low-confidence"
      ? "low-confidence classification"
      : variant === "error"
      ? "classification error"
      : "completed classification";
  return `${kind}: ${label}${pct}`;
};

export const ConfidenceChip = React.forwardRef<
  HTMLSpanElement,
  ConfidenceChipProps
>(function ConfidenceChip(
  { variant, size = "md", label, confidence, topSignals, className, ...rest },
  ref
) {
  const showPct = variant === "low-confidence" && typeof confidence === "number";
  const ariaLabel = computeAriaLabel(variant, label, confidence);
  const body = (
    <span
      ref={ref}
      role="status"
      tabIndex={0}
      aria-label={ariaLabel}
      className={cn(chip({ variant, size }), className)}
      {...rest}
    >
      {glyphFor(variant)}
      <span>{label}</span>
      {showPct ? (
        <span aria-hidden="true" className="tabular-nums opacity-70">
          {Math.round(confidence * 100)}%
        </span>
      ) : null}
    </span>
  );

  if (!topSignals) return body;

  return (
    <Tooltip
      content={
        <ul className="space-y-0.5 text-body-sm">
          <li>• {topSignals[0]}</li>
          <li>• {topSignals[1]}</li>
        </ul>
      }
    >
      {body}
    </Tooltip>
  );
});
```

Notes on the implementation:

- No literal hex or px values; every design decision is a token
  reference compiled by Tailwind + Style Dictionary.
- `role="status"` appears once per chip, with `aria-live` governed by
  the Tooltip host; this avoids an announcement storm on page load.
- `motion-safe:` utility gates motion on `prefers-reduced-motion`
  (WCAG 2.1 SC 2.3.3; WCAG 2.2 pre-commit).
- `tabIndex={0}` makes the chip focusable so the tooltip can be
  reached with the keyboard — a chip that only shows "why" on hover
  is inaccessible.

### 2.3 ConfidenceChip.stories.tsx

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { ConfidenceChip } from "./ConfidenceChip";

const meta: Meta<typeof ConfidenceChip> = {
  title: "Harbor/ConfidenceChip",
  component: ConfidenceChip,
  parameters: { layout: "centered" },
};
export default meta;
type Story = StoryObj<typeof ConfidenceChip>;

export const Matrix: Story = {
  render: () => (
    <div className="grid grid-cols-3 gap-4">
      {(["sm", "md", "lg"] as const).map((size) =>
        (
          ["confident", "outlined", "low-confidence", "error", "done"] as const
        ).map((variant) => (
          <ConfidenceChip
            key={`${size}-${variant}`}
            size={size}
            variant={variant}
            label={variant === "done" ? "Done" : "Investor"}
            confidence={variant === "low-confidence" ? 0.62 : undefined}
          />
        ))
      )}
    </div>
  ),
};

export const WithTooltip: Story = {
  args: {
    variant: "low-confidence",
    label: "Investor",
    confidence: 0.62,
    topSignals: [
      "Sender domain in investors.csv",
      "Subject contains 'allocation'",
    ],
  },
};

export const ReducedMotion: Story = {
  parameters: {
    chromatic: { pauseAnimationAtEnd: true, prefersReducedMotion: "reduce" },
  },
  args: {
    variant: "low-confidence",
    label: "Investor",
    confidence: 0.62,
  },
};
```

### 2.4 ConfidenceChip.test.tsx

```tsx
import { describe, it, expect } from "vitest";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { ConfidenceChip } from "./ConfidenceChip";

describe("ConfidenceChip", () => {
  it("composes aria-label for low-confidence", () => {
    render(
      <ConfidenceChip
        variant="low-confidence"
        label="Investor"
        confidence={0.62}
      />
    );
    expect(
      screen.getByLabelText(/low-confidence classification: Investor, confidence 62 percent/i)
    ).toBeInTheDocument();
  });

  it("is keyboard focusable and opens tooltip on focus", async () => {
    const user = userEvent.setup();
    render(
      <ConfidenceChip
        variant="low-confidence"
        label="Investor"
        confidence={0.62}
        topSignals={["signal one", "signal two"]}
      />
    );
    await user.tab();
    expect(screen.getByText(/signal one/)).toBeInTheDocument();
  });

  it("hides the percent for variants other than low-confidence", () => {
    render(<ConfidenceChip variant="confident" label="Investor" />);
    expect(screen.queryByText(/%/)).toBeNull();
  });

  it("includes a visible glyph for low-confidence, error, and done", () => {
    const { rerender } = render(
      <ConfidenceChip variant="low-confidence" label="X" />
    );
    expect(screen.getByText("?")).toBeInTheDocument();
    rerender(<ConfidenceChip variant="error" label="X" />);
    expect(screen.getByText("!")).toBeInTheDocument();
    rerender(<ConfidenceChip variant="done" label="X" />);
    expect(screen.getByText("✓")).toBeInTheDocument();
  });
});
```

A separate contrast test runs in CI against the Style Dictionary
output (`tokens/build/color.css`) rather than against the component —
contrast is a token-layer concern, not a component-layer concern.

### 2.5 CHANGELOG-fragment.md

```markdown
### Added
- `ConfidenceChip` component — five variants, three sizes, with keyboard-
  accessible tooltip for top-2 model signals. Tokens from design-system
  v0.3. WCAG 2.1 AA contrast enforced at the token layer.
```

### 2.6 Cursor pairing-session outline

The six prompts the design-engineer pair worked through, in order.
Each prompt is grounded in a file the pair had just reviewed together;
Cursor is used as *the shared editor*, not as a vending machine.

1. *Generate a component skeleton from the SPEC.md above. Use
   class-variance-authority. Read token names from
   `tailwind.config.ts`.*
2. *Add `role="status"`, `aria-label`, and `tabIndex` so the chip is
   keyboard-focusable and announced once. Do not add `aria-live` to
   the chip itself.*
3. *Gate the entrance motion behind `motion-safe:` so reduced-motion
   users see no fade.*
4. *Wire the tooltip host so both hover and keyboard focus open it;
   fail the review if only hover works.*
5. *Produce a Storybook Matrix story that renders every size × variant
   cell plus a reduced-motion story.*
6. *Produce vitest tests for the four behaviours: aria-label,
   keyboard-focus-opens-tooltip, hidden-percent for non-low-confidence,
   glyph-per-variant.*

Each prompt was followed by a human review turn. The last three
commits on the PR are the design-engineer pair's hand-written tweaks,
not generator output — the review step is the committing step.

---

## 3. Validation steps

A reviewer validates the ship in ~15 minutes:

1. **Spec first.** Verify `SPEC.md` exists and predates the component
   in commit order. A component without a spec is not reviewable.
2. **No literals.** Grep the component for `#` (hex), `px`, `rem`
   numeric literals, and raw rgba. Any unflagged literal is a token
   violation.
3. **Keyboard reach.** Tab onto a `low-confidence` chip; the tooltip
   must open. If it only opens on hover, reject.
4. **Contrast.** Sample `color.chip.*` pairs; all body-size pairs must
   pass WCAG 2.1 AA. Contrast testing is at the token layer, not the
   component.
5. **Reduced motion.** Toggle the OS / DevTools preference; the chip
   must appear without a fade.
6. **Announcement discipline.** `role="status"` should produce one
   announcement when the chip mounts, not on every re-render. Confirm
   via a screen-reader run or a test assertion.
7. **Matrix story and reduced-motion story present.** If either is
   missing, the design-engineer pair cannot visually review.
8. **Tests cover all four behaviours.** Any gap is a PR-change
   request.
9. **Changelog fragment** — single line, references the token-set
   version.

Tests 2, 3, and 6 are the most commonly failed.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **`SPEC.md` exists**, predates the implementation, and lists tokens used | |
| ★2 | **No literals** — all colour / radius / spacing / motion values are token references | |
| ★3 | **Keyboard-accessible tooltip** — focus-visible opens the same content as hover | |
| ★4 | **Contrast passes WCAG 2.1 AA** for every variant at the body-size label | |
| 5 | **`prefers-reduced-motion`** honoured via `motion-safe:` or equivalent | |
| 6 | **Announcement discipline** — one `role="status"` announcement at mount, not on every render | |
| ★7 | **Storybook matrix** story covers size × variant and includes a reduced-motion story | |
| ★8 | **Tests** cover aria-label composition, keyboard tooltip, hidden percent, and per-variant glyph | |
| 9 | **Changelog fragment** names the token-set version the component ships against | |
| 10 | **Cursor pairing-session outline** is present and shows human review turns, not just generator turns | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise 16–20
pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Spec after the fact.** The learner writes the spec once the
   component is already coded, so it only describes what was built.
   Fix: write the spec first, and update it if the implementation
   forces changes.
2. **Literal creep.** A single `#F59E0B` or `12px` sneaks in because
   "the token didn't exist yet." Fix: block the PR on grep; add the
   missing token in `mod-107-exercise-04` and come back.
3. **Hover-only tooltip.** Looks fine with a mouse, invisible with a
   keyboard. Fix: focus-visible must open the same content as hover.
4. **Announcement storm.** `aria-live` or `role="status"` applied so
   broadly that every chip mount triggers an announcement. Fix: scope
   `role="status"` tightly; prefer explicit mount announcement over
   live-region.
5. **Contrast tested at the component layer.** Learner embeds contrast
   assertions inside the component tests. Fix: contrast is a token
   concern; test tokens, not components.
6. **No reduced-motion handling.** The chip animates in on every
   render. Fix: `motion-safe:` or a media-query guard.
7. **Cursor as vending machine.** The PR is 100% generator output and
   zero human review commits. Fix: the pair's hand-written review
   turns should be the final commits.
8. **Spec that cites no tokens.** The spec describes colours and
   spacings with words. Fix: name the token keys; otherwise the spec
   can be satisfied with any literal.
9. **No changelog fragment.** The component ships without being
   announced. Fix: single-line changelog entry per component.
10. **Overloaded component.** Trailing confidence shown on every
    variant, glyph added to confident, label length unbounded. Fix:
    the spec's constraints are load-bearing; enforce them.

---

## 6. References

### Official project / vendor documentation

- **Cursor** — official product documentation.
  <https://docs.cursor.com/>.
  Cursor is used here as a practitioner pair-programming surface.
- **Storybook** — official documentation for the stories format.
  <https://storybook.js.org/docs>.
- **class-variance-authority** — variant API used by the component.
  <https://cva.style/docs>.
- **Testing Library / Vitest** — test runner and DOM queries.
  <https://testing-library.com/docs/> and <https://vitest.dev/>.

### Official standards referenced in the spec and implementation

- **W3C Design Tokens Format Module** — authoring and consumption of
  the tokens referenced throughout. The Harbor token set authored in
  `mod-107-exercise-03` and compiled in `mod-107-exercise-04` is the
  source of every design value in this component.
  <https://www.w3.org/community/design-tokens/>.
- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.**
  SC 1.4.3 / 1.4.11 (Contrast), SC 1.4.1 (Use of Color), SC 2.1.1
  (Keyboard), SC 2.4.7 (Focus Visible), SC 2.3.3 (Animation from
  Interactions) are all exercised.
  <https://www.w3.org/TR/WCAG21/>, <https://www.w3.org/TR/WCAG22/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. `MAP 1.1` (intended purpose), `MAP 3.4` and
  `MEASURE 2.9` (traceable, interpretable outputs) frame the "top-2
  signals" tooltip and the low-confidence glyph.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- **OWASP Machine Learning Security Top 10** — pointer only. ML05
  (output integrity) and ML06 (ML supply chain) interact with how a
  component surfaces model output.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- **MITRE ATLAS** — pointer only. The "?" glyph on low-confidence
  chips is a UX counter-measure to over-trust, an adversarial-UX
  consideration tracked in the ATLAS human-factor surface.
  <https://atlas.mitre.org/>.

### Local exercise context (practitioner, not official standard)

- "Design-engineer pairing" and "spec-first ship" are practitioner
  terms used as working tools.
- Harbor and the ConfidenceChip are hypothetical fixtures continuous
  with `mod-103` through `mod-107`.
  Before external citation, re-verify Cursor's pairing feature naming
  and any claim about generator behaviour against the vendor's current
  docs.
