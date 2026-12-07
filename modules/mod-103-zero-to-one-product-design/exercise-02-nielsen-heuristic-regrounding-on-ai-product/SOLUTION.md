# exercise-02: Nielsen Heuristic Re-grounding on an AI Product — Reference Solution

## 1. Solution overview

Nielsen's 10 usability heuristics were written in 1994 against deterministic desktop software. An AI product is different: it is probabilistic, it generates content, it takes initiative, and its "state" is partly a belief distribution over the user's intent. Applying the heuristics unchanged produces blind spots — for example, "visibility of system status" interpreted as a spinner says nothing about *confidence*; "error prevention" interpreted as form validation misses hallucination; "user control and freedom" interpreted as an Undo button does not cover revoking a tool call an agent already made.

This solution re-grounds each of Nielsen's 10 heuristics for an AI product. For each heuristic it produces:

1. The unchanged Nielsen definition (the thing we are re-grounding).
2. How the heuristic fails or is incomplete in an AI context.
3. A concrete AI-era restatement.
4. A concrete worked check against the hypothetical **Harbor** inbox-triage product from exercise-01.

A grading rubric and common-mistakes list follow.

Nielsen's 10 heuristics are a practitioner framework authored by Jakob Nielsen and maintained by Nielsen Norman Group at nngroup.com. Official-standard ties below are to NIST AI RMF (GOVERN / MAP / MEASURE), OWASP ML Security Top 10, and MITRE ATLAS.

---

## 2. Worked answer or implementation — ten heuristics re-grounded for Harbor

### H1. Visibility of system status

- **Nielsen (1994)**: The system should always keep users informed about what is going on, through appropriate feedback within reasonable time.
- **AI-era gap**: A spinner tells the user "something is happening" but not *what*, not *how confident the model is*, and not *whether the output is still being generated or is finalized*. In a generative or classification system, "status" is three things, not one: **process state** (idle / fetching / generating / streaming / done), **confidence** (how sure is the model about this specific output), and **grounding** (what inputs is this output based on).
- **AI-era restatement**: Surface process state, confidence, and grounding for every model output that will be acted on. Confidence must be expressed in a vocabulary the user understands (not a raw logit). Streaming outputs must show when they are still mutating vs. finalized.
- **Harbor check**: Each classified mail shows (a) a bucket chip ("Investor"), (b) a confidence treatment — bold chip above 0.85, outlined chip 0.70–0.85, question-mark chip below 0.70 — and (c) a "why" row listing the top 3 signals used. The digest shows a running "n mails summarized" counter while it builds. Pass.
- **Ties**: NIST AI RMF MEASURE 2.9 (explainability & interpretability).

### H2. Match between system and the real world

- **Nielsen (1994)**: The system should speak the users' language, with words, phrases, and concepts familiar to the user.
- **AI-era gap**: Two failure modes are specific to AI. First, models generate in *their* register ("I would be happy to assist you with that"), not the user's. Second, model error terminology leaks into the UI ("Rate limited," "Context window exceeded," "Tool call failed"), which is the AI system's internal language, not the user's.
- **AI-era restatement**: Both the generated content *and* the error / status vocabulary must match the user's real-world concepts and voice. Never surface internal AI infrastructure terms (tokens, logits, temperature, context, tool-call, embedding) in a user-facing surface without translation.
- **Harbor check**: Drafted replies learn from the user's sent-mail register. A "context length exceeded" error becomes "This thread is longer than Harbor can read in one pass — want to summarize the last 10 messages?" Pass.

### H3. User control and freedom

- **Nielsen (1994)**: Users often choose system functions by mistake and need a clearly marked "emergency exit" to leave the unwanted state. Support undo and redo.
- **AI-era gap**: Undo is harder when the AI has taken action in the world — sent a reply, made a tool call, moved a file, posted a message. "Undo" on a sent email is not possible. AI products often take initiative; the user did not "choose" the function at all.
- **AI-era restatement**: For every model-initiated action, offer three affordances: **preview** (see before commit), **undo** (reverse within the window where reversal is possible), and **revoke / stop** (halt an in-flight action, including streaming output and in-flight tool calls). Mark actions that are irreversible as such, visibly, before they happen.
- **Harbor check**: Drafted replies are always previewed, never auto-sent. Classification into Other bucket is undoable for 24 h before the digest sweeps it. A "Stop" control halts an in-flight model call. Irreversible actions (send, delete) require explicit user confirmation. Pass.
- **Ties**: NIST AI RMF MANAGE 2.2 (incident response); OWASP ML Top 10 — reversibility of model-driven actions is the practical control against auto-action from a compromised model path.

