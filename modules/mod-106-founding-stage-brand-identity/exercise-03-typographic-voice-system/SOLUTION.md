# exercise-03: Typographic Voice System — Reference Solution

> Module: `mod-106-founding-stage-brand-identity`
> Exercise: Build a founding-stage typographic system — typeface selection,
> type scale, hierarchy rules, and accessibility sizing — that can be used
> across product UI, marketing site, and PDF without a dedicated type
> designer.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* brand (see `mod-103`, `mod-106 exercise-01` and
> `exercise-02`). Typeface recommendations are examples; teams should verify
> licensing for their own use.

---

## 1. Solution overview

Typography is the first place a founding-stage brand actually looks like
itself. More than the logo, more than the colour, the type choice decides
whether the product reads as "quiet professional tool" or "consumer app"
or "research project." At the same time, type is the surface where a
well-meaning founding team most often sabotages accessibility — thin
weights, low-contrast greys, fashion-first display faces that fail at 14px.

The deliverable for this exercise is a **typographic voice system**: the
smallest typographic toolkit that lets a 1–2 person design/marketing effort
make 90% of type decisions consistently across product and web, and that
is accessible by default — i.e., WCAG 2.1 Level AA is a floor, not a
polish-phase retrofit.

The system has five parts:

1. **Typeface choices** — one primary (UI + body), optionally one secondary
   (display or mono), and the rationale that ties each to the identity
   brief from `exercise-01`.
2. **Type scale** — a numeric scale (step ratio + base) with at most 7
   steps. More than 7 steps is a guidelines document, not a usable scale.
3. **Weight and style rules** — which weights are in the system, which are
   banned, and the accessibility reasoning.
4. **Semantic roles** — tokens like `text/body`, `text/body-strong`,
   `text/display-xl`, `code/inline` that map to size/weight/line-height.
5. **Accessibility rules** — minimum body size, minimum line-height,
   maximum measure (line length), and the "do not use thin weights for
   text below 18px" rule, each anchored to WCAG.

The system is small enough to fit on one page. The one-page constraint is
the enforcement mechanism — longer systems are abandoned by month 2.

---

## 2. Implementation — Worked answer (Harbor typographic voice system)

### 2.1 Input: inherited identity brief

From `mod-106/exercise-01`:

- Voice attributes: calm, specific, candid.
- Visual tone words: even-weighted, quiet-contrast, deliberate.
- Central metaphor: chief-of-staff.
- Non-goals: cheerful, exclamatory, "AI-themed," nautical, enterprise-neutral grey.

What that tells us about type, before we pick a face:

- *Even-weighted* → no display faces with extreme weight contrast (no
  thin hairlines dropped against a black 900). A neo-grotesque or
  humanist sans with modest axes.
- *Quiet-contrast* → high legibility, no mannered terminals, no
  stylistic alternates on by default.
- *Deliberate* → generous line-height; readers should not feel hurried.

### 2.2 Pass 1 — Typeface choices

Primary: **Inter** (SIL Open Font License). Chosen because:

- Open-source and permissively licensed, so it embeds cleanly in product,
  marketing site, and PDF without per-use billing.
- Designed for screen rendering at small sizes; comfortable at 14–16px
  body.
- Full weight range (100–900) but Harbor uses only 400 / 500 / 600 (see
  §2.4 — weight rules).
- Neutral enough to not read as "AI product with feelings" or "enterprise
  grey," matching the identity brief's non-goals.

Secondary: **JetBrains Mono** (Apache 2.0) for monospace — used in
in-product fields that show literal text (mail subject-line previews,
copy-paste keyboard shortcuts, error codes). Chosen because the ligatured
coding faces (Fira Code, JetBrains Mono) are familiar to a technical
audience and remain legible at small sizes.

No display face. The identity is quiet-contrast; a display face would
fight the system and demand a licensing decision later. If a marketing
need for display type appears, it is resolved by using Inter at the
`display-xl` and `display-2xl` scale steps with tightened letter-spacing,
not by adding a new face.

### 2.3 Pass 2 — Type scale

A 7-step modular scale, base 16px, ratio ≈ 1.25 ("major third"). The scale
uses `rem` units in product and marketing CSS so user zoom and browser
font-size preferences are honoured (WCAG 2.1 `1.4.4 Resize text`).

