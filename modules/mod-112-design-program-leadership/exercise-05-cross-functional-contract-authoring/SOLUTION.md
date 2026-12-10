# exercise-05: Cross-Functional Contract Authoring — Reference Solution

> Module: mod-112-design-program-leadership
> Exercise: Author the three one-page cross-functional contracts a founding designer owns — Design-Product, Design-Engineering, Design-Growth — each with scope, hand-off, decision rights, and escalation.

> Source policy note: this is a **design exercise**. Named people (Avery, Priya, Marcus, Dani, Rafi) and the in-action / failure scenarios are HYPOTHETICAL FIXTURE. The contract shape is anchored to the sources in References.

## 1. Solution overview

At nine people, the contracts are the only thing between "we figured it out" — a verbal arrangement that lives in two heads and rots the moment one of those heads is on holiday, is in a hiring loop, or leaves — and durable, legible cross-functional work. A contract in this sense is not a legal document. It is a one-page agreement the two parties have both read, have both signed by name and date, and can both point to when a judgement call is contested. The job of the contract is not to eliminate ambiguous judgement — that is not achievable in a 120-customer, pre-product-market-fit AI startup. The job is to narrow the space of ambiguous judgement so that the remaining ambiguity is small, legible, and resolvable without a leadership re-negotiation each time.

When a contract fails in practice — when a copy change goes in without the right sign-off, when an engineer swaps a brand colour mid-build, when a growth experiment ships before design review it — the failure is itself a signal. The signal is not that contracts do not work; the signal is that the contract as currently written did not anticipate the case. The response is to amend the contract on a named cadence, record the amendment as a diff, and re-sign. This is the practitioner-level analogue to what NIST AI RMF GOVERN 2.1 asks for at an organisational scale: roles, responsibilities, and lines of accountability are documented, maintained, and reviewed.

The three contracts the founding designer owns at Harbor's stage:

1. **Design-Product** — Avery and Priya. Priya acts as PM because Harbor has no dedicated PM at 9 people.
2. **Design-Engineering** — Avery and Marcus (CTO), with a named engineer-of-record per surface.
3. **Design-Growth** — Avery and Dani (head of growth).

Deliverables for this exercise:

- A shared 9-field contract template used for every contract.
- Three fully-written contracts filled against the template.
- One labelled in-action example per contract (how the contract held).
- One labelled failure scenario per contract (how the contract broke and was amended).
- A dated review cadence and a set of review triggers that force earlier review.
- A storage and amendment protocol (`/contracts/` folder, markdown, PR-reviewed amendments).

---

## 2. Implementation — Worked answer

### 2.1 Pass 1 — The shared contract template

Every contract uses the same 9 fields in the same order. The uniformity matters: a reader opening any contract knows exactly where to look for escalation, for out-of-scope, for the review cadence. Divergent templates become excuses to omit the hard fields.

```markdown
# Contract: <Design-Function-X>

## 1. Purpose
One sentence on why this contract exists. Not a mission statement.

## 2. Parties and surrogates
- Party A: <name>, <role>. Surrogate when out: <name>.
- Party B: <name>, <role>. Surrogate when out: <name>.

## 3. In-scope
- Party A owns:
  - <bullet>
  - <bullet>
- Party B owns:
  - <bullet>
  - <bullet>

## 4. Out-of-scope
- Party A does NOT own:
  - <bullet>
- Party B does NOT own:
  - <bullet>

## 5. Hand-off artifact(s) and definition-of-done
- Artifact: <doc, Figma frame, Linear ticket, etc.>
- DoD: <what makes the artifact ready to pass>

## 6. Decision rights
Plain-language table. One row per decision type.

| Decision type | Who decides | Who is consulted | Who is informed |
|---|---|---|---|
| ... | ... | ... | ... |

(Practitioner note: "who decides / consulted / informed" is a plain-English rendering of the RACI pattern. RACI is working vocabulary, not a standard.)

## 7. Escalation
- When the contract fails: named person AND named time-box.
- Paper trail: a Linear ticket titled "contract: <name> dispute YYYY-MM-DD".

## 8. Review cadence and triggers
- Cadence: <dated, e.g. "first Tuesday of each quarter">.
- Triggers that force earlier review: <bullets>.

## 9. Sign-off
- Party A: <name>, <date>.
- Party B: <name>, <date>.
- Amendment history: linked PRs below.
```

