# GetHandyMan — Requirements (Testable MVP Scope)

**Course milestone:** Requirements (due class 6) · **Version:** 1.0 — November 2026
**Team:** Idan Lachovitz, Idan Pekler, Shai Aharon · **Supervisor:** Dr. Yair Even-Zohar

This document fixes the scope of the first version (MVP) as requirements with stable IDs and observable acceptance criteria. Each requirement traces to the full list in the [Project Analysis](04-project-analysis.md#3-functional-requirements) (FR-n).

---

## 1. Scope, users and exclusions

**Core journey (MVP):**
1. A customer photographs a fault.
2. The customer gets a diagnosis and a scenario tree.
3. Up to 5 nearby pros send contingent quotes.
4. The customer chooses the quote ranked by expected final price and signs.
5. On site, any change of scope is documented and decided in the app.
6. The job is closed, paid (simulated) and rated, and the pro's reliability is updated.

| Stakeholder | Question to ask (interviews in M1) | What we need to learn |
|-------------|-------------------|-----------------------|
| Customer | How did you find your last pro, and did the price change on site? | Pain points, what a "fair" price display must show |
| Professional | How do you quote today when you cannot see inside the wall? | Whether pricing every scenario is acceptable, and how long it may take |
| Admin (team) | Who maintains the taxonomy and price table? | Admin needs for the demo (seed data only) |
| Course team | Where will the demo run? | Deployment constraints: one cloud instance, a phone emulator or real phones |

**Explicit exclusions:**
- Real payments: the MVP uses simulated payments.
- Pro subscriptions and B2B accounts.
- Admin dashboard UI: seed data is loaded by script.
- Live-location tracking.
- Second opinion: Could.
- Voice notes: Should; text input is always available.
- Trades beyond plumbing, electrical, AC and handyman.

## 2. Prioritised requirements

**Priority levels:**
- **Must:** essential to the agreed first version.
- **Should:** valuable after the core works.
- **Could:** optional if capacity remains.
- **Later:** explicitly deferred.

**Default seed data.** Unless stated otherwise, the seed data contains fault type `sink_leak_under_basin` with scenarios S1 *seal* (p = 0.6, ₪150–250), S2 *siphon* (p = 0.3, ₪250–450) and S3 *pipe in wall* (p = 0.1, ₪800–2,000).

### R1 — Create a service request (Must · FR-1)
A customer can create a request with 1–5 photos and a text description.
- **Given** a logged-in customer with location permission, **when** they submit 3 photos and the text "leak under the sink", **then** a request is stored with status `Diagnosing`, 3 media items and the customer's location.
- **Also check:**
  - 0 photos or more than 5 photos → validation error, nothing stored.
  - Empty text with photos → accepted.

### R2 — Structured AI diagnosis (Must · FR-3, FR-4, FR-7)
The system returns `category`, `fault_type`, from the closed taxonomy, and `confidence`. If confidence is below 0.6, it asks one follow-up question.
- **Given** a request whose photos show a leaking trap, **when** diagnosis completes, **then** the response passes the JSON schema, `fault_type` ∈ taxonomy, and the schema has **no price field**.
- **Given** confidence 0.45, **then** the customer sees exactly one follow-up question, and after answering it the request is diagnosed again, once.
- **Also check:** the model returns a fault type outside the taxonomy → treated as low confidence, follow-up shown.

### R3 — Scenario tree with market ranges (Must · FR-5, FR-6)
For the diagnosed fault type, the pricing engine returns the scenarios with probabilities that sum to 1, and a P10–P90 market range per scenario.
- **Given** the default seed data, **when** the tree is built, **then** the customer sees 3 scenarios with those values and an expected market price of ₪365.
- **Also check:** the fault type has no seed data → the request is marked "manual quote" and no range is shown.

### R4 — Contingent quote (Must · FR-8, FR-9)
The request is offered to up to 5 verified pros of the matching trade within the radius. A pro must price **every** scenario and a visit fee.
- **Given** a request with 3 scenarios, **when** a pro submits prices for all 3 and a visit fee, **then** the quote is stored and the customer is notified.
- **Also check:**
  - A missing scenario price → rejected, nothing stored.
  - A pro of a different trade, or outside the radius → cannot see the request.

### R5 — Ranking by expected final price (Must · FR-11)
Quotes are sorted ascending by Σ p(s)·price(s) × θ, where θ is the pro's overrun factor.
- **Given** Yossi (prices 200/350/1,200, θ = 1.05) and Danny (prices 150/280/900, θ = 1.80), **when** the customer opens the quotes, **then** Yossi is ranked first (₪362 vs ₪475) and both expected values are shown.
- **Also check:** a pro with no history gets the prior θ. Ties are broken by distance.

### R6 — Select and sign (Must · FR-13)
The customer selects a quote and both sides confirm. The agreed price of every scenario is then locked.
- **Given** a ranked list, **when** the customer selects a quote and the pro confirms, **then** a job with status `Accepted` exists and the scenario prices can no longer be edited.
- **Also check:** a second selection on the same request → rejected, because the request is already accepted.

### R7 — Change of scope (Must · FR-15, FR-16, FR-17)
During a job, a pro can report a change only with evidence captured in the app. The customer must approve, stop (visit fee only), or (Could) request a second opinion. The pro cannot complete the job while a change is pending.
- **Given** a job `InProgress`, **when** the pro submits in-app photo evidence and a new price, **then** the job becomes `ScopeChangePending`, the AI verdict is attached when ready, and the customer is notified.
- **When** the customer approves, **then** the job returns to `InProgress` with the new agreed price.
- **When** the customer stops, **then** the job becomes `StoppedVisitFee`.

### R8 — Close, rate and learn (Must · FR-19, FR-20)
After completion, a simulated payment is recorded, both sides rate, and θ and the scenario counts are updated.
- **Given** a completed job where S2 happened at ₪350, **when** it is paid, **then** n(S2) increases by 1 and the pro's θ is recomputed. The values are checked against a unit test using the formulas in Project Analysis §6.4.

### Should and later

| ID | Requirement | Priority |
|----|-------------|----------|
| R9 | Real-time in-range / out-of-range indicator while the pro is pricing (FR-10) | Should |
| R10 | Toggle "expected" vs. "quoted" price, with a fairness meter (FR-12) | Should |
| R11 | Hebrew voice note transcribed to text (FR-2) | Should |
| R12 | Second opinion from another pro (FR-18) | Could |
| R13 | Live tracking of the pro's location (FR-14) | Later |
| R14 | Admin dashboard (FR-21) | Later |

## 3. Authorization and failure cases

| ID | Case | Expected behaviour | Evidence |
|----|------|--------------------|----------|
| F1 | A user who is not the job's customer tries to approve a change | HTTP 403; change stays `Pending` | API test; DB row unchanged |
| F2 | Pro submits evidence from the gallery, or the photo location is more than 150 m from the job | Rejected with a clear message; no change created | API test with a stale timestamp or far location |
| F3 | Pro tries to complete a job while a change is `Pending` | HTTP 409; status unchanged | API test |
| F4 | AI service unavailable during diagnosis | Request kept as `Diagnosing`; the customer sees "we'll notify you"; retried up to 3 times; no false success | Fault-injection test |
| F5 | AI verifier unavailable during a change of scope | Change still shown to the customer, marked "not yet verified"; the customer can decide | Fault-injection test |
| F6 | Customer double-taps "approve" | Exactly one decision stored (idempotency key) | API test sending the same key twice |
| F7 | Pro edits a scenario price after signing | Rejected; the price is locked | API test |

## 4. Quality requirements and constraints

| ID | Requirement | Measurement |
|----|-------------|-------------|
| Q1 | 95% of diagnoses finish within 15 s | 50 requests × 3 photos on the demo instance, one at a time; record environment and model version |
| Q2 | Ranking of 5 quotes is returned within 1 s at p95 | 200 ranking calls with 5 concurrent clients on the demo instance |
| Q3 | Diagnosis top-3 accuracy ≥ 70% on the FE1 set (50 labelled cases) | Evaluation script `research/fe1/eval.py`; report top-1, top-3 and JSON validity |
| Q4 | 100% of changes of scope have stored evidence, timestamps, AI verdict (or "not verified") and decision | DB audit query after the pilot returns 0 incomplete rows |

**Constraints:**
- **C1:** runs on one cloud instance plus managed PostgreSQL/PostGIS.
- **C2:** Hebrew RTL user interface.
- **C3:** AI API cost of no more than about ₪200 for the whole development and pilot. This must be verified with FE1 usage numbers.

## 5. Traceable backlog (MVP)

| ID | Requirement | Acceptance check | Priority | Trace |
|----|-------------|------------------|----------|-------|
| R1 | Create request (1–5 photos + text) | Request stored with 3 media; 0 or 6 photos rejected | Must | FR-1 |
| R2 | Structured diagnosis + follow-up | Schema-valid JSON, taxonomy code, no price field; one follow-up when confidence < 0.6 | Must | FR-3, 4, 7 |
| R3 | Scenario tree + ranges | Seed example shows 3 scenarios and ₪365 | Must | FR-5, 6 |
| R4 | Contingent quote | Quote with all scenarios stored; a missing scenario is rejected | Must | FR-8, 9 |
| R5 | Ranking by expected final price | Yossi above Danny (₪362 vs ₪475) | Must | FR-11 |
| R6 | Select and sign | Job `Accepted`; prices locked (F7) | Must | FR-13 |
| R7 | Change of scope | State moves and decisions as specified; F1–F3, F5, F6 pass | Must | FR-15–17 |
| R8 | Close, rate, learn | n(s) and θ updated as in the unit test | Must | FR-19, 20 |

**Largest missing detail.** The search radius and what happens when fewer than 5 pros are nearby. Until the pilot area is known, we will assume 5 km, widened once to 10 km.
