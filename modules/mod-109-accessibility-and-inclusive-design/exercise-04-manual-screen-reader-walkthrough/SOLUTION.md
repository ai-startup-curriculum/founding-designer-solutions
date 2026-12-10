# exercise-04: Manual Screen-Reader Walkthrough — Reference Solution

> Module: `mod-109-accessibility-and-inclusive-design`
> Exercise: Sit down with a real screen reader, walk one journey end-to-end,
> and produce a written walkthrough — the script you followed, what the
> screen reader actually said, where the user was lost, and the follow-up
> findings — that another engineer or designer can replicate.

> Source policy note: this is an **implementation exercise**. The screen
> reader commands and output conventions below are consistent with the
> vendor documentation for NVDA (NV Access), VoiceOver (Apple), and
> TalkBack (Google), and with the APG test practices. The *Harbor*
> transcripts, timings, and findings are hypothetical fixtures. The
> walkthrough protocol is the deliverable; the specific utterances will
> differ by AT version and voice. See [References](#6-references).

---

## 1. Solution overview

A manual screen-reader walkthrough is the **primary accessibility
verification method** after keyboard-only navigation. It catches
failures that automated scanners (`exercise-03`) and heuristic audits
(`exercise-01`) will miss:

- `aria-label` present but misleading.
- Programmatic order correct, visual order incorrect, or vice versa.
- Live regions firing but at the wrong timing (missed or spoken over).
- Streaming AI output read as one unbroken run.
- "Press OK to continue" dialogs that appear but never receive focus.

The exercise is **not** "turn on VoiceOver and vibe." It is a scripted
protocol with:

1. **AT configuration matrix** — which screen reader(s), which
   browser(s), which OS versions, which voice, which speech rate.
2. **Verbosity settings** — normalised so transcripts are comparable.
3. **A script** — the exact sequence of keystrokes to perform.
4. **A transcript** — what the screen reader said, verbatim, at each
   step.
5. **A findings log** — the deviations from expected behaviour, mapped
   to WCAG criteria.
6. **A follow-up plan** — fixes, owners, and a re-walk trigger.

The founding-stage team does this walk every release on at least one
AT/browser pair. Before any launch to real users, the walk is repeated
across the full matrix below. Before any launch where accessibility is
material (regulated industries, public-sector buyers, enterprise with
procurement a11y screens), a native AT user is contracted to perform
the walk — the founding designer's walk informs the contracted session,
it does not replace it.

---

## 2. Implementation — Worked walkthrough (Harbor onboarding)

### 2.1 AT configuration matrix

Three primary pairs; the deliverable covers all three. Each row is one
protocol run.

| AT | Browser | OS | Voice | Speech rate | Verbosity | Why |
|---|---|---|---|---|---|---|
| **NVDA 2024.X** | Firefox latest | Windows 11 | eSpeak NG default | ~ 250 wpm | "Some" (NVDA punctuation) | Windows screen readers dominate desktop SR use per the [WebAIM Screen Reader User Survey #10](https://webaim.org/projects/screenreadersurvey10/) (JAWS 40.5% / NVDA 37.7% as primary SR) |
| **VoiceOver** | Safari latest | macOS 15.X | Samantha (US English) | default | Default | macOS-native pairing; parity check |
| **VoiceOver** | Safari | iOS 18 | Samantha | default | Default | Mobile reality; gestures differ from desktop |

Optional but recommended fourth: **TalkBack** on Chrome Android for the
mobile-web path.

**Why these pairs:** AT+browser compatibility is not symmetric. NVDA
works best with Firefox; JAWS works best with Chrome; VoiceOver works
only with Safari for full semantic support; TalkBack works with Chrome.
Testing "VoiceOver on Chrome" captures a config users rarely use and
confuses findings.

### 2.2 Verbosity and output conventions

To make transcripts comparable:

- **NVDA punctuation level**: Some.
- **NVDA speech dictionary**: default; do not add product-specific
  overrides during the walk.
- **VoiceOver verbosity**: Rotor → Verbosity → "Speech" set to default.
- **Transcript conventions used below:**
  - `[Tab]`, `[Shift+Tab]`, `[Arrow →]` etc. denote keystrokes.
  - `[VO + →]` denotes VoiceOver chord (`Control + Option + Right`).
  - `>` denotes what the screen reader spoke, verbatim (as closely as
    can be transcribed).
  - `# NOTE:` lines are observations from the facilitator.
  - Timings in brackets `[+Xs]` are seconds elapsed in the step.

### 2.3 Protocol script (steps)

Journey: Harbor onboarding, S1 → S5 (from `exercise-01`).

**P-0. Pre-flight.**
1. Clear cookies / session; reset to logged-out state.
2. Set browser zoom to 100%.
3. Start the screen reader. Confirm focus starts at the top of the
   document.
4. Begin screen recording with audio capture (for transcript
   verification).

**P-1. S1 marketing page — read heading structure.**
1. `[H]` (NVDA), `[VO + Command + H]` (VO) — jump to first heading.
2. Repeat heading navigation to the end of the document.
3. Expected: `<h1>` first, hierarchical descent, no skipped levels,
   no empty heading announcements.

**P-2. S1 — reach the primary CTA by keyboard.**
1. `[Tab]` from top of page until focus reaches "Try Harbor."
2. Expected: focus is visible, the button announces as
   *"Try Harbor, button"* with no spurious tooltip or hidden text.

**P-3. S2 signup — label and error paths.**
1. `[Tab]` through form fields.
2. Fill email with an invalid value; submit via `[Enter]`.
3. Expected: each field announces its label and purpose; error
   message appears and is announced by an `aria-live` region without
   losing focus.

**P-4. S3 connect-consent — reading the capability disclosure.**
1. Navigate to the "What Harbor will and will not do" copy.
2. Read through using `[Down Arrow]` (browse mode).
3. Expected: the capability sentence (*"Harbor reads and sorts. It
   never sends."*) is reached and announced as prose; the Approve
   button is reached via Tab and announces as a button.

**P-5. S4 first-run inbox (streaming) — progress announcement.**
1. Trigger the inbox connection.
2. Wait for streaming to begin.
3. Expected: a polite live region announces each 25% milestone
   ("Reading 25% of 32 messages", etc.) without stealing focus, and a
   final announcement ("32 messages classified") lands.

**P-6. S5 classified inbox — operability.**
1. Tab into the mail list.
2. Arrow between rows (if list uses application-mode) or Tab (if list
   uses browse-mode).
3. Press Enter on a row; verify the mail body opens and focus moves
   to it.
4. From mail body, press `[Escape]`; focus returns to the row.
5. Perform "Move to Digest" via the quick-action menu.
6. Expected: each row announces subject + sender + classification +
   confidence. The move action announces outcome via live region.

### 2.4 Transcript extract (NVDA + Firefox, S5)

```
# Context: 5 mail rows on screen; focus is on the sidebar "Needs your eyes" chip.

[Tab]                        [+0s]
> Mail list, region.
> Message, Your Series A diligence packet, from Serena Acme Capital,
  classification Needs your eyes, weak signal. 1 of 12.

# NOTE: good — row announces as a composite with classification.

[Arrow Down]                 [+2s]
> Message, Weekly product memo, from internal, classification Digest,
  moderate signal. 2 of 12.

[Enter]                      [+5s]
> Dialog, Your Series A diligence packet. Button, Close. Reading mode.
# NOTE: mail body opens as a dialog; focus moves to Close. Expected.

[Escape]                     [+10s]
> Message, Your Series A diligence packet, from Serena Acme Capital,
  classification Needs your eyes, weak signal. 1 of 12.

# NOTE: focus correctly returns to the row. Good.

[Applications menu or shortcut: m, d]  [+15s]
> (silence)
# NOTE: *** FAILURE *** — no announcement that "Moved to Digest"
# occurred. Toast appears visually but the live region is not firing.
# -> Finding F-04 from exercise-01 confirmed in NVDA.

[Shift+Tab, Tab around for the next mail row]  [+22s]
> Message, Weekly product memo, from internal, classification Digest,
  moderate signal. 1 of 11.

# NOTE: the moved item disappeared from the list silently. Count decreased
# from 12 to 11 with no spoken cue.
```

A VoiceOver + Safari run on the same step produces equivalent silence,
confirming the failure is in the application, not the AT.

### 2.5 Findings log

Each finding uses the same shape as `exercise-01`: WCAG criterion,
severity, affected AT configs, reproduction, fix.

**F-SR-01 — Status toast not announced**
- Criterion: `4.1.3 Status Messages` (Level AA).
- Severity: **S2 Serious.**
- Affected configs: NVDA + Firefox, VoiceOver + Safari (macOS + iOS).
- Repro: §2.4 above, step "Applications menu or shortcut: m, d."
- Fix: render a persistent `role="status" aria-live="polite"` region
  at the inbox view root; update its text when a mail-move completes.
  Do not create the region on every toast.
- Verification: re-walk steps P-6 after fix; expect NVDA and VoiceOver
  to speak *"Moved to Digest."*

**F-SR-02 — Mail body opens as a dialog but does not trap focus**
- Criterion: `2.4.3 Focus Order` (Level A), `2.1.2 No Keyboard Trap`
  (Level A) *inverted* — this is not a *trap* violation but a
  *missing dialog contract*.
- Severity: **S2 Serious.**
- Affected configs: all SR configs; keyboard-only users.
- Repro: Open a mail row. Press Tab repeatedly inside the dialog.
  Focus eventually escapes to the page body behind the dialog
  (`<main>`) without the dialog closing. Per APG `dialog (modal)`
  pattern, focus should be constrained to within the dialog until
  it is dismissed.
- Fix: wrap the mail body in `<Dialog modal>` (Radix) or implement a
  focus-trap with `aria-modal="true"` and `role="dialog"`. On Escape
  close the dialog and return focus to the opener (already works).

**F-SR-03 — Streaming progress milestone announced once per message**
- Criterion: `4.1.3 Status Messages` (Level AA), and *general
  usability* (not a WCAG violation per se at the spoken-density
  level).
- Severity: **S3 Moderate.**
- Affected configs: NVDA + Firefox.
- Repro: On S4, the live region announces every message classification
  as it streams in; 32 announcements in ~ 10 seconds floods the SR
  user and causes them to miss the "finished" announcement.
- Fix: throttle to 25% / 50% / 75% milestones + final "32 messages
  classified." Keep per-message updates in an `aria-live="off"` DOM
  region that does not announce.

**F-SR-04 — Confidence signal announced as "dot" only**
- Criterion: `1.3.3 Sensory Characteristics` (Level A), `4.1.2 Name,
  Role, Value` (Level A).
- Severity: **S2 Serious.** (also tracked under `exercise-01 F-03`)
- Repro: With the current implementation (post `exercise-02` fix), the
  SR announces *"Classification Needs your eyes."* The confidence
  ("weak") is missing from the accessible name chain.
- Fix: include confidence in the row's accessible name; add
  `aria-describedby` to the row pointing at the confidence element.

### 2.6 Re-walk and release gating

- **Every release** (weekly at founding stage): one AT+browser pair
  (rotate — NVDA+Firefox one week, VO+Safari the next).
- **Every pre-launch** (new major surface, new AI capability): full
  matrix (NVDA, VO desktop, VO iOS, TalkBack).
- **Pre-regulated-use launch** (EAA scope, public-sector buyer): add a
  contracted session with a daily AT user.

The re-walk is a reproducible protocol. Store the script, the AT
config, and the transcripts in the same `audit/<date>/` tree as the
scanner outputs.

### 2.7 Walkthrough one-pager

> **Harbor manual SR walkthrough — onboarding v0.1**
>
> **Date:** `<YYYY-MM-DD>`. **Walker:** `<name>` (founding designer).
> **AT matrix:** NVDA 2024.X + Firefox (Win 11), VoiceOver + Safari
> (macOS 15, iOS 18).
>
> **Steps performed:** P-0 through P-6 (see protocol).
>
> **Findings:** 4 (F-SR-01 S2, F-SR-02 S2, F-SR-03 S3, F-SR-04 S2).
> F-SR-01 confirms a scanner-hidden defect (toast not announced)
> that `exercise-03` could not detect.
>
> **Scanner floor vs. SR floor:** of the 4 findings, 0 were caught
> by axe-core, 0 by WAVE. This walkthrough's primary job is to
> surface them.
>
> **Next steps:** Fix F-SR-01, F-SR-02, F-SR-04 before the next
> release. Re-walk P-6 after fix. Schedule contracted AT-user
> session before GA.

---

## 3. Validation steps

A reviewer validates the walkthrough in ~30 minutes:

1. **Protocol present.** Is there a numbered script (P-0 through P-N)
   another person could follow? "I clicked around" is not a protocol.
2. **AT config matrix declared.** Which SR + browser + OS versions
   were used, with voice and verbosity settings? Missing → results
   are not reproducible.
3. **Pairing sanity.** NVDA was tested with Firefox (not Chrome or
   Edge primarily), VoiceOver with Safari (not Chrome). If wrong,
   findings about "poor support" may be AT/browser pairing artefacts.
4. **Transcript integrity.** Is there a verbatim transcript of the
   screen reader output for at least the critical steps? "SR
   announced correctly" is unverifiable.
5. **Comparison across configs.** Did any finding appear on one AT
   but not another? If so, is the finding marked with the config(s)
   it applies to?
6. **WCAG mapping.** Each finding names the specific criterion. "SR
   didn't like it" is not a finding.
7. **Severity sanity.** S1–S2 findings block real users; is at least
   one finding here mapped to a blocker? If everything is S3+, the
   walk was superficial.
8. **Follow-up concrete.** Does each finding name a fix path and a
   verification step for the re-walk?
9. **Re-walk cadence.** Is a release-level re-walk and a pre-launch
   full-matrix re-walk scheduled?
10. **AT-user gap acknowledged.** Does the walkthrough state
    explicitly that the founding-designer walk is a preparation for,
    not a replacement for, testing with real AT users?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Scripted protocol** P-0…P-N another person could follow | |
| ★2 | **AT config matrix** declared (SR + browser + OS + voice + verbosity) | |
| ★3 | **Correct AT/browser pairings** (NVDA+Firefox, VO+Safari, TalkBack+Chrome) | |
| ★4 | **Verbatim transcripts** for critical steps | |
| ★5 | **Findings** map to WCAG criteria with severity | |
| ★6 | **Comparison across configs** — differences noted or parity confirmed | |
| 7 | **Scanner-vs-SR gap** explicitly stated for at least one finding | |
| 8 | **Fix path + verification step** per finding | |
| 9 | **Re-walk cadence** named (release + pre-launch) | |
| 10 | **AT-user gap** acknowledged — founding-designer walk ≠ AT-user testing | |
| 11 | **Streaming / dynamic surfaces** explicitly covered (not only static pages) | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Walking with the wrong AT pair.** NVDA + Chrome, VoiceOver +
   Chrome. Findings misattributed to the app. Fix: use the documented
   AT+browser pairings.
2. **Reading the screen with eyes.** If the walker never closes the
   laptop lid or turns off the monitor, they will subconsciously
   anticipate what the SR should say. Fix: at least one step performed
   eyes-closed or screen-off.
3. **Too-short transcript.** "SR announced the button correctly."
   Fix: verbatim quotes, even if abbreviated with `[…]`.
4. **No streaming coverage.** Walkthroughs often focus on static
   navigation and skip the AI output surface. Fix: a dedicated
   protocol step for streaming / live-region behaviour.
5. **One AT only.** Single-config findings are often AT quirks, not
   application defects. Fix: at least two AT+browser pairs for every
   critical step.
6. **Treating VoiceOver on iOS as "just VO on Mac but touch."** iOS
   gestures (rotor swipe, split-tap) differ meaningfully. Fix: a
   separate section for iOS; do not fold it into desktop VO.
7. **No verbosity note.** Different verbosity settings produce
   different transcripts; comparisons are invalid. Fix: pin verbosity
   and record it in metadata.
8. **Walking an admin/internal view, not the user journey.** Internal
   tools often have worse SR support and over-report problems. Fix:
   walk the customer journey from `exercise-01`.
9. **Not re-walking after fixes.** Fixes land and claims of
   resolution go unchecked. Fix: re-walk the exact failing step after
   each fix, with a new transcript.
10. **Signing off without an AT user in the plan.** The walkthrough
    is a founding-designer activity; it must schedule and prepare for
    contracted testing with daily AT users. Fix: the one-pager names
    the AT-user session date (or the trigger that will fund one).

---

## 6. References

### Official standards and vendor documentation

- **W3C WCAG 2.2** — ground truth for every criterion referenced
  (`4.1.3`, `2.4.3`, `2.1.2`, `1.3.3`, `4.1.2`).
  <https://www.w3.org/TR/WCAG22/>

- **W3C WAI-ARIA 1.2** — authoritative for the `role="status"`,
  `aria-live`, `role="dialog"` + `aria-modal="true"` semantics called
  out above. <https://www.w3.org/TR/wai-aria-1.2/>

- **W3C ARIA Authoring Practices Guide (APG) — Dialog (Modal) and
  other patterns** — practical guidance on the focus-trap contract
  for modal dialogs (F-SR-02).
  <https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/>

- **NV Access — NVDA user guide** — official NVDA documentation,
  including the "H" quick-nav for headings and verbosity controls.
  <https://www.nvaccess.org/documentation/>

- **Apple — VoiceOver User Guide (macOS and iOS)** — official VO
  documentation. <https://support.apple.com/guide/voiceover/>

- **Google — TalkBack documentation** — official Android AT
  documentation.
  <https://support.google.com/accessibility/android/answer/6283677>

- **NIST AI Risk Management Framework (AI RMF 1.0)** — AI-specific
  surfaces (streaming, confidence) tie to the framework's
  transparency themes (`MAP 3.4`, `MEASURE 2.9`). Manual
  screen-reader walks are how those transparency affordances are
  verified in practice. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** —
  cross-module pointers; not invoked directly by a walkthrough step.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Practitioner protocols (not official standards)

- "P-0…P-N protocol," "walkthrough one-pager," and the S1–S4 severity
  scale are founding-stage practitioner conventions reused across
  `exercise-01`, `exercise-03`, and this exercise.
- The *Harbor* transcripts and timings are hypothetical fixtures.
- Figures cited above come from [WebAIM Screen Reader User Survey #10](https://webaim.org/projects/screenreadersurvey10/);
  re-check against the current survey edition before quoting
  externally.