Two deliberate choices in the template:

- **Field 4 (Out-of-scope) is not optional.** Negative space is where ambiguity festers. A contract that only lists in-scope is a contract that permits silent land-grabs.
- **Field 7 (Escalation) requires both a named person AND a named time-box.** "Escalate to Marcus" with no time-box means every dispute drifts for a week.

---

### 2.2 Pass 2 — Contract 1: Design-Product (Avery-Priya)

> # Contract: Design-Product
>
> ## 1. Purpose
> Harbor has no dedicated PM at 9 people. Priya (CEO) acts as PM for product-strategy calls. This contract names what that means day-to-day and, equally, what it does not mean.
>
> ## 2. Parties and surrogates
> - Party A: Priya, CEO acting as PM. Surrogate when out: Marcus (CTO).
> - Party B: Avery, founding designer. Surrogate when out: no surrogate; design decisions pause until Avery returns, unless Priya and the engineer-of-record jointly flag a ship-blocker in which case Marcus decides.
>
> ## 3. In-scope
> - Priya owns:
>   - Problem statement authoring (the one-page "problem brief" before any design begins).
>   - Rough prioritisation across the quarter's problems.
>   - Stakeholder sign-off for externally-visible launches: pricing, marketing site changes, Team plan, any launch that changes paying customers' bill.
>   - The "is this the right problem to be solving now" call.
> - Avery owns:
>   - Problem framing refined with research, continuous with mod-102 exercise pattern.
>   - Solution design end-to-end (IA, interaction, visual, copy within brand voice).
>   - Trade-off defence when two design directions compete.
>   - The decision-is-done call for design-only decisions: component choices, micro-copy within brand voice, visual-hierarchy calls.
>
> ## 4. Out-of-scope
> - Priya does NOT own:
>   - Micromanaging solution-level decisions (component choice, micro-copy, layout).
>   - Approving Figma frames at the pixel level.
>   - Overriding a design decision within the brand-voice envelope established in mod-106 exercise-01.
> - Avery does NOT own:
>   - Unilaterally defining the product roadmap.
>   - Deciding which problems the company will or will not fund in a quarter.
>   - Externally-visible pricing or billing changes without Priya sign-off.
>
> ## 5. Hand-off artifacts and definition-of-done
> - Pre-design hand-off: Priya writes a one-page "problem brief" (problem, affected users, success signal, out-of-scope, deadline). Avery does not open Figma until the brief exists.
> - Post-ship hand-off: Avery writes a one-paragraph "shipping summary" linked to the Linear ticket.
> - DoD for the problem brief: Avery can restate the problem back to Priya and they agree on the one-sentence framing.
>
> ## 6. Decision rights
>
> | Decision type | Who decides | Who is consulted | Who is informed |
> |---|---|---|---|
> | Problem framing | Priya | Avery | Marcus, Dani |
> | Prioritisation across quarter | Priya | Avery, Marcus | Team |
> | Solution design (IA, interaction, visual) | Avery | Priya, engineer-of-record | Team |
> | Copy within a surface, within brand voice | Avery | Priya | — |
> | Launch of externally-visible change (pricing, Team plan, billing) | Priya | Avery, Marcus | Dani, Rafi |
> | Launch of internal-only or incremental change | Avery | engineer-of-record | Priya |
>
> ## 7. Escalation
> - Escalation person: Marcus.
> - Time-box: 48 hours from the point where Avery and Priya disagree in writing.
> - Paper trail: a Linear ticket titled `contract: Design-Product dispute YYYY-MM-DD` with both parties' positions linked.
>
> ## 8. Review cadence and triggers
> - Cadence: first Tuesday of each quarter, 30-minute block, Priya and Avery.
> - Triggers that force earlier review:
>   - Any new PM hire (contract may be rewritten or retired).
>   - Any launch that produced a dispute post-hoc.
>   - Any 48-hour unresolved disagreement that reached Marcus.
>
> ## 9. Sign-off
> - Priya, 2026-Q1.
> - Avery, 2026-Q1.
> - Amendment history: see git log on `/contracts/design-product.md`.

