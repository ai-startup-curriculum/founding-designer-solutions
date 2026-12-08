# exercise-05: Motion Signature Primitive Set — Reference Solution

> Module: `mod-106-founding-stage-brand-identity`
> Exercise: Define a founding-stage motion signature — a small set of motion
> primitives (durations, easings, roles) that make up the brand's motion
> language — with `prefers-reduced-motion` support built in from day one.

> Source policy note: this is a **design exercise**. The worked example uses
> the hypothetical *Harbor* brand (see `mod-103` and earlier `mod-106`
> exercises). Motion durations in milliseconds are opinionated defaults
> consistent with the identity brief; other brands will land on different
> numbers and the rubric scores the *shape* of the system, not the values.

---

## 1. Solution overview

Motion, like typography, is a brand surface people experience before they
notice it. Default platform animations ("Material," iOS easings, Framer
bounces) are all brand voices — using them unexamined means the product
sounds like whoever defined those easings, not like the product's own
brand.

At the same time, motion is where accessibility most quietly fails. A
bounce on a toast notification is charming at 1× — at `prefers-reduced-motion`
it is a vestibular trigger. A spinner that wobbles for 1200ms is
exciting on a first visit; it is an obstruction on visit 400.

A founding-stage motion signature is the smallest set of motion
primitives that lets the team animate consistently *and* that degrades
to accessible stillness when the user asks for it.

The deliverable has five parts:

1. **Primitive set** — a small list of motion "atoms" (e.g.,
   `motion/enter`, `motion/exit`, `motion/surface-change`, `motion/signal`,
   `motion/loading`), each with a duration, easing curve, and role.
2. **Easing palette** — the 1–3 easing curves that are allowed in the
   system, with the role each plays.
3. **Reduced-motion rules** — for every primitive, what happens when
   `prefers-reduced-motion: reduce` is active (not "nothing animates";
   a specific per-primitive replacement).
4. **Banned motions** — explicitly excluded behaviors (bounce on
   functional elements, parallax on scrollable content, auto-playing
   hero animations, large-area rotation).
