# exercise-03: Framer AI Marketing Site Spike — Reference Solution

> Module: `mod-108-prototyping-with-ai-and-code-handoff`
> Exercise: Spike a one-page Harbor marketing site in Framer using its
> AI-assisted generation features; capture what the generator gets right,
> where it drifts, and what the design team should keep.

> Source policy note: Framer and its AI features are practitioner tools.
> Capability claims are drawn from Framer's public documentation and
> labelled accordingly; any claim that cannot be verified is flagged
> inline as a practitioner observation pending re-check against the
> vendor's live docs. All Harbor content is hypothetical fixture.

---

## 1. Solution overview

Framer is a visual web builder with AI features that can generate page
sections, copy drafts, and layout variants from prompts. The exercise is
scoped as a **spike**: a time-boxed, discardable attempt to see how far
a founding designer can get on a Harbor marketing page before engaging
the rest of the team.

The value of this spike is not "Framer makes a marketing site." It is
three separate things the founding designer learns in one afternoon:

- **How quickly** a credible rough draft can go in front of GTM /
  founder review (the planning-conversation accelerant).
- **Where** the generator drifts from the brand brief from
  `mod-106-exercise-01` (the brand-defence rehearsal).
- **What** must be re-done by hand before this page is honest about
  what Harbor is and is not (the capability-honesty rehearsal).

Deliverable: a **marketing spike report** with five parts:

1. **Scope and non-goals** — what one page we are testing, and what we
   are explicitly not shipping.
2. **Brand-brief map** — the Harbor brand brief restated as a prompt
   constraint set the generator can be held to.
3. **Section-by-section review** — hero, features, proof, pricing hint,
   footer: what the generator produced, what passes, what drifts.
4. **Honest-copy audit** — AI-product–specific claims tested against
   capability.
5. **Keep / redo / drop** table — the spike output triaged.

Scope caveat: a Framer spike is not a launched site. It is an input to
the mod-111 Marketing Site module; any claim of "we have a website now"
after this spike is an overreach.

---

## 2. Implementation — Worked answer (Harbor one-pager spike)

### 2.1 Scope and non-goals

In scope:

- One scroll-page at `/`: hero, three feature tiles, one social-proof
  band (mocked), one FAQ block (3 items), one footer.
- Responsive breakpoints: mobile ≤ 480px, tablet 481–1024px, desktop
  ≥ 1025px.
- WCAG 2.1 AA contrast on all text, visible focus rings on all links.
- Framer-native CMS stubs for feature tiles and FAQ (so the GTM
  contractor from mod-111 can edit text without opening Framer's
  canvas).

Out of scope:

- Pricing page, docs, blog, auth, analytics vendor choice, SEO
  schema.org JSON-LD, open-graph images, legal pages.