**In-action example (HYPOTHETICAL FIXTURE):** the pricing-page launch from mod-110 exercise-01. Priya wrote the problem brief ("we need Team-plan pricing live by end of Q and a free tier that does not cannibalise our Starter tier"). Avery owned solution design — tier structure, comparison table, recommended-tier signal, model-scope disclosure block. Priya reviewed and signed off on the final tier structure before engineer hand-off. The contract held without incident: each side stayed in their lane, and the hand-off artifact (the problem brief) meant Avery did not design against a moving target.

**Failure scenario (HYPOTHETICAL FIXTURE):** the Friday before ship, Priya sent a Slack message asking Avery to change the recommended-tier label from "Most chosen" to "Most popular." Avery invoked the contract: copy within a surface, within brand voice, is a solution decision (Avery accountable, Priya consulted). Priya's view: this is a launch call because it affects how customers perceive the tiering. Written disagreement at 15:00 Friday; escalated to Marcus by 15:00 Monday (inside the 48-hour box). Marcus re-anchored on the contract — "Most chosen" is a solution-level copy decision. The label stayed "Most chosen." The contract review-triggered an amendment the following quarter clarifying that **copy within a surface, including labels, is a solution decision unless the copy changes the commercial offer itself** (e.g., changing "Team plan" to "Business plan" would be a launch decision). The amendment was a PR, reviewed and approved by both parties.

---

### 2.3 Pass 3 — Contract 2: Design-Engineering (Avery-Marcus, plus engineer-of-record per surface)

> # Contract: Design-Engineering
>
> ## 1. Purpose
> Define what counts as a design hand-off ready to build, who owns pixel-accuracy at ship, how design-change requests after hand-off are handled, and who owns accessibility sign-off.
>
> ## 2. Parties and surrogates
> - Party A: Avery, founding designer. Surrogate when out: no surrogate.
> - Party B: Marcus, CTO. Surrogate when out: the engineer-of-record for the surface in question acts for Marcus on a specific ticket only.
> - Per-surface rider: for each ship, a named engineer-of-record signs the hand-off alongside Marcus. The engineer-of-record is bound by this contract for their surface.
>
> ## 3. In-scope
> - Avery owns:
>   - The Figma frames at the agreed fidelity.
>   - The spec note (tokens, components, states, empty, error, loading).
>   - The accessibility note, continuous with exercise-04 §2.4 (WCAG 2.1 AA criteria for the surface).
>   - The model-scope reference where any UI copy describes what Harbor does, continuous with mod-110 exercise-01 §2.5.
> - Engineer-of-record owns:
>   - Implementation.
>   - Telemetry wiring per the Linear ticket.
>   - QA for the accessibility criteria named in the hand-off.
>   - Pixel-accuracy matching to the stated tolerance.
>   - Flagging technical constraints that would force a design change — before build, not after.
>
> ## 4. Out-of-scope
> - Avery does NOT own:
>   - Filing bug reports for implementation details that the engineer has flagged as scope-deferred in the Linear ticket.
>   - Specifying implementation technology (library choice, state management, framework).
> - Engineer-of-record does NOT own:
>   - Redesigning the solution during build without a new Linear ticket.
>   - Swapping tokens, colours, or type without a new Linear ticket.
>   - Deciding accessibility criteria are "good enough" if the live build does not meet the criteria stated in the hand-off.
>
> ## 5. Hand-off artifacts and definition-of-done
> - Artifact: Figma frame with `Ship-ready` tag + Linear ticket containing (a) link to frame, (b) spec note, (c) accessibility note. Continuous with exercise-04 §2.4.
> - DoD: the engineer has read the ticket, has confirmed in a comment they can build it, and has named the accessibility criteria they will verify in a live build.
>
> ## 6. Decision rights
>
> | Decision type | Who decides | Who is consulted | Who is informed |
> |---|---|---|---|
> | Visual match tolerance | Engineer-of-record | Avery | Marcus |
> | Accessibility criteria floor for the surface | Avery | Engineer-of-record | Marcus |
> | Micro-variance within tokens (e.g., 1-2px padding drift within a token) | Engineer-of-record | — | Avery |
> | Scope change mid-build (anything that alters the Figma frame) | Priya (as PM), via new Linear ticket | Avery, engineer-of-record | Marcus |
> | Library or framework choice | Marcus | Engineer-of-record, Avery (if it changes a design constraint) | — |
> | Trade-off: accept technical constraint vs rework design | Marcus | Avery, engineer-of-record | Priya |
>
> ## 7. Escalation
> - Escalation person: Marcus.
> - Time-box: 24 hours from the point of disagreement (tighter than Design-Product because build is time-sensitive).
> - Paper trail: a Linear ticket titled `contract: Design-Engineering dispute YYYY-MM-DD`.
> - Any contract-triggered decision is re-reviewed in the next weekly design review (exercise-03) for durability check.
>
> ## 8. Review cadence and triggers
> - Cadence: first Tuesday of each quarter, 30-minute block, Avery and Marcus.
> - Triggers that force earlier review:
>   - Any ship where accessibility criteria named in the hand-off failed in live build.
>   - Any build-time design change that went in without a new Linear ticket.
>   - Any time Avery files > 3 implementation bugs on a single ship (signal the hand-off was not DoD-ready).
>
> ## 9. Sign-off
> - Avery, 2026-Q1.
> - Marcus, 2026-Q1.
> - Amendment history: see git log on `/contracts/design-engineering.md`.

