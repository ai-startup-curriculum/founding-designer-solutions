# exercise-03: In-Product Upgrade Moment and Retention-Friendly Cancellation — Reference Solution

> Module: `mod-110-pricing-onboarding-and-activation-design`
> Exercise: Design two paired moments in the product — the *upgrade* trigger
> at a point where paid value is already real, and the *cancellation* flow
> when a user wants to leave — such that both are honest, accessible, and
> defensible under consumer-protection scrutiny.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* AI inbox assistant (continuous with `mod-103`,
> `mod-106`, `mod-110 exercise-01`, `exercise-02`); all plan prices, timing
> figures, and cohort data are labelled as fixture. Consumer-protection,
> accessibility, and AI-transparency anchors are tied to the official
> sources in [References](#6-references).

---

## 1. Solution overview

The upgrade moment and the cancellation flow are the same muscle used in
opposite directions. Both are moments where the product asks the user to
make a reversible financial decision; both are places where small design
choices harden into dark patterns if they are not explicitly reviewed.

The FTC's 2023 "click to cancel" proposal (and the 2024 final rule, since
partially blocked in court — see [References](#6-references)), the UK CMA's
2022 guidance on online choice architecture, and the EU's Digital Services
Act Article 25 all agree on a single principle for both moments: *the path
to pay and the path to stop paying must be equivalently clear.* A founding-
stage team that pre-commits to this principle on day one avoids an expensive
rework when the regulatory floor catches up to where it was already heading.

The deliverable for this exercise is two matched designs plus one shared
rationale:

1. **Upgrade moment design** — the trigger, the surface, the copy, and the
   "no" affordance. The upgrade is anchored to a *limit the user just hit
   while getting value*, not to a time-based nag.
2. **Cancellation flow design** — the entry point, the number of screens,
   the save-offers (if any), the data retention disclosure, and the
   confirmation.
3. **Symmetry audit** — a side-by-side table showing that the two flows
   take equivalent effort, are equivalently visible, and use equivalent
   copy registers.
4. **Rationale note** — one page the engineering and GTM team read before
   touching either flow.

Non-goals for founding stage:

- A/B-tested variations of the save-offer step (you do not yet have the
  volume to run honest tests).
- Winback campaigns for recently-cancelled users (deferred until there is
  retention data).
- Downgrade flows across more than two tiers (the Team → Founder → Starter
  downgrade is a different exercise; this one handles the Founder →
  Starter downgrade and the Founder → cancelled path).

---

## 2. Implementation — Worked answer (Harbor upgrade and cancellation)

### 2.1 Pass 1 — Upgrade moment design

The Starter plan from `exercise-01` has one named limit: *classification
history and corrections, last 7 days only*. All other features are
either included or not included; there are no silent limits.

The upgrade trigger is anchored to that limit. The user has corrected
Harbor some number of times and now wants to see what they corrected two
weeks ago — a question Starter cannot answer.

**Trigger rule:** the upgrade moment fires when, and only when:

- The user is on the Starter plan.
- The user has opened the classification history view.
- The user has scrolled or filtered past the 7-day boundary.

It does **not** fire on:

- Session count (no "day 3 nag").
- Time since signup.
- "Approaching your limit" pseudo-triggers that fire at 70% consumption.
- The activation-confirmation screen (that screen is for activation,
  not sales).

**Surface:** an inline, dismissible card at the point of the wall, not a
modal.

```
┌─────────────────────────────────────────────────────┐
│  Your Starter plan keeps the last 7 days.          │
│                                                     │
│  You're asking about older classifications. On      │
│  Founder, Harbor keeps your full classification     │
│  history and your corrections.                      │
│                                                     │
│  [Upgrade to Founder — $39/mo billed annually]      │
│  [Not now]                                          │
└─────────────────────────────────────────────────────┘
```

Design discipline on the upgrade card:

- **Inline, not modal.** A modal upgrade card interrupts the user's task;
  an inline card sits *at* the wall the user hit. The inline form also
  keeps the surrounding content visible so the user can confirm what they
  were trying to do.
- **Both buttons are real buttons, same size, same weight.** The "Not
  now" button has the same pixel height and hit target as the upgrade
  CTA. This is the first symmetry rule — asymmetric buttons are the
  single most common dark pattern in upgrade moments (UK CMA
  2022 guidance; [References](#6-references)).
- **"Not now," not "No thanks."** The "No thanks" phrasing is
  *confirmshaming* — it implies the user is refusing a favour. "Not now"
  is a neutral deferral.
- **No countdown timer.** Scarcity cues ("expires in 03:59") are a
  pattern enumerated by the FTC 2022 report (see `exercise-01`
  references) and they do not belong on a persistent product surface.
- **Dismissible for the session.** If the user dismisses, the card
  does not reappear in the same session. It reappears the next time
  the user hits the same wall (because the user asked again); it does
  not reappear every 10 minutes.
- **Accessibility:** the card is an `aria-labelledby`'d region, not a
  pop-under; focus does *not* automatically move into it (that would
  interrupt the keyboard user's task). The card is announced to screen-
  readers as a status region with `role="status"` and polite
  `aria-live`.
- **Voice rule:** calm and specific (from `mod-106 exercise-01`). The
  copy names the exact Starter limit ("last 7 days"), the exact
  Founder benefit ("full classification history and your corrections"),
  and the exact price. No "Unlock everything!" language.

**Copy annotated with voice rules:**

| Line | Voice rule |
|---|---|
| "Your Starter plan keeps the last 7 days." | specific — names the limit |
| "You're asking about older classifications." | specific — names the user's action |
| "On Founder, Harbor keeps your full classification history and your corrections." | specific — names the delta, not "more features" |
| "Upgrade to Founder — $39/mo billed annually" | specific — states the price |
| "Not now" | calm — neutral refusal, no apology |

**Billing honesty (upgrade confirmation):** after the user clicks
"Upgrade to Founder," the confirmation screen names:

- The exact price and billing cadence (annually or monthly).
- The exact next-charge date.
- The renewal behaviour: "This subscription renews on \[date] for \[price]
  until you cancel. You can cancel from Settings → Billing."
- A link to the cancellation flow in the confirmation screen itself.

This last item is the explicit symmetry hook: the first time we show
pricing to a paying user, we also show the path out.

### 2.2 Pass 2 — Cancellation flow design

Four screens, including confirmation. Not fewer (we need to show the
data-retention commitment and the alternative), not more (every extra
screen is a friction a regulator will read as deceptive).

**Screen C1 — Settings → Billing entry**

- **Entry visibility:** "Cancel plan" is a top-level link in `Settings →
  Billing`, same visual weight as "Update payment method." It is *not*
  buried under a "manage subscription" nested disclosure, and it is
  *not* the last item on a long page.
- **Accessibility:** it is a real `<a>` / `<button>` with descriptive
  text ("Cancel your Founder plan"); not an icon-only control; focus
  order places it in the same column as the other billing controls
  (WCAG 2.1 `2.4.3`, `2.4.4 Link Purpose`).

**Screen C2 — Confirm intent + optional downgrade**

- **Content:**
  - A one-line statement: "You're about to cancel your Founder plan."
  - What happens: "Your plan will remain active until \[date]. After
    that, your mailbox stays connected but Harbor stops classifying new
    mail. Your classification history is kept for 30 days and then
    deleted."
  - **One** alternative, surfaced calmly: "If you'd rather downgrade to
    Starter and keep basic classification, you can do that instead."
    This is offered **once**, with no follow-up prompts. A single
    alternative is not the same thing as a save-offer loop.
  - Two buttons, same size: **"Continue to cancel"** (primary) and
    **"Switch to Starter instead"** (secondary).
- **No question gauntlet.** The flow does **not** ask "why are you
  leaving?" on this screen. An exit survey, if one exists at all, is a
  single optional question *after* the cancellation is complete, not a
  blocker before it.
- **Voice rule:** calm. The product does not say "We're sorry to see
  you go" or "Are you sure?" with a warning icon. It says: "You're
  about to cancel." Specific, past-/future-tense, factual.

**Screen C3 — Confirm cancellation (irreversible step)**

- **Content:**
  - "Cancel your Founder plan?"
  - "Final charge was \[date, amount]. No further charges will be made."
  - "After \[date], Harbor stops classifying new mail. Classification
    history is deleted after 30 days."
  - Two buttons: **"Yes, cancel my plan"** (destructive style — same
    size as the other button, but with the destructive signal colour
    from `mod-106 exercise-04`) and **"Keep my plan"**.
- **Why a separate confirmation screen:** the cancel action is
  irreversible for the current billing period only; keeping it on a
  separate screen is a `3.3.4 Error Prevention (Legal, Financial,
  Data)` affordance. This is not friction for friction's sake — it is
  the WCAG-prescribed check for destructive actions.
- **Voice rule:** candid. The product is clear about what is about to
  happen; it does not leverage the moment for one more sales pitch.

**Screen C4 — Cancellation confirmation + optional survey**

- **Content:**
  - "Your Founder plan is cancelled. You'll keep access until \[date]."
  - "If you want to come back, you can restart your subscription from
    Settings → Billing."
  - A single optional question: "If you have 20 seconds, what was the
    main reason you cancelled? (Optional.)" with a radio-button list
    and a "Skip" link.
- **Voice rule:** calm. The product does not say "We'll miss you!" or
  "Was it something we said?" It states what happened, states the path
  back, and gets out of the way.

**Data retention disclosure on every cancellation screen:** the line
"classification history is deleted after 30 days" appears on C2, C3, and
C4. This is a GDPR Article 17 (right to erasure) affordance expressed
in UX; the retention period is a design decision the founding team
pre-commits to and the UI makes legible without the user having to find
the privacy policy.

### 2.3 Pass 3 — Symmetry audit

Side-by-side: the upgrade flow and the cancellation flow, measured on the
same axes.

| Axis | Upgrade (Starter → Founder) | Cancel (Founder → cancelled) |
|---|---|---|
| Entry point | Inline card at the limit wall; always dismissible | Top-level link in Settings → Billing |
| Screens to complete | 2 (card → confirmation) | 2 action screens + 1 confirmation screen + 1 success screen (C1 → C2 → C3 → C4 — C1 is settings, so 3 action screens) |
| Clicks to complete (minimum) | 2 | 3 |
| CTA style | Primary signal colour; same size as the dismiss button | Destructive signal colour on the irreversible step; same size as the "Keep my plan" button |
| Dismiss / refuse affordance | "Not now" — same size as upgrade | "Keep my plan" / "Switch to Starter" — same size as the cancel confirm |
| Save-offer presence | n/a | Exactly one alternative, surfaced once (downgrade to Starter) |
| Scarcity / urgency copy | None | None |
| Exit survey | n/a | Optional, after cancellation, one question with skip |

The asymmetry we do keep is that the cancellation flow has one more
screen than the upgrade flow (3 vs. 2), driven by the `3.3.4` destructive-
action confirmation. That is defensible and labelled. Anything beyond
that becomes a dark pattern.

A failing symmetry audit — for comparison, a version that would *not*
ship — would look like:

- Upgrade: 1 click from the dashboard banner; cancellation: 7 clicks
  across 5 screens, with a save-offer loop, a countdown timer, and an
  exit-blocker survey.
- Upgrade CTA: large, bright, pulsing; cancel CTA: small, grey, buried
  under a "manage subscription" accordion.
- Upgrade confirmation: one line of fine print; cancellation confirmation:
  three paragraphs of consequences.

This asymmetric version is the pattern the FTC "click to cancel" rule
targets, and the pattern the UK CMA 2022 guidance describes as "choice
architecture that creates frictions against consumers' interests."

### 2.4 Pass 4 — Shared rationale note

> **Harbor upgrade and cancellation v0.1 — design rationale**
>
> *Any change to the upgrade or cancellation flow must be reviewed
> against this rationale note and the symmetry audit. If a change breaks
> symmetry, the symmetry audit must be updated and re-signed.*
>
> **Principle:** the path to pay and the path to stop paying must be
> equivalently clear. We do not make upgrades louder than cancellations
> or vice versa.
>
> **Upgrade trigger:** anchored to the Starter 7-day history wall, fired
> when the user asks a question Starter cannot answer. We do not trigger
> on session count or time.
>
> **Upgrade surface:** inline card with dismissible "Not now"; does not
> reappear in the same session. Modal upgrade prompts are banned unless
> the user has explicitly asked to upgrade.
>
> **Cancellation entry:** top-level link in Settings → Billing, same
> visual weight as "Update payment method." Buried cancellation entries
> are banned.
>
> **Cancellation flow:** 3 action screens + 1 success screen. One
> alternative (downgrade to Starter), offered once. One optional
> question after the fact. No save-offer loops; no countdowns; no
> warning-icon urgency.
>
> **Data retention disclosure:** 30-day deletion of classification
> history is surfaced on every cancellation screen, not only in the
> privacy policy.
>
> **Non-goals:** A/B tests on the save-offer step; winback campaigns;
> downgrade flows across more than two tiers.
>
> **Open decisions, dated for review 2026-03-15:** whether to offer a
> pause option (freeze the subscription for 30/60/90 days without
> cancelling) in addition to downgrade; whether the survey on C4 should
> have a free-text "other" option.
>
> **Governance notes:** this flow is the primary surface where
> consumer-protection rules land (FTC "click to cancel" / "Negative
> Option Rule," UK CMA 2022 guidance on online choice architecture,
> EU DSA Article 25), and where GDPR Article 17 (right to erasure) is
> exposed in UX. Changes require a review against both the rationale
> and the symmetry audit.
>
> *Signed: \[Founding Designer] / \[Founding PM] — 2026-02-20*

### 2.5 Semantic markup sketch (cancellation C3)

```
<main aria-labelledby="cancel-heading">
  <h1 id="cancel-heading">Cancel your Founder plan?</h1>
  <p>Final charge was <time datetime="2026-02-10">February 10, 2026</time>, $39.00.
     No further charges will be made.</p>
  <p>After <time datetime="2026-03-10">March 10, 2026</time>, Harbor stops
     classifying new mail. Your classification history is deleted 30 days
     after that date.</p>

  <form method="post" action="/billing/cancel">
    <button type="submit" class="danger">Yes, cancel my plan</button>
    <a href="/settings/billing">Keep my plan</a>
  </form>
</main>
```

Discipline: `<time datetime="…">` elements make the dates machine-readable
for assistive tech and third-party tooling; the destructive action is a
real `<button type="submit">` inside a `<form>` (so keyboard
`Enter`-to-submit works) and the "Keep my plan" alternative is a link, not
a styled-to-look-like-a-link `<div>`.

---

## 3. Validation steps

A reviewer can validate the paired flows in roughly 20 minutes:

1. **Symmetry test — buttons.** Print the upgrade CTA pair and the
   cancellation CTA pair at 1:1 scale on paper. Place them side by
   side. Are the "yes" and "no" buttons the same size on each flow? If
   one is visually larger than the other, the design fails.
2. **Symmetry test — click count.** Count clicks from the upgrade
   trigger to upgrade completion; count clicks from the Settings →
   Billing entry to cancellation completion. The cancellation side is
   allowed to be at most +1 for the destructive-action confirmation.
   More than +1 is a dark pattern.
3. **FTC "click to cancel" sweep.** Walk the FTC proposed rule's "simple
   mechanism" requirements: entry point is as easy to find as
   signup/upgrade; no additional offers, modifications, or reasons
   demanded before the user can complete; cancellation at the same
   medium as the subscription (web → web). ([References](#6-references).)
4. **Confirmshaming sweep.** Scan every refusal button and link. Any
   phrasing that implies the user is refusing a favour ("No thanks,
   I'll stay disorganised") fails. Neutral phrasing passes.
5. **Scarcity sweep.** Any countdown timer, "offer expires," "only 3
   seats left" copy outside a genuinely time-limited event? If so, the
   design imports a known dark pattern.
6. **Cancellation entry visibility.** Is the cancellation link top-level
   in the billing settings, at the same visual weight as other billing
   controls, with descriptive text? If it is behind "manage
   subscription" with an icon only, it fails WCAG `2.4.4` and the FTC
   simple-mechanism test.
7. **Destructive-action confirmation.** Is there a separate, clearly-
   labelled confirmation screen for the irreversible step? (`3.3.4
   Error Prevention — Legal, Financial, Data`.)
8. **Data-retention disclosure.** Is the retention period for user
   data surfaced in the cancellation flow, not only in the privacy
   policy? (GDPR Article 17 affordance.)
9. **Save-offer discipline.** Is there at most one alternative, offered
   once, with no follow-up prompts? Zero alternatives is also
   acceptable; a loop is not.
10. **Rationale note exists.** Is there a one-page note that engineering,
    GTM, and a future contractor can read before changing either flow?
11. **Voice traceability.** Does every copy line map to calm / specific
    / candid? No "We'll miss you!" / "Are you sure?!" / "Unlock
    everything!"

A paired flow that passes 1–7 is defensible to ship; 8–11 catch the
drift.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Upgrade and cancel CTAs** are the same size, weight, and hit-target | |
| ★2 | **Cancellation entry point** is top-level in billing settings, same weight as peers | |
| ★3 | **Click count delta** between upgrade and cancel ≤ +1 (for the destructive-action confirmation) | |
| ★4 | **Destructive-action confirmation** screen exists for the irreversible step | |
| ★5 | **No scarcity / urgency copy** in either flow | |
| ★6 | **No confirmshaming** in refusal / dismiss copy | |
| 7 | **Upgrade trigger** is anchored to a user-hit limit, not to a time-based nag | |
| 8 | **Save-offer discipline** — at most one alternative, offered once | |
| 9 | **Exit survey** is optional, post-cancellation, and skippable with one click | |
| 10 | **Data-retention period** surfaced in the cancel flow, not only in the privacy policy | |
| 11 | **Symmetry audit table** shipped alongside the designs | |
| 12 | **Rationale note** exists, dated, with open decisions | |

**Scoring:** 0 on any ★ → fail. Otherwise: 19–24 pass, 14–18 revise,
≤ 13 rework.

---

## 5. Common mistakes

1. **"No thanks, I'll stay disorganised."** Confirmshaming on the
   refusal. Fix: "Not now."
2. **Upgrade as modal, cancel as buried link.** The asymmetry is the
   dark pattern. Fix: inline upgrade; top-level cancel entry.
3. **Save-offer loop.** The flow chains 3–5 "wait! what about…"
   screens. Fix: one alternative, offered once.
4. **Exit survey as blocker.** The user cannot complete cancellation
   without answering a "why are you leaving?" question. Fix: survey is
   post-cancellation, optional, skippable.
5. **Countdown on upgrade card.** Scarcity cue on a persistent product
   surface. Fix: remove; scarcity is not honest on an always-available
   plan.
6. **"Are you sure?" with a warning icon.** Framing the user's choice
   as a mistake. Fix: "You're about to cancel." Factual, not
   theatrical.
7. **Upgrade trigger fires on time, not on wall.** Day-3 nag has no
   grounding in user value. Fix: trigger on the moment the user hits a
   specific limit the paid tier addresses.
8. **Data-retention period only in the privacy policy.** The user has
   to leave the flow to find out what happens to their data. Fix:
   surface it in the cancellation screens.
9. **No separate destructive-action confirmation.** A single click
   cancels a paid plan with no "confirm" step. Fix: separate C3
   screen, clearly labelled destructive.
10. **Asymmetric button styling.** The upgrade CTA is bright blue and
    large; the dismiss is a small grey text link. Fix: same size, same
    hit target; use the signal-colour system from `mod-106 exercise-04`
    consistently.
11. **Icon-only cancellation link.** "X" or trash-can with no text.
    Fix: descriptive text link ("Cancel your Founder plan"); WCAG
    `2.4.4` and `1.4.11`.

---

## 6. References

### Official standards and frameworks

- **U.S. Federal Trade Commission, *Rule Concerning Recurring
  Subscriptions and Other Negative Option Programs* (2024 final rule,
  "click to cancel").** The rule was partially vacated by the Eighth
  Circuit in 2025 on procedural grounds, but the principles it
  codified (simple mechanism, same medium, no additional offers before
  cancellation) remain the direction state attorneys-general and
  future rulemakings are moving in. The design in §2.2 pre-commits to
  those principles regardless of the current litigation posture.
  <https://www.ftc.gov/legal-library/browse/rules/negative-option-rule>

- **U.S. Federal Trade Commission, *Bringing Dark Patterns to Light*
  (FTC Staff Report, September 2022).** Enumerates the manipulation
  patterns referenced in §3 validation steps 4 and 5 (confirmshaming,
  pre-selection, scarcity cues, hidden information).
  <https://www.ftc.gov/reports/bringing-dark-patterns-light>

- **UK Competition and Markets Authority, *Online Choice Architecture:
  How digital design can harm competition and consumers*
  (CMA Discussion Paper, April 2022).** The "choice architecture that
  creates frictions against consumers' interests" framing anchors the
  symmetry audit in §2.3. <https://www.gov.uk/government/publications/online-choice-architecture-how-digital-design-can-harm-competition-and-consumers>

- **European Union, *Digital Services Act (Regulation (EU) 2022/2065)*,
  Article 25 — "Online interface design and organisation."** Prohibits
  deceiving or manipulating interface design that impairs users'
  ability to make free and informed decisions. The symmetry principle
  in §2.3 is a direct Article 25 affordance.
  <https://eur-lex.europa.eu/eli/reg/2022/2065/oj>

- **European Union, *General Data Protection Regulation (Regulation
  (EU) 2016/679)*, Article 17 — "Right to erasure ('right to be
  forgotten')."** The 30-day retention disclosure in the cancellation
  flow is an Article 17 affordance, surfaced in UX rather than only in
  the privacy policy. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 and 2.2.
  Used above for `2.4.3 Focus Order` and `2.4.4 Link Purpose` (C1
  cancellation entry), `1.4.11 Non-text Contrast` (CTA styling),
  `3.3.4 Error Prevention (Legal, Financial, Data)` (C3 destructive-
  action confirmation).
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. The upgrade trigger is anchored to a feature of model
  output (classification history), not to a time-based nag, which is
  a MAP-function hygiene choice (`MAP 1.1` — intended purpose; the
  product does not manufacture scarcity around the model's own
  behaviour). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — pointer: deletion of
  classification history at the end of the retention window reduces
  the data-at-rest surface for `ML04 Membership Inference` and
  `ML06 AI Supply Chain` concerns on orphaned data.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** — pointer: cancellation and upgrade flows with
  scarcity cues or confirmshaming amplify social-engineering surfaces
  the ATLAS framework tracks under human-factor tactics.
  <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Save offer," "symmetry audit," and "winback" are practitioner
  subscription-design vocabulary; the exercise treats them as working
  tools, not standards.
- The *Harbor* scenario, the $39/mo Founder price, the 7-day Starter
  history window, the 30-day retention window, and the team
  composition are hypothetical fixtures continuous with
  `mod-110 exercise-01`.
