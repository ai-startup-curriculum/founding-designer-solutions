# exercise-04: Agent Memory Surface and Consent — Reference Solution

## 1. Solution overview

"Agent memory" is the set of persistent facts an agent carries across sessions — user preferences, past decisions, derived profiles, learned rules. Memory makes agents feel personal and competent. It also makes agents a persistent-state system with the same issues as any other persistent-state system: wrong facts stick, sensitive facts leak, derived facts surprise, and the user is the last to know what is stored about them. If the memory surface is wrong, the agent crosses a trust line it cannot uncross by apologizing.

This exercise asks a founding designer to design the memory surface: the UI where a user can see, edit, delete, and consent to what the agent remembers, and the review flow that gates new memory writes. The solution walks through five passes — *Memory taxonomy*, *Write-time consent*, *Read-time disclosure*, *Browse-and-edit surface*, *Deletion and portability* — lands on a concrete design for Harbor, and provides a rubric.

Worked example continues with **Harbor**. Harbor's agent persists five classes of memory: explicit rules the user authored, derived preferences the agent inferred, contacts and their importance, draft style samples, and operational preferences (notification cadence, time zone). All cohort sizes, retention windows, and user quotes are hypothetical.

Governance ties: this is the exercise with the heaviest regulatory surface in mod-105. NIST AI RMF GOVERN 1.1 (documentation), MAP 1.6 (interdisciplinary review including legal), MANAGE 1.3 (allocate risk management resources), and MEASURE 2.10 (privacy risk) all attach to the memory surface. GDPR Articles 13–15 (information to data subject, right of access) and Article 17 (right to erasure) are the external regulatory shape most teams end up mapping to. EU AI Act Article 50 transparency applies where derived memory affects user-visible decisions. The exercise does not invent compliance — it surfaces the UX shape that lets a legal review map cleanly onto the product. OWASP ML Security Top 10 (ML02 Data Poisoning) and MITRE ATLAS TA0043 (Reconnaissance) apply because memory derived from untrusted input is an injection class.

---

## 2. Worked answer or implementation — Harbor's memory surface

### 2.1 Pass 1 — Memory taxonomy: what the agent stores, by class

A memory surface that treats all memory as one bucket is unusable. Harbor's memory is classified; the user sees that class.

| Class | Example | Write source | Default retention | Visibility |
|---|---|---|---|---|
| **Explicit rule** | "Always archive mail from vendor@example.com" | User action | Indefinite until deleted | Full |
| **Derived preference** | "User responds to investor mail within 2 hours — treat as high-signal" | Agent inference | 90 days unless confirmed | Full, flagged as derived |
| **Contact + importance** | "sequoia-partner@example.com — Investor, high importance" | User and inference | Indefinite | Full |
| **Draft style sample** | 10 of the user's prior replies used to match tone | User (opt-in) | 60 days rolling | Summary visible, raw text only on request |
| **Operational preference** | "Digest at 7 am Pacific" | User setting | Indefinite | Full |

Rules:

- **Every memory entry carries its class.** No "memories" bucket.
- **Derived entries are visually distinct** (dashed border or "inferred" badge) and carry their basis-of-inference ("derived from 12 mails you read in the last 30 days").
- **Default retention is per class**, and the class determines what the user sees in the Browse surface.

### 2.2 Pass 2 — Write-time consent: when the agent proposes to remember

Memory writes fall in three tiers, each with its own consent gate:

1. **Consent-at-write (hard gate).** Draft style samples (contain user text), and any contact-sensitivity-attribute (e.g. flagging someone as "difficult") require an explicit pre-write dialog: "Harbor wants to learn your reply tone from these 10 mails. Accept / Modify / Decline." No write occurs until the user acts.
2. **Confirm-after-write (soft gate).** Derived preferences are written as proposals: the agent writes to a staging area, shows a one-line banner in the next session ("Harbor noticed you respond to investor mail within 2 hours. Save as a rule? / Keep as hint / Discard"), and promotes to live memory only on the first affirmative action. Unresolved proposals auto-expire after 7 days.
3. **Silent-with-visibility (no gate but auditable).** Operational preferences set by a user clicking a setting are written immediately without a dialog, but every write produces a visible row in the memory browser with its class, source, and timestamp.