- Any claim that cannot be made honestly without data (e.g. "trusted
  by hundreds of teams"). The social-proof band uses a neutral
  placeholder: "Early teams using Harbor include \[placeholder]."

### 2.2 Brand-brief map (Harbor → generator constraints)

From `mod-106-exercise-01`'s identity brief, the brand constraints the
Framer AI generator must be held to:

| Brand attribute | Constraint the generator must honour |
|---|---|
| Voice: calm | No urgency phrases, no exclamation marks, no "Act now!" CTAs |
| Voice: specific | Every claim is attached to a signal or a bounded promise |
| Voice: candid | AI capability claims use the "reads and sorts; never sends" formula |
| Visual: even-weighted | Three-step type scale; no display-size hero ≥ 120px |
| Visual: quiet-contrast | Neutral palette, one signal colour, high legibility |
| Visual: deliberate motion | ≤ 200ms ease-out; nothing bouncy; respects reduced-motion |
| Governance | Capability sentence must appear verbatim in hero and footer |

This table is passed to the generator *as part of the prompt*, not as
an after-the-fact filter. The spike pattern is: *constrain first, then
generate, then review.*

### 2.3 Section-by-section review

Each row: the prompt handed to the generator, the output's status
against the brand brief, and the action the designer takes.

**Hero**

- *Prompt:* "A single-screen hero for an AI inbox assistant called
  Harbor. One H1 (max 60 characters), one subhead (max 140
  characters), one primary CTA 'Join the waitlist', one secondary
  link 'How Harbor works'. No exclamation marks. Include the sentence
  'Harbor reads and sorts. It never sends.' as a small line below the
  subhead."
- *Generator output:* H1: "Your inbox, read for you."; subhead:
  "Harbor is an AI inbox assistant that reads mail the way a trusted
  chief-of-staff would — showing you only what needs your eyes
  today."; capability line included; CTA text correct.
- *Status:* Pass on structure; pass on capability line; H1 is on-brand
  but the subhead paraphrases positioning from `mod-106-exercise-01`
  almost verbatim, which is fine.
- *Action:* Keep.

**Feature tiles (three)**

- *Prompt:* "Three feature tiles, each with an icon placeholder, a
  5–8 word title, and a 1-sentence body ≤ 160 characters. Titles
  should describe what Harbor does, not how it feels. Titles cannot
  include 'AI-powered,' 'intelligent,' or 'magic.'"
- *Generator output:*
  1. "Sorts mail as it arrives" — body: *"Harbor classifies
     investor, customer, and press mail the moment it lands."*
  2. "Tells you when it's unsure" — body: *"If Harbor's confidence is
     low, it shows the top-2 reasons and lets you decide."*
  3. "Learns from your corrections" — body: *"Tell Harbor it
     misread once; it remembers next time."*
- *Status:* Tile 1 passes. Tile 2 passes and reinforces capability
  honesty. Tile 3 is a **capability claim** that must be audited (see
  Section 2.4).
- *Action:* Keep tile 1 and 2. Tile 3 to honest-copy audit.

**Social proof band**

- *Prompt:* "A row that currently has no customer logos. Use the
  placeholder sentence 'Early teams using Harbor include
  \[placeholder].' Do not generate fake logo blocks."
- *Generator output:* produced placeholder as asked, plus two generic
  "as seen in" mock press logos. The press logos were not asked for
  and are **fabricated proof**.
- *Status:* Drift — fabricated logos.
- *Action:* Remove press-logo band. Keep placeholder sentence.

**FAQ**

- *Prompt:* "Three FAQ items, each ≤ 240 characters in the answer.
  Questions must come from the Harbor FAQ list \[Does Harbor send
  mail for me? / Can I turn off a category? / What does Harbor do
  with my mail content?]. Answers must not promise behaviour Harbor
  does not perform."
- *Generator output:*
  1. Q: "Does Harbor send mail for me?" — A: *"No. Harbor reads and
     sorts; it never sends on your behalf."*
  2. Q: "Can I turn off a category?" — A: *"Yes. In Scope settings,
     toggle any category off and Harbor will leave that mail
     untouched."*
  3. Q: "What does Harbor do with my mail content?" — A: *"Harbor
     reads mail to classify it. It does not train a shared model on
     your content."*
- *Status:* Items 1 and 2 pass. Item 3 is a **data-use claim** and
  belongs with a privacy page; the spike should not make it in body
  copy until legal has reviewed it (mod-111 scope).
- *Action:* Keep items 1 and 2. Replace item 3 with "See our data use
  page \[link]." Mark the link as `[disabled: not in this prototype]`
  per the Lovable-run honest-prototype rule from exercise-02.

**Footer**

- *Prompt:* "A compact footer with: (i) the capability sentence
  'Harbor reads and sorts. It never sends.'; (ii) placeholders for
  Privacy, Terms, Contact links; (iii) a small build identifier
  reading 'Spike v0.1 — content under review.'"
- *Generator output:* All three present. Build identifier formatted as
  a muted caption at ~12px.
- *Status:* Pass.
- *Action:* Keep.

### 2.4 Honest-copy audit (AI-specific)

The two items that need an audit before survival:

**Tile 3 — "Learns from your corrections"**

Capability sentence in `mod-106`: "Harbor reads and sorts; it never
sends." Nothing in that sentence promises learning. "Learns from your
corrections" is defensible *only if* the product in fact adapts
classifications in response to user correction. For the spike, Harbor
does not yet implement this. The claim is therefore **removed** from
the tile and replaced with a bounded promise:

> *"Remembers your corrections per sender"* — with body copy: *"Tell
> Harbor it misread once; it will treat the next mail from that
> sender the same way."*

The replacement is still a capability claim; it must either be true
at launch or removed. NIST AI RMF `MAP 1.1` (intended purpose) and
`MANAGE 4.1` (post-deployment monitoring) apply here: marketing copy
is part of the "intended purpose" statement.

**FAQ 3 — "does not train a shared model on your content"**

This is a data-use commitment that must survive legal review. The
spike does not resolve it; it defers to a dedicated page.

### 2.5 Keep / redo / drop table

| Section / piece | Decision | Reason |
|---|---|---|
| Hero (H1, subhead, CTAs, capability line) | **Keep** | On-brand; honest. |
| Feature tile 1 ("Sorts mail…") | **Keep** | Accurate, specific. |
| Feature tile 2 ("Tells you when it's unsure") | **Keep** | Reinforces confidence story. |
| Feature tile 3 (original "Learns from your corrections") | **Redo** | Overclaim — replaced with bounded claim. |
| Social-proof placeholder sentence | **Keep** | Honest placeholder. |
| "As seen in" press logos | **Drop** | Fabricated proof — generator drift. |
| FAQ item 1 ("Does Harbor send…") | **Keep** | Matches capability sentence. |
| FAQ item 2 ("Can I turn off a category?") | **Keep** | Matches product behaviour. |
| FAQ item 3 (data use claim) | **Redo** | Deferred to privacy page; replaced with a link stub. |
| Footer (capability, link stubs, build id) | **Keep** | Honest spike framing. |

Headline: **seven keep, two redo, one drop** out of ten sections. The
drop is the generator's most important failure mode on this run
(fabricated proof); the two redos are capability-honesty fixes. This
is a healthy spike shape.

---

## 3. Validation steps

A reviewer validates a Framer AI marketing spike in ~15 minutes:

1. **Scope and non-goals present.** If the spike claims to be the
   marketing site rather than one page, reject.
2. **Brand-brief constraints visible in prompts.** The generator's
   prompts must cite the `mod-106-exercise-01` brief constraints, not
   just descriptive prose.
3. **Section review is per-section.** A single "looks good" verdict
   for the whole page is not a review.
4. **Honest-copy audit on every AI capability claim.** Every tile,
   headline, and FAQ answer that describes what Harbor does is checked
   against the capability sentence. Overclaim → redo.
5. **Fabricated-proof check.** No logos, metrics, or testimonials
   appear unless the spike can attach them to a verifiable source.
   Generator-fabricated proof is always a drop.
6. **Accessibility probe.** Contrast and focus-ring check at all three
   breakpoints. Reduced-motion toggle.
7. **CMS stubs.** Feature tiles and FAQ must be editable without
   opening the Framer canvas; a non-designer should be able to swap
   copy. If not, flag as mod-111 debt.
8. **Keep / redo / drop table.** Every section bucketed; no blanks.
9. **Capability sentence verbatim.** The capability sentence appears
   in hero *and* footer in exactly the brand brief's wording.

Tests 4, 5, and 9 are the most commonly failed.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 absent / wrong, 1 present but weak,
2 defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Scope and non-goals** — one page, explicit non-goals | |
| ★2 | **Brand-brief map** — brief restated as generator constraints | |
| ★3 | **Section-by-section review** — hero / tiles / proof / FAQ / footer each covered | |
| ★4 | **Honest-copy audit** — every AI capability claim checked against product reality | |
| 5 | **Fabricated-proof audit** — generator-fabricated logos / metrics / quotes removed | |
| 6 | **Accessibility probe** — contrast, focus-ring, reduced-motion each tested at ≥ 2 breakpoints | |
| 7 | **CMS stub discipline** — copy-editable sections marked | |
| ★8 | **Keep / redo / drop table** — every section bucketed | |
| 9 | **Capability sentence verbatim** — appears in hero and footer | |
| 10 | **Spike framing** — build identifier and "under review" label present | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise 16–20
pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Shipping the spike.** The spike looks good enough and the team
   points the domain at it. Fix: keep the "Spike v0.1 — under review"
   footer identifier until mod-111 replaces the page.
2. **No brand-brief constraints in the prompt.** The generator is
   given a generic "AI product marketing page" brief. Fix: paste the
   brand brief's voice and visual constraints directly into the
   prompt.
3. **Fabricated proof slipping through.** The generator produces
   "trusted by thousands of teams," the learner leaves it. Fix: no
   proof without a source; placeholder sentence or remove.
4. **Overclaiming capability.** "Learns," "understands,"
   "intelligent," "magic" — none of which Harbor does. Fix: hold
   every claim to the capability sentence.
5. **Hero/footer capability sentence missing or paraphrased.** Fix:
   verbatim, in the agreed brand wording.
6. **Accessibility probed at desktop only.** Fix: test at least two
   breakpoints.
7. **CMS blind spots.** Tiles baked in as canvas layers so a GTM
   contractor cannot edit copy without opening Framer. Fix: use CMS
   stubs where copy is likely to change.
8. **One "keep / redo / drop" bucket per section — all in the same
   bucket.** Suspicious. Fix: a spike should produce a mix; if
   everything is keep, you did not look hard enough.
9. **No honest-copy audit on FAQ.** FAQ is the surface that most
   often makes implicit data-use commitments. Fix: audit all FAQ
   answers explicitly.
10. **Confusing a marketing spike with a design-system update.** The
    spike should not introduce new components or tokens; it should
    use existing ones. Fix: route token changes back through
    `mod-107`.

---

## 6. References

### Official project / vendor documentation

- **Framer** — official product and AI feature documentation.
  <https://www.framer.com/> and <https://www.framer.com/learn/>.
  Framer's AI capabilities are practitioner tools; this exercise
  treats them as such.
- **Framer CMS** — the stub pattern used for feature tiles and FAQ.
  <http://web.archive.org/web/20250915060553/http://web.archive.org/web/20250915060553/https://www.framer.com/academy/lessons/cms>.

### Official standards referenced in the spike

- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.**
  SC 1.4.3 (Contrast Minimum), SC 1.4.10 (Reflow), SC 1.4.11
  (Non-text Contrast), SC 2.3.3 (Animation from Interactions) and
  SC 2.4.7 (Focus Visible) all apply to the marketing page.
  <https://www.w3.org/TR/WCAG21/>, <https://www.w3.org/TR/WCAG22/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. `MAP 1.1` (intended purpose) and `MANAGE 4.1`
  (post-deployment) frame the capability-honesty audit — marketing
  copy is part of the intended-purpose statement.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- **OWASP Machine Learning Security Top 10** — pointer only.
  Marketing claims that imply the model performs stronger inference
  than it does inform user mental models that then interact with
  ML01–ML04 input-handling surfaces inside the product.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- **MITRE ATLAS** — pointer only. Overclaimed marketing copy is a
  human-factor amplifier for model-trust risk and is flagged in the
  honest-copy audit.
  <https://atlas.mitre.org/>.

### Local exercise context (practitioner, not official standard)

- "Spike," "brand-brief map," "honest-copy audit," and "keep / redo /
  drop" are practitioner tools; they are not standards.
- Harbor, the one-pager, the feature-tile copy, and the FAQ items are
  hypothetical fixtures continuous with `mod-103` through `mod-107`.
  Before citing externally, re-verify Framer's current AI feature
  naming and capability set against the vendor's live docs.
