# exercise-04: Design Ops Minimum Viable Workflow — Reference Solution

> Module: mod-112-design-program-leadership
> Exercise: Define the minimum viable design-ops workflow a sole founding designer can maintain — file hygiene, intake, prioritisation, hand-off, tool choice — without a dedicated ops role.

> Source policy note: this is a **design exercise**. Tool choices are grounded in the working vocabulary of the tools named; any specific feature claim should be verified at adoption time. Fixture elements are labelled.

## 1. Solution overview

"Minimum viable" at this stage is a specific standard, not a vibe. It means the design-ops surface must survive one person — Avery — doing it alone, inside roughly 30 minutes of hygiene per week, with zero tools beyond what Harbor already pays for (Figma, Linear, GitHub, Slack, Notion, Loom). Anything that cannot clear that bar is premature. The mistake founding designers make is building the design-ops practice they wish they had, on the assumption that a dedicated ops role is coming in six months. At Harbor's stage — 18 months, 120 paying customers, ~$4M seed, a team of nine — that role is not coming in six months. It is coming at roughly 30 people or never, and in the meantime Avery pays the maintenance cost of the imagined role with real hours every week.

The right posture is to pick narrow, name the exit signals explicitly, and refuse to add tools or rituals that do not have a measurable job. Every piece of this workflow is justifiable by one rule: does it reduce the probability that Avery drops a commitment, misfiles a decision, or ships a surface that engineering interprets differently than designed? If yes, keep it. If no, kill it. This solution is deliberately boring: it specifies file names, a Linear ticket template, a three-bucket prioritisation, a hand-off block Avery can paste, a defended tool choice, and a sync-vs-async matrix. It also names the three things that will break first as the team grows, so the next iteration has a trigger instead of a feeling.

The governance grounding is NIST AI RMF GOVERN 2.3 (documentation and accountability). File hygiene and a decision log are not tidiness — they are the legible paper trail that makes design decisions reviewable by Priya, defensible to customers if Harbor misclassifies an email, and inheritable by the next designer whenever they arrive.

Deliverables in this document:
- A Figma file-structure spec with naming conventions and edit-vs-view policy.
- A single intake path with a verbatim Linear ticket template.
- A three-bucket prioritisation rule Avery runs weekly.
- A hand-off artifact engineering can rely on, including accessibility and model-scope notes.
- A tool-choice defence and an explicit non-adoption list.
- A sync-vs-async matrix with three default rules.
- Three "what breaks first" tripwires with trigger signals.
- A governance hook back to NIST AI RMF GOVERN 2.3.

## 2. Implementation — Worked answer

### 2.1 Pass 1 — Figma file structure and hygiene

Three files at the team level. Not four. Not seven. Three.

| File name | Purpose | Who edits |
|---|---|---|
| `Harbor — Product Design (live)` | Every shipped and about-to-ship surface. Single source of truth for engineering. | Avery; two engineers for pixel-accurate review edits |
| `Harbor — Brand (library)` | Brand tokens from mod-106 exercise-04 and the component library from mod-107. Published as a library. | Avery only |
| `Harbor — Explorations (scratch)` | Direction work, speculative concepts, half-formed ideas. Does not pollute the live file. | Avery; contractors with per-file expiry |

**Pages inside `Harbor — Product Design (live)`** (fixture-specific, continuous with mod-103, mod-110):

- `inbox`
- `classification`
- `digest`
- `weekly-summary`
- `pricing`
- `marketing`
- `scratch` (work-in-progress on live surfaces only)
- `ship-ready` (frames tagged for the current cycle)
- `archive` (shipped frames older than 90 days, moved monthly)

**Naming conventions:**

| Object | Convention | Example |
|---|---|---|
| Page | lowercase, dash-separated, no emojis | `weekly-summary` |
| Frame | `[surface]-[state]-[date]` | `pricing-recommended-tier-2026-01-08` |
| Component | PascalCase | `DigestCard`, `ClassificationBadge` |
| Variant | kebab-case property values | `state=default`, `state=urgent` |
| Text style | `role/size` | `body/14`, `label/12` |
| Colour style | `role/token` from the brand file | `surface/default`, `signal/urgent` |

**Edit vs. view policy:**

