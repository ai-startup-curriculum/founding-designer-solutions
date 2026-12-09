# exercise-02: Activation Funnel — First Session Design — Reference Solution

> Module: `mod-110-pricing-onboarding-and-activation-design`
> Exercise: Design the first-session activation funnel for an AI product —
> from "trial started" to "aha moment delivered" — so that a reviewer can
> trace every screen back to a belief being retired and every copy line
> back to a brand voice rule.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* AI inbox assistant (continuous with `mod-103`,
> `mod-106`, `mod-110 exercise-01`) and all funnel numbers, cohort sizes,
> and timing figures are labelled as fixture. Accessibility and AI-
> transparency anchors are tied to the official sources in
> [References](#6-references).

---

## 1. Solution overview

Activation is the moment a new user has lived their first full "this is
why I'm paying" experience with the product. For an AI product, activation
has two extra components a non-AI product can skip:

- **A first visible model decision the user can judge.** The user has seen
  one classification, one summary, one suggestion — and has an opinion
  about whether the model was right. No opinion = not activated.
- **A first correction loop the user has successfully used.** The user has
  changed the model's behaviour once and seen the change acknowledged.
  This retires the "can I control this thing" belief that otherwise turns
  trial users into churned users in week 2.

The deliverable for this drill is a four-artifact activation design:

1. **Activation metric definition** — a one-sentence, user-observable
   milestone with a numeric floor.
2. **Funnel map** — the four to six screens between "trial started" and
   activation, each labelled with the belief it retires and its brand-
   voice rule.
3. **Empty-state and error-state coverage** — the state matrix from
   `mod-103 exercise-04`, specialised for the activation flow.
4. **Instrumented event list** — the five to eight events the funnel must
   emit for `exercise-05`'s cohort analysis to work. Event shapes are
   specified; wiring is deferred to that exercise.

Non-goals for founding stage:

- Branching onboarding flows per persona (one persona, one path).
- Gamified progress meters, confetti, or streak counters.
- A full product tour of every surface (the activation funnel is
  single-purpose; a tour is a different exercise).

The funnel inherits from `mod-103 exercise-04` (state coverage — empty,
loading, error), `mod-106 exercise-01` (brand voice — calm, specific,
candid), and `mod-109 exercise-02` (ARIA / Radix component conventions).

---

## 2. Implementation — Worked answer (Harbor activation funnel)

### 2.1 Pass 1 — Activation metric definition

A good founding-stage activation metric is:

- **User-observable** — the user can describe it.
- **Value-anchored** — it maps to the outcome from `mod-103 exercise-01`.
- **Numeric** — there is a specific threshold.
- **Short-horizon** — it lands inside the first session when possible.

For Harbor the activation metric is:

> **Activation (Harbor v0.1):** within the first 20 minutes of the trial,
> the user has (a) connected their Gmail, (b) received at least one
> classification from Harbor, (c) opened the classification once, and
> (d) corrected one classification OR confirmed one as correct.

The four sub-conditions map to the four beliefs the funnel is retiring:

| Sub-condition | Belief being retired |
|---|---|
| a. Gmail connected | Technical access is not a blocker for the persona |
| b. Classification received | The model can produce an output on the user's own mail in a demo-able latency |
| c. Classification opened | The user *looks* at Harbor's output rather than ignoring it |
| d. Corrected or confirmed | The user has engaged the correction loop, retiring the "can I control this" belief |

Rejected candidate metrics:

- *"Signed up"* — trivially 100%; not a milestone.
- *"Used Harbor for 7 days"* — confounds activation with retention.
- *"Reached the digest"* — the digest is 24 hours away for most users;
  the activation metric cannot live outside session 1.

### 2.2 Pass 2 — Funnel map (six screens)

Each screen below has a **job**, a **belief it retires**, a **state
matrix** (from `mod-103 exercise-04`), and a **voice rule** (from
`mod-106 exercise-01`). The entire funnel is 6 screens including the
"trial started" entry. More than 8 is a product tour; fewer than 4 skips
the model's first visible decision.

**Screen 1 — Welcome + scope statement**

- **Job:** restate what Harbor does and does not do, set expectations.
- **Belief retired:** the user remembers what they signed up for and is
  still consenting on this device.
- **States:** default only (no loading or error).
- **Voice rule:** the "capability" rule from the brand voice — *"Harbor
  reads and sorts. It never sends."* — must be on this screen verbatim.
- **Primary CTA:** "Connect my Gmail."
- **Secondary link:** "What Harbor does with my mail" (opens an inline
  disclosure, not a new page).
- **Accessibility:** heading structure is `<h1>Welcome to Harbor</h1>`;
  the capability line is a `<p>`, not an image. Focus starts on the `<h1>`
  for screen-reader users (WCAG 2.1 `2.4.3 Focus Order`).

**Screen 2 — Connect Gmail (OAuth)**

- **Job:** complete Google OAuth; return to the funnel with the mail
  connection live.
- **Belief retired:** technical access.
- **States:**
  - **Loading** — "Connecting your Gmail… this usually takes 10–20
    seconds." (Progress indicator, not a spinner; WCAG 2.1 `2.2.2 Pause,
    Stop, Hide`.)
  - **Empty** — not applicable (OAuth is a binary).
  - **Error** — Google returned an error: specific message plus retry
    CTA plus "contact the founder" fallback. No catch-all "Something
    went wrong."
  - **Permission-denied** — user denied scope on Google's consent screen:
    restate what each requested scope is for, offer "Try again" and "Use
    a different account."
- **Voice rule:** calm and specific. Error copy does not say "Oops!" or
  "Yikes." It says "Google didn't accept the connection. Here's what
  happened: \[server message]. Try again, or email founders@harbor."
- **Governance hook:** the OAuth scope list is displayed inline on this
  screen before the Google button, with the one-line human reason for
  each scope ("Read mail — to classify incoming messages"; "Modify
  labels — to move mail to the digest"). This maps to NIST AI RMF
  MAP 1.1 / MAP 3.4 (intended purpose + traceable scope).

**Screen 3 — Model warm-up / first batch**

- **Job:** show that Harbor is reading and classifying. This is the
  model's first visible work.
- **Belief retired:** Harbor actually runs on the user's mail.
- **States:**
  - **Loading** — "Harbor is reading your last 48 hours of mail. This
    usually takes 60–90 seconds for a typical inbox." The number is
    specific and defended by the system log. No skeleton without a
    number; vague skeletons are a `2.2.2` risk and a trust risk.
  - **Error** — classification failed on the first batch: "Harbor had
    trouble reading two threads. Everything else classified fine. See the
    two threads →." Specific count, specific recovery.
  - **Partial** — the model has classified some mail but is still working:
    the user is allowed to proceed to Screen 4 with partial results, with
    a visible "still working" strip.
- **Voice rule:** specific. The copy names what Harbor is doing in
  present tense ("Harbor is reading…") and switches to past tense when
  done ("Harbor read 47 messages and classified them.").
- **Explainability floor:** for each classification shown later, Harbor
  must be able to show the top-2 signals it used. This is set up on this
  screen, not after the fact (NIST AI RMF `MAP 3.4` and `MEASURE 2.9`).

**Screen 4 — First classification reveal**

- **Job:** present the first classified message in a way the user can
  judge.
- **Belief retired:** the model's output is intelligible and
  grade-able.
- **States:**
  - **Default** — one classified message, large, with:
    - Sender, subject, first line of the message.
    - The classification: `Investor` / `Customer` / `Press` / `Needs your
      eyes`.
    - Two inline buttons: **"Right"** and **"Change…"**.
    - A collapsible row: "Why Harbor chose this" — top 2 signals.
  - **Empty** — the user's inbox has fewer than 5 messages in the last
    48 hours: "Harbor needs a few messages to start. We'll pick this up
    when mail arrives, or you can connect a second inbox."
  - **Low-confidence** — Harbor's best classification is below the
    confidence floor: this message is routed to `Needs your eyes` and
    a different "warm-up" message is used for the reveal. We do **not**
    show a low-confidence classification on the reveal screen, because
    the first opinion the user forms about model quality must not be
    formed on the model's worst work.
- **Voice rule:** candid. The "Why Harbor chose this" row uses natural
  language, not a confidence percent: "Sender is on your investor list"
  and "Subject mentions a term sheet" — not "0.87."
- **Accessibility:** the `Right` and `Change…` buttons are real
  `<button>`s, same width, same style; the "Change…" menu is a Radix
  `DropdownMenu` (see `mod-109 exercise-02`). The correction menu is
  keyboard-navigable; focus is trapped inside while open; `Esc` closes.

**Screen 5 — Correction loop (if user picked "Change…")**

- **Job:** change the classification, confirm the change, and offer a
  "do this for similar mail" rule.
- **Belief retired:** the user can influence Harbor's behaviour.
- **States:**
  - **Default** — correction menu with the three high-signal buckets +
    `Needs your eyes`, + "Add a rule" row.
  - **Confirm** — after the user picks a bucket, Harbor says: *"I
    misread this — moved to Customer. Want me to treat similar mail
    from Acme the same way?"* ("Yes, for mail from Acme" / "Just this
    one, thanks.")
  - **Error** — the correction failed to save: retry + the correction
    is held locally so the user does not lose it.
- **Voice rule:** candid + specific. The error copy from
  `mod-106 exercise-01`: "I misread this — moved to Customer." This
  phrasing names the error, names the correction, and names a user-side
  repair path.

**Screen 6 — Activation confirmation**

- **Job:** confirm the user has activated; set the expectation for the
  next session (the daily digest).
- **Belief retired:** the user knows what happens next.
- **States:** default only.
- **Content:**
  - "You're set up. Harbor classified 47 messages, and you corrected 1."
  - "Tomorrow at 8am local, you'll get your first digest. Everything
    Harbor is confident about will be there; anything that needs your
    eyes will stay in your inbox."
  - A quiet "Open the classification history" link; no celebratory
    confetti, no streak counter, no "Share Harbor with a friend!"
    prompt. The brand is calm; the confirmation screen is also calm.
- **Voice rule:** calm. Past tense, specific counts, named next step.

### 2.3 Pass 3 — State coverage matrix

Inherited from `mod-103 exercise-04`. Each row is a screen, each column
a state. `—` means the state is not applicable (binary OAuth has no
empty state, for example). This is a commitment, not a suggestion: if a
state cell is empty, it must be filled before the funnel ships.

| Screen | Default | Loading | Empty | Error | Low-confidence (AI) |
|---|---|---|---|---|---|
| 1. Welcome | ✓ | — | — | — | — |
| 2. Connect Gmail | ✓ | ✓ | — | ✓ (Google error; permission denied) | — |
| 3. Model warm-up | ✓ | ✓ | ✓ (first mail still pending) | ✓ (classification failed on N threads) | ✓ (partial) |
| 4. First reveal | ✓ | — | ✓ (inbox too empty) | — | ✓ (route to `Needs your eyes`, use a different reveal) |
| 5. Correction loop | ✓ | ✓ (saving) | — | ✓ (held locally) | — |
| 6. Activation confirm | ✓ | — | — | — | — |

The low-confidence column is the AI-specific state the funnel must not
skip. A classifier presented at its worst becomes a "the product is
broken" first impression even when the aggregate precision is good.

### 2.4 Pass 4 — Instrumented event list (shapes for `exercise-05`)

Five required events, each a flat JSON object with a stable `event`
name and a documented payload. These shapes are the contract
`exercise-05` consumes; wiring them to an analytics backend lives in
that exercise.

```json
// Fired on Screen 1 render
{
  "event": "activation_started",
  "user_id": "u_...",
  "trial_plan": "starter",
  "client_ts": "2026-02-10T13:04:11Z"
}

// Fired on successful OAuth return
{
  "event": "mailbox_connected",
  "user_id": "u_...",
  "provider": "gmail",
  "scopes_granted": ["gmail.readonly", "gmail.modify"],
  "latency_ms": 12400,
  "client_ts": "2026-02-10T13:04:38Z"
}

// Fired when the first batch of classifications is ready
{
  "event": "first_classification_ready",
  "user_id": "u_...",
  "messages_classified": 47,
  "below_confidence_count": 3,
  "warmup_duration_ms": 71200,
  "client_ts": "2026-02-10T13:05:49Z"
}

// Fired when the user opens the first classification reveal
{
  "event": "first_classification_opened",
  "user_id": "u_...",
  "client_ts": "2026-02-10T13:06:12Z"
}

// Fired when the user submits a correction OR confirms "Right"
{
  "event": "first_correction_or_confirm",
  "user_id": "u_...",
  "action": "correct",             // or "confirm"
  "from_bucket": "customer",
  "to_bucket": "investor",
  "rule_added": false,
  "client_ts": "2026-02-10T13:06:41Z"
}
```

Design discipline on events:

- **No PII in event payloads.** Sender, subject, and message IDs are
  deliberately absent. The `from_bucket` and `to_bucket` fields are
  categorical.
- **No free-text in payloads.** If a field cannot be enumerated, it
  cannot be in the event.
- **Client timestamps are present and named `client_ts`** so the
  analytics pipeline can distinguish them from server timestamps added
  downstream.
- **Event names are past-tense, snake_case, and user-centric.** Not
  `OpenedModal` or `click_button_cta_primary`.

The activation success event is the AND of the five: `activation_started`
→ `mailbox_connected` → `first_classification_ready` →
`first_classification_opened` → `first_correction_or_confirm`, within a
20-minute window.

### 2.5 Pass 5 — One-page funnel brief

> **Harbor activation funnel v0.1 — design brief**
>
> *The first session's job is to retire four beliefs and deliver one
> opinion. If you want to change a screen, change it explicitly against
> the belief in the funnel map; do not add surfaces that don't retire
> a belief.*
>
> **Activation metric:** within 20 minutes, user has connected Gmail,
> received ≥ 1 classification, opened one, and corrected or confirmed one.
>
> **Funnel:** Welcome → Connect Gmail → Model warm-up → First
> classification reveal → Correction loop → Activation confirmation.
> Six screens. No branching.
>
> **Model-scope line:** *"Harbor reads and sorts. It never sends."*
> Appears verbatim on Screen 1 and on the OAuth scope-explanation step
> of Screen 2.
>
> **Low-confidence rule:** the first classification shown on Screen 4
> must be above the confidence floor. Low-confidence mail is routed to
> `Needs your eyes` and a different sample is used for the reveal.
>
> **Correction loop:** after a correction, Harbor offers a "do this for
> similar mail" rule; the default is "Just this one, thanks."
>
> **Analytics events:** five events, past-tense, no PII, client-timestamped.
> See `exercise-05` for wiring.
>
> **Non-goals:** persona branching, gamification, full product tour,
> multi-inbox at activation.
>
> **Open decisions, dated for review 2026-02-28:** should the warm-up
> screen allow the user to continue with a smaller batch; should the
> correction loop surface a "see all low-confidence mail" shortcut on
> Screen 6.
>
> **Governance notes:** this funnel is where the model first touches the
> user's own mail. Copy and screens here are the primary surface where
> NIST AI RMF `MAP 1.1` (intended purpose) and `MAP 3.4` / `MEASURE 2.9`
> (traceable, explainable outputs) are established. Accessibility is a
> funnel design decision, not a QA step — focus order, error copy, and
> ARIA markup are the funnel's responsibility.
>
> *Signed: \[Founding Designer] / \[Founding PM] — 2026-02-10*

---

## 3. Validation steps

A reviewer can validate a first-session activation design in roughly
20 minutes using this sequence:

1. **Belief trace.** For each screen in the funnel, name the specific
   belief it retires. If the same belief shows up on two screens, one
   is redundant. If a screen retires no belief, it's a tour, not
   activation.
2. **Activation metric is numeric and short-horizon.** Does the metric
   name a threshold and does it land inside session 1? If "activation"
   means "used for 7 days," the metric is a retention metric in
   disguise.
3. **First visible model decision.** Does the user see one classification
   (or equivalent output) the user has an opinion about, before the
   activation screen? If the model's first visible work is deferred to
   session 2, the funnel is not AI-activation.
4. **Correction loop actually closes.** Does the correction confirm
   back to the user in the user's language? Does it offer (not force) a
   "do this for similar mail" rule? If the correction silently saves,
   belief B1 ("can I control this") is not retired.
5. **Low-confidence routing on the reveal.** Does the reveal screen have
   an explicit rule for what happens when the best candidate is below
   the confidence floor? If the rule is "show it anyway," the funnel
   will have an outsized "the product is broken" first impression.
6. **State matrix coverage.** Can you fill the Default / Loading /
   Empty / Error / Low-confidence cells for every screen? `—` is
   allowed, but blanks aren't.
7. **Event contract is implementable.** Are the five events flat,
   categorical, free of PII, and shape-stable? A reviewer should be
   able to hand the JSON to an engineer and get them emitting the
   events the same afternoon.
8. **Accessibility coverage.** Is focus explicitly ordered on every
   screen (WCAG `2.4.3`), is loading language specific (`2.2.2`), are
   errors named specifically (`3.3.1 Error Identification` /
   `3.3.3 Error Suggestion`), and are interactive components built from
   the ARIA / Radix conventions from `mod-109 exercise-02`?
9. **Voice traceability.** Can every copy line be traced to one of the
   three voice attributes (calm / specific / candid) from
   `mod-106 exercise-01`? If a line reads as urgent, cheerful, or
   theatrical, it does not belong.
10. **Non-goals explicit.** Are persona branching, gamification, and
    full product tour deferred explicitly, not implicitly?

A funnel that passes 1–6 is defensible to ship; 7–10 catch the drift.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Activation metric** is user-observable, numeric, and lands in session 1 | |
| ★2 | **First visible model decision** is in the funnel, before the activation-confirmation screen | |
| ★3 | **Correction loop** confirms back to the user and offers (not forces) a rule | |
| ★4 | **Low-confidence routing** on the first reveal has an explicit rule (not "show anyway") | |
| ★5 | **State matrix** is complete (no empty cells on Default / Loading / Empty / Error / Low-confidence across screens where applicable) | |
| 6 | **Each screen** has a one-line "belief retired" label | |
| 7 | **Five instrumented events** are defined, PII-free, categorical, and client-timestamped | |
| 8 | **Accessibility coverage** — focus order, error-identification, ARIA patterns tied to `mod-109` conventions | |
| 9 | **Voice traceability** — every copy line maps to calm / specific / candid | |
| 10 | **Scope-statement line** (`"Harbor reads and sorts. It never sends."`) appears verbatim in the first session | |
| 11 | **One-page funnel brief** exists, dated, with open decisions | |
| 12 | **Non-goals explicit** — persona branching, gamification, tour deferred by name | |

**Scoring:** 0 on any ★ → fail. Otherwise: 19–24 pass, 14–18 revise,
≤ 13 rework.

---

## 5. Common mistakes

1. **"Activation" that is actually retention.** "Used for 7 days" is a
   retention metric. Fix: define a metric that lives inside session 1.
2. **Skipping the first visible model decision.** The funnel stops at
   "connected your Gmail — see you tomorrow in the digest!" and loses
   30% of trial users by the next session. Fix: show one classified
   message the user can judge, in session 1.
3. **Confetti and streaks on activation confirmation.** Cheerful UI
   violates the brand voice and collapses trust in a product whose job
   is calm. Fix: past-tense, specific counts, named next step.
4. **Correction that saves silently.** The user clicks "Change…," picks
   a bucket, and nothing says anything back. The "can I control this"
   belief is not retired. Fix: confirm in the product's voice; offer a
   rule; save it only if the user accepts.
5. **Showing a low-confidence classification as the first example.** The
   model's first visible work is also its worst, and the user's first
   impression is "broken." Fix: route low-confidence to `Needs your eyes`
   and use a different sample on the reveal.
6. **Branching onboarding per persona.** At founding stage there is
   one persona; branching creates two half-maintained flows. Fix: one
   path. Branching enters when there are two personas that pay.
7. **Vague loading copy.** "Setting things up…" with no timeline
   violates WCAG `2.2.2` guidance and burns trust. Fix: specific
   duration estimates, grounded in the system log.
8. **Catch-all error copy.** "Something went wrong" tells the user
   nothing they can act on. Fix: name what failed, name a recovery,
   name the fallback.
9. **Events with PII.** `message_subject` in the payload kills a GDPR
   DPA review in month 6. Fix: categorical fields only; no sender,
   subject, or body in events.
10. **No activation brief.** The funnel ships; two months later someone
    adds a "take a tour!" screen between Welcome and Connect Gmail,
    and drops activation 15 points. Fix: dated one-page brief that
    names what the funnel is for; changes must be reviewed against it.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. The MAP function — `MAP 1.1` (intended purpose),
  `MAP 3.4` (traceable system outputs), and `MEASURE 2.9` (explainable
  AI) — anchors the scope-statement line on Screen 1, the OAuth scope
  explanation on Screen 2, and the "Why Harbor chose this" row on
  Screen 4.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 and 2.2. Used
  above for `2.2.2 Pause, Stop, Hide` (specific loading timelines and
  user-controllable progress indication), `2.4.3 Focus Order` (initial
  focus on screens), `3.3.1 Error Identification` and `3.3.3 Error
  Suggestion` (error copy in Screens 2, 3, 5), and `1.3.1 Info and
  Relationships` (semantic correction menu).
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **OWASP Machine Learning Security Top 10**. Pointer: the correction
  loop in §2.2 (Screen 5) is a surface where `ML02 Data Poisoning` and
  `ML03 Model Inversion` risks could in principle be exercised by a
  user's corrections influencing model behaviour on their own mailbox;
  per-mailbox scoping (no shared training) mitigates this but should be
  tracked in the module-level risk register.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS**. Pointer: the "Why Harbor chose this" row and the
  correction-loop confirmation are human-factor mitigations against
  over-trust in the model; these are the kind of UX affordances that
  push back on the human-side surface of ATLAS tactics such as
  `TA0007 Defense Evasion` where users could be socially engineered to
  dismiss low-confidence signals.
  <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Activation," "aha moment," "Wizard-of-Oz," and "funnel" are
  practitioner product/UX vocabulary; the exercise treats them as
  working tools.
- The *Harbor* scenario, the 20-minute activation window, the warm-up
  latency, the paid cohort, and the team composition are hypothetical
  fixtures continuous with the `mod-103` and `mod-106` worked examples.
  They are not claims about a real company.
