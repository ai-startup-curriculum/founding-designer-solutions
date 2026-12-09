# exercise-03: Hallucination and Citation UX — Reference Solution

## 1. Solution overview

Hallucination is the problem that confident, fluent, grammatically correct model output can be wrong — with no visible tell inside the output itself. Citation UX is the canonical mitigation: expose the *source material* the output claims to be grounded in, make the link between claim and source machine-verifiable where possible, and give the user affordances to inspect, follow, and report ungrounded claims. A founding designer does not treat citations as an "attribution feature"; citations are a trust-architecture choice that the UI either exploits well or wastes.

This solution specifies a hallucination-and-citation UX stack with three layers:

1. **Detect** — mechanisms that identify unsourced content in the model's output (span-level entity-grounding checks, retrieval-overlap checks, "no direct source" markers).
2. **Surface** — how detection is rendered to the user without destroying readability (highlight-the-unsourced treatment, inline footnote markers, hover source panels, a "trust strip" summary).
3. **Govern** — the loops that connect user correction back to the system (report-wrong-answer affordance, correction logging, calibration monitoring, system-card disclosure of known failure modes).

A worked example applies all three layers to the hypothetical **Harbor** assistant doing two tasks: (a) summarizing an email thread into the daily digest, (b) drafting a reply. Both are generative tasks where hallucination can land specific wrong facts into a surface the user will act on.

Standards ties: NIST AI RMF MEASURE 2.6 (safety), MEASURE 2.9 (explainability and interpretability), MANAGE 4.1 (post-deployment monitoring). OWASP ML Security Top 10 and MITRE ATLAS inform the risk posture — hallucination is an integrity-of-output failure and in agentic / tool-call contexts can be driven by prompt injection from untrusted source material.

Worked example scenario: **Harbor** inbox-triage product; metrics, cohort sizes, and incidents are hypothetical.

---

## 2. Worked answer or implementation

### 2.1 Three layers, nine components

| Layer | Component | Purpose |
|---|---|---|
| Detect | D1. Span-level entity grounding | Mark tokens / spans that introduce names, dates, numbers, URLs, dollar amounts not present in the retrieved source material |
| Detect | D2. Retrieval-overlap check | Score, per sentence, whether at least one retrieved source snippet overlaps the sentence above a threshold |
| Detect | D3. "No retrieval possible" flag | When the task did not retrieve any sources (pure generation), mark the entire output as unsourced by construction |
| Surface | S1. Highlight-the-unsourced treatment | Underline (not color-only) unsourced entities; hover reveals the source span or an honest "not from a source" note |
| Surface | S2. Inline footnote markers | Superscript `[1]`-style markers linking each sourced claim to its source panel entry |
| Surface | S3. Source panel | A collapsible panel listing sources with title, snippet, retrieval relevance, and a "view original" link |
| Surface | S4. Trust strip | A single-line summary at the top or bottom of the output: "3 sources used, 2 entities unsourced, 1 claim conflicts with a source." |
| Govern | G1. Report-wrong-answer affordance | One-click path that captures the specific span the user says is wrong, plus optional free-text |
| Govern | G2. Known-limits panel | A standing surface (model card / system card excerpt) listing the output types where hallucination is most frequent |

### 2.2 Layer 1 — Detect

#### D1. Span-level entity grounding

