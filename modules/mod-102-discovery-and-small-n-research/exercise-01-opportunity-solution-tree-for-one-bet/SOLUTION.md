# exercise-01: Opportunity Solution Tree for One Bet — Reference Solution

> Module: `mod-102-discovery-and-small-n-research`
> Exercise: Opportunity Solution Tree (OST) focused on a single quarterly "bet."

---

## 1. Solution overview

The Opportunity Solution Tree (OST) is a visual artifact introduced by Teresa Torres in *Continuous Discovery Habits* (Product Talk Press, 2021) that forces a product team to connect a single **desired outcome** down through **opportunities** (customer needs, pains, desires surfaced in research), **solutions** (possible bets), and **assumption tests** (what must be true for each solution to work).

For a founding designer, the OST is the discovery backbone of a bet: it forces you to (a) pick one outcome instead of chasing every metric, (b) show the full opportunity space before you fall in love with one solution, and (c) make the untested assumptions explicit so research effort goes where risk is highest.

A good solution for this exercise is a tree that:

- Has exactly **one outcome** at the root (not a strategy, not a vision).
- Has **3–7 opportunities** under the outcome, each phrased as a customer need/pain in the customer's language.
- Has **2–4 solutions** under at least two of those opportunities (so the tree is not a "one-solution-looking-for-a-problem").
- Has **assumption tests** (desirability / viability / feasibility / usability / ethics) on the chosen solution branch.
- Names the **selected bet** with an explicit reason (why this branch, now).

This exercise is a **design artifact** exercise. The rubric below is how to grade it.

---

## 2. Implementation — Worked Example

Scenario (hypothetical founding-stage AI product used only as an illustrative example, not a real company):

> **Product:** "Draftline" — an early-stage AI assistant that helps independent financial advisors draft personalized client emails from CRM notes.
> **Quarter bet to scope:** The team has one engineer and one founding designer; they can ship one meaningful bet this quarter.

### 2.1 Outcome (root)

> **Increase the share of advisors who send at least one AI-drafted email per working day from 18% to 35% within the next quarter.**

Rationale for shape of outcome:

- It is a **product outcome** (user behavior), not a business outcome (revenue) and not an output (a feature). Torres distinguishes these levels; product outcomes are the right OST root for a product team.
- It is numeric and time-bounded so it can be tested.
- The baseline (18%) is labeled as *local exercise context only* — not a claim about any real company.

### 2.2 Opportunities (middle layer)

Each opportunity is phrased as the advisor's need/pain in their own voice (as it would appear in interview transcripts) and tagged with the evidence source:

| # | Opportunity (customer-voice) | Evidence source (local) |
|---|---|---|
| O1 | "I don't trust the draft enough to send it without rewriting the whole thing." | Interviews 2, 4, 7 |
| O2 | "I forget the tool exists — it's not where I write email." | Interviews 1, 3, 5, 6 |
| O3 | "The tone sounds like a chatbot, not like me." | Interviews 2, 4 |
| O4 | "I can't tell which client note the draft used, so I'm scared it will hallucinate a fact." | Interviews 4, 6, 7; session-replay cluster A |
| O5 | "Compliance review takes longer than writing from scratch." | Interviews 3, 5 |

Shaping notes:

- Opportunities are **not solutions** ("add a compliance checker" would be a solution, not an opportunity).
- Each opportunity has at least one real evidence pointer. An unsourced opportunity is a hypothesis to research, not something to build off of.
- O4 explicitly names a well-known AI UX risk (hallucination / provenance). This is where linking to the AI-RMF **MAP** function pays off: MAP-1 and MAP-2 ask teams to characterize context of use and surface AI-specific risks, which belong in the opportunity tree, not buried in an engineering spec. (See references.)

### 2.3 Solutions (candidate bets under opportunities)

Only showing the two branches we plan to compare in detail. Other branches are pruned with a one-line reason.

**Under O2 ("I forget the tool exists"):**

- S2a. Add a Gmail / Outlook sidebar so Draftline appears next to the email the advisor is already writing.
- S2b. Send a daily "unsent drafts" digest email at 8:30am local time.
- S2c. Replace the standalone web app with a Chrome extension. *(Pruned: too expensive for a 1-engineer quarter.)*

**Under O4 ("I'm scared it will hallucinate"):**