**In-action example (HYPOTHETICAL FIXTURE):** the activation funnel from mod-110 exercise-02. Avery handed off with a specific WCAG 2.1.1 keyboard focus path through the modal sequence. The engineer-of-record flagged a technical constraint before build: the CSS modal library in use did not expose a focus-trap API. Under the contract, "trade-off: accept technical constraint vs rework design" is Marcus's call, with Avery and engineer-of-record consulted. They met, considered three options (patch the library, swap libraries, redesign without a modal), and jointly decided to swap libraries. Marcus signed the trade-off in the Linear ticket; the hand-off was re-tagged `Ship-ready` and shipped. Zero accessibility violations in the live build. The contract held precisely because the engineer flagged the constraint before build, not after.

**Failure scenario (HYPOTHETICAL FIXTURE):** during the pricing-page build, an engineer noticed that the CTA colour (the Harbor brand-signal token from mod-106) failed a contrast check against the surrounding gradient at one breakpoint. Rather than open a new Linear ticket, the engineer swapped the CTA to system-blue for that breakpoint. Avery caught it at ship-review. The contract named the violation: "Swapping tokens, colours, or type without a new Linear ticket" is explicitly out-of-scope for engineer-of-record. They logged the incident as a `contract: Design-Engineering dispute` Linear ticket. The resolution: re-shipped with the correct Harbor brand-signal colour and a different accessibility fix (darken the gradient at that breakpoint, which preserved the brand signal and met contrast). The contract was amended the following quarter to add a specific protocol: "if an accessibility issue is discovered at build time, open a Linear ticket of type `build-time-a11y-finding`; Avery responds within 24 hours with a design-side fix; the engineer does not silently swap tokens."

---

### 2.4 Pass 4 — Contract 3: Design-Growth (Avery-Dani)