### H4. Consistency and standards

- **Nielsen (1994)**: Users should not have to wonder whether different words, situations, or actions mean the same thing. Follow platform conventions.
- **AI-era gap**: A model's output is non-deterministic; two users with the same prompt see different phrasings, two sessions by the same user see different phrasings. The *surface* is consistent but the *content* is not — which breaks learnability of the UI. Separately: AI-era conventions are still being established (chat vs. inspector, suggested-reply chips vs. inline, confidence treatments), and inconsistent use of them within a single product confuses users fast.
- **AI-era restatement**: Fix the *surface* conventions (where confidence is shown, what undo looks like, how citations are formatted, how streaming is indicated) even when the *content* is variable. Document them in the design system so every AI surface in the product reuses them.
- **Harbor check**: Confidence treatment is identical across inbox view, digest, and reply preview (chip style — bold / outlined / question-mark). "Why" row renders identically everywhere. Citations in the daily digest use the same format as citations under a drafted reply. Pass.

### H5. Error prevention

- **Nielsen (1994)**: Even better than good error messages is a careful design which prevents a problem from occurring in the first place.
- **AI-era gap**: Errors in AI products include hallucination, miscategorization at high confidence, prompt injection from untrusted content, PII leakage into prompts, and over-confident action in low-data regimes. None of these are form-validation errors; several are invisible to the user at the moment of error.
- **AI-era restatement**: Design the system so the common AI-era errors — (a) confident hallucination, (b) action on injected instructions, (c) PII leakage, (d) silent failure modes — have surface-level mitigations *before* they can harm. Use confirmations, confidence floors below which no action is taken, isolation of untrusted content, and explicit trust boundaries on input sources.
- **Harbor check**: Confidence below 0.70 → mail stays in "Needs your eyes," never routed to digest. External email content is treated as untrusted; its contents cannot trigger agent actions (tool calls) without explicit user command, which is the MITRE ATLAS mitigation posture for the Prompt Injection class of attacks. PII in sender address is redacted in operator-review logs. Pass.
- **Ties**: OWASP ML Security Top 10 — this is where the ML-specific risks (adversarial input, output manipulation, data poisoning) attach to UX decisions. MITRE ATLAS — the AI-system threat taxonomy that frames the attack surfaces a founding designer should refuse to open.

### H6. Recognition rather than recall

- **Nielsen (1994)**: Make objects, actions, and options visible. Users should not have to remember information from one part of the dialogue to another.
- **AI-era gap**: AI products often expose capability through text input ("just ask it anything"). This is pure recall — the user has to remember what the system can do, what its triggers are, what phrasings work. Prompt-driven products regress on this heuristic.
- **AI-era restatement**: Expose the system's *capabilities* and *limits* visibly. Prefer suggested affordances (chips, quick actions) over expecting the user to type the magic phrase. Make scope boundaries ("Harbor reads your Gmail inbox only — it does not see Calendar or Drive") visible at the point of use, not buried in docs.
- **Harbor check**: Reply affordance surfaces three suggested drafts as chips, not a blank "ask Harbor" box. Scope boundaries shown as a small "Harbor sees: Gmail inbox only" badge in header. Pass.

### H7. Flexibility and efficiency of use

- **Nielsen (1994)**: Accelerators — unseen by the novice user — may often speed up the interaction for the expert user.
- **AI-era gap**: AI products often provide no accelerators at all because "the AI figures it out." The expert user who runs the same triage pattern daily has no way to teach the system their shortcuts.
- **AI-era restatement**: Offer explicit accelerators — keyboard shortcuts, saved prompts, rules, pinned preferences — that bypass the model path when the user already knows what they want. Let experts turn off features they no longer need (auto-summarize, suggested replies).
- **Harbor check**: Keyboard shortcuts j/k/l to navigate, c to classify-and-move, r to reply. "Always route mail from this sender to Other" is a one-click user rule that bypasses the model path for repeat senders. Pass.

### H8. Aesthetic and minimalist design

