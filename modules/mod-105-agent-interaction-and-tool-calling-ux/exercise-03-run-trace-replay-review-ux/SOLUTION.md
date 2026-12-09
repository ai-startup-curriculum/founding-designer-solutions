# exercise-03: Run, Trace, Replay — Review UX — Reference Solution

## 1. Solution overview

Agent products rarely fail in the moment; they fail two days later, when a user asks "why did the agent do that?" and nobody can answer. The review UX — a surface that reconstructs a past agent run from inputs through tool calls to final output, and lets a reviewer rerun with changes — is the discipline that answers that question. Without it, every incident becomes archeology and every regression becomes a guess.

This exercise asks a founding designer to design three linked surfaces:

- **Run** — an overview of a single agent run (what the user asked, what happened, what shipped).
- **Trace** — a detailed, timeline-ordered view of every step inside the run (tool calls, model reasoning, state transitions, errors).
- **Replay** — a controlled re-execution of the same inputs, with edits allowed at any step, producing a new Run for comparison.

The solution walks through five passes — *Audience and jobs*, *Run overview shape*, *Trace timeline shape*, *Replay semantics*, *Compare view* — lands on a concrete Run / Trace / Replay design for Harbor, and provides a rubric.

Worked example continues with **Harbor**. Harbor emits a Run each time the user asks it to triage mail, draft a reply, or handle a batch. Each Run is bounded by a start event and a terminal state. The design assumes the tool-call card from exercise-02 and the chat-plus-canvas surface from exercise-01.

Governance ties: NIST AI RMF MAP 3.4 (traceability) and MEASURE 2.9 (explainability) are the primary attachments — the Trace is the artifact these controls describe. MANAGE 2.2 (incident response) attaches to the Replay flow because incident playback is its canonical use. MANAGE 4.1 (post-deployment monitoring) attaches to the Run list, which is the sampling frame operators review. MITRE ATLAS TA0043 (Reconnaissance) applies: a Trace that exposes system prompts and tool schemas to external users widens attack surface, so the Trace has an access model.

---

## 2. Worked answer or implementation — Harbor's Run / Trace / Replay

### 2.1 Pass 1 — Audience and jobs: who reviews, and why?

Three personas touch the review UX and each has a different job. Designing a single view that serves all three is the typical failure.

| Persona | Primary job | Needs on first open | Typical depth |
|---|---|---|---|
| **End user** (the founder) | "What did Harbor do with my inbox yesterday afternoon?" | Run list, Run overview, Undo scope | Rarely opens Trace |
| **Operator** (customer support + founding designer) | "Why did Harbor archive this mail?" / "User says X was wrong — reproduce it." | Run overview + Trace, Replay with edit | Reads Trace often |
| **Incident responder** (engineering + governance lead) | "A low-confidence classification landed as an archive. Where did the policy bypass?" | Trace, Replay with instrumented diffs, export-to-audit-bundle | Reads every event |

The design must let each persona get to their job without being dropped into the others' view. Run list is the shared entry; Trace is operator-and-above; Replay with edit is operator-and-above; export-to-audit-bundle is incident-responder only.

### 2.2 Pass 2 — Run overview shape

The Run overview is the summary card the end user sees and the operator starts from.

**Header slots (always visible):**

- Run ID (clickable to copy).
- Intent — the natural-language ask that opened the run ("triage last 24 h"). If the Run was triggered by schedule or rule, that origin is named.
- Start time, duration, terminal status (Committed / Partial / Cancelled / Failed).
- Blast-radius summary: count of actions committed, by tool. "18 archived, 2 drafted, 1 scheduled, 1 failed."

**Body:**

- Chronological, collapsed list of the tool-call cards (from exercise-02) that fired during the run, grouped by tool (same grouping rules as the canvas).
- One-line "agent narrative" per group — the agent's own summary of what it did in that group ("Archived 18 low-signal vendor digests older than 10 days").
- Links: "Open Trace" (operator+), "Replay" (operator+), "Export audit bundle" (incident responder).

