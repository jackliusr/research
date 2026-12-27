# The Regulatory Reporting Chain: From Source Record to Submitted Return — A Comprehensive Guide

*Jack Liu Shurui, Solution Architect*

*A deep-research guide on the part of regulatory reporting nobody owns: not the standard, not the vendor landscape, not the calculation, but the **chain** — the twelve links between a transaction and a submitted return, what happens to a number at each hop, how a control total is carried across, how a break is found and aged, what an adjustment is and who signs for it, and how a supervisor inspects the result. The thesis: a regulatory return is not a report but the last link of a chain, the same word means different things at each link, and the deliverable is not the report but the chain of evidence.*

> **Boundary — what this guide deliberately does not cover.** The BCBS 239 principles themselves belong to the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) — it carries the 14 principles by their official numbers (§2 governance and infrastructure, §3 aggregation capabilities, §4 reporting practices, §5 supervision); cite its paragraph numbers rather than re-reading them here. The regulatory reporting **systems and vendor landscape** belongs to the [Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md) §9 — including §9.4, the regulatory hub concept, which this guide uses as a cross-reference and does not restate. Capital rules belong to the [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md); liquidity ratios to the [Treasury & ALM Guide](treasury_alm_guide.md); the RegTech market to the [RegTech Guide](regtech_guide.md); data-lineage **tooling** to [Data Lineage Tools](../technology/data/data_lineage_tools.md). What this guide owns is the chain: the links, the shape-shifting of the number, the close calendar, reconciliation and control totals, adjustments, consolidation, submission, attestation, and inspection.

> **A note on principle numbering, repeated because it matters.** The Basel Committee's January 2013 text numbers its 14 principles in a **single sequence P1–P14** across four sections: *I. Overarching governance and infrastructure* (P1–P2), *II. Risk data aggregation capabilities* (P3–P6), *III. Risk reporting practices* (P7–P11), *IV. Supervisory review, tools and cooperation* (P12–P14). This was verified against the BIS PDF during this pass (bis.org, published 9 January 2013). The four-group scheme that circulates in vendor decks ("P1–P5 governance / P6–P9 aggregation / P10–P11 reporting / P12–P14 supervision") is **not in the standard**; the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) flags the same discrepancy in its opening numbering note and follows the official numbering. This guide follows the official numbering too, and where it cites "P7" it means the reporting-accuracy principle that requires reports to be "reconciled and validated".

**How to read this guide.** §1–§2 set out the gap and the map. §3–§5 are the mechanics of the number: what a word means at three different links, what lineage is for, and what reconciliation is actually comparing. §6–§10 are the operating disciplines: the close calendar, the adjustment, the consolidation scope, the calculation layer, the submission. §11–§13 are what the supervisor sees, what the architecture looks like, and what happens when a rule changes. §14 is the case against the thesis, printed as strongly as the evidence allows. §15 is a Cymbal Bank worked example where the arithmetic has to close. §16 is the claims audit, §17 the honest gaps, glossary and sign-off.

## Table of Contents

