# Core Financial Algorithms in Core Banking Systems: The Algorithm Canon

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Context:** Core Banking / Banking Architecture — the algorithm canon: date arithmetic, schedule generation, the allocation waterfall, capitalisation, residuals, FX conversion and revaluation, fees, prepayment/moratorium/restructuring, the GL consequence of each, and the invariants that let a bank test any implementation of them
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Last Updated:** January 2027

---

## Table of Contents

1. [Overview: The Gap, the Boundary, and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [The Three Families: Accrual, Allocation, Valuation](#2-the-three-families-accrual-allocation-valuation)
3. [Date Arithmetic as an Algorithm](#3-date-arithmetic-as-an-algorithm)
4. [Schedule Generation](#4-schedule-generation)
5. [Repayment Allocation: The Waterfall](#5-repayment-allocation-the-waterfall)
6. [Accrual, Capitalisation and Compounding](#6-accrual-capitalisation-and-compounding)
7. [Rounding, Residuals and the Cent](#7-rounding-residuals-and-the-cent)
8. [FX Conversion and Revaluation](#8-fx-conversion-and-revaluation)
9. [Fees, Charges and Waivers](#9-fees-charges-and-waivers)
10. [Prepayment, Moratorium, Restructuring and Write-off](#10-prepayment-moratorium-restructuring-and-write-off)
11. [Negative Amortization and the Caps](#11-negative-amortization-and-the-caps)
12. [The GL Consequence of Each Algorithm](#12-the-gl-consequence-of-each-algorithm)
13. [Invariants and the Golden Tests](#13-invariants-and-the-golden-tests)
14. [Vendor Variation and the Conformance Question](#14-vendor-variation-and-the-conformance-question)
15. [The Case Against, and the Case For It](#15-the-case-against-and-the-case-for-it)
16. [A Cymbal Bank Worked Example: The Canon End to End](#16-a-cymbal-bank-worked-example-the-canon-end-to-end)
17. [The Claims Audit](#17-the-claims-audit)

---

### How to Read This Guide

This guide is the **algorithm canon** for the series. The series already contains deep guides on interest *arithmetic*, on the *posting ledger*, and on the *vendor landscape*. What it did not contain — measured, not asserted, in §1.1 — is a guide that treats the *procedures* as first-class objects: the loop that generates a schedule, the greedy waterfall that splits a receipt across four buckets, the residual rule that makes a schedule sum to the cent, the date rule that decides whether a payment lands on the 28th or the 29th. Those procedures are where implementations disagree with each other, and disagreement between two correct-looking systems is where banks lose money and migrations fail.

- **Relationship map.** Interest arithmetic itself lives in [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) (day-count table §3, calculation methods §4 including reducing balance at 4.5, the EMI schedule at §10.8) and [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) (loan interest mechanics §5, accounting for interest §6, vendors §7). Ledger mechanics live in [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) and [posting_rules_mechanics_guide.md](posting_rules_mechanics_guide.md). The vendor landscape is [core_banking_systems_guide.md](core_banking_systems_guide.md). Provisioning and capital are [cecl_guide.md](cecl_guide.md) and [basel_regulatory_capital_guide.md](basel_regulatory_capital_guide.md); risk models are [risk_management_models_guide.md](risk_management_models_guide.md).
- **Reading paths.** (1) *Architect writing an RFP:* §2, §3, §14, §15. (2) *Engineer implementing or reviewing:* §3–§9, §13, §16. (3) *Finance/accounting:* §6, §7, §12, §16. (4) *Product owner:* §4, §9, §10, §11. (5) *In a hurry:* §1.4 (the thesis), §2.3 (the algorithm object), §13.1 (invariants), §15.
- **Verification stance.** External conventions, currency figures and one specification were fetched and dated 2027-01-02 during this pass; the sources are listed in §17.1 with a verified/flagged/rejected status each. Every number in §16 is this guide's **own arithmetic**, computed with Python `Decimal` and `ROUND_HALF_UP` on 2027-01-02, and is labelled *derived* — it is a worked example, not a citation. Where a claim is industry practice rather than a documented rule it is marked **(consensus)**. Where a claim could not be verified, it is in §17.2 rather than smoothed over.

---

## 1. Overview: The Gap, the Boundary, and the Thesis

### 1.1 The Gap, in Numbers

The corpus is large and the siblings are long, but the *procedures* are not owned. These probes were run on the live repository at 2027-01-02, from the repository root:

| Probe | Result (2027-01-02) | What it says |
|---|---|---|
| `find . -name '*.md' -not -path './.git/*' \| wc -l` | **748** | the whole corpus |
| `ls banking/*.md \| wc -l` | **181** | the banking domain |
| `wc -l` of the five nearest siblings | **913 / 959 / 904 / 898 / 1,033** | interest_engines, interest_calculation_engine, posting_engine, posting_rules, core_banking_systems — deep, long, specific |
| `grep -rEil 'business day convention' --include=*.md .` | **0 files** | no guide names the convention set that decides which day a payment falls on |
| `grep -rEil 'penalty interest' --include=*.md .` | **0 files** | penalty interest is nowhere defined, yet it is a schedule bucket |
| `grep -rEil 'settlement rounding' --include=*.md .` | **0 files** | no guide owns the residual |
| `grep -rEil 'repayment allocation' --include=*.md .` | **3 files** | mentioned in passing, nowhere owned |
| `grep -rEil 'schedule generation' --include=*.md .` | **3 files** | as above |
| `grep -rEil 'amortization' --include=*.md .` | **18 files** | interest *mathematics*, not the schedule *artefact* |
| `grep -rEil 'back-value' --include=*.md .` | **6 files** | |
| `grep -rEil 'value dating' --include=*.md .` | **9 files** | |
| `grep -rEil 'capitalization' --include=*.md .` | **20 files** | US spelling; mostly deposit interest capitalisation |
| `grep -rEil 'moratorium' --include=*.md .` | **13 files** (led by tonik_digital_bank_guide.md at 8) | product marketing, not algorithm |
| `grep -rEil 'prepayment' --include=*.md .` | **16 files** | |
| `ls banking/ \| grep -Ei 'loan\|lending\|mortgage\|credit'` | **1 file**, and it is a vendor guide (credit_agricole_software_systems_guide.md) | no loan/lending guide exists |
| `ls banking/ \| grep -i algorithm` | **0 files** | no guide treats an algorithm as an object |

My numbers match the dispatcher's measurement exactly, with one caveat worth stating: a shell glob `ls **/*.md` (without `globstar`) returns 602, not 748 — the 748 figure is the recursive `find` count and is the one this guide uses. Every other count above replicates. The probes predate this guide's own file: re-run now, the corpus is 749 files and each count is one higher, because the new hit is this guide — the three zero-hit conventions (`business day convention`, `penalty interest`, `settlement rounding`) are each found in exactly one file.

**The gap in one sentence:** the corpus explains how interest is *computed* and how postings are *booked*, but it does not specify the date rules, the schedule loop, the allocation order, the residual, or the invariants — and those are precisely the places where two compliant implementations produce different money.

### 1.2 The Boundary

This guide owns the **algorithm canon**. It does not re-own what the siblings already own:

| Question | Owner | This guide's behaviour |
|---|---|---|
| What is interest? Fixed/floating, simple/compound, nominal vs EIR | [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §1, §3 | cross-reference only |
| The day-count table and its formulas (ACT/365, ACT/360, 30/360 family, ACT/ACT) | [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §3 (the table itself) | do not reproduce the table; discuss only the *date arithmetic* a schedule needs (§3 here) |
| Calculation methods: reducing balance, flat, Rule of 78, EIR, the EMI arithmetic | [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §4, incl. 4.5 (reducing balance/amortization) and §10.8 (the EMI schedule) | do not re-derive; treat the schedule as an *artefact with a version* (§4 here) |
| Accrual mechanics, precision and rounding engineering, rate service, run mechanics | [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §5, §6, §7, §8 | cross-reference; here the question is what accrual *does to a schedule* (§6) and how rounding *allocates a residual* (§7) |
| Double-entry mechanics, reversals, suspense, multi-currency postings, idempotency, reconciliation | [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md), [posting_rules_mechanics_guide.md](posting_rules_mechanics_guide.md) | one table of consequences (§12), no re-teaching of double entry |
| The vendor landscape and product comparison | [core_banking_systems_guide.md](core_banking_systems_guide.md) | §14 asks what to ask vendors, not who is best |
| Provisioning, capital, credit-risk models | [cecl_guide.md](cecl_guide.md), [basel_regulatory_capital_guide.md](basel_regulatory_capital_guide.md), [risk_management_models_guide.md](risk_management_models_guide.md) | referenced at §11.4 only |
| Fineract's own model, tables and jobs | [fineract_database_models_guide.md](fineract_database_models_guide.md), [apache_fineract_guide.md](apache_fineract_guide.md), [fineract_interest_background_jobs_guide.md](fineract_interest_background_jobs_guide.md) | cited, not re-derived (§5.4, §14.2) |
| FX, treasury, ALM | [treasury_alm_guide.md](treasury_alm_guide.md) | §8 cross-references treasury operations; the repo has no dedicated FX guide (see §17.2) |

### 1.3 What Are the Core Financial Algorithms?

A **core financial algorithm** is a deterministic procedure in the core banking system that converts a *contract* (principal, rate, term, conventions, fees, dates) plus a *sequence of events* (disbursement, receipts, rate resets, calendar holidays, instructions) into a *schedule of dated amounts* and the *ledger entries* that follow from them. There are five families of procedure that qualify, and only five: (i) **date arithmetic** — resolving a contract term into an ordered list of dates under business-day and month-end rules; (ii) **schedule generation** — solving for the periodic amount and expanding it into an amortisation table with a residual rule; (iii) **allocation** — splitting each receipt across ordered buckets (penalty, fee, interest, principal) under a processing strategy; (iv) **accrual, capitalisation and rounding** — turning time into recognised amounts and amounts into representable money; and (v) **valuation and conversion** — moving amounts between currencies and revaluing positions at a rate of a particular date. Everything else in a loan system (workflows, document management, collections case management, origination scoring) is *around* these; these are the arithmetic core. Each of them shares a property that makes the canon worth writing: **the contract does not fully specify the answer, the conventions do.**

### 1.4 The Thesis

Three claims, stated plainly so they can be attacked in §15:

1. **The losses live in the conventions, not in the formula.** Two systems that both "use the annuity formula" can disagree by S$16.55 on a single month's interest on S$50,000 (30/360 versus ACT/365 for a February — §3.5, derived). The formula is not the risk; the decisions folded into the formula are.
2. **The invariants are cheap tests.** "Principal sums to the amount borrowed", "allocated equals received", "no bucket is over-paid", "the schedule returns to zero" — each is a one-line assertion, each is implementable as a property-based test, and each catches a class of production defect that no unit test of the arithmetic will catch (§13).
3. **The canon is what survives a migration.** A bank comparing two vendors, or migrating from one to another, is comparing conventions and residuals, not capabilities. A written canon with a golden test file is the artefact that makes the comparison possible — and it is the only artefact that lets you say "the new system is wrong here" with evidence rather than opinion.

---

## 2. The Three Families: Accrual, Allocation, Valuation

### 2.1 The Unifying Frame

Every algorithm in the canon moves money along exactly one of three axes. Naming the axis first is the cheapest way to keep a design discussion honest, because the failure modes are axis-specific:

- **Across time** — *accrual*: a day's interest, a period's interest, capitalised interest, a moratorium's accumulation, a leap day's worth of interest. The question is always "which days, and which basis".
- **Across buckets** — *allocation*: a receipt must be split, and the split is ordered. The question is always "in what order, and what happens when the receipt runs out".
- **Across currencies and values** — *valuation*: an amount denominated in one currency, or valued at one date, restated at a rate of another date. The question is always "which date's rate, and is the difference income or a revaluation reserve".

### 2.2 Map of the Canon, with an Owner

| # | Algorithm | Family | Owner |
|---|---|---|---|
| 1 | Value date versus booking date; event dating | Valuation (time dimension) | **this guide** §3.1; vendor model cross-ref [oracle_flexcube_data_model_guide.md](oracle_flexcube_data_model_guide.md) §5.4 |
| 2 | Business-day conventions (following, modified following, preceding, modified preceding) and shift-then-calculate versus calculate-then-shift | Accrual | **this guide** §3.3 |
| 3 | Month-end and leap-day dating (EOM, 31st, February, 29th) | Accrual | **this guide** §3.4 |
| 4 | Back-valuing and the interest adjustment | Accrual | **this guide** §3.6 |
| 5 | Schedule generation: annuity, loop, residual, alternatives | Accrual | **this guide** §4; the arithmetic is [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §4.5, §10.8 |
| 6 | Allocation waterfall and processing strategies | Allocation | **this guide** §5 |
| 7 | Accrual posting, capitalisation, compounding, penalty interest | Accrual | **this guide** §6; accrual mechanics in [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §5 |
| 8 | Rounding modes, currency minor units, residual allocation | All | **this guide** §7; rounding engineering in [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §6 |
| 9 | FX conversion, triangulation, period-end revaluation | Valuation | **this guide** §8 |
| 10 | Fees, tiered fees, waivers, fee financing | Allocation | **this guide** §9 |
| 11 | Prepayment, payoff quote, moratorium, restructuring, write-off | All three | **this guide** §10 |
| 12 | Negative amortisation, payment caps and triggers | Accrual | **this guide** §11 |

### 2.3 "The Algorithm" as an Object

The canon treats each procedure as an object with five named parts. This is the template the rest of the guide uses, and it is also the template for the conformance test suite in §14.4: inputs, outputs, invariants, edge cases, and the one test that pins each.

An algorithm with no invariant and no edge-case list is not owned — it is a hope. Five parts, one file per algorithm per system, is the whole method; §13 turns the invariants into executable assertions and §14 turns the five parts into RFP questions.

---
## 3. Date Arithmetic as an Algorithm

### 3.1 Two Dates, Two Jobs

A core banking transaction carries at least two dates, and confusing them is the root of most date defects. Wikipedia's *Value date* article (fetched 2027-01-02) gives three senses and all three are in use at once: "the date when the value of an asset that fluctuates in price is determined"; "the date when the entry to an account is considered effective in accounting"; and "the delivery date of funds traded in banking". The canon keeps two of them distinct and gives each a job:

| Date | Job | Consequence of getting it wrong |
|---|---|---|
| **Booking date** (entry date, system date) | When the system learned about the event; drives the audit trail, the position, and the jurisdiction's "as of" reporting | Cannot be back-dated without a control; changing it rewrites history |
| **Value date** (effective date) | When the money is deemed to have moved; drives **accrual**, **interest adjustment**, and the **allocation order** | Changing it changes the interest, the arrears bucket, and possibly the penalty |

The vendor data models encode the same split: the FLEXCUBE two-date transaction model is the pattern this repository's [oracle_flexcube_data_model_guide.md](oracle_flexcube_data_model_guide.md) describes at §5.4 (transaction lifecycle: the record is not visible to downstream processing until authorised). The canon's rule: **every money-moving event must carry both dates, both are stored immutably, and the algorithm is written in terms of the value date only.** A schedule that reads the booking date will produce an interest figure that no auditor can reproduce from the contract.

### 3.2 The Date-Resolution Pipeline

Every schedule date is produced by the same four steps, in this order. The order is the algorithm — swapping steps 3 and 4 changes the number of days, and therefore the money.

```
resolve_date(anchor, k, rule):
  1. CYCLE      d  = anchor + k * frequency          (months, or days for daily)
  2. MONTH-END  d  = clamp(d, rule.eomc)             # SD: same day-of-month, clamped to month length
                                                     # EOM: last calendar day when anchor is month-end
  3. BDC SHIFT  d  = shift(d, rule.bdc, calendar)    # following / modified following / preceding ...
  4. DAY COUNT  n  = daycount(prev_period_end, d, rule.dc)   # basis for the interest of this period
```

Two properties of this pipeline are worth stating because they are frequently violated:

- **Clamp, never roll.** 31 January + 1 month is 28 February in 2027 and 29 February in 2028; it is not 3 March. Rolling instead of clamping silently extends the term, and the schedule no longer sums to the contracted number of periods.
- **The anchor never moves.** When the EOM convention is in force, the *anchor* stays month-end for the whole schedule. The ACTUS dictionary's description of the EOM convention makes the intent explicit: "Schedule times fall on the end of every month if the anchor date represents the last day of the respective month."

### 3.3 Business-Day Conventions

A payment cannot be value-dated on a non-business day, so a schedule date is shifted onto the calendar. The four conventions, plus "no shift", are formally enumerated in the ACTUS data dictionary (fetched 2027-01-02), and the dictionary's own summary is the clearest short statement available:

| Convention | Rule | The failure it prevents |
|---|---|---|
| **No shift (NOS)** | Date may fall on a non-business day; cash moves on the next one but interest is not adjusted | Simplest; leaves interest and cash on different dates |
| **Following** | Shift to the next business day | A month-end date can shift into the *next month*, moving the payment across a period boundary |
| **Modified following** | Shift to the next business day; if that crosses the month boundary, shift back to the preceding business day instead | Keeps a month-end payment inside its month — why it is the default for monthly schedules |
| **Preceding** | Shift to the most recent preceding business day | Never moves a due date later; used when the payer bears the cost |
| **Modified preceding** | Shift to the preceding business day; if that crosses the month boundary, shift forward instead | The mirror image of modified following |

ACTUS's dictionary text (fetched 2027-01-02) puts the modification rule exactly this way: "Following modified (preceding): Same like following (preceding), however if a cash flow gets shifted into a new month, then it is shifted to preceding (following) business day."

**The distinction that costs money** is not the direction of the shift but its *position relative to the accrual calculation*. The same dictionary enumerates eight BDC values in two families — *shift-calculate* (dates are shifted first, then accruals computed) and *calculate-shift* (accruals first, then dates shifted) — and describes the consequence directly: "In the case of SC first the dates are shifted and after the shift cash flows are calculated. In the case of CS it is the other way round." Under a monthly-convention contract (each period = 1/12 of a year) the two are identical. Under a daily-accrual contract they are not: shift-first shortens or lengthens the interest period and the interest with it. **The canon therefore requires the RFP to ask for both parameters separately** — "which BDC" and "SC or CS" — because "modified following" alone is an incomplete specification. (Two honest notes on the source: the published dictionary labels option 8, `calculateShiftModifiedPreceding`, with the acronym `SCMP`, which duplicates option 6's `SCMP`; and the dictionary adds that the BDC "does not affect non-cyclical dates such as PRD, MD, TD, IPCED since they can be set to the correct date directly". Specifications have errata; read the definitions, not the acronyms.)

### 3.4 Month-End and Leap-Day Dating

Month-end dating is the EOMC rule of the same dictionary, and its SD/EOM pair is defined by example: an anchor of 30 April plus one month is **31 May** under EOM and **30 May** under the same-day rule, with February treated as a special case in both. The dictionary's own caveat — "Month with 31 days will at any rate jump to the last of the month if anchor date is on the last day" — is the kind of sentence that separates a specification from an implementation note.

Leap days are the same algorithm with one extra clamp. Concretely, for a contract anchored 31 January 2027 (a Sunday — the anchor is a contract date, not a payment date, which 2027-01-31 being a Sunday makes vivid):

| k | Date | Weekday | Note |
|---|---|---|---|
| 1 | 28 Feb 2027 | Sunday | clamped: February 2027 has 28 days |
| 13 | 29 Feb 2028 | Tuesday | **leap day**: the anchor day exists again |
| 14 | 31 Mar 2028 | Friday | |

Weekdays in that table were computed 2027-01-02; the *dates* follow from the EOM rule. If the contract is modified-following, the first date moves: 28 Feb 2027 is a Sunday, the following business day is Monday 1 March — a new month — so modified following sends it *back* to Friday **26 February 2027**. That single rule shift moves one instalment by two days with no change to its amount under a monthly convention, and with a change to its amount under ACT/365 (§3.5). The example assumes a weekend-only calendar; see §17.2 for the holiday-calendar caveat.

### 3.5 30/360 Quirks, and Why a Split Period Does Not Add Up

The 30/360 family deems every month thirty days and every year twelve thirty-day months. The formulas and the four variants belong to [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §3 and are not reproduced here. What matters *as an algorithm* is a structural consequence that no table of formulas shows:

**Under 30/360 US, the day count of a period is not additive across an arbitrary split.** The end-of-February and 31st adjustments are functions of *the pair* of dates, so an intermediate date can be adjusted when it is the start of a pair but not when it is the end of the previous one. Derived on 2027-01-02:

| Pair | Day count (30/360 US) | Why |
|---|---|---|
| 15 Jan 2027 → 15 Feb 2027 | 30 | plain: 30 days |
| 15 Jan 2027 → 31 Jan 2027 | 16 | end date is the 31st and the start is the 15th, so the end is **not** adjusted: 31 − 15 |
| 31 Jan 2027 → 15 Feb 2027 | 15 | start date 31 → 30, so 30 + (15 − 30) |
| **sum of the two halves** | **31** | **≠ 30 for the whole period** |

The canon's rule follows: **"the day counts add to the term" is an invariant only for periods the contract actually defines, and only under the ACT conventions.** Where a bank splits a period (a mid-period rate reset, a partial prepayment, a back-valued receipt), it must recompute on the contract's own convention and *not* split the accrual pro rata. Pro-rating a 30/360 month by days is a defect, not an optimisation: on S$50,000 at 5%, one month is S$208.33 under 30/360 but S$191.78 under ACT/365 for a 28-day February and S$212.33 for a 31-day month (derived, 2027-01-02) — a S$16.55 swing that is entirely a convention, and that reverses sign in a long month. That is the whole of thesis (1) in §1.4, in one line of arithmetic.

### 3.6 Back-Valuing and the Interest Adjustment It Triggers

**Back-valuing** is value-dating an event earlier than the day it is processed — a receipt keyed on Monday for Saturday's value, a correction, a rate change effective from a past date. It is also a word the corpus uses without defining: `grep -rEil 'back-value'` finds 6 files and none of them specifies the procedure.

The canonical procedure is short and must be explicit about what is *not* allowed:

1. Locate the last **closed** period boundary at or before the new value date.
2. Recompute the **open** period(s) between that boundary and the value date — interest, allocation, penalty — under the contract's own convention (§3.5: do not pro-rate a 30/360 month).
3. Post an **adjustment** for the delta; never rewrite the closed period's numbers.
4. Apply the allocation waterfall (§5) to whatever the receipt now covers, in due-date order.
5. If the value date is *before* a period already posted, the event is **stale-dated**: it is accepted only with a maker-checker override, and the ledger effect is a reversal plus a new posting, not an edit (see [posting_rules_mechanics_guide.md](posting_rules_mechanics_guide.md) for the reversal mechanics).

The interest adjustment has a sign and a direction: paying *earlier* (a back-value that advances the value date) reduces accrued interest; paying *later* than the due date leaves the payment short by the extra days' interest and, if the contract says so, attracts **penalty interest** on the overdue amount. Penalty interest is a fourth bucket and a second rate, and its base — overdue principal only, or overdue principal plus interest — is a contract term. No file in the corpus names it (`grep -rEil 'penalty interest'` → 0 files at 2027-01-02), which is a gap this guide closes by naming the decision rather than by inventing a standard: **the canon requires the penalty base, the penalty rate, the day-count basis, and whether penalty compounds — four terms, none of which has a market default.** (consensus)

### 3.7 The Rule: the Day Count Is a Contract Term, Not a Preference

The canon's non-negotiable: **the day-count convention, the business-day convention, the shift direction (SC/CS), the month-end rule, the periodic-rate convention, and the rounding mode are contract terms.** They are captured at origination, snapshotted onto the account, printed on the offer letter or in the terms, and never inherited from a system default. Two consequences for engineers:

- A product configuration that leaves a date rule at "system default" has created an undocumented contract term. Fineract's model shows the right shape — the terms are copied onto the loan row at origination so later product changes never rewrite history ([fineract_database_models_guide.md](fineract_database_models_guide.md) §5, the "product-factory snapshot pattern").
- A rate change or a re-implementation must resolve the *snapshotted* rule, not today's product definition. This is what makes a schedule reproducible three years later, and it is the precondition for every golden test in §13.

---

## 4. Schedule Generation

### 4.1 The Annuity: What the Formula Does and Does Not Fix

The level payment is the solution of the present-value identity — the payment whose annuity equals the amount advanced. Stated for completeness of the *object* (the derivation and its usages are [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §4.5):

```
A = P * i / (1 - (1 + i)^(-n))          i > 0
A = P / n                               i = 0
```

where `P` is principal net of any initial payment, `i` the **periodic** rate and `n` the number of periods. Wikipedia's *Amortization calculator* article (fetched 2027-01-02) states the formula and the zero-rate case exactly this way, and adds the caveat that matters most to this guide's canon: converting an annual rate to a monthly rate "is not as simple as dividing by 12" in general, and dividing by 12 is right only when the rate is stated on an APR/nominal basis. **So the formula does not fix the answer** — `i` is a contract term (§3.7), and `n` is not always an integer when the term does not divide by the payment frequency.

Three canonical inputs are therefore declared, not computed: the **periodic rate convention** (nominal/12, effective, or derived from a daily basis), the **instalment count** (and what happens to a stub period — first, last, or both), and the **rounding point** (is `A` rounded to the cent before the loop, or is the unrounded `A` carried and only the postings rounded). The Cymbal example in §16 declares all three: `i = 5%/12`, `n = 60`, `A` rounded half-up to the cent before the loop. Different declarations give the same first payment to within a few cents and different totals; the differences are the subject of §7.

### 4.2 The Loop

```
generate_schedule(P, i, n, A, anchor, rules):
    bal = P
    for k in 1..n:
        d          = resolve_date(anchor, k, rules)        # §3.2
        interest   = round(bal * rate_for(period k) * period_fraction(k), minor_units)
        if k < n:
            principal = A - interest
            payment   = A
        else:
            principal = bal            # the residual lands here, by rule
            payment   = principal + interest
        emit row(k, d, opening=bal, interest, principal, payment)
        bal = bal - principal
    assert bal == 0
```

Two implementation rules make the loop safe. **The balance is the only state** — everything else is derived from it, so a re-run is idempotent. **The last period is the only place where the identity is forced**; every other period is `A` by contract, and the residual rule (4.3) decides how the difference is absorbed.

### 4.3 The Residual Rule

Because `A` is rounded and `interest` is rounded, `n × A` almost never equals `P + Σ interest`. The residual is the difference, and there are exactly three common rules:

| Rule | Mechanism | Consequence |
|---|---|---|
| **Last period absorbs** (canon default) | Final `principal = balance`, final `payment = balance + interest` | One visibly different final instalment; the identity holds exactly; the notice/tariff must disclose "final instalment may differ" |
| **Spread by largest remainder** | Each period's principal rounded down to the cent; the remaining cents assigned to the periods with the largest remainders | Every instalment within a cent of the others; more code, and the "largest" tie-break must be specified (§7.4) |
| **Level-payment re-solve** | Recompute `A` each period from the remaining balance and remaining term | Self-correcting, but every instalment changes and the contract's "fixed payment" promise is broken |

Banking practice is overwhelmingly the first — **(consensus)**, and for a reason the canon can state: a schedule that does not sum to the cent cannot be reconciled (§7.5), and a schedule whose every instalment moves cannot be sold. Derived on the Cymbal base case (§16): `A = 943.56`, `60 × A = 56,613.60`, total interest `6,613.71`, and the final instalment is **943.67** — `939.75` principal plus `3.92` interest, a residual of **+S$0.11** against `A`. The residual is small here because nothing has happened to the loan yet; after the moratorium in §16.5 the same rule produces a final instalment of **S$1,381.17**, a residual of **+S$437.61**. **The residual is the algorithm's pressure valve, and it does not stay at a cent.**

### 4.4 Alternatives to the Annuity

| Generator | Principal per period | Payment shape | Invariant that must still hold |
|---|---|---|---|
| **Annuity (equal instalment)** | `A − interest` | level | `Σ principal = P`; final row absorbs residual |
| **Fixed principal (equal principal, "straight-line")** | `P / n` | declining | `Σ principal = P` exactly; interest declines |
| **Interest-only** | 0 until maturity | level interest, bullet of principal | `Σ principal = P` only at the final row |
| **Bullet / balloon** | 0 | one payment at maturity | the final row's payment = `P + all interest` |
| **Flat rate** | derived from a flat interest total | level, but the interest is not the balance-based interest | the *disclosed* total equals the flat computation, and the EIR differs (see the interest guide's §4 on flat vs reducing) |
| **Step-up / stepped** | schedule-dated payments | contractual steps | each step's `A` applies to a defined range of periods |
| **Moratorium / grace** | payments suspended, interest accrues or capitalises | n payments after a gap | the gap's treatment must be explicit (§6.3, §10.3) |

Fineract's schema names exactly this taxonomy in data: `amortization_method_enum` distinguishes equal principal from equal installments, and `interest_method_enum` distinguishes declining balance from flat ([fineract_database_models_guide.md](fineract_database_models_guide.md) §5, line 293). Two product parameters, four combinations, four different schedules from the same principal — which is why "we support amortising loans" is not a specification.

### 4.5 Edge Cases That Break the Loop

**`i = 0`.** `A = P / n`; the `(1+i)^(-n)` form divides by zero. Guard the branch; do not guard it with a tolerance. **`n = 1`.** The only period is the last period; the residual rule consumes everything and `A` is never used. A schedule generator that computes `A` and then applies `n−1` normal rows produces an empty loop and a zero-balance row — test it. **`i` very small.** `(1+i)^(-n)` loses precision when `i` is tiny; `expm1`/`log1p` formulations avoid the cancellation. This is numerical hygiene, not a contract term: **none of it may change the answer by a cent**, and the golden test in §13.3 is what proves it. **`A < interest`** (payment below the period's interest). The annuity formula cannot produce this from valid inputs, but a **capped or minimum-payment product** can; the loop must then capitalise the shortfall instead of producing negative principal. That is negative amortisation and it has its own section (§11). **Stub periods.** A term that does not divide evenly (a 13-month loan with monthly payments, a disbursement mid-month) needs a declared stub rule: short first, short last, or a `n` computed as a ceiling. The stub changes `A`, so it must be declared at origination, not decided by the loop. **Non-integer `n`.** After a prepayment the remaining term is generally not an integer number of periods. §16.3 shows the resolution: `n` becomes *the number of instalments at the unchanged `A` that clears the balance*, here **47**, with the final one a stub of S$769.84.

### 4.6 The Schedule as a Stored Artefact with a Version

A schedule is not a computation; it is **evidence**. It must be stored, not regenerated on read, because (i) the inputs that produced it (rate history, rate convention, holiday calendar, rounding mode) change, and (ii) disputes are settled against what was issued. The canon requires each schedule to carry: `schedule_id`, `account_id`, `version`, `as_of_date`, `reason` (origination / prepayment / moratorium / restructuring / rate reset / recalculation), the inputs snapshot, every row, and the residual rule applied.

Fineract's model is the reference shape: `m_loan_repayment_schedule` holds one row per instalment, and this repository's [fineract_database_models_guide.md](fineract_database_models_guide.md) §5 records it as "Generated at origination from terms + processing strategy; recomputed on reschedule/recalculate", alongside `m_loan_recalculation_details` for the recalculation history. The pattern generalises: **never overwrite a version; supersede it.** A regenerated schedule has a new version and an audit link to the event that caused it, so the §16.4 moratorium can be shown as "version 3 supersedes version 2, because capitalisation at 31 March / 30 April / 31 May 2028".

### 4.7 Proof Obligations

Every generated schedule must satisfy these, and they are the assertions of §13.1 in executable form:

1. `Σ principal = P` — to the cent, exactly.
2. `Σ interest = Σ payment − P` — the same identity from the other side.
3. `Σ payment = Σ principal + Σ interest + Σ fees + Σ penalties` — the row's `payment` must decompose with no unexplained cent.
4. The closing balance of every row equals the next row's opening balance, and the final closing balance is exactly zero.
5. Dates are strictly increasing, each date is a business day after the BDC is applied, and the number of periods equals the contracted `n`.
6. `Σ` of the contractual period fractions equals the contract term under the contract's own convention (§3.5) — and *only* for the contractual periods.
7. Each row's interest equals its opening balance × the applicable rate × the period fraction, recomputed independently.

Derived proof on the Cymbal base case (2027-01-02): obligations 1–3 hold as `50,000.00 = Σ principal`, `6,613.71 = 56,613.71 − 50,000.00`, and `56,613.71 = 50,000.00 + 6,613.71`; obligation 4 holds to a closing balance of `0.00`; obligation 7 was checked row by row in the same run.

---
## 5. Repayment Allocation: The Waterfall

### 5.1 The Ordered Buckets, and Why Greedy Is Right

A receipt of S$X arrives against an account whose obligations sit in ordered buckets. Allocation is a **greedy algorithm over a total order**: take the highest-priority bucket, consume as much of the receipt as it can absorb, move to the next, stop when the receipt is exhausted. Greedy is *optimal* for this problem for a one-line reason — the objective ("satisfy the highest-priority obligation first, with no possibility of revisiting a lower-priority one") is exactly what greedy constructs, and any other allocation that fills a lower bucket while a higher one is unsatisfied is dominated by the greedy one by an exchange argument. **Greedy is not the risk; the order is.**

The canonical order is **penalty → fees → interest → principal**, and it is not arbitrary: it is the lender's enforcement order (the charges that exist *because* the contract was breached first), then the cost of money (interest, which the bank owes its own funding), then the return of capital. Fineract's schema is the fingerprint of this: every repayment row carries four `_portion_derived` columns — principal, interest, fees, penalties — and this repository's [fineract_database_models_guide.md](fineract_database_models_guide.md) describes them at §5 (line 312) as "the allocation of the payment across the four buckets, computed by the processing strategy". Four buckets, one order, one strategy id on the loan (`m_loan.loan_transaction_processing_strategy_id`, line 293).

The order encodes a *policy objective*, and the canon's point is that the objective changes the order. "Minimise the customer's total interest" wants principal first. "Minimise the customer's default risk" wants penalty and interest first so the arrears do not age. "Protect the bank's income recognition" wants interest first. A system that hard-codes one order has hard-coded one policy; that is a legitimate design choice but it must be a *documented* one, because it is unarguable in a dispute.

### 5.2 Due-Date Order, FIFO, Weighted Average, Early Repayment

The strategies named in the corpus's Fineract model ("FIFO, weighted-average, early repayment" — [fineract_database_models_guide.md](fineract_database_models_guide.md) §2 and §5, lines 116 and 312; the worked example at §6 labels strategy id 1 as FIFO) are four different answers to "which obligation does this receipt satisfy":

| Strategy | Rule | Effect on arrears | Effect on interest |
|---|---|---|---|
| **Due-date order (schedule order)** | Satisfy the oldest unpaid instalment in full (all four buckets), then the next | Arrears clear in the order they arose; arrears ageing is meaningful | Interest already billed is paid; future interest unchanged |
| **FIFO across buckets** | Oldest outstanding item of any kind, whatever bucket it is in | Penalties and fees from old events are cleared first | Similar to due-date order but can skip between instalments |
| **Weighted average (pro rata)** | Split the receipt across all outstanding balances in proportion to their amounts | Arrears clear pro rata — ageing becomes an average, and no instalment is ever "paid" | Every bucket shrinks a little; the schedule's "completed" flag may never be set |
| **Early repayment** | Ignore the due dates: penalties, then fees, then interest accrued to the payment date, then principal | Arrears are cleared but the receipt goes straight to the current balance | **Reduces future interest immediately** — this is the prepayment strategy of §10.1 |

The choice is visible in the data model and in the customer's statement. A customer paying S$300 against three S$100 instalments sees three rows marked paid under one strategy and three rows each marked "partial" under another. The canon requires the bank to name the strategy per product **and** to state whether a mid-bucket stop is allowed (all four do allow it; pro rata is *only* mid-bucket).

### 5.3 Partial Payments, Overpayments, Early-Repayment Penalties, Arrears

- **Partial payment.** The receipt stops inside a bucket, and the remainder of that bucket stays due. The algorithm must record the *stop point* — which bucket, how much — because a reversal has to restore the exact prior state (§6.7) and because arrears ageing counts from the *due date*, not from the payment date. Canon rule: a partial payment never advances an instalment to "paid" and never touches a later instalment.
- **Overpayment.** The receipt may exceed every bucket. The remainder must go somewhere explicitly — an overpayment credit balance, a suspense account, or a prepayment of the next instalment. The one thing it must not do silently is reduce principal, because that is a prepayment and it carries a different interest consequence (§10.1) and often a fee. "There was money left over" is a control exception, never a rounding artefact.
- **Early-repayment penalty.** A charge that exists *because* the allocation went to principal faster than the schedule. It is computed on the principal prepaid (or on the outstanding principal at payoff, as in §16.6) at a contracted rate, and it is a new due item. Canon: compute it *after* the allocation that caused it, then collect it under the normal waterfall as its own bucket line; do not net it out of the receipt silently, because a partly-collected penalty changes the arrears picture.
- **Arrears allocation.** Arrears is the sum of amounts **due and unpaid**, aged by due date, and modelled per bucket (principal arrears, interest arrears, fee arrears, penalty arrears). A receipt under any of the four strategies above first reduces the oldest arrears; the only strategy that does not is a prepayment instruction, which is a different event type, not a different allocation order. The canon's invariant: *arrears ageing is monotone in the due date* — no component of a later instalment is ever classified as arrears before an earlier component is cleared.

### 5.4 One Worked Allocation Trace

Illustrative state on a date on which a receipt of **S$700.00** arrives (all figures this guide's own arithmetic, 2027-01-02):

| # | Bucket | Due | Allocated | Receipt remaining | Note |
|---|---|---|---|---|---|
| 1 | Penalty (late-payment charge) | 25.00 | **25.00** | 675.00 | first by order |
| 2 | Fees (monthly administration fee) | 15.00 | **15.00** | 660.00 | |
| 3 | Interest due (billed, unpaid) | 402.31 | **402.31** | 257.69 | |
| 4 | Interest accrued to the value date (not yet billed) | 88.20 | **88.20** | 169.49 | accrued interest ranks after due interest, before principal |
| 5 | Principal due | 500.00 | **169.49** | 0.00 | the receipt stops mid-bucket |
| | **Total** | **1,030.51** | **700.00** | **0.00** | 330.51 of principal remains due |

What the trace demonstrates, beyond arithmetic: the receipt **stopped inside bucket 5**, so the instalment is not paid and the S$330.51 ages from its due date; buckets 1–4 are fully cleared, so penalty interest on those items stops accruing; the unallocated remainder is exactly zero, which is the invariant (`allocated = received − remainder`) rather than a coincidence. The same waterfall, with buckets 1 and 2 empty, is applied in §16.3 to a S$1,000.00 receipt: accrued interest **84.19**, then principal **915.81**.

### 5.5 Invariants

1. `Σ allocation = received − remainder`, and `remainder` is either zero or an explicitly posted overpayment.
2. Every component `>= 0`; no bucket is over-paid (`allocation[i] <= due[i]`).
3. Principal due and principal outstanding never go negative.
4. The order is total and stable: given the same state and the same strategy, the allocation vector is identical on every run and on every machine.
5. Total outstanding after = total outstanding before − `Σ allocation` (no money appears or disappears in the split).
6. Under due-date order, no later instalment is touched while an earlier one is unpaid.
7. The allocation vector is persisted, not recomputed — the reversal rule in §6.7 depends on it.

---

## 6. Accrual, Capitalisation and Compounding

### 6.1 Four States of Interest

Interest exists in four states, and the canon's ledger discipline is that each state has its own home. (The mechanics of the accrual run and the daily heartbeat are [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §5; what follows is what each state *does to the schedule*.)

| State | Definition | Where it lives | Effect on principal |
|---|---|---|---|
| **Calculated** | `balance × rate × time` at full precision, unrounded | Nowhere — a number in a run | None |
| **Accrued** | Recognised as income/receivable for a closed period, not yet billed | Accrual GL (interest receivable / accrued interest payable) | None |
| **Due (billed)** | Part of an instalment on a schedule row, with a due date | Schedule row | Reduces as the instalment is paid |
| **Paid** | Cash applied through the waterfall | Transaction journal | Reduced at the point of allocation (§5) |

The distinction that gets lost in conversation is between *accrued* and *capitalised*: accrued interest is **income recognised and a receivable raised**; capitalised interest is **principal increased**. They post differently (§12) and only one of them compounds.

### 6.2 Accrual Posting Versus Capitalisation

- **Accrual posting** — the daily or periodic run books `Dr Interest receivable / Cr Interest income` (asset side) and leaves principal untouched. The customer's balance does not grow, the schedule does not change, and the GL carries the receivable. The run must be **idempotent per (account, date)**: re-running a day must not double-accrue, which is why the accrual record is keyed on the date and the run is replayable ([interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §8).
- **Capitalisation** — the accrued amount is added to principal: `Dr Loan portfolio (principal) / Cr Interest receivable` (or `Cr Interest income` directly, if the amount was never accrued). Principal *grows*, the schedule is superseded, and — crucially — the growth is the compounding.

The canon's rule of separation: **never capitalise as a shortcut for "the customer did not pay"**. An unpaid instalment that is left in arrears has a *different* balance sheet, a *different* risk classification, and a *different* schedule from a capitalised one, and the two must be distinguishable in the data model (`m_loan_arrears_aging` in Fineract's model is exactly that separate structure).

### 6.3 Capitalisation on a Moratorium

A moratorium suspends payments while interest continues; the interest must go somewhere, and the three canonical answers are: (i) accrue, do not capitalise, and collect it as an arrear at the end; (ii) capitalise monthly; (iii) accrue simply and capitalise once at the end. The three produce different numbers, because (ii) compounds and (iii) does not. Derived on the §16.4 moratorium (balance S$40,056.44 at 5%/12 for three months):

| Convention | Capitalised | Balance at the end | Difference |
|---|---|---|---|
| Monthly capitalisation (compounding) | 166.90 + 167.60 + 168.30 = **502.80** | **40,559.24** | — |
| Single capitalisation of three months' simple interest | 166.90 × 3 = **500.70** | **40,557.14** | **2.10** |

S$2.10 on one loan is nothing; on a book of loans under moratorium it is a policy, and it is the kind of policy that a regulator will ask the bank to name. The canon's requirement: **the moratorium terms must state whether capitalisation is monthly or at the end, and whether the term extends by the moratorium length or the instalment is recalculated.** §16.4 chooses monthly capitalisation and a three-month term extension, and shows the consequence (the final instalment becomes S$1,381.17, §4.3).

### 6.4 Penalty Interest

Penalty interest is a second rate on a different base, and its algorithm is a *sub-algorithm* of accrual: `penalty = overdue_amount × penalty_rate × time × basis`, where each of the four terms is a contract term (§3.6). The canon's open questions, each of which must be answered in configuration rather than assumed: the **base** (overdue principal only, or principal plus interest, or the whole overdue instalment); the **rate and basis** (usually higher than the contractual rate and often on a 365-day basis); whether it **compounds** (accruing penalty on penalty — punitive, and in several jurisdictions restricted or prohibited; **(consensus)**, not verified against any statute in this pass); and whether it **stops** when the arrears item is cleared by an allocation (§5.4 shows the clearing point). Nothing in the corpus defines it — the grep returns zero files — so this list *is* the definition the guide offers, and it is offered as a checklist rather than a standard.

### 6.5 Compounding Frequency and the Periodic Rate

Compounding frequency is not a free parameter of the engine; it is a term of the contract, and it varies by product and jurisdiction. Wikipedia's *Fixed-rate mortgage* article (fetched 2027-01-02) carries the note that "Fixed-rate mortgage interest may be compounded differently in other countries, such as in Canada, where it is compounded every 6 months." The canon's consequence: a nominal annual rate must always be quoted with its **conversion frequency** ("5% nominal convertible monthly" is not "5% effective annual"), the periodic rate `i` must be derived from that pair, and the derivation must be consistent between the schedule generator (§4.1) and the accrual run — a system that generates the schedule at `5%/12` and accrues daily at `5%/365` produces a schedule that drifts away from its own accrual from the first month. That mismatch is the single most common defect this guide's invariants are designed to catch: obligation 7 of §4.7 recomputes each row's interest independently, and it will not agree.

### 6.6 "Accrued but Not Capitalised" and Its Ledger Consequence

The distinction has a precise ledger consequence, and it is the reason accountants care about a schedule generator. When interest is accrued but not capitalised: the balance sheet carries a receivable (or payable), interest income is recognised, and **principal is unchanged** — so the risk-weighted asset, the LTV, and the arrears ageing are all computed on the original principal. When interest is capitalised: principal grows, so the exposure grows, the LTV worsens, and future interest accrues on a bigger base. The two are the same economics only if the bank says so; accounting treats them differently and so does the regulator. Cross-references: non-accrual treatment and EIR mechanics are [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §6, the posting of accruals is [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md), and the provisioning consequence of a capitalised balance is [cecl_guide.md](cecl_guide.md).

### 6.7 What a Reversal Does to Accrued Interest

Reversing an accrual transaction reverses its GL pair and restores the accrued balance to the prior state — the same rule as any allocation reversal, and the reason accrual records are immutable and dated. Three cases the canon names:

1. **Reversal of an accrual posting** — accrued balance restored, income reversed, no change to principal. The run for that date must then not re-accrue it (idempotency, §6.2), or the reversal is undone by the next run.
2. **Reversal of a payment that had satisfied accrued interest** — the allocation vector is reversed (§6.7), which restores the interest-arrears bucket, and accrued interest resumes accruing from the value date. If the payment had *capitalised* interest (a moratorium capitalisation), the reversal must reverse the capitalisation too — principal returns to its earlier value and the schedule is superseded again, not edited.
3. **Reversal across a period boundary** — the period is closed, so the reversal posts an adjustment in the open period rather than reopening the closed one; the canonical wording comes from §3.6: reversal plus new posting, never an edit.

---
## 7. Rounding, Residuals and the Cent

### 7.1 Rounding Is an Algorithm, Not a Function

A rounding mode applied at one point is a function; rounding applied at a chosen point in a pipeline is an **algorithm**, because the choice of point changes the answer:

- **Round each part, then sum:** `33.33 + 33.33 + 33.33 = 99.99` for a S$100.00 total split three ways.
- **Sum, then round:** `round(100.00) = 100.00`.

Derived, 2027-01-02 — and the discrepancy is one cent, which is exactly the size of the defect that reconciles at nothing and escalates at every month-end. The canon therefore treats rounding as three named decisions per product: the **mode** (§7.2), the **grid** (§7.3), and the **point** (per accrual, per period, per posting). The interest guide's §6 owns the precision *engineering* — decimal types, no binary floats, no implicit rounding; this section owns the *allocation* of the residue that engineering creates.

### 7.2 Modes, and Where Each Is Used

| Mode | Rule at a tie | Used when | Tie example (half-up vs this mode) |
|---|---|---|---|
| **Half-up (round half away from zero)** | ≥ 0.5 rounds up | Retail customer-facing amounts; the default in most product configurations | 0.005 → **0.01** |
| **Half-even (convergent, "banker's")** | Tie goes to the even digit | Statistical and analytical systems; IEEE 754 default; systems where unbiased accumulation matters | 0.005 → **0.00**; 0.025 → **0.02** vs 0.03 |
| **Truncation (toward zero)** | Discard | Regulatory capital, some tax computations, some fee tables | Always the smaller magnitude |
| **Ceiling / floor (directed)** | Always up / always down | Minimum-charge rules, "round up to the next whole unit", credit-card statement minimums | Directed by the product rule |

Wikipedia's *Rounding* article (fetched 2027-01-02) confirms the IEEE 754 default — "This is the default rounding mode used in IEEE 754 operations for results in binary floating-point formats" — and lists the aliases of round-half-to-even (convergent, statistician's, Dutch, Gaussian, odd–even, **bankers'**) in the same sentence. It also, honestly, notes that the *name* is poorly supported by history: the origin of the term "remains more obscure" and "if this rounding method was ever a standard in banking, the evidence has proved extremely difficult to find." The canon takes the function and drops the folklore: **use half-even where unbiased accumulation matters, call it half-even, and do not justify it by an appeal to banking practice.** (The §17.2 entry records this as a claim deliberately *not* made.)

The mode is a product parameter, not a global. A bank that rounds savings interest half-up and its fees half-even is defensible; a bank that mixes modes silently is not, because the same input then reconciles differently depending on which code path ran.

### 7.3 The Grid: Currency Minor Units

Rounding happens to the **minor unit of the currency**, and the currency is a property of the account, not of the bank. Verified against the ISO 4217 active-code table (fetched 2027-01-02, the `minor unit` column of that table):

| Minor units | Currencies (verified) | Practical consequence |
|---|---|---|
| **0** | JPY (392), VND (704), KRW (410, footnoted in the table) | No fractional unit: a schedule's instalments are whole yen, any rounding produces a ¥1 residual, and a "round to the cent" policy is not merely wrong, it cannot be represented |
| **2** | SGD (702), USD (840), EUR (978), CNY (156), MYR (458), IDR (360) | The default assumption; the examples throughout this guide |
| **3** | KWD (414), BHD (048), JOD (400), OMR (512), TND (788) | The "cent" is a fils/millime: rounding to two decimals is a policy error of a factor of ten in the residual |
| **4** | CLF (990) | A fund/fomento code, not a currency in ordinary use; included to show the table is not uniformly 2 |

The canon's rule: **the rounding grid is read from the currency table at run time, never hard-coded**, and the schedule generator validates that every emitted amount has no more decimals than the currency allows. A JPY loan schedule printed with two decimals is a report of a system that will disagree with the bank's own ledger, which quantises on the currency. (A note on the source: ISO 4217 is maintained by SIX Group on behalf of ISO; the table's footnotes mark currencies with special minor-unit status, which is another reason to read the column rather than remember it.)

### 7.4 Largest-Remainder Residual Allocation

When a total must be split into integer minor units and the parts do not divide exactly, the cannon's method is **largest remainder**: floor every part to the grid, compute each part's fractional remainder, and distribute the remaining units one at a time to the parts with the largest remainders, until none remain. Ties are broken by a declared rule (earliest date first is the usual one).

The method is not a banking invention — Wikipedia's *Largest remainder method* article (fetched 2027-01-02) describes it as an apportionment (quota) method, the same mechanism as Hamilton's or Hare–Niemeyer apportionment, in which "the parties are then ranked on the basis of their fractional remainders, and the parties with the largest remainders are each allocated one additional seat until all seats have been allocated". Its home field has paradoxes; none of them apply to cent allocation, but its **tie-break** does, and a tie-break that is not specified is a non-deterministic residual.

Worked (derived, 2027-01-02): allocate **S$100.00 across 7 periods**.

```
100.00 / 7 = 14.285714...
floor each to the cent  -> 14.28 x 7 = 99.96     remainder = 0.04
remainder per period    = 0.005714... (all seven tie)
declare: ties -> earliest period first, one cent each to four periods
result: 14.29 x 4 + 14.28 x 3 = 57.16 + 42.84 = 100.00
```

The result sums to the cent and the differences are bounded by one minor unit — which is the property the sum-to-the-cent invariant (§7.5) demands and the "last period absorbs" rule (§4.3) achieves more cheaply when the total is a loan's principal rather than a fee allocation.

### 7.5 The Sum-to-the-Cent Invariant, and the Drift It Prevents

Two different tolerances are in play and they must not be confused:

- **Row and schedule tolerance: zero.** A schedule's principal sums to the borrowed amount to the cent, and its interest sums to `Σ payment − P` to the cent. No tolerance, no "within a dollar".
- **Reconciliation tolerance:** the permitted difference between two independently computed totals (the engine's accrual versus the general ledger's movement, a source system versus a target system during migration). It is a signed, configured number per account per cycle — commonly zero, with an explicit exception queue — and it is a *control*, not a rounding rule.

The reason the first tolerance must be zero is that per-accrual rounding drifts. Derived, 2027-01-02: S$50,000 at 5% on ACT/365 accrues `50000 × 0.05 / 365 = 6.849315...` per day. Rounding each day's accrual to the cent and summing 365 of them gives `6.85 × 365 = 2,500.25`, against `2,500.00` computed once on the year: **a drift of S$0.25 per account-year**, always in the same direction, always upward. Multiplied across a book of 100,000 such accounts that is S$25,000 a year of phantom income (arithmetic, derived). The canon's rule follows: **accrue at full precision and round at the posting, or accrue rounded and sweep the difference at period end; never accrue rounded and forget.** The historical warning is real — Wikipedia's *Rounding* article records the Vancouver Stock Exchange index, set to 1000.000 in 1982 and recalculated thousands of times a day with truncation, falling to about 520 after 22 months "although the market appeared to be rising", corrected to 1098.892 when the same data was recomputed without truncation.

### 7.6 Why the Order of Rounding Changes the Answer

Three orders, three answers, all on the same contract:

| Order | Computation | Result (derived) |
|---|---|---|
| Round the rate, then the amount | `i = 0.004167` (6 dp) × 50,000 | **208.35** per month |
| Full precision, round the amount | `0.05/12 = 0.00416666...` × 50,000 = 208.3333... | **208.33** per month |
| Round the total, then split | `round(Σ)` then largest remainder | equal to the cent, but a different cent from either above |

Two cents a month on one loan, and a compounding divergence over 60 periods: the first order is not "less accurate", it is a *different contract*. That is why the canon declares the periodic rate at full precision, the rounding point at the posting, and the residual rule at the last period — and why the golden test in §13.3 pins all three.

---

## 8. FX Conversion and Revaluation

### 8.1 Two Operations, Not One

The canon separates two things that are routinely conflated:

| | **Conversion** | **Revaluation** |
|---|---|---|
| What it is | An actual exchange: money changes currency | A measurement: a position is restated at a rate of a date |
| Trigger | A transaction (disbursement, payment, transfer) | A reporting date (period end, month end, EOD) |
| Rate | The **deal rate** agreed at that trade | The **closing/reference rate** of the date |
| Cash effect | Yes | No |
| Reversible | No — it is history | Yes — the next revaluation supersedes it |
| Accounting | The realised difference on the conversion | A revaluation difference, posted to a named revaluation account |

Mixing them is how a bank ends up with a "FX gain" that is actually a conversion rounding difference, or a conversion that was never revalued because it looked like a measurement.

### 8.2 Rate Sources, and Which Date's Rate

The rate is directional: a quote is **base/quote**, so `EUR/USD 1.2500` means one euro buys 1.2500 US dollars — the convention Wikipedia's *Currency pair* article states directly ("Here, EUR is the base currency and USD is the quote currency", fetched 2027-01-02). The canon therefore stores, for every conversion: the pair in the base/quote order, the rate, the **rate date**, the rate source, the multiplier or divisor applied, and the rounding applied to the result. Storing only a number is a defect — it makes the direction ambiguous and the historical amount unreproducible.

The date question has one answer per operation: **conversion uses the deal rate of the deal's own date**; **revaluation uses the closing rate of the reporting date**. Historical amounts are never restated by today's rate table. The vendor data models are explicit about the temporal pattern: rates are effective-dated rows, not overwrites ([oracle_flexcube_data_model_guide.md](oracle_flexcube_data_model_guide.md) §6.3 on date-effective parameter rows; [temenos_data_model_guide.md](temenos_data_model_guide.md) on rate schedules as data).

### 8.3 Triangulation

Where no direct quote exists for a pair, the conversion goes through a **vehicle currency**. The market reason is the dollar's role: the BIS triennial turnover table reproduced in the *Currency pair* article (fetched 2027-01-02) shows USD on one side of **88.4%** of turnover in April 2022 and **89.2%** in April 2025, EUR at 28.9% and JPY at 16.8% in 2025 — a market in which essentially every flow can be routed through USD. So the triangulation rule for a SGD→IDR conversion is `SGD → USD → IDR` at the two quoted rates, and the euro crosses are the common alternative for European pairs.

Three consequences the algorithm must own:
- **Hop count is a rounding decision.** A two-hop conversion rounds twice; a direct conversion rounds once. The difference is at most a unit or two of the minor unit, and it must be absorbed by a named rounding account rather than by the customer or by income. The canon requires the hop order to be declared per currency pair.
- **Bid/offer.** A rate source quotes two rates; which side applies depends on whether the bank is buying or selling, which depends on the direction of the conversion. A single mid rate in a core system is a policy decision that must be stated, and it is not the same as a quoted cross rate.
- **The stored rate is the rate used.** If the triangulation result is a derived cross rate, store the derived rate *and* its inputs; a derived rate recomputed later from changed inputs is a different amount.

### 8.4 Rounding a Converted Amount

Convert to the **target currency's minor units** (§7.3) — which is where the JPY 0-decimals and KWD 3-decimals facts stop being trivia and become a specification: a USD amount converted to JPY has no cents, and a USD amount converted to KWD has three decimals. The conversion rounding difference is posted to an FX rounding account, never absorbed into interest or fees, because absorbing it would corrupt a schedule that must sum to the cent (invariant §7.5).

### 8.5 Period-End Revaluation of Positions

At each reporting date, every monetary item denominated in a foreign currency is restated at the closing rate, and the difference between the old carrying amount and the restated one is a revaluation difference. The mechanics:

1. Take the position (balance or net open position) in the foreign currency, with its carrying rate.
2. Multiply by the closing rate of the reporting date.
3. Post the difference between the new and the old functional-currency amount: the asset (or liability) account moves, and the counter-entry goes to the revaluation account — a revaluation gain/loss in P&L for a trading position, or a translation reserve for a net investment, depending on the reporting framework.
4. Store the new carrying rate, so that next period's revaluation starts from it and the sequence reverses properly.

The canon's position on the *classification* of the counter-entry: it is a matter for the reporting framework (IAS 21 or local GAAP) and for finance, not for the algorithm, and this guide does not assert it as verified for any jurisdiction. What the algorithm owes is narrower and testable: **the revaluation posts to a named account, the difference is exactly the arithmetic difference, the entry is reversible, and the carrying rate is persisted.** The mechanical entry above is **(consensus)** practice; the standard-level treatment is cross-referenced to the treasury and reporting material, not claimed here.

---

## 9. Fees, Charges and Waivers

### 9.1 Fee Types

Fees are the other half of the waterfall, and the canon's taxonomy is by *how the amount is computed* rather than by what it is called:

| Type | Computation | Example | Schedule effect |
|---|---|---|---|
| **Fixed** | A constant per event or period | Monthly administration fee | A due item in a bucket, per period |
| **Proportional** | Rate × a base (principal, instalment, outstanding, limit) | 1% arrangement fee | Due at origination or over the term |
| **Tiered (slab)** | The whole base is charged at the rate of the band it falls in | "0.5% up to 10,000; 0.25% above" | One rate applies to the whole base |
| **Tiered (progressive)** | Marginal: each band's slice is charged at its own rate | Income-tax-style bands | Sum of slices |

Fineract stores fees as `m_loan_charge` rows with per-account payment attribution in `m_loan_charge_paid_by`, alongside the four allocation buckets ([fineract_database_models_guide.md](fineract_database_models_guide.md) §5, line 191). The pattern that generalises: **a charge is a due item with an identifier, a base, a computation rule, a due date and a bucket** — not a column on the loan.

### 9.2 Tiered Fees: Slab Versus Progressive

The two tiered algorithms differ by a factor that matters, and the names are used interchangeably in the market, so the canon requires the *algorithm* to be named:

On a base of **S$25,000**, with bands "0.5% on the first 10,000; 0.25% above 10,000" (derived, 2027-01-02):

| Algorithm | Computation | Fee |
|---|---|---|
| **Slab** (whole base at its band's rate) | `25,000 × 0.25%` | **62.50** |
| **Progressive** (marginal bands) | `10,000 × 0.5% + 15,000 × 0.25% = 50.00 + 37.50` | **87.50** |

S$25.00 apart on the same price list. Both are "tiered"; only one is right, and the price list usually does not say. **The canon's rule: the tier table must declare `slab` or `progressive` as a field, not as a footnote.**

### 9.3 A Fee as a Cash Flow Inside the Schedule

A fee affects the *effective* rate because it changes the cash flows the customer experiences: a 1% arrangement fee deducted from the disbursement means the customer receives 99 and repays on 100, so the EIR exceeds the nominal rate. The interest guide owns the EIR arithmetic ([interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §4, with the EIR method and the fee-inclusive worked examples; [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §6 owns the accounting). What the canon adds is the *structural* rule: a fee enters a schedule in exactly one of two ways, and they are not equivalent:

- **Paid at origination (deducted from proceeds or billed immediately)** — a cash flow at t=0; no effect on principal; raises EIR.
- **Financed (added to principal)** — principal grows, so the schedule's interest grows too; the EIR effect is the same economically but the schedule is visibly larger and the customer's total is higher. §16 keeps fees out of the base case for exactly this reason — to keep the arithmetic auditable — and treats them as a parameter in the schedule structure.

### 9.4 Does a Fee Accrue, or Book Once?

Both, and the answer is a property of the charge definition:

- **Event fees** (late, prepayment, statement) **book once**, at the event, into a due bucket.
- **Periodic fees** (monthly administration) are earned over the period they cover and may be accrued daily and billed at period end — in which case the accrual is an income accrual and the billing moves it to a receivable.
- **Origination fees** are, under effective-interest accounting, recognised over the term as an adjustment to the EIR rather than as a one-off income — an accounting policy, cross-referenced to [cecl_guide.md](cecl_guide.md) and the interest guides, not re-derived here.

The canon's requirement: **the charge definition carries an accrual flag and a recognition policy**, and the four buckets must never conflate "fee accrued" with "fee due". Conflating them is how a bank reports fee income a month early.

### 9.5 Waivers, Refunds and Reversals

Three different operations that all reduce what the customer owes, and the canon keeps them apart:

| Operation | What changes | Accounting | Allocation consequence |
|---|---|---|---|
| **Waiver** | The bucket is reduced and the reason is recorded | Write-off of a receivable against income, with an approval trail | The waterfall has less to fill; the receipt's allocation vector is unchanged |
| **Refund** | Cash is returned to the customer | A payment out, against the original credit | A new transaction, not a negative allocation |
| **Reversal** | The charge is undone as if it never was | Reverse the original posting (§6.7) | The bucket returns to its prior state exactly |

Two rules: **a waiver never nets against a receipt** (the customer's payment is allocated against what is due, then the waiver forgives what remains — netting hides both events from the audit trail), and **a reversed charge must be restorable by a re-application** if the reversal was wrong, which means the original charge record is superseded rather than deleted. The invariants: a waiver cannot reduce a bucket below zero; a refund cannot create a negative bucket; every reduction of a bucket names its cause.

---
## 10. Prepayment, Moratorium, Restructuring and Write-off

### 10.1 Partial Prepayment: Two Conventions, One Instruction

A partial prepayment is a payment to principal ahead of schedule. The customer's instruction does not say what happens next, and there are exactly two answers:

| Convention | What stays fixed | What changes | Customer outcome |
|---|---|---|---|
| **Reduce term** ("shorten") | The instalment `A` | The number of remaining periods `n'` is recomputed so the balance clears at `A` | Larger total interest saving; the end date moves earlier |
| **Reduce instalment** ("re-amortise") | The term (remaining periods) | `A' = B · i / (1 − (1+i)^(−remaining))` | Lower monthly payment; interest saving is smaller because the balance amortises more slowly |

The choice is a **contract term** and, in most markets, a customer election at the time of the payment. §16.3 takes the reduce-term convention and shows the arithmetic: after an S$1,000.00 payment on a S$40,972.25 balance the remaining instalments fall from **48 to 47** with `A` unchanged at 943.56, and the final instalment becomes a stub of **S$769.84**. The canon's rules: the default must be written into the contract; the customer must be told which one was applied; the resulting schedule is a new version (§4.6); and a prepayment fee, if any, is computed on the principal prepaid and collected as its own bucket (§5.3). Fineract's model gives the mechanism a home — `m_loan_recalculation_details` records the recalculation on a reschedule, and the schedule is "recomputed on reschedule/recalculate" ([fineract_database_models_guide.md](fineract_database_models_guide.md) §5).

### 10.2 The Full Payoff Quote

A payoff (settlement, early redemption) quote is a *sum of five components as at a value date*, and the value date is the part that makes it a quote rather than a balance:

```
payoff(value_date) = principal_outstanding_as_at(value_date)
                   + interest accrued from last payment date to value_date     (the contract's basis)
                   + prepayment penalty (contracted rate x base)
                   + fees and penalties due and unpaid
                   + breakage / funding cost, if the contract provides for it
```

The canon requires five properties of the algorithm:

**The quote is dated and expiring.** It is computed for a value date and states the window in which that value date can be honoured. A quote with no date is not a quote. **It is recomputable per diem.** Every extra day adds `principal × rate / basis`; it must be possible to show the customer that number. §16.5 does: the same payoff at 15 February 2030 is **S$24,733.79** and at 28 February 2030 is **S$24,777.31**, a difference of S$43.52 for 13 days — of which S$43.52 is accrued interest on the principal, because the penalty is a fixed 1%. **No double counting.** If the value date falls on a scheduled due date, the instalment due that day is either paid *or* included in the accrued interest — never both. **The penalty base is declared.** "1% of the principal outstanding" (the §16.5 convention) is not "1% of the amount paid" and is not "1% of the original principal"; on a 60-month loan the three differ by a factor of several. **The quote and its settlement are linked.** If settlement slips past the window, a new quote is issued; the old one is not edited.

### 10.3 Moratorium

A moratorium suspends the payment obligation for a defined period while interest continues. It has three contractual decisions, and only the first is usually discussed:

1. **What happens to the interest** — accrue and do not capitalise (it becomes arrears at the end), capitalise monthly (compounding), or accrue simply and capitalise once. §6.3 shows the difference on the §16 case: **502.80** capitalised monthly against **500.70** capitalised once, i.e. balances of 40,559.24 and 40,557.14.
2. **What happens to the term** — extend by the moratorium length (the §16 convention: 47 instalments resumed, end date moved out three months) or recompute the instalment over the original end date.
3. **What happens to penalty interest** — whether it accrues during the moratorium, and on what base. A moratorium that is silent on this accrues penalty on a growing balance, which is rarely the intent.

Mechanically the moratorium is a substitution: for each period in the window, the schedule row's payment becomes a **capitalisation event** (interest only, into principal) instead of an instalment. The loop of §4.2 needs one branch and the residual rule continues to work — the §16.4 run ends with a final instalment of S$1,381.17.

### 10.4 Restructuring

A restructuring replaces the schedule: new term, possibly new rate, possibly a suspended or reduced instalment for a period. The algorithm's one non-obvious question is **NPV neutrality**, and the canon puts it as a computation, not an opinion:

The computation is one line of present-value arithmetic: generate the new schedule (§4), discount each new cash flow at the original EIR, and compare the present value with the carrying amount — the difference is the modification gain or loss, and a material difference means the terms are a concession rather than a repricing.

Two cases, one algorithm: a **commercially neutral** renegotiation (new cash flows discount at the original EIR to the same carrying amount) is a repricing; a **concession** (they do not) is a modification loss, and the loss has to be recognised *when the terms are agreed*, not when the customer defaults — which is the crossing point into [cecl_guide.md](cecl_guide.md) (forbearance, stage 2, lifetime expected credit loss) and [risk_management_models_guide.md](risk_management_models_guide.md). The canon's structural rules: the original terms and the original schedule versions are retained (never overwritten); the new schedule is a new version with a `restructuring` reason code (§4.6); the restructured loan carries a flag that travels with it through arrears ageing and provisioning; and a *second* restructuring does not reset the flag.

### 10.5 Write-off

A write-off removes the loan from the balance sheet: `Dr Loan loss allowance / Cr Loan portfolio`, the schedule stops, and the account closes — but the **debt survives**. Three distinctions the algorithm must keep:

- **Accounting write-off versus legal write-off.** The ledger entry happens on the former; the customer still owes the money and collections continue. Post-write-off recoveries are *recovery income*, not interest income, and must not re-enter the interest accrual.
- **Write-off of capitalised interest.** If interest was capitalised into principal (§6.3, §11), the write-off removes it as principal — which is why capitalising interest on a doubtful loan is an accounting hazard, not just a revenue timing question.
- **Technical write-off versus full write-off.** Banks frequently write off in tranches; the residual principal remains on the books at a reduced carrying amount, and the schedule must reflect the reduction without pretending the loan performed.

The invariant that must survive: after a write-off, the loan's principal bucket, interest bucket, fee bucket and penalty bucket are all exactly zero, the schedule's closing balance is exactly zero, and no future period can accrue interest on the written-off amount unless the write-off was partial by explicit design.

### 10.6 Edge Cases for This Family

Prepayment before the first instalment (a full unwind: principal plus accrued interest for days, no scheduled interest); prepayment on a non-business day (the value date shifts per §3.3 and the per-diem interest follows); a prepayment amount exceeding the balance (the excess is a refund or an overpayment credit, §5.3); a moratorium requested mid-period (the part-period must be accrued, not waived); a restructuring while in arrears (arrears are cleared by the restructuring or preserved — never silently dropped); a write-off with accrued-but-unbilled interest (the accrued balance is written off too, or the write-off is wrong by that amount); prepayment on a zero-rate loan (`i = 0`: no accrued interest, and the "reduce term" convention becomes a simple division); and a payoff requested *after* the final instalment (balance zero — the answer is zero plus fees, never a negative).

---

## 11. Negative Amortization and the Caps

### 11.1 What It Is

Negative amortisation occurs when the payment is less than the interest due for the period, so the shortfall is added to the balance and the loan grows. Wikipedia's *Negative amortization* article (fetched 2027-01-02), citing the CFPB, defines it exactly this way — "whenever the loan payment for any period is less than the interest charged over that period so that the outstanding balance of the loan increases" — and notes that the shorted amount "is then added to the total amount owed to the lender", with the corporate analogue being the PIK loan. Two things follow immediately for the algorithm: **the interest is still recognised** (it was charged), and **the principal grows** in a way that a standard schedule loop cannot express — the principal column is *negative*.

### 11.2 The Algorithm

The loop is the base schedule loop of §4.2 with one branch: `interest = round(bal x i)`; `payment` is the contracted minimum (the cap, or `A`, whichever is lower); when `payment < interest` the shortfall `interest - payment` is capitalised, the principal column goes negative and the balance **grows**; otherwise the row amortises normally.

Derived on 2027-01-02 (balance S$50,000, 5%, S$150 minimum payment, monthly): month 1 interest 208.33, capitalised **58.33**, balance **50,058.33**; month 2 interest 208.58 (higher, because the balance grew), capitalised 58.58, balance 50,116.91; after twelve months the balance is **50,716.28** — up **716.28**, or 1.43%. Note the second-order effect the numbers make visible: capitalising the shortfall raises next month's interest, so the shortfall grows by S$0.25 a month. That is compounding arriving through the back door — it is the same mechanism as §6.3's moratorium, and it is why the *capitalisation frequency* (monthly vs at the end) is a term of the product, not an implementation detail.

### 11.3 Caps and Triggers

Four limits govern the product, and each has an algorithmic consequence:

| Limit | What it caps | Consequence when hit |
|---|---|---|
| **Payment cap** | How much the instalment may rise at a reset | Keeps the payment below interest → guarantees negative amortisation while the cap binds |
| **Periodic rate cap** | The rate change per reset | Bounds the interest, therefore the shortfall |
| **Life cap** | The rate over the life of the loan | Bounds total interest |
| **Negative-amortisation limit ("neg-am cap")** | The balance, usually as a percentage of the original | **Trigger**: the loan recasts — the payment is recomputed to amortise the balance over the *remaining* term |

Wikipedia's article (fetched 2027-01-02), describing US mortgage practice, puts the recast period "usually 60 months (5 years)" and the limit "usually up to a 25% increase of the amortized loan balance over the original loan amount", adding that states and lenders may offer shorter periods or lower caps but cannot exceed legislated requirements. Those figures are US-market practice and are flagged as such in §17.1 — they are not asserted as a standard. The *algorithm* is portable: on the S$50,000 / S$150-cap case above, a 125% trigger is reached in **month 154** at a balance of **S$62,559.59**, and the recast payment over the 206 remaining months of a 360-month term is **S$453.03** — three times the capped S$150.00. A recast is a new schedule version (§4.6) with its own reason code, and the customer notice is part of the algorithm's contract.

### 11.4 The Accounting and Regulatory View

Negative amortisation is where this guide's algorithms meet the provisioning and capital guides, and the canon's position is narrow and explicit:

- **Income recognition.** Interest is recognised as it accrues, and the capitalised amount becomes principal. Whether that income is ever collected is a *credit* question, and it is exactly the question IFRS 9's stage classification and non-accrual rules exist to answer — cross-referenced to [cecl_guide.md](cecl_guide.md) and to the non-accrual treatment in [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §6. A bank that recognises interest on a growing balance without regard to collectability has an accounting problem, not an arithmetic one.
- **Exposure measurement.** A growing principal is a growing exposure: LTV worsens, the risk-weighted asset grows, and an arrears-ageing definition that measures "unpaid interest" will see capitalised interest as paid principal — which is a modelling choice that must be documented. Cross-reference [basel_regulatory_capital_guide.md](basel_regulatory_capital_guide.md) and [risk_management_models_guide.md](risk_management_models_guide.md).
- **The regulatory treatment varies by jurisdiction and product, and this guide does not assert it.** The algorithm's obligations are to keep the capitalised amount visible (a separate column, or a transaction type, never merged into "principal" with no trace), to honour the trigger, and to make the recast reproducible.

---

## 12. The GL Consequence of Each Algorithm

One table, because the mechanics — the entry lifecycle, the suspense accounts, the reversals, the idempotency keys, the reconciliation — belong to [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) and [posting_rules_mechanics_guide.md](posting_rules_mechanics_guide.md), and this guide does not re-teach double entry. What it owns is the mapping from algorithm to entry, and the reconciliation risk that each mapping creates.

| # | Algorithm | Debit | Credit | Reconciliation risk if the pair is not atomic |
|---|---|---|---|---|
| 1 | Disbursement | Loan portfolio (principal) | Cash / customer account | Principal on the books with no schedule row; the account balance and the schedule disagree from day one |
| 2 | Interest accrual (§6.2) | Interest receivable | Interest income | Income recognised with no receivable, or accrual booked twice on a re-run of the daily job |
| 3 | Repayment allocation (§5) | Cash | Loan portfolio (principal) · Interest income (interest) · Fee income (fees) · Penalty income (penalties) | Sum of the four credits ≠ the debit; a bucket allocated with no GL line; portion columns stored but not posted |
| 4 | Interest capitalisation (§6.2, §10.3) | Loan portfolio (principal grows) | Interest receivable | Principal grows but the receivable is not cleared → the receivable overstates the exposure; or principal grows with no valuation-point change |
| 5 | Penalty interest accrual (§6.4) | Penalty receivable | Penalty income | Penalty accrued on a base that was already cleared by an allocation (§5.4) |
| 6 | Waiver (§9.5) | Income (or contra-income) | The bucket's receivable | Waiver posted but the bucket not reduced → the waterfall keeps filling a forgiven item |
| 7 | Reversal (§6.7) | The original credit side | The original debit side | Reversal posted but the allocation vector, schedule flag or accrual record left in place — the classic "reversed but still paid" defect |
| 8 | Prepayment to principal (§10.1) | Cash | Loan portfolio | Principal reduced, schedule not superseded → the next instalment is computed on a stale balance |
| 9 | Full payoff (§10.2) | Cash | Loan portfolio · interest income · penalty income · fee income | Loan closed with a residual balance; or accrued interest and the scheduled instalment both collected (double count) |
| 10 | FX conversion (§8.1) | Target-currency asset | Source-currency asset at the carrying rate, difference to FX gain/loss | Conversion posted at a rate other than the stored deal rate; rounding difference left in interest |
| 11 | Period-end revaluation (§8.5) | Asset (if the rate moved favourably) | Revaluation reserve / FX gain | Revaluation posted but the carrying rate not persisted → the next period reverses a difference that was never there |
| 12 | Write-off (§10.5) | Loan loss allowance | Loan portfolio (and any accrued interest) | Write-off leaves an accrued-interest receivable behind; or a post-write-off recovery is booked as interest |

Three rules that hold across the table, and are the reason it exists: **every algorithm's posting is idempotent on a key that includes the event date** (so a re-run cannot double-book); **every posting stores the inputs that produced it** — the rate, the basis, the day count, the residual, the allocation vector — because a number that cannot be re-derived cannot be audited; and **an algorithm that changes a balance must change a schedule version in the same transaction** (rows 1, 5, 10, 12, 15), because a balance and a schedule that disagree is the single most common reconciliation break in a loan book.

---
## 13. Invariants and the Golden Tests

### 13.1 The Property List

These are the properties an implementation must satisfy. They are stated so that each can be written as one assertion, and the "catches" column is the reason each exists — every one of them corresponds to a defect class that passes arithmetic unit tests.

| # | Invariant | Statement | Catches |
|---|---|---|---|
| I1 | **Sum to the cent** | `Σ principal = P` exactly; `Σ interest = Σ payment − P` exactly | Residual rule missing; rounding at the wrong point; a schedule that "almost" balances |
| I2 | **Balances never negative** | Principal outstanding, interest due, fee due, penalty due `>= 0` at every step | Over-allocation; a payment above the balance; a waiver larger than the bucket |
| I3 | **Allocation complete** | `Σ allocation = received − remainder`, remainder is 0 or an explicit overpayment | Money vanishing in the split; a partly-allocated receipt marked paid |
| I4 | **Schedule sums to principal** | The closing balance of the final row is exactly 0 and the principal column sums to the amount advanced | Off-by-one in the loop; the residual lost; a stub period double-counted |
| I5 | **Day counts add to the term** | The contractual periods' day counts sum to the contract term **under the contract's own convention** — and only the contractual periods | The 30/360 non-additivity of §3.5; pro-rating a 30/360 month; a shift that changes the count |
| I6 | **Reversals return to the prior state** | After reversing an event, every balance, bucket, schedule flag and accrual equals the pre-event value | Reversal that subtracts in forward order (§6.7); accrual not reversed; schedule not restored |
| I7 | **Idempotent re-run** | Re-running the accrual (or the schedule generation) for the same (account, date) produces no new posting | Double accrual at month-end; duplicate schedule versions; the classic batch re-run defect |
| I8 | **Determinism** | The same inputs produce the same outputs, on any host, any locale, any timezone, in any order | Floating-point dependence; locale-dependent date parsing; iteration-order dependence in the waterfall |
| I9 | **Dates are valid and monotone** | Dates strictly increase, are business days after the BDC, and respect the month-end rule | A shifted date crossing a period boundary; a holiday calendar not applied; 31 Feb |
| I10 | **No bucket is over-paid** | `allocation[i] <= due[i]` for every bucket | A receipt filling a bucket beyond what was due; a negative carry |
| I11 | **Money is conserved across schedule versions** | After a version-changing event, `principal_new = principal_old ± the event's principal effect` exactly, and `interest_new = interest_old ± the recalculated delta` | A prepayment that changes the schedule without changing the principal, or vice versa |

Notice what I5 deliberately *does not* say. It does not say "any two dates' counts add", because they do not under 30/360 US (§3.5). It says the *contractual* periods add, which is the only version of the invariant that is true.

### 13.2 Property-Based Tests

The invariants are cheap because they are *universally quantified over inputs that a test can generate*. A property-based test generates random contracts — principal, rate, term, frequency, anchor date (deliberately including month-ends, the 29th, leap days), day-count convention, BDC, rounding mode — builds the schedule, applies a random sequence of events (receipts of random size, partial and full prepayments, moratoriums, reversals), and asserts I1–I11 after each step. Shrinking then reduces a failure to the smallest contract that breaks it, which is usually the most instructive thing in the whole test suite. The canon's property test is therefore short — generate, act, assert, shrink — and it is the only test in the suite that will ever find the month-end clamp.

Two practical points. **Generate the conventions, not just the numbers.** A generator that only produces `50,000 / 5% / 60` will never find the month-end clamp, the leap day or the 30/360 split — the inputs that break systems are dates, not amounts. **Generate the event *sequence*, not just single events.** Most of the defects in this canon live in the second event (a prepayment after a moratorium, a reversal after a partial payment), not in the first.

### 13.3 A Golden Test File

Property tests prove the invariants hold for the contracts the generator thinks of; **golden tests pin the exact values of contracts that a real dispute will be about**. The canon's golden file is a versioned, reviewed artefact in the repository — one row per case, dated, with the source of the expectation:

```yaml
# golden/core_financial_algorithms_guide.yaml   reviewed 2027-01-02
# tolerance is 0 for all money fields; it exists only for informational fields
- id: cymbal-retail-sgd-50k-5pct-60m
  contract: {principal: "50000.00", rate: "0.05", periodic_rate: "nominal/12",
             n: 60, anchor: "2027-01-31", eomc: "EOM", bdc: "modified-following",
             rounding: "half-up", residual: "last-period"}
  expect:  {annuity: "943.56", first_interest: "208.33", first_principal: "735.23",
            last_interest: "3.92", last_principal: "939.75", last_payment: "943.67",
            sum_principal: "50000.00", sum_interest: "6613.71"}
```

Three rules for the file: **it is dated and reviewed** (a change to a golden expectation is a change to a contract, and it needs a reviewer who knows why); **the tolerance field is zero for money** (a tolerance on a money field is a policy that says "we do not know", and it must be justified in writing); and **it is never auto-regenerated from the system under test** — a golden file that the system can rewrite is a test of the system's consistency with itself, not a test of its correctness. The values in the sample above are the derived values of §16, so the file and the worked example cannot drift apart without one of them failing.

### 13.5 ACTUS as an Open Specification of Contract Algorithms

ACTUS is the closest thing the industry has to an external canon, and it is worth being precise about what it is. The foundation's own description (actusfrf.org, fetched 2027-01-02): "ACTUS — the Algorithmic Contract Types Unified Standards — is a global initiative to bring clarity, consistency, and precision to the way financial contracts are represented and analyzed", turning "financial agreements into algorithms that computers can process, simulate, and analyze reliably". The technical specification, per the same site's documentation page, "unambiguously defines the logic embedded in legal financial agreements according to which contract terms are mapped to a schedule of future contractual obligations (contract events)", with a reference implementation in Java released under the ACTUS Core License (a FOSS licence, with registration requested for regulatory purposes).

**The contract-type count, verified rather than remembered:** the published taxonomy file (`actus-dictionary-taxonomy.json` in the `actusfrf/actus-dictionary` repository, fetched 2027-01-02) contains **32 contract types** in version 1.4 dated 2023-12-08, distributed as **13 Basic, 15 Combined, 4 Credit Enhancement**. Two of them are this guide's subject matter:

| Type | Acronym | Coverage (from the taxonomy file) |
|---|---|---|
| Annuity | **ANN** | "Classical level payment mortgages, leasing contracts etc." |
| Principal at Maturity | **PAM** | "All kind of bonds, term deposits, bullet loans and mortgages etc." |

The taxonomy defines 32 contract types; a bank's loan book is largely ANN and PAM plus a handful of the others (the same file carries the Linear Amortizer `LAM`, the Negative Amortizer `NAM`, and their exotic step-up variants `LAX`, `NAX`, `ANX`, alongside the stock, commodity and swap types that make up the rest). ACTUS is also the source of the two enums this guide leaned on in §3 — its BDC values (NOS, SCF, SCMF, CSF, CSMF, SCP, SCMP, CSP) and its month-end rule (SD, EOM) are published in the same dictionary, which is why citing them is cheap and asserting them without a citation would not be. Two honest limits: ACTUS specifies *contract logic*, not *ledger postings* — it tells you the cash flows, not the journal entries; and the specification is a specification, not a certification: a bank that says "we are ACTUS-compliant" is making a claim to be tested, not a fact to be relied on.

### 13.6 The Testing Discipline Around the Canon

The canon's tests are a special case of two disciplines the repository already documents: [../technology/testable_code_guide.md](../technology/testable_code_guide.md) for what makes code testable in the first place — the algorithm object of §2.3 is the testable seam, because its inputs and outputs are declared — and [../technology/risk_based_testing_guide.md](../technology/risk_based_testing_guide.md) for concentrating the tests where the risk is. In the canon the risk is concentrated in exactly the places the gap analysis of §1.1 found empty: the conventions, the residual, the order, the reversal. A test suite that covers 90% of the code and none of those five things has covered the wrong 90%.

---

## 14. Vendor Variation and the Conformance Question

### 14.1 Same Algorithm, Different Names

The first practical obstacle to comparing two core systems is vocabulary. The same algorithm appears under a different label in almost every product, and the "same" label often means a different algorithm:

| Concept (this guide) | Other names in the market | The disambiguation question |
|---|---|---|
| Repayment allocation waterfall | "payment allocation", "repayment order", "processing strategy", "amount application" | Which buckets, in which order, and is the vector persisted? |
| Processing strategy | "allocation strategy", "repayment plan", "priority scheme" | Is it per product, per account, or per transaction? |
| Capitalisation | "capitalization", "compounding", "interest retention" | Monthly or at the end? Does the term extend? |
| Moratorium | "payment holiday", "deferral", "grace period", "forbearance" | Does interest accrue, capitalise, or become arrears? |
| Modified following | "MF", "modified business day" | And shift-then-calculate, or calculate-then-shift? |

None of these names is wrong; all of them are insufficient. The canon's answer is not a glossary but a *question*: the RFP in §14.3 asks for the algorithm, not the label.

### 14.2 Fineract as the Worked Case

Fineract is the one implementation whose model this repository has already verified, so it is the reference point — cited, not re-derived. Three facts from [fineract_database_models_guide.md](fineract_database_models_guide.md):

- **Allocation strategies are reference data, not code.** `ref_loan_transaction_processing_strategy` holds the strategies (the repository's guide describes them as "the repayment allocation strategies: FIFO, weighted-average, etc." at §2, line 116, and at §5, line 312); the loan row carries the choice via `loan_transaction_processing_strategy_id` with a verified foreign key (§5, line 293). **What this pattern buys:** the strategy is a product parameter, snapshotted per loan, and the allocation is auditable per transaction.
- **The allocation vector is persisted.** The four `_portion_derived` columns — principal, interest, fees, penalties — record how each repayment was split (§5, line 312). **What this pattern buys:** the reversal in §6.7, and a statement that can be regenerated without recomputation.
- **The schedule is a stored table.** `m_loan_repayment_schedule` holds one row per instalment (due date, principal/interest/fee/penalty due and paid, completed flag), "generated at origination from terms + processing strategy; recomputed on reschedule/recalculate" (§5, line 191). **What this pattern buys:** §4.6's versioned artefact, and a reconciliation key between the ledger and the schedule.

What the Fineract model does **not** settle, and where this guide's canon is deliberately stricter: the exact bucket order per strategy id is version-dependent and must be read from the installed release rather than assumed; the residual rule is an implementation detail to be tested rather than a documented contract; and the four buckets do not include an explicit "accrued but not yet billed" interest bucket — a distinction the §5.4 trace needs. Those three gaps are exactly the sort of thing a conformance suite exists to find.

### 14.3 The RFP Questions

Ask these in writing, require a written answer, and treat "standard" as a non-answer. They are ordered by the invariant they protect.

**Dates and conventions (§3)**
1. Which business-day conventions do you support, and can they be set per product? Per account?
2. Do you shift the date before or after the accrual calculation (`SC` or `CS`)?
3. Which month-end rule, and what happens to an anchor on the 29th, 30th or 31st in February?
4. Which day-count convention applies to (a) instalment interest, (b) broken-period interest, (c) penalty interest, (d) settlement?
5. Are the periodic rate and its conversion frequency stored on the account, or derived at run time?

**Schedule (§4)**
6. Is `A` rounded before the loop, and what is the residual rule? What is the largest residual your system will produce, and is it disclosed?
7. Is the schedule stored with a version and a reason code? Can a superseded version be retrieved?
8. What are your stub-period rules for a term that does not divide by the frequency?

**Allocation (§5)**
9. What is the bucket order, exactly, and is it configurable? Is "accrued but not due" interest a bucket?
10. Is the allocation vector persisted per transaction? Can a reversal restore the prior state exactly?
11. What happens to an overpayment — which account does the remainder go to?

**Capitalisation and rounding (§6, §7)**
12. Is interest capitalised monthly or at the end of a moratorium? Does the term extend or the instalment recalculate?
13. Rounding: mode, grid source (is it read from ISO 4217 at run time?), rounding point, largest-remainder tie-break.

**Events (§10, §11)**
14. Partial prepayment: which convention is the default, and can the customer elect the other?
15. Payoff quote: is it dated and expiring? Does it recompute per diem? What is the penalty base?
16. Negative amortisation: what are the caps, the trigger, and the recast algorithm? Is the capitalised amount distinguishable from principal advanced?
17. Write-off: does it close the schedule? Are post-write-off recoveries isolated from interest?

Seventeen questions. A vendor that answers all seventeen in writing, with a sample schedule to the cent, is a vendor whose behaviour is *specified*; a vendor that answers "yes, we support that" to all twenty has told you nothing. That is the conformance question in one sentence.

### 14.4 The Conformance Test Suite Idea

The golden file of §13.3 is not only a regression test for the bank's own engine — it is a **procurement instrument**. The proposal:

1. The bank publishes its canon (this document) and a golden file of, say, sixteen contracts with expected schedules to the cent.
2. Each vendor runs the file against its own system — in a sandbox, on the same input terms — and returns its schedules.
3. The differences are the evaluation: not "do you support amortisation" but "your 30/360 February is S$16.55 higher than ours; why?"
4. The residual disagreements are recorded in a **conformance matrix**, one row per invariant (§13.1) per vendor, with a decision on each: accept (our canon was wrong), require (vendor defect), or arbitrate (contract term).

The idea has three properties that make it more useful than a capabilities questionnaire: it is **cheap** (a sandbox and a CSV), it is **falsifiable** (the expected values are numbers, not adjectives), and it **survives the relationship** — the same file becomes the migration acceptance criterion and the parallel-run reconciliation target (§15). The one thing it must not become is a test of the vendor's willingness to change: a vendor whose convention differs legitimately (because its home market's contract law differs) should answer "here is our convention and here is why", not be marked down for it. Which is the subject of the next section.

---
## 15. The Case Against, and the Case For It

Both cases are put at full strength. No verdict is delivered, because the verdict depends on facts the guide does not have: the size of the book, the number of vendors in play, whether a migration is live, and whether the bank has the discipline to test what it specifies.

### 15.1 The Case Against

**A1 — It is commodity arithmetic.** The canon describes four formulas and a loop, taught in every finance syllabus and implemented in every core banking system since the 1980s. The annuity equation is on Wikipedia. The waterfall is a `for` loop. Writing a document that calls this "the algorithm canon" risks mistaking the difficulty of *specifying* something for the difficulty of *doing* it, and the value a bank gets from the exercise is close to zero because the mathematics was never the hard part. A canon that tells an engineer that the payment is `P·i/(1−(1+i)^−n)` has told them something they learned before their first interview.

**A2 — The vendor's product is configuration surface and audit trail, not maths.** What a bank buys when it licenses a core system is not the amortisation loop: it is the product configuration screen that lets a product manager define a fee schedule without a release; the twenty years of edge cases that a vendor has already fixed and a bank would rediscover; the audit trail and the maker-checker that an auditor accepts; the regulatory reports that come out of the same engine; the interface to the payment rails; the support contract; the certification. A canon of algorithms describes perhaps five per cent of that product and none of its maintenance. Optimising the five per cent is a distraction from the ninety-five, and a document that implies otherwise misleads the buyer.

**A3 — A bank should buy conformance, not build a canon.** The market already offers the alternative: choose the vendor with the largest installed base in your jurisdiction, accept its conventions, and write "as per the system" into the product terms — which is what most of the market does. The cost of the canon is not the writing; it is the permanent institution: a standard that must be maintained as regulations change, staffed by someone who understands it, reconciled against every vendor upgrade, and defended in every procurement. A bank with three core systems and four lending products does not need a canon; it needs a vendor with a road map.

**A4 — A written canon nobody executes is worse than none.** This is the strongest form of the argument and it is not about arithmetic at all. A document creates the *appearance* of control: the auditor sees a defined convention, the regulator sees a documented methodology, the project board sees a deliverable. If the code does something else — and it will, in the corners: the residual on the moratorium case, the reversal of a payment that had capitalised interest, the 30/360 split — then the canon has converted a visible gap into an invisible one. It is worse than no canon, because with no canon at least the question is open. A canon is a liability unless someone owns the reconciliation between the document and the executable, every release.

**A5 — A homegrown "reference implementation" becomes a second ledger.** The moment a bank writes code to check its vendor, someone will use it: first for the reconciliation report, then for one product's month-end, then for the migration cut-over, and then a regulator or an auditor asks which system is authoritative. The bank now has two sets of numbers, two schedules, two definitions of arrears, and a reconciliation problem it invented. The cure has become the disease. The only safe form of a reference implementation is one that is never a system of record — and organisations are very bad at keeping code out of production once it exists.

### 15.2 The Case For

**F1 — The losses live in the conventions.** The arithmetic in this guide is not decorative: S$16.55 on a single February month on a single S$50,000 loan (§3.5); S$437.61 of residual in the final instalment after a moratorium (§4.3); S$0.25 per account-year of rounding drift, or S$25,000 a year on 100,000 accounts (§7.5); S$2.10 on one moratorium from a capitalisation-frequency convention (§6.3); S$25.00 on one tiered fee from a slab-versus-progressive ambiguity (§9.2). None of these is a rounding curiosity. Each is a decision that a contract, a product or a system has made — usually without anyone naming it. A bank cannot test what it has not specified, and it cannot argue a dispute about a convention it never recorded.

**F2 — The invariants are cheap tests.** Eleven invariants, each a one-line assertion (§13.1); a property-based test that generates dates, not amounts (§13.2); a golden file of dated cases and zero tolerance on money (§13.3). The cost of writing them is days. The defects they catch — double accrual on a re-run, a reversal that restores the wrong state, a balance that disagrees with its schedule, a residual lost in a stub period — are the defects that unit tests of the arithmetic pass straight through, because each unit of the arithmetic is correct and the composition is wrong. This is the cheapest insurance in the whole lending stack.

**F3 — The canon is what lets a bank compare two vendors and survive a migration.** A migration is where conventions collide: the target system's defaults are not the source system's, the differences are discovered in parallel run, and each one costs a decision, a test, a restatement or a write-off. The conformance file of §14.4 turns "the two systems disagree" into "these four contracts differ, here is the cent and here is why", which is the difference between a migration that has an acceptance criterion and one that has a cut-over date. And the same artefact is what lets a procurement compare vendors on behaviour rather than on adjectives.

**F4 — The canon is an organisational artefact, not a mathematical one.** Its value is not the formulas; it is the naming. "We allocate penalty, then fee, then interest, then principal" is a sentence that can be put in a contract, a product paper, a disclosure, a configuration screen and a test. "We use the standard waterfall" is not. The canon's real product is a set of sentences that a bank can own, and the ownership is the point — §15.1's A4 is right that an unowned canon is a liability, and the response is not to avoid writing it but to name the owner.

**F5 — The alternative is a canon nobody has read.** Without a written canon the de facto canon is the vendor's default: a set of conventions chosen for a different market, in a different decade, by someone who is not in the room. That is still a canon. It is just one that no one at the bank can state, defend, change or test.

---

## 16. A Cymbal Bank Worked Example: The Canon End to End

**Cymbal Bank** is fictional, the contract below is illustrative, and **every number in this section is this guide's own arithmetic** — computed 2027-01-02 with Python `Decimal` at `ROUND_HALF_UP` to the cent. Nothing here is "verified" against an external source, and nothing here should be read as a Cymbal Bank product. The example exists to exercise every algorithm in the canon on one contract and to show the arithmetic to the cent.

### 16.1 The Contract and the Conventions It Declares

Cymbal Bank, Singapore-incorporated, retail term loan in SGD. The contract's declared terms — every one of them a *decision* of §3.7, not a default:

| Term | Value | Why this value |
|---|---|---|
| Principal | **S$50,000.00**, disbursed 31 Jan 2027 | the contract date is a Sunday; an anchor is a date, not a payment (§3.4) |
| Rate | **5.00% p.a. nominal, convertible monthly**; `i = 0.05/12` | the periodic-rate convention is declared (§4.1) |
| Instalments | **60 monthly**, EOM dating, modified following, weekend-only calendar | exercises the month-end clamp and the leap day (§16.6) |
| Day count | 1/12 of a year per monthly instalment; **ACT/365 Fixed** for broken-period and settlement interest | the two-basis pattern of §6.5, declared rather than assumed |
| Rounding | half-up, to the cent, `A` rounded **before** the loop | §7.2, §7.5 |
| Residual | last period absorbs | §4.3 |
| Allocation | penalty → fees → interest due → interest accrued → principal; due-date order | §5.1, §5.2 |
| Prepayment | reduce term (instalment unchanged) | §10.1 |
| Moratorium | interest capitalised monthly; term extends | §6.3, §10.3 |
| Payoff penalty | 1% of principal outstanding | §10.2 |

### 16.2 The Base Schedule: the Level Payment, the First and Last Splits, the Residual

```
A = 50,000 x (0.05/12) / (1 - (1 + 0.05/12)^-60)
  = 50,000 x 0.004166666... / (1 - 0.779206...)
  = 943.5616822005466...            -> A = 943.56 (half-up, to the cent)
```

| # | Due date | Note | Interest | Principal | Payment | Balance |
|---|---|---|---|---|---|---|
| 1 | 28 Feb 2027 | Sunday → **observed 26 Feb 2027** (modified following) | **208.33** | **735.23** | 943.56 | **49,264.77** |
| 2 | 31 Mar 2027 | Wednesday | 205.27 | 738.29 | 943.56 | 48,526.48 |
| 3 | 30 Apr 2027 | Friday | 202.19 | 741.37 | 943.56 | 47,785.11 |
| 12 | 31 Jan 2028 | Monday | 173.92 | 769.64 | 943.56 | **40,972.25** |
| … | | | | | | |
| 59 | 31 Dec 2031 | Wednesday | 7.81 | 935.75 | 943.56 | 939.75 |
| 60 | 31 Jan 2032 | Saturday, month-end → observed 30 Jan 2032 | **3.92** | **939.75** | **943.67** | **0.00** |
| | | **Totals** | **6,613.71** | **50,000.00** | **56,613.71** | |

The arithmetic of the first row: `50,000.00 × 0.00416666... = 208.3333...` → **208.33**; `943.56 − 208.33 = 735.23`; `50,000.00 − 735.23 = 49,264.77`. The arithmetic of the last: `939.75 × 0.00416666... = 3.9156...` → **3.92**; the final principal is the remaining balance by rule, so the final payment is `939.75 + 3.92 = 943.67` — a **residual of +S$0.11** against the contractual 943.56. The residual is not an error; it is the price of a level payment rounded to the cent. Note also `60 × 943.56 = 56,613.60`: the contractual level-payment total is eleven cents below the schedule total, and the eleven cents are exactly the residual.

### 16.3 The S$1,000 Partial Payment, Value 15 February 2028

The customer pays **S$1,000.00** on 15 February 2028 (a Tuesday), value-dated the same day — inside month 13, between the instalments due 31 January 2028 and 29 February 2028. The waterfall of §5 applies in its full form; buckets 1 and 2 are empty, and saying so is part of the trace:

| # | Bucket | Due / accrued | Allocated | Remaining |
|---|---|---|---|---|
| 1 | Penalty | 0.00 | 0.00 | 1,000.00 |
| 2 | Fees | 0.00 | 0.00 | 1,000.00 |
| 3 | Interest due (billed, unpaid) | 0.00 | 0.00 | 1,000.00 |
| 4 | Interest accrued 31 Jan → 15 Feb (15 days, ACT/365) | **84.19** | **84.19** | 915.81 |
| 5 | Principal | — | **915.81** | 0.00 |

`40,972.25 × 0.05 × 15/365 = 84.1876...` → **84.19**; `1,000.00 − 84.19 = 915.81`; `40,972.25 − 915.81 =` **40,056.44**. Under the reduce-term convention (§10.1) the schedule is superseded: 47 instalments remain at `A = 943.56`, the end date is unchanged at 31 January 2032, and the final instalment becomes a stub of **S$769.84** (`766.65` principal + `3.19` interest). The regenerated schedule's principal sums to **40,056.44** and its interest to **4,117.16** — obligations 1 and 2 of §4.7, met on a *recalculated* schedule and not only on the original. One instalment of 48 was removed by a principal payment of S$915.81; that is the reduce-term convention made visible.

### 16.4 A Three-Month Moratorium with Capitalisation

The customer is granted a moratorium: no instalment is paid on any of the four due dates that fall inside the window — **29 February, 31 March, 30 April and 31 May 2028** — and interest is capitalised at the three month-ends shown below (§6.3, §10.3). The count reconciles with what follows: the 47 instalments remaining are re-dated to resume on 30 June 2028, so the term extends three months to 30 April 2032.

| Date | Opening balance | Interest (`× 0.05/12`) | Balance |
|---|---|---|---|
| 31 Mar 2028 | 40,056.44 | **166.90** | **40,223.34** |
| 30 Apr 2028 | 40,223.34 | **167.60** | **40,390.94** |
| 31 May 2028 | 40,390.94 | **168.30** | **40,559.24** |

Total capitalised **502.80**. The alternative convention — accrue simply and capitalise once at the end — gives `166.90 × 3 = 500.70` and a balance of **40,557.14**: **S$2.10 less**, and the whole of that S$2.10 is the compounding of the capitalised interest. The schedule resumes on 30 June 2028 with 47 instalments at the unchanged 943.56, the first of which is `169.00` interest and `774.56` principal. Because the capitalised balance is higher than a 47-instalment schedule at 943.56 can clear, the final instalment absorbs the difference: **S$1,381.17** (`5.73` interest + `1,375.44` principal) on **30 April 2032** — a residual of **+S$437.61**, and the term has moved out by exactly the three moratorium months. The lesson is §4.3's: the residual rule does not hold the residual at a cent; it holds the *identity*.

### 16.5 The Full Payoff Quote in Month 37

Month 37 of the original calendar is **28 February 2030**. A quote is requested on 10 February 2030 for value **15 February 2030**, with a quote window to the scheduled date. The last instalment paid was on 31 January 2030 (the 20th of the resumed schedule): interest 105.32, principal 838.24, leaving **S$24,439.18** of principal.

```
principal outstanding                          24,439.18
interest accrued 31 Jan -> 15 Feb (15 days)        50.22   = 24,439.18 x 0.05 x 15/365
prepayment penalty 1% of principal                244.39   = 24,439.18 x 0.01
fees and penalties due unpaid                       0.00
                                                ---------
TOTAL PAYOFF, value 15 Feb 2030                24,733.79
```

If settlement slips to the scheduled date, **28 February 2030**, the accrued interest is 28 days: `24,439.18 × 0.05 × 28/365 = 93.7391...` → **93.74**, and the total is **S$24,777.31**. The difference for 13 days is **S$43.52**, which is 13 × `3.35` per diem (`24,439.18 × 0.05/365 = 3.3478...`) — the penalty is unchanged because it is a percentage of principal, not of the amount paid. This is §10.2's requirement in numbers: a dated, expiring, per-diem-recomputable quote.

### 16.6 The Leap-Day and February Month-End Case

The dates in §16.2 are produced by the §3.2 pipeline with EOM dating; the interesting ones:

| k | Date | What the pipeline did |
|---|---|---|
| 1 | 28 Feb 2027 | 31 Jan + 1M clamps to **28** (February 2027 has 28 days); modified following then moves Sunday 28 Feb back to **Friday 26 Feb 2027** because 1 March is a new month |
| 12 | 31 Jan 2028 | no clamp — January has 31 days |
| 13 | **29 Feb 2028** | the anchor day exists again: **leap day**, no clamp, and it is a Tuesday |
| 60 | 31 Jan 2032 | Saturday → observed 30 Jan 2032, still January |

The monetary consequence of the leap day depends entirely on the declared convention, which is the point of §3.5. Under this contract's monthly 1/12 convention, the 29 February 2028 instalment's interest is `balance × 0.05/12` and nothing else; the extra day changes no amount. Under an ACT/365 contract, the same instalment would carry the 29 days' interest, and the *February 2027* instalment would carry 28 days: on the opening balance of S$50,000 that is **208.33** under 30/360, **191.78** under ACT/365 for 28 days and **212.33** for 31 days — the S$16.55 swing of §3.5. Two contracts, same principal, same rate, same customer, different money: the canon's whole subject in one table.

### 16.7 What Is Illustrative and What Is Derived

- **Illustrative:** Cymbal Bank, the borrower, the contract terms, the dates of the events, the weekend-only calendar (no Singapore public holiday calendar was fetched — §17.2), and the choice of conventions. The contract was *designed* to exercise the canon, so its conventions are pedagogically convenient rather than commercially typical.
- **Derived:** every amount, every split, every balance, every total, every day count, every weekday. Computed 2027-01-02 in Python with `Decimal` and `ROUND_HALF_UP`; reproduced here to the cent; cross-checked by the identity checks of §4.7. The one thing these numbers are not is *reconciled to any real system*, and no claim of independent verification attaches to them.

---
## 17. The Claims Audit

### 17.1 Claims Audit: Verified, Flagged, Rejected

Everything this guide asserts about the outside world, with its source and the date it was retrieved (all 2027-01-02). "Verified" means the claim was read at the cited source during this pass. "Derived" means it is this guide's own arithmetic (Python `Decimal`, `ROUND_HALF_UP`) and carries no external authority. "Inherited" means it is cited from a sibling guide in this repository and was not re-verified at the primary source during this pass.

| # | Claim | Status | Source (fetched 2027-01-02 unless noted) |
|---|---|---|---|
| 1 | The four business-day conventions plus "no shift", and the modified-following rule ("shift to the next following business day if this falls in the same month… otherwise the most recent preceding business day") | ✅ **Verified** | ACTUS data dictionary, `actus-dictionary-terms.json`, field `businessDayConvention` (fetched 2027-01-02) |
| 2 | Shift-calculate (SC) versus calculate-shift (CS), and that it changes accruals | ✅ **Verified** | Same, the `description` of `businessDayConvention` |
| 3 | The BDC enum has 8 values (NOS, SCF, SCMF, CSF, CSMF, SCP, SCMP, CSP), and option 8 duplicates the acronym `SCMP` | ✅ **Verified** — the duplicate is an erratum in the published dictionary | Same |
| 4 | BDC does not affect non-cyclical dates (PRD, MD, TD, IPCED) | ✅ **Verified** | Same |
| 5 | Month-end rule: SD vs EOM; an anchor of 30 April plus one month is 31 May under EOM and 30 May under SD | ✅ **Verified** | Same, field `endOfMonthConvention` |
| 6 | ISO 4217 minor units: JPY 0, VND 0, KRW 0 (footnoted), SGD/USD/EUR/CNY/MYR/IDR 2, KWD/BHD/JOD/OMR/TND 3, CLF 4 | ✅ **Verified** | Wikipedia, *ISO 4217*, active-code table, `minor unit` column |
| 7 | Annuity formula, and `A = P/n` when `i = 0` | ✅ **Verified** | Wikipedia, *Amortization calculator*, "The formula" |
| 8 | Converting an annual rate to a monthly rate is not simply dividing by 12 unless the rate is on an APR basis | ✅ **Verified** | Same |
| 9 | Round-half-to-even is the IEEE 754 default; aliases include "bankers' rounding" | ✅ **Verified** | Wikipedia, *Rounding*, "Rounding half to even" |
| 10 | The origin of the term "bankers' rounding" is obscure and evidence of it as a banking standard is hard to find | ✅ **Verified** — and it is why this guide does not use the name as a justification | Same, "Rounding half to even" section |
| 11 | The Vancouver Stock Exchange index example: set at 1000.000 in 1982, truncated thousands of times daily, fell to ~520 in 22 months, corrected to 1098.892 | ✅ **Verified** | Same, "Directed rounding to an integer" |
| 12 | Largest remainder is a quota/apportionment method (Hare quota): floor the entitlement, rank by remainder, allocate the leftover seats to the largest remainders | ✅ **Verified** | Wikipedia, *Largest remainder method*, "Method" |
| 13 | A currency quote is base/quote: `EUR/USD 1.2500` means one euro buys 1.2500 dollars | ✅ **Verified** | Wikipedia, *Currency pair*, "Syntax and quotation" |
| 14 | USD appears on one side of 88.4% (April 2022) and 89.2% (April 2025) of global FX turnover; EUR 28.9% and JPY 16.8% in 2025 | ✅ **Verified** — BIS Triennial Survey as reproduced in the article | Wikipedia, *Currency pair*, "Base currency" table (BIS source) |
| 15 | Negative amortisation: payment below the period's interest, shortfall added to the balance; PIK loans as the corporate analogue | ✅ **Verified** — Wikipedia cites the CFPB | Wikipedia, *Negative amortization* |
| 16 | "Value date" has three senses: the date value is determined, the date an entry is effective in accounting, the delivery date of funds | ✅ **Verified** | Wikipedia, *Value date* |
| 17 | ACTUS is "the Algorithmic Contract Types Unified Standards", turning financial agreements into algorithms a computer can process | ✅ **Verified** (quoted) | actusfrf.org home page (fetched 2027-01-02) |
| 18 | The ACTUS technical specification maps contract terms to a schedule of contract events; the reference implementation is Java under the ACTUS Core License, with registration requested | ✅ **Verified** (quoted) | actusfrf.org/techspecs (fetched 2027-01-02) |
| 19 | ACTUS taxonomy has **32 contract types** (v1.4, dated 2023-12-08): 13 Basic, 15 Combined, 4 Credit Enhancement; ANN = "Classical level payment mortgages, leasing contracts etc."; PAM = "All kind of bonds, term deposits, bullet loans and mortgages etc." | ✅ **Verified** — counted from the file, not from memory | `actus-dictionary-taxonomy.json`, actusfrf/actus-dictionary (fetched 2027-01-02) |
| 20 | Compounding frequency varies by jurisdiction — Canadian fixed-rate mortgages compounded semi-annually | ⚠️ **Verified but weak** — a note in a US-centric article, no primary source | Wikipedia, *Fixed-rate mortgage*, "Pricing" |
| 21 | Fineract: processing strategies in `ref_loan_transaction_processing_strategy` (FIFO, weighted-average, early repayment); four `_portion_derived` bucket columns; `amortization_method_enum` / `interest_method_enum` / `loan_transaction_processing_strategy_id`; `m_loan_repayment_schedule` recomputed on reschedule; `is_reversed` soft delete | ✅ **Inherited** from this repository | [fineract_database_models_guide.md](fineract_database_models_guide.md) §2 (line 116), §5 (lines 191, 293, 312, 320) |
| 22 | FLEXCUBE two-date transaction model and maker-checker authorisation | ✅ **Inherited** from this repository | [oracle_flexcube_data_model_guide.md](oracle_flexcube_data_model_guide.md) §5.4 |
| 23 | The gap counts of §1.1 (748 files; 181 in banking/; the five `wc -l` figures; the zero-hit greps) | ✅ **Verified by re-running the probes**, 2027-01-02 | this repository |
| 24 | "Last period absorbs" as the dominant practice; no market default for the four penalty-interest terms; a missing FX guide in the repo | ⚠️ **Flagged as consensus** — engineering judgement, not a documented standard | — |
| 25 | Every number in §16 (the annuity, splits, residual, allocation, moratorium, payoff, dates, weekdays) | ✅ **Derived** — own arithmetic, 2027-01-02 | this guide |

**Rejected as claims (recorded so they are not repeated):**

| Rejected claim | Why |
|---|---|
| "Bankers' rounding is the standard in banking" | The Wikipedia article states the opposite: the origin of the term is obscure and evidence of banking use as a standard is "extremely difficult to find". The function is real (IEEE 754 default); the folklore is not evidence. |
| "The corpus has 602 markdown files" | That is the output of `ls **/*.md` without `globstar`. The recursive count is **748** (`find . -name '*.md' -not -path './.git/*'`), which matches the dispatcher's figure. Recorded as a rejected probe. |
| "The ACTUS reference implementation covers all 32 contract types" | The taxonomy *defines* 32; per-release implementation coverage was not verified. The guide says "the taxonomy defines 32", not that any implementation covers them. |
| Any claim about Temenos, Finastra or Oracle FLEXCUBE internal schedule or allocation behaviour | No vendor documentation was retrieved this pass; the repository's vendor guides were cited instead. |

### 17.2 What Could Not Be Verified

Honest entries, in the order of how much they matter to the guide:

1. **ISDA's day-count definitions (ISDA 2006 Definitions, §4.16 family).** The definitions are licensed material and could not be opened during this pass; the guide therefore cites the day-count *conventions* through [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §3, which cites ISDA 2006 §4.16 and ICMA Rule 251, and reproduces no ISDA wording. Any reader who needs the exact contractual text must obtain the Definitions from ISDA. This guide makes no claim that its summary of the 30/360 adjustments matches the current published wording.
2. **Fineract's exact bucket order per processing-strategy id, per release.** The material in §5.2, §5.4 and §14.2 is cited from this repository's [fineract_database_models_guide.md](fineract_database_models_guide.md), not re-derived from Fineract's source or its API documentation during this pass. The set of strategies and their ordering is described there as version-dependent, and that caveat is reproduced rather than resolved. A bank implementing or migrating must read the installed release's `ref_loan_transaction_processing_strategy` rows and its strategy classes.
3. **The Singapore public holiday calendar.** The example calendar in §16 is weekend-only. No holiday calendar for 2027–2032 was fetched, so the observed dates 26 February 2027 and 30 January 2032 would move if a Singapore public holiday intervened; the *interest* amounts are unaffected under the monthly convention, and the *dates* would be.
4. **Vendor behaviour.** No public documentation from Temenos, Finastra or Oracle FLEXCUBE was obtained this pass. §14.3's twenty questions are offered as questions precisely because the guide cannot answer them for any vendor, and §14.2's Fineract material is a citation to this repository's own guide, not an independent verification.
5. **Any statutory or regulatory position** on penalty-interest compounding, negative-amortisation caps, residual disclosure, or the treatment of forbearance. None was verified in any jurisdiction. The references to [cecl_guide.md](cecl_guide.md), [basel_regulatory_capital_guide.md](basel_regulatory_capital_guide.md) and [risk_management_models_guide.md](risk_management_models_guide.md) are for the *framework*, not for a legal conclusion.
6. **No dedicated FX guide exists in this repository** — `ls banking/ | grep -Ei 'fx|foreign|currency'` at 2027-01-02 returns no FX or multi-currency guide (treasury_alm_guide.md is the nearest neighbour). §8 therefore cross-references treasury and the posting guides and marks its accounting mechanics as consensus. A dedicated FX and multi-currency guide is the clearest remaining gap this guide's own boundary exposes.

### 17.3 Glossary

| Term | Definition as used in this guide |
|---|---|
| **Value date** | The date on which a transaction is deemed effective for accounting and accrual purposes; distinct from the booking date on which the system learned of it (§3.1) |
| **Business-day convention (BDC)** | The rule that shifts a date off a non-business day: following, modified following, preceding, modified preceding, or no shift (§3.3) |
| **Day count** | The rule converting a pair of dates into a fraction of a year — the time term of `principal × rate × time` (the table is [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) §3) |
| **Amortisation schedule** | The dated table of a loan's principal, interest, fees, penalties and opening/closing balances, stored as a versioned artefact (§4.6) |
| **EMI** | Equated Monthly Instalment — the level payment `A = P·i/(1−(1+i)^−n)`; the canon's "annuity" generator (§4.1) |
| **Allocation waterfall** | The ordered application of a receipt to buckets, canonically penalty → fees → interest → principal (§5.1) |
| **Processing strategy** | The configured policy that determines the allocation order and the treatment of due dates (due-date order, FIFO, weighted average, early repayment) (§5.2) |
| **Arrears** | Amounts due and unpaid, aged by due date, modelled per bucket; a payment reduces arrears before future dues (§5.3) |
| **Capitalisation** | Adding accrued interest to principal; distinct from accrual (income recognised, receivable raised) and from billing (due) (§6.2) |
| **Residual** | The difference between the sum of the contractual instalments and the amount that must be repaid; absorbed by the final period or spread by largest remainder (§4.3, §7.4) |
| **Banker's rounding** | Round-half-to-even. Used here as a synonym for the IEEE 754 default tie rule; the name is not treated as evidence of banking practice (§7.2) |
| **Revaluation** | Restating a foreign-currency position at the closing rate of a reporting date; a measurement, not a conversion (§8.1) |
| **ACTUS** | Algorithmic Contract Types Unified Standards — an open specification of contract logic, with 32 contract types in taxonomy v1.4 (§13.5) |

### 17.4 Cross-References

**Sibling guides (banking domain):**

- [interest_calculation_engine_guide.md](interest_calculation_engine_guide.md) — the day-count table (§3), the calculation methods including reducing balance (§4.5) and the EMI schedule (§10.8), accrual mechanics (§5), precision and rounding engineering (§6), verification (§11). This guide references it rather than reproducing it.
- [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) — the interest machinery: engine architecture (§2), product configuration (§3), loan interest mechanics (§5), accounting for interest (§6), vendor implementations (§7).
- [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) and [posting_rules_mechanics_guide.md](posting_rules_mechanics_guide.md) — the ledger mechanics behind §12: entry lifecycle, reversals, suspense, multi-currency postings, idempotency, reconciliation.
- [fineract_database_models_guide.md](fineract_database_models_guide.md) — the Fineract model cited at §5.2, §5.4, §14.2: `ref_loan_transaction_processing_strategy` (§2 line 116, §5 line 312), the four `_portion_derived` columns (line 312), the loan-term enums and FK (line 293), `m_loan_repayment_schedule` (line 191).
- [core_banking_systems_guide.md](core_banking_systems_guide.md) — the vendor landscape behind §14's conformance question.
- [treasury_alm_guide.md](treasury_alm_guide.md) — treasury operations (§7) and treasury systems (§8), the cross-reference for §8's FX and position material.
- [cecl_guide.md](cecl_guide.md), [basel_regulatory_capital_guide.md](basel_regulatory_capital_guide.md), [risk_management_models_guide.md](risk_management_models_guide.md) — provisioning, capital and risk models, referenced from §6.6, §10.4 and §11.4.

**Technology guides:**

- [../technology/testable_code_guide.md](../technology/testable_code_guide.md) and [../technology/risk_based_testing_guide.md](../technology/risk_based_testing_guide.md) — what makes an algorithm testable (the algorithm object of §2.3 is the seam) and how to concentrate the tests where the risk is (§13.6).

### 17.5 The Close

The canon is short because the arithmetic is old: a date pipeline, a loop, a waterfall, a rounding rule, a rate of a date. What is not short is the list of decisions those five things contain — and every one of them is a decision that a contract, a product or a system has already made, whether or not anyone wrote it down. This guide's contribution is not a new algorithm; it is the naming of the decisions, the arithmetic that shows what each one costs, and eleven invariants cheap enough that there is no good reason not to test them. Whether a bank should build that canon, buy conformance instead, or do neither is a question §15 puts at full strength and refuses to answer — because the answer belongs to a bank that knows its own book, its own vendors and its own appetite for keeping a document true.

*The formulas are centuries old and the money is still in the conventions: the 31st of the month, the leap day, the order of the buckets, and the last cent of the last instalment. Specifying those to the cent, and testing that the specification is what the system does, is the whole of the algorithm canon.*

> **Signed:** Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore — January 2027
