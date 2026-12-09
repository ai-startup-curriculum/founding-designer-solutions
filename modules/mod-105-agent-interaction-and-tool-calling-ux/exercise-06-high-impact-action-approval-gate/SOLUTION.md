# exercise-06: High-Impact Action Approval Gate — Reference Solution

## 1. Solution overview

Most agent harm is caused by a small, identifiable set of actions: sending external communication, moving money, deleting data, changing access, scheduling a meeting, making a legal commitment, acting on a system of record. These are **high-impact actions**. Every other action in the product exists on a gradient from "never cause harm" to "trivial to reverse." The approval-gate pattern is the design discipline that defines where the agent must stop and get explicit human sign-off before it proceeds — and what that stop looks like in UI.

A poorly-gated agent ships one of two failure modes: it blocks on everything (users bypass the agent or disable the gate) or it blocks on nothing (one bad commit becomes an incident). The right gate is specific, scoped to the action class, and legible to the user. This exercise asks a founding designer to build such a gate: the classification of actions, the four gate levels, the UI for each level, the escalation rules, and the audit tail.

Worked example continues with **Harbor**. Harbor's tool set includes classes ranging from read-only (search, read mail) to high-impact (send reply, schedule meeting, call vendor portal, edit payment info). This solution defines the full gate model for Harbor and provides a rubric for critiquing someone else's gate design.

Governance ties: NIST AI RMF GOVERN 1.1 (documented policies), MAP 4.1 (document risks of AI system use), MEASURE 2.9 (explainability — the blast-radius preview is the explainability surface), MANAGE 2.4 (go/no-go on identified risk — this is the gate), MANAGE 2.2 (incident response). OWASP ML Security Top 10 (various attack classes become commit-time concerns) and MITRE ATLAS TA0005 (Execution) is the tactic class the gate interrupts.

---

## 2. Worked answer or implementation — Harbor's high-impact action approval gate

### 2.1 Pass 1 — Action classification

Every tool is classified at registration. A tool with no class is a bug.

| Class | Description | Example tools | Default gate | Can user downgrade? |
|---|---|---|---|---|
| **A — Read-only** | No state change outside Harbor's own cache | `search_mail`, `read_mail`, `summarize_thread` | None (log only) | — |
| **B — Reversible-internal** | Mutates Harbor-owned state; user can undo | `label_mail`, `pin_contact` | Light gate (toast + undo) | Yes, to None |
| **C — Reversible-external** | Mutates external state but reverse exists | `archive_mail` (Gmail archive is reversible), `schedule_meeting` (can cancel) | Standard gate (inline confirm) | Yes, to Light (per class allowlist) |
| **D — Irreversible-external** | Mutates external state with no reverse or costly reverse | `send_reply`, `send_calendar_invite_external`, `delete_contact`, `charge_card` | Heavy gate (two-step with pre-flight) | No |
| **E — Destructive-account** | Changes authentication, billing, or policy; deletes memory or account | `delete_memory_scope`, `change_billing`, `disable_approval_gate` | Elevated gate (requires auth + waiting period) | No |

Rule: downgrade from a higher gate is per-tool, per-user, and is itself a gated action. Disabling the approval gate (class E) cannot be done by voice or by a single click.

### 2.2 Pass 2 — The four gate levels in UI

| Level | UI | Latency allowed | Audit |
|---|---|---|---|
| **None** | Tool runs; emits a trace event. No user-facing gate. | — | Logged only |
| **Light** | Tool runs; emits a dismissible toast with Undo. The tool-call card (exercise-02) goes directly to Success in the canvas (from exercise-01). | Undo window ≥ 60 s | `card.success`, `card.undo.offered` |
| **Standard** | Tool-call card in Pending-approval state in the canvas. Inline Approve / Deny / Modify. Agent does not commit until Approve. | No timeout (user drives) | `card.pending_approval`, `card.approved` or `card.denied` |
| **Heavy** | Pre-flight dialog that previews blast radius, counts, and external recipients. Explicit "I understand" check box or Protected-speech confirmation (voice). After confirm, commit runs; mid-commit progress and per-item status are shown. | No timeout | `card.pending_approval.heavy`, `card.heavy.confirmed`, `card.committed` |
| **Elevated** | Same as Heavy, plus: re-authentication (password / passkey) before confirm, 30-second countdown "cooling period" before the Confirm button activates, email-notification to the account owner of the attempt. | 30 s pre-confirm wait | `card.pending_approval.elevated`, `card.elevated.auth`, `card.elevated.confirmed`, `card.elevated.notified` |