- **Nielsen (1994)**: Dialogues should not contain information which is irrelevant or rarely needed.
- **AI-era gap**: AI products are pulled toward "show the reasoning" — confidence scores, citations, token counts, debug panes — which quickly becomes clutter. Separately: generated content is often verbose by default ("I would be happy to help…").
- **AI-era restatement**: Trim model output (strip filler and apology phrasing) and trim reasoning surfaces (progressive disclosure for "why," citations, and confidence). Default to concise; expand on explicit user demand.
- **Harbor check**: Default view shows bucket + sender + subject only. "Why" and confidence treatment collapse by default; expand on click. Drafted replies are post-processed to strip "As an AI…" / "Happy to help" phrasing. Pass.

### H9. Help users recognize, diagnose, and recover from errors

- **Nielsen (1994)**: Error messages should be expressed in plain language, precisely indicate the problem, and constructively suggest a solution.
- **AI-era gap**: AI failure often has no surfaced error at all (model confidently returns something wrong), or the error is opaque ("Model returned no response"). Recovery steps are rarely obvious — users do not know whether to retry, rephrase, give up, or escalate to a human.
- **AI-era restatement**: Classify AI failure into user-facing categories — low confidence, no result, unsafe-to-answer, rate-limited, external-source-unreachable — each with its own plain-language message *and* a concrete recovery action. For hallucination (confident-wrong), add a one-click "report wrong answer" path, because the user is the only diagnostic signal.
- **Harbor check**: Each failure class has a specific, plain-language treatment. "I'm not sure how to label this one — want to label it yourself?" for low confidence. "This mail looks like a phishing attempt and I won't act on its links — review it yourself" for injected-content detection. One-click "Harbor got this wrong" on every classification, feeding operator review and eval set. Pass.
- **Ties**: NIST AI RMF MEASURE 2.6 (safety), MANAGE 4.1 (post-deployment monitoring and user feedback loops).

### H10. Help and documentation

- **Nielsen (1994)**: Even though it is better if the system can be used without documentation, it may be necessary to provide help and documentation.
- **AI-era gap**: Documentation in AI products often documents the UI (buttons, screens) but not the model's *scope*, *limits*, *known failure modes*, or *data use*. Users do not know what Harbor does with their email data, how long outputs are retained, or whether the model learns from their corrections.
- **AI-era restatement**: Document, at the point of use, four AI-specific questions: *What can this system do? What can it not do? What data does it read and store? How often is it wrong and in what way?* A model card or system card, linked from the help surface, is the baseline artifact.
- **Harbor check**: A visible "About Harbor" pane answers: scope (Gmail inbox read, nothing else); known limits (3-label classifier, English only, no attachment reading); data handling (no model-training on user mail); error patterns (false Press as Investor is the dominant observed mistake). Linked model/system card. Pass.
- **Ties**: NIST AI RMF GOVERN 1.1 (documentation), MAP 4.1 (risk documentation).

### 2.11 Decision rationale (one paragraph, stakeholder-facing)

> We re-grounded Nielsen's 10 heuristics for Harbor's AI surface. Five of the ten (H1 status, H3 control, H5 error prevention, H9 error recovery, H10 help) required substantial restatement because the "AI-as-actor" case is not covered by the 1994 formulations. The remaining five (H2 match, H4 consistency, H6 recognition, H7 efficiency, H8 minimalism) required re-grounding but not restructuring. Every restated heuristic now has a specific Harbor acceptance check we can score against in a walkthrough review. The checklist connects to NIST AI RMF MEASURE functions — confidence and explainability surfaces satisfy MEASURE 2.9; the error-class design satisfies MEASURE 2.6 and MANAGE 4.1.

---

## 3. Validation steps

A reviewer can validate an AI-heuristic re-grounding in roughly 30 minutes:

1. **Coverage test** — Are all ten Nielsen heuristics addressed, in order? Partial coverage (e.g., skipping H4 Consistency as "not AI-specific") is a frequent miss — AI-era consistency is a different problem than desktop-era consistency.
2. **Restatement test** — For each heuristic, has the writer *changed* the definition, or just restated the original with AI examples? A true re-grounding changes the definition to cover probabilistic and agentic behavior.
3. **Surface-check test** — For each heuristic, is there a *specific, observable* check against the target product? If the check is "the UI should be clear," it is not a check.
4. **Three-dimensions test on H1** — Does H1 cover process / confidence / grounding, not just a spinner?
5. **Reversibility test on H3** — Does H3 cover preview / undo / revoke-on-in-flight, not just Undo?
6. **Injection boundary test on H5** — Does H5 explicitly address prompt injection and untrusted content? If not, the re-grounding missed the main new error class.
7. **Capability-exposure test on H6** — Does H6 argue against pure prompt-driven interfaces as the default?
8. **Hallucination recovery test on H9** — Is there a "report wrong answer" affordance and a treatment for confident-wrong output? This is the AI-era recovery case that H9 was silent on.
9. **System-card test on H10** — Does the help surface link to a model/system card covering scope, limits, data use, and known failures?
10. **Standards tie-in test** — Does the writeup reference NIST AI RMF functions, OWASP ML Top 10, or MITRE ATLAS where appropriate, or is it detached from governance context?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **All ten heuristics covered** in order | |
| ★2 | Each heuristic has a **genuine restatement**, not a decorated restating of Nielsen | |
| 3 | H1 restated as **process + confidence + grounding** | |
| ★4 | H3 covers **preview / undo / revoke** for AI-initiated actions | |
| 5 | H4 names design-system-level **consistency conventions** (confidence, citations, streaming) | |
| ★6 | H5 explicitly addresses **hallucination and prompt injection** as preventable error classes | |
| 7 | H6 argues against **pure prompt-driven interfaces** as the default pattern | |
| 8 | H7 includes **expert accelerators that bypass the model** | |
| 9 | H9 covers **confident-wrong output** and provides a **report-error** affordance | |
| ★10 | H10 points to a **model / system card** covering scope, limits, data use, and known failure patterns | |
| 11 | Writeup **ties to at least one official framework** (NIST AI RMF / OWASP ML Top 10 / MITRE ATLAS) | |
| 12 | Every heuristic has a **concrete observable check** against a specific product, not a general principle | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Leaving H1 as "show a spinner."** The AI-era H1 is three things (process, confidence, grounding), not one. A spinner satisfies only "process."
2. **Interpreting H3 as "add an Undo button."** Undo on sent mail is not possible; the AI-era H3 is preview + undo + revoke-in-flight, and some actions must be marked irreversible before execution.
3. **Skipping H4 as "not AI-specific."** Model output is non-deterministic, which makes *surface* consistency the only learnable anchor; H4 matters more in AI products, not less.
4. **Treating H5 as form validation.** Hallucination and prompt injection are the error classes that matter; neither is a form-validation problem.
5. **Blank-chat H6.** Making the entire interface a prompt box is textbook recall-not-recognition. Surface the capabilities as affordances.
6. **Displaying raw model internals as "explainability."** Showing a confidence of 0.68 to a non-technical user is not explainability. Translate it (bold / outlined / question-mark) to the user's vocabulary.
7. **Writing error messages for only the OK path.** The confident-wrong path is where users lose trust. Build a "report wrong answer" loop into every classification and generated output.
8. **Help pages that document the UI, not the model.** Missing the AI-era H10 artifact — the model/system card — leaves users without the information they need to calibrate trust.
9. **Decorating Nielsen instead of re-grounding it.** The common failure is to copy the 1994 definition, add the word "AI" to it, and move on. A re-grounding changes the definition.
10. **No standards tie-in.** A heuristic walkthrough that never cites NIST AI RMF, OWASP ML Top 10, or MITRE ATLAS leaves governance claims on the table. The frameworks exist because the risk classes exist; the UX decisions attach to them.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023 — four core functions. Referenced for GOVERN 1.1 (documentation), MAP 4.1 (risk documentation), MEASURE 2.6 (safety), MEASURE 2.9 (explainability & interpretability), MANAGE 2.2 (incident response), MANAGE 4.1 (post-deployment monitoring). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks (adversarial input, output manipulation, data poisoning, and related classes). Referenced under H5 (error prevention) as the AI-era error-class taxonomy that UX design must respect. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) — tactics / techniques / mitigations catalog. Referenced under H3 (reversibility) and H5 (error prevention) as the threat taxonomy for AI-initiated action and prompt injection. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- **Nielsen's 10 Usability Heuristics** — Jakob Nielsen (1994), maintained by Nielsen Norman Group. The heuristics are a widely-used practitioner framework and are the input the exercise asks us to re-ground; they are not a formal standard. <https://www.nngroup.com/articles/ten-usability-heuristics/>
- The Harbor scenario and all metrics, cohort sizes, and quotes used in the worked checks are hypothetical and labeled as such.