**Footer:**

- Undo link scoped to the reversible portion of the Run (irreversible actions remain as-is, with a note).
- "Something wrong with this Run? → Report" — opens an incident path.

Rule: the Run overview is readable by a non-technical founder. If the overview contains JSON, prompt text, or tool names the user did not write, it has leaked into the wrong view.

### 2.3 Pass 3 — Trace timeline shape

The Trace is the ordered sequence of every event inside the Run. Harbor's trace events (minimum catalogue):

| Event type | Contents |
|---|---|
| `run.start` | Intent, triggering user/schedule, model version, tool registry version, policy version |
| `plan.chunk` | Streaming planning output from the model (what it is thinking about) |
| `tool.call.planned` | A tool-call card in Planned state |
| `tool.call.approval_requested` | Pending-approval transition (exercise-02) |
| `tool.call.approved` / `tool.call.denied` | User or policy response |
| `tool.call.running` | Invocation sent |
| `tool.call.success` / `tool.call.error` | Terminal state with return value or error class |
| `state.transition` | Run-level status change |
| `policy.evaluation` | Any policy check (approval-required, rate-limit, scope) with result |
| `model.response.chunk` | Streaming model output addressed back to the user |
| `run.end` | Terminal status, duration, aggregate counts |

**Timeline layout:**

- Each event is a row with timestamp, event type pill, one-line summary, and an expand control that reveals the full payload.
- Tool-call cards from exercise-02 render as trace entries in their Trace variant: timestamp-first, read-only, with input and output panes.
- Policy evaluations are visually subordinate (smaller, muted) but always present. A Trace without `policy.evaluation` rows is suspicious — policy either ran and should be logged, or did not run and that is itself an incident.
- Model reasoning (`plan.chunk`) is collapsed by default behind "Show agent reasoning." This is deliberate: many reasoning streams contain content derived from untrusted inputs (prompt-injection surface), so they are not auto-rendered in product chrome.

**Access controls:**

- End users see the Run overview; the Trace link is absent unless the user has operator role or higher.
- Reasoning content, system-prompt content, and tool schemas are collapsed by default even for operators; expanding them emits an audit event.
- Export-to-audit-bundle is incident-responder only. The export is a signed tarball with manifest; it is not a copy-paste dump.

### 2.4 Pass 4 — Replay semantics

Replay is not "run it again and hope." Replay is a controlled re-execution with explicit, user-authored edits. Four Replay rules:

1. **A Replay is always a new Run.** The original Run is immutable. Replays reference the parent by Run ID and show up in the Run list with a "replay-of" badge.
2. **Edits are explicit.** The Replay surface lets the operator edit:
   - The initial Intent.
   - The args of any tool-call card up to the first edit point. After the first edit, downstream calls are re-planned by the agent; they are not replayed verbatim.
   - The policy version, tool registry version, and model version (defaults: current; override: pin to parent-Run version to reproduce the exact conditions).
3. **Replays are gated.** Tools with external side effects (send mail, schedule meeting, call vendor portal) default to **shadow mode** during Replay: the tool is invoked against a sandbox endpoint, not production. Promoting a Replay to a committing Run requires explicit confirmation that re-executes in production.
4. **Replays produce a diff.** The terminal state of the Replay opens the Compare view (pass 5) side-by-side against the parent.

Shadow-mode defaults are enforced in the backend; the Replay UI shows a prominent shadow / live mode toggle so the reviewer always knows which world they are in. A Replay in live mode on a destructive tool is the moment most incident responses accidentally cause a second incident; the default is sandboxed for that reason.

### 2.5 Pass 5 — Compare view

Compare is the side-by-side of two Runs — typically a parent and its Replay — anchored on tool-call identity.

**Diff anchors:**

- Diff rows match by `(tool name, target identifier)` first and by position in the trace second. A mail archived in the parent and labeled in the Replay appears as an aligned row ("Parent: archive 12 mails from Nov 23 / Replay: label 12 mails from Nov 23 as Investor").
- Rows present in only one Run are shown with a +/- marker.
- Duration deltas are shown numerically and as a bar chart row-by-row.

