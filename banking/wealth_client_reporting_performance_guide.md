# Wealth Client Reporting, Performance Measurement and Fee Mechanics

**The Numbers on the Private Client's Statement — the Five Decisions Made Before Any Arithmetic (Currency, Valuation Date, Fee Treatment, Cash-Flow Convention, Benchmark), the Return Question (Time-Weighted against Money-Weighted), the Valuation, the Fee, the Cost Basis, the Consolidation and the Disclosure — Verified Against Primary Sources**

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Context:** Banking Domain / Wealth Management — the reporting layer of the repository's wealth cluster. This guide owns what a private client actually receives: the statement, its return, its valuation, its fee, its cost basis, its consolidation and its disclosure. It sits on top of the wealth domain rather than re-teaching it: the wealth industry, business models, products and the wealthtech stack are owned by [Wealth Management](wealth_management_guide.md); the private-bank model, segments, booking centres, product shelf, Lombard lending and platform landscape are owned by [Private Banking](private_banking_guide.md); the institutional trade lifecycle, fund accounting, reconciliation and the GIPS exposition are owned by [Investment Portfolio Operations](investment_portfolio_operations_guide.md); the TWR/MWR/Modified-Dietz definitions are carried by [Asset Management Alternatives](asset_management_alternatives_guide.md); trust and estate structures are owned by [Singapore Trust Companies](singapore_trust_companies_guide.md). Nothing here re-derives those.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Primary Sources (all accessed 26 December 2026):** the **GIPS Standards for Firms 2020** (CFA Institute, © 2019; effective 1 January 2020) and its Glossary, read as the full PDF from gipsstandards.org; the GIPS standards index page (gipsstandards.org/standards/) and the **Guidance Statement on Benchmarks for Firms** (effective 1 April 2021, revised July 2023); **ESMA's Q&As on MiFID II and MiFIR investor protection and intermediaries topics** (ESMA35-43-349, 15 December 2023 — the last update of that consolidated document), which quotes and applies Article 25(6) of Directive 2014/65/EU and Articles 50(2), 50(9), 50(10), 60 and 62(1)–(2) plus Annex II of Commission Delegated Regulation (EU) 2017/565 (the EUR-Lex HTML/PDF endpoints would not render to my extractor on the day — see §16); the **MAS Notice FAA-N16** and **MAS Notice SFA 04-N12** pages on mas.gov.sg (with their stated last-revised dates); the **ECB euro foreign exchange reference rates** page (publication timing and the "strongly discouraged" for transaction use); the **FSB Foreign Exchange Benchmarks Final Report** of 30 September 2014 (the WMR 4pm London fix and the ECB 2.15pm CET reference rates, and their use in valuation); the **SEC press release 2023-29** of 15 February 2023 (T+1, compliance date 28 May 2024); and **IRS Publication 550 (2025)** on cost-basis methods for shares. Facts verified this pass are marked ✅ with the source named in the Claims Audit (§15); anything that could not be re-verified is flagged ⚠ and listed again in §15.4 and §16. No dates, numbers or claims were invented, and the worked-example arithmetic in §14 is labelled illustrative.
> **Last Updated:** December 2026
> **Companion guides (sibling, same folder — the wealth, funds and market-data clusters):** [Wealth Management](wealth_management_guide.md) (the wealth domain and the wealthtech stack — cross-ref §6, do not duplicate) · [Private Banking](private_banking_guide.md) (the private-bank model, booking centres and product shelf — cross-ref, do not re-derive) · [Investment Portfolio Operations](investment_portfolio_operations_guide.md) (the lifecycle behind the numbers, and §7 on GIPS/attribution — cross-ref, do not re-derive) · [Asset Management Alternatives](asset_management_alternatives_guide.md) (TWR, MWR and Modified Dietz definitions — cross-ref §5.5) · [Market Data Integrity](market_data_integrity_guide.md) (price and reference-data quality — the upstream of every valuation) · [MAS Regulations, Guidelines and Industry Expectations](mas_regulations_guidelines_guide.md) (the Singapore instrument taxonomy) · [Singapore Trust Companies](singapore_trust_companies_guide.md) (the trustee layer behind a client entity) · [Hedge Fund Guide](hedge_fund_guide.md) and [Private Equity in Singapore](private_equity_singapore_guide.md) (the private-market valuation and fee conventions that leak into private-client books) · [Cayman/BVI Master-Feeder](cayman_bvi_master_feeder_guide.md) (FATCA/CRS — the tax reporting that is *not* the statement)
> **Companion guides (technology/, prefix `../technology/`):** [Late-Arriving Data](../technology/late_arriving_data_guide.md) (the corporate action and price that lands after the cut-off) · [Data Governance](../technology/data_governance_guide.md) (the golden record and its ownership) · [Audit as Code](../technology/audit_as_code_guide.md) (reproducibility as a control) · [Tunable Consistency Databases](../technology/tunable_consistency_databases_guide.md) (why "as of" is a design decision)
> **Companion guides (management/, prefix `../management/`):** [Post-Sales Customer-Facing Experience](../management/post_sales_customer_facing_experience_guide.md) (the complaint that the statement error becomes) · [Analytics Management](../management/analytics_management_guide.md) (why the metric on the page gets managed)

---

**How to use this guide:** Section 1 is the overview — the gap this guide fills, the boundary with its siblings, the thesis, and the one-paragraph answer to "what is on the statement". Section 2 is the anatomy of the statement — its parts, who reads which part, and what each reader thinks the number means. Section 3 is the return question — time-weighted against money-weighted, simple and Modified Dietz, daily valuation, and what the GIPS standards do and do not say at private-client level. Section 4 is the valuation — pricing sources and stales, the as-of time, time zones across booking centres, the FX fix, illiquid assets and the weekend month-end. Section 5 is the fee — basis, tiers, accrual, in advance against in arrears, tax, bundling, high-water marks, and how the fee shows up in the return. Section 6 is cash flows and their timing convention. Section 7 is cost basis and tax lots. Section 8 is consolidated reporting across centres, entities and currencies. Section 9 is the benchmark question and whether attribution means anything at this level. Section 10 is disclosure and the regulator — the MiFID II ex-ante/ex-post costs machinery verified through ESMA, and what the Singapore conduct notices I could verify actually govern. Section 11 is data and architecture — where each number comes from, the golden record, the control totals, and the reporting contract. Section 12 is failure modes. Section 13 is the case against the thesis, printed as strongly as the evidence allows. Section 14 is a Cymbal Bank worked example that reconciles a statement, a fact sheet and a pitch deck to the basis point. Section 15 is the claims audit, Section 16 the honest gaps, Section 17 the glossary, cross-references and the close.

---

## Table of Contents

