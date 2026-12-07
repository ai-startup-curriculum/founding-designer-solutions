# exercise-04: Streaming, Skeleton, and Cancel UX — Reference Solution

## 1. Solution overview

The time between "user asked" and "user has an actionable answer" is where most of an AI product's perceived quality lives. Three UX surfaces govern it: **skeleton** (shape before content exists), **streaming** (content as it becomes available, with visible mutability), and **cancel** (control to stop an in-flight generation before it completes). All three are independently cheap and independently load-bearing; most products get one right and skip the other two.

This solution specifies a streaming / skeleton / cancel system as a single state machine, with:

- Six interaction states (Idle → Submitted → Pending → Streaming → Finalizing → Done, plus Canceled and Failed branches).
- Three UI treatments per state, including accessibility behavior, screen-reader announcements, and motion / reduce-motion rules.
- A cancel policy that defines what cancel *does* in the backend (stop streaming, abort tool call, release the model slot, surface a partial result), not just what the button looks like.
- A worked example on the hypothetical **Harbor** assistant for two tasks: (a) streaming summary of a long email thread, (b) agentic draft-and-send with an in-flight tool call that must be revocable.

Standards ties: NIST AI RMF MEASURE 2.9 (explainability / interpretability — streaming is the real-time face of "visibility of system status" for AI), MANAGE 2.2 (incident response — cancel is the user-facing incident control), GOVERN 1.1 (documentation — cancel semantics must be in the system card). WAI-ARIA live-region guidance informs the accessibility treatments.

Worked example scenario: **Harbor** inbox-triage product; all timings, bandwidths, and metrics in the worked example are hypothetical.

---

## 2. Worked answer or implementation

### 2.1 State machine

```
Idle
  └─ user submits →
Submitted (optimistic, request not yet acknowledged)
  └─ server acks →
Pending (request accepted, no tokens yet)
  └─ first token arrives →
Streaming (tokens arriving, output mutating)
  ├─ stream ends naturally → Finalizing → Done
  ├─ user cancels            → Canceled (with partial result preserved)
  └─ server / network fails  → Failed (with retry affordance)
```

**State semantics:**

| State | User sees | System does | Max duration before next state |
|---|---|---|---|
| Submitted | Immediate acknowledgment (button becomes "Cancel") | Request posted | ≤ 1s to Pending or Failed |
| Pending | Skeleton / loading affordance | Awaiting first token | Target budget — e.g., ≤ 3s for chat; ≤ 10s for long jobs |
| Streaming | Tokens appearing, output region marked mutable | Rendering stream | Natural stream duration |
| Finalizing | "Finishing" or equivalent | Running post-stream passes: safety filter, citation extraction, formatting | ≤ 2s typical |
| Done | Normal output, no mutability indicator | — | — |
| Canceled | Partial result shown, labeled as partial | Stream aborted, tool calls revoked, model slot released | — |
| Failed | Honest error + retry | Error logged, rollback | — |

### 2.2 Skeleton treatment (Pending)

- **Shape over spinner**: a skeleton shows the *shape* the output will take (number of paragraphs, approximate length, presence of a header, presence of citations) when the shape is predictable. A spinner is the fallback when the shape is not predictable.
- **Progressive skeleton**: if the system can compute partial information before the first token (e.g., "will retrieve 3 sources"), the skeleton shows that information immediately — a header area with "Sources: 3" and placeholder rows.
- **Time signaling**: at the pending budget (e.g., 3s for chat, 10s for long jobs) the UI escalates — from the skeleton to an explicit "Still working — this is a longer thread than usual" signal with an estimated remaining time if available.
- **Reduce-motion**: the skeleton shimmer is replaced with a static placeholder when `prefers-reduced-motion: reduce` is set.
- **Accessibility**: `role="status"` with `aria-live="polite"`; announces "Harbor is thinking about your reply" once, not every second.
- **Anti-pattern**: a plain "Loading…" string in the middle of the output area is worse than a well-shaped skeleton and worse than no skeleton at all — it tells the user nothing about shape or length.

### 2.3 Streaming treatment

