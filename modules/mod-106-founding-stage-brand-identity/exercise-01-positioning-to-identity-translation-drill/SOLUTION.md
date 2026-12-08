# exercise-01: Positioning-to-Identity Translation Drill — Reference Solution

> Module: `mod-106-founding-stage-brand-identity`
> Exercise: Translate a plain-language positioning statement into the smallest
> defensible set of identity ingredients a founding designer can build from this
> week.

> Source policy note: this is a **design exercise**. The worked example uses a
> hypothetical AI product called *Harbor* (continuous with the mod-103 worked
> example) and all quotes, cohort sizes, and claims about Harbor's team are
> labelled as fixture. Governance / accessibility language is tied to the
> official sources in [References](#6-references).

---

## 1. Solution overview

A founding-stage brand does not start with a logo, colour palette, or tagline. It
starts with **positioning** — the sentence the team uses to answer "what is this
for, for whom, and why instead of the alternatives." Positioning is a *product*
artifact; identity is a *design* artifact. The translation between them is the
first, highest-leverage move a founding designer makes on brand.

The deliverable for this drill is a four-part **identity translation brief** that
turns one positioning statement into:

1. **Voice attributes** — 3 adjectives the product sounds like, each with an
   "acts like" and a "does not act like" clause so the attribute is falsifiable.
2. **Visual tone words** — 3 adjectives the product *looks* like (separate
   vocabulary from voice; "friendly" is not a shape).
3. **A central metaphor** — one grounding image the identity can return to when
   a decision is ambiguous.
4. **A one-page identity brief** — one page of prose that engineering, GTM, and
   a contractor could all read and make consistent choices from.

The translation is explicitly *not* a brand guidelines document. Those come
later, if the product survives. The identity brief is the smallest artifact that
lets a two-person design-plus-marketing effort make 90% of the day-to-day visual
and copy decisions in the same direction.

For AI products specifically, the brief must also pre-answer three questions
that non-AI brands can defer:

- How does the brand speak **when the model is uncertain**?
- How does the brand speak **when the model is wrong**?
- How does the brand speak **about what the model can and cannot do**?

These three answers belong in the voice section, because they are the
user-facing surface where trust is actually built or broken. They also map
directly to the "transparency" and "accountability" themes of the NIST AI Risk
Management Framework (see [References](#6-references)).

---

## 2. Implementation — Worked answer (Harbor)

### 2.1 Input: the positioning statement

Taken from the Harbor founding team's seed-deck draft (hypothetical fixture):

> *For seed-stage founders who lose two hours a day to inbox triage, Harbor is
> an AI inbox assistant that reads mail the way a trusted chief-of-staff would:
> it shows you only what needs your eyes today and quietly handles the rest.
> Unlike full-automation tools, Harbor never sends on your behalf without your
> read; unlike generic AI inboxes, Harbor is tuned to the three-mail-shapes a
> founder actually gets — investors, customers, press.*

This is a working positioning paragraph, not a one-liner. For the translation
drill a paragraph is actually more useful than a tagline, because it exposes
contrasts (*trusted chief-of-staff*, *not full-automation*) that an identity
has to represent visually and verbally.

### 2.2 Pass 1 — Voice attributes

Three adjectives, each with an "acts like" and "does not act like" clause.

| Voice attribute | Acts like | Does not act like |
|---|---|---|
| **Calm** | One sentence per idea. No exclamation marks in product copy. Confirms actions in the past tense ("Moved to digest"). Uses "I" sparingly; prefers passive-but-clear phrasing when the AI took an action. | Does not use urgency words ("Act now," "⚠️," "Alert"). Does not use robot/sci-fi vocabulary ("engaging," "processing," "initiating"). Does not stack emoji in product copy. |
| **Specific** | Names the mail, the sender, the signal it used to decide ("Flagged because Serena (Acme Capital) is marked as an investor"). Shows thresholds in plain language ("Confidence: strong / moderate / weak"). | Does not use generic reassurances ("Looks good," "You're all set") when a classification decision was made. Does not hide the "why" behind a model decision. |
| **Candid** | Says "I'm not sure" when the model is below the confidence floor. Offers the next human-readable action when uncertain. Admits mistakes in the user's language ("I misread this as Press — moving to Customer"). | Does not apologise theatrically ("So sorry!!!"). Does not blame the model ("The AI thought…"). Does not claim certainty it does not have. |

The three AI-specific questions, answered in voice:

- **When the model is uncertain** → Harbor says "Needs your eyes" and shows
  the top-2 signals it looked at. It does not say "I think this *might* be…"
  because *might* reads as a shrug; it says "Weak signal — two reasons below."
- **When the model is wrong** → Harbor says "I misread this — moved to
  Customer. If this happens again for mail from Acme Capital, tell me." The
  phrasing names the error, names the correction, and names a user-side
  repair path.
- **About what the model can and cannot do** → Harbor's onboarding, settings,
  and "About" surfaces all repeat one sentence: *"Harbor reads and sorts. It
  never sends."* This is a NIST AI RMF `MAP 1.1` affordance (establishing
  intended purpose), expressed in the brand voice.

### 2.3 Pass 2 — Visual tone words

Three adjectives on the visual side. Discipline: these must be shape, colour,
spacing, or material words — not emotional words. "Trustworthy" is a voice
word; "even-weighted" is a visual word.

| Visual tone word | Means, operationally |
|---|---|
| **Even-weighted** | Type hierarchy is quiet — a 3-step scale, no display-size headlines in the product UI. Heavy use of 1-pixel rules instead of filled bars. Icons are outlined, not filled. |
| **Quiet-contrast** | High-legibility text contrast (body ≥ 7:1 where feasible, and never below WCAG 2.1 AA 4.5:1 for body text), but low chromatic saturation elsewhere: the palette lives mostly in neutrals with one restrained signal colour used for status and confirmations. |
| **Deliberate** | Motion is short, 150–200ms, ease-out only. No bounce, no spring, no entrance flourishes on functional surfaces. Mail moves with intent; cards do not jiggle. |

These visual tone words are the connective tissue to mod-106 exercises 03
(typography), 04 (colour / contrast), and 05 (motion). Each one pre-commits a
constraint those later exercises inherit.

### 2.4 Pass 3 — Central metaphor

The founding team has to pick exactly one and defer the others. Three metaphors
Harbor considered (fixture):

1. **Harbor as a harbor** — a safe, quiet place for mail to arrive.
2. **Harbor as a chief-of-staff** — someone who has already read your mail.
3. **Harbor as a weather instrument** — something that reads conditions and
   reports back.

Chosen metaphor: **chief-of-staff**. The positioning explicitly names it, the
voice attribute *specific* is a chief-of-staff behavior, and the metaphor is
useful in UI — a chief-of-staff hands you a short list of items to read, with
one line of context each. "Harbor" the metaphor was tempting but led to
nautical visuals that fight the quiet-contrast tone word. "Weather instrument"
was discarded because it implies passive observation; the product takes an
action (triage), and the metaphor must support that.

Metaphor usage rule: the metaphor is a **decision tool**, not a **theme**. We
do not put boats, docks, briefcases, or compasses in the UI. The metaphor is
invoked when a tradeoff comes up — "Would a chief-of-staff send this
notification?" — and then it exits.

### 2.5 Pass 4 — One-page identity brief

Below is the full one-page brief the founding designer hands to the rest of
the team. It is designed to be read in three minutes.

> **Harbor — Identity Brief v0.1**
>
> *Who we are, in the smallest useful form. Supersedes any prior branding
> assumptions. This brief is the source of truth until it is replaced; do not
> make visual, copy, or motion decisions that conflict with it without first
> flagging the conflict to the founding designer.*
>
> **What we do:** Harbor is an AI inbox assistant that reads mail the way a
> trusted chief-of-staff would. It shows the founder only what needs their
> eyes today and quietly handles the rest. Harbor never sends on your behalf.
>
> **For whom:** Seed-stage founders (team size ≤ 20) who lose roughly two
> hours a day to inbox triage. This cohort is the only cohort we design for
> during the MVP phase.
>
> **Central metaphor (decision tool, not UI theme):** chief-of-staff.
>
> **Voice is:** calm, specific, candid. Harbor confirms in past tense, names
> the signal it used, and says "I'm not sure" below its confidence floor. It
> does not use urgency copy. When Harbor is wrong, it names the error and
> names the correction.
>
> **AI-specific voice rules:**
> - Uncertain → "Needs your eyes," with two signals.
> - Wrong → "I misread this — moved to \[bucket]." Name the correction path.
> - Capability → *"Harbor reads and sorts. It never sends."* Used verbatim in
>   onboarding, settings, and footer.
>
> **Visually we are:** even-weighted, quiet-contrast, deliberate. A 3-step
> type scale; one signal colour; 150–200ms ease-out motion only.
>
> **We are not:** cheerful, exclamatory, "AI-themed" (no robot mascots, no
> sparkle emoji in product copy), nautical (despite the name), or
> enterprise-neutral grey.
>
> **Open decisions, dated for review 2026-01-31:** logo scope (wordmark vs.
> wordmark + mark); primary signal colour; brand-level motion signature.
>
> **Governance notes:** Harbor's product surface makes decisions about
> user-sensitive data (inbox contents). Voice, colour, and iconography
> decisions that touch classification results must preserve explainability
> per NIST AI RMF `MAP 3.4` and `MEASURE 2.9`. Accessibility is a brand
> decision, not a QA step — contrast and motion rules in this brief are
> grounded in WCAG 2.1 / 2.2.
>
> *Signed: \[Founding Designer] / \[Founding PM] — 2026-01-05*

---

## 3. Validation steps

A reviewer can validate an identity translation brief in roughly 10 minutes
using this sequence:

1. **Positioning test.** Can you point at the input positioning statement and
   see it in the brief? If the brief could have been written from a different
   positioning paragraph, it is too generic.
2. **Voice-attribute falsifiability.** For each of the 3 voice attributes, can
   you name a sentence the product would *refuse* to say? If not, the attribute
   is decorative.
3. **Voice/visual separation.** Are voice words *behavioral* and visual tone
   words *formal* (shape / weight / contrast / motion)? If "trustworthy"
   appears under visual, reject — it is not a shape.
4. **AI-specific voice coverage.** Are the three AI-specific questions
   (uncertain / wrong / capability) each answered with a concrete phrasing
   rule? If any is handwaved, reject.
5. **Metaphor discipline.** Is there exactly one metaphor, labelled as a
   *decision tool*, not a theme? Multiple metaphors or "theme" framing signal
   a brief that will fight itself in month 3.
6. **No premature guidelines.** Does the brief avoid committing to logos,
   exact colour hex codes, or final type choices? Those are later exercises.
   If they are present, the brief is doing exercise-02 / 03 / 04 / 05's job.
7. **Dated review.** Does the brief name specific open decisions with a review
   date? If every question is "resolved," the brief is dishonest.
8. **Governance hook.** Does the brief name at least one accessibility and
   one AI-governance reference (e.g. WCAG, NIST AI RMF)? These are anchors
   the later exercises will inherit from.

A brief that passes tests 1–4 and 6 is defensible to ship to a small team.
Test 5 is the most commonly failed criterion.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass — any 0 on a
starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Voice section** names exactly 3 attributes, each with "acts like / does not act like" clauses | |
| ★2 | **AI-specific voice** answers uncertain / wrong / capability with concrete phrasing rules | |
| ★3 | **Visual tone words** are formal (shape / weight / contrast / motion), not emotional | |
| 4 | **Central metaphor** is exactly one, labelled as a decision tool rather than a UI theme | |
| 5 | **Non-goals** are explicit — what the brand is *not* | |
| ★6 | **One-page brief** is self-contained, readable in 3 minutes, and a non-designer could act on it | |
| 7 | **Open decisions** are listed with a dated review | |
| 8 | **Governance / accessibility anchor** — at least one reference to WCAG (for later contrast/motion) and one to NIST AI RMF (for later classification-decision affordances) | |
| 9 | **Positioning traceability** — every voice attribute can be traced to a phrase in the input positioning | |
| 10 | **No premature design decisions** — logo, final palette, and final typography are not committed in this brief | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 16–20 pass,
12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Writing "brand values" instead of voice attributes.** "Trust," "clarity,"
   "innovation" are not operational. Fix: make every attribute a sentence the
   product would refuse to say.
2. **Collapsing voice and visual tone.** The same words ("friendly," "smart,"
   "elegant") used for both. Fix: enforce the separation — voice is behavior,
   visual is form.
3. **Skipping the AI-specific voice rules.** The brief looks identical to a
   non-AI SaaS brief. Fix: require the three questions (uncertain / wrong /
   capability) to be answered explicitly; they are the surface where the
   product earns or loses trust.
4. **Decorative metaphor.** The brief says "we are a lighthouse" and then
   never uses the metaphor to decide anything. Fix: label the metaphor as a
   *decision tool*, and remove it if it never decides anything.
5. **Premature guideline-writing.** The brief pre-commits to a logo, a hex
   value, and a specific typeface because "we need to move." Fix: those come
   in later exercises; this brief exists to make those exercises consistent
   with each other, not to pre-empt them.
6. **No non-goals.** The brief lists what the brand is, but not what it is
   not, so the next person who touches it (a contractor, an engineer, a
   designer at a growth stage) adds something incompatible. Fix: an explicit
   "we are not" section.
7. **Brand aesthetic override of accessibility.** "The CEO likes thin grey
   text." Fix: the brief must anchor contrast and motion decisions to WCAG
   up front, so later aesthetic preferences cannot silently push below the
   accessibility floor.
8. **Pretending the brief is final.** The brief is v0.1 and should say so.
   Fix: date it, list open decisions, and schedule a review.
9. **Writing it for designers only.** If a GTM contractor cannot read the
   brief and make a consistent pricing-page headline from it, it has failed
   its job. Fix: read it aloud to a non-designer and cut what they stumble
   on.
10. **Ignoring the deferred-risk register.** Brand decisions that interact
    with model output (how a classification is presented, how an error is
    phrased) are AI-risk decisions. Fix: name the governance hook in the
    brief; the later modules (mod-109 accessibility, mod-112 program
    leadership) will inherit it.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January
  2023. Four core functions (GOVERN, MAP, MEASURE, MANAGE). Used above for
  `MAP 1.1` (intended purpose) and `MAP 3.4` / `MEASURE 2.9` (traceable,
  explainable outputs). Relevant to voice rules that surface model
  uncertainty and error. <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C Recommendation,
  2018) and 2.2 (W3C Recommendation, 2023). Used above as the pre-committed
  contrast and motion floor that later mod-106 exercises inherit.
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **OWASP Machine Learning Security Top 10** — community project cataloguing
  ML-specific security risks. Referenced here only as a pointer: brand
  decisions that invite users to paste arbitrary content into an AI product
  (e.g., a "tell Harbor about this mail" free-text field) inherit input-
  handling risk classes from ML01–ML04; those are tracked in the module-level
  risk register, not resolved here.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence
  Systems). Referenced here only as a pointer: identity decisions that
  encourage over-trust in the model (overconfident status copy, sparkle
  iconography for AI output) amplify the human-factor surface of ATLAS
  tactics such as `TA0043` (Reconnaissance) and are called out in the brief
  as "we are not" patterns. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Positioning," "voice attribute," "visual tone word," and "central
  metaphor" are founding-stage brand-strategy practitioner vocabulary. The
  exercise treats them as working tools, not as standards.
- The *Harbor* scenario, the quoted positioning paragraph, cohort sizes, and
  team composition are hypothetical fixtures continuous with the `mod-103`
  worked example. They are not claims about a real company.
