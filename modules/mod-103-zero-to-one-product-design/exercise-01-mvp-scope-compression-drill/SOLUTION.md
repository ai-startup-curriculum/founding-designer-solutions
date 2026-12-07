# exercise-01: MVP Scope Compression Drill — Reference Solution

## 1. Solution overview

An MVP scope-compression drill forces a founding designer to answer one question: *what is the smallest version of the product that still tests the risky belief?* In a zero-to-one AI product the risk is almost never "can we ship a UI" — it is "does the model, applied to this workflow, deliver a change in user behavior that we can measure." Compression means stripping the proposal down until every remaining surface either produces that evidence or is unavoidable scaffolding for producing it.

This solution walks a candidate "full" product proposal through four passes — Outcome, Minimum Viable Learning, Capability Floor, and Surface Area — and lands on a short, defensible MVP. It is paired with a decision rationale that can be read by engineering, a stakeholder communication draft, and a grading rubric for reviewing someone else's compression output.

Learner-facing terms used below (MVP, Riskiest Assumption Test, Wizard-of-Oz, concierge, pretotype) are practitioner UX / lean-startup vocabulary, not official standards. Governance ties are drawn explicitly to NIST AI RMF (GOVERN / MAP / MEASURE) and, where relevant to surface-cutting decisions, to OWASP Machine Learning Security Top 10 and MITRE ATLAS tactics.

Worked example scenario (used across mod-103 exercises): **Harbor**, a hypothetical AI inbox-triage assistant for seed-stage startup founders. All metrics, headcount figures, and quotes in the worked example are hypothetical and labeled as such.

---

## 2. Worked answer or implementation — Compression of the "Harbor" MVP

### 2.1 Input: the uncompressed product proposal

The founding team's initial proposal (hypothetical):

> *Harbor is an AI inbox assistant. It connects to Gmail, Outlook, and Superhuman. It classifies incoming mail into eight categories (Investor, Customer, Press, Vendor, Recruiting, Spam, Personal, Ops). It drafts replies in your voice, batches low-priority mail into a daily digest, exposes a Slack sidebar for team routing, offers an iOS app, surfaces weekly reports on your inbox hygiene, and includes a "VIP radar" that alerts you when specific people email.*

That proposal has, by rough count, ~10 distinct product surfaces and ~3 distinct AI capabilities (classification, drafting, summarization). The drill is to cut it down.

### 2.2 Pass 1 — Outcome: what must change in the user?

Before compressing features we define the outcome we are trying to move. The outcome is a verb a user does more (or less) of, not a feature count.

For Harbor:

- **Primary outcome**: *The founder reads and responds to high-signal mail within one business day, without processing low-signal mail by hand.*
- **Secondary outcome** (nice to have, deferrable): founder has visibility into team-shared inbox routing.
- **Non-goals**: replace Gmail, replace Superhuman, compose from scratch outside the inbox.

Alignment with NIST AI RMF MAP 1.1 (establish and understand context, intended purpose, and specific application): the outcome statement is the "intended purpose" that every downstream MAP/MEASURE call-back will verify against. (See NIST AI RMF 1.0, January 2023, categorized functions.)

### 2.3 Pass 2 — Minimum Viable Learning: what is the risk we are retiring?

List the beliefs that, if false, kill the product. Rank by *unknown-ness* × *blast radius if wrong*.

| # | Belief | Unknown? | If false, what dies? | Rank |
|---|---|---|---|---|
| B1 | Founders will let an AI make visible decisions about their inbox at all | High (behavioral) | Entire product | 1 |
| B2 | A classifier on raw email can hit "good enough" precision on the Investor / Customer / Press buckets | High (technical) | Trust loop dies | 2 |
| B3 | A drafted reply in the user's voice saves enough time to pay for cognitive cost of review | Medium | Reply feature only | 3 |
| B4 | Founders will pay $29–$99/mo for this | Medium | Monetization | 4 |
| B5 | Team routing via Slack is wanted at this stage | Low (already weak signal) | Team-mode SKU | 5 |
| B6 | iOS is required day one | Low (easy to defer) | — | 6 |

**Minimum Viable Learning**: retire B1 and B2 before building anything else. B3 can be approximated with Wizard-of-Oz. B4–B6 are not learning targets for the MVP.

### 2.4 Pass 3 — Capability Floor: what AI quality is required to test the belief?

A common failure in AI MVPs is to over-build model quality for a belief test, or to under-build it and have users punish a product that would have worked at a higher quality bar.

For Harbor's B1/B2 test:

- **Classifier precision target (MVP)**: ≥ 0.85 on the top-3 high-signal buckets (Investor / Customer / Press), tested on a hand-labeled fixture of the founder's own last 2 weeks of mail. False-positives in high-signal buckets cost more than false-negatives.
- **Latency target (MVP)**: classification result visible within 60 seconds of mail arrival in testbed. We are not committing to production real-time at this stage.
- **Explainability floor**: for every classification the user can see the top-3 signals the model used (sender, subject keywords, thread history), as a single collapsible "why" row. This is a MAP-function requirement for a classifier acting on human-trust-sensitive inputs — NIST AI RMF MAP 3.4 and MEASURE 2.9 both ask for traceable justification of the system's output.
- **Fallback**: if confidence is below the production threshold, the mail stays in "Needs your eyes." No silent misclassification.

