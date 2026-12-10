# exercise-01: WCAG 2.2 AA Journey Audit — Reference Solution

> Module: `mod-109-accessibility-and-inclusive-design`
> Exercise: Pick one end-to-end user journey, walk it against the Web Content
> Accessibility Guidelines (WCAG) 2.2 Level AA, and produce a journey audit
> that names which success criteria are met, which are at risk, and which
> are failing — in a form a 1–2 person team can act on this week.

> Source policy note: this is a **design / analysis exercise**. The worked
> example uses the hypothetical *Harbor* AI inbox assistant (continuous with
> `mod-103`, `mod-106`). All findings, counts, and remediation tasks about
> Harbor are labelled as fixture. Every criterion cited is the real,
> official WCAG 2.2 Level AA criterion as published by W3C (see
> [References](#6-references)); the audit frame is standards-grounded even
> when the UI example is hypothetical.

---

## 1. Solution overview

A WCAG 2.2 AA **journey audit** is not a pass/fail stamp on an entire
product. It is a scoped assessment that picks **one critical path** — sign
up, onboarding, the primary workflow, or a known pain point — and walks it
screen-by-screen against the Level A and Level AA success criteria, tagging
each criterion with one of four states:

- **PASS** — the journey meets the criterion on this screen.
- **FAIL** — the criterion is violated; blocking defect.
- **AT RISK** — not currently violated, but a close call that is likely to
  regress (e.g., contrast at 4.6:1 for a brand hue the marketing team wants
  to lighten).
- **N/A** — the criterion does not apply to this screen (e.g., `1.2.2
  Captions` on a screen with no pre-recorded video).

The deliverable has five parts:

1. **Journey map** — the screens, actions, and decision points being
   audited, numbered S1…Sn.
2. **Criterion checklist** — for each screen, the applicable Level A and
   Level AA criteria with state (PASS / FAIL / AT RISK / N/A) and evidence.
3. **Findings log** — numbered findings with WCAG criterion, severity,
   affected users, reproduction, and proposed fix.
4. **Remediation plan** — grouped by sprint-sized effort: fix-this-week,
   fix-this-month, fix-before-GA, deferred-with-mitigation.
5. **Audit metadata** — journey name, scope, date, auditor, assistive
   technology (AT) configurations used, browser/OS matrix.

**Why "journey" not "whole product":** a founding team cannot audit every
screen every week. A journey audit scopes the work to the paths that matter
most (the ones users actually walk) and can be re-run in half a day. It
also lets the audit output map directly to engineering tickets without the
intermediate "which screens does this affect?" step.

**What WCAG 2.2 AA actually requires:** WCAG 2.2 adds nine new success
criteria to WCAG 2.1 (six at Level AA or below; three at Level AAA). The
Level AA additions that most commonly bite a founding-stage AI product are:

- `2.4.11 Focus Not Obscured (Minimum)` — focused elements cannot be fully
  hidden by sticky headers, cookie banners, or AI side-panels.
- `2.4.12 Focus Not Obscured (Enhanced)` — AAA; stricter version.
- `2.5.7 Dragging Movements` — any drag operation must have a
  single-pointer alternative (keyboard, button, picker).
- `2.5.8 Target Size (Minimum)` — interactive targets ≥ 24×24 CSS pixels
  (with exceptions for inline, spacing, user-agent-controlled, and
  equivalent-elsewhere cases).
- `3.2.6 Consistent Help` — help mechanisms appear in the same relative
  order across pages when present.
- `3.3.7 Redundant Entry` — information previously entered in a process
  does not need to be re-entered.
- `3.3.8 Accessible Authentication (Minimum)` — no cognitive function
  tests (remembering passwords, solving puzzles) unless an alternative,
  object-recognition, or personal-content method is available.

For AI products specifically, the audit must also check:

- **AI output surfaces** (streamed completions, model summaries,
  classification labels) against `1.3.1 Info and Relationships`, `4.1.2
  Name, Role, Value`, and `4.1.3 Status Messages` — because AI output is
  often dynamically injected and frequently invisible to assistive tech.
- **Confidence indicators, uncertainty copy, and error states** against
  `1.4.1 Use of Color` and `1.3.3 Sensory Characteristics` — colour alone
  is not enough; shape/icon/text must also carry the signal.

---

## 2. Implementation — Worked audit (Harbor onboarding journey)

### 2.1 Scope

**Journey:** Harbor onboarding — from landing page sign-up through first
successful inbox classification.

**Screens (5):**

- **S1** — Marketing landing page (`/`), primary CTA "Try Harbor."
- **S2** — Sign-up form (`/signup`), email + OAuth options.
- **S3** — Mailbox-connection consent screen (`/connect`), explaining what
  Harbor will and will not do (`"Harbor reads and sorts. It never sends."`).
- **S4** — First-run empty state (`/inbox`), while Harbor is reading the
  initial 30 messages (streaming progress + skeletons).
- **S5** — First classified inbox view (`/inbox` with results), showing
  "Needs your eyes" / "Digest" / "Archive" labels with confidence.

**Audit configurations (recorded in metadata):**

- **Browsers**: Chrome 130 (latest stable at audit date), Firefox 131,
  Safari 18.
- **AT**: NVDA 2024.4 + Firefox (Windows), VoiceOver + Safari (macOS and
  iOS), TalkBack + Chrome (Android).
- **Zoom**: 200% desktop zoom, 400% reflow test.
- **Reduced motion**: `prefers-reduced-motion: reduce` enabled.
- **Keyboard-only**: tabbed through the journey with no mouse/trackpad.
- **High contrast**: `forced-colors: active` (Windows High Contrast Mode).

### 2.2 Criterion checklist (summary extract)

Only screens S1 and S5 are shown in full below for space; the real
deliverable covers every screen. Criteria are abbreviated; see §6 for the
full canonical text.

**S1 — Marketing landing page**

| WCAG # | Criterion | State | Evidence |
|---|---|---|---|
| 1.1.1 | Non-text content | PASS | Hero illustration `alt=""` (decorative); product screenshots have descriptive alt. |
| 1.3.1 | Info and relationships | AT RISK | Feature grid uses `<div>` + background-image; works visually but the "AI confidence" caption is positioned by CSS, not DOM. Fix with `<figure>` + `<figcaption>`. |
| 1.4.3 | Contrast (minimum) | FAIL | Headline `signal/brand` on `surface/0` renders `#4A90E2` on white at ~ 3.1:1 (needs ≥ 4.5:1 for normal text). |
| 1.4.11 | Non-text contrast | PASS | Primary button meets 3:1 against background; focus ring `signal/brand` at 2px, 3:1+. |
| 2.1.1 | Keyboard | PASS | All CTAs reachable via Tab; focus order matches reading order. |
| 2.4.7 | Focus visible | AT RISK | Focus outline removed on `button:hover` via `outline: none` (common regression). |
| 2.4.11 | Focus not obscured (min) | FAIL | Sticky header covers the top-row CTA when it receives focus from Tab. |
| 2.5.8 | Target size (min) | PASS | Primary CTA 48×48; footer links 24×24+ with adequate spacing. |
| 3.1.1 | Language of page | PASS | `<html lang="en">`. |
| 3.3.2 | Labels or instructions | N/A | No inputs on this screen. |
| 4.1.2 | Name, role, value | PASS | All interactive controls are native `<button>` / `<a>`. |

**S5 — First classified inbox view**

| WCAG # | Criterion | State | Evidence |
|---|---|---|---|
| 1.1.1 | Non-text content | AT RISK | Avatar images have `alt="<name>'s avatar"`, which is redundant with adjacent visible name. Prefer `alt=""`. |
| 1.3.1 | Info and relationships | FAIL | Classification label ("Needs your eyes") rendered as a styled `<span>` sibling to the mail subject, with no programmatic association. Screen reader announces the subject and label as a single run with no indication that the label describes the subject. |
| 1.4.1 | Use of color | FAIL | Confidence is shown as a coloured dot only (green/yellow/red) with no icon, label, or `title`. |
| 1.4.3 | Contrast (minimum) | PASS | All text pairings meet 4.5:1 (per mod-106 exercise-04 audit). |
| 1.4.11 | Non-text contrast | FAIL | Confidence dot `#F2B84B` on `surface/0` renders at ~ 1.9:1; below 3:1 for meaningful graphics. |
| 2.1.1 | Keyboard | FAIL | Mail items are `<div role="button">` with `onclick` only; no Enter/Space handler, and `tabindex` is missing on 8/10 items. |
| 2.4.3 | Focus order | PASS | When focus does land, tab order matches visual order. |
| 2.4.11 | Focus not obscured (min) | PASS | Nothing obscures focused rows. |
| 2.5.7 | Dragging movements | FAIL | "Drag to Digest" gesture on each mail row has no non-drag alternative (no "Move to…" menu, no keyboard shortcut). |
| 2.5.8 | Target size (min) | AT RISK | Mail-row quick-action icons are 20×20 with 2px spacing; below the 24×24 minimum and not covered by the spacing exception. |
| 3.3.7 | Redundant entry | N/A | No re-entry of previously provided info on this screen. |
| 4.1.2 | Name, role, value | FAIL | "Needs your eyes" filter chip uses `<div>` + click handler; no role, no `aria-pressed` for the toggled state. |
| 4.1.3 | Status messages | FAIL | Classification completions ("Moved to Digest") appear in a toast but the toast is not in an ARIA live region, so screen readers do not announce the outcome of the AI action. |

### 2.3 Findings log

Each finding is numbered `F-01`, `F-02`, … and includes criterion,
severity, affected users, repro, and fix. Severity scale:

- **S1 (Blocker)** — journey cannot be completed by an affected user.
- **S2 (Serious)** — journey is completable but with significant friction
  or exclusion of one or more AT configurations.
- **S3 (Moderate)** — friction or inconsistency; does not block the
  journey.
- **S4 (Minor)** — polish; does not block or exclude.

Illustrative subset (actual log covers all FAIL/AT RISK rows above):

**F-01 — Mail items are not keyboard-operable**
- Criterion: `2.1.1 Keyboard` (Level A).
- Severity: **S1 Blocker.**
- Affected users: keyboard-only users, screen-reader users, users of
  switch devices.
- Repro: On S5, Tab from the sidebar into the mail list. 8/10 items do
  not receive focus; the 2 that do have no Enter/Space handler to open
  the mail body.
- Fix: replace `<div role="button">` with `<button type="button">` or
  use the Radix `@radix-ui/react-slot` + `AccessibleButton` wrapper from
  `exercise-02`. Add `onKeyDown` handling for Enter/Space if a `<div>`
  must remain for layout reasons.

**F-02 — Classification label not programmatically associated**
- Criterion: `1.3.1 Info and Relationships` (Level A).
- Severity: **S2 Serious.**
- Affected users: screen-reader users.
- Repro: With NVDA, Tab into a mail row (assuming F-01 is fixed). NVDA
  reads: *"From Serena Acme Capital your Series A diligence packet
  needs your eyes weak signal."* The label and subject run together
  with no pause or role.
- Fix: structure mail row as
  ```html
  <article aria-labelledby="mail-123-subject" aria-describedby="mail-123-label">
    <h3 id="mail-123-subject">Your Series A diligence packet</h3>
    <p class="sender">From Serena (Acme Capital)</p>
    <p id="mail-123-label">
      <span class="sr-only">Classification: </span>Needs your eyes
      <span class="sr-only">— weak signal</span>
    </p>
  </article>
  ```
- Tests: `aria-labelledby` and `aria-describedby` references resolve;
  screen reader announces "article, Your Series A diligence packet,
  Classification Needs your eyes, weak signal."

**F-03 — Confidence conveyed by colour only**
- Criterion: `1.4.1 Use of Color` (Level A) and `1.4.11 Non-text
  Contrast` (Level AA).
- Severity: **S2 Serious.**
- Affected users: users with colour-vision deficiencies, users with
  high-contrast mode, users whose displays mis-render brand hues.
- Repro: On S5, the three-state confidence dot is distinguishable by
  colour only. In Windows High Contrast Mode all three dots render as
  the system's `ButtonText` colour and are indistinguishable.
- Fix: replace dot with a short text label plus icon
  (`Strong ●●●`, `Moderate ●●○`, `Weak ●○○`) — three filled vs. hollow
  dots encode the signal without hue. Add `aria-label="Confidence:
  weak"` to the icon.

**F-04 — Status messages not announced**
- Criterion: `4.1.3 Status Messages` (Level AA).
- Severity: **S2 Serious.**
- Affected users: screen-reader users.
- Repro: With NVDA, press the "Move to Digest" shortcut. Nothing is
  announced; the toast appears and disappears silently.
- Fix: render the toast inside `<div role="status" aria-live="polite">`
  (persistent container that receives text updates; do **not** create
  the region on each toast, or the first announcement is often dropped).

**F-05 — Drag-only interaction**
- Criterion: `2.5.7 Dragging Movements` (Level AA, WCAG 2.2 new).
- Severity: **S2 Serious.**
- Affected users: users with motor disabilities, screen-reader users,
  keyboard-only users, trackpad users with gesture difficulty.
- Repro: On S5, the only way to move mail to Digest is a horizontal
  drag gesture.
- Fix: add a "Move to…" menu accessible via the quick-action bar and a
  keyboard shortcut (`m, d` for "move to digest"); keep the drag as a
  convenience, not the primary path.

**F-06 — Focus obscured by sticky header**
- Criterion: `2.4.11 Focus Not Obscured (Minimum)` (Level AA, WCAG 2.2
  new).
- Severity: **S2 Serious.**
- Affected users: keyboard-only users, users with low vision tracking
  focus.
- Repro: On S1, Tab from the top of the page; the first focused CTA
  disappears entirely under the 56px sticky header.
- Fix: add `scroll-margin-top: 64px` to focusable elements near the top
  of each section, or use `scroll-padding-top` on the scrolling
  container.

### 2.4 Remediation plan

Grouped by effort. Each entry names the finding(s), the owner, and the
WCAG criterion(a) being closed.

**Fix this week (blockers before user testing with AT users):**
- F-01 Keyboard operability (`2.1.1`) — Owner: FE Eng. Est: 1 day.
- F-03 Colour-only confidence (`1.4.1`) — Owner: Design + FE. Est:
  0.5 day (icon addition + token change).
- F-04 Status messages (`4.1.3`) — Owner: FE Eng. Est: 0.5 day.
- F-06 Focus obscured (`2.4.11`) — Owner: FE Eng. Est: 0.5 day.

**Fix this month:**
- F-02 Programmatic association (`1.3.1`) — Owner: Design + FE. Est:
  1 day (semantic restructure of mail row, reusable `<MailRow>`
  component).
- F-05 Drag alternative (`2.5.7`) — Owner: PM + FE. Est: 2 days
  (move-to menu + keyboard shortcut).
- S1 heading contrast (`1.4.3`) — Owner: Brand + FE. Est: 0.5 day.

**Fix before GA:**
- Target-size pass across all quick-actions (`2.5.8`) — Owner: Design.
- Full re-audit at 400% reflow and `forced-colors: active`.
- Add AT config matrix to CI (axe-core + Playwright keyboard tests).

**Deferred with mitigation:**
- Captions / audio description on the marketing hero video (`1.2.2`,
  `1.2.5`) — currently no audio-only content, revisit when hero video
  changes.

### 2.5 Audit one-pager (executive summary)

> **Harbor Onboarding — WCAG 2.2 AA Journey Audit v0.1**
>
> **Scope:** 5 screens, S1 marketing → S5 first classified inbox.
> **Date:** `<YYYY-MM-DD>`. **Auditor:** `<name>` (founding designer).
> **AT matrix:** NVDA+Firefox, VoiceOver+Safari (mac & iOS), TalkBack+
> Chrome, keyboard-only, 200% zoom, 400% reflow, `prefers-reduced-motion`,
> Windows High Contrast.
>
> **Summary counts:** 6 FAIL findings (2 Level A, 4 Level AA),
> 4 AT RISK rows, 48 PASS rows.
>
> **Blockers before AT-user testing (this week):** F-01, F-03, F-04,
> F-06.
>
> **Carrying risks (fix this month):** F-02, F-05, S1 contrast.
>
> **Deferred with mitigation:** captioning criteria — no audio content
> currently.
>
> **Re-audit trigger:** any change to the mail-row component, any new
> AI-output surface, any change to the sticky header offset.

---

## 3. Validation steps

A reviewer validates the journey audit in ~30 minutes:

1. **Scope test.** Is the journey explicitly listed as a numbered set of
   screens (S1…Sn), with entry and exit points? If "we audited the whole
   product," reject — a founding-stage team cannot do that credibly in
   one pass.
2. **Criterion coverage.** For each screen, are all applicable Level A
   and Level AA criteria listed, even the N/A ones? Missing rows read as
   skipped work.
3. **Evidence requirement.** Does every FAIL and AT RISK row have
   concrete evidence (DOM snippet, AT quote, screenshot pointer)? Audits
   without evidence are un-actionable.
4. **AT matrix.** Was the audit actually run on at least one
   screen-reader + browser pair? "Checked with axe only" is not a journey
   audit.
5. **WCAG 2.2 criteria present.** Are `2.4.11`, `2.5.7`, `2.5.8`, `3.2.6`,
   `3.3.7`, `3.3.8` checked (where applicable)? An audit that cites only
   WCAG 2.1 is stale.
6. **Severity discipline.** Are Level A violations and keyboard /
   screen-reader blockers rated S1 or S2? If every finding is S3, the
   severity scale is being used to avoid work.
7. **Finding → fix traceability.** Does every finding list the fix, the
   owner, and the WCAG criterion it closes? A finding without a fix path
   is a complaint, not an audit entry.
8. **Re-audit trigger.** Does the audit name specific events that
   invalidate it (new component, new AI surface)? If not, the audit will
   not be re-run.
9. **AI surface coverage.** Are streaming outputs, confidence indicators,
   and status toasts explicitly checked against `1.4.1`, `1.3.1`,
   `4.1.3`? Non-AI audits routinely miss these.
10. **One-pager.** Can an engineer who did not read the full audit pick
    up the one-pager and act on the blockers?

A journey audit that passes 1, 3, 4, 7, 9, and 10 is defensible to ship
to engineering. Test 4 (real AT use) is the most commonly skipped.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Journey scoped** as a numbered screen list with entry/exit points | |
| ★2 | **Audit matrix** (browser × AT × zoom × contrast) recorded in metadata | |
| ★3 | **Criterion-by-screen checklist** covers every applicable Level A + AA criterion | |
| ★4 | **WCAG 2.2 new criteria** (2.4.11, 2.5.7, 2.5.8, 3.2.6, 3.3.7, 3.3.8) explicitly checked where applicable | |
| ★5 | **Every FAIL / AT RISK** has evidence + reproduction + fix + owner | |
| ★6 | **AI-specific criteria** (1.3.1, 1.4.1, 4.1.3) explicitly applied to streaming/classification/status surfaces | |
| 7 | **Severity scale** used consistently; keyboard/SR blockers rated S1–S2 | |
| 8 | **Remediation plan** groups findings into actionable time-boxed buckets | |
| 9 | **Re-audit trigger** named (component change, new surface) | |
| 10 | **One-page summary** readable by a non-auditor and leads straight to the blockers | |
| 11 | **Accessibility floor traceability** — criteria tied to the identity brief's accessibility anchor from `mod-106 exercise-01` | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22 pass,
14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Running axe-core and calling it an audit.** Automated scanners
   catch only a fraction of WCAG failures by design — most criteria are
   not machine-decidable. Deque's 2021 *Automated Accessibility
   Coverage Report* measured axe-core at 57% of issues by volume on a
   corpus of ~2,000 audits
   (<https://www.deque.com/automated-accessibility-coverage-report/>);
   per-criterion coverage is lower. Fix: scanners are one input; manual
   AT walkthroughs produce the rest.
2. **Auditing without a scoped journey.** "The whole product" is an
   infinite audit. Fix: pick a journey, number its screens, re-audit
   per-release instead.
3. **Checking WCAG 2.1 only.** The 2.2 additions (notably `2.5.7`,
   `2.5.8`, `2.4.11`, `3.3.8`) are the ones founding-stage AI products
   most often fail. Fix: use 2.2 as the working standard; 2.1 criteria
   are a subset of 2.2.
4. **Treating "disabled users" as a single persona.** Keyboard-only,
   screen-reader, low-vision, cognitive-load, motor, deaf/HoH all have
   different failure modes. Fix: AT matrix with named configurations;
   findings tagged with affected-user categories.
5. **No reproduction steps.** "Focus is broken somewhere." Fix: every
   finding names the screen, the Tab sequence, and the observed vs.
   expected behaviour.
6. **No fix path.** "The classification label is wrong" with no
   suggested remediation. Fix: every finding has an attached change
   proposal, even if it is "replace with Radix primitive X."
7. **Scanner-only coverage of AI surfaces.** Streamed content and toast
   messages are routinely skipped by scanners because they appear after
   the page has "settled." Fix: explicit AT walkthrough of
   stream/complete/announce.
8. **Confusing `4.1.2` and `4.1.3`.** `4.1.2 Name, Role, Value` is
   about control semantics; `4.1.3 Status Messages` is about announcing
   state changes without stealing focus. AI output toasts most often
   fail `4.1.3`, not `4.1.2`. Fix: cite the correct criterion so the
   fix is accurate.
9. **Ignoring `prefers-reduced-motion`.** Streaming animations and
   loading spinners are common offenders. Fix: audit at
   `prefers-reduced-motion: reduce` and verify motion stops or reduces.
10. **Signing off an audit without an AT user.** The founding designer
    is not a proxy for a long-time screen-reader user. Fix: schedule
    follow-up testing with AT users (see `exercise-04`); the audit
    unblocks that session, it does not replace it.

---

## 6. References

### Official standards and frameworks

- **W3C Web Content Accessibility Guidelines (WCAG) 2.2**, W3C
  Recommendation 5 October 2023. The canonical source for every
  criterion cited above. Cross-reference each FAIL / AT RISK row to the
  criterion URL (e.g., `https://www.w3.org/TR/WCAG22/#contrast-minimum`).
  <https://www.w3.org/TR/WCAG22/>

- **W3C WCAG 2.1**, W3C Recommendation 5 June 2018 (updated 21 September
  2023). Superset-compatible subset of 2.2; useful when a stakeholder
  cites 2.1 numbers. <https://www.w3.org/TR/WCAG21/>

- **W3C Understanding WCAG 2.2** — non-normative but authoritative
  guidance on how to test each criterion.
  <https://www.w3.org/WAI/WCAG22/Understanding/>

- **W3C WAI-ARIA 1.2** — underlying semantics referenced by `1.3.1`,
  `4.1.2`, and `4.1.3`. <https://www.w3.org/TR/wai-aria-1.2/>

- **W3C ARIA Authoring Practices Guide (APG)** — pattern-level
  authoring advice that complements the criteria.
  <https://www.w3.org/WAI/ARIA/apg/>

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. Journey audits of AI products inherit the transparency
  and traceability themes of the framework; `MAP 3.4` and `MEASURE 2.9`
  converge with WCAG `1.4.1` on the rule "do not communicate model
  certainty through colour alone."
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — logged as a cross-module
  pointer; accessibility audits are not security audits, but input
  surfaces that invite arbitrary paste (see F-02 variants) inherit
  ML01–ML04 handling obligations. Not a WCAG source.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** — logged as a cross-module pointer; identity /
  confidence surfaces that encourage over-trust in the model intersect
  with ATLAS human-factor tactics. Not a WCAG source.
  <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Journey audit," "severity S1–S4," and the FAIL / AT RISK / PASS / N/A
  taxonomy are founding-stage practitioner conventions used here as
  working tools. They are not published WCAG terminology.
- The *Harbor* scenario, screens S1–S5, auditor timelines, and finding
  counts are hypothetical fixtures continuous with `mod-103` and `mod-106`.
  They are not claims about a real product.
- Automated-coverage figures vary by methodology — cite the specific
  study (Deque's 2021 *Automated Accessibility Coverage Report* at
  57% by volume, or older per-criterion rule-of-thumb at 20–30%) in
  external-facing audits rather than quoting a loose range.
