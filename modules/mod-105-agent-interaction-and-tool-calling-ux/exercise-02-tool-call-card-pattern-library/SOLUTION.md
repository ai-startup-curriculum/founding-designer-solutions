# exercise-02: Tool-Call Card Pattern Library — Reference Solution

## 1. Solution overview

A tool-call card is the UI object that renders "the agent is about to call / is calling / has called a tool." It is the atomic unit of every agent surface — Claude's MCP tool invocations, OpenAI's function calls, Cursor's edit cards, Devin's tool rail — because every agent trace is, at its core, a timeline of these calls. If the card is wrong, the whole surface is wrong: the user cannot tell what the agent is doing, cannot intervene, cannot audit, and cannot trust.

This exercise delivers a reusable pattern library for tool-call cards. The library covers the eight canonical card states, the six information slots every card must carry, three card variants (inline chat, canvas row, trace entry), and the rules for grouping and summarizing. It also fixes the governance surface: which card states are auditable, which require approval, which are logged separately in incident response.

Worked example continues with **Harbor**. Harbor exposes five tools to the agent: `label_mail`, `archive_mail`, `draft_reply`, `schedule_meeting`, and `open_vendor_portal`. The card library is written against those five, and the shape generalizes.

Governance ties: NIST AI RMF MAP 3.4 (traceability) and MEASURE 2.9 (explainability) attach to every card's "why" slot; MANAGE 2.2 (incident response) attaches to the Error and Denied states; MANAGE 2.4 (go/no-go) attaches to the Pending-approval state. MITRE ATLAS TA0005 (Execution) is the tactic class the Pending-approval and Denied states exist to interrupt.

---

## 2. Worked answer or implementation — Harbor's tool-call card library

### 2.1 The eight canonical card states

Every tool-call card is in exactly one state. Collapsing two states into one (common: merging Error with Denied, or Pending with Running) loses the signal the user needs.

| # | State | Trigger | User affordance | Visual cue (reference) |
|---|---|---|---|---|
| 1 | **Planned** | Agent has decided to call the tool but has not sent the request yet | Expand to see args; cancel/skip | Dashed border, muted icon, "Planned" chip |
| 2 | **Pending-approval** | Tool is in the policy-gated list (see exercise-06) and awaits user approval | Approve / Modify / Deny; expand to see args and blast radius | Solid border with amber accent; "Needs approval" chip; focusable by default |
| 3 | **Running** | Request sent, response not yet received | Cancel (if cancellable); view live stream of partial result if available | Animated spinner inside icon slot; "Running" chip with elapsed timer |
| 4 | **Success** | Tool returned a result the agent accepted | Expand to see result; Re-run with changes; Undo (where reversible) | Solid border, filled icon, "Success" chip with duration |
| 5 | **Error** | Tool threw, timed out, or returned a malformed response | Retry / Skip / Open in external tool / Report | Red accent; "Error" chip with class (timeout / 4xx / 5xx / parse) |
| 6 | **Denied** | User denied the pending-approval (or policy auto-denied) | View reason; Re-ask with changes | Grey-strike border; "Denied" chip; reason inline |
| 7 | **Skipped** | User or policy skipped this card from a batch | Un-skip (within the same run); view reason | Grey border, muted; "Skipped" chip |
| 8 | **Cancelled** | Run was cancelled or user cancelled mid-flight | View partial state; start new run with same intent | Dashed border; "Cancelled" chip; terminal state |

Rule: no state is implicit. A card cannot be in a "default" or "unknown" state — if the system does not know, the card is in **Planned** with an explicit note.

### 2.2 The six information slots

Every card, in every state, carries six information slots. Missing a slot is an accessibility and auditability bug, not an aesthetic choice.

| Slot | Purpose | Where it lives | Example (Harbor `archive_mail`) |
|---|---|---|---|
| 1. **Tool identity** | Which tool was called | Header, always visible | `archive_mail` with gmail-icon |
| 2. **Target** | What the tool is acting on | Header, always visible | "12 mails from Nov 23–24" |
| 3. **Why** | One-line rationale from the agent | Sub-header, truncatable | "Low-signal vendor digests; last read 11 days ago" |
| 4. **Args** | Full, inspectable parameters | Expandable body | `{mail_ids: [...], folder: "Archive"}` |
| 5. **Result / Status** | Return value or error class | Body when non-Planned | "12 archived; 0 failed" or "Error: gmail-429" |
| 6. **Provenance** | Which source the decision was derived from | Footer, always visible | "Based on your rule *archive-vendor-digests*" or "Derived from mail content from <external-sender>" |

The **Why** slot carries MEASURE 2.9's explainability requirement. The **Provenance** slot carries MAP 3.4's traceability requirement and surfaces the prompt-injection attack class (see 2.5).

### 2.3 Three card variants

The same card data renders in three physical layouts, each tuned for its container.

