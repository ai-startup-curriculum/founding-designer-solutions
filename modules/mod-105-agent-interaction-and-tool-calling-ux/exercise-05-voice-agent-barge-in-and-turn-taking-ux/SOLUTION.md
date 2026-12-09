# exercise-05: Voice-Agent Barge-In and Turn-Taking UX — Reference Solution

## 1. Solution overview

Voice-agent UX fails in a different place than chat-agent UX. Chat fails on information hierarchy; voice fails on *time*. A voice agent that speaks over the user, cannot be interrupted, or sits in awkward silence loses trust in two or three turns regardless of how good its answers are. Two mechanics dominate that failure mode: **barge-in** (the user talking over or cutting off the agent) and **turn-taking** (who holds the floor, how it is yielded, how silence is interpreted).

This exercise asks a founding designer to design a voice-agent barge-in and turn-taking system: the state model, the visual and audio feedback, the latency budget, and the accessibility and privacy controls. The solution walks through five passes — *Turn model*, *Barge-in behavior*, *Latency budget*, *Visual and audio feedback*, *Accessibility, privacy, and tool-call surfaces* — lands on a concrete design for Harbor's optional voice mode (hands-free triage in a car), and provides a rubric.

Worked example continues with **Harbor**. Harbor adds a hands-free voice mode so founders can triage mail while driving or walking. All latency numbers, cohort sizes, and quotes in the worked example are hypothetical and labeled as such.

Governance ties: NIST AI RMF MAP 1.1 (context of use — hands-free is a safety-relevant deployment), MEASURE 2.6 (safety), MEASURE 2.9 (explainability — audio equivalents of the Why slot), MANAGE 2.2 (incident response — mis-triggered destructive actions on voice input), and MANAGE 4.1 (post-deployment monitoring — barge-in-rate and silence-rate as quality signals). OWASP ML Security Top 10 (ML08 Model Skewing in the acoustic-adversarial sense) and MITRE ATLAS TA0043 / TA0005 (audio prompt injection via background speech) apply.

---

## 2. Worked answer or implementation — Harbor's voice mode

### 2.1 Pass 1 — Turn model

The turn model is the state machine that governs who holds the floor. Harbor's six turn states:

| # | State | Who holds the floor | How it entered | How it leaves |
|---|---|---|---|---|
| 1 | **Listening** | User | Wake word / mic-tap / end of agent turn | VAD-detected end-of-speech or wake-sleep timeout |
| 2 | **Thinking** | Neither — gap | End-of-user-speech | Agent begins to speak or asks a clarifying question |
| 3 | **Speaking** | Agent | End of Thinking | End of utterance / barge-in / user wake |
| 4 | **Executing** | Agent (but silent) | Agent is calling a tool mid-turn | Tool returns, resume Speaking |
| 5 | **Awaiting-confirmation** | User | Agent proposed a high-impact action (exercise-06 gate) | Explicit user "yes / no / modify" |
| 6 | **Idle** | Neither | Explicit end / long silence / wake expired | Wake word / tap |

Rule: there is always exactly one state. Dual states ("listening while speaking" without barge-in logic) are the pattern that produces the common voice-agent failure of the agent reacting to its own voice.

### 2.2 Pass 2 — Barge-in behavior

Barge-in is the user speaking while the agent is in Speaking state. Three barge-in policies, chosen per action class:

| Policy | When | Behavior |
|---|---|---|
| **Soft barge-in** | Agent is narrating status, summarizing, or chatting | On user speech onset (via voice activity detection), agent duck-volumes, waits 250 ms to confirm the user actually started speaking (not a cough / passing noise), then stops and transitions to Listening |
| **Hard barge-in** | Agent is reading long content (a draft, a digest) | On user speech onset, agent stops immediately at the next phrase boundary (within 150 ms); the full remaining content stays accessible in chat / canvas |
| **Protected speech** | Agent is reading a confirmation of a high-impact action ("I'm about to send a reply to Sequoia — say 'confirm' or 'cancel'") | Agent is not interruptible except by the exact tokens "confirm," "cancel," or "stop"; other speech is treated as ambient and does not stop the agent |

The three policies are declared per utterance class in the content model; no utterance is "barge-in-maybe." A Protected-speech utterance always carries an audio earcon at start and a visible ring color change so the user is not surprised.