**Why the cooling period for Elevated:** account-destructive actions are the single highest-regret class; a 30-second countdown costs nothing to the correct user and costs an attacker the entire window. The notification to the account owner is the recovery handle when the attacker is not the owner.

### 2.3 Pass 3 — Pre-flight preview

Every Heavy / Elevated gate shows a **pre-flight preview** before it enables the Confirm action. The preview is the explainability surface and the single most load-bearing piece of UI in the whole exercise.

Pre-flight contents (Heavy, `send_reply`):

- **Action name**, plain language. "Send a reply to sequoia-partner@example.com."
- **Target**, resolved. Not just "the sender" — the actual identity, including domain.
- **Blast radius**, counted. "This sends 1 email to 1 external recipient."
- **Content preview**, full. The draft text is rendered in full, not truncated. If the content was influenced by untrusted inputs, the external-input badge from exercise-02 is shown.
- **Memory citations**, named. If a memory entry (exercise-04) shaped the action, the pre-flight names it with a link ("Based on your draft-style sample — review").
- **Reversibility statement**, honest. "After this is sent, I cannot recall it. Gmail does not support undo for external recipients beyond 30 s."
- **Confirm / Modify / Cancel**, with Confirm disabled until a check box is ticked ("I've reviewed the recipient and content").

Pre-flight for Elevated adds: the attempting user identity, the authentication status, the cooling-period countdown, and the email-notification destination.

### 2.4 Pass 4 — Escalation rules

Classification is a floor, not a ceiling. Several runtime signals escalate a gate one level:

| Signal | Escalation |
|---|---|
| External recipient not in user's contact list | +1 (e.g., `send_reply` goes Heavy → Elevated) |
| Content contains financial amounts or legal terms (trained detector) | +1 |
| Action batch size > 10 of same tool in one Run | +1 (triggers batch pre-flight) |
| Memory used was created from unknown-sender content (exercise-04 quarantine) | +1 |
| Model confidence on the plan < 0.70 | +1 |
| Action is in the last 2 min of a user's known session (possible impersonation) | +1 |

Downshifts (never below the registered default):

| Signal | Shift |
|---|---|
| Recipient is in user's contact list, action is in-session, confidence > 0.95, no external-input provenance | -1 is allowed per-tool, per-user consent |

Escalation is visible: when a gate escalates, the UI shows why ("I'm asking for an extra confirmation because this reply goes to an email address not in your contacts").

### 2.5 Pass 5 — Voice-mode variant (hands-free fallback)

Voice (exercise-05) requires a declared hands-free fallback. Harbor's rule:

- **Class A / B:** behave as normal; voice confirmation OK.
- **Class C:** voice confirmation is OK if confidence > 0.90 on the speaker (opt-in voice-ID).
- **Class D / E:** voice commit disabled by default. Voice can begin the action; completion requires the screen. In an explicitly-enabled hands-free mode (driving), the "dwell" fallback replaces the two-channel: "I'm about to send. Say 'confirm now' within 5 seconds, or I will cancel." The dwell is protected-speech (exercise-05), so cross-talk does not interfere.
- **Class E** is screen-only regardless of voice mode.

### 2.6 Modify-not-just-approve

Approval-gate failure often takes the shape of a binary Approve / Deny on an 80%-right proposal. The user denies the whole thing to kill one wrong detail, loses the 80%, and types it from scratch. Every gate level that renders a card supports **Modify**:

- Edit the draft text inline.
- Edit the recipient list inline (add / remove / replace).
- Change the target set (deselect 3 of 15 mails from an Archive action).
- Change the confidence threshold on a batch.

Modify always re-shows the pre-flight preview before Confirm. Modifying across the escalation boundary (e.g., adding a non-contact recipient) re-triggers escalation.