> # Contract: Design-Growth
>
> ## 1. Purpose
> Define who owns the marketing site, how growth experiments are proposed and approved, how dark-pattern risk is prevented, and who owns content voice.
>
> ## 2. Parties and surrogates
> - Party A: Avery, founding designer. Surrogate when out: no surrogate; marketing-copy changes pause.
> - Party B: Dani, head of growth. Surrogate when out: Priya (CEO).
>
> ## 3. In-scope
> - Avery owns:
>   - Visual and interaction design for marketing site (continuous with mod-111).
>   - Content voice and tone (continuous with mod-106 exercise-01).
>   - Model-scope accuracy in any marketing copy (continuous with mod-110 exercise-01 §2.5).
>   - Final design review on every growth experiment before launch.
> - Dani owns:
>   - Experiment proposals (hypothesis, variant, metric, kill-switch).
>   - Traffic allocation across experiments.
>   - Campaign calendar.
>   - Attribution analysis.
>   - Lifecycle email sequences at the orchestration level (which emails, when, to whom). Copy inside each email is co-authored with Avery for voice.
>
> ## 4. Out-of-scope
> - Avery does NOT own:
>   - Traffic buys, channel mix, bid strategy.
>   - Deciding which growth experiments are worth running.
>   - Attribution model choice.
> - Dani does NOT own:
>   - Changing marketing-site copy without an Avery review for (a) voice and (b) model-scope accuracy.
>   - Launching an experiment that failed the dark-pattern sweep in §6.
>   - Lifecycle-email copy without Avery voice review.
>
> ## 5. Hand-off artifacts and definition-of-done
> - Artifact per experiment: a one-page experiment brief (hypothesis, variant description, success metric, kill-switch, expected ship date, dark-pattern sweep). Dani writes the brief; Avery reviews.
> - DoD: Avery signs the brief in writing (Linear comment) before Dani wires the experiment.
>
> ## 6. Decision rights
>
> | Decision type | Who decides | Who is consulted | Who is informed |
> |---|---|---|---|
> | Experiment hypothesis | Dani | Avery | Priya |
> | Variant copy — voice | Avery | Dani | — |
> | Variant copy — growth claim (metric, offer) | Dani | Avery | Priya |
> | Model-scope accuracy in any marketing surface | Avery | Dani | Priya |
> | Dark-pattern sweep per launch | Both (consensus required); Avery holds veto | — | Priya |
> | Traffic allocation | Dani | — | — |
> | Kill-switch — pull a live experiment | Either party can pull unilaterally | — | Priya |
>
> ## 7. Escalation
> - Escalation person: Priya.
> - Time-box: 48 hours.
> - Paper trail: a Linear ticket titled `contract: Design-Growth dispute YYYY-MM-DD`.
>
> ## 8. Review cadence and triggers
> - Cadence: first Tuesday of each quarter, 30-minute block, Avery and Dani.
> - Triggers that force earlier review:
>   - Any experiment that triggered a user-support complaint about model scope.
>   - Any experiment that triggered a "feels pressured" complaint (dark-pattern signal).
>   - Any marketing-site copy that Rafi flags in his weekly support summary as generating "Harbor does X?" confusion.
>
> ## 9. Sign-off
> - Avery, 2026-Q1.
> - Dani, 2026-Q1.
> - Amendment history: see git log on `/contracts/design-growth.md`.

**Dark-pattern discipline (non-negotiable section inside the Design-Growth contract):**

Every growth experiment must be swept against the enumerated patterns from the FTC "Bringing Dark Patterns to Light" staff report (September 2022). The sweep is a checkbox section in the experiment brief:

- [ ] Confirmshaming (shaming the user who declines) — absent?
- [ ] Pre-selection (opt-outs disguised as opt-ins) — absent?
- [ ] Hidden information (material terms buried or obscured) — absent?
- [ ] Nagging (repeated prompts after user declines) — absent?
- [ ] Comparison manipulation (framing comparisons to mislead) — absent?
- [ ] Disguised ads (promotional content presented as organic) — absent?

If any box cannot be checked, the experiment requires an **explicit, named justification** in the brief, and Avery holds a veto. The FTC report is the shared reference: https://www.ftc.gov/reports/bringing-dark-patterns-light.

**In-action example (HYPOTHETICAL FIXTURE):** Dani proposed a lifecycle email campaign targeting trial users at day 7, 10, and 13 with "You still have X days left in your trial." Avery reviewed the brief and flagged the sequence against the Nagging pattern — three emails inside a 14-day trial window reads as a repeated prompt after the user has effectively "declined by inaction." Dani agreed to cap the sequence to one email at day 10, and the brief was re-signed with that change named explicitly. The contract held: the dark-pattern sweep caught a pattern that would have otherwise shipped under the frame of "lifecycle best practice."

**Failure scenario (HYPOTHETICAL FIXTURE):** Dani launched an A/B test on the marketing-site hero copy with a variant reading "Harbor replies to your mail for you." Avery did not catch it in review because the variant was slotted into an existing hero-copy experiment that had been pre-approved, and Dani treated the swap as "within the approved experiment envelope." The copy went live. Two days later, Rafi's weekly support summary flagged two prospect emails: "Can I turn off the auto-reply?" and "Does Harbor need my OAuth to send mail?" Both prospects had misread the variant as a claim that Harbor sends mail — directly against the model-scope block from mod-110 exercise-01 §2.5.

The contract named the violation: model-scope accuracy in any marketing surface is Avery-accountable, not Dani-accountable. The variant was pulled within an hour of Rafi's summary. The contract was amended the following week (not waiting for the quarterly review — the review trigger "any experiment that triggered a user-support complaint about model scope" forced an immediate amendment). The amendment: **any variant that touches a verb describing what Harbor does to the user's mail (classify, digest, summarise, reply, send, read, delete) requires a fresh Avery sign-off, independent of the parent experiment's approval envelope.** The mod-110 exercise-01 §2.5 model-scope block became the mandatory reference for every such variant.