**Technical dependencies named, not solved:** barge-in requires acoustic echo cancellation (so agent audio is not heard as user speech) and voice activity detection with a short false-positive window. These are backend concerns; the UX contract is that the system treats the user's speech onset as "within 250 ms, we have yielded."

### 2.3 Pass 3 — Latency budget

Latency budget is the discipline that keeps voice feeling human. Reference numbers (practitioner guidance, not standard):

| Boundary | Target | Fail threshold | Treatment at fail |
|---|---|---|---|
| End-of-user-speech → agent audio onset | ≤ 800 ms | > 1500 ms | Interim audio feedback ("let me look at that" filler) |
| Barge-in detected → agent stops | ≤ 250 ms (soft), ≤ 150 ms (hard) | > 400 ms | Audible "cut-off" earcon so the user knows the barge-in registered even if audio linger occurs |
| Tool call mid-turn → audio resume | ≤ 1200 ms | > 3000 ms | "One second, I'm checking Gmail" filler, then audio resume |
| Wake word → mic active | ≤ 300 ms | > 600 ms | Visible ring pulse + light tone the moment wake registers (even if mic audio lags) |

Rule: when a latency boundary is at risk of failing, emit a short, honest audio cue. Dead air past 1.5 s is the worst voice-UX failure; a two-word filler is preferable. Fillers are a short closed vocabulary (not generative) so the user learns them.

### 2.4 Pass 4 — Visual and audio feedback

Voice is multimodal in practice: the phone / speaker / dashboard has a screen or an LED. The feedback system uses both.

**Visual (phone / dashboard screen):**

- **Ring indicator:** colored, animated ring around a center icon. Four colors / animations tied to turn state:
  - Listening — slow pulse, cool color (e.g. blue).
  - Thinking — spinner, muted color (e.g. grey).
  - Speaking — steady fill, warm color (e.g. amber).
  - Awaiting-confirmation — solid plus static halo, attention color (e.g. red / amber-outline).
- **Live caption pane** (optional, accessibility-first): what the agent is saying, word-level, with the agent's name chip at head. Also shows a transcript of what the user said in the last turn (editable to correct ASR). See 2.5.
- **Tool-call chip strip:** the horizontal strip of exercise-02 cards, scoped to this conversation. Taps open the full card.

**Audio:**

- **Three earcons, not more:** start-of-listening (soft chime), barge-in-accepted (short cut tone), agent-finished-with-answer (two-note descent). Keep a tiny vocabulary so the user recognizes them.
- **Protected-speech open and close** carry their own earcon so the user knows "my next words mean yes or no, not chat."
- **Voice design**: one agent voice, consistent across sessions; no auto-selection by user accent (accessibility and bias risk).

### 2.5 Pass 5 — Accessibility, privacy, and tool-call surfaces

**Accessibility:**

- Live captions are available on all voice sessions, not only on request. The caption pane is the primary surface for users who cannot hear agent audio and a fallback for users in noisy environments.
- "Repeat" is a declared command, a tappable button, and respected mid-protected-speech.
- Rate of speech is a per-user setting with +/- control; default is conversational.
- No voice-only features (every voice capability has a visual / tap equivalent in the chat-plus-canvas surface).
- Wake word has an off switch; mic can be set to tap-only mode for users who do not want always-on listening.

**Privacy:**

- Mic indicator (OS-level + in-app ring) is never fully hidden. When Harbor is Listening or Executing-with-mic-open, the ring is visible.
- A conversation is written to the Run (exercise-03) exactly as any chat Run; raw audio retention is explicitly configurable per user (default: delete after 24 h; opt-in 30 d for ASR improvement, no retention beyond 30 d).
- "Ambient speech near the user" (overheard conversations captured during VAD) does not enter the transcript; only user-directed speech after wake / tap does. An inadvertent capture is a tracked incident class.

**Tool-call surfaces in voice:**

- Voice turns that call a tool emit a visible tool-call card on the phone / dashboard screen; audio summarizes the card ("Labeled 12 mails as vendor-digest and archived them. Three were kept for your review.").
- **High-impact actions (exercise-06)** cannot be committed on voice-only confirmation unless the user has explicitly enabled "voice commit" and the action class allows it. Default for destructive / external-facing actions: the voice turn transitions to Awaiting-confirmation with Protected-speech ("say 'confirm' to send, or review on screen") AND requires the screen confirmation to also be tapped — a two-channel confirmation. In a hands-free context (driving), the two-channel is replaced by a longer voice dwell ("Harbor is going to send. Say 'confirm now' within 5 seconds or I will cancel.") — see exercise-06 for the full gate.
- **No voice-only account-destructive actions.** Deleting memory, changing billing, or deleting an account are voice-disabled by policy; voice can begin the action but completion requires the screen.

