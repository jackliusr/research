# Measuring SAFe: Flow Time Is a Measure of the Bank, Velocity Is a Measure of an Estimate

*A deep-research guide to what SAFe actually publishes as its measurement model — and what happens to it inside a bank. SAFe is a delegation of decisions — from the portfolio to the ART to the team — and every metric the framework defines is either a check on that delegation (predictability) or a measure of the flow the delegation is supposed to produce (flow time, flow load, flow velocity, flow efficiency, flow distribution). This guide covers the model as it stands on scaledagileframework.com in December 2026 — the three measurement domains of Measure and Grow, the **six** flow metrics (five from Kersten's Flow Framework plus SAFe's own Flow Predictability), the levels they apply at, and the assessment instruments that replaced the old competency vocabulary; then the arithmetic — Little's Law, the only equation in the whole system that is not a metaphor, which is why a portfolio with too much work in progress is slow by construction rather than by behaviour; then the things most adoptions measure instead — story-point velocity, utilisation, "SAFe maturity" — and why they tell you the teams are busy, not that the bank is faster; then the funding half — Lean Portfolio Management as the **discipline** article now publishes it (nine competencies, a portfolio Kanban, the epic hypothesis statement, the lean business case, the MVP, participatory budgeting, guardrails, value-stream funding), the accounting consequences a bank's finance function will raise that SAFe does not answer, and why a value stream map is a measurement instrument before it is a workshop; then what a regulated bank's evidence looks like to an auditor and a supervisor; then instrumentation (where the numbers come from and why they are wrong before they are misleading); then the anti-patterns, the case against the thesis printed as strongly as the evidence allows, a Cymbal Bank payments value stream worked example that turns entirely on the arithmetic, the claims audit, what could not be verified, the glossary, and the close. The sharpest version: **velocity is a measure of an estimate; flow time is a measure of the bank.***

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Repository:** github.com/jackliusr/research · **Category:** Technology Series — Delivery Measurement, Portfolio Economics and Funding · **Date:** December 2026

> **Companion guides (this guide owns MEASUREMENT AND FUNDING; the siblings own the rest, and this guide does not re-teach them):** the framework itself — roles, events, PI planning, the four configurations, the artifacts, certifications, adoption patterns and the criticisms — is [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) (§4 configurations, §5 roles, §6 PI Planning, §8 events, §9 artifacts and §9.3's metrics table, §11 certifications, §16 criticisms, §19 glossary); the three-method comparison (PMP vs SAFe vs Lean Six Sigma) is [pmp_safe_lss_comparison_guide.md](pmp_safe_lss_comparison_guide.md) and is **not** redone here; the general method landscape — waterfall, agile, Kanban, the estimation debate — is [project_management_methodologies_guide.md](project_management_methodologies_guide.md); the queueing mathematics this guide leans on is [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1 (Little's Law, verified there) and §3.2 (the utilisation curve), cross-referenced rather than re-derived; the cost and purchasing side of the funding argument is [finops_guide.md](finops_guide.md) and [tco_modeling_guide.md](tco_modeling_guide.md); the investment case the lean business case replaces is [../management/business_case_development_guide.md](../management/business_case_development_guide.md); the board-reporting counterpart to the portfolio's OKRs and KPIs is [../management/balanced_scorecard_guide.md](../management/balanced_scorecard_guide.md); the product-side vocabulary (MVP, hypothesis testing, outcomes over output) is [../management/product_management_frameworks_guide.md](../management/product_management_frameworks_guide.md); the regulatory frame for §11 is [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) and [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md); the evidence-and-audit craft is [audit_as_code_guide.md](audit_as_code_guide.md); the reporting-data frame behind "the tracker is the evidence" is [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md). **DORA and general delivery metrics are referenced by name only** (the Measure and Grow page itself maps the four DORA metrics onto the flow metrics — §2.4) and are not re-taught.

