# exercise-06: EU AI Act Article 50 and C2PA Disclosure — Reference Solution

## 1. Solution overview

Two instruments shape the disclosure UX a founding designer has to ship when their product generates or interacts via AI with end users:

- **EU AI Act, Article 50 — Transparency obligations** (Regulation (EU) 2024/1689). Article 50 sets transparency obligations on providers and deployers of certain AI systems — including the obligation to inform natural persons when they are interacting with an AI system, obligations around synthetic content marking and detection, obligations on emotion-recognition and biometric-categorisation systems, and a disclosure obligation for "deep fake" image, audio, or video content. The obligations attach at the provider / deployer level, must be delivered to the affected natural person in a clear and distinguishable manner, must be accessible including to persons with disabilities, and must be provided no later than the time of the first interaction / exposure.
- **C2PA — Coalition for Content Provenance and Authenticity**. C2PA is the technical specification for content provenance and authenticity — a cryptographically-signed manifest that travels with a media asset describing who created it, when, with what tools, and (for AI-generated content) which models were involved. "Content Credentials" is the user-facing brand and the visible mark (the "cr" pin) associated with the specification.

Article 50 tells you *what* to disclose and to whom. C2PA gives you a *machine-readable channel* for part of that disclosure — specifically, the requirement that synthetic content be marked in a format that can be detected downstream. The two are complementary, not interchangeable: Article 50's human-facing disclosure cannot be satisfied by a C2PA manifest alone, and a C2PA manifest is not required to be shown in-UI to satisfy Article 50 — the Act asks for information that a natural person can understand at the time of first interaction.

This solution produces:

- A disclosure UX stack that addresses the four Article 50 obligations likely to concern a founding-stage AI product.
- A C2PA integration layer that attaches content credentials to generated media and surfaces them at the point of reading / viewing.
- A worked example on two surfaces: (a) the hypothetical **Harbor** AI inbox-triage product (interactive AI, generated text drafts), (b) a hypothetical "Harbor Compose" image-generation feature for marketing emails (synthetic image content, candidate deep-fake scenario).
- A rubric and a common-mistakes list.

Standards ties: NIST AI RMF GOVERN 1.1 (documentation), MAP 1.1 (intended purpose and context — disclosure is the user-facing face of intended purpose), MEASURE 2.6 (safety), MANAGE 4.1 (post-deployment monitoring — disclosure compliance tracking). OWASP ML Top 10 and MITRE ATLAS inform the integrity-of-provenance risk class (tampered or stripped manifests).

<!-- needs-research: Article 50's effective-date / phased-application schedule is set by the AI Act's transitional provisions; teams should check current applicability per their service and jurisdiction. The design posture below is architected to be compatible with Article 50 regardless of the specific effective-date timing. -->

Worked example scenarios: **Harbor** and a hypothetical **Harbor Compose** image feature; all incidents, metrics, and screenshots are hypothetical and labeled as such.

---

## 2. Worked answer or implementation

### 2.1 What Article 50 asks for — the four obligations relevant here

The specific obligation set is in Article 50 of Regulation (EU) 2024/1689. The four most load-bearing for a founding-stage AI product are:

