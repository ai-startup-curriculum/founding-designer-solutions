# exercise-03: WAVE and axe Scan and Triage — Reference Solution

> Module: `mod-109-accessibility-and-inclusive-design`
> Exercise: Run WAVE and axe scans against the product, triage the output,
> and produce a de-duplicated, severity-ranked issue list that a 1–2
> person team can act on this sprint without drowning in noise.

> Source policy note: this is an **implementation exercise**. Scanner
> output varies across versions; the schemas, rule IDs, and severity
> mapping shown here match the publicly documented behaviour of WAVE
> (WebAIM) and axe-core (Deque). The *Harbor* scan counts, defect
> excerpts, and CI config are hypothetical fixtures. Every WCAG
> criterion cited is the real criterion as published by W3C. See
> [References](#6-references).

---

## 1. Solution overview

Automated accessibility scanners are **necessary and insufficient**.
They are extremely good at catching missing `alt`, empty labels, bad
heading orders, insufficient contrast, and duplicate landmark roles.
They cannot judge whether an `alt` is *appropriate*, whether a reading
order *makes sense*, or whether a keyboard focus trap *is intentional*.
Deque's 2021 *Automated Accessibility Coverage Report*
(<https://www.deque.com/automated-accessibility-coverage-report/>)
measured axe-core at 57% of issues by volume across ~2,000 audits; the
long-standing practitioner rule-of-thumb for per-criterion coverage is
lower (often quoted as 20–30%). Either way, the remaining failures
require manual AT walkthrough (`exercise-04`).

The deliverable for this exercise has four parts:

1. **Scan matrix** — the pages scanned, the tools used (WAVE, axe
   browser extension, axe-core in Playwright/Vitest), and each tool's
   version.
2. **Raw-output capture** — JSON (axe) and screenshot/export (WAVE)
   per page, stored in `audit/<yyyy-mm-dd>/`.
3. **Triaged issue list** — deduplicated across scanners and across
   pages, with a canonical ID, affected pages, WCAG criterion,
   severity, scanner-confidence tier, and proposed fix.
4. **CI wiring** — axe-core run in CI against a representative set of
   pages/components, with a budget: zero `critical` issues, no new
   `serious` issues vs. main, and a diff that is reviewable in
   < 2 minutes.

Three pitfalls the triage must avoid:

- **Counting duplicates as findings.** A missing landmark role on the
  template produces one defect, not 400 defects (one per page).
- **Elevating "needs review" flags to defects.** WAVE flags many
  "Alerts" that may or may not be defects — treat them as leads, not
  claims.
- **Silencing failures to green the CI.** If you add `exclude` rules to
  axe-core, every exclusion must be documented with a rationale and a
  review date.

---

## 2. Implementation — Worked answer (Harbor scan + triage)

### 2.1 Scan matrix

| Page | URL | WAVE | axe browser ext. | axe-core in CI |
|---|---|---|---|---|
| S1 marketing | `/` | ✅ | ✅ | ✅ |
| S2 signup | `/signup` | ✅ | ✅ | ✅ (headless Playwright) |
| S3 connect-consent | `/connect` | ✅ | ✅ | ✅ |
| S4 first-run inbox (streaming) | `/inbox` (freshly connected) | ✅ (static capture) | ✅ (dynamic) | ✅ (with streaming stub) |
| S5 classified inbox | `/inbox` (seeded) | ✅ | ✅ | ✅ |
| Pricing | `/pricing` | ✅ | ✅ | ✅ |
| Settings | `/settings` | partial (behind auth) | ✅ | ✅ |

**Tooling and versions (recorded in metadata):**

- WAVE browser extension `<X.Y.Z>` by WebAIM.
- axe DevTools browser extension `<X.Y.Z>` by Deque.
- `@axe-core/playwright` `<X.Y.Z>` wired into the e2e test runner.
- axe rules config: all WCAG 2.2 AA tags enabled (`wcag2a`, `wcag2aa`,
  `wcag21a`, `wcag21aa`, `wcag22a`, `wcag22aa`), plus `best-practice`
  (warned, not failed).

### 2.2 Raw-output capture

Each scanner emits a machine-readable report. Example axe-core JSON
shape:

```json
{
  "testEngine": {"name": "axe-core", "version": "4.X.Y"},
  "testEnvironment": {"userAgent": "…", "windowWidth": 1440},
  "testRunner": {"name": "axe"},
  "url": "https://app.harbor.test/inbox",
  "timestamp": "2026-11-20T15:42:13Z",
  "violations": [
    {
      "id": "color-contrast",
      "impact": "serious",
      "tags": ["wcag2aa", "wcag143"],
      "description": "Elements must meet minimum color contrast ratio thresholds",
      "help": "Elements must have sufficient color and background contrast",
      "helpUrl": "https://dequeuniversity.com/rules/axe/4.X/color-contrast",
      "nodes": [
        {
          "target": ["#filter-chip-eyes > span.chip__label"],
          "html": "<span class='chip__label'>Needs your eyes</span>",
          "failureSummary": "Fix any of the following: Element has insufficient color contrast of 3.08 (foreground color: #4a90e2, background color: #ffffff, font size: 14.0pt, font weight: 400). Expected contrast ratio of 4.5:1"
        }
      ]
    }
  ],
  "passes": [ /* … */ ],
  "incomplete": [ /* "needs manual review" */ ],
  "inapplicable": [ /* rule did not apply */ ]
}
```

WAVE's output has four categories: **Errors**, **Contrast errors**,
**Alerts**, and **Features** (plus Structural Elements and ARIA
counts). Errors and Contrast errors are the direct analogues of
axe-core violations; Alerts are "needs review."

**Storage convention:**

```
audit/
  2026-11-20/
    s1-landing.axe.json
    s1-landing.wave.png
    s2-signup.axe.json
    …
    triage.md
```

### 2.3 Triage: dedup, severity, fix

The triage merges scanner output into one canonical list. Key rules:

- **Rule-ID keyed dedup across pages.** If `color-contrast` fires on
  5 pages because the `signal/brand` hex is used everywhere, that is
  **one finding** with 5 affected pages — not 5 findings.
- **DOM-selector keyed dedup within a page.** If a component appears
  twice on a page and both fire, that is one finding with a count of 2.
- **Cross-scanner dedup.** If both WAVE and axe report "empty link"
  on the same element, that is one finding. The triage ID is new;
  the scanner IDs are kept as cross-references.
- **"Incomplete" / Alert handling.** These are triage leads, not
  findings. They move to a separate "needs review" list and are
  resolved to either a new finding (confirmed) or a documented
  dismissal.

Severity mapping — axe-core already provides `impact`, WAVE does not.
Harmonised scale:

| Local severity | axe `impact` | WAVE equivalent | Meaning |
|---|---|---|---|
| **S1 Blocker** | `critical` | Error that blocks keyboard or SR usage | Journey cannot be completed by an affected user |
| **S2 Serious** | `serious` | Error / Contrast error | Significant friction or exclusion for one or more AT configs |
| **S3 Moderate** | `moderate` | Alert reviewed-and-confirmed | Friction; journey completable |
| **S4 Minor** | `minor` | "Feature" misuse, minor alert | Polish |

**Triage table (Harbor, 2026-11-20):**

| ID | Rule (axe / WAVE) | WCAG | Severity | Pages | Count | Proposed fix | Owner |
|---|---|---|---|---|---|---|---|
| T-001 | `color-contrast` / Contrast error | 1.4.3 | S2 | S1, S4, S5, Pricing | 12 | Rebalance `signal/brand` from `#4A90E2` → `#0E55C1` (per `mod-106 exercise-04`); audit downstream usages | Brand + FE |
| T-002 | `button-name` / `empty_button` | 4.1.2 | S1 | S5, Settings | 7 | Add `aria-label` to icon-only quick-action buttons in `<MailRowActions>` | FE |
| T-003 | `aria-required-children` | 1.3.1 | S2 | S5 | 1 | `role="listbox"` on `<div>` has text-node children instead of `role="option"`; fix pattern or drop the role (see `exercise-02` pattern selection) | FE |
| T-004 | `region` (axe best-practice) | 1.3.1 | S3 | S1 | 1 | Wrap main content in `<main>`; hero section currently lives outside any landmark | FE |
| T-005 | `link-name` / `empty_link` | 2.4.4, 4.1.2 | S1 | S1 | 1 | Social-link icons in footer have no accessible name; add `aria-label` | FE |
| T-006 | `label` / `label_missing` | 3.3.2, 4.1.2 | S1 | S2, S3 | 4 | Signup inputs have `placeholder` only; add `<label>` and link via `htmlFor` | FE |
| T-007 | `meta-viewport` | 1.4.4 | S2 | all | 1 | `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">` blocks zoom; remove `maximum-scale` | FE |
| T-008 | `heading-order` | 1.3.1 | S3 | S1 | 1 | Feature grid uses `<h4>` under `<h2>` with no intermediate `<h3>` | Content + FE |
| T-009 | `aria-hidden-focus` | 4.1.2 | S1 | S5 | 2 | Collapsed accordion content has `aria-hidden="true"` but its inner button is still focusable; sync the two | FE |
| T-010 | `color-contrast` (focus outline) / Contrast error | 1.4.11 | S2 | all | 1 | Global focus outline uses `signal/brand` on a `signal/brand` filled button; outline disappears | FE |
| T-011 | Alert: `redundant_link` (WAVE) | — | S4 | S1 | 3 | Same URL on image and adjacent text; add `tabindex="-1"` on image link or combine into one | FE |

**Not findings — moved to "needs review" and resolved:**

- WAVE Alert `possible_heading` — a `<p>` styled as a heading. Review
  outcome: it *is* decorative; no change. Documented.
- axe `incomplete` on `color-contrast` for text-on-image hero — review
  outcome: text has a sufficient scrim layer, measured ratio 4.9:1.
  Documented.
- axe `incomplete` on `aria-input-field-name` for a custom combobox —
  review outcome: name resolves through `aria-labelledby` reference
  chain; axe cannot follow it statically. Documented.

**Dismissals (with rationale and review date):**

- `landmark-no-duplicate-banner` disabled for Storybook-only pages
  where the preview iframe host and the rendered component each expose
  a `<header>`. Scope the dismissal to Storybook URLs, not production;
  re-check after any Storybook major upgrade. Review 2026-02-01.

### 2.4 CI wiring

`playwright.a11y.spec.ts`:

```ts
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

const PAGES = ["/", "/signup", "/connect", "/inbox", "/pricing", "/settings"];

for (const path of PAGES) {
  test(`a11y: ${path} has no critical/serious violations`, async ({ page }) => {
    await page.goto(path);
    await page.waitForLoadState("networkidle");
    const results = await new AxeBuilder({ page })
      .withTags(["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22a", "wcag22aa"])
      .analyze();

    const blocking = results.violations.filter(
      (v) => v.impact === "critical" || v.impact === "serious"
    );
    if (blocking.length) {
      console.log(JSON.stringify(blocking, null, 2));
    }
    expect(blocking, "no critical/serious a11y violations").toHaveLength(0);
  });
}
```

**CI budget rules:**

- **PR gate:** zero `critical`, zero `serious`. `moderate` and `minor`
  reported but not failing.
- **Trend check:** the total count of `moderate` findings must not
  increase vs. the base branch; if it does, PR is marked for review.
- **No silent `exclude`.** Any `.exclude("#selector")` call must be
  accompanied by a comment `// a11y-exclude: <reason>, review <date>`
  and a test that asserts the exclusion still applies.

### 2.5 Triage one-pager

> **Harbor a11y scan triage — v0.1**
>
> **Scan date:** `<YYYY-MM-DD>`. **Tools:** WAVE, axe DevTools,
> axe-core/Playwright. **Pages scanned:** 7.
>
> **Findings after dedup:** 11 canonical issues.
>
> **S1 Blockers (fix this week):** T-002 (icon buttons), T-005 (empty
> link), T-006 (missing labels), T-009 (aria-hidden focus).
>
> **S2 Serious (fix this month):** T-001 (brand contrast), T-003
> (listbox children), T-007 (zoom block), T-010 (focus outline).
>
> **S3 Moderate / S4 Minor (next):** T-004, T-008, T-011.
>
> **CI:** gated on 0 critical / 0 serious; moderate-trend informational.
>
> **Open "needs review" leads:** 3 — all with documented resolutions
> stored in `audit/2026-11-20/triage.md`.
>
> **Scanner floor is not the ceiling.** This triage does not replace
> the manual AT walkthrough in `exercise-04`; expected ratio of
> scanner-caught to manually-caught defects at this stage is roughly
> 1:1, concentrated in semantic-correctness and dynamic-content
> failures.

---

## 3. Validation steps

1. **Scan coverage.** Were all primary journey pages scanned by both
   WAVE and axe? Missing pages → incomplete triage.
2. **Both static and dynamic.** Was axe-core run after the page's
   dynamic content loaded (streaming, hydrated widgets)? WAVE's
   extension captures the DOM at scan time; axe-core in Playwright
   can wait. Both are needed.
3. **Dedup discipline.** Pick 3 findings; verify each one is counted
   once per canonical issue, not once per occurrence.
4. **"Needs review" resolved.** Every `incomplete` (axe) and `Alert`
   (WAVE) is either promoted to a finding or documented as dismissed
   with a rationale.
5. **Severity integrity.** Do S1 findings actually block the journey
   for a named AT configuration? If an S1 is really a polish item,
   the scale has decayed.
6. **Fix path per finding.** Every finding has an owner, a proposed
   fix, and a WCAG criterion it closes. "Investigate" is not a fix.
7. **CI gate wired.** Is the CI pipeline actually blocking critical
   and serious issues? Does it run on every PR?
8. **No silent excludes.** `grep -R "exclude(" test/` returns only
   lines with a documented rationale and review date.
9. **Scanner version pinning.** Are scanner versions recorded in the
   audit metadata? Rule output changes across versions; without
   pinning, re-scanning produces unexplained diffs.
10. **Known false positives.** Are known-false-positive axe rules
    (e.g., `color-contrast` on text with a scrim layer) documented in
    a repo-level `.axe-ignore.md` with the file, selector, and
    rationale?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Scan matrix** lists pages × tools × versions | |
| ★2 | **Raw outputs captured** and versioned under `audit/<date>/` | |
| ★3 | **Triage deduplicated** across pages, components, and scanners | |
| ★4 | **Severity scale harmonised** across WAVE and axe with explicit mapping | |
| ★5 | **Every S1/S2 finding** has WCAG criterion + fix + owner | |
| ★6 | **CI wiring** blocks critical and serious violations | |
| 7 | **"Needs review" leads** resolved to finding or documented dismissal | |
| 8 | **Dismissals audited** with rationale and review date | |
| 9 | **Known false positives** documented in a tracked ignore list | |
| 10 | **Scanner floor explicitly stated** — not a substitute for manual AT walkthrough | |
| 11 | **Triage one-pager** reads in 3 minutes and leads straight to the blockers | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Counting duplicates as findings.** 400 "empty button" nodes
   across 400 pages ≠ 400 findings. Fix: dedup by rule ID + component
   selector; 400 affected pages is a *count on* one finding.
2. **Scanner-only coverage.** Passing axe ≠ WCAG conformance. Fix:
   declare the scanner floor and plan the manual AT walkthrough
   (`exercise-04`) as a required second stage.
3. **Treating WAVE Alerts as defects.** Alerts are leads, not claims.
   Fix: review each, promote or document a dismissal.
4. **`axe-core` silenced to green CI.** Excluding `color-contrast`
   because the brand team wants a lighter blue. Fix: file a finding,
   do not silence the rule.
5. **No version pinning.** Scanner rule output drifts; re-scans
   look like regressions that aren't. Fix: pin versions; upgrade
   deliberately with a changelog diff.
6. **Running axe at `load`, not `networkidle`.** Dynamic components
   are missed. Fix: wait for the application's "ready" signal before
   scanning.
7. **Ignoring `incomplete`.** Incomplete items are not pass — they
   are "the engine cannot decide." Fix: each incomplete gets a
   manual resolution.
8. **CI budget stuck at "0 criticals" only.** Serious violations
   drift in. Fix: budget is 0 critical and 0 serious as the floor.
9. **Running scans only on desktop viewport.** Mobile layouts
   collapse labels, hide focus, shrink targets. Fix: scan at the
   project's supported viewport range.
10. **Fixing "contrast" by darkening a hue by one step and
    re-scanning.** Scanner passes; design system diverges. Fix: fix
    at the token level (per `mod-106 exercise-04`), not per usage.

---

## 6. References

### Official standards and frameworks

- **W3C WCAG 2.2** — ground truth for every criterion in the triage
  (`1.4.3`, `1.4.4`, `1.4.11`, `1.3.1`, `2.4.4`, `3.3.2`, `4.1.2`,
  `4.1.3`). <https://www.w3.org/TR/WCAG22/>

- **W3C WAI-ARIA 1.2** — authoritative for the `role="listbox"` /
  `role="option"` child requirements used in finding T-003.
  <https://www.w3.org/TR/wai-aria-1.2/>

- **W3C ARIA Authoring Practices Guide (APG)** — practical pattern
  guidance referenced in fix notes.
  <https://www.w3.org/WAI/ARIA/apg/>

- **NIST AI Risk Management Framework (AI RMF 1.0)** — the triage
  inherits the framework's traceability theme: every finding must
  tie to a criterion and a fix path; silent dismissals are
  disallowed. `GOVERN 1.4` (documented governance of risk) is the
  relevant anchor. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** —
  cross-module pointers; not invoked by a specific finding.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Practitioner tools (not official standards)

- **WAVE** by WebAIM — <https://wave.webaim.org/>. Public, free.
- **axe-core** by Deque — <https://github.com/dequelabs/axe-core>.
  Open source.
- **axe DevTools (browser extension)** —
  <https://www.deque.com/axe/browser-extensions/>.
- **@axe-core/playwright** —
  <https://www.npmjs.com/package/@axe-core/playwright>.
- **Deque University rule reference** — per-rule explanations for
  every `axe` rule ID. <https://dequeuniversity.com/rules/axe/>

### Local exercise context

- The *Harbor* scan counts, rule firings, and fix owners are
  hypothetical fixtures continuous with the `exercise-01` journey
  audit.
- "T-NNN" IDs and the four-tier severity scale (S1–S4) are
  practitioner conventions, not WCAG terminology.
- The "coverage of automated scanners" figure varies by methodology.
  Deque's 2021 *Automated Accessibility Coverage Report* reports 57%
  of issues by volume for axe-core
  (<https://www.deque.com/automated-accessibility-coverage-report/>);
  the older practitioner rule-of-thumb for per-criterion coverage is
  commonly quoted as 20–30%. Cite the specific figure and methodology
  when quoting externally.