- Avery and the two review-trained engineers: **edit** on the live file.
- Founders (Priya, Marcus), growth (Dani), CS (Rafi): **view** on the live file, **view** on the brand file.
- External contractors: **view** on the live file, **edit** on a named branch of Explorations with an explicit invite expiry (30 days default).

**Shipping and version tagging:**

Every shipped frame gets a Figma tag `Shipped — [commit short SHA]` placed on the frame as a text label and recorded in the Linear ticket. The tag is the single source of truth when engineering asks "what did we actually agree to ship?" six weeks later. If a frame ships without the tag, the hand-off is incomplete and the ticket cannot close.

Note: Figma branching requires the Organization or Enterprise plan; it is not available on Professional. If Harbor is on Professional, the "named branch of Explorations" above must be replaced with a separate Explorations file shared to the contractor, since branches are gated by tier. See https://help.figma.com/hc/en-us/articles/360040328273-Compare-Figma-plans-and-features .

### 2.2 Pass 2 — Intake path

**One intake path, defended.** All design requests flow through a Linear ticket using the "Design Request" template. There is no Slack-as-intake, no Notion form, no DM backchannel. If Marcus asks Avery in a hallway, Avery says "file it" and walks on. This is not rude. It is the only way the system survives.

**Linear ticket template — verbatim:**

```
Title: [Design Request] <one-line problem statement>

Labels: design, intake

## Problem (one line)
What is broken, or what are we trying to make possible?

## Who is affected
Which Harbor user, which internal role, or which customer segment.

## Deadline or trigger
Hard date (e.g., "pricing page must be live by 2026-02-01 for the Series A deck")
OR trigger event (e.g., "when we sign the third enterprise customer")
OR "no deadline — park-eligible."

## What Avery needs to say yes/no
- Link to the artifact (deck, doc, Figma frame, screenshot).
- Link to the data (dashboard, customer transcript, Linear issue).
- Named stakeholder who owns the decision.

## Out of scope (optional)
What this request is explicitly NOT asking for. Helps Avery refuse scope creep in week 2.
```

**Why Linear over Slack:**

- Linear tickets persist. Slack messages age out of searchable history without paid retention, and even with retention the signal-to-noise collapses after a week.
- A Linear ticket has a status. Design work can be prioritised in the same board as engineering work, which is the only honest view of what Harbor is actually doing this week.
- Slack intake rewards whoever is loudest or most senior. Linear intake rewards whoever filled the fields. At 9 people the loudest person is sometimes the CEO, and that is the single worst way to prioritise design work.

**Why Linear over a Notion form:**

- A Notion form is indirection without signal. The requester still has to describe the problem; the form just moves the typing to a different URL and then gets manually copied into Linear anyway.
- Everyone on the team already files Linear tickets for engineering. A separate form for design asks people to learn a second tool for the same cognitive task.

### 2.3 Pass 3 — Prioritisation

**Three buckets. Fifteen minutes every Monday morning before standup.**

| Bucket | Definition | Cap | Exit condition |
|---|---|---|---|
| **Ship this week** | Design will be hand-off-ready by Friday. Scope is known. Stakeholder has agreed on direction. | 3 items | Shipped (frame tagged, ticket closed) or demoted to "next week" with a written reason. |
| **Next week** | Likely to ship in the following cycle. Scope is roughly known. Direction decision pending but not blocked. | 5 items | Promoted to "ship this week" or demoted to "parked" with a written reason. |
| **Parked** | Everything else. Real work, not dead, but not now. | No cap | Reviewed every 60 days. Each parked ticket older than 60 days gets a kill-or-revive decision noted in the ticket. |

**Rules:**

- No RICE, no ICE, no weighted scoring. The overhead of maintaining the numbers exceeds the signal they produce at this team size. A three-bucket board that Avery can re-order by dragging is the entire tool.
- "Ship this week" is **capped at 3**. If Priya asks for a fourth, something else drops out — in writing, in the ticket.
- "Parked" is not a graveyard. It is a bucket with a review trigger. A parked ticket at 60 days either gets killed (closed with a reason) or revived (moved to "next week" with a new trigger). This is the single rule that keeps the backlog honest.
- One founder-override per quarter. Priya can promote a ticket to "ship this week" by fiat once per quarter without displacement; the second override in a quarter forces an explicit displacement conversation.

### 2.4 Pass 4 — Hand-off discipline

Continuous with mod-108 exercise-03 (code hand-off). Every ship-ready hand-off to engineering must include, pasted into the Linear ticket as a single comment:

