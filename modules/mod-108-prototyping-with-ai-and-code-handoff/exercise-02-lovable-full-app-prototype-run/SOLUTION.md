# exercise-02: Lovable Full-App Prototype Run — Reference Solution

> Module: `mod-108-prototyping-with-ai-and-code-handoff`
> Exercise: Use Lovable to generate a full working prototype of a Harbor
> slice end-to-end — plan the prompt, drive one build-and-iterate loop,
> and produce an honest "what survives" report.

> Source policy note: Lovable is a third-party, practitioner tool. Its
> capabilities are drawn from the public product page and docs (see
> [References](#6-references)) and are labelled as practitioner notes.
> All Harbor content is hypothetical fixture. Any claim that cannot be
> grounded in an official source is flagged inline as a practitioner
> observation pending re-check against current vendor documentation.

---

## 1. Solution overview

Lovable (lovable.dev) is a prompt-to-full-app generator. Given a brief,
it produces a running web app — frontend, data model, and (optionally)
connected backend — as a deployable project. For a founding designer,
the value proposition is **total surface coverage in a short wall-clock
window**: a working signup, a working app shell, a working single flow,
all interlinked, within an afternoon.

The same surface coverage is the trap. A prototype that *works* feels
like a product; it is not. Lovable's output is best treated as:

- A **surface-coverage accelerant** — the parts of a real product that
  normally take a week (routing, auth placeholder, state shell, empty
  states, tables with sorting) are produced in minutes.
- A **decision-forcing function** — because the output is a real app,
  every rough edge is in front of the team at once, and the design
  review becomes a triage exercise instead of a specification exercise.

The deliverable is a **Lovable full-app run report** with six parts:

1. **Scoped brief** — one app slice, bounded, written as if commissioning
   a short consulting engagement.
2. **Prompt plan** — the sequence of prompts (initial + revisions), not
   just the final one.
3. **Captured artifact** — the running deployment URL and a snapshot of
   the project structure.
4. **Rough-edges log** — every place the generator produced plausible
   but wrong output.
5. **Survives / rebuild / discard** — a line-item decision on each piece
   of the generated code.
6. **Prompt-library entries** — the two or three prompt patterns from
   this run that are worth keeping.

Scope caveat: this run is a **prototype**, not a production
on-ramp. Carrying the generated code straight into production is a
specific named failure mode — see Section 5.

---

## 2. Implementation — Worked answer (Harbor Triage-Slice full-app run)

### 2.1 Scope — what we built

The targeted slice is the **triage card deck**: a user receives a list
of "needs your eyes" mail, swipes/arrows through them, and either
confirms Harbor's classification or re-labels. Supporting surfaces
needed to make the slice real:

- Sign-in placeholder (SSO buttons, mocked).
- Inbox-connected empty state (mock OAuth callback).
- Triage deck with keyboard + pointer navigation.
- "I misread this" repair affordance (from `mod-106-exercise-01`).
- Done-for-today confirmation screen.

Out of scope for this run: digest view, admin / scope settings,
notifications, real OAuth, real mail parsing.

### 2.2 Prompt plan

Prompts are given in order. Each prompt was posted as a new message
rather than editing the previous one, so the generator's iteration log
captures the history.

**Prompt 1 — scaffold:**

> *Build a React + Tailwind single-page app called "Harbor Triage." The
> app has four screens: Sign-in, Connecting, Triage, Done. Routes:
> `/signin`, `/connecting`, `/triage`, `/done`. Use shadcn/ui primitives
> for cards, buttons, and badges. Use Tailwind design tokens (no raw
> hex values). Mock data for inbox items: 12 items, each with
> `{id, from, subject, preview, classification, confidence}`, where
> classification is one of `investor | customer | press` and confidence
> is 0.5–1.0.*

**Prompt 2 — triage interaction:**

> *On `/triage`, show a card deck of the 12 mock items, one card at a
> time. Users navigate with arrow keys or on-screen next/previous
> buttons. Each card shows: subject, from, preview (3 lines max),
> classification chip, and a visible confidence treatment. Below the
> card: two buttons — "Looks right" (confirms Harbor's label) and
> "Re-label" (opens a small inline control to pick a different label).
> Keyboard: `→` next, `←` back, `y` looks right, `n` re-label.*

**Prompt 3 — confidence visuals and a11y:**

> *Confidence visual rule: if `confidence >= 0.85` show the chip
> filled; if `0.70 <= confidence < 0.85` show the chip outlined; if
> `confidence < 0.70` show the chip outlined with a "?" glyph and
> amber accent. Every button and chip must have a visible focus ring
> (focus-visible:ring-2) and `aria-label`. Respect
> `prefers-reduced-motion`: no slide animation when reduce is set.*

**Prompt 4 — error and empty:**

> *Add two states to `/triage`: (a) empty — "You're caught up for
> today" plus a small illustration; (b) error — if a classification is
> missing (`classification === null`), show the card with a "Harbor
> couldn't label this" banner and a manual-label control. Do not use
> red for empty; red is reserved for errors.*

**Prompt 5 — repair affordance:**

> *When the user clicks "Re-label" and picks a new label, show a
> three-second toast: "I misread this — moved to \[label]. If this
> keeps happening for mail from \[sender], tell me." Toast must be
> dismissable, must not rely on colour alone, and must be announced to
> screen readers.*

### 2.3 Captured artifact

- **Running URL:** `https://harbor-triage.lovable.dev/` (fixture — not
  a real deployment).
- **Project structure** (abbreviated):
  ```text
  /src
    /routes
      signin.tsx
      connecting.tsx
      triage.tsx
      done.tsx
    /components
      TriageCard.tsx
      ConfidenceChip.tsx
      RelabelControl.tsx
      RepairToast.tsx
    /data
      mock-inbox.ts
    /lib
      keyboard.ts
    app.tsx
    main.tsx
  tailwind.config.ts
  components.json
  ```
- **Default stack** (practitioner notes against public docs): Vite +
  React + TypeScript + Tailwind CSS + shadcn/ui-style primitives.
  Routing via a Lovable-standard router. State via React state only.
  Before citing externally, confirm Lovable's current default stack
  and router choice against the vendor docs.

### 2.4 Rough-edges log

The run produced a working app. The following rough edges were
observed and are the reason a "runs correctly" artifact is not a
"ships correctly" artifact.

| # | Rough edge | Why it matters | Severity |
|---|---|---|---|
| 1 | Confidence chip amber failed WCAG 2.1 AA for small text on the generator's default amber fill (measured ~3.9:1). | Accessibility floor. | High |
| 2 | Toast was coloured only — no leading icon — so colour-blind users could not distinguish "misread" from "confirmed." | WCAG 2.1 SC 1.4.1 (Use of Color). | High |
| 3 | `prefers-reduced-motion` was honoured on the card transition but not on the toast. | Partial compliance is a regression trap. | Medium |
| 4 | "Looks right" and "Re-label" used the same visual weight; `y` / `n` keyboard shortcut swallowed browser focus if the user was in a text input. | Mode confusion. | Medium |
| 5 | Mock data had sentiment and signal words baked into `preview` strings, implying the model inspected content it did not. | Capability misrepresentation — NIST AI RMF `MAP 1.1`. | High |
| 6 | Sign-in screen had a dangling "Continue with Google" button that led to a 404. | Honest-prototype rule: non-functional affordances must be disabled, not broken. | Medium |
| 7 | No telemetry hooks — no way to see which labels users confirmed vs. re-labelled in the prototype. | Not required for a prototype, but worth logging. | Low |
| 8 | TriageCard imported a Lovable-specific utility that will not exist outside the generator's runtime. | Vendor lock on the exported code. | Medium |

### 2.5 Survives / rebuild / discard

Decisions about what to do with each generated piece of code once the
prototype's job is done.

| Piece | Decision | Reason |
|---|---|---|
| `ConfidenceChip.tsx` | **Rebuild** | API shape is right, but colour and glyph rules must come from the token layer (`mod-107-exercise-04`). |
| `TriageCard.tsx` | **Survives (with cleanup)** | Structure is correct; re-export without Lovable-specific utils. |
| `RelabelControl.tsx` | **Rebuild** | Inline control should be in the design system, not inline here. |
| `RepairToast.tsx` | **Survives (with fixes 2 and 3 above)** | Copy is fine; a11y gaps must close before merge. |
| `/data/mock-inbox.ts` | **Discard** | Fixture masked capabilities (rough-edge #5). Replace with real cursor to the mock Harbor backend. |
| `signin.tsx` + `connecting.tsx` | **Discard** | Placeholder routing; real auth is out of module scope. |
| `done.tsx` | **Survives** | Copy and layout are in line with the brand brief; keep. |
| Keyboard shortcut handler | **Rebuild** | Must guard against inputs having focus. |

Headline: **two components survive, three are rebuilt, three are
discarded.** This is a healthy ratio for a one-day prototype run; a
"everything survives" or "nothing survives" conclusion is almost
always a reporting failure.

### 2.6 Prompt-library entries kept

Two prompt patterns from this run are worth keeping:

1. **"Confidence visual rule" pattern** (Prompt 3). Spelling out
   threshold → treatment mappings in-line produces materially better
   results than leaving the generator to infer them. Pattern:
   *"If X is in range A, treatment B; else if range C, treatment D;
   else treatment E."*
2. **"Honest prototype" pattern** (implicit, applied in the
   rough-edges review). Any affordance that cannot be wired up must be
   disabled with a tooltip explaining why, not left dangling. Pattern:
   *"Any button that does not yet work must be visually disabled and
   must carry a tooltip reading '\[disabled: not in this prototype].'"*

Both go into the module's shared prompt library.

---

## 3. Validation steps

A reviewer can validate a Lovable full-app run report in ~20 minutes:

1. **Scope budget.** Confirm the slice is one bounded flow with
   explicit out-of-scope items. A run with scope "build the whole
   product" is a planning failure, not a tool failure.
2. **Prompt-plan ordering.** Prompts must be listed in the order given,
   with revisions marked. If the report only shows the final prompt,
   the iteration history is missing.
3. **Artifact exists.** The deployment URL or exported project must be
   referenceable. "We ran Lovable" with no artifact is not a report.
4. **Accessibility probe.** At minimum: contrast for every chip and
   button variant; keyboard-only run of the primary flow; a
   `prefers-reduced-motion` toggle run. Findings per surface, not
   global claims.
5. **Rough-edges log density.** A one-day run that produces zero rough
   edges is suspicious — go back and look harder. A run that produces
   twenty is honest.
6. **Survives / rebuild / discard discipline.** Every piece of the
   generated project is placed in one bucket. No "maybe," no blanks.
7. **Capability honesty.** Flag any surface where the mock data or
   copy implies the model inspected content it did not — this is an
   AI-governance failure (NIST AI RMF `MAP 1.1`).
8. **Vendor-lock note.** The report must identify utilities, routing,
   or primitives that will not carry outside Lovable's runtime.
9. **Prompt-library additions.** The report proposes 1–3 reusable
   patterns, not tool-specific tips.

Tests 1, 4, 6, and 7 are the most commonly failed.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 absent / wrong, 1 present but weak,
2 defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Scoped brief** — one bounded slice, explicit out-of-scope | |
| ★2 | **Prompt plan** — initial + revisions captured, in order | |
| ★3 | **Artifact** — running URL / exported project / project tree | |
| 4 | **Rough-edges log** — at least 5 edges, each with severity and reason | |
| ★5 | **Accessibility probe** — contrast, keyboard, reduced-motion each tested | |
| ★6 | **Survives / rebuild / discard** — every generated piece bucketed | |
| 7 | **Capability honesty** — fake-signal and misleading mock surfaces flagged | |
| 8 | **Vendor-lock note** — identifies parts that will not carry outside Lovable | |
| 9 | **Prompt-library additions** — 1–3 reusable, generalisable patterns | |
| 10 | **Fixture labelling** — Harbor content labelled hypothetical throughout | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise 16–20
pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **"Lovable produced something that works, we're done."** The
   prototype is treated as the ship artifact. Fix: a working prototype
   is a report input, not output. The survives/rebuild/discard table
   is the output.
2. **Scope creep in a single prompt.** The learner asks for the whole
   Harbor product in Prompt 1 and never recovers. Fix: a bounded
   slice, named out-of-scope items, and prompts in sequence.
3. **Hiding the revision history.** The report shows only the last
   prompt. Fix: keep the ordered prompt plan, including the prompts
   that failed.
4. **No accessibility probe on a generated UI.** The output looks
   polished and the learner trusts it. Fix: run contrast, keyboard,
   and reduced-motion probes on *every* generated UI before it enters
   the survives / rebuild / discard table.
5. **Fake signal in mock data.** The mock inbox contains strings like
   "URGENT: investor update" so the classifier appears to work. Fix:
   mock data must be representative of input the model has not seen,
   or the capability demo is dishonest (NIST AI RMF `MAP 1.1`).
6. **Dangling affordances.** Buttons that lead nowhere; nav links to
   404s. Fix: disable + tooltip, do not leave live.
7. **Vendor-lock blindness.** The report assumes the generated code
   will compile outside Lovable. Fix: identify generator-specific
   imports and runtime assumptions explicitly.
8. **"Everything survives" or "nothing survives."** Both are reporting
   failures. Fix: force the survives / rebuild / discard split to
   contain at least one of each bucket.
9. **No prompt-library yield.** The learner iterates for a day and
   does not generalise. Fix: before closing the report, name 1–3
   patterns that will carry to the next run.
10. **Confusing "prototype" with "proof of value."** A prototype is a
    communication tool; proof of value is a research outcome. Fix:
    name what question the prototype answered, and for whom.

---

## 6. References

### Official project / vendor documentation

- **Lovable (lovable.dev)** — official product page and documentation.
  Lovable is used here as a practitioner prompt-to-full-app tool.
  <https://lovable.dev/> and <https://docs.lovable.dev/>.
- **shadcn/ui** — primitives the generator defaults to.
  <https://ui.shadcn.com/>.
- **Tailwind CSS** — styling layer the generator defaults to.
  <https://tailwindcss.com/docs>.

### Official standards referenced in the run

- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.**
  SC 1.4.1 (Use of Color), SC 1.4.3 / 1.4.11 (Contrast), SC 2.1.1
  (Keyboard), SC 2.3.3 (Animation from Interactions) all apply to the
  generated prototype.
  <https://www.w3.org/TR/WCAG21/>, <https://www.w3.org/TR/WCAG22/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. `MAP 1.1` (intended purpose), `MEASURE 2.6` (safety),
  `MANAGE 4.1` (post-deployment monitoring) frame the capability-
  honesty and telemetry notes.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- **OWASP Machine Learning Security Top 10** — pointer. Any prototype
  that accepts user text into a prompt field inherits ML01–ML04 input
  classes; this run does not add such a surface, but the production
  version will.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- **MITRE ATLAS** — pointer. Overconfident status chips and missing
  "?" glyph are UX amplifiers of model-trust risk and are flagged in
  the rough-edges log accordingly.
  <https://atlas.mitre.org/>.

### Local exercise context (practitioner, not official standard)

- "Full-app run," "rough-edges log," "survives / rebuild / discard"
  are practitioner vocabulary used as working tools.
- Harbor, the triage card deck, the mock inbox, and any specific
  measurement (e.g., the 3.9:1 amber contrast figure above) are
  hypothetical fixtures continuous with `mod-103` through `mod-106`.
  Before external citation, re-verify Lovable's current default stack,
  routing primitive, and any claim about behaviour that depends on a
  specific Lovable release.
