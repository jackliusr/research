# Core Banking Data Migration: The Opening Record, the Cutover and the Proof

> A guide to the migration workstream — the data, the mapping, the cutover and the
> reconciliation — and to why the deliverable is a signature, not a go-live date.
>
> **Author:** Jack Liu Shurui — Solution Architect, Cymbal Bank
> **Repository:** https://github.com/jackliusr/research
> **Jurisdiction for verified rules:** Singapore (MAS, ACRA) with United Kingdom,
> United States and European reference points where the requirement is the binding one
> **Last updated:** December 2026

---

## Table of Contents

1. [Overview: The Gap, the Boundary and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [What Actually Moves: The Inventory](#2-what-actually-moves-the-inventory)
3. [What a Balance Is](#3-what-a-balance-is)
4. [The History Question](#4-the-history-question)
5. [Mapping and Transformation](#5-mapping-and-transformation)
6. [What Legacy Data Always Contains](#6-what-legacy-data-always-contains)
7. [Cutover Shapes](#7-cutover-shapes)
8. [The Freeze](#8-the-freeze)
9. [Reconciliation as the Deliverable](#9-reconciliation-as-the-deliverable)
10. [The Parallel Run](#10-the-parallel-run)
11. [Testing the Migration](#11-testing-the-migration)
12. [Failure Modes](#12-failure-modes)
13. [Regulation, Audit and Evidence](#13-regulation-audit-and-evidence)
14. [The Programme Shape](#14-the-programme-shape)
15. [The Case Against the Thesis](#15-the-case-against-the-thesis)
16. [A Cymbal Bank Worked Example: The Deposit That Straddled the Cutover](#16-a-cymbal-bank-worked-example-the-deposit-that-straddled-the-cutover)
17. [Claims Audit, What Could Not Be Verified, Glossary, Cross-References and The Close](#17-claims-audit-what-could-not-be-verified-glossary-cross-references-and-the-close)

---

## 1. Overview: The Gap, the Boundary and the Thesis

A core migration is a data project wearing a technology project's clothes. The destination core is the easy part: it arrives configured, documented, supported and newer than the thing it replaces, and its vendor has done this before. What decides whether the bank survives the cutover is whether it can prove, to the cent and to the account, that the ledger it left and the ledger it joined agree — and a balance cannot be moved without first settling what it *is*: a number plus a claim on a history the new ledger may not carry.

So every migration's real design question is not "which core" and not "which cutover weekend". It is: **what do we declare the opening record to be.** Every other decision in the workstream — how much history moves, which convention wins, who signs, what lands in suspense — is downstream of that one. And the deliverable of the programme is not the go-live date but the reconciliation signed off before it. A bank that goes live with an unsigned reconciliation has not migrated; it has moved the problem into production, where it will be discovered by a customer.

The corollary is the sentence to put above the programme office door: **you can roll back the software; you cannot roll back the data.** Rolling back the switch restores the old system and the old balances. It does not un-accrue the interest the new core posted, un-accept the payment instructions the new platform confirmed, un-notify the customer whose statement printed from the wrong schedule, or un-charge the overdraft fee that the wrong balance caused. Rollback is a second migration, performed under the same reconciliation discipline, in a weekend you do not have.

### 1.1 The gap this guide fills

The repository's core-banking material treats data migration as a risk line, correctly and in one sentence. [core_banking_systems_guide.md](core_banking_systems_guide.md) §8.9 lists "Data migration (the #1 risk)" with three parentheticals — data quality, mapping, reconciliation — and §8.10 asserts that "data migration is its own workstream with its own leadership" that "must start before vendor selection". Both statements are true and neither is actionable. This guide is that workstream's guide: what a balance actually is when it is moved, what the mapping register contains, what a freeze does to a standing order, what the reconciliation proves and what it does not, who is entitled to waive a variance, and what the customer sees when none of it was done.

### 1.2 The boundary: what this guide does not re-teach

The core platform, its architecture patterns and the modernization decision framework belong to [core_banking_systems_guide.md](core_banking_systems_guide.md). Its §7 carries ten subsections that this guide treats as given: 7.1 the classic layered architecture, 7.2 the batch processing paradigm, 7.3 the ledger and double-entry accounting, 7.4 product factory patterns, 7.5 interest engine patterns, 7.6 transaction processing (authorization, posting, float, reversal), 7.7 multi-currency, multi-entity, multi-language, 7.8 the core data model, 7.9 non-functional requirements, 7.10 the money testing pyramid. Its §8 carries eleven on modernization: 8.1 why modernize, 8.2 the five approaches, 8.3 the decision framework, 8.4 the phased migration pattern, 8.5 the digital bank case, 8.6 selection criteria, 8.7 the selection process, 8.8 build vs buy vs BaaS, 8.9 core migration risks, 8.10 organizing the core program, 8.11 measuring success. Nothing in §7 or §8 is repeated here.

Two engines are also out of scope because they have their own guides: [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) owns the accrual, capitalization and day-count machinery, and [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) owns the double-entry posting path, balance components, suspense mechanics and the posting lifecycle. This guide uses both as vocabulary: when it says "the accrued liability" it means the balance component defined in the posting guide §5.1 and computed by the engine described in the interest guide §4, and it will not re-explain either. [core_banking_processes_guide.md](core_banking_processes_guide.md) owns the operational processes — onboarding, EOD, collections, disputes. This guide owns the crossing of a single date: the night the ledger changes, and the proof that nothing was lost in it.

### 1.3 The thesis, stated three ways

- **As a design claim.** A balance is a number plus a claim on a history. The number moves in an extract; the claim does not, unless you migrate it or preserve it. Every migration is therefore an argument about the opening record: does day zero begin with the legacy's arithmetic, or does the new core re-derive from the original value date under its own conventions? §3 and §16 work the arithmetic of both answers.
- **As a schedule claim.** The date is set by data readiness, not by software readiness. The software is ready when the vendor says so and the tests pass; the data is ready when the variance register is empty or waived and the parallel run has run down to zero for a defined number of closes. Those two events are not correlated.
- **As an evidence claim.** Whether the bank survived the cutover is not a matter of opinion, it is a matter of records: control totals by entity, product and currency; account-level comparison; a variance register with an owner and an amount per line; a signed statement of what was compared and what was excluded. §9 and §13 describe that evidence set and the requirements — MAS Notice 626's "reconstruct" test, BCBS 239's definition of reconciliation, the FFIEC's approval expectation for core conversions — that make it non-optional.

### 1.4 The honest complication, stated at the top

The strongest evidence against this guide's own thesis comes from the best-documented migration failure in the English-speaking world. On the weekend of 21–22 April 2018, TSB migrated the records of 5.2 million customers — "1.3 billion records", in the Chief Executive's words — from Lloyds' systems to a new platform. Appearing before the Treasury Committee on 2 May 2018, that Chief Executive said: "that migration of data, which is often very, very challenging, went smoothly. The bank balanced to the penny. The £31 billion of customer balances have come across from Lloyds onto the new platform and the balances are balanced to the penny." He then explained that the platform could not support enough customers logging in at once, that roughly half of login attempts succeeded in the first days, and that the bank had waived all overdraft fees and overdraft interest for April for all customers because people who could not see their balances had spent into overdrafts they would not otherwise have used (Treasury Committee, *Oral evidence: Service Disruption at TSB*, HC 1009, 2 May 2018, Q2, Q3, Q39 and Q72).

The ledger balanced to the penny. The bank was broken for weeks. The reported cost was £330m in 2018, including £125m of customer compensation and £49.1m of fraud losses (Guardian, 1 February 2019, reporting TSB's results). That fact is not an objection to this guide — it is its limit, and it is repeated in §15. Data migration is the part that can be got right and still lose; a reconciliation is a floor, not a ceiling. This guide argues for the floor.

---

## 2. What Actually Moves: The Inventory

The first deliverable of the workstream is not a plan. It is an inventory — a list, per record type, of what exists, where it lives, who depends on it, and what breaks if it arrives late. The inventory is the document that turns "we are migrating the core" into a scope with an edge: without it, the programme cannot tell a mapping decision from an interface decommissioning, and the vendor's fixed scope will differ from the bank's belief about its scope in exactly the places that matter.

Two rules govern the inventory. First, **count rows, not tables**: the inventory states volumes — accounts, contracts, mandates, pending items — because volume is what turns a mapping defect from an error into an incident. Second, **list the reader of every record, not the owner**. The system that holds a record is rarely the system that breaks when the record moves; the dependencies run outward, into channels, statements, regulatory returns, collections, and the data platform.

### 2.1 The record-type table

| Record type | Where it usually lives | Who depends on it | What breaks if it is late |
|---|---|---|---|
| **Customer master (CIF)** | Legacy core CIF tables; duplicated in CRM and in the digital channel | Every account, mandate, screening record, statement header, regulatory return | Accounts cannot be opened, screened or serviced; name/address mismatches stop card issuance and KYC refresh |
| **Account master and status** | Legacy core account tables; status codes are legacy enumerations | Posting engine, channels, statements, interest accrual, dormancy process | Posting fails or posts to closed accounts; closed accounts reopen; dormant accounts transact |
| **Balances** (ledger, available, holds, float) | Legacy core balance tables and memo components | Posting engine, limits, channels, customer-facing balance inquiry | The customer sees the wrong number — the failure with the shortest detection lag and the largest reputational cost |
| **Term deposits and their schedules** | Legacy core deposit contracts; maturity and rate tables | Interest engine, deposit maturity process, customer notices, liquidity reporting | Maturities missed; matured deposits not repaid or auto-renewed; deposit repricing wrong |
| **Loans, contracts and repayment schedules** | Legacy loan sub-ledger; separate collections system | Interest engine, arrears management, collateral links, IFRS 9 staging, regulatory reporting | Repayment schedules shift; arrears days reset; a loan matures on a different date than the customer's contract says |
| **Limits and facilities** | Legacy limit tables; credit-risk systems for approved facilities | Posting engine authorization, credit risk, exposures, regulatory returns | Payments declined or improperly approved; exposures misstated; limit breaches invisible |
| **Collateral and security** | Security sub-ledger; document management for the instruments | Credit risk, impairment, legal recovery, regulatory returns | Exposure reported unsecured; impairment wrong; enforcement position lost |
| **Mandates and authorities** | Legacy mandate tables; scanned instruments in document management | Payment authorization, dual-signature checking, corporate onboarding | Payments authorized by people who no longer hold authority; valid instructions refused |
| **Standing orders** | Legacy core standing-order instruction files | Payments processing, customer expectations, credit posture | Payee not paid; late fees; a customer's standing obligation fails silently |
| **Direct debit mandates and mandates in flight** | Legacy mandate tables and the scheme-side records | Collections, dispute handling, scheme compliance | Debits returned unpaid for want of a valid authority; scheme compliance breach |
| **Open items** (uncleared items, suspense, nostro breaks, rejected entries) | Legacy core open-item files; nostro reconciliation system | Reconciliation, liquidity, customer dispute handling, GL | Items orphaned; the item is neither in the old nor the new open-item file; the reconciliation starts life with a hole |
| **Accrued-but-unposted interest** | Legacy core accrual fields, often memo balances with no GL counterpart until the posting run | Interest posts at the next cycle; GL interest payable; regulatory reporting | Double-accrual or lost accrual; the customer's maturity proceeds change; the GL is wrong by a whole book's worth |
| **FX positions, revaluation and multi-currency balances** | Legacy core currency positions; treasury system; revaluation tables | Treasury, ALM, GL revaluation, regulatory capital reporting | Positions misstated at the cutover revaluation; P&L on revaluation wrong; limits breached |
| **Tax attributes** (withholding tax status, treaty coding, indirect tax flags) | Legacy core customer/account tax fields; tax engine | Interest and fee posting, tax reporting, customer tax certificates | Tax retained when it should not be, or not retained when it should; certificates wrong for a year |
| **Chart-of-accounts mapping and GL balances** | Legacy core GL; the finance system's chart | Every GL posting, trial balance, external reporting, audit | The trial balance does not tie; every subsequent close inherits the difference |
| **Interface cutovers** (channels, cards, payments rails, statements, screening, regulatory returns) | Not the core at all: middleware, payment hub, card management, reporting | Everything the customer touches | The area where the best-documented migration failed — see §1.4 and §15.2 |

### 2.2 Interfaces are part of the inventory, and are the wrong shape of part

The last row is the one that does not behave like the others. A customer record is a row; an interface is a set of assumptions held by another system about where the row lives, what its identifier is, and whether its balance is available at 03:00. Converting an account number from a legacy identifier to a target identifier is a data decision that silently invalidates every hard-coded reference in every downstream system that joined on the old number. This is why the inventory must contain an old-to-new identifier cross-reference as a deliverable in its own right: one table, one mapping per entity, every downstream system obliged to use it, and a stated date after which the old identifier is retired for lookup purposes only.

### 2.3 Volumes, and the one published scale figure worth quoting

Migration programmes quote their scope in customers and accounts because that is what a board can picture. The more honest figure is records. TSB's 5.2 million customers were "1.3 billion records" transformed and loaded over a single weekend (Treasury Committee, HC 1009, 2 May 2018, Q2) — roughly 250 records per customer once transaction history, balances, instructions and attendant rows are counted. That ratio is the reason the workstream's data volume estimates are wrong by an order of magnitude when they are built from the account count. The inventory should state, per record type: rows, bytes, growth per day, and the retention horizon (§4).

### 2.4 What the inventory produces

By the end of the inventory phase the workstream should be able to answer, in one page: how many records move; which legacy systems are the source of truth for each record type; which records have no target home and need a decision (a dispose-and-archive note, a new target object, or a manual workaround that must be time-boxed); which interfaces terminate and which are re-pointed; and which of the record types cannot be converted by any tool because nobody in the bank can state the rule that produced them. That last list is the most valuable output of the phase: it is the short list of legacy behaviours that exist only in code, which §10 and §11 return to. ---

## 3. What a Balance Is

A migration does not move a balance. It moves a statement about a balance, and the statement is only true relative to a set of rules the new ledger may not share. This is the pivot of the whole workstream: before an extract can be written, the bank has to say, in writing, which of the several things it calls "the balance" it is moving, and what will be done about the parts that no ledger currently holds.

### 3.1 The balance is a family, not a field

The posting engine defines the family: ledger balance, cleared balance, float, holds, available balance ([posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) §5.1). The migration question is not which member of the family is "the" balance but which members are *stored* and which are *derived*, because that determines what has to be migrated and what has to be re-created. As a working rule:

| Component | Usually stored | Usually derived | Migration consequence |
|---|---|---|---|
| Ledger (book) balance | Yes, as the net of posted entries | — | Must reconcile to the cent; this is the number the trial balance is built from |
| Posted entries (the history behind it) | Yes, in an entry table | — | The claim on history; see §4 |
| Holds and authorizations | Yes, as separate records with expiry | — | If holds are dropped, funds the customer cannot spend become spendable — a fraud exposure, not a rounding error |
| Float and uncleared items | Yes, as open items | — | If open items are dropped, the ledger says the money is there and the customer's expectation of settlement goes unmet |
| Available balance | Sometimes cached | Yes, ledger − holds − float | Must be recomputed, never migrated as a standalone figure |
| Accrued-but-unposted interest | Often a memo field or re-derivable | Yes, from rate, balance and date | The hardest of the six; see §3.2 |

**The migration rule that follows:** migrate what is *stored and posted*; migrate or re-create what is *stored but not posted*; re-derive what is *not stored*. The third case is where the schedule slips, because "re-derive" means "the new core will compute it under its own conventions", and its conventions are not the legacy's. Section 16 is that case, to the cent.

### 3.2 Accrued but not posted

Interest accrues daily and posts on a cycle — monthly, at maturity, at capitalization. Between the last posting and the cutover date, an amount exists. It is computed, it is owed, and it is not a posting. Two things can be true of it at the cutover date: it is in the legacy's memo balances (a number, with a convention behind it), or it is only in the legacy's code (re-derivable, from rate, balance history and date).

If the bank carries the legacy number into the new core, it must *post* it, because a customer-level liability with no general-ledger counterpart breaks the trial balance on day one. That posting is a two-legged entry in the new ledger's own chart — a debit to interest expense and a credit to accrued interest payable, for a deposit — and it is the opening record's most consequential journal. If the bank lets the new core re-derive, there is no opening journal, and the customer's eventual proceeds change by the difference between the two conventions.

Neither is wrong. What is wrong is doing both, or doing one without deciding, because the general ledger will hold one number and the new core's engine will compute another, and the difference will surface as a break in the first interest run — a break that is not an error, that has no owner, and that a controller cannot clear, because both sides are internally correct.

### 3.3 Arrears is a state, and it can be reset by a migration

Days in arrears is not a balance. It is a counter: the number of days since the oldest unpaid contractual instalment, derived from the repayment schedule, the value dates of the payments received, and the product's own rule about what happens when an instalment is partially paid. A legacy core stores that counter; a new core will recompute it from the schedule and the value dates. If the migrated value dates are booking dates rather than value dates, or if a partial payment's allocation order changes (fee, then interest, then principal, or principal first — the order differs between products), the new core recomputes a *different* number of days in arrears. The customer's credit bureau record, the IFRS 9 staging decision and the collections queue all move on that number.

The migration decision for arrears is therefore explicit: either carry the legacy counter and its arrears amount as an opening attribute (and hold the new engine's recomputation off until the first full cycle, with a documented reason), or let the engine recompute and accept that some accounts re-age. Both need the product rule; the first needs an override the new core may not support; the second needs a waiver on the variance register naming the affected population.

### 3.4 Suspense is not an error — it is the honest ledger of what did not tie

Suspense accounts exist so that a bank can keep its books balanced while it works out what a posting was for; the mechanics belong to [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) §6.4. What matters here is the migration consequence: **a suspense balance that exists at the cutover date is not a migration problem, it is a pre-existing problem the migration inherits.** If Cymbal's legacy core holds S$412,000 in an interest suspense account that has not been cleared in three years, the migration will faithfully move it, the reconciliation will faithfully show it, and the go-live sign-off will faithfully be asked to accept it.

The discipline is to age it before the migration, not after: every suspense balance in the inventory gets an age, an owner and an amount, and the programme decides which suspense items are cleared to the GL before the freeze (§8) and which are migrated as opening suspense lines with a named owner and a post-go-live clearance plan. A suspense balance with no owner is not a control; it is a parking space.

### 3.5 Principal, interest, fees: the loan balance decomposes

A loan's "balance" at the cutover date is at least four numbers: principal outstanding, accrued interest receivable, accrued but unposted fees and charges, and any unamortised fee that the effective-interest method carries as an adjustment to the balance (the EIR treatment is in [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §6.3). A migration that moves the net will produce a loan whose principal is wrong and whose net is right, which is the worst possible outcome: it reconciles at the total level and breaks the moment the next instalment is calculated.

The opening record for a loan is therefore a decomposition with a stated rule per component, and the rule has to say which component the new engine starts from — because an amortisation schedule re-derived from a net balance will not reproduce the schedule the borrower's contract specifies.

### 3.6 The opening-record arithmetic

Whether the target is a deposit, a loan or a book, the opening record can be written as an identity. Let *D* be the opening-record date (the close of business on the last day the legacy is the book of record).

```
For each account:
    B(D) = P(D) + A(D) + F(D) + S(D)

where
    P(D)  principal outstanding, posted            — migrated, must tie to the GL
    A(D)  accrued interest, computed not posted    — the convention decision
    F(D)  fees and charges accrued not posted       — the same decision, smaller
    S(D)  suspense items attributable to the account — aged, owned, or cleared
```

and, across the book, the control identity the reconciliation is built to test:

```
Σ legacy ledger balances (by product, entity, currency)
  + Σ legacy control and suspense accounts
  == Σ migrated customer balances
  + Σ migrated control and suspense accounts
  + Σ variance register amounts (each with an owner, an amount and a waiver or a fix)
```

Two constraints bind *A(D)*, and they are why the decision cannot be left to the conversion programme:

1. **The accounting constraint.** Any amount declared as an opening liability must appear in the ledger as a liability, which means a posting: for a deposit, debit interest expense, credit accrued interest payable. Declare S$1,875.00 of accrued interest on the opening record and the opening journal carries S$1,875.00. Declare nothing and the customer's accrued entitlement is not a liability of the bank, which is a customer harm dressed as a conversion saving.
2. **The contract constraint.** The customer's contract fixes the rate, the convention and the term. The new core computes under *its* conventions. Where the two disagree, the difference is not a rounding error — it is a payment obligation. Someone with the authority to spend money must decide which one the bank honours, and §16 shows what that decision is worth on one deposit.

The sentence to write into the design document: **the opening record is a declaration, not a copy.** A copy is what an extract tool produces. A declaration names the date, the ledger, the balance components carried, the components re-derived, the convention that wins, the journal that establishes it, and the person who signed it.

---

## 4. The History Question

Every migration says it will move "all the history" and then discovers, during mapping, that the history is not a uniform thing: it is transactions, and entries, and balance snapshots, and statements, and archived images, and the corrections that were made to each of them, and the interest recomputations that were run twice. The question is not *how much* history exists. It is *which instrument is going to answer a question about last March*.

### 4.1 Four answers, and what each one costs

| Option | What moves | What it costs | What it forecloses |
|---|---|---|---|
| **Full history** | Every transaction and entry, with its original dates, codes and corrections | Highest conversion volume and complexity; legacy semantics that violate the new ledger's invariants; reconciliation scope at transaction level; every legacy defect is now a target defect | Nothing — but the programme will spend its schedule on it |
| **Retention window** (e.g. the statutory minimum plus one year of detail, older detail summarised) | Detail for the window; statement-level summaries beyond it | Medium; needs a written rule for the boundary and a rule for what a "summary" contains | A single-transaction question older than the window, unless an archive answers it |
| **Opening balance plus totals** | The balance at *D*, plus aggregate debits, credits and counts | Cheapest conversion; fastest; smallest reconciliation surface | The ability to answer "why", for every transaction before *D* |
| **History stays in the legacy archive** | Nothing but the opening record; the old system is retained read-only and joined by reference | The legacy estate does not retire: licence, support, infrastructure, patch and access governance continue for the retention life; the archive becomes a production system | A single inquiry that spans the cutover without two systems and a cross-reference |

The fourth option is the one that gets least respect in business cases and is often the right answer — but only if the programme prices it honestly. "We will keep the old core read-only" is not a decommissioning plan; it is a decision to run two systems for the life of the retention period, and it needs an owner, an access path, a restore test, and a line in the governance calendar. §15.1 makes the strongest version of this argument.

### 4.2 What the auditor and the regulator actually require

The retention requirements below were read at source during this pass. They are floors, and each has a clock that starts somewhere inconvenient.

| Requirement | What it says | Clock | Source |
|---|---|---|---|
| **MAS Notice 626** (issued 28 March 2024, revised 30 June 2025) | Para 12.3(a): at least **5 years** following termination of business relations or completion of the transaction for CDD information, account files, correspondence and analysis; 12.3(b): at least **5 years** following completion for data and information relating to a transaction, "including any information needed to explain and reconstruct the transaction"; 12.2(b): any individual transaction can be reconstructed, "including the amount and type of currency involved" | From termination / completion | MAS Notice 626 (banks), paras 12.1–12.5 — read in the version dated 28 March 2024 |
| **MAS Notice 626**, same paragraph | 12.5: records relating to a matter under investigation or an STR are retained "in accordance with any request or order" from STRO — i.e. not on a fixed period at all | Indefinite, on direction | Same |
| **Companies Act 1967** (Singapore) s.199 | Records must "sufficiently explain the transactions and financial position"; retained for **not less than 5 years from the end of the financial year** in which the transactions are completed; if kept outside Singapore, statements and returns must be kept in Singapore | From end of financial year | sso.agc.gov.sg, Companies Act 1967 s.199(1)–(4) |
| **IRAS** record-keeping | Source documents, accounting records, schedules and bank statements retained at least **5 years from the relevant Year of Assessment** | From the year of assessment | iras.gov.sg, record-keeping requirements (retrieved December 2026) |
| **UK Money Laundering Regulations 2017**, reg 40 | At least **5 years** from the date the transaction is complete or the business relationship ends; and (40(4)) no requirement to keep relationship transaction records for **more than 10 years** | From end of relationship | legislation.gov.uk, SI 2017/692, reg 40(1)–(5) |
| **US** 31 CFR 1010.430(d) | Records required by the chapter retained for **five years**, "filed or stored in such a way as to be accessible within a reasonable period of time" | From record creation | eCFR, 31 CFR 1010.430 |
| **BCBS 239** (January 2013) | Defines reconciliation as "the process of comparing items or outcomes and **explaining the differences**"; Principle 3 requires risk data to be reconciled with the bank's sources, "including accounting data where appropriate" | Continuous | BCBS, *Principles for effective risk data aggregation and risk reporting*, Jan 2013, fn 17 and §36(c) |

Three consequences follow, and they are the argument of this section.

**First, the clocks start at the wrong end for a migration.** The MAS and UK clocks start when the relationship *ends*, not when the transaction occurs. A customer who has banked with Cymbal for 25 years and closes their account in 2027 has identification and account-opening records that must be retained until 2032 — and the migration that would otherwise have dropped those records is happening in 2027. This is the arithmetic that turns "5 years" into "the full life of the longest relationship plus five": a relationship retention policy expressed as "five years of history" satisfies the rule for the average customer and fails it for every long-tenured one. The MAS requirement is sharper still: 12.2(b) requires that **any individual transaction** be reconstructable, *with the currency*, so the reconstruction test is per-transaction, not per-statement.

**Second, the UK has a ceiling as well as a floor.** Reg 40(4) provides that a firm is not required to keep records of transactions within a business relationship for more than 10 years. That is a limit on the obligation, not a prohibition on keeping more, but it matters in a migration: the lawful basis for hoarding 20 years of detailed transaction records for a closed relationship may be something other than the MLR — a different legal obligation, a limitation-period argument, or litigation risk. The migration's history-retention decision should name its basis per record class, because "we kept it just in case" is not a lawful basis for personal data once the retention period has expired (reg 40(5) requires deletion in the absence of another basis).

**Third, a summary is not a record.** Para 12.2(b) of MAS Notice 626 is the specific prohibition: if a customer disputes an interest charge from fourteen months ago and the new core holds a summarised opening balance plus annual totals, the bank cannot reconstruct the transaction. The old system might, if it still exists and is joinable — which is why option four in §4.1 is legitimate and option three, without an archive, is not. The same point is made by BCBS 239's definition of reconciliation: comparing items or outcomes is half the definition; *explaining the differences* is the other half, and explanation requires the detail behind the number.

### 4.3 The customer's question is the test

The auditor's test is a reconstruction. The customer's test is simpler and harder: *"Why was I charged that?"* A bank that can answer for the last 12 months and cannot answer for month 13 has a retention policy, not a history. The design question to put to the programme board is therefore not "how much history can we afford to migrate" but **"which single instrument will answer a customer's question about a date before the cutover, and who owns it in 2031?"** The answer is either a migrated history, a retained archive, or a written acceptance of the inability — and only the first two are answers.

Section 16 will show that the same logic applies inside a single account, inside a single accrual period: the day-count convention of a period that straddles the cutover is a claim on a history the new ledger does not carry, and settling it is the same question at a smaller scale. ---

## 5. Mapping and Transformation

The mapping register is the workstream's constitution. It is a table with one row per field or code set per record type, and it answers six questions for each row: what the source is, what the target is, what rule transforms one into the other, what happens when the source is empty or holds a value not in the rule, who owns the decision, and what evidence shows the rule was tested. A mapping that cannot answer all six is not a mapping; it is a hope with a column name.

### 5.1 The six columns, and why "default" is the one that fails silently

| Column | What it must contain | What goes wrong without it |
|---|---|---|
| Source | System, table, field, version, and the as-of date of the extract | The rule is written against a table that has been superseded; the extract is from a copy |
| Target | Target object and field; the target's data type, length and domain | A numeric field truncated to a shorter target type; a signed field into an unsigned one |
| Rule | The transformation, stated so a tester can write an assertion from it | "Date is the legacy date" — which date? Booking, value, or system? |
| Default | The value used when the source is null, blank, zero, or unrecognised, **with a named owner** | Every default is a decision to invent a fact; unnamed defaults are how a closed account becomes "active" |
| Owner | The accountable person for the rule, not the developer who wrote it | Nobody can answer "why is this account 30 days in arrears?" after go-live |
| Evidence | The test or reconciliation that proves the rule works, and its result | The rule is signed on assertion; the parallel run then contradicts it |

The default column deserves its own paragraph, because it is where the silent failures live. A default is not a technical convenience; it is a business assertion made about records the bank has not looked at. "If closure reason is null, set to *customer request*" changes the bank's conduct history for every account it touches. "If the interest rate is blank, set to zero" creates an interest-free loan. "If the maturity date is unparseable, set to the migration date" makes a deposit mature the day it arrives. The rule the register should enforce is not "no defaults" — some are inevitable — but: **every default is listed, counted, owned, and reported at go-live as "N records took the default"**, so that a default is a disclosed population rather than an invisible one. A population with 4,000 records that took a default on the closure reason is a finding; the same population with no line in the register is a discovery.

### 5.2 Code values: the same number means different things in different products

Code sets are where the legacy's age shows. A status code that began as a two-digit field in 1987 has been extended, reused and renamed by each product team that needed a flag; `07` may mean "dormant" for a savings account and "closed — transferred" for a term deposit, because the same physical column was reused. The mapping cannot be a per-field rule; it must be a per-field-per-product rule, and the register must say so.

Three classes of code value need explicit treatment:

- **Many-to-one** (five legacy closure reasons collapse to one target reason). Safe, but it destroys information. The target may not have the field; then the legacy code is migrated into an attribute or a note, or the loss is recorded as an accepted reduction in the register.
- **One-to-many** (one legacy "closed" means "closed in credit" for one product and "closed with a write-off" for another). The rule has to split on another attribute; if the attribute is not present, the mapping is blocked pending a decision.
- **Orphans** (a code present in the data that is in no legacy code table at all). These are the interesting ones. A code that exists but is undocumented means the true population is unquantified: the count of orphan-code records is a lower bound, and the only safe assumption is that the legacy's *code* for the behaviour is also undocumented.

**The unmapped-value exception list** is the output of the profiling exercise: every value that the mapping rule does not cover, its count, its record types, and the person who must decide. It is a work queue, not a report, and it has an owner in the business — for closure reasons, that is the conduct or product owner; for arrears codes, credit risk; for status, operations. The list is closed when it is *decided*, and a decision may be "map to target code X", "leave to default with owner Y", or "this population is not migrated; it is closed and archived with the legacy". A position on the list at go-live is a variance on the register, and it should be treated as one.

### 5.3 The label trap: map the convention, not the name

The most expensive mapping error is not a code; it is a shared label with two meanings. The ISDA definitions show how a name that everyone "knows" carries a changed meaning across versions. In the 2006 ISDA Definitions, Section 4.16(b), the designations "Actual/365", "Act/365" and "A/365" were **eliminated as designations for the actual/actual day count fraction**, and 4.16(d) introduced "Actual/365 (Fixed)" for the fixed 365 basis. The ISDA introduction states the reason: feedback suggested "Actual/365" was commonly used while the older terms were being used less, and the substance of the actual/actual definition was unchanged (ISDA, *2006 ISDA Definitions*, Section 4.16 and accompanying "Day Count Fractions" note).

So a legacy term deposit product described as "ACT/365" may compute actual days divided by 365 (the Fixed basis) or actual days with a leap-year denominator adjustment (the ISDA actual/actual basis), and the label is identical. A migration that maps the label maps the wrong rule; a migration that maps the *formula* — and tests it against a known-value case, including a period that spans a 29 February — maps the right one. This is not a fixed-income curiosity: it is the exact mechanism of §16, and it is the reason the mapping register's "Rule" column must contain a formula and not a name.

The same discipline applies to every field whose semantics is a convention rather than a value: rounding (half-up, half-even, half-up-on-the-total), date arithmetic (whether a period includes its end date), sign conventions (whether a credit is positive), and balance definitions (whether "balance" includes holds). Each is a mapping decision with a required known-value test.

### 5.4 Re-authoring derived fields, not just copying stored ones

Some target fields have no source: available balance, arrears days, limit headroom, next instalment date, maturity date, statement sequence numbers. These are the fields the target computes. Three ways to get them wrong, all of which appear in migration defect logs and none of which appear in a field-mapping exercise:

1. **Copy the legacy derived value into the target stored field**, so that the target engine's own calculation will overwrite or contradict it on the first run.
2. **Let the target re-derive**, with an input the target interprets differently — value date versus booking date is the classic, and it shifts arrears days and interest by one day per affected event.
3. **Do neither, and leave the field null**, which the target accepts and the customer discovers.

The register must mark every derived target field as derived, name the engine that derives it, and require a parallel-run test that the target's derivation reproduces the legacy's for a known population — with the exception list for the population where it does not. Section 10 is about how long that takes and why it is never as long as someone promises.

### 5.5 The mapping workshop is a governance artefact, not a meeting

The mapping decisions for a core migration are made in workshops with the product owner, the finance controller, the credit and operations owners, the architect and the vendor's migration lead in the room. The workshop's output is not a deck; it is a set of register rows with an owner and a date, and four things that are recorded and never negotiated afterwards without a change:

- **Decisions made** (the rule, the default, the waiver) with the date and the person.
- **Decisions deferred**, with a date by which they must be made and the consequence if they are not — because a deferred mapping decision becomes a conversion defect at the worst possible moment.
- **Decisions refused** — the ones the workshop cannot make because they are not data decisions: merging two customer records, changing a contract's terms, waiving a fee, restating a balance. These escalate, because a conversion team that resolves them by default has made a legal decision about a customer's identity.
- **Decisions challenged** — where a business owner disagrees with the vendor's proposed mapping. The challenge log is the most valuable page in the pack, because it is the list of things the legacy did that the target's model does not intend to do.

A workshop without the finance controller present is not a mapping workshop; it is an IT requirements session that will be re-run in the parallel run, at ten times the cost.

### 5.6 Format traps: the defects that look like data

A short, unglamorous list that belongs in the register because each of these has converted a field that "looked fine" — flagged here as practitioner experience rather than as verified finding: packed-decimal and binary-decimal encodings converted through a text path (a packed value read as characters produces a number that is valid and wrong); EBCDIC-encoded text through an ASCII path; two-digit years with an implicit century window that puts a 1998 commencement date in 2098; dates stored as `99999999` or `00000000` as a sentinel for "not set"; a null and a zero that are both stored as zero; and money stored as a floating-point value, where the last cent is not stable (§11.5). The test for all of these is the same: for every field, compare the legacy's displayed value with the target's displayed value for a sample that includes the sentinels — and for money, compare the sum.

---

## 6. What Legacy Data Always Contains

Every legacy book contains the same categories of mess, in different proportions. This is the part of the workstream that is not design but archaeology, and the only reliable method is to look: count each category before the mapping is signed, because the count is the difference between a cleanse with a rule and a surprise in the parallel run.

### 6.1 The categories

| Category | What it looks like | Why it exists | What the migration must decide |
|---|---|---|---|
| **Duplicate customers** | The same person or entity with two CIFs; different name spellings; a joint account where each holder has a record and the household has another | Mergers and portfolio acquisitions, channel-specific onboarding, branch entry, name changes, transliteration | Which record survives; whether the survivor inherits both histories; what happens to limits, mandates, statements and tax identity — a legal identity decision, not a data one |
| **Orphan accounts** | An account with no customer link, no product code, or a product code that no longer exists; a customer link pointing to a deleted CIF | Data entry before referential integrity, migrations past, purged customer records, manual fixes | Migrate with a placeholder holder and a named remediation owner, or exclude and archive with a reason — never silently drop |
| **Dormant accounts** | No customer-initiated transaction for a period; the legacy may have a dormancy flag and a dormancy date | Product rules, unclaimed-money regimes, operational flags of different vintages | Whether dormancy is a migrated state or recomputed; and whether the target's dormancy triggers fire on migrated dates (they will) |
| **Deceased customers** | A death flag, a joint account with a deceased holder, an estate in probate, a sole account with no successor | Customer service records, estate notifications, insurances | Whether the flag migrates with an effective date, and whether the target can suppress correspondence for it. A migrated account that generates a marketing mail because the flag did not convert is a conduct incident, not a data defect |
| **Negative balances where the system assumed non-negative** | An overdrawn current account in a field typed unsigned; a negative quantity in a loan's "outstanding" field; an overdrawn legacy product that the target models as a separate overdraft facility | Overdraft represented as a mirror account; a field's sign convention differing between systems; a product where negative was impossible until it happened | Sign convention tested explicitly, per field, with a known-value case; the target object for an overdrawn balance decided before conversion |
| **Test records** | Customers named `TEST`, `ZZZ`, `ASDF`; branches numbered 999; balances of a round million; accounts with an opening date of 1900-01-01; the vendor's demonstration data left in production | UAT that ran against production, staff accounts, training data, a pilot that was never cleaned | Exclude with a documented rule and a count — and never migrate them, because a test customer with a real ledger balance becomes a real liability |
| **Obsolete product codes** | Products closed to new business 15 years ago, still holding balances; products whose parameters exist only in a spreadsheet; a "legacy legacy" product with no product master at all | Mergers, re-platforms, discontinued lines, bespoke arrangements | Whether the product exists in the target; if not, a new product must be built or the balance cleared before the freeze — the single most schedule-consuming decision in most migrations |
| **The strange ones** | Accounts whose interest is calculated by a batch job that no one owns; balances that change at month end with no transaction; a fee that appears annually with no rate table | Undocumented code, manual journals in the GL, a spreadsheet that runs in a branch | Each is a discovery with an owner; none is a rounding error |

### 6.2 What the published record shows about the strange ones

The best-documented migration in the English-speaking world shows that the strange ones are not confined to the data — they cluster at the boundary between the ledger and what the customer sees. From the Treasury Committee's record of 2 May 2018, the complaints put to TSB's Chief Executive that day included: fluctuating balances; "no idea which direct debits and standing orders have been paid"; a screen stating the customer had been "consistently overdrawn when they have not been overdrawn"; and a customer unable to obtain three months of statements that a mortgage application required (HC 1009, Q3–Q5). The Chief Executive's own account of the standing orders — "the payments were made. They were late being recognised on the accounts of our customers, so customers may well have thought they were not paid" (Q72) — is a description of a timing and recognition failure rather than corrupted balances. Press reporting of the subsequent review added that some customers were able to see other customers' accounts (Computer Weekly, November 2019). The migration's balance reconciliation, by the bank's own account, had succeeded.

The lesson for §6 is uncomfortable and worth writing down: **most of what goes wrong is not a wrong value, it is a right value arriving late, or a right value rendered wrongly.** A migration programme that defines "the strange ones" as dirty data will find them; a programme that defines them as "the answers that will be wrong for the first three days" will find the ones that matter.

### 6.3 Cleansing: before, during, or never

There are three answers and one is a trap.

- **Before the migration (at source, with a rule).** The defect is fixed in the legacy and the fix is a recorded transaction or change with a date and a reason. Advantages: the target never sees the defect; the fix is auditable; the reconciliation is clean. Cost: the legacy may not be able to record the fix (that is often the reason the migration exists), and each fix is a change to a system that is being retired.
- **Never (accept and document).** The defect is migrated as it is, and a named list of known defects is carried into the target with owners and a post-go-live plan. This is often the honest answer: a 1998 address that nobody can corroborate should not be invented. What matters is that the defect is *listed*, not that it is *fixed*.
- **During the conversion (the trap).** The transformation layer silently corrects values as it moves them. It looks cheap and it is the worst of the three, because the target then contains values that are neither the legacy's nor a decision anyone recorded: you cannot tell a cleansing rule from a conversion defect, the count of affected records is unknown, and the source of record no longer exists to compare against. Any cleansing implemented in the conversion must be treated as a *mapping rule*: in the register, with an owner, a default column and a counted population.

The governance line to hold: **cleanse at source where you can record it; accept and list where you cannot; never clean in flight.** And notice that the commercial desire to "clean the book while we migrate" is a separate programme with a separate business case and its own regulatory footprint (a restated balance is a change to a customer's record, and some of them require notice). §15.1's alternative — build the new book clean, run the old one to maturity — is in part an attempt to avoid this problem, and it has its own price. ---

## 7. Cutover Shapes

There are four shapes, and the names matter because a programme that says "phased" and does a big bang in three instalments has not chosen a shape, it has chosen a schedule. The US supervisory handbook names three of them and describes the fourth's absence as the risk: the FFIEC's *Development, Acquisition, and Maintenance* handbook, in the implementation and assessment section, defines **parallel implementation** ("running the old and new system or component simultaneously until the new system or component is evaluated and approved"), **pilot implementation** ("releasing the complete, new system or component to a limited (i.e. pilot) group of users") and **phased implementation** ("deploying a new system or component in phases ... rolling out modules, features, or functionality incrementally over time") — and requires, for conversions, "creating and testing back-out or rollback plans ... using one or more restart points or reverting to the legacy system or prior version" (FFIEC IT Examination Handbook, *Development, Acquisition, and Maintenance*, §IV.O.1(c), retrieved December 2026).

| Shape | What it optimises | What it risks | Sourced name |
|---|---|---|---|
| **Big bang (single-event)** | Time-to-benefit; one freeze, one reconciliation, one cutover weekend; no coexistence layer to build or operate; the legacy can be retired on a date | Concentration: every defect lands on every customer simultaneously, on a weekend, with no fallback except a roll-back that is itself a migration; the one shape where a mis-estimated test programme has no early warning | TSB's review describes the decision as a "big bang" migration and as a "single-event implementation" over the weekend of 21–22 April 2018; Sabadell announced on Monday 23 April 2018 that it had "successfully completed the TSB technology migration" (HC 1009, Q2 and Q8) |
| **Phased by product** | Each product's rules and mappings are solved once for a smaller book; the first wave proves the method; schedule spreads the spend | Every phase re-runs part of the reconciliation; interfaces must serve both cores for months; customers with a current account in wave 1 and a loan in wave 3 are half-migrated, and their statements and net positions are wrong for the interval | "Phased implementation", FFIEC §IV.O.1(c) |
| **Phased by entity or by customer segment** | Regulatory and legal boundaries respected one at a time; consent regimes handled per jurisdiction; a segment chosen for its simplicity can prove the platform | The regulator can stop it: a consent requirement imposed on a segment migration is a schedule stop, not a defect | Intesa Sanpaolo's move of customers to Isybank: Italy's competition authority ruled in November 2023 that the bank needed explicit consent from the roughly 4 million clients it planned to move; by May 2024 it had moved more than 350,000 existing customers against an original target of 2.3 million (Reuters, 3 May 2024) |
| **Phased by channel** | Read paths before write paths; the customer experience is de-risked first; the ledger can stay put while the front end changes | It is not a ledger migration. If the legacy ledger still decides what a balance is, the migration has not started — and a channel migration that is called a core migration is how programmes reach year three having moved nothing | "Pilot implementation" for the limited user group; the distinction between channel modernisation and ledger migration is the organising warning in [core_banking_systems_guide.md](core_banking_systems_guide.md) §8.2/§8.9 |
| **Parallel run** | The only shape that produces comparative evidence from the bank's own book over real cycles | Cost: the FFIEC notes that running two systems simultaneously "requires additional resources (e.g., costs, personnel, and time)"; and divergence accumulates, so the run must have a defined end | "Parallel implementation", FFIEC §IV.O.1(c) |
| **Shadow ledger / shadow posting** | Certifies the target's posting, interest and reconciliation engines against real traffic before the target is the book of record; lower operational risk than a live parallel because the target cannot write to a customer's account | It proves the *engine*, not the *migration*: a shadow run that starts from a loaded opening record proves the arithmetic after the record, not the record itself | "Shadow ledger" is vendor and practitioner vocabulary, not a supervisory term: Matera describes its "Digital Twin" as operating "as a 'shadow ledger', meaning it can mirror account balances without directly interfering with the main Core system" (Matera, AWS technical article, retrieved December 2026) |

### 7.1 Choosing is a risk statement, not a preference

Three questions decide the shape, and they should be answered in writing.

1. **What is the rollback path if the cutover fails at hour four?** A big bang has one: restore the legacy and its data, and unwind anything the new core posted. That path is a data operation, not a switch (see §12.3). A phased migration has a different rollback: leave the migrated wave where it is and stop the next one — which is cheaper, and which is why phasing is the default recommendation when the book allows it.
2. **Can two books coexist without breaking a customer's view?** A customer with a deposit in wave 1 and a loan in wave 3 has two relationships on two ledgers. If the bank cannot produce one statement, one net position and one limit decision across the two, phasing by product is not available.
3. **What does the supervisor already expect?** The FFIEC requirement for conversions is "more detailed reviews and higher levels of approvals from management", with approval from business continuity management, information security and third-party risk management where the implementation is complex or critical (FFIEC §IV.O.1(c)). The shape chosen determines who has to approve what, and when.

### 7.2 The pattern that actually fails is not the shape

The published record is clear that TSB's problem was not that it chose a big bang in the abstract; Slaughter and May's review concluded the bank "did not give sufficient consideration to whether a largely single-event migration was the right choice, what the risks would be, or how those risks would be mitigated" (as reported by Computer Weekly, November 2019). The review added that the platform "was not ready to support TSB's full customer base and Sabis was not ready to operate the platform", that testing had been done offline and not in a live environment, and that of more than 2,000 defects relating to testing at go-live the board was told of 800 (BBC, 19 November 2019, reporting the review). A phased migration executed with the same testing and the same reporting would have failed differently — in one segment, and earlier. That is the argument for phasing: **it converts a catastrophic failure into a detectable one.** It does not convert a bad mapping into a good one.

---

## 8. The Freeze

The freeze is the interval in which the legacy stops being the book of record and the new core starts. It is the shortest period in the programme and the one where the most rules collide, because a bank has four different kinds of time running at once: the business day (when customers transact), the value date (when a posting counts for interest), the posting date (when the ledger records it), and the accounting date (when the books close). The freeze is a decision about the first of these, and the other three do not stop for it.

### 8.1 What is closed, and when

The freeze matrix is a one-page table, one row per channel and rail, recording the last moment at which the legacy will accept an instruction and the first moment at which the new core will. It should include at least: branch and contact-centre capture; digital channels; the payment hub and each rail it sends over; card authorization (which the bank may be able to leave running while the ledger is frozen, if the card system's authorizations are cleared against a cached balance); direct debit file submission and returns; standing order maintenance; interest rate and fee maintenance; account opening and closure; and the batch runs (interest accrual, fee posting, statement generation).

The two failure modes of a freeze matrix are both about its edges. **A channel that is still accepting instructions at the moment the legacy's last extract runs** produces transactions with no home: they are in the new core's inbox and not in its opening record, or they were accepted and never extracted. **A maintenance window that closes late** produces a product change (a rate, a fee, a closure) that the extract did not see. Both are avoided by making the freeze *start* earlier than anyone wants and *end* later than the go-live announcement implies, and by choosing the cutover to start on a state of the legacy that has been quiescent for at least the length of one extract cycle.

### 8.2 Interest accrual does not freeze

This is the point that a technology programme misses and a data programme cannot. On the weekend of a cutover, the legacy accrues interest for each of the days the freeze covers, and so does the new core if it is running. The FFIEC's guidance that conversions are "scheduled on long weekends to allow additional time before affecting weekday business" (§IV.O.1(c)) is sound for the *business*; it is not neutral for the *ledger*, because a long weekend is three accrual days in most markets and two in some. The three days have to be in someone's arithmetic: either the legacy accrued them (and the opening record carries them), or the new core accrues them from its own start date (and the opening record does not), or they fall in the gap and the customer loses three days of interest.

The worked example in §16 makes the gap concrete: a term deposit whose accrual period straddles the cutover, where the legacy accrued to a date under one convention and the new core computes from that date under another. The three-day weekend is the same problem on a clock instead of a convention. **The freeze must not create an accounting date that is neither the last legacy date nor the first new date.** State the boundary once: *the legacy is the book of record through the close of D; the new core is the book of record from D+1.* Every free variable — accrual, value date, statement cut, fee cycle — is then defined against D or D+1 and not against "the weekend".

### 8.3 Standing orders and direct debits due inside the window

Three treatments are available for an instruction with a due date inside the freeze: the legacy executes it before the freeze (moving the date), the new core executes it after go-live (on the contractual date, if it has the instruction), or it is bridged manually. The first can break a contractual obligation; the second depends on the instruction being migrated with its mandate, its amount, its payee and its next due date — four fields, each with a mapping rule; the third is at scale-unmanageable and must have an instruction count.

Two consequences follow from the published record. TSB's Chief Executive's explanation was that the standing orders *were* executed and the recognition was late (HC 1009, Q72) — which is the second treatment done badly at the boundary, not a failure of the instruction file. And the customers' own account of the incident, put to the same committee, was "no idea which direct debits and standing orders have been paid" (Q3). The migration that answers "did my rent go out?" on day one is doing more for the customer than a reconciled trial balance is. The reconciliation of instructions — mandates, amounts, next-due dates, payees — is a workstream deliverable in its own right and belongs in the opening-record declaration.

### 8.4 Cut-off skew across timezones

A bank with a Singapore entity and a London entity has no single "now". The Singapore book's day-end closes hours before London's business day ends, and the value date of an FX transaction booked in London on Friday can be the following Tuesday. A cutover declared once, in one timezone, is a cutover that is early for one book and late for another.

The governance answer is a **per-book freeze**: every entity, every currency, every book (statutory, management, and any tax-driven parallel) has its own freeze start and its own last-extract date, recorded in the same matrix. The reconciliation is then run per book (§9.2), which is what a trial balance requires anyway. The alternative — one global freeze — is simpler to communicate and, at month-end, produces the one thing a migration can least afford: an opening record that is authoritative in one jurisdiction and stale by two business days in another.

### 8.5 The weekend is the unit of time, and it is a bad one

The cutover weekend is booked like a hotel room: three nights, out by Monday. The programme measures it in rehearsal hours. The bank should measure it in the units that actually determine whether the opening record is right:

- **Accrual days** (as above): three, for a long weekend.
- **Batch cycles**: a weekend may contain no fee run and one interest accrual run, or the reverse, depending on the product calendar.
- **Regulatory calendar**: a cutover that straddles a quarter-end, a year-end, a tax year-end, a regulatory return date or a payroll weekend converts every one of those into a migration activity. The 31 December / 1 January weekend is the worst available: year-end close, tax-year boundaries in several jurisdictions, and a holiday in most.
- **Customer expectation**: the day the salary lands. A migration weekend that contains a payroll date for a large corporate customer produces the largest single-day balance movement in the book while the book is being frozen.

**The weekend as a unit of time is therefore a three-part unit: three accrual days, two or three batch cycles, and zero tolerance for a calendar event.** A programme that cannot find a weekend with no month-end, no tax date, no payroll date and no market holiday in its target quarter is not being unlucky; it is being told that the cutover should be phased or that the opening-record date must be separated from the go-live date.

---

## 9. Reconciliation as the Deliverable

The regulator's own definition of reconciliation is broader than the programme's habit. The Basel Committee, in the 2013 principles for risk data aggregation, defines reconciliation as "the process of comparing items or outcomes **and explaining the differences**" (BCBS 239, January 2013, footnote 17), and its Principle 3 requires risk data to be "reconciled with bank's sources, including accounting data where appropriate, to ensure that the risk data is accurate" (§36(c)). Read that definition carefully: a reconciliation that produces a matched total and no explanation has delivered half the definition. The deliverable of a migration is the whole definition, for the whole book, in a signed document.

### 9.1 Six levels, each catching a different defect

| Level | What is compared | What it catches | What it misses |
|---|---|---|---|
| **1. Counts** | Record count per record type, product, branch, currency, from legacy extract to target table | Rows dropped or duplicated by the conversion; a product population that silently lost its orphans | Everything about the values |
| **2. Control totals** | Sum of balances per product, entity, currency; sum of accrued; sum of limits; sum of open items | Rounding, sign, and mapping errors at the aggregate level; a whole product mapped to the wrong GL account | Two errors of equal size that cancel; an individual account wrong while the total ties |
| **3. Trial balance** | The migrated GL against the legacy GL, by chart-of-accounts line, with the opening journals (§3.2) explicitly included | The GL/sub-ledger break; a control account with no sub-ledger; an opening journal that was posted twice or not at all | Any error confined within one GL line |
| **4. Account-level comparison** | Per account: presence, identity, and a defined attribute vector — product, status, currency, ledger balance, accrued, arrears days, rate, maturity, mandate count | The individual-account error that totals cannot see; the missing account; the account present twice | An attribute the vector does not include |
| **5. Attribute samples** | Field-by-field comparison for a stratified sample: rates, maturity dates, schedules, fee flags, addresses, tax codes, signatories | The class of defect that is invisible in every total and every balance: a changed maturity date, a lost mandate, a re-aged arrears counter | Only what the sample touches — so the sample must be designed to include every edge population, not a random draw |
| **6. Derived results** | The new core's first interest cycle, fee run and statement against the legacy's computation for the same period, account by account | The product-rule divergence that only appears when the engine computes (§16) | Nothing after the first cycle — which is exactly why it must be run before the legacy is retired |

**The hash.** Levels 1–3 can all pass while level 4 fails, and level 4 cannot be done by eye at book scale. The standard instrument is a per-account hash: define a fixed vector of attributes, hash it deterministically, and compare the hash from each side. Two properties matter and are often ignored. First, the hash **localises** (it tells you which accounts differ) but does not **explain**; the explanation is a separate, human process aimed at a small population. Second, the hash is only as strong as the fields in the vector: leave the maturity date out and a cohort of deposits that matured on the wrong day will hash green. Define the vector once, in the register, and version it.

### 9.2 Per entity, per product, per currency — because that is how a trial balance works

A single, bank-wide "the totals tie" statement is worth very little, because a variance in one currency can be masked by a variance in another and a variance in one entity can be masked in a group consolidation. Reconciliation is therefore a grid: the axis of legal entity, the axis of product family, the axis of currency, and the fourth axis of balance component (principal, accrued, suspense, limits, open items). Every cell is compared, and the sign-off covers every cell. The grid is also how the sign-off is read by a controller: a variance in one cell is a defect; the same variance spread across the grid is a mapping error.

### 9.3 The variance register: who can waive, and what "waive" means

Every difference that is not zero goes on a register, one line per difference, with: the level and cell, the account or the population, the legacy value, the target value, the amount, the cause as understood at the time, the owner, the decision (fix, accept, waive), the authority who waived it, and the date on which the waiver expires. Three rules make the register a control rather than a list:

1. **The waiver authority is independent of the defect.** The person who owns the mapping or the conversion cannot waive the variance it produced. In practice the waiver sits with the finance controller (or a delegate) for ledger amounts, with the product owner for contract terms, and with the accountable executive for anything that changes what a customer is owed. If nobody independent will waive it, it is a fix — and the programme's schedule moves.
2. **A waiver is an amount and an expiry, not a mood.** "Accepted, immaterial" is not a waiver. A waiver says: population size, total amount, per-account maximum, the reason it is immaterial, the owner of the remediation, and the date by which it must be resolved. A waiver with no expiry is a defect with better paperwork.
3. **A waiver is reported in aggregate.** The total waived amount, the number of lines and the largest single line appear in the sign-off and in the report to the board and the supervisor. This is the rule that keeps waivers honest: an aggregate of waivers large enough to matter cannot be described as immaterial.

Some variances must not be waivable at all: a difference that understates a customer's entitlement, a difference that changes a contractual date or rate, and a difference in a population that the bank is obliged to be able to reconstruct under §4.2. If the register's proposed decision on one of those is "waive", the right response is that the opening record has not been decided.

### 9.4 The suspense account is the honest ledger of what did not tie

The temptation at go-live is to force the difference into a rounding adjustment and declare the totals tied. The alternative is the mechanism the posting engine already has: post the unresolved amount to suspense, where it is visible in the trial balance, aged and reported ([posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) §6.4). Suspense is the honest answer, with two conditions attached:

- **The suspense balance is not the *decision*; it is the *place*.** If S$5.14 per account lands in a migration suspense account because the bank has not decided which day-count convention the opening record honours (§16), then the suspense balance *is* the measure of the undecided question. It must be cleared by a named decision, and that decision is the opening record. A large suspense balance at go-live is a statement that the programme did not finish its job.
- **It is disclosed.** The go-live report states the suspense balance, its age, its owner and its clearance plan, and the sign-off names it. Understating it in the sign-off is the one form of dishonesty a reconciliation cannot survive, because the suspense balance is the one number in the trial balance that by construction equals the sum of everything the bank has not explained.

### 9.5 Who signs, and what they are signing

The deliverable is a signature on a statement. Its content should be fixed before the work starts, so that the programme is built to produce it. The statement should say, in substance: *as at the opening-record date D, for the books, entities, products and currencies listed, the balances migrated to the target were compared with the source at levels 1–6 of §9.1; the variances are those on the attached register; the variances waived total X and were waived by Y, and are described in the attached schedule with an expiry date each; the suspense balance is Z, owned by W, with the attached clearance plan; the accounts that could not be reconciled are the population P, with the attached remediation plan; and nothing in this reconciliation has been adjusted to make it tie.*

Four signatures, four questions, and none of them is "is the software ready":

| Signature | What that signatory is asserting | What they are not asserting |
|---|---|---|
| **Data workstream owner** (the accountable executive for the migration) | That the reconciliation is complete, the register is accurate and the evidence is reproducible | That the individual mappings are correct — that is the owners' signature |
| **Finance controller** (or delegate) | That the ledger ties, the opening journals are posted, and the suspense and waiver amounts are accurately stated | That the product rules are right |
| **Product / business owner** | That the account attributes — rates, dates, schedules, mandates, statuses — describe the contracts the bank has actually written | That the balances are right |
| **Risk or compliance officer** | That the waivers were granted within authority, that the disclosed populations are acceptable, and that the regulatory evidence requirements in §13 are met | That the customers will be unaffected |

The statement is signed **before** go-live, on the last rehearsal that produces the final opening record, and re-affirmed after the cutover with the actual variances. A statement signed after the cutover is a report; a statement signed before it is a gate. Section 14 describes the gate in programme terms; §15.4 asks whether this whole apparatus can degenerate into theatre, and answers that it can — and says which feature prevents it from doing so. ---

## 10. The Parallel Run

### 10.1 Three things that are called "the parallel run"

The vocabulary is loose and the looseness costs money. Three distinct activities are called a parallel run:

- **A rehearsal** runs the cutover procedure — the extracts, the loads, the checks, the decisions — against a fixed copy of the data. It proves the *procedure*, and it is measured in hours. Commonwealth Bank, describing its core platform move to the cloud, said it "originally planned for three dress rehearsals" and "did five in the end", with 54 crews involved in testing, an eighteen-month migration, a cutover that had to be done in "eight hours or less" where peers had taken more than 30 hours, and "only fully offline for three hours" on the day (CBA newsroom, March 2026). A rehearsal of that quality is not a substitute for a parallel run and it is a first-class control in its own right.
- **A shadow run** feeds the target the same live activity as the legacy without letting the target become the book of record, and compares the outputs. It proves the target's engine; it does not prove the opening record, because the opening record was loaded into the shadow too.
- **A parallel run** is what the FFIEC calls "parallel implementation": running the old and new system "simultaneously until the new system or component is evaluated and approved" (§IV.O.1(c)). Both systems are live on the same book for a period of real business dates, and the comparison is the evidence on which approval rests.

A programme that has done five rehearsals and no parallel run has an excellent weekend plan and no comparative evidence. A programme that has done a shadow run and no parallel run has certified an engine and not a migration.

### 10.2 How long

There is no defensible number of weeks. The duration is set by three conditions, and they are conditions on the *evidence*, not on the calendar:

1. **The run-down has reached zero** and stayed there for a defined number of consecutive closes — defined before the run starts, by the board or the steering committee, in the same document that authorises the parallel run's cost.
2. **The calendar has supplied the events that matter.** A parallel run that has not passed a month-end has not tested statement generation, fee posting or month-end accrual. One that has not passed a rate change has not tested repricing. One that has not passed a quarter-end has not tested the regulatory reporting path. One that has not passed a public holiday has not tested the value-date calendar. If the book contains a term deposit that matures and is renewed, the run should see a maturity.
3. **The stopping rule is honest.** The stopping rule governs: the run ends when the evidence meets a criterion fixed in advance. A programme that moves the criterion to meet the go-live date has not shortened the run; it has cancelled it.

The failure mode at this point is not technical. FFIEC is explicit that running two systems simultaneously "requires additional resources (e.g., costs, personnel, and time)", and the practical experience of programmes is that the parallel run is the line item the steering committee looks at last and pays least: the software is built, the vendor is paid, and the run that produces the evidence is a monthly cost with no visible feature. The consequence is a predictable sequence — the run is short, the first month-end is missed, the sign-off is deferred, and the cutover proceeds on a reconciliation that has only seen normal-volume days. §14 returns to this as a governance question; §15.4 argues that this is the objection that most nearly defeats the whole thesis.

### 10.3 What is compared

The six levels of §9.1, per close, with the as-of date stated, and with the run's own ledger of variances by age. Two additions are specific to the parallel run:

- **The events file.** A list of the business events of the day — postings accepted, fees applied, accruals run, rate changes made, instructions executed — compared by count and value. This is what turns "the balances differ by S$1,234.56" into "eleven accounts differ and the cause is a fee that the legacy applied on the 31st and the target applied on the 1st".
- **The classification log.** Every difference classified as timing, value, mapping, or unknown, with the re-comparison that justified the classification. A difference whose class is "unknown" for more than one close is the signal that the run is not converging.

### 10.4 A difference without a timestamp discipline is not an error

The most common false alarm, and the most common way a parallel run is discredited, is comparing two systems at two different moments. A legacy balance read at 16:00 and a target balance read at 18:00 will differ whenever anything posted in between; a legacy day-end snapshot compared with a target live balance will differ whenever the target's batch was later. Neither difference is an error, and both consume analyst time if the run has no timestamp discipline.

The discipline is three rules. **Compare as-of, never live:** both sides at the close of the same business date, from the batch snapshot, not from the online balance. **Align on value date, not posting date:** a posting that exists in both systems on different calendar dates but the same value date is a timing difference. **Count both classes:** timing differences must be quantified and aged exactly like value differences, because a timing difference that never converts to zero is a value difference in disguise. The specific trap is that a persistent one-day shift in value dates — a legacy that values at the payment date and a target that values at the day after receipt — looks like a timing difference on every single close, and is in fact a systematic mispricing of interest for the whole book.

### 10.5 The run-down, and where the product rules were hiding

The parallel run is also, always, where the bank discovers that its product rules were only in the legacy code. The mechanisms are recognisable: an interest convention implemented in a batch job rather than a product table; a fee waiver applied by a branch manager as a standing arrangement with no record; a rounding rule applied when the statement printed rather than when the accrual posted; an arrears counter that resets on a partial payment because the batch that incremented it only looked at the current instalment; a holiday calendar embedded in a program rather than in a configuration table. None of these can be found by reading the product catalogue, because none of them were ever in the product catalogue. They are found when two engines compute the same book and disagree, and the disagreement is the documentation.

Two consequences follow, and both are governance questions rather than data ones.

- **The mapping workshop has to reconvene.** Each of these differences is a mapping decision that nobody knew needed making. If the parallel-run findings go to a defect log and the mapping register is frozen at design sign-off, the programme will "resolve" them by making the target imitate the legacy without recording the rule — which reproduces the problem in the target, for the next migration to find.
- **The change-control board is doing double duty.** Everything the parallel run discovers is, from a business sponsor's perspective, an opportunity: "while we are fixing that, we could also fix the fee waiver". The scope discipline that [core_banking_systems_guide.md](core_banking_systems_guide.md) §8.10 describes — the migration moves *existing* behaviour, and enhancements are a separate programme — is the only thing that keeps a run-down converging. A parallel run with an open change request against it is not running down; it is running.

---

## 11. Testing the Migration

### 11.1 Conversion testing is not functional testing

Two questions, two evidence sets, two failures.

- **Functional testing** asks: does the target's product configuration compute the right answer for known inputs? Rate, day count, tiers, rounding, fees, schedules — this is the money testing pyramid in [core_banking_systems_guide.md](core_banking_systems_guide.md) §7.10, and the known-value testing methodology in [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §8. A functional test is silent about the migration.
- **Conversion testing** asks: is the data now in the target the data that was in the source, and does it still mean what it meant? This is the reconciliation of §9 plus the attribute sample, and it is silent about whether the target's product rules are correct.

A programme that reports "all tests pass" is reporting on one of the two. The one that will be questioned after go-live is the other.

### 11.2 Production-like data, and what "production-like" has to mean

A migration tested on a synthetic dataset of a few thousand accounts has been tested on a different problem. Production-like means: the volume (which sets batch windows and timeouts, and at the scale of a real book is the difference between a load and a conversion); the distribution (the tail populations — accounts in arrears, mature deposits, partially repaid loans, multi-currency accounts, joint accounts, deceased holders — must be present in proportion, not as a curated handful); the referential mess (orphans, duplicates, orphan codes, sentinel dates); and the performance of the reconciliation itself, because a reconciliation that cannot run inside the available window is not a control. Masking is the cost of using production data, and masked data must remain *referentially* consistent: a mask that breaks the link between an account and its collateral turns a conversion test into a test of the mask.

### 11.3 The edge cases that decide whether the conversion is right

| Edge population | What the test must assert |
|---|---|
| **Days in arrears** | The arrears counter and the arrears amount for each stratum (1–29, 30–59, 60–89, 90+) migrate or recompute to the legacy value, or the divergence is listed and waived |
| **Partially repaid loans** | The allocation order (fees, interest, principal, or the product's own order) reproduces the legacy schedule; the outstanding principal is not recomputed from a net balance |
| **Matured deposits** | A deposit that matured before the cutover and was not renewed: principal and accrued paid, account closed. A deposit that matured and was rolled: the renewal rate and renewal date match |
| **Matured with interest still unpaid** | The accrued amount is in the opening record or it is lost to the customer |
| **Overdrawn accounts** | The sign convention survives; the overdrawn balance is not converted into a positive one; the overdraft limit and its expiry accompany it |
| **Closed accounts with a residual balance** | The residual balance either does not exist (it was cleared before the freeze) or the account is migrated open — not closed with a balance nobody owns |
| **Dormant accounts with a charging fee** | The fee run does not resurrect the account or, if it does, the dormancy rule is explicitly tested |
| **Joint holders, mandates, signatories** | All holders and every authority migrate; a payment authorization test on a migrated mandate returns the same decision as the legacy |
| **Multi-currency accounts** | Zero balances in a currency are preserved or the account's currency list is reproduced; no currency is invented with a rate applied |
| **Rate changes mid-term** | The rate history is migrated, not just the current rate, or a re-derivation of the accrued amount is impossible |
| **Loans in non-accrual** | Interest suspension survives; a loan that the legacy stopped accruing on does not start accruing because the flag did not map |
| **Standing orders and direct debits due inside the freeze** | Each instruction is executed once, by the intended system, on its contracted date (§8.3) |
| **Sentinel and impossible dates** | `99999999`, `00000000`, `1900-01-01`, 29 February on a non-leap year — each handled by a rule, not by an exception |
| **The test records** | Absent from the target, with a count showing how many were excluded and why |

### 11.4 The golden dataset

The golden dataset is a versioned file of hand-computed cases with expected values to a stated precision: rate, balance, dates, convention, expected accrual to six decimals, expected posted amount to the cent. It is the contract between the product owner and the engine, and it is the only artefact that survives a vendor's statement that "the engine is correct": the engine is correct for the cases in the file, and the file is the bank's definition of correct. Two disciplines make it useful: it must include the *straddle* cases (a period spanning a year-end, a leap day, a rate change, and — in a migration — the cutover date), and it must be run against the *migrated* data, not only against the engine's unit-test harness, because the golden case that passes in isolation and fails on the migrated book is the one that tells you the opening record was wrong.

### 11.5 What a test can and cannot prove about floating point and rounding

Money in a core is a fixed-point quantity; money in a test harness is often a double-precision float, and the difference is not academic. Verified during this pass by direct execution rather than by assertion:

- In IEEE-754 double arithmetic, `0.1 + 0.2` is `0.30000000000000004`, and a comparison with `0.3` returns false.
- Above 2^53, consecutive integers are not all representable: `1e16 + 1 == 1e16` is true.
- Accumulation drifts: summing `0.01` ten thousand times in double arithmetic gives `100.00000000001425`, while the same sum in exact decimal arithmetic gives `100.00`.
- Rounding is representation-dependent: `round(0.015, 2)` gives `0.01` (because 0.015 is stored slightly below), while exact half-up rounding gives `0.02`; and `round(2.675, 2)` gives `2.67`.
- Where you round changes the answer by a cent: in §16 the two legs of one deposit, each rounded to the cent and then added, total S$3,744.86, while the same period re-derived in one calculation and rounded once totals S$3,739.73 — a S$0.01 difference between "sum of rounded parts" and "rounded sum".

So a test **can** prove that a stated rule was implemented for a stated case, that a migrated field equals its source, that a total ties, and that a known-value expectation is met to a stated precision. A test **cannot** prove that the storage type holds the value the business means, that rounding at one point in the chain is equivalent to rounding at another, or that a rule is the *right* rule — that is a contract question. The practical conclusions: store money as integer minor units or as exact decimal; put the **rounding point** (per accrual, per posting, per statement, per contract) in the mapping register as a product parameter with an owner, exactly as the day-count convention is; and treat "the two implementations differ by one cent" as a finding about the specification, not a defect to be silenced by a tolerance.

A dated example of a legislated rounding rule, and of its scope: Council Regulation (EC) No 1103/97, Article 5, provides that monetary amounts to be paid or accounted for when a rounding takes place after a conversion into the euro unit "shall be rounded up or down to the nearest cent", and that "if the application of the conversion rate gives a result which is exactly half-way, the sum shall be rounded up" (EUR-Lex, CELEX 31997R1103). Its scope is euro conversion, not banking arithmetic generally — and that is the point: a rounding rule becomes binding when a legislature or a contract makes it so, and until then it is a design choice that the migration must record rather than assume.

---

## 12. Failure Modes

### 12.1 What a bad migration looks like to the customer

| Customer-visible symptom | Mechanism | Where it is caught (if it is caught) |
|---|---|---|
| **A missing balance** | The account did not convert; or it converted with a zero balance because the balance field's sign or scale was wrong; or the balance is in a currency with no rate | The customer's first login; the account-level comparison in §9.1 level 4, if the account is in the vector |
| **A balance that moves when nothing happened** | Two sources of the same balance (the migrated value and the target's re-derivation) both live; the availability cache re-computes from a stale input | The first transaction against the account; the "fluctuating balances" reported to the Treasury Committee (HC 1009, Q3) |
| **Double-posted interest** | The legacy's accrued amount is migrated *and* the target re-derives the same period; or the first interest run is executed twice because the cutover replayed a batch | The first interest cycle — which may be a month away, and for a term deposit may be at maturity |
| **A lost direct debit** | The mandate converted without its instruction, or the instruction without its next-due date, or the mandate without its scheme reference; or the collection fell inside the freeze | The return, days or weeks later, and usually the customer's complaint rather than the bank's alert. TSB's customers, per the same record, had "no idea which direct debits and standing orders have been paid" (HC 1009, Q3) |
| **A changed loan maturity** | The maturity date was re-derived from the migrated start date and a different date convention; or the remaining term was recomputed from the balance | Years later, when the customer's final instalment does not arrive. This is the defect class with the longest detection lag in banking |
| **A fee charged that was never charged before** | A product flag migrated to a default; a fee condition that the legacy evaluated in a program | The first fee cycle; the customer's statement |
| **A wrong arrears status** | Arrears recomputed from booking dates rather than value dates, or from a partial payment under a different allocation order | The credit bureau file or the collections call — after the conduct damage |
| **Statements unavailable or wrong** | The history did not migrate and the archive is not reachable from the target's inquiry path; or statement sequencing restarted | The first statement run |
| **Overdraft fees the customer did not earn** | A temporary inability to see a balance caused spending the customer would not have done | Immediately, in complaints — and TSB's answer was to waive all overdraft fees and overdraft interest for April for all customers rather than adjudicate case by case (HC 1009, Q39) |
| **Data confidentiality** | Records exposed to the wrong account holder | Immediately, and it cannot be remediated by a correction. Press reporting of TSB's review said customers were able to see other people's accounts (Computer Weekly, November 2019) |

The pattern in that table is the one worth memorising: **the defects with the shortest detection lag are the ones the customer finds, and the defects with the longest detection lag are the ones only the bank can find** — through the parallel run, the attribute sample and the first full cycles. That is the entire economic case for spending money on the last two.

### 12.2 Detection lag is a function of the product cycle

The customer transacts with a current account every day and with a term deposit once a year. So a current-account defect is detected in hours and a term-deposit defect in months; a loan-maturity defect in years; a tax-withholding defect in a tax year; an arrears defect when the credit bureau file refreshes. This has a direct consequence for test design and for run length: **the test populations must be sampled by detection lag, not by size.** A programme that tests the 95% of accounts whose defects would be found by the customer has tested the cheap defects.

### 12.3 What is actually reversible

Rollback in a core migration is not an undo. It is a distinction between four things:

| Object | Reversible? | Comment |
|---|---|---|
| **The cutover switch** | Yes, if prepared | The legacy can resume being the book of record provided its data is intact, its interfaces can be re-pointed, and it has not been decommissioned. The FFIEC requires conversion plans to include "back-out or rollback plans ... using one or more restart points or reverting to the legacy system or prior version" (§IV.O.1(c)) |
| **A software release in the target** | Yes | Standard release rollback; the target's state is a separate question |
| **Postings accepted by the new core** | Only by reverse migration | Anything the new core posted must be replayed into the legacy for the legacy to be the book of record again. That replay is a migration in the reverse direction, with the same extract, the same mapping and the same reconciliation — executed under time pressure, on a weekend, by a tired team. Very few programmes rehearse it, and the FFIEC's "tested" back-out plan is precisely the requirement that they should |
| **Customer-visible effects** | No | A statement issued, a fee charged, an overdraft used, a payment confirmed, a balance shown on a screen. TSB's remediation for overdraft fees was a waiver for an entire month of customers (HC 1009, Q39): a payment, not a reversal. And a disclosure of one customer's data to another is not reversible at all |

The corollary stated in §1 is therefore not rhetoric: **the software rolls back, the data does not.** A programme that has not rehearsed the reverse migration does not have a rollback plan; it has a rollback intention.

---

## 13. Regulation, Audit and Evidence

### 13.1 What the supervisor expects to see

Three expectations recur across the jurisdictions checked in this pass, and each was read at source.

- **Core conversions carry higher approval bars.** The FFIEC's supervisory handbook states that "conversions of core banking systems require more detailed reviews and higher levels of approvals from management given their significance to delivery of business services, as opposed to a lower level of oversight for routine maintenance of a less critical system", and that in complex implementations approval may be needed from business continuity management, information security and third-party risk management (FFIEC IT Examination Handbook, *Development, Acquisition, and Maintenance*, §IV.O.1(c)). It also lists, among the implementation-phase tasks, "input, import, or convert data and validate the functionality of the system or component using those data", and "create and test back-out or rollback plans".
- **Reconciliation reaches the accounting data.** BCBS 239's Principle 3 requires that "risk data should be reconciled with bank's sources, including accounting data where appropriate", and defines reconciliation as comparing items or outcomes *and explaining the differences* (January 2013, §36(c), fn 17). The same principle sets the standard for the control environment around migrated data: "controls surrounding risk data should be as robust as those applicable to accounting data" (§36(a)).
- **A migration is a scenario against an impact tolerance.** In the United Kingdom, the PRA's operational resilience rules took effect on 31 March 2022, requiring firms to identify their important business services and set impact tolerances for them, and to be able to remain within those tolerances "within a reasonable time and no later than Monday 31 March 2025" (PRA Policy Statement PS6/21 and Supervisory Statement SS1/21; PRA Rulebook Operational Resilience Parts). A core migration is the paradigm case of a severe-but-plausible disruption to an important business service; the tolerance analysis should have been run before the cutover weekend was chosen, not after it.

The supervisory climate was set by the failures, not the theory: the Treasury Committee reported in October 2019 that FCA-reported incidents had risen 187% in a year and that "poor change management is one of the primary causes of IT failures", urging firms to "address any issues identified in their risk management, including ensuring that they have sufficient skills and experience to manage change" (Treasury Committee, *IT failures in the financial services sector*, 28 October 2019, para 104). The same committee had spent the year taking evidence on TSB's migration.

### 13.2 The audit trail, and its retention

The evidence pack for a migration should be a defined, versioned, retained set: the mapping register in each version; the extract control totals and checksums per run; the reconciliation results per level, per cell, per close; the variance register and the waivers with their authority; the parallel-run reports and the classification log; the sign-off statement and the approvals; the golden dataset and its results; and the reverse-migration rehearsal record. This pack is the artefact that answers the auditor's question and the supervisor's question, and its retention is governed by the rules in §4.2 — the shortest of which is five years, and none of which permits an unreadable archive: the US rule requires records to be "filed or stored in such a way as to be accessible within a reasonable period of time, taking into consideration the nature of the record, and the amount of time expired since the record was made" (31 CFR 1010.430(d)).

Two retention traps specific to migration evidence. First, the clock on customer-related records starts at the *end of the relationship*, not at the migration (§4.2), so the evidence pack that supports a customer's balance in 2027 may have to survive until the 2030s. Second, the evidence must be held at the level at which the requirement bites: MAS Notice 626 para 12.2(b) requires any *individual transaction* to be reconstructable, so an evidence pack of control totals — however well reconciled — does not meet it. The evidence that satisfies a reconstruction test is the entries, the rule, and the rate history for that account on that date.

### 13.3 Being able to explain a balance

This is the audit requirement in its practical form: given a balance, produce the entries, the product rule, the rate history and the date convention that produced it. It is the same standard a supervisor applies when asking why a customer was charged what they were charged, and the same standard the interest guide's "recompute mode" exists to meet ([interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §8.3). Two things follow for the migration. The rate history and the balance history must migrate or be preserved, not just the current rate and the current balance — a balance you cannot recompute is a balance you cannot explain. And the cutover itself must be explainable: the reconciliation statement of §9.5 is the document that explains what the balance meant on the day the book changed, and without it a supervisor asking "why is this balance different from the one in last year's return?" gets two systems and no answer.

### 13.4 Data residency is a migration requirement, not an infrastructure preference

Where the record may live is decided before the target is chosen, because it constrains the target. The clearest binding example verified in this pass is India's: the Reserve Bank of India's circular of 6 April 2018 (DPSS.CO.OD No. 2785/06.08.005/2017-18, "Storage of Payment System Data") directs that "all system providers shall ensure that the entire data relating to payment systems operated by them are stored in a system only in India", including "the full end-to-end transaction details / information collected / carried / processed as part of the message / payment instruction", with the foreign leg of a transaction permitted to be stored abroad as well; compliance was required within six months and to be reported by 15 October 2018, with a System Audit Report from a CERT-In empanelled auditor by 31 December 2018. The RBI's published FAQ clarifies the processing boundary: processing abroad is not barred, but "the data should be deleted from the systems abroad and brought back to India not later than the one business day or 24 hours from payment processing, whichever is earlier."

Singapore's requirement is softer but real, and it is an accounting one: where a company's accounting records are kept outside Singapore, "there must be sent to and kept at a place in Singapore ... such statements and returns with respect to the business dealt with in the records so kept as will enable to be prepared true and fair financial statements" (Companies Act 1967, s.199(4)). For a migration this is a data-flow requirement: the Singapore entity's books must be reproducible from data held in Singapore, which means the migration's target-of-record decision (which region, which entity) is also a legal decision. The test to apply to every record type in the inventory of §2 is the same three-part question: where may it be stored, where may it be processed, and how long may it be retained.

### 13.5 Consent is a migration gate held by someone outside the programme

The clearest modern example is Intesa Sanpaolo's migration of customers to Isybank. In November 2023 Italy's competition authority ruled that the bank had to obtain explicit consent from the roughly four million clients it planned to move on the basis of their digital habits; by May 2024 the bank had moved more than 350,000 existing customers against an original target of 2.3 million, and its chief technology officer told Reuters that the infrastructure "has proven reliable, we've successfully tested it with as many as 20 million accounts" while the commercial migration timetable lay "in tatters" (Reuters, 3 May 2024). The technical migration was not the constraint. A consent requirement was — and the authority that imposed it was a competition regulator, not a prudential one.

The programme lesson: the migration gate is held by whoever has to consent, which is not always the supervisor you have been briefing. The inventory phase should name, per entity and per jurisdiction, every consent, notice or approval that the movement of these records requires, and the evidence that it has been obtained. A migration that is technically complete and consent-incomplete has not been tested; it has been scheduled.

### 13.6 What could not be confirmed

Two claims in circulation were checked and did not survive. The OCC's Bulletin 2025-24 (6 October 2025) is about examination frequency and scope for community banks, effective 1 January 2026 — it does not make core migration a supervisory focus area and says nothing about data migration integrity at each stage, contrary to how it is cited by several vendor blogs; and no general obligation in Singapore or the United Kingdom to notify a supervisor of, or obtain approval for, a core migration was verified in this pass, although the PRA's impact-tolerance regime effectively requires the migration to be inside the resilience analysis. Both are recorded in §17.2. ---

## 14. The Programme Shape

### 14.1 Who owns data migration

The workstream has a named accountable executive and reports independently — the organising principle already stated in [core_banking_systems_guide.md](core_banking_systems_guide.md) §8.10, where data migration "is its own workstream with its own leadership, starting before vendor selection" and "reports status independently rather than hiding inside integration". Three roles inside it must be different people:

- **The accountable executive** owns the outcome (the opening record and the sign-off) and the schedule consequence of not having it. Business, not technology.
- **The data migration lead** owns the inventory, the mapping register, the conversion, the parallel run and the defect population.
- **The reconciliation authority** owns the comparison and the waiver decision: a finance controller or delegate who does not report to the migration lead, and where the separation is what makes the sign-off of §9.5 worth the paper. In BCBS 239 terms this is the governance principle applied to a project: controls surrounding this data are to be "as robust as those applicable to accounting data" (Principle 3, §36(a)).

The single most common structural error is to make the reconciliation authority report to the person who wants to go live. The second most common is to leave the data workstream inside the technology programme, where its schedule is set by software readiness (§15.3 shows why that is exactly backwards).

### 14.2 Why it starts before vendor selection

Four reasons, each of which is a cost if ignored:

1. **The inventory is the requirement.** No credible target selection can be made without knowing that the bank holds 11 mandate types, a 30-year rate history, joint holders with either-or signing, and a product whose interest is computed by a job nobody owns. Selection criteria written before the inventory describe the market's products, not the bank's data.
2. **The target's data model is tested against the inventory, not against the demo.** The question "does the target support per-contract day-count conventions for migrated deposits?" (§16) has a yes/no answer that changes the migration plan, and it is answerable only from the inventory.
3. **Profiling takes longer than selection.** The vendor selection is a procurement exercise with a timetable; the profiling of 1.3 billion records is not. Starting profiling in parallel with selection is the only way the mapping phase begins with facts.
4. **The vendor's migration estimate is built on its own template.** A vendor quotes a migration for a book like the ones it has migrated. The bank's exceptions — the duplicates, the orphan codes, the undocumented conventions — are exactly what the quote excludes. Profiling before contracting is how scope is negotiated with evidence rather than discovered in change control.

### 14.3 The run-down board

One page. Open variances, by age, by amount, by owner; the count and the trend; the mapping decisions outstanding with their dates; the waivers granted and by whom; the readiness gates and their evidence; the next close. It is reviewed by the accountable executive daily during the parallel run and weekly at the steering committee, and it is the only status report that matters, because it is the only one denominated in the thing that decides the date. A programme reporting "92% of test cases passed" and an unaged variance list is reporting the wrong number.

### 14.4 The cutover readiness gate

The gate is a list, and each line needs an artefact, not a status colour:

| Gate | Evidence required | Owner |
|---|---|---|
| Inventory complete | Counts by record type, including the orphan and test populations | Data lead |
| Mapping signed | Register at its final version, every row with an owner | Product owners |
| Exception list closed or decided | Unmapped-value list with a decision and a date per line; no open positions | Data lead |
| Rehearsals passed | Final rehearsal produced the final opening record; timing within the window | Data lead |
| Reconciliation to tolerance | Grid of §9.2 at the agreed tolerance for the agreed number of consecutive closes | Reconciliation authority |
| Run-down at zero | Board showing no open variance without a waiver | Reconciliation authority |
| Attribute sample clean | Sample results with the edge populations of §11.3 included | Reconciliation authority |
| Derived results reproduce | First interest cycle, fee run and statement reproduced, account by account | Product owner |
| Reverse migration rehearsed | Documented, timed and reconciled replay from target to legacy | Data lead + operations |
| Consents and notices | Evidence per entity and jurisdiction (§13.5) | Compliance |
| Customer comms and complaints | Script, capacity, fee-waiver authority decided in advance | Operations |
| Rollback decision point | Named person, named hour, named criteria (FFIEC "tested back-out") | Accountable executive |

The gate is held by the reconciliation authority, not by the sponsor, and a gate that is "amber" is closed. Section 15.4 is the argument that this table is the place where the whole thesis can be quietly abandoned.

---

## 15. The Case Against the Thesis

This section states the objections as strongly as the evidence allows, and does not declare a winner. Two of them are strong enough that a reader should leave this guide less confident than they entered it, which is the correct outcome of an honest argument.

### 15.1 "Migrate nothing: open a new book and run the old one to maturity"

**The objection.** Most of a core's pain is in the closed book: the loans amortising for another twenty years, the deposits nobody will renew, the products that exist only to be paid off. Launch a new core as a new book — new customers, new products — and let the old ledger run to maturity, losing one account per month until there is nothing left to move. No mapping, no opening record, no reconciliation, no cutover. The industry has already done this at scale: Intesa Sanpaolo built Isybank on Thought Machine's Vault as a new digital bank in 2023 and, on Reuters' account, "used Isybank as a testing ground for a full cloud shift" before migrating the main bank, and by July 2026 had moved more than 800 applications to Google Cloud and decommissioned an equal number (Reuters, 3 May 2024 and 2 July 2026).

**The strongest form.** The strategy is technically sound and its arithmetic is better than a migration's: a closed book's balances only fall, its defects only matter to the customers who remain, and the new book is clean by construction — which disposes of §6 entirely. It also converts a big-bang risk into a slow one, and slow risks are the ones a bank can manage.

**What the evidence says.** It is a strategy for the book, not for the bank, and the evidence of the last three years includes its limits. Intesa's movement of *existing* customers was stopped not by technology but by a consent requirement: Italy's competition authority ruled in November 2023 that the bank needed explicit consent from the roughly four million clients it planned to move, and by May 2024 it had moved more than 350,000 against a target of 2.3 million (Reuters, 3 May 2024). The old book still has to be run: the licence, the support contract, the infrastructure, the interfaces and the people who know the product rules do not shrink in proportion to the balance. And the strategy answers only "how do we avoid moving the loan book"; it does not answer "what does the customer with a 2019 loan and a 2027 current account see", which is the same two-ledger problem as §7.2's phased migration. Running two books is phasing with no end date.

### 15.2 "Buy the vendor's migration tooling"

**The objection.** The vendors have solved this. Temenos publishes packaged Migration Services — "Data Migration Advisory and Data Migration Assist" — describing "defined migration scope", a "governed migration approach" and "structured data validation" with "comprehensive validation frameworks" supporting "reconciliation, data quality checks, and audit readiness" (Temenos, *Migration Services* factsheet, July 2026). Third-party tools advertise pre-built target models and validated mappings: Hopp, a Temenos-validated data migration tool listed on Temenos Exchange, claims "every phase from data analysis, data mapping, transformation and validation to testing and tracing and finally reconciliation and audit of final migration result"; Validata claims migrations "in less than 7 months" reducing cost "by up to 50%" (vendor marketing, retrieved December 2026 — claims not independently verified). Buying the tool is faster and cheaper than building one, and the tool has done this before.

**Where the objection breaks.** The tool automates the mechanical work — extract, transform, load, validate, reconcile, report — and it is genuinely better at that than a bank is. It cannot make the three decisions this guide is about: what a defaulted value means, who owns an unmapped code, and what the opening record declares. Those decisions are the workstream, and they are what the tool's "business rules definition" phase consumes. A tool fed an undecided mapping produces a conversion that reconciles to a rule nobody agreed. And the claim that the tooling shortens the schedule is a claim about the mechanical phase of a schedule whose critical path is the decisions.

### 15.3 "The risk is the interfaces, not the data"

**The objection, and it is the strongest one in this guide.** TSB's migration of 5.2 million customers and 1.3 billion records over a weekend was, in the Chief Executive's account, a data migration that "went smoothly" and "balanced to the penny" — £31 billion of customer balances carried across — and the bank was still broken for weeks because the platform could not support simultaneous logins, middleware failed, and customers could not see their own balances (Treasury Committee, HC 1009, 2 May 2018, Q2, Q72 and Q74). If the data workstream's deliverable was a reconciliation to the penny, that deliverable was *delivered* at TSB and the bank still failed. The date was decided by channel capacity, call-centre capacity and platform performance, not by the ledger.

**Where this damages the thesis, precisely.** If the thesis is "prove the ledger agrees to the cent and the migration succeeds", TSB falsifies it, and no amount of variance register prevents it. The narrow form of the thesis is wrong. The defensible form is wider and slower: the deliverable is a reconciliation not only of the ledger but of everything the customer's record is used to produce — balances, statements, limits, instructions, availability — and the interfaces are therefore *in scope as data* (§2.2). Under that form, "the interfaces are the risk" is not an objection to the thesis; it is a statement that the inventory was incomplete. But a reader should notice that the wider form is a claim about programme scope, not about data, and that it is the version that the industry actually needs and the version that costs the most to deliver.

### 15.4 "The real cutover killer is the run-down of the parallel run"

**The objection.** The reconciliation is not the risk; the *schedule* is. Two systems running against the same book diverge; the run-down never reaches zero cleanly; each week costs real money (the FFIEC itself notes the "additional resources (e.g., costs, personnel, and time)" of parallel implementation); and every difference the run finds turns out to be a rule that existed only in the legacy code (§10.5), which is unbounded scope. The programme therefore reaches its go-live date with a residual run-down and goes live anyway, having spent the money. On this account the run-down is where migrations die — not because the data is wrong, but because "zero" is unreachable and the stopping rule is a political decision taken by people who have already spent the budget.

**Where this damages the thesis.** It is correct about the mechanism. This guide's own §10.2 says the run's duration is set by an evidence criterion fixed in advance, and that a programme that moves the criterion has cancelled the run. But nothing in the argument makes the achievement of that criterion likely; it makes it checkable. And the objection's corollary is the uncomfortable one: if a parallel run of unbounded length is unaffordable, then the honest programme designs a *short* run with a *small* scope — a subset book, a fixed number of cycles — and declares what it did not compare. That is a defensible design. What is not defensible is a long run with a moved criterion.

### 15.5 "Reconciliation is theatre"

**The objection.** A signed reconciliation is a document produced by the people who want the project finished, for an audience that cannot reproduce it. Totals are chosen, waivers absorb the rest, suspense holds what nobody looked at, and the statement is signed in a committee. TSB balanced to the penny and could not serve its customers for a month; that is what a reconciliation that answers the wrong question looks like. Worse, the theatre is expensive: a reconciliation harness, a variance register and a parallel run cost salaried people and months, and the money spent proving the balances right was arguably better spent on platform capacity.

**Where this damages the thesis.** The theatre objection cannot be refuted by a definition, but the definition is the right answer: the regulator defines reconciliation as comparing items or outcomes *and explaining the differences* (BCBS 239, fn 17), so a totals-only reconciliation that produces no explanation is, by the regulator's own definition, not a reconciliation. The features that keep it from being theatre are specific and all of them are in §9: the independent waiver authority, the disclosed suspense balance, the per-account vector that localises, the adversarial attribute sample drawn by detection lag, the sign-off whose text is fixed before the work starts, and the gate held by someone who is not the sponsor. Remove all six and the objection wins. Keep all six and the objection still wins in the one case that matters: a reconciliation is a statement about a population at a date, and a bank can satisfy every one of these controls and still have been unable to serve its customers on the Monday.

---

## 16. A Cymbal Bank Worked Example: The Deposit That Straddled the Cutover

Cymbal Bank is migrating its SGD deposit book from Cymbal's legacy core to a new core. The cutover is the New Year weekend: the legacy is the book of record through the close of business on **Thursday 31 December 2026** (date *D*); the new core is the book of record from **1 January 2027**, with 1 January a public holiday, 2–3 January a weekend, and the first business day on the new core **Monday 4 January 2027**. The opening record is therefore the legacy's position at the close of 31 December 2026, and the freeze runs from the last legacy extract on the evening of 31 December to the first new-core posting on 4 January.

The product: a 6-month SGD term deposit, principal **S$250,000**, rate **3.00% p.a.**, value date **1 October 2026**, maturity **1 April 2027**, interest payable at maturity, no compounding. The legacy's product table computes interest on **30/360** (the ISDA "30/360" or "Bond Basis" convention, 2006 Definitions §4.16(f): a 360-day year of twelve 30-day months). The new core's standard SGD term-deposit variant computes on **Actual/365 (Fixed)** (ISDA 2006 Definitions §4.16(d): actual days divided by 365). The customer's contract states the rate and the dates; the convention lived in the legacy product table, as conventions do.

### 16.1 The legacy's accrued amount at D

The legacy accrues daily and posts monthly, so at D it holds an accrued-but-not-posted amount for the period 1 October 2026 to 31 December 2026. Days are counted as 30/360 requires:

```
days (30/360) = 360(Y2-Y1) + 30(M2-M1) + (D2-D1)
              = 360(2026-2026) + 30(12-10) + (31-1)
              = 0 + 60 + 30
              = 90 days

accrued = P x r x days/basis
        = 250,000 x 0.03 x 90/360
        = 1,875.00                      (exactly — no rounding needed)
```

The actual number of days from 1 October 2026 to 31 December 2026 is **91** (October 30 remaining, November 30, December 31, counting the 31 December close). The 30/360 formula gives 90, and the missing day is the 31st of October: the month term counts the two-month span from 1 October to 1 December as 60 days where it is actually 61, and the remaining span to 31 December is counted correctly at 30 days. The ISDA exception for a 31st month-end does apply here — the period does not start on the 30th or 31st, so December is not shortened to a 30-day month — but that exception is about the end date, and the day is lost in October. The variant matters too: under 30E/360, which shortens a 31st month-end regardless of the start date (§4.16(g)), the answer would be 89 days, not 90. So two conventions differ by exactly one day of *count*, and then by their denominators in the opposite direction, because 365 is a larger divisor than 360.

```
new core's re-derivation = 250,000 x 0.03 x 91/365
                          = 1,869.863014
                          = 1,869.86        (to the cent)

difference at D           = 1,875.00 - 1,869.86
                          = 5.14            (exact: 5.136987)
```

**Do not read that S$5.14 as one day of interest.** One day of interest on this deposit at 3.00% on an Actual/365 basis is S$20.55 (250,000 × 0.03 / 365 = 20.547945); on the legacy's 360 basis it is S$20.83. The S$5.14 is not either of those numbers, because two changes are netting against each other: the extra day of *count* alone (90 → 91 days at 360) would add S$20.83, and the basis change alone (360 → 365 at 91 days) would subtract S$25.97. The net is −S$5.14. And the S$5.14 is itself occasionally mis-stated because the exact difference is S$5.136987, which is S$5.14, while the difference between the two *rounded* components (1,875.00 − 1,869.86) is also S$5.14 but the difference between two rounded *totals* is S$5.13 — the cent moves depending on where the rounding happens (§11.5). The lesson of §16 is not the S$5.14. It is that a one-day count difference and a basis change are not the same thing, and that a migration which reasons about conventions in words rather than in formulas will get the sign wrong.

### 16.2 The opening-record arithmetic, and the two declarations

The bank must declare *A(D)* — the accrued amount in the opening record — and it has two coherent declarations, with different consequences for the customer's maturity proceeds on 1 April 2027 (a further 91 actual days from D).

**Declaration A — carry and grandfather (legacy's number prevails).** *A(D) = S$1,875.00 per account*, established by an opening journal: debit interest expense, credit accrued interest payable, S$1,875.00. The migrated deposit is configured on the new core as a legacy-convention variant (30/360 for the remaining term), so the forward accrual is 90 days 30/360 = S$1,875.00 and the maturity proceeds are S$250,000 + 3,750.00. This is the number the contract and the customer's last statement implied. It requires the new core to support a per-contract convention variant for a migrated population — a product-variant capability, which is a selection question (§14.2) and a configuration question, not a mapping detail.

**Declaration B — re-derive (the target's convention prevails).** *A(D) = S$1,869.86 per account*, posted from the re-derivation. The forward accrual from 1 January 2027 to 1 April 2027 is 91 actual days on Actual/365 = S$1,869.86, and the maturity proceeds are S$250,000 + 3,739.73. No grandfathering variant is needed. The customer receives S$10.27 less than the legacy convention implied at the start, and the bank has moved the convention on a contract that did not state one.

There is a third outcome, and it is the one that actually happens when nobody decides: **Declaration A's journal is posted from the migrated field while the new core's interest run re-derives the same period**, producing S$1,875.00 in the ledger and S$1,869.86 in the engine's calculation for the identical period. That S$5.14 has no owner, both sides are internally correct, and it lands where anything unresolved lands: the migration suspense account, one line per account, at S$5.14. On a book of, say, 1,000 such deposits (illustrative, not a measured population) that is S$5,140.00 in suspense, unexplained, with no decision behind it — and the sign-off of §9.5 cannot honestly be signed, because the suspense balance *is* the size of the undecided question.

### 16.3 What the reconciliation says

At the cutover, the grid of §9.2 for the product "6-month SGD term deposits, principal migrated, accrued" reports, per entity and per currency:

| Level | Legacy | Target | Result |
|---|---|---|---|
| Count | n accounts | n accounts | Ties |
| Principal control total | Σ principal | Σ principal | Ties |
| Accrued control total (Declaration A) | Σ legacy accrued (S$1,875.00 each) | Σ target accrued (S$1,875.00 each) | Ties |
| Account-level vector (principal, rate, value date, maturity, convention, accrued) | — | — | Ties under A; **fails on the convention attribute** under B |
| Derived result — the new core's first interest run for the period to maturity | Legacy's projected maturity interest, 30/360 | 30/360 (A) or Actual/365 (B) | Ties under A; differs by S$10.27 per account under B |

The important observation is what the reconciliation *cannot* do. It cannot tell the bank which declaration is right: under declaration A every level ties and the customer gets the legacy answer; under declaration B the level-4 vector fails on the convention attribute and every level above it still ties, because both sides compute consistently within themselves. A bank that equates "the reconciliation passes" with "the opening record is correct" will choose A or B by accident, on whichever setting the migration team happened to configure. **The reconciliation converts the risk from "we might be wrong" into "we must decide, and here is the population and the amount."** That is the whole of this guide's thesis, at the scale of one deposit.

### 16.4 The disposition: the register line that follows from the decision

Whichever declaration is signed, the programme's output for this product is a line in the variance register and a paragraph in the sign-off:

- **If A:** the variance is a *waiver*, not an error: population = migrated SGD term deposits whose accrual period straddles D (count n), amount S$5.14 per account, total S$5.14 × n, cause = day-count convention divergence (30/360 to Actual/365 Fix on a 90/91-day stub), owner = head of deposits, waiver authority = finance controller, expiry = at maturity of each deposit, remediation = none (the customer is paid the legacy amount). The sign-off records that the bank honoured the legacy convention for the remaining term and that the product variant is decommissioned at maturity.
- **If B:** the variance is a *fix* with a customer consequence: the re-derivation stands, the register records a conduct review of the affected population, and the bank decides whether the S$10.27 per account difference is a goodwill credit (1,000 accounts, S$10,270 at the illustrative population — the arithmetic of a conduct decision, not a rounding adjustment).
- **If neither is decided:** the suspense line is the deliverable, and the honest sign-off says so: "S$5.14 per account on population n, suspense account 2450-00, owner unassigned, clearance plan pending the opening-record declaration."

Either declaration is defensible; the difference between them is a customer-outcome difference, and the only indefensible position is the one where the decision is not made and the bank discovers the answer at the maturity date. That is what makes the opening record a decision with a signature on it rather than a conversion run.

---

## 17. Claims Audit, What Could Not Be Verified, Glossary, Cross-References and The Close

### 17.1 Claims Audit

| Claim | Source read during this pass | Date of source | Status |
|---|---|---|---|
| TSB migrated 5.2 million customers / 1.3 billion records over the weekend of 21–22 April 2018; "the bank balanced to the penny"; £31 billion of customer balances; ~50% of login attempts succeeded initially; all overdraft fees and interest for April waived for all customers; standing orders paid but "late being recognised" | Treasury Committee, *Oral evidence: Service Disruption at TSB*, HC 1009, Q2, Q3, Q5, Q39, Q72, Q74 (Paul Pester, TSB CEO) | Hearing 2 May 2018; ordered published 2 May 2018 | Verified at source (parliamentary record read) |
| Sabadell announced "successfully completed the TSB technology migration" on Monday 23 April 2018 | Same, Q8 (Miguel Montes, Sabadell COO) | 2 May 2018 | Verified at source |
| Slaughter and May independent review: big bang / single-event migration, insufficient consideration of the risks, platform and operator not ready, testing offline not live, >2,000 testing defects at go-live with 800 reported to the board, fraud attacks at 70× normal at peak | BBC, "TSB lacked common sense before IT meltdown, says report" (reporting the review); Computer Weekly, "TSB programme pulled apart in report on IT meltdown" (262-page report, "big bang" phrasing); TSB news release "TSB Board publishes independent review of 2018 IT Migration" | 19–20 November 2019; TSB release 2019 | Verified at source as *reported*; the review itself was not read |
| TSB 2018 cost £330m; £125m customer compensation; £49.1m fraud; 204,000+ complaints | Guardian, "TSB computer meltdown bill rises to £330m", reporting TSB's results | 1 February 2019 | Verified at source as reported |
| Up to 1.9 million customers locked out; 5 million customers over the year | Guardian / BBC reporting | 2019 | Verified at source as reported |
| Some TSB customers could see other customers' accounts | Computer Weekly | November 2019 | Verified at source as reported |
| Core banking conversions require "more detailed reviews and higher levels of approvals"; conversions scheduled on long weekends; parallel / pilot / phased implementation defined; create and test back-out or rollback plans; convert data and validate with it | FFIEC IT Examination Handbook, *Development, Acquisition, and Maintenance*, §IV.O.1(c) | Retrieved December 2026 | Verified at source |
| Reconciliation = "comparing items or outcomes and explaining the differences"; Principle 3 accuracy and integrity; controls as robust as accounting data; reconcile with accounting data | BCBS, *Principles for effective risk data aggregation and risk reporting* | January 2013 | Verified at source (PDF read) |
| MAS Notice 626 record keeping: 5 years after termination / completion; transaction records including what is needed to "explain and reconstruct"; any individual transaction reconstructable; STR/investigation retention on direction | MAS Notice 626 (FSM Act), paras 12.1–12.6 — version dated 28 March 2024, last revised 30 June 2025 | Issued 28 Mar 2024; revised 30 Jun 2025 | Verified at source (PDF read) |
| Companies Act 1967 s.199: records that "sufficiently explain"; 5 years from end of financial year; overseas records require statements and returns kept in Singapore | sso.agc.gov.sg, Companies Act 1967 s.199(1)–(4) | Current at retrieval, December 2026 | Verified at source |
| IRAS: records retained at least 5 years from the relevant Year of Assessment | iras.gov.sg, record-keeping requirements page | Retrieved December 2026 | Verified at source (page text) |
| UK MLR 2017 reg 40: 5 years from completion / end of relationship; no requirement beyond 10 years for relationship transaction records; deletion after expiry | legislation.gov.uk, SI 2017/692 reg 40 | Current at retrieval | Verified at source |
| US 31 CFR 1010.430(d): five years; "accessible within a reasonable period of time" | eCFR, 31 CFR 1010.430 | Current at retrieval | Verified at source |
| PRA operational resilience: impact tolerances set by 31 March 2022; remain within them "within a reasonable time and no later than Monday 31 March 2025" | PRA PS6/21 and SS1/21; PRA Rulebook Operational Resilience Parts | Published 29 March 2021; SS1/21 effective 31 March 2022 | Verified at source |
| Treasury Committee: FCA-reported incidents up 187% in a year; "poor change management is one of the primary causes of IT failures" | Treasury Committee, *IT failures in the financial services sector*, para 104 and report text | 28 October 2019 | Verified at source (report text) |
| RBI: entire payment system data stored only in India; 6-month compliance, report by 15 Oct 2018; SAR by 31 Dec 2018; processing abroad permitted but data returned within one business day or 24 hours | RBI circular DPSS.CO.OD No. 2785/06.08.005/2017-18 and RBI FAQ | 6 April 2018 | Verified at source |
| ISDA day-count definitions: "Actual/365" eliminated as a designation for actual/actual in the 2006 Definitions; Actual/365 (Fixed) = actual days/365; 30/360 Bond Basis = 360-day year of twelve 30-day months, with the 31st-day exceptions | ISDA, *2006 ISDA Definitions*, §4.16 and the accompanying Day Count Fractions note | 2006 | Verified at source |
| Intesa Sanpaolo: competition authority required explicit consent from ~4 million clients (November 2023); >350,000 moved against a 2.3 million target; CTO "successfully tested it with as many as 20 million accounts" | Reuters, "Intesa targets new digital-only clients after antitrust blow" | 3 May 2024 | Verified at source as reported |
| Intesa completed cloud migration of core IT systems; >800 applications migrated, equal number decommissioned; Isybank used as a testing ground | Reuters (via Yahoo Finance), "Italy's Intesa shifts core IT banking systems to Google's cloud technology" | 2 July 2026 | Verified at source as reported |
| CBA: 16 million active customer accounts; 40% of Australian payments; SAP core; 18-month migration; "three dress rehearsals ... did five in the end"; 54 crews in testing; cutover target "eight hours or less" where peers took >30 hours; offline 3 hours | Commonwealth Bank newsroom, "Align, focus and believe: Lessons from Commonwealth Bank's core banking transformation" | March 2026 | Verified at source |
| Temenos Migration Services (advisory/assist, migration blueprints, structured validation); Hopp Temenos-validated tooling on Temenos Exchange; Validata's "less than 7 months" and "up to 50%" claims | temenos.com Migration Services factsheet; temenos.com solution provider page for Hopp; validata-software.com | Factsheet dated July 2026; pages retrieved December 2026 | Vendor claims; the factual descriptions of the offerings verified, the performance claims not independently verified |
| "Shadow ledger" as a mirroring of balances beside the main core | Matera, AWS technical article on "Digital Twin" | Retrieved December 2026 | Vendor description; the term is not a supervisory one |
| € conversion rounding: "rounded up or down to the nearest cent"; exactly half-way rounded up | Council Regulation (EC) No 1103/97, Article 5, EUR-Lex CELEX 31997R1103 | 17 June 1997 | Verified at source; scope is euro conversion |
| IEEE-754 behaviour: 0.1+0.2 = 0.30000000000000004; 1e16+1 == 1e16; 10,000 × 0.01 in float = 100.00000000001425; round(0.015,2) = 0.01; round(2.675,2) = 2.67 | Direct execution of Python 3 (IEEE-754 double) and exact decimal arithmetic during this pass | December 2026 | Verified by execution |
| §16 arithmetic: 90 days 30/360 (Bond Basis) and 89 days under 30E/360 for 1 Oct 2026 → 31 Dec 2026, against 91 actual; 90 days 30/360 for 1 Jan → 1 Apr 2027; S$1,875.00 at 90/360; S$1,869.86 at 91/365; difference S$5.136987; component-rounded totals S$3,744.86 vs S$3,739.73 (S$5.13); full 182 days S$3,739.73; full 180/360 S$3,750.00 | Re-derived with exact decimal arithmetic and the ISDA §4.16(f)/(g) formulas, executed during this pass | December 2026 | Verified by execution |

### 17.2 What Could Not Be Verified

- **A general obligation to notify or obtain approval from the supervisor for a core migration.** Nothing of the kind was found for Singapore or the United Kingdom in this pass. The PRA's impact-tolerance regime (SS1/21) effectively requires the migration to sit inside the resilience analysis, and the FFIEC expects internal approvals at a higher level for core conversions, but the claim one hears at conferences — that a core cutover requires a regulator's consent — is **not verified here**, and the one verified instance of a consent requirement was imposed by a competition authority (Italy's AGCM, per Reuters, 3 May 2024), not a banking supervisor. Treat consent requirements as entity- and jurisdiction-specific and verify them for the specific books being moved.
- **OCC Bulletin 2025-24 as a migration-related supervisory expectation.** Widely cited in vendor blogs as making "data migration integrity" a supervisory focus area with assessment "at each stage". The bulletin itself (6 October 2025, effective 1 January 2026) is titled "Examinations: Frequency and Scope for Community Banks" and concerns eliminating mandatory examination activities for community banks; it contains no such requirement. The claim is **rejected** here, and the bulletin should not be cited for it.
- **TSB figures taken from the Slaughter and May report itself.** The 262-page report (reportedly costing £25m) was not read in this pass; the "big bang", "single-event implementation", "more than 2,000 defects / 800 reported", "testing offline" and "70× fraud" points are taken from BBC and Computer Weekly reporting of it, and the £330m cost, compensation, fraud and complaint figures from the Guardian's report of TSB's results. The TSB news release of November 2019 was read, and its statement that "the final migration of customer data was completed with every customer account transferred to the penny" corroborates the balance claim independently.
- **The 1.3 billion record composition.** The figure is the Chief Executive's; no breakdown by record type was published, so the "roughly 250 records per customer" ratio in §2.3 is arithmetic on that figure, not a measured decomposition.
- **Whether any UK or Singapore bank has published a complete, audited migration reconciliation.** None was located. The published record is of outcomes and costs, not of reconciliation statements; the worked example in §16 is therefore illustrative in its population and exact in its arithmetic.
- **Vendor performance claims.** Validata's "less than 7 months" and "up to 50%" cost reduction, and Hopp's / Temenos' claims about the completeness of their coverage, are vendor marketing and were not independently verified; they are quoted in §15.2 as claims, not as facts.
- **MAS Notice FSM-N05 (technology risk) recovery-time figures.** Not attempted in this pass; no downtime or recovery-time figure is asserted here.

### 17.3 Glossary

- **Opening record** — the declaration of what the new ledger holds on day zero: the date, the balances carried, the components re-derived, the convention that prevails and the journal that establishes it. §3.6.
- **Opening-record date (D)** — the close of business on the last day the legacy is the book of record; the new core is book of record from D+1. §8.2.
- **Accrued but unposted** — interest computed to the opening-record date and not yet posted; the hardest component to migrate because it must be posted or re-derived. §3.2, §16.
- **Freeze / freeze matrix** — the interval in which the legacy stops accepting instructions and the new core starts, recorded per channel, rail, book and currency. §8.1.
- **Cutover weekend** — the freeze's calendar container; a three-part unit of accrual days, batch cycles and calendar events. §8.5.
- **Mapping register** — one row per field or code set with source, target, rule, default, owner and evidence. §5.1.
- **Defaulted mapping** — a value invented for a record whose source is empty or unrecognised; permissible only when counted, owned and disclosed. §5.1.
- **Unmapped-value exception list** — the work queue of codes the rule does not cover; closed by decision, not by time. §5.2.
- **Control total** — the sum of a population by product, entity or currency, compared between source and target. §9.1.
- **Account-level vector / hash** — the fixed attribute vector (and its digest) compared per account; localises a difference but does not explain it. §9.1.
- **Variance register** — one line per difference, with owner, amount, decision, waiver authority and expiry. §9.3.
- **Waiver** — an authorised, amount-limited, time-limited acceptance of a difference by someone independent of the defect. §9.3.
- **Suspense** — the ledger of what did not tie; visible, aged, owned, and not a substitute for a decision. §3.4, §9.4.
- **Parallel run** — both systems live on the same book for real business dates, with comparative evidence as the output. §10.1.
- **Shadow ledger** — a target engine mirroring balances beside the main core without becoming the book of record; proves the engine, not the opening record. §7, §10.1.
- **Rehearsal / dress rehearsal** — a run of the cutover procedure against a fixed copy; proves the procedure, not the data. §10.1.
- **Run-down** — the count and amount of unreconciled differences, by age, converging on zero under a stopping rule fixed in advance. §10.2.
- **Timing difference** — a difference that disappears when both sides are compared at the same as-of date on the same value date. §10.4.
- **Detection lag** — the interval between a defect existing and anyone noticing; a function of the product cycle. §12.2.
- **Reverse migration** — replaying the target's postings back into the legacy so that the legacy can be the book of record again; the only real rollback. §12.3.
- **Day-count convention** — the rule for the fraction of a year; a product parameter, and a mapping decision that must be mapped as a formula. §5.3, §16.
- **30/360 (Bond Basis)** — 360-day year of twelve 30-day months, with the 31st-day exceptions in ISDA §4.16(f). §16.
- **Actual/365 (Fixed)** — actual days divided by 365; ISDA §4.16(d). §16.
- **Golden dataset** — versioned hand-computed cases with expected values to a stated precision; the bank's definition of correct. §11.4.
- **Cutover readiness gate** — the evidence-based list a conversion must satisfy, held by the reconciliation authority. §14.4.

### 17.4 Cross-references

Core platform, architecture patterns and the modernization decision framework (not repeated here): [core_banking_systems_guide.md](core_banking_systems_guide.md) — its §7 (7.1–7.10) and §8 (8.1–8.11), in particular §8.9 on migration risk and §8.10 on organising the programme. The interest and posting machinery: [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) (day-count conventions, accrual, EIR, golden tests) and [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) (balance components, opening journals, suspense). Core operational processes: [core_banking_processes_guide.md](core_banking_processes_guide.md). Data models and the target's object model: [data_models_banking_insurance_guide.md](data_models_banking_insurance_guide.md), [temenos_data_model_guide.md](temenos_data_model_guide.md), [oracle_flexcube_data_model_guide.md](oracle_flexcube_data_model_guide.md). Limits, collateral and the customer view: [banking_limits_domain_guide.md](banking_limits_domain_guide.md), [retail_banking_end_to_end_processes_guide.md](retail_banking_end_to_end_processes_guide.md). Payments and exceptions: [payments_hub_guide.md](payments_hub_guide.md), [payment_exception_repair_processing_guide.md](payment_exception_repair_processing_guide.md). Resilience and regulatory data: [operational_resilience_framework_guide.md](operational_resilience_framework_guide.md), [financial_risk_compliance_systems_guide.md](financial_risk_compliance_systems_guide.md), [risk_data_aggregation_guide.md](risk_data_aggregation_guide.md). Technology and programme: [../technology/change_data_capture_solutions_guide.md](../technology/change_data_capture_solutions_guide.md), [../technology/event_stream_processing_guide.md](../technology/event_stream_processing_guide.md), [../management/business_case_development_guide.md](../management/business_case_development_guide.md).

### 17.5 The Close

A core migration is not a technology project with a data workstream attached. It is a decision about what the ledger means on a date, taken in public, once, and written down. Everything that a programme calls "migration" — inventory, mapping, cleansing, freeze, parallel run, reconciliation — exists to make that decision explicit and to prove it: a balance is a number plus a claim on a history, and the claim is what the new ledger cannot carry unless someone carries it on purpose.

You can roll the software back. You cannot roll the data back. And the strongest evidence in this guide says something worse: the one migration everyone knows about balanced to the penny and failed anyway, so the reconciliation is a floor and not a ceiling, and the case against this thesis (§15) survives in at least three of its five forms. The answer is not a bigger claim. It is a smaller, signed one: the opening record declared before the freeze, the variances counted and explained before the gate, the suspense disclosed rather than absorbed, and a named person's name on the statement that says so.

*A data migration that has not decided what the balance is has not started, however much of it has been loaded. — Jack Liu Shurui, Solution Architect, Cymbal Bank. End of guide.*