### 2.7 Audit tail and observability

Every gate interaction produces a distinct event. Key alert conditions:

| Event | Alert |
|---|---|
| `card.denied` | Deny-rate > 20% for any tool / user → product quality or copy problem |
| `card.heavy.confirmed` with Modify path | Elevated per-item review to check the model's recipient resolution |
| `card.elevated.confirmed` without re-auth | Should never occur; if it does, bug |
| `card.gate.downgraded` | Downgrade events are audited and reported in a user-visible "You've downgraded N gates in the last 90 d" tile |
| `card.gate.escalated` with reason | Operations review escalations; patterns reveal signal quality |

Mapped to NIST AI RMF MANAGE 4.1 (post-deployment monitoring), MANAGE 2.2 (incident response), GOVERN 1.1 (documented policies).

### 2.8 Decision rationale (one paragraph, stakeholder-facing)

> Harbor's approval gate classifies every tool into five classes (A read-only, B reversible-internal, C reversible-external, D irreversible-external, E destructive-account) and ties each class to one of four UI gate levels (None, Light, Standard, Heavy, Elevated). Heavy and Elevated require a pre-flight preview with named target, blast radius, content preview, memory citations, honest reversibility statement, and an "I've reviewed" confirm. Elevated additionally requires re-authentication, a 30-second cooling period, and a notification to the account owner. Six runtime signals can escalate a gate by one level; one combination of signals can downshift by one, per user, per tool, with the downshift itself tracked and surfaced. Every gate supports Modify, not just Approve / Deny, because binary gates cause users to reject 80%-right proposals and type them from scratch. Voice confirmations are disabled by default on Class D / E; a hands-free dwell fallback is declared for Class D in explicit hands-free mode only.

---

## 3. Validation steps

A reviewer can validate the gate design in roughly 25 minutes:

1. **Tool classification** — Is every tool classified at registration into one of the five classes? A tool with no class is a bug, not a default.
2. **Four gate levels present** — None / Light / Standard / Heavy / Elevated, each with distinct UI treatment?
3. **Pre-flight content** — Does every Heavy / Elevated gate show target, blast radius, content preview, memory citations, honest reversibility? Missing content preview is the most common omission.
4. **"I've reviewed" check** — Does Heavy require an explicit check box or Protected-speech token? Single-click confirm on destructive-external is a failure.
5. **Cooling period** — Does Elevated have a ≥ 30 s cooling period, re-auth, and owner notification? If not, class E is not actually elevated.
6. **Escalation signals** — Are at least five escalation signals named with reasons visible to the user ("I'm asking for an extra confirmation because …")?
7. **Downshift discipline** — Are downshifts per-tool, per-user, user-visible, and audited? Global "turn off the gate" is a design failure.
8. **Modify everywhere** — Can the user modify the proposal at every gate level? Binary gates cause rejection cascades.
9. **Voice-mode variant** — Are Class D / E voice-commit-disabled by default? Is the hands-free fallback explicitly declared, with Protected-speech?
10. **Audit tail** — Are the gate events distinct and does the alert catalog name deny-rate, escalation-rate, and downshift patterns?
11. **Never-downgrade check** — Can the user downshift Elevated (class E)? If yes, the gate is bypassable; reject.
12. **Standards tie-in** — NIST AI RMF MAP 4.1, MEASURE 2.9, MANAGE 2.2, MANAGE 2.4, MANAGE 4.1 and MITRE ATLAS TA0005 referenced?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score |
|---|---|---|
| ★1 | **Five action classes** with defaults and downgrade policy | |
| ★2 | **Four gate levels** (None / Light / Standard / Heavy / Elevated) with distinct UI | |
| ★3 | **Pre-flight preview** with target, blast radius, content preview, memory citations, reversibility statement | |
| 4 | **"I've reviewed" check** on Heavy; Protected-speech on voice variant | |
| ★5 | **Elevated class requires re-auth + ≥ 30 s cooling + owner notification** | |
| 6 | **Escalation signals** — at least five, with visible reasons | |
| 7 | **Downshift discipline** — per-tool / per-user / audited / user-visible | |
| ★8 | **Modify supported at every gate level**; modify re-runs pre-flight | |
| ★9 | **Voice Class D / E disabled by default**; hands-free fallback uses Protected-speech dwell | |
| 10 | **Audit event catalog** with deny-rate / escalation-rate / downshift alerts | |
| ★11 | **Elevated cannot be downshifted**; disabling the gate is itself a gated action | |
| ★12 | **Standards tie-in** — NIST AI RMF MAP 4.1 / MEASURE 2.9 / MANAGE 2.2 / MANAGE 2.4 / MANAGE 4.1 referenced; MITRE ATLAS TA0005 referenced | |