**Prompt-injection and acoustic-adversarial surface:**

- Harbor's agent reads mail content aloud only when the user asks; it does not act on instructions found inside mail content, regardless of the voice channel.
- Ambient speech from other speakers (TV, radio, bystander) is a known attack surface. Mitigations named, not solved:
  - Voice-ID (speaker verification) is an opt-in for destructive-action confirmations.
  - Protected-speech requires speech with a confidence threshold on the registered speaker; low-confidence speech falls back to screen confirmation.

### 2.6 Observability and audit

Distinct events: `turn.listening.started`, `turn.speaking.started`, `turn.bargein.detected`, `turn.bargein.stopped`, `turn.silence.timeout`, `turn.filler.emitted`, `turn.protected.opened`, `turn.protected.resolved`, `turn.awaiting.confirmation`, `turn.confirmation.received`, `turn.voice.commit.attempted`, `turn.ambient.captured.suspected`.

Alert conditions:

- Barge-in rate > 25% of agent utterances → agent is talking too long; shorten responses.
- Silence-timeout rate > 10% → wake / VAD is mis-tuned.
- Filler-emitted rate > 15% → latency SLOs are missed; this is a performance regression, not a UX issue.
- `turn.ambient.captured.suspected` > 0 in a session → incident class, review.

Mapped to NIST AI RMF MANAGE 4.1 and MANAGE 2.2.

### 2.7 Decision rationale (one paragraph, stakeholder-facing)

> Harbor's voice mode runs on an explicit six-state turn model and three declared barge-in policies — soft (chat-class content), hard (long read-aloud content), and protected (high-impact confirmation). Latency has a stated budget per boundary, with honest short fillers when the budget is at risk; dead air past 1.5 s is the worst failure mode and is treated as one. Multimodal feedback (ring indicator, captions, earcons) keeps the user oriented in time. High-impact actions in voice are never committed on voice alone by default; they require two-channel confirmation (voice + tap), with a hands-free fallback that uses a longer voice dwell. Privacy defaults to short audio retention with explicit opt-in to extend; voice-only account-destructive actions are policy-disabled. Acoustic-adversarial risk is acknowledged — ambient speech can be adversarial — and mitigated with opt-in voice-ID on protected speech and a confidence-threshold fallback to screen.

---

## 3. Validation steps

A reviewer can validate the voice turn-taking design in roughly 30 minutes:

1. **Turn-state exclusivity** — Is there always exactly one state? Dual-state designs that "listen while speaking" without echo cancellation are the pattern that makes agents react to themselves.
2. **Three barge-in policies** — Is each utterance class assigned Soft / Hard / Protected? A design that is "barge-in on everything" is missing the Protected class; a design that is "never barge-in" is making users wait.
3. **Latency budget** — Are explicit targets (ms) set for end-of-user → agent, barge-in → stop, tool → resume, wake → mic? Without numeric targets, there is no regression gate.
4. **Filler policy** — Is there a short closed vocabulary of filler phrases, used only when latency is at risk?
5. **Multimodal feedback** — Is there a ring indicator with four distinct state treatments, live captions, and a tool-call chip strip on the screen?
6. **Earcon count** — Are earcons at most four and consistent across sessions? More earcons become background noise.
7. **Accessibility test** — Are captions default-available, rate-of-speech user-adjustable, wake-word disable-able, and every voice capability reachable visually? A voice product that is voice-only is an accessibility failure.
8. **High-impact policy** — Are destructive / external-facing actions required to pass two-channel confirmation by default, with a declared hands-free fallback?
9. **Privacy test** — Is mic indicator always visible when hot; is audio retention default-short with opt-in to extend; are voice-only account-destructive actions disabled?
10. **Acoustic-adversarial test** — Is ambient-speech risk acknowledged with at least one UX mitigation (voice-ID opt-in, confidence-threshold fallback)?
11. **Observability test** — Are the 12 turn events named with alert conditions?
12. **Standards tie-in** — NIST AI RMF MAP 1.1, MEASURE 2.6, MANAGE 2.2, MANAGE 4.1 and MITRE ATLAS TA0043 / TA0005 referenced?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score |
|---|---|---|
| ★1 | **Explicit turn-state model** with exactly one state at a time | |
| ★2 | **Three declared barge-in policies** (Soft / Hard / Protected) with utterance classes mapped | |
| ★3 | **Latency budget** with ms targets and fail thresholds for at least four boundaries | |
| 4 | **Honest filler policy** — small closed vocabulary, used only when latency is at risk | |
| 5 | **Multimodal feedback** — ring indicator with four states, live captions, tool-call chip strip | |
| 6 | **Earcon discipline** — ≤ 4 earcons, consistent meaning | |
| ★7 | **Accessibility floor** — captions default, rate adjustable, wake-off available, every voice feature reachable visually | |
| ★8 | **High-impact confirmation** — two-channel by default; declared hands-free fallback with dwell | |
| 9 | **Privacy defaults** — mic indicator hot; short audio retention default; voice-disabled account-destructive actions | |
| 10 | **Acoustic-adversarial mitigations** — at least one UX surface (voice-ID opt-in, confidence fallback) | |
| 11 | **Observability event catalog** with alert conditions on barge-in / silence / filler / ambient | |
| ★12 | **Standards tie-in** — NIST AI RMF MAP 1.1 / MEASURE 2.6 / MANAGE 2.2 / MANAGE 4.1 referenced; MITRE ATLAS TA0043 / TA0005 referenced | |