| Step | Size (rem) | Size (px, 16px root) | Line-height (unitless) | Typical role |
|---|---|---|---|---|
| `xs` | 0.75 | 12 | 1.4 | Legal, small-print only (never body copy) |
| `sm` | 0.875 | 14 | 1.5 | Metadata, caption |
| `base` | 1.0 | 16 | 1.6 | **Body (default)** |
| `md` | 1.125 | 18 | 1.5 | Body-emphasis, large body |
| `lg` | 1.25 | 20 | 1.4 | Subhead |
| `xl` | 1.5 | 24 | 1.3 | Section head |
| `2xl` | 2.0 | 32 | 1.2 | Display / landing hero |
| `3xl` | 2.5 | 40 | 1.1 | Large display (marketing only) |

Rules:

- Nothing below `sm` (14px) is used for sentence copy. `xs` (12px) is
  reserved for `©`-line legal and metadata adjacent to richer text that
  carries meaning.
- Body default is `base` at 16px. Older body-size conventions of 14px are
  rejected as a quiet-contrast failure mode for the identity.
- There are only 8 steps. New steps are not added without removing an
  existing one.

### 2.4 Pass 3 — Weight and style rules

Harbor uses three weights: **400 (Regular), 500 (Medium), 600 (SemiBold)**.

- 400 is default body.
- 500 is `-strong` on body-sized tokens; also used for subheads and
  buttons.
- 600 is used only for section heads and display sizes.
- **No italics in product UI.** Italics are permitted in long-form
  marketing content for citations and titles-of-works; italics are not
  used in-product because they hurt legibility at small sizes on some OS
  renderers and because they read as "whispered" against the
  even-weighted tone word.
- **Banned**: weights 100 (Thin), 200 (ExtraLight), 300 (Light), 800
  (ExtraBold), 900 (Black). Thin weights fail WCAG non-text contrast
  reasoning (`1.4.11`) when used as foreground against low-contrast
  backgrounds, and heavy weights read as shouty against the identity.
- **Underlines** are reserved for in-flow hyperlinks. UI elements that
  are not links do not get underlined text.

### 2.5 Pass 4 — Semantic roles (type tokens)

The tokens below are the names used in Figma styles and in the CSS token
file. Semantic names decouple design from CSS implementation and let the
scale change at one place (mod-107 will formalize the token system).

| Token | Size step | Weight | Line-height | Letter-spacing | Example use |
|---|---|---|---|---|---|
| `text/display-2xl` | `3xl` (40px) | 600 | 1.1 | −1% | Landing page hero |
| `text/display-xl` | `2xl` (32px) | 600 | 1.2 | −0.5% | Page title (marketing) |
| `text/section` | `xl` (24px) | 600 | 1.3 | 0 | In-product section head |
| `text/subhead` | `lg` (20px) | 500 | 1.4 | 0 | Card title |
| `text/body-lg` | `md` (18px) | 400 | 1.5 | 0 | Emphasised body |
| `text/body` | `base` (16px) | 400 | 1.6 | 0 | Default body |
| `text/body-strong` | `base` (16px) | 500 | 1.6 | 0 | Body emphasis |
| `text/caption` | `sm` (14px) | 400 | 1.5 | 0 | Metadata |
| `text/code` | `base` (16px) | 400 | 1.5 | 0 | `JetBrains Mono`, inline/code |
| `text/legal` | `xs` (12px) | 400 | 1.4 | 0 | Footer legal |

### 2.6 Pass 5 — Accessibility rules

These are floors, not polish items. They are referenced in `exercise-04`
(colour / contrast) and `exercise-09` (accessibility) too.

1. **Body minimum = 16px.** 14px body copy is rejected. 14px remains
   allowed for *captions and metadata that sit beside* larger primary
   text, never for the primary reading surface. Reference: WCAG 2.1
   `1.4.4 Resize text` is the technical requirement that text can be
   enlarged up to 200% without loss of content; our choice to default at
   16px makes meeting that requirement cheap and keeps type usable for
   users with low-vision default zoom settings.
2. **Line-height minimum = 1.5× for blocks of body text** and **1.2× for
   headings**. Reference: WCAG 2.1 `1.4.12 Text Spacing` — content must
   remain legible when users override line-height to 1.5×; defaulting to
   1.5× satisfies this at the source.
3. **Measure (line length) target = 60–75 characters per line for body
   copy**, with a hard maximum of 90 characters. On product pages the
   measure is enforced by a `max-width` rule on prose containers (~ 68ch).