- **Mutable region marker**: the region where tokens are landing is visually distinguished from finalized text — a soft left border, a subtle background tint, or a trailing caret cursor. The marker is removed the moment the stream ends.
- **No reflow surprises**: streamed output grows downward; existing text does not re-flow sideways as new tokens arrive. If the model mid-stream decides to prepend a header, the header lands at the final position only after Finalizing; mid-stream edits are not applied to already-rendered text unless the edit is additive.
- **Entity and citation markers during stream**: if the detection pipeline (see exercise-03) runs post-stream, entity / citation markers do **not** appear until Finalizing — otherwise they flicker. If detection runs incrementally, markers appear only when their confidence is stable (post-sentence, not per token).
- **Autoscroll behavior**: the viewport follows the streaming caret *only if* the user has not manually scrolled. The moment the user scrolls back to read, autoscroll stops and a small "New output below — tap to resume" affordance appears at the bottom.
- **Accessibility — live regions**: the streaming region is **not** a continuously-announced `aria-live="assertive"` region (that would spam a screen reader with every token). Instead, announce on sentence boundaries or at a throttled cadence (e.g., every ~250–500ms) via a separate `aria-live="polite"` region, with a "stream complete" announcement at Done.
- **Reduce-motion**: the trailing caret and any token-fade-in animation are replaced with instant text when `prefers-reduced-motion: reduce`.
- **Anti-pattern**: streaming text *and* showing a spinner at the same time. The streaming itself is the indicator — the spinner competes with it.

### 2.4 Cancel policy — what Cancel actually does

Cancel is both a UI control and a set of backend contracts. If the backend does not implement them, the button is a lie.

- **The Cancel control is always available during Submitted, Pending, Streaming, and (for agentic tasks) during Finalizing when tool calls are in-flight.**
- **UI**: the submit control switches to "Cancel" — not a secondary control, the same slot, to prevent the user accidentally submitting a new request while trying to stop the old one. Keyboard: Escape.
- **Backend contracts**:
  1. **Stream abort**: the HTTP connection / SSE stream is closed; the model's output is discarded.
  2. **Tool-call revocation**: any in-flight tool call initiated by the model (send mail, write file, call API) is sent an explicit abort / rollback signal. The policy must specify which tool calls are revocable (write file: sometimes; send mail: no — that is irrevocable the moment the send succeeds, so the UI must *gate* sends behind an explicit user confirm, see exercise-02 T7).
  3. **Model-slot release**: the GPU / API slot held by this user is released so other requests do not queue.
  4. **Partial preservation**: tokens received before cancel are preserved in the UI, labeled "Canceled — partial result." The user chose to stop; they still get what arrived.
- **Cancel vs. Stop vs. Revoke** (be consistent in vocabulary):
  - *Cancel*: stop a pending or streaming output (Submitted / Pending / Streaming states).
  - *Stop*: synonym of Cancel but used when applied to agentic actions in flight (used in exercise-05 for refusal; here for a mid-stream agent stop).
  - *Revoke*: undo an action that has *already been taken* (within a reversibility window). Revoke is not a streaming control; it is a post-Done control.
- **Accessibility**: Cancel is reachable without a pointer; the Escape key is bound for keyboard users; the control is announced on focus.
- **Anti-pattern**: a Cancel button that only hides the UI but leaves the backend generating and the model slot held. Users learn the button is a lie and stop trusting it; costs balloon because nothing was actually canceled.

### 2.5 Timing budgets (hypothetical defaults — tune per product)

| Task shape | Submitted budget | Pending budget (first token) | Streaming budget (completion) | Cancel budget (ack) |
|---|---|---|---|---|
| Chat reply (Harbor suggested draft) | 300ms | 3s | 10s | 300ms |
| Long summary (daily digest) | 300ms | 10s | 60s | 1s |
| Agentic action (send reply with tool call) | 300ms | 5s | 20s | 1s + tool-revoke ack ≤ 3s |

- "Budget" means: if the state does not progress within the budget, escalate to the user. Escalate means show a specific signal (extended skeleton, time estimate, "this is taking longer than usual, do you want to keep waiting"), not silence.
- Budgets are measured and tracked post-ship; Pending > budget is the single most predictive signal of a user canceling.

### 2.6 Worked example 1 — Harbor streams a digest summary

Context: the user opens the Other-bucket digest for a day where 42 mails need summarizing. The digest is retrieval-grounded (one source per mail).

- **Submitted (user opens digest)**: the Submit control (in this case the digest expand itself) acknowledges instantly; a skeleton appears.
- **Pending (≤ 10s)**: skeleton shows "Summarizing 42 mails — 3 are high-signal" — the system knows the input shape already, so the skeleton reveals the shape. A static placeholder for each summary row.
- **Streaming**: summaries stream in, one row at a time. Each row has a left-border mutable marker that disappears when its sentence completes. The citation footnote markers appear per-row only after the row finishes, not during streaming (prevents flicker).
- **Finalizing (≤ 2s)**: entity grounding checks run post-stream; the trust strip at the top updates from "3 sources used · ? entities unsourced" to the final counts.
- **Done**: mutable markers removed; the digest is static and inspectable.
- **Cancel** (user hits Escape mid-stream): stream closed, model slot released. The digest shows "Canceled — summarized 19 of 42." A "Resume" affordance appears; it starts a fresh job rather than resuming the exact same state, which is the honest behavior.