---

### 2.5 Pass 5 — Signing, storing, and amending contracts

Where contracts live: a single repo folder `/contracts/` with one markdown file per contract:

```
/contracts/
  design-product.md
  design-engineering.md
  design-growth.md
  README.md
```

Three deliberate choices:

- **Markdown in git, not Notion or Google Docs.** The diff of an amendment is the audit trail. A Notion page can be silently edited; a git commit cannot. When Marcus or Priya asks "when did we change the rule on build-time colour swaps?", the answer is a git log entry, not a memory.
- **Signing is name + date in the file.** A contract between two people signed by no one is a contract neither one has committed to. The signature does not need to be cryptographic; it needs to be named and dated.
- **Amendments are PRs.** Both parties approve the PR. The PR description names the trigger (which review cadence, which failure scenario) and links the Linear ticket if the amendment was failure-driven. This also means the review cadence is observable from outside: anyone on the team can see the last time each contract was touched.

The team README links to each contract. New hires (continuous with exercise-01) read all three contracts in their first week; the first design review they attend (continuous with exercise-03) is framed around which contracts govern which decisions.

### 2.6 Pass 6 — Governance hook

The three contracts tie to two external anchors.

**NIST AI Risk Management Framework (AI RMF 1.0).** GOVERN 2.1 asks that roles, responsibilities, and lines of accountability related to AI risk are documented and clearly communicated. The decision-rights tables in each contract are the practitioner-scale analogue. GOVERN 1.4 asks that AI risk management is integrated and documented across teams; the review cadence and the triggers that force earlier review are what make integration observable rather than aspirational. The contracts are not themselves an AI risk management programme — Harbor is too small for that — but they are the hooks a future programme attaches to.

**U.S. FTC "Bringing Dark Patterns to Light" (September 2022).** The Design-Growth contract defends a floor: no growth experiment ships without a sweep against the enumerated patterns. The FTC report is not a standard the company is legally bound by for every ship, but it is a published, authoritative enumeration of the patterns regulators are watching for. Using it as the sweep list means the contract is anchored to language that is legible to regulators, to prospective customers' legal teams (increasingly relevant as Harbor moves into Team plan), and to any designer joining the team who needs to understand the shape of the constraint.

---

## 3. Validation steps

1. Does each of the three contracts contain all 9 template fields, filled in and not left blank?
2. Is the "Out-of-scope" field (field 4) filled explicitly for BOTH parties in each contract, not just one side?
3. Is the escalation path (field 7) named with BOTH a specific person AND a specific time-box (in hours or days)?
4. Is the review cadence (field 8) given with a specific dated cadence (e.g., "first Tuesday of each quarter"), not "as needed" or "quarterly-ish"?
5. Does each contract list at least two review triggers that force earlier review?
6. Is the Design-Growth contract explicitly tied to the FTC dark-pattern enumerated list, with the sweep included as a checkbox section?
7. Is the Design-Engineering contract explicitly tied to the hand-off artifact defined in exercise-04 §2.4?
8. Does each contract have a written in-action example labelled HYPOTHETICAL FIXTURE?
9. Does each contract have a written failure scenario labelled HYPOTHETICAL FIXTURE, with the resolution and amendment described?
10. Does each contract have sign-off names and dates in field 9?
11. Is the storage protocol specified (git `/contracts/` folder, markdown, PR-reviewed amendments)?
12. Does the References section cite NIST AI RMF (GOVERN 2.1 and GOVERN 1.4) and the FTC dark-pattern report with URLs?

---

## 4. Rubric or review checklist

Each criterion scored 0 (absent), 1 (partial), 2 (complete). Must-pass criteria starred. Pass: all starred at 2, aggregate ≥ 18/24.

