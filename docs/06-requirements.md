# GetHandyMan — Requirements (Testable MVP Scope)

**Course milestone:** Requirements (due class 6) · **Version:** 1.1 — 30 Nov 2026
**Team:** Idan Lachovitz, Idan Pekler, Shai Aharon · **Supervisor:** Dr. Yair Even-Zohar

This document fixes the scope of version 1 (MVP) as requirements with stable IDs and observable acceptance criteria. The scope follows the [Team Decisions](08-team-decisions.md) (Qn), and each requirement traces to the full list in the [Project Analysis](04-project-analysis.md#3-functional-requirements) (FR-n).

---

## 1. Scope, users and exclusions

**Users:**
- Private customers in households (Q1).
- General handyman providers: assembly, hanging and small repairs (Q3).
- One admin role.

**Area and language:** one city (Q4), Hebrew only (Q6).

**Core journey:**
1. The customer describes the job in text and gets an AI diagnosis and an estimated price range.
2. Available providers nearby send contingent quotes.
3. The customer sorts the quotes (default: expected final price) and chooses one.
4. The provider confirms, and the order is confirmed.
5. On site, any price change is approved by the customer in the app before work continues.
6. The provider marks the job done and the customer confirms. Payment is simulated, the customer rates the provider, and the provider's reliability is updated.

| Stakeholder | Question to ask (interviews in M1) | What we need to learn |
|-------------|------------------------------------|-----------------------|
| Customer | How did you find your last handyman, and did the price change on site? | What a "fair price" display must show |
| Provider | How do you quote today without seeing the wall or the furniture? | Whether pricing every scenario is acceptable, and how long it may take |
| Admin (team) | What must be checked before approving a provider? | The approval checklist and when to block an account |
| Course team | How will the demo be run and checked? | Setup steps another student can follow (Q33) |

**Explicit exclusions from version 1:**
- Photos and photo verification (Q32): planned for version 2.
- Plumbing, electrical and AC work (Q3).
- Real payments (Q14).
- Subscriptions and B2B accounts.
- Voice notes.
- Second opinion.
- Live map tracking.
- Accounts that are both customer and provider (Q20).

## 2. Prioritised requirements

**Priority levels:**
- **Must:** essential to the agreed first version.
- **Should:** valuable after the core works.
- **Later:** explicitly deferred.

**Default seed data.** Unless stated otherwise, fault type `tv_wall_mount` ("mount a TV up to 65″ on a wall") has three scenarios:

| Scenario | Probability | Market range |
|----------|-------------|--------------|
| S1 drywall or plaster on block, standard mount | 0.6 | ₪200–300 |
| S2 concrete wall | 0.3 | ₪300–450 |
| S3 drywall without a stud, needs a backing plate | 0.1 | ₪500–900 |

### R1 — Create a service request (Must · FR-1 · Q7, Q32)
A customer creates a request with a category, a text description, the job address and a requested time window. Version 1 has no photo upload.
- **Given** a logged-in customer, **when** they submit "mount a 55″ TV on the living-room wall", an address and a window, **then** a request is stored with status `Diagnosing`.
- **Also check:**
  - A description shorter than 10 characters, or a missing address → validation error, nothing stored.
  - The request form has no photo field.

### R2 — Structured AI diagnosis from text (Must · FR-3, FR-4, FR-7)
The system returns `category`, `fault_type` (from the closed handyman taxonomy) and `confidence`. If confidence is below 0.6, it asks one follow-up question.
- **Given** the TV request above, **when** diagnosis completes, **then** the response passes the JSON schema, `fault_type` = `tv_wall_mount`, and the schema has **no price field**.
- **Given** confidence 0.45, **then** the customer sees exactly one follow-up question (e.g. "What is the wall made of, if you know?"), and the request is diagnosed again once.
- **Also check:** a fault type outside the taxonomy → treated as low confidence.

### R3 — Scenario tree and estimated range (Must · FR-5, FR-6 · Q13)
For the diagnosed fault type, the pricing engine returns scenarios whose probabilities sum to 1, a P10–P90 range per scenario, and an estimated expected price.
- **Given** the default seed data, **then** the customer sees 3 scenarios and an estimated expected price of about **₪333**, labelled "estimate; final price confirmed later".
- **Also check:** a fault type with no seed data → no range is shown and the request is marked "manual quote".

### R4 — Matching and contingent quotes (Must · FR-8, FR-9 · Q8, Q9, Q11)
The request is offered to up to 5 approved providers who are **available** (toggle on) and within the radius of their **current location**. A provider must price every scenario and a visit fee.
- **Given** 3 providers, of whom 2 are available within 5 km and 1 is unavailable, **then** only the 2 available providers see the request.
- **When** a provider prices all 3 scenarios and a visit fee, **then** the quote is stored and the customer is notified.
- **Also check:**
  - A missing scenario price → rejected.
  - No quote within the response time → the customer is offered to widen the radius or the time window (Q11). Nothing is widened automatically.

### R5 — Sorting, with expected final price as the default (Must · FR-11, FR-12 · Q10)
Quotes are shown sorted by **expected final price** = Σ p(s)·price(s) × θ, where θ is the provider's overrun factor. The customer can switch the sort order to quoted price, rating or distance.
- **Given** Yossi (prices 250/380/700, θ = 1.05) and Danny (prices 180/300/550, θ = 1.80), **when** the customer opens the quotes, **then** Yossi is first (₪351 vs ₪455).
- **When** the customer switches to "quoted price", **then** Danny is first.
- **Also check:** a provider with no history gets the prior θ.

### R6 — Choice, provider confirmation and disclosure (Must · FR-13 · Q12, Q22)
The customer chooses a quote, then the provider confirms. Only then is the order confirmed, the scenario prices locked, and the exact address and phone number shown to that provider.
- **Given** a customer's choice, **when** the provider confirms, **then** a job with status `Confirmed` exists, prices are locked, and only this provider can read the address.
- **Also check:** before confirmation, providers see only the neighbourhood and approximate distance.

### R7 — Price change during the job (Must · FR-15, FR-17 · Q15)
On site, the provider can change the price only through a change request. The request either selects another scenario from the agreement, whose locked price applies, or describes a situation outside the agreement, with a written explanation and a new price. The customer must approve before work continues, or stop and pay the visit fee only. The provider cannot finish the job while a change is pending.
- **Given** a job `InProgress` agreed at S1, **when** the provider reports S2 (concrete wall), **then** the proposed price is the locked ₪380 and the job becomes `ChangePending`.
- **When** the customer approves, **then** the job returns to `InProgress` at ₪380.
- **When** the customer stops, **then** the job becomes `StoppedVisitFee`.
- **Also check:** a change outside the agreement without an explanation of at least 30 characters → rejected.

### R8 — Completion, payment, rating and learning (Must · FR-19, FR-20 · Q14, Q17, Q25)
The provider marks the job "awaiting confirmation" and the customer confirms completion. A simulated payment is recorded, the customer rates the provider once, and θ and the scenario counts are updated.
- **Given** a job marked "awaiting confirmation", **when** the customer confirms, **then** the job is `Completed` and paid (simulated). n(realised scenario) increases by 1, and θ is recomputed as in a unit test using Project Analysis §6.4.
- **Also check:** a second rating for the same job → rejected.

### R9 — Login and fixed roles (Must · Q19, Q20, Q29)
Users log in with a Google account. Each account has one fixed role: customer, provider or admin.
- **Given** a new Google login, **when** the user chooses "provider", **then** the account is created as a provider and cannot act as a customer.

### R10 — Provider approval and basic admin screen (Must · FR-21 · Q21, Q26)
A provider's registration stays `PendingApproval` until an admin approves it. The admin screen can approve providers and block accounts.
- **Given** a pending provider, **then** they receive no requests until approved.
- **When** an admin blocks an account, **then** its next request returns 403.

### R11 — Internal chat (Must · Q23)
After the order is confirmed, the customer and the assigned provider can exchange messages in the app.
- **Given** a confirmed job, **then** both parties can send and read messages.
- **Also check:** any other user, or a job that is not confirmed → 403.

### Should and later

| ID | Requirement | Priority |
|----|-------------|----------|
| R12 | Cancellation of a confirmed order up to a defined time before arrival; later cancellations are flagged for manual handling (Q16) | Should |
| R13 | A provider can hold several jobs only if their time windows do not overlap (Q18) | Should |
| R14 | Push or SMS notifications in addition to in-app updates (Q24) | Should |
| R15 | Photos in requests and photo evidence for changes, with AI verification (FR-15, FR-16) | Later (v2) |
| R16 | Second opinion; live map tracking (FR-14, FR-18) | Later |

## 3. Authorization and failure cases

| ID | Case | Expected behaviour | Evidence |
|----|------|--------------------|----------|
| F1 | A user who is not the job's customer approves a change | HTTP 403; change stays pending | API test |
| F2 | Provider reports a change outside the agreement without an explanation | HTTP 422; nothing stored | API test |
| F3 | Provider marks "awaiting confirmation" while a change is pending | HTTP 409; status unchanged | API test |
| F4 | AI service unavailable during diagnosis | Request stays `Diagnosing`, the customer is told it will be retried (up to 3 times); no false success | Fault-injection test |
| F5 | Provider tries to edit a scenario price after confirmation | Rejected; prices are locked | API test |
| F6 | Customer double-taps "approve" | Exactly one decision stored (idempotency key) | API test sending the same key twice |
| F7 | Unapproved or blocked provider tries to quote | HTTP 403 | API test |
| F8 | A provider who is not assigned requests the exact address | HTTP 403; only the neighbourhood is returned | API test |
| F9 | Two providers confirm the same request at the same moment | Exactly one assignment succeeds; the other gets "already assigned" | Concurrency test with 2 parallel calls |

## 4. Quality requirements and constraints

| ID | Requirement | Measurement |
|----|-------------|-------------|
| Q1 | 95% of text diagnoses finish within 10 s | 50 requests, one at a time, on the demo machine; record the machine and model version |
| Q2 | With **5,000 sample requests** in the database and **10 concurrent users**, listing and sorting quotes returns within 1 s at p95 (team decision Q34) | Load script with 10 virtual users for 5 minutes; record the environment |
| Q3 | Diagnosis top-3 accuracy ≥ 70% on the FE1 set (50 labelled text descriptions) | Evaluation script `research/fe1/eval.py` |
| Q4 | 100% of price changes have a stored reason, timestamps and the customer's decision | DB audit query after the pilot returns 0 incomplete rows |

**Constraints:**
- **C1:** runs in a local environment, set up from the README by someone outside the team (Q33).
- **C2:** website and app from one codebase (Q5).
- **C3:** Hebrew RTL only (Q6).
- **C4:** AI API cost of about ₪200 or less for development and the pilot.

## 5. Traceable backlog (MVP)

| ID | Requirement | Acceptance check | Priority | Trace |
|----|-------------|------------------|----------|-------|
| R1 | Create request (text, address, time window) | Request stored; short text rejected; no photo field | Must | FR-1, Q7, Q32 |
| R2 | Text diagnosis + follow-up | Schema-valid, `tv_wall_mount`, no price field | Must | FR-3, 4, 7 |
| R3 | Scenario tree + estimate | Seed example shows 3 scenarios and about ₪333 | Must | FR-5, 6, Q13 |
| R4 | Matching + contingent quote | Only available providers within the radius see it; missing price rejected | Must | FR-8, 9, Q8, 9, 11 |
| R5 | Sort, default expected final price | Yossi above Danny (₪351 vs ₪455); switching sort works | Must | FR-11, 12, Q10 |
| R6 | Choice + provider confirmation | `Confirmed`; prices locked; address only to assignee (F8) | Must | FR-13, Q12, Q22 |
| R7 | Price change during the job | State moves as specified; F1–F3, F6 pass | Must | FR-15, 17, Q15 |
| R8 | Completion, payment, rating, learning | Customer confirms; one rating; θ updated | Must | FR-19, 20, Q17, Q25 |
| R9 | Google login, fixed role | Role fixed at signup | Must | Q19, Q20 |
| R10 | Provider approval, admin screen | Pending provider gets no requests; block → 403 | Must | FR-21, Q21, Q26 |
| R11 | Internal chat | Only the job's parties can chat | Must | Q23 |

**How the core journey is validated (Q35, proposal):** all acceptance checks above pass as automated tests, and a student outside the team completes the full journey using only the README.

**Largest missing details:**
- The two "service types" of Q2.
- The default search radius. Until the pilot city is chosen, we assume 5 km.