What this does *not* require: a fine-tuned domain model, multi-tenant evals, a drift monitor, or a prompt-injection defense layer. (Those enter at MEASURE scale-up, not at B1 retirement.)

### 2.5 Pass 4 — Surface Area cut

Now we strip the proposal down.

| Original surface | Cut / Keep / Defer | Rationale |
|---|---|---|
| Gmail connector | **Keep** | Required to test B1/B2 at all |
| Outlook connector | **Defer** (post-MVP) | Not needed to retire B1/B2; one connector is enough learning |
| Superhuman connector | **Cut from MVP** | Dependency on 3P API; concentrated user segment; wait for signal |
| Classification into 8 categories | **Compress to 3** (Investor / Customer / Press + "Other") | Fewer classes → cleaner eval, higher precision floor, same behavioral test |
| Drafted replies | **Wizard-of-Oz** for first 10 users | Hand-draft replies for a cohort; measure acceptance; retires B3 without shipping a draft-gen pipeline |
| Daily digest | **Keep, minimum** | The "and the rest goes away" promise is central to the behavioral test |
| Slack sidebar | **Cut from MVP** | Serves team-routing B5, which is not an MVP belief |
| iOS app | **Cut from MVP** | PWA/web is enough to see B1 land |
| Weekly hygiene report | **Cut from MVP** | Analytics without behavior change; no belief retired |
| VIP radar | **Defer** | Interesting but not required to prove outcome |

**MVP after compression (one sentence)**: *Connect Gmail, show every incoming mail labeled Investor / Customer / Press / Other with a visible "why," let the user accept or correct the label in one click, and send everything labeled Other into a once-a-day digest; replies are hand-drafted by a human operator for the first cohort.*

Count: **1 connector, 1 model capability, 2 UI surfaces (inbox view + digest), 1 operator loop.** Down from 3 connectors, 3 model capabilities, and ~7 UI surfaces.

### 2.6 Decision rationale (one paragraph for stakeholders)

> We compressed Harbor to a Gmail-only, 3-label triage view with human-drafted replies for the first cohort. We cut Outlook, Superhuman, Slack, iOS, VIP radar, and the weekly hygiene report. The question we're testing is not "can we ship a full inbox product" but "will a founder trust an AI to decide what mail they see." A three-label classifier with a visible "why" row is the cheapest honest test of that belief; Wizard-of-Oz replies let us measure draft-acceptance without committing to a generation stack. The surfaces we cut are real products — they re-enter the roadmap only after this MVP returns a positive signal on B1 and B2, defined as ≥ 60% of the cohort letting the Other bucket fully digest for 7 consecutive days and classifier precision holding above 0.85 on human-labeled ground truth.

### 2.7 Suggested MVP success and kill criteria (pre-commit before building)

- **Signal to continue** (any 2 of 3 after 4 weeks, n ≥ 8 cohort users):
  - ≥ 60% of cohort users let Other-bucket fully digest 7+ consecutive days
  - Classifier precision ≥ 0.85 on Investor/Customer/Press (weekly measurement)
  - ≥ 50% of operator-drafted replies sent as-is or with trivial edit
- **Kill / rescope signal** (any 1):
  - < 40% of cohort users ever read the digest
  - Classifier precision collapses below 0.70 within first 2 weeks
  - > 1 incident of a high-signal mail (verified investor or verified customer) landing silently in Other

These criteria connect directly to NIST AI RMF MEASURE 2.1 (performance), MEASURE 2.11 (intended-impact trade-offs), and MANAGE 2.4 (go/kill decisions on identified risk).

### 2.8 What is *not* in the MVP (so the team can say "no" consistently)

Explicit non-goals, written down, surface to every "should we also add…" conversation:

1. No multi-mailbox / team routing.
2. No LLM-generated replies in-product (operators draft during MVP).
3. No non-Gmail connector.
4. No mobile-native app.
5. No admin/billing surface — the cohort is manually onboarded.
6. No prompt-injection defense surface in UI — risk is accepted and bounded by the operator-review loop. (We note the risk in the registry per NIST AI RMF MAP 4.1; it re-enters scope when drafted replies become model-generated, not operator-written. MITRE ATLAS TA0043 Reconnaissance and TA0006 Credential Access describe the broader threat class; neither is in-scope for the operator-moderated MVP but both move to "track" status.)

---

## 3. Validation steps

A reviewer can validate a compressed MVP in roughly 15 minutes using the following sequence:

1. **Outcome statement test** — Is the outcome a user verb, not a feature count? If the outcome contains the words "we will ship" or "launch," reject.
2. **Belief ranking test** — Are there 3–6 beliefs, ranked by unknown-ness × blast radius? If the top-ranked belief is "users will like it," reject — not falsifiable.
3. **One-sentence MVP test** — Can the MVP be written in one sentence that names the single workflow and the single capability? If the sentence has two conjunctions ("and… and…") it is probably two MVPs.
4. **Cut-list visibility** — Is there a visible list of what was cut and why? If not, the team has not negotiated the no's.
5. **Capability floor test** — Is there a specific, numeric quality bar for the AI capability at MVP (precision / latency / confidence threshold)? If "good enough" is undefined, the team will ship a vibes-based model.
6. **Kill criteria test** — Are kill criteria written *before* building, not after? If kill criteria are retrofit, the MVP is a feature plan, not a test.
7. **Surface-count test** — Count distinct UI surfaces in the MVP. For a zero-to-one AI product, > 3 user-facing surfaces is almost always uncompressed.
8. **Risk registry test** — Are deferred AI risks (prompt injection, data exfiltration, hallucination at scale) explicitly logged, not silently waived? NIST AI RMF MAP 4.1 — identify and document risks of AI system use; a compressed MVP does not escape this requirement.

A compressed MVP that passes 1–3, 5, and 6 is defensible. Failing 7 is the most common finding.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak, 2 = present and defensible). Starred criteria (★) are must-pass — any 0 on a starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Outcome stated as a user verb**, not as a feature set | |
| ★2 | **Ranked belief list** with at least one belief marked as highest-risk and unknown | |
| 3 | Beliefs mapped to **minimum learning action** (Wizard-of-Oz, concierge, pretotype, A/B, direct test) | |
| ★4 | **One-sentence MVP** names single workflow + single capability | |
| 5 | **Explicit cut list** with rationale for each cut | |
| ★6 | **Numeric capability floor** for the AI feature (precision / latency / confidence) | |
| 7 | **Explainability floor** named for any model acting on user-sensitive data | |
| ★8 | **Kill criteria pre-committed** before build | |
| 9 | **Surface count ≤ 3** (or an explicit, defended reason for more) | |
| 10 | **Deferred AI risks registered** — not silently waived — with reference to NIST AI RMF MAP 4.1 or equivalent framework | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Shipping the proposal, not the test.** The MVP ends up being the full product with "v1" in the name. Fix: write the belief first, then design the smallest artifact that retires it.
2. **Compressing surface area without compressing capabilities.** Team keeps all three AI features but ships only a web UI. This does nothing for cost or risk — the model stack is where risk lives. Fix: cut capabilities first, surfaces second.
3. **Over-indexing on AI novelty.** "The MVP needs to show off the model." This produces impressive demos that do not test the behavior. Fix: the MVP exists to measure user behavior, not to showcase a model.
4. **Hand-waving the quality bar.** "The model will be good enough" is not an MVP spec. Fix: write the precision / latency / confidence floor as acceptance criteria, in numbers, before building.
5. **Deferring risks by omission.** The team cuts a surface and silently cuts the risk with it. Fix: when cutting a surface, move its risk into a tracked "re-enters on growth" list. Reference NIST AI RMF MAP 4.1 — the risk is still real even if the surface is not shipped.
6. **Missing kill criteria.** The MVP has success metrics but no stop-work metrics. Fix: write what would cause you to kill it before you build it, and sign off as a team.
7. **Confusing concierge / Wizard-of-Oz with cheating.** Both are legitimate MVP forms and both retire B3-class beliefs cheaply. Fix: use them, and be transparent with users that a human is in the loop (consent on data-sensitive products).
8. **Collapsing "defer" and "cut" into the same column.** If everything deferred is really cut, the roadmap has no shape. Fix: separate the two columns, and set re-entry conditions on deferred items.
9. **Forgetting the non-MVP cohort.** The MVP cohort is small (often 5–15). Communications, support, and offboarding are often omitted from scope and then improvised. Fix: name the operator loop as an MVP scope item.
10. **Letting the MVP drift during build.** Compression is a weekly ritual, not a one-time scoping meeting. Fix: re-run the Pass 1 → Pass 4 drill every two weeks until GA.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023 — four core functions (GOVERN, MAP, MEASURE, MANAGE). Used above for MAP 1.1 (context), MAP 3.4 (traceability), MAP 4.1 (risk identification and documentation), MEASURE 2.1 / 2.9 / 2.11 (performance, explainability, impact trade-offs), MANAGE 2.4 (go/no-go on risk). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging top ML-specific security risks. Referenced for the deferred-risk registry (prompt-injection-adjacent risks move to "track" when operator-review loops are removed). <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) — tactics / techniques / mitigations catalog for AI systems. Referenced for TA0043 Reconnaissance and TA0006 Credential Access threat classes relevant when inbox-reading agents enter a production surface. <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "MVP," "Minimum Viable Learning," and "Riskiest Assumption Test" are founding-stage product practitioner vocabulary. The exercise treats them as working tools, not as standards.
- "Wizard-of-Oz" and "concierge MVP" are discovery / early-product techniques widely documented in UX practitioner literature.
- The "Harbor" scenario, all metrics, cohort sizes, and quotes in the worked example are hypothetical and labeled as such.
