# exercise-02: Logo, Wordmark, and Symbol Scope Decision — Reference Solution

> Module: `mod-106-founding-stage-brand-identity`
> Exercise: Decide, at the founding stage, which of {wordmark, lettermark,
> combination mark, pictorial mark, abstract symbol, no logo} to actually
> invest in — and explicitly defer the rest.

> Source policy note: this is a **design exercise**. The worked example uses a
> hypothetical AI product called *Harbor* (see `mod-103` and `mod-106`
> `exercise-01`). All claims about Harbor's team, cohort size, and timelines
> are fixture and labelled as such.

---

## 1. Solution overview

A logo is not one thing. "Logo" is a bucket that contains at least six
distinct identity artifacts, each with a different cost, defensibility, and
usage surface:

| Form | What it is |
|---|---|
| **Wordmark** | The brand name typeset distinctively (Google, FedEx, Spotify in word form). |
| **Lettermark** | A monogram or initial(s) (HP, IBM, GE). |
| **Combination mark** | Wordmark + symbol locked together (Adidas word + trefoil). |
| **Pictorial mark** | A literal, recognisable image (Apple apple, Twitter bird historically). |
| **Abstract symbol** | A non-literal shape (Nike swoosh, Chase octagon). |
| **"No logo" / text-only** | The brand name set in the product typeface with no customization — a deferral, used often by very early teams. |

A founding-stage team shipping an MVP cannot afford to commission all six.
Picking the wrong subset burns three scarce things at once: *design hours*,
*founding-designer attention*, and *re-work risk* if the identity is redone
at Series A.

The deliverable is a **logo scope decision** with four parts:

1. A **decision matrix** scoring each form against founding-stage needs
   (cost, defensibility, flexibility across surfaces, time-to-first-use,
   re-work risk).
2. A **chosen scope** — which 1–2 forms the team will invest in now.
3. A **deferral register** — which forms are explicitly deferred, with the
   trigger that would re-open the question.
4. A **usage contract** — where each committed mark may and may not appear.

The decision is dated and signed. It is revisited at the next funding
milestone or on a brand-abuse incident, not on an executive whim.

---

## 2. Implementation — Worked answer (Harbor's logo scope decision)

### 2.1 Input constraints (Harbor, fixture)

- **Team**: 1 founding designer at 0.5 FTE on brand (the other 0.5 is on
  product); no in-house illustrator.
- **Budget**: no external agency budget this quarter; up to 20 hours of
  a type-literate contractor if needed.
- **Surfaces where a mark will appear in the next 90 days**: web marketing
  site, product nav bar, favicon, app-store screenshots (if any), signup
  email, invoice PDF, pitch-deck cover. Seven surfaces, several of which
  are tiny (16×16 favicon).
- **Non-goals this quarter**: merch, event booth, mobile app icon-pack,
  physical print.
- **Risk profile**: brand is *not* yet a legal asset (no trademark filing
  this quarter) and is unlikely to be imitated because the product is
  pre-revenue.

### 2.2 Pass 1 — Decision matrix

Scored 1 (poor fit) – 5 (strong fit) for Harbor's constraints. "Flexibility"
is small-size legibility (the 16×16 favicon is the worst-case surface);
"re-work risk" is the probability that we throw this away at Series A.

| Form | Cost to produce (5 = cheap) | Time-to-first-use (5 = fast) | Defensibility now (5 = high) | Flexibility across surfaces (5 = flexible) | Re-work risk (5 = low) | Total |
|---|---|---|---|---|---|---|
| Wordmark (name set in a distinctive typeface) | 5 | 5 | 2 | 4 | 4 | **20** |
| Lettermark ("H" or "Hb" monogram) | 4 | 4 | 3 | 5 (scales to favicon) | 3 | **19** |
| Combination mark (wordmark + mark) | 2 | 2 | 3 | 3 | 2 (both halves may change) | **12** |
| Pictorial mark (literal image, e.g., a harbor) | 1 | 1 | 2 | 3 | 1 (likely redone) | **8** |
| Abstract symbol | 1 | 1 | 2 | 4 | 2 | **10** |
| No logo / text-only | 5 | 5 | 1 | 2 (poor favicon story) | 4 | **17** |

Interpretation:

- **Wordmark wins on total.** It is cheap, fast, and durable *because* the
  brand name is what everyone types, says, and shares. A good wordmark is
  the single artifact that most changes how the product shows up.
- **Lettermark is second**, and it earns its slot purely on the 16×16
  favicon and app-icon story — a 7-letter wordmark cannot be read at 16px.
- **Combination mark, pictorial mark, abstract symbol lose on time and
  re-work risk.** Each is a strong artifact at Series A/B, but each
  requires an identity that has been *lived in* for 6–18 months. Producing
  one now is premature.
- **No-logo** scores reasonably but loses the favicon/app-icon surface,
  which is a daily-visible brand mark, so it is unacceptable even at the
  founding stage.

