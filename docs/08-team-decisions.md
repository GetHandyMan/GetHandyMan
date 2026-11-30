# GetHandyMan — Team Decisions (Version 1 Scope)

**Source:** team vote, November 2026 (35 questions). **Version:** 1.0 — 30 Nov 2026
**Votes received:** Idan Lachovitz, Idan Pekler (2 of 3). Shai Aharon's vote is pending.

**Rule for this version:**
- Where both votes agreed, that answer is the decision.
- Where they differed (Q8, Q33), the team chose Idan Lachovitz's answer.
- Questions marked "to discuss" (Q31, Q35) carry a **proposal** until the team confirms them.

This log is the reference for the [Requirements](06-requirements.md) and the [Detailed Design](07-detailed-design-change-of-scope.md).

## Changes from the earlier documents

The [Project Definition](01-project-definition.md) and the [Project Analysis](04-project-analysis.md) describe the full vision. Version 1 narrows it in four ways:

| Area | Full vision (docs 01, 04) | Version 1 (this log) |
|------|---------------------------|----------------------|
| Fault input | Photos + text/voice | **Text description only.** Photos are deferred to version 2 (Q32) |
| Trades | Handyman, plumbing, electrical, AC | **General handyman work:** assembly, hanging and small repairs (Q3) |
| Change-of-scope evidence | In-app photos + AI photo verification | Written explanation + scenario selection; **the customer approves in the app before work continues** (Q15) |
| Deployment | One cloud instance | **Local environment** with reproducible setup instructions (Q33) |

## Decisions

| # | Question | Decision | Applied in |
|---|----------|----------|------------|
| 1 | Target audience | Private customers in households | Req §1 |
| 2 | Product focus | Both service types, in separate tracks | **Open:** the two types must be named (see below) |
| 3 | Initial jobs | General handyman work: assembly, hanging, small repairs | Req §1 |
| 4 | Initial area | One city | Req §1 |
| 5 | Platform | Website and app | Req C2 |
| 6 | Languages | Hebrew only | Req C3 |
| 7 | How a customer finds a provider | Publishes a request and receives responses from providers | Req R1, R4 |
| 8 | Geographic matching | By distance from the provider's **current** location *(differing vote; Idan L.'s answer)* | Req R4 |
| 9 | Provider availability | Available / unavailable toggle | Req R4 |
| 10 | Sorting of responses | The user chooses the sort order. **Default:** expected final price | Req R5 |
| 11 | No suitable response | Offer the customer to widen the area or the requested time | Req R4 |
| 12 | When a request becomes an order | Only after the provider confirms the customer's choice | Req R6 |
| 13 | Price shown before confirmation | An estimated range; the final price is confirmed later | Req R3, R6 |
| 14 | Payment in version 1 | Simulated payment in a test environment | Req R8 |
| 15 | Price change after inspection | The provider enters an updated price, and the customer approves in the system before work continues | Req R7, Design |
| 16 | Cancelling a confirmed order | Allowed until a defined time before arrival; after that, handled manually | Req R12 |
| 17 | Who confirms completion | The provider marks "awaiting confirmation" and the customer confirms completion | Req R8 |
| 18 | Parallel jobs per provider | Several jobs, as long as their times do not overlap. The provider commits to arrive and coordinates details with the customer in advance | Req R13 |
| 19 | Login | Google account | Req R9 |
| 20 | One account as both customer and provider | No; every account has a fixed role | Req R9 |
| 21 | Provider onboarding | Registration pending admin approval | Req R10 |
| 22 | When the exact address and contact details are revealed | Only to the assigned provider, after the order is confirmed | Req R6, F8 |
| 23 | Communication | Internal chat | Req R11 |
| 24 | Status updates | In the system, plus push or SMS depending on the platform | Req R14 |
| 25 | Ratings | The customer rates the provider once per completed order | Req R8 |
| 26 | Admin interface | A basic screen to approve providers and block accounts | Req R10 |
| 27 | System decomposition | One application with internal modules | Design §2 |
| 28 | Database | Relational, with tables and relations | Design §4 |
| 29 | Identity on the technical side | A well-known authentication library inside our server | Design §2 |
| 30 | How the UI receives status changes | Real-time updates over a persistent connection | Design §5.4 |
| 31 | Preventing two providers from taking the same request | **To discuss.** *Proposal:* many providers may quote, but only one can be assigned. Assignment is a single conditional database update, so only the first confirmation succeeds | Req F9 |
| 32 | Photos of faults | No photos in version 1 | Req R1, Design |
| 33 | Where the demo runs | Local environment with reproducible setup instructions *(differing vote; Idan L.'s answer)* | Req C1 |
| 34 | Initial performance target | 10 concurrent users and 5,000 sample requests | Req Q2 |
| 35 | Validating the core journey | **To discuss.** *Proposal:* acceptance tests AT-n, and another student runs the full journey from the README (release check) | Req §5 |

## Open items

- **Q2:** name the two service types and decide what differs between their tracks.
- **Q31, Q35:** confirm or change the proposals above.
- **Shai's vote:** if it changes a majority on any question, update this log first, then the affected documents.