### 2.7 Worked example 2 — Harbor drafts and sends a reply with an in-flight tool call

Context: the user clicks "draft reply," then after the stream completes, clicks "Send" — which triggers a tool call to the Gmail send API.

- **Draft stream**: identical to Example 1 — skeleton (with "drafted from this thread + your prior replies" shape hint), streaming with mutable region, Finalizing runs the entity grounding and conflict check from exercise-03, Done.
- **Send (new submit)**: the Send control enters Submitted (300ms acknowledgment). The UI shows "Sending…" with a Cancel control (not a progress bar — the send is a single atomic step, not a stream).
- **Pending**: Gmail API round-trip in flight. If latency exceeds 5s, UI escalates: "Gmail is slow — you can cancel or wait."
- **Cancel during Pending**: the system issues the tool-call-revoke signal. If Gmail has already accepted the send, revoke fails and the UI must honestly say so: "Gmail accepted this send before we could stop it — the message is on its way. You can still delete it from Sent within 30 seconds using Gmail Undo." This is honest because send is irreversible past the API boundary.
- **Done**: Send succeeded; UI confirms with sent-metadata (recipient, timestamp).
- **Failed**: Gmail returned an error; UI shows the error in plain language and offers Retry.

### 2.8 Decision rationale (stakeholder-facing paragraph)

> We specified streaming, skeleton, and cancel as one state machine with six states (Submitted, Pending, Streaming, Finalizing, Done, plus Canceled and Failed branches). The design chooses shape-over-spinner skeletons, a mutable-region marker during stream, throttled live-region announcements for screen readers, and a Cancel control that is wired to actual backend abort and tool-call revocation — not a UI placebo. The single most important rule in the system is that Cancel is never a lie: if the backend cannot stop a tool call, the UI says so instead of claiming it stopped. We deliberately picked throttled polite live regions over assertive per-token announcements because per-token announcements are unusable with a screen reader. We deliberately did not add a progress bar for token streams because "percent complete" is not a quantity the stream can honestly report; the mutable-region marker plus the skeleton's shape hint is more honest.

### 2.9 What this UX does **not** do (scope guard)

1. Does not promise a reliable ETA on streaming output. Models do not know when they will stop; any "N seconds remaining" shown would be a guess.
2. Does not pause-and-resume a stream mid-flight. Resume semantics are hard to get right and often hide costs; the honest alternative is Cancel + "Start over."
3. Does not replace undo (post-Done reversibility). Streaming cancel operates in the Submitted → Streaming window; Revoke operates after Done within a reversibility window. See exercise-02 T7 for the agentic action case.
4. Does not treat failures as transient without evidence. A Failed state offers Retry when retry is cheap and non-idempotent; it does not auto-retry silently (which would hide systematic failure from the user).

---

## 3. Validation steps

A reviewer validates a streaming / skeleton / cancel system in ~45 minutes:

1. **State machine completeness** — Does the design name all six states (Submitted, Pending, Streaming, Finalizing, Done, Canceled, Failed)? Designs that only have "loading" and "done" miss the states where failures and cancels happen.
2. **Budget test** — Are explicit timing budgets set for Submitted, Pending, and Streaming? Without budgets there is no definition of "slow."
3. **Escalation test** — When a budget is exceeded, does the UI *change* (extended skeleton, time estimate, "keep waiting?") rather than fail silently?
4. **Skeleton shape test** — Does the skeleton reveal shape when the system can compute it, falling back to a spinner only when shape is unknown?
5. **Mutable region test** — Is streaming output visually distinguished from final output while it is still mutating? The marker must disappear at Done.
6. **No reflow test** — Does streamed output grow downward only, with no mid-stream re-flow of already-rendered text?
7. **Cancel policy test** — Does the design specify the backend contracts Cancel invokes (stream abort, tool-call revocation, slot release, partial preservation), not only the button treatment?
8. **Cancel honesty test** — Does the design explicitly handle the case where the backend cannot actually cancel (e.g., irreversible send already dispatched)? If so, does the UI say so plainly rather than claim success?
9. **Accessibility — live region test** — Is streaming announced via throttled polite live regions, not assertive per-token announcements?
10. **Reduce-motion test** — Are shimmer, caret, and fade-in animations replaced with static alternatives when `prefers-reduced-motion: reduce` is set?
11. **Autoscroll test** — Does autoscroll pause when the user manually scrolls, with a "jump to bottom" affordance to resume?
12. **Vocabulary test** — Is Cancel vs. Stop vs. Revoke used consistently across the product?
13. **Standards tie-in test** — NIST AI RMF MEASURE 2.9 and MANAGE 2.2 / 4.1 referenced; ARIA live-region guidance referenced for accessibility behavior.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **All six states** (Submitted / Pending / Streaming / Finalizing / Done + Canceled / Failed) specified | |
| ★2 | **Timing budgets** set for Submitted, Pending, Streaming | |
| 3 | **Escalation signals** defined when a budget is exceeded | |
| 4 | **Skeleton reveals shape** when shape is known; spinner is the fallback | |
| ★5 | **Mutable-region marker** present during Streaming and removed at Done | |
| 6 | **No mid-stream re-flow** of already-rendered content | |
| ★7 | **Cancel policy** specifies backend contracts, not only UI | |
| ★8 | **Irreversible actions honest** — Cancel does not claim success when the action has already dispatched | |
| 9 | **Accessibility — throttled polite live regions**, not per-token assertive announcements | |
| 10 | **`prefers-reduced-motion` honored** for skeleton and streaming animations | |
| 11 | **Autoscroll pauses** on manual scroll; "jump to bottom" affordance provided | |
| 12 | **Cancel / Stop / Revoke** vocabulary consistent | |
| 13 | **Standards tie-in** — NIST AI RMF MEASURE 2.9 / MANAGE 2.2 referenced | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 21–26 pass, 15–20 revise, ≤ 14 rework.

