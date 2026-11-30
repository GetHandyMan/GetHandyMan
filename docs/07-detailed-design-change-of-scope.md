# GetHandyMan — Detailed Design: Change of Scope, End to End

**Course milestone:** Detailed design (due class 8) · **Version:** 1.0 — November 2026
**Team:** Idan Lachovitz, Idan Pekler, Shai Aharon · **Supervisor:** Dr. Yair Even-Zohar

This document designs one feature completely: requirement **R7, change of scope** ([Requirements](06-requirements.md#r7--change-of-scope-must--fr-15-fr-16-fr-17)). We chose it because it is the core of the project, the point where a bait-and-switch either succeeds or is stopped. It also crosses every important boundary: identity, permissions, validation of evidence, an external AI dependency, real-time notification, and the learning loop.

---

## 1. The feature

| | |
|---|---|
| **Requirement** | R7: during a job, a pro can report a change only with in-app evidence; the customer must decide before work continues |
| **Normal outcome** | The customer approves, and the job continues with the new agreed price. Or the customer stops, and only the visit fee is due. Either way the decision is stored with the evidence and the AI verdict |
| **Important boundaries** | Who may report and who may decide; authenticity of the evidence (time, place, in-app camera); AI verifier availability; one pending change at a time; locking of prices |
| **Completion evidence** | Acceptance tests AT-1 … AT-9 (§8) pass, covering both permitted and rejected operations |

## 2. Responsibilities and boundaries

| Part | Responsibility | Boundary |
|------|----------------|----------|
| **Mobile app (pro role)** | Capture photo/video with the in-app camera only; attach capture time and GPS; submit the change and the new price | Calls the REST API; never decides the price or the verdict |
| **Mobile app (customer role)** | Show the evidence, the AI verdict, the old and new price; send the decision | Calls the REST API; receives updates via WebSocket |
| **API + Auth** | Authenticate (JWT); route to services; map errors to HTTP codes | Only public entry point |
| **Scope-change service** | Authorize, validate, enforce the state machine and invariants (§4); write the audit events | Owns `scope_change` and `scope_change_event`; changes `job.status` only through the job state machine |
| **Media service** | Store files in object storage; check capture metadata (time window, distance from the job) | Returns a `media_id`; files are not readable outside the job's parties |
| **Evidence verifier (AI)** | Compare the new evidence with the original request photos; return a verdict | External model behind an internal adapter with a strict JSON contract and timeout (§5.3) |
| **Notification gateway** | Push events to the job's parties (WebSocket + mobile push) | Fire-and-forget; the app re-reads state on reconnect |
| **Learning job** | After the job closes, convert each change into its weighted contribution to the pro's overrun (Analysis §6.4) | Reads closed jobs only |

```mermaid
flowchart LR
  subgraph App
    PA[Pro screen]
    CA[Customer screen]
  end
  API[API + Auth]
  SCS[Scope-change service]
  MS[Media service]
  VER[Evidence verifier adapter]
  LLM[(Vision–language model)]
  NG[Notification gateway]
  DB[(PostgreSQL + PostGIS)]
  OBJ[(Object storage)]
  LJ[Learning job]

  PA -->|POST media, POST scope-change| API
  CA -->|GET scope-change, POST decision| API
  API --> SCS
  API --> MS
  MS --> OBJ
  MS --> DB
  SCS --> DB
  SCS -->|async verify| VER
  VER --> LLM
  VER -->|verdict| SCS
  SCS --> NG
  NG -->|WebSocket / push| PA
  NG -->|WebSocket / push| CA
  LJ --> DB
```

## 3. Core interaction

### 3.1 Normal flow

| Step | Interaction | Result |
|------|-------------|--------|
| 1 | Pro captures 1–3 photos or a ≤ 30 s video in the app | `POST /media` stores each file; the media service checks the capture time (during the job) and the location (≤ 150 m from the job) |
| 2 | Pro submits the change: description, `media_ids`, a proposed scenario or a new price | The service checks identity, role, job state and invariants, creates the change as `PENDING`, sets the job to `ScopeChangePending`, and writes event `CREATED` |
| 3 | The service requests verification asynchronously | The API returns `201` immediately; the customer is notified "change requested, verifying…" |
| 4 | The verifier returns a verdict: `SUPPORTED_HIDDEN`, `VISIBLE_ORIGINALLY` or `NOT_SUPPORTED` | Stored on the change; event `VERIFIED`; the customer's screen updates |
| 5 | Customer opens the change and decides `APPROVE` or `STOP` (or `SECOND_OPINION`, which is Could) | `POST …/decision` with an idempotency key; the decision is stored, events `DECIDED` and the job status change are written in one transaction |
| 6 | Both parties are notified | `APPROVE` → job `InProgress` with the new agreed price. `STOP` → job `StoppedVisitFee` |

**Price rule.** If the reported situation matches a scenario that was priced in the signed agreement, the new price **is** that scenario's locked price, and the pro cannot enter another. Only a situation outside the agreement allows a free price, and that case is flagged to the customer as "not in your agreement".

```mermaid
sequenceDiagram
  actor P as Pro
  participant App as App (pro)
  participant API
  participant MS as Media service
  participant SCS as Scope-change service
  participant V as Evidence verifier
  participant NG as Notifications
  actor C as Customer

  P->>App: capture photos (in-app camera)
  App->>API: POST /media (file, taken_at, lat/lng)
  API->>MS: validate metadata + store
  MS-->>API: media_id
  App->>API: POST /jobs/{id}/scope-changes
  API->>SCS: create(job, pro, media_ids, scenario/price)
  SCS->>SCS: authorize + validate + invariants
  SCS-->>API: 201 {status: PENDING, verdict: VERIFYING}
  SCS->>NG: notify customer "change requested"
  NG-->>C: push / WebSocket
  SCS-)V: verify(original media, new media, claim)
  V-->>SCS: {verdict, reasons, confidence}
  SCS->>NG: notify "verdict ready"
  NG-->>C: update screen
  C->>API: POST /scope-changes/{sid}/decision {APPROVE}
  API->>SCS: decide(sid, customer, APPROVE, idempotency key)
  SCS->>SCS: transaction: change DECIDED + job InProgress + event
  SCS-->>API: 200 {decision: APPROVE, new_agreed_price}
  SCS->>NG: notify pro "approved"
  NG-->>P: continue work
```

### 3.2 Important failure path: the verifier is unavailable

The customer must never be blocked by our AI dependency, and must never be shown a false "verified".

1. The verifier adapter times out after 20 s, or the model returns invalid JSON.
2. The adapter retries twice with back-off. If both retries fail, the verdict is set to `UNVERIFIED` and event `VERIFY_FAILED` is written with the error.
3. The customer sees the evidence with the label **"Not verified automatically, please review the photos"** and can still decide.
4. For the overrun model, an `UNVERIFIED` change counts with weight 1, like a visible-originally change (Analysis §6.4). The burden of proof therefore stays on the pro.

**Other failure paths** are listed in Requirements §3 (F1–F3, F6) and are enforced by the invariants below.

### 3.3 State machine of a change

```mermaid
stateDiagram-v2
  [*] --> PENDING : pro submits (valid)
  PENDING --> PENDING : verdict stored / verify failed
  PENDING --> APPROVED : customer approves
  PENDING --> STOPPED : customer stops
  PENDING --> SECOND_OPINION : customer requests (Could)
  SECOND_OPINION --> APPROVED
  SECOND_OPINION --> STOPPED
  PENDING --> WITHDRAWN : pro withdraws before decision
  APPROVED --> [*]
  STOPPED --> [*]
  WITHDRAWN --> [*]
```

The verdict is a separate attribute from the state, so a decision can be taken whatever the verdict is.

## 4. Data model and invariants

```mermaid
classDiagram
  class Job {
    uuid id
    uuid customer_id
    uuid pro_id
    JobStatus status
    uuid realised_scenario_id
    decimal agreed_price
    geography location
    timestamp started_at
  }
  class ScopeChange {
    uuid id
    uuid job_id
    uuid reported_by
    text description
    uuid proposed_scenario_id
    decimal old_price
    decimal new_price
    bool in_agreement
    ChangeState state
    Verdict verdict
    jsonb verdict_reasons
    Decision decision
    timestamp decided_at
  }
  class ScopeChangeEvent {
    bigint seq
    uuid scope_change_id
    string type
    uuid actor_id
    jsonb payload
    timestamp at
  }
  class Media {
    uuid id
    uuid owner_id
    string kind
    string url
    timestamp taken_at
    geography taken_location
    bool captured_in_app
    string sha256
  }
  class QuoteItem {
    uuid scenario_id
    decimal price
  }
  Job "1" --> "0..*" ScopeChange
  ScopeChange "1" --> "1..*" Media : evidence
  ScopeChange "1" --> "1..*" ScopeChangeEvent : audit
  Job "1" --> "1..*" QuoteItem : locked agreement
```

| ID | Invariant | Why it matters | Enforced by |
|----|-----------|----------------|-------------|
| I1 | A job has **at most one** change in state `PENDING` or `SECOND_OPINION` | Avoids conflicting decisions | Partial unique index on `scope_change(job_id) WHERE state IN ('PENDING','SECOND_OPINION')` |
| I2 | Only the job's assigned pro can create a change, and only when the job is `InProgress` | Prevents fake or late changes | Service check → 403 / 409 |
| I3 | Only the job's customer can decide, exactly once | The customer decides, not the pro or the AI | Service check + `decision IS NULL` condition in the update → 403 / 409 |
| I4 | Every evidence item has `captured_in_app = true`, `taken_at` within the job window and `taken_location` ≤ 150 m from the job | Blocks reused or gallery photos | Media service validation → 422 |
| I5 | If `in_agreement = true`, then `new_price` = the locked price of `proposed_scenario_id` | A priced scenario cannot be re-priced on site | Service check → 422 |
| I6 | A job in `ScopeChangePending` cannot move to `Completed` | Work cannot be finished around the customer | Job state machine → 409 |
| I7 | `scope_change_event` is append-only | Basis for disputes and for evaluating the verifier | No UPDATE/DELETE grants for the application role |
| I8 | `sha256` of evidence is unique across the platform | The same photo cannot be reused on another job | Unique index → 422 |

## 5. Interface contracts

### 5.1 Create a change (pro)

| Item | Specification |
|------|---------------|
| Operation | `POST /jobs/{jobId}/scope-changes` |
| Auth | Bearer JWT; role `pro`; must be the job's assigned pro |
| Input | `{ "description": string(10..500), "media_ids": [uuid] (1..3), "proposed_scenario_id": uuid \| null, "new_price": number \| null }` — exactly one of `proposed_scenario_id` or `new_price` |
| Success | `201 { "id", "state": "PENDING", "verdict": "VERIFYING", "old_price", "new_price", "in_agreement" }` |
| Expected failures | `401` unauthenticated · `403` not this job's pro · `404` job not found · `409` job not `InProgress` or a change already pending (I1) · `422` invalid input, evidence fails I4/I8, or the price violates I5 |
| Unexpected failure | `500` with a correlation id; no change row is created (single transaction); error logged with the correlation id |

### 5.2 Decide (customer)

| Item | Specification |
|------|---------------|
| Operation | `POST /jobs/{jobId}/scope-changes/{changeId}/decision` |
| Auth | Bearer JWT; role `customer`; must be the job's customer |
| Headers | `Idempotency-Key: <uuid>`. The same key returns the stored result instead of deciding again |
| Input | `{ "decision": "APPROVE" \| "STOP" \| "SECOND_OPINION" }` |
| Success | `200 { "state", "decision", "job_status", "agreed_price", "amount_due_if_stopped" }` |
| Expected failures | `401` · `403` not this job's customer (F1) · `404` · `409` already decided, or the change is not pending · `422` unknown decision value |

### 5.3 Evidence verifier (internal adapter)

The input is the original request media, the new evidence media, the diagnosis and the claimed scenario. The output is strict JSON validated against a schema:

```json
{
  "verdict": "SUPPORTED_HIDDEN | VISIBLE_ORIGINALLY | NOT_SUPPORTED",
  "shows_claimed_problem": true,
  "visible_in_original": false,
  "reasons": ["corrosion on wall pipe joint not visible in request photos"],
  "confidence": 0.78
}
```

- **Timeout:** 20 s. **Retries:** 2.
- An invalid schema, or a verdict that contradicts the booleans, is treated as a failure, so the verdict becomes `UNVERIFIED` (§3.2).
- **The verdict is advisory.** No decision is ever taken automatically from it.

### 5.4 Events pushed to the apps

The events are `scope_change.created`, `scope_change.verified`, `scope_change.decided` and `job.status_changed`. Each event carries `{job_id, change_id, state, verdict, at}`. On reconnect, the app calls `GET /jobs/{jobId}/scope-changes?state=PENDING` instead of relying on missed events.

## 6. Decision records

### DR-1: The AI verdict is advisory, not automatic
- **Context:** The verifier can be wrong, and a wrong automatic rejection would block legitimate hidden damage (R7, Analysis §6.5).
- **Options:** (a) auto-reject `NOT_SUPPORTED` changes; (b) show the verdict and let the customer decide.
- **Choice and evidence:** (b). We have no measured precision yet (Evidence Review §8). The customer bears the cost and knows the situation on site.
- **Consequences:** a customer may approve a weak claim. *Accepted cost:* the verdict still affects the pro's overrun factor through the weights. *Reconsider* if the M3 evaluation shows a precision of at least 90% for `NOT_SUPPORTED`.

### DR-2: Asynchronous verification with push updates
- **Context:** Model latency can reach 15–20 s (Requirements Q1), and the pro is standing in the customer's home.
- **Options:** (a) verify synchronously inside `POST`; (b) create the change immediately and verify in the background.
- **Choice and evidence:** (b). A 20 s blocking request on mobile networks risks timeouts and duplicate submissions.
- **Consequences:** a short "verifying…" state, extra event handling and the reconnect query (§5.4). *Reconsider* if p95 verifier latency is measured below 3 s.

### DR-3: An append-only event log next to the current-state row
- **Context:** Disputes and the evaluation of the verifier need the full history: who did what and when.
- **Options:** (a) update the change row in place; (b) full event sourcing; (c) current-state row plus an append-only event table.
- **Choice and evidence:** (c). It is simple to query for the UI and gives a complete audit trail (Requirements Q4) without event-sourcing complexity.
- **Consequences:** every state change writes two rows in one transaction. *Reconsider* if the event volume affects performance, which is unlikely at pilot scale.

### DR-4: In-app capture with metadata checks, instead of gallery uploads
- **Context:** Reused or old photos would defeat the protocol (Analysis risk R3).
- **Options:** (a) allow gallery uploads; (b) in-app camera only, with time, location and hash checks.
- **Choice and evidence:** (b). It closes the most obvious attack at low cost.
- **Consequences:** a pro with poor GPS indoors could be rejected. *Mitigation:* a 150 m radius, and the last known GPS fix within 10 minutes is accepted. Rejected attempts are logged so the threshold can be tuned in the pilot.

## 7. Connection to the learning loop

When a job closes, every change contributes `w_c · Δ_c` to the pro's weighted final price F′ (Analysis §6.4):

| Verdict + outcome | Weight w_c |
|-------------------|------------|
| `SUPPORTED_HIDDEN` and approved | α (e.g. 0.2) |
| `VISIBLE_ORIGINALLY`, `NOT_SUPPORTED` or `UNVERIFIED` | 1 |
| Stopped (visit fee only) | Δ = 0; the stop is recorded for the pro's statistics |

## 8. Evaluation connection: acceptance tests

| Test | Covers | Steps | Pass when |
|------|--------|-------|-----------|
| AT-1 | Normal flow (R7) | Seed a job `InProgress`; pro uploads valid evidence and creates a change; verifier stub returns `SUPPORTED_HIDDEN`; customer approves | Job `InProgress`, new agreed price stored, events `CREATED`, `VERIFIED`, `DECIDED` exist |
| AT-2 | Stop | Same as AT-1, but the customer stops | Job `StoppedVisitFee`; amount due = visit fee |
| AT-3 | F1 | Another customer calls decision | `403`; change still `PENDING` |
| AT-4 | I1 | Pro creates a second change while one is pending | `409`; only one pending row |
| AT-5 | I4 / F2 | Evidence with `taken_at` before the job, or 2 km away | `422`; no change created |
| AT-6 | I5 | `in_agreement` change with a price different from the locked scenario | `422` |
| AT-7 | I6 / F3 | Pro completes the job while a change is pending | `409`; status unchanged |
| AT-8 | §3.2 / F5 | Verifier stub times out | Verdict `UNVERIFIED`; customer can decide; event `VERIFY_FAILED` |
| AT-9 | F6 | Customer sends the same decision twice with the same idempotency key | One decision stored; identical responses |

**Beyond pass/fail:** in M3 we also measure the verifier's precision and recall for `VISIBLE_ORIGINALLY` on staged examples (Analysis §11). The verifier stub used in AT-1 and AT-8 makes these tests deterministic and independent of the model.

## 9. Next implementation tasks

| Task | Completion check | Owner (proposed) |
|------|------------------|------------------|
| DB migration: `scope_change`, `scope_change_event`, indexes for I1 and I8 | Migration runs; I1 index rejects a second pending row in a test | Shai Aharon |
| `POST /media` with metadata validation (I4) | AT-5 passes | Idan Pekler |
| Scope-change service: create + decide + state machine | AT-1 … AT-4, AT-6, AT-7, AT-9 pass | Shai Aharon |
| Verifier adapter with schema validation, timeout and stub | AT-8 passes; real model returns schema-valid JSON on 10 staged cases | Idan Lachovitz |
| App screens 4 (customer approval) and pro report flow, from the prototype | Manual walkthrough of AT-1 on a phone | Idan Pekler |
