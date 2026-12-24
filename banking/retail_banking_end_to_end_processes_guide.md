# Retail Banking End-to-End Processes: The Customer-Facing Chain

> A guide to the retail end-to-end process chain — the customer-facing path from
> prospect to closure — and to why it does not behave like a process at all.
>
> **Author:** Jack Liu Shurui — Solution Architect, Cymbal Bank
> **Repository:** https://github.com/jackliusr/research
> **Jurisdiction for verified rules:** Singapore (MAS, ABS, FIDReC), with one
> United States reference point where a retail-payments timeline is legally fixed
> **Last updated:** December 2026

---

## Table of Contents

1. [Overview: The Gap, the Boundary and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [The Wholesale Picture in One Page, and Why It Does Not Transfer](#2-the-wholesale-picture-in-one-page-and-why-it-does-not-transfer)
3. [The Retail Customer Lifecycle](#3-the-retail-customer-lifecycle)
4. [The Account and the Mandate](#4-the-account-and-the-mandate)
5. [Payments Out](#5-payments-out)
6. [Payments In](#6-payments-in)
7. [Lending](#7-lending)
8. [Cards](#8-cards)
9. [Servicing and Change](#9-servicing-and-change)
10. [Disputes and Complaints](#10-disputes-and-complaints)
11. [Orchestration and the Customer Master](#11-orchestration-and-the-customer-master)
12. [The Controls](#12-the-controls)
13. [Failure Modes and What the Customer Sees](#13-failure-modes-and-what-the-customer-sees)
14. [The Non-Functional Shape](#14-the-non-functional-shape)
15. [The Case Against the Thesis](#15-the-case-against-the-thesis)
16. [Cymbal Bank: A Payday That Arrived After the Cut-Off](#16-cymbal-bank-a-payday-that-arrived-after-the-cut-off)
17. [Claims Audit, What Could Not Be Verified, Glossary and The Close](#17-claims-audit-what-could-not-be-verified-glossary-and-the-close)

---

## 1. Overview: The Gap, the Boundary and the Thesis

This guide describes the **retail, customer-facing** end-to-end chain: the path a
person takes from prospect to account, from account to product, from product to
payment, and eventually to dormancy or closure. It is written as an argument,
because the retail chain does not behave the way the wholesale chain does, and
the vocabulary of wholesale process improvement — the deal owner, the workflow,
the closing file — misdescribes it.

### 1.1 The gap this guide fills

The repository is not short of retail material; it is short of a retail *process*
account. Counted during this pass: the repository holds 717 markdown files, of
which 170 sit in `banking/`; 134 of those 170 mention "retail" case-insensitively.
Across the repository, 74 files contain the phrase "retail bank", 34 discuss
"customer journey", 258 mention "onboarding", 113 mention "collections", and 65
mention "chargeback". No file is named for retail end-to-end processes — and the
two files whose titles come closest are scoped elsewhere:

| File | Scoped to | Use it for |
|---|---|---|
| [end_to_end_banking_processes.md](end_to_end_banking_processes.md) | **Wholesale/corporate** banking (12 sections: account opening and KYC, payment processing, trade finance, corporate and wholesale lending, securities and treasury, regulatory reporting, integration patterns, pain points, modernisation, systems appendix) | The deal-shaped E2E archetype this guide argues against |
| [core_banking_processes_guide.md](core_banking_processes_guide.md) | **Core-banking lifecycles** (13 sections: customer, account, deposit, lending, transaction processing, EOD/batch, product, exceptions and remediation, orchestration in the core, reference tables, glossary) | The system-of-record view of the same subject in diagram form |
| [grc_retail_vs_cib_guide.md](grc_retail_vs_cib_guide.md) | Retail-versus-CIB **governance** comparison | Governance asymmetry, not process flow |

The retail chain is therefore the missing third of a triangle. The wholesale leg
exists, the core-lifecycle leg exists, and the retail customer-facing leg — with
its cut-offs, mandates, disputes and reconciliation — is the piece assembled here.

### 1.2 Boundary

This guide **owns the retail customer-facing chain**. It deliberately does **not**:

- re-tell the wholesale/corporate end-to-end picture, which
  [end_to_end_banking_processes.md](end_to_end_banking_processes.md) owns. Section 2
  of this guide summarises that file in one page only so that the contrast can be made;
  read the original for trade finance, treasury and corporate lending;
- re-teach core-banking lifecycles — the customer, account, deposit, lending,
  transaction-processing, EOD/batch and product lifecycles already appear as
  Mermaid diagrams in [core_banking_processes_guide.md](core_banking_processes_guide.md).
  Where this guide touches a lifecycle, it discusses the **hand-off**, not the lifecycle;
- re-teach insurance processes (claims, underwriting, distribution), which belong to
  a different chain with a different regulator and a different end object;
- re-teach payment-rail mechanics at depth. The rails are described in
  [payment_rails_guide.md](payment_rails_guide.md), the hub in
  [payments_hub_guide.md](payments_hub_guide.md), 24/7 scale behaviour in
  [real_time_payments_at_scale_guide.md](real_time_payments_at_scale_guide.md), and
  exception repair in
  [payment_exception_repair_processing_guide.md](payment_exception_repair_processing_guide.md).

### 1.3 The thesis

> The wholesale end-to-end process is a **case**: it has a beginning, an owner,
> and a file that closes. The retail end-to-end process is an **event stream over
> one persistent object — the customer's state**. Nobody owns a retail process end
> to end, because the process *is* the system. Each product silo (core, cards,
> payments, CRM) acts on the shared customer state and each assumes the others
> hold the last word. The retail failure mode is therefore not a broken deal but a
> **silent disagreement between systems about the same customer** — a stale mandate,
> a blocked card, a limit that one system thinks is 5,000 and another 2,000 —
> discovered by the customer, not by the bank. The control that matters is
> reconciliation and the customer master, not approval; and the end-to-end question
> is not "who completes the workflow" but "who is the source of truth for this
> attribute".

Four consequences follow, and each gets a section: **ownership is distributed by
attribute, not by case** (the address in CRM, the mandate in the core, the limit in the
card system — Section 11 sets out the source-of-truth question attribute by attribute);
**reconciliation, not approval, is the primary control** (Section 12); **the dominant
defect is a silent one**, because each system is internally balanced and only the
relation between systems is wrong (Section 13); and **retail cannot have a batch-only
view of the world**, because the event stream is continuous while the accounting is
periodic (Section 14).

### 1.4 Why retail is a different animal: event versus case

A retail customer relationship has an opening event (onboarding) and a closing
event (closure), but nothing coherent in between. Between them lies a stream of
impacts on one object: a salary credit, a card authorisation, a GIRO deduction, an
address change, a limit change, a KYC refresh, a chargeback. No single person
"completes" any of these; most are completed by a machine at a fixed time, and each
is authorised by a *control* (a limit, a mandate, a signature, a hold) that lives in a
different system from the one that executes it. What the customer experiences as
"my bank" is the aggregate of those impacts; what the bank experiences as "our
process" is a portfolio of product workflows that only meet in the data warehouse.

That is the argument. Section 15 puts the strongest available case against it, and
does not resolve the question, because the evidence does not.

---

## 2. The Wholesale Picture in One Page, and Why It Does Not Transfer

[end_to_end_banking_processes.md](end_to_end_banking_processes.md) describes
end-to-end processes as workflows that span Front Office, Middle Office and Back
Office, and states its central structural claim plainly: *no single system owns an
end-to-end process; the process lives in the orchestration and the data flow between
systems.* Its twelve sections run account opening and KYC, payment processing, trade
finance, corporate and wholesale lending, securities and treasury, regulatory
reporting, integration patterns, pain points, modernisation, a systems appendix and
further reading. That file is scoped by its own header to wholesale/corporate
banking.

Summarised in one page, the wholesale archetype has four properties:

- **A named deal owner.** A relationship manager or deal team is accountable for the
  transaction from mandate to completion. The owner is a person, and the person can
  be escalated to.
- **A closing file.** The process terminates when the deal settles and the documents
  are archived: a facility agreement, a trade document set, a confirmation. There is
  an artefact whose completeness defines "done".
- **An approval chain.** Credit committee, risk, compliance, sanctions — a sequence
  of gates with named approvers and recorded decisions. Approval *is* the control.
- **Discreteness.** The deal exists as a unit of work with a beginning, a middle and
  an end, so it can be modelled, timed, re-engineered, and reported as a cycle time.

Retail lacks all four, and it lacks them for a structural reason rather than an
immaturity one:

| Wholesale property | What retail has instead |
|---|---|
| Deal owner | Attribute ownership: the address belongs to CRM, the mandate to the core, the limit to cards. Nobody owns the relationship end to end. |
| Closing file | A never-closed state: the account persists across products, mandates, limits and channels for decades. Closure is a rare terminal event, not the end of a workflow. |
| Approval chain | Pre-authorised standing permissions: a limit, a mandate, a standing order. The gate was passed once, at origination, and is then re-applied silently at every event. |
| Discreteness | Continuity: an event stream in which a salary credit, a card authorisation and a GIRO debit on the same morning are different processes in different systems judged by different clocks. |
| Cycle time as the metric | Detection lag as the metric: how long after a disagreement between systems does anybody notice, and who notices first. |

The rest of this guide builds the retail shape from the customer's side outward:
lifecycle, account and mandate, out-payments, in-payments, lending, cards, servicing,
disputes, orchestration, controls, failure modes, and the non-functional shape that
makes retail different from both wholesale and core-only views.

---

## 3. The Retail Customer Lifecycle

The retail lifecycle is usually drawn as a funnel. The funnel is a marketing
artefact. What matters operationally is narrower: **at each hand-off, what does the
receiving system actually verify, and against which record?** In Singapore the answer
is regulated at exactly one point — the establishment of business relations — and
left to bank policy everywhere else. That asymmetry is the root of most of the
failures in Sections 9 and 13.

### 3.1 Prospect to onboarding

Before there is a customer there is a lead. No customer due diligence (CDD) is owed
to a lead: MAS Notice 626's obligations attach when the bank establishes business
relations, undertakes an occasional transaction above the Notice's thresholds,
suspects money laundering, or doubts information it already holds (MAS Notice 626,
issued 28 March 2024, effective 1 April 2024, last revised 30 June 2025 —
paragraph 6.3). The Notice's first prohibition is absolute: a bank *must not* open or
maintain anonymous accounts or accounts in fictitious names (paragraph 6.1).

Two structural facts fall out of the Notice's text, and both are load-bearing here:

1. **Identity is verified against independent data, not self-assertion.** Paragraph
   6.9 requires verification "using reliable, independent source data, documents or
   information". The verifier is a system; the result is an attribute with a timestamp.
2. **Screening may complete after the account exists.** Paragraph 6.40(a) permits
   screening "when, or as soon as reasonably practicable after, the bank establishes
   business relations". The account can therefore be **live before the screening
   outcome is known** — an onboarding that is provisionally complete, whose
   provisionality is recorded nowhere except in the screening platform.

### 3.2 What is verified at each hand-off

| Hand-off | What is verified | Requirement | Dated |
|---|---|---|---|
| Prospect → application | Nothing beyond contact data; no CDD obligation | Notice 626 para 6.3 | 28 Mar 2024, rev. 30 Jun 2025 |
| Application → identity | Identity, against reliable independent data | para 6.9 | same |
| Application → account | CDD performed; account not anonymous or fictitious | paras 6.1, 6.3 | same |
| Opening → persons acting | Identity of persons appointed to act, and their authority | para 6.10 and following | same |
| Opening → joint account | CDD on **all** joint holders, each as an individual customer | para 6.37 | same |
| Opening → relationship purpose | Purpose and intended nature of the relationship recorded | para 6.18 | same |
| Opening → screening | At or shortly after establishment; periodically; on list change | paras 6.39, 6.40(a), (d), (e) | same |
| Opening → PEP | Senior management approval; source of wealth and of funds; enhanced monitoring | para 8.3 | same |
| Account → product origination | Bank product rules (income, scorecard, affordability) | Bank policy | n/a |
| In-life → KYC refresh | CDD kept relevant and up to date, particularly higher-risk | para 6.24 | same |
| In-life → dormancy; closure | Bank-defined; no MAS-prescribed trigger retrieved | Bank policy (§17) | n/a |

Note what the table does not contain: any requirement to re-verify the customer at a
product hand-off, at a limit change, or at a beneficiary addition. The refresh
obligation is periodic and risk-based, not event-based (paragraph 6.24). Everything
else is the bank's own design.

### 3.3 KYC refresh: the period is the bank's, not the regulator's

Paragraph 6.24 requires reviews "particularly for higher risk categories" and
prescribes **no interval**. Paragraph 6.19 requires ongoing monitoring of the
relationship; paragraph 6.20 requires the bank to scrutinise transactions against its
knowledge of the customer, the business and risk profile, and where appropriate the
source of funds. Neither sets a calendar. The consequence is precise: the KYC refresh
date is a **bank-configured policy attribute**, so a reviewer comparing the CRM's
record of the customer with the core's record has no regulatory tie-breaker for which
one is right.

### 3.4 Product origination is where the customer record first forks

Retail origination turns one customer into many, each product with its own application,
signature and system of record: the core holds the account, the CMS the cardholder, the
lending system the borrower, the CRM the relationship. None is obliged to write back to
a master. By the time an address changes, four records could be "the customer", and the
bank must have decided in advance which wins.

---

## 4. The Account and the Mandate

### 4.1 The account object

The retail account is deceptively simple: a number, a product code, a currency, an
interest tier, a status, a balance, and a set of linked parties. The variants that
matter operationally are current accounts, savings accounts, joint accounts, and the
card sub-accounts that FAST can reach directly. The ABS FAST Fact Sheet (last updated
28 June 2024) is unusually informative on the last point: it lists 30 participating
banks and 7 participating non-bank institutions and publishes the **account-number
digit structure per institution** — POSB 9 digits, DBS 10, CIMB savings 10 starting
with "1" and current 10 starting with "2", some credit card accounts as 15/16-digit
numbers with currency sub-account codes.

Two implications follow from a fact sheet that must publish 30 number formats: there is
no universal "account number" object, because a payment carries a string whose
interpretation belongs to the receiving bank; and "account" spans more than the core's
deposit accounts, so the payments hub addresses objects the core does not own — which
means the reconciliation in Section 12 must span both.

### 4.2 The mandate: the record everyone reads and nobody refreshes

A mandate is the authorisation that lets something happen without a human approving it
at the time: a signatory's authority, a standing order, a direct debit authorisation,
a power of attorney, a joint operating rule ("either to sign" versus "both to sign").
Retail banking runs on mandates, because it cannot afford an approval per event.

**The mandate has a regulatory spine.** Paragraph 6.10 requires the bank to identify
the natural persons appointed to act on the customer's behalf, and the Notice goes on
to require verification of their authority. A mandate is therefore a CDD artefact: an
unverified mandate is a compliance finding, not merely an error. For joint accounts,
paragraph 6.37 requires CDD on all joint holders as if each were an individual
customer — a joint mandate is *n* customer records, not one.

**The mandate is the record most often read and least often refreshed.** The core
reads signatories and the operating rule when a signed instruction arrives; the
payments hub reads standing orders and direct debit arrangements; the cards platform
holds its own supplementary-card and PIN authorities; branch and call-centre systems
read a "who may act" view, usually a copy; screening reads the mandate when evaluating
activity. Five readers, five copies, one customer. No MAS requirement re-verifies the
mandate on any particular cycle; paragraph 6.24's refresh is risk-based and periodic.
Paragraph 6.40(e) *does* require re-screening when the persons appointed to act
change — so a **change** forces a screening event while the passage of time forces
only a periodic review.

| | Standing order | Direct debit (GIRO) |
|---|---|---|
| Who holds the authority | The customer's own bank | **Originates with the collecting bank / billing organisation** as a direct debit authorisation (the BIS Red Book for Singapore lists "direct debit authorisation (DDA)" in its GIRO section) |
| Who initiates each debit | The customer's bank, on schedule | The payee's side, by presenting into the clearing system |
| Failure mode | Insufficient funds | Insufficient funds **or** a stale, duplicated or cancelled authority presented by the payee's side |
| Source of truth | The bank | Split: the payee's side believes it holds the live authority; the payer's bank holds a copy that may already be cancelled |

That asymmetry — the party initiating the debit is not the party holding the definitive
cancellation — is the mechanism behind a family of retail disputes, and it is the
mechanism in Section 16.

### 4.3 Power of attorney and vulnerability

A power of attorney is a mandate with a legal instrument behind it, and the worst case
for the event-stream model: the instrument sits in a document store, its scope is prose,
and no system captures "what this attorney permits" in a form a limit check can use.
Banks encode a coarse authority flag and a note; everything finer is judged by a human,
and where capacity is lost the systems substitute a binary "blocked" flag for a situation
that is neither blocked nor normal.

---

## 5. Payments Out

Five outbound paths matter to a retail customer: instant transfers (FAST and its
PayNow overlay), GIRO, cheques, card authorisations and cash at an ATM. Cross-border
remittance runs alongside. For each the question is the same: **what decides, what
merely reports, and where is the cut-off?**

### 5.1 FAST and PayNow

- **Facility:** FAST (Fast And Secure Transfers) launched 17 March 2014 for banks and
  8 February 2021 for non-bank participants (ABS FAST Fact Sheet, 28 June 2024).
- **Availability:** "anytime, 24x7, 365 days" (same document). There is no FAST
  cut-off, which is why it sets the retail expectation that "the bank is always open".
- **Addressing:** PayNow is the overlay that replaces an account number with a mobile
  number, NRIC/FIN, UEN, VPA or QR code (ABS comparison table of e-payment solutions).
- **Limit:** the ABS comparison table carries a per-transaction ceiling row and
  footnotes limits as "subject to limits determined by individual banks", varying by
  channel and by type of user.
- **Decides:** the sending bank's payments hub (routing, limit, format, screening) and
  the receiving bank's core (credit). **Reports:** the sender's core, which posts after
  the hub has already moved the money. When the credit lands but the sender's core
  fails to post, the customer has a payment that exists in one system and not the
  other — the orphaned payment of Section 13.

### 5.2 GIRO

An interbank batch mechanism for scheduled, recurring and bulk transfers, identified
by bank account number (ABS comparison table). The ABS comparison table says funds are
credited within "up to 2 working days"; the ABS FAST Fact Sheet of 28 June 2024 says
"up to 3 business days" for eGIRO. Both are ABS documents, published by the same
association, and they disagree. This guide does not choose between them; the
disagreement is recorded as evidence about published service levels (§17). The
clearing system decides sequencing; the payer's bank decides whether to honour at
presentation; the payee's bank decides when to release the credit; the customer's core
merely posts what arrives.

### 5.3 Cheques

Singapore's cheque clearing is image-based. The Cheque Truncation System (CTS) was
introduced in July 2003 as a nationwide truncation system in which the presenting bank
captures the cheque image and MICR data and transmits them electronically instead of
moving paper; the SGD Cheque Clearing System is operated by Banking Computer Services
(BCS) for members of the Singapore Clearing House Association, with net obligations
settled through MEPS+ (BIS/CPSS, *Payment, clearing and settlement systems in
Singapore*, August 2011).

Cheque clearing is being wound down for business payments on a published timetable:

| Date | Change | Source |
|---|---|---|
| 1 Jan 2026 | Banks stop issuing new SGD corporate cheque books, bulk cheque services and self-printing | ABS release, 28 July 2025; ABS Guide to E-Payments |
| 1 Jan 2027 | Banks stop processing SGD corporate cheques, regardless of when issued | same |
| Continuing | Retail (individual) cheques, cashier's orders and USD cheques remain; senior fee waivers continue | MAS media release, 5 December 2024 |

For a retail customer the cheque rail stays live while the corporate rail closes — an
asymmetry that reaches branch queues and remittance advice long before it reaches
process documentation.

### 5.4 Card authorisation

A card authorisation is not a payment. The issuer's card management system authorises
against available credit or funds and places a **hold**; settlement arrives later as a
clearing file, and the core posts then. Two consequences: the customer's available
balance legitimately diverges from the ledger balance by outstanding holds, and the
card system — not the core — is the system that decided. Both systems are right on
their own terms, which is exactly what makes this the most productive source of
silent disagreement in retail banking.

### 5.5 Cash at an ATM

Cash withdrawal authorises against the same available balance, but the note leaves the
machine before the clearing evidence reaches the core. An ATM network serving several
banks acts as a switch: it decides, on its own view of the balance, whether to dispense,
and it reports afterwards. When the report is delayed or lost, the customer is short of
cash and the ledger is short of a record.

### 5.6 Remittance

Cross-border remittance adds a screening gate domestic transfers do not carry.
Paragraph 6.40(c) requires screening when the bank effects or receives funds by
domestic wire transfer, or by a **cross-border wire transfer exceeding S$1,500**, for
a customer who has not otherwise established business relations; paragraph 6.41
requires that all wire transfer originators and beneficiaries be screened against
lists provided by the Authority or other relevant authorities. A remittance held for
screening is the clearest retail case of a payment waiting on a decision rather than a
cut-off — and the customer's experience of that hold is a queue with no visible length.

### 5.7 Which system decides, and which only reports

| Path | Decides | Reports | The cut-off that bites |
|---|---|---|---|
| FAST / PayNow | Sending hub; receiving core credits | Sender's core, after the fact | None for FAST (24x7 per ABS Fact Sheet); bank-applied internal value dating |
| GIRO | Clearing sequencing; payer's bank on honour | Payee's bank releases credit | Business-day batch; ABS documents disagree: 2 vs 3 business days |
| Cheque | Clearing cycle; paying bank honours or returns | Presenting bank releases held funds | Daily deposit cut-off, bank-published |
| Card authorisation | Issuer's card management system | Core posts on settlement | None for authorisation; clearing periodic |
| ATM | ATM switch, against available balance | Core posts on switch report | None for dispensing; reporting periodic |
| Remittance | Screening platform, then hub | Core posts | Screening hold carries no published SLA |

**Value dates.** No ABS document read for this pass fixes a value-date convention: the
FAST Fact Sheet gives availability, the comparison table gives crediting times, and
value dating is left to each bank. Structurally, a GIRO credit takes value in the cycle
that processes it, a cheque when the clearing cycle completes, a card or ATM item when
its settlement file posts, and a remittance only when screening releases it.

---

## 6. Payments In

Inbound payments are where the customer's *value date* is decided. The tracks differ;
the question does not: **when does the credit become the customer's money, and which
system decided that?**

### 6.1 Salary credit

The retail salary credit is normally a GIRO direct credit presented in a batch by the
employer's bank. It is a *deferred* instrument on a rail the customer experiences as
immediate: the credit appears on payday only because the employer's bank presented the
batch inside the paying bank's processing window. If the file arrives after that
window, the credit is processed on the next business day.

At that moment two things are true simultaneously:

1. A **notification** — "salary credited" — is emitted when the credit posts, which is
   when the posting event fires, not when the balance is safe from a debit;
2. **A debit may already have been decided.** A scheduled GIRO deduction or standing
   order that ran in the earlier window tested the balance *as it stood then*. A credit
   that lands later in the day does not retroactively change that decision. This is the
   mechanism in the worked example, Section 16.

### 6.2 Credit transfer (FAST/PayNow inbound)

Inbound FAST is credited "almost immediately" on a 24x7 basis (ABS FAST Fact Sheet, 28
June 2024), so there is no cut-off to miss. The residual risk is reconciliation: the
receiving core must post against the right account from an issuer-specific number
format (§4.1). A misdirected credit is a valid, authorised payment to the wrong object,
and the remedy is a recall, not a reversal.

### 6.3 Card settlement

For the cardholder this is mostly invisible; the merchant is the creditor. Where the
retail bank is the acquirer, the settlement file is the moment merchant funds become
definitively owed. The cardholder's inbound analogue is the refund — a
merchant-initiated credit arriving days after the return, against a balance that already
reflects the original debit.

### 6.4 Cheque deposit

A deposited cheque is credited **provisionally** and held until the clearing cycle
completes; the BIS/CPSS description of Singapore's arrangements (August 2011) records
that a cheque's "on hold" funds become withdrawable after 14:00 on the second business
day. If the paying bank returns the cheque the provisional credit is reversed. Customers
experience the reversal as a debit they did not make, which is why the wording on a
cheque deposit advice matters more than on any other credit.

### 6.5 Cash deposit

A cash deposit at a counter, ATM or cash deposit machine is credited against a
physical control total. The customer's balance is immediate; the bank's assurance that
the cash exists is a reconciliation between the machine's count, the
cash-in-transit manifest and the general ledger. This is one of the few retail failure
modes the bank usually detects before the customer does.

### 6.6 The value-date question, stated plainly

Every credit carries two dates that are not the same thing: the **transaction date**
(when the instruction executed) and the **value date** (from which the funds count — for
available balance, for interest, for any debit that tests the balance). Retail banks
distinguish them routinely; the customer reads only one, on the app. The operational
question for any inbound credit is therefore: *which system sets the value date, and does
the customer-facing display show the value-dated balance or the transaction-dated one?*

---

## 7. Lending

Retail lending is where approval genuinely exists, which makes it the best test of the
thesis: a process with a real decision gate should, on the wholesale model, have an
owner and a closing file. It does not. It has a decision, then a hand-off, then decades
of servicing.

### 7.1 The chain

Application, data capture, scorecard or policy decision, offer, acceptance,
disbursement, repayment schedule, servicing, arrears, collections, restructuring,
write-off. Two arrows matter more than the rest.

### 7.2 The origination-to-servicing hand-off

The application lives in an origination system: declared income, employment, address,
repayment account number, signature, declarations, scorecard inputs. The approved loan
becomes an **account** in the core and a **borrower** in the servicing system. At that
instant the origination system keeps the decision record, the core creates the facility
and schedule, the servicing system creates an arrears state machine, the CRM keeps the
relationship, and a collections platform may or may not be told the loan exists.

The customer record forks here for the sharpest reason in the retail chain: the
application's income was true at application and is stale a year later; the core never
sees income at all; collections rebuilds its own contact history; the CRM holds
whatever the last interaction put there. None is wrong. They are four answers to "who
is this borrower".

### 7.3 Decision, offer, disbursement

Scorecard and policy decisions are automated for the majority of applications, with a
manual queue for exceptions. The control that matters is not the approval but the
**offer's binding into the facility**: approved amount, tenor, rate and purpose must
arrive in the core as the numbers the customer accepted. A mismatch is the retail
version of a broken deal, and it surfaces at disbursement, when it is most expensive to
fix. Disbursement also has an owner ambiguity worth naming: the money moves in the
payments hub, the facility is drawn in the core, the customer is notified by the app —
three systems, three logs, one loan.

### 7.4 Repayment, arrears, collections

Repayment is a standing instruction against a deposit account (§4.2) — so arrears are
usually not an event but an **absence of an event**: the debit failed, and the failure
is a returned item on the payments rail rather than an operational alert. Collections
learns of arrears from a feed; the core may already show an overdue status; the
customer may already have had an SMS. Collections is the clearest example of the thesis
in one place: the arrears state machine, the deposit account, the card limits and the
facility schedule all act on the same customer, and the only place they agree is the
collections workbook.

### 7.5 Restructuring and write-off

A restructuring changes the schedule. If the new schedule is built in servicing while
the core's standing instruction is not re-cut, the customer pays the old amount into a
restructured loan and the difference becomes arrears — a defect created entirely by an
unpropagated change, experienced as the bank dunning them for paying what it agreed.
Write-off is an accounting event in the core; it does not close the relationship for the
systems facing the customer. A wholesale deal file closes when it closes; a written-off
retail loan is closed only in the general ledger.

---

## 8. Cards

Cards are the retail product with the most independent systems per unit of customer
value, and therefore the richest source of silent disagreement.

### 8.1 The chain

Application and decision (scored like a loan, with a limit decided independently of the
deposit relationship); issuance (manufactured, personalised and linked to a card record
in the card management system, "CMS"); activation (a state change in the CMS that does
not touch the core); authorisation (real-time, at the terminal, decided by the CMS
against available credit including earlier holds); clearing and settlement (a periodic
file moves the financial leg to the core, which posts interest, fees and the statement
balance); statement (generated by the card system — the customer's legal view of what
is owed); dispute and chargeback (scheme-mediated, between the issuer and the merchant's
acquirer).

### 8.2 Where the card system and the core disagree

| Attribute | Card system holds | Core holds | Which wins, and why nobody agreed |
|---|---|---|---|
| Credit limit | Available credit, including temporary increases | A static limit, or none | Neither: the decision is in the CMS, the relationship in the core |
| Card status | Blocked, active, expiring | Account open, dormant, closed | The CMS at the terminal; the core at the branch |
| Supplementary cardholder | A cardholder record | Maybe a customer record, maybe not | The CMS, silently |
| Billing address | Statement and dispute correspondence | Address of record | Core or CRM, eventually |
| Statement balance | Outstanding, minimum payment, fees | Ledger balance after posting | CMS until posting, core after — the customer sees whichever feeds the app |
| Authorisation holds | Present | Absent | Correctly divergent, persistently confusing |

The blocked-card case is the purest in retail. The card is blocked in the CMS (lost,
fraud-flagged, unpaid fee). The core's account is open and funded. The CRM shows an
active relationship. The app may show "card: active" because it reads a different view.
The customer discovers the block at a terminal; the bank's staff discover it when the
customer calls.

### 8.3 Chargeback: a scheme process the bank does not control

A card dispute is adjudicated under the card scheme's rules: retrieval request,
chargeback, representment, possibly pre-arbitration. The day-count for each step lives
in the scheme's rulebook, which is the binding instrument and is not published as a
retail-readable document, so this guide asserts no chargeback day-count (§17).

The legal analogue in a neighbouring jurisdiction shows what a fixed retail-payments
clock looks like. Under Regulation E, 12 CFR 1005.11, a US institution must determine
whether an error occurred within **10 business days** of notice, report results within
three business days of completing the investigation, and correct the error within one
business day of determining it occurred; where it cannot complete within 10 business
days it may take up to **45 days** but must provisionally credit within 10 business days
(consumerfinance.gov, 12 CFR 1005.11 read in full; the same section extends the periods
to 20 business days and 90 days in the cases it lists). A Singapore retail card dispute
has no equivalent statutory clock — it has a scheme clock and a bank service level —
which changes how much of the dispute the bank must be able to evidence.

---

## 9. Servicing and Change

Servicing is where the event stream becomes edits, and where the thesis is easiest to
demonstrate: one customer change must land in every system holding a copy of that
attribute, and nothing guarantees it lands in all of them.

### 9.1 The 'one change, five systems' problem

| Change | Systems holding a copy | Usually propagates | Usually does not |
|---|---|---|---|
| Address | CRM, core, card system, statement/mail hub, app profile, collections | CRM → statement hub | Card correspondence address, collections |
| Contact number | CRM, core, app, OTP/authentication store, collections | CRM → app | The OTP store — the one that matters for access |
| Beneficiary (FAST/PayNow) | Payments hub, app | App → hub | Nothing further; beneficiary lists are per-payee |
| Limit change | CMS, payments hub, core (overdraft) | One system only | The others, always |
| Signatory / mandate | Core, branch document store, screening platform | Core; screening, where the change is captured as an event | Standing orders drawn under the old mandate |
| Product switch | Core, product master, CRM, statements | Core | CRM, if no customer-level event is emitted |
| Closure | Core, cards, payments hub, CRM, statements | Core | Cards, standing orders, GIRO arrangements, unless sequenced |

The pattern is consistent: **the system that owns the change propagates to the systems
it owns, and not to the systems it does not.** Propagation is an integration programme
in every bank, which is why every bank has one running.

### 9.2 Closure

Closure is the only servicing change with a terminal state, and retail banks handle it
as a sequence of terminations: account, card, standing orders, direct debit
arrangements, beneficiaries, statements. The failure mode is the **partial close**: the
core closes the account, the card stays live in the CMS, and a merchant authorisation
days later becomes a chargeback on a closed account. That is a reconciliation problem
dressed as a service problem — the reason Section 12 treats the reconciler as the
controller.

---

## 10. Disputes and Complaints

If the retail bank discovers its own disagreements late, the complaint is the
diagnostic instrument.

### 10.1 The complaint lifecycle

Customer contact (call, app, branch, letter) → case creation and triage → investigation
across systems → outcome and remedy → acceptance or escalation → external resolution
(FIDReC, in Singapore) → remediation.

The retail-specific feature is the second step. Wholesale evidence lives in a deal
file; retail evidence lives in **at least two systems that disagree**, and the
investigation is a manual instance of the reconciliation in Section 12. When a customer
says "I was charged twice", the answer requires the hub's message log, the core's
posting record, the card system's authorisation log and the statement layout — four
sources, three owners, one case.

### 10.2 The external tier, as it exists in Singapore

FIDReC (Financial Industry Disputes Resolution Centre) is the external tier for
consumer disputes against subscriber institutions. Verified on fidrec.com.sg during
this pass: FIDReC mediates eligible disputes; **adjudication is limited to S$150,000
per claim** while mediation has no claim limit; filing is free of charge; the process
starts with a consumer filing, proceeds to mediation, and offers adjudication if
mediation fails. FIDReC's published guidance also sets time conditions on eligibility
— raising the matter with the institution first, a filing window measured from the
institution's final reply, and the ability to take a case where the institution has not
resolved it within four weeks. Those conditions sit in FIDReC's terms of reference and
knowledge-base articles, which were not retrieved in this pass and are recorded as
unverified in §17.

The evidential consequence matters more than the limits: because a consumer can
escalate, the bank's complaint record must be able to reconstruct the state of every
system at the time of the disputed event — the mandate then in force, the value date
applied, the limit that applied, the notification the customer received. An institution
that cannot reconstruct that state loses the dispute, whatever the merits.

That is also the uncomfortable implication for the thesis: no published requirement
obliges a bank to reconcile its systems against each other, so the routine mechanism by
which an inter-system disagreement is discovered is the customer — and the complaints
tax is, in practice, the retail bank's discovery process for its own architecture.

---

## 11. Orchestration and the Customer Master

### 11.1 The estate

| System | Holds | Built or bought for |
|---|---|---|
| Core banking | Customer record (CIF), accounts, balances, postings, mandates, standing orders | The ledger of record |
| Card management system | Cardholder, card status, credit limit, authorisations | Issuing and authorisation |
| Payments hub | Routing, formatting, limits, message logs, beneficiary lists | Payments execution |
| CRM | Relationship, interactions, service requests, campaign history | Customer-facing work |
| Screening platform | Sanctions/PEP results and history | Compliance |
| Collections | Arrears cases, contact history | Recovery |
| Data warehouse / lake, event bus | Copies of all of the above; state-change messages | Reporting and analytics; integration |

Architecture references: [Bian-style component views](bian_banking_architecture_guide.md),
[the transaction engine view](bian_transaction_engine_guide.md),
[payments hub architecture](payments_hub_guide.md),
[core platform view](core_banking_systems_guide.md), and the no-owned-ledger
alternative in [coreless_banking_guide.md](coreless_banking_guide.md).

### 11.2 The source-of-truth question, attribute by attribute

This is the table the thesis asks for: the retail answer to "who owns this deal".

| Attribute | Authoritative system | Notes |
|---|---|---|
| Customer identity, legal name | Core CIF | Verified at onboarding against independent data (para 6.9) |
| Address and contact | CRM or core, **rarely both** | The most duplicated attribute in the estate |
| Card credit limit | Card management system | Core may hold a redundant copy |
| Account overdraft limit | Core | Not the card limit, though customers assume it is |
| Payment transaction limits | Payments hub or channel | Bank-set per channel (ABS comparison table) |
| Signatory mandate, operating rule | Core | Regulatory spine: paras 6.10, 6.37 |
| Standing orders | Core | The bank's own instruction |
| Direct debit authorisation | Payee's side holds the original; payer's bank holds a copy | §4.2 |
| Beneficiary (FAST/PayNow) | Payments hub / app | No propagation beyond the channel |
| Screening status | Screening platform | May post after the account exists (para 6.40(a)) |
| KYC review due date | Compliance/KYC system | Period is bank policy; no statutory interval (para 6.24) |
| Ledger balance | Core | The only true balance |
| **Available balance** | **Nobody** | Derived at the point of question from ledger, holds and uncleared items — computed differently by app, card system and ATM switch |

The last row is the most important line in this guide: a retail bank has an owner for
every attribute except the one the customer looks at most.

### 11.3 An event bus is not the same as the truth

Event-driven integration is the right pattern for a retail estate — each state change
emitted once, consumed by whoever needs it. But a bus does not create a source of truth;
it moves the problem. Three failure modes survive any bus: **out-of-order and duplicate
delivery**; **the unpublished event** (a change made directly in the core by an operator,
with nothing emitted, leaving every consumer stale permanently); and **the event with no
consumer** (a mandate removal nobody acts on, indistinguishable from no event at all).

### 11.4 The reconciler as the real controller

A retail bank reconciles, at minimum: CMS settlement totals to core postings, per
currency and per day; hub outward messages to core debits and inbound to core credits;
ATM switch dispenses to postings; cheque presentments to debits and returns to
reversals; sub-ledger control totals to the general ledger; and **customer counts** —
core CIF against CRM, core accounts against card records.

The first five are conventional financial reconciliation and are audited. The sixth is
where silent disagreement survives, because nothing forces it and no number demands it.
A bank can be perfectly reconciled in money and still have ten thousand customers whose
address, limit or mandate differs across systems.

---

## 12. The Controls

| Control | Reads | Failure mode | Customer-visible symptom |
|---|---|---|---|
| CDD at onboarding | Independent identity data (para 6.9) | Unverified record | Account opened, then restricted; identification requested again |
| CDD refresh | Periodic review per risk rating (para 6.24) | Review date passes, no action | Freeze at the worst moment; payee blocked; documents demanded |
| Sanctions / PEP screening | Platform vs lists (paras 6.39, 6.40) | Hit unresolved, or screening after account live | Payment held without explanation; salary delayed |
| PEP enhanced measures | Senior management approval, source of wealth, enhanced monitoring (para 8.3) | Escalation queue unevidenced | Slow onboarding; repeated source-of-funds requests |
| Transaction limits | Hub, CMS, channel | Limit mismatch | Decline, or a transfer rejected at an amount the customer was told was permitted |
| Operator dual authorisation | Maker-checker on adjustments, waivers, overrides | Bypassed via emergency procedure | Unexplained credit or fee reversal, a correction never requested |
| End-of-day reconciliation | CMS/hub/ATM/cheque to core; sub-ledger to GL | Unreconciled item, suspense balance | A payment that left and never arrived, or arrived twice |
| Control totals | Batch item counts and values per cycle | File accepted with wrong count | Credit in the wrong amount; a whole batch missing |
| Mandate verification | Core mandate at time of instruction | Stale mandate honoured | A debit the customer insists they cancelled |
| Value-date assignment | Core posting rules | Credit value-dated later than expected | Overdraft fee on payday |

Two observations. **Dual authorisation is an operator control, not a customer control**:
the wholesale pattern of approval-as-primary-control appears in retail only in the back
office (a fee waiver, a limit override, a manual posting), while the customer's own
transactions are controlled by a pre-authorised standing permission — the mandate, the
limit — verified once and never again. And **every customer-visible symptom is a symptom
of a control that reads a record**, not of a control that reads a transaction.

---

## 13. Failure Modes and What the Customer Sees

| Failure | Mechanism | Customer sees | Usual detection | Detection lag |
|---|---|---|---|---|
| Orphaned payment | Receiver credited, sender never posted (or reverse) | Money gone from nowhere, or arrived twice | Inter-system reconciliation; often the complaint | Same day to next EOD, if the check exists |
| Double debit | Instruction presented twice, or retry after a timeout that had succeeded | Two identical debits | Statement; complaint | At statement, absent duplicate detection |
| Stale mandate | Cancelled on one side, honoured on the other | A debit believed cancelled | Complaint | Months, or never |
| Blocked card | CMS status not reflected in core/app/CRM | Decline on a funded account | Customer call | Immediate if the app reads the CMS; otherwise at the call |
| Limit mismatch | Limit changed in one system only | Decline, or rejection below the promised limit | Customer attempt | At the next limit change, if at all |
| Misdirected credit | Issuer-specific account format misread | Money reaches someone else | Recall request, complaint | Hours, if a recall is lodged |
| Partial close | Account closed, card or standing order left live | Chargeback on a closed account; a debit after closure | Complaint | At the next presentation |
| Restructure mismatch | New schedule not re-cut as a standing instruction | Arrears despite paying the agreed amount | Collections queue | One overdue cycle |
| Duplicate presentment | Payee's side re-presents a GIRO debit | Two identical deductions | Complaint | At reconciliation, if presentments are compared |
| Value-date surprise | Credit after cut-off, debit already decided | Overdraft fee on payday | Complaint | At fee review |

Three patterns follow. **Item-level reconciliation is not enough**: each defect is
balanced in every system that looks at it alone — the core's debit matches the hub's
message, the CMS and the core each close their day — and the defect exists only in the
relation between systems, where nothing is looking for non-monetary attributes. **The
detection lag is a design choice**: a bank that reconciles money intra-day and customer
records daily has a lag of hours; a bank reconciling money monthly has a lag of a month.
Nobody publishes this number and it appears on no risk dashboard. **Bank-found versus
customer-reported is the honest metric of a retail estate's health** — and the metric the
thesis predicts will be poor, because the architecture that creates the disagreement
provides no agenda for finding it. A bank that cannot state, for last month, how many
limit mismatches were found by the bank and how many by customers does not know its
detection lag; it knows only that its customers do.

---

## 14. The Non-Functional Shape

Retail banking's non-functional requirements are not the wholesale ones scaled up.
They are a different set, and they explain most of the architectural decisions that
the rest of this guide treats as given.

### 14.1 24/7 availability is a rail property, not a bank ambition

FAST is available "anytime, 24x7, 365 days" (ABS FAST Fact Sheet, 28 June 2024) and
card authorisation is inherently real-time: a terminal asks and must be answered in
the seconds it takes the customer to stand there. A retail bank therefore cannot
answer "the bank is closed" — the rail will not let it. Meanwhile the customer's
expectation of "my balance" is continuous, because the app is always open.

The regulatory frame for this exists but does not fix the numbers in the place most
people expect. MAS's **Technology Risk Management Guidelines (January 2021)** treat
system availability and recoverability as their own section (§8 "IT Resilience",
with §8.1 "System Availability") and customer authentication and transaction signing
as their own section (§14.2) — both read from the Guidelines' contents page during
this pass, with the substantive text of §8 not retrieved in full. The binding four-hour
limits usually quoted alongside them (a four-hour cap on unscheduled downtime per critical
system per 12 months; a four-hour recovery time objective) come from MAS's technology-risk
Notice for banks (FSM-N05, 9 May 2024) and are recorded as unverified in §17.

### 14.2 The EOD batch window

Every retail bank still closes a day. Interest accrues, fees post, statements are cut,
the sub-ledgers are proven against the general ledger, and the reconcilers of
Section 11.4 run. That window is the bank's accounting truth and its control point
simultaneously — the one time of day when all of the systems are asked to agree.

The architectural consequence is a trade-off retail banks make explicitly:
[core_banking_processes_guide.md](core_banking_processes_guide.md) §7 sets out the
EOD/batch cycle in the core; [real_time_payments_at_scale_guide.md](real_time_payments_at_scale_guide.md)
covers what 24/7 rails demand of that cycle. A bank wanting both a strict EOD and a
24/7 customer chooses between a continuous core (no batch window, reconciliation moves
from overnight to continuous — harder, not easier), an online read-model served from a
real-time projection that includes holds and uncleared items (the mainstream answer,
and why the available balance in §11.2 has no owner), or deferred posting with memo
balances and a "pending" label (honest, and universally disliked).

### 14.3 Cut-offs, value dates, and why the batch cannot be the only view

The cut-off is where the accounting day meets the customer's day. A cut-off is not a
rule about money; it is a rule about which accounting day a transaction belongs to.
Value dating is the same idea expressed per transaction. Three consequences:

- **A retail bank cannot have a batch-only view of the world**, because the customer
  transmits events at times the batch does not control. A card authorisation at 03:00
  on a Sunday must be decided; a FAST transfer at 23:59 on a public holiday must be
  credited; an ATM must dispense. Any of these can be refused, and refusing them is a
  product decision, not an architecture one.
- **Cut-offs have to be published and they change.** The comparison table reviewed in
  §5 is precisely a published statement of cut-off behaviour across six instruments —
  and it disagrees with the FAST Fact Sheet on GIRO timing. If the industry cannot keep
  two documents consistent on a two-versus-three-day difference, a retail bank's
  customers should not be expected to hold the correct model of its cut-offs either.
- **The EOD window is the detection window.** Reconciliation runs in the batch, so a
  longer batch means a longer detection lag: the hours spent answering the customer are
  the hours not spent proving the books.

---

## 15. The Case Against the Thesis

The thesis is elegant, and elegance is a warning sign. Here is the strongest case
against it, assembled from what the evidence in this guide actually supports. It is
not refuted afterwards, and no option is declared correct.

**Objection 1: retail is not one state machine but hundreds of product workflows.**
The guide's framing assumes a single object with a single version. No retail bank has
that. A card application is a workflow with an owner, a decision, an issuance and a
close. A loan drawdown is a workflow. A dispute is a workflow. A KYC review is a
workflow. Each has a queue, a service level, an operator, and an audit trail — and in
the operations room, they are not an event stream at all: they are **queues**. The
"customer state" is an artefact that exists in the data warehouse and in the pitch
deck, not in any production database's primary key. On this reading, the thesis has
mistaken a reporting construct for an operational object.

**Objection 2: 'customer 360' is a programme, not an architecture.** The thesis implies
that the customer master is the answer. The industry has been running customer-master
and single-customer-view programmes for decades, and the persistent outcome is
duplication with a golden record overlaid on top. That is evidence against the
achievable version of the thesis. If the source-of-truth model were architecturally
natural, it would have converged by now; instead the record that is "golden" for
reporting is regularly *not* the record that is authoritative for execution — as §11.2
concedes in every row where the "authoritative system" is a system the customer never
interacts with.

**Objection 3: the silos persist because they work.** Core, cards, payments and CRM are
separate because their change cadences, availability profiles, regulatory exposures and
vendors differ. Coupling them into one transactional object would mean one release
calendar for the ledger, the authorisation switch and the CRM — and the cost of that
coupling exceeds the cost of the disagreement, because a disagreement can be repaired at
the reconciler while a shared release calendar cannot be repaired at all. §11.4's
reconciler is not a failure of architecture; it is the price the architecture chose.

**Objection 4: the event-stream framing may be an architect's abstraction imposed on an
operations reality.** The guide's own worked example (Section 16) ends in a queue: a
returned item, an owner, a fee to waive, a customer to call. That is a case. The event
stream generated a case, and the case has a beginning, a middle and a close — which
means the wholesale shape reappears at exactly the moment the customer needs a human.
On this reading the correct distinction is not wholesale-versus-retail but
**routine-versus-exception**: routine retail is an event stream, exceptional retail is a
case, and the exceptional part is where all the process documentation, all the audit
evidence and all the cost live. A thesis that describes the routine and ignores the
exception describes the part of the operation that no one was worried about.

**Objection 5: reconciliation detects; it does not prevent — and prevention is what
some controls are for.** The thesis says reconciliation and the customer master are the
controls that matter. That is a claim about *this* class of risk. But the retail
controls that attract the heaviest regulatory attention — CDD at onboarding, PEP
enhanced measures, suitability and affordability — are preventive, point-in-time, and
approval-adjacent. A bank that reconciled perfectly and onboarded badly would fail
supervision. So "the control that matters is reconciliation" is true of the
architecture and false of the supervisory conversation, which is the conversation that
allocates budget.

**Objection 6: the thesis is hard to falsify.** "Silent disagreement" is not a number.
No bank publishes how many limit mismatches were found by customers versus by its own
reconciliation, so the central empirical claim cannot be measured from the outside. The
evidence offered for the thesis in this guide is architectural reasoning plus a
literature gap (the 134-of-170 retail mentions, and the absence of a retail end-to-end
file). A literature gap is evidence about the bibliography, not about the bank. That is
the weakest link in the argument, and it is the one the thesis most needs.

The reasonable summary: the case-shape vocabulary fails for retail *routine*, the
event-stream vocabulary fails for retail *exception*, and which one describes "the"
retail end-to-end process depends on whether the question is about flow or about failure
— the brief asked about failure, which is why the thesis was formulated as it was.

---

## 16. Cymbal Bank: A Payday That Arrived After the Cut-Off

A worked example, with the bank name Cymbal Bank and one customer. The mechanic is the
value-dating ordering of a salary credit against a scheduled direct debit on the same
morning. **The internal sequencing described below is illustrative of a mechanism that
every retail bank has to decide; the specific timings are bank-specific and are not
published by ABS** (§17).

### 16.1 The setup

The customer's salary is paid by a GIRO direct credit from an employer bank into a
Cymbal Bank savings account. The same morning, a GIRO direct debit of a few hundred
dollars is due to a billing organisation, presented through its collecting bank under a
direct debit authorisation the customer gave years earlier. Yesterday's closing balance
is below the debit amount; the salary, if it arrived in time, would cover it several
times over.

### 16.2 What happened, in order

| Time | Event | System | Value date applied |
|---|---|---|---|
| T-1, after the inbound GIRO processing window | Employer bank presents the salary batch | Employer's bank → clearing | T+1 |
| T-1, end of day | Cymbal core closes the day; the debit's scheduled instruction is armed | Cymbal core (EOD batch) | n/a |
| T, early morning, debit run | Direct debit presented; core tests the balance **as it stands** | Clearing → Cymbal core | T |
| T, debit run | Balance insufficient: the debit is returned unpaid, a returned-item fee posts | Cymbal core | T |
| T, morning | Salary batch processed into the account; a "salary credited" notification fires | Cymbal core | T+1 (posted on T) |
| T, afterwards | The customer sees a funded account, an unpaid bill, a fee, and a "salary credited" notification | Cymbal app, CRM | — |

### 16.3 Which system decided, and which only reported

- The **value date** was decided by the clearing and inbound processing window: the
  salary was presented after the window, so it carried value T+1 (the ABS comparison
  table and FAST Fact Sheet both describe GIRO as a multi-day instrument — see §5.2 for
  the 2-versus-3-day discrepancy between those two documents).
- The **debit outcome** was decided by Cymbal's core in its scheduled run, against the
  ledger balance at that moment. The debit was not declined by a limit, a mandate or a
  fraud rule; it failed on funds, correctly.
- The **payments hub reported** the return; it did not decide anything.
- The **CRM and the app reported** the salary as "credited", because they render the
  posted transaction, not the value date.

### 16.4 What the customer saw, and where the two systems disagreed

The customer saw, in one screen: a balance that includes the salary, a failed bill, and
a fee. The natural conclusion — that the bank took the salary and still bounced the
bill — is a reasonable inference from a display that mixes a transaction-dated balance
with a value-dated decision.

The disagreement was not about money. Every reconciliation in §11.4 balanced: the
salary credit matched the clearing file, the returned debit matched the return message,
the fee matched its tariff. **The disagreement was about ordering** — the core held a
credit value-dated T+1 and a debit decision taken at a moment when that value did not
yet count. Two systems, both internally consistent, one customer, one morning.

### 16.5 What would have caught it, and what it would have cost

Nothing in the standard control set catches an ordering defect, because an ordering
defect is not a difference. Three candidate controls exist, each a design choice with a
price: a **sequencing rule** (process inbound credits before the debit run — converts the
deferral into a same-day honour, but a salary that has not arrived can now be spent); a
**value-date-aware exception report** ("debit returns where a same-day inward credit
posted after the debit run" — cheap, post hoc, and it makes the defect visible in hours
rather than at the complaint); and a **fee-suppression rule** (waive the returned-item
fee where a same-day inward credit exists — addresses what the customer feels and leaves
the ordering defect in place).

Cymbal Bank chose the third as drawn, which is the pattern in §12 again: the control
that reports on a *record* was never built, and the control that touched the customer's
money was. Note also that the sequence ended in a **case** — a returned item, an owner,
a queue, a call. Section 15's objection 4 is right that the event stream generates
cases; this is what that looks like.

---

## 17. Claims Audit, What Could Not Be Verified, Glossary and The Close

### 17.1 Claims Audit

| Claim | Source read during this pass | Date of source | Status |
|---|---|---|---|
| CDD attaches at establishment of business relations; no anonymous accounts; CDD trigger thresholds; CDD on all joint holders; verification against independent data; mandate authority verified; purpose recorded; ongoing monitoring; periodic review with no prescribed interval; screening at or shortly after establishment, periodically and on list change; S$20,000 occasional-transaction and S$1,500 cross-border wire screening triggers; PEP senior-management approval, source of wealth and enhanced monitoring | MAS Notice 626 (FSM Act), paragraphs 6.1, 6.3, 6.9, 6.10, 6.18, 6.19, 6.20, 6.24, 6.37, 6.39, 6.40, 6.41, 8.3 | Issued 28 Mar 2024, effective 1 Apr 2024, revised 30 Jun 2025 | Verified at source (PDF read) |
| FAST: almost immediate, 24x7, 365 days; banks since 17 Mar 2014, non-banks since 8 Feb 2021; 30 participating banks and 7 non-bank participants; per-institution account-number structures; cheque up to 2 business days; eGIRO up to 3 business days | ABS FAST Fact Sheet | Last updated 28 Jun 2024 | Verified at source |
| GIRO up to 2 working days; MEPS+ same day before cut-off, next working day after; EDP/EDP+ up to 2 working days after presentment; PayNow identifiers; limits subject to individual banks | ABS Comparison Table of E-Payment Solutions | Undated on the copy read | Verified at source; conflicts with the Fact Sheet on GIRO |
| Corporate cheque books cease 1 Jan 2026; corporate cheques stop processing 1 Jan 2027; retail cheques, cashier's orders and USD cheques continue; senior fee waivers continue | ABS press release and FAQ; MAS media release | 28 Jul 2025; 5 Dec 2024 | Verified at source |
| CTS introduced July 2003; image-based, BCS operates clearing for SCHA members; net settlement via MEPS+; "on hold" funds withdrawable after 14:00 on the second business day | BIS/CPSS, Payment, clearing and settlement systems in Singapore | August 2011 | Verified at source; 15 years old |
| FIDReC adjudication limited to S$150,000 per claim; mediation unlimited; filing free; mediation then adjudication | fidrec.com.sg jurisdiction and process pages | Retrieved Dec 2026 | Verified at source |
| Error resolution: 10 business days, 45-day extension with provisional credit within 10 business days, 3 business days to report, 1 business day to correct; 20/90-day variants | CFPB, 12 CFR 1005.11 | Current at retrieval | Verified at source |

### 17.2 What Could Not Be Verified

- **MAS Notice FSM-N05 (technology risk, banks, 9 May 2024):** the four-hour cap on
  unscheduled downtime of a critical system per 12 months, and the four-hour recovery
  time objective, are widely cited as the binding numbers. The notice PDF returned a
  maintenance page during this pass and the corresponding section of the January 2021
  Guidelines (§8) did not come through the PDF extract, so **the four-hour figures are
  not verified here** and should be checked against the notice before being quoted.
- **Notice 626 record retention and MAS review-interval guidance.** The Notice's
  record-keeping part was not in the portion read, and the accompanying guidelines'
  risk-based examples (for instance an annual review for higher-risk customers) were
  not read; neither is relied on here.
- **GIRO rulebook mechanics and the ABS limit row.** The direct debit authorisation
  description rests on the 2011 BIS Red Book and industry practice; the ABS/SCHA
  scheme rulebook governing standing arrangements, cancellation and return rights was
  not retrieved, so the claim that the payee's side holds the original authority is
  practice, not verified at source. The comparison table's per-transaction limit row
  extracted with ambiguous column alignment, so no ceiling is quoted as absolute.
- **Card scheme dispute timelines.** Visa Core Rules and the Mastercard Rules are the
  binding instruments for chargebacks and pre-arbitration; they were not read, and **no
  chargeback day-counts are asserted in this guide.**
- **Cheque clearing cut-off times.** Bank-published market guides in circulation give
  cut-offs of 3:00pm (Mon–Wed) and 3:30pm (Thu–Fri) with funds available after 2:00pm
  the next banking day, but the current SCHA/BCS clearing rules were not retrieved. The
  verified 2011 BIS figure (14:00 on the second business day) may no longer describe
  current practice.
- **FIDReC's terms of reference.** The four-week rule and the six-month filing window
  appear in FIDReC knowledge-base excerpts and in press coverage; the terms of reference
  themselves were not retrieved, and the S$150,000 limit is verified only as stated on
  FIDReC's site.
- **Intra-day GIRO sequencing.** Whether a given bank processes inbound salary credits
  before or after its direct debit run is not published by ABS. The ordering in
  Section 16 is illustrative of a mechanism, not a statement of any bank's schedule.
- **Dormancy, unclaimed monies and complaint handling.** No MAS-prescribed dormancy
  trigger, unclaimed-funds period or rule on escheat was verified, and no consolidated
  MAS notice on banks' internal complaint handling was retrieved; Section 10 therefore
  rests on FIDReC's published process, not on an MAS rule.

### 17.3 Glossary

- **Available balance** — funds the customer may use now: ledger balance adjusted for
  holds and uncleared items. Computed at the point of question; owned by no system.
- **CTS / CDD / DDA** — Cheque Truncation System; customer due diligence (EDD = enhanced);
  direct debit authorisation, the mandate behind a GIRO debit.
- **GIRO** — Singapore's interbank batch rail for scheduled, recurring and bulk payments.
- **FAST / PayNow** — the 24x7 instant SGD rail, and its addressing overlay.
- **Value date** — the date from which a posting counts for balance and interest.
- **Detection lag** — time between a defect occurring and anyone noticing; the retail substitute for cycle time.
- **Silent disagreement** — two systems holding inconsistent values for the same
  customer, each internally correct and balanced, discovered by the customer.
- **Reconciler** — the process that proves sub-ledgers, rails and the ledger against
  each other; in this guide, the real controller of the retail estate.

### 17.4 Cross-references

Wholesale case-shaped picture: [end_to_end_banking_processes.md](end_to_end_banking_processes.md).
Core-banking lifecycles deliberately not repeated: [core_banking_processes_guide.md](core_banking_processes_guide.md).
Governance asymmetry: [grc_retail_vs_cib_guide.md](grc_retail_vs_cib_guide.md). Rails, hub,
scale, exception repair: [payment_rails_guide.md](payment_rails_guide.md),
[payments_hub_guide.md](payments_hub_guide.md),
[real_time_payments_at_scale_guide.md](real_time_payments_at_scale_guide.md),
[payment_exception_repair_processing_guide.md](payment_exception_repair_processing_guide.md).
Architecture and platform: [bian_banking_architecture_guide.md](bian_banking_architecture_guide.md),
[bian_transaction_engine_guide.md](bian_transaction_engine_guide.md),
[core_banking_systems_guide.md](core_banking_systems_guide.md),
[coreless_banking_guide.md](coreless_banking_guide.md),
[bian_cash_management_domains_guide.md](bian_cash_management_domains_guide.md),
[banking_limits_domain_guide.md](banking_limits_domain_guide.md). Customer behaviour:
[customer_behaviour_modeling_guide.md](customer_behaviour_modeling_guide.md).

### 17.5 The Close

The retail end-to-end process is not a shorter wholesale process. It is a different
object: a stream of events against one persistent customer, decided by systems that each
hold a piece of the truth and none of the whole. That is why the retail failure is quiet,
why the customer finds it first, and why the reconciler — not the approver — is the
controller. Section 15's objections are not answered here, because the strongest of them
survives: routine retail is a stream, exceptional retail is a case.

*— Jack Liu Shurui, Solution Architect, Cymbal Bank. End of guide.*