| # | Criterion | Score |
|---|---|---|
| 1\* | All three contracts present and follow the shared 9-field template | /2 |
| 2\* | Out-of-scope filled for both parties in all three contracts | /2 |
| 3\* | Escalation names a person AND a time-box in all three contracts | /2 |
| 4 | Review cadence is dated (not "as needed") in all three contracts | /2 |
| 5 | Review triggers list at least two signals per contract | /2 |
| 6\* | Design-Growth contract cites the FTC dark-pattern list and includes a sweep checklist | /2 |
| 7 | Design-Engineering contract is continuous with exercise-04 §2.4 hand-off DoD | /2 |
| 8 | Each contract has a labelled in-action example | /2 |
| 9 | Each contract has a labelled failure scenario WITH the resulting amendment | /2 |
| 10 | Storage protocol (git `/contracts/` folder, markdown, PR amendments) specified | /2 |
| 11 | NIST AI RMF GOVERN 2.1 and GOVERN 1.4 cited with URL | /2 |
| 12 | Model-scope non-negotiable from mod-110 exercise-01 §2.5 appears in Design-Growth decision-rights | /2 |

Scoring rule: starred criteria must each score 2; aggregate must be ≥ 18/24; any starred criterion below 2 is a hard fail regardless of total.

---

## 5. Common mistakes

1. Contract with only in-scope filled; out-of-scope left implicit — this is where ambiguity festers and where silent land-grabs happen at 9 people.
2. Escalation path reads "talk it out" or "we'll figure it out" with no named escalation person and no time-box, so every disagreement drifts.
3. Review cadence written as "as needed" or "when something breaks" — in practice this means "never" because nobody's weekly priority is auditing a contract.
4. Decision rights list every stakeholder as "consulted" on every row — no single accountable name per decision, which collapses into the pre-contract state.
5. Design-Growth contract omits the dark-pattern sweep entirely or treats it as a soft recommendation rather than a sign-off gate with an explicit veto holder.
6. Contract stored in a Notion or Google Doc — amendments lose their diff history and the audit trail evaporates; a team member edits a clause three months later with no record.
7. Contract written between two people but signed by no one — the artifact exists without the commitment that gives it force.
8. No in-action example — the contract is theory the team has never actually tested against a real ship.
9. No failure scenario documented — the contract gets written once and never gets corrected when the first real failure case hits; the organisation learns the hard way that the contract was under-specified.
10. Designer writes all three contracts alone and presents them for signature rather than co-authoring with the counterparty — the contract becomes a designer-imposed artifact rather than a shared agreement, and will not be invoked by the other side when it matters.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. GOVERN 2.1 (roles, responsibilities, and lines of accountability related to AI risk are documented and clearly communicated) and GOVERN 1.4 (the AI risk management process is integrated and documented across teams) anchor the explicit decision-rights tables and the dated review cadence used in every contract above. https://www.nist.gov/itl/ai-risk-management-framework
- **U.S. Federal Trade Commission, "Bringing Dark Patterns to Light"**, Staff Report, September 2022. The enumerated patterns (Confirmshaming, Pre-selection, Hidden information, Nagging, Comparison manipulation, Disguised ads) are the floor the Design-Growth contract defends against via the per-experiment sweep and Avery's named veto. https://www.ftc.gov/reports/bringing-dark-patterns-light

### Local exercise context (practitioner, not official standard)

- Harbor fixture: 18-month-old AI inbox assistant, ~120 paying customers, ~$4M seed, team of 9. Priya (CEO acting as PM), Marcus (CTO), four engineers, Avery (founding designer), Dani (head of growth), Rafi (CS contractor 0.5 FTE). All named people and all in-action / failure scenarios in this document are HYPOTHETICAL FIXTURE.
- "RACI" (Responsible, Accountable, Consulted, Informed) is working practitioner vocabulary, not a published standard. The contract decision-rights tables use plain-language headings ("who decides / consulted / informed") for readability while borrowing the pattern.
- Cross-references:
  - exercise-01 (hiring changes who is on the contract — a new PM retires or rewrites the Design-Product contract).
  - exercise-03 (the weekly design review is where contract-triggered decisions re-converge for durability check).
  - exercise-04 §2.4 (the hand-off artifact the Design-Engineering contract is built on top of).
  - mod-101 (operating cadence — the quarterly review slot sits inside the team's existing cadence, not as a new meeting).
  - mod-106 exercise-01 (brand voice — the envelope inside which Avery's copy decisions are design-accountable rather than launch-accountable).
  - mod-110 exercise-01 §2.5 (the model-scope non-negotiable — the clause that moved from "Avery remembers" to "Design-Growth contract Avery-accountable" as a direct result of the failure scenario in §2.4).
  - mod-111 (marketing site — the surface the Design-Growth contract governs).