---

## 5. Common mistakes

1. **"Loading…" as a skeleton.** A text label in the middle of the output region is not a skeleton. If the shape is known, show the shape; if it is unknown, show a spinner — a plain string signals neither.
2. **Spinner during streaming.** Streaming text is itself the indicator. A spinner running concurrently competes for attention and signals nothing new.
3. **Cancel that does not cancel.** The worst anti-pattern in the list. If the backend cannot abort the stream or revoke the tool call, the button is a lie; users learn and stop trusting it. The honest version: Cancel is wired or the control is removed.
4. **Per-token aria-live="assertive".** A screen-reader user hears every token as it arrives, which is unusable. Throttle to sentence boundaries or a cadence (~250–500ms), and use polite, not assertive.
5. **Autoscroll that overrides manual scroll.** Users who scroll back to read a sentence do not want to be yanked back to the stream. Pause autoscroll on manual scroll.
6. **Confidence / citation markers that flicker during stream.** Grounding markers rendered per token flash on and off as context grows. Render them post-sentence or at Finalizing.
7. **No partial preservation on cancel.** Dropping the partial result wastes the user's time. Preserve, label "Canceled — partial."
8. **Reflow surprises.** Streamed content that re-flows already-rendered text is disorienting. Stream downward; defer any structural edits to Finalizing.
9. **No `prefers-reduced-motion`.** Shimmers, trailing cursors, and fade-ins are motion; respect the OS setting.
10. **Vocabulary drift.** Cancel, Stop, Abort, Halt, Kill, Revoke — the product uses four of them. Pick three (Cancel / Stop / Revoke) and apply consistently.
11. **Silent failure.** A stream that ends without warning when the server disconnects looks indistinguishable from Done. Add a Failed state with explicit UI.
12. **Progress bars on token streams.** Models do not know how much output remains; percent-complete would be fiction. Prefer shape-skeleton + mutable marker.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used above for MEASURE 2.9 (explainability / interpretability — real-time visibility of system status for AI outputs), MANAGE 2.2 (incident response — Cancel is the user's incident control for an in-flight AI action), MANAGE 4.1 (post-deployment monitoring — budget measurements), GOVERN 1.1 (documentation — cancel semantics belong in the system card). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging ML-specific security risks. Referenced for the anti-pattern where failed cancel (tool calls that keep running after Cancel) widens the window for abuse. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems). Referenced for the model-mediated-action threat classes that the Cancel + tool-call-revocation contract is designed to contain. <https://atlas.mitre.org/>

### Accessibility guidance

- **WAI-ARIA Authoring Practices** — live-region and status-role conventions inform the throttled polite-announcement pattern used for streaming. <https://www.w3.org/WAI/ARIA/apg/>

### Local exercise context (practitioner, not official standard)

- "Submitted / Pending / Streaming / Finalizing / Done / Canceled / Failed" is the exercise's working state-machine vocabulary.
- Timing budgets (3s pending for chat, 10s for long jobs, etc.) are illustrative defaults and must be tuned to the specific product.
- The Harbor scenario and all metrics, latencies, and worked examples are hypothetical and labeled as such.