**Hand-off block — paste this into the Linear ticket:**

```
## Hand-off — ready for build

**Figma frame:** <link to the specific frame, not the page>
**Figma tag:** Ship-ready — <date>
**Review status:** Approved <date> — reviewers: <names>

### What this surface does
<One paragraph. What the user does, what Harbor does in response, what
the surface looks like in its default and empty states.>

### Intentionally NOT in scope
<Bullet list of things a reasonable engineer might assume are in scope
but are not. Example: "Keyboard shortcut for mark-as-read — later."
This is the single biggest source of hand-off disputes; naming it up
front saves the Slack thread on Wednesday.>

### Accessibility
WCAG success criteria that apply:
- 1.4.3 Contrast (Minimum): checked in Figma — contrast ratios logged
  on the frame as annotations.
- 2.1.1 Keyboard: focus order sketched in the frame; engineering to
  verify in the live build.
- 2.4.7 Focus Visible: focus ring token specified; engineering to
  verify against the component library.
- 4.1.2 Name, Role, Value: aria-label text provided in the frame
  annotations for the three non-text controls.

Engineering must verify at ship:
- Focus order in the modal matches the sketch.
- Screen reader announces the classification badge as "<role>, <state>".

### Model-scope copy (if the surface describes Harbor's behaviour)
Reference: mod-110 exercise-01 §2.5 — model scope copy register.
Copy on this surface: "<verbatim>" — this is the registered version;
do not paraphrase in the build.

### Open questions
<None, or a short list. If there is an open question, the ticket is
not ship-ready.>
```

**Anti-patterns explicitly banned at hand-off:**

- "Figma link + a Slack message" without a persistent Linear link. The Slack message is ephemeral; six weeks later engineering cannot find the agreement.
- "Make it match the design" with no stated accessibility floor. Accessibility is a spec, not an aesthetic.
- Hand-off before the design is Review-approved (cross-ref exercise-03). The review is not a formality; it is the step where the decision becomes real.
- Hand-off of a frame without the `Ship-ready` tag. The tag is the commitment; the frame without the tag is a draft.

### 2.5 Pass 5 — Tool choice and the explicit non-adoption list

**Current stack defence:**

- **Figma** over Penpot or Sketch at this stage because the collaboration surface is where the team already lives, the component model is familiar to every engineer who has used it elsewhere, and migrating later is possible — not free, but possible. Penpot is a real option for a team that has already decided it wants self-hosted or open-source tooling as a line-in-the-sand; Harbor has not made that decision, so the default wins.
- **Linear** over Jira or GitHub Issues because the Linear-GitHub integration gives Avery a design-tracking view and engineering a ticket-tracking view without manual duplication, and Linear's keyboard-first interaction model is low-overhead for a nine-person team. Jira is overkill at this size; GitHub Issues alone lacks the status model that lets design and engineering share one board.
- **Slack** for synchronous-ish communication, with the discipline from the sync-vs-async matrix in §2.6. Slack is not intake; Slack is the channel where filed tickets get discussed.
- **Notion** for long-form docs that outlive a sprint (brand doc, the decision log from exercise-03, onboarding docs for a new hire). Not for intake, not for design artifacts.
- **Loom** for one-way async updates where a written note is too thin and a meeting is too thick. Example: Avery walking the team through a new direction before the review meeting.
- **GitHub** for code. The Figma `Shipped — [SHA]` tag is the link between design and the code artifact.

**Non-adoption list — what Harbor will NOT add this year:**

| Tool category | Example products | Why not now | Trigger to reconsider |
|---|---|---|---|
| Dedicated design-system platform | Zeroheight, Supernova, Backlight | Component count is under 30. The Figma library is the system. | Component count crosses ~50 and non-designer consumers (marketing, docs) need a web-readable spec. |
| Design-ops SaaS | Hubble, dedicated project trackers for design | Linear is enough. A second tracker is a second source of drift. | Two or more designers, and the Linear design-label view is visibly inadequate. |
| Dedicated hand-off tool | Zeplin | Figma's inspect surface is enough for a nine-person team where the designer and engineers sit in the same Slack. | Engineering count crosses ~15 and design-to-eng questions start arriving outside working hours from multiple timezones. |
| Weekly design newsletter | Internal email, Notion weekly | The decision log from exercise-03 is the newsletter. | The decision log is being read and still generates "I didn't know" questions in review. |
| Feedback / annotation tool | Pastel, Markup.io, BugHerd | Figma comments plus Linear tickets cover this. | A customer-facing review workflow appears — e.g., enterprise customers approving a dashboard design. |