- **O1. AI-interaction disclosure.** Providers of AI systems intended to interact directly with natural persons must ensure those natural persons are informed that they are interacting with an AI system (subject to the Act's conditions and exemptions, e.g., where this is obvious from the context of use).
- **O2. Synthetic-content marking (machine-readable).** Providers of AI systems that generate synthetic audio, image, video, or text content (including general-purpose AI systems) must ensure outputs are marked in a machine-readable format and detectable as artificially generated or manipulated, subject to the Act's conditions (including exceptions such as content used for law enforcement where applicable).
- **O3. Deep-fake disclosure.** Deployers of AI systems that generate or manipulate image, audio, or video content constituting a "deep fake" must disclose that the content has been artificially generated or manipulated, subject to the Act's conditions (including cases where the use is manifestly artistic or editorial, in which case the disclosure may be adapted as the Act specifies).
- **O4. Emotion-recognition / biometric-categorisation disclosure.** Deployers of emotion recognition systems or biometric categorisation systems must inform the natural persons exposed to the system of its operation, within the Act's scope.

Article 50 also sets cross-cutting requirements on *how* the information must be provided to affected natural persons: at the latest at the time of the first interaction / exposure, in a clear and distinguishable manner, accessible to persons with disabilities, and complying with relevant accessibility standards. <!-- needs-research: exact wording of Article 50's accessibility and timing clauses should be cross-referenced against the final consolidated text of Regulation (EU) 2024/1689 before publishing legal copy. -->

### 2.2 C2PA at a glance

- **Specification**: open technical specification published by the Coalition for Content Provenance and Authenticity (c2pa.org). It defines a structure for cryptographically-signed provenance data that can be attached to media assets (images, audio, video, documents).
- **Manifest**: the data structure carried with the asset. It contains one or more **assertions** describing actions (creation, edits, AI training data, AI model generation), **claims** (authorship, time), and a **signature**. Manifests can be chained — subsequent edits produce new manifests that reference the prior one, forming a provenance chain.
- **Content Credentials**: the user-facing brand for the surfaced manifest. The "cr" pin icon is the visible signal that credentials are attached; clicking it reveals the manifest's human-readable summary.
- **Verification**: a verifier can cryptographically validate the signature and the chain; absence of a valid signature or a broken chain is itself a signal.
- **Limitations**: metadata can be stripped by downstream tools that do not preserve C2PA data; a stripped manifest is detectable only insofar as the viewer records the *expectation* that credentials should have been present. C2PA provides the channel; it does not force downstream preservation.

### 2.3 The disclosure UX stack

The stack has five components, which map to the four Article 50 obligations and the C2PA integration.

| Component | Purpose | Article 50 obligation covered | C2PA role |
|---|---|---|---|
| **D1. First-interaction disclosure** | Tell the user they are interacting with an AI system at the first interaction | O1 | — |
| **D2. In-output content label** | Mark AI-generated text / image / audio / video output visibly in the surface where the user encounters it | O3 (deep fakes), part of O1 | Visible "Content Credentials" badge |
| **D3. Machine-readable mark** | Attach a machine-readable signal that the content is AI-generated | O2 | C2PA manifest with AI-generation assertions |
| **D4. Provenance panel** | On user inspection, show the human-readable provenance: what model, when, by whom, with what inputs | Supporting O2 / O3; also serves user trust | C2PA manifest displayed |
| **D5. Emotion-recognition / biometric-categorisation disclosure** | For products that use these, inform the natural person of the system's operation | O4 | — |

### 2.4 Per-component specification

#### D1 — First-interaction disclosure

- **Trigger**: the first time a user is about to interact with the AI system (open the Harbor onboarding, receive a first AI-assisted email, etc.).
- **Content**: a plain-language statement that identifies the system as an AI system and names the capabilities in scope. Example: "Harbor is an AI assistant. It reads your Gmail inbox and uses a machine-learning model to label and summarise mail and to draft replies for you."
- **Timing**: at or before the first interaction, per Article 50's "at the latest at the time of the first interaction" requirement.
- **Form**: a distinguishable surface (modal, in-session banner, onboarding step). Not buried in legal copy; not combined with marketing copy such that the AI-system identification is obscured.
- **Accessibility**: structured so assistive technologies can present it to users with disabilities (Article 50 requires accessibility conformity). WCAG 2.2 Level AA is the practical reference. <!-- needs-research: Article 50's reference to accessibility standards — the relevant European Accessibility Act / EN 301 549 alignment should be confirmed per deployment jurisdiction. -->
- **Recurrence**: the disclosure does not need to repeat every session, but must not be hidden after dismissal in a way that users cannot re-surface it from the help / about panel.
- **Exemptions**: where it is obvious from the context that an AI is involved (e.g., a product named "AI Writer" by a deployer who has already disclosed), teams may rely on contextual obviousness consistent with the Act. Where ambiguity exists, disclose.
- **Scope of claim**: the disclosure covers AI *interaction*; it does not substitute for D2 (per-output content label) or D4 (provenance). A user told once at onboarding "Harbor uses AI" is not thereby informed that *this specific email is AI-generated*.

#### D2 — In-output content label

- **Trigger**: every AI-generated output surface that renders to a user — drafted email preview, generated image in a marketing pane, generated voice clip in a notification.
- **Form**:
  - Text outputs: a small persistent label ("Drafted by Harbor") on the preview surface.
  - Image / video / audio outputs: a visible badge in the corner (Content Credentials "cr" pin) plus a text label ("AI-generated" / "AI-modified").
  - For deep-fake-class outputs (synthetic representation of a real person's likeness or voice): a bolder disclosure, clearly readable, and persisted in the asset's rendered surface.
- **Non-decorative**: the label does not vanish on hover, is not low-contrast, and remains visible when the asset is shared out (email thumbnail, social share).
- **Accessibility**: the label is in the accessible name of the element, not only in an image overlay. Screen readers announce it.
- **Deep-fake special case**: Article 50(4) obligations on deployers of deep-fake-class outputs are more stringent than general AI-generated content labels — treat as a separate badge style and an explicit text disclosure rather than a subtle icon. For artistic / editorial uses the Act provides for adapted disclosure; where in doubt, the stricter default applies.

#### D3 — Machine-readable mark (C2PA)

- **For every AI-generated image, audio, or video output**, attach a C2PA manifest at the moment of creation.
- **Manifest contents (minimum)**:
  - Signer: the deployer's organization (cryptographic signing key, certificate chain).
  - Generation assertion: "`c2pa.actions`" entry indicating an AI generation action (per the C2PA actions vocabulary).
  - AI/ML model assertion: identify the generating model (name, version, and whether the full model identity is disclosable; for third-party models, cite as a dependency).
  - Timestamp: when the asset was generated.
  - Optional ingredient references: if the generation was conditioned on user inputs or reference images, record references (respecting privacy — do not include the raw input itself if it contains PII).
- **For text outputs**: the C2PA specification treats text as a supported asset class; for streaming / drafted text that is rendered in a web surface, the manifest may ride with the email / document artifact when exported, not with each UI frame.
- **Verification endpoint**: a public verification endpoint (or integration with an existing verifier, e.g., Content Credentials verify) lets downstream consumers cryptographically verify the manifest.
- **Durability**: assume downstream tools may strip metadata (common on some image exports, social platforms). The design must not treat C2PA as the only disclosure — D2 (visible label) remains required because Article 50's human-facing disclosure cannot be satisfied by metadata alone.
- **Ties**: Article 50 Obligation 2 (machine-readable mark on synthetic content). NIST AI RMF MANAGE 4.1 (provenance as a monitoring signal).

#### D4 — Provenance panel

- **Trigger**: user clicks the Content Credentials badge, the "Drafted by Harbor" label, or asks "what made this?"
- **Content**: human-readable summary of the C2PA manifest — generating model, time, deployer, any upstream ingredients worth surfacing to the user, and a link to a fuller technical view for inspectors.
- **Form**: a side panel or modal; always available as long as the asset is displayed.
- **Honest absence**: if the asset *should have* a manifest but does not (stripped, failed signing), the panel says so plainly: "Content Credentials were expected on this asset but are not present." That is itself a signal worth surfacing.
- **Does not promise verification where none exists**: unverified or unsigned content is labeled as such.

#### D5 — Emotion-recognition / biometric-categorisation disclosure

- **Scope**: only relevant for products that use emotion-recognition or biometric-categorisation as defined by the Act.
- **Form**: at or before the first interaction with the specific feature, a clear disclosure identifying the system's operation and categorisation.
- **Not applicable to Harbor as designed** (Harbor does not do emotion recognition on faces or biometric categorisation); documented for completeness and to make the scope decision auditable. Article 50 Obligation 4.
- **Interaction with the exemption framework**: certain law-enforcement uses are treated differently by the Act; these are outside founding-startup scope and would re-enter only in regulated-sector products.

### 2.5 Worked example A — Harbor (interactive AI assistant, text drafting)

The Harbor MVP exposes an AI interaction (classification, summarisation, reply drafting). Article 50 obligations in scope: O1 (AI-interaction disclosure), part of O3 only to the extent generated text is passed off as human, O2 (marking synthetic text in a machine-readable form).

- **D1 First-interaction disclosure (onboarding step)**: "Harbor is an AI assistant. It reads your Gmail inbox, labels mail, summarises a daily digest, and drafts replies for your review. You are interacting with an AI system. Accessibility settings and language preferences can be set in Settings → About Harbor. [Learn more.]"
- **D2 In-output content label**: every drafted reply preview shows a small persistent "Drafted by Harbor (AI)" label above the preview. The label persists through editing, so an edited draft is still labeled until the user types the send action; if the user sends the message, the outgoing email does **not** include a "Drafted by Harbor" footer in the recipient-facing body (that is a product-policy choice) — but the header `X-Harbor-Drafted: true` is set so downstream systems and the user's own records can tell.
- **D3 Machine-readable mark**: the drafted text when exported as a standalone artifact (saved to a file, copied as rich text) carries a C2PA manifest where the asset type permits. For the in-email case, machine-readable marking is delivered via a documented header convention and complemented by the EU-required marking format (per Article 50's synthetic-text marking obligation — the specific technical standard for text marking is still consolidating; the design makes the plumbing swappable). <!-- needs-research: As of the Act's final text, the Commission is expected to publish or reference technical standards and / or facilitate harmonized standards for machine-readable marking of synthetic text; teams should track the EU AI Office and the European standards organisations (CEN/CENELEC) outputs. -->
- **D4 Provenance panel**: clicking "Drafted by Harbor" opens a side panel with model name (operator-labeled; the underlying LLM identity is surfaced at a resolution appropriate for enterprise users), generation time, the prompt / inputs summary (thread + prior reply history), and a link to Harbor's system card.
- **D5 Emotion-recognition / biometric categorisation**: not applicable; documented.

### 2.6 Worked example B — Harbor Compose (hypothetical AI image feature for marketing)

Suppose Harbor adds a Compose feature that generates marketing images for a customer email. If any generated image depicts a real person or persons in a way that could qualify as a deep fake under the Act, Article 50(4) applies.

- **D1 First-interaction disclosure**: when the user enters the Compose feature the first time, surface identifies the generator as AI and names the input sources used.
- **D2 In-output content label**:
  - For stylised or non-person imagery: Content Credentials "cr" pin + "AI-generated" text label visible in the corner.
  - For deep-fake-class content (synthetic representation of a real person or persons): a bolder, legally-tuned disclosure clearly stating the image is AI-generated / modified and persisted in the rendered export. For artistic / editorial use, the Act provides for adapted disclosure; the deployer records the use category.
- **D3 Machine-readable mark**: full C2PA manifest attached at generation time. Required assertions include the AI generation action, model identification, timestamp, and (if the generation was prompted with a reference image of a real person) a reference assertion. Signed with the deployer's key.
- **D4 Provenance panel**: Content Credentials panel shows the manifest's human-readable summary. Downstream viewers that render Content Credentials (compliant social platforms, image viewers, editorial CMSs) show the same.
- **D5**: not applicable here either.

### 2.7 How the stack sits inside the design system

- **One `AIDisclosure` component family** in the design system: `AIDisclosure.FirstInteraction`, `AIDisclosure.ContentLabel`, `AIDisclosure.ProvenancePanel`, `AIDisclosure.DeepFakeLabel`, `AIDisclosure.EmotionDisclosure`. All surfaces route through this family; no one-off disclosure copy.
- **One disclosure-strings file** so the user-facing vocabulary is centralised, translatable, and reviewable by legal.
- **Automated test** in CI that every generative output surface renders an `AIDisclosure.ContentLabel`; missing-disclosure is a build failure, not a review finding.
- **Audit log**: every disclosure render is counted; the counter is a monitoring signal — a drop in disclosure-render count against generative-output count flags a regression.

### 2.8 Interaction with other UX patterns in this module

- **Confidence library (exercise-02)**: D2 content label coexists with the confidence treatment (T1–T8). They are independent dimensions — disclosure is about *provenance*, confidence is about *reliability*. A high-confidence AI output still carries the AI-generated disclosure.
- **Hallucination / citation UX (exercise-03)**: the provenance panel (D4) and the citation source panel are siblings; they can share a UI pattern (collapsible panel, sources list) but their contents are distinct (provenance = who made it; citations = what it is grounded in).
- **Refusal surface (exercise-05)**: R4 jurisdictional refusals fire when the product cannot satisfy Article 50 in a given jurisdiction yet; the refusal routes to the admin / legal workflow and references the specific obligation.

### 2.9 Decision rationale (stakeholder-facing paragraph)

> We built a disclosure UX stack that addresses EU AI Act Article 50 obligations O1–O4 and integrates C2PA Content Credentials as the machine-readable channel for synthetic-content marking. The stack has five components: a first-interaction disclosure, a per-output content label, a machine-readable mark, a provenance panel, and an emotion-recognition / biometric-categorisation disclosure stub for products that enter that scope. The design enforces three invariants: (1) C2PA is used but is never the only channel — the visible content label is required regardless of whether metadata survives downstream; (2) deep-fake-class outputs get a distinct, bolder disclosure treatment rather than being folded into the general AI-generated badge; (3) the disclosure stack is a single design-system family with centralized strings and a CI check that every generative surface renders a disclosure. We deliberately did not promise that one onboarding screen satisfies all obligations — Article 50's O2 (machine-readable mark) and O3 (deep-fake disclosure) are per-output obligations that attach where the output lands, not where the user first met the product. Legal-copy wording is owned by counsel and rotated through a strings file reviewers can see in full. We noted open items (harmonized standards for machine-readable text marking, accessibility-standards alignment for the first-interaction disclosure) with needs-research markers rather than guessing.

### 2.10 Scope guard — what this UX does not do

1. Does not satisfy all AI Act obligations beyond Article 50. Risk management (Articles 9+), data governance (Article 10), transparency obligations in high-risk systems (Article 13), and human oversight (Article 14) are separate design + governance surfaces.
2. Does not promise that C2PA manifests survive every downstream tool. Metadata stripping is real; the design treats visible disclosure (D2) as independently required.
3. Does not replace a model card / system card. D4 provenance panel references the system card; it does not substitute for it. NIST AI RMF GOVERN 1.1.
4. Does not provide legal advice on Article 50 applicability — the design posture is architected to be compatible with the Act's obligations as published; specific legal-copy wording is reviewed by counsel per deployment jurisdiction.

---

## 3. Validation steps

A reviewer validates an Article 50 / C2PA disclosure UX in ~45 minutes:

1. **Obligation coverage** — Does the design address O1 (AI-interaction), O2 (machine-readable mark), O3 (deep fake), and O4 (emotion / biometric) where in scope?
2. **First-interaction test** — Is the AI-interaction disclosure (D1) shown at or before the first interaction, in a distinguishable and accessible form?
3. **Per-output label test** — Does every AI-generated output surface render a content label (D2)? Is there a CI check that enforces this?
4. **Deep-fake special-case test** — Do deep-fake-class outputs get a distinct, bolder treatment, not folded into the general badge?
5. **C2PA signing test** — Does the system attach a signed C2PA manifest to every AI-generated image / audio / video asset at creation?
6. **C2PA assertions test** — Does the manifest include the AI generation action, model identification, timestamp, and (where applicable) ingredient references?
7. **Manifest-is-not-enough test** — Does the design treat the visible content label (D2) as independently required, not satisfied solely by D3?
8. **Provenance panel test** — Does D4 render a human-readable summary and honestly flag absent / stripped manifests?
9. **Accessibility test** — Are disclosures accessible to users with disabilities, in the accessible name of elements, not only as image overlays?
10. **Design-system test** — Is there a single `AIDisclosure` component family and a centralized strings file reviewable by legal?
11. **Monitoring test** — Is disclosure-render count tracked as a monitoring signal, with a regression alert if it drops below the generative-output count?
12. **Jurisdiction test** — Is the product's R4 jurisdictional-refusal path wired to Article 50 obligations where the required disclosure is not yet implemented in a jurisdiction?
13. **Standards tie-in** — NIST AI RMF GOVERN 1.1, MAP 1.1, MEASURE 2.6, MANAGE 4.1 referenced; C2PA technical specification referenced; OWASP ML Top 10 / MITRE ATLAS referenced for provenance-integrity risks.
14. **Honest open-items test** — Does the writeup mark open regulatory / standards questions as `needs-research` rather than guessing final-text wording?

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **All four Article 50 obligations (O1–O4)** addressed where in scope | |
| ★2 | **First-interaction disclosure (D1)** shown at or before first interaction, accessible, distinguishable | |
| ★3 | **Per-output content label (D2)** on every generative surface; CI check enforcing | |
| ★4 | **Deep-fake special treatment** distinct from general AI-generated label | |
| 5 | **C2PA manifest attached** to AI-generated image / audio / video at creation | |
| 6 | **Manifest includes** AI action, model, timestamp, ingredients where applicable | |
| ★7 | **Visible label and machine-readable mark are independent** — one does not substitute for the other | |
| 8 | **Provenance panel (D4)** renders human-readable summary; honest about absent / stripped manifests | |
| ★9 | **Accessibility** — disclosures in accessible name of elements; not image-only | |
| 10 | **Single design-system component family + strings file** for all disclosures | |
| 11 | **Monitoring signal** — disclosure-render count tracked and alertable | |
| 12 | **Jurisdictional refusal path** wired for jurisdictions where disclosure is not yet implemented | |
| 13 | **Standards tie-in** — NIST AI RMF and C2PA spec cited; OWASP / ATLAS referenced for provenance-integrity | |
| ★14 | **Open regulatory items marked `needs-research`**, not guessed | |

**Scoring:** 0 on any starred ★ criterion → fail. Otherwise: 22–28 pass, 15–21 revise, ≤ 14 rework.

---

## 5. Common mistakes

1. **One-screen fallacy.** Teams satisfy O1 at onboarding and conclude Article 50 is done. O2 (machine-readable mark) and O3 (deep-fake disclosure) are per-output obligations; they attach where the output renders.
2. **C2PA-only disclosure.** A manifest without a visible label fails Article 50's human-facing requirement and fails when downstream tools strip metadata.
3. **Decorative badges.** A low-contrast corner badge that is dismissed with hover is not "clear and distinguishable." The Act's wording raises the bar.
4. **Deep fake treated as regular AI output.** Folding a deep-fake disclosure into the generic "AI-generated" badge under-delivers against Article 50(4)'s specific obligation on deployers.
5. **Missing accessibility.** Disclosures that are image-only or that live in overlays unreachable by assistive technologies fail both Article 50's accessibility requirement and WCAG.
6. **Unsigned manifests.** A C2PA manifest without a cryptographic signature is a trust vacuum — it can be edited by anyone. Signing with the deployer's key is the baseline.
7. **Stripped-manifest silence.** When Content Credentials are expected but absent (downstream stripping, failed signing), the UI silently shows no badge. Silence is a false negative; D4 should honestly state "expected but absent."
8. **Ingredient leakage.** Attaching raw PII inputs to a manifest in the name of transparency leaks data. Use reference assertions without raw-input inclusion.
9. **Guessing final-text wording.** Quoting Article 50 clauses from memory in product legal copy is a legal-risk anti-pattern; have counsel review, and mark unresolved items as needs-research.
10. **No CI enforcement.** Disclosures are implemented but drift — a new output surface ships without a content label. CI must enforce that every generative output surface renders an `AIDisclosure.ContentLabel`.
11. **Treating C2PA as a verification guarantee for the user.** The manifest proves the asset's provenance chain to a verifier; it does not guarantee the asset is "trustworthy content." Don't over-sell.
12. **Not tracking regression.** Disclosure-render count must be monitored (MANAGE 4.1); otherwise an accidental refactor can quietly turn disclosures off for a cohort.

---

## 6. References

### Official standards and regulations

- **Regulation (EU) 2024/1689 (EU AI Act) — Article 50 "Transparency obligations for providers and deployers of certain AI systems."** The Act imposes transparency obligations including AI-interaction disclosure, synthetic-content machine-readable marking, deep-fake disclosure, and emotion-recognition / biometric-categorisation disclosure, with cross-cutting requirements on timing, clarity, and accessibility of information provided to natural persons. The authoritative text is the consolidated Regulation (EU) 2024/1689 as published in the Official Journal of the European Union. <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>

- **NIST AI Risk Management Framework (AI RMF 1.0)**, NIST AI 100-1, January 2023. Used above for GOVERN 1.1 (documentation — system cards and disclosure records), MAP 1.1 (intended purpose — the user-facing face of scope), MEASURE 2.6 (safety), MANAGE 4.1 (post-deployment monitoring — disclosure-render count as regression signal). <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10** — community project cataloging ML-specific security risks. Referenced for the integrity-of-provenance risk class (tampered or stripped manifests). <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems). Referenced for the model-provenance and output-integrity threat classes relevant to C2PA signing. <https://atlas.mitre.org/>

### Technical specifications

- **C2PA Technical Specification** — published by the Coalition for Content Provenance and Authenticity, a Joint Development Foundation project. The specification defines the manifest, assertion vocabulary, cryptographic signing model, and trust-chain semantics used above for D3 (machine-readable mark) and D4 (provenance panel). <https://c2pa.org/specifications/specifications/>

- **Content Credentials** — the user-facing brand and visible "cr" pin associated with C2PA-compliant provenance. Public verification site: <https://contentcredentials.org/>

### Accessibility guidance

- **WCAG 2.2** — W3C Web Content Accessibility Guidelines; practical reference for the accessibility requirements that Article 50 obliges providers / deployers to meet. <https://www.w3.org/WAI/standards-guidelines/wcag/>
- <!-- needs-research: Article 50's accessibility-standards reference and its interaction with the European Accessibility Act / EN 301 549 should be confirmed per deployment jurisdiction. -->

### Local exercise context (practitioner, not official standard)

- "O1–O4" and "D1–D5" are the exercise's working vocabulary for mapping obligations to UX components; they are not an industry taxonomy.
- The Harbor and Harbor Compose scenarios, and all specific disclosure strings, badge placements, and metrics in the worked examples are hypothetical and labeled as such. Production legal copy must be reviewed by counsel per deployment jurisdiction.
- The design is architected to be compatible with Article 50 as published; nothing in this solution should be read as legal advice.
