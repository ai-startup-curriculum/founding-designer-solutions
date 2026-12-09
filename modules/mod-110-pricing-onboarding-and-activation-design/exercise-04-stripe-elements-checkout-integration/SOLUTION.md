# exercise-04: Stripe Checkout Integration — Framing the Founding Call and Shipping the Surface — Reference Solution

> Module: `mod-110-pricing-onboarding-and-activation-design`
> Exercise: Make the founding-stage call between Stripe Checkout (hosted)
> and Stripe Elements (embedded) for Harbor's paid conversion, and ship
> the chosen surface as a runnable reference integration with the
> accessibility and billing-honesty affordances the module demands.

> Source policy note: this is an **implementation exercise**. Stripe
> product names, API shapes, PCI-DSS SAQ categories, and the Payment
> Request API are grounded in the official sources in
> [References](#6-references). The *Harbor* product and the $39/mo
> Founder plan are hypothetical fixtures (see `mod-110 exercise-01`).

---

## 1. Solution overview

A founding-stage team integrating Stripe for the first time usually
reaches for Elements because "it's embedded and we control the UI." That
instinct is almost always wrong at founding stage. The right call for
Harbor — and for most founding AI products with a straightforward
subscription — is **Stripe Checkout** (hosted), with the few branded
affordances Checkout exposes used deliberately.

The deliverable is:

1. **A decision matrix** — hosted Checkout vs. Elements vs. the
   middle-ground Payment Element on an embedded surface — scored on PCI
   scope, maintenance cost, accessibility default, Apple/Google Pay
   support, and parity with the symmetry rules from
   `mod-110 exercise-03`.
2. **A ship decision** — Stripe Checkout, with a one-page rationale
   that an engineer and a regulator could read in parallel.
3. **A runnable reference integration** — a minimal Node/Express
   backend that creates a Checkout Session for Harbor's Founder plan,
   plus a minimal client page that redirects to Checkout and handles
   success/cancel return URLs.
4. **A webhook handler skeleton** — to receive
   `checkout.session.completed` and `customer.subscription.*` events,
   with signature verification and idempotency notes.
5. **A test-plan checklist** — the discipline that makes a Stripe
   integration safe to ship from a founding-stage team.

Non-goals for founding stage:

- Payment methods beyond card and the Apple/Google Pay surfaces Stripe
  Checkout enables automatically. (SEPA, ACH, etc. are deferred.)
- Multi-currency pricing display (deferred until there are paying
  customers outside USD).
- In-product payment-method update on Elements (handled by Stripe
  Billing Customer Portal; see §2.4).

This exercise does **not** teach Stripe's API surface end-to-end; it
teaches the founding-stage design call and the minimum durable
integration shape.

---

## 2. Implementation — Worked answer (Harbor checkout)

### 2.1 Pass 1 — Decision matrix

| Axis | Stripe Checkout (hosted) | Payment Element (embedded) | Legacy card Elements (card-only, embedded) |
|---|---|---|---|
| **PCI scope** | SAQ A — lowest; Stripe hosts all card-data entry | SAQ A — Stripe-hosted iframes keep card data off your origin | SAQ A — same iframe model |
| **Maintenance** | Lowest. Stripe maintains the page; new payment methods land automatically. | Medium. You own the embedding page and the Elements upgrade cadence. | Medium-high. You own method logic; adding new methods is a code change. |
| **Default accessibility** | High. Checkout page is tested and maintained by Stripe against WCAG 2.1. | Medium. The embedding page's accessibility is on you. | Medium. Same as Payment Element. |
| **Apple / Google Pay** | Automatic when the merchant is configured for them. | Available with additional configuration. | Not automatic. |
| **Branding control** | Low — colour, logo, font via the Branding Settings API/dashboard. | High — your layout, your styles. | High — same as Payment Element. |
| **Symmetry with cancellation flow (`exercise-03`)** | Native — Checkout's success and cancel URLs are first-class. | Possible but you implement it. | Possible but you implement it. |
| **Time to first charge** | Hours. | 1–2 weeks of UX + testing. | 1–2 weeks. |
| **Risk surface** | Low. Stripe handles 3DS, SCA, Payment Request API, error recovery. | Medium. You still get Stripe's 3DS/SCA, but the surrounding page is your responsibility. | Medium. Same as Payment Element. |

**Decision: Stripe Checkout (hosted).** Reasoning:

1. PCI-DSS scope is already minimised with either option (SAQ A), but
   the operational burden of maintaining an embedded surface against
   evolving Strong Customer Authentication (PSD2 SCA) and
   3-D Secure 2 requirements is higher than the branding delta is worth
   for a founding-stage team. (See PSD2 and Stripe SCA docs in
   [References](#6-references).)
2. Checkout bundles Apple Pay, Google Pay, and card entry with
   accessibility defaults that are maintained by Stripe. Rebuilding
   those on an embedded page is the kind of work that takes week 3 of
   a founding engineer's time and shows up in quarter 2 as a GDPR /
   WCAG audit finding.
3. The branding delta Checkout costs us (logo, one accent colour, one
   font) is less than the branding delta a half-tested embedded page
   costs us (weeks of maintenance, intermittent regressions, the
   accessibility audit we cannot yet afford to sign).
4. The symmetry rules from `mod-110 exercise-03` are honoured natively
   — Checkout has a `cancel_url`, and we route it back to our pricing
   page with the prospect's tier context intact.

### 2.2 Pass 2 — Ship the hosted Checkout surface

**Flow:**

1. User clicks "Start 14-day trial" on `pricing/` (from
   `exercise-01`) and completes activation (`exercise-02`) without a
   card.
2. At trial-end, or when the user chooses to upgrade mid-trial, we POST
   to `/api/checkout/session` on our backend.
3. The backend creates a Stripe Checkout Session with the Founder
   price lookup key, the user's `customer_id` (or
   `customer_email`), and `success_url` / `cancel_url` pointing back
   to Harbor.
4. The client redirects to the Session URL.
5. User completes the payment on Stripe's hosted page.
6. Stripe redirects back to our `success_url`.
7. In parallel, Stripe fires a `checkout.session.completed` webhook
   which we verify and act on. We do not rely on the redirect to
   provision the subscription; the redirect is a UX confirmation
   only, and the webhook is the source of truth.

**Reference backend (Node/Express, minimal, illustrative):**

```js
// server/checkout.js
// Minimal founding-stage Stripe Checkout integration for Harbor.
// Uses the Stripe Node SDK; see https://docs.stripe.com/api for exact
// shapes. All non-trivial fields are grounded in the Checkout API
// reference.

const express = require('express');
const Stripe = require('stripe');

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
const app = express();

app.post(
  '/api/checkout/session',
  express.json(),
  async (req, res) => {
    const { userId, email } = req.user; // populated by auth middleware
    // Map our internal plan slug to a Stripe price via lookup_keys to
    // avoid hard-coding price IDs across environments.
    const [price] = (await stripe.prices.list({
      lookup_keys: ['founder_annual'],
      expand: ['data.product'],
      limit: 1,
    })).data;

    if (!price) {
      return res.status(500).json({ error: 'price_not_configured' });
    }

    const session = await stripe.checkout.sessions.create({
      mode: 'subscription',
      line_items: [{ price: price.id, quantity: 1 }],
      // Pass our internal id so the webhook can reconcile.
      client_reference_id: userId,
      customer_email: email,
      allow_promotion_codes: true,
      // Symmetry with exercise-03: the cancel_url returns to the
      // pricing page with the tier context intact.
      success_url: `${process.env.APP_URL}/billing/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${process.env.APP_URL}/pricing?checkout=cancelled&tier=founder`,
      // Billing honesty: we surface the 14-day trial and the cadence in
      // our own copy, but Checkout also summarises them for the user.
      subscription_data: {
        trial_period_days: 14,
        metadata: { source: 'in_product_upgrade' },
      },
    });

    return res.status(200).json({ url: session.url });
  }
);
```

**Reference client page (minimal, illustrative):**

```html
<!-- client/pricing.html — the "Upgrade to Founder" button fragment -->
<form
  method="post"
  action="/api/checkout/session"
  id="upgrade-form"
  aria-labelledby="upgrade-heading"
>
  <h2 id="upgrade-heading">Upgrade to Founder</h2>
  <p>
    $39/mo billed annually. 14-day trial, no card required to start.
    This subscription renews annually until you cancel; cancel anytime
    from Settings → Billing.
  </p>
  <button type="submit" class="cta-primary">
    Continue to secure checkout
  </button>
</form>

<script type="module">
  const form = document.getElementById('upgrade-form');
  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const res = await fetch('/api/checkout/session', { method: 'POST' });
    if (!res.ok) {
      // Surface a specific, actionable error. See exercise-02 §2.2
      // Screen 2 error rule.
      form.insertAdjacentHTML(
        'beforeend',
        '<p role="alert">We couldn\'t start checkout. Try again, or email founders@harbor.</p>'
      );
      return;
    }
    const { url } = await res.json();
    // Full-page redirect is the Stripe-documented pattern; do not open
    // Checkout in a new window or iframe.
    window.location.assign(url);
  });
</script>
```

Design discipline on the client page:

- **The button is a real `<button type="submit">`**, inside a `<form>`,
  with descriptive text ("Continue to secure checkout"). Not "Go," not
  an icon only (WCAG `2.4.4`).
- **Billing details (price, cadence, renewal) are on this page before
  the user leaves our origin.** The upgrade confirmation from
  `exercise-03` is not deferred to Stripe's hosted page; we reaffirm
  it on our own origin.
- **The error is announced with `role="alert"`** so screen readers hear
  it (WCAG `3.3.1`). The error copy is specific and names a recovery.
- **No credit-card data ever touches our origin.** This is the PCI-SAQ-A
  guarantee the hosted model buys us; we must not break it later with
  a "collect card details ourselves to speed things up" rewrite.

### 2.3 Pass 3 — Webhook handler skeleton

The webhook is the source of truth for subscription state. The redirect
from Checkout is a UX convenience; it can be lost (user closes the tab,
network drops). The webhook cannot be — Stripe retries with exponential
backoff and we must handle duplicates idempotently.

```js
// server/webhook.js — illustrative minimal shape
const express = require('express');
const Stripe = require('stripe');
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const WEBHOOK_SECRET = process.env.STRIPE_WEBHOOK_SECRET;

// Stripe requires the raw body for signature verification.
app.post(
  '/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    let event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        req.headers['stripe-signature'],
        WEBHOOK_SECRET
      );
    } catch (err) {
      // Signature verification failed — we did not send this event.
      return res.status(400).send(`signature_invalid`);
    }

    // Idempotency: Stripe retries. Use event.id as a dedup key.
    if (await alreadyProcessed(event.id)) {
      return res.status(200).send('ok');
    }

    switch (event.type) {
      case 'checkout.session.completed': {
        const session = event.data.object;
        await provisionSubscription({
          userId: session.client_reference_id,
          customerId: session.customer,
          subscriptionId: session.subscription,
        });
        break;
      }
      case 'customer.subscription.updated':
      case 'customer.subscription.deleted': {
        const sub = event.data.object;
        await syncSubscriptionState(sub);
        break;
      }
      // We handle only the events we need; unknown events return 200
      // so Stripe stops retrying them.
      default:
        break;
    }

    await markProcessed(event.id);
    return res.status(200).send('ok');
  }
);
```

Design discipline on the webhook:

- **Signature verification is not optional.** An unsigned webhook
  endpoint is a cross-origin trust boundary Stripe explicitly warns
  against.
- **Idempotency by `event.id`.** Stripe retries webhooks that do not
  return `2xx` within a window; without dedup, the same provisioning
  runs twice.
- **The webhook is the source of truth, not the redirect.** The
  `success_url` handler is UX; it confirms to the user that payment
  was received, but it does not provision — provisioning is driven by
  the webhook.
- **Unknown events return 200.** We acknowledge events we do not
  handle so Stripe stops retrying them; we do not pretend to handle
  them.

### 2.4 Pass 4 — Customer Portal (payment-method update, cancellation self-serve)

Harbor does not build its own "update card" surface. Stripe's Customer
Portal handles update-card, update-billing-address, and (configured
per our discipline from `exercise-03`) in-portal cancellation.

```js
app.post('/api/billing/portal', express.json(), async (req, res) => {
  const { customerId } = req.user;
  const session = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: `${process.env.APP_URL}/settings/billing`,
  });
  return res.status(200).json({ url: session.url });
});
```

In the Stripe dashboard, the Customer Portal is configured so that:

- **Cancellation is enabled.** The link from Harbor's Settings →
  Billing opens the portal, which honours the symmetry rule from
  `exercise-03` (Stripe's cancellation flow has the same simple-
  mechanism shape the FTC rule targets).
- **The configured "reasons for cancellation" are an optional post-
  cancel question with a skip — not a blocker.** (This is the
  closest Portal analogue to the exit-survey rule from
  `exercise-03`; verify the current Portal settings match.)
- **Payment-method update and invoice download are enabled.**

The payment-method update case is why we avoided Elements: building
and maintaining a cross-SCA update-card surface is a ~2–4 week project
every founding team under-estimates.

### 2.5 Pass 5 — Test plan

Required before the integration lands in production:

1. **Stripe test clocks** — create a test customer with the trial
   period, advance the clock through 14 days, verify the renewal
   charge fires and the webhook is received and processed.
2. **Card decline paths** — Stripe publishes fixed test card numbers
   (e.g. `4000000000000002` for a generic decline). Verify the
   decline is surfaced with specific, non-blame copy on the return
   path.
3. **3DS / SCA challenge path** — use the 3DS-required test card
   (e.g. `4000000000003220`). Verify the user flows through the
   authentication and returns to our `success_url`.
4. **Webhook signature failure** — send a forged webhook; verify the
   endpoint returns `400` and does not provision.
5. **Webhook idempotency** — re-send a `checkout.session.completed`
   event; verify the second run is a no-op.
6. **Cancellation via Customer Portal** — go through the portal's
   cancellation flow, verify `customer.subscription.deleted` fires,
   and verify the symmetry with the UX cancellation flow from
   `exercise-03`.
7. **Accessibility pass** — tab through the upgrade button on the
   pricing page; verify focus is visible (WCAG `2.4.7`), `role="alert"`
   errors are announced, the button copy reads correctly in a screen
   reader.
8. **Receipt / email verification** — verify Stripe's receipt email
   contains the plan name, amount, and the cancellation link we
   configured in the Portal.

### 2.6 One-page rationale (what engineering, GTM, and a future reviewer read)

> **Harbor Stripe integration v0.1 — rationale**
>
> *This note pins the integration design against a specific trade: we
> buy Stripe-maintained compliance and accessibility by accepting that
> card entry lives on a Stripe-hosted page.*
>
> **Choice:** Stripe Checkout (hosted), not Elements.
>
> **Why not Elements:** the branding delta Checkout costs us is
> smaller than the maintenance delta Elements costs us (SCA, Apple
> Pay, Google Pay, Payment Request API, update-card surface).
>
> **Why hosted is defensible for billing honesty:** we restate price,
> cadence, trial, and renewal **on our own origin** before the
> redirect, and in the receipt email and Customer Portal. The hosted
> page does not hide a term we did not already surface.
>
> **Source of truth for subscription state:** the webhook
> (`checkout.session.completed`, `customer.subscription.*`), not the
> redirect. Idempotency by `event.id`. Signature verification is
> non-negotiable.
>
> **Cancellation and update-card:** Customer Portal. We do not
> rebuild these surfaces.
>
> **Non-goals:** SEPA / ACH / multi-currency / in-product update-card
> surface.
>
> **Open decisions, dated for review 2026-03-30:** Apple Pay /
> Google Pay enablement; whether to show the Stripe test-mode banner
> in staging only vs. production; whether the Portal's "reasons for
> cancellation" copy needs to be re-worded to match `exercise-03`.
>
> **Governance notes:** PCI-DSS scope is SAQ A, maintained by not
> accepting card data on our origin. SCA/PSD2 is handled by Stripe.
> Accessibility of the hosted page is Stripe's commitment; the
> pre-redirect and post-redirect pages on our origin are our
> commitment and inherit from `mod-109`.
>
> *Signed: \[Founding Designer] / \[Founding Engineer] — 2026-02-28*

---

## 3. Validation steps

A reviewer can validate the integration in roughly 30 minutes:

1. **Decision matrix exists.** Is there a written comparison of the
   options, with a labelled choice and a reason? If the matrix is
   implicit, the rationale cannot be audited.
2. **No card data on the merchant origin.** Grep the client for any
   hand-rolled card-number input. If one exists, PCI scope has
   escalated.
3. **Webhook signature verification is present and gated.** Find the
   `constructEvent` call; verify the endpoint returns `400` on a
   forged webhook.
4. **Webhook idempotency key.** Is there a check against `event.id`
   before provisioning? If not, a retry will double-provision.
5. **Source-of-truth is the webhook, not the redirect.** Can the
   success-page handler be removed and the system still correctly
   provision? If removing it breaks provisioning, the redirect was
   doing work it should not have been doing.
6. **Billing details on the merchant origin.** Are price, cadence,
   trial length, and renewal cadence stated on the pre-redirect page?
   If the first time the user sees them is on the Stripe page, the
   billing-honesty rule from `exercise-03` has failed.
7. **Customer Portal symmetry.** Does the Portal expose cancellation
   with the simple-mechanism shape (same medium, no additional
   offers before completing)?
8. **Accessibility pass on merchant origin.** Button is a real
   `<button>` with descriptive text; errors use `role="alert"`;
   focus order makes sense; colour and contrast come from
   `mod-106 exercise-04` tokens.
9. **Test plan was executed.** Are the eight test cases in §2.5
   documented as run, with Stripe test-clock output or an equivalent
   log?
10. **Rationale note exists.** One page. Dated. Open decisions
    named.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Decision matrix** present; choice is explicit, with a reason | |
| ★2 | **Hosted Checkout** chosen (or Elements chosen with a defended reason that still achieves SAQ A) | |
| ★3 | **Webhook signature verification** is implemented and the forged-signature test passes | |
| ★4 | **Webhook idempotency** by `event.id` is implemented | |
| ★5 | **Subscription provisioning is driven by the webhook**, not the redirect | |
| ★6 | **No card data on the merchant origin** | |
| 7 | **Billing details** (price, cadence, trial, renewal) on the merchant origin before redirect | |
| 8 | **Customer Portal** used for cancellation and update-card | |
| 9 | **Cancellation symmetry** with `exercise-03` maintained in Portal configuration | |
| 10 | **Accessibility pass** on the merchant-origin pages | |
| 11 | **Test plan executed** — 3DS, decline, trial clock, webhook replay, cancellation | |
| 12 | **Rationale note** exists, dated, with open decisions | |

**Scoring:** 0 on any ★ → fail. Otherwise: 19–24 pass, 14–18 revise,
≤ 13 rework.

---

## 5. Common mistakes

1. **Choosing Elements for "branding."** The branding delta is
   smaller than the maintenance delta. Fix: pick hosted Checkout
   unless there is a *specific* flow (e.g. a multi-step wallet-first
   checkout) that hosted cannot do.
2. **No webhook signature verification.** The endpoint will accept
   any POST, including forged ones, and provision bogus
   subscriptions. Fix: `constructEvent` with the signing secret;
   return `400` on failure.
3. **Treating the redirect as the source of truth.** User closes the
   tab, redirect is lost, the user is charged but not provisioned.
   Fix: webhook drives provisioning; redirect confirms.
4. **No idempotency on the webhook.** Stripe retries on `5xx`;
   without dedup, the same event provisions twice. Fix: check
   `event.id` against a processed-events store.
5. **Hand-rolling an update-card surface.** Weeks lost to
   maintenance; SCA regressions in production. Fix: Customer Portal.
6. **Forgetting to restate price and cadence on the merchant
   origin.** The user sees "$39 annually" for the first time on the
   Stripe page, which fails `exercise-03`'s billing-honesty rule even
   though Stripe itself is honest. Fix: restate on the pre-redirect
   page.
7. **Collecting card data in a hand-rolled form "just for validation."**
   Immediately escalates PCI scope beyond SAQ A. Fix: only ever use
   Stripe-hosted card-entry surfaces.
8. **Cancel URL points to a generic home page.** The user loses
   context (which tier they were considering) and the pricing page
   has no analytics hook for the drop-off. Fix: `cancel_url` returns
   to `pricing?checkout=cancelled&tier=…`.
9. **Portal "reasons for cancellation" configured as required.**
   Reintroduces a dark pattern the `exercise-03` symmetry audit
   banned. Fix: optional, with a skip, matching `exercise-03`.
10. **No test plan execution log.** Integration ships, 3DS fails in
    production, nobody knows whether it was ever tested. Fix: run
    the eight cases in §2.5 and store the output with the rationale
    note.

---

## 6. References

### Official standards, product documentation, and regulatory sources

- **Stripe Checkout — product documentation.** The hosted-page product
  used in §2.2, including session creation, success/cancel URLs,
  `client_reference_id`, `allow_promotion_codes`, and
  `subscription_data.trial_period_days`.
  <https://docs.stripe.com/payments/checkout>

- **Stripe Elements — product documentation.** The embedded-component
  alternative compared in §2.1.
  <https://docs.stripe.com/payments/elements>

- **Stripe webhooks — signing secrets and idempotency.** The
  `constructEvent` signature verification pattern and the retry/
  idempotency semantics applied in §2.3.
  <https://docs.stripe.com/webhooks>

- **Stripe Billing Customer Portal.** The hosted update-card and
  cancellation surface used in §2.4.
  <https://docs.stripe.com/customer-management>

- **Stripe test cards and test clocks.** The specific card numbers
  referenced in the test plan (§2.5). <https://docs.stripe.com/testing>

- **PCI Security Standards Council — PCI-DSS v4.0 and Self-Assessment
  Questionnaire (SAQ) A.** The scope floor the hosted model buys us.
  <https://www.pcisecuritystandards.org/document_library>

- **European Union, Revised Payment Services Directive (PSD2, Directive
  (EU) 2015/2366) — Strong Customer Authentication.** The SCA regime
  Stripe handles on our behalf when we use hosted Checkout or the
  Payment Element.
  <https://eur-lex.europa.eu/eli/dir/2015/2366/oj>

- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.**
  `2.4.4 Link Purpose`, `2.4.7 Focus Visible`, `3.3.1 Error
  Identification` used on the merchant-origin pages.
  <https://www.w3.org/TR/WCAG21/> and <https://www.w3.org/TR/WCAG22/>

- **NIST AI Risk Management Framework (AI RMF 1.0)**, January 2023.
  Billing surfaces for an AI product are where the intended-purpose
  statement (`MAP 1.1`) meets the paying user; the restatement of the
  Harbor scope on the upgrade page in §2.2 is a `MAP 1.1` affordance.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10.** Pointer: the webhook
  endpoint and the subscription-state database are not ML surfaces,
  but the fact that paid subscription triggers the user's data to
  enter the model's provisioning path means `ML04 Membership
  Inference` concerns on data-at-rest apply; tracked in the
  module-level risk register.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS.** Pointer: the Stripe-hosted surface reduces the
  human-factor attack surface (confirmshaming or hidden-charge
  patterns) that ATLAS tracks under over-trust tactics.
  <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Decision matrix," "symmetry," "source of truth" are practitioner
  integration-design vocabulary.
- The *Harbor* scenario, the $39/mo Founder plan, the 14-day trial,
  the Founder renewal cadence, and the team composition are
  hypothetical fixtures continuous with `mod-110 exercise-01`.
- Stripe product behaviour cited in this solution is current to the
  linked product documentation at the time of writing. Verify the
  specific API shapes against <https://docs.stripe.com/api> before
  shipping, since the SDK evolves on a rolling basis.