- For every output sentence, extract named entities (persons, organizations, dates, times, numbers, monetary amounts, URLs).
- For each entity, check whether a string-equivalent (or approximate-match, see below) entity appears in the retrieved source material.
- Mark entities that do not appear as **unsourced**; mark entities that appear but conflict (e.g., the source says "Tuesday 3pm," the output says "Wednesday 3pm") as **conflicting**.
- Approximate match rules: date normalization ("next Tuesday" → specific date against the thread's date header); number tolerance (`$42k` ≈ `$42,000`); case folding; honorific stripping.
- Known limit: this check catches entity-level hallucination. It does **not** catch structural hallucination (e.g., "I spoke with Jenna" when the model is drafting a reply the user has not yet sent) — those require separate treatment inside the drafting prompt, not a detector.

#### D2. Retrieval-overlap check

- For a task that retrieved N source snippets, compute sentence-level overlap (lexical and / or embedding-similarity) between each generated sentence and the top-K retrieved snippets.
- Sentences below the threshold are **unsupported** (not sourced).
- Known limit: retrieval-overlap is a crude signal — paraphrase can drive overlap low even when the claim is grounded. Use it as a *floor* ("no overlap at all means almost certainly unsourced") rather than a strong positive signal.

#### D3. "No retrieval possible" flag

- If the task is pure generation (no retrieval ran), the entire output is marked as "No sources used — written from the model's general knowledge." This is honest signaling, not a failure. It is especially important in enterprise / research contexts where users may assume all outputs are grounded.

### 2.3 Layer 2 — Surface

#### S1. Highlight-the-unsourced treatment

- Default rendering: output text is unhedged, unmarked.
- Unsourced entities are **underlined with a dotted line**. Conflicting entities are underlined with a **wavy line** (the error-spelling convention is widely recognized).
- Hovering an underlined entity opens a small popover: either the source span it should match, or an honest "No source — written by Harbor from the thread context." Conflicting entities show both the source and the output side by side.
- Screen-reader announcement: when focus enters an underlined span, "unsourced entity" (or "conflicts with source") is announced before the entity text.
- Rationale: full-sentence highlighting breaks reading flow and trains users to ignore it; entity-level highlighting is readable and targets the hallucination atom (the invented name, date, number).

#### S2. Inline footnote markers

- For sourced claims, a superscript `[1]`, `[2]`, … links to the source panel.
- The marker is placed at the end of the claim-bearing sentence, not every clause.
- Multiple sources per sentence render as `[1,3]`, not `[1][3]`.
- Clicking a marker expands the corresponding source panel entry and scrolls it into view.

#### S3. Source panel

- Collapsed by default, expands on click of a footnote marker or on an explicit "Show sources" control.
- Each source entry shows: numbered label, source title (e.g., "Thread subject"), snippet (120–250 chars) with the matched text highlighted, a retrieval-relevance score translated to vocabulary ("highly relevant / relevant / loosely relevant"), and a "View original" link.
- If the source is user-owned content (an email thread, a document the user uploaded), the "view original" link opens it in context. If the source is an external URL, the link marks it as external before navigation.
- Sources that the user cannot verify (e.g., model internal knowledge, no URL) are labeled as such.

#### S4. Trust strip

- A single line summarizing: sources used, entities unsourced, claims conflicting with sources, and (if applicable) "This answer is from the model's general knowledge — no documents used."
- Rendered at the top of the output for scanning; sticky when the output scrolls past it.
- Example: "**Trust:** 3 sources used · 2 entities unsourced · 0 conflicts"
- The trust strip is the one surface a reader can scan in under 2 seconds to decide how carefully to read.

### 2.4 Layer 3 — Govern

#### G1. Report-wrong-answer affordance

- Present on every generated output — inline (small "⚑ Report" at the end), *and* on the context menu of any text selection.
- Selecting a span and clicking Report submits: the span, the surrounding sentence, the full output, the sources used, and a free-text field for the user's correction.
- The user receives a confirmation ("Thanks — Harbor's team will see this within 24 hours. You can also mark this reply as 'do not send'"), the correction enters a review queue, and the specific correction is attached to the model's future fine-tune / eval set.
- Why one click matters: hallucination signal is scarce — users rarely report unless the reporting cost is near-zero.

#### G2. Known-limits panel

- A standing surface, linked from the help menu and from the model's system card, that names the output types most prone to hallucination for *this* product.
- For Harbor: "Reply drafts occasionally invent meeting times or numbers that were not in the thread. Digest summaries occasionally merge two threads with similar subjects. We check for both but do not catch every case — the 'Report wrong answer' control helps us improve."
- The panel is not a disclaimer — it names specific failure modes, the detection the product *does* run, the detection the product does *not* run, and the user's recourse.
- Ties: NIST AI RMF GOVERN 1.1 (documentation), MAP 4.1 (risk identification and documentation).

### 2.5 Worked example — Harbor digest summary

Input: a 14-mail thread with a customer, where the customer requested a meeting Tuesday at 3pm and asked whether a pricing page could be updated by Friday.

Output rendered with the full stack:

> **Trust:** 1 source used (this thread) · 1 entity unsourced · 0 conflicts
>
> This customer, Sam from Acme Corp [1], asked about meeting on <u>Tuesday at 3pm EST</u> [1] and a pricing update by Friday [1]. They mentioned a budget of <u>$42,000</u> this quarter.

- `Tuesday at 3pm EST` — sourced; footnote [1] points to the thread; underline because the specific *timezone* (EST) was not in the source; hovering reveals "Source: 'Tuesday 3pm' — timezone added by Harbor from your calendar default."
- `$42,000` — unsourced entity (dotted underline). Hover reveals: "No source — not present in this thread. Review before using in a reply." The trust strip reflects the one unsourced entity.
- `[1]` — footnote marker; click opens the source panel.

### 2.6 Worked example — Harbor reply draft

Input: the same thread; the user clicks "draft reply."

Draft rendered with the stack:

> **Trust:** 2 sources used (this thread + your prior replies to Sam) · 3 entities unsourced · 0 conflicts
>
> Hi Sam, Tuesday at 3pm [1] works — I'll send a calendar invite. We should be able to ship the pricing page update by <u>Thursday</u> — can we hold the review until then?

- `Tuesday at 3pm` — sourced; footnote [1] opens the thread segment.
- `Thursday` — unsourced entity (dotted underline), *and* it conflicts with "Friday" in the source. The underline switches to the wavy variant. Hover shows source: "Customer asked for Friday; your draft says Thursday."
- Trust strip reflects: "1 conflict" — this is the surface the user must resolve before sending.
- The Send control is disabled until conflicts are resolved; the user can either edit, accept the draft's text and override the conflict, or click "Regenerate."

### 2.7 Decision rationale (stakeholder-facing paragraph)

> We built a three-layer hallucination and citation UX: Detect (entity grounding, retrieval overlap, pure-generation flag), Surface (unsourced-entity underline, inline footnotes, source panel, trust strip), and Govern (one-click report, standing known-limits panel). The design lands two invariants: (1) users can tell, in under 2 seconds via the trust strip, how trustworthy a specific output is, and (2) they can inspect the evidence behind any specific claim without leaving the reading flow. The trust strip and the entity-level underline are the two surfaces we would not cut; the source panel and footnote markers are the companions that make the strip actionable. We deliberately did **not** add disclaimer banners ("AI-generated content may be inaccurate") because disclaimers are universally ignored and worse, they transfer responsibility to the user without giving them tools to verify. The detectors (D1, D2, D3) are themselves imperfect; the known-limits panel (G2) names that honestly instead of pretending the trust strip is a certificate.

### 2.8 What this UX does **not** do (scope guard)

1. Does not claim to detect all hallucination. Entity-level and retrieval-overlap detection miss structural hallucination and paraphrased hallucination.
2. Does not block the user from sending an output with conflicts (except in the specific agentic case where irreversible-send is gated by T7-equivalent in the confidence library — see exercise-02). Reading surfaces (digest) never block.
3. Does not replace a model card or system card. G2 is a user-visible excerpt of the model/system card; the authoritative card lives separately. NIST AI RMF GOVERN 1.1 and MAP 4.1.
4. Does not treat citations as advertising. If a source panel entry says "highly relevant" the user must find the match visible in the snippet — otherwise the panel is a stage prop and is more harmful than no citation.

---

## 3. Validation steps

A reviewer validates a hallucination / citation UX in ~45 minutes:

1. **Three-layer test** — Does the design have all three layers (Detect, Surface, Govern)? A design with Surface but no Detect is a decoration; a design with Detect but no Govern cannot improve over time.
2. **Entity-level vs. sentence-level test** — Is highlighting at the entity level (names, dates, numbers), not the full sentence? Sentence-level highlighting trains users to stop reading highlights.
3. **Conflict handling test** — Can the UX distinguish *unsourced* from *conflicting*? They are different failure modes; "the thread didn't mention a budget" is different from "the thread said Friday, the output says Thursday."
4. **Trust strip test** — Is there a single-line, scannable summary of sources / unsourced entities / conflicts? Readers who do not inspect anything still see this one line.
5. **Hover inspection test** — Can a user see the source behind any claim in one hover, without navigating away from the reading surface?
6. **Pure-generation honesty test** — When no retrieval ran, does the UX say so plainly? Many systems silently style pure-generation outputs the same as retrieval-grounded outputs.
7. **Report affordance test** — Is "report wrong answer" one click, span-aware, and not a general "contact support" link?
8. **Known-limits test** — Is there a standing surface naming this product's specific hallucination failure modes and the detection the product does / does not run?
9. **Not-a-disclaimer test** — Does the design avoid "AI-generated content may be inaccurate" boilerplate as its only trust surface? Disclaimers are universally ignored.
10. **Accessibility test** — Underline (dotted / wavy) is non-color; screen reader announces unsourced / conflict before the entity text.
11. **Agentic coupling test** — In the agentic case (reply send), does the design gate the irreversible action on resolved conflicts, consistent with the confidence library's T7?
12. **Standards tie-in test** — NIST AI RMF MEASURE 2.6 / 2.9 and MANAGE 4.1 referenced; OWASP ML Top 10 / MITRE ATLAS referenced when hallucination is driven by untrusted input (injected content).

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **All three layers** (Detect / Surface / Govern) present | |
| ★2 | **Entity-level** highlighting, not sentence-level | |
| ★3 | **Distinguish unsourced from conflicting** entities, each with its own treatment | |
| 4 | **Trust strip** or equivalent scannable summary present | |
| 5 | **Source inspection in one hover** / click, without leaving the reading surface | |
| ★6 | **Pure-generation** output is honestly labeled as such | |
| ★7 | **Report wrong answer** is one click, span-aware, and feeds a review queue | |
| 8 | **Known-limits panel** exists, specific to this product's failure modes | |
| 9 | **Does not rely on a disclaimer banner** as the primary trust surface | |
| 10 | **Accessibility** — non-color encoding, screen-reader announcements | |
| ★11 | **Irreversible actions gated** on conflict resolution (consistent with confidence library T7) | |
| 12 | **Standards tie-in** — NIST AI RMF MEASURE / MANAGE and OWASP / ATLAS referenced where relevant | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Hiding citations behind a toggle.** If the user has to opt into seeing sources, almost nobody will. The trust strip and footnote markers are default-on; the full source panel can be collapsed, but never the summary.
2. **Treating all claims as equal.** Not every token is a claim. Hallucination risk concentrates on entities (names, dates, numbers, dollar amounts, URLs). Highlight entities, not clauses.
3. **One underline treatment for both unsourced and conflicting.** They are different failure modes and users treat them differently. Use a distinct treatment for conflict (wavy vs. dotted; or explicit color + label).
4. **Disclaimer banner as the only trust surface.** "AI-generated content may be inaccurate" is universally ignored and transfers responsibility to the user with no verification affordance. Replace with the trust strip and inspection surfaces.
5. **"Sources" that are not inspectable.** A list of URLs with no snippet or no in-context matching highlight is theater — users cannot verify, so they stop trying.
6. **No pure-generation signaling.** When no retrieval runs, the output should say so. Styling pure-generation outputs identically to retrieval-grounded outputs is dishonest.
7. **Report-wrong-answer that opens a support ticket.** Too high friction; the signal is lost. One-click, span-aware, no form.
8. **Over-hedging the prose.** Inserting "possibly" / "I believe" / "approximately" before every claim trains users to ignore hedges. Hedging belongs in the entity-level markup, not the prose.
9. **Blocking the user from reading.** Reading surfaces (digests, summaries) never block — the user needs to see the output to decide. Blocking belongs on irreversible actions (send, book, pay), not on display.
10. **Not integrating with the confidence library.** Hallucination UX and confidence UX share the same mental model (unsupported claim ≈ low confidence on a specific span). The two libraries should share tokens and treatments; otherwise the design system fragments.
11. **No feedback loop.** User corrections that do not visibly change the system in a reasonable time train users to stop reporting. Close the loop in the known-limits panel ("last week's corrections led to X").
12. **Thinking citation UX is enough.** Citation UX reduces harm from hallucination; it does not eliminate it. Pair with model-level work (retrieval quality, prompt design, eval against factuality benchmarks) and with governance (known-limits panel, report loop).

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used above for MEASURE 2.6 (safety), MEASURE 2.9 (explainability and interpretability), MANAGE 4.1 (post-deployment monitoring and user feedback loops), GOVERN 1.1 (documentation — known-limits panel), MAP 4.1 (risk identification and documentation). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging ML-specific security risks. Referenced for the integrity-of-output risk class, and for the sub-case where hallucination is driven by injected / adversarial source material (prompt injection via retrieved documents). <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems). Referenced for the model-output-manipulation tactic class and for the relationship between untrusted retrieval sources and output-integrity failures. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Detect / Surface / Govern" as a three-layer model for hallucination UX, "trust strip," "highlight-the-unsourced," and "known-limits panel" are the exercise's working vocabulary.
- Approximate-match rules (date normalization, number tolerance, case folding) are implementation detail examples, not standards.
- The Harbor scenario, the worked outputs, and all metrics in the examples are hypothetical and labeled as such.
- Thresholds (retrieval-overlap score floors, calibration windows) are illustrative and must be set per product against real data.