5. **Role-to-primitive map** — for each product/marketing surface, which
   primitive is used (e.g., "new mail arrival uses `motion/enter`; brand
   logo on landing uses `motion/signal`").

Non-goals:

- A full motion library covering every surface imaginable.
- Illustration or Lottie-based brand animations (deferred until there
  is a growth-stage reason).
- Scroll-driven video or WebGL (deferred; large cost, small test signal
  at founding stage).

---

## 2. Implementation — Worked answer (Harbor motion signature)

### 2.1 Pass 1 — Easing palette

Harbor uses **two easings**. More than two becomes vocabulary a two-
person team cannot remember to apply consistently.

| Easing token | CSS cubic-bezier | Shape | Role |
|---|---|---|---|
| `ease/out-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Fast start, soft land | Entrances, surface changes, confirmations. The default. |
| `ease/in-exit` | `cubic-bezier(0.4, 0, 1, 1)` | Soft start, fast exit | Exits, dismissals |

**Not in the system:**

- `ease-in-out` — produces a "swimming" feel; interactive UI reads as
  hesitant.
- Any spring / overshoot curve — fights the identity brief's "deliberate"
  tone word and creates vestibular risk for users with motion
  sensitivities.
- `linear` — used only for loading progress (see §2.3), never for
  state transitions.

### 2.2 Pass 2 — Duration scale

Four durations. Shorter is cheaper on attention and safer on
accessibility.

| Duration token | ms | Where used |
|---|---|---|
| `dur/instant` | 80 | Micro-affordance only (button press depression) |
| `dur/short` | 160 | Default for most primitives (enter, surface change) |
| `dur/medium` | 240 | Used sparingly — modal enter, long-distance movement |
| `dur/long` | 360 | Marketing-site hero reveal only; not used in product UI |

Rule: if a motion needs more than 360ms to read, the motion is doing
too much. Decompose it.

### 2.3 Pass 3 — Primitive set

Five primitives. Each is a (property, duration, easing) tuple.

| Primitive | Property animated | Duration | Easing | Role |
|---|---|---|---|---|
| `motion/enter` | `opacity` 0→1, `translateY` 4px→0 | `dur/short` (160ms) | `ease/out-standard` | New element appears (mail row, toast, tooltip) |
| `motion/exit` | `opacity` 1→0, `translateY` 0→−4px | `dur/short` (160ms) | `ease/in-exit` | Element dismissed |
| `motion/surface-change` | `background-color`, `border-color` | `dur/short` (160ms) | `ease/out-standard` | Hover, active, selected states |
| `motion/signal` | `opacity` 0.8→1.0 (one-time, non-looping) | `dur/short` (160ms) | `ease/out-standard` | AI finished classifying — a one-frame confirmation, not a loop |
| `motion/loading` | `transform: rotate` full turn | 1200ms, `linear`, looping | — | Spinner only; used when latency exceeds 400ms |

Rules:

- **No scale.** No `transform: scale` on functional UI (hover zoom, card
  pop). Scale is reserved for one marketing-site decorative moment and
  nowhere else.
- **No rotation on content elements.** Only `motion/loading` rotates.
  Icons that act as interactive affordances flip via transition on
  `transform: rotate` by at most 180° *and only in response to a user
  action* (e.g., caret expand), never as an idle animation.
- **Translate distances are small.** 4px for `enter` / `exit`. Users
  perceive the motion as "movement" without feeling the UI slide.

### 2.4 Pass 4 — `prefers-reduced-motion` behavior

Reduced motion does not mean *no* motion for all primitives. It means
*no large or unnecessary motion*. The rules below cite WCAG 2.1 success
criteria `2.3.3 Animation from Interactions` (AAA) and the broader
intent of `2.3.1 Three Flashes or Below` (A). Harbor commits to the
`prefers-reduced-motion` media query (W3C Media Queries Level 5) as the
switch.

| Primitive | Default behavior | `prefers-reduced-motion: reduce` behavior |
|---|---|---|
| `motion/enter` | opacity + 4px translate, 160ms | opacity only, 100ms (no translate) |
| `motion/exit` | opacity + 4px translate, 160ms | opacity only, 100ms |
| `motion/surface-change` | 160ms cross-fade on colour | instant colour change (duration 0) |
| `motion/signal` | 160ms opacity pulse | instant opacity change (duration 0) |
| `motion/loading` | rotating spinner, 1200ms loop | **swap to a non-rotating indicator**: a `●●●` three-dot indicator that fades each dot in and out at a slow cadence (800ms per dot, no translate / rotate). |

The spinner replacement is important and often missed — reducing the
spinner to "nothing" leaves the user with no indicator that work is
happening. The replacement must still communicate waiting.

Implementation note (reference, not required in the deliverable):

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    --dur-short: 100ms;
    --dur-medium: 100ms;
    --dur-long: 100ms;
  }

  .motion-enter { transform: none; }
  .motion-exit { transform: none; }
  .motion-surface-change { transition-duration: 0ms; }
  .motion-signal { animation: none; }
  .motion-loading { animation: none; }
  .motion-loading-reduced { display: block; }
}
```

### 2.5 Pass 5 — Banned motions

The founding-stage "do not do" list. This is the equivalent of
`exercise-02`'s "we are not" section — the system's defining negative
space.

1. **Bounce / spring on functional elements.** Buttons that wobble,
   cards that pop. Vestibular risk and voice mismatch.
2. **Parallax on scrollable content.** Marketing-site parallax on long
   pages. WCAG `2.3.3` AAA is violated by most implementations;
   content is also harder to read.
3. **Auto-playing hero video or large animation on page load.**
   Replaced by a single static illustration or type-only hero that
   the user can trigger if curious.
4. **Looping ambient animation.** Floating dots, particle fields,
   drifting gradients. Attention-cost against no proportional benefit;
   trips reduced-motion preferences.
5. **Large-area rotation.** Rotating illustrations, carousels with
   rotational transitions.
6. **Motion-based reveals that gate content.** Text that fades in on
   scroll such that screen readers or slow connections miss it. Fix:
   content is present in the DOM at render; motion is decorative.
7. **AI-specific anti-pattern: "thinking" animations that imply more
   model work than is happening.** A spinner that persists after the
   model has finished responding is a trust failure, not a motion
   failure. Fix: motion ends when the model's work ends; the spinner
   is not a stylistic flourish.

### 2.6 Pass 6 — Role-to-primitive map

Where each primitive is used, per product / marketing surface. If a
surface is not listed, no motion is used by default.

| Surface | Primitive(s) used |
|---|---|
| Inbox row appearance (new mail arrives) | `motion/enter` |
| Inbox row dismissal (moved to digest) | `motion/exit` |
| Classification confirmation | `motion/signal` |
| Button hover / active | `motion/surface-change` |
| Modal open | `motion/enter` + `dur/medium` for the backdrop opacity |
| Modal close | `motion/exit` + `dur/medium` for the backdrop opacity |
| Toast enter / exit | `motion/enter` / `motion/exit` |
| Loading spinner (API latency > 400ms) | `motion/loading` (or reduced-motion replacement) |
| Marketing-site hero | one single static illustration; no motion |
| Marketing-site section reveal on scroll | **none**; content is present at render |

### 2.7 One-page system (the actual deliverable)

> **Harbor Motion Signature v0.1**
>
> **Easings:** `ease/out-standard` `cubic-bezier(0.2, 0, 0, 1)` — default.
> `ease/in-exit` `cubic-bezier(0.4, 0, 1, 1)` — exits. No spring, no
> `ease-in-out`.
>
> **Durations:** `dur/instant` 80ms, `dur/short` 160ms (default),
> `dur/medium` 240ms, `dur/long` 360ms. Marketing hero only above 240ms.
>
> **Primitives:** `motion/enter`, `motion/exit`, `motion/surface-change`,
> `motion/signal`, `motion/loading`. Each specified as (property,
> duration, easing).
>
> **Translate distances:** 4px for enter/exit. No scale on functional
> elements. No rotation except on `motion/loading`.
>
> **Reduced-motion:** opacity-only (no translate) for enter/exit,
> instant colour change for surface-change, non-rotating three-dot
> indicator replaces spinner. Governed by the
> `prefers-reduced-motion: reduce` media query. Anchored to WCAG `2.3.3`
> (AAA) and the intent of `2.3.1` (A).
>
> **Banned:** bounce, parallax, auto-play hero video, looping ambient
> motion, large-area rotation, motion-gated content reveals, AI
> "thinking" animations that persist past model work.
>
> **Open:** Lottie illustrations (deferred, Series A); product video
> content (deferred); data-viz transitions (deferred to `mod-107`).
>
> *Signed: \[Founding Designer] — 2026-01-26*

---

## 3. Validation steps

A reviewer validates a motion system in ~15 minutes:

1. **Easing count.** Is the easing palette 1–3 curves? More than 3 at
   founding stage is unmaintainable.
2. **Duration ceiling.** Is the longest in-product duration ≤ 400ms?
   If not, ask why — usually the motion is doing too much.
3. **Primitive count.** Is the primitive set ≤ 6? More than 6 is a
   growth-stage system.
4. **`prefers-reduced-motion` coverage.** Is there a per-primitive
   row for reduced-motion behavior? "We respect the media query" is
   not enough; name the replacement behavior for each primitive.
5. **Spinner replacement.** Is there a non-rotating replacement for
   the loading indicator? If reduced-motion falls back to "no
   indicator at all," the system has traded one accessibility
   problem for another.
6. **Banned list present.** Are at least 5 behaviors explicitly
   banned? If not, the system will accumulate them silently.
7. **No scale on functional UI.** Pick a button; does hover zoom it?
   If so, reject (vestibular + voice mismatch with "deliberate").
8. **Marketing parity.** Does the marketing site respect the same
   motion system? Marketing surfaces are where bounce, parallax, and
   hero videos sneak in.
9. **AI anti-pattern test.** Does the system have a rule about
   "thinking" animations outliving model work? If no, the product
   will lie to users about latency.
10. **Role-to-primitive map test.** If a developer adds a new
    surface, do they know which primitive to use? If the map is
    missing, the system does not survive contact with product work.

A system that passes 1, 4, 5, 6, 7, and 9 is defensible to ship.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Easing palette** — 1–3 curves, each with a stated role | |
| ★2 | **Duration scale** — ≤ 5 durations; in-product ≤ 400ms | |
| ★3 | **Primitive set** — ≤ 6 primitives; each is (property, duration, easing, role) | |
| ★4 | **`prefers-reduced-motion`** — per-primitive replacement behavior | |
| ★5 | **Spinner replacement** — loading indicator survives reduced-motion as something non-rotating, not nothing | |
| 6 | **Banned motions** — explicit list with ≥ 5 items | |
| 7 | **No scale on functional UI** | |
| 8 | **Marketing-site parity** — the same system governs marketing | |
| ★9 | **AI anti-pattern rule** — "thinking" / spinner motion ends when model work ends | |
| 10 | **Role-to-primitive map** — every surface knows which primitive to use | |
| 11 | **Traceability to `exercise-01` identity brief** — "deliberate" tone word honoured (no bounce, modest translate) | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 18–22
pass, 14–17 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Spring curves everywhere.** Framer / spring physics applied to
   every element. Fun on a demo, exhausting in a product. Fix:
   restrict spring to a *single* marketing moment if at all; use
   `ease/out-standard` for product.
2. **Reduced-motion = `animation: none` only.** Removes all motion
   including necessary indicators. Fix: specify the replacement, not
   the absence.
3. **Spinner that keeps spinning after work is done.** Especially
   common when product and model latency are not yet instrumented.
   Fix: spinner duration tracks the actual pending state, and the
   indicator transitions to a confirmation when the state resolves.
4. **Parallax on marketing homepage.** Looks "high-production,"
   violates `2.3.3` AAA, often fails `prefers-reduced-motion`. Fix:
   static imagery, or a single subtle scroll-driven opacity change
   gated on the media query.
5. **Hover-scale on cards.** "Pop up" effect on hover. Fix: use
   `motion/surface-change` — darken the background, change the
   border — not scale.
6. **Motion-gated content reveal.** Screen readers or slow connections
   miss text. Fix: content is in the DOM at render; motion is
   decorative only.
7. **Bounce on toast notifications.** Common because toast libraries
   ship with it as a default. Fix: configure the library to use the
   system's easing.
8. **Durations in the 600–900ms range for product UI.** Reads as
   laggy. Fix: 160ms is the default; anything above 240ms in product
   UI needs justification.
9. **Auto-playing hero video.** Even muted, it consumes attention and
   bandwidth. Fix: default to static hero; make video click-to-play.
10. **Treating motion as "polish."** Motion is specified at week 1,
    not retrofit at launch. Fix: the motion signature ships as part
    of the brand identity, not after it.

---

## 6. References

### Official standards and frameworks

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C
  Recommendation, 2018) and 2.2 (W3C Recommendation, 2023). Specific
  success criteria used:
  - `2.3.1 Three Flashes or Below Threshold` (Level A) — no content
    flashes more than three times per second.
  - `2.3.3 Animation from Interactions` (Level AAA) — motion
    triggered by interaction can be disabled unless essential.
  - `2.2.2 Pause, Stop, Hide` (Level A) — moving / blinking / auto-
    updating content must be pausable.
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **W3C Media Queries Level 5** — defines the
  `prefers-reduced-motion` user preference query.
  <https://www.w3.org/TR/mediaqueries-5/#prefers-reduced-motion>

- **NIST AI Risk Management Framework (AI RMF 1.0)** — motion cues
  that communicate model activity ("thinking" spinner) are part of
  the system's observable behavior and fall under the framework's
  transparency / explainability themes (`MAP 3.4`, `MEASURE 2.9`).
  Spinners that misrepresent model activity are a transparency
  failure. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — not
  directly invoked. Logged as pointers for cross-module continuity.
  Overconfidence effects produced by polished UI motion (users
  trusting a model more because its indicator looks "smart") are a
  human-factor concern aligned with ATLAS risks around automation
  bias. <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Motion primitive," "easing palette," and "role-to-primitive map"
  are motion-design practitioner vocabulary. The exercise uses them
  as working tools.
- Specific durations (160ms default, 240ms modal) and translate
  distance (4px) are opinionated defaults consistent with the
  `exercise-01` identity brief ("deliberate"). Other brands will land
  on different values; the rubric scores the shape of the system.
- The *Harbor* scenario is a hypothetical fixture continuous with
  `mod-103` and the earlier `mod-106` exercises.