- **Inline chat card** — appears in the chat pane for low-risk, auto-approved tool calls (e.g., `read_mail`, `search`). Compact: tool identity + target + status pill on one line, with disclosure triangle to expand. Used for status, not approval.
- **Canvas row card** — appears in the canvas pane for every reviewable action. Fuller layout: tool identity, target, why, approval controls, provenance, with inline edit for args. This is the format from exercise-01's canvas pane.
- **Trace entry card** — appears in the run / trace / replay view (exercise-03). Timeline-oriented: timestamp-first, with input and output expandable, linked by Run ID. Read-only in the archival sense; re-run creates a new Run, not an edit of history.

A single card logical object (`Call ID`, `Run ID`, `State`, six slots) renders in all three. The data is the source of truth; the variants are presentation.

### 2.4 Grouping and summarization

A run can emit 40 cards; showing 40 fully-expanded cards is unusable. Grouping rules:

1. **Group by tool identity** when more than 5 cards of the same tool are in the same state. Harbor shows "Archive 12 mails (grouped)" with an expand control; the group header carries the shared Why where it exists.
2. **Group approve/deny controls** at the group header. Approving the group approves all members; Modify opens an inline list to deselect.
3. **Preserve individuality in the trace.** The trace view (exercise-03) does not group — every call is its own entry with its own timestamp. Grouping is a reading convenience, not a data model.
4. **Mixed-state groups show counts.** "14 success, 1 error, 1 skipped" as a group header, with the non-success members pulled out by default.

### 2.5 Provenance and prompt-injection surface

Because tool args can be influenced by adversary-controlled content (incoming mail, web search results, document uploads), the card library is also a defensive surface. Three pattern rules:

- **Provenance always shown.** The footer slot is never truncated. A card without provenance is a bug.
- **External-input badge.** If any field in the Args was derived from content outside the user's trusted set (address book, their own files, their own prior messages), the card gets an outlined "external-input" badge. Approve-all requires one additional confirmation when any grouped card carries the badge.
- **Instruction content shown as content.** If the agent's rationale ("Why") includes text that reads like an instruction — "I was told to archive all investor mail" — that text is quoted and tagged as source-content, not as agent-authored reasoning. This is a UI-level mitigation for MITRE ATLAS TA0043 → TA0005.

### 2.6 Logging and observability per state

Each state has a required log event for MANAGE 4.1 (post-deployment monitoring).

| State | Log event | Alert condition |
|---|---|---|
| Planned | `card.planned` | None (expected volume) |
| Pending-approval | `card.pending_approval` | P95 age in pending > 60 s → user is waiting |
| Running | `card.running.started` / `card.running.ended` | P95 duration > tool-SLA |
| Success | `card.success` with result-size | None |
| Error | `card.error` with class | Any class > 2% of relevant volume |
| Denied | `card.denied` with reason | Deny-rate > 20% for any tool → tool quality problem |
| Skipped | `card.skipped` | Skip-rate > 30% for any tool |
| Cancelled | `card.cancelled` at run or card level | None at card level |

Deny-rate and skip-rate are the two most informative long-run tool-quality signals; rising deny-rate on a specific tool is almost always the earliest sign of a model regression.

### 2.7 Accessibility and keyboard

- Card is a `role="group"` with `aria-labelledby` pointing to the header.
- State chip is announced on change via a polite live region.
- Expand / collapse toggles on `Enter` and `Space` when focused.
- Approve / Deny / Modify are in the header and reachable in that order in tab flow.
- Focus is preserved across state transitions: a card that moves from Pending-approval to Running keeps focus on the card (not jumping to the next item), so screen reader users are not flung forward unexpectedly.

### 2.8 Decision rationale (one paragraph, stakeholder-facing)

> We built a tool-call card library with eight explicit states (Planned, Pending-approval, Running, Success, Error, Denied, Skipped, Cancelled) and six information slots (tool identity, target, why, args, result, provenance). Three variants — inline chat, canvas row, trace entry — share one data model. Grouping is a reading convenience, not a data model: the trace preserves every individual call. Provenance is a mandatory slot because tool args are an attacker-reachable surface, and the library enforces an external-input badge for any card whose args came from untrusted content. Logging per state is specified so operations can tell deny-rate from skip-rate from error-rate — the three signals that look identical in a vibes-based dashboard but mean different things for model quality and user trust.

---

## 3. Validation steps

A reviewer can validate the card library in roughly 25 minutes:

1. **State count** — Are all eight states present and distinct? Merging Error with Denied or Pending with Running is the typical shortcut and it costs incident response later.
2. **Slot count** — Are all six slots present on every card, in every state? A card without Provenance is a bug.
3. **Why-slot test** — Does every card carry a one-line Why? "Because the model said so" is not acceptable; the Why should cite a rule, a source, or a user instruction.
4. **Provenance-visibility test** — Is Provenance never truncated? Is the external-input badge present on cards whose args are influenced by untrusted content?
5. **Variant consistency** — Do the three variants (chat / canvas / trace) render the same underlying card object? If they are separate data models, the trace will disagree with the canvas.
6. **Grouping rule** — Is grouping applied over the same tool + state cluster, with group-level controls? Grouping across tools is confusing.
7. **Approval control location** — In the canvas variant, do approval controls live on both the group header and the individual card? If approval is only at the group, users cannot approve a subset easily; if only on individuals, batch work is tedious.
8. **Log event per state** — Is there a distinct log event and alert condition per state? If Error and Denied share a log event, you cannot tell a tool outage from a user-rejection pattern.
9. **Focus-preservation test** — When a card transitions from Pending-approval to Running (or similar), does keyboard focus stay on the card? Losing focus on transition is a real accessibility regression.
10. **Cancel / Undo** — Is Cancel available during Running? Is Undo available after Success only for reversible actions? Toast-with-undo on irreversible actions is a lie.
11. **Standards tie-in** — Does the library reference NIST AI RMF MAP 3.4 and MEASURE 2.9 for provenance / explainability? If not, the library is not auditable against the committed framework.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score |
|---|---|---|
| ★1 | **All eight states** named, distinct, and visually differentiated | |
| ★2 | **All six slots** on every card in every state | |
| 3 | **Why-slot discipline** — one-line, user-readable rationale on every card | |
| ★4 | **Provenance mandatory** — footer slot never truncated | |
| 5 | **External-input badge** present for cards derived from untrusted content | |
| ★6 | **Three variants** share a single card data model | |
| 7 | **Grouping rules** — same-tool + same-state clusters with group-level approve / deny | |
| 8 | **Logging per state** — distinct log events; alert conditions named for Error, Denied, Skipped | |
| 9 | **Focus preservation** across state transitions (keyboard/SR) | |
| 10 | **Cancel during Running, Undo only on reversible Success** | |
| ★11 | **Standards tie-in** — NIST AI RMF MAP 3.4 + MEASURE 2.9 referenced; MITRE ATLAS TA0043 / TA0005 referenced for provenance / untrusted-content | |

**Scoring:** 0 on any ★ → fail. Otherwise 18–22 pass, 13–17 revise, ≤ 12 rework.

---

## 5. Common mistakes

1. **"Loading… / Done" cards.** Only two states shown, Running and Success. Error, Denied, Skipped, and Cancelled are all collapsed into "something went wrong." Fix: ship all eight states from day one.
2. **No Why.** Cards show what and when, never *why.* Users grow suspicious and start reading args to infer intent. Fix: Why is a slot, not an afterthought; make the model produce it.
3. **Truncated Provenance.** Provenance is in a tooltip or hidden behind expand. Users never see it, and when a prompt-injection incident happens there is no on-screen evidence it was ever shown. Fix: provenance is always-visible footer.
4. **Variant drift.** The chat card shows a success; the trace entry shows an error; they are rendering different objects. Fix: one data model, three variants.
5. **Approve-all with no modify.** The group has approve/deny only. Users reject the whole group to drop one bad member. Fix: Modify-in-place for groups; checkbox list with individual toggles.
6. **Running without Cancel.** Users cannot stop a running tool call. This is especially bad for `open_vendor_portal`-class tools that may touch external systems. Fix: Cancel on Running.
7. **Toast-with-undo on irreversible actions.** The archive card shows "Sent reply. Undo" when the reply has already left the mail server. Fix: irreversible actions get a stronger pre-commit confirmation (exercise-06) and no undo.
8. **Error / Denied log collision.** Both log to the same event. Operations cannot tell a tool outage from a user rejecting the agent's taste. Fix: distinct log events, distinct alert conditions.
9. **Focus flung on state change.** Screen-reader users land in the middle of the next card after a transition. Fix: focus stays on the transitioning card.
10. **Deny-rate ignored.** Teams watch error-rate religiously and miss that deny-rate has climbed from 5% to 25% on one tool. That is a model-quality regression. Fix: make deny-rate a first-class dashboard metric.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used for MAP 3.4 (traceability — Call ID / Run ID per card), MEASURE 2.9 (explainability — the Why slot), MANAGE 2.2 (incident response — the per-state log events), MANAGE 4.1 (post-deployment monitoring — deny-rate and skip-rate). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — referenced for the external-input card class (prompt-injection-adjacent risks when args derive from attacker-reachable content). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — Adversarial Threat Landscape for AI Systems. TA0043 Reconnaissance and TA0005 Execution are the tactic classes the Pending-approval + Denied states exist to interrupt. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Tool-call card," "Planned / Pending-approval / Running / Success / Error / Denied / Skipped / Cancelled" state names, and the six-slot layout are practitioner vocabulary used across this curriculum.
- The "Harbor" scenario, the five named tools, and all cohort sizes, metrics, and quotes are hypothetical and labeled as such.