1. [Overview: The Gap, the Boundary, the Thesis](#1-overview-the-gap-the-boundary-the-thesis)
2. [The Chain End to End: Twelve Links](#2-the-chain-end-to-end-twelve-links)
3. [Three Definitions of the Same Word](#3-three-definitions-of-the-same-word)
4. [Lineage: What a Regulator Means by "Documented"](#4-lineage-what-a-regulator-means-by-documented)
5. [Reconciliation and Control Totals](#5-reconciliation-and-control-totals)
6. [The Close Calendar](#6-the-close-calendar)
7. [Adjustments and the Spreadsheet](#7-adjustments-and-the-spreadsheet)
8. [Consolidation and Scope](#8-consolidation-and-scope)
9. [The Calculation Layer](#9-the-calculation-layer)
10. [Submission and Validation](#10-submission-and-validation)
11. [What a Regulator Inspects](#11-what-a-regulator-inspects)
12. [The Architecture](#12-the-architecture)
13. [The Change Problem](#13-the-change-problem)
14. [The Case Against the Thesis](#14-the-case-against-the-thesis)
15. [A Cymbal Bank Worked Example](#15-a-cymbal-bank-worked-example)
16. [Claims Audit](#16-claims-audit)
17. [What Could Not Be Verified, Glossary, Cross-References, The Close](#17-what-could-not-be-verified-glossary-cross-references-the-close)

---

## 1. Overview: The Gap, the Boundary, the Thesis

### 1.1 The gap

The phrase "reporting chain" is already in this series, in two different senses, and neither sense is owned. It appears in the data sense as a passing reference — the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) speaks of "spreadsheets in the risk reporting chain" in its programme narrative and of "the LCR/NSFR reporting chain" in a cross-reference; the [Wealth Client Reporting & Performance Guide](wealth_client_reporting_performance_guide.md) uses it for the chain a private bank's month-end statements run through; the [Market Data Integrity Guide](market_data_integrity_guide.md), the [GRC in Banking Guide](grc_in_banking_guide.md), the [RegTech Guide](regtech_guide.md), the [US Bank Core Systems Guide](us_bank_core_systems_guide.md) and the [Axway Transfer CFT Guide](../technology/axway_transfer_cft_guide.md) all touch it. It appears in an entirely different, organisational sense in the [Incident Management Best Practices Guide](../technology/incident_management_best_practices_guide.md), which quotes Google's guidance that incident roles "do not follow reporting chains", and in the two management guides on escalation — where "chain" means who tells whom. Nothing in the 728-file corpus owns the data sense: the chain from a transaction record to a submitted return, described link by link, with the controls that hold it together.

Meanwhile the adjacent ground is fully occupied, and that is deliberately not this guide's ground. "Regulatory reporting" appears in 175 files; "lineage" in 337; "BCBS 239" in 97. The 14 principles have a home; the return landscape and the vendor market have a home; the capital arithmetic and the liquidity ratios have homes. What has no home is the connective tissue: how the number gets from the sub-ledger to the cell, what happens to it on the way, and what the supervisor does when they ask you to show the path.

### 1.2 The thesis

**A regulatory return is not a report. It is the last link of a chain that begins at a transaction and passes through ledgers, adjustments, calculation, consolidation and validation.** Three claims follow, and the rest of this guide is the evidence for them.

First, **the same word means different things at each link**. "Exposure" in the general ledger, "exposure at default" in the risk system, "defaulted exposure" in the return and "non-performing exposure" in the financial-reporting template are not four synonyms. Each has a definition, an owner and a path of its own. The number therefore changes shape at each hop, and a reconciliation that compares two numbers because they share a name is not a reconciliation — it is a coincidence check.

Second, **the regulator's inspection question is not "what is the number" but "show me how you know"**. The European Central Bank's own supervisory practice makes this concrete: in its 2016–2018 thematic review of 25 significant institutions it complemented its principle-by-principle assessment with a **"data lineage" exercise** — applied to two selected data points, "aimed at assessing credit institutions' ability to manage the data life cycle, from the original data source through the process and application chain, taking account of the controls applied" — and a **"fire drill" exercise**, in which each institution's independent internal audit function had to produce a validation report on "agreed upon procedures" under ISRS 4400 (ECB, *Report on the Thematic Review on effective risk data aggregation and risk reporting*, May 2018, §1). The supervisor did not ask for the return. The supervisor asked the bank to reproduce a number under time pressure while an independent function watched.

Third, **the deliverable of the chain is not the report but the chain of evidence** — lineage, control totals, a reconciliation at every link, and a sign-off that names a person. A return submitted with no evidence pack is a claim; a return submitted with a tying evidence pack is an attestation. The difference is not cosmetic. It is the difference between the supervisor accepting a number and the supervisor testing it.

**Corollary, stated plainly because it is the sentence this guide exists to make:** *the number at the far end is only as good as the weakest reconciliation, and every restatement is a reconciliation that was not run.*

### 1.3 The chain a banker would recognise

Picture a large bank's quarterly close. On the first business day after the quarter ends, the loan sub-ledgers around the group have stopped moving and the finance teams start the long crawl: intercompany confirmations, the fee accruals that arrive late, the treasury position that is marked one last time, the subsidiary in another jurisdiction whose close is a week behind because its regulator's calendar is different. The risk system is re-run once the position files land, and the number it produces is not the finance number — it never is, and a junior analyst learns on their first close not to "fix" the difference by forcing it, but to explain it. Somewhere in the second week a reconciliation breaks: a risk exposure is out by a figure that is either accrued interest or a mapping error, and nobody can tell from the number alone. The difference is traced through an extract that ran at 06:00 before the accrual posted. A manual adjustment of a few hundred thousand is booked to the risk mart by one person and approved by another, with a reason code, because otherwise the return will be internally inconsistent in a way the supervisor's cross-template check will find before the bank does. Then the templates are populated, the validation rules run, and something fails on a cross-template check that has nothing to do with the break and everything to do with a template version that was released in November; the rules package is loaded and re-run. The pack goes to a reviewer, then to an accountable executive, who signs — and the signature is the link that turns the number into the bank's statement about itself. Six weeks later, a supervisor's team asks for the lineage of two cells and the working papers behind the adjustment. That, not the report, is what was built.

### 1.4 What is new here, and what is borrowed

Nothing in this guide is new in the sense of invented. The requirements are the Basel Committee's (January 2013) and the ECB's (May 2024 guide, May 2018 thematic review); the deadlines are the Federal Reserve's, the FDIC's and MAS's; the formats are the EBA's. What is compiled here is the *sequence*: which requirement bites at which link, which artefact a bank produces at which hop, and which question a supervisor asks when it arrives.

---

## 2. The Chain End to End: Twelve Links

### 2.1 The map

Every regulatory return in every jurisdiction runs through more or less the same twelve links. The naming differs; the failure modes do not. The table below is the reference for the rest of the guide: what each link does, what fails at it, and one real artefact from a named jurisdiction.

| # | Link | What it does | What fails at it | Real artefact (verified) |
|---|---|---|---|---|
| 1 | **Source of truth** | Captures the economic event — trade, drawdown, repayment, valuation — in the system of record that originated it | The event is captured twice, or once and late; the legal entity, counterparty or product is coded differently at origin | ECB 2018 finding: "limited drill-down capabilities, with IT risk platforms unable to manage information for individual customers at transaction level" (ECB 2018, §2, P2 concerns) |
| 2 | **Sub-ledger** | Holds the position detail in the accounting language of that product: principal, accrued interest, fees, allowances | Product-specific logic is documented nowhere; the sub-ledger's definition of "outstanding" is not the risk system's | Federal Reserve FR Y-9C instructions require holding companies to "retain workpapers and other records used in the preparation of these reports" (FR Y-9C instructions, GEN-3) |
| 3 | **General ledger** | Aggregates the sub-ledgers into the chart of accounts; the entity's books | Chart-of-account mappings change silently; intercompany entries do not eliminate; a manual journal bypasses the sub-ledger | FR Y-9C instructions: major classifications "should generally be the same between the FR Y-9C report filed with the Federal Reserve and the financial statements filed with the SEC" (GEN-4) |
| 4 | **Data layer** | Extracts, transforms and loads into the reporting data mart; applies the entity, product and counterparty hierarchies | Extract timing (the 06:00 run that misses the accrual); hierarchy drift; mapping tables owned by nobody | ECB guide: data lineage required "on data attribute level (starting from data capture and including extraction, transformation and loading)" (ECB Guide, May 2024, §3.4) |
| 5 | **Adjustment** | Corrects what the data layer could not carry: manual journals, top-side entries, reclassifications, expert judgement | The end-user computing spreadsheet that nobody has versioned; the adjustment with no reason code; the override applied outside the workflow | ECB guide §3.5(5): manual workarounds "documented and subjected to adequate control mechanisms (e.g. the 'four-eyes principle', rigorous documentation and audit trailing of changes, data overrides and sign-offs)" |
| 6 | **Calculation** | Applies the rule set: risk weighting, exposure value, ratios, template arithmetic | A rule change deployed as a code release with no parallel run; the hard-coded parameter that outlived its regulation | EBA reporting framework 4.0, applicable "module specific from 03/2025" for CRR3/CRD6 changes in COREP (EBA reporting frameworks page) |
| 7 | **Consolidation** | Rolls legal entities into the reporting entity; eliminates intra-group balances; separates non-controlling interests | Wrong entity in the scope; regulatory scope assumed equal to accounting scope; eliminations that do not tie | CRR Article 18 scope: institutions, financial institutions and ancillary services undertakings, with a step-in extension expressly excluding (re)insurance undertakings (EBA RTS 2021/04, 15 April 2021) |
| 8 | **Report production** | Populates the templates; produces the cross-template reconciliations and the variance commentary | The template version is stale; the commentary is written from last quarter's narrative | EBA Data Point Model: "a structured representation of the data, identifying all the business concepts and its relations, as well as validation rules" (EBA reporting frameworks page) |
| 9 | **Validation** | Runs the published and proprietary checks; blocks, warns, explains | Quality warnings overridden in bulk; additional supervisory checks loaded late | EBA publishes "updated validation rules package" ~two months before a framework's first reference date, plus a "small validation rules package" every quarter (EBA reporting frameworks page) |
| 10 | **Submission** | Transmits the instance through the gateway in the required format | The gateway rejects on a rule the bank had not loaded; MFA or certificate expiry; the last-minute resubmission after a template fix | FFIEC CDR: Call Report data "must be submitted electronically to the Central Data Repository (CDR) no later than 30 days after the current quarter's report date" (FDIC FIL-1-2026, 9 January 2026) |
| 11 | **Attestation** | Names the person who states the number is accurate and complete | The sign-off sheet names a committee, not a person; the signer never saw the breaks register | FR Y-9C instructions carry dedicated general-instruction sections "Verification and Signatures" (GEN-6) and "Amended Reports" (GEN-7) |
| 12 | **Archive** | Preserves the submission, the evidence pack and the system state that produced it, reproducibly | Archive holds the report and not the rules version; the prior quarter cannot be re-run | ECB 2018: the lineage exercise traced data "from the original data source through the process and application chain, taking account of the controls applied" — the point being the *chain*, not the end state |

### 2.2 Reading the map

Three things are worth saying about that table before the details.

**The links are not sequential in time.** In a real close, links 1–3 are running continuously, link 4 runs nightly, link 5 happens under a deadline, and link 6 is re-run whenever a parameter is corrected. The *sequence* is the dependency order — you cannot calculate a ratio on data you have not consolidated — not the schedule.

**The links are not equally strong.** In the ECB's 2018 thematic review, the weaknesses clustered at links 4, 5 and 7: siloed architecture that had "led to a lack of integrated solutions and hampered compilation processes, increasing inefficiencies during reconciliation procedures"; manual processes that were "not fully identified, properly documented and independently reviewed"; and inconsistent treatment of material legal entities. The arithmetic at link 6 was rarely the problem. This is the empirical case for the thesis: supervision's complaints about reporting are complaints about the chain.

**Every link needs an owner with a name.** The Basel Committee's P1 requires strong governance arrangements for risk data aggregation and reporting (BCBS 239, January 2013, P1 — read the principle text in the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) §2). The ECB's 2018 finding was that "weaknesses stem mainly from a lack of clarity regarding responsibility and accountability for data quality" — and that finding is repeated, almost verbatim, six years later: RDARR "was the worst-rated sub-category of internal governance in the 2023 SREP cycle" (ECB Guide, May 2024, footnote 9). A chain with no named owner per link is not a chain; it is a queue.

### 2.3 The artefacts a bank actually produces

For a single quarterly COREP/FINREP submission, the evidence pack a mature institution can assemble consists of: the submission instance and its acknowledgement; the validation report showing which rules ran and which were overridden with reasons; the reconciliation pack for each hop with control totals and break ageing; the adjustment log with reason codes and approvers; the lineage extract for the data points in scope, at attribute level; the variance commentary against the prior period with an explanation of movement types; the sign-off sheet with named preparer, reviewer and accountable executive; and the archive snapshot containing the rules and DPM version in force for that reference date. The [Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md) §9.4 describes the platform that holds this; §12 of this guide describes the parts.
---

## 3. Three Definitions of the Same Word

### 3.1 The word

Take one word a bank uses every day: **default**. In a single quarter it appears in the accounting system, in the risk system, and in two different templates of the same supervisory submission, and it does not mean the same thing in any two of them. This is not a translation problem to be tidied up by a glossary. It is structural: each definition exists to serve a different purpose, is governed by a different instrument, and has a different cure.

### 3.2 The accounting definition: there is no "default"

IFRS 9 does not define "default". It defines a **credit-impaired** financial asset: a financial asset is credit-impaired "when one or more events that have a detrimental impact on the estimated future cash flows of that financial asset have occurred" (IFRS 9, Appendix A, as reproduced in the World Bank CFRR training material and Deloitte's IFRS 9 module; the IASB's licensed text was not read directly in this pass — see §16).

Three features matter for the chain. It is **event-based, not calendar-based**: the standard gives indicators, not a day count. It is **cash-flow-facing**: the test is whether future cash flows are diminished, which is the same question that drives the loss allowance. And it is **reversible**: a cure is defined by the asset returning to performing status, which in practice the bank implements through its own staging policy. The number it produces is a **gross carrying amount** on which an expected credit loss is recognised — net of unamortised transaction costs and including accrued interest. It is a *balance sheet* number.

### 3.3 The risk definition: CRR Article 178

The prudential definition is different in kind. CRR Article 178(1) provides that a default "shall be considered to have occurred with regard to a particular obligor when either or both of the following have taken place": (a) the institution considers the obligor "unlikely to pay its credit obligations … in full, without recourse by the institution to actions such as realising security"; or (b) "the obligor is more than 90 days past due on any material credit obligation to the institution" (CRR Article 178(1), text as consolidated 26 June 2026, read at the EBA's Interactive Single Rulebook during this pass).

Four more features matter. **It is obligor-level by default and facility-level by option** — for retail exposures the institution "may apply the definition of default … at the level of an individual credit facility" (Art 178(1), second subparagraph). **It has a calendar**, 90 days, with detailed counting rules including a materiality threshold set by the competent authority (Art 178(2)(d)), re-ageing and extension policies that must be documented and applied consistently (Art 178(2)(e)). **It has a list of unlikeliness-to-pay triggers**, including non-accrual status, a specific credit adjustment and forbearance (Art 178(3)). **It cures by a rule the bank writes down** — where no trigger continues to apply, the obligor is rated as non-defaulted (Art 178(5)). The number it produces is a **flag**, feeding probability of default, and an exposure value computed on the institution's own model terms — a *risk* number.

### 3.4 The supervisory-reporting definition: the template's own instructions

The submission contains both of the above and adds a third layer of its own. COREP carries the credit-risk templates in which defaulted exposures are reported against the prudential definitions; FINREP carries a performing/non-performing classification whose days-past-due mechanics are separately defined and separately asked about — the EBA's own Q&A log contains a question titled "Material exposure in connection with term 'days past due' in the definition of non-performing exposure" (EBA Single Rulebook Q&A 2014_1297, listed under Article 178), which is direct evidence that "non-performing" is a *distinct* defined term being reconciled against the default definition in practice.

The third definition is easy to miss because it looks like the second: the number that appears in the cell is produced by **template instructions** — written by the standard-setter, versioned, and in Europe released as part of a Data Point Model and an XBRL taxonomy that are re-released several times a year. The distinction is visible in the machinery: the EBA's DPM is "a structured representation of the data, identifying all the business concepts and its relations, as well as validation rules", and the XBRL taxonomy "presents the data items, business concepts, relations and validation rules described by the DPM" (EBA reporting frameworks page, read 27 December 2026). A change in instruction text is a new taxonomy release, not a policy memo.

**What this guide could not do:** open the annex to Commission Implementing Regulation (EU) 2021/451 — the instruction text that defines the exposure value inside each COREP cell — at source. EUR-Lex returned errors throughout this pass (§17). The three-way split is established above from the two definitions that could be read directly; the precise wording of the cell-level instruction is not quoted here, on purpose.

### 3.5 The three definitions side by side

| | Accounting (IFRS 9) | Risk (CRR Art 178) | Supervisory reporting (COREP / FINREP) |
|---|---|---|---|
| **Term** | Credit-impaired | Default | Defaulted exposure / non-performing exposure |
| **Trigger** | "one or more events that have a detrimental impact on the estimated future cash flows" | Unlikely to pay, or >90 days past due on any material credit obligation | Prudential default status as carried into the template; non-performing has its own days-past-due test |
| **Level** | The financial asset | The obligor (facility-level option for retail) | The exposure as the template defines it |
| **Cure** | Return to performing status under the bank's staging policy | No trigger continuing; bank-documented cure rules (Art 178(2)(e), 178(5)) | Per the instruction text and the reporting reference date |
| **Number produced** | Gross carrying amount; loss allowance | Default flag; PD 100%; exposure at default on model terms | The cell value, on the template's exposure definition |
| **Owner** | Group financial control | Risk modelling / IRB model governance | Regulatory reporting, on input from both |
| **Instrument that governs it** | IFRS 9 (accounting standard) | CRR Article 178 (regulation) | ITS / template instructions, DPM, taxonomy (technical standard) |

### 3.6 Why the number changes shape at each link

Follow one facility through the twelve links. At link 2 the sub-ledger holds principal and accrued interest and an unamortised fee. At link 3 the general ledger carries a **gross carrying amount** in which the fee is netted off, because that is what the effective-interest method requires. At link 4 the data layer maps the sub-ledger extract into a risk mart that has a field called "outstanding" and no field called "unamortised fee" — so the fee silently disappears from the risk path. At link 6 the calculation applies a credit conversion factor to undrawn amounts, which the accounting balance sheet never does for a commitment; the risk number is now larger than the accounting number by an amount that has nothing to do with error. At link 7 consolidation adds entities and eliminates intra-group positions that exist in one view and not the other. At link 8 the template asks for an "exposure value" that is neither the accounting balance nor the modelled EAD, but the instruction's definition — which is why the same loan can appear three times in one submission with three different numbers and no one of them being wrong.

### 3.7 Why reconciliation cannot be a comparison of two numbers that share a name

If the two numbers carry different definitions, a direct comparison has three possible outcomes and only one of them is informative. If they tie, it may be coincidence. If they differ, the difference may be entirely legitimate — a permanent difference like the unamortised fee above, which will *never* close and must be documented rather than chased. If they differ by an amount that cannot be decomposed into a definitional difference and an error, the reconciliation has found something. This is why the Basel Committee's own footnote defines reconciliation as "the process of comparing items or outcomes **and explaining the differences**" (BCBS 239, January 2013, footnote 17) — the explain is the operative half. A tie-out report that shows two columns and a variance, without decomposing the variance into definition, timing, and error, is a report that has not been performed; it has only been printed.

---

## 4. Lineage: What a Regulator Means by "Documented"

### 4.1 The definition the supervisor uses

In the ECB's May 2024 guide, the definition sits in a footnote, and it is the most precise one in the public record: data lineage is "information about the movement and transformation of data from front (capture) to end and enables a bank to (i) understand if data quality controls are sufficient and well placed in the data flow, (ii) identify interconnections between data definitions and taxonomies, (iii) ensure that when data fields are loaded or transformed across or within systems they are still in line with the reporting requirements and definitions, (iv) support the identification of data points needed for specific ad hoc reporting needs, (v) in case of data quality incidents be able to track back the source of the issue in a timely manner and to (vi) allow traceability for (external) validation" (ECB, *Guide on effective risk data aggregation and risk reporting*, May 2024, §3.4, footnote 23).

Read the six purposes. Only one of them (vi) is about the supervisor. The other five are about the bank's own ability to control its data. This is the answer to the objection that lineage is compliance overhead: the regulator is asking for something the bank needs in order to run its own incident process.

### 4.2 What the standard requires, and how far

The Basel Committee's P2 requires data architecture and IT infrastructure that "fully supports" aggregation and reporting in normal times and in stress (BCBS 239, January 2013, P2). The supporting paragraphs are more specific than the principle: a bank should establish "integrated data taxonomies and architecture across the banking group, which includes information on the characteristics of the data (metadata), as well as use of single identifiers and/or unified naming conventions for data including legal entities, counterparties, customers and accounts" (¶33). On lineage proper, the standard requires that "risk data should be reconciled with bank's sources, including accounting data where appropriate, to ensure that the risk data is accurate" (¶36(c)) and that a bank "should strive towards a single authoritative source for risk data per each type of risk" (¶36(d)).

Note two things. First, the Committee did not require "one data model": its footnote is explicit that "banks do not necessarily need to have one data model; rather, there should be robust automated reconciliation procedures where multiple models are in use" (BCBS 239, footnote 16). A bank running three reference-data masters can be compliant; a bank running three masters with no automated reconciliation cannot. **Lineage and reconciliation are substitutes at the margin and complements in practice**: the more models, the more reconciliation the lineage must make explicable.

Second, the ECB made "complete and up-to-date data lineages on data attribute level" one of the minimum elements of a data architecture, alongside uniform glossaries and validation rules (ECB Guide, May 2024, §3.4). Not table-level. Not "system flows". Attribute level — the column, the field, the transformation step.

### 4.3 Golden source, technical lineage, business lineage

**Golden source** is the "single authoritative source for risk data per each type of risk" of BCBS 239 ¶36(d). The ECB's 2018 review registers the industry term: good practice involved "integrated IT platforms … building on unique ('golden') sources of information" (ECB 2018, §2). A golden source is a *source*, not a *copy*: if the reporting mart is the golden source for a number, you have inverted the chain and the lineage runs backwards.

**Technical lineage** is the graph of where a field went: table, column, join, transformation, job, timestamp. It is what a metadata or ETL-lineage tool produces (tooling: [Data Lineage Tools](../technology/data/data_lineage_tools.md) — the tools themselves are out of scope here). **Business lineage** is the mapping from a *reported concept* — "defaulted exposure value in template X, row 030, column 010" — to the business definition, the calculation, the owner and the source attributes. Both are required and they fail differently: technical lineage rots when the pipeline changes without the catalogue being updated; business lineage rots when a template's instruction changes and no one re-maps the concept.

### 4.4 What an inspection actually asks for

The ECB's 2018 lineage exercise states the method plainly: it was "applied to two selected data points", and it assessed the institution's ability to manage "the data life cycle, from the original data source through the process and application chain, taking account of the controls applied" (ECB 2018, §1). Two data points. Not the whole return. The supervisor picks a cell, and asks the bank to walk from the cell back to the transaction, naming at each hop the system, the transformation, and the control that would have caught an error.

Expect the follow-up questions to be: which control sits between this hop and the next; what would this control have caught if the field were wrong; who is the data owner for this attribute; when was this mapping last changed and who approved it; and — the question that separates the bank that has lineage from the bank that has a diagram — **can you show me the same path for the prior reference date, on the version of the system that was in force then?**

### 4.5 The reproducibility question

That last question is the hard one, and it is the one most institutions cannot answer. "Can you re-run last quarter's return on this quarter's system?" The answer involves four things being retained: the **rules version** (and in Europe the DPM and taxonomy release in force for that reference date — the EBA's framework releases are versioned precisely because the answer must be dateable: framework 4.0 applies "module specific from 03/2025", 4.1 from 06/2025, 4.2 from 12/2025 per the EBA frameworks page), the **data snapshot** as extracted, the **adjustments** applied, and the **mapping tables** as they stood. If any of the four is missing, the return is not reproducible, and lineage is then a narrative rather than evidence.

The standard's own language on documentation points the same way: supervisors "expect banks to document and explain all of their risk data aggregation processes whether automated or manual (judgement based or otherwise)", including "an explanation of the appropriateness of any manual workarounds" and the actions proposed to reduce their impact (BCBS 239, ¶39). A document you cannot re-execute is a document, not a record.

---

## 5. Reconciliation and Control Totals

### 5.1 The definitions

**Reconciliation**, per the Basel Committee: "the process of comparing items or outcomes and explaining the differences" (BCBS 239, footnote 17). **Control total** is the operational instrument that makes this possible at scale: a single aggregate — count, or sum, of a chosen measure — computed at one link and carried to the next, so that the next link can prove it received everything it should have. Control totals detect *loss*; reconciliations detect *disagreement*. A chain needs both: a control total with no reconciliation tells you nothing about correctness, and a reconciliation with no control total tells you nothing about completeness.

### 5.2 The three-way reconciliation

The bank's core discipline at every reporting date is the three-way: **sub-ledger to general ledger**, **general ledger to the report**, and — the one that is usually missing — **risk to finance**. They ask different questions and fail for different reasons.

| Reconciliation | What it proves | Typical failure | Where the evidence lives |
|---|---|---|---|
| Sub-ledger → GL | That the books are internally complete: every position in the product system is in the accounts | A product's sub-ledger not feeding the GL mapping; a manual journal overwriting it | GL close pack, account-level tie-outs, suspense account ageing |
| GL → report | That the template's accounting figure is the accounting figure | A mapping table that picks the wrong GL account; a report run before the late accrual | Template-to-GL mapping, control total by GL account |
| Risk → finance | That two different definitions of the same exposure produce a difference the bank can explain | The definitional difference that is not documented; the data defect that looks like a definitional difference | Recon pack with permanent and timing differences separately listed |

The Federal Reserve writes the second reconciliation into its instructions: for filers with SEC filings, "major classifications including total assets, total liabilities, total equity capital and net income should generally be the same between the FR Y-9C report filed with the Federal Reserve and the financial statements filed with the SEC" (FR Y-9C instructions, GEN-4). That sentence is a statutory reconciliation requirement — the same instruction book that fixes the filing deadline also tells you what the numbers have to agree with.

On the risk-to-finance side the ECB's requirement is periodic rather than continuous: "periodical reconciliation with institutions' sources and reports (in the areas of accounting and finance and with external sources used) and related model development data" (ECB Guide, May 2024, §3.5(1)), alongside data-quality controls running "from front office systems (and other capture systems) to the reporting layer". And the ECB's 2018 finding explains why this is not a formality: silo-based architecture had "increased inefficiencies during reconciliation procedures" and produced "a need for complex, time-consuming and expensive reconciliation processes" (ECB 2018, §2). Reconciliation cost is the symptom; the disease is the fragmented chain.

### 5.3 Breaks and their ageing

A **break** is a difference that reconciliation has not yet explained. Three disciplines apply, and the third is the one that audit reports on.

1. **Classify before you chase.** Every difference is a *permanent* difference (definitional — the unamortised fee that will never close, and should not), a *timing* difference (the accrual posted after the extract, which closes by the next date), or an *error*. Chasing a permanent difference to zero is how a bank manufactures false accuracy.
2. **Age it.** A break gets an opening date, a value, an owner and an age in days. Ageing is the only way to see whether the control is working: a population of breaks that are all under five days old is a system; a population with a three-month tail is a manual process.
3. **Escalate on materiality, not on volume.** The Basel Committee's materiality concept: data and reports "can exceptionally exclude information only if it does not affect the decision-making process in a bank … decision-makers … would have been influenced by the omitted information or made a different judgment if the correct information had been known" (BCBS 239, ¶23), and banks "should be able to explain the omissions". Applied to breaks, materiality should be set by reference to the *reported* figure's sensitivity and to the tolerance of the return, not by reference to how annoying the break is to clear. A break of a hundred thousand on a defaulted exposure that flips a template's status classification is more material than a break of ten million on an aggregate that no template line depends on.

### 5.4 What a reconciliation is not

- **It is not a tie-out of two numbers with the same name.** §3.7.
- **It is not a variance percentage.** "0.4% variance, acceptable" is not an explanation. The Basel footnote requires the explanation; a percentage is not one.
- **It is not the same as validation.** Validation checks internal consistency of the submission ("does total equal the sum of the parts"; "does the cell satisfy the rule"). Reconciliation checks the submission against the world it reports. A return can pass every validation rule and still be wrong — which is why the ECB maintains its own list of "additional supervisory data quality checks" on top of the EBA's rules and asks significant institutions to comply with them *before* reporting to their national authority (see §10.2).
- **It is not a one-off.** A reconciliation with no period-over-period trend is not telling you whether the control is degrading.
- **It is not the auditor's job to perform.** The auditor tests the reconciliation; the bank performs it.

### 5.5 How an unreconciled break is treated in an audit

Three tiers of consequence, in ascending order. In an **internal audit** of the reporting process, an unreconciled break is a finding against the control's design or its operation — the distinction matters, because a control that was designed to catch errors and caught one is working, while a control that never produced a break at all is often not running. In the **external audit of the financial statements**, an unresolved break becomes a matter of evidence for the affected accounts and can force a post-close adjustment or a disclosure. In the **supervisory relationship**, it becomes a data-quality incident with a remediation date: the ECB's own register of data quality issues and limitations requires an assessment of severity, root cause analysis, "a quantitative impact analysis of material/severe data errors on the risk and business areas affected", remediation deadlines and "a date for effective remediation (including appropriate evidence)" (ECB Guide, May 2024, §3.5(3)).

The report always lands in the same place: the break with the least explanation. Not the largest break — the least explained one. That is why §7 (adjustments) and §5 are the same subject viewed from two ends.
---

## 6. The Close Calendar

### 6.1 The sequence and its dependencies

A close is a dependency graph, not a timetable, and most banks draw it as a timetable. The graph has six gates, and each gate has to open before the next can be trusted:

1. **Sub-ledger cut-off.** The product systems stop accepting back-dated entries. Everything after this is either an adjustment or an error.
2. **Entity close.** Each legal entity closes its books: accruals, provisions, intercompany confirmations, the last valuation marks.
3. **Consolidation.** The group close: eliminations, non-controlling interests, the consolidation of a subsidiary whose own calendar is a week behind.
4. **Risk re-run.** The risk marts are re-extracted from the closed books and the models are re-run with the final positions. Until this happens any risk number is provisional.
5. **Template population and validation.** The submission is built, checked, reconciled, adjusted, and re-checked.
6. **Review and attestation.** A person, or a chain of persons, signs.

The reason the calendar slips is almost always gate 4: the risk re-run is scheduled against a nominal close date, and the close moves because of gate 2 in one jurisdiction. A bank that schedules its risk re-run against the *actual* close, with a defined earliest-extract rule, loses a day of buffer but keeps the reconciliation window; a bank that schedules it against the nominal close loses the reconciliation window instead.

### 6.2 Legal-entity close versus group close

The two closes are different processes with different failure modes and, in a group with a December year-end, different calendars.

**Legal-entity close** is where the data is born, and it is local: local GAAP or IFRS as applied locally, local chart of accounts, local auditors, local statutory deadline. Its failure mode is *late data from the periphery* — the subsidiary whose close runs a week behind the parent's, and which therefore always reaches the group at the last possible moment, or is estimated.

**Group close** is where the reporting entity is constructed: entity hierarchy, eliminations, consolidation adjustments, non-controlling interests (the FR Y-9C instructions place non-controlling interests in a dedicated line, Schedule HC item 27(b), and consolidated net income attributable to them in Schedule HI item 13 — FR Y-9C instructions, GEN-4). Its failure mode is *scope*: an entity that is in the accounting consolidation and outside the prudential scope, or the reverse, and nobody noticed until the template reconciliation.

**The gap between the two is where the chain's most expensive errors live**, and it is structural rather than careless: the entity owns its books; the group owns the scope.

### 6.3 The reporting window and the critical path

The reporting window is fixed by the supervisor and is not negotiable, which is unusual in an operating environment otherwise built on negotiation. The Federal Reserve states it flatly: "No extensions of time for submitting reports are granted" (FR Y-9C instructions, GEN-3), with the report due "by the end of the reporting day on the submission date (5:00 P.M. at each district Reserve Bank)".

The critical path through the window runs: closed books → risk re-run → reconciliation → adjustment → re-run → validation → review → submission. The *validation* step is on the critical path even though it is cheap, because a rule failure after the review step costs a full review cycle; and the *lineage* step is off the critical path but on the evidence path, which is where supervision looks.

### 6.4 Three deadlines, verified

| Jurisdiction | Return | Deadline | Verified at |
|---|---|---|---|
| United States | FFIEC 031/041 Call Report | 30 days after the report date; an institution with more than one foreign office (other than a "shell" branch or an International Banking Facility) gets an additional 5 calendar days. For 31 December 2025: **Friday, 30 January 2026** (foreign offices: 4 February 2026) | FDIC Financial Institution Letter FIL-1-2026, 9 January 2026, signed jointly by the OCC, Federal Reserve and FDIC |
| United States | FR Y-9C (holding company consolidated financial statements) | **40 calendar days** after 31 March, 30 June and 30 September; **45 calendar days** after 31 December; 5:00 p.m. at the district Reserve Bank; no extensions | Federal Reserve, *Instructions for Preparation of Consolidated Financial Statements for Holding Companies (FR Y-9C)*, effective September 2018, "When to Submit the Reports", GEN-3 |
| Singapore | MAS Notice 610 returns | The notice is issued under s26(1) of the Banking Act (Cap. 19); the current notice was last revised **1 July 2024**, with a reporting template dated 16 May 2024 effective 1 July 2024, published XML schemas and Excel submission templates, and "Business Validation Rules in DCG (Version 1.3) Dec 2021" | MAS, *Notice 610 Submission of Statistics and Returns*, notice page read 27 December 2026 |

The MAS submission-window day count is deliberately absent from that table: the notice PDF could not be opened during this pass (the MAS media library returned a maintenance page on two attempts), so the figure is not stated rather than recalled. See §17.

Two more numbers that are *not* deadlines and are routinely mistaken for them:

- The ECB expects that internal risk reports should not require more than **20 working days** to produce: "institutions will not be able to react to changes in a timely manner if a monthly or quarterly risk report needs more than 20 working days to produce" (ECB Guide, May 2024, §3.6). It is a supervisory expectation about production time, not a filing deadline, and it applies to internal reporting.
- The ECB observed, in the same guide, "production times of 40 or more working days … for monthly risk reports" and "large-scale miscalculations of key risk ratios and limits … caused by reconciliation errors, extensive manual adjustments, inconsistent or incomplete underlying data, and weak data quality controls" (ECB Guide, May 2024, footnote 7). That sentence is the single best public summary of what the chain failure looks like: reconciliation errors, manual adjustments, incomplete data, weak controls, and a production cycle twice as long as the supervisor is willing to accept.

### 6.5 What happens when the close slips a day

Four outcomes, in the order in which they happen, and only the fourth is catastrophic.

**The buffer absorbs it.** If the bank has a reconciliation window of three days and the close slips one, nothing but the mood changes.

**The adjustment window shrinks.** Adjustments that would have been reviewed and rejected are reviewed and approved, because the review time per adjustment falls from a day to an hour. This is the most common real harm of a one-day slip: not a wrong number, but a weaker control environment inside the window where the numbers get fixed.

**The evidence pack is written after the event.** Variance commentary is produced by someone reading the result rather than the cause. Audit findings in the following year usually describe this as "insufficient documentation of the rationale", which is the polite name for it.

**The return is filed with a known break.** If the break is not resolved and the deadline is not moved (and, per the Federal Reserve's instructions, it is not), the bank files with an open break and either records it in a data-quality register with a remediation date or — the failure case — files without having noticed, which is where restatements come from. The feedback loop between §5 and §6 is this: **a close calendar that is too tight converts breaks into restatements.**

---

## 7. Adjustments and the Spreadsheet

### 7.1 The three species

**Manual journal.** An accounting entry raised outside the sub-ledger, by a person, to correct or accrue something the system did not. In the chain it lands at link 3, and it is legitimate: closes always need journals.

**Top-side adjustment.** An entry made at the consolidated level that does not exist in any entity's books — a consolidation adjustment, an intercompany true-up, a reclassification between template lines, a correction that the entity close will only pick up next period. In the chain it lands at link 7, and it is the most weakly controlled object in the whole chain because it has no sub-ledger behind it and no entity owner.

**End-user computing (EUC).** The spreadsheet, the local database, the macro-driven template: a step in the chain that a business person builds and maintains because the IT-controlled environment cannot do it, or cannot do it yet. In the chain it lands at link 5 or, worse, at link 6 — where the calculation itself lives in a workbook.

### 7.2 Why the risk is real, in the standard's own words

The Basel Committee anticipated all three. P3 requires that "where a bank relies on manual processes and desktop applications (eg spreadsheets, databases) … it should have effective mitigants in place (eg end-user computing policies and procedures) and other effective controls that are consistently applied across the bank's processes" (BCBS 239, ¶36(b)). ¶25 permits expert judgement applied to incomplete data to facilitate aggregation, but only "on an exception basis", and requires the process to be "clearly documented and transparent so as to allow for an independent review of the process followed and the criteria used in the decision-making process". ¶39 requires documentation of manual workarounds including "a description of their criticality to the accuracy of risk data aggregation and proposed actions to reduce the impact".

The ECB's May 2024 guide adds the operating controls that make this real, and they are worth reading as a checklist rather than as a principle:

- EUC must be **fully integrated into data quality management policies and processes**, "including an overview of such applications" (§3.5(4)). The register of spreadsheets is a requirement, not a tidiness project.
- Manual workarounds must be "documented and subjected to adequate control mechanisms (e.g. the 'four-eyes principle', rigorous documentation and audit trailing of changes, data overrides and sign-offs) **until** the data preparation and reporting steps that are determined to have a material impact on data quality are embedded in an audit-trailed IT-controlled environment" (§3.5(5)). The word "until" is doing the work: the manual control is a bridge, not a destination.
- And the ECB's 2018 review recorded what good looks like in the same area: manual interventions "including supporting end-user computing (EUC) tools — were traced and ranked by complexity and relevance", modifications "were subject to independent validation and/or approval", and the EUC tools were "designed to support the application of access controls, the segregation of duties, and the separation of testing and production" (ECB 2018, §2, good practices).

### 7.3 What controls an adjustment

A defensible adjustment has seven attributes, and a bank that cannot produce all seven for any adjustment in a quarter does not have control of link 5:

1. **Amount and direction**, and the reconciliation break it closes (an adjustment with no break behind it is an override).
2. **Reason code** from a controlled list, mapping to the break classification of §5.3 (permanent, timing, error).
3. **Preparer's name and time**, and **approver's name and time** — different people (four-eyes).
4. **Evidence reference**: the sub-ledger, calculation or document that justifies it.
5. **Effect on the reported cell**, and the control total after the adjustment.
6. **Root-cause reference**: the data defect, mapping change or system issue that made it necessary, with a ticket number. An adjustment with no ticket recurs forever.
7. **System-of-record status**: whether the adjustment was posted to the IT-controlled environment (permanent) or sits in a workbook (temporary). The distinction determines whether the same adjustment appears again next quarter.

### 7.4 Why the audit report always lands here

Internal audit can test the pipeline entry by entry, and the pipeline is generally good. The adjustment is different: it is the one place in the chain where a number can change between one system and the report **without passing through any system's controls**, decided by a person, under time pressure, with a deadline that cannot move.

That is why the audit findings in reporting processes cluster on the adjustment register — the tuning of the spreadsheets, the approver who approved their own entry, the reason code "other" used 41% of the time, the top-side adjustment with no entity behind it. It is also why supervisors ask about it: the ECB's 2018 finding that manual processes were "not fully identified, properly documented and independently reviewed" is a finding about link 5, and it is the engine behind the "extensive manual adjustments" that footnote 7 of the 2024 guide names as one of the four causes of large-scale miscalculation.

The audit question is not "was the adjustment right". It is "**was the adjustment visible**". A chain in which every adjustment is visible, aged, owned and ticketed is a chain that can be supervised. A chain in which three people know which spreadsheets matter is a chain that fails the second question and, eventually, the first.

---

## 8. Consolidation and Scope

### 8.1 Booking entity, reporting entity, and the two scopes

Four objects must be distinguished, and most scope errors come from conflating two of them:

- The **booking entity** — the legal entity whose books carry the transaction. It is a fact.
- The **accounting consolidation** — the group defined by the accounting framework's control test, which produces the published financial statements.
- The **regulatory consolidation** — the group defined by the prudential rules, which produces the capital return. It is an *enumerated* group, not a control test.
- The **reporting entity of a specific return** — which of the above a given template asks for, per reference date, and often at more than one level simultaneously (solo, sub-consolidated, consolidated).

The difference between the middle two is not a technicality to be glossed. In the EU, CRR Article 18 fixes the scope of prudential consolidation as institutions, financial institutions and ancillary services undertakings, with an extension permitting competent authorities to require full or proportional consolidation for other undertakings where there is a substantial risk of "step-in" — expressly excluding (re)insurance undertakings from that extension (EBA, *Final report: Draft RTS on the methods of prudential consolidation under Article 18 CRR*, EBA/RTS/2021/04, 15 April 2021). The accounting consolidation, by contrast, follows the accounting framework's control test and has no such enumerated exclusion. **An insurance subsidiary is in one consolidation and out of the other.** So is a significant-influence participation (equity method in the accounting consolidation; a different treatment in the prudential one), and the eliminations differ for the same reason.

### 8.2 What the supervisor expects of the scope

The Basel Committee's P1 has a clause that is the sentence behind half of the scope findings: risk data aggregation capabilities should be "**unaffected by the bank's group structure**. The group structure should not hinder risk data aggregation capabilities at a consolidated level or at any relevant level within the organisation (eg sub-consolidated level, jurisdiction of operation level)" (BCBS 239, ¶29(c)).

The ECB operationalises it: the data governance framework "should be applicable to all material legal entities, risks and business lines as well as financial and supervisory reporting processes, and should cover the entire lifecycle of the data (i.e. all processes from data origination, capture and aggregation to reporting)", with "clear, proportionate and measurable criteria … defined for material legal entities and included in the scope of application" (ECB Guide, May 2024, §3.2). And the ECB's 2018 finding is the same point as a deficiency: "not all material legal entities are included in BCBS 239 implementation projects" (ECB 2018, §2).

### 8.3 Eliminations and minority interests

**Eliminations** remove intra-group positions so the consolidated statement is the group's position with the outside world. They are where scope errors become numbers: an intra-group loan that is eliminated in the accounting consolidation but sits in a risk system as an exposure to a counterparty that is the group itself; a repo with a fellow subsidiary that is eliminated in one view and not the other. Three disciplines: elimination must be **calculated**, not typed; the intercompany matrix must tie to each entity's own intercompany confirmations; and the eliminations must be **reconciled to the same control total on both the accounting and the risk side**, or the risk-to-finance reconciliation at §5.2 will show a difference with no explanation.

**Non-controlling (minority) interests** are the part of a subsidiary's equity not attributable to the parent. They are a *presentation* problem on the accounting side and a *scope* problem on the prudential side: the risk data has no notion of a minority stake in an exposure, and the template does. The FR Y-9C instructions require the reporting entity to present them separately (Schedule HC item 27(b) and Schedule HI item 13 — FR Y-9C instructions, GEN-4), which is the supervisor's way of saying: do not let the group's numbers swallow the minority's share.

### 8.4 The scope question a bank gets wrong

The question is not "which entities are in the group" — every bank can answer that. The question is: **"for this return, at this reference date, which consolidation level is being reported, and does the entity list for that level match the one I just used?"**

The four ways it goes wrong, in descending frequency:

1. **The solo return built from consolidated data, or the reverse.** The template says consolidated, the extract says solo (or the extract's default is solo). Nothing fails; two templates in the same submission are now inconsistent, and the cross-template check is what finds it.
2. **The acquisition or disposal that has not propagated.** A subsidiary acquired in the quarter is in the accounting consolidation on day one and in the prudential scope on the date the supervisor determined — or the entity is sold on 30 December and the extract still contains it at 31 December because the hierarchy table is updated monthly.
3. **The entity type that is in one scope and not the other.** The insurance subsidiary, the joint venture, the ancillary services undertaking (explicitly *in* the CRR Article 18 scope, and frequently forgotten because it has no lending business).
4. **The waiver.** A prudential waiver changes the solo scope; the reporting calendar and the template population may not have been updated to match.

Each of the four has the same remedy at the chain level: the scope is **data**, not judgement. The consolidation entity list for each return and reference date must be a versioned artefact, produced by the same governance as the returns themselves, with the accounting scope, the prudential scope and the entity list for each return reconciled against each other and the differences documented — the same discipline that §5 applies to numbers, applied to entities.
---

## 9. The Calculation Layer

### 9.1 What the layer actually is

At link 6 a set of rules is applied to data. It is worth being precise about what "a rule" is, because the confusion between three different objects is the source of most change-management failure in this part of the chain:

- **The legal rule** — the article of a regulation or the paragraph of a standard. It changes when the legislator changes it, on the legislator's calendar.
- **The template rule** — the instruction text that says what goes in a cell, how it is valued, and what it nets off. It changes when the standard-setter revises the technical standard, on the standard-setter's calendar.
- **The technical rule** — the machine-readable expression of the first two: a calculation, a mapping, a validation test, a hierarchy roll-up. It changes when the bank releases software, on the bank's calendar.

The EBA's architecture makes the distinction explicit: the Data Point Model is "a structured representation of the data, identifying all the business concepts and its relations, as well as validation rules. It contains all the relevant technical specifications necessary for developing an IT reporting solution", and "the XBRL Taxonomies presents the data items, business concepts, relations and validation rules described by the DPM in the technical format of an XBRL taxonomy" (EBA, reporting frameworks page, read 27 December 2026). The consequence for the chain: **the template rule is delivered to the bank as a versioned technical artefact**, and the bank's obligation is to be on the right version for the right reference date.

### 9.2 Hard-coded against configurable

The choice at link 6 is not "build or buy" (that is §12) but "where does the rule live".

**Hard-coded rules** live in application code. They are fast, testable and unambiguous, and they are the right answer for a small number of stable rules with a single home. Their failure mode is a regulatory change that arrives as a code release in a delivery cycle that was never designed for a statutory date: the rule becomes a project, the project slips, and the bank files on the old rule or files late.

**Configurable rules** live in a rule repository: parameters, mappings and expressions held as data, versioned, with effective-from and effective-to dates, and evaluated by an engine. Their failure modes are different and worse in a subtle way: the configuration looks like data, so it is edited like data — by people who are not in the release process — and the version history becomes the only control that matters. A configurable rule without an effective-dating regime and a four-eyes change control is a hard-coded rule with worse auditability.

The practical architecture most large banks have arrived at is neither: **configurable where the rule changes often and the population is large** (exposure classification, credit conversion factors, template mappings, hierarchies), **hard-coded where the rule is arithmetic and stable** (the ratio formulas, the consolidation mechanics), and **versioned at the boundary** so that the reference date determines which of both was in force.

### 9.3 A rule change is a release

This is the sentence that reorganises the whole change calendar: **a rule change is not a policy change, it is a release.** It has a version number, a test cycle, a deployment window, a rollback, and an effective date that was set by someone else and cannot move.

The versioning discipline has four requirements, and each of them exists because of a question a supervisor can ask:

1. **The version is pinned to the reference date.** The bank must be able to say which rule set, which mapping and which taxonomy were in force for a given submission — EBA's release table makes the pinning explicit ("framework 4.0 … From 12/2024, module specific from 03/2025"; "4.1 … module specific from 06/2025"; "4.2 … module specific from 12/2025"; EBA reporting frameworks page).
2. **The version is immutable once used.** A rule set that can be edited after a submission cannot be an archived rule set.
3. **The change is recorded with its reason.** A rule change with no reference to the instrument that caused it is an undocumented change.
4. **The old version remains executable.** §4.5: re-running last quarter's return on this quarter's system requires the old version to still exist, not merely to be documented.

### 9.4 The parallel run

A **parallel run** is the period in which the new rule set and the old one are both executed, and the differences are decomposed — definitional, data, or defect — before the new set goes live. It is the single most cost-effective control at link 6 and the first thing to be cut when the deadline tightens.

What a parallel run needs to be worth its cost:

- **Both runs on the same data snapshot.** Otherwise the difference is uninterpretable.
- **A difference decomposition, not a variance.** The output is a list: X million of the change is the definitional change the rule intends; Y thousand is a mapping that did not move; Z is a defect.
- **A defined acceptance criterion** before the run starts, agreed with the accountable executive rather than with the project.
- **A fixed number of reference dates.** One is a smoke test; two consecutive dates is a parallel run.

What it is not: an Excel comparison of two totals, produced by the project team on the weekend before go-live.

### 9.5 Where the arithmetic itself is documented

The capital arithmetic — risk weighting, own funds, the ratio stack — is not this guide's subject and is not re-taught here: the [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md) owns the calculation, and the [Treasury & ALM Guide](treasury_alm_guide.md) owns the liquidity ratios. What belongs to this guide is only the chain-level consequence: **the calculation layer is where a correct number becomes an incorrect one without any data being wrong**, because the rule version is wrong. That is the failure that a reconciliation cannot detect (both sides agree), that a validation rule may not detect (the submission is internally consistent), and that only a version check and a parallel run will catch.

---

## 10. Submission and Validation

### 10.1 The format, for three regimes

| Regime | Format | Verified at | Notes |
|---|---|---|---|
| EU — COREP / FINREP under the EBA ITS | Data Point Model plus an XBRL taxonomy; validation rules distributed separately | EBA reporting frameworks page (read 27 December 2026): the DPM "identifies all the business concepts and its relations, as well as validation rules"; the XBRL taxonomy presents them "in the technical format of an XBRL taxonomy"; authorities "may choose to use the proposed XBRL taxonomy or a similar one for collecting data from credit institutions" | The reporting framework is versioned by release (4.0, 4.1, 4.2, 4.3, 4.4) with module-specific application dates |
| US — FFIEC 031/041 Call Report | Submitted electronically to the FFIEC Central Data Repository (CDR) | FDIC FIL-1-2026 (9 January 2026): data "must be submitted electronically to the Central Data Repository (CDR)"; as of that letter, multi-factor authentication is fully implemented in CDR and users who have not registered "will be unable to submit" their Call Report | Call Report series is the same filing family as the FR Y-9C in the sense that both instruct the reporting entity on verification, signatures and amended reports |
| Singapore — MAS Notice 610 | XML (published schemas, versions 1.0/2.0/3.0 across 2019–2021) or the Excel submission template; separate "Business Validation Rules in DCG" file | MAS Notice 610 notice page (read 27 December 2026): reporting template dated 16 May 2024 effective 1 July 2024, XML schema versions, Excel templates, "Notice 610 - Business Validation Rules in DCG (Version 1.3) Dec 2021" | The notice is made under s26(1) of the Banking Act (Cap. 19) |

The common shape is worth noting: in all three, the **format is not the bank's choice** — it is published, versioned, and changed on the supervisor's calendar. The bank's submission gateway exists to conform to a specification it does not own.

### 10.2 The validation and rejection loop

Validation happens in three layers, and the bank should expect to operate all three.

**Layer 1 — published validation rules.** The EBA publishes validation rules "associated with a framework release", which "can be subject to change as part of an 'updated validation rules package' (published around two months before the first reference date of a framework release) or as part of a 'small validation rules package' (published every quarter)" (EBA reporting frameworks page). The practical consequence for the calendar in §6: **the rules can change between your dry run and your submission**, and the bank's process must have a step that checks the rules package version at a defined point in the close.

**Layer 2 — the supervisor's additional checks.** The ECB publishes "a set of extra data quality checks in addition to those already included in the European Banking Authority's supervisory reporting frameworks", issued pursuant to Article 4(1) of Decision ECB/2023/18 of 17 August 2023, with significant institutions "strongly encouraged to ensure compliance with the checks before reporting to the NCAs" (ECB, *Additional supervisory data quality checks*, page read 27 December 2026; the list was "updated on 30 October 2026", aligned to EBA DPM-XL specifications, with the next update to be published before the end of April 2027 for a first reference date of 30 June 2027). This layer is the clearest illustration of a supervisor checking the *chain* rather than the arithmetic: the checks are the supervisor's own reconciliation and plausibility tests, run on the bank's submission, before the bank's own submission has been accepted as final.

**Layer 3 — proprietary and internal checks.** The bank's own cross-template and cross-return checks, whose job is to catch what the published rules do not: the same exposure reported differently in two returns for the same date; the defaulted exposure that exceeds the non-performing exposure; the RWA movement with no counterpart in the exposure movement.

The **rejection loop** is where these converge. A submission is prepared, validated locally, transmitted, acknowledged, and then either accepted or returned with rule identifiers. Two disciplines make the loop survivable. First, **the rejection reason is logged as a break** and goes into the same ageing register as §5.3 — a rejection is a reconciliation failure that the supervisor noticed first, which is the worst possible order. Second, **the loop has a budget**: if the bank's process cannot absorb a rejection and a re-review inside the window, the process is relying on not being rejected, and the deadline is not negotiable (§6.3).

### 10.3 Sign-off, and who is actually accountable

The last link before archive is the signature, and the literature on this is thinner than on any other link — which is telling, because it is the link that converts a number into a representation.

What is verifiable:

- Regulators require the return to carry a verification. The Federal Reserve's FR Y-9C instructions contain a general instruction headed **"Verification and Signatures"** (GEN-6) and a separate one headed **"Amended Reports"** (GEN-7) (FR Y-9C instructions, contents page, effective September 2018).
- The ECB requires that manual overrides and sign-offs be documented and audit-trailed (ECB Guide, May 2024, §3.5(5)) and that a validation function independent of the data governance and RDARR processes ensure "the institution's RDARR processes are functioning as intended" (§3.3(3)).
- The Basel Committee's P1 requires governance arrangements for risk data aggregation and reporting consistent with the Basel Committee's governance standards, and P7 requires that reports "should be reconciled and validated" (BCBS 239, January 2013; read the principle text in the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) §2 and §4).

What this guide asserts as a practice norm rather than a quoted rule: a sign-off that names a committee is not a sign-off. The chain of evidence terminates in a person who can be asked, six months later, "did you see the break, and did you see the adjustment"; and the sign-off sheet must therefore carry, for each return, the preparer, the reviewer(s), the accountable executive, the date and time, the reconciliation pack version, the adjustments applied, and the open breaks (with their remediation dates). Where national law makes the accountable person a named statutory officer, the practice norm becomes a legal one; where it does not, the supervisor still asks.

### 10.4 What a restatement means

A restatement — an amended or resubmitted return for a reference date already submitted — is, in the terms of this guide, the discovery that a reconciliation was not run, or was run and overridden (§1.2, corollary). Three things are true of every restatement and should be built into the process as assumptions:

1. **It is dated.** The amended report has its own submission date and reference date, and the archive must hold both the original and the amendment with the reason for the change.
2. **It has a cause class.** Error in data, error in rule, error in scope, or a definitional change applied retrospectively. The class determines the remediation: the first is a data-quality finding, the second a release-process finding, the third a scope-governance finding, the fourth a change-control decision.
3. **It is more expensive than the reconciliation would have been.** Not in fees — in supervisory attention. A bank that restates a COREP return has told its supervisor that its risk-to-finance reconciliation did not catch a difference of the size of the restatement; and the supervisor's next inspection will look exactly there (§11).

The Federal Reserve's instruction book therefore treats amendments as a first-class instruction rather than an afterthought: "Amended Reports" sits immediately after "Verification and Signatures" in the general instructions (FR Y-9C instructions, GEN-6, GEN-7).

---

## 11. What a Regulator Inspects

### 11.1 The evidence pack

The deliverable of the chain is the evidence pack, and §2.3 lists what is in it. What an inspection does is pick a thread out of it and pull. The threads are predictable:

- **The lineage thread.** Here is a cell. Walk me back to the transaction. Show me the control at each hop. Show me the mapping as it stood at the reference date.
- **The reconciliation thread.** Here is the risk-to-finance difference. Show me the permanent differences, the timing differences, the errors. Show me the adjustment that closed it, and who approved it.
- **The scope thread.** Here is a template that says "consolidated". Show me the entity list, how it was produced, and why this entity is in it and that one is not.
- **The rule-version thread.** Here is a number that changed between two quarters. Show me the rule change, the release, and the parallel run.
- **The exception thread.** Here is a validation override. Show me the reason, the approver, and the ticket.

Each thread starts from a number and ends at a person or a change record. That is the structure of "show me how you know".

### 11.2 The 2018 method: lineage exercise and fire drill

The ECB's thematic review is the richest public window into how this is tested, and it should be read as a description of the inspection technique, not only as a report on findings. Two instruments stand out.

**The data lineage exercise**, applied to "two selected data points", assessed "credit institutions' ability to manage the data life cycle, from the original data source through the process and application chain, taking account of the controls applied" (ECB 2018, §1). Two data points, chosen by the supervisor, not by the bank. This is why a lineage tool that covers only the data points the bank finds interesting is worthless.

**The fire drill**, which assessed "credit institutions' ability to aggregate and report a number of selected data points in an accurate, comprehensive and timely manner **under time pressure**", with each institution's independent internal audit department or internal validation unit asked to produce an independent validation report on the "agreed upon procedures" required by operating guidelines, using procedures "as per International Standard on Related Services (ISRS) 4400" (ECB 2018, §1 and footnote 8). The bank's own third line attested to the result of the exercise. That is the most demanding form of the "show me how you know" question yet published: not "show me your lineage document", but "produce this number now, under a clock, and have your independent function vouch for how you did it".

The findings from those instruments are set out in §5 and §7 above, and the overall verdict is on record: "the implementation status of the BCBS 239 principles within the sample of significant institutions is unsatisfactory, which is a source of concern"; "none of those significant institutions — some of which are classified as global systemically important banks — have fully implemented the BCBS 239 principles" (ECB 2018, executive summary).

### 11.3 The 2024 position, and the trajectory

The ECB's May 2024 guide is blunt that the position did not improve on the timescale the 2016 deadline implied: "the progress made by significant institutions to date has been generally insufficient … adequate RDARR capabilities are still the exception and full adherence to the BCBS 239 principles has yet to be achieved" (ECB Guide, May 2024, §1), against a 2019 letter from the Chair of the SSM Supervisory Board to all significant institutions urging "substantial and timely improvements". The Basel Committee's own progress report of November 2023 covers 31 G-SIBs designated 2011–2021 and records that "nearly 10 years after the initial publication of the Principles and seven years after the expected date of compliance, banks are at different stages in terms of alignment", with "significant work remaining at most banks" (bis.org, published 28 November 2023).

The supervisory principles themselves — review, remedial action including Pillar 2, and home/host cooperation — are P12–P14 and are treated in the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) §5. What this guide adds is the observation that the mechanism of supervision here is not a fine-first regime: it is an inspection regime that produces findings, letters and supervisory measures, and the sanctions arrive later, for specific breaches.

### 11.4 Enforcement: what is actually on the record

One case could be verified at source during this pass, and it is directly about the reporting chain rather than about conduct, AML or markets.

**ECB sanctions J.P. Morgan SE, 19 February 2026.** The ECB imposed "two administrative penalties totalling €12.18 million (€12,180,000)" after the bank "reported wrongly calculated risk-weighted assets". The facts, as stated by the ECB: between 2019 and 2024 the bank "reported lower risk-weighted assets than it should have done"; for "15 consecutive quarters, the bank misclassified corporate exposures and applied a lower risk-weight for credit risk to them than what banking rules prescribe"; and for "21 consecutive quarters, unduly excluded certain transactions when calculating risk-weighted assets for its credit valuation adjustment risk". The ECB found that the bank "committed both breaches with serious negligence, driven by evident deficiencies in its internal processes", and — the sentence that belongs in every chapter of this guide — "**The bank's internal controls did not detect the breaches in a timely manner**." The consequence the ECB names is a statement about the chain, not the arithmetic: the bank "reported wrongly calculated figures to the ECB, therefore preventing the ECB from having a comprehensive view of its risk profile", and "as a result of underestimating its risk-weighted assets, the bank reported higher capital ratios than it should have done". Severity: the credit-risk breach was classified "severe" and the CVA breach "moderately severe". Legal basis: Article 18 of Council Regulation (EU) No 1024/2013 (the SSM Regulation); the penalty methodology is the ECB's *Guide to the method of setting administrative pecuniary penalties* (2021). The bank "may challenge the ECB's decision before the Court of Justice of the European Union" (ECB Banking Supervision press release, 19 February 2026).

Read that case against §2's twelve links. A misclassification of corporate exposures sustained for 15 consecutive quarters is not a calculation error; it is a failure of links 4 through 9 sustained across fifteen closes, with the reconciliation and validation layers failing to produce a difference that anyone escalated. Twenty-one quarters for the CVA exclusion is the same failure in a second, separately-owned chain. **The supervisory observation is not "the rule was applied incorrectly" — it is "the chain did not notice".**

Nothing else of this kind could be verified in this pass: no Federal Reserve or OCC enforcement action specifically for regulatory-reporting control failure, and no MAS action, was located at a primary source during the verification window. That is recorded as a gap, not as evidence of absence (§16, §17).
---

## 12. The Architecture

### 12.1 The components

Seven components carry the chain. Each is described here by what it must *hold* and what it must be able to *answer*, because those two questions are what an inspection tests, and because the vendor name of the component is the least interesting fact about it (the market: [Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md) §9.3; the hub pattern in its §9.4).

| Component | What it holds | What it must be able to answer |
|---|---|---|
| **Reporting data model** | The concepts of the submission, mapped to the bank's own data: the DPM-equivalent of the return, plus the entity, product, counterparty and account hierarchies | "Which of my attributes feeds this cell, and under which mapping version?" |
| **Reporting mart** | The reconciled, adjusted, reference-date-stamped data at the granularity the templates require — one row per exposure, position or balance | "What was this cell's value before the adjustment?" |
| **Rules engine** | The calculation, mapping and derivation rules, with effective-from and effective-to dates and a version | "Which rule version produced this cell for this reference date, and what changed since the prior release?" |
| **Workflow** | Who did what, when: preparation, review, approval, attestation, with tasks, deadlines and escalation | "Who approved this adjustment, when, and what evidence did they see?" |
| **Audit trail** | The immutable record of every change to a reported value: user, timestamp, previous value, new value, reason | "Show me every change to this cell between the first run and the submission." |
| **Reconciliation platform** | The rules for each reconciliation, the control totals, the breaks, their classification, owner and age | "How many breaks were open at the submission date, how old were they, and what closed them?" |
| **Submission gateway** | The format conversion (DPM to XBRL, or the national format), the validation rule set, the transmission, the acknowledgement | "What exactly did we send, at what time, under which rules package, and what did the supervisor acknowledge?" |

### 12.2 The two properties that matter more than the component list

**Date-stamping.** Every row in the mart, every rule in the engine, every mapping in the model, every validation rule in the gateway carries the reference date or the effective date it applies to. Without this, none of §4.5's reproducibility questions can be answered and the archive is a PDF. With it, the chain is re-runnable. Date-stamping is the cheapest architectural decision on the list and the one most often deferred.

**The audit trail is not the workflow log.** They are two different records answering two different questions — "who approved it" versus "what changed" — and the second must survive a change of workflow. An approval recorded only in a workflow tool that is later replaced leaves an attestation with no evidence behind it.

### 12.3 The hub, by reference

The **regulatory hub** — a central data store for regulatory data across returns, with a central repository of validation and transformation rules, unified lineage and a standardised reconciliation engine — is described in the [Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md) §9.4, together with its three implementation patterns (greenfield unified platform, hub-and-spoke, incremental convergence), its challenges (taxonomy, consolidation scope and valuation differences; data ownership upstream; performance) and its realistic form, the "controlled federation" in which the hub holds the authoritative version of the regulatory number and the source systems remain authoritative for positions.

This guide does not restate it, but adds one observation from the chain's point of view: the hub pattern is a bet on **link 4 and link 8 being the same link**. Whether that bet pays depends entirely on whether the bank's reconciliation at link 5 and its lineage at link 4 can survive a single data model serving a dozen taxonomies — which is why the sibling's challenge list begins with the observation that each return uses different taxonomies, thresholds, consolidation scopes and valuation bases, and why the answer is not "one data model" but the Basel Committee's footnote 16: multiple models are acceptable if the reconciliation between them is robust and automated.

### 12.4 Build versus buy, in one paragraph

The build-versus-buy question is usually posed wrongly — as a choice between a platform and a team — when the real question is which of the seven components in §12.1 the bank intends to differentiate on. The **pattern** is not: the data model, the rules engine and the submission format are defined by the standard-setter and the regulator, which means the specification is public and the vendor's advantage is currency and content rather than originality (EBA publishes the DPM, the taxonomy and the validation rules; MAS publishes the XML schema and the validation rules file; the Federal Reserve and FFIEC publish the instructions and the edits). The **reconciliation platform, the workflow and the audit trail** are the three where a bank's own estate is genuinely different from every other bank's, because they encode its ledger structure, its entity hierarchy and its approvals; these are where build, or a heavily configured buy, earns its cost. And the **evidence pack** — the assembly of lineage, control totals, breaks and sign-off for a supervisor — is the component most often left to be assembled by hand at inspection time, which is the most expensive possible moment to assemble it. Buy the format currency; build the reconciliation and the evidence trail; and treat any component that cannot date-stamp its own output as not yet bought.

---

## 13. The Change Problem

### 13.1 A rule arrives

A new rule arrives the way rules arrive: as a publication with an application date. It is useful to take a real one and trace the chain. The EBA's reporting framework 4.0 is applicable "from 12/2024, module specific from 03/2025", with the changes described as "changes and new requirements in relation to CRR3/CRD6 in COREP and IF class 2"; framework 4.1 applies module-specifically from 06/2025; 4.2 from 12/2025 (including "update of all modules version due to the finalisation of the data dictionary transition to DPM 2.0 and new glossary"); 4.3 in Q3 2026 for a 12/2026 start; 4.4 is expected in Q3 2026 with phase 1 applying from 12/2026 and phase 2 from 09/2027 (EBA reporting frameworks page, read 27 December 2026).

Read that sequence as a change calendar rather than a compliance fact. **The rule arrives with a reference date attached, and the reference date is not a negotiation.** The bank's question is never "when does the rule apply" — that is published — but "what has to be true of the chain by the first reference date".

### 13.2 Impact analysis across the chain

The impact analysis that is worth doing walks the twelve links and asks a single question at each: *does this rule change what this link must produce?*

| Link | The question | Typical answer |
|---|---|---|
| 1–2 Source of truth, sub-ledger | Does the rule need an attribute that does not exist at origin? | Often yes — a new split of an exposure class requires a field the loan system was never asked for, and a *historical* value of it for comparatives |
| 3 General ledger | Does the rule change the accounting figure, or only its classification? | Usually classification — but if it changes the accounting figure, the close calendar changes with it |
| 4 Data layer | New mapping, new hierarchy, new dimension | The most common and most underestimated impact: a new column is a pipeline change, a new dimension is a modelling change |
| 5 Adjustment | Does the rule make the old permanent difference no longer permanent? | The quiet killer: an adjustment that was a valid definitional difference becomes an error, and the register has to be re-based |
| 6 Calculation | New rule, new parameter, new effective date | The visible part, and usually the part that is managed |
| 7 Consolidation | Does the scope change? | A change to the prudential scope of an entity type is rare and severe; a change to a threshold or a treatment is common |
| 8 Report | New template, renumbered rows, revised instructions | The part the project tracks, because it is measurable |
| 9 Validation | New rules, changed thresholds, new cross-template checks | Arrives in a *separate* package, on a separate schedule (§10.2) |
| 10–12 Submission, attestation, archive | New format version, new sign-off requirement, new archive content | The archive consequence is the one discovered last and matters most (§4.5) |

The reason to write this table rather than trust intuition: **the effort distribution is the inverse of the visibility distribution**. The most visible change (the template) is the cheapest; the least visible (the data attribute that must exist historically, the adjustment register that must be re-based, the archive that must retain a new content type) is the expensive one.

### 13.3 The data model change, specifically

A new dimension or attribute is a data-model change and it has three properties that distinguish it from a code change:

- **It has a population problem.** A new field can be populated from a system for the *current* date; populating it *historically* requires going back to a source that may have been archived under a different structure. Comparatives are where this bites, and comparatives are usually due at the same time as the first reference date under the new rule.
- **It has an ownership problem.** The field belongs to a business line, and its definition has to be agreed by a data owner; the ECB's requirement that data owners be "responsible for key risk indicators and critical data elements throughout the complete aggregation process (front to end)" (ECB Guide, May 2024, §3.3(1)) is a requirement about the *owner*, not about the field.
- **It has a mapping problem.** The new attribute must be mapped through the DPM-equivalent into every template that will use it, and those mappings must be versioned (EBA: XBRL taxonomy and validation rules per framework release).

### 13.4 The parallel run, again, and the deadline arithmetic

The parallel run of §9.4 is scheduled backwards from the first reference date: one full cycle to run both rule sets, one to decompose and fix differences, one to re-run with the fixes. Which means **a rule with a reference date in March requires the new rules to be executable by the preceding November** — a fact that a legislative timeline never mentions and that a delivery plan always discovers late.

The complication is that the rule set itself can move under the bank during that period, because validation rules are re-packaged on the standard-setter's schedule ("updated validation rules package" ~two months before the first reference date, plus a "small validation rules package" every quarter — EBA reporting frameworks page) and the supervisor can add its own checks at any time on its own cadence (ECB: list updated 30 October 2026, next update before end-April 2027 for a 30 June 2027 reference date, §10.2). **The target the bank is aiming at is itself moving, at three different speeds in three different documents.**

### 13.5 Why rule changes and system changes run on different clocks

This is the structural reason link 6 is a permanent project risk and will not be solved by better project management. The three clocks are:

- **The legislative clock** — measured in years, with effective dates fixed by the instrument and sometimes by an implementing act published months later. Its changes are external, unalterable and sometimes late.
- **The standard-setter's technical clock** — measured in quarters, with releases, taxonomies and validation packages published against reference dates. Its changes are frequent, versioned and partly predictable.
- **The bank's delivery clock** — measured in release cycles, with freeze periods, audit windows, change advisory boards and a December freeze that is frequently the last quarter before the first reference date.

The bank cannot align the first two to its own calendar, and cannot move its third as freely as its regulator assumes. What the chain does instead is **decouple**: it pins a rule version to a reference date (§9.3), keeps the old version executable (§4.5), and runs the parallel (§9.4). That decoupling is the only mechanism in the chain that converts three clocks into one calendar, and it is the part that survives contact with supervision least often — because when the deadline tightens, the parallel run is cut first.

---

## 14. The Case Against the Thesis

Four objections. Each is stated in the strongest form the evidence allows, and none is adjudicated. §14.6 sets out what evidence would settle them.

### 14.1 "The number belongs to the regulator's taxonomy, not to the bank"

The strongest form: what the supervisor receives is an XBRL instance whose cells are defined by a Data Point Model the bank did not write and does not own (EBA: the DPM "identifies all the business concepts and its relations, as well as validation rules"; authorities "may choose to use the proposed XBRL taxonomy or a similar one" — EBA reporting frameworks page). The supervisor's checks compare cells to cells: cross-template, cross-period, cross-return. Nothing in that process looks at the bank's general ledger, its sub-ledgers or its entity hierarchy. On this view the chain is internal plumbing of no interest to anyone outside the bank, and the "chain of evidence" is a bank-side concept the supervisor indulges because it is easier than specifying what it actually wants.

The evidence in favour is real. The supervisor's own published artefacts are template-side: validation rules, additional checks, taxonomies, DPM releases. The ECB's additional data quality checks are "aimed at enhancing the quality of supervisory reporting data" and are defined by reference to templates and DPM-XL (ECB, additional checks page). And the most dramatic enforcement case this pass verified, the J.P. Morgan sanction, was a breach of *reporting rules* about risk-weight classification — the ECB's stated injury was that it was "prevented … from having a comprehensive view of its risk profile", a statement about the information the supervisor did or did not get.

The counter-evidence, which is why the objection is stated rather than dismissed: the ECB's own thematic review reached past the submission to the lineage and the drill (ECB 2018, §1), and its 2024 guide puts supervisory reporting *inside* the scope of the data governance framework — the framework "should be applicable to … financial and supervisory reporting processes, and should cover the entire lifecycle of the data" (ECB Guide, May 2024, §3.2), with an explicit work-programme commitment to "an enhanced focus on the data quality of institutions' supervisory reporting" (§4).

### 14.2 "Reconciliation is a cost centre — the supervisor only ever sees the return"

The strongest form: a supervisor can only act on what it observes; what it observes is a submission; therefore the bank's reconciliation is a private virtue with no supervisory payoff. And the enforcement record appears to agree: this pass found **one** verified enforcement action about reporting, and it was about the rule being applied wrongly for years, not about a failed reconciliation. A bank that submits accurate numbers is compliant; a bank that submits inaccurate numbers is caught by the supervisor's own cross-checks (the ECB's additional checks exist precisely so that the supervisor does not have to rely on the bank's reconciliations). On this view reconciliation is a finance cost to be minimised and automated, and the cheaper version of the chain is the better one.

The evidence in favour: the existence of the supervisor's own additional checks is an admission that the bank's internal controls may not catch what matters — the checks were issued under Decision ECB/2023/18 and significant institutions are asked to comply *before* reporting to their national authority (ECB, additional checks page). And the J.P. Morgan finding that "internal controls did not detect the breaches in a timely manner" shows that the supervisor's detection, not the bank's, is what closed that case.

The counter-evidence: if reconciliation were cost-free, no supervisor would inspect it — and they do, by the lineage and fire-drill methods of §11.2. Moreover the supervisor's additional checks are *arithmetic and plausibility* checks, not lineage checks; they can find a number that does not tie to another number, but they cannot find a number that ties and is wrong (the "coincidence check" problem of §3.7). The ECB's 2018 lineage exercise was the one instrument that tested the path rather than the output, and it was the instrument that produced the finding about the silos.

### 14.3 "This is a finance problem, not an architecture problem"

The strongest form: the chain's artefacts — the close, the journal, the sign-off, the attestation — are produced by finance, on finance's calendar, under a controller's authority. The regulator's own instruments name the management body, not the CTO: the ECB's first of seven areas of concern is "responsibilities of the management body" (ECB Guide, May 2024, §3.1), and RDARR was "the worst-rated sub-category of **internal governance** in the 2023 SREP cycle" (§1, footnote 9) — governance, not technology. On this view the problem is accountability and process; the architecture is where the accountability lands.

The evidence in favour is strong and specific. The 2018 review's five areas of concern under P1 are about accountability, ownership and management attention — including "a lack of strategic attention at executive and senior management level, resulting in insufficient support for and visibility of risk data aggregation projects". Its P2 concerns, by contrast, describe the technology as a *symptom*: "silo-based IT architecture for different reporting purposes had led to a lack of integrated solutions". And the 2024 guide locates the root causes in project management and the role of the management body.

The counter-evidence: the same review's P2 section lists, as a distinct concern, that "some credit institutions had limited drill-down capabilities, with IT risk platforms unable to manage information for individual customers at transaction level" — which is a data-architecture fact that no governance arrangement can substitute for, and which is the precondition for the lineage exercise of §11.2. A management body that is fully accountable and has no transaction-level data produces accountability reports.

### 14.4 "The chain is a mesh, not a line, and the metaphor is wrong"

The strongest form: real data estates are many-to-many. One source system feeds several returns; one cell is fed by several sources; the same data serves internal risk reporting, financial reporting and supervisory reporting simultaneously (the ECB's scope requirement explicitly covers all three: ECB Guide, May 2024, §3.2). There is no "last link" because a submission is not an endpoint — the data is consumed again by the supervisor, fed back in benchmarks, compared across peers, and in stress exercises re-aggregated. And the Basel Committee itself concedes the plurality: "banks do not necessarily need to have one data model; rather, there should be robust automated reconciliation procedures where multiple models are in use" (BCBS 239, footnote 16). On this view the linear chain is a simplifying fiction, and the useful object is a graph with cycles — because the chain *re-runs* (the same quarter is calculated, adjusted, re-calculated, submitted, restated), and a cycle is exactly what a "chain" cannot represent.

The evidence in favour: the EBA's own vocabulary is a *model* and a *taxonomy*, not a pipeline; the ECB's guide describes the data governance framework as covering "the entire lifecycle of the data (i.e. all processes from data origination, capture and aggregation to reporting)" — a lifecycle, not a chain; and the operational reality of a close (multiple re-runs, late data, adjustments that invalidate a prior run) is iterative by construction.

The counter-evidence: every supervisory instrument named in this guide, without exception, asks questions that presume direction — "from the original data source through the process and application chain" (ECB 2018, §1); "starting from data capture and including extraction, transformation and loading" (ECB Guide, §3.4); lineage that enables tracking "back the source of the issue in a timely manner" (footnote 23). The metaphor of a direction is not an aesthetic preference; it is the shape of the question a supervisor asks, and a bank that models its estate as a mesh still has to answer the question in a line.

### 14.5 What all four objections share

They are not four different complaints. They share one premise: **the value of the chain is judged by the supervisor's cost, not the bank's.** Each objection is strongest when the supervisor is imagined as a reader of returns, and weakest when the supervisor is imagined as an inspector of paths — and the documented practice of the ECB since 2016 is the second. Which is why the objection with the most evidence behind it, §14.3, is also the one that implies an answer: if this is a governance problem, then the architecture question is not "does the chain exist" but "who is accountable for the link that failed", and that question is asked in every one of the four framings.

### 14.6 What would settle it

Not an argument — evidence of four specific kinds: (i) whether supervisory findings and measures in this domain are dominated by governance citations or by data-architecture citations (the 2024 guide's footnote 9 counts in governance's favour); (ii) whether restatements and sanctions cluster where no reconciliation existed, or where the rule version was wrong (the J.P. Morgan case counts in the rule-and-control direction, not the reconciliation direction); (iii) whether the supervisor's own additional checks ever catch what the bank's reconciliations did not, which would falsify §14.2; and (iv) whether banks that model their estate as a graph produce materially better lineage answers than banks that model a line — a question nobody has published an experiment on, and which is recorded here as open.
---

## 15. A Cymbal Bank Worked Example

*Illustrative. Cymbal Bank, its obligor and every figure below are constructed for this guide; all arithmetic is shown and closes. The regulatory mechanics referred to (CRR Article 178 default, IFRS 9 credit impairment, COREP/FINREP template populations) are the real ones cited in §3 and §16; the numbers are not from any institution.*

### 15.1 The position

Cymbal Bank's Singapore booking entity has one facility with **Meridian Freight Pte Ltd** (illustrative), a corporate obligor:

- Term loan, drawn principal **SGD 24,000,000**, of which one instalment of **SGD 1,800,000** (principal 1,650,000 plus interest 150,000) has been unpaid since 1 October 2026 — **91 days past due at 31 December 2026**.
- Interest accrued but unpaid at 31 December 2026: **SGD 150,000**.
- Unamortised arrangement fees at 31 December 2026: **SGD 60,000**.
- No other facility with the group.

The banking mechanic the example turns on: **default is an obligor-level status triggered by days past due on a material obligation** (CRR Article 178(1)(b)), and the facility-level option in Article 178(1) is available only for retail exposures. So the whole relationship is defaulted, and the number that travels down the chain is not the overdue instalment — it is the exposure, plus the accrued interest, minus whatever the accounting rules net off. That last clause is where the chain breaks.

### 15.2 Link 2–3: what the books say

The loan sub-ledger holds the facility as: principal 24,000,000; accrued interest 150,000; unamortised fees (60,000). The general ledger, applying the effective-interest method, carries a **gross carrying amount** of:

```
24,000,000 principal + 150,000 accrued interest − 60,000 unamortised fees = 24,090,000
```

The asset is **credit-impaired** at 31 December 2026 under IFRS 9 (an event with a detrimental impact on estimated future cash flows has occurred — 91 days past due on a material obligation), so it is individually assessed. The loss allowance, at an illustrative 40% of gross carrying amount:

```
40% × 24,090,000 = 9,636,000    →    net carrying amount 24,090,000 − 9,636,000 = 14,454,000
```

### 15.3 Link 4–6: what the risk system says, before the break is found

The risk mart is built from the daily extract of 31 December 2026 that ran at **06:00**, because the risk re-run is scheduled against an early extract to protect the internal deadline. The interest accrual for the facility posted at **14:32**. The extract therefore carries principal and nothing else:

```
risk mart "exposure" for the facility at 31 December 2026 = 24,000,000
```

The calculation layer applies the prudential definition: exposure value **includes** accrued interest and **does not net** unamortised fees. The exposure value the facility should carry is therefore:

```
24,000,000 principal + 150,000 accrued interest = 24,150,000
```

The defaulted exposure the risk system is about to report is **24,000,000**. The expected loss on the prudential measure, at an illustrative LGD of 45% and PD of 100%:

```
45% × 24,150,000 = 10,867,500
```

Note the same word, two numbers, neither wrong: the accounting loss allowance is **9,636,000** (a probability-weighted expected credit loss on the gross carrying amount, at 40%), and the prudential expected loss is **10,867,500** (PD 100% × LGD 45% × exposure value 24,150,000). The gap is not an error; it is the definitional difference of §3.

### 15.4 Link 5: the reconciliation that finds it

The risk-to-finance reconciliation for the defaulted population at 31 December 2026 compares the two measures **and explains the difference**. The bank's documented permanent difference for this facility is the unamortised fee: the prudential measure does not net it, the accounting measure does.

| Step | Amount (SGD) |
|---|---|
| Accounting gross carrying amount (link 3) | 24,090,000 |
| Add back: unamortised fees not netted in the prudential measure (documented permanent difference) | 60,000 |
| **Expected exposure value** | **24,150,000** |
| Risk mart exposure value before adjustment (link 4) | 24,000,000 |
| **Break** | **150,000** |

The break is 150,000 — exactly the accrued interest. It is classified **timing**, root cause identified as the extract schedule (the 06:00 run precedes the 14:32 accrual), aged one day, ticketed **RRC-2027-014**. Had the analyst accepted the difference as "definitional" without decomposition, the permanent difference would have been recorded as 60,000 + 150,000 = 210,000 and the error would have travelled to the return dressed as a policy difference. **This is the moment §3.7 is about.**

### 15.5 Link 5: the adjustment

| Attribute | Value |
|---|---|
| Amount | **+150,000** to the risk mart, facility Meridian Freight |
| Reason code | Timing (accrual posted after extract) |
| Preparer / approver | Regulatory Reporting Analyst / Risk Data Manager (two distinct people) |
| Evidence | GL posting reference for the 14:32 accrual; sub-ledger accrued-interest record |
| Root cause ticket | RRC-2027-014 — extract schedule to move after the accrual for month-end dates |
| Control total, before → after | Defaulted exposure population control total: 24,000,000 → **24,150,000** |
| Permanent fix | Re-run the 31 December extract post-accrual and re-run the risk mart (the adjustment becomes redundant for the restatement comparison, but is retained in the audit trail) |

After the adjustment the reconciliation reads: risk 24,150,000 against accounting 24,090,000, difference **60,000**, classified permanent, documented, zero open breaks.

### 15.6 Link 8–10: what the return now contains

| Cell (illustrative naming) | Value (SGD) | Source of the number |
|---|---|---|
| Financial-reporting template — non-performing exposures, gross carrying amount | **24,090,000** | Accounting (link 3), by instruction |
| Supervisory-reporting credit-risk template — defaulted exposures, exposure value | **24,150,000** | Risk mart after adjustment (link 6), by instruction |
| Cross-template difference | **60,000** | Documented permanent difference: unamortised fees |
| Risk-weighted exposure, illustrative standardised risk weight 100% | **24,150,000** | Calculation layer |
| Own funds requirement, illustrative 8% | **1,932,000** | Calculation layer |

The capital arithmetic is illustrative and belongs to the [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md); what matters for the chain is that the two templates quote **different numbers for the same obligor on the same date, and the submission explains why** — 60,000, no residual. A submission in which the two cells differ by 210,000 has recorded an error as a policy difference; a submission in which they differ by 60,000 has done its job.

### 15.7 Link 11: the attestation

The sign-off sheet for the reference date, signed 22 January 2027, carries:

- **Preparer**: Regulatory Reporting Lead (A. Tan, illustrative); **Reviewer**: Financial Controller (M. Ruiz, illustrative); **Accountable executive**: Group Head of Finance (S. Iyer, illustrative).
- Reconciliations run: **3** (sub-ledger to GL; GL to financial-reporting template; risk to finance).
- Breaks found: **1** — SGD 150,000, timing, closed by adjustment, aged 1 day.
- Breaks open at sign-off: **0**.
- Permanent differences documented: **1** — SGD 60,000, unamortised fees, with the policy reference.
- Adjustments applied: **1** — +150,000, four-eyes approved, ticket RRC-2027-014.
- Lineage extract attached for the two cells in scope; DPM/taxonomy release and validation-rules package versions recorded.
- Validation: all published rules passed; **2 quality warnings overridden** with reasons recorded; 0 errors.

The signature is the point. The numbers were produced by systems; the statement that they are complete and accurate is made by three people who can be asked about it.

### 15.8 The counterfactual: the restatement

Now remove link 5. Suppose no reconciliation was run, or the difference was accepted as 210,000 of "definitional difference", and the return was submitted with the financial-reporting cell at 24,090,000 and the credit-risk defaulted-exposure cell at 24,000,000.

The disclosed permanent difference is supposed to be **+60,000** (risk above accounting). The submitted pair is **−90,000** (risk below accounting). The swing is 150,000, and it is unexplainable by the documented policy. A supervisor running a cross-template check sees a sign flip on a documented difference; a supervisor running the ECB's additional checks sees a defaulted-exposure population that does not tie. Cymbal Bank discovers it in February 2027, when the extract fix of ticket RRC-2027-014 goes live and the prior quarter is re-run as part of the parallel run.

The restatement then costs, measured in the chain:

```
Exposure value amended:        +150,000
Risk-weighted exposure:        +150,000   (100% illustrative risk weight)
Own funds requirement:          +12,000   (8% of 150,000)
Amended returns:                        2 (31 December 2026 quarterly; 30 November 2026 monthly, same defect)
Data-quality incidents:                 1, with severity assessment, root-cause analysis and a remediation date
```

Twelve thousand of own funds is nothing. What is not nothing is what the amendment says: that the bank's risk-to-finance reconciliation did not catch a difference equal to 100% of a quarterly accrual, and that the defect ran for at least two reference dates. **Every restatement is a reconciliation that was not run** — and in this case the reconciliation existed, was run, and was satisfied by a mis-classification of the break, which is the same failure one link further in.
---

## 16. Claims Audit

Every principle number, deadline, date, taxonomy, regime and quotation in this guide was checked at source during this pass. Verdicts: **verified** (read at the issuing body's own page or document), **flagged** (true but with a material qualification the reader must know), **rejected** (asserted elsewhere, not supported by the source).

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 1 | BCBS 239, *Principles for effective risk data aggregation and risk reporting*, published January 2013 (page dated 09 January 2013); 14 principles numbered in one sequence, P1–P2 governance and infrastructure, P3–P6 aggregation capabilities, P7–P11 reporting practices, P12–P14 supervisory review | **Verified** | BIS publication page and PDF, bis.org/publ/bcbs239.htm; read 27 December 2026 |
| 2 | The alternative numbering "P1–P5 governance / P6–P9 aggregation / P10–P11 reporting / P12–P14 supervision" | **Rejected** | Not present in the January 2013 text; the standard's own P12 refers to "the eleven Principles above". The [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) carries the same warning |
| 3 | G-SIBs designated in November 2011 or November 2012 must meet the principles by January 2016 (¶14); P12–P14 addressed to supervisors | **Verified** | BCBS 239, ¶14 and P12–P14 text |
| 4 | "BCBS 239 requires a bank to apply the principles to supervisory reporting" | **Flagged** | ¶18 states banks "may also benefit from applying the Principles to other processes, such as financial and operational processes, as well as supervisory reporting". The ECB treats applying them to financial and supervisory reporting as good practice (ECB 2018 report, footnote 11, citing BCBS *Progress in adopting the Principles*, March 2017, Appendix 2 §1.1) — good practice, not a quoted requirement |
| 5 | Reconciliation means "the process of comparing items or outcomes and explaining the differences" | **Verified** | BCBS 239, footnote 17 |
| 6 | Banks need not have one data model; where multiple models are in use there should be "robust automated reconciliation procedures" | **Verified** | BCBS 239, footnote 16 |
| 7 | ECB thematic review launched 2016, sample of 25 significant institutions, BCBS 239 as the benchmark; outcome "unsatisfactory"; none had fully implemented the principles | **Verified** | ECB, *Report on the Thematic Review on effective risk data aggregation and risk reporting*, May 2018, executive summary and §1 |
| 8 | The review included a "data lineage" exercise on two selected data points and a "fire drill" with independent validation on agreed-upon procedures under ISRS 4400 | **Verified** | ECB 2018, §1 and footnote 8 |
| 9 | ECB May 2024 guide: seven key areas of concern; 20-working-day expectation for internal risk reports; 40+ working days observed; "large-scale miscalculations … caused by reconciliation errors, extensive manual adjustments"; RDARR worst-rated internal-governance sub-category in the 2023 SREP cycle | **Verified** | ECB, *Guide on effective risk data aggregation and risk reporting*, May 2024, §1, §3.1–3.7, §3.6, footnotes 7 and 9; publication date 3 May 2024 per the document's file reference |
| 10 | CRR Article 178(1) default definition: "unlikely to pay" or "more than 90 days past due on any material credit obligation"; facility-level option for retail exposures; materiality threshold set by the competent authority | **Verified** | EBA Interactive Single Rulebook, Article 178, source EUR-Lex consolidated text of 26/06/2026; read 27 December 2026 |
| 11 | IFRS 9 defines a credit-impaired asset as one where "one or more events that have a detrimental impact on the estimated future cash flows … have occurred" | **Flagged** | Wording verified in the World Bank CFRR training reproduction and Deloitte's IFRS 9 learning module; the IASB's licensed text was not opened. The substantive point (IFRS 9 has no "default" definition and no 90-day presumption) is not sourced to a quotation here |
| 12 | CRR Article 18 prudential scope = institutions, financial institutions and ancillary services undertakings, with a step-in extension expressly excluding (re)insurance undertakings | **Verified** | EBA/RTS/2021/04, *Final report: Draft RTS on the methods of prudential consolidation under Article 18 CRR*, 15 April 2021 |
| 13 | US Call Report due 30 days after the report date; +5 calendar days for institutions with more than one foreign office (excluding a shell branch or an International Banking Facility); 31 December 2025 → 30 January 2026 | **Verified** | FDIC Financial Institution Letter FIL-1-2026, 9 January 2026 |
| 14 | FR Y-9C due 40 calendar days after 31 March/30 June/30 September and 45 after 31 December, by 5:00 p.m. at the district Reserve Bank, with no extensions | **Verified** | Federal Reserve FR Y-9C instructions, effective September 2018, GEN-3 |
| 15 | FR Y-9C major classifications "should generally be the same" as the financial statements filed with the SEC | **Verified** | FR Y-9C instructions, GEN-4 |
| 16 | FR Y-9C instructions contain general-instruction sections on "Verification and Signatures" (GEN-6) and "Amended Reports" (GEN-7) | **Verified** | FR Y-9C instructions, contents page |
| 17 | MAS Notice 610 issued under s26(1) of the Banking Act (Cap. 19); last revised 1 July 2024; reporting template dated 16 May 2024 effective 1 July 2024; XML schemas and Excel templates published; "Business Validation Rules in DCG (Version 1.3) Dec 2021" | **Verified** | MAS, *Notice 610 Submission of Statistics and Returns*, notice page read 27 December 2026 |
| 18 | MAS Notice 610 banks must submit "within 14 days" | **Rejected** | Asserted only in secondary aggregators and training material; the notice PDF could not be opened in this pass (§17). Not relied on anywhere in this guide |
| 19 | Commission Implementing Regulation (EU) 2021/451 of 17 December 2020 replaced the earlier ITS and covers own funds, financial information, large exposures, leverage and liquidity | **Verified** (adoption and content) | EBA, *Implementing Technical Standards on Supervisory Reporting*, page read 27 December 2026, describing the 2021/451 regulation as the repealing instrument |
| 20 | 2021/451 was published in the Official Journal on 19 March 2021 | **Flagged** | Date given by an industry summary (Regnology); EUR-Lex and publications.europa.eu both failed to serve during this pass. Not used as a citation anywhere in this guide |
| 21 | EBA reporting framework releases: 4.0 applicable module-specifically from 03/2025; 4.1 from 06/2025; 4.2 from 12/2025 (including the DPM 2.0 data-dictionary transition); 4.3 in Q3 2026 for 12/2026; 4.4 expected Q3 2026, phase 1 12/2026, phase 2 09/2027 | **Verified** | EBA, *Reporting frameworks*, table of releases, read 27 December 2026 |
| 22 | Validation rules changed by an "updated validation rules package" (~two months before first reference date) or a "small validation rules package" (quarterly) | **Verified** | EBA, *Reporting frameworks*, read 27 December 2026 |
| 23 | ECB additional supervisory data quality checks issued under Article 4(1) of Decision ECB/2023/18 of 17 August 2023; list updated 30 October 2026; next update before end-April 2027 for a first reference date of 30 June 2027 | **Verified** | ECB Banking Supervision, *Additional supervisory data quality checks*, read 27 December 2026 |
| 24 | ECB imposed two administrative penalties totalling €12.18 million on J.P. Morgan SE on 19 February 2026; 15 consecutive quarters of corporate-exposure misclassification; 21 consecutive quarters of CVA RWA exclusion; "serious negligence"; "internal controls did not detect the breaches in a timely manner"; severity "severe" / "moderately severe"; legal basis Article 18 of Regulation (EU) No 1024/2013 | **Verified** | ECB Banking Supervision press release, 19 February 2026 |
| 25 | BCBS progress report covers 31 G-SIBs designated 2011–2021; "nearly 10 years after the initial publication … and seven years after the expected date of compliance"; "significant work remaining" | **Verified** | BIS, *Progress in adopting the Principles for effective risk data aggregation and risk reporting*, published 28 November 2023 |
| 26 | A BCBS progress report of November 2016 exists and was used here for the implementation trajectory | **Rejected as a citation** | Not opened during this pass; the November 2023 report is used instead |
| 27 | "The ECB's 2021 letter to significant institutions" | **Rejected** | The letter is dated June 2019 (cited as footnote 8 of the ECB's May 2024 guide). An earlier draft sentence in this guide was corrected |
| 28 | No Federal Reserve, OCC or MAS enforcement action specifically for regulatory-reporting control failure was found | **Flagged** | Absence of evidence within this verification window, not evidence of absence; see §17 |

---

## 17. What Could Not Be Verified, Glossary, Cross-References, The Close

### 17.1 What could not be verified

Seven honest gaps. Each is stated with what was attempted.

1. **The annexes to Commission Implementing Regulation (EU) 2021/451** — the instruction text that defines, cell by cell, how the numbers in each COREP and FINREP template are to be valued. Attempted: EUR-Lex (`.../eli/reg_impl/2021/451/oj`, both the `/oj` and `/eli/.../oj/eng` and consolidated `/2022-03-03/eng` forms), the EU Publications Office consolidated text (`publications.europa.eu/resource/cellar/...`), the EBA's ITS page. EUR-Lex returned server errors on every attempt; the Publications Office text timed out at 60 seconds; the EBA page links to EUR-Lex rather than reproducing the annexes. Consequence: §3.4 establishes the three-way definitional split from the two definitions that could be read directly and does not quote the cell-level instruction. **The OJ publication date of 2021/451 (19 March 2021) is therefore also unverified at source.** §5.4 and §10.2 avoid any dependence on it.
2. **MAS Notice 610's submission window and completion notes.** Attempted: the notice page (retrieved — it lists the notice, the amendment history and the published formats), then the notice PDF and the appendices (both returned the MAS media library's maintenance page on two separate attempts, with different request identifiers). Consequence: §6.4 states the verified facts about the notice and deliberately omits the day count; §16 row 18 rejects the "14 days" figure that circulates in secondary sources.
3. **The FFIEC CDR submission flow and edit mechanics.** Attempted: the CDR's own "Submission flow" page (scrape failed on every engine). Consequence: §10.1 describes the CDR only at the level of what FIL-1-2026 states (electronic submission, 30-day rule, MFA requirement); the edit/validity/quality-edit mechanics are alluded to in general terms and not detailed, because the primary description could not be read.
4. **The IASB's text of IFRS 9 Appendix A.** The standard is licensed; IFRS Foundation pages do not expose the appendix text. The definition quoted in §3.2 was verified against two independent reproductions (World Bank CFRR training material; Deloitte's IFRS 9 learning module) and is flagged in §16.
5. **A November 2016 BCBS progress report** on BCBS 239 implementation. Not retrieved in this pass; the November 2023 report (31 G-SIBs) was retrieved and is used for the trajectory instead. No claim in this guide depends on the 2016 report.
6. **UK-specific verification.** The PRA Rulebook's "Reporting (CRR) Part" was seen only in search-result excerpts and in a PRA consultation appendix; the PRA Rulebook and Prudential Regulation Authority Handbook pages were not read directly, and no PRA/BoE reporting deadline, validation mechanism or enforcement action is cited anywhere in this guide. The UK is therefore absent from the comparison tables, deliberately rather than by oversight.
7. **Enforcement absence.** No Federal Reserve, OCC, FDIC or MAS enforcement action specifically directed at regulatory-reporting control failure was located at a primary source. One ECB sanction (J.P. Morgan SE, 19 February 2026) was located and is used in §11.4. Whether comparable actions exist elsewhere is an open question, not a finding.

### 17.2 Glossary

- **Amended report** — a resubmission for a reference date already reported; carries its own submission date, a cause class and a supervisory consequence.
- **Attestation** — the signature that converts a computed number into the bank's statement about itself; must name a person.
- **Break** — a reconciliation difference that has not yet been explained; aged, classified, owned.
- **Business lineage** — the mapping from a reported concept (cell, row, column) to its business definition, calculation, owner and source attributes.
- **Control total** — a single aggregate carried from one link to the next so the next link can prove completeness; detects loss rather than disagreement.
- **Credit-impaired** — the IFRS 9 condition (events with a detrimental impact on estimated future cash flows); not the same as default.
- **Default** — the prudential condition in CRR Article 178(1): unlikely to pay, or more than 90 days past due on a material credit obligation.
- **Defaulted exposure** — an exposure reported in the credit-risk templates on the prudential default status; not identical to a non-performing exposure or to a credit-impaired asset.
- **DPM (Data Point Model)** — the structured representation of the reporting requirements: business concepts, relations and validation rules; the input to the XBRL taxonomy.
- **End-user computing (EUC)** — spreadsheets, local databases and similar applications maintained outside the IT-controlled environment; must be registered, controlled and retired.
- **Golden source** — the single authoritative source for a given risk data element (BCBS 239 ¶36(d)); a source, not a copy.
- **Non-performing exposure (NPE)** — the financial-reporting classification with its own days-past-due mechanics, distinct from the prudential default definition.
- **Parallel run** — executing the old and new rule sets on the same data snapshot and decomposing the differences before go-live.
- **Permanent difference** — a definitional difference that will never close (the unamortised fee); documented, not chased.
- **Quality edit** — a validation warning that permits submission with an explanation, as against a blocking error.
- **Restatement** — the correction of a submitted return; in this guide's terms, the discovery that a reconciliation was not run.
- **Rule version** — the date-effective, immutable expression of the legal and template rules in force for a reference date.
- **Technical lineage** — the graph of field-level movement and transformation across systems, with jobs and timestamps.
- **Timing difference** — a difference that closes by a later date (the accrual posted after the extract).
- **Top-side adjustment** — an entry at consolidated level with no entity books behind it; the least-controlled object in the chain.
- **Validation rule** — a machine-readable test of internal consistency or cross-template relation; distinct from a reconciliation against the underlying world.

### 17.3 Cross-References in This Series

- **[Risk Data Aggregation Guide](risk_data_aggregation_guide.md)** — the BCBS 239 standard itself: §2 governance and infrastructure (P1–P2), §3 aggregation capabilities (P3–P6), §4 reporting practices (P7–P11), §5 supervision (P12–P14), §8 implementation history. Cite its paragraph numbers for the principles; this guide cites only the clauses that bear directly on the chain (¶33, ¶36, ¶39, footnotes 16 and 17).
- **[Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md)** — §9.1 the returns landscape by jurisdiction, §9.2 lineage and governance, §9.3 the systems, §9.4 the regulatory hub concept and its three implementation patterns.
- **[Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md)** — the capital calculation itself, including exposure value and the ratio stack; §9 of this guide deliberately stops at the rule-version question.
- **[Treasury & ALM Guide](treasury_alm_guide.md)** — the liquidity ratios and the LCR/NSFR reporting chain.
- **[RegTech Guide](regtech_guide.md)** — the RegTech market and vendor economics that §12.4 refers to without naming.
- **[MAS Regulations & Guidelines Guide](mas_regulations_guidelines_guide.md)** — the Singapore notice framework that MAS Notice 610 sits in.
- **[Market Data Integrity Guide](market_data_integrity_guide.md)** — the price and valuation inputs that feed the same marts.
- **[GRC in Banking Guide](grc_in_banking_guide.md)** — the control framework and three-lines operating model behind §7.3's controls.
- **[US Bank Core Systems Guide](us_bank_core_systems_guide.md)** — the source systems that feed the Call Report and FR Y-9C.
- **[Data Lineage Tools](../technology/data/data_lineage_tools.md)** — the tooling that produces the technical lineage of §4.3; not re-taught here.
- **[Data Governance Guide](../technology/data/data_governance_guide.md)** — §10.1 the data-side BCBS 239 treatment, §7 metadata and lineage, §12 the worked example.
- **[Late-Arriving Data Guide](../technology/late_arriving_data_guide.md)** — the extract-timing problem of §15.3, engineered.
- **[Incident Management Best Practices Guide](../technology/incident_management_best_practices_guide.md)** — the *other* sense of "reporting chain" (organisational escalation), which §1.1 distinguishes.
- **[The Manager's Path Research](../management/the_managers_path_research.md)** and **[Team Lead Methodologies Guide](../management/team_lead_methodologies_guide.md)** — the same organisational sense, in the management literature.

### 17.4 The Close

The report is the smallest part of this. What a bank builds when it builds a regulatory reporting capability is a chain with twelve links, a control total at every hop, a reconciliation that explains rather than compares, an adjustment register that is visible, a scope that is data rather than judgement, a rule version pinned to a date, and a signature that names a person. The regulator's question has been the same since 2016 and was re-stated in a €12.18 million penalty in 2026: not "what is the number" but "show me how you know". The number can be produced by anyone with the file. The evidence is what has to be built — and the evidence is dated, kept, and reproducible, or it is a story.

*End of guide. The chain in one line: every link dated, every difference explained, every adjustment signed, every version kept — the number is the last thing produced, not the first thing proved.*

*Signed off — Jack Liu Shurui, Solution Architect, 27 December 2026.*