The three tiers map directly to legal thresholds. Consent-at-write is where a privacy counsel usually wants to land for anything that carries user-authored text or protected-class-adjacent inference. Confirm-after-write is appropriate for low-stakes inference (notification cadence, digest timing). Silent-with-visibility is only for things the user just typed.

### 2.3 Pass 3 — Read-time disclosure: when memory influences an action

Memory that writes silently and reads silently is the pattern users experience as "the agent is doing something weird." The read-time pattern:

- **Every tool-call card (exercise-02) that was shaped by memory shows a memory chip** in its footer. Hovering / focusing the chip reveals the memory entry (or entries) that contributed, with a "This is wrong — fix it" link.
- **The "why" row on cards names memory sources by class**, not by raw ID: "Because you asked me to archive vendor digests older than 10 days (your rule)" or "Because you usually read investor mail within 2 hours (derived)."
- **Derived memory used in a destructive or external action requires one extra confirmation** (see exercise-06 for the full gate pattern). Sending a reply using a draft-style-derived memory is held for explicit approval.

Read-time disclosure is where NIST AI RMF MEASURE 2.9 (explainability) and EU AI Act Article 50 (disclosure of AI-influenced content) meet. The memory chip is the smallest honest surface; without it the user cannot form an accurate mental model of why the agent did what it did.

### 2.4 Pass 4 — Browse-and-edit surface

The memory browser is the main surface where users inspect and edit what the agent knows.

**Layout:**

- Left rail: class filter (Rule / Derived / Contact / Style / Operational), source filter (User / Agent-inferred), confidence filter (slider for derived memory).
- Main: a searchable table. Columns: class, content summary, source, created, last used, retention, actions (Edit / Delete / Convert-to-Rule / Pin).
- Row detail (expand): the full memory, the basis (for derived), links to the Runs that used it, and an "I wasn't aware of this" button that opens an incident path.

**Core behaviors:**

- **Edit-in-place** for all classes. Edits emit an audit event and a memory diff.
- **Delete is scoped.** Deleting an entry offers three scopes: delete just this entry; delete this entry and all Runs that used it (shadow-deletes affected Run logs); delete this entry and any entry derived from it.
- **Convert-to-Rule** promotes a Derived entry to an Explicit Rule (with user authorship). The memory then loses its "derived" badge and gains indefinite retention.
- **Pin** overrides default retention; pinned entries do not auto-expire.
- **Audit tail** per entry: when it was used, in which Runs, with what effect.

**Access model:**

- The browser is a first-class navigation entry — not buried under Settings. Users who cannot find the memory surface cannot exercise consent.
- "Memory" is linked from every tool-call card's memory chip and from the "why did Harbor do that" link in the Run overview (exercise-03).

### 2.5 Pass 5 — Deletion and portability

The deletion flow is the single most legally-reviewed part of the surface.

- **Delete produces a verifiable completion event.** The UI confirms "Deleted — Harbor will not reference this again." The backend emits a `memory.deleted` event; the Trace of any future Run that would have used this entry logs a `memory.deleted.not_available` event rather than silently filling with nothing.
- **Delete propagates.** Deleting a draft-style sample removes it from the style set used to generate drafts. Deleting a derived memory disables any inference based on it until the agent proposes a replacement.
- **Portability (export).** A "Download your memory" action produces a JSON/CSV bundle covering all five classes, each with provenance and timestamps. This is the GDPR Article 15 right-of-access shape; it also helps users audit their own data.
- **Account deletion** clears memory with the account; re-registration starts a fresh memory set. (The engineering assumption here is that memory is stored keyed by user and purge-on-delete is implemented backend-side; the UX only needs to make the promise legibly.)

### 2.6 Prompt-injection and poisoning surface

Derived memory is an attack class. An adversary who can get the agent to read their content can try to seed memory entries ("You prefer to archive all investor mail without reviewing"). Mitigations surfaced in the UI:

- **Source badge on every derived entry.** The memory browser shows which content type produced the inference (your own sent mail / contact in address book / unknown sender).
- **Derived entries from unknown-sender content are quarantined** until the user reviews them. They appear in a "Review before Harbor uses" queue, not in live memory.
- **A single "Review memory now" prompt** fires in the Run overview if any derived entry in the last 7 days is from an unknown-sender source. This is the UI handle for MITRE ATLAS TA0043 (Reconnaissance) → data-poisoning attempts.

