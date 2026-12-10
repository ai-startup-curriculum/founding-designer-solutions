# exercise-02: Docs and Quickstart Information Architecture — Reference Solution

> Module: `mod-111-marketing-site-and-content-design`
> Exercise: Design the smallest defensible information architecture (IA)
> for a founding-stage product's docs site, including a quickstart that
> gets a new user to first value in ≤ 10 minutes without reading the
> rest of the docs first.

> Source policy note: this is a **design exercise**. The worked example
> uses the hypothetical *Harbor* product (continuous with `mod-103`,
> `mod-106`, and `exercise-01`). All page counts, time estimates, and
> pilot-user quotes are fixture — illustrative, not measured. The IA
> framework that the exercise anchors on (Diataxis) is a practitioner
> framework, documented and cited accordingly in
> [References](#6-references); it is not a formal standard.

---

## 1. Solution overview

A founding-stage docs site has two jobs and must be optimised for them
*in order*:

1. **Get a new user from zero to first value.** If the quickstart does
   not land, nothing else in the docs matters — the reader is gone.
2. **Let an existing user find the one answer they need without
   reading anything else.** Scanability beats narrative.

Everything else — long-form concept pages, admin guides, release
notes, API reference — is important but secondary. If the quickstart
is wrong or the search behavior is bad, the long-form content will
not be reached.

The deliverable has four parts:

1. **A top-level IA** — the four content "shapes" (Tutorial, How-to,
   Reference, Explanation) borrowed from the Diataxis framework, and
   the specific sections for each shape in this product.
2. **A quickstart page** — the single page a new user should be sent
   to; ≤ 10 minutes to first value; copy-paste-runnable; AI-specific
   honesty checks baked in.
3. **A navigation model** — primary nav, secondary nav, in-page TOC,
   search, and the one-screen "landing" of the docs site.
4. **Doc-specific accessibility and honesty constraints** — the floor
   the docs inherit from WCAG 2.1 / 2.2 (same as `exercise-01`) and
   the AI-honesty rules that apply specifically to code examples and
   capability pages.

The IA framework used here is **Diataxis** (Procida), a practitioner
framework that separates docs into four shapes based on *what the
reader needs right now*:

- **Tutorial** — learning-oriented; the reader is following along.
  (Quickstart lives here.)
- **How-to guide** — task-oriented; the reader has a goal.
- **Reference** — information-oriented; the reader looks something up.
- **Explanation** — understanding-oriented; the reader wants background.

Diataxis is cited in [References](#6-references) as a practitioner
framework, not a standard. The exercise does not require learners to
adopt Diataxis specifically, but any IA they do adopt must separate
*learning*, *doing*, *looking-up*, and *understanding* paths; mixing
them is the most common docs-IA failure.

---

## 2. Implementation — Worked answer (Harbor)

### 2.1 Pass 1 — Top-level IA

The top-level nav of `docs.harbor.example` has exactly five entries at
founding stage. More than five entries forces a visitor to scan a
menu before they can act; five is the upper bound of pre-attentive
chunking for most readers.

```
Docs
├── Quickstart         (Tutorial)         ← one page, ≤ 10 min
├── Guides             (How-to)           ← task recipes
├── Reference          (Reference)        ← API + settings
├── Concepts           (Explanation)      ← how Harbor decides
└── Changelog          (links to mod-111 exercise-03 output)
```

Non-top-level, but reachable from the docs footer:

- *Security* (how we handle inbox data; data residency; soc-2 status
  with real dates, not "coming soon")
- *Privacy* (what Harbor stores, for how long, and how to delete it)
- *Status* (external status page, not a docs page)
- *Support* (email + response SLA)

Decisions:

- **Quickstart is a top-level nav item, not a child of Guides.** It
  is the first contact for ~70% of new users (fixture number — replace
  with instrumented data) and must be one click from any docs page.
- **Reference and Concepts are separated.** Mixing API reference with
  "what Harbor is" explanation produces pages that are too long to
  skim for a lookup and too shallow for a reader who wants a mental
  model. Diataxis `Reference` and `Explanation` are different shapes.
- **Changelog is in docs, not marketing.** A founder-targeted product
  publishes release notes where people read them (docs), not where
  people arrive from Google (marketing). See `exercise-03` for the
  changelog system itself.
- **No "Community" nav item at founding stage.** Communities are
  real work and a minimum viable one takes staffing. Linking to a
  Slack / Discord that no founder is in is worse than not linking
  at all.

### 2.2 Pass 2 — The quickstart page

This is the single highest-leverage page on the entire docs site. It
is also the only page that must be rewritten every time the install
flow changes. Target length: one scroll on a laptop; absolute
ceiling of 600 words of prose.

Structure of `docs.harbor.example/quickstart`:

```
# Quickstart — read your first triaged inbox in 10 minutes

> You will connect Harbor to a Gmail account, let it learn from
> your last week of mail, and see your first triaged view. Harbor
> never sends mail on your behalf, and you can disconnect at any
> time from Settings → Integrations.

## 1. Connect Gmail (≈ 2 minutes)
   - "Connect Google Workspace" button on app.harbor.example.
   - Authorize read-only and metadata scopes. Screenshot of the
     Google consent screen with the three scopes named.
   - Note: Harbor requests `gmail.readonly` and `gmail.metadata`
     only. It does not request `gmail.send`. See Reference → Scopes.

## 2. Let Harbor learn (≈ 5 minutes)
   - Harbor reads the last 7 days of mail (metadata and body),
     groups senders by cluster, and asks you to confirm three
     categories: investors, customers, press.
   - Interactive: the page shows the three confirmation prompts
     the user will see in-product.
   - What Harbor is doing in this step, in one sentence:
     *"Harbor is looking at who you replied to this week and
     grouping their mail."*

## 3. Read your first triage (≈ 3 minutes)
   - Open the inbox view.
   - The top-of-list is "Needs your eyes" — the only section you
     are expected to act on.
   - Below it, three collapsed sections: "Handled," "Low
     priority," "Marketing / lists."
   - Each flagged mail has a one-line "why" under it. Click the
     why to see the two signals Harbor used.

## What to do if something looks wrong
   - If Harbor flagged a mail you don't care about, click
     "Not for me" — Harbor will show you why it flagged it and
     ask what to change.
   - If Harbor hid a mail you cared about, click "Show me more
     like this" on any mail from that sender.
   - Harbor says "I'm not sure" when it is below its confidence
     floor. Those mails always appear in "Needs your eyes."

## Next steps
   - Guides → *Train Harbor on your investor list*
   - Concepts → *How Harbor decides*
   - Reference → *Scopes and permissions*
```

Load-bearing constraints on this page:

- **Copy-paste first.** Every command, URL, or button name is the
  exact string the user will see in the product. No paraphrase.
- **One happy path.** Branching ("if you use Outlook, see here") is
  deferred to a Guide. The quickstart is for the primary cohort
  (`mod-102` cohort research); everyone else gets a one-line
  pointer at the top.
- **Time estimates are honest.** "≈ 2 minutes," not "quick" or
  "fast." If the step actually takes 8 minutes, say so — a user
  who finishes in 2 feels competent; a user who was told 2 and
  takes 8 feels gaslit.
- **AI-honesty integration.** The page states the capability floor
  ("Harbor never sends mail on your behalf") in the opening block
  *and* in step 1. The error-recovery section ("What to do if
  something looks wrong") is not an afterthought — it is a top-
  level heading, not buried in an FAQ.
- **No capture before value.** The quickstart does not ask the
  user to sign up for a newsletter mid-flow. Value first,
  marketing never on this page.

### 2.3 Pass 3 — Navigation model

The one-screen docs landing `docs.harbor.example/`:

```
┌──────────────────────────────────────────────────────────────┐
│  Harbor Docs                            [Search …]  [Sign in] │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│   Get started                                                 │
│   ─────────────                                               │
│   [Quickstart →]   Read your first triaged inbox in 10 min    │
│                                                               │
│   Learn                                                       │
│   ─────                                                       │
│   • How Harbor decides   • What Harbor will not do            │
│   • Confidence floors    • Error recovery                     │
│                                                               │
│   Do                                                          │
│   ───                                                         │
│   • Connect Google Workspace   • Add an investor list         │
│   • Set a custom confidence floor   • Export triage decisions │
│                                                               │
│   Look up                                                     │
│   ────────                                                    │
│   • API reference    • Scopes & permissions    • Settings     │
│                                                               │
│   Also: Changelog · Security · Privacy · Status · Support     │
└──────────────────────────────────────────────────────────────┘
```

Navigation decisions:

- **Verb-first grouping.** *Get started*, *Learn*, *Do*, *Look up*
  — the sections are named by what the reader wants to do, not by
  content type. Diataxis shapes map underneath; most readers will
  not know or care about the taxonomy.
- **Search is a top-right fixed element.** Founder-targeted products
  skew toward search-first reading behaviors (fixture — verify in
  docs instrumentation). The search must be real search (not just
  TOC filter) and must return results across all four content
  shapes.
- **Secondary nav is per-section.** On a Guide page, the left-rail
  lists sibling Guides. On a Reference page, the left-rail lists
  sibling Reference entries. The nav does not show the whole
  docs tree on every page.
- **In-page TOC is right-rail on desktop, collapsed on mobile.**
  Jumps to section headings. Reference pages have a dense TOC;
  Tutorial pages do not need one.
- **Breadcrumb at the top of every non-landing page.** Pattern:
  `Docs / Guides / Train Harbor on your investor list`. The
  breadcrumb tokens are links.
- **No sidebar carousel ads, no newsletter-capture mid-page.** Docs
  pages are a trust surface; interrupting a reading flow is a
  conversion-obsessed anti-pattern.

### 2.4 Pass 4 — Accessibility and honesty constraints for docs

Docs inherit everything from `exercise-01 §2.4` and add:

- **Code-sample contrast.** Code blocks must meet WCAG 1.4.3
  against their background in both light and dark mode; syntax-
  highlight tokens (keyword, string, comment) must each pass 4.5:1
  for body text. A common failure: the `comment` token at 2.8:1
  against the code-block background because it was styled "low
  contrast on purpose."
- **Code-sample identification.** Code blocks are wrapped in
  `<pre><code>` with a `language` class (e.g., `language-bash`,
  `language-http`) so that assistive tech and syntax-highlighters
  can identify the language.
- **Copy button is reachable by keyboard.** The "Copy" button next
  to each code block has `aria-label="Copy code"` and is Tab-
  reachable. The success state ("Copied") is announced to screen
  readers via `aria-live="polite"`.
- **Headings are a tree, not a style.** Exactly one `<h1>` per
  page (the page title); sections are `<h2>`; sub-sections are
  `<h3>`. No skipped levels. This is WCAG 1.3.1 (info and
  relationships).
- **Honesty inheritance.** Every page that describes model behavior
  must carry the capability-floor sentence or a link to the
  Concepts → *How Harbor decides* page where it is defined. Pages
  that show accuracy or confidence numbers must name the
  measurement window and dataset (NIST AI RMF `MEASURE 2.3`; same
  rule as `exercise-01 §2.3`).
- **Deprecation honesty.** Reference pages for deprecated
  endpoints or settings carry a banner naming the deprecation date,
  the removal date, and the replacement. Silent removal breaks
  user trust as badly as an overclaimed capability.

---

## 3. Validation steps

A reviewer can validate a docs IA and quickstart in ~30 minutes using
this sequence:

1. **Five-click rule.** Pick ten common tasks ("connect Gmail,"
   "set a custom confidence floor," "see all API scopes," "find
   out what the 'Needs your eyes' section means"). Each task
   should reach its answer in ≤ 5 clicks from `docs.harbor.example/`.
   More than 5 clicks on any common task is an IA failure.
2. **New-user quickstart run.** Hand the quickstart to someone who
   has never used the product. Can they reach first value in ≤ 10
   minutes? If not, which step blocked them, and is that step
   fixable in the docs or is it a product fix?
3. **Diataxis-shape check.** Pick three pages and classify each
   as Tutorial / How-to / Reference / Explanation. If any page is
   two or more at once (e.g., a tutorial that pivots into
   reference mid-page), it will serve neither reader well — split
   it.
4. **Search check.** Search for ten terms that exist in the
   product UI ("needs your eyes," "confidence floor,"
   "investor list"). Are there results? Are they relevant? Is
   the first result the Reference entry, not a blog post?
5. **Capability-floor consistency.** The capability-floor sentence
   ("*Harbor reads and sorts. It never sends.*") appears on the
   Concepts page where it is defined, at the top of Quickstart, in
   every Guide that touches sending behavior, and in the footer
   of every docs page. All four surfaces; divergence is a bug.
6. **Code-sample runnability.** Every code sample in every Guide
   and Reference page must either (a) be copy-paste runnable
   against the current API or (b) be labelled "pseudocode." Mixed
   samples that *look* runnable but are not are the single most
   common source of lost trust in docs.
7. **Accessibility pass.** Run axe-core / Lighthouse accessibility
   scans on quickstart, one Guide, one Reference, one Concepts
   page. Severity ≥ "serious" findings are fix-before-ship.
8. **Deprecation banner check.** Grep for any Reference page that
   describes a deprecated capability without a deprecation banner.
   Each such page is a trust liability.
9. **No-nav test.** Load the docs on a phone in airplane mode (or
   with the nav collapsed). Can a reader still get from the
   current page back to the Quickstart in two interactions? If
   not, mobile nav is broken.
10. **Non-goals check.** Are there pages that exist "just in case"
    — empty admin guides, aspirational pages for features not yet
    shipped, roadmap pages? Delete them. An empty page is worse
    than a missing page.

The IA passes 1–6 and 9 before ship. Test 2 is the one most frequently
misleading — if the person running the quickstart is on the team,
their time-to-first-value is not a signal; run it on someone outside
the team.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass — a 0
on a starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Top-level nav** has ≤ 5 entries; Quickstart is one of them | |
| ★2 | **Quickstart** gets a new user to first value in ≤ 10 minutes and names the capability floor explicitly | |
| 3 | **IA separates** learning, doing, looking-up, and understanding paths (Diataxis-shaped or justified alternative) | |
| ★4 | **Search** is present, real (not TOC filter), and returns cross-shape results | |
| 5 | **Verb-first grouping** on the docs landing (*Get started / Learn / Do / Look up* or equivalent) | |
| ★6 | **Capability-floor sentence** present on Concepts page, top of Quickstart, every Guide that touches sending behavior, and the docs footer | |
| 7 | **Code samples** are copy-paste runnable, syntax-highlighted with contrast-safe tokens, and have accessible copy buttons | |
| 8 | **Headings are a tree** (one `<h1>`, no skipped levels) on every page | |
| ★9 | **Accessibility floor** — contrast, focus, keyboard, reduced-motion all meet WCAG 2.1 / 2.2 across quickstart, one Guide, one Reference, one Concepts page | |
| 10 | **Deprecation banners** present on every deprecated Reference entry, with removal date and replacement named | |
| 11 | **Breadcrumbs** on every non-landing page; each crumb is a link | |
| 12 | **Non-goals** — no empty or aspirational pages; "community" and other staffed-resource sections omitted until they have an owner | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise: 20–24
pass, 14–19 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Quickstart that is secretly a tour.** The page lists every
   feature instead of getting the user to one specific win. Fix: cut
   the quickstart to one happy path and link out to Guides for the
   rest.
2. **Mixing content shapes on one page.** A page that opens as a
   tutorial, drifts into reference, and closes with a philosophical
   aside. Fix: split into three pages; link between them.
3. **Nav bloat.** 12 top-level items, each with sub-menus. Fix: 5
   top-level items, verb-first; everything else reaches by search
   or in-page nav.
4. **No search.** The docs rely on the reader clicking through the
   tree. Fix: ship a real search (Algolia DocSearch, native search,
   anything that indexes across shapes) at launch, not v2.
5. **Pseudocode that looks runnable.** A code block that uses the
   current syntax but with made-up endpoint names or fake tokens.
   Fix: either make every code block runnable, or label pseudocode
   explicitly and visually (different border, "pseudocode" badge).
6. **Capability-floor drift.** The Concepts page says "never
   sends," but a Guide shows a code sample that posts to
   `/v1/mail/send`. Fix: either correct the capability floor
   everywhere or correct the Guide. Divergence between docs and
   marketing is a launch-killer for AI products.
7. **Time estimates that aren't.** "Quick," "a few minutes,"
   "soon." Fix: minutes with ≈, grounded in a test run.
8. **No error-recovery section in the Quickstart.** The happy path
   is documented; the unhappy path is "if this doesn't work, email
   us." Fix: give the Quickstart a top-level "What to do if
   something looks wrong" section before "Next steps."
9. **Deprecated endpoint with no banner.** The reference entry
   still exists, is still indexed, and someone finds it in six
   months via Google. Fix: deprecation banner with dates; remove
   from in-site search index.
10. **Newsletter capture on a docs page.** A reader trying to get
    unstuck is confronted with a modal asking for their email.
    Fix: never on docs pages; newsletter capture is a marketing-
    site decision, not a docs-site decision.
11. **Headings used as styles.** `<h3>` chosen because it "looks
    right," not because it is a sub-sub-section. Fix: headings are
    document structure; use CSS for style.
12. **Mobile nav that hides Quickstart.** On a phone, the user
    cannot find the Quickstart without expanding a drawer two
    levels deep. Fix: Quickstart is a visible top-level link on
    mobile, not buried.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1,
  January 2023. Used above for `MAP 1.1` (intended purpose),
  `MEASURE 2.3` (performance claims are grounded in a named dataset
  and window), and `MEASURE 2.6` (users are informed of system
  limits). Relevant to any accuracy or confidence claim in docs.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 and 2.2.
  Specific success criteria referenced: `1.3.1` (info and
  relationships / headings as a tree), `1.4.3` (contrast minimum),
  `1.4.11` (non-text contrast), and the full suite inherited from
  `exercise-01`. <https://www.w3.org/TR/WCAG21/> and
  <https://www.w3.org/TR/WCAG22/>

- **OWASP Machine Learning Security Top 10** — community project
  cataloguing ML-specific security risks. Referenced for the
  Security / Privacy / Scopes documentation obligations that
  support `ML02` (data poisoning) and `ML04` (membership
  inference) exposure, which the docs' "What Harbor stores" and
  "Scopes" pages must describe accurately.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS**. Referenced for the deprecation-banner practice:
  docs that advertise capabilities that have been removed invite
  reconnaissance (`TA0043`) against the stated surface. Keep docs
  honest about what the model actually exposes.
  <https://atlas.mitre.org/>

### Practitioner frameworks (not official standards)

- **Diataxis** (Daniele Procida). A practitioner framework that
  separates docs into four needs-based shapes: Tutorial, How-to,
  Reference, Explanation. Used above as the IA skeleton. Treat as
  a working tool; the exercise does not require Diataxis
  specifically but does require any IA to separate these four
  reader needs. <https://diataxis.fr/>

### Local exercise context (practitioner, not official standard)

- The *Harbor* scenario, cohort sizes, quickstart time estimates,
  and pilot-user numbers are hypothetical fixtures continuous with
  the `mod-103` and `mod-106` worked examples. They are not
  claims about a real company. Illustrative time estimates must be
  replaced with measurements before shipping.