### 2.3 Pass 2 — Chosen scope

**Invest this quarter in two artifacts:**

1. A **wordmark**: the brand name set in a carefully-chosen typeface, with
   kerning, baseline, and (optionally) one custom letter treatment (e.g.,
   the terminal of the "r" subtly nautical to carry a trace of the
   metaphor without invoking it literally). Delivered in SVG + PNG at 4
   sizes, light and dark variants. Produced in week 1.
2. A **lettermark**: a single-letter mark derived from the wordmark's "H,"
   designed to survive 16×16. This is the favicon, the app icon, and the
   avatar tile in email clients. Produced in week 2.

**Explicit choice not to invest in:**

- Combination mark (the wordmark and lettermark are designed to coexist
  but are never locked together as a single asset in month 3).
- Pictorial mark.
- Abstract symbol.
- Mascot / illustration character.

### 2.4 Pass 3 — Deferral register

Each deferred form has a re-entry trigger. These are not "never" — they are
"not now, with a documented condition."

| Deferred form | Re-entry trigger | Owner of the re-entry decision |
|---|---|---|
| Combination mark (locked wordmark + symbol) | Series A funding announced OR we start producing event signage / merch at volume | Founding designer + CEO |
| Pictorial mark | Only if positioning changes such that a physical referent becomes central (unlikely for an inbox assistant) | Founding designer + CEO |
| Abstract symbol | Growth-stage rebrand window; attempted in-house only with contractor support | Head of Design (future hire) |
| Mascot / illustration | Only if GTM evidence shows a mascot drives a measurable top-of-funnel step; otherwise never | Founding PM + founding designer |

### 2.5 Pass 4 — Usage contract

Where each mark may and may not appear, for the next 90 days.

**Wordmark**:

- MAY appear on marketing-site header, email signatures, pitch-deck cover,
  invoice PDF header, press kit, documentation footer.
- MUST appear at or above the minimum size specified in the wordmark's
  `README.md` asset (initial minimum: 96px wide on screen, 24mm wide in
  print; smaller uses require the lettermark).
- MUST NOT be stretched, re-coloured outside the two approved colour
  tokens, placed over photographs without a protective field, or
  reconstructed in another typeface.

**Lettermark**:

- MAY appear as favicon, app icon, email avatar, in-product nav collapsed
  state, loading splash.
- MUST appear at or above 16×16 and not be used as a standalone logo on
  marketing surfaces where the wordmark would fit.
- MUST NOT be animated beyond the motion primitives committed in
  `exercise-05` (no spin, no bounce).

**Nothing else**:

- No invented mark, symbol, or illustration may be used as a "logo
  equivalent" without going through the deferral-register re-entry trigger.
- Contractors producing marketing assets are given the two SVGs and the
  usage contract; they do not generate new marks.

### 2.6 Decision rationale (one paragraph, for stakeholders)

> We are investing this quarter in a wordmark and a lettermark, and we are
> explicitly not producing a symbol, pictorial mark, or combination mark.
> The brand name is what customers will type, say, and share for the next
> twelve months; a well-set wordmark captures 80% of the identity value
> for 20% of the cost. The lettermark exists only because the 16×16
> favicon and app-icon surfaces require it. Symbols and pictorial marks
> are deferred — not because they are unimportant at scale, but because
> they are the artifacts most often redone at Series A, and the founding
> team has no way to validate them this quarter. Re-entry triggers are
> documented in the deferral register; this decision is reviewed at the
> Series A milestone or on a brand-abuse incident.

---

## 3. Validation steps

A reviewer can validate a logo scope decision in 10–15 minutes using the
following sequence:

1. **Surface inventory test.** Is there an explicit list of the places a
   mark will appear in the next 90 days? If not, the scope is guessing.
2. **Smallest-surface test.** Does the scope answer "what shows up at
   16×16"? If "favicon" is not addressed, the scope is incomplete.
3. **Matrix presence.** Is there a scoring matrix across at least five
   forms — or is the decision already pre-committed to "we need a cool
   logo"? If the matrix is skipped, the decision is unexamined.
4. **Dimension honesty.** Are *re-work risk* and *time-to-first-use*
   actually scored? These are the two dimensions founding teams most often
   omit, because scoring them reveals how expensive pictorial/abstract
   marks really are.
5. **Deferral discipline.** Does every deferred form have a *re-entry
   trigger* and a *named decision owner*? "We'll do it later" is not a
   deferral.
6. **Usage contract test.** For each committed mark, is there a *may use*
   list, a *must use rules* list, and a *must not* list? Without these, the
   mark will drift within two weeks.
7. **No premature combination-marking.** If the team committed to
   producing a combination mark in month 3 without evidence of volume
   usage (merch, signage, partnership co-branding), reject. Combination
   marks are the most common premature artifact.