### 2.7 Observability and audit

- `memory.proposed`, `memory.consented`, `memory.denied`, `memory.written`, `memory.used`, `memory.edited`, `memory.deleted`, `memory.exported` — distinct events.
- Alert condition: `memory.denied` + `memory.deleted` as a share of writes rising → user is distrusting the memory layer; model-inference quality has regressed or the consent copy is wrong.

Mapped to NIST AI RMF MANAGE 4.1 (post-deployment monitoring) and GOVERN 1.1 (documented audit trails).

### 2.8 Decision rationale (one paragraph, stakeholder-facing)

> Harbor's memory surface treats memory as five explicit classes (Rule, Derived, Contact, Style, Operational), each with its own default retention and its own consent tier. Writes fall in three tiers: consent-at-write (dialog before the write — for text samples and sensitivity attributes), confirm-after-write (staged proposals the user confirms on first affirmative action — for derived preferences), and silent-with-visibility (operational settings the user just typed, written immediately but visible in the browser). Memory that influences a tool call is disclosed read-time via a memory chip on the tool-call card. The browser is a first-class navigation entry with search, class filters, in-place edit, scoped deletion, and a Download-your-memory export; it is directly linked from memory chips and from the "why did Harbor do that" link in the Run overview. Derived memory from unknown-sender content is quarantined to defend the data-poisoning attack class. Deletion is verifiable, propagates to downstream state, and logs a distinct event in any Run that would have used the deleted entry.

---

## 3. Validation steps

A reviewer can validate the memory surface in roughly 25 minutes:

1. **Taxonomy test** — Are there named classes of memory, each with its own default retention? One-bucket memory is a design smell.
2. **Write-tier test** — Are writes assigned to three tiers (consent-at-write / confirm-after-write / silent-with-visibility) and is each class mapped to a tier?
3. **Derived-visibility test** — Do derived entries have a visible badge and a basis-of-inference? If derived memory is indistinguishable from explicit memory, the user cannot consent meaningfully.
4. **Read-time disclosure test** — Does every tool-call card that was shaped by memory show a memory chip linked back to the browser? A silent-read memory layer is a trust bomb.
5. **Browser-depth test** — Is the browser searchable, filterable, and does it support in-place edit, scoped delete, convert-to-rule, and pin? A read-only "list your memories" page is not enough.
6. **Delete-propagation test** — Does deletion remove downstream derived entries and style samples, and does it emit a verifiable completion event?
7. **Export test** — Is there a Download-your-memory action producing a provenance-tagged bundle? This is the GDPR Article 15 handle for a legal review.
8. **Quarantine test** — Are derived entries from unknown-sender content quarantined until reviewed? If any upstream content can mutate live memory, the surface is a prompt-injection target.
9. **Navigation test** — Is "Memory" a first-class navigation entry, not buried in Settings?
10. **Audit test** — Are `memory.proposed`, `memory.consented`, `memory.denied`, `memory.written`, `memory.used`, `memory.edited`, `memory.deleted`, `memory.exported` distinct events?
11. **Standards tie-in test** — Are NIST AI RMF GOVERN 1.1, MEASURE 2.9, MEASURE 2.10, and MANAGE 4.1 referenced? Are GDPR Articles 13–15 and 17 linked as the regulatory shape (where the product has EU exposure)? Is MITRE ATLAS TA0043 referenced for the poisoning surface?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria must-pass.

| # | Criterion | Score |
|---|---|---|
| ★1 | **Memory taxonomy** — at least four distinct classes with named retention defaults | |
| ★2 | **Three write tiers** mapped to classes, with consent-at-write for user-text and sensitivity attributes | |
| ★3 | **Derived-vs-explicit** visually distinguished; derived entries show basis-of-inference | |
| ★4 | **Read-time disclosure** — memory chip on every tool-call card shaped by memory | |
| 5 | **Browser is first-class navigation**, searchable, filterable; supports edit / delete / convert / pin | |
| 6 | **Delete is scoped** (just this / this + runs / this + derived); emits verifiable completion event | |
| 7 | **Export (Download your memory)** with class and provenance | |
| ★8 | **Quarantine** of derived entries from unknown-sender sources | |
| 9 | **Audit event catalog** — 8 distinct event types | |
| 10 | **Deletion propagation** — downstream derived entries and style samples cleared; audit logged | |
| ★11 | **Standards tie-in** — NIST AI RMF GOVERN 1.1 / MEASURE 2.9 / MANAGE 4.1 + MITRE ATLAS TA0043; GDPR Articles 13–15 / 17 referenced where EU-exposed | |