The non-adoption list is as important as the stack. The specific failure it prevents: a well-meaning tool trial in month 9 that nobody formally rejects, which then becomes a half-used second source of truth in month 11.

### 2.6 Pass 6 — Sync vs. async

| Situation | Recommended channel | Why |
|---|---|---|
| Quick question about a flow | Slack thread in `#design-eng` | Low-stakes, fast turnaround; the thread is searchable within the retention window. |
| Design decision Avery wants engineering input on | Linear ticket comment | The decision and the input live on the artifact that will ship. No archaeology required later. |
| Multi-stakeholder judgement call | Design review (see exercise-03) | Judgement calls with 3+ opinions converge faster in a 30-minute meeting than in a 4-day Slack thread. |
| Avery walks through a new direction | Loom (5-10 minutes) | One-to-many, async, watchable at 1.5x. Replaces a 45-minute meeting with everyone on their phones. |
| Something needs to ship this afternoon and is blocked | Slack with `@mention` of the specific engineer | Breaks the async default deliberately; acceptable only for same-day blockers. |
| Stakeholder wants to re-open a shipped decision | Linear ticket referencing the exercise-03 decision log entry | Forces the conversation onto the written record; prevents "I always thought" revisionism. |
| Design review of a frame in progress | Figma comments on the frame | Comments are anchored to the pixel in question; replies are threaded; resolution is visible. |

**Three rules at the bottom of the table:**

1. **Prefer async by default.** Sync meetings are expensive at nine people because every meeting removes an engineer from deep work. The default is "write it down." Sync is the exception, justified by stakes or by convergence speed, not by convenience.
2. **Meetings always have a written agenda, filed before the meeting.** If the agenda is "sync" or "catch up" or "touch base," cancel the meeting. "Sync" is not an agenda; it is a confession that no one has a question worth 30 person-minutes.
3. **Write-first: if the question takes more than 90 seconds to type, write it down and share the link.** The link is cheaper to re-read in three weeks than a Slack thread is to reconstruct.

### 2.7 Pass 7 — "What breaks first" tripwires

This workflow is designed for Harbor at 9 people. It will not survive Harbor at 25. The point of naming the tripwires now is to have a trigger for the next iteration instead of a feeling.

1. **At ~15 engineers, Avery cannot be the sole review gate for every shipped surface.**
   - *Signal:* ship velocity drops; design-pending tickets stack past two weeks on the Linear board; engineers start shipping small UI changes without a design review because "Avery is slammed."
   - *Response:* introduce component-ownership per engineer. Each engineer owns one or two components in the library and is empowered to make small changes with Avery as reviewer, not gatekeeper. Avery stays the gate on new surfaces and on model-scope copy.

2. **At 2+ designers, Figma file ownership blurs.**
   - *Signal:* file edits conflict; "whose version is canonical?" questions appear in Slack; two frames with similar names exist on the same page.
   - *Response:* per-surface file ownership with a named editor-of-record. The editor-of-record is the only person who moves a frame to `ship-ready`. Others propose via Figma branches or via Explorations.

3. **At any point the design-decision log is "we know" rather than written.**
   - *Signal:* an engineer or founder asks "why did we decide X?" and no one can find the answer in the log, or the log entry exists but is three lines and says "see Slack."
   - *Response:* re-charter the exercise-03 decision log. The specific failure is that decisions are being made in review meetings but not written down afterwards. The fix is procedural: no review meeting ends until the decision is written into the log. Cross-ref exercise-03.

4. **(Reserve) At ~20 people, intake volume exceeds Avery's weekly prioritisation window.**
   - *Signal:* the "parked" bucket grows faster than it is pruned; multiple tickets sit at 60+ days without a kill-or-revive decision.
   - *Response:* this is the signal to hire the second designer or an ops-leaning product manager, not to add a scoring framework.

### 2.8 Pass 8 — Governance hook

