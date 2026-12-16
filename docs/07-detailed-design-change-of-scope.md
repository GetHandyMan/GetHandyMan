# GetHandyMan — Detailed Design: Price Change During a Job, End to End

**Course milestone:** Detailed design (due class 8) · **Version:** 1.1 — 30 Nov 2026
**Team:** Idan Lachovitz, Idan Pekler, Shai Aharon · **Supervisor:** Dr. Yair Even-Zohar

This document designs one feature completely: requirement **R7, price change during the job** ([Requirements](06-requirements.md#r7--price-change-during-the-job-must--fr-15-fr-17--q15)), within the version-1 scope set by the [Team Decisions](08-team-decisions.md).

We chose this feature because it is the core of the project, the moment where a bait-and-switch either succeeds or is stopped. It crosses every important boundary: identity, permissions, locked prices, the customer's decision, real-time notification, and the learning loop that feeds the ranking.

---

## 1. The feature

| | |
|---|---|
| **Requirement** | R7: on site, the provider can change the price only through a change request; the customer must approve before work continues (Q15) |
| **Normal outcome** | The customer approves, and the job continues at the new agreed price. Or the customer stops, and only the visit fee is due. Either way the request, the reason and the decision are stored |
| **Important boundaries** | Who may request and who may decide; prices locked in the agreement; one pending change at a time; the job cannot be finished around the customer; concurrent or repeated taps |
| **Out of scope (v1)** | Photo evidence and AI verification of the change. These are deferred to version 2 (Q32), and the design leaves room for them (§6, DR-2) |
| **Completion evidence** | Acceptance tests AT-1 … AT-9 (§8) pass, covering both permitted and rejected operations |

**Two kinds of change:**

| Kind | Example (job agreed at S1, ₪250) | New price |
|------|----------------------------------|-----------|
| **In agreement:** another scenario from the signed agreement | The wall turns out to be concrete, which is S2 | Fixed: the locked S2 price, ₪380. The provider cannot type another number |
| **Outside agreement:** a situation the agreement did not list | An electrical cable runs exactly where the mount must go, so the mount must be moved and the wall patched | Entered by the provider, with a written reason of at least 30 characters; flagged to the customer as "not in your agreement" |

## 2. Responsibilities and boundaries

Version 1 is **one application with internal modules** (Q27). The modules talk through function calls inside the server, not over the network.

| Part | Responsibility | Boundary |
|------|----------------|----------|
| **Client, provider view** (web + app, Q5) | Show the agreement; let the provider pick a scenario or describe an outside situation and enter a price | Calls the REST API; cannot change locked prices |
| **Client, customer view** | Show old vs. new price, the reason, whether it is in the agreement, and the market range; send the decision | Calls the REST API; receives updates over a persistent connection |
| **Auth module** | Google login through a standard auth library inside our server (Q19, Q29); session/JWT with a fixed role (Q20) | Every API call is authenticated before any module runs |
| **Jobs module** | Owns the job state machine (§3.3) | The only module that changes `job.status` |
| **Price-change module** | Authorize, validate and enforce the invariants (§4); write audit events; ask the jobs module for status changes | Owns `price_change` and `price_change_event` |
| **Pricing module** | Return the locked scenario prices and the market range for a scenario | Read-only for this feature |
| **Realtime module** | Push events to the job's parties over WebSocket (Q30), plus push/SMS where available (Q24, Should) | Delivery is best effort; clients re-read state on reconnect |
| **Learning job** | After the job closes, turn each change into its weighted contribution to the provider's overrun factor θ (§7) | Reads closed jobs only |

```mermaid
flowchart LR
  subgraph Client["Client — web + app"]
    PV[Provider view]
    CV[Customer view]
  end
  subgraph Server["Server — one application, internal modules"]
    AUTH[Auth module<br/>Google login]
    JOBS[Jobs module<br/>state machine]
    PCH[Price-change module]
    PRICE[Pricing module]
    RT[Realtime module<br/>WebSocket]
    LJ[Learning job]
  end
  DB[(PostgreSQL)]

  PV -->|REST| AUTH
  CV -->|REST| AUTH
  AUTH --> PCH
  PCH --> PRICE
  PCH --> JOBS
  PCH --> RT
  JOBS --> DB
  PCH --> DB
  PRICE --> DB
  LJ --> DB
  RT -->|events| PV
  RT -->|events| CV
```

## 3. Core interaction

### 3.1 Normal flow

| Step | Interaction | Result |
|------|-------------|--------|
| 1 | Provider opens the job and taps "price change" | The client shows the agreement's scenarios with their locked prices, plus "something not in the agreement" |
| 2a | Provider selects scenario S2 | The new price is set to S2's locked price; the provider cannot edit it |
| 2b | *Or:* provider describes an outside situation and enters a price | A reason of at least 30 characters and a positive price are required |
| 3 | Provider submits | The module checks identity, role, assignment, job state and invariants. It creates the change as `PENDING`, the job becomes `ChangePending`, and event `CREATED` is written, **all in one transaction** |
| 4 | Customer is notified | The customer sees the old and new price, the reason, an "in agreement" or "not in your agreement" label, and the market range for the new situation |
| 5 | Customer decides `APPROVE` or `STOP` | `POST …/decision` with an idempotency key; decision, event `DECIDED` and the job status change are written in one transaction |
| 6 | Both parties are notified | `APPROVE` → job `InProgress` at the new agreed price. `STOP` → job `StoppedVisitFee` |

```mermaid
sequenceDiagram
  actor P as Provider
  participant API as Server (API + Auth)
  participant PCH as Price-change module
  participant PR as Pricing module
  participant J as Jobs module
  participant RT as Realtime module
  actor C as Customer

  P->>API: POST /jobs/{id}/price-changes {scenario S2}
  API->>PCH: create(job, provider, S2)
  PCH->>PR: locked price of S2 in this agreement
  PR-->>PCH: ₪380
  PCH->>PCH: authorize + validate + invariants
  PCH->>J: InProgress → ChangePending
  PCH-->>API: 201 {state: PENDING, new_price: 380, in_agreement: true}
  PCH->>RT: price_change.created
  RT-->>C: "Price change requested: ₪250 → ₪380 (in your agreement)"
  C->>API: POST /price-changes/{cid}/decision {APPROVE} + Idempotency-Key
  API->>PCH: decide(cid, customer, APPROVE)
  PCH->>J: ChangePending → InProgress (agreed price 380)
  PCH-->>API: 200 {decision: APPROVE, agreed_price: 380}
  PCH->>RT: price_change.decided
  RT-->>P: "Approved — continue at ₪380"
```

### 3.2 Important failure path: the customer does not respond

The provider is waiting in the customer's home, so the job must not hang silently, and nothing may be approved on the customer's behalf.

1. 10 minutes after `CREATED`, the realtime module re-notifies the customer, and also by SMS where available (Q24).
2. The provider can **withdraw** the change at any time before a decision. The change becomes `WITHDRAWN` and the job returns to `InProgress` at the old price.
3. After 60 minutes with no decision, the change becomes `EXPIRED`, the job becomes `StoppedVisitFee` and the case is flagged for manual handling by the admin. The rule matches Q16: late cases are handled manually.
4. **The system never approves on the customer's behalf.**

**Other failure paths** are listed in Requirements §3 (F1–F3, F5, F6) and are enforced by the invariants in §4.

### 3.3 State machines

**Job, the part this feature touches:**

```mermaid
stateDiagram-v2
  Confirmed --> InProgress : provider starts
  InProgress --> ChangePending : provider requests change
  ChangePending --> InProgress : approved / withdrawn
  ChangePending --> StoppedVisitFee : stopped / expired
  InProgress --> AwaitingConfirmation : provider marks done
  AwaitingConfirmation --> Completed : customer confirms
```

**Price change:**

```mermaid
stateDiagram-v2
  [*] --> PENDING : provider submits (valid)
  PENDING --> APPROVED : customer approves
  PENDING --> STOPPED : customer stops
  PENDING --> WITHDRAWN : provider withdraws
  PENDING --> EXPIRED : no decision in 60 min
  APPROVED --> [*]
  STOPPED --> [*]
  WITHDRAWN --> [*]
  EXPIRED --> [*]
```

## 4. Data model and invariants

The database is relational (Q28).

```mermaid
classDiagram
  class Job {
    uuid id
    uuid customer_id
    uuid provider_id
    JobStatus status
    uuid agreed_scenario_id
    decimal agreed_price
    decimal visit_fee
    timestamp started_at
  }
  class AgreementItem {
    uuid job_id
    uuid scenario_id
    decimal locked_price
  }
  class PriceChange {
    uuid id
    uuid job_id
    uuid requested_by
    bool in_agreement
    uuid scenario_id
    text reason
    decimal old_price
    decimal new_price
    ChangeState state
    Decision decision
    timestamp created_at
    timestamp decided_at
  }
  class PriceChangeEvent {
    bigint seq
    uuid price_change_id
    string type
    uuid actor_id
    jsonb payload
    timestamp at
  }
  Job "1" --> "1..*" AgreementItem : locked at confirmation
  Job "1" --> "0..*" PriceChange
  PriceChange "1" --> "1..*" PriceChangeEvent : audit
```

| ID | Invariant | Why it matters | Enforced by |
|----|-----------|----------------|-------------|
| I1 | A job has **at most one** change in state `PENDING` | Avoids conflicting decisions | Partial unique index on `price_change(job_id) WHERE state = 'PENDING'` |
| I2 | Only the job's assigned provider can request a change, and only when the job is `InProgress` | Prevents fake or late changes | Module check → 403 / 409 |
| I3 | Only the job's customer can decide, exactly once | The customer decides, not the provider | Module check + `WHERE decision IS NULL` in the update → 403 / 409 |
| I4 | If `in_agreement`, then `new_price` = the `locked_price` of that scenario in `AgreementItem` | A priced scenario cannot be re-priced on site | Module check → 422 |
| I5 | If not `in_agreement`, then `reason` has at least 30 characters and `new_price` > 0 | The customer must be able to judge the request | Validation → 422 |
| I6 | A job in `ChangePending` cannot move to `AwaitingConfirmation` | Work cannot be finished around the customer | Jobs module → 409 |
| I7 | `AgreementItem` rows are never updated after confirmation | The agreement is the reference for every change | No UPDATE grant for the application role |
| I8 | `price_change_event` is append-only | Basis for disputes and for the learning loop | No UPDATE/DELETE grants for the application role |

## 5. Interface contracts

### 5.1 Request a change (provider)

| Item | Specification |
|------|---------------|
| Operation | `POST /jobs/{jobId}/price-changes` |
| Auth | Logged in; role `provider`; must be the job's assigned provider |
| Input | Either `{ "scenario_id": uuid }` for a change in the agreement, or `{ "reason": string(30..500), "new_price": number }` for a change outside it. Exactly one form is accepted |
| Success | `201 { "id", "state": "PENDING", "in_agreement", "old_price", "new_price", "market_range": [p10, p90] \| null }` |
| Expected failures | `401` not logged in · `403` not this job's provider, or account blocked · `404` job not found · `409` job not `InProgress`, or a change already pending (I1) · `422` both forms or neither, price violates I4/I5, or reason too short |
| Unexpected failure | `500` with a correlation id; the single transaction is rolled back, so no partial change exists |

### 5.2 Decide (customer)

| Item | Specification |
|------|---------------|
| Operation | `POST /jobs/{jobId}/price-changes/{changeId}/decision` |
| Auth | Logged in; role `customer`; must be the job's customer |
| Headers | `Idempotency-Key: <uuid>`. The same key returns the stored result instead of deciding again |
| Input | `{ "decision": "APPROVE" \| "STOP" }` |
| Success | `200 { "state", "decision", "job_status", "agreed_price", "amount_due_if_stopped" }` |
| Expected failures | `401` · `403` not this job's customer (F1) · `404` · `409` already decided, withdrawn or expired · `422` unknown decision value |

### 5.3 Withdraw (provider)

`POST /jobs/{jobId}/price-changes/{changeId}/withdraw` → `200`. Returns `409` if the change is no longer `PENDING`.

### 5.4 Real-time events

The events are `price_change.created`, `price_change.decided`, `price_change.withdrawn`, `price_change.expired` and `job.status_changed`. Each event carries `{job_id, change_id, state, old_price, new_price, at}`. On reconnect, the client calls `GET /jobs/{jobId}/price-changes?state=PENDING` instead of relying on missed events.

## 6. Decision records

### DR-1: The customer always decides; the system never auto-approves
- **Context:** Q15 requires the customer's approval before work continues, and the provider is physically present, so there is pressure to proceed.
- **Options:** (a) auto-approve changes that are in the agreement; (b) always require the customer's decision.
- **Choice and evidence:** (b). Q15 is explicit, and the bait-and-switch literature (Evidence Review E1–E3) shows that pressure at this moment is where overcharging happens.
- **Consequences:** a short wait on site even for pre-agreed scenarios. *Mitigation:* re-notification after 10 minutes and the expiry rule (§3.2). *Reconsider* if the pilot shows that waiting causes many expired changes.

### DR-2: Written reason in version 1; photo evidence in version 2
- **Context:** The team decided on no photos in version 1 (Q32), but a change outside the agreement still needs a justification.
- **Options:** (a) price only, with no justification; (b) a structured reason: either a scenario choice or a written explanation of at least 30 characters; (c) photos now, against Q32.
- **Choice and evidence:** (b). It follows Q32 and still gives the customer and the learning loop a reason to weigh.
- **Consequences:** a written reason is weaker evidence than a photo. The data model keeps `price_change` separate, so a `media` table and an AI verifier can be added in version 2 without changing these contracts. *Reconsider* in the version-2 planning.

### DR-3: Current-state row plus an append-only event table
- **Context:** Disputes, manual handling of expired cases, and the learning loop all need the full history.
- **Options:** (a) update the row in place; (b) full event sourcing; (c) current-state row plus an append-only event table.
- **Choice and evidence:** (c). It is simple to query for the UI and gives the audit trail required by Requirements Q4.
- **Consequences:** every state change writes two rows in one transaction. *Reconsider* only if performance suffers, which is unlikely at the scale of Q34.

### DR-4: Changes in the agreement count less against the provider than changes outside it
- **Context:** The overrun factor θ should punish lowballing, not honest disclosure.
- **Options:** (a) count every price increase fully; (b) weight changes by whether the risk was disclosed and priced in advance.
- **Choice and evidence:** (b). A scenario that was listed and priced before the customer chose is the honest behaviour the mechanism wants to encourage. This matches the α-weighting in Project Analysis §6.4.
- **Consequences:** a provider could try to list many expensive scenarios. *Mitigation:* the expected quote, Σ p·price, already rises when expensive scenarios are priced high. *Reconsider* if the simulator shows this is exploitable.

## 7. Connection to the learning loop

When a job closes, every approved change contributes `w · Δ` to the provider's weighted final price F′ (Project Analysis §6.4):

| Change | Weight w |
|--------|----------|
| In agreement and approved | α (e.g. 0.2): the risk was disclosed and priced in advance |
| Outside agreement and approved | 1 |
| Stopped or expired | Δ = 0; recorded in the provider's statistics (share of stopped jobs) |
| Withdrawn | Ignored |

### 7.1 The base price of the overrun

§7 says what each change adds to F′, but not what F′ is compared with. Project Analysis §6.4 defines Q as the agreed price of the scenario that **actually happened**. With the in-agreement changes of version 1, that reading counts the increase twice: the new scenario price is already inside Q, and α·Δ is added on top.

**Rule.** Q is the agreed price **when the job was confirmed**, before any change: the `old_price` of the job's first approved change, or `agreed_price` if there is none. Then F′ = Q + Σ w·Δ and y = ln(F′ / Q).

**Check.** Job confirmed at S1 (₪250), S2 (₪380) approved, α = 0.2: F′ = 250 + 0.2 × 130 = ₪276, y = ln(276 / 250) ≈ 0.099.

### 7.2 Known limitation: claiming a scenario that did not happen

Version 1 has no photo evidence (Q32), so an in-agreement change rests on the provider's word and the customer's approval. The weight α assumes the claim is true.

Illustration with the parameters of Analysis §6.4 (μ = ln 1.10, τ = 0.15, σ = 0.25, α = 0.2). A provider prices S1/S2/S3 at ₪250/380/700, with a history of 20 jobs confirmed at S1:

| Share of jobs where S2 is claimed | θ | Expected final price shown | Customer pays when S2 is claimed |
|---|---|---|---|
| 0% | 1.01 | ₪338 | (never claimed) |
| 30% (equal to p(S2)) | 1.04 | ₪347 | ₪380 |
| 100% | 1.11 | ₪369 | ₪380 |

Claiming S2 every time raises the price paid from ₪250 to ₪380 (+52%), but the ranking score is only about 6% worse than with the expected 30%. The claims also feed the scenario counts (Analysis §6.6), so they push p(S2) up for everyone.

**Proposed mitigation (for team decision):**
- Store, per provider, how often a job moves to a more expensive scenario, next to the rate expected from p(s).
- Flag the provider for admin review when the gap is unlikely by chance. Example: with an expected rate of 40%, 13 or more of 20 jobs has a probability of about 2% under a one-sided binomial test.
- The flag does not change the ranking by itself.
- Test in the simulator a strategic provider who quotes S1 low and always claims S2, for several values of α, before fixing α.

## 8. Evaluation connection: acceptance tests

| Test | Covers | Steps | Pass when |
|------|--------|-------|-----------|
| AT-1 | Normal flow, in agreement | Seed a job `InProgress` at S1; provider requests S2; customer approves | Job `InProgress`, agreed price ₪380; events `CREATED` and `DECIDED` exist |
| AT-2 | Outside agreement + stop | Provider requests a change outside the agreement with a 40-character reason and ₪600; customer stops | Job `StoppedVisitFee`; amount due = visit fee |
| AT-3 | F1 | Another customer calls decision | `403`; change still `PENDING` |
| AT-4 | I1 | Provider requests a second change while one is pending | `409`; only one pending row |
| AT-5 | I4 / F5 | Provider sends S2 with a price other than ₪380 | `422` |
| AT-6 | I5 / F2 | Change outside the agreement with a 10-character reason | `422`; nothing stored |
| AT-7 | I6 / F3 | Provider marks "awaiting confirmation" while a change is pending | `409`; status unchanged |
| AT-8 | §3.2 | No decision for 60 min (clock moved in the test) | Change `EXPIRED`, job `StoppedVisitFee`, flagged for admin |
| AT-9 | F6 | Customer sends the same decision twice with the same idempotency key | One decision stored; identical responses |

Each test runs against the real database in the local environment (C1), so another student can repeat it from the README.

## 9. Next implementation tasks

| Task | Completion check | Owner (proposed) |
|------|------------------|------------------|
| DB migration: `agreement_item`, `price_change`, `price_change_event`, the I1 index and the I7/I8 grants | Migration runs; the I1 index rejects a second pending row in a test | Shai Aharon |
| Price-change module: request, decide, withdraw, expiry job | AT-1 … AT-9 pass | Shai Aharon |
| Jobs module transitions and the I6 check | AT-7 passes | Idan Lachovitz |
| Realtime events + reconnect query | Manual: customer sees the change within 2 s; reconnect shows a pending change | Idan Lachovitz |
| Provider and customer screens for the change (web + app), based on prototype screen 4 | Manual walkthrough of AT-1 and AT-2 | Idan Pekler |