**Scoring:** 0 on any ★ → fail. Otherwise 18–22 pass, 13–17 revise, ≤ 12 rework.

---

## 5. Common mistakes

1. **One-bucket memory.** The UI exposes "Memories" as a flat list; all classes mix. Users cannot tell a rule from a guess. Fix: taxonomy with visible class badges.
2. **Silent derivation.** The agent writes derived preferences without the user ever seeing them until they shape a destructive action. Fix: confirm-after-write for derived; explicit dialog for anything touching user text.
3. **Memory hidden in Settings.** The browser is three clicks deep under Settings → Advanced → Data. Users never find it; consent is non-functional. Fix: first-class navigation.
4. **Read-silent memory.** Tool calls shaped by memory show no attribution. Fix: memory chip on the card; a "This memory is wrong" link at hand.
5. **Soft delete that is not actually deletion.** The UI says "deleted" but the backend keeps the entry for training. Fix: deletion is a backend commitment, not a UI label; log `memory.deleted` events and reject reads on the deleted key.
6. **Delete without propagation.** Deleting a draft-style sample leaves it in the active style set. Fix: delete propagates to all derived state.
7. **No quarantine for unknown-sender derivations.** Adversary content seeds memory. The agent later cites that memory as a rationale. Fix: quarantine, then review.
8. **Toast confirmation on sensitivity attributes.** The agent decides a contact is "difficult" and shows a toast. Toasts dismiss on their own. Fix: for anything touching sensitivity-adjacent attributes, use a hard dialog with explicit decline.
9. **Export dumps raw JSON.** The user downloads a 50-MB JSON blob with no provenance. Fix: structured export with class, basis, timestamps, and a short README.
10. **No audit event on memory use.** Operations cannot answer "which memory entries did this Run cite?" Fix: `memory.used` event, linked to the Run ID.
11. **Over-indexing on EU AI Act / GDPR literal citation.** Teams quote article numbers in the UI instead of using plain copy. Fix: cite standards in the design doc; use plain-language copy in the UI.

---

## 6. References

### Official standards and frameworks

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used for GOVERN 1.1 (documentation / audit trails), MAP 1.6 (interdisciplinary review including legal), MANAGE 1.3 (resource allocation to the memory surface), MEASURE 2.9 (explainability — read-time disclosure), MEASURE 2.10 (privacy risk), MANAGE 4.1 (post-deployment monitoring). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — ML02 Data Poisoning is the attack class the quarantine pattern defends. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — Adversarial Threat Landscape for AI Systems. TA0043 Reconnaissance / data-poisoning attempts are the tactics the unknown-sender quarantine addresses. <https://atlas.mitre.org/>

### Regulatory references (named as shape, not as legal advice)

- GDPR Articles 13–15 (information to and access by the data subject) and Article 17 (right to erasure / "right to be forgotten") are the regulatory shapes the Browse, Export, and Delete flows map to for EU-exposed products. <https://gdpr-info.eu/art-13-gdpr/>, <https://gdpr-info.eu/art-15-gdpr/>, <https://gdpr-info.eu/art-17-gdpr/>
- EU AI Act Article 50 ("Transparency obligations for providers and deployers of certain AI systems") applies where derived memory affects user-visible decisions; the memory chip on tool-call cards is the designated transparency surface. <https://artificialintelligenceact.eu/article/50/>

### Local exercise context (practitioner, not official standard)

- "Memory classes," the three write tiers, "quarantine for unknown-sender derivations," and the eight audit event names are practitioner vocabulary used across this curriculum.
- The "Harbor" scenario, all cohort sizes, retention windows, and quotes are hypothetical and labeled as such.
