# GetHandyMan — Evidence Review and Alternatives

**Course milestone:** Review and alternatives (due class 4) · **Version:** 1.1 — 30 Nov 2026
**Team:** Idan Lachovitz, Idan Pekler, Shai Aharon · **Supervisor:** Dr. Yair Even-Zohar

This document links the evidence we collected to the decisions it changed. It then compares the credible alternatives, defines the first feasibility experiment and sets out a delivery plan. Version 1 follows the [Team Decisions](08-team-decisions.md): text descriptions only (no photos), general handyman work, one city. The full discussion of the sources is in the [Literature Review](02-literature-review.md) and the [Competitors Review](03-competitors-review.md).

---

## 1. Scope and search approach

**The user problem.** A customer cannot judge whether a repair quote is fair. Some professionals quote low to win the job and raise the price on site. This is the *bait-and-switch* pattern.

**Decision questions.** We searched only for evidence that could change one of these decisions:

| ID | Decision question |
|----|-------------------|
| D1 | Should the AI produce the price, or only the diagnosis? |
| D2 | Which quote mechanism should the marketplace use: open bidding, fixed prices, or something else? |
| D3 | How can we estimate a professional's price reliability when most professionals have only a few jobs? |
| D4 | How should the fee be designed so that transactions stay on the platform? |
| D5 | Can a language model diagnose common handyman jobs from a short text description well enough to be useful? (Photos are deferred to version 2 by team decision Q32.) |

**Sources and boundaries.**
- **Source types:** peer-reviewed papers on economics, statistics and ML; existing products, judged by their observed workflow rather than their marketing; post-mortems of failed products; and Israeli market data.
- **Out of scope:** large renovations, B2B construction procurement, and payment and legal regulation.
- **Search trail:** each source in §2 was opened at the original (paper, product page or article). The search terms are listed below. Exact links for the products are in the Competitors Review, and DOIs for the papers are in the Literature Review.

**Search terms used:**
- "credence goods" repair fraud
- "incomplete contracts" bidding renegotiation
- scoring auction procurement
- reputation system cold start
- empirical Bayes shrinkage small samples
- disintermediation marketplace
- LLM hallucination survey
- TaskRabbit bidding model change
- Homejoy shutdown reasons
- מחירון בעלי מקצוע (Israeli tradesperson price list)

## 2. Evidence table

| # | Source (type) | Relevant evidence | Limitation | Project implication | Decision |
|---|---------------|-------------------|------------|---------------------|----------|
| E1 | Dulleck & Kerschbamer 2006 [2] (survey paper) | Repairs are credence goods. Experts can overtreat, undertreat or overcharge because the customer cannot verify the need | Theoretical survey; no app-level mechanism | The protocol must make the diagnosis *verifiable*, not only cheaper | D2 |
| E2 | Balafoutas et al. 2013 [3] (field experiment) | Less-informed customers were overcharged more often; tariff ignorance raised manipulated bills by about 15 p.p. | Taxis in Athens, not home repair | Showing the customer a market range should reduce overcharging. We will measure this in the pilot | D2 |
| E3 | Bajari, Houghton & Tadelis 2014 [4] (empirical paper) | In lowest-bid procurement, post-award changes cost 7.5–14% of the bid, and bidders bid strategically around expected changes | Highway contracts with professional buyers | Lowest-price ranking invites lowballing. Price the likely changes **before** award, as a scenario tree | D2 |
| E4 | Che 1993 [6] (theory paper) | Scoring auctions rank bids on a score that combines price with other attributes | Assumes known attributes, not learned behaviour | Rank on a score (expected final price), not on the announced price | D2 |
| E5 | Efron & Morris 1975 [10] (statistics paper) | Shrinking small-sample averages toward the group mean predicts future performance better than raw averages | Baseball data; assumes exchangeable units | Estimate each pro's overrun factor with Empirical Bayes, so one bad job does not destroy a newcomer | D3 |
| E6 | Resnick et al. 2000 [7]; Tadelis 2016 [9] (reviews) | Star ratings are inflated and weak for newcomers (cold start) | General platforms | Stars measure satisfaction, not price honesty. Add a behaviour-based signal | D3 |
| E7 | Gu & Zhu 2021 [11] (randomised trial) | Higher trust raises hiring quality but also raises disintermediation | Freelance work, not local services | Charge only on completed jobs, cap the fee, and keep value on-platform (protection, arbitration) | D4 |
| E8 | Ji et al. 2023 [12] (survey) | LLMs hallucinate fluent but unsupported content, including numbers | General NLG, not vision pricing | The AI must never output prices. Prices come from a deterministic, auditable engine | D1 |
| E9 | TaskRabbit (product history) | Moved from eBay-style bidding to direct booking after direct booking outperformed in London | Company account; internal data not public | Open bidding fails when quotes are not comparable. A shared reference point is required | D2 |
| E10 | Thumbtack (product workflow) | Pros pay per lead even when no job results; this is the most common pro complaint | Third-party summaries | Do not charge per lead; charge per completed job | D4 |
| E11 | Homejoy post-mortem (article) | Shutdown linked to worker-classification lawsuits, leakage, and a scheduling algorithm that ignored travel time | Journalistic account | Model travel time in any scheduling; design against leakage | D4 |
| E12 | Midrag (Israeli product) | Ratings plus a price list built from completed jobs, by service type | Generic per service, not per case; no on-site change protocol | Our gap is a case-specific range and protection after award, not a generic price list | D2 |
| E13 | Photo-to-estimate apps, e.g. RepairValueAI (products) | Consumer apps already diagnose a fault from a photo and show an estimate | Standalone; not linked to real quotes; US prices | AI diagnosis of household jobs is plausible (D5), but it needs a local, measured evaluation (§6). Version 1 uses text only | D5 |