**Verdict row:**

- At the top: "Replay produced *N differences* across *M tool calls*. *K* were destructive-class." This is the summary the incident responder reads first.

**Export:**

- Compare view supports exporting a cause-analysis bundle (parent Run + Replay + diff + operator notes) for the post-incident write-up.

### 2.6 Run list (the landing page)

The Run list is the sampling frame that operators and incident responders live in.

- Columns: Run ID (short), Intent, Owner, Start, Duration, Terminal status, Blast-radius summary, Replay-of badge, Incident-linked badge.
- Filters: status, owner, has-error, has-denied-card, policy-bypass-flag, contains-external-input.
- Default sort: start-time descending, within last 7 days.
- Saved filters: "Any Run with an error in last 24 h," "Any Run with deny-rate > 20%," "Any Run with an external-input card" — these are the operational signal panes.

### 2.7 Observability and audit

- Every Run emits a `run.committed` event with Run ID, user, model version, policy version, tool registry version.
- Every Trace expand event (expanding reasoning, expanding tool args) emits an audit event when the viewer role is operator or higher.
- Every Replay promoted to live emits a `replay.promoted_to_live` event.

These map to NIST AI RMF MANAGE 4.1 (post-deployment monitoring) and GOVERN 1.1 (documentation / audit trails).

### 2.8 Decision rationale (one paragraph, stakeholder-facing)

> We designed three linked surfaces — Run, Trace, Replay — each tuned for a specific audience: end users read the Run overview, operators and incident responders read the Trace and Replay. A Run is immutable; a Replay is a new Run that references the original, with explicit edits, default-sandboxed external tool calls, and a Compare view that diffs tool calls by `(tool, target)`. Trace rows include `policy.evaluation` events alongside tool calls so policy is auditable, not implicit. Reasoning and system-prompt content are collapsed by default even for operators and emit an audit event on expand, because reasoning can carry prompt-injection content and widely exposed reasoning widens attack surface (MITRE ATLAS TA0043). The Run list is the operational entry point with saved filters for the signals that actually matter — errors, deny-rate, external-input cards, policy bypasses.

---

## 3. Validation steps

A reviewer can validate the review UX in roughly 30 minutes:

1. **Three-view separation** — Are Run, Trace, and Replay distinct surfaces with distinct audiences? A single "view run" page that mashes all three is the typical failure.
2. **Run overview reads to non-technical user** — Does the Run overview contain no JSON, no prompt text, no raw tool names? If yes, it is a Trace, not a Run overview.
3. **Trace event catalog** — Does the Trace list at minimum the 11 event types above? Missing `policy.evaluation` or `tool.call.approval_requested` is the typical omission and it defeats the whole point.
4. **Access model** — Are reasoning / system-prompt / tool-schema panels collapsed by default and gated by role? Does expanding them emit an audit event?
5. **Replay is a new Run** — Is the original Run immutable? Replays that edit history in place are a compliance red flag.
6. **Shadow-mode default** — Do Replay runs default to shadow / sandbox for tools with external side effects? Do they require explicit promotion to live?
7. **Compare semantics** — Does Compare anchor rows on `(tool, target)` and not on raw position? Positional diffs collapse into unreadable noise on re-planned Runs.
8. **Run list filters** — Are there saved filters for has-error, has-denied-card, policy-bypass-flag, external-input cards? If not, operators scroll.
9. **Audit emission** — Does every Trace expand event and every Replay promotion emit an audit event? If reasoning expansion is silent, it is not auditable.
10. **Undo scope correct** — Does Run-overview Undo only cover reversible actions? Showing a global Undo on a run that sent mail is a lie.
11. **Standards tie-in** — NIST AI RMF MAP 3.4, MEASURE 2.9, MANAGE 2.2, MANAGE 4.1, and MITRE ATLAS TA0043 all referenced?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score |
|---|---|---|
| ★1 | **Three distinct surfaces** (Run, Trace, Replay) with distinct audiences | |
| ★2 | **Run overview** is readable by a non-technical user; no JSON / prompt text / raw tool names | |
| ★3 | **Trace event catalog** includes planning, tool calls (all states), policy evaluations, model reasoning chunks | |
| 4 | **Access model** — reasoning / system-prompt / tool-schema gated by role and audit-logged on expand | |
| ★5 | **Replays are new Runs** that reference the parent; original is immutable | |
| ★6 | **Shadow-mode default** on Replay for tools with external side effects; explicit promotion to live | |
| 7 | **Compare view** anchors diffs on `(tool, target)`, with +/- for unmatched rows | |
| 8 | **Run list** with saved filters for error, deny-rate, policy-bypass, external-input | |
| 9 | **Audit emission** on Trace expand + Replay promotion | |
| 10 | **Undo scope** on Run overview correctly limited to reversible actions | |
| ★11 | **Standards tie-in** — NIST AI RMF MAP 3.4 / MEASURE 2.9 / MANAGE 2.2 / MANAGE 4.1 referenced; MITRE ATLAS TA0043 referenced for Trace access model | |

