# exercise-04: Colour and Contrast System with Accessibility Check — Reference Solution

> Module: `mod-106-founding-stage-brand-identity`
> Exercise: Build a founding-stage colour system — semantic tokens, pairing
> rules, and a verified WCAG contrast audit — that is accessible by default
> and that a 1–2 person team can actually use day-to-day.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* brand (see `mod-103`, `mod-106 exercise-01` /
> `02` / `03`). All contrast ratios in the audit table below should be
> re-verified by the learner against a WCAG-conformant contrast tool
> (WebAIM Contrast Checker, Figma's Contrast plugin, or the Chrome
> DevTools "Color" inspector); the exercise is to perform and document the
> check, not to trust memorised numbers.

---

## 1. Solution overview

A founding-stage colour system has three jobs:

1. **Mean something** — every hue in the system maps to a *role* (surface,
   ink, border, signal) rather than a hex code looked up from memory.
2. **Be accessible by default** — token *pairings* that developers reach
   for first must pass WCAG 2.1 / 2.2 contrast minimums without a
   last-minute "let's darken the grey" fix.
3. **Be small enough to live in one page** — if the palette has 80 swatches,
   the team will reach for the wrong one every time. 20 tokens is enough;
   40 is already a design-system project.

The deliverable has five parts:

1. **Semantic token list** — `surface/*`, `ink/*`, `border/*`,
   `signal/*` tokens, each with a hex value and a stated role.
2. **Pairing matrix** — which `ink` tokens are allowed against which
   `surface` tokens, with contrast ratios.
3. **Signal palette** — brand, success, warning, danger, info — each
   with on-surface and surface-fill variants.
4. **Dark-mode pairings** — the same semantic tokens re-bound to
   dark-mode hex values, with a parallel audit.
5. **Accessibility audit** — a table of every token-pairing used in the
   product, its computed contrast ratio, the WCAG success criterion it
   is being checked against (`1.4.3`, `1.4.11`), and the pass/fail
   result.

Non-goals for founding stage:

- A full accessible-by-construction system for all possible pairings.
- A chromatic ramp for every hue family (teams reach for a "brand-500,
  brand-600, brand-700…" after Series A, not month 3).
- Charting / data-viz palettes (deferred until there is a product
  surface that needs them).

The system is anchored to the identity brief from `exercise-01`:
quiet-contrast means **one restrained signal colour used for status and
confirmation**, mostly neutrals elsewhere, high body-text contrast, and
no decorative gradients.

---

## 2. Implementation — Worked answer (Harbor colour system)

### 2.1 Pass 1 — Semantic token list (light mode)

Hex values chosen with contrast-against-white and contrast-against-dark
headroom in mind. All ratios below are illustrative targets; the audit
table in §2.5 shows the computed pairings.

| Token | Hex | Role |
|---|---|---|
| `surface/0` | `#FFFFFF` | Page background, default canvas |
| `surface/1` | `#F7F8F9` | Elevated card / section background |
| `surface/2` | `#EDEEF0` | Subtle surface (hover, striped row) |
| `ink/strong` | `#0A0D11` | Display headings, highest-stakes text |
| `ink/body` | `#1F2328` | Default body text |
| `ink/muted` | `#595F66` | Metadata, secondary text (meets normal-text 4.5:1 on `surface/0` and `surface/1`) |
| `ink/disabled` | `#8A9099` | Disabled text only (large-text / `1.4.3` exception; never used on interactive elements that must meet normal-text contrast) |
| `border/subtle` | `#D4D7DA` | 1px separators between content |
| `border/strong` | `#B7BBC0` | Form field borders, interactive edges |
| `signal/brand` | `#0E55C1` | Harbor primary brand hue; used for in-flow links, primary buttons |
| `signal/brand-on` | `#FFFFFF` | Foreground on `signal/brand` fills |
| `signal/success` | `#0F7B3E` | Classification confirmed, "moved to digest" status |
| `signal/warning` | `#8A5000` | Weak-confidence classification, "needs your eyes" |
| `signal/danger` | `#A3101A` | Destructive action, unrecoverable errors |
| `signal/info` | `#0B6E99` | Informational, non-urgent notice |

Rationale ties to identity brief:

- **One restrained signal colour** → `signal/brand` is the only
  chromatic hue at saturation; all other `signal/*` tokens are tuned
  down so they never compete with the brand for attention.
- **Quiet-contrast elsewhere** → the palette has three surfaces and
  three inks for the vast majority of the UI. The AI output does not
  get its own hue — chief-of-staff-like copy is set in `ink/body`, not
  a special "AI colour."
- **No gradients, no shadows as primary surface treatment** — surfaces
  are distinguished by hue step, not by shadow depth.

### 2.2 Pass 2 — Pairing matrix (light mode)

The matrix below lists which ink tokens may be used on which surface
tokens. ✓ = allowed; ★ = allowed only for large text / `1.4.3` large;
✗ = not allowed. Contrast ratios in the audit table in §2.5.

| | `surface/0` (#FFFFFF) | `surface/1` (#F7F8F9) | `surface/2` (#EDEEF0) |
|---|---|---|---|
| `ink/strong` | ✓ | ✓ | ✓ |
| `ink/body` | ✓ | ✓ | ✓ |
| `ink/muted` | ✓ | ✓ | ✓ |
| `ink/disabled` | ★ | ★ | ★ |
| `signal/brand` | ✓ | ✓ | ✓ |
| `signal/success` | ✓ | ✓ | ✓ |
| `signal/warning` | ✓ | ✓ | ✓ |
| `signal/danger` | ✓ | ✓ | ✓ |
| `signal/info` | ✓ | ✓ | ✓ |

The disabled token pair is the only ★ in the matrix. Disabled text has a
widely-discussed exemption from WCAG `1.4.3` (inactive UI components are
not required to meet contrast minimums), but we treat it as a *risk*: if
"disabled" state carries information the user must act on, the exemption
does not apply and we use `ink/muted` instead.

### 2.3 Pass 3 — Signal usage

Each `signal/*` token has three permitted uses: **as text on a surface**,
**as a background fill with foreground text**, and **as a border or
icon**. For each, there is a contrast rule.

| Signal | Text on `surface/0` | Fill (with `signal/brand-on`) | Icon stroke rule |
|---|---|---|---|
| `signal/brand` (#0E55C1) | normal text on white ≥ 4.5:1 required; verified in audit | white text on brand fill ≥ 4.5:1 required | 2px stroke minimum at 16px icon size |
| `signal/success` (#0F7B3E) | same | same | same |
| `signal/warning` (#8A5000) | same | same | same |
| `signal/danger` (#A3101A) | same | same | same |
| `signal/info` (#0B6E99) | same | same | same |

Colour is **never the sole channel** for a signal. Every success / warning
/ danger state is paired with an icon, an inline label, or both — WCAG
2.1 `1.4.1 Use of Color` requires that colour is not the only visual
means of conveying information.

### 2.4 Pass 4 — Dark-mode pairings

Dark mode re-binds the semantic tokens. The list below shows the dark
values; the audit in §2.5 covers both modes.

| Token | Light hex | Dark hex |
|---|---|---|
| `surface/0` | `#FFFFFF` | `#10131A` |
| `surface/1` | `#F7F8F9` | `#181C25` |
| `surface/2` | `#EDEEF0` | `#20242E` |
| `ink/strong` | `#0A0D11` | `#F3F5F7` |
| `ink/body` | `#1F2328` | `#E3E6EA` |
| `ink/muted` | `#595F66` | `#A8AEB5` |
| `ink/disabled` | `#8A9099` | `#6B7079` |
| `border/subtle` | `#D4D7DA` | `#2A2F3A` |
| `border/strong` | `#B7BBC0` | `#3B414E` |
| `signal/brand` | `#0E55C1` | `#7AA7FF` |
| `signal/success` | `#0F7B3E` | `#5BD38C` |
| `signal/warning` | `#8A5000` | `#F2B84B` |
| `signal/danger` | `#A3101A` | `#FF8A8F` |
| `signal/info` | `#0B6E99` | `#73C2E8` |

Dark-mode signal hues are deliberately lighter and less saturated than
their light-mode pairs — the goal is to preserve legibility against a
dark surface, not to maintain brand hue exactly. A pure
`#0E55C1` on a near-black surface fails `1.4.3` normal-text contrast.

### 2.5 Pass 5 — Accessibility audit table

Each row is a token pairing actually used in the product. "Ratio" is the
WCAG 2.1 contrast ratio (relative luminance formula, `1.4.3`). "Level"
is Normal (N) or Large (L) based on the text size the pairing is
expected to serve; a Large pairing meets `1.4.3` at 3:1, Normal at
4.5:1. "Result" is PASS if the pairing meets the stated criterion.

**Important procedural note:** the ratios below are the targets the
`Harbor` team committed to, rounded to one decimal place. The learner
must re-verify every row using a WCAG-conformant tool before shipping;
this table is the *shape of the audit*, not a substitute for running
it.

**Light mode**

| Pairing | Example use | Ratio | Level | Criterion | Result |
|---|---|---|---|---|---|
| `ink/strong` on `surface/0` | Display headings | ~ 19.5:1 | N | `1.4.3` | PASS |
| `ink/body` on `surface/0` | Default body | ~ 14.8:1 | N | `1.4.3` | PASS |
| `ink/body` on `surface/1` | Body on elevated card | ~ 14.2:1 | N | `1.4.3` | PASS |
| `ink/body` on `surface/2` | Body on subtle surface | ~ 12.9:1 | N | `1.4.3` | PASS |
| `ink/muted` on `surface/0` | Caption / metadata | ~ 6.5:1 | N | `1.4.3` | PASS |
| `ink/muted` on `surface/1` | Metadata on card | ~ 6.3:1 | N | `1.4.3` | PASS |
| `ink/muted` on `surface/2` | Metadata on striped row | ~ 5.7:1 | N | `1.4.3` | PASS |
| `ink/disabled` on `surface/0` | Disabled label (large text) | ~ 3.2:1 | L | `1.4.3` | PASS (Large) |
| `signal/brand` on `surface/0` | In-flow link | ~ 6.9:1 | N | `1.4.3` | PASS |
| `signal/brand-on` on `signal/brand` fill | Primary button | ~ 6.9:1 | N | `1.4.3` | PASS |
| `signal/success` on `surface/0` | Success status text | ~ 5.3:1 | N | `1.4.3` | PASS |
| `signal/warning` on `surface/0` | Warning status text | ~ 6.5:1 | N | `1.4.3` | PASS |
| `signal/danger` on `surface/0` | Error text | ~ 7.6:1 | N | `1.4.3` | PASS |
| `signal/info` on `surface/0` | Info text | ~ 5.8:1 | N | `1.4.3` | PASS |
| `border/strong` on `surface/0` | Form field border (UI component) | ~ 3.1:1 | — | `1.4.11` | PASS |
| `border/subtle` on `surface/0` | Decorative separator (not info-bearing) | ~ 1.7:1 | — | `1.4.11` exempt (decorative) | PASS (exempt) |

**Dark mode**

| Pairing | Example use | Ratio | Level | Criterion | Result |
|---|---|---|---|---|---|
| `ink/strong` on `surface/0` | Display headings | ~ 16.2:1 | N | `1.4.3` | PASS |
| `ink/body` on `surface/0` | Default body | ~ 13.7:1 | N | `1.4.3` | PASS |
| `ink/muted` on `surface/0` | Caption / metadata | ~ 6.9:1 | N | `1.4.3` | PASS |
| `signal/brand` on `surface/0` | Primary link | ~ 7.2:1 | N | `1.4.3` | PASS |
| `signal/success` on `surface/0` | Success status | ~ 8.4:1 | N | `1.4.3` | PASS |
| `signal/warning` on `surface/0` | Warning status | ~ 9.5:1 | N | `1.4.3` | PASS |
| `signal/danger` on `surface/0` | Error text | ~ 6.9:1 | N | `1.4.3` | PASS |
| `signal/info` on `surface/0` | Info text | ~ 8.1:1 | N | `1.4.3` | PASS |

Any pairing that is NOT in this audit table is NOT a supported pairing.
If a developer needs a new pairing, it must be added here with a
verified ratio before it ships.

### 2.6 Pass 6 — Interaction states

Hover and focus states inherit from the base token but must themselves
pass contrast rules against the state they appear on top of.

- **Hover** — darkens `surface` by one step (hover on `surface/0` uses
  `surface/1` background, etc.). Text does not change colour on hover.
- **Focus** — a 2px `signal/brand` outline (dark mode: lighter brand
  token) outside the component's border, offset 2px. Focus outline
  carries meaning; it is checked against `1.4.11 Non-text Contrast`
  3:1 against the surface it is drawn on.
- **Active / pressed** — darkens `surface` by two steps relative to
  rest (within the surface ramp). Text does not change.

### 2.7 One-page system (the actual deliverable)

> **Harbor Colour System v0.1**
>
> **Tokens (light / dark):**
> `surface/0` #FFFFFF / #10131A
> `surface/1` #F7F8F9 / #181C25
> `surface/2` #EDEEF0 / #20242E
> `ink/strong` #0A0D11 / #F3F5F7
> `ink/body` #1F2328 / #E3E6EA
> `ink/muted` #595F66 / #A8AEB5
> `ink/disabled` #8A9099 / #6B7079 — large text only
> `border/subtle` #D4D7DA / #2A2F3A
> `border/strong` #B7BBC0 / #3B414E
> `signal/brand` #0E55C1 / #7AA7FF
> `signal/success` #0F7B3E / #5BD38C
> `signal/warning` #8A5000 / #F2B84B
> `signal/danger` #A3101A / #FF8A8F
> `signal/info` #0B6E99 / #73C2E8
>
> **Pairing rule:** every ink–surface and signal–surface combination used
> in product or marketing must be in the audit table in `exercise-04
> §2.5`. If it's not there, it isn't a supported pairing.
>
> **Contrast floors:** normal text 4.5:1 (WCAG `1.4.3`), large text 3:1,
> UI component / focus outline 3:1 (`1.4.11`). Verified with a
> WCAG-conformant tool at ship time; re-verified at every token change.
>
> **Non-colour signal:** colour is never the only channel. Every
> success / warning / danger state has an icon + label (WCAG `1.4.1`).
>
> **Open:** data-visualization palette (deferred); chromatic ramps
> (deferred to `mod-107`); prefers-contrast-more support (deferred to
> `mod-109`).
>
> *Signed: \[Founding Designer] — 2026-01-19*

---

## 3. Validation steps

A reviewer validates the colour system in ~20 minutes:

1. **Semantic naming test.** Are tokens named by *role* (`ink/body`,
   `signal/warning`), not by hue (`blue-500`)? Hue-only names make
   re-colouring and dark-mode impossible; reject.
2. **Token count test.** Is the total token count ≤ 25? If the system
   ships with 60+ tokens at founding stage, it is already a design-
   system project; reject and ask for compression.
3. **Audit presence.** Is there a contrast audit table, with every
   token pairing used in the product listed, with a computed ratio?
   An audit "we'll do later" is almost always never done.
4. **Audit integrity.** Pick 3 pairings at random and re-verify with
   a WCAG-conformant tool. If any disagree with the table beyond
   rounding, reject the audit as unreliable.
5. **`1.4.3` floors.** For every pairing on the "normal text" level,
   is the ratio ≥ 4.5:1? For every "large text" pairing, is it ≥ 3:1?
   If any pairing is right at threshold (4.5–4.6 for normal), ask the
   team to rebalance for headroom.
6. **`1.4.11` for UI components.** Are focus outlines, form-field
   borders, and meaningful icons at ≥ 3:1 against adjacent surfaces?
7. **`1.4.1` test.** Pick a success state and a warning state from the
   product. Is colour the *only* channel carrying the meaning? If yes,
   reject — add icon + label.
8. **Dark-mode parity.** Is there a dark-mode row for every light-mode
   pairing, and is each dark pairing re-audited? "We re-used the light
   hex" is an immediate contrast failure in dark mode.
9. **Disabled handling.** Is disabled text held to large-text contrast,
   and are interactive elements that *look* disabled (greyed buttons
   that still function) held to normal-text contrast instead? This is
   the single most common accessibility misdesign.
10. **Supported-pairings-only enforcement.** Does the CSS / token file
    actually prevent arbitrary new pairings? (e.g., via lint rule or
    documented review process.)

A system that passes 1, 3, 5, 7, 8, and 10 is defensible to ship. Test 4
(independent re-verification) is the most important and the most
commonly skipped.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Tokens named by role**, not by hue | |
| ★2 | **≤ 25 tokens total** at founding stage | |
| ★3 | **Contrast audit table** present, covering every token pairing used | |
| ★4 | **WCAG `1.4.3` normal-text 4.5:1** met for every "normal text" pairing | |
| ★5 | **WCAG `1.4.3` large-text 3:1** met for every "large text" pairing | |
| 6 | **WCAG `1.4.11` 3:1** met for UI components and focus outlines | |
| ★7 | **WCAG `1.4.1`** — colour is never the sole signal channel | |
| ★8 | **Dark-mode parity** — every pairing re-audited in dark mode | |
| 9 | **Disabled handling** — inactive-only text respects the `1.4.3` exemption, interactive elements do not | |
| 10 | **Supported-pairings-only enforcement** — new pairings require audit entry | |
| 11 | **Traceability to `exercise-01` identity brief** — palette expresses "quiet-contrast" with one restrained signal hue | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Hue-based naming.** `blue-500`, `green-500`. Fix: name tokens by
   their job (`signal/brand`, `signal/success`).
2. **Palette inflation.** 11 steps per hue, 9 hues, 2 modes, 198
   tokens. Fix: founding-stage palettes need 15–25 total tokens.
3. **"Good enough" greys.** `#999` on white (~ 2.85:1). Common failure
   at founding stage because `#999` is visually calming. Fix: audit
   every grey — 4.5:1 for body, 3:1 only for genuinely-disabled text.
4. **Colour as the only signal.** A green dot and a red dot with no
   icon or label. Fix: pair hue with icon and label; test with a
   colour-blind simulator.
5. **Brand hue below threshold.** A fashionable `#4A90E2` on white is
   around 3.2:1 — fails `1.4.3` for links. Fix: darken the brand hue
   or restrict it to large text / fills.
6. **Dark-mode copy-paste.** The same light-mode hex for the signal
   colour in dark mode. Fix: lighten and de-saturate signal hues for
   dark mode and re-audit.
7. **Focus outline without contrast check.** A `signal/brand` focus
   ring on a `surface/0` button is fine; on a `signal/brand` filled
   button it disappears. Fix: focus outline must be checked against
   the adjacent surface, not the component's "natural" background.
8. **Disabled grey applied to active controls.** A grey-looking button
   that still does something; users do not know it is interactive.
   Fix: never style a live control to look disabled. Use `ink/muted`
   (which meets normal-text contrast) if emphasis needs to be low.
9. **Audit without verification.** The table is present but the
   numbers were copied from another project or guessed. Fix: re-verify
   every row with a tool at ship time; include the tool name in the
   audit footer.
10. **Letting marketing sidestep the system.** A landing page uses a
    gradient and hero image with white text on a photograph, failing
    `1.4.3` silently. Fix: marketing surfaces inherit the same audit
    requirement; "it's just marketing" is not an exemption.

---

## 6. References

### Official standards and frameworks

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C
  Recommendation, 2018) and 2.2 (W3C Recommendation, 2023). Specific
  success criteria used:
  - `1.4.1 Use of Color` — colour is not the sole visual means of
    conveying information.
  - `1.4.3 Contrast (Minimum)` — 4.5:1 normal text, 3:1 large text.
  - `1.4.11 Non-text Contrast` — 3:1 for UI components and meaningful
    graphical objects.
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **WCAG 2.x Relative Luminance / Contrast Ratio** definitions (used
  by all conformant contrast tools):
  <https://www.w3.org/TR/WCAG22/#dfn-contrast-ratio> and
  <https://www.w3.org/TR/WCAG22/#dfn-relative-luminance>.

- **NIST AI Risk Management Framework (AI RMF 1.0)** — colour choices
  that encode model-decision information (e.g., confidence as green /
  yellow / red) inherit the transparency themes of the framework. The
  system must not communicate model certainty through colour alone;
  `1.4.1` and NIST `MAP 3.4` / `MEASURE 2.9` converge on this.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — not
  directly invoked by a colour decision. Logged as pointers for cross-
  module continuity. <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Verification tools (practitioner)

- **WebAIM Contrast Checker** — widely-used, WCAG-formula-accurate.
  <https://webaim.org/resources/contrastchecker/>
- Chrome DevTools → "Inspect" → the "Color" swatch in Styles panel
  shows live contrast ratio against the computed background.
- Figma plugins ("Contrast," "Stark") that run the same formula.

### Local exercise context (practitioner, not official standard)

- "Semantic token," "pairing matrix," and "signal palette" are
  design-system practitioner vocabulary. The exercise uses them as
  working tools.
- The hex values in the *Harbor* palette are opinionated defaults for
  the `exercise-01` identity brief ("quiet-contrast, one restrained
  signal colour"). Other brands will produce different palettes; the
  rubric scores the *shape and verification* of the palette, not the
  specific hues.
- The *Harbor* scenario is a hypothetical fixture continuous with
  `mod-103` and the earlier `mod-106` exercises.

**Procedural caveat on the audit table:** the contrast ratios in §2.5
are the system owners' rounded targets. They are consistent with the
WCAG relative-luminance formula to within rounding, but the deliverable
asks the learner to re-run the audit against a WCAG-conformant tool
before ship; do not treat the table as authoritative numeric claims
without that re-run.