- S4a. Inline provenance chips in the draft that link each factual claim to the source note it was pulled from.
- S4b. A "sources used" collapsible panel below the draft.
- S4c. Rewrite the model prompt to add a disclaimer at the top of every draft. *(Pruned: moves risk to the reader, does not reduce it.)*

### 2.4 Assumption tests on the selected branch

**Selected bet:** S4a — inline provenance chips.

**Why this branch, now:** O4 is the only opportunity that surfaced in *both* interview data and session-replay data (triangulated), and it is the opportunity that most directly maps to an AI-specific failure mode (ungrounded output). Bets that de-risk the AI-specific failure modes earliest compound over the life of the product.

Assumption map for S4a (format borrowed from Torres' assumption mapping; each assumption is categorized and sized by risk × unknown):

| Type | Assumption | Test | Fail signal |
|---|---|---|---|
| Desirability | Advisors want to see sources inline, not in a side panel. | A/B unmoderated preference test with 8 advisors viewing both treatments. | ≥ 4/8 prefer the side panel or "neither." |
| Usability | Advisors can read a draft with inline chips without losing flow. | Moderated 5-user usability test (see exercise-03). | ≥ 2/5 users ignore the chips entirely while reading the draft aloud. |
| Feasibility | The model output can be post-processed to attach chip-level provenance with < 400ms added latency. | Engineer spike over 2 days. | > 400ms added latency, or > 10% of chips attach to the wrong note on the eval set. |
| Viability | Compliance review time drops when provenance is inline. | Compliance-officer interviews (n=3) + before/after timing on a fixed set of 10 drafts. | No measurable drop, or compliance officers say the chips add work. |
| Ethics / responsible AI | Provenance chips do not create false confidence when the underlying claim is still wrong. | Red-team review of 20 drafts where the source note itself contains an error; check whether advisors catch the error. | ≥ 25% of advisors send a draft containing a sourced-but-wrong claim. |

The ethics/responsible-AI row is **not optional** for an AI product; it is the UX-layer response to NIST AI RMF's **MEASURE** function (identify, assess, and track AI risks and impacts) and to the risks flagged in the OWASP Machine Learning Security Top 10 and MITRE ATLAS tactic catalogs around model output trust (see references).

### 2.5 Tree, in text form

```
OUTCOME: raise daily-active-draft advisors from 18% → 35% this quarter
├── O1  "I don't trust the draft."         (int 2,4,7)
│     └── (deferred — covered partly by O4)
├── O2  "I forget the tool exists."        (int 1,3,5,6)
│     ├── S2a Gmail/Outlook sidebar
│     ├── S2b daily "unsent drafts" digest
│     └── S2c Chrome extension             [pruned: scope]
├── O3  "Tone sounds like a chatbot."      (int 2,4)
│     └── (deferred — tone follow-up after O4 ships)
├── O4  "I'm scared it will hallucinate."  (int 4,6,7; replay A)  ★ selected
│     ├── S4a inline provenance chips      ★ selected
│     ├── S4b "sources used" side panel
│     └── S4c disclaimer at top of draft   [pruned: moves risk to user]
└── O5  "Compliance review is slow."       (int 3,5)
      └── (linked to O4 via S4a's viability test)
```

### 2.6 Decision rationale (one-paragraph version for stakeholders)

We chose the **inline-provenance-chips** bet because it is the only candidate that addresses the opportunity (hallucination fear) with the strongest, most triangulated evidence (appears in interviews and session replay), while also unblocking a second opportunity (slow compliance review). Alternative bets are not wrong — they are deferred, and we have named the condition under which we would pick them up next (tone work after provenance ships; email-surface work after we see whether provenance moves daily usage).

---

## 3. Validation steps

To check your own OST artifact before you call it done:

1. **Outcome check.** Read the root aloud. Is it an outcome (user behavior) or an output (a feature)? If it is a feature ("ship the provenance chip"), rewrite.
2. **Opportunity-language check.** For each opportunity, ask: could a customer recognize this sentence as something they'd say? If not, it is probably a solution in disguise.
3. **Evidence check.** Every opportunity has at least one real research pointer. "Intuition" or "our PM thinks" is not a source; flag it.
4. **Branching check.** At least two opportunities have multiple competing solutions underneath. If every opportunity has exactly one solution, the tree is a thin disguise over a decision that was already made.
5. **Assumption-test check.** The selected bet names desirability, usability, feasibility, viability, and (for AI products) ethics/responsible-AI assumptions. Each has a test *and* a pre-committed fail signal.
6. **AI-specific-risk check.** At least one opportunity or assumption addresses an AI-specific failure mode (hallucination, data leakage, prompt-injection surface, model drift, feedback-loop harm). If not, re-audit — AI products that do not do this tend to discover these risks post-launch.
7. **Pruning rationale.** Pruned branches have a one-line reason. "Pruned without reason" hides sunk-cost or politics.

---

## 4. Rubric or review checklist

Score each criterion 0–2 (0 = missing, 1 = partial, 2 = fully meets). A passing solution scores **≥ 14/20** and has **no zero** on any starred (★) criterion.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| R1 ★ | Single, measurable product **outcome** at the root (not output, not strategy) | missing or feature-shaped | numeric but vague | numeric + time-bounded + user-behavior |
| R2 ★ | 3–7 opportunities in **customer voice**, not solution language | < 3 or solution language | 3–7 but mixed voice | 3–7, all customer-voice, deduped |
| R3 | Every opportunity carries an **evidence pointer** to a research source | none | some | all |
| R4 | At least two opportunities have **multiple competing solutions** | one solution each | one branch has alternatives | two or more branches do |
| R5 ★ | Selected bet is justified against the **other branches** (not just on its own merits) | no rationale | mentions alternatives | names the trade and the fail-forward plan |
| R6 ★ | Assumption map covers **desirability, usability, feasibility, viability, ethics/responsible-AI** | < 3 types | 4 types | all 5 types |
| R7 | Each assumption has a **pre-committed test + fail signal** | none | some | all |
| R8 | **AI-specific risk** named at the opportunity or assumption layer (hallucination, grounding, misuse, drift, feedback) | absent | mentioned but not acted on | named *and* tested |
| R9 | Pruned branches carry **one-line pruning reason** | missing | some | all |
| R10 | The tree would still be useful if the founding designer were **hit by a bus tomorrow** (another teammate could pick it up) | opaque | partial | self-contained |

---

## 5. Common mistakes

- **Making the root a feature.** "Ship inline provenance chips" is an output. The outcome is the user behavior the chips are meant to move.
- **Opportunities written as solutions.** "Add a compliance view" belongs in the solution layer, not the opportunity layer. Keep the opportunity layer in customer voice.
- **A tree with one branch.** If every opportunity has exactly one child solution, the tree is cover art. Force at least two branches to compete.
- **Treating assumption tests as a to-do list, not a risk map.** Tests should map to the assumption's risk × unknown score, not to "whatever we can do this week."
- **Skipping the ethics / responsible-AI row.** For an AI product, this is where hallucination, grounding, misuse, and bias assumptions live. Omitting it is the single most common failure mode for AI-product OSTs.
- **No pre-committed fail signal.** Without a fail signal written down *before* the test, teams rationalize weak results into "directionally positive."
- **Confusing the OST with a Gantt chart.** The OST is not a plan — it is the current snapshot of what you believe and what you still need to learn. It should be updated as research lands.

---

## 6. References

Official standards and project documentation:

- NIST AI Risk Management Framework (AI RMF 1.0) — in particular the **MAP** function (characterize context and surface AI-specific risks, which correspond to the opportunity layer of an OST) and the **MEASURE** function (assess, benchmark, and track AI risks, which corresponds to the assumption-test layer). <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — used here to remind the designer that model-output risks (ML02 Data Poisoning Attack, ML04 Membership Inference, ML06 AI Supply Chain Attacks, etc.) belong in the assumption layer of any AI-product OST, not only in the engineering backlog. <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — the adversary tactics-and-techniques catalog for ML systems; when scoping an AI-product bet, the ATLAS matrix is a prompt for "what AI-specific threats should we assume our users will encounter?" and belongs in the ethics / responsible-AI assumption row. <https://atlas.mitre.org/>

Local exercise context (clearly labeled, not official standards):

- Teresa Torres, *Continuous Discovery Habits* (Product Talk Press, 2021) — the Opportunity Solution Tree originates here. Treat as practitioner reference.
- The "Draftline" example in §2 is **hypothetical**, invented only for illustration. The 18% → 35% baseline is not a real metric from any real company.