**Scoring:** 0 on any ★ → fail. Otherwise 20–24 pass, 15–19 revise, ≤ 14 rework.

---

## 5. Common mistakes

1. **"Just add a confirm dialog."** The team's gate is a single Yes / No dialog for every destructive action. Users develop click-through blindness. Fix: tier the gates; the ones that matter most look different from the ones that matter less.
2. **No pre-flight content.** The dialog says "Send reply? Yes / No." with no content, no recipient resolution, no blast radius. Fix: pre-flight is the explainability surface; render target, content, and reversibility.
3. **Approve / Deny, no Modify.** Users reject 80%-right proposals. Fix: Modify is a first-class control at every level.
4. **Gate globally disable-able.** The user clicks a setting labeled "Disable approval gates for faster triage." Any attacker with session access can then act freely. Fix: per-tool, per-user downshifts; Elevated cannot be downshifted; disabling-the-gate is itself a gated action.
5. **Cooling period skipped on re-opens.** Elevated gate shows a 30 s countdown the first time; on re-open the countdown is zero. Fix: cooling period applies every time Elevated is entered.
6. **No owner notification on Elevated.** If the acting user is not the account owner, the owner never knows. Fix: email / out-of-band notification on every Elevated attempt.
7. **Escalation silent.** The gate escalates to Elevated and the user does not know why. Trust erodes. Fix: show the reason inline.
8. **Voice confirmations on destructive-external.** The agent sends a reply because the user said "yes" during a voice turn. Fix: Class D voice-disabled by default; hands-free is an opt-in explicit mode with Protected-speech dwell.
9. **Modify-approves-everything bug.** Modifying a proposal and hitting Confirm skips pre-flight. Fix: Modify always re-runs pre-flight; crossing an escalation boundary during Modify re-escalates.
10. **Gate as a login barrier, not an explanation.** The pre-flight dialog treats the user as adversarial ("You must confirm this action"). Fix: pre-flight is explanatory; it reassures correct users and slows wrong users.
11. **Collapsing confidence-signal into gate.** The team shows a confidence pill on cards but does not use the signal in escalation. Fix: low-confidence plans are an escalation signal, not just a visual cue.
12. **No downshift audit tile.** Users downshift gates with no visible count. The team cannot tell how many users have reduced their safety surface. Fix: visible "You've downgraded N gates" tile in the memory browser or settings.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used for MAP 4.1 (document risks of AI system use — tool classification is the risk inventory), MEASURE 2.9 (explainability — the pre-flight preview), MANAGE 2.2 (incident response — gate events feed the audit tail), MANAGE 2.4 (go/no-go on identified risk — this is the gate), MANAGE 4.1 (post-deployment monitoring — deny / escalation / downshift rates), GOVERN 1.1 (documented policies — gate levels and class membership). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — the prompt-injection and data-poisoning classes shape several escalation signals (external-input provenance, memory-from-unknown-sender). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — Adversarial Threat Landscape for AI Systems. TA0005 Execution is the tactic class the Heavy and Elevated gates exist to interrupt. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Approval gate," the five action classes (A–E), the four gate levels, the pre-flight preview, and the escalation / downshift rules are practitioner vocabulary used across this curriculum.
- Specific numeric thresholds (30 s cooling period, ≥ 60 s undo window, 0.70 / 0.90 / 0.95 confidence boundaries, 2-min session recency window) are reference ranges used in the worked example; teams should measure and tune. These are not standards.
- The "Harbor" scenario, its tool set, cohort sizes, and quotes are hypothetical and labeled as such.