> **Primary sources (every one fetched and read on 26 December 2026):** scaledagileframework.com — [Measure and Grow](https://scaledagileframework.com/measure-and-grow/), "Last Update: 8 September 2025" (the three domains, the six flow metrics, the assessment table, the four critical success factors); [Inspect and Adapt](https://framework.scaledagile.com/inspect-and-adapt/), "Last update: 20 March 2026" (the achievement score, the 80–100 percent reliability range, the rule that uncommitted objectives are excluded from the plan and included in the actuals); [Epic](https://framework.scaledagile.com/epic/), "Last Update: 11 March 2025" (the epic hypothesis statement, the lean business case, the MVP budget, the three-input duration forecast); [Lean Budgets](https://framework.scaledagile.com/lean-budgets/), "Last update: 13 October 2023" (value-stream funding, the investment horizons, participatory budgeting, the Reinertsen and Adler utilisation quotes); [Lean Portfolio Management Discipline](https://scaledagileframework.com/lean-portfolio-management-discipline), "Last update: 31 March 2025" (the LPM definition, the nine competencies, the budget-to-value-stream sentence, the Strategic Portfolio Review and Portfolio Sync cadences); [Lean Portfolio Management](https://scaledagileframework.com/lean-portfolio-management/) (the **superseded** article, carrying the "reimagine SAFe" banner); [Development Value Streams](https://scaledagileframework.com/value-streams/), "Last Update: 10 March 2025"; [Portfolio Flow](https://framework.scaledagile.com/portfolio-flow/), "Last updated: 7 January 2025" (the eight accelerators, the published portfolio flow-time distribution, the six flow measures, the epic flow-time boundary); [Principle #6, Make Value Flow without Interruptions](https://framework.scaledagile.com/make-value-flow-without-interruptions/); [Enablers](https://framework.scaledagile.com/enablers/), "Last Update: 24 February 2025"; [Team Backlog](https://framework.scaledagile.com/team-backlog/), "Last Update: 12 February 2025"; [Portfolio Backlog](https://framework.scaledagile.com/portfolio-backlog/), "Last Update: 11 March 2025"; [PI Objectives](https://framework.scaledagile.com/pi-objectives/); [Value Stream KPIs](https://framework.scaledagile.com/value-stream-kpis/) (Extended Guidance); the Product Development Flow assessment workbook (framework.scaledagile.com/wp-content/uploads/2025/04/Product-Development-Flow.xlsx). **Sibling ledgers cross-referenced, not re-derived:** the Predictability Measure formula and its 80–100% band are already in [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) §9.3; Little's Law (L = λW, Little's 1961 proof) and the M/M/1 utilisation curve are in [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1–§3.2. **NOTE on this pass:** the web-search backend returned empty result sets throughout, so every verification below is a direct URL fetch; the old per-metric article URLs (`/flow-metrics/`, `/flow/`, `/flow-time/`, `/predictability-measure/`, `/lean-budget/`) all return **404** since the site restructure, and the old `/metrics/` article now **redirects** to Measure and Grow — the consequences are recorded in §2 and §17. Integrity convention: ✅ verified this pass or cross-referenced from a sibling's verified ledger; ⚠ flagged (approximate, inferred, secondary, or this guide's own judgement). Nothing was filled from memory.

---

## Cross-References (how this guide maps into the repo)

This guide is the **measurement-and-funding treatment**: the numbers, the arithmetic, the portfolio economics and the gaming. It deliberately stops at the boundary of four siblings.

- [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) — **the framework home**: §4 the four configurations, §5 roles (Portfolio Leadership, VMO, Epic Owners, Business Owners, RTE), §6 PI Planning, §8 the events, §9 artifacts, §9.3 the metrics table (the Predictability Measure formula and the 80–100% band, verified there), §11 certifications, §16 criticisms. This guide cites it for everything that is *how the framework runs* and owns everything that is *how it is measured and funded*.
- [pmp_safe_lss_comparison_guide.md](pmp_safe_lss_comparison_guide.md) — the PMP/SAFe/Lean Six Sigma comparison, **not** redone here.
- [project_management_methodologies_guide.md](project_management_methodologies_guide.md) — the method landscape: §Kanban's flow metrics (cycle time, throughput, lead time) and the "no estimation required" argument this guide's §3 and §4 sharpen.
- [capacity_sizing_guide.md](capacity_sizing_guide.md) — **the arithmetic twin**: §3.1 Little's Law (L = λW, ✅ 1961), §3.2 the M/M/1 utilisation curve and why full utilisation is the wrong target. This guide applies the same law to work items instead of requests.
- [finops_guide.md](finops_guide.md) · [tco_modeling_guide.md](tco_modeling_guide.md) — the cost mechanics a value-stream budget still has to survive (§9).
- [../management/business_case_development_guide.md](../management/business_case_development_guide.md) — the traditional business case that the *lean* business case (§8.3) is a deliberate reduction of.
- [../management/balanced_scorecard_guide.md](../management/balanced_scorecard_guide.md) — the board's own KPI/OKR machinery, which §11 argues the portfolio's outcome metrics have to plug into rather than replace.
- [../management/product_management_frameworks_guide.md](../management/product_management_frameworks_guide.md) — MVP, hypothesis testing, outcomes over output (§8.4).
- [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) · [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md) — the supervisory frame for §11 (what a regulator asks for and what a "commitment" means in a regulated change portfolio).
- [audit_as_code_guide.md](audit_as_code_guide.md) — the evidence craft: how state transitions become an audit trail.
- [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) — the data-lineage argument behind §12's "the tracker is the evidence".

**Link convention (repo standard):** siblings in `technology/` are plain filenames; `banking/` and `management/` guides are prefixed `../banking/` and `../management/`.

---

## Table of Contents

1. [The Overview: the Gap, the Boundary, the Thesis, and the Model SAFe Actually Publishes](#1-the-overview-the-gap-the-boundary-the-thesis-and-the-model-safe-actually-publishes) — what this guide owns, what it refuses, and the one sentence the rest of the file defends
2. [What SAFe Says to Measure: Three Domains, Six Flow Metrics, Four Levels](#2-what-safe-says-to-measure-three-domains-six-flow-metrics-four-levels) — Measure and Grow as published (8 September 2025), the site as it stands in December 2026, and the AI-Native banner
3. [Velocity Is Not a Measure](#3-velocity-is-not-a-measure) — story points as an estimate of relative effort, the non-comparability argument, and what a velocity chart cannot answer
4. [The Six Flow Metrics: Definition, Unit, and the Boundary](#4-the-six-flow-metrics-definition-unit-and-the-boundary) — flow time, flow load, flow velocity, flow efficiency, flow distribution, flow predictability; where a work item starts and stops
5. [Little's Law, and Why It Is the Only Arithmetic Here](#5-littles-law-and-why-it-is-the-only-arithmetic-here) — the derivation, the units, the steady-state assumption, the 120/20 arithmetic, and the 85th percentile
6. [Predictability: the ART Predictability Measure](#6-predictability-the-art-predictability-measure) — the formula, what it measures (the plan, not the value), the 80–100 percent range, and how a team games it
7. [Work Item Types and Flow Distribution](#7-work-item-types-and-flow-distribution) — feature, defect, enabler, risk, technical debt, and why the distribution is the diagnostic
8. [Lean Portfolio Management as Published: Nine Competencies and the Portfolio Backlog](#8-lean-portfolio-management-as-published-nine-competencies-and-the-portfolio-backlog) — the discipline article, the epic hypothesis statement, the lean business case, the MVP, participatory budgeting, the guardrails
9. [Funding a Value Stream, Not a Project](#9-funding-a-value-stream-not-a-project) — what the framework says, and the finance questions it does not answer
10. [Value Streams: the Boundary That Makes the Numbers Real](#10-value-streams-the-boundary-that-makes-the-numbers-real) — operational and development value streams, and why the map is a measurement instrument first
11. [What a Regulated Bank's Evidence Looks Like](#11-what-a-regulated-banks-evidence-looks-like) — audit, the regulator's view of a committed PI, board reporting, and the promise-versus-predictability tension
12. [Instrumentation: Where the Numbers Come From](#12-instrumentation-where-the-numbers-come-from) — state transitions, the definition of started and finished, and the data-quality problem that precedes the misleading one
13. [Anti-Patterns](#13-anti-patterns) — utilisation, velocity as a target, points inflation, measuring maturity instead of outcomes, the metric that makes the batch bigger
14. [The Case Against the Thesis](#14-the-case-against-the-thesis) — printed as strongly as the evidence allows, with no correct option declared
15. [The Cymbal Bank Worked Example: the Payments Value Stream](#15-the-cymbal-bank-worked-example-the-payments-value-stream) — WIP, throughput, the 85th percentile, a predictability number read two ways, and the decisions the arithmetic supports
16. [The Claims Audit](#16-the-claims-audit) — verified, flagged, rejected
17. [What Could Not Be Verified](#17-what-could-not-be-verified) — the honest gaps, with what was tried
18. [The Glossary, the Cross-References and the Close](#18-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview: the Gap, the Boundary, the Thesis, and the Model SAFe Actually Publishes

The thesis is one sentence: **SAFe is a delegation of decisions, and every metric the framework actually defines is either a check on that delegation or a measure of the flow the delegation is supposed to produce — so a bank that measures anything else is measuring how busy its teams are, not how fast the bank is.**

The delegation runs portfolio → ART → team. The portfolio delegates *what to fund* (value stream budgets, epics through the portfolio Kanban); the ART delegates *what to build* (PI objectives, features); the team delegates *how* (stories, the iteration). Two things have to be true for that to be safe: the delegated decisions must be **predictable** (the ART delivers what it said it would, so the portfolio's plan is a plan and not a hope), and the work must **flow** (an item that enters the value stream gets out of it in a time the business can price). SAFe's measurement model is exactly those two things plus a diagnostic of the work mix: flow time, flow load, flow velocity, flow efficiency, flow distribution, and predictability. Nothing else in the published model is a metric of the framework's own design — everything else a bank typically reports is either an outcome (KPI, OKR, employee engagement) or something the bank invented after reading the framework.

Two corollaries follow, and they are the spine of this guide:

- **Predictability measures the plan, not the value.** The ART Predictability Measure is the ratio of actual business value delivered to planned business value (§6) — and "business value" is a number the Business Owners assigned at PI Planning. A train can score 95% on a plan that was worth nothing. The number checks the *delegation*; it says nothing about the *outcome*. That is why the framework puts outcomes in a separate domain and why a bank that reports predictability to its board *as a value number* is reporting the wrong quantity with the right label.
- **Flow time measures the bank; velocity measures the estimate.** Flow time is the elapsed calendar time an item spent in the value stream — a property of the organisation, observable by the customer, denominated in days. Velocity in story points is the sum of numbers the team itself assigned to its own work at a time when it knew least — a property of the estimate, denominated in nothing comparable. §3 and §5 defend this at length; §14 lets the other side argue.

And the only arithmetic in the whole system that is not a metaphor is **Little's Law**: flow time equals flow load divided by throughput. It is why a portfolio with too much work in progress is slow **by construction** — not because its people are slow, not because its process is bad, but because a queue of 120 items served at 20 a month takes six months to drain, arithmetic that no amount of effort changes and no amount of measurement can argue with (§5). Everything else in the flow metric family is either an input to that law (load, throughput), an output of it (time), a decomposition of it (efficiency = active time ÷ flow time), a classification across it (distribution), or a separate check (predictability).

### 1.1 The gap this guide fills

The repo already owns SAFe as a framework: [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) has 1,137 lines, 20 sections, the four configurations, the roles, PI Planning, the events, the artifacts, certifications, adoption patterns, criticisms, and a metrics table (§9.3) that carries the Predictability Measure formula and the 80–100% band. Three things that guide does not do, and this one does:

1. **It does not read the current site.** The SAFe site was restructured: the old per-metric article URLs are 404, the LPM article of SAFe 6.0 carries a "reimagine SAFe" banner pointing at a *discipline* article, and the measurement page now names **six** flow metrics (five from the Flow Framework plus SAFe's own Flow Predictability) inside three domains. A reader in December 2026 who follows a 2024 citation lands on a 404 or a redirect — §2 records exactly what is where, dated.
2. **It does not do the arithmetic.** SAFe states the flow metrics; it does not derive anything from them. The 120-items-in-progress calculation of §5, the two readings of one predictability number in §6 and §15, the participatory-budgeting shortfall of §8.6 — those are what turn a framework vocabulary into a decision.
3. **It does not touch the money.** Lean Portfolio Management is not a role or an event; it is a *funding model* — "the available portfolio budget is directly allocated to these value streams rather than the traditional approach of project-based funding" (✅ LPM Discipline, 31 March 2025) — and a bank's finance function will meet that sentence with questions about capitalisation, cost centres, the annual budget cycle and cost allocation that SAFe does not answer anywhere on the pages read (§9).

### 1.2 The boundary, stated once and kept

This guide owns **measurement, the mathematics of flow, portfolio economics, and gaming**. It does **not**:

- re-teach SAFe roles, events, PI planning, or the four configurations — [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) §4, §5, §6, §8;
- redo the PMP/SAFe/Lean Six Sigma comparison — [pmp_safe_lss_comparison_guide.md](pmp_safe_lss_comparison_guide.md);
- re-teach DORA or general delivery metrics — the Measure and Grow page itself maps the four DORA metrics onto the flow metrics (deployment frequency as flow velocity, lead time and time to restore as flow time, change failure rate as the %C&A of the deploy step — §2.4), and that mapping is cited, not elaborated;
- re-derive Little's Law — [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1 verified it (Little's 1961 proof, L = λW, holding regardless of arrival/service distributions and scheduling); this guide applies it to work items and shows the SAFe arithmetic;
- write the change-management plan for adopting any of this (that is an adoption question, and the framework sibling's §13 owns adoption patterns).

### 1.3 The overview table — aspect / description

| Aspect | Description |
|---|---|
| **The measurement model** | Measure and Grow: three domains — outcomes, flow, competency — applied at portfolio, Solution Train, ART and team (✅ 8 September 2025) |
| **The flow metrics** | **Six**: flow distribution, flow velocity, flow time, flow load, flow efficiency (five from Kersten's Flow Framework) plus SAFe's own Flow Predictability (✅) |
| **The one formula that is arithmetic** | Little's Law: flow time = flow load ÷ throughput (✅ cross-ref [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1) |
| **The one formula that is a judgement** | ART Predictability Measure = actual business value ÷ planned business value, band **80–100%** (✅ Inspect and Adapt, 20 March 2026) |
| **The ones that are not measures** | Story-point velocity, utilisation, "SAFe maturity", points delivered (§3, §13) |
| **The funding model** | Lean Budgets: value streams funded, not projects; participatory budgeting; investment horizons; guardrails (✅ 13 October 2023) |
| **The portfolio instrument** | The portfolio Kanban and the portfolio backlog; epic hypothesis statement; lean business case; MVP with its own budget (✅ Epic, 11 March 2025) |
| **The unit that makes it real** | The value stream — development (DVS) and operational (OVS) (✅ 10 March 2025) |
| **The output the board sees** | Value stream KPIs, OKRs, and — if the bank chooses — a predictability number that was never a value number (§11) |
| **The worked example** | Cymbal Bank payments value stream: 120 in progress, 20 a month, 6 months by construction, cut to 60 → 3 months (§15) |
| **The final word** | **Velocity is a measure of an estimate; flow time is a measure of the bank** (§18) |

---

## 2. What SAFe Says to Measure: Three Domains, Six Flow Metrics, Four Levels

Everything in this section was read on **26 December 2026** from scaledagileframework.com / framework.scaledagile.com, with the page's own "Last Update" date recorded. The dates matter: this is the one section of the guide that will go stale fastest, and a reader who finds a different page in six months should believe the page and not this file.

### 2.1 The model, and its name

The measurement model is **Measure and Grow**. Its definition, verbatim: "**Measure and Grow is an approach SAFe enterprises use to evaluate progress towards Business Agility and determine improvement actions**" (✅ [Measure and Grow](https://scaledagileframework.com/measure-and-grow/), Last Update 8 September 2025). It is one article, not a family of articles any more: the URL `framework.scaledagile.com/metrics/` — which the PI Objectives page still links as the home of the "ART Predictability Measure" — now serves the Measure and Grow page (✅ verified: fetch returns the Measure and Grow content), and the old per-metric articles (`/flow-metrics/`, `/flow/`, `/flow-time/`, `/flow-distribution/`, `/predictability-measure/`, `/predictability/`, `/lean-budget/`) return **404** (✅ verified). So the name to cite is **Measure and Grow**, and the citation to use is the article, not a metric page.

### 2.2 The three domains (✅ verified)

The article defines the three measurement domains as:

| Domain | The question the article says it answers |
|---|---|
| **Outcomes** | "Do our solutions meet the needs of our customers and the business?" |
| **Flow** | "How efficient is the organization at delivering value to the customer?" |
| **Competency** | "How proficient is the organization in the practices that enable agility?" |

And the scope, verbatim: "**These three measurement domains apply at every level of an organization**" — used "to measure performance within a SAFe portfolio, a Solution Train, an Agile Release Train (ART), or even a single Agile Team" (✅, Figure 2 of the article). Four levels, three domains, one instrument.

That sentence — *applicable at every level* — is the load-bearing claim of the whole system and the direct source of this guide's thesis. The portfolio, the ART and the team are not measured by different physics; they are measured by the same metrics at different resolutions. That is what makes the delegation auditable: the same quantity can be read at the level above and the level below.

### 2.3 What sits inside each domain (✅ verified)

- **Outcomes** — KPIs and OKRs, plus employee engagement. The article: "A SAFe portfolio uses key performance indicators (KPIs) and strategic themes to measure outcomes"; strategic themes "are set up as objectives and key results (OKRs)", with key results "usually measured every three months"; and "Employee engagement is another revealing internal outcome metric" (methods: annual survey or eNPS on a 10-point scale). Iteration goals and PI objectives appear here too, as the outcome metrics at team and ART level.
- **Flow** — six metrics, listed in the article's summary as "flow distribution, velocity, time, load, efficiency, and predictability", and introduced in the body as: "The Flow Framework created by Mik Kersten [2] provides five metrics that can be used to measure different aspects of flow. As SAFe is a flow-based system, each metric is directly applicable. In addition, SAFe defines Flow Predictability to measure how Teams, ARTs, and Solution Trains deliver business value against their planned objectives. **These six flow metrics** are shown in Figure 5" (✅). Count them: distribution, velocity, time, load, efficiency — and predictability. **Six.** A guide that says "the five flow metrics" and leaves predictability out of the list is using the Flow Framework's vocabulary, not SAFe's.
- **Competency** — assessment. "Achieving business agility requires significant expertise across its Disciplines and Competencies"; the **SAFe business agility assessment** is "meant for business and portfolio stakeholders"; and there is "one for each of the SAFe Disciplines" (✅). The article's assessment table lists, at the date read: **Business Agility**, **Lean Portfolio Management**, **Large Solution Integration and Delivery**, **Product Development Flow**, **Team and Technical Agility**, and **Leadership and Culture** — five disciplines plus the business-agility assessment, each with a downloadable spreadsheet and a Comparative Agility online version (✅).

Two things a careful reader will notice in that table: (a) the vocabulary has moved from "core competencies" (the superseded LPM article still says "LPM is one of the seven core competencies essential to achieving Business Agility" ✅) to "**SAFe Disciplines**"; and (b) the names do not map one-to-one onto the old seven, so this guide does **not** publish a mapping — §17 records that as an open question rather than a translation.

### 2.4 What a reader would find on the site in December 2026

The site has been restructured, and a reader following older citations will hit walls. The state of play on 26 December 2026:

| URL as cited in older material | What happens now (26 Dec 2026) |
|---|---|
| `scaledagileframework.com/metrics/` | 500/error (✅ probe); `framework.scaledagile.com/metrics/` serves **Measure and Grow** (✅) |
| `/flow-metrics/`, `/flow/`, `/flow-time/`, `/flow-distribution/`, `/predictability-measure/`, `/predictability/`, `/lean-budget/` | **404** (✅) |
| `/measure-and-grow/` | **200**, "Last Update: 8 September 2025" (✅) |
| `/lean-portfolio-management/` | **200** but carries a banner: "As part of the work to reimagine SAFe ... we recommend navigating to the [Lean Portfolio Management discipline] article" — the SAFe 6.0 LPM article is **superseded** (✅) |
| `/lean-portfolio-management-discipline` | **200**, "Last update: 31 March 2025" (✅) |
| `/value-streams/` | **200**, "Last Update: 10 March 2025" — the page is now excerpt-gated: the sections "Why organize people into development value streams?", "How is a value stream measured to improve its flow?" and "What is the relationship between development and operational value streams?" show only their headings (✅) |
| `/inspect-and-adapt/` | **200**, "Last update: 20 March 2026" — the current home of the predictability calculation (✅) |
| `/epic/`, `/lean-budgets/`, `/enablers/`, `/team-backlog/`, `/portfolio-backlog/`, `/portfolio-flow/`, `/value-stream-kpis/`, `/pi-objectives/` | 200, with dates as recorded in the primary-sources block (✅) |

**Practical consequence for a bank writing its own measurement standard:** cite the article title and its "Last Update" date, not a metric slug. The metrics have no pages of their own any more; they live inside Measure and Grow (§2.3) and inside Portfolio Flow's "Measure and Improve flow" section, which repeats the six and adds: "Flow *time*, *load*, and *distribution* are particularly relevant to the portfolio" (✅ [Portfolio Flow](https://framework.scaledagile.com/portfolio-flow/), 7 January 2025).

### 2.5 The AI-Native banner, flagged

The LPM discipline page and the Measure and Grow page now carry an **"AI-Native"** graphic (asset path `wp-content/uploads/2025/10/AI-Native-white-block.svg` — a **2025-10** upload, ✅ observed in the fetched HTML) and the header carries a "Find Classes" link to `https://ai-native.scaledagile.com/` (✅ observed). The LPM discipline page's opening sentence has been rewritten around it: "Traditional approaches to portfolio management are not designed to compete in the 'age of software, digital, and **AI**'" (✅, where the superseded article said "the 'age of software and digital'"). And the competency domain's own summary now says "Assessments measure proficiency in **SAFe Disciplines** and practices" (✅).

What **cannot** be verified this pass: the substance of the re-announcement. `ai-native.scaledagile.com` failed to scrape (all engines, internal error), `scaledagile.com` blog search returned nothing (empty search backend), and no page read enumerates the disciplines as a canonical set beyond the assessment table of §2.3. So the honest statement is: **the site has re-badged itself AI-Native and re-framed "competencies" as "disciplines"; the measurement model of §2.1–§2.4 is unchanged on the pages read**; whether a new model is coming, and what it will rename, is recorded in §17, not guessed at here.

### 2.6 The four success factors, because they are the framework's own anti-gaming text

The Measure and Grow article closes with four "critical success factors for effective measurement", and they are the most useful paragraphs on the page for anyone who has to defend a measurement system to a sceptical executive (✅ all four verified):

1. **Use measurement with other discovery tools.** "However well-designed, any measurement system provides only a partial picture of reality"; direct observation ("Gemba") is the counterweight; "managing by just the numbers, without qualitative data, can lead to poor outcomes and even worse morale".
2. **Apply metrics where they support improved decision-making.** The test question, verbatim: "**what decisions will this metric help inform that isn't supported today with our existing metrics?**" — and a second: "do we need to measure this right now?"
3. **Understand the effect of metrics on behaviours.** "when too much emphasis is placed on a specific numerical indicator and when that indicator is directly tied to compensation or career growth opportunities, achieving that number becomes the goal instead of creating effective solutions"; and the article's own example of misuse: "flow efficiency may be used to assign blame for a missed delivery date to a particular ART that has become a bottleneck rather than using this information to identify systemic problems".
4. **Interpret metrics carefully.** "when measuring flow time, the work items must be actual, valuable features (stories, and so on) that carry business benefits; otherwise, the train may be reporting improvements in the flow of work but struggling to get any real value out of the door".

Note what the framework does *not* do with these: it does not turn them into a formula. They are the ethics of the measurement system, printed by the vendor of the measurement system, and §13 and §14 rely on them heavily.

---

## 3. Velocity Is Not a Measure

The claim in this section is narrow and must be stated narrowly to survive §14: **story-point velocity is a legitimate internal signal for one team's own planning, and it is not a measure of the bank, cannot be compared across teams, and cannot answer any question a board or a regulator asks.** The framework itself does not say "abandon velocity" (§16); it says velocity is a flow metric whose more common form is points (§2.3). This section is about the failure of *inference*, not the failure of the metric.

### 3.1 What a story point actually is

A story point is a **relative estimate of effort assigned by the team that will do the work, at the moment when it knows least about the work**. Two properties follow directly:

- **It is denominated in the team's own yardstick.** "Five points" means "about as big as the things we have been calling five" — a statement about a comparison inside one team's history. There is no unit conversion, no external reference, no calibration to a physical quantity. A bank that compares 42 points per iteration in the payments team with 31 points per iteration in the cards team has compared two arbitrary scales and called the difference performance.
- **It is produced by the party being measured.** The team assigns the points to its own backlog. This is not a scandal — it is the only workable way to estimate — but it means velocity is a *self-reported* quantity in a way that flow time (a timestamp difference in a tracker) is not.

SAFe's own materials treat velocity as **ART-local**, and the Epic article shows it: to forecast an epic's duration the Epic Owner needs "the historical velocity of the impacted ARTs" alongside the epic's estimated size in story points per ART and the percent capacity allocation — because velocity is a per-ART constant inside that ART's own arithmetic, not a portfolio-wide unit (✅ [Epic](https://framework.scaledagile.com/epic/), 11 March 2025). The template arithmetic there is worth reading closely: an ART with a historical velocity of 1,000 points per PI, asked to put 40% of capacity into a 2,000–2,500-point epic, forecasts "between five to seven PIs" (✅). Check it: 2,000 ÷ (1,000 × 0.40) = 5.0 and 2,500 ÷ 400 = 6.25 — so the honest answer is 5.0 to 6.3, and the published example rounds the top to a seven (⚠: the rounding is conservative, presumably for contingency, but the page does not say so). That is the level at which velocity is defensible: inside one ART's forecast, with its own history, feeding a range rather than a date.

### 3.2 The three things a velocity chart cannot answer

1. **"How long will the next feature take?"** Velocity is points per iteration; the question is days per item. Without a converting assumption (points → time at a constant WIP) the two are unrelated — and the converting assumption *is* Little's Law (§5), which turns out to be a statement about load and throughput and not about points at all. A bank that reports velocity to its board and is asked for a date has to answer with a different metric.
2. **"Is the bank faster than last year?"** No, because the yardstick moved. Teams re-estimate, re-point, split stories, and change composition; a 10% rise in points per iteration is equally consistent with 10% more work, 10% looser estimation, or 10% more small items in the mix. Nothing in the number distinguishes those, and the Measure and Grow page's own caution applies: velocity "will not increase forever", and "significant drops in velocity highlight problems that warrant investigation" (✅) — a *trend* signal, not a *level* claim.
3. **"Where is the queue?"** Velocity is a rate, not a position. It cannot see that 120 items are sitting in progress and 20 a month are leaving (§5). A rate without a load is the numerator of a division whose denominator nobody has printed.

### 3.3 The estimation problem, stated fairly

The case for points (which §14 prints in full) is real: humans estimate relative size more reliably than absolute time; points avoid the false precision of hours; they let a team plan without renegotiating every item; and they are cheap. The case against using them as a *measure* is equally real, and it is not about the estimate's accuracy — it is about **what the number is an estimate of**. A story point estimates *effort relative to a team's own history*. Flow time measures *elapsed calendar time in the value stream*. The first is an input to a plan; the second is an observation of the system. **Velocity is a measure of an estimate. Flow time is a measure of the bank.** No amount of improving estimation accuracy changes what the number is a measure *of*.

The sharper version of the problem is the size normaliser's own assumption. The Measure and Grow page justifies points-as-velocity with "work items are not all the same size" (✅) — but if the items are being *counted* rather than pointed, the count is the throughput of Little's Law, and Little's Law multiplies *items* by *time*, not *points* by a conversion factor. A flow model built on points has to convert points to items before the law will accept its units; a flow model built on counts never has to. That is why §5's arithmetic — and §15's worked example — are denominated in **items**, not in points, and why the predictability measure (§6), which *is* denominated in business-value points, is analysed separately: it is a different unit for a different purpose (a value judgement by the Business Owners), and mixing the two units in one report is the most common arithmetic error in an agile PMO.

### 3.4 What happens when velocity becomes a target

The mechanism is Goodhart's law in its original form, and the Measure and Grow article names it: when a numerical indicator is "directly tied to compensation or career growth opportunities, achieving that number becomes the goal instead of creating effective solutions" (✅, §2.6). In a velocity-target regime the available moves are all cheap and all real:

- **Inflate the points** — re-point the same work upward. Costs nothing, is unverifiable from outside, and is invisible in the data because the only data is the estimate (§13).
- **Shrink the item** — split everything so the count of completions rises; throughput (items per month) can rise while flow time is unchanged, because the same total work is being served at the same rate.
- **Stop counting the hard things** — drop the refactor, the enabler, the compliance item; velocity is a sum over what was completed, and anything not completed is not in the sum.
- **Redefine "done"** — accept at a lower bar. The Measure and Grow article's fourth success factor is exactly this failure in advance: "the work items must be actual, valuable features ... otherwise, the train may be reporting improvements in the flow of work but struggling to get any real value out of the door" (✅).

None of these is a pathology of the team; each is the rational response to being measured on the number. That is why §13's anti-pattern list puts "velocity as a target" first, and why §14's defence of velocity explicitly limits it to *use by the team itself*.

---

## 4. The Six Flow Metrics: Definition, Unit, and the Boundary

SAFe publishes six flow measures. The five come from "The Flow Framework created by Mik Kersten" and the sixth — Flow Predictability — is SAFe's own addition (✅ Measure and Grow, 8 September 2025). Portfolio Flow states the six in one sentence: "It includes six measures specific to flow: *distribution, velocity, time, load, efficiency, and predictability*" (✅ 7 January 2025). Definitions below are the published ones unless marked ⚠; the measurement boundaries are where the definitions leave a choice, and a bank's standard has to make the choice explicitly or its numbers will move whenever the tracker's column names change (§12).

### 4.1 The table — definition, unit, boundary

| Metric | Published definition (✅ unless flagged) | Unit | Where it starts and stops |
|---|---|---|---|
| **Flow time** | "measures the total time elapsed for all the steps in a workflow and is, therefore, a measure of the efficiency of the entire system" | days (elapsed calendar time) | "typically measured from ideation to production"; may be scoped to part of the workflow, e.g. "code commit to deployment". At the portfolio: "from when an epic is pulled into the 'review' state until its hypothesis has been evaluated" (✅ Portfolio Flow) |
| **Flow load** | "indicates how many items are currently in the system" | items (a count, at a moment) | Counts active items; the CFD's vertical distance between the arrival and departure curves; Portfolio Flow's CFD "includes the 'done' state" excluded from the current load (✅) |
| **Flow velocity** | "measures the number of backlog items (stories, features, capabilities, epics) completed in a given timeframe; this is also known as the system's throughput" | items per period (or story points per period, as published) | Completed in the period; the published "more common measure" is points — the unit choice is the trap (§3.3) |
| **Flow efficiency** | "measures how much of the overall flow time is spent in value-added work activities vs. waiting between steps"; calculated "by dividing the total active time by the flow time and is expressed as a percentage" | percent | Requires the value stream map to have defined "what the flow is in their case and what steps it passes through" (✅); active time is a judgement recorded per step, not a timestamp |
| **Flow distribution** | "measures the amount of each type of work in the system over time" — new business features relative to enabler work, "as well as the work to resolve defects and mitigate risks"; at portfolio level "the distribution of funding allocation across investment horizons" | share of items (or of size, or of money) by type | "One simple comparison is to count the number of each type of work item at any point in time. A more accurate measure might consider the size of each work item." Team: per iteration; ART and above: "PI boundaries are commonly used" (✅) |
| **Flow predictability** | "measures how well teams, ARTs, and Solution Trains can plan and meet their PI objectives"; "measured via the ART Predictability Measure ... the ratio of actual business value delivered in a PI to the planned business value" | percent, per PI | Per PI, per ART; the business value of each PI objective is assigned by the Business Owners at PI Planning and reassessed at I&A (§6) |

### 4.2 Flow time — the only one a customer would recognise

Flow time is the metric with the least room for argument, because it is a timestamp difference: the item entered a state, the item left a state, subtract. Its difficulties are all in the *boundary*, not the arithmetic:

- **Where does it start?** The published default is "from ideation to production", which in a bank means from the moment an idea was recorded anywhere — a request email, a workshop note, a line in a business plan. A tracker does not know about those, so most banks' "flow time" actually starts at *raised ticket*, which is weeks or months after ideation. This is not a detail: it makes reported flow time systematically **shorter** than the "ideation to production" definition, and it is why the same feature can have a 34-day flow time in IT and a 14-month flow time as the business remembers it.
- **Where does it stop?** "Production" is a state in the delivery pipeline, not a state in the requirement's life. The measure is delivery-complete, not value-realised: a feature in production that no customer uses has a short flow time and no value. That is the framework's own caveat (§2.6 factor 4) and it is why §15's worked example names **the one thing the numbers cannot tell you**.
- **Scope it deliberately.** The article explicitly allows parts of the workflow: "it can also be useful to measure Flow Time for specific parts of a workflow, such as code commit to deployment, to identify opportunities for improvement" (✅). A bank measuring flow time should publish *which* flow it is measuring and never compare a value-stream flow time with a commit-to-deploy flow time on one chart.
- **Portfolio flow time is a different animal.** Portfolio Flow scopes it to "from when an epic is pulled into the 'review' state until its hypothesis has been evaluated", and adds the clarifying gloss that makes portfolio reporting honest: "**'done' doesn't mean the implementation is complete, but it is no longer a portfolio concern**" (✅). Its published example distribution — "99% of epics had a flow time of fewer than 261 days, 75% fewer than 168 days, and 50% had a flow time of fewer than 115 days" — is the single most useful real number on the SAFe site for anyone arguing about percentiles (§5.4).

### 4.3 Flow load — the quantity a portfolio usually refuses to look at

Flow load is the number of items in the system, and it is the denominator of Little's Law (§5). SAFe's own words on why it matters: "Keeping a healthy, limited number of active items (limiting work in process) is critical to enabling a fast flow of items through the system (SAFe Principle #6)", and "Increasing flow load is often a leading indicator of excess work in process. All other things being equal, the likely result will be an increase in future flow times as queues start to build up" (✅). The measurement instrument is the cumulative flow diagram: "the flow load is the vertical distance between the curves" — arrival and departure (✅).

Two boundaries to publish: **does the count include blocked/deferred items?** (a card parked in "blocked" for nine months is still load, and excluding it is the most common way a portfolio flatters itself); and **does it include the queue states before the work** (a portfolio's "portfolio backlog" holds candidates, not load — but its "reviewing" and "analysing" states are load, because those are the states the framework calls flow time). Portfolio Flow is explicit that its CFD excludes the "done" state from the current load (✅); the same discipline should be applied to every state the portfolio has declared to be inside the flow.

### 4.4 Flow velocity — throughput, and the unit question

The definition is a count of completed items per period, and the article is candid that the count has a problem: "since work items are not all the same size, a more common measure is the total number of completed story points for work items of a type over the timeframe" (✅). Two unit systems therefore exist in the same metric name:

- **items per period** — the throughput that Little's Law accepts without conversion (§5.2); comparable across teams as *rates of items* only if the item granularity is comparable, which is a governance question, not an arithmetic one;
- **points per period** — the ART-local estimate (§3.1); fine as a trend, invalid as a comparison.

A bank's measurement standard should print the unit. "Flow velocity: 20" is not a metric; "flow velocity: 20 features per month" is.

### 4.5 Flow efficiency — the diagnostic that needs a map first

Flow efficiency is total active time divided by flow time, as a percentage (✅). The published caution is that it is usually appalling: "In a typical system that has not yet been optimized, flow efficiency can be extremely low, often in single digits" (✅). Its dependency is explicit: "the teams, trains, and value streams must clearly understand what the flow is in their case and what steps it passes through. This understanding is achieved with the help of Value Stream Mapping" (✅). So flow efficiency is the metric that *forces* the value stream map to exist (§10.4) — you cannot compute it from a tracker alone, because "active" versus "waiting" is a judgement about each step, not a state in a workflow.

It is also the metric the framework itself warns will be weaponised: "flow efficiency may be used to assign blame for a missed delivery date to a particular ART that has become a bottleneck rather than using this information to identify systemic problems" (✅, §2.6 factor 3). A bank that publishes flow efficiency per ART without also publishing the queue lengths that caused it is publishing a blame metric.

### 4.6 Flow distribution — the mix, not the rate

Flow distribution is "the amount of each type of work in the system over time" (✅), measured by counting types (or weighting by size), per iteration at team level and per PI boundary at ART and above. Its portfolio form is the money: "a helpful view of portfolio flow distribution might illustrate the distribution of funding allocation across investment horizons" (✅), and Portfolio Flow repeats that as the trend "of money allocation across investment horizons" (✅). Its purpose, in the article's words: "To balance both current and future velocity, it is important to be able to track the amount of work of each type that is moving through the system" — too much features work, and technical debt and architecture get no capacity; too much debt work, and no value ships — "**Target capacity allocations for each work type can then be determined to help balance these concerns**" (✅). That is the only published sanction for a numeric target in the flow family, and it is a target *the portfolio sets for itself*, not a number SAFe publishes. §7 and §13.5 use this.

### 4.7 Flow predictability — the sixth metric, and the only one that is a plan check

"Flow predictability measures how well teams, ARTs, and Solution Trains can plan and meet their PI objectives", measured "via the ART Predictability Measure", which "calculates the ratio of actual business value delivered in a PI to the planned business value" (✅). It is the only one of the six that is not a property of the work's movement; it is a property of the *plan's* reliability, evaluated per PI. It gets its own section (§6) because it is the metric a bank is most likely to report to a supervisor, and the one most easily gamed.

---

## 5. Little's Law, and Why It Is the Only Arithmetic Here

**Little's Law: in a stationary system, the long-run average number of items in the system, L, equals the average arrival rate, λ, multiplied by the average time an item spends in the system, W — L = λW.** ✅ Verified in this repo at [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1: named for John D.C. Little, proof published 1961, in use without proof earlier, and — the property that makes it usable — it "holds regardless of the arrival-process distribution, the service-time distribution, and the scheduling discipline"; only ergodicity (long-run stability) is required. That guide applies it to requests, threads, queue depth and memory; this section applies it to **work items in a value stream**, which is the form SAFe's flow metrics take.

### 5.1 The derivation, in three lines

Any flow system conserves items: everything that enters leaves (in the long run), and nothing appears or vanishes inside. Define the two rates and one stock:

- λ = items leaving the system per unit time (throughput — SAFe's **flow velocity**, in items);
- W = average time an item spends inside the system (SAFe's **flow time**);
- L = average number of items inside the system (SAFe's **flow load**).

Little's proof shows that under stationarity, L = λW. For a bank's purposes the useful algebra is the rearrangement, because it turns two things the portfolio can see into the one thing it wants to promise:

**W = L ÷ λ**   (flow time = flow load ÷ flow velocity)

Units check: items ÷ (items per month) = months. There is no constant to remember and no unit system to choose, and that is precisely why this is the only honest arithmetic in the set: it is a conservation identity, not a model.

**The assumption to state before anyone quotes it.** "Little" in the name of the law means the requirement is mild, not that there are none: the system must be in **steady state** — arrivals and departures roughly balanced over the window you are measuring, no large trend either way. A value stream that just took on 300 items of re-platforming work is not in steady state for the next two quarters, and its W will be an average over a period that never existed. The practical rule: quote Little's Law with a **window** ("120 items in progress at the end of November 2026, throughput 20 a month over the last 12 months, so six months") and never as a timeless constant.

### 5.2 The arithmetic this guide is named for

Take the Cymbal Bank payments value stream's illustrative position (§15 has the full worked example, including what else the numbers show): **120 items in progress, 20 completions a month.**

```
W = L ÷ λ = 120 items ÷ 20 items per month = 6.0 months
check: 20 completions/month × 6 months = 120 items ✓
in days, at 30 days per month (the convention used throughout this guide): 6.0 × 30 = 180 days
```

That is the whole point of this guide in one division: **nothing about that value stream's speed requires anybody to be slow.** The 20 completions a month might represent excellent work by excellent teams; the six months is a property of the queue they are standing in. No amount of effort, no heroic iteration, no tooling purchase changes that number while 120 items sit in progress at 20 a month, because the number is not an outcome of behaviour — it is an outcome of inventory.

And the same law shows what does change it. Hold throughput at 20 and **cut the flow load in half**:

```
L = 60, λ = 20/month  →  W = 60 ÷ 20 = 3.0 months = 90 days
```

**Cutting WIP halves the flow time without anyone working faster.** Nobody's per-item effort changes; no team's velocity changes; the number of completions per month is identical (20). The bank gets the same output, three months sooner, by starting less. The alternative — the one a bank's instinct reaches for — is to hold WIP at 120 and double the completions:

```
L = 120, W = 3 months required  →  λ = L ÷ W = 120 ÷ 3 = 40 items per month
```

40 a month is *double* the throughput. Compare the two paths to the same three-month flow time: **starting less** (start 60 instead of 120) versus **finishing twice as much** (40 instead of 20). The first is a decision the portfolio makes in a meeting; the second is a change in capacity, cost or quality that the portfolio has to pay for, then maintain. This asymmetry — the queue is cheap to shrink and expensive to out-run — is the argument of §8, §9 and §15, and it is the reason the eight flow accelerators put "**Visualize and Limit WIP**" at **#1** (✅ Portfolio Flow, 7 January 2025).

### 5.3 What the law does *not* say

Honesty about the arithmetic is the difference between a model and a talking point:

- **It does not say cutting WIP is free.** Six months of flow time for the portfolio's own work means six months of context per item. The items currently in progress represent commitments; cutting the load from 120 to 60 means *stopping* 60 items, and SAFe's own guardrail text is about exactly that decision being made honestly: "Ignore sunk costs. Stop significant initiatives if they no longer support the strategy or are not providing the intended value" (✅ Portfolio Flow, accelerator #1).
- **It does not say throughput is constant.** λ is an average over a window; a portfolio that halves WIP and then shrinks each item's size will see λ rise and W fall faster than the law predicts — a good outcome, and the law is not offended by it. Conversely a portfolio that halves WIP by *halving its completion discipline* (bigger batches, fewer completions) has moved λ too, and the arithmetic must be redone.
- **It does not make flow load and flow time independent.** They are the same quantity viewed from two ends; measuring both at one snapshot and reporting them as two separate "health indicators" is double counting.
- **It does not apply to a specific item.** The law is about averages. The item that took 400 days is not a violation of the law; it is what an average of 180 days looks like when the distribution has a tail (§5.4).

### 5.4 Averages hide distributions — and the 85th percentile is the number to promise

Little's Law gives a **mean**. A commitment to a client is not a mean; it is a date, and a date is satisfied only if the *specific* item finishes on or before it. The published SAFe example shows the shape of the problem (✅ Portfolio Flow, 7 January 2025, portfolio epic flow time over two years): **50% of epics under 115 days, 75% under 168 days, 99% under 261 days.** Note what that distribution does to a mean: the median (115) is well below the tail; the p75 is 46% above the median; the p99 is 127% above it. In a distribution like that the mean is a number that *no single epic has*. By the shape of those three quantiles the mean is plausibly in the 130–150 range — **⚠ this guide's inference, not a published figure** — and a promise made at the mean would be missed by roughly a third of epics.

So the rule this guide recommends, and flags as a judgement rather than a SAFe publication:

> **Promise the 85th percentile, staff to the mean, target the median.** The 85th percentile is the date you can put in front of a client or a supervisor with a stated 15% chance of being wrong; the mean is the number you capacity-plan with; the median is the number you try to reduce.

Why 85% and not 95%? Because the tail is where the work of the whole system lives — a 99% commitment obliges the portfolio to carry the capacity that only 1% of items need, forever. This is the same reasoning as the SRE canon's "100% is the wrong reliability target" that [capacity_sizing_guide.md](capacity_sizing_guide.md) §1.3 cross-references: a promise is a budget of risk, and the bank's job is to pick the budget explicitly. **85% is not a SAFe number** (§16); it is this guide's recommendation, consistent with the shape of SAFe's own published distribution, and §16 shows it flagged.

The corollary for the measurement standard: **report the p50, p85 and p95 of flow time, and never the mean alone.** A single "average flow time: 34 days" line on a board slide is the most misleading number a delivery organisation can produce, because it is the only number that is certainly not true of the next item.

---

## 6. Predictability: the ART Predictability Measure

### 6.1 The definition and the formula, at source

Measure and Grow: "Flow predictability measures how well teams, ARTs, and Solution Trains can plan and meet their PI objectives"; "Flow Predictability is measured via the **ART Predictability Measure** ... This measure calculates the **ratio of actual business value delivered in a PI to the planned business value**" (✅ 8 September 2025). Inspect and Adapt, which the Measure and Grow page points to for the calculation, gives the mechanics: "before or during the demo, Business Owners and Agile Teams assess the actual business value of the team's PI objectives to calculate an achievement score. This score is used over time as part of the predictability measure for the ART. This is assessed by **comparing each team's planned versus actual business value**, aiming for a **reliability range of 80-100 percent** to ensure effective planning for the business and stakeholders. **This measure excludes uncommitted objectives from planning but includes them in actual achievements**" (✅ [Inspect and Adapt](https://framework.scaledagile.com/inspect-and-adapt/), Last update 20 March 2026).

Written out, using the sum-of-business-value form the repo already carries (✅ [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) §9.3 and §19: "Sum of business value achieved for PI objectives divided by sum of planned business value", band 80–100%, each objective assigned a business value on a 1–10 scale):

```
ART Predictability Measure = Σ (actual business value of the PI's objectives) ÷ Σ (planned business value of the PI's committed objectives) × 100
```

with the qualifier that the *planned* sum contains committed objectives only, and the *actual* sum includes what was delivered on uncommitted objectives too (✅ Inspect and Adapt). The business-value assignment itself is a Business Owner judgement made "during PI Planning" and reassessed at the I&A (✅; the Product Development Flow assessment instrument carries both statements as maturity assertions: "During PI Planning, Business Owners work with teams to assign business value to each of their PI objectives" and "At the end of the PI, Business Owners assess the actual business value delivered" ✅).

### 6.2 What it measures — the plan, not the value

Three properties follow from that formula, and each is a source of the confusions §11 will deal with:

1. **The denominator is a commitment, not a forecast of benefit.** The planned business value is what the train and its Business Owners agreed the objectives were worth *when they were planned*. Predictability measures the **reliability of the plan**, not the value realised. A train that commits to nothing scores 100% by definition (0 ÷ 0 is undefined, and the practical workaround — a plan with one low-value objective — scores 100% too). A train that commits to three objectives worth 10 each and delivers all three scores 100% on a plan worth 30 business-value points; whether the bank earned a cent is a *different domain* (§2.2), and SAFe puts it there deliberately.
2. **The value scale is a judgement, twice.** Assigned at planning, reassessed at I&A, by the same Business Owners who sit in the train's governance. Two judgements separated by a PI, with no external calibration. That is not a design flaw — there is no external unit of business value to calibrate to — but it means the number is only as stable as the individuals scoring it, and §6.4 uses that.
3. **It is the only metric in the six that is not about the movement of work.** It says nothing about L, λ, W or the mix. A train with 90% predictability and a six-month flow time is telling you its *plan* is stable while its *queue* is enormous (§5.2). Reporting one as a proxy for the other is the most common category error in agile portfolio reporting.

### 6.3 The range — and whether it is sourced

**80–100%.** Sourced twice on the same pass, in the framework's own words, and dated: "**Reliable trains should operate in the 80 – 100 percent range; this allows the business and its stakeholders to plan effectively**" (✅ Measure and Grow, 8 September 2025) and "aiming for a reliability range of 80-100 percent" (✅ Inspect and Adapt, 20 March 2026). The repo's framework sibling carries the same band with the useful addition that "below 80% indicates systemic issues" (⚠ that last gloss is the sibling's phrasing, cross-referenced at [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) §9.3; the band itself is ✅ at source).

What is **not** sourced: any statement that the band is a target *to maximise*, any statement about what to do above 100%, and any published distribution of scores across trains. So the honest framing for a bank is:

- the band is a **published reliability expectation** for a train that intends its plan to be usable;
- the band is **not** a performance grade — 100% is not better than 85% if the plan was padded;
- and one number in the band, with the underlying plan, is a *reliability record*; a single PI's number is a *sample*.

### 6.4 The target-versus-reality problem, as arithmetic

Here is the mechanism the Inspect and Adapt page hands over almost accidentally — *uncommitted objectives are excluded from planning and included in actual achievements* (✅) — worked through on the Cymbal Bank numbers of §15:

| Scenario | Planned (committed) business value | Delivered on committed objectives | Delivered on uncommitted objectives | Predictability as published | Committed-only reading |
|---|---|---|---|---|---|
| A | 80 | 60 | 8 | (60 + 8) ÷ 80 = **85%** — inside the band | 60 ÷ 80 = **75%** — below the band |
| B | 80 | 70 | 20 | (70 + 20) ÷ 80 = **112.5%** — "over-delivered" | 70 ÷ 80 = **87.5%** — inside the band |

Both rows use the published rule (§6.1). Row A is a train that **missed a quarter of its commitments** and still reads 85%, because the work it did not commit to counts in its favour. Row B reads **112.5%** — a number a director will read as "outstanding" — when the truth is 87.5% against a plan that was never stretched. Neither row is fraud; both are the formula working as published. That is the distinction this guide insists on: **the number is a plan-reliability record, and it needs the plan beside it or it is a quotation without a context.**

### 6.5 How a team games it — five moves, all available, none prohibited

1. **Under-commit and load uncommitted objectives.** The verified rule (§6.1) makes uncommitted delivery pure upside; the arithmetic of Row A shows the effect. There is no published instruction against declaring most objectives uncommitted; the mechanism rewards it. This is *the* gaming channel, and it is structural, not behavioural.
2. **Park the hard objective.** Anything that threatens the denominator can be described as uncommitted at planning, or as a stretch target — the framework does not audit the reason.
3. **Score the value after the fact.** The I&A reassessment is a judgement; a team that delivered less than planned and scores the delivered work at a higher "actual value" has not changed the facts, only the second judgement. The two-judgement design is a control only if the second judgement is made blind to the first score and by someone other than the scorer.
4. **Widen the scale, not the work.** If business value is a 1–10 judgement, a train that scores its planned objectives 2 each and then finds 3 in them after delivery moves the ratio without changing the delivery.
5. **Re-baseline the PI.** Dropped objectives are the honest escape hatch (the framework does not require a train to pretend); the dishonest version is dropping them, describing the reasons as "scope changes", and then reporting the recomputed ratio as the original.

The control that actually bites is not a rule against gaming; it is **transparency of the plan** — publishing the committed objectives, their business values, and the uncommitted list beside the score, so that 85% can be read as "85% including eight points of uncommitted upside" rather than as a grade. That is also what makes the number usable by an auditor (§11) and by a supervisor.

---

## 7. Work Item Types and Flow Distribution

### 7.1 The types, at source

Flow distribution is defined by type, and the types the framework names are the ones a value stream actually sees (✅ Measure and Grow, 8 September 2025):

- **New business features** — "the balance of new business Features (or Stories, Capabilities, or Epics) relative to Enabler work";
- **Enabler work** — the vehicle for architecture, infrastructure, exploration and compliance; defined as "backlog items that extend the architectural runway of the solution under development or improve the performance of the development value stream", in **four categories: Exploration, Architecture, Infrastructure, Compliance**, "managed in the appropriate backlog as epics, capabilities, features, or stories" (✅ [Enablers](https://framework.scaledagile.com/enablers/), 24 February 2025);
- **Defects** — "the work to resolve defects and mitigate risks" (✅ Measure and Grow, same sentence);
- **Risks** — the mitigating work, in the same phrase; risks themselves appear as the items that call for mitigation (the sibling guide's §2.3 covers ROAM boards as the risk-visualisation practice — [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md)).

**Technical debt** is not a separate item type in the published flow-distribution list; it is the *reason* enabler work exists: "Too much focus on new business features will leave little capacity for architecture/infrastructure work that addresses various forms of technical debt and enables future value" (✅ Measure and Grow, "Why is this important?" for flow distribution). A bank that wants technical debt as a first-class flow type should tag it as an Enabler of type Architecture or Infrastructure (✅ the taxonomy) rather than invent a sixth type in its reporting — otherwise its distribution will not add up to the framework's list and its auditors will have two vocabularies to reconcile.

**Epic level:** epics are of two kinds — "**Business epics** deliver value directly to the customer. **Enabler epics** enhance the architectural runway" (✅ Epic, 11 March 2025). At the portfolio, the kanban carries "business and enabler epics" (✅ [Portfolio Backlog](https://framework.scaledagile.com/portfolio-backlog/), 11 March 2025) — so the portfolio's flow distribution is a *money* distribution across horizons first (§4.6) and a type distribution second.

**Not verified this pass:** a SAFe-published definition of "defect" (the word appears as a work type in flow distribution and in the team backlog's list of work items, but no dedicated definitional article was read — §17). Teams in a bank will have a defect taxonomy from their ITSM tool anyway; the SAFe-relevant point is only that defects are *a type* in the distribution, not that the distribution defines them.

### 7.2 Measurement: count or weight, and at what cadence

"One simple comparison is to count the number of each type of work item at any point in time. A more accurate measure might consider the size of each work item. Agile Teams may measure flow distribution per iteration, but **PI boundaries are commonly used to calculate this at the ART level and above**" (✅). The two choices matter and should be declared:

- **Count** answers "what is the mix of the work we are holding?" — and is the right instrument for the queue (it matches the unit of Little's Law, §5.2, so it divides into flow time cleanly).
- **Size-weighted** answers "where is the capacity going?" — and is the right instrument for the investment argument, which is why the portfolio's version of the measure is *money* across horizons (✅).

### 7.3 Why the distribution is the diagnostic that flow time is not

The claim of this section: **flow time tells you how fast the queue drains; flow distribution tells you what is in it — and a value stream whose mix is wrong has a problem that no amount of flow-time improvement will fix.**

Consider a payments value stream holding **120 items**, of which the illustrative breakdown is:

| Type | Items | Share |
|---|---|---|
| Features (new business value) | 58 | 48% |
| Defects | 30 | 25% |
| Enablers (architecture / infrastructure) | 20 | 17% |
| Risk mitigation | 6 | 5% |
| Technical debt (tagged as enabler) | 6 | 5% |
| **Total** | **120** | **100%** |

Now change one number: if the same 120 items were **72 unplanned** (defects + risk = 60% of the load), what would the flow metrics show? *Nothing different.* Flow load is still 120. Throughput is still 20 a month. Flow time is still six months. Little's Law is indifferent to the composition of the queue — it is a conservation identity, not a diagnosis (§5.3). The 60%-unplanned portfolio and the 48%-features portfolio have **identical flow-time charts** and are completely different businesses: one is doing planned investment, the other is doing incident response with a roadmap attached. The distribution is the only metric in the six that can tell them apart, and it is the reason the question "why is our flow time six months?" cannot be answered from the flow-time chart.

**What a bad distribution actually predicts.** A 60% unplanned share is not a flow-time problem; it is a *planning* problem that presents as a flow problem:

- the arrivals are not controlled by the portfolio (defects arrive; risks surface), so **flow load is unpredictable** and WIP limits are breached by events rather than by decisions;
- the enabler share is squeezed first (the framework's own warning, ✅), which raises the *future* defect rate — a loop that shows up as flow time two years later;
- **feature flow time is not the customer's experience** — the customer's feature waits behind 72 items it did not ask for;
- and, as §14 will note, the honest conclusion may be that the measurement system is working perfectly and the *quality* system is broken.

**What SAFe sanctions as a target.** "Target capacity allocations for each work type can then be determined to help balance these concerns" (✅). A target *allocation* — a share of capacity, set by the portfolio, per type, over a PI or a year — is the published instrument. It is a target for a **balance**, not for a metric; and the portfolio's version is the investment-horizon allocation (§8.5). This is the one place in the flow-metric family where SAFe invites a number, and it invites the *portfolio* to choose it.

---

## 8. Lean Portfolio Management as Published: Nine Competencies and the Portfolio Backlog

### 8.1 The definition, and the flag on the old article

Lean Portfolio Management's published definition, verbatim: "**Lean Portfolio Management (LPM) aligns strategy and execution by applying Lean and systems thinking approaches to strategy and investment funding, Agile portfolio operations, and governance**" (✅ [LPM Discipline](https://scaledagileframework.com/lean-portfolio-management-discipline), Last update 31 March 2025; the same sentence appears on the superseded SAFe 6.0 LPM article, ✅ read this pass, which now carries the banner "As part of the work to reimagine SAFe and create a framework that is more adaptable to specific business problems and supports individuals and organizations to achieve mastery, we have evolved the way in which we think about competencies. We recommend navigating to the Lean Portfolio Management discipline article").

**Read the banner carefully, because it invalidates a whole genre of citation.** A guide written in 2024 that lists "the six LPM practices" was reading the SAFe 6.0 article, which listed practices. The article now says that framing has been *evolved*, points at the discipline article, and the discipline article is organised as a set of **competencies**, of which it says: "Each competency below describes a set of knowledge, skills, and techniques required to achieve mastery in an area of Lean Portfolio Management ... Together, the competencies represent the most up-to-date understanding of the LPM discipline. However, over time, as new ways of working emerge, the competencies themselves will evolve" (✅). **This guide therefore does not print a six-practice list.** What the old list said cannot be retrieved any more (§17), and printing it from memory would be exactly the failure the banner was written about.

### 8.2 The nine competencies, as published (✅)

In the order the page lists them, with the page's own "business problem" gloss:

- **Released (linked on the page):** Organizing Portfolios · Validating Investment Opportunities · Enabling Agility with Enterprise Architecture · Managing a Balanced Portfolio · Transitioning to Value Stream Funding · Lean-Agile Procurement (marked Community Contribution).
- **Listed without a link (⚠ read as the greyed-out, not-yet-released set — §17, item 8):** Formulating Portfolio Strategy · Measuring Portfolio Performance · Operating a Portfolio.
- **The page's own "business problem" glosses**, which are the useful part: "We struggle to execute our desired strategy across the existing portfolio structures" (Organizing Portfolios); "We often make investment decisions that lead to unrealized value and wasted effort" (Validating Investment Opportunities); "Our traditional approach to funding prevents us from being responsive to opportunities" (Transitioning to Value Stream Funding); and, for the not-yet-released **Measuring Portfolio Performance**, "We struggle to measure and report the value of our portfolio investments over time".

The page's own note on availability: "the competencies will be released in small batches. All those with a 'blue box' are currently available, with the remaining 'greyed out' competencies to be released incrementally" (✅). **⚠ Inference, marked as such:** the six competencies that carry links are the released ones and the last three are the greyed ones — the fetched text cannot show a CSS class, so this reading rests on link presence only. What matters for a bank's measurement programme is the **eighth competency, "Measuring Portfolio Performance"** ("We struggle to measure and report the value of our portfolio investments over time"): as of 26 December 2026 it is listed, named, and not yet released on the page read. That is the honest state of the framework: the measurement discipline inside LPM is itself announced as a competency not yet published. §17 records it.

### 8.3 Portfolio Leadership, the VMO, and the two events that decide the money

Verified from the discipline article: "Portfolio Leadership is responsible for formulating and communicating a portfolio strategy that aligns with the broader organizational strategy", maintaining "a portfolio vision and portfolio roadmap", and the portfolio "is organized around a collection of value streams"; "**The available portfolio budget is directly allocated to these value streams rather than the traditional approach of project-based funding. This ensures that each value stream has the flexibility to prioritize, ensuring they are always delivering the most important work**" (✅). "The **Value Management Office (VMO)** is accountable for the portfolio's governance and day-to-day operations, including the provision of reporting and up-to-date insights" (✅). The Enterprise Architect holds "the portfolio's technology vision, strategy, and roadmap" (✅).

The decision cadence is published: "**Strategic Portfolio Review**: ... focuses on achieving and advancing the portfolio vision ... typically held on a quarterly cadence, at least one month before the next PI Planning event"; "**Portfolio Sync**: ... provides visibility into how well the portfolio is progressing toward meeting its objectives ... generally held monthly and may be replaced with the strategic portfolio review on a given month" (✅). And the governance rule that is the one to quote at a bank: "Each portfolio establishes **the minimum metrics** necessary for tracking outcomes and evaluating its performance. This is typically achieved through the combination of OKRs (Objectives and Key Results) and Key Performance Indicators (KPIs). Progress against these outcomes is regularly evaluated, at least every quarter, alongside financial data and decisions made about continued investments or potential changes in strategy" (✅). *Minimum* metrics — not a dashboard, not a maturity score.

### 8.4 The portfolio backlog, the portfolio Kanban, and the epic hypothesis

"The **Portfolio Backlog** is a Kanban system that is used to capture and manage the business and enabler epics intended to create and evolve the portfolio's products, services, and solutions"; "Backlog refinement activities often occur during the Portfolio Sync and the Strategic Portfolio Review events" (✅ [Portfolio Backlog](https://framework.scaledagile.com/portfolio-backlog/), 11 March 2025). Its flow is the eight accelerators applied to epics (✅ Portfolio Flow): **Visualize and limit WIP; Address bottlenecks; Minimize handoffs and dependencies; Get faster feedback; Work in smaller batches; Reduce queue lengths; Optimize time in 'the zone'; Remediate legacy policies and practices.** The list itself is the best short statement of what a bank's portfolio backlog is for, and accelerator #1's "what to watch out for" list is the audit checklist: "the portfolio Kanban becomes a central intake for all work, not just new epics that exceed the Lean budget guardrails"; "**funding projects instead of value streams**" (✅).

An **epic** is "a significant solution development initiative", in two kinds — business epics and enabler epics (✅ Epic, 11 March 2025). The **epic hypothesis statement** is a template: "Figure 2 provides an epic hypothesis statement template for capturing, organizing, and communicating critical information about an epic" (✅), downloadable as a Word template. The page prints the template as a figure rather than as text, so this guide does **not** reproduce its fields (§17). What is verified is what the template is *for*: "Since epics are some of the most significant business investments, stakeholders must agree on their intent and definition" (✅) — the hypothesis is the statement that will later be *proved or disproved*, which is what makes the MVP meaningful.

### 8.5 The lean business case, and the MVP with its own budget

"The analysis of an epic leads to a **Lean business case**" (✅), downloadable as a two-page template, which "Portfolio Leadership reviews ... to make a go/no-go decision for the epic. Once approved, epics move to the 'ready' state of the portfolio Kanban. When capacity and budget become available from the ARTs, the epic is pulled into implementation" (✅). The framework's own framing of why it is *lean* is in the value-stream KPI article's contrast: value stream KPIs are "clear targets for expected outcomes rather than identifying and managing the projects (or tasks) needed to achieve the results" (✅ [Value Stream KPIs](https://framework.scaledagile.com/value-stream-kpis/)), and the LPM discipline article adds that "traditional metrics such as profit and loss (P&L) and return on investment (ROI) often yield insights too late. Instead, using **leading indicators** that measure early outcomes is essential" (✅). For the full-weight version of the artifact this replaces, see [../management/business_case_development_guide.md](../management/business_case_development_guide.md).

The **MVP** is where the money becomes arithmetic: "In SAFe, an MVP is an early and minimal version of a new product or solution to prove or disprove the epic's hypothesis"; "The Epic Owner determines the MVP's budget with other stakeholders. The amount should be enough to prove or disprove the MVP's hypothesis. **After approval, the value stream cannot spend more than the defined cost to build and evaluate the MVP.** If the value stream learns that costs will exceed the estimate discussed during epic implementation, this must be raised with Portfolio Leadership beforehand"; and the loop runs "until a data-driven result is obtained or the teams consume the entire MVP budget" (✅ all, Epic, 11 March 2025). If the hypothesis is true the epic "enters the persevere state" and the Epic Owner splits it into features or capabilities; if false, "Epic Owners can decide to pivot by creating a new epic for LPM review. Or, they can drop the initiative" (✅).

**This is a funding instrument, not a procurement process**, and §9.3 will use it: the MVP budget is a *small, ring-fenced, explicitly expendable* sum whose stated purpose is to be spent and possibly yield nothing. That is the opposite of the capitalisable project, and it is why a value-stream funding model and a project-accounting ledger cannot be the same ledger.

### 8.6 Estimating and forecasting: the three inputs

The one published *calculation* in the funding half (✅ Epic, 11 March 2025): to forecast an epic's duration the portfolio needs

1. **the epic's estimated size in story points** for each affected ART (derived by T-shirt sizing, replacing the cost range with a point range);
2. **the historical velocity of the impacted ARTs**; and
3. **the percent capacity allocation** the ARTs can dedicate to the epic, "typically ... from negotiations between Product and Solution Management, Epic Owners, and Portfolio Leadership".

Published worked example: an enabler epic across three ARTs; ART 1 sizes it at 2,000–2,500 points; Product Management allocates 40% of capacity; ART 1's historical velocity is 1,000 points per PI → "ART 1 forecasts between five to seven PIs" (✅). The arithmetic, checked: 2,000 ÷ 400 = 5.0; 2,500 ÷ 400 = 6.25. The page's own answer is a range with a conservative upper bound (⚠ the rounding is not explained on the page). Note what is *absent* from the three inputs: **no WIP term**. The forecast is capacity-based, which is the framework telling you that the epic duration it publishes is a calculation about *capacity*, while the flow time of an epic is a calculation about *queue* (§5.2, §15). A portfolio that plans epics with this formula and measures them with Little's Law will get two different numbers and should expect to.

### 8.7 Investment horizons and participatory budgeting

**Horizons** (✅ Lean Budgets, 13 October 2023, "adapted partly from the McKinsey model"): **Horizon 3 — Evaluating**, "investigating new potential opportunities for profitable growth ... typically within 3-5 years"; **Horizon 2 — Emerging**, "anticipated to provide a profitable return within 1-2 years"; **Horizon 1** — the desired state, split into **Investing** and **Extracting**; **Horizon 0 — Retiring**, "the investment needed to decommission a deployed solution, which frees the budget for more promising investments". "Value stream leaders must learn to manage all four horizons simultaneously" (✅). The discipline article carries the same model and adds the failure mode: "a value stream solely focused on a Horizon 1 solution may be under-investing in future solution innovations, creating long-term risk" (✅, 31 March 2025).

**Participatory budgeting (PB)** is "an LPM event in which stakeholders decide how to invest the portfolio's budget across solutions and epics" (✅ Lean Budgets). Verified mechanics: "Stakeholders are organized into **groups of five to eight people**"; "Each participant gets the list of solutions and epics, the amount of investment funding requested by the value streams, and an equal portion of the total portfolio budget. For example, consider a portfolio with **total requested investment funding of 46M and an allocation of 40M. A forum of five participants would allocate 8M to each participant**"; "solutions and epics should generally be fully funded to be considered for actual funding when the forum is complete"; "partially funded solutions and epics are candidates for termination"; and "participants from different value streams must collaboratively pool their budgets to support initiatives that no single value stream can fund" (✅ all).

The arithmetic of that published example is worth printing, because it is the whole economics of a portfolio in one division: **40M ÷ 5 = 8M each, against 46M requested — a shortfall of 46 − 40 = 6M, which is exactly the 13% of the portfolio that must be either pooled, cut or explicitly deferred.** Every PB forum in a bank is that conversation with the bank's own numbers; §15.6 runs it on Cymbal's.

### 8.8 Guardrails — the thing that makes decentralised funding safe

"**Lean Budget Guardrails** define a portfolio's spending policies, guidelines, and practices. Like any good governance, guardrails enable increasing autonomy of teams" (✅ Lean Budgets); the discipline article's formulation: "Lean budgets provide funding for value streams aligned with the business strategy and current strategic themes. Guardrails support these budgets by providing governance and spending policies and practices" (✅). Two verified guardrail instances from the pages read: the **epic threshold** ("Ensure that only significant initiatives above the epic threshold guardrail enter the portfolio Kanban" — ✅ Portfolio Flow, accelerator #1) and the **investment horizon** allocation ("the portfolio budget guardrails constrain these investment choices" — ✅ Lean Budgets). What is not published on the pages read is a list of specific guardrail thresholds or a template set of spending limits — a bank writes its own, and a bank that writes none has funded value streams and abolished financial control in the same motion.

---

## 9. Funding a Value Stream, Not a Project

### 9.1 What the framework actually says

✅ Lean Budgets, 13 October 2023, definition: "**Lean Budgets is a financial governance approach that funds value streams instead of projects, accelerating value delivery and reducing the overhead and costs associated with traditional project cost accounting.**" Its three steps (verified): **1. Funding value streams, not projects** ("The portfolio budget funds a set of Development Value Streams. Each delivers one or more business solutions and is given a budget for its value stream"); **2. Guiding investments by horizon**; **3. Applying participatory budgeting**. Its benefits list (verified): empowers local content authority; improves transparency ("offers clarity of spending through value stream budgets"); better visibility of epics and enablers; improves productivity of knowledge workers; self-organization; better management of budgets. And the operational consequence that makes value-stream budgets *different in kind*: "In most cases, the expenses for a PI are **fixed or easy to forecast** ... features that take longer than expected **do not** change the budget. As a result, all stakeholders know the anticipated spending for the upcoming period, regardless of the features implemented" (✅). The discipline article adds the trade-off: "This new funding model allows the enterprise to **eliminate or reduce** the need for traditional project-based funding and cost accounting, reducing friction, delays, and overhead" (✅). Note *reduce* — the framework does not claim to abolish cost accounting.

The mechanism's own statement of the problem it solves is a list of project-accounting failures (✅ Lean Budgets): slow complicated budgeting across cost centres; "less accuracy in decision-making" because decisions are forced early "in the 'cone of uncertainty'"; temporary teams lowering performance; waiting on specialists; and "**Full resource utilization is favored over a fast flow of value**" — with the Reinertsen and Adler citations quoted in §13.1. A bank's finance function will recognise the first item immediately, because it is describing their budget process.

### 9.2 What the framework does not say — verified as an absence, then reasoned

**Verified absence:** the words *capitalise/capitalize/capitalisation/capitalization* do not appear anywhere in the pages retrieved this pass (Measure and Grow, LPM Discipline, LPM article, Lean Budgets, Epic, Portfolio Flow, Enablers, Team Backlog, Portfolio Backlog, Value Stream KPIs, Development Value Streams, Principle #6, Inspect and Adapt — searched in full). Nor does a cost-centre model, an allocation-key method, a statutory-reporting treatment or a discussion of the annual budget cycle. The framework names *cost accounting* as the thing being reduced and stops. Everything in §9.3 is therefore **this guide's reasoning, flagged ⚠**, not SAFe doctrine.

### 9.3 The four questions a bank's finance function will ask, and why SAFe cannot answer them

**1. "What do we capitalise?"** In a project-funded model the capitalisation unit is the project: the spend on the asset under construction, the boundary where the asset starts earning, the amortisation period. In a value-stream-funded model there is **no project boundary** — there is a standing team, a standing budget, and a parade of epics and MVPs. A bank must decide what the capitalisable unit is: a release? an epic? a capitalised envelope inside the value-stream budget? Each choice is defensible; none is in the framework. Two facts from the framework bear on it:

- The **MVP budget** is defined as a cost "to build and evaluate the MVP", spent to prove or disprove a hypothesis, capped and forfeitable (✅ §8.5) — money that may produce *no asset at all*. It is the clearest case for expensing in the whole value-stream model, and it is a good argument that a value-stream budget is structurally an opex instrument with a capitalisable component inside it rather than a project in disguise.
- **Value stream budgets are adjusted dynamically** (✅ the LPM discipline article's shift table says it twice, against "fund projects and project-cost accounting"). A budget that is adjusted dynamically is a *run-rate* allocation; a capitalised asset is a fixed-priced construction. Reconciling the two is an accounting-policy decision.

**2. "Which cost centre owns the line?"** The existing ledger is organised by function or cost centre; a value stream crosses them (the Lean Budgets article's Figure 3 is precisely a picture of four cost centres each contributing budget and people to one project ✅). A value-stream budget is therefore a **matrix view of the existing ledger**, not a replacement for it: the general ledger keeps the cost centres, the value stream becomes a *dimension*. Who signs for the value-stream budget (Portfolio Leadership, per the discipline article ✅) and who holds the statutory cost-centre accountability (the functional head) are two different roles, and no page read reconciles them.

**3. "Our budget cycle is annual and the framework wants dynamic."** The published shift is explicit: "Big up-front, top-down, annual planning and budgeting" → "Value stream budgets are adjusted dynamically" (✅ two rows of the LPM discipline shift table, both reading the same on the page). A bank runs an annual cycle with quarterly reforecast at best. The reconciled practice (⚠ this guide's suggestion) is to fix the **envelope** annually and let the **allocation inside the envelope** move at PB/Strategic Portfolio Review cadence — which is exactly what PB's mechanics already assume (a pool, allocated by a forum, ✅ §8.7).

**4. "How do we allocate shared cost?"** ARTs and value streams share platforms, shared services, and specialists. The framework's own answer to shared capacity is *not* an allocation key: it is "participants from different value streams must collaboratively pool their budgets to support initiatives that no single value stream can fund" (✅). That is a governance answer (negotiation in a forum) to a question an accountant answers with a key (headcount, transaction volume, licence counts). Both can coexist; the PB forum's decisions are the *funding* decision, the allocation key is the *reporting* decision, and they will differ, which must be said out loud rather than discovered at year end.

---

## 10. Value Streams: the Boundary That Makes the Numbers Real

### 10.1 The two kinds, at source

"A **Development Value Stream** is the sequence of activities needed to convert a business hypothesis into a digitally-enabled solution that delivers customer value" (✅ [Development Value Streams](https://scaledagileframework.com/value-streams/), Last Update 10 March 2025). And the pair: "Two types of value streams are described in SAFe. **Development value streams (DVS)** ... the sequence of activities to develop and support the products and solutions used by operational value streams (OVS). Each DVS comprises one or more Agile Release Trains (ARTs). **Operational value streams (OVS)** describe the activities that deliver a product or service to a customer. Examples include fulfilling an order, admitting and treating a medical patient, **providing a loan**, or delivering a service" (✅ same page, read 26 December 2026).

That "providing a loan" is a useful gift for a bank: it is SAFe's own example of an OVS, and it makes the boundary concrete. A bank's lending process — application, credit decision, offer, drawdown, servicing — is an **operational** value stream; the transformation or build that creates and maintains the systems behind it is a **development** value stream. The measurement consequences follow:

| | Operational value stream | Development value stream |
|---|---|---|
| What flows | The customer's transaction / the case | The hypothesis / the work item |
| The customer | External (or internal) customer | The OVS it supports |
| The flow metric that fits | end-to-end process time, the customer's elapsed time | flow time (ideation → production), flow load, flow velocity |
| Who owns it in SAFe | the enterprise's process | a portfolio; one or more ARTs per DVS (✅) |
| The map | the process map | the value stream map that flow efficiency needs (✅ §4.5) |

The DVS article's remaining sections — "Why organize people into development value streams?", "How is a value stream measured to improve its flow?", "What is the relationship between development and operational value streams?" — are excerpt-gated on the page read (only their headings are exposed, ✅), so this guide does not claim their content; §17 records the gap. What the page does carry in the open is the key takeaway "**Value stream mapping can be used to measure and improve flow**" (✅) and the framing "the value stream concept is essential to Lean thinking and SAFe", tied to Principle #10 "Organizing around value" (✅).

### 10.2 The boundary, and the four things it fixes

A value stream boundary is a **scope declaration** with four consequences:

1. **It fixes the denominator of flow time.** Flow time is defined on "the interval needed for all the steps in a defined workflow" (✅ Portfolio Flow) — so the boundary *is* the definition of the workflow. Two banks can both report "flow time 180 days" and mean two different things: one from the idea to production, one from ticket creation to release. The first is the framework's default; the second is the delivered-IT duration. Publish which.
2. **It fixes the unit of funding.** "The available portfolio budget is directly allocated to these value streams" (✅ LPM Discipline) — a budget line needs a boundary; a value stream with a fuzzy boundary cannot be a budget.
3. **It fixes the unit of measurement responsibility.** A flow metric reported "for the bank" is an average over value streams with different item types and sizes; the same metric reported per value stream is comparable to itself over time. The framework's own answer to cross-level reading is that the metrics apply at every level (✅ §2.2) — which is only useful if the levels are *the same kind of boundary*, i.e., if the portfolio's value-stream boundaries are the ones the ARTs report inside.
4. **It is where the measurement has to end.** SAFe's portfolio flow time ends at "no longer a portfolio concern" even though "implementation is complete" may be later (✅ §4.2). That is the framework admitting openly that the boundary is a **management decision about what is inside the flow** — and once it is a decision, it must be documented.

### 10.3 A value stream's funding and measurement, put together

For a bank, one value stream has three numbers attached, from three different parts of the framework:

- **Its budget** — the standing allocation that "funds value streams instead of projects" (✅ Lean Budgets), reallocated through participatory budgeting (✅ §8.7) inside the guardrails (✅ §8.8), with the envelope constrained by the investment-horizon balance (✅ §8.7).
- **Its KPIs** — "**Value Stream Key Performance Indicators (KPIs) are the quantifiable measures used to evaluate how a value stream performs against its business objectives**" (✅ [Value Stream KPIs](https://framework.scaledagile.com/value-stream-kpis/)); the article's point is that these close the loop from strategic themes "through the Lean Budgeting process", through epics, to "business outcomes created by portfolio investments in Development Value Streams" (✅). These are **outcome** metrics, in the outcomes domain (§2.2) — the framework keeps them deliberately apart from the flow metrics.
- **Its flow** — the six of §4, reported at the value stream's boundary, plus the portfolio-level version of each (flow distribution in particular is *money* at portfolio level: the allocation across horizons, ✅ §4.6).

The separation is the point: **money is allocated to the value stream; flow is measured in it; outcomes are measured for it.** A bank that tries to combine the three into one "value stream health score" has invented something the framework does not publish, and §13.6 says why the invention is dangerous.

### 10.4 Why the value stream map is a measurement instrument first

Almost every guide treats the value stream map as a workshop — a poster of steps and wait times, drawn on a flipchart and photographed. In this framework it is closer to a **calibration device**, because two of the six flow metrics cannot exist without it:

- **Flow efficiency** requires that "the teams, trains, and value streams must clearly understand what the flow is in their case and what steps it passes through. This understanding is achieved with the help of Value Stream Mapping — a process of identifying workflow steps and delays in a system" (✅ Measure and Grow). Active time ÷ flow time is not computable until somebody has *declared* which steps count as active work; that declaration is the map.
- **%C&A** (percent complete and accurate) — the framework's DORA note names it as the value stream map's per-step quality measure: "When creating a value stream map to measure flow efficiency, this is captured in the percent complete and accurate (%C&A) metric for each step i.e. **the percentage of work that the next step can process without needing rework**. High rates of change failure contribute significantly to low flow efficiency" (✅ Measure and Grow, Note on DORA Metrics). Read that sentence twice in a bank: a payments change whose %C&A at the deployment step is 70% means 30% of what arrives needs rework, which is a *rework load* that shows up in flow load and therefore in flow time by Little's Law (§5.2) — the map is how you see the rework that the flow chart hides.

So the sequence in a bank should be:

1. **Map the value stream** with steps, queues and %C&A — a measurement activity, run by the people who own the steps.
2. **Declare the boundary** (start state and done state) in writing, per metric.
3. **Instrument the states** in the tracker to match the map (§12) — the map's steps become the workflow's states.
4. **Compute flow efficiency and %C&A** from the map's declarations plus the tracker's timestamps.
5. **Re-derive Little's Law's three quantities** at that boundary and check them against the mean you are reporting — if L ÷ λ ≠ reported mean flow time, either the window is not stationary or the boundary definitions disagree, and one of them is wrong.

That last step is the cheapest audit the guidance has: the arithmetic either closes or it does not. It costs a division.

---

## 11. What a Regulated Bank's Evidence Looks Like

**A necessary caveat first:** in this pass, no supervisory publication was read that speaks to SAFe, to PI commitments, or to agile measurement. This section is therefore the **banking reasoning** of an architect who has read this framework, cross-referenced to the repo's regulatory guides ([../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md), [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md)) — not a claim about what any supervisor has said (⚠, and §17 records it). What *is* verified is the framework's own evidence surface, which is the part an auditor will actually be handed.

### 11.1 The framework's evidence surface, item by item

Every element of a SAFe measurement system leaves an artefact trail. Here is the list, with what each proves and who the framework says signs it (all ✅ from the pages cited earlier):

| Artefact | What it proves | Who owns it (per the pages read) |
|---|---|---|
| **Committed and uncommitted PI objectives, with business values** | What the train said it would do, and what it said the work was worth — *before* the PI | Teams, with Business Owners assigning business value (✅ Inspect and Adapt) |
| **The achievement score per team per PI** | The actual business value, assessed after the PI | Business Owners and Agile Teams (✅ I&A) |
| **The ART Predictability Measure over time** | Whether the plan was reliable, PI after PI | RTE gathers and presents it at I&A (✅ I&A, Part 2) |
| **Flow time histogram / scatter; CFD of flow load** | The flow's shape and the queue's size at the declared boundary | The value stream / portfolio (✅ Measure and Grow, Portfolio Flow) |
| **The value stream map, per-step %C&A** | Which steps create the wait and the rework | The value stream (✅ Measure and Grow, note on DORA metrics) |
| **The epic hypothesis statement, lean business case, MVP result** | What the bank funded, on what hypothesis, for how much, and what it learned | Epic Owner; Portfolio Leadership go/no-go (✅ Epic) |
| **The portfolio Kanban states and the participatory budgeting results** | How the money was reallocated, by whom, against which guardrails | Portfolio Leadership, VMO (✅ LPM Discipline, Lean Budgets) |
| **Strategic Portfolio Review and Portfolio Sync records** | The quarterly and monthly decision cadence | Portfolio Leadership, VMO (✅ LPM Discipline) |
| **Value stream KPIs, OKRs and their quarterly evaluation** | Whether the investment produced the outcome | Portfolio Leadership with business partners (✅ Measure and Grow, LPM Discipline) |

That is a genuinely auditable set — **because every one of those items is a dated, attributed, before-and-after record rather than a status colour.** The contrast with a "velocity chart and a RAG status" pack is the whole argument of this guide.

### 11.2 Audit: what an auditor asks that the predictability number cannot answer

An internal auditor (and an external one, and a supervisor's reviewer) will ask four questions in roughly this order:

1. **Who approved this commitment, at what level, and against what authority?** The predictability measure records *that* a train committed and whether it delivered; it does not record whether the commitment was within the authority of the people who made it. In a bank, "we committed to a PI objective" and "the bank committed to a regulator" are different approvals held by different people. The framework's own answer is a delegation: Business Owners align the ART to the portfolio strategy, and Portfolio Leadership holds the budget (✅ LPM Discipline, Epic). Document the delegation limit — it is the guardrail (§8.8) that replaces the business-case gate.
2. **What changed between the plan and the result, and who authorised it?** A PI objective that moved from committed to uncommitted mid-PI is invisible in the final ratio (§6.1 counts the final state only). The evidence needed is the **change record**, not the score: what was dropped, when, by whom, why. This is the single most valuable control a bank can add on top of the framework, because it closes the gaming channel of §6.5.
3. **Is the value assessment independent?** The "business value" is a 1–10 judgement by Business Owners, twice (§6.2). A bank's audit function will want the *second* assessment made by someone who did not make the first, or at least with the first visible to them in writing and a stated reason for any change. Without that, the predictability number is a self-assessment wearing a metric's clothes.
4. **Is the flow data the tracker's data, or a spreadsheet's?** The answer determines whether flow time is evidence or opinion (§12).

### 11.3 The regulator's view of a "committed" PI

Here is the tension this guide was asked to name, and it is a real one, not a rhetorical one.

In SAFe, a **commitment** is a *plan statement*: the committed PI objectives, scoped to one PI, made by a train that has been given the authority to make them (✅ the whole of §6 and the LPM delegation). The framework's own instrument for judging it is **reliability** — 80–100% is the range it says a "reliable train" operates in (✅). The measure is designed to be *read by the business as a planning input*: "this allows the business and its stakeholders to plan effectively" (✅).

In a regulated bank, a **commitment** is very often a *legal or contractual* statement: a date promised to a client, a remediation date promised to a supervisor, a regulatory change deadline. It is made by the bank, at the bank's risk, with consequences that no PI boundary contains.

**The two cannot be the same word in the same report.** If a PI commitment is read as a contractual commitment:

- **Predictability becomes a liability metric.** 85% reliability, internally a healthy planning number, becomes "15% of the bank's commitments to its supervisor were missed". The number that the framework publishes as a sign of *health* reads, to a supervisor, as a *failure rate* — because 80–100% reliability means 0–20% misses, and a supervisor's frame has no tolerance band for a commitment.
- **The gaming channel becomes a supervisory risk.** The verified rule that uncommitted objectives count in the actuals but not in the plan (§6.1) means a train can improve its reported predictability by *declaring more work uncommitted* — which is precisely the manoeuvre a bank must not be able to make against a remediation commitment. Row A of §6.4 is 85% reported and 75% delivered; put that in front of a supervisor and the framework's own formula has produced a misleading number.
- **The incentives invert.** A bank that must never miss a promised date will (rationally) promise fewer dates and pad them — and then its flow metrics will improve while its commitments get softer. Predictability stays in band; the bank's actual responsiveness falls. That is the anti-pattern of §13.2 arriving at the level of regulatory strategy.

**What resolves it (⚠ this guide's recommendation, not SAFe doctrine):** keep the two vocabularies apart and map them explicitly.

- **Reserve "commitment" for the bank's external promises**, and manage those as risk items with their own governance (the ERM frame: [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md)).
- **Call the PI's committed objectives what they are — a plan** — and report *predictability* to the board as a **planning-quality indicator**, never as a compliance percentage. Say "the train delivered 85% of the business value it planned, including uncommitted work" and put the committed-only number beside it (§6.4).
- **Report the flow metrics, not the commitment, as the client-facing evidence.** A bank asked "how long will this take?" should answer with a percentile from the value stream's own distribution (§5.4) — the promise is a forecast with a stated miss budget, not a commitment the bank cannot keep by arithmetic alone.
- **Reconcile the calendars in writing.** The Strategic Portfolio Review is published as quarterly, "at least one month before the next PI Planning event" (✅); a bank's board pack runs on its own quarterly cycle. The two have to be sequenced deliberately or the board will always be reading a stale plan — a calendar problem, not a measurement problem, and cheap to fix.

### 11.4 What the board should see, in one table

| Board question | The metric that answers it | The metric that does *not* | Cadence (per the framework) |
|---|---|---|---|
| Is the bank delivering the value it said it would? | value stream KPIs / OKR key results, and the planning-quality number beside them | velocity, story points | quarterly (✅ "at least every quarter") |
| Is the investment balanced? | flow distribution of funding across horizons | "number of epics delivered" | at SPR / PB (✅) |
| How long does the bank take? | flow time (p50/p85/p95) at the declared boundary | average, mean, velocity | PI boundaries (✅) |
| Is the queue too big? | flow load and its trend | utilisation | per PI (✅) |
| Is the plan reliable? | predictability, with committed-only reading and the change record | predictability alone | per PI at I&A (✅) |
| Are we building the right things? | outcomes domain — this is *not* a flow metric (§14.6) | any of the six | quarterly |

The last row is the one a board will press hardest on, and §14.6 is where this guide concedes it.

---

## 12. Instrumentation: Where the Numbers Come From

**Flag on this section:** SAFe publishes the six metrics and their definitions; it does **not** publish a workflow state model, a field specification, or a data-quality standard for any of them (nothing of the kind appears on the pages read). Everything below is ⚠ **implementation guidance** — the engineering discipline an architect applies so that the published definitions (§4) can actually be computed. Where it touches the framework's own wording, that is marked ✅.

### 12.1 The five numbers and the six fields they need

| Metric | What the tracker must record |
|---|---|
| **Flow time** | The timestamp of entry into the declared *start* state and the timestamp of entry into the declared *done* state, per item — a **state-transition history**, not a current-state field |
| **Flow load** | The count of items whose *current* state is any state declared inside the flow (excluding *done*, per Portfolio Flow's CFD ✅) |
| **Flow velocity** | The count of items entering the *done* state in a period (or the sum of their story points, if that unit is declared) |
| **Flow efficiency** | Active/waiting classification **per state** (from the value stream map ✅ §10.4) plus the per-state time stamps — or a manual active-time record |
| **Flow distribution** | A **type** field (feature / enabler / defect / risk / tech debt), ideally an enabler *category* too (Exploration, Architecture, Infrastructure, Compliance ✅), assigned once and not re-typed for reporting |

The asymmetry in that table is the whole instrumentation problem: **four of the six need a history; two need a judgement.** A tracker that stores only "last updated" gives you none of the history, and a tracker with a wide "in progress" column gives you a flow load that no honest person can compare to last quarter's.

### 12.2 The two definitions that must be in writing

1. **Started.** Not "created", not "ticketed", not "assigned". Started is the state at the top of the flow you declared — and the framework's own default is *ideation*, which is generally *before* the tracker exists. A bank must pick one and publish it: *ideation* (measured from a demand-intake record — the honest one, and the one that shows the real number), or *accepted into the ART backlog* (measurable from the tracker, and the number the ART can act on). Both are defensible; a mixture of the two, chosen per report, is not.
2. **Finished.** For a development value stream the framework's default is *production*; at the portfolio it is *no longer a portfolio concern* — explicitly "not implementation complete" (✅ §4.2). In a bank "production" needs a precise meaning: deployed and available to users? deployed behind a feature flag? released to the target segment? Each answer changes the number by weeks of "done-but-dark" time. Say which, and never change it without a note on the chart.

And the third definition, which the framework implies but never states: **which states are *inside* the flow** — because that is the set flow load counts and the interval flow time spans.

### 12.3 The state model, and why the CFD is its picture

A minimum viable state model for a bank's value stream, consistent with the framework's definitions:

```
[Demand / Intake] → [Reviewing] → [Analysing] → [Ready] → [In progress] → [Verification] → [Done] → [Released]
     (outside?)         └────────── flow time spans these ──────────┘     (done)  (done for the tracker,
                                                                                  possibly not yet 'production')
```

Three rules that make it computable:

- **`Done` is where the clock stops and the item leaves the load.** Portfolio Flow's CFD excludes "done" from the current flow load (✅). Every state the bank calls done must be one state, or the throughput count is not comparable over time.
- **`Blocked` is a flag, not a state.** If "blocked" is a column, items teleport out of the load while remaining in the system, and flow load falls exactly when the value stream is in trouble. (This guide's recommendation ⚠; the framework does not address it.)
- **The CFD is the instrument, and its shape is the audit.** A CFD whose departure curve is stair-stepped at PI boundaries is telling you the bank batch-releases; a CFD whose vertical distance is growing is the leading indicator the framework names ("Increasing flow load is often a leading indicator of excess work in process" ✅). Plot the CFD from the state history; if you cannot, you cannot compute the metrics either.

### 12.4 The data-quality problem that makes flow metrics wrong before they are misleading

There is a sequence here that matters, because the two failures are different and only one of them is obvious.

**Stage 1 — the numbers are wrong.** The state history does not reflect reality: items created directly in "in progress" (so their flow time is short by exactly the waiting time they never recorded); bulk state changes at a PI boundary (so every item appears to have started and finished in the same fortnight); items completed in the real world but closed in the tracker later (a deployment lag); items that were never started but sit in "ready" for a year (load overstated); duplicate items; test items; re-typed items that move from feature to defect mid-flight. At Stage 1 the metrics are simply false, and the fix is engineering: transition history, a workflow that cannot skip states, no bulk edits, and a reconciliation.

**Stage 2 — the numbers are right and misleading.** A tracker can be perfectly accurate about the wrong boundary: flow time from "in progress" to "done" (excluding the whole review and analysis queue) is a real, correctly-computed number that is **not the framework's flow time** (§4.2). Flow efficiency computed without a declared active/waiting split is a correctly-divided meaningless fraction. Flow velocity in story points summed across two teams is an accurate sum of two different units (§3.1). Predictability computed at the team level and averaged across an ART is an average of judgements (§6.2). **Nothing about Stage 2 looks like a data problem**, which is why it survives longest and why §12.5's reconciliation — L ÷ λ versus the reported mean — is the check that catches it.

**Stage 2 is the normal condition of a bank's first two years of flow measurement.** The framework's own fourth success factor is this failure in advance (§2.6: "the train may be reporting improvements in the flow of work but struggling to get any real value out of the door"). The honest answer is not to stop measuring; it is to publish the boundary with the metric, which is what the definitions in §4.2–§4.7 are for.

### 12.5 Five checks that cost an hour and find most of it

| Check | What it detects |
|---|---|
| **L ÷ λ against the reported mean flow time** — at the same boundary and window (§10.4 step 5) | Boundary and state-history disagreement; non-stationary window |
| **The flow-time histogram for spikes at PI boundaries** | Bulk state changes and batch acceptance — the most common data artefact in SAFe tooling |
| **A sample of 20 items walked back to a real date** (a deployment record, a change ticket, an email) | Whether the tracker's timestamps are the events' timestamps |
| **Count of items created directly in an in-progress state** | The missing-queue problem — where flow time is silently shortened |
| **Distribution of flow time by type, not just overall** | Whether the "average" is a blend of defect-hours and feature-months that describes neither (§7.3) |

The first check is the one to run before anyone presents to a board: **if 120 ÷ 20 is not the number on the slide, the slide is not describing the value stream.** That closes the loop with §5, and it is the whole reason this guide treats the arithmetic first and the tooling second.

---

## 13. Anti-Patterns

Six patterns, each with its mechanism, its symptom, and what the framework actually says. The order is roughly by frequency in a bank.

### 13.1 Utilisation — "busy is work in progress"

**The pattern.** Teams are staffed to 100%, people appear on multiple value streams, there is no queue and no slack, and the portfolio reports "no capacity available" as the reason nothing is starting.

**The mechanism.** Utilisation is queue load. The M/M/1 result (✅ [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.2) says waiting time rises vertically as utilisation approaches 1; the Lean Budgets article quotes Reinertsen on the point — operating near full utilisation "is an economic disaster" — and Adler on the remedy, a planned average utilisation of 80% with development times "30% or more" shorter (✅ 13 October 2023). In SAFe's vocabulary, utilisation is the pressure that *creates* flow load, which Little's Law then turns into flow time (§5.2).

**What the framework says instead.** Eight flow accelerators, #1 is "Visualize and limit WIP" (✅); Principle #6 is "Make value flow without interruptions" (✅); and the LPM shift table lists "full resource utilization" among the project model's failures (✅).
**Symptom to look for:** flow load rising while throughput is flat, and nobody on the flow-time chart able to name an idleness budget.

### 13.2 Velocity as a target — the Goodhart move

**The pattern.** "The team committed to 50 points this iteration." A bonus, a ranking, or a performance review is attached.

**The mechanism.** §3.4: the number is a self-assigned estimate by the party being measured, and the Measure and Grow article names the consequence in advance — when an indicator "is directly tied to compensation or career growth opportunities, achieving that number becomes the goal instead of creating effective solutions" (✅). The available responses (re-point, shrink items, drop hard work, lower the definition of done) are all rational and all invisible from outside.
**What the framework says instead.** Velocity is a flow metric whose more common form is points and whose published benefit is process improvement ("higher velocity implies a higher output and is a good indicator that process improvements are being applied", and "significant drops in velocity highlight problems" ✅) — a *trend* signal. Use it inside the team; never target it.
**Symptom:** points per iteration rising monotonically, flow time flat, and team estimates drifting upward at exactly the rate needed to hit the target.

### 13.3 Story-point inflation across teams

**The pattern.** Team A estimates a login screen at 8; Team B estimates the same screen at 21. Neither is wrong (the unit is local — §3.1), but the programme's "total points delivered" rises.

**The mechanism.** §3.1: the unit has no external reference. The Epic article's forecast is **per ART** — "the historical velocity of the impacted ARTs", not the portfolio's (✅ 11 March 2025) — precisely because the number only exists inside one train's own arithmetic.
**What the framework says instead.** Nothing, because the framework never asks for a cross-team point comparison; this is a practice the bank adds. If the bank must aggregate across trains, aggregate **items** (§4.4) or **business value** (§6) or **days** (§5) — units with a common reference.
**Symptom:** a new team's points jump after a re-estimation workshop, and its established velocity is quietly re-baselined.

### 13.4 Counting "points delivered", or any count of completions as the goal

**The pattern.** The board pack carries "points delivered: up 12% on the prior quarter".

**The mechanism.** Three errors in one figure. It uses the local unit (§3.3); it treats a rate as a result (throughput is not value — §6.2); and it is trivially inflatable by splitting (shrink items: throughput rises, flow time unchanged — §3.4). The framework's flow distribution exists exactly to show *what* is being completed: a rise in velocity that is 60% defects is the backlog being eaten by incidents (§7.3).
**What the framework says instead.** The outcome domain: KPIs, OKRs and their key results, evaluated at least quarterly (✅); and the value stream KPIs are "targets for expected outcomes **rather than** identifying and managing the projects (or tasks) needed to achieve the results" (✅ Value Stream KPIs).
**Symptom:** the pack has a completion count and no KPI.

### 13.5 Measuring the framework's maturity instead of the outcome

**The pattern** ("SAFe maturity at level 3"): an assessment score goes up; nobody can say whether the bank got faster; the roadmap's next step is "reach level 4".

**The mechanism.** The competency domain is a self-assessment of proficiency in practices (✅ §2.3) — and SAFe explicitly scopes it as a *means*: assessments "guide improvement in SAFe practices" and "identify potential SAFe Competencies to concentrate on next" (✅ Measure and Grow). A maturity score is a measure of the **organisation's adoption of the framework**, i.e. an input to a change programme, not an output of the bank. Worse, it is measured by the organisation being measured, and the Measure and Grow article's second success factor asks precisely the question a maturity programme cannot answer: "**what decisions will this metric help inform that isn't supported today with our existing metrics?**" (✅).
**What the framework says instead.** "Each portfolio establishes the **minimum** metrics necessary for tracking outcomes" (✅ LPM Discipline) — and the outcomes domain is KPIs/OKRs, not proficiency scores.
**Symptom:** a maturity dashboard on a wall, and a flow-time chart nobody has plotted for two quarters.

### 13.6 The metric that makes the batch bigger

**The pattern.** A metric that improves when work is delivered in larger, later, fewer deliveries: "release cadence is stable", "change success rate is high", "testing efficiency is up", "average deployment size within policy".

**The mechanism.** Batching is the one variable that can make almost every stability metric look good while making flow time worse. Larger batches: fewer releases (so change failure rate, measured per release, is a smaller fraction), fewer deployments to fail, longer flow time (the item waits for the batch), higher flow load (the batch sits in "verification"), and poorer feedback (the framework's own accelerator #4 is "Get faster feedback", #5 "Work in smaller batches" — ✅ Portfolio Flow). The Measure and Grow page's flow-velocity logic is careful to say higher velocity means "a good indicator that process improvements are being applied to identify and remove system **delays**" (✅) — delays, not release size.
**What the framework says instead.** "Get faster feedback" and "Work in smaller batches" are accelerators (✅); "flow time ... the shorter the flow time, the less time our customers spend waiting and the lower the cost of delay" (✅ Measure and Grow); and the portfolio's own version: "If the batch size is too big, portfolio stakeholders may not have time to evaluate all the work in flight responsibly" (✅ Portfolio Flow, accelerator #5 — applied to epic reviews, and it applies just as well to releases).
**Symptom:** deployment frequency falling while "change success rate" rises, and flow time rising in the same quarter — and the argument that this is a *good* trade.

---

## 14. The Case Against the Thesis

This section is printed as strongly as the evidence allows, and it declares **no correct option**. Where an objection rests on something verified this pass, the ✅ is there; where it rests on an argument, it says so.

### 14.1 "Flow metrics are queueing theory re-badged, and SAFe added a logo to it"

**The objection.** The six flow metrics are cycle time, WIP, throughput, lead time, a value-added ratio and a rework rate — all of which manufacturing, Kanban and queueing theory had before 2018, and three of which follow from a law proved in **1961** (✅ Little). The Flow Framework is a book (Kersten, *Project to Product*, 2018 — the reference the Measure and Grow page itself cites ✅). SAFe's own contribution to the six is the *sixth* (Flow Predictability) and a distribution chart. Call the thing what it is: **a vocabulary that made a 60-year-old set of quantities legible to executives**, and a set of pages that finally defined them in one place.

**How strong is it?** Very, on the mathematics. The arithmetic in §5 is 1961; nothing in SAFe's pages improves it. **On the management content it is weaker than it sounds**: the framework's actual contribution is the *union* — the six metrics mapped onto three domains, at four levels, with a funding model behind the load term (§8–§9). A Kanban board can produce cycle time, throughput and WIP; it cannot produce a participatory budget, an epic hypothesis with a capped MVP, and a portfolio-level money distribution across horizons. The honest version of the objection is not "it's the same maths" but "**the maths is old and the framework's real product is the funding model — so a bank that adopts the metrics without the funding gets the 1961 part and nothing else**". That is a serious argument, and it is this guide's own thesis read against itself.

### 14.2 "Velocity is fine if the team uses it itself — and it is the one metric with no data-quality problem"

**The objection.** §3 concedes the substance and then argues past it. A team estimating in points does something *cheap and reliable*: relative comparison within its own history. Flow metrics, by contrast, demand that the whole organisation agree on state definitions (§12.2), keep a transition history, avoid bulk edits, and reconcile a tracker against reality — an overhead of discipline that a great many teams will not sustain. **Story points are self-consistent by construction; flow time is only as good as the worst team's tracker hygiene.** So the honest ranking, from inside the team, is: points for planning, flow for the system — and most banks' flow data is not good enough to earn the second half.

**How strong is it?** Strong, and it is partly conceded above: §12.4 says Stage 1 data errors are normal, and §3.3 grants that velocity is a legitimate internal signal. What the objection cannot do is make velocity answer a board's question (§3.2) or a client's date (§5.4). It wins the *internal* argument and loses the *external* one — which is a real split, not a rhetorical one.

### 14.3 "A bank needs predictability more than it needs speed"

**The objection.** Banks sell certainty. A client buys a date; a supervisor buys a remediation date; a treasurer buys a settlement date. A value stream with a 180-day flow time and 95% predictability can contract. A value stream with a 90-day mean and 60% predictability **cannot contract at all** — every promise is a bet. On this argument the six metrics are ranked by the wrong axis: the bank's binding constraint is commitment reliability, not throughput, and SAFe's own 80–100% band (§6.3) is the only number in the set a bank can *sell*. Flow time is an internal efficiency; predictability is the firm's credibility.

**How strong is it?** The strongest of the five on a regulated bank's balance sheet, and the framework leans this way: it publishes a band for predictability and no band for anything else (§16), and it puts the predictability measure in the Inspect and Adapt event's *quantitative* part as a standing item (✅). What breaks the objection is only this: predictability is a ratio against a plan, and a bank can make it 100% by planning less (§6.5). Reliability purchased by under-committing is not credibility; it is a slower bank with better paperwork. But that is an argument, not a proof — and a bank that genuinely contracts on dates may rationally choose reliability first and flow time as its *capacity* number rather than its *promise* number.

### 14.4 "Measurement is a batch process that slows the thing it measures"

**The objection.** Look at what the framework asks of a value stream: PI Planning (a two-day synchronisation of dozens of people), the I&A (a half-day plus a problem-solving workshop), iterations, system demos, competency assessments, flow measurement, value stream mapping, a portfolio Kanban, a quarterly Strategic Portfolio Review, a monthly Portfolio Sync, a participatory budgeting forum. **The measurement apparatus is itself WIP** — it sits in the flow, consumes capacity, and adds to the very flow load the framework is telling you to reduce. And flow measurement's demands (§12) fall on the same people who are supposed to reduce the queue. A programme that spends 5% of its capacity measuring has 5% less capacity, and if the measurement does not change a decision, the net effect is slower.

**How strong is it?** Strong at the level of ritual, weak at the level of arithmetic: the strategic portfolio review and portfolio sync are scheduled events whose output is a decision, and the framework's own test for any additional metric is "what decisions will this metric help inform?" (✅ §2.6 factor 2) — a test that most measurement programmes fail. The objection's most damaging form is not "measurement costs time" but "**measurement that no decision depends on is pure cost**", and the remedy is not to measure less but to *name the decision* each number feeds (§11.4's table). One honest concession: the framework does not solve this. It quantifies WIP and leaves the measurement overhead out of the count.

### 14.5 "The real measurement problem is the outcome metric — and the flow metrics are the easy part"

**The objection.** This is the one this guide thinks is the strongest, and it is not a friendly amendment — it is a claim that the thesis is measuring the wrong thing competently.

Every one of the six measures the **production system**: how fast work moves, how much is queued, how the mix splits, whether the plan held. **None of them measures whether the bank got better.** SAFe says so itself, and says it by placing outcomes in a *different domain* (§2.2): KPIs, OKRs, employee engagement. If flow time halves and the customer does not notice, or the bank's net promoter score falls, or the cost-to-income ratio is flat, the measurement system has produced a **false positive on its own success**. And the outcome metric is the *hard* one, for four reasons:

1. **Lag.** KPIs and key results are quarterly at best (✅ "at least every quarter"); the flow improvement is observable in a PI. The fast metric gets managed because the slow one cannot be.
2. **Attribution.** The bank's income moved with the rate cycle, the competitor's launch, the regulator's change. No flow metric has ever been causally traced to a P&L line, and the framework's own advice confirms the difficulty: "traditional metrics such as P&L and ROI often yield insights too late" (✅ LPM Discipline) — which is true, and is an admission that the framework's substitute is a *leading indicator*, i.e. a proxy (§8.5).
3. **Gaming.** "Business value" is a 1–10 judgement made twice by the same group (§6.2). If the outcome number is the one that matters, the outcome number is the one that will be managed — and it has less independent evidence behind it than any flow metric. Substitute gaming risk for data-quality risk, and you have not obviously improved the measurement system.
4. **The counterfactual.** "Would the bank have been faster without the framework?" is unanswerable in a way "was flow time 180 or 90 days?" is not.

**So the objection lands here:** the flow metrics are the measurable, auditable, cheap-to-verify part of the problem, and they are not the part that determines whether the transformation was worth doing. A guide that spends fifteen sections on the arithmetic and one on the outcome is, on this reading, an elaborate answer to an easier question — and the reader who has to present to a board is being *served well* on the question the board will accept and *poorly* on the question the board is actually paying for.

**How strong is it?** Strong enough that this guide does not offer a rebuttal. What it can offer is a boundary: **the flow metrics are the bank's answer to "are we moving?", not the answer to "are we better?"** — and the answer to "are we better?" is the outcomes domain, which the framework did not build and does not measure for you. If the outcome metric does not exist in a bank, no amount of flow measurement supplies it. That is §15.7's "one thing the numbers cannot tell you", and it is why §11.4's last row says the outcomes question is *not* a flow metric.

### 14.6 What would change this guide's mind — and no verdict is given

Since the instruction is to print the case and not to pick, here is the honest map of where the balance shifts ⚠ (this guide's judgement about contexts, not about truth):

| If the bank is … | Then the balance shifts toward … |
|---|---|
| Contracting external dates on a regulated calendar (§14.3), low data discipline (§14.2) | Predictability first, flow time as capacity; velocity inside the team |
| A product organisation with a real outcome metric and a customer-facing P&L | Flow time as the primary measure, outcome metrics quarterly, predictability as a plan check |
| Pre-measurement, with a tracker that cannot produce a state history (§12.4) | Counting: flow load and throughput, before any flow time is quoted |
| Post-measurement, with stable state history and an outcome metric that moves | The objection of §14.5 is the live one: the flow metrics are becoming the easy part |

**No correct option declared.** The five objections are not all equally strong (§14.3 and §14.5 are the two a bank should take hardest), and none of them is disposed of by the arithmetic. A reader who finishes this guide and concludes "flow metrics first, but the outcome metric is the thing I still have to invent" has read it the way it was written.

---

## 15. The Cymbal Bank Worked Example: the Payments Value Stream

**Everything in this section is illustrative.** The value stream, the dates, the counts and the costs are a plausible Cymbal Bank position constructed for this guide; every figure is labelled so, and every step of the arithmetic is shown. Nothing here is a benchmark, a survey result, or a claim about any real bank. What is *not* illustrative is the arithmetic — the divisions and the identities are checkable.

### 15.1 The situation

Cymbal Bank's **Payments Value Stream** is a development value stream supporting the operational value stream "**providing a payment instruction**" (SAFe's own OVS example is "providing a loan" — ✅ [Development Value Streams](https://scaledagileframework.com/value-streams/); payments is the same kind of boundary). It has two ARTs (retail payments; clearing and settlement rails), a portfolio budget allocated to the value stream rather than to projects (✅ Lean Budgets model), and a PI cadence of **12 weeks ≈ 3 months** (four PIs a year, two-week iterations, which is the framework's develop-on-cadence pattern; the framework's own PI length guidance is in [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) §6).

The portfolio's flow snapshot, at the end of November 2026:

| Quantity | Value | Note |
|---|---|---|
| **Flow load (L)** | **120 items in progress** | excludes the "done" state (✅ Portfolio Flow's CFD convention) |
| **Flow velocity (λ)** | **20 items completed per month** — stable over the last 12 months (240 a year, 60 a PI) | counted in items, not points (§4.4) |
| **Mean flow time (W)** | **180 days** (6 months), reported at the declared boundary: accepted into the value stream → released to production (✅ the framework's "ideation to production" default, scoped to the tracker's boundary — §4.2) | histogram, not a mean-only slide |
| **Median (p50)** | 145 days | |
| **85th percentile (p85)** | **400 days** (13.3 months) | the number §5.4 says to promise from |
| **95th percentile (p95)** | 520 days | |
| **Flow efficiency** | **12.2%** — 22 days of active work in a 180-day flow time | "single digits" is the framework's expected range for an unoptimised system (✅); 12.2% is low double-digit |
| **Flow distribution (by item count)** | features 58 (48.3%), defects 30 (25.0%), enablers 20 (16.7%), risk 6 (5.0%), technical debt 6 (5.0%) | the types of §7.1 (✅); "unplanned" (defects + risk) = 36 = **30%** |
| **Flow predictability** | **85%** as published; **75%** committed-only | from the last PI: planned (committed) business value 80; delivered on committed objectives 60; delivered on uncommitted objectives 8 (§6.4, Row A) |

### 15.2 Step 1 — the arithmetic closes, so the data is at least internally consistent

The first thing to do with these numbers is not to draw a chart. It is the §12.5 check:

```
L ÷ λ = 120 ÷ 20 = 6.00 months
6.00 months × 30 days = 180 days
reported mean flow time = 180 days   ✓ the identity closes
```

The identity closing does not prove the data is right (§12.4), but a failure to close is dispositive: it would mean the reported mean, the load and the throughput are measuring different things. **A value stream that cannot pass this division should not report flow time to anyone.**

### 15.3 Step 2 — what the arithmetic says about the queue

At 120 items in progress and 20 completions a month, **the payments value stream is slow by construction, and no team in it is slow.** Six months is not an effort figure; it is an inventory figure. Two paths to 90 days:

| Path | The change | The arithmetic | What it costs |
|---|---|---|---|
| **Start less** | Flow load 120 → **60** | 60 ÷ 20 = **3.0 months** (90 days) | 60 items explicitly stopped, deferred or rejected — a portfolio decision, taken once |
| **Finish more** | Throughput 20 → **40** a month at load 120 | 120 ÷ 40 = **3.0 months** (90 days) | **Double the completions** — capacity, cost, or a lower bar on quality; permanent |

**The asymmetry is the finding.** The first path is one meeting and a stop list. The second is a permanent doubling of output. §5.2's arithmetic, §8.4's "Visualize and limit WIP" as accelerator #1 (✅), and the Lean Budgets article's quote of Reinertsen on full utilisation (✅) all point at the same lever; nothing in SAFe or in queueing theory points at the other.

### 15.4 Step 3 — the percentile decides what may be promised

The mean is 180 days and **the p85 is 400 days**. Two promissory statements are available, and they are not equivalent:

- **"We will deliver in six months."** At the mean. The distribution says 50% of items finish under 145 days and 85% under 400 — so a 180-day promise is missed by a **share somewhere between 15% and 50%**, and without the full histogram this guide will not pretend to price it more precisely. ⚠ That range is the honest reading of three published quantiles; a bank that wants a defensible promise needs the full histogram, not the mean.
- **"We will deliver within 400 days for 85% of items of this class."** A percentile commitment with a **15% miss budget** (§5.4), stated in the same sentence as the class of item it applies to.

**The decision the numbers support:** Cymbal should **not** promise at the mean, and should **not** promise at the p85 of a mixed class either — because the p85 is set by the tail, and the tail is where the portfolio's biggest and oldest items live. The correct sequence is: cut the load (§15.3), re-measure the distribution on the reduced queue for one PI, then promise from the new p85. **A promise made from the current distribution is a promise made from a queue the bank has already decided to abandon.**

### 15.5 Step 4 — the tail, and what a split does (and does not do)

**EP-1147, "Real-Time Payments — ISO 20022 migration"**, has been in the review/analysis states for **330 days** (11 months). Two arithmetic readings of that single item:

- **330 ÷ 180 = 1.83×** the mean flow time — the item is not an outlier by accident, it is the shape of the distribution.
- **330 ÷ 400 = 82.5%** of the way to the p85 — this one epic is a substantial part of what makes the p85 400 days rather than 250.

The decision supportable from the framework's own instruments: the epic has consumed a long time without the hypothesis evaluation that portfolio flow time is defined to end at (✅ "until its hypothesis has been evaluated", Portfolio Flow), and the framework's instrument for exactly this is the **MVP budget** — a capped, ring-fenced sum to prove or disprove the hypothesis, after which the epic either perseveres (split into features/capabilities) or is dropped (✅ Epic, §8.5). So: **split EP-1147 into a this-PI MVP slice and a fresh epic for the remainder**, which is the framework's own persevere/pivot rule applied late.

**And here is the arithmetic the split does *not* do, which is the honest part:** removing one tail item does not move the p85. At 120 items, the top 15% is **120 × 0.15 = 18 items**; the p85 is the flow time of the 103rd-fastest item, and it will not fall until roughly **18 tail items** have been removed, closed, or delivered. A single split is a decision about **EP-1147's value and the hypothesis**, not a decision that improves the percentile. Confusing the two is how organisations report a "tail programme" that never moves a number.

### 15.6 Step 5 — the predictability number, read twice, and the reporting decision

From the last PI: planned (committed) business value **80**; delivered on committed objectives **60**; delivered on uncommitted objectives **8**.

```
as published  (committed actual + uncommitted actual) ÷ planned committed = (60 + 8) ÷ 80 = 68 ÷ 80 = 85.0%   → inside the 80–100% band ✅
committed-only reading                                                      = 60 ÷ 80 = 75.0%                    → below the band
```

**Two true statements about one PI, and the difference is not a rounding error — it is 10 percentage points and one band boundary.** Under the framework's published rule the 8 points of uncommitted delivery count in the numerator and not in the denominator (✅ Inspect and Adapt, 20 March 2026, §6.1). The **decision** this supports is a reporting one, not a delivery one:

1. **Publish both numbers.** "85% as published, 75% on commitments alone, with 8 business-value points of uncommitted work delivered" — a sentence that takes one line and survives an auditor (§11.2).
2. **Publish the change record.** Which objectives moved from committed to uncommitted during the PI, by whom, and why (§11.2 question 2) — the only control on the gaming channel of §6.5.
3. **Judge the plan, not the score.** 75% on committed objectives is the number the business can plan with; 85% is the number the framework's formula produces. The gap between them is the measure of how much the train was *not* committed to what it did.

### 15.7 Step 6 — the funding decision, and the arithmetic of the forum

The portfolio's participatory budgeting round: **S$46M requested across the five value streams, against an allocation of S$40M**; five participants in the forum, each with an equal portion — **S$40M ÷ 5 = S$8M each** (the verified mechanics and arithmetic of the published example, ✅ Lean Budgets, §8.7). The shortfall is **S$46M − S$40M = S$6M**, i.e. **13.0%** of the requested pool that the forum must resolve by pooling, cutting or explicitly deferring — and the framework's rule is that **"partially funded solutions and epics are candidates for termination"**, which means the forum cannot simply shave 13% off everything: it has to fund whole items or not fund them (✅).

Cymbal Payments requests **S$13.6M — four epics at S$3.4M each.** Now watch the rule bite:

| If the forum grants … | Then … |
|---|---|
| S$13.6M | all four epics funded |
| **S$12.0M** | 12.0 ÷ 3.4 = 3.53 epics — **not allowed**: three epics (S$10.2M) funded, the fourth not funded at all, and **S$1.8M returns to the pool** |
| S$10.2M | three epics; S$3.4M released |

**The decision the measurements support:** the payments value stream's own flow data argues for a **shift inside its envelope, not a request for more**. Specifically, its flow distribution shows **30% unplanned** (36 of 120 items: 30 defects, 6 risk) and its flow efficiency of 12.2% points at waiting rather than at working (§4.5). Both are arguments that the value stream's capacity is being consumed by rework and queueing rather than by new features — which is the case for **moving money from a Horizon 1 "Extracting" epic (a legacy platform's feature backlog) to the Horizon 1 "Investing" enabler share**, i.e. using the investment-horizon balance the framework publishes (✅ Lean Budgets: H1 split into Investing and Extracting, H0 Retiring) as the instrument. **Predicted arithmetic of the move (⚠ illustrative, and the numbers are the argument's assumptions, not a forecast): if the enabler share rose from 16.7% to 25% of a capacity of 20 items a month, that is 20 × 0.083 = 1.7 items a month of additional enabler work = about 20 items a year — offset only if the defect share falls, which is the thing to measure next PI and which no arithmetic in this guide can promise.**

And the funding decision that follows from §15.3, stated plainly: **cut the flow load, fund the value stream, do not fund the queue.** A value-stream budget sized to a load of 120 items at 20 a month is a budget for six-month flow time. The same budget sized to a load of 60 is a budget for a bank that can commit to a quarter.

### 15.8 The one thing the numbers cannot tell you

**Whether any of it made a payment cheaper, faster for the customer, or more likely to succeed.** Every number above is a property of the *production system*: how much is queued, how fast it drains, how the mix splits, whether the plan held. The framework puts the question the bank actually cares about in a different domain — value stream KPIs and OKRs, evaluated quarterly (✅ §2.2, §11.4) — and provides no formula for it. A payments value stream with a 90-day p50, a 95% predictability number and a launch that customers ignore has **excellent flow metrics and no outcome**. That is §14.5's objection, and the worked example is where it becomes concrete: the arithmetic can tell Cymbal to stop starting 60 things and to publish two predictability numbers. It cannot tell Cymbal whether the next payment instruction is worth processing faster, or whether the 180 days it now takes is spent on the right 120 items at all.

### 15.9 The figures, labelled

| Figure | Where it came from | Status |
|---|---|---|
| 120 in progress / 20 a month / 6 months / 180 days; p50 145, p85 400, p95 520 | illustrative Cymbal position, shaped on the published SAFe portfolio example (50% < 115, 75% < 168, 99% < 261 days ✅) | illustrative ✅ arithmetic |
| Flow efficiency 12.2% (22 of 180 days); distribution 58 / 30 / 20 / 6 / 6 = 120 | illustrative; the types and the "often in single digits" expectation are ✅ | illustrative |
| Predictability 85% / 75% (80 planned, 60 committed-delivered, 8 uncommitted-delivered) | illustrative; the formula and the uncommitted rule ✅ Inspect and Adapt | illustrative ✅ arithmetic |
| S$46M requested / S$40M allocation / S$8M each / S$6M shortfall / 13.0%; S$13.6M request / four epics at S$3.4M / S$12M → 3 epics + S$1.8M back | the framework's own published PB example numbers and mechanics, reused; the divisions ✅ | illustrative |
| p85 not moving until ~18 tail items are removed (120 × 0.15); the 25% → enabler shift and its 1.7 items a month | illustrative; the shift is an assumption, not a forecast | illustrative ⚠ |

---

## 16. The Claims Audit

✅ verified at source this pass (fetched and read on **26 December 2026**); ⚠ flagged (inference, this guide's judgement, or a sibling's wording); ❌ rejected. The "Last Update" date shown is the page's own.

| # | Claim | Status | Source |
|---|---|---|---|
| 1 | The measurement model is called **Measure and Grow**; definition: "an approach SAFe enterprises use to evaluate progress towards Business Agility and determine improvement actions" | ✅ | [Measure and Grow](https://scaledagileframework.com/measure-and-grow/), Last Update 8 September 2025 |
| 2 | Three measurement domains: **outcomes, flow, competency**, with the three questions quoted in §2.2 | ✅ | Measure and Grow |
| 3 | The flow metrics are **six**: flow distribution, velocity, time, load, efficiency — the five from Kersten's Flow Framework — plus SAFe's **Flow Predictability** | ✅ | Measure and Grow ("These six flow metrics"); Portfolio Flow repeats the six, 7 January 2025 |
| 4 | Flow distribution: counts (or sizes) of each work type; features/capabilities/epics/stories vs enablers, defects, risks; portfolio view = funding across investment horizons; per-iteration at team, PI boundaries at ART and above | ✅ | Measure and Grow |
| 5 | Flow time: total time for all steps, "typically measured from ideation to production", can be scoped to part of a workflow; measured as the average for a type; histogram for outliers | ✅ | Measure and Grow |
| 6 | Flow efficiency: total active time ÷ flow time as a percentage; requires value stream mapping; "often in single digits" in unoptimised systems | ✅ | Measure and Grow |
| 7 | Flow predictability: ratio of actual business value delivered in a PI to the planned business value, via the ART Predictability Measure | ✅ | Measure and Grow; Inspect and Adapt |
| 8 | Predictability is assessed by Business Owners and Agile Teams; the achievement score is used "over time as part of the predictability measure for the ART" | ✅ | [Inspect and Adapt](https://framework.scaledagile.com/inspect-and-adapt/), Last update 20 March 2026 |
| 9 | Reliability range **80–100%**, aimed at "to ensure effective planning for the business and stakeholders" | ✅ twice | Inspect and Adapt (20 March 2026); Measure and Grow ("Reliable trains should operate in the 80 – 100 percent range") |
| 10 | "This measure excludes uncommitted objectives from planning but includes them in actual achievements" | ✅ | Inspect and Adapt |
| 11 | The predictability formula in sum-of-business-value form and the 1–10 business-value convention | ✅ cross-referenced (formula); ⚠ sibling for the 1–10 scale | [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) §9.3, §19 |
| 12 | Four critical success factors for measurement (discovery tools/gemba; decisions; behaviour; interpretation) | ✅ | Measure and Grow |
| 13 | Competency domain = assessments; table lists Business Agility, Lean Portfolio Management, Large Solution Integration and Delivery, Product Development Flow, Team and Technical Agility, Leadership and Culture | ✅ | Measure and Grow assessment table |
| 14 | LPM definition (strategy and investment funding, Agile portfolio operations, governance); same sentence on the superseded article | ✅ | [LPM Discipline](https://scaledagileframework.com/lean-portfolio-management-discipline), 31 March 2025; [LPM](https://scaledagileframework.com/lean-portfolio-management/) |
| 15 | "The available portfolio budget is directly allocated to these value streams rather than the traditional approach of project-based funding" | ✅ | LPM Discipline, 31 March 2025 |
| 16 | The LPM article of SAFe 6.0 now carries the "reimagine SAFe ... recommend navigating to the Lean Portfolio Management discipline" banner; it called LPM "one of the seven core competencies" | ✅ | [LPM](https://scaledagileframework.com/lean-portfolio-management/) |
| 17 | The LPM discipline is organised as **nine competencies** (six with links, three without) with the business-problem glosses in §8.2 | ✅ names; ⚠ the link/no-link availability inference | LPM Discipline, 31 March 2025 |
| 18 | "Each portfolio establishes the **minimum** metrics necessary for tracking outcomes"; OKRs/KPIs evaluated at least quarterly | ✅ | LPM Discipline |
| 19 | Portfolio Backlog definition (Kanban of business and enabler epics); refinement during Portfolio Sync and Strategic Portfolio Review | ✅ | [Portfolio Backlog](https://framework.scaledagile.com/portfolio-backlog/), 11 March 2025 |
| 20 | Epic definition; business epics and enabler epics; epic **hypothesis statement** template and **lean business case** template; go/no-go by Portfolio Leadership; "ready" state; pull when capacity and budget are available | ✅ | [Epic](https://framework.scaledagile.com/epic/), 11 March 2025 |
| 21 | MVP definition; MVP budget determined by Epic Owner with stakeholders; value stream "cannot spend more than the defined cost to build and evaluate the MVP"; loop until a data-driven result or the budget is consumed; persevere / pivot / drop | ✅ | Epic |
| 22 | Epic duration forecast from three inputs (size in points per ART, ART historical velocity, % capacity allocation); published example 2,000–2,500 points at 40% of 1,000 points/PI → "five to seven PIs" | ✅; ⚠ the rounding is unexplained | Epic |
| 23 | Lean Budgets definition ("funds value streams instead of projects"); three steps; PI expenses "fixed or easy to forecast"; features running long "do not change the budget" | ✅ | [Lean Budgets](https://framework.scaledagile.com/lean-budgets/), 13 October 2023 |
| 24 | Participatory budgeting: groups of five to eight; 46M requested vs 40M allocated; five participants → 8M each; partially funded items are candidates for termination; cross-value-stream pooling | ✅ | Lean Budgets |
| 25 | Guardrails define "a portfolio's spending policies, guidelines, and practices"; the epic threshold guardrail | ✅ | Lean Budgets; Portfolio Flow accelerator #1 |
| 26 | Eight flow accelerators (list in §8.4) and the eight-article flow series | ✅ | Portfolio Flow; [Principle #6](https://framework.scaledagile.com/make-value-flow-without-interruptions/) |
| 27 | SAFe does **not** use the word capitalise/capitalisation, nor a cost-centre or allocation-key model, on any page read | ✅ verified absence (§9.2) | full-text search of all pages retrieved |
| 28 | Development Value Stream definition; DVS vs OVS; "providing a loan" as an OVS example; each DVS comprises one or more ARTs; Principle #10 | ✅ | [Development Value Streams](https://scaledagileframework.com/value-streams/), 10 March 2025 |
| 29 | Value stream KPIs definition; "targets for expected outcomes rather than identifying and managing the projects"; strategic themes as OKRs | ✅ | [Value Stream KPIs](https://framework.scaledagile.com/value-stream-kpis/) |
| 30 | Enablers definition; four categories: Exploration, Architecture, Infrastructure, Compliance | ✅ | [Enablers](https://framework.scaledagile.com/enablers/), 24 February 2025 |
| 31 | Team backlog: "user stories, enablers, and work items"; "a list of desired work items rather than commitments"; items may be estimated or left unestimated | ✅ | [Team Backlog](https://framework.scaledagile.com/team-backlog/), 12 February 2025 |
| 32 | Published portfolio flow-time distribution: 99% < 261 days, 75% < 168 days, 50% < 115 days | ✅ | Portfolio Flow, 7 January 2025 |
| 33 | Portfolio flow time runs "from when an epic is pulled into the 'review' state until its hypothesis has been evaluated"; "'done' doesn't mean the implementation is complete, but it is no longer a portfolio concern" | ✅ | Portfolio Flow |
| 34 | DORA's four metrics map onto the flow metrics; %C&A is the value stream map's per-step measure | ✅ | Measure and Grow, note on DORA metrics |
| 35 | SAFe's own site carries an **AI-Native** banner asset uploaded 2025-10 and a "Find Classes" link to ai-native.scaledagile.com | ✅ observed | LPM Discipline page HTML; Measure and Grow page |
| 36 | The substance of the AI-Native / SAFe Disciplines re-announcement | ⚠ could not be verified (§17, item 7) | ai-native.scaledagile.com failed to scrape; search backend empty |
| 37 | Little's Law: L = λW; Little's 1961 proof; holds regardless of arrival/service distributions and scheduling | ✅ cross-referenced | [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1 |
| 38 | Old per-metric URLs 404; `framework.scaledagile.com/metrics/` now serves Measure and Grow | ✅ | direct fetches, 26 Dec 2026 |
| 39 | **No** SAFe-published numeric target for flow time, WIP limits, flow efficiency or flow distribution percentages; the only published band is the 80–100% predictability range | ✅ verified absence across pages read | §2.2, §16 |
| 40 | The recommendation to promise at the **85th percentile** | ⚠ this guide's judgement, not a SAFe publication | §5.4 |
| 41 | Every worked-example figure in §15 | illustrative, labelled | §15.9 |

**The honest close of the audit:** the framework half of this guide — the three domains, the six metrics, the definitions, the LPM structure, the funding model, the epics, the enablers, the events — is verified at source on the date stated, and the pages' own "Last Update" dates are recorded so a reader can see how old the words are. The practice half — the instrumentation (§12), the funding design (§9.3), the promise at the 85th percentile (§5.4), the interpretation of distributions (§5.4, §15) — is this guide's judgement and is flagged wherever it appears. The framework deliberately does not publish the practice half, and a guide that pretended it did would be inventing.

---

## 17. What Could Not Be Verified

Honest gaps, with what was tried. None of these was filled from memory.

1. **The old `/metrics/` article's printed ART Predictability Measure formula.** `scaledagileframework.com/metrics/` returns 500 and `framework.scaledagile.com/metrics/` now serves Measure and Grow; the PI Objectives page's link to `metrics/#P2` resolves to the Measure and Grow page. The formula in §6.1 is reconstructed from three verified sentences (Measure and Grow's "ratio of actual business value delivered in a PI to the planned business value"; Inspect and Adapt's "planned versus actual business value" plus the uncommitted rule; the sibling guide's sum-of-business-value form) — but **the original printed expression, and any worked example the old article carried, could not be read**. If the old formula differed in some detail (e.g. how team-level scores are rolled up to the ART), that detail is not in this guide.
2. **The old "six LPM practices" list.** The SAFe 6.0 LPM article is superseded, carries the reimagine banner, and — in the version fetched — is truncated past the "Why Lean Portfolio Management?" section. The practices it once listed are not retrievable this pass, which is why §8.2 prints the **nine competencies** and no practices. A reader holding a 2024 slide deck quoting "six practices" should check it against the discipline article before repeating it.
3. **Mik Kersten's own definitions of the five metrics.** Measure and Grow attributes five metrics to "The Flow Framework created by Mik Kersten" and cites *Project to Product* (IT Revolution Press, 2018). The book was not read, and no page read reproduces Kersten's own definitions verbatim (his units and boundaries — e.g. whether his flow time runs from concept to cash or from commit to deploy — may differ from SAFe's). This guide uses only SAFe's own wording for the five and says so.
4. **The fields of the epic hypothesis statement and the lean business case.** Both are published as **figures** in the Epic article, with downloadable templates (`.docx`). The figure text was not extractable and the templates were not parsed this pass, so §8.4 describes their purpose, not their fields. A bank building its templates should download them from the Epic page.
5. **A SAFe definition of "defect", and of "risk" as a work item type.** Both words appear in the flow-distribution sentence ("the work to resolve defects and mitigate risks") and in the team backlog's items, but no definitional passage was found on any page read. §7.1 therefore treats them as types named in the flow distribution and stops there; the taxonomy is the bank's ITSM's.
6. **The content behind the DVS page's excerpt gate.** "Why organize people into development value streams?", "How is a value stream measured to improve its flow?" and "What is the relationship between development and operational value streams?" are headings only in the fetched page. §10.1 uses only the definitions and the key takeaways that are exposed. The likely place for SAFe's own "measurement boundary of a value stream" statement is behind that gate and was not read.
7. **The AI-Native / "SAFe Disciplines" re-announcement.** `ai-native.scaledagile.com` failed to scrape (all engines, internal error); `scaledagile.com` blog pages returned nothing (the search backend returned empty result sets throughout this pass); the only verified evidence is a banner asset path dated 2025-10 on two framework pages, a header link to the ai-native subdomain, the LPM page's rewritten opening ("software, digital, and AI"), and the Measure and Grow sentence "Assessments measure proficiency in SAFe Disciplines and practices". **What the disciplines are, whether a new measurement model accompanies them, and whether the three-domain model survives, could not be verified.** §2.5 says exactly this and nothing more.
8. **Which LPM competencies are released.** The "blue box" versus "greyed out" distinction is a visual property of the page; the fetched text exposes it only as link presence. §8.2's reading (six released, three not) is marked ⚠. That "Measuring Portfolio Performance" is among the not-yet-released is therefore an inference from an unlinked title — suggestive, not established.
9. **The seven core competencies of the SAFe 6.0 model.** The superseded LPM article says "LPM is one of the seven core competencies essential to achieving Business Agility" but the fetched text does not enumerate them, and this guide does not publish a mapping from the seven to the current five discipline names (§2.3). Two lists, no published translation this pass.
10. **Any supervisory or regulatory view of SAFe, PI commitments or agile measurement.** No MAS, BCBS, EBA or other supervisory publication was read this pass; the search backend returned empty sets for queries that might have found one. **§11 is therefore reasoning from the framework's own evidence surface plus the repo's regulatory guides, not a summary of supervisory guidance.** Any bank citing §11 to a regulator should replace that section with its own mapping to the applicable notices.
11. **Third-party corroboration of any kind.** Because the search backend was empty for the whole pass, nothing in this guide is corroborated by an independent source: no consultancy survey of flow-metric adoption, no critique from outside Scaled Agile, no academic review of the framework's measurement claims. The case against the thesis in §14 is argued from the framework's own text, its own arithmetic and its own admissions — not from external research.
12. **PI length.** The 12-week PI used in §15 is an illustrative simplification chosen to make a PI ≈ 3 months and the monthly arithmetic clean. The framework's PI-length guidance was not read this pass (the framework sibling's §6 owns PI Planning and its cadence); a reader applying §15's arithmetic should use their own PI length.
13. **Dates on two pages.** [Value Stream KPIs](https://framework.scaledagile.com/value-stream-kpis/) and [PI Objectives](https://framework.scaledagile.com/pi-objectives/) displayed no "Last Update" date in the fetched text; both were read on 26 December 2026 and are cited as of that date.

---

## 18. The Glossary, the Cross-References and the Close

### 18.1 Glossary

**ART Predictability Measure** — the published instrument for Flow Predictability: the ratio of actual business value delivered in a PI to the planned business value, with committed objectives in the denominator and uncommitted delivery included in the numerator (✅ Inspect and Adapt, 20 March 2026). Documented reliability range 80–100% (✅).

**Business value (SAFe)** — the score (conventionally 1–10) a Business Owner assigns to each PI objective at planning and reassesses at the Inspect and Adapt (✅ the two assessment statements; the 1–10 scale cross-referenced from the sibling guide ⚠). The unit of the predictability measure and *not* a measure of money.

**Cumulative Flow Diagram (CFD)** — the instrument for flow load: the quantity of work in each state over time, with flow load as the vertical distance between the arrival and departure curves, "done" excluded from the current load (✅).

**Development Value Stream (DVS)** — "the sequence of activities needed to convert a business hypothesis into a digitally-enabled solution that delivers customer value"; comprises one or more ARTs (✅).

**Enabler** — "backlog items that extend the architectural runway of the solution under development or improve the performance of the development value stream", in four categories: **Exploration, Architecture, Infrastructure, Compliance** (✅).

**Epic** — "a significant solution development initiative"; **business epics** deliver value directly to the customer, **enabler epics** enhance the architectural runway (✅). Managed through the portfolio Kanban, with an epic hypothesis statement, a lean business case and an MVP.

**Epic hypothesis statement** — the template that captures the epic's intent and definition so that it can later be proved or disproved (✅); its fields are published as a figure and a downloadable template (⚠ not parsed this pass).

**Flow distribution** — "the amount of each type of work in the system over time" (✅); at portfolio level, the distribution of funding across investment horizons (✅). The diagnostic of §7.

**Flow efficiency** — total active time ÷ flow time, expressed as a percentage; requires a value stream map; "often in single digits" in an unoptimised system (✅).

**Flow load** — "how many items are currently in the system" (✅); **L** in Little's Law.

**Flow predictability** — "how well teams, ARTs, and Solution Trains can plan and meet their PI objectives" (✅); the sixth flow metric, SAFe's own addition to the Flow Framework's five.

**Flow time** — "the total time elapsed for all the steps in a workflow", typically ideation to production, scoped to a declared boundary; at portfolio level, from "review" to hypothesis evaluated (✅); **W** in Little's Law.

**Flow velocity** — items completed per period (✅) — "the system's throughput"; **λ** in Little's Law; published in items or in story points.

**Lean Budgets** — "a financial governance approach that funds value streams instead of projects, accelerating value delivery and reducing the overhead and costs associated with traditional project cost accounting" (✅ Lean Budgets, 13 October 2023).

**Lean Budget Guardrails** — the portfolio's "spending policies, guidelines, and practices" that make decentralised funding safe; e.g. the epic threshold guardrail (✅).

**Lean Portfolio Management (LPM)** — "aligns strategy and execution by applying Lean and systems thinking approaches to strategy and investment funding, Agile portfolio operations, and governance" (✅ LPM Discipline, 31 March 2025); published as **nine competencies** (✅).

**Little's Law** — L = λW: the long-run average number in the system equals the arrival rate times the mean time in the system; Little's 1961 proof; distribution-independent (✅ cross-ref [capacity_sizing_guide.md](capacity_sizing_guide.md) §3.1). In flow terms: **flow time = flow load ÷ flow velocity**.

**Measure and Grow** — the SAFe measurement approach: "evaluate progress towards Business Agility and determine improvement actions", across three domains — **outcomes, flow, competency** — at every level (✅ 8 September 2025).

**MVP (Minimum Viable Product)** — "an early and minimal version of a new product or solution to prove or disprove the epic's hypothesis"; funded to a defined cost that the value stream may not exceed (✅ Epic).

**Participatory budgeting (PB)** — "an LPM event in which stakeholders decide how to invest the portfolio's budget across solutions and epics"; groups of five to eight; partially funded items are candidates for termination (✅ Lean Budgets).

**%C&A (percent complete and accurate)** — the value stream map's per-step measure: "the percentage of work that the next step can process without needing rework" (✅ Measure and Grow, DORA note).

**Portfolio backlog / portfolio Kanban** — the Kanban "used to capture and manage the business and enabler epics intended to create and evolve the portfolio's products, services, and solutions" (✅ Portfolio Backlog, 11 March 2025).

**SAFe Discipline** — the framework's current name for a competency-level area with its own self-assessment (✅ "Assessments measure proficiency in SAFe Disciplines and practices"); the assessment table names Business Agility, LPM, Large Solution Integration and Delivery, Product Development Flow, Team and Technical Agility, Leadership and Culture (✅ §2.3).

**Strategic Portfolio Review** — the quarterly LPM event for strategy, implementation and budget alignment, "at least one month before the next PI Planning event" (✅ LPM Discipline).

**Value stream KPI** — "the quantifiable measures used to evaluate how a value stream performs against its business objectives" (✅); an outcomes-domain instrument, deliberately separate from the flow metrics.

**Value stream map** — the declaration of a value stream's steps, queues, active time and %C&A; the calibration instrument that makes flow efficiency computable (✅ §10.4).

### 18.2 Cross-References Recap

- **The framework home:** [scaled_agile_framework_guide.md](scaled_agile_framework_guide.md) — §4 configurations, §5 roles, §6 PI planning, §8 events, §9 artifacts and §9.3's metrics table, §11 certifications, §16 criticisms.
- **The comparison, not redone:** [pmp_safe_lss_comparison_guide.md](pmp_safe_lss_comparison_guide.md).
- **The method landscape:** [project_management_methodologies_guide.md](project_management_methodologies_guide.md) — Kanban's flow metrics and the estimation debate.
- **The arithmetic twin:** [capacity_sizing_guide.md](capacity_sizing_guide.md) — §3.1 Little's Law, §3.2 the utilisation curve, §1.3 "100% is the wrong reliability target".
- **The money:** [../management/business_case_development_guide.md](../management/business_case_development_guide.md) · [tco_modeling_guide.md](tco_modeling_guide.md) · [finops_guide.md](finops_guide.md).
- **The board:** [../management/balanced_scorecard_guide.md](../management/balanced_scorecard_guide.md) — the KPI/OKR machinery the outcomes domain has to plug into.
- **The product vocabulary:** [../management/product_management_frameworks_guide.md](../management/product_management_frameworks_guide.md) — MVP, hypothesis, outcomes over output.
- **The regulator's frame:** [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) · [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md).
- **The evidence craft:** [audit_as_code_guide.md](audit_as_code_guide.md) · [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md).

### 18.3 The Close

The framework publishes a small, dated, coherent measurement model, and this guide has verified it: **Measure and Grow** (8 September 2025), three domains — outcomes, flow, competency — applied at every level, with **six** flow metrics (distribution, velocity, time, load, efficiency, predictability) and one published band (**80–100%** reliability, twice sourced). Around it, a funding model: **Lean Budgets** funds value streams rather than projects, participatory budgeting allocates the pool (40M ÷ 5 = 8M each, against 46M requested), horizons balance the portfolio, guardrails make the delegation safe, and the epic carries a hypothesis, a lean business case and an MVP with its own capped budget.

The thesis survives all of that, and §14 shows where it is weakest: **SAFe is a delegation of decisions, and every metric the framework actually defines is either a check on the delegation or a measure of the flow the delegation is supposed to produce.** Flow time, flow load, flow velocity, flow efficiency, flow distribution — the flow the delegation is meant to create. Predictability — the check. What banks measure instead — velocity in story points, utilisation, "SAFe maturity" — tells you the teams are busy, not that the bank is faster. **Velocity is a measure of an estimate; flow time is a measure of the bank.**

And the only arithmetic in the whole system that is not a metaphor is 1961's: **flow time = flow load ÷ throughput.** 120 items in progress at 20 completions a month is six months, and it will still be six months after everyone works harder. Halve the load and it is three months, with nobody working faster. That is the entire argument for limiting WIP, for funding a value stream instead of a queue of projects, and for promising the 85th percentile rather than the mean. Everything else on the dashboard is a number about the plan, the estimate, or the appetite for measuring — and the one thing no number here can tell you is whether the work was worth doing, which is the question the outcomes domain exists to answer and the question a bank's board is actually paying for.

**The final word: flow time is a measure of the bank — and the queue, not the effort, is what sets it.**

---

*Measuring SAFe: flow metrics, predictability, and the funding that makes them mean something. Verified at scaledagileframework.com and framework.scaledagile.com, 26 December 2026. The final word: **velocity is a measure of an estimate; flow time is a measure of the bank.***

*— Jack Liu Shurui, Solution Architect, Cymbal Bank*