**Scoring:** 0 on any ★ → fail. Otherwise 20–24 pass, 15–19 revise, ≤ 14 rework.

---

## 5. Common mistakes

1. **No barge-in at all.** The agent finishes every sentence. Users feel ignored and stop talking back. Fix: Soft barge-in on chat-class utterances is table stakes.
2. **Barge-in everywhere.** The agent cannot hold a high-stakes confirmation; the user's cough cancels the send. Fix: the Protected-speech class for high-impact confirmations.
3. **No latency budget.** The team ships with vibes; a production regression that doubles end-of-user latency ships unnoticed because there is no numeric gate. Fix: targets per boundary; alert when exceeded.
4. **Fillers hallucinated.** The agent emits novel filler each turn ("um, let me think about that in a new way"). Users notice; the illusion of a cooperating voice breaks. Fix: short closed vocabulary.
5. **No earcons.** Users don't know when the mic opened, when the barge-in registered, or when the agent is done. Fix: three to four consistent earcons.
6. **Visual-only or voice-only design.** The team ships voice as a replacement for the screen, with no screen fallback, or vice versa. Fix: multimodal as a design floor; every capability reachable in both channels.
7. **Voice-only commit on destructive actions.** The agent sends a reply because the user said "yes" when the TV said something. Fix: two-channel confirmation by default; opt-in voice-commit per class.
8. **Mic hidden.** The ring is not visible, the OS mic icon is hidden; users forget the mic is open. Fix: never hide the mic indicator.
9. **Auto-selected voice.** The agent switches accent based on the user's speech patterns. This is a bias risk and a consistency bug. Fix: one agent voice, user-selectable from a list.
10. **No handling for ambient speech.** The agent acts on background speech as if it is the user. Fix: voice-ID opt-in; confidence-threshold fallback; `turn.ambient.captured.suspected` as a tracked event.
11. **Captions treated as an accessibility add-on, not default.** Captions ship late and are opt-in. Fix: captions default on; they are the second channel, not an afterthought.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used for MAP 1.1 (context of use — hands-free is a safety-relevant context), MEASURE 2.6 (safety), MEASURE 2.9 (explainability — audio equivalents of the Why slot on cards), MANAGE 2.2 (incident response — mis-triggered destructive actions), MANAGE 4.1 (post-deployment monitoring — barge-in / silence / filler rates). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — referenced for ML08 Model Skewing in the acoustic-adversarial sense (adversary speech in the acoustic input). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — Adversarial Threat Landscape for AI Systems. TA0043 Reconnaissance and TA0005 Execution map to audio-prompt-injection via ambient speech. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Turn state," "Soft / Hard / Protected barge-in," "latency budget," and the 12 turn event names are practitioner vocabulary used across this curriculum.
- Specific ms targets (800 / 1500, 150 / 250, 300 / 600) are reference ranges from practitioner sources; teams should measure their own and tune. All numeric values here are reference, not benchmark.
- The "Harbor" scenario, its hands-free car use case, cohort sizes, and quotes are hypothetical and labeled as such.