1. [The Overview](#1-the-overview)
   - 1.1 [The Short Answer](#11-the-short-answer)
   - 1.2 [The Gap — Four Numbers for One Quarter](#12-the-gap--four-numbers-for-one-quarter)
   - 1.3 [The Boundary](#13-the-boundary)
   - 1.4 [The Thesis — a Statement is a Set of Decisions](#14-the-thesis--a-statement-is-a-set-of-decisions)
   - 1.5 [What Is On the Statement — the One-Paragraph Answer](#15-what-is-on-the-statement--the-one-paragraph-answer)
2. [The Anatomy of a Private-Client Statement](#2-the-anatomy-of-a-private-client-statement)
   - 2.1 [The Parts](#21-the-parts)
   - 2.2 [Who Reads Which Part](#22-who-reads-which-part)
   - 2.3 [What Each Reader Thinks the Number Means](#23-what-each-reader-thinks-the-number-means)
   - 2.4 [The Four-Artefact Problem](#24-the-four-artefact-problem)
3. [The Return Question](#3-the-return-question)
   - 3.1 [Time-Weighted against Money-Weighted](#31-time-weighted-against-money-weighted)
   - 3.2 [Simple Dietz, Modified Dietz and Daily Valuation](#32-simple-dietz-modified-dietz-and-daily-valuation)
   - 3.3 [Which Is the Right Answer](#33-which-is-the-right-answer)
   - 3.4 [The Hybrid and What It Is For](#34-the-hybrid-and-what-it-is-for)
   - 3.5 [The GIPS Question at Private-Client Level](#35-the-gips-question-at-private-client-level)
4. [The Valuation](#4-the-valuation)
   - 4.1 [Pricing Sources and Stales](#41-pricing-sources-and-stales)
   - 4.2 [The Valuation Date and the As-Of Time](#42-the-valuation-date-and-the-as-of-time)
   - 4.3 [Time Zones across Booking Centres](#43-time-zones-across-booking-centres)
   - 4.4 [The FX Rate and Its Fixing Time](#44-the-fx-rate-and-its-fixing-time)
   - 4.5 [Illiquid and Unquoted Assets](#45-illiquid-and-unquoted-assets)
   - 4.6 [The Month-End That Falls on a Weekend](#46-the-month-end-that-falls-on-a-weekend)
5. [The Fee](#5-the-fee)
   - 5.1 [The Basis](#51-the-basis)
   - 5.2 [Tiers, Breakpoints and Pro-Rata Accrual](#52-tiers-breakpoints-and-pro-rata-accrual)
   - 5.3 [In Advance against In Arrears, and Tax on the Fee](#53-in-advance-against-in-arrears-and-tax-on-the-fee)
   - 5.4 [The Bundled Fee and the Performance Fee](#54-the-bundled-fee-and-the-performance-fee)
   - 5.5 [How the Fee Shows Up in the Return](#55-how-the-fee-shows-up-in-the-return)
   - 5.6 [Which Choices Produce a Visibly Different Number](#56-which-choices-produce-a-visibly-different-number)
6. [Cash Flows and What They Do to the Arithmetic](#6-cash-flows-and-what-they-do-to-the-arithmetic)
   - 6.1 [The Taxonomy](#61-the-taxonomy)
   - 6.2 [The Timing Convention](#62-the-timing-convention)
   - 6.3 [The Ex-Date and the Pay-Date](#63-the-ex-date-and-the-pay-date)
   - 6.4 [Transfers In Kind](#64-transfers-in-kind)
   - 6.5 [The Single Largest Source of Disagreement](#65-the-single-largest-source-of-disagreement)
7. [Cost Basis and Tax Lots](#7-cost-basis-and-tax-lots)
   - 7.1 [The Methods](#71-the-methods)
   - 7.2 [The Jurisdiction Question](#72-the-jurisdiction-question)
   - 7.3 [Realised against Unrealised](#73-realised-against-unrealised)
   - 7.4 [Why the Statement's Gain and the Tax Report's Gain Differ](#74-why-the-statements-gain-and-the-tax-reports-gain-differ)
8. [Consolidated Reporting](#8-consolidated-reporting)
   - 8.1 [Multiple Booking Centres and Currencies](#81-multiple-booking-centres-and-currencies)
   - 8.2 [What Consolidation Adds and What It Excludes](#82-what-consolidation-adds-and-what-it-excludes)
   - 8.3 [The Ownership Question — Entity against Beneficial Owner](#83-the-ownership-question--entity-against-beneficial-owner)
9. [The Benchmark Question for a Private Client](#9-the-benchmark-question-for-a-private-client)
   - 9.1 [Why a Composite Benchmark Is a Compromise](#91-why-a-composite-benchmark-is-a-compromise)
   - 9.2 [Is Attribution Meaningful at This Level](#92-is-attribution-meaningful-at-this-level)
   - 9.3 [How to Read the Against-Benchmark Line](#93-how-to-read-the-against-benchmark-line)
10. [Disclosure and the Regulator](#10-disclosure-and-the-regulator)
   - 10.1 [Ex-Ante and Ex-Post Costs and Charges](#101-ex-ante-and-ex-post-costs-and-charges)
   - 10.2 [The Periodic Statement Requirement](#102-the-periodic-statement-requirement)
   - 10.3 [Inducements and the All-In Fee](#103-inducements-and-the-all-in-fee)
   - 10.4 [Singapore — What I Verified](#104-singapore--what-i-verified)
11. [Data and Architecture](#11-data-and-architecture)
   - 11.1 [Where Each Number Comes From](#111-where-each-number-comes-from)
   - 11.2 [The Golden Record and the Control Totals](#112-the-golden-record-and-the-control-totals)
   - 11.3 [Why Statements Break at Month-End](#113-why-statements-break-at-month-end)
   - 11.4 [The Reporting Contract — What an Architect Must Specify](#114-the-reporting-contract--what-an-architect-must-specify)
12. [Failure Modes](#12-failure-modes)
   - 12.1 [The Corporate Action Posted Late](#121-the-corporate-action-posted-late)
   - 12.2 [Fee Accrued on Trade Date, Billed on Settlement Date](#122-fee-accrued-on-trade-date-billed-on-settlement-date)
   - 12.3 [The Stale Price at Month-End](#123-the-stale-price-at-month-end)
   - 12.4 [The Cash Flow on the Wrong Side of the Valuation Point](#124-the-cash-flow-on-the-wrong-side-of-the-valuation-point)
   - 12.5 [The FX Rate from a Different Fixing](#125-the-fx-rate-from-a-different-fixing)
   - 12.6 [The Complaint-to-Root-Cause Table](#126-the-complaint-to-root-cause-table)
13. [The Case Against the Thesis](#13-the-case-against-the-thesis)
   - 13.1 [The Client Only Reads the Balance](#131-the-client-only-reads-the-balance)
   - 13.2 [The Regulation Already Fixes the Disclosure](#132-the-regulation-already-fixes-the-disclosure)
   - 13.3 [Time-Weighted Is the Only Defensible Number](#133-time-weighted-is-the-only-defensible-number)
   - 13.4 [This Is a Reporting Problem, Not an Architecture One](#134-this-is-a-reporting-problem-not-an-architecture-one)
   - 13.5 [The Real Error Is the Data, Not the Convention](#135-the-real-error-is-the-data-not-the-convention)
   - 13.6 [What Survives](#136-what-survives)
14. [A Cymbal Bank Worked Example](#14-a-cymbal-bank-worked-example)
   - 14.1 [The Scenario](#141-the-scenario)
   - 14.2 [The Three Numbers](#142-the-three-numbers)
   - 14.3 [The Engine — Valuations and Sub-Periods](#143-the-engine--valuations-and-sub-periods)
   - 14.4 [The Reconciliation to the Basis Point](#144-the-reconciliation-to-the-basis-point)
   - 14.5 [The Fee as an Expense against the Fee as a Flow](#145-the-fee-as-an-expense-against-the-fee-as-a-flow)
   - 14.6 [The Number the Client Quotes Back](#146-the-number-the-client-quotes-back)
   - 14.7 [What the Example Does Not Show](#147-what-the-example-does-not-show)
15. [The Claims Audit](#15-the-claims-audit)
   - 15.1 [Verified](#151-verified)
   - 15.2 [Flagged](#152-flagged)
   - 15.3 [Rejected](#153-rejected)
   - 15.4 [What Could Not Be Verified — Summary](#154-what-could-not-be-verified--summary)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References and The Close](#17-glossary-cross-references-and-the-close)
   - 17.1 [Glossary](#171-glossary)
   - 17.2 [Cross-References and Further Reading](#172-cross-references-and-further-reading)
   - 17.3 [The Close](#173-the-close)

---

## 1. The Overview

### 1.1 The Short Answer

A private client's statement is a set of **decisions**, not a measurement. The return printed on the page is the output of five choices made before any arithmetic happens: **the currency** the return is expressed in, **the valuation date** (and the as-of time behind it), **the fee treatment** (gross or net, accrued where, billed when), **the cash-flow convention** (what counts as an external flow, and whether it lands at the start or the end of the day), and **the benchmark** (which series, of which version, against which currency). Change any one and the number changes — sometimes by basis points, sometimes by whole percentage points. Every disagreement between a client's statement, a fund fact sheet and an adviser's pitch deck is one or more of those five, plus a sixth that is really a period decision: the period the number covers.

So the discipline of wealth reporting is not computing a return. It is **documenting which return you computed**, **being able to reproduce it years later** for the client who asks, and knowing that **the number they will quote back to you is the money-weighted one** — because that is the number that describes their own experience of putting money in and taking it out. The arithmetic is easy. The specification is hard.

### 1.2 The Gap — Four Numbers for One Quarter

The same three-month period produces four different "returns" for the same client, and all four are honest:

| Artefact | What it measures | Typical basis | Who produces it |
| --- | --- | --- | --- |
| The **statement** | the client's *account*, in the reporting currency, after the bank's fee | time-weighted, net of the relationship fee, cash drag included | the bank's reporting engine |
| The **fund fact sheet** | the *fund*, in the fund's currency, after the fund's own expenses | time-weighted on NAV per unit, no client cash, no relationship fee | the fund manager |
| The **adviser's pitch deck** | the *strategy* or the manager's gross record | gross of fees, sometimes annualised from a short period, sometimes a composite | the adviser or the product desk |
| The **tax report** | *realised* gains and income by lot, per jurisdiction | tax cost basis, not market value, not a return | the custodian's tax engine or the client's accountant |

None of these is a lie. They are answers to four different questions, and the client has been shown all four without being told which question each one answers. This guide is about closing that gap — in the contract, in the system and in the sentence the RM says out loud.

### 1.3 The Boundary

This guide owns the **reporting layer for private clients**: the return, the valuation, the fee, the cost basis, the consolidation and the disclosure. It does not:

- re-teach the wealth domain, the business models, the product shelf or the private-bank model — [Wealth Management](wealth_management_guide.md) and [Private Banking](private_banking_guide.md) own them;
- redo the institutional trade lifecycle, fund accounting, reconciliation or the GIPS exposition — [Investment Portfolio Operations](investment_portfolio_operations_guide.md) owns them (its §7 is the institutional performance and attribution view);
- redefine TWR, MWR or Modified Dietz from scratch — [Asset Management Alternatives](asset_management_alternatives_guide.md) carries the definitions (its §5.5), and this guide cross-refs them and takes the argument one level down, to the individual account;
- re-explain trusts, the trustee layer or the tax structures — [Singapore Trust Companies](singapore_trust_companies_guide.md) and the repo's FATCA/CRS material own those;
- repeat the wealthtech stack — [Wealth Management](wealth_management_guide.md) §6 (the stack, §6.2 the platforms, §6.4 data architecture) is the reference; §11 of this guide goes one level deeper into the reporting contract.

### 1.4 The Thesis — a Statement is a Set of Decisions

The thesis, stated plainly and then defended and attacked (§13):

1. **The five decisions precede the arithmetic.** Currency, valuation date, fee treatment, cash-flow convention, benchmark. Until all five are written down, the return is not a number but a range.
2. **A disagreement is diagnosable.** If you can name the five decisions on both sides of a disagreement, you can almost always reconcile the two numbers to the basis point without accusing anyone of anything (§14 does exactly this).
3. **Reproducibility is the product.** A statement the bank cannot re-issue identically, three years later, from a snapshot of the data it held on the day, is not a record — it is a rendering. This is an architecture obligation, not a report-designer's preference.
4. **The money-weighted number is the client's number.** Time-weighted measures the manager; money-weighted measures the client's experience. The client will quote the second. A bank that reports only the first has chosen to be right rather than understood — and will spend the RM's time on that choice.
5. **The specification is the hard part, and it is contractual.** Fee basis, day count, fixing time, valuation point and cost-basis method are not implementation details to be settled by a developer's default. They are commercial terms, and they belong in the client agreement and in the reporting contract (§11.4).

### 1.5 What Is On the Statement — the One-Paragraph Answer

A private-client statement is a dated, currency-labelled snapshot of an account — or of a consolidated group of accounts — containing: the **holdings** at the valuation point (quantity, instrument, price, price source and price date, market value, and the weight it represents); the **cash** position including accrued interest and unsettled items; the **transactions** in the period (trade date, settlement date, quantity, price, consideration, fees, realised gain); the **performance** block (a return for the period, the period itself, the currency, the method used, and a benchmark comparison if one is offered); the **fee and cost** block (fee basis, rate, day count, accrued and charged amounts, and — where the regulator requires it — the all-in cost figure in cash and in percentage terms, with an illustration of the effect of costs on the return); the **realised and unrealised** gain split with **tax lots** (acquisition date, cost basis, method); and the **disclosures** (valuation policy, pricing hierarchy, stale-price treatment, FX source and fixing time, return methodology, benchmark definition, fee definitions, and the regulatory notices). Every one of those is a claim, and every one of those claims has a decision behind it.

---

## 2. The Anatomy of a Private-Client Statement

### 2.1 The Parts

A statement is assembled from at least eight feeds, and each block on the page is the visible face of one of them (§11.1 maps the data flow). Reading a statement as an architect, not as a client:

| Block | Contents | Built from | The decision hiding in it |
| --- | --- | --- | --- |
| **Header** | account, entity, base currency, valuation date, as-of time, statement period, page convention | client static data, reporting calendar | which date is the "end" when month-end is not a business day |
| **Holdings** | quantity, instrument, price, price date, market value, weight | position keeping, price service, FX service | price source hierarchy; stale-price policy |
| **Cash** | settled cash, unsettled cash, accrued interest, receivables | general ledger, transaction engine | accrued versus settled; trade-date versus settlement-date accounting |
| **Transactions** | trade date, settlement date, buy/sell, quantity, price, consideration, fees, realised gain | transaction engine, corporate actions | which date is the reporting date for a trade that straddles the cut-off |
| **Performance** | period return, currency, method, benchmark comparison | performance engine | TWR or MWR; gross or net; which sub-period policy |
| **Fees and costs** | fee basis, rate, accrual, amount charged, all-in cost | fee engine, general ledger | daily accrual versus period-end charge; in advance versus in arrears |
| **Realised and unrealised** | gains by position and by lot, income | position keeping, cost-basis engine | FIFO, average or specific identification; jurisdiction |
| **Disclosures** | pricing policy, FX source and fixing time, methodology, benchmark definition, regulatory notices | document composition | version control of terms and wording |

### 2.2 Who Reads Which Part

| Reader | Reads first | Believes | Never reads |
| --- | --- | --- | --- |
| **The client** | total value, change since last statement, the bottom-line return | that the return is what they made | the methodology note, the pricing policy, the day count |
| **The adviser (RM)** | return against the benchmark, and the value; then the holdings | that the number supports the conversation they are about to have | the stale-price flags; the accrual detail |
| **The auditor** | how the valuation was derived, whether the price source is documented, whether fees were calculated per contract | that anything not documented did not happen | the performance block, unless it is asserted in marketing |
| **The regulator** | whether the required disclosures are present, whether costs are shown as required, whether the statement is fair, clear and not misleading | that disclosure is the point | the arithmetic, unless a complaint arrives |
| **The tax preparer** | realised gains, income, withholding, cost basis by lot | that the statement is a tax document, which it is not | the performance block entirely |

The tax preparer's misreading is the most productive source of complaints, because it is the one where the statement is used for a purpose it was never designed for (§7.4).

### 2.3 What Each Reader Thinks the Number Means

This is the whole problem in one table. The same printed figure — say **+1.58%** — means:

- to the **client**: "I made one and a half per cent on my money" (their own experience, money-weighted, in their own currency, after everything);
- to the **adviser**: "the strategy delivered 158 basis points for the quarter, roughly in line" (a performance claim, on a comparison he has not checked the currency or the fee basis of);
- to the **auditor**: "the return calculation is a system output; I can verify the inputs and the method was applied consistently";
- to the **regulator**: "a figure presented to a client about a service; under MiFID II the firm must be able to show the total costs it already deducted from it".

One number, four referents. The statement's own footnotes — where they exist — usually describe the method but not the referent. Writing the referent down ("this figure is the time-weighted return of your account in SGD, net of the Cymbal Bank management fee, and includes the effect of uninvested cash") is a one-line fix that removes most of the argument. That it is so rarely done is the market's most persistent reporting defect.

### 2.4 The Four-Artefact Problem

A statement is not the only document with a number. The fund fact sheet quotes the fund's own NAV-to-NAV return; the pitch deck quotes a strategy or gross record; the benchmark factsheet of the index provider quotes a total-return series that uses its own FX fixing. When a client asks "why is the fund sheet higher than my statement?", the answer is never "one of them is wrong" — it is a walk through the five decisions (§14.4). The bank's professional obligation is to be able to give that answer in one meeting, without calling the fund manager, and to have the walk documented in the statement's methodology note so the RM does not have to improvise.

---
## 3. The Return Question

The definitions themselves live in the sibling guides and are not re-derived here: [Asset Management Alternatives](asset_management_alternatives_guide.md) §5.5 carries time-weighted return (TWR), money-weighted return (MWR/IRR) and Modified Dietz; [Investment Portfolio Operations](investment_portfolio_operations_guide.md) §7.1 carries the institutional GIPS view. What this section owns is the *choice*, at the level of one client's account.

### 3.1 Time-Weighted against Money-Weighted

The GIPS Glossary defines the two in adjacent lines, and the definitions are the argument:

- **Time-weighted return (TWR)** — "a method of calculating period-by-period returns that reflects the change in value and **negates the effects of external cash flows**" ✅ (GIPS Standards for Firms 2020, Glossary).
- **Money-weighted return (MWR)** — "the return for a period that reflects the change in value **and the timing and size of external cash flows**" ✅ (same Glossary).

So TWR answers "how did the strategy do per unit of capital deployed?" and MWR answers "how did *this client* do, given when they put money in and took it out?" They are not rival estimates of one truth; they are two different measurements, and the gap between them is itself information — it is the value (or cost) of the client's and the RM's cash-flow timing.

**Why the manager's skill is time-weighted.** A manager who receives a large subscription the day before a rally will show a better MWR than a manager who received it the day before a fall, with identical decisions. TWR removes that accident by breaking the period at each external flow and geometrically linking the sub-period returns. It is the only defensible basis for comparing a manager against a benchmark or against peers, and the GIPS standards require it for composites except in defined circumstances: a firm may present MWR only where it "has control over the external cash flows" and the portfolios are closed-end, fixed life, fixed commitment, or hold illiquid investments as a significant part of the strategy ✅ (GIPS Standards for Firms 2020, provisions 1.A.35–1.A.36).

**Why the client's experience is money-weighted.** The client did not experience a chain of linked sub-period returns. They experienced one pot of money that was larger for part of the period than another part. Their statement's *balance* change, their IRR, their "what did I actually make" — all money-weighted. Two clients in the same fund, same period, same manager, will have different MWRs and the same TWR. When a client says "the statement says 1.58% but I only made 0.70%", they are not confused: they have computed the money-weighted number from the money they actually put in, and they are right (§14.6).

### 3.2 Simple Dietz, Modified Dietz and Daily Valuation

Three ways to approximate TWR when you are not revaluing daily, in ascending order of accuracy:

- **Simple Dietz** — the flow is assumed to arrive mid-period: `r = (V₁ − V₀ − CF) / (V₀ + 0.5·CF)`. One number, no dates. It is an approximation whose error grows with the size of the flow and the distance of the flow date from mid-period.
- **Modified Dietz** — the flow is day-weighted: `r = (V₁ − V₀ − CF) / (V₀ + Σ wᵢ·CFᵢ)` with `wᵢ = (CD − Dᵢ) / CD`, where `CD` is the number of days in the period and `Dᵢ` the day of the flow. It is an approximation to TWR, not a TWR: it assumes the flow earns the period's average rate of return from the day it arrives.
- **Daily valuation** — the portfolio is valued every day; the return on a flow day is computed on the pre-flow value and the flow is placed at the start of the following sub-period. This is exact TWR, subject only to the flow-timing decision (§6.2).

The GIPS position in 2020 is instructive on which of these is a requirement. The standards **no longer name "Modified Dietz" at all** — the phrase does not appear anywhere in the 2020 GIPS Standards for Firms (verified: a full-text search of the document returns zero occurrences) ✅. What the standards require instead is dated and specific: portfolios must be valued "at least monthly", "as of the calendar month end or the last business day of the month", and "on the date of all large cash flows"; and where daily returns are not calculated, firms must "calculate sub-period returns at the time of all large cash flows" and, for flows that are not large, "calculate portfolio returns that adjust for daily-weighted external cash flows" ✅ (GIPS Standards for Firms 2020, provisions 2.A.23–2.A.24). Daily-weighted external cash flows — the Modified Dietz idea — survives as the permitted fallback *between* revaluation points, not as a first choice. The 2020 edition also requires money-weighted returns, where used, to be calculated "using daily external cash flows", with daily required from 1 January 2020 ✅ (provision 2.A.29, footnote 17).

### 3.3 Which Is the Right Answer

There is no single correct return, and a guide that named one would be giving the client the same false confidence the industry already gives them. What there is, is a correct return *for a question*:

| The question being asked | The defensible return | Why |
| --- | --- | --- |
| Did the manager add value against the benchmark? | TWR, monthly, net of fees per the firm's stated basis | removes the client's flow-timing accident; comparable to a benchmark |
| How did this client's money do? | MWR (IRR), with daily flows, or the balance change with flows shown | it is the client's experience; GIPS allows MWR only in the defined cases for *composites*, but for a *client's own report* the client's question governs |
| What did the portfolio earn between two revaluation points? | Sub-period return from daily or flow-date valuation | exact, and the only basis that links cleanly |
| Is the performance fee payable? | MWR or an NAV-per-unit series, per the fee schedule | the fee schedule is a contract, not a standard; the crystallisation mechanic decides |
| Did the portfolio lose 10% of the value it had at the start of the reporting period? | Neither — a *value* test, not a return | the MiFID II 10% depreciation obligation is expressed on portfolio value at the beginning of the reporting period (§10.2) |
| What does the pitch deck quote? | Gross of fees, sometimes annualised from a short period | ✅ *not* permitted in a GIPS report: "returns for periods of less than one year must not be annualized" (provision 2.A.12) |

### 3.4 The Hybrid and What It Is For

The hybrid is not a third method; it is TWR with an honest revaluation policy. Revalue monthly as a minimum, revalue *again* on the date of every large cash flow, and define "large" in the composite or mandate policy — the GIPS Glossary defines a **large cash flow** as "the level at which the firm determines that an external cash flow may distort the return if the portfolio is not valued and a sub-period return is not calculated", and requires the firm to define the amount both in terms of the value of the flow or a percentage of portfolio assets, and to say whether it is a single flow or an aggregate of flows in a stated period ✅ (GIPS Standards for Firms 2020, Glossary). That definition — and the threshold chosen — is the single most consequential parameter in a private-client performance engine, and it is almost never on the statement. It should be.

The other hybrid worth naming: **report both**, with the referent written down. A statement that shows the TWR as the headline and the client's MWR beside it, each labelled in one line, converts the most common complaint into a footnote.

### 3.5 The GIPS Question at Private-Client Level

Three things must be said carefully, because the market routinely says them wrong.

1. **GIPS is not a private-client statement standard.** Compliance "must be applied on a firm-wide basis ... and cannot be met on a composite, pooled fund, or portfolio basis" ✅ (GIPS Standards for Firms 2020, provision 1.A.1). It governs what a firm may present about its *composites* to prospective clients, and it is an attestation about a firm, not a template for a statement to an existing client.
2. **There is no separate private-wealth edition of the current standards.** The CFA Institute's GIPS standards index lists four documents — GIPS Standards for **Firms**, for **Asset Owners**, for **Verifiers**, and for **Fiduciary Management Providers** ✅ (gipsstandards.org/standards/, accessed 26 December 2026). Private wealth sits *inside* the Firms document: the Firms page describes it as offering provisions "for all investment firms, including managers of segregated accounts, pooled funds, alternative investments, and **private wealth accounts**" ✅ (gipsstandards.org, same access). Anyone who tells you the 2020 standards contain a standalone GIPS private-wealth reporting standard is describing something the CFA Institute does not publish.
3. **GIPS does reach private-wealth portfolios, through the composite rules and one specific guidance statement.** A firm claiming compliance must include "all actual, fee-paying, discretionary segregated accounts ... in at least one composite" ✅ (provision 3.A.2), define composites by mandate, objective or strategy ✅ (3.A.5), and make every reasonable effort to provide a GIPS Composite Report to prospective clients ✅ (1.A.11). And there is a dedicated **Guidance Statement on Wrap Fee Portfolios** — bundled-fee private-client accounts — on the Firms page ✅ (gipsstandards.org, accessed 26 December 2026); for wrap-fee prospective clients the standards require returns "calculated net of the entire wrap fee", applied to all wrap-fee portfolios in the composite and to any non-wrap-fee portfolios in it ✅ (provision 2.A.48). Note the asymmetry in 1.A.10: a firm may not describe a client's performance as "calculated in accordance with the GIPS standards" **except** when a GIPS-compliant firm reports the performance of a segregated account to current clients ✅ — i.e. the one place GIPS touches a private client's own report is a permission about wording, not a statement standard.

The honest summary for an architect: GIPS tells you how to compute and present the *firm's* record; nothing in it tells you what must appear on the client's quarterly statement. That requirement comes from the regulator (§10) and the contract (§5).

---

## 4. The Valuation

A return is a ratio of two valuations, which means the error in a return is the error in its valuations minus the error in its opening valuation. Everything in this section is therefore about the denominator as much as the numerator.

### 4.1 Pricing Sources and Stales

The valuation policy is a hierarchy, applied in order, with the outcome visible on the statement (the ordering below is a conventional design pattern rather than a prescribed one — no regulator dictates the list; what is prescribed is the fair-value principle stated beneath it ✅):

1. **Last traded price** on the primary exchange for the instrument's primary listing, at the exchange's close;
2. **Official close or auction price** where the exchange publishes one;
3. **Evaluated price** from a pricing vendor for instruments without a same-day trade — the norm for most corporate bonds, many funds and all structured products;
4. **Broker or dealer quote**, with the number of quotes and the spread;
5. **Model or fair value**, approved by a valuation committee, with the method disclosed.

GIPS states the principle in one sentence: portfolios "must be valued in accordance with the definition of fair value", and **fair value** is "the amount at which an investment could be sold in an arm's-length transaction between willing parties in an orderly transaction", determined from "the objective, observable, unadjusted quoted market price for an identical investment in an active market on the measurement date, if available" ✅ (GIPS Standards for Firms 2020, provisions 2.A.19 and Glossary).

The two disciplines that make this auditable are a **price date field** on every price record (not an assumption that the price is "as of the statement date") and a **staleness threshold** expressed per asset class. A statement is legally and commercially obliged to carry the price *date*, not just the price — a bond marked at a price from six days earlier is fine, if the statement says so. Carrying the old price silently is where the complaint comes from (§12.3): a 1% error on a position that is 20% of the book is 20 basis points of return, which is more than the entire management fee on some mandates. The upstream discipline is the subject of [Market Data Integrity](market_data_integrity_guide.md) and, for the specific case of a feed that lands after the cut-off, [Late-Arriving Data](../technology/late_arriving_data_guide.md).

### 4.2 The Valuation Date and the As-Of Time

The **valuation date** is the date the statement is drawn at. The **as-of time** is the moment the data was frozen: the cut-off for prices, FX rates and cash movements. Almost every private-client statement prints the first and omits the second, and the second is what determines whether a trade on the statement date is in or out.

The GIPS requirement is specific on dates: portfolios must be valued "at least monthly", "as of the calendar month end or the last business day of the month", and "on the date of all large cash flows" ✅ (GIPS Standards for Firms 2020, provision 2.A.23). The regulator is specific on the *daily* valuation point for portfolio-monitoring purposes, and ESMA's answer is a useful worked example of the trade-off: a firm is "obliged to value the overall portfolio at the beginning of the reporting period and evaluate the overall portfolio at least once each day, but is not obliged to have systems in place that calculate valuations on an on-going basis throughout each day", and one acceptable implementation is "a fixed portfolio valuation point for each day, for example at 06.00 hours after any overnight reconciliation is complete", which — with a 17:00 end of business day — leaves "11 hours in which to report to clients during working hours" ✅ (ESMA35-43-349, 15 December 2023, Q&A §8, Answer 1). Read that as a design brief: a *fixed* daily valuation point, after reconciliation, is regulator-acceptable and operationally cheaper than intraday valuation — and it makes the as-of time a named, testable property of the system rather than an accident of the batch schedule.

### 4.3 Time Zones across Booking Centres

There is no single moment at which the world's markets have closed on the same calendar date. A consolidated statement dated 30 September for a client booked in Singapore, Zürich and New York faces this on every line: the Singapore close (17:00 SGT) precedes the Zürich close, which precedes the New York close, which is already 1 October in Singapore. The three "30 September" closes are therefore three different moments, eight to twelve hours apart in wall-clock terms, and a single portfolio-wide return requires the system to pick one of three policies:

- **Local close per line** — each position at its own market's close for the statement date. Honest per line, but the *total* is a portfolio that never existed at any one instant;
- **One global cut-off** — all lines at a single as-of time (e.g. 16:00 London), which may pre-date the close of one market and post-date the close of another;
- **Booking-centre cut-off** — each entity valued on its own booking centre's end-of-day, then consolidated at a stated FX translation time.

Whichever is chosen must be printed, because the client's other custodian will not have chosen the same one, and the difference is not an error — it is a definition. This is a consistency problem dressed as a time-zone problem, and the general treatment lives in [Tunable Consistency Databases](../technology/tunable_consistency_databases_guide.md).

### 4.4 The FX Rate and Its Fixing Time

The FX rate is the decision with the largest single effect on a non-base-currency statement, because it applies to the whole book at once.

The two rates that matter in practice are both verified:

- **The ECB euro foreign exchange reference rates.** "The reference rates are usually updated at **around 16:00 CET** every working day, except on TARGET closing days. They are based on the daily concertation procedure between central banks across Europe, which normally takes place around **14:10 CET**. The reference rates are published for information purposes only. **Using the rates for transaction purposes is strongly discouraged**." ✅ (ecb.europa.eu, euro foreign exchange reference rates page, accessed 26 December 2026). Note the phrasing: a reference rate published at ~16:00 CET, from a concertation at ~14:10 CET, explicitly not for transactions.
- **The WM/Reuters (WMR) 4pm London fix.** The Financial Stability Board's final report describes the WMR 4pm London fix as "by far the dominant benchmark being used, not just in FX, but also as a key input in multi-currency equity, bond and credit indices", and the ECB's reference rates as the second most-used, "specifically non-financial corporates" ✅ (FSB, *Foreign Exchange Benchmarks — Final Report*, 30 September 2014, Executive Summary and §2–§5). The same report records that the WMR fix is derived from trades and transactable quotes on EBS and Thomson Reuters Matching, that "most investment mandates are benchmarked against global equity indices (e.g. MSCI), bond indices ... or credit indices ... that use the WMR 4pm London fixing for FX valuation and transaction purposes", and that "the volume spikes associated with the WMR 4pm fix tend to be largest at **month ends and quarter ends**, likely reflecting larger portfolio rebalancing needs" ✅ (same, §3 and §4).

Two consequences follow that a statement designer must confront rather than discover:

1. **Fixing times move and are described differently.** The FSB's 2014 report places the ECB reference rates at "2.15pm CET" ✅; the ECB's own page today describes a concertation at ~14:10 CET and a publication at ~16:00 CET ✅. Both are true statements about different events (the data collection and the publication). If the bank's contract says "the ECB rate", it has not necessarily said which moment — and a benchmark index that uses the WMR 4pm fix will not agree with a statement translated at a 16:00 CET reference rate even when the market has not moved, because they are different measurements at different times.
2. **The choice is worth real money.** On the illustrative book in §14 (USD 1.49m at the period end), a 0.4% difference between two candidate rates is about **SGD 6,000** on one statement's closing value, and the same order of magnitude on the return. That is larger than most monthly fee accruals.

Two more decisions hide inside "the FX rate": the **quote direction and cross-rate convention** (a USD/SGD rate may be a direct quote or synthesised from USD/xxx and xxx/SGD, and the round-trip does not give the same number), and the **spread**. A client-initiated conversion is done at a rate the bank quotes (with a spread); a valuation translation is done at a reference rate (with none). A statement that uses the client-dealing rate to translate the book, or the reference rate to book the client's conversion, is internally inconsistent — and that inconsistency shows up as an unexplained few basis points every quarter (§12.5).

### 4.5 Illiquid and Unquoted Assets

For an unquoted or thinly traded position the statement is carrying a *judgement*, not a price, and the only question is whether the judgement is disclosed as one. The mechanics the industry uses, and the disclosure each implies: a **mark-to-model** with the model name and the input hierarchy; a **valuation committee** with a dated approval; a **discount** (liquidity, blockage, marketability) with the reason; a **stale permitted mark** carried forward from the last available observation with the date of that observation shown; and **side pockets** for suspended positions, which must not be quietly valued at cost.

GIPS requires fair value for all portfolios ✅ (2.A.19) and treats **illiquid investments** as a defined term — "investments that may be difficult to sell without a price reduction or that cannot be sold quickly because of a lack of market or ready/willing investors" ✅ (Glossary) — and permits money-weighted returns for composites where illiquid investments are a significant part of the strategy ✅ (1.A.35(d)). For private-market positions the reporting frequency makes this unavoidable: the fund's own mark arrives quarterly and late, so a monthly statement *cannot* carry a current mark. The honest treatment is a dated mark with a note, not an interpolated number presented as a valuation. The fund-level conventions are owned by [Hedge Fund Guide](hedge_fund_guide.md), [Private Equity in Singapore](private_equity_singapore_guide.md) and [Asset Management Alternatives](asset_management_alternatives_guide.md); the reporting-layer obligation is simply: **show the date, show the method, show who approved it**.

### 4.6 The Month-End That Falls on a Weekend

This happens six or seven times a year per calendar, and it is where the contract and the calendar disagree. Two 2026 examples, verified by calendar arithmetic: **31 January 2026 is a Saturday** and **28 February 2026 is a Saturday**; **31 May 2026 is a Sunday**; and by contrast **30 September 2026 is a Wednesday** and **1 July 2026 a Wednesday** ✅ (Gregorian calendar, checked this pass).

The GIPS answer is permissive and worth quoting precisely: portfolios must be valued "as of the calendar month end **or** the last business day of the month" ✅ (GIPS Standards for Firms 2020, provision 2.A.23(b), required for periods beginning on or after 1 January 2010). So both are acceptable — which means the *choice* has to be made and printed:

| Policy | What the statement says | Consequence |
| --- | --- | --- |
| **Last business day** | "valued as of Friday 30 January 2026, being the last business day of the month" | truthful date; the valuation is one day short of the contractual month end; two consecutive statements may be 30 days apart in January and 27 days apart in February |
| **Calendar month end, last available price** | "valued as of 31 January 2026" using Friday 30 January closes | the label and the data are different dates; legitimate only if the price date is shown per line |
| **Calendar month end, rolled to the next business day** | "valued as of Monday 2 February 2026" | a *February* valuation presented as a January one; the cleanest break of the three for returns, the messiest for the label |

There is a fourth effect worth flagging to the performance team: whatever policy is chosen, the sub-periods of consecutive statements will not be equal-length months, so a "monthly" return series is not a series of equal periods, and the geometric chain over the year is still exact — but an *average* monthly return computed by dividing the annual figure by twelve is not. The FSB's observation that FX fix volumes spike at month and quarter ends ✅ (above) makes the weekend month-end worse than a calendar inconvenience: the price at the last business day of a month carries a documented activity spike, which is precisely the day the statement uses.

---
## 5. The Fee

There is no standard, and no regulator anywhere that prescribes the *basis* on which a private-client management fee is calculated. What exists is a contract, a system that implements it, and a set of conventions so old that nobody writes them down. This section is the list of things that must be written down. All arithmetic is illustrative and internally consistent with the §14 example.

### 5.1 The Basis

Four bases in common use, all defensible, none interchangeable (⚠ the bases are contract terms, not a market standard — see §15.2 F1):

| Basis | How it is calculated | Who it favours | Behaviour it creates |
| --- | --- | --- | --- |
| **Average daily balance (ADB)** | the mean of the daily portfolio values over the period | the client, when the book is rising | smooth across flows; the fee falls if the client takes money out mid-period |
| **Period-end (closing) balance** | the last valuation of the period | the bank, in a rising market | charges the client for money that arrived on the last day |
| **Opening balance** | the first valuation of the period | the client, in a rising market | charges nothing for a mid-period subscription |
| **Inflows-based** | a percentage of each contribution at the moment it is invested | neither, in particular | a transaction-fee shape on a management service; unusual for DPM |

The spread between the bases is not a rounding error. On the illustrative book in §14 — an ADB of USD 1,323,694.98 that rose to USD 1,496,836.35 at the close — the *same* 0.75% per annum on a 92-day quarter produces **USD 2,502.33 on ADB**, **USD 2,829.64 on the closing balance (+13.1%)** and **USD 2,079.45 on the opening balance (−16.9%)** (illustrative arithmetic; `× 0.0075 × 92/365`). A basis change in an agreement is a material change in the bill, and it is invisible on the statement unless the basis is printed next to the rate.

### 5.2 Tiers, Breakpoints and Pro-Rata Accrual

Tiered schedules introduce three questions that the fee schedule of a marketing brochure usually leaves open:

1. **Marginal or flat-at-last-tier.** Under a *marginal* schedule the client pays 1.00% on the first slice, 0.75% on the next, 0.60% above that. Under a *flat-at-last-tier* ("cliff") schedule, breaching a threshold re-prices the whole balance. On an illustrative USD 2,500,000 book with tiers of 1.00% to 2m and 0.75% to 5m, the marginal reading gives `2m × 1.00% + 0.5m × 0.75% = USD 23,750`, an effective 0.95%; the flat-at-last-tier reading gives `2.5m × 0.75% = USD 18,750`. A **26.7%** difference in the fee, from one unstated reading of one sentence.
2. **Per account or per household.** Three accounts of USD 900,000 each are at 1.00% per account under per-account tiering, or at the 2.7m tier rate under household aggregation. Brokerage and private-bank statements vary, and the client will notice.
3. **Pro-rata accrual.** All of these are implemented by accruing daily: compute the fee for each day on that day's balance (with the tier applied to that day's balance), accrue it as a liability, and charge the accumulated amount on the billing date. "Pro-rata" also has to name its **day count** — ACT/365 or ACT/360 are both common, and ACT/360 charges the client **1.39% more** for the same quoted rate than ACT/365 (365/360; illustrative). The day count is a commercial term masquerading as a coding convention, and it is the single most easily litigated line in a fee schedule.

### 5.3 In Advance against In Arrears, and Tax on the Fee

**In arrears** bills at the end of the period on the balance the client actually had. **In advance** bills at the start of the period on an estimate (usually the opening balance, or the prior period's balance), with a true-up or credit at period end. The difference is not only cash flow: it changes the *reported return*. A fee taken out at the start of a rising period reduces the base on which the period's gain is measured, so an **in-advance** fee produces a slightly higher reported net return in a rising market and a slightly lower one in a falling market, for the identical annual cost. A client who compares two managers' net returns is comparing the two fee *timings* as well as the two fee *levels*.

**Tax on the fee** is jurisdiction-specific and must be shown as its own line, because the management fee (which is a cost of the service) and the tax on it (which is a tax) are different disclosure objects. The only verified regulator position I have on this is MiFID II's: ESMA's view is that "transactional or service-based taxes related to the provision of an investment or ancillary service (such as stamp duty, transaction taxes or VAT, where applicable)" **should always be included** in the costs and charges disclosure, whereas "taxes related to the income/revenue generated by the investment" (income tax on coupons, capital gains tax) **may be included or not** at the firm's discretion ✅ (ESMA35-43-349, 15 December 2023, §9 Answer 26). Whatever the local tax, the statement decision is the same: show it, separate it, and include it in the all-in figure.

### 5.4 The Bundled Fee and the Performance Fee

**The bundled (wrap) fee** wraps advice, execution, custody and platform into one percentage. Two verified consequences: the GIPS standards require returns presented to a wrap-fee prospective client to be "calculated net of the entire wrap fee", applied to all wrap-fee portfolios in the composite and to any non-wrap-fee portfolios in it ✅ (GIPS Standards for Firms 2020, provision 2.A.48); and where a bundled fee cannot be split, provision 2.A.14 requires that **gross-of-fees** returns be reduced by "the entire bundled fee or the portion of the bundled fee that includes the transaction costs", and net-of-fees returns by "the entire bundled fee or the portion ... that includes the transaction costs and the investment management fee" ✅. Read that again: in a bundled world, "gross" and "net" can end up being nearly the same number, which is why bundled-fee reporting is a disclosure problem before it is a fee problem. The CFA Institute publishes a separate Guidance Statement on Wrap Fee Portfolios for this case ✅ (listed on gipsstandards.org, accessed 26 December 2026).

**The performance fee** adds four parameters and one asymmetry. The GIPS Glossary gives the definitions the industry argues about: a **high watermark** is "the return or value that a pooled fund or segregated account must exceed for the firm to be entitled to earn a performance-based fee", and a **hurdle rate** is "the minimum rate of return that a pooled fund or segregated account must exceed in order for the investment manager to be able to accrue a performance-based fee" ✅ (Glossary). Add the crystallisation schedule (quarterly, annual, on redemption, at deal close) and the **clawback** — "the repayment of previously earned performance-based fees" ✅ (Glossary) — and note that the standards require the clawback to be reflected "in the period in which it is repaid" ✅ (provision 2.A.34, required for periods beginning on or after 1 January 2020). And where a fee schedule includes performance fees or carried interest, the description of the calculation — including the hurdle rate, crystallisation schedule and high watermark — must be disclosed ✅ (provisions 4.C.12 and 5.C.11).

For a private client the practical point is simpler than the machinery: **a performance fee makes the high-water mark part of the statement.** A client who cannot see the mark, the hurdle and the crystallisation date cannot compute the fee they were charged, and a statement that shows a performance fee without those three numbers is an assertion, not a disclosure.

### 5.5 How the Fee Shows Up in the Return

This is the subtle one, and it is worth being precise, because it determines whether the number the client reads is gross or net:

- If the management fee is booked as a **portfolio expense** (an accrued liability inside the portfolio, deducted from the value), then a TWR computed from those values is **net of the fee**. The fee is in the return.
- If the management fee is booked as a **client withdrawal** (a redemption of units to pay the bank), then a TWR computed from those values is **gross of the fee**, because the TWR machinery by definition "negates the effects of external cash flows" ✅ (GIPS Glossary). The fee is then visible only in the MWR and in the fee line.

Both bookings are defensible; only one of them is usually disclosed. In the §14 illustration the difference is exactly measurable: **+1.7501% gross against +1.5800% net in SGD over the quarter — 17 basis points**, which is the fee and nothing else (illustrative arithmetic). A bank that reports the gross figure on a statement whose fee line sits below it invites the client to add them up and get a bigger number than the bank's own marketing; a bank that reports the net figure must ensure the fee engine actually books the accrual as an expense, or the "net" return is a claim the data does not support.

One structural rule from the standards is worth importing even though it binds composites, not statements: gross-of-fees returns must reflect the deduction of **transaction costs**, and net-of-fees returns must reflect transaction costs **and** investment management fees ✅ (GIPS Standards for Firms 2020, provisions 2.A.37–2.A.38, 2.A.13). "Gross" therefore never means gross of trading costs. If a pitch deck says "gross", ask which gross.

### 5.6 Which Choices Produce a Visibly Different Number

| Choice | Alternatives | Effect on the reported number | Size in the §14 example |
| --- | --- | --- | --- |
| **Fee basis** | ADB / closing / opening | changes the fee, hence the net return | ±13–17% of the fee |
| **Gross against net** | fee as expense / fee as withdrawal | moves the TWR itself | **17 bp** |
| **Day count** | ACT/365 / ACT/360 | same rate, different bill | **1.39%** of the fee |
| **Tier reading** | marginal / flat-at-last-tier | fee level | **26.7%** of the fee at a tier boundary |
| **Timing** | in advance / in arrears | the fee's effect on a period's return, sign depends on market direction | small, but systematic |
| **Tax treatment** | included in fee line / separate line / omitted | the all-in cost, and the regulator's view of the disclosure | jurisdiction-specific |
| **Bundled fee** | split / unsplit | whether "gross" is gross at all | material where wrap |
| **Performance fee** | with / without HWM, hurdle, crystallisation clarity | the entire fee | unbounded |

The honest instruction to a reporting team: **no statement should carry a return without, on the same page, the fee basis, the rate and tier reading, the day count and the gross/net basis.** Five fields, all already in the fee engine, none of them usually on the page.

---

## 6. Cash Flows and What They Do to the Arithmetic

### 6.1 The Taxonomy

A "cash flow" in performance terms is not the same thing as cash. It is an **external** movement of value between the client and the portfolio. Classifying correctly is the first half of the return calculation:

| Event | External flow? | Why it matters |
| --- | --- | --- |
| Subscription of cash into the portfolio | **Yes** — inflow | the classic flow; date, currency and FX matter |
| Redemption / withdrawal to the client | **Yes** — outflow | as above, in the other direction |
| Transfer in kind from another custodian | **Yes** — inflow of assets | valued at market on the transfer date (§6.4) |
| Transfer in kind out | **Yes** — outflow | same |
| Dividend or coupon received into the portfolio | **No** — internal income | a total return includes it; a cash-basis statement shows it on the pay-date (§6.3) |
| Dividend paid out to the client's current account | **Yes** — outflow | the income left the portfolio |
| Management fee charged to the portfolio | **No** (if booked as an expense) | an expense, not the client's decision (§5.5) |
| Withholding tax, stamp duty, trading commission | **No** | costs of the portfolio |
| Corporate action cash (merger consideration, return of capital) | **No** | transformation within the portfolio |
| Lombard loan drawdown into the portfolio | **Yes** — but see the note | borrowing is a liability of the client; the loan must be shown alongside the assets or the return is levered and the client is not told |
| Transfer between two accounts of the same client | **Yes** for the account, **No** for the household | the classic consolidation error (§8.2) |

The Lombard line is where the §7 of [Private Banking](private_banking_guide.md) meets this guide: a securities-backed loan whose proceeds are invested inflates the portfolio value and the return on equity, and a statement that shows the portfolio without the facility shows a return on borrowed money as if it were the client's own. GIPS is explicit that returns must be calculated net of discretionary leverage unless specified otherwise, and that assets are not grossed up as if the leverage did not exist ✅ (GIPS Standards for Firms 2020, provisions 2.A.2(b), 2.A.15).

### 6.2 The Timing Convention

Four timing questions, each of which changes the number:

1. **Which date does the flow have?** Trade date or settlement date. GIPS requires trade-date accounting ✅ (GIPS Standards for Firms 2020, provision 2.A.9), so the *performance* convention is settled for a GIPS-reporting firm — but the *bank account* only sees the cash on the settlement date, which is what the client's own bank statement says, which is what they will compare to.
2. **Start of day or end of day?** A flow on the valuation date can be placed at the beginning of the day (it earns that day's return) or at the end (it does not). GIPS leaves the choice to the firm's policy — flows must be treated "according to the firm's composite-specific policy" ✅ (provision 2.A.24(e)) — and requires the methodology to be applied consistently per portfolio ✅ (2.A.24(g)). The choice is invisible on the statement and worth tens of basis points on a flow day (§6.5, §12.4).
3. **What happens when the flow lands exactly on the period end?** A subscription dated 30 September, valued in the closing valuation, contributes to the closing value but not the return; the same subscription posted on 1 October is neither. The period boundary is therefore a workflow decision (who posts what by when), not an arithmetic one.
4. **What happens when the flow is in a different currency?** Two FX decisions on one flow: the rate used to translate the flow for the performance calculation, and the rate actually dealt. They will not be the same, and the difference is a real cost the client paid (the spread) which shows up nowhere unless the statement separates it.

### 6.3 The Ex-Date and the Pay-Date

Income is the classic divergence between two honest statements. A dividend has three dates that matter: the **declaration date**, the **ex-date** (from which the buyer of the shares is no longer entitled), and the **pay-date** (when the cash arrives). Under the accrual convention GIPS requires — "accrual accounting must be used for fixed-income securities and all other investments that earn interest income", with the exception that interest income on cash and cash equivalents may be recognised on a cash basis, and "any accrued income must be included in the beginning and ending portfolio values" ✅ (GIPS Standards for Firms 2020, provision 2.A.10) — a September statement carries a dividend that goes ex on 28 September and pays on 15 October as a **receivable**, and the September return includes it. A cash-basis statement does not, and its September return is lower by the amount of the dividend divided by the portfolio value. Neither statement is wrong; the second one's client will call when the dividend appears in October and "was not in the return".

The corporate-action lifecycle itself — announcement, ex-date, record date, pay-date, and the difference between a mandatory and a voluntary event — belongs to [Investment Portfolio Operations](investment_portfolio_operations_guide.md); the reporting rule this guide adds is that **the statement must say which basis it uses**, because "dividend included" versus "dividend not yet received" is a difference the client can see in their own bank account on a different date.

### 6.4 Transfers In Kind

A transfer in kind is the highest-risk flow in private-client reporting, for four reasons:

- **It is an inflow of assets, not cash**, so it must be valued at market value on the transfer date, which means the transfer date must be a valuation date — a compliance point GIPS reaches through the "large cash flow" revaluation requirement ✅ (2.A.23(c)) and the Glossary definition of large cash flow ✅;
- **Its cost basis travels with it** — the lots keep their original acquisition dates and cost, which the receiving custodian must obtain from the delivering one. Where the basis cannot be obtained, the honest statement value is **"cost basis unavailable"** with a disclosure; defaulting the basis to the market value on the transfer date manufactures a zero gain and understates the client's eventual tax. (That default is common in real systems. It is the single worst silent behaviour in a cost-basis engine.)
- **It is often multi-currency and multi-entity**, so it hits §8's consolidation rules at the same time;
- **It triggers the "large cash flow" threshold** in almost every policy, which means the performance engine must revalue on that day or the return for the period is wrong.

### 6.5 The Single Largest Source of Disagreement

Flows, not fees. The reason is arithmetic: the fee is a small, smooth, disclosed number; a flow is a large, lumpy, undated-in-advance number that changes the denominator of the return for every subsequent day.

The magnitude, honestly stated: a USD 500,000 flow into a USD 1,000,000 portfolio on a day the portfolio rises 1% produces a **true** return of **+1.00%**. If the flow is treated as arriving at the end of the day — the default in many systems, and the same as Modified Dietz with a zero weight — the day's reported return is `(1,515,000 − 1,000,000 − 500,000) / 1,000,000 =`, **+1.50%** (illustrative arithmetic). **Fifty basis points, on one day, from one flag.** Repeated across a quarter with a handful of flows, that is more than the entire annual management fee, in the wrong direction for whichever side the flag favours.

And the disagreement is not only arithmetic: the client's own bank record shows the transfer on the date *their* bank sent it, the custodian shows the value date, the statement shows the trade date, and the FX rate applied may be the fixing of a different day. The reconciliation recipe that ends the argument is four agreements, in order: **(1) the amount in the client's currency; (2) the value date; (3) the FX rate and its fixing time; (4) whether the flow sits in the opening or the closing valuation.** If all four are on the statement, the argument is over before it starts. Structure the reporting contract around them (§11.4).

---

## 7. Cost Basis and Tax Lots

### 7.1 The Methods

A cost-basis engine answers one question: when a lot of an instrument is sold, which acquisition does the sale consume? The answer determines the realised gain and the remaining unrealised gain, and therefore two numbers on the same page.

**FIFO, LIFO, average cost and specific identification** are the four answers, and the most authoritative description of how they differ in practice is a tax administration's, not an investment standard's. IRS Publication 550 (2025) sets out, for shares in a mutual fund, that a taxpayer "can choose one of the following methods" under a cost basis: **specific share identification** and **first-in first-out (FIFO)** — with specific identification requiring the taxpayer to "specify to your broker or other agent the particular shares to be sold or transferred at the time of the sale" and to "receive confirmation in writing from your broker or other agent within a reasonable time"; and FIFO applying where "your shares were acquired at different times or at different prices and you cannot identify which shares you sold", in which case "the oldest shares you own are considered sold first" ✅ (IRS Publication 550 (2025), *Investment Income and Expenses*, Cost Basis / Specific share identification / FIFO). The same publication provides for an **average basis** method for shares of a mutual fund (and for dividend-reinvestment shares), where "the basis of each share of identical stock in the account is the aggregate basis of all shares of that stock in the account divided by the aggregate number of shares", and records that the double-category method may no longer be used ✅ (same, Average Basis).

Two points follow that matter to a statement:

- **LIFO is not a separate tax method in the way FIFO is.** It is specific identification exercised in reverse — you nominate the most recent lot. Where specific identification is permitted, LIFO is available; where it is not (because the client did not identify the lot, with confirmation), FIFO applies by default and the client cannot retroactively choose.
- **The default is not neutral.** FIFO on a position accumulated in a rising market realises the oldest, lowest-basis lots and therefore the largest gain. A statement that applies FIFO silently has made a tax decision on the client's behalf and presented it as an accounting convention.

### 7.2 The Jurisdiction Question

Cost basis, lot relief, and what counts as a taxable gain are questions of tax law, and they differ by jurisdiction, by entity type and by the residence of the holder — which means they also differ *within one consolidated statement* (§8). A bank cannot choose one global method for a client with a trust in one jurisdiction, a company in another and a personal account in a third.

The reporting-layer consequence: the **method and the jurisdiction belong in the statement's footnote and in the client's account set-up**, and where a client has elected a method (as IRS Publication 550 requires for average basis, by written notice to the custodian ✅), the election is a *record*, dated, and the report must state it. The repo's tax reporting content — FATCA/CRS self-certification, AEOI and the annual reporting of financial accounts — lives in [Cayman/BVI Master-Feeder](cayman_bvi_master_feeder_guide.md) and is deliberately *not* this guide's subject; that reporting is about the tax authority, not about the client's lot history, and the statement is not a substitute for either.

⚠ One widely repeated proposition I could not re-verify at source during this pass: that Singapore imposes no capital gains tax, which is why a Singapore-resident private client's cost-basis method is frequently a *contractual* rather than a *statutory* matter. The IRAS pages I tried returned 404 to my extractor on 26 December 2026 (see §16), so I hold the point as flagged rather than verified, and the guide's argument does not depend on it: the closing point is that **the method the statement uses must be named**, whatever the jurisdiction's law.

### 7.3 Realised against Unrealised

- **Realised** gain = proceeds less cost basis for lots actually disposed of, on the settlement or trade date according to the firm's policy (with trade-date accounting under GIPS ✅, provision 2.A.9).
- **Unrealised** gain = market value less cost basis for lots still held, at the valuation date, at the valuation price, in the reporting currency.
- **Income** = dividends, coupons and other income earned in the period, accrued per the firm's basis (§6.3).

GIPS defines **total return** as "the rate of return that includes the realized and unrealized gains and losses plus income for the measurement period" ✅ (Glossary), and **income return** as the income earned on all investments "(including cash and cash equivalents) during the measurement period" ✅ (Glossary). That definition is worth putting on the statement because a "gain" line without the split invites the client to compare a realised gain (tax-flavoured, historic, lot-dependent) with a total return (market-flavoured, currency-dependent) and conclude the bank has been lying to them all year.

### 7.4 Why the Statement's Gain and the Tax Report's Gain Differ

They are different documents answering different questions, and the differences are systematic rather than accidental:

| Source of difference | Statement | Tax report |
| --- | --- | --- |
| **Basis** | accounting cost (often average or as-booked) | the jurisdiction's tax cost basis |
| **Scope** | all gains, realised and unrealised | realised dispositions only, plus income as the law requires |
| **Currency** | reporting currency, translated | the tax jurisdiction's currency, translated at its own rule; FX gain is itself a tax concept |
| **Timing** | trade or settlement date per policy | the tax year's realisation date rule |
| **Disallowed items** | ignored | wash sales, loss disallowances, return of capital, premium amortisation, basis adjustments from corporate actions |
| **Withholding and treaty** | a cost line | a credit, claimant, recoverable |
| **Entity** | the account, and the consolidation group | the taxpayer of record; a trust, a company and an individual are three taxpayers |
| **Period** | statement period, which need not be the tax year | the tax year |
| **Purpose** | a market-value and performance record | a taxable income record |

Neither number is a return. The statement's gain is not a return either (a gain divided by cost is a return on *cost*, not on the capital employed); the return is the performance block's job. Keeping the three apart in the client's mind is a disclosure function, and one sentence of methodology note does it.

---
## 8. Consolidated Reporting

### 8.1 Multiple Booking Centres and Currencies

A consolidated statement is not a bigger statement; it is a **different claim**. Where the single-account statement says "this is what your account is worth", the consolidated statement says "this is what your accounts, across these entities, in these currencies, were worth at these moments, translated at these rates, on this basis". Four new parameters arrive at once: the entity set, the currency translation, the valuation-moment policy (§4.3) and the inclusion rules (§8.2).

The mechanical sequence, and where it can go wrong:

1. **Entity-level valuation** — each booking centre (Singapore, Hong Kong, Zürich, New York) values its own book at its own close, in its own base currency, on its own pricing policy;
2. **Translation** — each entity's positions are translated into the reporting currency at one stated rate per currency pair, from one stated source at one stated fixing (§4.4) — but only *after* translation of the entity's own base currency, so a position held in a third currency has already been through two translations (position currency → entity currency → reporting currency). Two roundings, two spreads if any, one statement;
3. **Aggregation** — positions are summed. If the same instrument is held in two entities, the statement should show one position with the entity breakdown, not two lines with the same name (a client reads two lines as two holdings);
4. **Elimination** — inter-entity transfers, internal loans, and fees charged by one entity to another must be eliminated, or the client's consolidated fee line double-counts what one entity charged and the other charged on;
5. **Present-day total** — and the honest footnote: a *management view* of assets that legally belong to different entities, possibly different jurisdictions, held under different agreements.

The GIPS standards have an explicit provision against double-counting at firm level — "the firm must not double count assets when calculating total firm assets, composite assets, or pooled fund assets" ✅ (GIPS Standards for Firms 2020, provision 2.A.3) — which is the same discipline the client consolidation needs, for the same reason: a client viewing the same asset twice will draw a conclusion the bank did not intend.

### 8.2 What Consolidation Adds and What It Excludes

**Adds:** positions across centres; a household view (spouse, children, family entities) where the client has consented; a single fee and cost total, which is what a regulator's ex-post cost disclosure requires at the *client* level rather than the account level (§10.1); a single performance figure, which is where §3's decisions get multiplied by §4's and §8's.

**Excludes, and must say so:**

- **Assets held elsewhere.** Unless the client has authorised a data feed or an aggregation link to another institution, the consolidated view is the bank's view. It is not the client's net worth.
- **Liabilities that are not the bank's.** A Lombard facility at the bank belongs *on* the statement (§6.1); a mortgage at another bank does not appear unless aggregated. A "total assets" line without a "total liabilities" line is marketing.
- **Trust and estate assets the client benefits from but does not own.** The trustee is the bank's client, the beneficiary is not (cross-ref [Singapore Trust Companies](singapore_trust_companies_guide.md)); including trust assets in a beneficiary's consolidated statement is a legal statement about ownership that the bank is not entitled to make.
- **Positions in an entity the client does not control** (a company where they hold 30%), except as an indicative memorandum view, labelled as such.
- **Anything the client has not permissioned**, including the accounts of another family member.

The disclosure that makes consolidation honest is one sentence per page: the **scope** (which entities are in, which are out), the **ownership basis** (legal owner or beneficial), the **translation** (which rate, from which source, at which time), and the **valuation date** (which close, in which time zone).

### 8.3 The Ownership Question — Entity against Beneficial Owner

Three positions on one asset, all defensible, none interchangeable:

| View | Who the bank's client is | What the statement shows | Risk if slipped |
| --- | --- | --- | --- |
| **Entity / legal owner** | the account holder of record (individual, company, trust) | that entity's assets, valued per that entity's agreement | the client asks about "my" assets and is shown someone else's |
| **Beneficial owner** | the person who bears the economic benefit | assets held for their benefit, aggregated, with the entity provenance | implies ownership and control the bank cannot warrant; conflicts with the trustee's duty |
| **Household / family office** | a group of related parties, with consent | everything permissioned, one currency, one as-of | consent scope creep; privacy exposure between family members |

The rule that keeps this clean: **the statement header names the legal owner**, the consolidation section names the beneficial owner, and the difference between them is a footnote, not a design decision by a template. For an architect, this is an access-control model before it is a reporting one: the ownership graph that decides what a statement may *show* is the same graph that decides who may *read* it. The party-and-role modelling behind it is [Wealth Management](wealth_management_guide.md) §6.4 (client 360) and [Data Models for Banking and Insurance](data_models_banking_insurance_guide.md); nothing here re-derives it.

---

## 9. The Benchmark Question for a Private Client

### 9.1 Why a Composite Benchmark Is a Compromise

A benchmark should be investable, fair, specified in advance, and matched to the mandate. A private client's mandate is bespoke: their own risk profile, their own currency, their own restrictions (no tobacco, no leverage, keep the concentrated legacy stock), their own cash need. So the benchmark can never be a single index — it has to be built, and the building is where the compromises accumulate:

- **The weights are a policy statement, not a fact.** A 60/40 blend embeds a decision about what the client's allocation *should* be, which may differ from what it *is*;
- **The rebalancing rule changes the answer.** GIPS's own example of a blended benchmark is "60% XYZ World, 40% XYZ Aggregate Fixed Income, **rebalanced on a monthly basis**" ✅ (Guidance Statement on Benchmarks for Firms, effective 1 April 2021, revised July 2023) — and a monthly-rebalanced blend earns a rebalancing premium or drag that a buy-and-hold investor never receives;
- **The currency of the benchmark decides the currency of the comparison.** An index computed in USD with its own FX fixing, compared to a return in SGD, measures the FX decision as if it were performance (§4.4);
- **The tax and withholding assumptions** of the index provider are not the client's;
- **A portfolio-weighted custom benchmark** — built from the client's own allocation — is the most "fair" by fit and the least comprehensible; the guidance statement says as much: such a benchmark "has limitations with respect to its comprehension by a prospective client or prospective investor", and "a publicly available market index is generally more understandable to the prospective client and easier to measure versus a portfolio-weighted custom benchmark" ✅ (same).

What the standards require when the benchmark is custom is exactly what a statement needs: if a custom benchmark or combination is used, the firm must "disclose the benchmark components, weights, and rebalancing process, if applicable", "disclose the calculation methodology", and "clearly label the benchmark to indicate that it is a custom benchmark" ✅ (Guidance Statement on Benchmarks for Firms). And where there is genuinely no appropriate benchmark, the firm "must disclose why no benchmark is presented" ✅ (same, *No Appropriate Benchmark*). That last sentence is the most useful thing in the guidance for private clients: **"no benchmark" is an acceptable answer, stated honestly; a bad benchmark is not.**

### 9.2 Is Attribution Meaningful at This Level

Attribution decomposes a return into allocation, selection and interaction — the Brinson framework whose papers and definitions are carried by [Investment Portfolio Operations](investment_portfolio_operations_guide.md) §7.2 and not re-derived here. Whether it means anything for a private client depends entirely on which of the five decisions preceded it:

- **For a discretionary sleeve managed against a stated policy benchmark**, attribution is meaningful, because the policy weights are the reference and the manager's decisions are the deviations from them. That sleeve's attribution belongs in the quarterly review, not the statement.
- **For the consolidated household statement**, attribution is close to meaningless: multiple managers, multiple currencies, multiple entities, unlisted positions, and cash that no one is managing against anything. An "allocation effect" computed against a blended benchmark that the client never agreed to is a number with a persuasive appearance and no referent.
- **Where the benchmark is a compromise** (§9.1), the attribution inherits the compromise: the allocation effect is measured against weights that are themselves a policy claim.

So the honest position: **attribution is a management artefact, for a sleeve, against a stated policy; it is not a statement artefact.** A statement that prints an allocation effect for a consolidated multi-entity book is performing precision it does not have.

### 9.3 How to Read the Against-Benchmark Line

Six questions, in order, that turn "we beat the benchmark by 40 basis points" into a checkable claim. This is the checklist the RM should be able to answer without leaving the page:

1. **Which benchmark, and which version of it?** Name, provider, currency, total-return or price-only, and the rebalancing rule; and whether it is *custom* — which must be labelled as such ✅ (Guidance Statement on Benchmarks for Firms).
2. **Whose fees?** A **net** return against a **gross** index is not a comparison; the guidance statement acknowledges "custom net benchmarks" built from the annual management charge, total expense ratio or bundled fee ✅ (same), which is the only honest way to compare a net figure — and it must be said which basis the index uses.
3. **Whose currency?** If the return is in SGD and the index is in USD, the difference includes the FX move, and the FX move is not skill.
4. **Whose period?** A quarter, a year, since inception, since a manager change? A benchmark comparison that silently changes its own start date when the manager changes is a marketing choice (§3.3, on annualising short periods).
5. **Arithmetic or geometric difference?** "40 basis points ahead" can mean `R − B` or `(1+R)/(1+B) − 1`; at single-digit returns the difference is small but it is a difference, and over years it compounds.
6. **Is the comparison statistically anything?** Over one quarter, a 40 bp difference is noise; the standards' own treatment of a "benchmark change" and of supplemental information exists because the market abuses this, and the Guide does not decide the question for you.

And the four-field rule from §5.6 applies here too: a benchmark line without **name, currency, fee basis and period** on the same page should not be printed at all.

---

## 10. Disclosure and the Regulator

The regulator does not, in general, prescribe how a private-client statement is *calculated*. It prescribes what must be *told* — and the "told" obligations are remarkably specific about costs. What follows is what I verified at source, with dates, and §10.4 is what I could not.

### 10.1 Ex-Ante and Ex-Post Costs and Charges

The verified position is the MiFID II one, read through ESMA's consolidated Q&A (ESMA35-43-349, **15 December 2023**, which states on its face that it "is not updated after 31 December 2023"; for Q&As issued from 1 January 2024 ESMA directs readers to its Q&A IT tool) ✅. The relevant obligations, as ESMA states them:

- **Art 50(9) of the MiFID II Delegated Regulation** — an investment firm that "has or has had an ongoing relationship with a client, shall provide this client with ex-post information on the total costs and charges", and "such information shall be based on costs incurred and shall be provided on a **personalised** basis" ✅ (ESMA Q&A §9, Answer 1).
- **Frequency and form** — the legal obligation is **annual**: the client receives "an overview of the total costs and charges incurred in the previous year, based on their personal circumstances and actually incurred costs", and those costs "shall be totalled and expressed **both as a cash amount and as a percentage**", as described in Article 50(2) ✅ (ESMA Q&A §9, Answers 4 and 5). More frequent (e.g. quarterly) reporting is permitted, not required, and where a firm does it, ESMA expects it to "ensure the differences between the annual ex-post figures based on actual costs, and the quarterly cost figures are minimized" and to "use realised and known ex-post cost figures" ✅ (Answer 5).
- **The illustration** — under Article 24(4) of the Directive and Article 50(10) of the Delegated Regulation, firms must provide "an illustration to show the cumulative effect of the costs on the return"; the format is not prescribed (graph, table or narrative), but the illustration must show the effect of the overall costs and charges on the return, show any anticipated spikes or fluctuations where applicable, and be accompanied by a description ✅ (ESMA Q&A §9, Answers 2 and 3).
- **The cost taxonomy** — Annex II of the Delegated Regulation lists the costs, and ESMA's summary of the PRIIPs comparison identifies the categories as "(i) one-off costs; (ii) ongoing costs, which include transaction costs incurred when trading and (iii) incidental costs, such as performance fees" ✅ (Answer 6); and among the Annex II examples are "stamp duty and transactions tax (relating to both service costs and financial instruments costs)" ✅ (Answer 26).
- **Timing of the first annual report** — ESMA expects the first annual ex-post information "on the basis of a time period that ends at the latest one year (12 months) after the date on which the ongoing relationship has started", and provided "as soon as possible after the above annual anniversary" ✅ (ESMA Q&A §9, Answer 21).
- **Combining it with the periodic statement** — a firm may satisfy Art 50(9) "together with any existing periodic reporting to clients"; where it uses the portfolio-management periodic statement required by **Article 60**, "the information provided in this statement needs to also fulfill the requirements of Article 50(9) and (10), i.e. it would need to be expanded", and the firm is still not exempt from providing the annual aggregate even if the periodic statement is quarterly or monthly ✅ (ESMA Q&A §9, Answer 32).
- **Presentation** — under the fair, clear and not misleading obligation (Art 24(3)), ESMA expects the ex-post cost information to be presented "through a standalone document" or "within a document of wider content, provided that it is given the necessary prominence", and "should also not be mixed with other information or marketing communications included in that wider document" ✅ (ESMA Q&A §9, Answer 33).

For the statement designer this is a specification, and a demanding one: **one annual document, personalised, in cash and in percentage, with an illustration of the cumulative effect on return, prominent, not mixed with marketing, supporting the same numbers on every quarterly statement it accompanies.** That is the single most concrete statement-content requirement I was able to verify in this pass, and it is European, not universal.

### 10.2 The Periodic Statement Requirement

Two verified obligations frame the statement itself:

- **Adequate reports.** "Article 25(6) of MiFID II requires firms to provide clients with adequate reports on the investment service provided. These reports shall include periodic communications to clients, taking into account the type and the complexity of financial instruments involved and the nature of the service provided to the client." ✅ (ESMA Q&A §8, Answer 1). Note the article number: ESMA attributes the periodic-reporting obligation to **Art 25(6)**. The brief for this guide cited "Art 25(5)" for the 10% drop rule; I could not confirm that attribution at source (§15.3), and the article text itself was not retrievable from EUR-Lex this pass (§16). What follows is what ESMA's text says, dated.
- **The 10% depreciation rule.** "Article 62(1) of the MiFID II Delegated Regulation requires firms to meet additional reporting obligations so clients are made aware when the overall value of their portfolio, as evaluated at the beginning of each reporting period, depreciates by 10% and thereafter at multiples of 10%" ✅ (ESMA Q&A §8, Answer 1). The mechanics ESMA accepts: a firm "is obliged to value the overall portfolio at the beginning of the reporting period and evaluate the overall portfolio at least once each day", and may set "a fixed portfolio valuation point for each day, for example at 06.00 hours after any overnight reconciliation is complete", informing the client by the end of that business day ✅ (same). Two details that matter to a reporting architect: **cash withdrawals do not trigger the test** — the beginning-of-period value "includes the value of the cash withdrawn" until a periodic statement discounts it ✅ (Answer 2) — and **cash added after the start of the period** raises the current value without changing the invested value at the start ✅ (Answer 4). The reporting period is described by ESMA as "usually every three months" ✅ — a description, not a prescription.
- **Leveraged instruments and contingent liability transactions.** Under **Article 62(2)**, a firm must report to clients holding positions in leveraged financial instruments or contingent liability transactions where "the initial value (original cost) of each instrument depreciates by 10% and thereafter at multiples of 10", on an instrument-by-instrument basis unless otherwise agreed, "no later than the end of the day in which the threshold is exceeded" ✅ (ESMA Q&A §8, Answer 3).

Read together with §3: the regulator's threshold tests are **value tests**, not return tests, and they reference the value at the beginning of the *reporting period* — which is why the statement period definition is a compliance object and not a typesetting one.

### 10.3 Inducements and the All-In Fee

The all-in cost number exists because the client's cost is the sum of three things the client cannot see separately: what the firm charges (advisory, management, custody, platform), what the instrument costs (ongoing charges, transaction costs inside the fund, performance fees), and what anyone else is paid in connection with the sale or management (third-party payments and inducements). ESMA's statement of the disclosure obligation is explicit that it covers both sides: "all costs and associated charges charged by the investment firm for the investment service(s) and/or ancillary service(s) provided to the client as well as ... all costs and charges associated with the manufacturing and managing of the financial instruments", with those costs listed in Annex II ✅ (ESMA Q&A §9, Answer 26). The Q&A carries a dedicated inducements section (its §12, last updated 28 May 2020) ✅ — I read only the headings of that section, not its answers, this pass, and have not asserted its content beyond existence.

The practical reporting point: **an "all-in fee" that only counts what the bank bills is not all-in.** The instrument-level cost arrives from the fund manufacturer, sometimes annually, sometimes never; ESMA's own expectation is that a firm without the data "should liaise with the manufacturer (e.g. the fund manager) to obtain information on costs and charges of the financial instrument", and if the annual figure does not reflect the holding period "the firm will, on a best effort basis and possibly with the manufacturer's help, have to make adjustments" ✅ (ESMA Q&A §9, Answer 1). A bank that cannot get the fund's cost data cannot produce an honest all-in number, and the honest response is a disclosed limitation, not an estimate presented as fact.

### 10.4 Singapore — What I Verified

Two MAS instruments I could verify at source, both about *advice and sale*, neither about statement content:

- **MAS Notice FAA-N16, "Recommendations on Investment Products"** — page shows **Last Revised Date: 14 December 2026**; issued pursuant to section 58 of the Financial Advisers Act (Cap. 110); applies to licensed and exempt financial advisers and their representatives; the MAS page describes it as setting "the standards to be maintained by financial advisers and representatives when making recommendations on investment products, including assessing a customer's knowledge and experience in complex products", covering "Know your client", "Customer knowledge assessment", "Needs analysis", and "Documentation and record keeping" ✅ (mas.gov.sg/regulation/notices/notice-faa-n16, accessed 26 December 2026).
- **MAS Notice SFA 04-N12, "Sale of Investment Products"** — page shows **Last Revised Date: 4 January 2019**; issued pursuant to sections 101 and 293 of the Securities and Futures Act (Cap. 289); applies to CMS licensees, banks, merchant banks and finance companies conducting SFA-regulated activities, their representatives, and CIS managers; sets requirements for the Customer Account Review and Customer Knowledge Assessment before transacting in specified investment products, plus documentation and record keeping ✅ (mas.gov.sg/regulation/notices/notice-sfa-04-n12, accessed 26 December 2026).

What I could **not** do this pass: verify any MAS instrument that prescribes the content of a private client's periodic statement or an ex-post cost disclosure of the MiFID II kind, and confirm that an MAS document titled "Guidelines on Disclosure and Advisory Process" exists. A guessed URL for that title returned 404, an MAS guidelines index exists (it reports 126 guidelines in total across its filters ✅, mas.gov.sg/regulation/guidelines, accessed 26 December 2026) but its listing did not render to my extractor, and MAS's site search is JavaScript-driven and returned no results to it. I have therefore **not** asserted a Singapore statement-content requirement, and §16 records the gap. The Singapore instrument taxonomy — directives, notices, guidelines and their differing legal effect — is [MAS Regulations, Guidelines and Industry Expectations](mas_regulations_guidelines_guide.md) §3; this section does not re-derive it.

The consequence for a Singapore-booked client is worth stating plainly: **the most specific statement-content obligations I verified are European.** A Singapore-based private bank that books clients in Singapore and serves EU-resident clients may find the MiFID II cost disclosure travelling with the client; one that serves only Singapore residents has the conduct notices above and the general fair-dealing obligation, and the statement's cost disclosure is then largely a matter of contract and good practice rather than of rule. Which is precisely why the contract (§11.4) carries the weight in Singapore.

---
## 11. Data and Architecture

### 11.1 Where Each Number Comes From

The wealthtech stack itself — client layer, advisory layer, portfolio layer, execution layer, data layer, and the platform landscape — is [Wealth Management](wealth_management_guide.md) §6 and is not repeated here. What follows is the *reporting* slice: which system is the system of record for each number on the page, and which failure breaks it. Every line in this table has produced a real complaint somewhere in the industry.

| Number on the page | System of record | Owner | The failure that breaks it |
| --- | --- | --- | --- |
| Quantity held | position keeping / portfolio management system | operations | a trade not yet booked, a corporate action not yet applied, a transfer in kind not yet received |
| Price | price service (vendor or exchange feed) | market data | stale price, wrong instrument identifier, wrong price type (bid vs mid vs close) |
| Price date | price service | market data | omitted; the statement then implies today's price for last week's mark |
| Market value | reporting engine (quantity × price × FX) | reporting | a rounding convention applied at the wrong level (per line vs per total) |
| Cash, accrued interest | general ledger | finance | trade-date vs settlement-date cash; interest accrual not run before the statement |
| FX rate | FX service / rate matrix | treasury | fixing time, source, quote direction, stale rate on a holiday |
| Transaction detail | transaction engine | operations | trade date vs settlement date; fee embedded in price vs separate |
| Corporate action | corporate actions engine | operations | announcement not processed; ex-date vs pay-date; mandatory vs voluntary event |
| Return | performance engine | performance | the five decisions of §1.4, applied inconsistently or undocumented |
| Fee | fee engine | product / finance | basis, tier reading, day count, accrual run order |
| Cost basis | cost-basis engine | operations / tax | method, lot selection, basis unavailable after a transfer |
| Benchmark series | performance engine (licensed index feed) | performance | index version, currency, net vs gross basis, licence restriction on use |
| Disclosure wording and version | document composition / content management | compliance | template changed without a version; two entities printing two wordings |

### 11.2 The Golden Record and the Control Totals

The **golden record** is not a database; it is a rule: for each instrument, each date and each currency, exactly one authoritative price, one authoritative FX rate and one authoritative position set, with a lineage reference to its source, and with every other system's copy treated as a cache with an expiry. Everything on the statement is a join of those three, plus the terms of the agreement. The governance of that rule is [Data Governance](../technology/data_governance_guide.md).

The **control totals** that make a statement trustworthy are small in number and each catches a distinct class of error:

1. **Statement continuity** — this period's opening value equals last period's closing value, exactly. The single highest-value control in client reporting: it catches almost every restatement, late corporate action and re-booked trade that would otherwise surface as a client's "you changed my numbers" call months later.
2. **Position tie-out** — sum of (quantity × price × FX) per account equals the statement's total market value; per entity equals the consolidated entity total; and the sum over entities equals the consolidated total after elimination. Three separate arithmetic identities, three separate tests.
3. **Custodian tie-out** — the bank's position record agrees with the custodian's, by instrument, by account, on the valuation date.
4. **Unit tie-out** — for fund positions, units × published NAV per unit equals the position value, tied to the transfer agent's record; a difference is a share-class, rounding or pricing-date error, not a rounding error.
5. **Cash tie-out** — the general ledger's cash balance equals the custodian's cash balance plus/minus items in transit, listed individually.
6. **Fee tie-out** — total fees billed in the period equals fee income recognised in the general ledger, and re-computing any single client's fee from the schedule the statement prints reproduces the amount charged, to the cent.
7. **Performance identity** — closing value = opening value + external flows + income + realised gains + unrealised change − fees and costs. If this does not close, the return is not the only number that is wrong.
8. **Completeness** — the count of statements produced equals the count of eligible accounts; an account without a statement is a compliance event, not a batch artefact.

### 11.3 Why Statements Break at Month-End

Month-end is the one day when everything the reporting chain depends on is simultaneously at its worst: the price files arrive late, the corporate-action backlog is at its peak, the FX fixing is at a month-end activity spike (§4.4, verified ✅), the trade desk is doing month-end rebalancing, the fee run must execute *after* the final price but *before* the statement, and the reconciliation window is compressed. (The last four are practitioner reasoning rather than a measured statistic; only the FX activity spike is a sourced observation. They are stated as the expected pattern from the dependencies above, not as findings.) Three specific orderings cause most of the damage:

- **Fee before price.** If the fee accrual run executes before the last price file arrives, the fee is computed on stale valuations and does not tie to the statement's own fee line (control 6 fails, and a client who checks the arithmetic finds it does not work).
- **Statement before corporate action.** If the statement is drawn before the corporate-action batch completes, the positions are pre-split and the prices are post-split. The total can even be right while every per-unit figure is wrong (§12.1).
- **Consolidation before all entities close.** If the group statement is produced when the last booking centre closes but the first one's data was frozen hours earlier, the "as-of" is three different moments and the FX translation uses rates from a moment none of the valuations used (§4.3).

The architectural answer is not a faster batch; it is a **sealed valuation snapshot** — a frozen, timestamped, versioned cut of positions, prices, FX and agreement terms from which the statement is rendered and to which the statement's identifier points. Rendering from the snapshot is what makes §1.4's third claim ("reproduce it years later") possible; re-running the engine from current data produces a *different, correct-today* statement, which is exactly what a dispute does not want. The discipline of a reproducible artefact is [Audit as Code](../technology/audit_as_code_guide.md).

### 11.4 The Reporting Contract — What an Architect Must Specify

This is the deliverable of the whole guide: a single artefact, owned jointly by product, compliance and technology, that fixes the decisions so that they cannot be made accidentally by a developer's default. Each row is a field, why it exists, and the default that will otherwise be applied by whoever writes the code.

| Field | Must state | Bad default if omitted |
| --- | --- | --- |
| **As-of timestamp and time zone** | the exact moment data was frozen, and the zone | "date only" → the flow-timing ambiguity of §6.2 |
| **Valuation-date policy** | month end, last business day, or next business day; and the label | whichever the batch happened to pick (§4.6) |
| **Pricing source hierarchy** | the ordered list per asset class, with a stale threshold and a carry-forward rule | "last price found" → the stale mark of §12.3 |
| **FX source, fixing time, quote direction, cross-rate convention** | name the rate and the moment (§4.4) | vendor default at midnight UTC; two entities using two sources |
| **Cash-flow classification** | the external/internal table of §6.1, by transaction type code | dividends treated as flows; fees treated as flows |
| **Cash-flow timing** | start or end of day, and the large-cash-flow threshold | end-of-day everywhere → the 50 bp of §6.5 |
| **Return method and sub-period policy** | TWR / MWR / both, periodicity, linking, annualisation prohibited under a year | whatever the vendor's screen shows first |
| **Gross or net** | and whether the fee is booked as expense or withdrawal (§5.5) | a "net" return that is gross |
| **Fee parameters** | basis, tier reading, day count, accrual timing, billing date, tax treatment, high watermark/hurdle if any | marginal tiers on a flat-rate agreement; ACT/360 |
| **Cost-basis method and jurisdiction** | FIFO / average / specific identification, per entity, and what happens when basis is unavailable | FIFO silently, or basis defaulted to transfer-date market value (§6.4) |
| **Benchmark identifier** | provider, series, currency, net/gross, rebalancing rule, version, and the licence | a screen-scraped index with no version |
| **Consolidation scope and ownership basis** | entities in and out; legal owner vs beneficial owner (§8.3) | "all accounts with the same surname" |
| **Rounding and precision** | per line, per subtotal, in which currency, and when | per-line rounding that sums to a total the client can disprove |
| **Disclosure set and version** | the wording pack in force, versioned and dated, per entity | the wording from before the last regulatory change |
| **Restatement and error-correction policy** | when a re-issued statement is produced, and what it says about itself | silent correction of a prior statement |
| **Retention and reproduction** | the snapshot's retention period and how a statement is reproduced from it | "re-run the report" — which is not a reproduction (§11.3) |
| **Statement identifier** | a unique, immutable ID printed on the statement and stored with the snapshot | none; no way to prove which version the client received |

An architect who gets the last four fields right has built a reporting system that survives a dispute. One who gets only the first twelve right has built a good statement that will one day be argued about with no evidence.

---

## 12. Failure Modes

Five failures, each with the arithmetic that turns it from a defect into a complaint. All illustrations are illustrative; the mechanisms are the ones described in §4–§7.

### 12.1 The Corporate Action Posted Late

A holding of **1,000 shares at a cost basis of 100** per share undergoes a **2-for-1 split**: it becomes 2,000 shares at 50. The split is announced and the price adjusts on the ex-date, but the corporate-action batch posts it three days later. In between, the client sells 500 shares at 52.

- **If the engine sells from the pre-split record**: 500 shares at basis 100 → realised gain `500 × (52 − 100) = −24,000`.
- **Correctly posted**: 500 shares at basis 50 → realised gain `500 × (52 − 50) = +1,000`.

A **25,000** swing in the realised-gain line, in the wrong direction, on a trade the client may well have made *because* the price had halved. The total market value of the position is unaffected, which is why this error survives internal value checks and fails at the tax report (§7.4) months later. It is a corporate-actions sequencing problem, not a pricing problem, and the fix is a control: no statement is rendered while an announced event with an ex-date on or before the valuation date is unposted.

### 12.2 Fee Accrued on Trade Date, Billed on Settlement Date

A trade executed on the last business day of the period is booked on trade-date accounting ✅ (the GIPS convention, provision 2.A.9) and settles T+1 — which under the US standard settlement cycle moved from T+2 to T+1, with a compliance date of **28 May 2024** ✅ (SEC press release 2023-29, 15 February 2023). At a month-end that falls before a weekend, "T+1" can be the next calendar month.

The result: the **balance used to accrue the fee** includes the trade (trade-date positions), the **cash used to settle the trade** arrives in the next period, and the **billing date** is the next period's. Two statements then each show part of one fee, and the client sees the same fee described twice or not at all. The amount at stake is small — a one-day mis-timing on a USD 1,500,000 book at 0.75% per annum is `1,500,000 × 0.0075 / 365 ≈ USD 31` — but the *complaint* is large, because the client's evidence is two documents that appear to disagree, and the RM cannot explain a trade-date/settlement-date split without training they were never given.

The design fix is to make the accrual basis and the billing basis the same basis, in writing, and to state it on the fee line: "accrued daily on trade-date positions, billed on the last business day of the quarter, settled on the next business day".

### 12.3 The Stale Price at Month-End

A bond that has not traded for six days is carried at its last price. The price is wrong by 1%, the position is 20% of the book, and the portfolio return for the month is wrong by **20 basis points** — `1% × 20%`. Twenty basis points is, on a 0.75% per annum fee, more than one month's fee; and in a month when the client also received a fee line, the two errors will be read together as a fee complaint. The mitigation is procedural, not analytical: a price *date* on the line, a staleness threshold per asset class, and an exceptions report listing every stale price at the valuation date, reviewed before the statement is released rather than after the complaint.

### 12.4 The Cash Flow on the Wrong Side of the Valuation Point

The arithmetic of §6.5, restated: a USD 500,000 subscription is credited to a USD 1,000,000 portfolio at the moment the valuation is taken, so the closing value of 1,515,000 is compared with a 1,000,000 opening value and the flow is deducted afterwards. Reported day return: `(1,515,000 − 1,000,000 − 500,000) / 1,000,000 = **+1.50%**`. True: the portfolio earned 1% on 1,500,000, i.e. **+1.00%**. **Fifty basis points** from the position of one flag relative to one valuation point. In a quarter with four flows, mis-timing goes both ways and the net error looks random — which is worse than a bias, because it can be argued as noise.

### 12.5 The FX Rate from a Different Fixing

The statement is translated at a reference rate published at a different moment from the fixing used by the benchmark the client is measured against, or the two booking centres translate at their own local fixes. A 0.4% difference on the §14 book (USD 1,494,334) is **SGD 5,977** on the closing value, and the same order of magnitude on the return. In a year with six rate changes at that size, the statement's closing values differ from the client's other custodian's by a number that is large enough to be a problem and small enough to be blamed on the market.

### 12.6 The Complaint-to-Root-Cause Table

| The complaint, in the client's words | The usual root cause | Which decision it is | Where this guide treats it |
| --- | --- | --- | --- |
| "My dividend is missing from the return" | cash-basis income recognition; ex-date vs pay-date | cash-flow convention | §6.3 |
| "You charged me twice" | trade-date accrual, settlement-date billing, or a fee booked as a flow in one report and an expense in another | fee treatment | §5.5, §12.2 |
| "The fund sheet says 3.1%, you say 1.6%" | currency, fee basis, cash drag, period — four differences at once | all five | §14.4 |
| "The benchmark is not what I agreed" | custom benchmark disclosed without components or weights; index currency | benchmark | §9.3 |
| "You changed my gain from last month" | late corporate action, or basis defaulted to transfer-date value | cost basis | §7.4, §12.1 |
| "It was worth more yesterday" | last-business-day policy vs calendar month end, plus the FX fixing | valuation date | §4.6, §4.4 |
| "The tax report says something else" | tax basis vs accounting basis; tax year vs statement period | cost basis, period | §7.4 |

The service-side handling of the complaint that survives a correct answer is [Post-Sales Customer-Facing Experience](../management/post_sales_customer_facing_experience_guide.md).

---

## 13. The Case Against the Thesis

The thesis of this guide — the statement is a set of decisions, and the discipline is the specification — has to survive the strongest version of the opposition, which is that it is a report layer's self-importance. Here is that case at full strength.

### 13.1 The Client Only Reads the Balance

The strongest objection, and largely true. Most clients read one number: the total. A minority read the return; a smaller minority read the fee; and a vanishing fraction read the methodology note. On that reading, five decisions and a seventeen-field reporting contract are an expensive way to be precise about a number the customer does not consult.

The rebuttal is weaker than the thesis's friends usually claim: the *frequency* of reading is not the risk, the *dependence upon* the number is. The client who reads the balance once a year reads it when they are making a decision — a withdrawal, a mortgage, an estate plan, a divorce — and at that moment the number is not displayed, it is relied upon. The number of readers does not set the standard of care; the consequence of the reading does. And there is a second-order effect the objection ignores: the client's *adviser* reads the return, and the adviser's pitch to the *next* client quotes it. The number that nobody reads is the one that gets repeated.

### 13.2 The Regulation Already Fixes the Disclosure

Second-strongest, and it has real force. On the verified MiFID II material (§10.1–§10.2), the disclosures of costs and charges are prescribed: annual, personalised, in cash and in percentage, with an illustration of cumulative effect, prominent and not mixed with marketing, plus a 10% depreciation notification. A firm that complies with those has said what the regulator requires it to say, and this guide's seventeen-field contract is then a golden-hammer.

The rebuttal is precise: **the regulation prescribes what the client is told about costs; it does not prescribe which return the statement prints.** Nothing in the verified MiFID II material says "the return must be time-weighted", or "the fee must be shown net of tax on its own line", or "the valuation date must be the last business day". Those remain the firm's decisions, and they remain undocumented. Compliance answers the question "did we disclose?", not "can we reproduce this number in three years?" — a question nobody's rulebook asks because no rulebook can.

### 13.3 Time-Weighted Is the Only Defensible Number

The third objection is made by every performance team: TWR is the professional standard, MWR is what you report when the client insists, and the money-weighted noise is the client's own fault for the timing of their contributions.

This one has the strongest supporting evidence and the least force. GIPS permits only TWR for composites *except* in defined cases ✅ (1.A.35), and requires that when MWR is used it be calculated with daily external cash flows and annualised since inception ✅ (2.A.29) — the standards take MWR seriously enough to specify it. But more importantly, the claim confuses two audiences. TWR is defensible as a statement about a *manager*; the client's question is about *their money*. The §14 example makes the point quantitatively: the client's money-weighted result is **+0.70%** for the quarter while the account's time-weighted return is **+1.58%** (illustrative arithmetic) — and the +0.70% is not noise, it is the cost of having subscribed at the top. A bank that reports only 1.58% and calls the difference "client behaviour" has answered a question the client did not ask. It is defensible to report one; it is not defensible to report one and describe it as "your return".

### 13.4 This Is a Reporting Problem, Not an Architecture One

The fourth objection is the technologist's, and it is the one most easily refuted by the regulators themselves: a statement is a document, and a document can be templated. No new data model required.

The verified counter-example is the ESMA answer on the 10% depreciation rule ✅ (ESMA35-43-349, §8 Answer 1): the obligation requires the firm to "value the overall portfolio at the beginning of the reporting period and evaluate the overall portfolio at least once each day", and the accepted implementation is a **fixed daily valuation point**, with a same-day notification window. That is not a template. That is an architectural commitment to a daily valuation, a fixed as-of moment, a threshold engine and a notification path. And the §11.3 argument is decisive: a statement that cannot be reproduced from a sealed snapshot is a rendering, not a record — and that property is a data-architecture property, achieved by versioning positions, prices, FX and terms at the moment of the freeze.

What is true in the objection: most *changes* to a statement are reporting changes (a footnote, a column, a currency). What is false is that the *properties the thesis defends* — reproducibility, referent documentation, a named as-of — are among them.

### 13.5 The Real Error Is the Data, Not the Convention

The fifth objection concedes the architecture and attacks the priority: statements go wrong because a price is stale or a corporate action is late (§12.1, §12.3), not because of a day-count convention; the thesis is intellectualising a data-quality problem.

This is the most serious objection in the set, and the guide should not pretend otherwise. The magnitudes bear it out: §12.1's late split is a 25,000 swing on a small position; §12.3's stale price is 20 bp a month, every month; §12.5's FX mismatch is 0.4% on the whole book. The classic convention errors in this guide are smaller: 17 bp for gross-vs-net, 1.39% of the *fee* for day count. On a pure error-size ranking, **the data wins.**

What survives is not a claim about error size but a claim about *class*: a convention error is a disagreeable answer to a legitimate question, discoverable only by reading the contract, and its remedy is documentation; a data error is an answer that is wrong in a way no documentation cures, and its remedy is the control totals of §11.2. They are not substitutes — and the honest position is that the convention discipline is cheap (it is a field in a contract, a version on a template) and the data discipline is expensive (it is a control, a snapshot, an exceptions queue, a staffed month-end). A bank that has only the first has bought clarity; a bank that has only the second has bought accuracy; a bank that has neither has what most of the market has.

### 13.6 What Survives

A thesis loses when it declares a winner. This one will not. What the evidence supports:

- **The five decisions exist and are consequential.** Verified: the fee basis moves the bill by 13–17% on the §14 book; gross-vs-net moves the printed return by 17 bp; the annualisation prohibition is explicit in GIPS 2.A.12; the valuation-date option is explicit in 2.A.23(b); the FX source and moment are different between the ECB's and the FSB's descriptions (§4.4).
- **A disagreement is reconcilable, and the reconciliation is the product** (§14.4 does it to the basis point).
- **Reproducibility is an obligation, and it is architectural** (§11.3, §11.4).
- **No return is "the" return.** Every one of the four artefacts in §1.2 is right for its own question, and any guide that named a correct option would have done to the client what the industry already does to them.

---
## 14. A Cymbal Bank Worked Example

**Everything in this section is illustrative.** The client, the fund, the NAV path, the FX rates, the fee schedule and the dates are constructed for this guide; the arithmetic is exact and internally consistent, computed and re-checked this pass. Nothing here is a market datum, a published fund return or a real client's statement.

### 14.1 The Scenario

A Cymbal Bank Singapore discretionary client, reporting currency **SGD**, holds one USD-denominated fund and a cash balance. The quarter is **1 July – 30 September 2026** (92 days inclusive; 1 July and 30 September 2026 are both Wednesdays). The mid-quarter subscription is dated **Friday 14 August 2026** — the fourteenth was chosen because **15 August 2026 falls on a Saturday**, which is exactly the case §4.1 warns about.

| Item | Value |
| --- | --- |
| Fund units held at 1 July 2026 | 10,000.0000 |
| Cash held at 1 July 2026 | USD 100,000 |
| Fund NAV per unit: 1 Jul / 14 Aug / 30 Sep 2026 | USD 100.00 / 105.00 / 103.10 |
| SGD per USD: 1 Jul / 14 Aug / 30 Sep 2026 | 1.3500 / 1.3420 / 1.3365 |
| Subscription, 14 August 2026 | SGD 500,000, converted at 1.3420 → USD 372,578.24 → 3,548.3642 units at 105.00 |
| Total units after subscription | 13,548.3642 |
| Fee schedule | 0.75% per annum, average daily balance, ACT/365, accrued daily, billed in arrears on the last business day of the quarter, booked as a portfolio expense |
| Reporting convention | TWR, monthly revaluation plus revaluation on the flow date, flow at end of day, net of the Cymbal Bank fee |

### 14.2 The Three Numbers

| Document | Number for the quarter | Basis |
| --- | --- | --- |
| **Fund fact sheet** | **+3.10%** | USD, NAV-to-NAV, net of the fund's own expenses, time-weighted on the fund's own NAV path, no client cash, no relationship fee |
| **Adviser's pitch deck** | **+13.68%** | the manager's gross-of-expense series for the same quarter (+3.42%), annualised by multiplying by four |
| **Client statement** | **+1.58%** | SGD, time-weighted, net of the Cymbal Bank fee, including the effect of uninvested cash and of the mid-quarter flow |

The pitch deck's number is the one to look at first, because it breaks a verified rule: "returns for periods of less than one year must not be annualized" ✅ (GIPS Standards for Firms 2020, provision 2.A.12). Multiply a quarter by four and a good quarter becomes a 13.7% year. Everything else in this example is a difference of convention; that one is a difference of compliance.

### 14.3 The Engine — Valuations and Sub-Periods

**Step 1 — the fund's own return (the fact sheet).** No client flows affect NAV per unit, so the fund's quarter is two sub-periods linked:

`(105.00 / 100.00) × (103.10 / 105.00) − 1 = 1.050000 × 0.981905 − 1 = **+3.1000%**`

**Step 2 — the client's account in USD, gross of the bank fee.** The account is not the fund: it holds USD 100,000 of idle cash, so it does not earn the fund's return on the whole book.

| Date | Units | NAV | Fund value (USD) | Cash (USD) | Account value (USD) |
| --- | --- | --- | --- | --- | --- |
| 1 Jul 2026 | 10,000.0000 | 100.00 | 1,000,000.00 | 100,000.00 | **1,100,000.00** |
| 14 Aug 2026 — pre-flow | 10,000.0000 | 105.00 | 1,050,000.00 | 100,000.00 | **1,150,000.00** |
| 14 Aug 2026 — post-flow | 13,548.3642 | 105.00 | 1,422,578.24 | 100,000.00 | **1,522,578.24** |
| 30 Sep 2026 — pre-fee | 13,548.3642 | 103.10 | 1,396,836.35 | 100,000.00 | **1,496,836.35** |

Sub-period returns, with the flow placed at end of day on 14 August:

- `r₁ = 1,150,000.00 / 1,100,000.00 − 1 = **+4.5455%**`
- `r₂ = 1,496,836.35 / 1,522,578.24 − 1 = **−1.6907%**`
- linked: `1.045455 × 0.983093 − 1 = **+2.7779%**`

The **32.21 basis points** between the fund's +3.10% and the account's +2.7779% is the cash drag and nothing else: a 100,000 cash balance earning nothing while the 1.1m–1.5m book earns roughly 3%.

**Step 3 — the fee.** Average daily balance from the two sub-period average balances (44 days and 47 days):

- sub-period 1 average: `(1,100,000.00 + 1,150,000.00) / 2 = 1,125,000.00`
- sub-period 2 average: `(1,522,578.24 + 1,496,836.35) / 2 = 1,509,707.30`
- `ADB = (44 × 1,125,000.00 + 47 × 1,509,707.30) / 91 = **USD 1,323,694.98**`
- `fee = 1,323,694.98 × 0.0075 × 92 / 365 = **USD 2,502.33**` (SGD 3,344.36 at 1.3365)

Charged as an expense: closing value `1,496,836.35 − 2,502.33 = **1,494,334.02**`, so `r₂(net) = 1,494,334.02 / 1,522,578.24 − 1 = **−1.8550%**` and the linked net USD return is `1.045455 × 0.981450 − 1 = **+2.6061%**`.

**Step 4 — translation to SGD.** Because translation is multiplicative, the SGD return is the USD return times the FX factor: `1.3365 / 1.3500 = 0.990000`, i.e. the Singapore dollar strengthened about 1% over the quarter.

- net, SGD: `1.026061 × 0.990000 − 1 = **+1.5800%**` ← **the statement's number**
- gross of the bank fee, SGD: `1.027779 × 0.990000 − 1 = **+1.7501%**`

### 14.4 The Reconciliation to the Basis Point

From the top of the pitch deck to the number the client will quote, every step named:

| # | Step | Basis after the step | Effect |
| --- | --- | --- | --- |
| 0 | Pitch deck as printed | **+13.68%** (annualised, USD, gross of fund expenses) | — |
| 1 | Remove the annualisation (`÷ 4`; prohibited by GIPS 2.A.12) | +3.4200% | −10.26 pp |
| 2 | Remove the fund's own expenses (illustrative 32 bp for the quarter, ≈1.28% p.a.) | +3.1000% | −32.00 bp |
| 3 | Add the cash drag (USD 100,000 idle in a USD 1.1–1.5m book) | +2.7779% | −32.21 bp |
| 4 | Deduct the Cymbal Bank fee (booked as an expense) | +2.6061% | −17.18 bp |
| 5 | Translate USD → SGD at 1.3365 against 1.3500 | **+1.5800%** | −102.61 bp |
| 6 | Restate as the client's money-weighted quarter (§14.6) | +0.6975% | −88.25 bp |

**The reconciliation closes exactly**: `3.1000 − 0.3221 − 0.1718 − 1.0261 = 1.5800%`. From the fact sheet to the statement is **152.00 bp**, and every basis point of it is traceable to one of the five decisions — or to account composition, the last row below, which is not one of the five and is named as such:

| Decision (§1.4) | Where it bit | Size |
| --- | --- | --- |
| Fee treatment | the 0.75% management fee, and the 1.28% fund expense before it | 17.18 bp + 32.00 bp |
| Cash-flow convention | the 14 August subscription's date and its end-of-day placement | 0 bp in the TWR (it removes the flow's effect by construction) and 88.25 bp in the MWR |
| Currency | USD → SGD at a 1% move | 102.61 bp |
| Value date / period | not a driver here — the quarter and the revaluation dates agree | 0 bp |
| Benchmark | not shown in this example (§14.7) | — |
| *Account composition* (not one of the five, and worth naming) | the idle cash balance | 32.21 bp |

That last row is the example's own confession: not every gap is one of the five decisions, and a guide that insisted otherwise would be lying by taxonomy. The cash balance is a *client* choice, not a reporting choice — but a statement that does not show it (or does not show the return net of it) belongs to a different conversation.

### 14.5 The Fee as an Expense against the Fee as a Flow

Same facts, one booking difference: if the fee is booked as a **client withdrawal** (units redeemed to pay the bank) rather than a portfolio expense, the TWR machinery treats it as an external flow and ignores it — "negates the effects of external cash flows" ✅ (GIPS Glossary). The statement's TWR becomes the **gross** figure, **+1.7501%**, and the fee is visible only in the fee line and in the MWR.

Two honest statements, **17.01 basis points apart** (`1.7501 − 1.5800`; 17.18 bp on the USD return before translation, × 0.990 of FX), differing in one system flag. A bank that tells a client "your return was 1.75%" while also telling them "you paid 0.75% a year in fees" has told them two true things that compose into a false impression.

### 14.6 The Number the Client Quotes Back

The client's own arithmetic: "I put in SGD 1,485,000 at the start, added SGD 500,000 in August, and I have SGD 1,997,177.42. That is SGD 12,177.42 on my money."

- **Modified Dietz, quarterly**: `12,177.42 / (1,485,000 + 500,000 × (92 − 44)/92) = 12,177.42 / 1,745,869.57 = **+0.6975%**`. The flow is weighted by 48 of the 92 days, because it arrived on day 44.
- **Annualised IRR (XIRR)**: **+2.7967% per annum** on the same cash flows and dates.

The gap between the statement's **+1.5800%** and the client's **+0.6975%** is **88.25 basis points**, and it is entirely explained by the timing of their own subscription: SGD 500,000 arrived on the day the fund was at 105.00 and immediately fell to 103.10 over the following 47 days. The client bought at a local high and paid for it. The time-weighted return cannot see that; the money-weighted return is made of it. Both are printed in this example so that the RM has the sentence ready: "the account returned 1.58% in SGD after our fee; your own result was 0.70% because half a million arrived in the middle of August, just before the fund gave back some ground."

Note also the number that is *not* comparable: the annualised 2.7967% IRR looks larger than the quarterly 1.58% TWR, and a client comparing them will conclude they did better than the statement says. Comparing a quarterly return with an annualised one is the period error of §3.3, committed in the client's favour — and it happens in every quarterly review meeting.

### 14.7 What the Example Does Not Show

- **A benchmark.** A statement would normally carry an against-benchmark line; this example omits one so that the reconciliation has five variables rather than six. In the reconciliation table of §14.4, the benchmark would be the sixth column, and borrowing its currency and period conventions would introduce its own gaps (§9.3).
- **A performance fee, tax on the fee, or a bundled fee.** Each would add a row (§5.3–§5.4).
- **A corporate action.** A split or a dividend inside the quarter would put §12.1 or §6.3 into the walk.
- **Rounding as a printed statement would do it.** Every figure here is carried at full precision and rounded for display; a real statement rounds per line, and §11.4's rounding field exists because per-line rounding can make a client's own recomputation fail by a cent.

---
## 15. The Claims Audit

### 15.1 Verified

All items below were read at the source named, on **26 December 2026**.

| # | Claim | Source | Status |
| --- | --- | --- | --- |
| 1 | 2020 edition of the GIPS standards is effective **1 January 2020**; GIPS Reports including performance for periods ending on or after 31 December 2020 must be prepared per it | *GIPS Standards for Firms 2020* (CFA Institute, © 2019), Effective Date, p. xv, PDF at gipsstandards.org | ✅ |
| 2 | Compliance "must be applied on a firm-wide basis ... and cannot be met on a composite, pooled fund, or portfolio basis" | same, provision 1.A.1 | ✅ |
| 3 | A firm must not describe a client's performance as "calculated in accordance with the GIPS standards", except where a GIPS-compliant firm reports a segregated account to current clients | same, provision 1.A.10 (and 1.A.9) | ✅ |
| 4 | Firms must make every reasonable effort to provide a GIPS Composite Report to prospective clients, and must not choose to whom | same, provision 1.A.11 | ✅ |
| 5 | MWR may be presented for a composite only where the firm controls external cash flows and the portfolios are closed-end, fixed life, fixed commitment, or hold illiquid investments as a significant part of the strategy | same, provisions 1.A.35–1.A.36 | ✅ |
| 6 | Assets are not grossed up as if leverage did not exist; returns calculated net of discretionary leverage; no double counting of assets | same, provisions 2.A.2(b), 2.A.3, 2.A.15 | ✅ |
| 7 | Total returns; **trade-date accounting**; **accrual accounting** with a cash-basis exception for interest on cash and cash equivalents; accrued income included in beginning and ending values; cash returns included | same, provisions 2.A.8–2.A.11 | ✅ |
| 8 | **Returns for periods of less than one year must not be annualised** | same, provision 2.A.12 | ✅ |
| 9 | Returns after deduction of transaction costs; bundled-fee treatment for gross and net when costs cannot be segregated | same, provisions 2.A.13–2.A.14 | ✅ |
| 10 | Portfolios valued per the definition of **fair value** (quoted price for an identical investment in an active market on the measurement date, if available) | same, provision 2.A.19 and Glossary | ✅ |
| 11 | Valuation at **least monthly**, as of the **calendar month end or the last business day of the month**, and **on the date of all large cash flows**; sub-period returns at large cash flows; daily-weighted external cash flows where daily returns are not calculated; geometric linking; flow treatment per composite-specific policy and consistent per portfolio | same, provisions 2.A.23–2.A.24 | ✅ |
| 12 | MWR: value at least annually and at period end; **annualised since-inception**; **daily external cash flows** (required from 1 January 2020) | same, provisions 2.A.28–2.A.29 and footnote 17 | ✅ |
| 13 | Model fees must produce net returns equal to or lower than actual fees; performance-based fee clawback reflected in the period repaid | same, provisions 2.A.30–2.A.31, 2.A.34 | ✅ |
| 14 | Gross-of-fees returns reflect transaction costs; net-of-fees reflect transaction costs and management fees | same, provisions 2.A.37–2.A.38 | ✅ |
| 15 | Wrap-fee prospective client returns "must be calculated net of the entire wrap fee", for all wrap-fee portfolios in the composite and any non-wrap-fee portfolios in it | same, provision 2.A.48 | ✅ |
| 16 | All actual, fee-paying, discretionary segregated accounts must be in at least one composite; composites defined by mandate, objective or strategy; performance-fee description (hurdle, crystallisation, high watermark) must be disclosed | same, provisions 3.A.2, 3.A.5, 4.C.12 / 5.C.11 | ✅ |
| 17 | Glossary definitions of **fair value**, **time-weighted return**, **money-weighted return**, **large cash flow**, **high watermark**, **hurdle rate**, **clawback**, **illiquid investments**, **total return**, **income return**, **investment management fee**, **net-of-fees** — quoted in §3, §4, §5, §6, §7 | same, Glossary | ✅ |
| 18 | **"Modified Dietz" does not appear anywhere in the 2020 GIPS Standards for Firms** (full-text search of the PDF: zero occurrences); the survivor is the "daily-weighted external cash flows" requirement of 2.A.24(d) | same (negative finding from a full-text search) | ✅ |
| 19 | The GIPS standards index lists four standards — **Firms, Asset Owners, Verifiers, Fiduciary Management Providers**; there is **no separate private-wealth standard**; the Firms page describes provisions for "private wealth accounts"; a **Guidance Statement on Wrap Fee Portfolios** is published | gipsstandards.org/standards/ and gipsstandards.org/gips-standards-for-firms/ | ✅ |
| 20 | Guidance Statement on **Benchmarks for Firms**: effective **1 April 2021**, revised **July 2023**; custom benchmarks must disclose "components, weights, and rebalancing process", the calculation methodology, and be labelled custom; blended example "60% XYZ World, 40% XYZ Aggregate Fixed Income, rebalanced on a monthly basis"; portfolio-weighted custom benchmarks have "limitations with respect to its comprehension by a prospective client"; where no appropriate benchmark exists the firm "must disclose why no benchmark is presented"; custom **net** benchmarks exist and may use AMC, TER or the bundled fee | gipsstandards.org, gs_benchmarks_firms.pdf | ✅ |
| 21 | MiFID II **Art 25(6)** requires "adequate reports on the investment service provided ... periodic communications to clients" | ESMA35-43-349 (15 December 2023), §8 Answer 1 | ✅ |
| 22 | **Art 62(1)** of Delegated Reg (EU) 2017/565: report when the overall value of the portfolio "as evaluated at the beginning of each reporting period, depreciates by 10% and thereafter at multiples of 10"; ESMA accepts a fixed daily valuation point (e.g. 06:00 after overnight reconciliation) and notification by end of that business day; withdrawals and additions do not themselves trigger the test; reporting period "usually every three months" | ESMA35-43-349, §8 Answers 1, 2, 4 | ✅ |
| 23 | **Art 62(2)**: leveraged financial instruments and contingent liability transactions, instrument-by-instrument, initial value (original cost) down 10% and multiples of 10, "no later than the end of the day in which the threshold is exceeded" | ESMA35-43-349, §8 Answer 3 | ✅ |
| 24 | **Art 50(9)**: ongoing relationship → ex-post information on total costs and charges "based on costs incurred" and "on a personalised basis"; annual obligation; totals "expressed both as a cash amount and as a percentage" per **Art 50(2)**; more frequent reporting permitted but must minimise differences and use realised figures | ESMA35-43-349, §9 Answers 1, 4, 5 | ✅ |
| 25 | **Art 50(10)** / Art 24(4): illustration of the cumulative effect of costs on the return, format not prescribed, must show the effect on return, any anticipated spikes, and a description | ESMA35-43-349, §9 Answers 2, 3 | ✅ |
| 26 | Annex II cost categories: one-off, ongoing (including transaction costs), incidental (e.g. performance fees); Annex II includes stamp duty and transaction taxes; service-based taxes (incl. VAT where applicable) must always be included, taxes on income/capital gains at the firm's discretion | ESMA35-43-349, §9 Answers 6, 26 | ✅ |
| 27 | First annual ex-post report within 12 months of the start of the ongoing relationship, "as soon as possible after" that anniversary | ESMA35-43-349, §9 Answer 21 | ✅ |
| 28 | Ex-post costs may be delivered with the **Art 60** periodic statement but that statement must be expanded to meet Art 50(9)–(10), and the annual aggregate is still required | ESMA35-43-349, §9 Answer 32 | ✅ |
| 29 | Ex-post costs to be standalone or prominent, and "not be mixed with other information or marketing communications" (Art 24(3) fair, clear and not misleading) | ESMA35-43-349, §9 Answer 33 | ✅ |
| 30 | The consolidated ESMA Q&A document states it "is not updated after 31 December 2023", directing readers to the ESMA Q&A IT tool for later Q&As | ESMA35-43-349, cover page | ✅ |
| 31 | **MAS Notice FAA-N16 "Recommendations on Investment Products"**: last revised **14 December 2026**; issued under **FAA (Cap. 110) s. 58**; scope KYC, customer knowledge assessment, needs analysis, documentation and record keeping | mas.gov.sg/regulation/notices/notice-faa-n16 | ✅ |
| 32 | **MAS Notice SFA 04-N12 "Sale of Investment Products"**: last revised **4 January 2019**; issued under **SFA (Cap. 289) ss. 101 and 293**; CAR and CKA requirements; applies to CMS licensees, banks, merchant banks, finance companies and CIS managers | mas.gov.sg/regulation/notices/notice-sfa-04-n12 | ✅ |
| 33 | MAS "Regulations and Guidance" guidelines index exists and reports **126 guidelines** across its filters | mas.gov.sg/regulation/guidelines | ✅ |
| 34 | ECB euro reference rates: "usually updated at **around 16:00 CET** every working day, except on TARGET closing days", based on concertation "around **14:10 CET**", published "for information purposes only", transaction use "strongly discouraged" | ecb.europa.eu, euro foreign exchange reference rates | ✅ |
| 35 | **WMR 4pm London fix** "by far the dominant benchmark", used as an input to multi-currency equity, bond and credit indices; ECB reference rates second and used by corporates; WMR derived from trades and transactable quotes on EBS and Thomson Reuters Matching; most mandates benchmarked to indices "that use the WMR 4pm London fixing for FX valuation and transaction purposes"; the fix's volume spikes "largest at month ends and quarter ends"; ECB rates placed at "2.15pm CET" in that report | FSB, *Foreign Exchange Benchmarks — Final Report*, 30 September 2014 | ✅ |
| 36 | Standard US settlement cycle shortened from T+2 to T+1, adopted 15 February 2023 (Release 34-96930), **compliance date 28 May 2024** | SEC press release 2023-29 | ✅ |
| 37 | Cost-basis methods for fund shares: specific share identification (requires notification to the broker and written confirmation), FIFO where lots cannot be identified, average basis for mutual-fund and DRIP shares; double-category method no longer usable | IRS Publication 550 (2025) | ✅ |
| 38 | Calendar: 31 January 2026 a Saturday; 28 February 2026 a Saturday; 31 May 2026 a Sunday; 15 August 2026 a Saturday; 1 July, 30 September 2026 both Wednesdays | calendar arithmetic, checked this pass | ✅ |

### 15.2 Flagged

| # | Claim | Why flagged |
| --- | --- | --- |
| F1 | Average-daily-balance is the norm for private-client management fees | No standard or regulator prescribes the basis; the four bases in §5.1 are contract terms. The market practice is commonly reported, but I verified no source this pass |
| F2 | The statement period is quarterly | ESMA describes the reporting period as "usually every three months" ✅ — a description of practice, not a prescription; §10.2 |
| F3 | LIFO is a standard cost-basis method | Not named as a method in IRS Publication 550 (2025) for fund shares; described here as specific identification exercised in reverse |
| F4 | Singapore imposes no capital gains tax, making cost basis contractual rather than statutory | Widely reported; IRAS pages I tried returned 404 to my extractor on 26 December 2026 (see §16). §7.2 does not rest on it |
| F5 | Asset managers and custodians use the WM/Reuters 4pm fix for valuation as well as execution | Verified for 2014 by the FSB ✅; the current administrator, methodology and user base were **not** re-verified (the LSEG page returned 404 — §16) |
| F6 | Listed securities trade on T+1 in most private-client booking centres | Verified for US broker-dealer transactions (SEC, above) ✅; other markets' cycles were not verified this pass |
| F7 | A statement is "usually" quarterly and valued monthly | The valuation requirement is verified for GIPS-reporting firms (2.A.23) ✅; the statement frequency is contract and practice (F2) |
| F8 | The five decisions are the only source of disagreement between statements | The §14 example itself shows a sixth (idle cash, a client choice); §14.4's last row is the flag |

### 15.3 Rejected

| # | Claim | Why rejected |
| --- | --- | --- |
| R1 | "The 2020 GIPS standards contain a GIPS private-wealth reporting standard, and it governs the client statement" | The standards index lists four documents and no private-wealth edition; the Firms document covers private wealth accounts ✅; and compliance "cannot be met on a ... portfolio basis" (1.A.1) ✅ |
| R2 | "GIPS tells you what must be on a private client's statement" | GIPS is about composites reported to prospective clients; the one provision touching a client's own report is 1.A.10, a permission about wording ✅ |
| R3 | "The MiFID II 10% drop rule is in Article 25(5)" | The brief for this guide cited Art 25(5); ESMA attributes the periodic-reporting obligation to **Art 25(6)** ✅ and locates the 10% test in **Art 62(1)** of the Delegated Regulation ✅. I could not read the Directive text itself (EUR-Lex, §16), so I adopt ESMA's attribution and record the discrepancy rather than arbitrating it |
| R4 | "MiFID II requires quarterly ex-post costs and charges disclosure" | The legal obligation is **annual**; more frequent reporting is permitted "without prejudice to any other explicit reporting requirements" ✅ (ESMA §9 Answers 4–5) |
| R5 | "Gross of fees means gross of everything" | Gross-of-fees returns must still reflect the deduction of **transaction costs** ✅ (2.A.37, 2.A.13) |
| R6 | "The statement's return is the client's return" | §14 makes the gap 88.25 bp on one quarter, from the client's own flow timing; both numbers are correct and they are not the same number |
| R7 | "There is a correct return" | Rejected as a claim, and the guide declines to name one (§13.6) |

### 15.4 What Could Not Be Verified — Summary

Detail and the specific attempts are in §16. In short: the EUR-Lex text of Directive 2014/65/EU and Delegated Regulation (EU) 2017/565 (used ESMA's dated Q&A instead); any MAS instrument prescribing private-client statement content; the existence of an MAS document titled "Guidelines on Disclosure and Advisory Process"; the IRAS pages on capital gains; and the current WM/Reuters fix documentation on lseg.com (used the FSB's 2014 report).

---

## 16. What Could Not Be Verified

**N1 — The EUR-Lex text of Directive 2014/65/EU and of Delegated Regulation (EU) 2017/565.** Attempted at `eur-lex.europa.eu` in several forms (HTML, PDF, ELI URI, consolidated version) on 26 December 2026. The legal-content endpoints returned HTTP 202 with an **empty body** to my extractor, and plain `curl` from the same host returned zero bytes; the only pages that rendered were the day's Official Journal index. **Consequence:** the article wording in §10 comes from ESMA's consolidated Q&A (ESMA35-43-349, 15 December 2023), which quotes and applies Art 25(6), 50(2), 50(9), 50(10), 60, 62(1) and 62(2) and Annex II. That is a secondary source of the first rank, but it is not the Official Journal, and it is frozen at 31 December 2023 by its own cover note. The article-number discrepancy recorded in R3 could not be resolved against the Directive itself.

**N2 — The MAS "Guidelines on Disclosure and Advisory Process".** The brief for this guide referred to such a document. I could not confirm that a MAS document with that title exists: `mas.gov.sg/regulation/guidelines/guidelines-on-disclosure-and-advisory-process` returned 404, the guidelines index page at `mas.gov.sg/regulation/guidelines` renders its filters and a single listing item but not the full 126-item list, and MAS's site search is JavaScript-driven and returned no results to my extractor. I have not asserted its existence, its number or its content, and nothing in §10.4 depends on it.

**N3 — Any MAS instrument prescribing the content of a private client's periodic statement, or an ex-post cost disclosure of the MiFID II type.** Not found in this pass. The two MAS notices I could verify in full (FAA-N16, SFA 04-N12) govern advice and sale, not statements. It is possible such requirements exist in the Securities and Futures (Licensing and Conduct of Business) Regulations or in a notice I did not reach; `sso.agc.gov.sg` would not render to my extractor either. **Consequence:** §10.4 states what was verified and explicitly declines to assert a Singapore statement-content requirement.

**N4 — IRAS pages on the tax treatment of capital gains.** Two candidate URLs returned 404 (`iras.gov.sg`, 26 December 2026). The Singapore no-capital-gains-tax point is therefore flagged (F4) and not used as a premise.

**N5 — Current WM/Reuters 4pm London fix documentation.** The LSEG page I attempted returned 404. The fix is described here on the authority of the FSB's 2014 final report ✅ — which is dated, authoritative and twelve years old at the time of writing. Whether the fix's administrator, calculation window or publication has changed since 2014 was not verified this pass (F5).

**N6 — Any draft or historical "GIPS Standards for Private Wealth".** The brief asked me to check whether the 2020 standards carry a private-wealth provision and whether a separate private-wealth edition exists. I verified the current position: four standards, no private-wealth edition, private wealth accounts inside the Firms document ✅. I could not retrieve a dated archive of drafts or consultations to establish whether a separate private-wealth edition was ever drafted and withdrawn — the archived-standards page is indexed on gipsstandards.org but I did not retrieve it. **Consequence:** §3.5 states the current position only, and does not assert a history.

**N7 — A note on a trap.** `gips.org` is the website of Grand Island Public Schools, not the GIPS standards. The CFA Institute's standards site is `gipsstandards.org`. Two of my first attempts landed on the school district.

**N8 — Private-client statement templates from named banks.** No bank's actual private-client statement (or methodology note) was examined. Every statement-content statement in this guide is either a regulatory requirement (verified), a standards requirement (verified), or a design recommendation of this guide (labelled as such). No claim is made about what any named institution prints.

---

## 17. Glossary, Cross-References and The Close

### 17.1 Glossary

| Term | Definition as used in this guide |
| --- | --- |
| **As-of time** | the moment the data behind a valuation was frozen: the cut-off for prices, FX rates and cash movements. Distinct from the valuation *date* (§4.2) |
| **Average daily balance (ADB)** | the mean of the daily portfolio values over a period; one of four fee bases (§5.1) |
| **Bundled (wrap) fee** | a single percentage covering advice, execution, custody and platform; where it cannot be split, GIPS requires the entire bundled fee to be deducted for verification of gross and net (§5.4) |
| **Clawback** | "the repayment of previously earned performance-based fees" (GIPS Glossary) |
| **Consolidated statement** | a statement aggregating multiple accounts, entities and currencies into one reporting currency, under a stated scope and ownership basis (§8) |
| **Ex-date (ex-dividend date)** | the date from which the buyer of a security is no longer entitled to the announced distribution |
| **External cash flow** | a movement of value between the client and the portfolio (subscription, redemption, transfer in kind); the only flows that TWR neutralises and MWR reflects (GIPS Glossary) |
| **Fair value** | "the amount at which an investment could be sold in an arm's-length transaction between willing parties in an orderly transaction", from the observable unadjusted quoted price for an identical investment in an active market where available (GIPS Glossary) |
| **Golden record** | the single authoritative price, FX rate and position set per instrument, date and currency, with lineage to source (§11.2) |
| **High watermark** | "the return or value that a pooled fund or segregated account must exceed for the firm to be entitled to earn a performance-based fee" (GIPS Glossary) |
| **Hurdle rate** | "the minimum rate of return that a pooled fund or segregated account must exceed in order for the investment manager to be able to accrue a performance-based fee" (GIPS Glossary) |
| **Large cash flow** | "the level at which the firm determines that an external cash flow may distort the return if the portfolio is not valued and a sub-period return is not calculated"; the firm must define it by amount or percentage and state whether it is a single flow or an aggregate (GIPS Glossary) |
| **Modified Dietz** | day-weighted approximation to TWR: `(V₁ − V₀ − CF) / (V₀ + Σ wᵢ·CFᵢ)`, `wᵢ = (CD − Dᵢ)/CD` (§3.2, §14.6; definitions also at [Asset Management Alternatives](asset_management_alternatives_guide.md) §5.5) |
| **Money-weighted return (MWR / IRR)** | "the return for a period that reflects the change in value and the timing and size of external cash flows" (GIPS Glossary) |
| **Net-of-fees** | "the gross-of-fees return reduced by investment management fees" (GIPS Glossary) |
| **Pay-date** | the date a declared distribution is paid |
| **Reporting contract** | the owned, written artefact fixing every measurement decision, its default behaviour and its version, so that no decision is made accidentally (§11.4) |
| **Reporting period** | the interval a statement covers; for MiFID II's 10% test, the period whose opening portfolio value is the reference (§10.2) |
| **Time-weighted return (TWR)** | "a method of calculating period-by-period returns that reflects the change in value and negates the effects of external cash flows" (GIPS Glossary) |
| **Total return** | "the rate of return that includes the realized and unrealized gains and losses plus income for the measurement period" (GIPS Glossary) |
| **Valuation date** | the date a statement is drawn at; where month-end is not a business day, the policy (month end / last business day / next business day) must be chosen and printed (§4.6) |

### 17.2 Cross-References and Further Reading

**Within this folder (banking/):** [Wealth Management](wealth_management_guide.md) (§6 the wealthtech stack and §6.4 data architecture — the layer this guide's §11 sits on) · [Private Banking](private_banking_guide.md) (the private-bank model, booking centres, product shelf, Lombard lending) · [Investment Portfolio Operations](investment_portfolio_operations_guide.md) (§7 the institutional performance and GIPS view, §7.2 the Brinson papers — cross-referenced, not re-derived) · [Asset Management Alternatives](asset_management_alternatives_guide.md) (§5.5 TWR, MWR and Modified Dietz definitions) · [Market Data Integrity](market_data_integrity_guide.md) (the upstream of every valuation) · [MAS Regulations, Guidelines and Industry Expectations](mas_regulations_guidelines_guide.md) (the Singapore instrument taxonomy) · [Singapore Trust Companies](singapore_trust_companies_guide.md) (the trustee behind a client entity) · [Cayman/BVI Master-Feeder](cayman_bvi_master_feeder_guide.md) (FATCA/CRS — tax reporting, not the statement) · [Hedge Fund Guide](hedge_fund_guide.md) and [Private Equity in Singapore](private_equity_singapore_guide.md) (private-market valuation and fee conventions that leak into client books) · [Data Models for Banking and Insurance](data_models_banking_insurance_guide.md) (the party/role model behind consolidation).

**Technology (`../technology/`):** [Late-Arriving Data](../technology/late_arriving_data_guide.md) · [Data Governance](../technology/data_governance_guide.md) · [Audit as Code](../technology/audit_as_code_guide.md) · [Tunable Consistency Databases](../technology/tunable_consistency_databases_guide.md).

**Management (`../management/`):** [Post-Sales Customer-Facing Experience](../management/post_sales_customer_facing_experience_guide.md) · [Analytics Management](../management/analytics_management_guide.md).

**Primary sources:** GIPS Standards for Firms 2020 and the Guidance Statement on Benchmarks for Firms at gipsstandards.org · ESMA35-43-349, 15 December 2023, at esma.europa.eu · MAS Notices FAA-N16 and SFA 04-N12 at mas.gov.sg · ECB euro foreign exchange reference rates at ecb.europa.eu · FSB, *Foreign Exchange Benchmarks — Final Report*, 30 September 2014, at fsb.org · SEC press release 2023-29 at sec.gov · IRS Publication 550 (2025) at irs.gov.

### 17.3 The Close

A private client's statement is a document in which five decisions have already been made on the client's behalf, printed as if they were facts. The currency, the valuation date and its as-of moment, the fee treatment, the cash-flow convention and the benchmark are not disclosures appended to a measurement; they *are* the measurement. The arithmetic that follows is four lines of arithmetic.

So the work is not in the arithmetic. It is in writing the five decisions down before a developer's default writes them for you; in being able to re-issue the statement years later, identically, from a sealed snapshot rather than a re-run; in reconciling a pitch deck's 13.68% to a statement's 1.58% to the basis point without accusing anyone of anything; and in knowing that the client's own, correct, money-weighted figure — 0.70% against the account's 1.58% — is the number they will repeat to their family, their accountant and the next bank that calls them. The regulation, verified, tells you what the client must be told about costs; it does not tell you which return you printed. That choice remains the firm's, it remains largely undocumented in the market, and it is the whole of the discipline.

Give the client the referent, not just the number.

---

*— Jack Liu Shurui, Solution Architect, Cymbal Bank (Singapore). Written December 2026; all primary sources verified on 26 December 2026. Illustrative arithmetic in §5, §6, §12 and §14 — no figure on these pages is a market datum or a published return.*