**Scoring:** 0 on any ★ → fail. Otherwise 18–22 pass, 13–17 revise, ≤ 12 rework.

---

## 5. Common mistakes

1. **One view for all audiences.** The team ships "View run" that is one page, half-Run / half-Trace. Non-technical users see JSON; operators cannot find the policy events. Fix: three views, one each per audience job.
2. **Replay mutates the parent.** Edits made in Replay overwrite the original Run. There is now no record of what originally happened. Fix: Replays are new Runs; parents are immutable.
3. **Replay runs live by default.** The incident responder reproduces a bad run and accidentally commits the bad actions again in production. Fix: shadow-mode default; explicit promotion.
4. **No policy events.** Trace shows tool calls but not policy evaluations. The team cannot tell whether a tool call bypassed approval or passed it. Fix: policy evaluation is a first-class Trace event.
5. **Positional diff in Compare.** Compare aligns rows by index. A re-planned Replay with a different step order shows every row changed and the diff is unreadable. Fix: anchor on `(tool, target)`.
6. **Reasoning rendered by default.** System prompts and chain-of-thought content are shown inline for anyone with the URL. Attackers who can inject content can read system prompts. Fix: collapsed by default, audit-logged on expand, role-gated.
7. **Export without signing.** Audit bundles are copy-paste dumps. Fix: signed, timestamped, manifested tarballs; manifest references the Run ID and model/tool/policy versions.
8. **Undo over everything.** Run overview shows "Undo run" even when the run sent mail. Fix: Undo is scoped to reversible actions and declared so.
9. **No filter for external-input cards.** The run list has no saved filter for Runs whose tool args derived from untrusted content. The team cannot find prompt-injection candidates. Fix: it is a saved filter.
10. **Audit silence.** Operators expand the system prompt pane during an investigation and nothing is logged. There is no later record of who saw what. Fix: audit event on expand for role operator+.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used for MAP 3.4 (traceability — Run IDs, Trace event catalog), MEASURE 2.9 (explainability — Trace reasoning events with gated access), MANAGE 2.2 (incident response — Replay + Compare + audit bundle), MANAGE 4.1 (post-deployment monitoring — Run list filters), GOVERN 1.1 (documentation / audit trails). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — referenced for the Trace-as-attack-surface risks (exposing system prompts and tool schemas). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — Adversarial Threat Landscape for AI Systems. TA0043 Reconnaissance is the tactic class the collapsed-by-default reasoning and role-gated Trace access exist to make more expensive. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Run / Trace / Replay," "shadow mode," "promote-to-live," and "audit bundle" are practitioner vocabulary used across this curriculum.
- The "Harbor" scenario and all cohort sizes, metrics, event counts, and quotes are hypothetical and labeled as such.