4. **Contrast is a type rule, not just a colour rule.** Any token below
   24px / 500 weight is treated as "normal text" and must meet WCAG 2.1
   `1.4.3 Contrast (Minimum)` of 4.5:1 against its background. Tokens at
   24px+ weight 400 or 18px+ weight 500/700 are "large text" and may use
   3:1. These thresholds come from the WCAG definition of "large text"
   (18pt / 14pt bold ≈ 24px / 18.66px bold). Harbor's token map ensures
   every token used for body-sized copy pairs only with background tokens
   that meet 4.5:1. See `exercise-04` for the token-pair validation
   table.
5. **No thin weights for text under 18px.** Reference: WCAG 2.1
   `1.4.11 Non-text Contrast` for graphical objects is adjacent reasoning
   — thin strokes at small sizes are perceptually a non-text-contrast
   problem; the rule internalizes that into the type system.
6. **User zoom and preferences are respected.** Sizes are `rem`, not `px`.
   The product does not override `-webkit-text-size-adjust` or lock
   font-size on the `html` element.

### 2.7 One-page system (the actual deliverable)

> **Harbor Typographic Voice System v0.1**
>
> **Faces:** Inter (UI, body, display). JetBrains Mono (code, literal
> text). Licenses: SIL OFL (Inter), Apache-2.0 (JetBrains Mono).
>
> **Weights in use:** 400, 500, 600. Everything else is banned.
>
> **Scale (rem / px / line-height):**
> `xs` 0.75/12/1.4 — `sm` 0.875/14/1.5 — `base` 1.0/16/1.6 — `md` 1.125/18/1.5 — `lg` 1.25/20/1.4 — `xl` 1.5/24/1.3 — `2xl` 2.0/32/1.2 — `3xl` 2.5/40/1.1.
>
> **Body default:** 16px. Never below `sm` for sentence copy; `xs` reserved
> for legal and adjacent metadata.
>
> **Line-height:** 1.5× for body blocks, 1.2× for headings. Measure
> 60–75ch, hard max 90ch.
>
> **Contrast:** normal text ≥ 4.5:1 against its background; large text
> (24px / 400 or 18px / 500) ≥ 3:1. Enforced by token-pair rules in
> `exercise-04`.
>
> **Italics:** off in product UI; allowed in long-form marketing for
> citations.
>
> **Open:** display-face revisit at Series A; monospace fallback stack to
> be formalized when the design system is extracted (`mod-107`).
>
> *Signed: \[Founding Designer] — 2026-01-12*

---

## 3. Validation steps

A reviewer validates the system in ~15 minutes using the following
sequence:

1. **Face count test.** Is the system 1 primary + at most 1 secondary?
   Three or more families at the founding stage is almost always
   over-reach; reject unless specifically justified (e.g., bilingual
   product with a non-Latin script).
2. **License check.** Are the chosen faces licensed for the actual
   surfaces (web, product, PDF, embedding)? If licensing is "we'll figure
   it out," reject — this is a real cost that founding teams miss.
3. **Scale cardinality.** Are there 7–9 steps? Fewer is impractical; more
   than ~ 9 becomes a guidelines document that nobody uses.
4. **Base size test.** Is body at 16px (or ≥ 15px with a stated reason)?
   14px body copy is rejected unless the product is a density-first tool
   (e.g., a terminal replacement) with an opt-in for larger body.
5. **Weight rules.** Are weights banned explicitly, with reasoning? If
   "all weights allowed," reject — the system has no voice.
6. **Line-height check.** Does body meet 1.5× line-height or is there a
   stated exception? If "default," reject — `1.4.12` of WCAG 2.1 is being
   relied on implicitly and must be stated.
7. **Measure rule.** Is there a max-width / max-ch for prose containers?
   Without it, marketing-site paragraphs will drift to 120ch and become
   unreadable.
8. **Zoom respect.** Are sizes in `rem` (or `em`), not pixel-locked? If
   `html { font-size: 14px !important }` appears anywhere, reject.
9. **Italics stance.** Does the system say something about italics (in or
   out, where)? Silent on italics is a sign that the system has not been
   thought through.
10. **One-page test.** Can the whole system fit on one page? If it is
    already a three-page document in month 3, it will be nine pages and
    unused in month 9.