The full references for [2]–[12] are in the [Literature Review](02-literature-review.md#references).

## 3. Synthesis by theme

**Theme A: Why the problem exists (E1–E3).** Theory, field evidence and procurement data agree. When the seller knows more than the buyer and the contract can be changed after award, low bids followed by renegotiation are rational. The sources differ in setting (taxis, highways), but the mechanism is the same: the price is decided before the information is revealed. *Implication:* fixing the price after the fact is too late. The likely changes must be priced **before** the customer chooses, which is our scenario tree.

**Theme B: Ranking and reputation (E4–E6, E9, E12).** Scoring auctions show that ranking need not be by price alone. Reputation research shows that star ratings do not capture price honesty and fail for newcomers. Products confirm this in practice: TaskRabbit dropped open bidding because quotes were not comparable, and Midrag gives a generic price list but nothing per case. The sources disagree on *what* to score, attributes versus reputation. We combine them into one score, **expected quote × shrunken overrun factor**, which is behaviour-based and fair to newcomers. *Remaining uncertainty:* whether shrinkage is strong enough to stop strategic pros without punishing honest ones. The simulator tests this (§6).

**Theme C: The role of AI and the fee (E7, E8, E10, E11, E13).** AI diagnosis is technically plausible (from text in version 1, from photos in version 2), but language models invent numbers. We therefore split the work: the AI produces a checkable structured diagnosis, and a deterministic engine produces prices. On the business side, per-lead fees and trust-driven leakage both argue for a fee charged only on completed work, with on-platform value such as price protection and change-of-scope arbitration.

## 4. Decisions changed by the evidence

| Before the review | After the review | Evidence |
|-------------------|------------------|----------|
| "AI estimates the price from the photo" | AI only diagnoses (from text in version 1), in a closed taxonomy; the price comes from the pricing engine | E8, E13 |
| Open bidding: lowest quote first | Contingent quotes per scenario, ranked by expected final price | E3, E4, E9 |
| Use star ratings as the reliability signal | Behaviour-based overrun factor with Empirical Bayes shrinkage | E5, E6 |
| Commission or per-lead fee, undecided | Commission only on completed jobs, capped at ₪150 | E7, E10 |
| Change of price handled by chat | A recorded price-change request (scenario from the agreement, or a written reason); the customer approves before work continues. Photo evidence and AI verification are added in version 2 | E1, E2, E11 |

**Contribution.** We implement and evaluate a marketplace mechanism that combines a structured AI diagnosis, contingent quotes, a verified change-of-scope protocol, and a shrinkage-based reliability score used inside the ranking.

**Baselines.** The baseline for comparison is the current process (§5, A0) and two simpler mechanisms in the simulator: **M0**, lowest quote wins, and **M1**, sort by star rating.

## 5. Alternatives

The criteria are user value (coverage of the core journey and the bait-and-switch failure case), delivery effort for a three-person team in one academic year, constraints (data, cost, deployment), and technical uncertainty.

| Option | Core fit | Main cost or risk | Evidence needed |
|--------|----------|-------------------|-----------------|
| **A0 — Current process:** WhatsApp neighbourhood groups, word of mouth, calling a known pro | Finds *someone* quickly; trust through acquaintance | No price reference; no protection when the price rises on site; unavailable to people without a network | Ask 10 people how they found their last pro and whether the price changed on site |
| **A1 — Existing directory (Midrag-style):** ratings plus a generic price list | Broad coverage, established trust | Price list is per service, not per case; nothing happens after the pro arrives | Run a representative search for "sink leak" and record what price information is given |
| **A2 — Open bidding marketplace (Thumbtack / early TaskRabbit)** | Many quotes, competitive prices | Quotes not comparable; lowest bid wins, which is the cause of bait-and-switch (E3, E9) | Already documented in the literature and product history |
| **A3 — Fixed-price catalogue (Urban Company / Handy-style)** | Simple and predictable for standard jobs | Fails for jobs whose scope is unknown until the pro opens the wall; the platform must set prices for every case | Check how many common faults have more than one plausible scenario |
| **A4 — GetHandyMan:** AI diagnosis, contingent quotes, verified change of scope, ranking by expected final price | Covers the full journey, including the on-site failure case | Highest implementation effort; depends on diagnosis quality and seed price data | Feasibility experiment FE1 (§6) |

**Justified choice: A4, with A3's idea for standard jobs.**
- **Main benefit:** A4 is the only option that addresses the *on-site* price change, which is the user's core problem.
- **Cost we accept:** more implementation work, and dependence on an AI service and a seed price table.
- **When we would reconsider:**
  - If FE1 shows that text diagnosis is too weak, we keep the mechanism but replace AI diagnosis with a guided questionnaire, choosing the job type from a list.
  - If seed price data cannot be collected for the whole handyman taxonomy, we restrict the MVP to the 5 most common job types.

## 6. Feasibility experiment

**FE1: Can text diagnosis support the scenario tree?** This is our largest technical uncertainty, because every later step depends on the `fault_type` being right.

| Item | Plan |
|------|------|
| Question | Can a hosted language model map a customer's short Hebrew text description to the correct job type in our closed handyman taxonomy? |
| Small test | 50 labelled descriptions: 10 handyman job types (e.g. TV mounting, furniture assembly, shelf hanging, door hinge repair), 5 descriptions each, written by family members and friends who were not told the labels. Prompt with strict JSON output. Run each case twice |
| Measurements | Top-1 and top-3 accuracy; share of outputs that are valid JSON; agreement between the two runs; latency per case |
| Decision rule | **Continue** if top-3 ≥ 70% and valid JSON ≥ 98%. **Change** if top-3 is below 70%: reduce the taxonomy, rely more on the follow-up question, or fall back to the guided questionnaire (§5) |
| Owner / reviewer | Idan Pekler / Shai Aharon |
| Time limit | 2 weeks (by 13 Dec 2026), before any app work depends on diagnosis output |

**FE2 (smaller): Seed price data.** Interview 8–10 handymen and collect a price per scenario for the same 10 job types. Continue if at least 6 of the 10 job types get prices from at least 5 handymen. Otherwise, start with the 5 best-covered job types. Owner: Idan Lachovitz.

## 7. Milestones and ownership

Every milestone shows a working outcome, not a document. Owners and reviewers are the team's proposal, to be confirmed at the next supervisor meeting.

| Milestone | Demonstrable result | Dependency | Owner / reviewer | Target |
|-----------|---------------------|------------|------------------|--------|
| M1 Data baseline | Handyman taxonomy (about 20–30 job types) and seed price table load into the database; FE1 and FE2 reported | Labelled descriptions and handyman interviews | Idan Pekler / Idan Lachovitz | Dec 2026 |
| M2 Core journey | A customer creates a request, gets a diagnosis and scenario tree, and 2 test pros submit contingent quotes that appear ranked | M1 | Idan Lachovitz / Shai Aharon | Feb 2027 |
| M3 Price change end to end | A provider requests a price change (scenario or written reason); the customer approves or stops in the app; the outcome updates θ (Detailed Design) | M2 | Shai Aharon / Idan Pekler | Mar 2027 |
| M4 Mechanism evidence | Simulator compares M0, M1 and M2 over 52 simulated weeks with several seeds | Ranking module from M2 | Idan Lachovitz / Idan Pekler | Apr 2027 |
| M5 Release check | Another student installs and runs the demo from the README, then a 2-week pilot runs | M2, M3 | Idan Pekler / Shai Aharon | May 2027 |

**Capacity and buffer.** Each member plans about 8 hours a week. One week in five is reserved for integration and rework, and the plan is reviewed after every supervisor meeting.

**Next task.** Collect and label the first 20 FE1 cases. *Completion check:* a CSV file with description text, true job type and author (anonymised) exists in the repository's `research/fe1/` folder.

## 8. Remaining uncertainty

- **FE1 descriptions:** written by people we know, so FE1 accuracy may be higher than with real customers' descriptions.
- **Written reasons vs. photos:** we do not yet know whether customers trust a written reason enough without a photo. We will ask pilot customers, and the answer feeds the version-2 decision on photos.