NIST AI RMF (AI 100-1, January 2023) GOVERN 2.3 names documentation and accountability as foundational to responsible AI system development: "Documentation is in place to track the provenance and lifecycle of AI systems." Harbor is an AI system — a classifier and summariser acting on user mail — and the design artifacts that specify what Harbor shows, what it says, and what it refuses to do are part of that provenance record.

The file-hygiene discipline in §2.1, the hand-off artifact in §2.4, and the decision log referenced from exercise-03 are not merely tidiness. They are the legible paper trail that lets Priya or an outside reviewer answer, in order: what did Harbor's digest surface look like when it shipped on date X, who approved the model-scope copy on that surface, and what accessibility criteria were verified at ship. Without the Figma `Shipped — [SHA]` tag, the Linear ticket, and the decision log entry, those questions have no answer. With them, the answer is one link each.

This is the reason to refuse the shortcut of "we'll write it down later." At nine people, the paper trail is still cheap to maintain. The first time a customer disputes a classification outcome, or the first time Harbor is asked to pass a basic AI-governance review for an enterprise contract (cross-ref exercise-05), the paper trail is what distinguishes "we can show you the decision" from "we think we remember."

## 3. Validation steps

1. Is there exactly one Figma file-structure spec, with three named team-level files and a stated purpose for each?
2. Does the Figma spec name frame, page, component, variant, text style, and colour style naming conventions, with an example of each?
3. Is the edit-vs-view policy stated for every role on the team (Avery, engineers, founders, growth, CS, contractors)?
4. Is there a single named intake path (not two, not three), and is the Linear ticket template included verbatim with required fields?
5. Does the prioritisation rule name exactly three buckets, a weekly cadence under 30 minutes, a hard cap on the "ship this week" bucket, and an exit condition for each bucket?
6. Does the hand-off artifact include a Figma frame link, a ship tag, a scope statement, an out-of-scope statement, specific WCAG success criteria, and a model-scope copy reference?
7. Are the accessibility criteria in the hand-off block specific (numbered WCAG success criteria), not vague ("accessible")?
8. Is the tool-choice defence stated as a comparison (Figma over Penpot, Linear over Jira), not as a preference?
9. Is the non-adoption list explicit, named by product category and example product, with a trigger to reconsider each?
10. Does the sync-vs-async matrix name a channel for at least five distinct situations and include three default rules?
11. Are the "what breaks first" tripwires concrete signals (ship velocity, file-conflict Slack threads, specific question patterns), not vibes ("if things feel bad")?
12. Is the governance hook explicit about which NIST AI RMF function and sub-category the ops practice supports, and is it framed as a paper-trail argument, not a tidiness argument?

## 4. Rubric or review checklist

Scoring: 0 = absent or wrong, 1 = present but shallow, 2 = present, specific, and defensible. Starred items (★) must score 2 to pass the exercise.

| # | Criterion | Max |
|---|---|---|
| 1 ★ | File structure is named, with three files and a page list; naming conventions include frame, page, component, variant, text style, colour style. | 2 |
| 2 ★ | Intake is single-path, with a verbatim Linear ticket template including problem, affected users, deadline/trigger, yes/no dependencies, and out-of-scope. | 2 |
| 3 ★ | Prioritisation is three buckets with cadence, a hard cap on current-week work, and a review trigger on parked items. | 2 |
| 4 ★ | Hand-off artifact includes Figma link, ship tag, scope, out-of-scope, specific WCAG criteria, engineering verification list, and a model-scope copy reference. | 2 |
| 5 | Edit-vs-view policy is stated for every role on the team, including external contractors with an expiry. | 2 |
| 6 | Tool-choice defence is stated as a comparison with a named alternative, not as an unexamined preference. | 2 |
| 7 ★ | Non-adoption list names at least four tool categories, with an example product and a trigger to reconsider each. | 2 |
| 8 | Sync-vs-async matrix covers at least five situations with recommended channels and includes three default rules. | 2 |
| 9 ★ | "What breaks first" tripwires are at least three, each with a specific signal (not a vibe) and a named response. | 2 |
| 10 | Governance hook cites NIST AI RMF GOVERN 2.3 explicitly and frames the ops practice as a paper-trail argument, not aesthetics. | 2 |
| 11 | Document avoids inventing metrics or incidents; every fixture claim is labelled or traceable to the shared fixture. | 2 |
| 12 | Document is maintainable by Avery alone in under 30 minutes of hygiene per week (readable test: can a reader name the weekly actions?). | 2 |