8. **Cross-exercise coherence.** Do the wordmark and lettermark decisions
   anchor to the identity brief from `exercise-01` (voice attributes,
   visual tone words, central metaphor)? If the mark violates the
   quiet-contrast / even-weighted tone words, the mark will fight the rest
   of the system.

A decision that passes 1, 2, 4, 5, and 6 is defensible. Test 3 (matrix
presence) is the most commonly skipped step because teams arrive with a
pre-formed preference.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Surface inventory** names every place a mark will appear in the next 90 days | |
| ★2 | **Smallest-surface** (favicon / app icon) is explicitly addressed | |
| 3 | **Decision matrix** scores at least 5 of the 6 logo forms across cost, time, defensibility, flexibility, re-work risk | |
| ★4 | **Chosen scope** is 1–2 forms, not "all of them" | |
| ★5 | **Deferral register** names each deferred form, its re-entry trigger, and the decision owner | |
| 6 | **Usage contract** — for each committed mark, there are may-use / must / must-not lines | |
| 7 | **Traceability to `exercise-01` identity brief** — the mark does not fight the voice/tone words | |
| 8 | **Decision dated and scheduled for review** at a named milestone | |
| 9 | **Stakeholder rationale** — one paragraph a non-designer founder could read and defend | |
| 10 | **No premature combination/mascot/illustration commitments** without volume-use evidence | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 16–20 pass,
12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Starting with "we need a logo" instead of "we need the following
   surfaces to carry the brand."** The surface list disciplines the scope;
   without it, the team over-invests in artifacts nothing will use.
2. **Pictorial marks in month 3.** A literal image (a boat, a sparkle, a
   fox) is the most redone artifact at Series A. Fix: defer unless the
   positioning *requires* a physical referent to be legible.
3. **Combination marks locked prematurely.** The wordmark and the symbol
   both change in the first year; locking them produces a frozen pair that
   constrains both. Fix: design wordmark and lettermark so they *can*
   coexist, but do not ship a locked combination asset.
4. **Mascot creep.** A friendly animal "to warm up the brand." Fix: require
   a GTM experiment showing a mascot drove a funnel step before investing;
   otherwise defer.
5. **Favicon as an afterthought.** The team designs a tall wordmark and
   then scrambles for a favicon at launch. Fix: design the lettermark in
   the same week as the wordmark.
6. **No usage contract.** The mark exists but every engineer places it
   differently, uses a JPG screenshot, or re-colours it. Fix: write the
   usage contract on the day the mark ships.
7. **Scope creep by trademark theater.** The team files a trademark on an
   invented symbol they do not use. Fix: trademark follows the mark that
   is actually used in commerce — do not invent assets to file.
8. **Ignoring accessibility of the mark itself.** The wordmark is set at
   2.5:1 contrast on a photo background. Fix: enforce the WCAG 2.1 / 2.2
   non-text contrast floor (`1.4.11`, 3:1 minimum for meaningful graphical
   objects) in the usage contract.
9. **Treating "no logo" as laziness.** A text-only wordmark set in the
   product typeface is a legitimate stage-appropriate choice; "not having
   a symbol yet" is not a design failure.
10. **Letting founders overrule the decision mid-quarter.** A CEO says
    "but we need a cool icon for the deck tomorrow." Fix: the deferral
    register has a re-entry trigger; the deck is not one. Produce a
    temporary deck asset labelled "placeholder" and move on.

---

## 6. References

### Official standards and frameworks

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 (W3C
  Recommendation, 2018) and 2.2 (W3C Recommendation, 2023). Used here for
  `1.4.11 Non-text Contrast` — a graphical mark that communicates
  information (a logo acting as a link, for instance) must meet the 3:1
  contrast minimum against adjacent colours. <https://www.w3.org/TR/WCAG21/>
  and <https://www.w3.org/TR/WCAG22/>

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. The logo scope decision is not itself an AI-risk decision,
  but it is referenced in the identity brief from `exercise-01` and
  therefore inherits the governance framing: identity artifacts that imply
  model capability (e.g., a "sparkle" icon used as a status marker) must
  not misrepresent model behavior per the transparency themes of the
  framework. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — not
  directly invoked by a logo scope decision. They re-enter when the mark
  is used in security-relevant surfaces (e.g., signing emails on behalf of
  users, branding in-product security dialogs). Logged here as pointers
  for cross-module continuity. <https://owasp.org/www-project-machine-learning-security-top-10/>
  and <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- The six-category taxonomy of logo forms (wordmark / lettermark /
  combination / pictorial / abstract / no-logo) is standard brand-practice
  vocabulary. The exercise uses it as a working tool.
- The decision-matrix dimensions (cost, time, defensibility, flexibility,
  re-work risk) are a practitioner shortlist. Teams with different
  constraints (e.g., consumer products that must stand out in an app
  store) may add dimensions.
- The *Harbor* scenario, team composition, and budget numbers are
  hypothetical fixtures continuous with `mod-103` and `mod-106`
  `exercise-01`. They are not claims about a real company.