A system that passes 1–7 and 10 is defensible to ship. Test 2 (license)
is the most commonly missed test and the most expensive one to miss.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **1 primary + ≤ 1 secondary** typeface, licensed for all intended surfaces | |
| ★2 | **Type scale** has 7–9 steps with explicit rem / px / line-height | |
| ★3 | **Body default = 16px** (or ≥ 15px with a stated justification) | |
| 4 | **Weight rules** — in-use list is small, banned list is explicit, reasoning given | |
| ★5 | **Line-height ≥ 1.5× for body blocks**, anchored to WCAG `1.4.12` | |
| 6 | **Measure rule** — max-ch for prose is specified | |
| ★7 | **Contrast integrated with type** — tokens at normal vs. large text thresholds are explicit per WCAG `1.4.3` | |
| 8 | **Zoom respected** — sizes in `rem`/`em`, no pixel-lock, `1.4.4` compliance | |
| 9 | **Italics stance** is explicit | |
| 10 | **System fits on one page** and a non-designer could apply it | |
| 11 | **Traceability to `exercise-01` identity brief** — face and weights match tone words | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22 pass,
14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Three-plus type families at founding stage.** "A display face, a UI
   face, a serif for long-form marketing." Each added face adds license,
   loading, and discipline cost; most founding teams cannot afford it.
   Fix: one primary + optional mono.
2. **14px body.** Decided because "it looks tighter." Fix: body at 16px
   is the default; density is earned by reducing padding, not by
   shrinking type.
3. **Thin weights for aesthetic.** 100 and 200 weights against a white
   background at 14–16px are a contrast and legibility failure for
   users with age-related low vision. Fix: ban thin weights in the
   system, and set a `500` minimum weight for text ≥ 18px.
4. **Pixel-locked `html` font-size.** Overrides user zoom; violates WCAG
   `1.4.4`. Fix: default to the browser's 16px root; use `rem`
   throughout.
5. **No measure rule.** Paragraphs drift to 120+ characters per line on
   wide screens. Fix: enforce a `max-width` in CSS for prose
   containers.
6. **Stylistic alternates on by default.** A "fun" ligature set on an
   otherwise neutral face. Fix: default off; allow a single named
   alternate set only if it is required by the brand and tested at
   scale.
7. **Letter-spacing nostalgia.** Negative letter-spacing on body copy
   because "it looks premium." Fix: letter-spacing only on tokens
   ≥ 24px; body copy at tracking 0.
8. **Treating line-height as a design preference.** "1.3 feels tighter,
   let's use it." Fix: 1.5× for body is a WCAG-aligned floor and should
   not be reduced on body blocks.
9. **Silent italics creep.** Italics used for "friendliness" in product
   copy. Fix: declare italics out of product UI, in only for long-form
   marketing citations.
10. **No license evidence.** The team embeds a paid face in the product
    binary without a per-user license. Fix: at the system-ship step,
    document the license and the number of covered users / domains.

---

## 6. References

### Official standards and frameworks

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C
  Recommendation, 2018) and 2.2 (W3C Recommendation, 2023). Specific
  success criteria used:
  - `1.4.3 Contrast (Minimum)` — 4.5:1 normal text, 3:1 large text.
  - `1.4.4 Resize text` — content and functionality must survive text
    zoom up to 200%.
  - `1.4.11 Non-text Contrast` — 3:1 for graphical objects that convey
    information; adjacent reasoning for thin strokes at small sizes.
  - `1.4.12 Text Spacing` — content must remain legible when users
    override line-height, letter-spacing, and word-spacing.
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **Unicode Standard** — not directly invoked by this exercise, but
  relevant when the type system must support non-Latin scripts. Logged
  for cross-module continuity. <https://home.unicode.org/>

- **NIST AI Risk Management Framework (AI RMF 1.0)** — not directly
  invoked here; referenced in `exercise-01` and inherited. Type choices
  that imply model behavior (e.g., italic emphasis used only on
  AI-generated content to signal provenance) must be consistent with
  transparency guidance. <https://www.nist.gov/itl/ai-risk-management-framework>

### Font licenses mentioned

- **Inter** — SIL Open Font License v1.1. <https://rsms.me/inter/>
- **JetBrains Mono** — Apache License 2.0. <https://www.jetbrains.com/lp/mono/>

### Local exercise context (practitioner, not official standard)

- "Modular scale," "measure," "type token," and "semantic role" are
  typography practitioner vocabulary. The exercise uses them as working
  tools.
- Specific weight rules (banning 100, 200, 300, 800, 900) are an
  opinionated founding-stage default aligned to the *Harbor* identity
  brief. Other brands may permit different weights; the rubric scores
  the *presence of explicit rules*, not the specific exclusions.
- The *Harbor* scenario is a hypothetical fixture continuous with
  `mod-103`, `mod-106 exercise-01`, and `mod-106 exercise-02`. It is
  not a claim about a real company.
