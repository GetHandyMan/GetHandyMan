# GetHandyMan

**A "Gett for home repairs": a marketplace for handymen, plumbers, electricians and AC technicians, with an AI and algorithmic mechanism that keeps prices fair.**

Final project, B.Sc. Computer Science, Afeka College of Engineering (2026–2027).

| | |
|---|---|
| **Supervisor** | Dr. Yair Even-Zohar |
| **Team** | Idan Lachovitz ([@IdanLachovitz](https://github.com/IdanLachovitz)) · Idan Pekler ([@idanpekler](https://github.com/idanpekler)) · Shai Aharon ([@shaimanger32-alt](https://github.com/shaimanger32-alt)) |
| **Status** | Phase 1: definition, research & analysis |

---

## The idea in one paragraph

A customer photographs a fault and describes it in text or a voice note. Nearby professionals send price quotes, and the customer chooses. The problem we solve is **bait-and-switch**: a deliberately low quote, then a price jump on site. GetHandyMan combines four components: **(1)** an AI that *diagnoses* the fault but never sets the price, **(2)** contingent quotes in which every plausible scenario is priced in advance, **(3)** a documented, AI-verified change-of-scope protocol, and **(4)** ranking by *expected final price* = quote × the professional's Bayesian overrun factor. Together they make a deliberately low quote stop paying off.

> **Version 1 scope** ([Team Decisions](docs/08-team-decisions.md)): general handyman work in one city, Hebrew only, **text descriptions without photos**, website and app, Google login. Photos and AI photo verification are planned for version 2.

## Documents

| # | Document | Status |
|---|----------|--------|
| 1 | [Project Definition](docs/01-project-definition.md) | ✅ Draft v0.1 |
| 2 | [Literature Review](docs/02-literature-review.md) | ✅ Draft v0.1 |
| 3 | [Competitors Review](docs/03-competitors-review.md) | ✅ Draft v0.1 |
| 4 | [Project Analysis](docs/04-project-analysis.md) | ✅ Draft v0.1 |
| — | [Meeting Log](docs/meetings/README.md) | Ongoing |
| 5 | [Business Plan](docs/business-plan/business-plan.md) (Hebrew) | ✅ Draft v0.1 |
| 6 | [Clickable Prototype — 5 screens](docs/prototype/README.md) | ✅ v0.1 (full vision, incl. photos; share link to be added) |
| 7 | [Team Decisions — version 1 scope](docs/08-team-decisions.md) | ✅ v1.0 (2 of 3 votes) |

### Course submissions

| Due | Submission | Length | Document |
|-----|------------|--------|----------|
| Class 4 | Review and alternatives | 2–5 pages | [Evidence Review and Alternatives](docs/05-evidence-review-and-alternatives.md) |
| Class 6 | Requirements | 2–4 pages | [Requirements: Testable MVP Scope](docs/06-requirements.md) |
| Class 8 | Detailed design | 5–10 pages | [Detailed Design: Price Change During a Job, End to End](docs/07-detailed-design-change-of-scope.md) |

## How it works

```mermaid
flowchart LR
  A[📷 Photo + text/voice] --> B[🤖 AI diagnosis<br/>category, fault, confidence]
  B --> C[🌳 Scenario tree<br/>probabilities + market ranges]
  C --> D[📨 5 nearby pros<br/>price every scenario]
  D --> E[📊 Ranking by<br/>expected final price]
  E --> F[✍️ Select + sign]
  F --> G[🔧 Job + verified<br/>change of scope]
  G --> H[💳 Pay + rate]
  H --> I[📈 Learning loop<br/>probabilities + reliability]
  I -.-> C
  I -.-> E
```

**Core formula:** `Expected final price = Σ p(scenario) · price(scenario) × overrun factor (Empirical Bayes)`. See [Project Analysis §6.4](docs/04-project-analysis.md#64-overrun-factor-and-ranking-empirical-bayes).

## Repository structure

```
GetHandyMan/
├── README.md
├── CONTRIBUTING.md            # team agreement (branches, reviews, merges)
├── .github/
│   └── pull_request_template.md
└── docs/
    ├── 01-project-definition.md
    ├── 02-literature-review.md
    ├── 03-competitors-review.md
    ├── 04-project-analysis.md
    ├── 05-evidence-review-and-alternatives.md
    ├── 06-requirements.md
    ├── 07-detailed-design-change-of-scope.md
    ├── 08-team-decisions.md
    ├── business-plan/
    │   └── business-plan.md
    ├── prototype/
    │   └── README.md
    └── meetings/
        └── README.md
```

Source code (`app/`, `backend/`, `simulator/`) will be added from Phase 3 onward.

## Team

GetHandyMan is a joint project, created and owned equally by all three team members:

| Member | GitHub |
|--------|--------|
| Idan Lachovitz | [@IdanLachovitz](https://github.com/IdanLachovitz) |
| Idan Pekler | [@idanpekler](https://github.com/idanpekler) |
| Shai Aharon | [@shaimanger32-alt](https://github.com/shaimanger32-alt) |

## How we work

All changes go through a reviewed pull request. See the [Team Agreement](CONTRIBUTING.md).

## Project management

Tasks are tracked on the repository's GitHub Project board (Iterative Development template), with one iteration per week aligned to supervisor milestones.
