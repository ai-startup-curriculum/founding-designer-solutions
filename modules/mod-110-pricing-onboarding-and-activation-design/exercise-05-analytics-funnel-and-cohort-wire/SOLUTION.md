# exercise-05: Analytics Funnel and Cohort Wire — Reference Solution

> Module: `mod-110-pricing-onboarding-and-activation-design`
> Exercise: Wire the activation funnel from `exercise-02` and the upgrade
> and cancellation flows from `exercise-03` into an analytics backbone
> that a founding-stage team can read on a single page — activation
> funnel, upgrade conversion, and weekly cohort retention — without
> importing a tracking stack that breaks GDPR or burns weeks on setup.

> Source policy note: this is an **implementation exercise**. Vendor
> product shapes (PostHog / Mixpanel / Amplitude / ClickHouse) are
> grounded in the official sources in [References](#6-references);
> event names and payload shapes are continuous with
> `exercise-02 §2.4`. The *Harbor* product, the 20-minute activation
> window, and the paid-cohort size are hypothetical fixtures.

---

## 1. Solution overview

A founding-stage analytics stack has one job: *answer four questions, on
one page, every Monday, for the two months that come after the product
launches.* The four questions are:

1. **Activation:** of users who started a trial last week, what percent
   hit the activation metric from `exercise-02` within the first
   session?
2. **Upgrade conversion:** of users who hit the Starter history wall
   from `exercise-03 §2.1`, what percent upgraded in-session, within
   the trial, or at trial-end?
3. **Cancellation reasons:** of users who cancelled last week, what did
   they say (if they said anything), and did they come in through the
   downgrade-to-Starter alternative or straight through?
4. **Weekly cohort retention:** of users who activated in week N, what
   percent were still active in week N+1, N+2, N+4, N+8?

The deliverable is:

1. **An event schema** — the full list of events the product emits,
   each with a stable name, a documented payload, and a classification
   (telemetry / product / revenue).
2. **A PII and GDPR posture** — what we collect, what we do not, how
   consent is captured, how the retention window is enforced.
3. **A storage and query choice** — the founding-stage call between
   a managed product-analytics tool (PostHog / Mixpanel / Amplitude)
   and a hand-rolled warehouse-first stack (ClickHouse / BigQuery +
   SQL on top).
4. **The four queries** — SQL (or the vendor-tool equivalent) for the
   activation funnel, upgrade conversion, cancellation reasons, and
   weekly cohort retention.
5. **A one-page dashboard spec** — what the Monday-morning view
   actually looks like.

Non-goals for founding stage:

- Per-session heatmaps or session replay (deferred; privacy cost is
  high, insight-per-effort is low at this scale).
- Multi-touch attribution across marketing channels (deferred until
  there is a marketing spend to attribute).
- Real-time operational dashboards for engineering (that is a
  different exercise).

---

## 2. Implementation — Worked answer (Harbor analytics wire)

### 2.1 Pass 1 — Event schema

Twelve events total: the five activation events from `exercise-02 §2.4`
plus seven new ones for upgrade, cancellation, and lifecycle. Events are
**product events** (user-initiated), **lifecycle events** (system
state changes the user caused), or **revenue events** (billing events,
usually sourced from Stripe webhooks).

| Event name | Kind | Source | Fires on |
|---|---|---|---|
| `activation_started` | product | client | Welcome screen render (`exercise-02` Screen 1) |
| `mailbox_connected` | product | client | OAuth success |
| `first_classification_ready` | lifecycle | server | First classification batch complete |
| `first_classification_opened` | product | client | Reveal screen render |
| `first_correction_or_confirm` | product | client | User submits correction or confirms "Right" |
| `history_wall_hit` | product | client | Starter user filters/scrolls past 7-day window (`exercise-03 §2.1`) |
| `upgrade_card_shown` | product | client | Upgrade inline card appears |
| `upgrade_card_dismissed` | product | client | User clicks "Not now" |
| `checkout_started` | product | client | User clicks the upgrade CTA |
| `subscription_created` | revenue | server (webhook) | `checkout.session.completed` from Stripe (`exercise-04 §2.3`) |
| `subscription_cancelled` | revenue | server (webhook) | `customer.subscription.deleted` from Stripe |
| `cancellation_reason_submitted` | product | client | User submits the optional post-cancel survey (`exercise-03 §2.2` C4) |

Each event has a flat payload. The payload rules are the same as the
five from `exercise-02`:

- **No PII.** No sender, no subject, no message body, no email address,
  no inbox contents in events. User identification is by an opaque
  internal `user_id`. The analytics store is **not** a source of
  truth for user-identifying data.
- **No free-text.** If a field cannot be enumerated at write-time, it
  does not belong in the event. (The cancellation reason survey is
  a radio set with fixed values; a "write your own reason" option is
  explicitly deferred, see non-goals.)
- **Categorical, past-tense, snake_case, user-centric.**
- **Client timestamps are `client_ts` (ISO 8601 UTC); server events
  stamp `server_ts`.**

New-event payload shapes:

```json
// Starter user hit the 7-day history wall
{
  "event": "history_wall_hit",
  "user_id": "u_...",
  "days_back_requested": 14,
  "client_ts": "2026-02-18T09:11:03Z"
}

// Upgrade inline card appeared in the user's view
{
  "event": "upgrade_card_shown",
  "user_id": "u_...",
  "trigger_event_id": "evt_history_wall_hit_...",
  "client_ts": "2026-02-18T09:11:03Z"
}

// User clicked "Not now"
{
  "event": "upgrade_card_dismissed",
  "user_id": "u_...",
  "client_ts": "2026-02-18T09:11:12Z"
}

// User clicked "Continue to secure checkout"
{
  "event": "checkout_started",
  "user_id": "u_...",
  "plan_slug": "founder_annual",
  "trigger_event_id": "evt_history_wall_hit_...",
  "client_ts": "2026-02-18T09:11:19Z"
}

// Stripe webhook — paid subscription created
{
  "event": "subscription_created",
  "user_id": "u_...",
  "plan_slug": "founder_annual",
  "trial_end": "2026-03-04",
  "server_ts": "2026-02-18T09:12:40Z"
}

// Stripe webhook — subscription ended
{
  "event": "subscription_cancelled",
  "user_id": "u_...",
  "plan_slug": "founder_annual",
  "effective_end": "2026-03-18",
  "server_ts": "2026-02-28T13:42:11Z"
}

// Post-cancellation survey (optional, fires only if submitted)
{
  "event": "cancellation_reason_submitted",
  "user_id": "u_...",
  "reason": "price",               // enum: price | activation | feature_gap | switched | other
  "took_downgrade_offer": false,
  "client_ts": "2026-02-28T13:43:01Z"
}
```

Design discipline on `trigger_event_id`:

- The `upgrade_card_shown` and `checkout_started` events reference the
  `event_id` that triggered them (e.g. a `history_wall_hit`). This is
  the attribution chain for the "did the upgrade moment convert"
  question — the answer requires knowing *which* wall hit triggered
  the card, not just that *some* wall hit did.
- The chain is one hop deep. Deeper chains are deferred.

### 2.2 Pass 2 — PII and GDPR posture

**What we collect in analytics events:** `user_id` (opaque internal
identifier), the categorical payload fields in §2.1, client and server
timestamps, and the user's **approximate region** derived from IP at
ingest (country-level, not city-level). We do not store the IP
itself.

**What we do not collect in analytics events:** email, name, inbox
contents, message IDs, sender identities, subject lines, free-text
corrections, raw browser user-agent strings (we keep a coarse
browser family instead), or any field that could be joined back to a
specific email account by an attacker with access to the analytics
store alone.

**Consent:**

- On first load in jurisdictions covered by GDPR / ePrivacy / UK DPA,
  Harbor shows a one-time consent card that distinguishes
  **essential** (Stripe, auth, server-side revenue events) from
  **analytics** (client-side product events). The analytics events
  do not fire until the user consents; the revenue events fire
  regardless, because they are necessary for the contract the user
  is paying under (Article 6(1)(b) of GDPR — necessary for
  performance of a contract).
- The consent decision is stored on the server against the
  `user_id`, so it is not re-prompted per-device.
- "Reject" is a first-class, same-weight button as "Accept." See
  `exercise-03` symmetry audit.

**Retention:**

- Raw events are retained for 180 days in the analytics store, then
  deleted.
- Rolled-up weekly cohort tables (no per-user rows) are kept
  indefinitely.
- On a GDPR Article 17 (right to erasure) request, we delete raw
  events for that `user_id` within 30 days. The rollups already
  contain no identifying fields, so no action is required there.

**Vendor choice and data-processing addendum (DPA):**

- Whichever vendor we pick (see §2.3), the DPA they publish must
  support EU-US SCCs (standard contractual clauses) or an equivalent
  mechanism post-Schrems II.
- We configure the vendor to receive events via a server-side proxy,
  not direct from the client. This gives us one place to strip any
  field that leaks past the schema review.

### 2.3 Pass 3 — Storage and query choice

| Option | PostHog (self-hosted or cloud) | Mixpanel / Amplitude | Warehouse-first (ClickHouse / BigQuery + SQL) |
|---|---|---|---|
| **Time to first query** | Hours. | Hours. | Days–weeks. |
| **Funnel / cohort UI** | Built in. | Built in. | Build your own in a BI tool. |
| **Session replay** | Built in (off by default; we leave it off). | Add-on. | Not natively. |
| **Event export** | Export to warehouse supported. | Export to warehouse supported. | You *are* the warehouse. |
| **GDPR posture** | DPA + SCCs published; self-host option available. | DPA + SCCs published. | You own the posture. |
| **Monthly cost at Harbor's scale (fixture: ~2k MAU)** | Free tier covers it; low thousands at scale. | Single to low thousands. | Fixed infra cost + eng time. |
| **Lock-in** | Medium — event names are portable; UIs are not. | Medium–high. | Low — you own the SQL. |

**Decision: PostHog (cloud tier), with event export enabled to a flat
S3/GCS bucket from day one.** Reasoning:

1. The Monday-morning dashboard works in hours, not weeks.
2. Event export means we are never trapped — the warehouse-first
   migration is a day of work, not a quarter.
3. The DPA, SCCs, and the ability to run server-side ingestion via a
   proxy clear the GDPR posture requirement.
4. Session replay is available but off; we do not enable it at
   founding stage because the privacy cost is disproportionate to
   the insight.

This decision is **revocable**. If PostHog's shape stops fitting at
10× the current scale, the warehouse-first option is a day away
because the raw events are already exported.

### 2.4 Pass 4 — The four queries

Queries are shown in the PostHog UI's conceptual form and in SQL
(assuming the events landed in a `events` table with the shape from
§2.1). The SQL is the authoritative version — PostHog funnel
definitions can drift silently; SQL cannot.

**Query 1 — Activation funnel (session 1, 20-minute window)**

PostHog funnel:
- Step 1: `activation_started`
- Step 2: `mailbox_connected`
- Step 3: `first_classification_ready`
- Step 4: `first_classification_opened`
- Step 5: `first_correction_or_confirm`
- Window: 20 minutes from Step 1.
- Breakdown: none at this stage.

SQL (equivalent, grouped by week):

```sql
WITH starts AS (
  SELECT user_id, client_ts AS t0,
         date_trunc('week', client_ts) AS cohort_week
  FROM events WHERE event = 'activation_started'
),
step_hits AS (
  SELECT s.cohort_week, s.user_id,
    MIN(CASE WHEN e.event = 'mailbox_connected'           AND e.client_ts <= s.t0 + INTERVAL '20 minute' THEN e.client_ts END) AS t_conn,
    MIN(CASE WHEN e.event = 'first_classification_ready'  AND e.client_ts <= s.t0 + INTERVAL '20 minute' THEN e.client_ts END) AS t_ready,
    MIN(CASE WHEN e.event = 'first_classification_opened' AND e.client_ts <= s.t0 + INTERVAL '20 minute' THEN e.client_ts END) AS t_open,
    MIN(CASE WHEN e.event = 'first_correction_or_confirm' AND e.client_ts <= s.t0 + INTERVAL '20 minute' THEN e.client_ts END) AS t_corr
  FROM starts s JOIN events e ON e.user_id = s.user_id
  GROUP BY 1, 2
)
SELECT cohort_week,
       COUNT(*)                                         AS started,
       COUNT(t_conn)                                    AS reached_connected,
       COUNT(t_ready)                                   AS reached_ready,
       COUNT(t_open)                                    AS reached_opened,
       COUNT(t_corr)                                    AS activated,
       ROUND(100.0 * COUNT(t_corr) / NULLIF(COUNT(*), 0), 1) AS activation_pct
FROM step_hits
GROUP BY cohort_week
ORDER BY cohort_week;
```

**Query 2 — Upgrade conversion from the history wall**

PostHog funnel:
- Step 1: `history_wall_hit`
- Step 2: `upgrade_card_shown` (where `trigger_event_id = Step 1.id`)
- Step 3: `checkout_started` (where `trigger_event_id = Step 1.id`)
- Step 4: `subscription_created` (within 14 days — trial length)

SQL:

```sql
WITH walls AS (
  SELECT event_id AS wall_id, user_id, client_ts AS t0,
         date_trunc('week', client_ts) AS cohort_week
  FROM events WHERE event = 'history_wall_hit'
)
SELECT w.cohort_week,
       COUNT(DISTINCT w.wall_id)                                                               AS walls_hit,
       COUNT(DISTINCT s.event_id) FILTER (WHERE s.event = 'upgrade_card_shown')                AS cards_shown,
       COUNT(DISTINCT s.event_id) FILTER (WHERE s.event = 'checkout_started')                  AS checkouts_started,
       COUNT(DISTINCT c.user_id)                                                               AS subscribed,
       ROUND(100.0 * COUNT(DISTINCT c.user_id) / NULLIF(COUNT(DISTINCT w.wall_id), 0), 1)      AS wall_to_sub_pct
FROM walls w
LEFT JOIN events s
  ON s.user_id = w.user_id AND s.trigger_event_id = w.wall_id
LEFT JOIN events c
  ON c.user_id = w.user_id AND c.event = 'subscription_created'
 AND c.server_ts BETWEEN w.t0 AND w.t0 + INTERVAL '14 day'
GROUP BY w.cohort_week
ORDER BY w.cohort_week;
```

**Query 3 — Cancellation reasons**

```sql
SELECT date_trunc('week', server_ts)                                      AS cancel_week,
       sc.user_id,
       COALESCE(cr.reason, 'not_submitted')                               AS reason,
       COALESCE(cr.took_downgrade_offer, false)                           AS took_downgrade
FROM events sc
LEFT JOIN events cr
  ON cr.user_id = sc.user_id
 AND cr.event   = 'cancellation_reason_submitted'
 AND cr.client_ts BETWEEN sc.server_ts AND sc.server_ts + INTERVAL '2 day'
WHERE sc.event = 'subscription_cancelled';
```

Roll-up the row set in the dashboard — counts per reason per week. A
reason of `not_submitted` is itself data (survey is optional; see
`exercise-03`).

**Query 4 — Weekly cohort retention (activated users only)**

```sql
WITH cohort AS (
  SELECT user_id,
         MIN(client_ts)                       AS activated_at,
         date_trunc('week', MIN(client_ts))   AS cohort_week
  FROM events
  WHERE event = 'first_correction_or_confirm'
  GROUP BY user_id
),
weekly_active AS (
  SELECT user_id, date_trunc('week', client_ts) AS active_week
  FROM events
  WHERE event IN ('first_classification_opened', 'first_correction_or_confirm')
  GROUP BY user_id, date_trunc('week', client_ts)
)
SELECT c.cohort_week,
       EXTRACT(DAY FROM (w.active_week - c.cohort_week))/7 AS week_offset,
       COUNT(DISTINCT w.user_id)                           AS users_active,
       (SELECT COUNT(*) FROM cohort c2 WHERE c2.cohort_week = c.cohort_week) AS cohort_size,
       ROUND(100.0 * COUNT(DISTINCT w.user_id) /
             NULLIF((SELECT COUNT(*) FROM cohort c2 WHERE c2.cohort_week = c.cohort_week), 0), 1)
                                                           AS retention_pct
FROM cohort c
JOIN weekly_active w ON w.user_id = c.user_id
WHERE w.active_week BETWEEN c.cohort_week AND c.cohort_week + INTERVAL '8 week'
GROUP BY c.cohort_week, w.active_week
ORDER BY c.cohort_week, week_offset;
```

Design discipline on the queries:

- **"Active" is defined.** For Harbor, a user is "active in week N" if
  they opened or corrected a classification in week N. We do **not**
  count a background OAuth refresh as activity. The definition is
  shipped alongside the query.
- **Funnel step windows are stated.** 20 minutes for activation, 14
  days for upgrade. A funnel with no window is a funnel that silently
  changes shape.
- **Breakdowns are added later.** The first version of each query
  reports one number per week. Breakdowns (trial source, device
  class) are added only after the baseline number has a month of
  signal.

### 2.5 Pass 5 — One-page Monday dashboard spec

```
┌───────────────────────────────────────────────────────────────┐
│  Harbor — Weekly (week of Feb 15, 2026)                       │
├───────────────────────────────────────────────────────────────┤
│  ACTIVATION                                                    │
│  Last week: 62% (42 / 68 trials activated inside 20 min)       │
│  Prior week: 58%   8-week trailing: 59%                        │
│  [Funnel bar chart: started / connected / ready / opened /     │
│   activated]                                                   │
├───────────────────────────────────────────────────────────────┤
│  UPGRADE CONVERSION (from history wall)                        │
│  Last week: 14% (6 / 42 wall-hits → paid within 14 days)       │
│  Of those: 5 upgraded in-session; 1 at trial end               │
│  [Funnel: wall-hit / card-shown / checkout-started / paid]     │
├───────────────────────────────────────────────────────────────┤
│  CANCELLATIONS                                                 │
│  Last week: 3 cancelled (0 took downgrade offer)               │
│  Reasons: price 1, feature_gap 1, not_submitted 1              │
├───────────────────────────────────────────────────────────────┤
│  COHORT RETENTION                                              │
│  [Triangle grid: rows = cohort week, cols = week-offset        │
│   0..8, cells = retention_pct]                                 │
└───────────────────────────────────────────────────────────────┘
```

Design discipline on the dashboard:

- **One page.** If the dashboard spills to a second page, remove the
  bottom third. The Monday-morning view is a steering-wheel, not a
  cockpit.
- **Each panel has a comparison.** Last week vs. prior week vs.
  trailing 8 weeks. A single number has no error bar; a comparison
  does.
- **No "percent change" headlines without absolute numbers.** "+15%"
  on a cohort of 8 is one person; the absolute number makes that
  visible.
- **Cancellations panel names the downgrade-offer uptake.** This is
  the symmetry hook with `exercise-03`: did the alternative we
  offered actually help, or was it theatre?

### 2.6 One-page analytics rationale

> **Harbor analytics wire v0.1 — rationale**
>
> *Any change to the event schema must be reviewed against this
> rationale and against the GDPR posture in §2.2. Adding a new field
> is a schema review; renaming an event is a breaking change.*
>
> **Schema:** twelve events, flat payloads, categorical fields only,
> no PII, past-tense snake_case names.
>
> **PII posture:** no email, no inbox contents, no free text. Region
> is country-level only. Consent-gated for GDPR/UK users; revenue
> events run regardless under Article 6(1)(b).
>
> **Vendor:** PostHog cloud with event export enabled. Chosen for
> time-to-dashboard and for the escape hatch — raw events live in a
> bucket we control.
>
> **Dashboard:** one page, four panels, each with a week-over-week
> and 8-week trailing comparison.
>
> **Definitions shipped with queries:** "active" means opened or
> corrected a classification; activation window is 20 minutes;
> upgrade window is 14 days.
>
> **Non-goals:** session replay, multi-touch attribution,
> free-text survey fields, heatmaps.
>
> **Open decisions, dated for review 2026-03-30:** whether to add a
> breakdown by acquisition source once the referral copy lands;
> whether to add a "weekly digest opened" event to the retention
> definition.
>
> **Governance notes:** this wire is the primary surface where
> product analytics meets GDPR. Any new event must be reviewed
> against the PII rule in §2.2. The retention window (180 days raw,
> indefinite rollups with no identifiers) is pre-committed; we do
> not extend it without a documented reason.
>
> *Signed: \[Founding Designer] / \[Founding Engineer] — 2026-03-05*

---

## 3. Validation steps

A reviewer can validate the analytics wire in roughly 30 minutes:

1. **Schema review.** Can you read the twelve event names and
   describe what each means in one sentence? If any name reads as
   ambiguous ("engagement", "interaction"), it is not a usable event.
2. **PII sweep.** For each event, inspect the payload. Any field that
   could be joined back to a person by an attacker with only the
   analytics store? If so, the event fails.
3. **Free-text sweep.** Any field that is a `string` without an
   `enum`? If so, the event fails — the sort of thing a user typed
   into a reason box ends up in the analytics store without consent.
4. **Consent gating.** Walk the first-load flow in a GDPR
   jurisdiction. Are product events held until consent? Are revenue
   events (Stripe webhooks) processed regardless? Are the "Accept"
   and "Reject" buttons same-size?
5. **Retention policy present.** Is there a named, dated commitment
   to delete raw events at 180 days? Is there a documented
   Article 17 flow?
6. **Query definitions.** For each of the four queries, is there a
   written definition of what "active," "activated," "upgraded,"
   "cancelled" mean? If "activated" is implicit in the SQL, two
   readers will disagree on what the number means.
7. **Trigger chain for upgrade attribution.** Does `upgrade_card_shown`
   carry the `event_id` of the `history_wall_hit` that caused it?
   Without it, "did the upgrade moment convert" cannot be answered
   honestly.
8. **Dashboard is one page.** Place the dashboard on one browser
   view. If it scrolls, the first version is too large.
9. **Each panel has a comparison.** No lone-number metrics. "62%"
   alone is noise; "62% vs. 58% prior; 59% trailing" is signal.
10. **Downgrade-offer uptake visible.** Is the uptake on
    `took_downgrade_offer` visible in the cancellation panel? If not,
    `exercise-03`'s save-offer discipline cannot be audited.
11. **Rationale note exists.** One page. Dated. Open decisions
    named.
12. **Escape hatch.** Is the raw event export enabled on day one? If
    not, vendor lock-in is a quarter-two problem.

A wire that passes 1–7 is defensible to ship; 8–12 catch the drift.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Event schema** is twelve events (or a named subset), flat, categorical, no PII | |
| ★2 | **PII sweep passes** — no field could join back to a specific user via the analytics store | |
| ★3 | **Consent gating** — product events held until consent in GDPR jurisdictions; revenue events run regardless under 6(1)(b) | |
| ★4 | **Retention policy** — raw events ≤ 180 days; rollups have no identifiers; Article 17 flow documented | |
| ★5 | **Four queries** are written, with their definitions ("active," "activated," etc.) stated | |
| ★6 | **Upgrade attribution chain** (`trigger_event_id`) is present | |
| 7 | **Vendor choice** is explicit, defended, with an export-based escape hatch | |
| 8 | **Dashboard** is one page with week-over-week and 8-week trailing comparisons | |
| 9 | **Downgrade-offer uptake** is surfaced in the cancellation panel | |
| 10 | **Definitions shipped with queries** — activation window, upgrade window, "active" | |
| 11 | **Rationale note** exists, dated, with open decisions | |
| 12 | **Non-goals explicit** — session replay, free-text survey, multi-touch deferred by name | |

**Scoring:** 0 on any ★ → fail. Otherwise: 19–24 pass, 14–18 revise,
≤ 13 rework.

---

## 5. Common mistakes

1. **Free-text reason fields.** `reason: "I don't like the price"`
   lands in the analytics store with a user's informal language,
   including names and PII in some rows. Fix: enumerate the reasons;
   free-text, if collected at all, goes to a separate review queue
   with its own retention rules.
2. **"Engagement" as an event name.** Unreadable; two engineers will
   fire it in different places. Fix: past-tense, user-centric,
   specific names.
3. **No trigger-chain for upgrade events.** The upgrade-card-show
   count is high, but which trigger caused which show is lost, and
   the conversion rate is a flat average that hides where the moment
   worked vs. didn't. Fix: `trigger_event_id` field.
4. **Window-less funnels.** "Activated" means "ever did step 5" —
   so an activation that happens in week 3 counts the same as one
   in session 1, and the number silently drifts upward over time.
   Fix: name a window; 20 minutes for Harbor's activation.
5. **Collecting IP and user-agent "for debugging."** The analytics
   store becomes a data-protection surface and the DPA review
   becomes expensive. Fix: country-level region at ingest; coarse
   browser family; drop the rest.
6. **Session replay enabled by default.** The privacy cost at
   founding stage is disproportionate to the signal. Fix: off; opt
   in later if there is a specific question only replay can answer.
7. **No escape hatch.** Vendor lock-in becomes a quarter-two
   problem. Fix: event export to a bucket on day one.
8. **Lone-number metrics.** "62%" with no comparison. Fix: week-over-
   week and trailing 8-week.
9. **"Active" undefined.** Half the team thinks it means logged-in;
   half thinks it means opened-a-classification. Fix: ship the
   definition with the query.
10. **Dashboard that scrolls.** The Monday view becomes a report.
    Fix: one page.
11. **Consent card without a same-weight Reject.** Imports the dark
    pattern the `exercise-03` symmetry audit banned into the
    analytics surface. Fix: identical button styling on Accept /
    Reject.
12. **Shipping without a rationale.** Two months later, a new event
    is added without review and PII enters the store silently. Fix:
    one-page rationale; new events pass through the PII sweep.

---

## 6. References

### Official standards, product documentation, and regulatory sources

- **European Union, *General Data Protection Regulation (Regulation
  (EU) 2016/679)*.** Article 6(1)(b) (processing necessary for
  performance of a contract — used for revenue-event processing
  without consent); Article 17 (right to erasure — used for the
  180-day retention and user-request flow in §2.2).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>

- **European Union, *ePrivacy Directive (2002/58/EC, as amended)*.**
  The "cookie" / client-side tracking consent regime used for the
  consent gating of product events in §2.2.
  <https://eur-lex.europa.eu/eli/dir/2002/58/oj>

- **UK Information Commissioner's Office — guidance on cookies and
  similar technologies.** Applies the UK DPA 2018 / UK GDPR version
  of the same consent regime; aligns with the ePrivacy Directive for
  our purposes.
  <https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/cookies-and-similar-technologies/>

- **PostHog — Data Processing Addendum and Standard Contractual
  Clauses.** The DPA + SCCs that clear the §2.3 vendor-choice posture
  for GDPR transfers. <https://posthog.com/legal/dpa>

- **PostHog — Funnels, Cohorts, and SQL insights documentation.**
  The product shapes the §2.4 queries are modelled after.
  <https://posthog.com/docs/product-analytics/funnels> and
  <https://posthog.com/docs/product-analytics/cohorts>

- **Mixpanel / Amplitude — analytics vendor documentation.**
  Alternatives compared in the §2.3 matrix. <https://docs.mixpanel.com/>
  and <https://amplitude.com/docs>

- **ClickHouse and Google BigQuery — warehouse-first option.** The
  warehouse-first option in the §2.3 matrix.
  <https://clickhouse.com/docs> and <https://cloud.google.com/bigquery/docs>

- **Stripe webhooks — subscription lifecycle events.** The source of
  the `subscription_created` / `subscription_cancelled` events wired
  through from `exercise-04 §2.3`.
  <https://docs.stripe.com/billing/subscriptions/webhooks>

- **W3C Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2.** The
  consent-card accessibility rule in §2.2 inherits from
  `1.3.1 Info and Relationships`, `2.4.3 Focus Order`, and
  `1.4.11 Non-text Contrast`. <https://www.w3.org/TR/WCAG21/> and
  <https://www.w3.org/TR/WCAG22/>

- **NIST AI Risk Management Framework (AI RMF 1.0)**, January 2023.
  The `MEASURE` function — particularly `MEASURE 2.9` (traceable,
  explainable outputs) and `MEASURE 4.2` (ongoing monitoring of
  deployed AI systems) — grounds the choice to measure activation
  and retention in a way that is legible to users and to the team.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10.** The analytics store is
  not an ML surface itself, but event payloads that leaked inbox
  content could expose `ML04 Membership Inference` risk; the "no PII
  in events" rule in §2.2 is one of the mitigations tracked in the
  module-level risk register.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS.** Pointer: analytics copy and dashboards that
  overstate model accuracy amplify the human-factor surface ATLAS
  tracks; the "shipped definitions" rule in §2.4 is a mitigation.
  <https://atlas.mitre.org/>

### Local exercise context (practitioner, not official standard)

- "Funnel," "cohort retention," "attribution chain," "escape hatch,"
  and "steering-wheel dashboard" are practitioner analytics
  vocabulary; the exercise treats them as working tools.
- The *Harbor* scenario, the 2k MAU fixture, the Monday-dashboard
  example numbers, the twelve-event schema, and the team
  composition are hypothetical fixtures continuous with
  `mod-110 exercise-01` through `exercise-04`. They are not claims
  about a real company.
- Vendor product behaviour cited in this solution is current to the
  linked product documentation at the time of writing. Verify the
  specific API and query shapes against each vendor's live docs
  before shipping.