**Scoring rule:** total out of 24. All starred items must score 2. A total below 18, or any starred item below 2, means the ops workflow is not minimum viable — it is either over-built (an imaginary ops hire is being planned for) or under-specified (the system will not survive the first busy week).

## 5. Common mistakes

1. **Building for the design-ops hire you wish you had.** Shipping a Notion workspace with six databases, a weekly design newsletter template, and a "design ops runbook" that Avery will never update. The hire is not coming at nine people; the workspace will rot.
2. **Multi-intake paths — Slack, Linear, Notion form, DM — all four.** Every path is one more surface to triage. The requester will pick whichever is lowest-friction for them, which is the one that is highest-friction for Avery.
3. **RICE or ICE scoring at nine people.** The numerator is noise, the denominator is noise, and the ratio is noise. Three buckets and a drag-to-reorder board carry more signal in less time.
4. **Hand-off without an accessibility note.** "Make it match the design" is not an accessibility spec; it is an instruction that will produce an inaccessible build and a remediation ticket in month six.
5. **Adopting Zeroheight (or similar) before there are 50 components.** The tool has real value at a different scale; at 20 components, it is a second source of truth for a system that already lives in Figma, and nobody updates both.
6. **File names that include emojis, stakeholder initials, or dates-of-last-edit in the title.** `🚀 Harbor v2 FINAL (Avery) 2026-01-08` is not a file name; it is a confession that the file-naming system does not exist. The frame-level `[surface]-[state]-[date]` convention is where dates belong, not the file title.
7. **No file-version pointer at ship.** "The latest Figma" becomes ambiguous the moment anyone edits the frame after ship. The `Shipped — [SHA]` tag plus the Linear ticket is the pointer; without it, six-week-later disputes have no referee.
8. **Meetings whose agenda is "sync."** If the agenda is "catch up" or "touch base," no one has a question worth 30 person-minutes. Cancel the meeting; write a Loom if there is genuinely something to share.
9. **No tripwires.** The ops surface stays the same shape at 15 engineers that it had at 5. By the time anyone notices the system is failing, Avery has been quietly over-capacity for three months.
10. **Treating the decision log as optional.** The log is the single artefact that connects design decisions to shipped behaviour to governance review. Skipping it at this stage is cheap right up until the week it is not; by then reconstruction costs are prohibitive. Cross-ref exercise-03.

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. GOVERN 2.3 (documentation and accountability — "documentation is in place to track the provenance and lifecycle of AI systems") is the grounding for the file-hygiene, hand-off, and decision-log discipline in this solution. https://www.nist.gov/itl/ai-risk-management-framework

### Local exercise context (practitioner, not official standard)

- Harbor fixture (18-month-old AI inbox assistant; 120 paying customers; ~$4M seed; team of 9 — Priya, Marcus, four engineers, Avery, Dani, Rafi). Continuous with mod-103, mod-106, mod-110.
- Figma, Linear, GitHub, Slack, Notion, Loom are the current tools in use at Harbor. Defences here are working practitioner claims at Harbor's stage, not product endorsements and not feature comparisons against other vendors.
- Penpot, Sketch, Jira, GitHub Issues, Zeroheight, Supernova, Backlight, Hubble, Zeplin, Pastel, Markup.io, BugHerd are named as real products in their category; no feature parity, pricing, or roadmap claim is made about any of them.
- "Design ops minimum viable workflow" is working practitioner vocabulary, not a standardised term.
- WCAG 2.1 success criteria referenced in the hand-off block (1.4.3, 2.1.1, 2.4.7, 4.1.2) are drawn from the W3C Web Content Accessibility Guidelines; see https://www.w3.org/TR/WCAG21/ for the authoritative definitions.

### Cross-references within founding-designer-solutions

- **exercise-03** (this module) — design review and the decision log. The hand-off block in §2.4 depends on the review approval and the log entry defined there.
- **exercise-05** (this module) — contracts and commercial constraints that will shape intake and hand-off (e.g., enterprise customers requiring documented accessibility and model-scope).
- **mod-107** — the component library referenced by `Harbor — Brand (library)`.
- **mod-108** exercise-03 — prototyping with AI and code hand-off; the hand-off artifact in §2.4 is continuous with the hand-off discipline there.
- **mod-110** exercise-01 §2.5 — the model-scope copy register referenced in the hand-off block.
