# Thought Machine Smart Contracts: Product-as-Code in Vault Core

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Context:** Core Banking / Product Architecture — what Thought Machine calls a *smart contract* in Vault Core: a financial-product program the ledger runs on an event. This guide owns the product-as-code model — the ledger objects a contract posts to, the hooks and lifecycle that execute it, the scheduling and versioning that make it a banking product rather than a workflow script, the testing and change-control estate a bank inherits when the product becomes code, and the disambiguation from blockchain smart contracts. It does not repeat the coreless/composable vendor debate, the general posting-engine account, or the interest-engine survey; those are cross-referenced.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Last Updated:** December 2026

---

### Table of Contents

1. [Overview: The Gap, the Boundary, the Thesis, and the Name](#1-overview-the-gap-the-boundary-the-thesis-and-the-name)
2. [The Company and the Product, Briefly](#2-the-company-and-the-product-briefly)
3. [The Ledger Model: Accounts, Balances, Addresses, Postings](#3-the-ledger-model-accounts-balances-addresses-postings)
4. [What a Smart Contract Is](#4-what-a-smart-contract-is)
5. [The Execution Model: Hooks, Batches, and Violations](#5-the-execution-model-hooks-batches-and-violations)
6. [What a Contract May Not Do](#6-what-a-contract-may-not-do)
7. [Scheduling and Time: Where the Banking Mechanic Lives](#7-scheduling-and-time-where-the-banking-mechanic-lives)
8. [Versioning and Change](#8-versioning-and-change)
9. [Testing](#9-testing)
10. [The Bank's Controls Over a Code-First Product](#10-the-banks-controls-over-a-code-first-product)
11. [What the Model Buys](#11-what-the-model-buys)
12. [What It Costs](#12-what-it-costs)
13. [The Case Against the Thesis](#13-the-case-against-the-thesis)
14. [Cymbal Bank Worked Example: A Promotional Rate That Expires Mid-Month](#14-cymbal-bank-worked-example-a-promotional-rate-that-expires-mid-month)
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References, and The Close](#17-glossary-cross-references-and-the-close)

---

## 1. Overview: The Gap, the Boundary, the Thesis, and the Name

### 1.1 The gap

This repository covers Thought Machine in passing in roughly thirty files, and in depth nowhere. The mentions are real but borrowed: the vendor appears as a row in comparison tables, a name in the coreless debate, a customer reference in a bank profile. What no existing guide explains is the one thing Thought Machine is actually selling — the **product-as-code model**: the claim that a financial product is not a set of parameters in a vendor's screens but a *program* that the ledger executes, version to version, on events, for the life of an account. That model is the subject of this guide. It is the banking idea in Vault Core; everything else the vendor markets (real-time ledger, cloud-native deployment, product library) is conventional modern-core positioning until you get to the contract.

### 1.2 The boundary — what this guide owns and what it cross-references

Other guides in this repository own adjacent ground, and this guide deliberately does not re-teach it:

| Adjacent subject | Owning guide | What this guide does with it |
|---|---|---|
| The coreless/composable debate and the cloud-core vendor landscape (including Thought Machine's place in it) | [coreless_banking_guide.md](coreless_banking_guide.md) | Links; does not reproduce the vendor table |
| Core-banking architecture patterns and modernisation programme design | [core_banking_systems_guide.md](core_banking_systems_guide.md) | Links; assumes its vocabulary |
| Posting engines in general, double-entry postings, backdating, EOD posting mechanics | [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) | Links; this guide covers only the Vault-specific contract boundary at the posting batch |
| The product factory and BIAN-shaped service decomposition of Oracle Banking Microservices Architecture | [oracle_banking_microservices_architecture_guide.md](oracle_banking_microservices_architecture_guide.md) | Links; the contrast between "product factory" and "product program" is drawn here |
| Blockchain smart contracts (Solidity, EVM, on-chain execution) | [../technology/smart_contracts_guide.md](../technology/smart_contracts_guide.md) and [../technology/solidity_guide.md](../technology/solidity_guide.md) | This guide owns only the **disambiguation** (§1.4); it does not re-teach blockchain mechanics |
| Interest engines across vendors (Vault's accrue/apply pattern is §7.4 there) | [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) | Links for the vendor comparison; this guide verifies the Python/schedule vocabulary at source and then owns the full model |
| Vault's standing against BIAN | [bian_banking_architecture_guide.md](bian_banking_architecture_guide.md) | Links; does not re-argue the BIAN alignment point |
| Testable code, unit-test design, test pyramid | [../technology/testable_code_guide.md](../technology/testable_code_guide.md) | Links from §9 |
| Migration of balances and history into a new core | [core_banking_data_migration_guide.md](core_banking_data_migration_guide.md) | Links from §7 and §14 |

### 1.3 The name, first — because it is the first thing that misleads

**A Thought Machine "smart contract" is not a blockchain smart contract.** It is a financial-product program written in a restricted subset of Python, stored and versioned inside Vault Core, executed by the platform's own contract engine when the platform calls a defined hook. It does not run on a distributed ledger, it is not replicated across untrusting nodes, it does not hold custody of assets, it has no token, no address in a chain, and no gas. It runs on the bank's own Vault deployment (or Thought Machine's SaaS tenancy), against the bank's own customer accounts, inside a single trust domain — the bank. Its "contract" is the **terms and conditions of a product** expressed as code, and its execution is the bank keeping its own promise to its own customer.

The industry has repeatedly had to say this out loud. A 2026 profile of the company put it plainly: Thought Machine uses the term "within a bank-core architecture; it does not establish that an ordinary deposit account is running on a public blockchain." A 2018 trade-press piece on the Lloyds deal described Vault as having "cryptographic ledgers for watertight security" — a claim that has not survived contact with the vendor's current documentation and should be treated as period journalism, not product fact. The name was chosen in 2014–2016, when "smart contract" meant "code that executes an agreement automatically"; the blockchain association arrived afterwards and has been a persistent tax on every explainer since. This guide uses the term only in the Thought Machine sense, and writes **"Vault contract"** where ambiguity is possible.

For the blockchain model — determinism enforced by consensus, gas metering, reentrancy, immutability by hash chaining — read [../technology/smart_contracts_guide.md](../technology/smart_contracts_guide.md) and [../technology/solidity_guide.md](../technology/solidity_guide.md). What the two models genuinely share is thin but real, and worth naming once: both are **deterministic programs executed to a schedule of committed state changes**. The difference is who must agree on the result. A chain needs thousands of mutually distrusting nodes to compute the same answer; a bank needs one ledger, one regulator, and one audit trail to be able to prove years later what the answer was. The same constraint — deterministic execution — falls out of two entirely different trust problems, and it explains why a Vault contract is also forbidden to read the outside world (§6).

### 1.4 The thesis

**In Vault Core the product is not configuration — it is a program the ledger runs on an event. That inverts risk: a parameter change becomes a code deploy, an analyst's job becomes a developer's, and the bank's defence becomes versioning, testing and the posting-batch boundary. The smart contract is deliberately restricted — deterministic, event-triggered, without I/O, committed in a batch — because a ledger cannot afford a contract that reads the outside world or fails to terminate. So the architecture is the constraint: what a smart contract cannot do is the design.**

Three consequences follow, and the guide is organised around them:

1. **The product artifact changes kind.** A product is no longer a row set plus a rules engine; it is a versioned source file plus parameters. That moves the change-control question from "who may edit this table" to "who may merge this code" (§8, §10).
2. **The risk does not disappear; it relocates.** No-IO, deterministic, no-wall-clock execution is not a limitation imposed on the bank by a cautious vendor. It is the minimum property set for a system whose outputs must be reproducible in an audit three years later and by a regulator with a different opinion (§6).
3. **The banker's arithmetic does not get easier.** Interest, day count, promotional rates, month ends, and cut-offs still have to be written down exactly, and now they are written in a language where a rounding decision is an explicit line of code rather than a vendor's default (§7, §14).

The strongest case against this thesis is printed in full in §13, and this guide does not pick a winner. The honest position is that product-as-code changes *which* discipline a bank must be excellent at; it does not remove the need for one.

---

## 2. The Company and the Product, Briefly

### 2.1 The company

**Thought Machine** is a London-headquartered banking-software company. Its own timeline says it was "founded in London in 2014 to engineer the world's first truly cloud-native core banking platform" (Thought Machine, "Our Story", thoughtmachine.net/our-story, retrieved 24 December 2026). The founder and CEO is **Paul Taylor**, a former Google engineer (he ran text-to-speech at Google after it acquired his company Phonetic Arts) — the founding year and founder are corroborated across the company's own releases and a decade of trade press (e.g. Finextra, "JPMorgan Chase to replace US retail core with Thought Machine's Vault", 2021).

One flag worth carrying: the current operating legal entity, **Thought Machine Group Limited** (company number 11114277), was **incorporated on 15 December 2017** and was named "TW SHELFCO 4988 LIMITED" until 11 January 2018 (Companies House, find-and-update.company-information.service.gov.uk/company/11114277, retrieved 24 December 2026). The "founded in 2014" claim and the incorporation date are not in conflict in any sinister sense — companies commonly incorporate a fresh vehicle years after starting — but a due-diligence file should record both, because "founded 2014" is a marketing-history date and "incorporated 2017" is the legal fact.

Headquarters: 7 Herbrand St, London WC1N 1EX; registered office 5 New Street Square, London EC4A 3TW; regional hubs in London, New York and Singapore, with offices in Lisbon, Miami and Sydney (thoughtmachine.net/our-story and the site footer, retrieved 24 December 2026).

### 2.2 The products

Two products, not one (Thought Machine, "The Vault platform comprises Vault Core and Vault Payments", Vault Core pre-NDA brochure, 2023):

- **Vault Core** — the cloud-native core banking platform: a real-time double-entry ledger plus the **Universal Product Engine**, in which financial products are defined as smart contracts. This guide is about Vault Core and its contracts.
- **Vault Payments** — the cards-and-payments processing platform, launched in 2022 to run card issuing/processing and payment scheme connectivity; it can run standalone beside a legacy core or alongside Vault Core (Thought Machine press release, "Thought Machine launches Vault Payments", 2022; the company timeline dates the launch to 2022).

Vault Core is offered as SaaS, bank-hosted on public cloud, or hybrid; the vendor describes it as cloud-agnostic (pre-NDA brochure, 2023; swisscom.ch describes bank-hosted deployments with unlimited testing instances when hosted by the bank).

### 2.3 Customers that can be verified at source

Only names with a retrievable primary or near-primary source and a date are listed. "Named as a client" is not the same as "live on Vault Core"; where a go-live is documented, it is noted.

| Bank / institution | What the source says | Source and date |
|---|---|---|
| **Lloyds Banking Group** (UK) | Strategic partnership; Lloyds invested £11m for a 10% stake in a £18m Series A; testing since 2017; deployment phase from 2019. Thought Machine's own timeline calls Lloyds its "first tier 1 client" in 2016. | Lloyds Banking Group press release, 7 November 2018 (republished at thoughtmachine.net/press-releases/strategic-partnership-with-lloyds-banking-group); fstech.co.uk, 7 November 2018 |
| **Atom bank** (UK) | Selected Vault for future products and services; Thought Machine announced the deal in November 2018. Atom's CEO Mark Mullen is quoted on the smart-contract system in the 2023 brochure. | finextra.com, "Atom bank signs up with Thought Machine" (2018); Computerworld UK, 25 January 2019 ("signed a deal with Thought Machine in November last year"); Vault pre-NDA brochure, 2023 |
| **Standard Chartered** (UK/HK) | Working with Thought Machine on Mox, its Hong Kong virtual bank, since October 2019; Mox officially launched 22 September 2020. | Standard Chartered press release, "Announcing the Official Launch of Virtual Bank Mox in Hong Kong", 22 September 2020; Thought Machine blog, "Thought Machine redefining banking with Standard Chartered" (retrieved 24 December 2026) |
| **JPMorgan Chase** (US) | Selected Thought Machine to replace its US retail core; Chase CIO Rohan Amin quoted on the "Smart Contracts framework". | American Banker, 21 September 2021; Finextra, 2021; Thought Machine's "Our Story" timeline dates the selection to 2020 |
| **SEB** (Sweden) | Uses Vault for UNQUO, its banking app for entrepreneurs and business owners. | American Banker, 21 September 2021; IBS Intelligence, 24 September 2021 |
| **Intesa Sanpaolo** (Italy) | Selected Vault for Isybank and invested £40m; Isybank targeted 4 million mass-market customers. Isybank subsequently went live on Vault Core, "just 12 months after initiating the deal". | Intesa Sanpaolo press release, 14 February 2022; Thought Machine press release, "Intesa Sanpaolo's Isybank goes live", 2023 |
| **Trust Bank** (Singapore) | "Using Vault Core… Trust scaled rapidly following its launch on 1 September 2022"; 100,000 customers in 10 days, 300,000 in two months; Trust CIO Rajay Rai quoted. | BusinessWire / Thought Machine, 29 November 2022 |
| **Morgan Stanley** (US) | Named a Tier 1 customer and a Series D participant. | Vault pre-NDA brochure, 2023; Thought Machine, "Thought Machine raises $160m in series D", 18 May 2022 |
| **ING, Eurazeo, JPMorgan Chase, Lloyds, SEB** (investors) | Existing investors following on in Series D (ING also named a client in Thought Machine releases). | Thought Machine Series D release, 18 May 2022 |
| **C6 Bank** (Brazil) | Built a carbon-offset account "from scratch using a subset of Python code". | Thought Machine blog, "How does Vault Core compare to closed-box systems…", retrieved 24 December 2026 |
| **Afin Bank** (UK) | Digital bank for underserved borrowers; live on Vault; "designed and launched a range of mortgage and savings products in just a matter of months". Project year 2024. | Thought Machine case study, thoughtmachine.net/case-studies/afin-bank, retrieved 24 December 2026 |

Two customer-related flags. First, Trust Bank: a sibling guide in this repository ([trust_bank_guide.md](trust_bank_guide.md)) states Trust Bank's cloud core is Mambu; Thought Machine's own 29 November 2022 release, carrying a quote from Trust's CIO, says Vault Core, and Finextra and IBS Intelligence reported the same in 2022. I could not retrieve a Trust Bank statement that resolves this; the weight of primary evidence in this pass is Vault Core, and the discrepancy is recorded in §15 rather than smoothed over. Second, names appearing in the vendor's marketing list (Lunar, Curve, Monese, Al Rajhi Bank Malaysia, HD Bank, Mox) are documented as clients in various releases but were not separately verified for go-live in this pass; they are not treated as evidence here.

### 2.4 Funding, as verified

- **Series A, £18m** (November 2018): Lloyds Banking Group invested £11m for 10% (Lloyds press release, 7 November 2018). Note the press release language: "as part of its 'Series A' £18 million investment round."
- **Series C, $200m** (November 2021): took the company past a $1bn valuation, with bank investors including JPMorgan Chase, ING and Standard Chartered (Finextra, "Thought Machine joins unicorn club", November 2021; Reuters, 14 February 2022).
- **Series D, $160m** (18 May 2022): led by Temasek, with Intesa Sanpaolo and Morgan Stanley, existing investors following on; valuation $2.7bn; Lloyd's licence extended to 2029 (Thought Machine press release, 18 May 2022; BusinessWire, 18 May 2022).
- **Revenue**: the company's timeline states it "surpassed the landmark milestone of $100m in annual revenue — achieving 59% ARR growth" in 2026, and that it was named a Leader in the Gartner Magic Quadrant for Retail Core Banking in 2025 (thoughtmachine.net/our-story, retrieved 24 December 2026). These are vendor statements; the Gartner report itself was not retrieved.

### 2.5 BIAN and the coreless position

Thought Machine joined BIAN in August 2020 and has participated in the BIAN Coreless Banking Initiative, yet this repository's BIAN guide records the vendor as **explicitly less BIAN-aligned** than the legacy vendors: Vault is API-native with its own product model and no BIAN conformance emphasis, so the bank does its own mapping. Both facts are true at once — BIAN membership is standards-community participation; BIAN alignment is a conformance claim — and this guide does not re-argue the point: read [bian_banking_architecture_guide.md](bian_banking_architecture_guide.md) §15.2 and [coreless_banking_guide.md](coreless_banking_guide.md) §2 for the debate and the membership history. The relevance here is narrow and architectural: **a Vault contract is not written in BIAN's service language.** Its nouns are accounts, balances, addresses and postings; the BIAN mapping, if a bank wants one, sits outside the contract, in the integration layer.

---

## 3. The Ledger Model: Accounts, Balances, Addresses, Postings

Everything a Vault contract does is done to four objects. Thought Machine's own training material introduces them as the resource model a contract writer must hold in their head: **accounts**, **postings** and **balances** (Thought Machine, *Vault Fundamentals: Smart Contracts*, training ebook © 2024, pp. 8–11 — a confidential vendor document; the copy used here was retrieved from a public Scribd mirror on 24 December 2026 and is flagged in §15 as an unauthorised copy). A fourth object, **parameters**, is where the per-account variation lives (§4).

### 3.1 Accounts

A customer account is the container. In the training material an account "can be associated with one or multiple customers and is governed by the logic contained within the Smart Contract associated with the account", and it carries metadata: opening date, stakeholders (a flat hierarchy of associated customer entities), instance and account-level parameter values, linked payment devices (cards or bank account numbers), and a free-form `account details` key-value field. **Every account is associated with a contract.** There is no "unmanaged" account in Vault Core; if you open one, a contract governs it.

### 3.2 Balances: the four dimensions, and what "bucket" really is

A balance in Vault is not a column on an account row. The training material defines a balance by four dimensions:

- **Asset** — what kind of value (the training example is "Commercial Bank Money"; the ledger is deliberately asset-agnostic, and Thought Machine's marketing has long claimed the ledger can hold currencies, crypto and reward points).
- **Denomination** — the unit (currency code, or a non-fiat denomination).
- **Address** — "like a sub-account": the training material's examples are a place to track interest, a customer's savings sub-pots, and fees a customer owes (overdraft fees). Think of it as a named compartment *inside* the account.
- **Phase** — there are three phases for each address: **Incoming**, **Outgoing** and **Committed**.

A balance has three attributes: **total credits**, **total debits**, and the **net** of the two — and the sign of the net depends on the account's **T-side**, i.e. whether the account is an asset or a liability on the bank's balance sheet. A deposit product is normally a liability (the bank owes the depositor); a lending product is normally an asset (the customer owes the bank). T-side is declared in the contract metadata, which is why a contract for a savings account and a contract for a loan are structurally different documents even when their Python is similar.

> **Terminology flag — "bucket".** The literature and practitioners often call these compartments *buckets*, and the brief for this guide did too. **"Bucket" is not the platform's word in any source I could reach.** Thought Machine's training material says **address** (and **phase**); the address is the compartment, and the phase splits it into incoming/outgoing/committed. Anyone arriving from a Mambu or Temenos background will find "bucket" a useful mental model and should not expect to see it in the API. This guide uses **address** and says "bucket" only when quoting others.

The practical consequence for a savings product is immediate: a contract can keep the customer's *principal* in one address, *accrued-but-unapplied interest* in a second, and *fees owed* in a third, all under the same account, with the ledger's real-time net position visible across all of them. That is a design decision the contract author makes in code — there is no product-configuration screen where you create a bucket. The address names are in the contract.

### 3.3 Postings, posting instructions, posting instruction batches

The training material's definition is precise and worth quoting in full:

- "Posting Instruction Batches represent the movements of funds between accounts. An account may have zero or many postings associated with it."
- "A single Posting Instruction Batch is made up of many Posting Instructions."
- "Posting Instructions will always contain at least two postings."
- "Postings can either be credits ('value being added') or debits ('value being removed')."
- "Postings are immutable. They are stored in an append only ledger, which is the source of truth of the financial movements within Vault."
- "Because postings cannot be edited, you will need to make new backdated postings if you wish to amend or correct a posting that has been committed to the ledger."

Three layers, then: the **posting** (one credit or debit to one balance), the **posting instruction** (a balanced set of at least two postings, e.g. a debit and a credit), and the **posting instruction batch** (many instructions, the object the Posting API accepts). The Posting API field names that third-party integration templates map onto this object are consistent with that shape: a `posting_instruction_batch` carrying `posting_instructions`, each with one of the typed instruction bodies (`inbound_hard_settlement`, `outbound_hard_settlement`, `transfer`, `custom_instruction`), a `target_account` with an `account_id`, an `internal_account_id`, `instruction_details` (name, description, transaction sub-type, etc.), and client-supplied identity fields `client_batch_id` and `client_transaction_id` (MuleSoft Anypoint Exchange, "FINS Thought Machine Accounts System API — Data mappings", retrieved 24 December 2026). The same template shows the endpoints as `…/v1/posting-instruction-batches:asyncCreate`, i.e. an asynchronous create and, by implication, a synchronous one.

The academic literature describes the same machine at one remove: "funds and assets are moved between clients accounts by sending posting instructions, that are processed against the logic defined in a smart contract, determining whether the posting is rejected or accepted. Accepted postings are entered into the ledger, causing the corresponding updates in account balances" (A. F. G. M. Pinto, *Blockchain Interoperability with Banking Legacy Systems*, MSc thesis, Universidade de Lisboa, October 2024, §3.2 — a secondary source, but an independently written one).

Two consequences the contract author must internalise:

1. **You cannot erase.** An accrual that was posted wrong is not deleted; it is corrected by a new posting, perhaps backdated. The contract must therefore be able to *live with its own history*, and an accrual routine that recomputes from history must be idempotent about what has already been applied.
2. **All money movement is a posting.** There is no "just update the balance" short cut inside a contract. Interest accrual posts. Fee waiver posts. Rebalancing between addresses posts. This is why the posting boundary (§5) and the contract boundary are the same boundary: the only way a contract changes the bank's books is by instructing postings that the ledger then accepts or rejects.

**Internal accounts.** Bank-side ledger positions (interest expense, fee income, suspense) are ordinary accounts in Vault, referenced from a posting instruction by `internal_account_id` rather than by customer account id (MuleSoft mapping, above). A contract conventionally names its internal accounts as account-id parameters so that different legal entities or product variants can point at different books without a code change. The vendor's own product library follows this pattern; the exact parameter naming convention is not documented publicly and is left as an implementation detail here.

---

## 4. What a Smart Contract Is

### 4.1 The language, and the API

A Vault contract is **Python** — more precisely, a restricted subset of Python, executed by the platform's contract engine, with all interaction with the platform going through a published library called the **Contracts API**. Verified formulations, in ascending order of specificity:

- "Smart Contracts are simple or indeed complex products written in a **subset of python**" (*Vault Fundamentals: Smart Contracts*, © 2024, p. 14).
- "allowed banks to build the product from scratch using a **subset of Python code**" (Thought Machine blog, "How does Vault Core compare to closed-box systems…", retrieved 24 December 2026).
- "Smart Contracts are written as **strictly controlled and limited Python Code** that is loaded and executed by Vault Core" (Thought Machine-commissioned Celent profile, "tm-celent-2025", p. 5).
- "a smart contract is python code that is run by Vault to operate one or more financial products" (*Vault Fundamentals*, p. 7).

There is a **versioned Contracts Language API**. Thought Machine's own Configuration Services page refers to "version 4.0 of the smart contract language API" (info.thoughtmachine.net/configuration-services-project, retrieved 24 December 2026); a partner, Ikigai Digital, dates Contracts Language API 4 to "late 2022", "integrated into Vault Core 4.5", and notes that "Thought Machine publish a compatibility matrix to describe the relation of Vault version against the Contract Language version", that "Vault Core ships a major release in every calendar year", and that deprecated APIs are removed in a later release (Ikigai Digital, "Supercharge your Thought Machine Vault Core Smart Contract API v4 upgrades", 17 November 2023). Vault Core 5 was launched in 2024 (Celent profile, 2025; and Thought Machine's 2025 "Introducing Vault Core 5" product talk), and Thought Machine's 2024 training ebook is written against the v5 feature set (it notes that account-level parameters and root-level parameters were "introduced in Vault v5.0").

> **What I could not verify:** the third-party claim that Vault contracts are written in "a purpose-built language" (Afin Bank's CTO, FF News, 20 July 2026). Every vendor source I retrieved says Python or a subset of Python, and the Contracts API is described as a Python implementation (Ikigai, above). I read Afin's phrase as loose language for "a restricted Python", not as evidence of a proprietary language, and flag it in §15. Equally, **no source I reached names a Python language version**, and the Contracts API reference — where function signatures, allowed imports and numeric types would be documented — is behind a login (§16).

### 4.2 The anatomy of a contract

The training material walks an "empty smart contract" section by section (pp. 30–33). A contract is a structured document, not a loose module:

| Section | What it holds (per *Vault Fundamentals*, © 2024) |
|---|---|
| **Metadata** | The Contracts API version in use; the contract's own version number ("custom and is owned by the bank, the version number will be incremented each time you upload the smart contract to Vault Core"); display name (shown via API and the Operations Dashboard); summary; **T-side** (asset or liability) |
| **Parameters** | Instance, template, derived, and expected parameters (plus, from v5, account-level and root-level parameters) |
| **Flags** | Boolean switches on the account that hooks may read and write |
| **Events** | The scheduled events the product uses, "as well as any tags and groups for events" |
| **Data fetchers** | The declarations of what data hooks may request: balance observations and intervals, posting intervals, parameters |
| **Hooks and decorators** | Which lifecycle functions the product implements, and their declared data requirements |

The **@fetch_account_data** decorator names the data fetchers a hook needs before execution; **@requires** declares whether template/instance parameters are needed. The training material is emphatic that data fetching is *declared, not discovered*: "Vault will fetch the data prior to the hook being executed", and "fetching more data than you need to retrieve from Vault incurs a performance penalty" (pp. 22–24). This is one of the clearest places where the platform's design philosophy shows: a hook is a pure function of a **pre-declared slice of the ledger**, which is what makes its execution predictable and its cost governable.

### 4.3 Upload, versioning, instantiation

The lifecycle the vendor documents:

1. **Write** the contract in Python against the Contracts API.
2. **Upload** it to Vault Core. Each upload increments the contract's own version number (training material, p. 31). Uploads and parameter changes are "completely managed via the API and can be self-serviced without vendor intervention" (Celent profile, p. 5); the vendor also markets an SDK, a developer portal and "integrated smart contract builder tools" (thoughtmachine.net/deployment, retrieved 24 December 2026).
3. **Instantiate** it as a **product version**. A product has a product ID and its versions carry version IDs, "enabling the maintenance of a historical record of a product" (swisscom.ch, "Vault Core — hyper-configurable core banking system", retrieved 24 December 2026). Both notes describe the same object from different sides: the contract's own version number is the product version that accounts are opened against.
4. **Open accounts** against a product version. The contract instance on the account is what runs; the account's parameters (instance-level, and from v5 account-level) supply the customer-specific values. The training material's entity model is explicit that accounts are *always* associated with a contract.
5. **Upgrade** an account to a newer version when the bank chooses, via the conversion hook (§8).

Afin Bank's CTO describes the resulting audit property in the strongest terms available in a customer source: "Every contract version is an immutable artefact. Once deployed, it cannot be altered, only superseded. Every account is permanently pinned to the exact contract version it was originated under" (FF News, 20 July 2026). That is a customer's account of the model, not vendor documentation, and it needs one caveat — accounts can be *moved* to a new version via the conversion hook, so "permanently pinned" means "governed by a recorded version at every point, with movement being an auditable event", not "forever frozen".

### 4.4 Supervisor contracts

Afin's CTO also states that "Vault supports supervisor contracts, contracts that orchestrate behaviour across multiple child contracts", which would let a mortgage, an offset savings account and an insurance wrapper be governed as one financial position (FF News, 20 July 2026). I could not verify this in vendor material; the public Product Library descriptions do not mention supervisor contracts. It is plausible (it is the natural next step from account-to-account orchestration through posting instructions) and it is exactly the kind of claim that should be confirmed against the documentation hub before architecture depends on it. Flagged in §15.

---

## 5. The Execution Model: Hooks, Batches, and Violations

### 5.1 The event that runs a contract

A Vault contract has no `main()`. It has **hooks** — "the standardised interface by which Vault communicates with a given Smart Contract", in the training material's words (p. 19) — and the platform calls the appropriate hook when an **event** occurs. Four kinds of event are documented in the training material:

1. **A posting instruction arrives** for the account (an external payment, a card authorisation, an internal transfer).
2. **The account's lifecycle state changes** — it is opened, or it is closed, via the Core API.
3. **A parameter changes** on the account (or on the product).
4. **A scheduled event fires** — the clock-based trigger the contract itself declared, at the frequency the contract author chose.

That is the whole execution model, and its smallness is the point. There is no background thread, no queue consumer written by the bank, no polling loop. The bank writes the *terms*, declares *when* they must be evaluated, and the platform supplies the events.

### 5.2 The hooks

The hook names below are taken from Thought Machine's 2024 training ebook (v5-era naming), which walks the account lifecycle in order. Where an older, widely circulated naming exists (Contracts API v4), it is given in the second column with a source-quality warning: those names come from third-party exam-preparation material, not from vendor documentation, and should be treated as unverified until confirmed in the gated docs.

| Hook (v5, per *Vault Fundamentals* © 2024) | v4-era name reported by third-party exam-prep material | When it runs | What the training material says it is for |
|---|---|---|---|
| `activation_hook` | `post_activate_code` | When an account's status moves to **open** | Disburse a loan to a linked account; pay a sign-up bonus during a promotion |
| `execution_schedules` | `execution_schedules` | On account opening | "Would set the schedules which need to be executed at the frequency and timings directed by the client" |
| `pre_posting_hook` | `pre_posting_code` | Before a posting is written to the ledger | Validate: "Would this posting exceed the customer's maximum balance?", "Are there any flags… indicating we should stop this posting?" — **blocking** |
| `post_posting_hook` | `post_posting_code` | After the posting is on the ledger | Rebalancing, automatic savings, fee charging, "all other journeys that should be undertaken after a posting" |
| `scheduled_event_hook` | `scheduled_code` | When a declared schedule fires | "Logic written such as profit accrual" — entirely product-specific |
| `pre_parameter_change_hook` | `pre_parameter_change_code` | Before a parameter change is accepted | Validate the proposed change |
| `post_parameter_change_hook` | `post_parameter_change_code` | After the change is accepted | "Re-calculating profit on an account" |
| `conversion_hook` | `upgrade_code` | When an account is moved to a new contract version | "Rebalance an account's balance addresses according to the new setup on Version 2" |
| `deactivation_hook` | `close_code` | When the account is closed | Zero out residual balances (e.g. fractions of a currency) |

Two cautions on this table. First, the v4 names are *not* verified: they appear in a leaked exam-preparation document (docsity.com, "Thought Machine Quiz Questions and Answers", retrieved 24 December 2026) whose provenance is a braindump, and the spelling mix (`post_activate_code` vs `pre_posting_code`) shows the v4 API's own inconsistent naming rather than a reliable reference. Second, **the existence of the hooks is verified, their signatures are not**: the training material says hook arguments such as an effective date are supplied, and third-party code samples show a scheduled hook receiving `effective_date`, but the authoritative signatures are in the gated Contracts API reference (§16).

### 5.3 The hot path and the blocking rule

The training material divides hooks by where they sit in the transaction:

- The **pre-posting hook is on the hot path**: "it typically has strict performance SLAs", because "it can potentially block the committing of a posting to the ledger on a hot path, such as a card payment or bank transfer. Payment providers generally expect a Payment to be accepted or rejected within a few seconds." It is therefore "limited in what data it can fetch and what Hook Directives it has access to", and the vendor recommends it do "a simple balance check against the proposed posting amount" (pp. 27–28).
- **All other hooks are non-hot-path**: "access to all directives and data", no strict SLA but still expected to perform. The training material's own worked example of the distinction: "it is better to charge overdraft fees in the post_posting_hook instead of the pre_posting_hook so it doesn't delay accepting the payment."

This is a genuinely instructive banking-engineering constraint. The bank's product logic is split across a latency cliff: whatever must be decided *before* money moves gets a few hundred milliseconds and a thin data slice; everything that is merely *consequential* gets the full ledger. Designers who put policy logic in the pre-posting hook (a fraud score, an external risk call, a complex tiering calculation) are not just breaking a vendor guideline — they are placing their contract in the payment path, where a slow hook becomes a declined card.

### 5.4 The posting-instruction batch as the unit of commit

The batch is where the contract and the ledger meet, and it deserves to be described precisely, including where the public description stops.

**What is verified.** A Posting Instruction Batch is the object the Posting API accepts; it contains many posting instructions; each posting instruction contains at least two postings; postings are immutable and append-only; accepted postings update balances; hooks run around the instruction's acceptance (`pre_posting_hook` before, `post_posting_hook` after). The training material calls the pre-posting hook "blocking the posting from being saved to the ledger" (p. 26). The API offers an asynchronous create (`:asyncCreate`, per the MuleSoft template) as well as, by implication, a synchronous one; client-supplied idempotency keys (`client_batch_id`, `client_transaction_id`) exist on the batch and instruction objects.

**What is not verified.** The public sources I could reach do **not** state the failure semantics of a *batch* whose instructions partially fail. It is one thing to say a batch is "the unit of commit" and another to say that one rejected instruction rolls back its siblings. The carefully worded truth is: **each posting instruction is a balanced, atomic money movement against a single account (its legs must be a credit and a debit that balance); the batch is the API's unit of work and the unit at which hooks execute; whether the batch is a transaction boundary is a question whose answer is in the Contracts API/Posting API documentation, not in the training material.** The postings guide in this repository ([posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md)) covers the general mechanics of batched posting and the hard-settlement lifecycle; the point here is narrower and architectural: a bank designing on Vault should assume atomicity **per instruction**, design its batch construction so that each instruction is independently meaningful, and confirm the transaction boundary with the vendor in writing.

**Why the boundary matters for a code-first product.** Because the hook is the only place the contract runs, and the hook runs *at* the boundary, the contract cannot "check later". A pre-posting rejection is the ledger refusing the money; a post-posting correction is a *new* posting. There is no third state in which the money moved but the contract has not yet decided. This is what people mean when they say the batch boundary is the atomicity story — not because the batch is necessarily one transaction, but because it is the *only* seam at which a contract may intervene, and everything after it is history.

### 5.5 Violations, rejections, and what the caller sees

When a contract's pre-posting logic refuses a posting, the platform must tell the caller why. The public evidence on the shape of that answer is thin but consistent: third-party integration mappings reference an `account_violations` collection on the posting outcome, with a `type` field mapped to a dispute reason (MuleSoft, "FINS Thought Machine Accounts System API — Data mappings", retrieved 24 December 2026). The term **violation** is therefore the platform's word for "a rule of the contract (or of the platform) was breached by this posting", and the batch response carries it back to the caller.

What the public sources do **not** give is the enumerated violation codes, the exception class a contract raises to trigger one, or whether a contract can attach arbitrary reason text. The v4-era exam material hints at hook return conventions (it asks which hooks are "on the hot path" and whether they have access to "all directives and data"), but a braindump is not a specification. The safe architectural statement: **a rejected posting is a first-class outcome of the contract, is surfaced to the caller with a type, and is not an error the bank's integration can ignore.** The operative detail — how a bank's own contract throws that rejection — must be read from the Contracts API reference behind the login. This is precisely the kind of gap that a "the code is the documentation" narrative papers over: the code is the *product's* documentation; the *platform's* contract with the code is still a vendor document.

---


## 6. What a Contract May Not Do

### 6.1 The sandbox is documented; the deny-list is not

The public record establishes the *shape* of the restriction, not its clauses. Verified statements:

- Contracts are "deterministic, versioned code artefacts … [that] execute within a secure, sandboxed runtime" (Afin Bank CTO, FF News, 20 July 2026).
- Contracts run "in a sandboxed environment during transaction processing", giving "immediate, deterministic results" (Vacuumlabs, "Thought Machine Vault Core: Guide & Partners", retrieved 24 December 2026).
- Vault's **smart contract simulator** "executes the product in an identical, isolated version of the smart contract engine" (swisscom.ch, retrieved 24 December 2026) — an isolated copy of the *same* engine, which is what makes a simulation predictive of production.
- Contracts are "strictly controlled and limited Python Code that is loaded and executed by Vault Core" (Celent profile commissioned by Thought Machine, 2025, p. 5).
- A contract's data access is **declared in advance** through `@fetch_account_data` and data fetchers; the platform "will fetch the data prior to the hook being executed", and over-fetching "incurs a performance penalty" (*Vault Fundamentals*, © 2024, pp. 22–24).

What no public source I reached enumerates is the actual prohibition list: which imports are blocked, whether filesystem or socket access is denied at the interpreter or the API level, what the execution time limit is, which built-ins are removed. Those belong in the Contracts API reference at docs.thoughtmachine.net, which returns a login wall to an unauthenticated request (verified: the documentation root answers with an Okta-gated page; Ikigai's article on smart contract testing likewise notes the tutorial link "requires Okta access — you can request it to be setup by Thought Machine"). The reasoning below therefore distinguishes **what is verified** from **what the design of a ledger requires** and labels the second as reasoning.

### 6.2 No external I/O — argued as a ledger requirement

A contract cannot call an external service, and the architecture assumes it cannot: everything it needs about the world arrives as a declared fetch from Vault's own data (balances, postings, parameters, flags) or as an argument to the hook. The design reason is not vendor caution; it is the audit requirement.

Consider what would happen if a contract could call a rates API at accrual time. The interest posted on 14 November would depend on what a third party's endpoint returned at 23:59 that night. Re-run the accrual in a dispute two years later and the endpoint returns something else — or nothing. The bank's books would be a function of an external system's uptime, and the regulator's ability to reconstruct the calculation would depend on a vendor log the bank does not own. **A ledger's outputs must be reconstructible from the ledger's own inputs.** No network, no filesystem, no process spawn, no environment variables: each of these is just "some input the ledger did not record".

The practical pattern that follows is worth stating because it is where bank architecture meets the contract: **external facts become inputs.** A rate change from the treasury system, a base-rate move from the central bank, a fee schedule from product management — none of these can be pulled by the contract; they must be *pushed in* as a parameter change (which triggers the pre/post parameter-change hooks) or as a posting (which triggers pre/post posting hooks). Vault's **parameter timeseries** is the mechanism the training material points to for values that change over time (its "Timeseries" chapter, pp. 43–46; the `get_parameter_timeseries` accessor appears in third-party sample code, not in vendor public docs). The consequence for the bank is an integration to build: a rate feed is not a service the contract calls; it is a **parameter-maintenance process with its own controls**, for which the contract is a consumer.

### 6.3 No wall clock — time arrives as an argument

`now()` is also an outside input, and for the same reason it is not available to the contract in the ordinary sense. The platform's design — inferred from the hook contract and confirmed by the training material's lifecycle walk — is that **time is supplied**:

- the scheduled hook is invoked *for* an event with the event's effective date (third-party samples show `scheduled_code(effective_date, event_type)`; the v4 exam material asks about `scheduled_code(effective_date)`);
- the posting hooks run in the context of a posting instruction, which carries value/insertion timestamps;
- the parameter-change hooks run for a change with an effective date;
- and the Contracts API exposes explicit time accessors where an account fact is needed — the training material names three helper methods it expects authors to use: `get_account_creation_datetime`, `get_flag_timeseries` and `get_permitted_denominations` (p. 25).

So the contract's notion of "today" is **the date of the event that woke it**, not the wall clock of the machine that ran it. This is what makes a scheduled accrual reproducible: run the 14 November accrual on 14 November, or during a replay in 2029, and the function receives the same date and reads the same historical balance and the same parameter values as at the time, producing the same number.

### 6.4 It must terminate, and it must be cheap

A contract that loops over an account's whole posting history is not forbidden by a rule so much as killed by one. Thought Machine's own Testing-as-a-Service write-up publishes the failure mode in the vendor's words: a "highly complex revolving line of credit smart contract, which included 1-year overdue logic, timed out due to *O(n)* computational complexity. In production, this would have stalled the EOD/EOM window" (thoughtmachine.net/blog/testing-as-a-service, retrieved 24 December 2026). The same document describes scheduled EoD and EoM processes being exercised in a "Production-Twin" at 59 million accounts and a 30% reduction in EoD processing time achieved by database tuning.

Three design requirements fall out, and they are ordinary software engineering wearing banking clothes: **bound your inputs** (fetch an interval of postings, not all of them); **bound your loops** (a per-day accrual reads one day's balance, not a reconstructed history); and **keep the scheduled hook O(1) in the account's age**, because it will run for every account on the same night. The vendor's own performance service exists because this requirement is regularly missed by banks writing their first contracts.

### 6.5 Decimal arithmetic and rounding

What is verified: there is no public statement of the numeric type the Contracts API uses for amounts, nor of the rounding helpers it provides. What is certain from the domain: a ledger cannot use binary floating point for money, so amounts must be handled in a fixed-precision decimal representation, and **every division (a day's interest is a division by 365 or 366) must state its rounding policy explicitly** — how many decimal places, which rounding mode, and at what point the result is rounded (per day, per accrual run, or at application).

Why this is a design decision rather than a detail: the contract *is* the product's arithmetic. If the daily accrual is rounded to 8 decimal places and the application is rounded to 2, the customer's annual yield differs by a few cents from a contract that rounds the daily figure to 2. Neither is "wrong" in the abstract; the bank's terms and conditions, its disclosed interest calculation method, and its regulator's expectations pick one. In a parameter-driven core that policy is a vendor setting the bank selects; in Vault it is a line of code the bank writes and a test the bank owns. §14 quantifies the difference on a real-looking balance.

### 6.6 The architecture is the constraint

Put the five restrictions together and a picture emerges that is worth naming, because it is the opposite of how vendor limitations are usually read:

| Restriction | The question a ledger designer asks | What the constraint buys |
|---|---|---|
| No external I/O | "Can I reconstruct this posting's calculation from records I own, in five years, without the third party?" | Reproducible audit trail; no dependency on external uptime for booked money |
| No wall clock | "Would this run produce the same answer tomorrow and in a replay?" | Determinism; re-runnable accruals; testable time (a simulator can advance the date) |
| Declared data fetches | "What is the maximum work this hook can do, and who can see it?" | Bounded latency on the hot path; predictable cost at EOD |
| Must terminate quickly | "What happens to the 23:00 window if this hook is slow on every account?" | The EOD window survives; the bank's staffed operations don't become the release valve |
| Deterministic, restricted Python | "Who can change the product, and can we prove what version did what?" | Versioned, reviewable, diffable product logic |

**What a contract cannot do is the design.** The absence of `requests.get`, of `datetime.now()`, of arbitrary imports, is not a checklist of a vendor's immaturity. It is the property set that makes "the code is the product" safe enough for a bank: every input recorded, every execution reproducible, every version identifiable.

---

## 7. Scheduling and Time: Where the Banking Mechanic Lives

### 7.1 The scheduler is the bank's clock

Because a contract cannot read the clock, **the platform's scheduler is how time enters a product**. The mechanism, per the training material (pp. 19–21):

1. The contract's metadata declares its **events** — the scheduled events the product needs, with "any tags and groups for events" (*Vault Fundamentals*, p. 31).
2. On account opening, the platform runs the contract's `execution_schedules` hook, which "would set the schedules which need to be executed at the frequency and timings directed by the client when writing the Smart Contract" (p. 19). Different products can therefore have different schedules; the schedule is part of the product definition, not of the platform's batch calendar.
3. When a schedule fires, the platform calls `scheduled_event_hook`, and "according to the timings that have been set in the activation_hook, the scheduled_event_hook will then execute logic written such as profit accrual" (p. 21).

Note the asymmetry that matters on the second read: the *cadence* is declared once, when the account opens; the *logic* is whatever the contract's scheduled hook says; and the *trigger* is a platform event with a date. A product can therefore have several schedules (e.g. a daily accrual and a month-end capitalisation) and distinguish them inside one hook by event type or tag — which is exactly what third-party sample code does, dispatching on an event type string.

### 7.2 EOD, EOM, and the "no batch" claim

Thought Machine's marketing has claimed that Vault Core "operates in real time, with no batch processing" (Vault Core pre-NDA brochure, 2023). The scheduler makes that claim true only in a narrow sense, and the vendor's own later material shows the wider one: contracts declare scheduled events, they are grouped, and the vendor's Testing-as-a-Service paper describes ingesting a bank's "projected volumes" to "test complex End-of-Day (EoD) and End-of-Month (EoM) scheduled processes", catching a contract that "would have stalled the EOD/EOM window" (thoughtmachine.net/blog/testing-as-a-service, retrieved 24 December 2026). **There is a window.** There are nightly scheduled processes running across the whole book. What is gone is not the batch *pattern*; it is the batch *file* and the multi-hour, all-or-nothing closed period that legacy cores build around it.

The orchestration vocabulary is the newest and least publicly documented part of the model. What can be verified:

- Vault Core 5.0 brought "EOD Management: New Processing Groups to improve EoD orchestration; Timezone awareness on a group level; Ability to pause and restart schedules" (Ikigai Digital, "Seamless TM Vault Core and Smart Contract Upgrades", 22 May 2023 — a pre-release partner summary, explicitly "not an exhaustive list").
- Thought Machine sells a "Vault Jobs application" for "enhanced observability of Smart Contract schedules" and "self-service triage when a failure occurs" (same source, listing Vault Core 5.0 changes).
- The sibling guide [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) §7.4 describes an **accrue-then-apply** pattern ordered by EOD schedule groups, and asserts that if the accrue schedule fails for an account on a day, the apply schedule does not run. That assertion is consistent with a grouped scheduler that can pause and restart, but I could not re-verify the failure-propagation rule in any public source in this pass; it is recorded as flagged in §15.

The practical picture for an architect: schedules are grouped for orchestration, groups can be timezone-aware (which is how a multi-country bank's local cut-offs are expressed), and the group is the unit at which a bank's daily processing is observed, paused and triaged. Whether a group is a strict dependency chain (accrue must succeed before apply runs) is a semantic to confirm in the documentation, not to assume from the phrase "group".

### 7.3 How a daily accrual is actually expressed

A daily accrual in a Vault contract is a small, specific program, and its shape is worth spelling out because it is where "product as code" stops being a slogan. The scheduled hook must, for the effective date `d` supplied by the platform:

1. **Identify the event.** Which of this product's scheduled events fired — the daily accrual, the month-end application, a promotional-rate expiry check? (Dispatch on the event type/tag.)
2. **Read the balance.** The principal (or "cleared", or "available" — whichever the terms specify) as at `d`, from a declared balance fetcher/observation. Not the balance today; the balance *at the effective date*, which is why balance fetchers take an observation at a timestamp or an interval.
3. **Read the rate as at `d`.** A rate that changes mid-period must be read from a **parameter timeseries** evaluated at `d`, not from a single current value — otherwise a mid-month rate change reprices the days before it. This is the single most common design error in a first contract, and §14 is built around it.
4. **Compute the day's interest** under the stated day-count convention, and round per the stated policy.
5. **Post it.** Credit the account's accrued-interest address and debit the bank's internal interest-expense account, as a posting instruction. The accrual is now a *balance the ledger holds*, not a number recomputed later.
6. **Do nothing else.** No application, no capitalisation, no statements — those are different events, on different schedules.

Step 5 is the architectural heart of the whole guide. Because the accrual is **posted**, the accrued-to-date figure is an immutable, auditable ledger fact attached to a known contract version. Because it is posted to a **separate address**, the customer's available principal is untouched until application. And because it is posted *daily*, a later version change cannot silently restate it — the history exists as postings, not as an inference from a formula (§8).

### 7.4 Business calendars, cut-offs, and the missing `now()`

The restriction bites hardest here, and banks underestimate it. A contract has **no business-calendar service to call**. If the product says "interest is capitalised on the last business day of the month", the definition of "last business day" — which weekends, which public holidays, which jurisdiction's holidays, what happens when a holiday falls on a weekend — must be *in the contract or in the parameters*.

That is not a defect; it is a design choice with a cost and a benefit. The benefit: a calendar that is data (a parameter or a library inside the contract) is versioned, testable, and identical in production and in a simulation. The cost: the bank now owns the maintenance of that calendar as **change-controlled product data**, and the year-end holiday table becomes a release, not an admin screen edit. Banks that treat a public-holiday table as an operations spreadsheet will find that in Vault it is either a parameter with an effective-dated timeseries (change via API, triggers parameter hooks) or a constant in code (change via a contract version). There is no third option where it is casually edited in a back office.

The same applies to cut-offs. A 23:00 SGT cut-off for value dating is either a schedule time (declared by the bank in the schedule) or a condition in the posting/PI hooks comparing dates. **Value date versus posting timestamp** is not a distinction the ledger will make for you: the posting instruction carries timestamps (value and insertion), and the contract decides what they mean for the product's accrual. Being explicit about that in the contract is what makes "interest accrues from the value date" an auditable statement rather than an accident.

### 7.5 Backdating: the mechanic that separates a contract from a spreadsheet

Postings are immutable but backdatable: the training material says that to correct a committed posting "you will need to make new backdated postings" (*Vault Fundamentals*, p. 10). A backdated posting changes the historical balance series. For a daily-accrual product this creates a real question the contract must answer: **does a backdated deposit earn interest for the days it was backdated into?**

There are two defensible answers — restate (recompute, and post a catch-up accrual for the affected days) or accrue prospectively only (ignore history) — and they are different products. The contract must implement one of them explicitly, and its accrual fetch must be designed for it: an interval balance fetch can reconstruct the historical series, an observation at `d` cannot. Restating requires idempotency (do not double-post a day already accrued) and a record of what has been accrued, which is exactly why the "accrued address" of §7.3 step 5 is worth the discipline. This is banking mechanics that no amount of intuitive configuration produces; it is a decision with a formula attached.

---

## 8. Versioning and Change

### 8.1 Three version axes, not one

A bank running Vault has to govern at least three independent version numbers, and conflating them is a common source of confusion in architecture documents:

1. **The contract's own version** — the bank's product version, incremented on every upload (training material, p. 31), with a product ID and version IDs that preserve the history (swisscom.ch).
2. **The Contracts API version** — the platform interface the contract is written against (v3 → v4 in late 2022/Vault Core 4.5 → the v5 feature set in Vault Core 5, launched 2024).
3. **The Vault Core platform version** — the engine and API release train, which ships a major release each calendar year (Ikigai, 17 November 2023) and whose compatibility matrix maps platform versions to contract-language versions.

A change to (1) is a product change the bank makes. A change to (2) is an upgrade the bank must make because the platform will stop supporting the old API. A change to (3) is a platform upgrade that can require *both* the other two. "Configuration" in a parameter-driven core had one version axis (the product version) plus the platform; product-as-code has three, and the bank's change calendar must hold all three.

### 8.2 Multiple versions live at once — by design

The model is built for **concurrency of product versions**. A new contract upload creates a new version; existing accounts continue to be governed by the version they are pinned to; new accounts can be opened on the new version immediately. Afin's CTO frames this as the operational win: "We can deploy a new version of a fixed-rate mortgage contract without touching the variable-rate contract, without redeploying origination services, and without scheduling a maintenance window" (FF News, 20 July 2026). The vendor's contributor material makes the same point from the product-management side: "you can launch products on demand without impacting existing running accounts or products. There is no downtime and no disruption when deploying Smart Contracts to Vault" (*Vault Fundamentals*, p. 16).

The bank-side corollary is less comfortable and belongs in the same breath: **a live estate of N product versions is N sets of behaviour in production.** The contract version is now part of the data model of every account, and every report, dispute, and regulator query has to be answered against the version that produced the posting — not the current library version. That is a data-engineering requirement (version as a first-class dimension in the warehouse) that a parameter-driven core does not impose in the same way, because its product versions are usually few and its changes are row edits.

### 8.3 Moving an account between versions

Accounts move by an explicit act, not by drift. The platform gives the bank two levers, and the distinction is the most useful thing a product manager can learn about Vault:

| Lever | What changes | What runs | When to use it |
|---|---|---|---|
| **Parameter change** | Values the contract reads (rate, limit, fee, promotion end date) | `pre_parameter_change_hook`, then `post_parameter_change_hook` | The *terms* change; the *structure* does not. This is the normal path for a rate change or a campaign. |
| **Contract version upgrade** | The contract code itself | `conversion_hook` | The *structure* changes — a new balance address, a new fee, a different accrual shape — or a platform API must be migrated. |

The training material's own example of the conversion hook is telling: it "could take actions such as rebalance an account's balance addresses according to the new setup on Version 2 of a Smart contract product version" (p. 21). That is, the hook exists precisely because a new version may need the *existing balances* re-seated to match its new structure. The bank writes that migration logic as code, tests it on the estate, and runs it — for a set of accounts, at a date it chooses.

This is also where "our accounts are pinned to a version" (Afin) and "we upgrade accounts" coexist: pinning makes the current version an auditable fact; conversion is the audited event that changes it.

### 8.4 What a mid-period version change does to accrual

This is the sharpest question in the whole model, and the answer is a design discipline rather than a platform feature. Consider an account mid-month, on version 12, with accrued interest for eleven days sitting in its accrued address. The bank upgrades it to version 13 on the twelfth.

Three things can go wrong, and all three are the bank's code:

1. **Restatement of the past.** If version 13's scheduled hook computes accrued-to-date as *balance × rate × days-since-open* (a formula over history) rather than by reading the accrued balance and adding today's increment, then on the first run after conversion it recomputes the whole month under the new logic — including the days that version 12 already posted. The customer's accrued interest moves. **Mitigation:** accrual is incremental and the accrued-to-date figure is the *balance* at the accrual address, not an inference. The contract carries state in the ledger, not in a formula.
2. **Rounding drift.** If version 13 changes the rounding policy (say, daily rounding to 2 dp instead of accumulating at 8 dp and rounding at application), converting mid-period mixes two rounding regimes inside one month. This is legitimate if intended and disclosed, and a defect if not; either way it must be a written decision. §14 computes the size of the effect: 4 cents on a 10,000 balance for one month, which is trivial per account and material across millions.
3. **Address remapping.** If version 13 renames or splits the accrual address (e.g. separating promotional accrual from base accrual), the conversion hook must *move the existing balance* to the right new address. The training material's description of the hook is exactly this. If the bank's conversion hook forgets, the accrued balance is orphaned in an address the new code never reads, and the customer's accrued interest silently disappears from the apply schedule — the worst class of defect, because the ledger stays balanced while the customer is wrong.

**The rule that follows:** in a product-as-code core, *posted facts are immutable and computed facts are not*. Any figure the bank must be able to defend across a version change should be **posted** (accrued into an address) rather than **recomputed** from parameters and history at apply time. The platform will not enforce this; the architecture and the code review must.

### 8.5 The change-control estate the bank inherits

A Vault bank does not just inherit a product library; it inherits a **release train**. Publicly verifiable components of that estate:

- **Annual major platform releases** and API deprecations with a compatibility matrix (Ikigai, 17 November 2023), meaning a contract written in 2023 against API 3 or 4 will need migrating on a dated schedule.
- **A Contracts API migration project in its own right**: the partner guidance describes three patterns (selective rewrite, function wrapper, full rewrite), a conversion checklist covering "meta-data, import, data fetcher, hooks, internal functions and postings", and an explicit warning to "separate code migration work from BAU feature changes" (Ikigai, 17 November 2023).
- **A versioned product estate to re-test on every platform upgrade**: if twelve contract versions are live, a platform upgrade's regression surface is the behaviour of twelve products across their parameter ranges. This is the exact cost that parameter-driven cores avoid by having one vendor-owned engine with the bank's parameters inside it.

Whether this is a fair trade is the argument of §11–§13. The fact is not in dispute: **the bank now runs a software lifecycle for its products.** The vendor's own partner programme assumes it — Thought Machine's delivery-partner page markets certifications in "the disciplines required for a successful Vault delivery", a "Vault Delivery Framework", a "Smart Contract College", a Product Library and the Thought Machine Academy (thoughtmachine.net/delivery, retrieved 24 December 2026). None of those things exist because banks were already good at shipping code; they exist because they were not.

---


## 9. Testing

### 9.1 The vendor's tooling, as verified

Thought Machine markets three related things, and they should not be confused with each other:

1. **A smart contract SDK and documentation.** "Banks can access end-to-end documentation and the smart contract software development kit (SDK). This tooling enables them to simulate the behaviour of smart contracts to ensure all products are well-tested… before launch" (Thought Machine blog, "How does Vault Core compare to closed-box systems…", retrieved 24 December 2026). The deployment page adds "an extensive developer SDK and developer portal", "smart contract builder tools", and "a well controlled sandbox environment" on day one of a Vault instance (thoughtmachine.net/deployment).
2. **A simulator.** Vault's "smart contract simulator executes the product in an identical, isolated version of the smart contract engine", and is used both for testing and for customer-facing projections such as loan repayment schedules (swisscom.ch, retrieved 24 December 2026).
3. **A certification and training estate.** The vendor's own delivery page lists the Product Library, the Thought Machine Academy, a "Smart Contract College", certification exams, and a shared sandbox as partner benefits (thoughtmachine.net/delivery, retrieved 24 December 2026); the *Vault Fundamentals* course itself devotes two modules to "smart contract testing" (Contents, pp. 47–50, of the © 2024 ebook).

**What I could not verify:** a named, publicly installable local test harness, test runner, or fake-Vault package. The `contracts_api` package named by Ikigai (17 November 2023) is the **Python implementation of the Contracts API** — the library contracts import — not a test framework. The gated docs contain at least one tutorial test module (`simple_tutorial_tests.py`, referenced by Ikigai's BDD article) and the standard advice in this ecosystem is ordinary Python test tooling against it, but I will not invent a package name. If a bank is evaluating Vault, the first technical question to ask is what runs tests **offline, on a laptop, in CI** — that answer is behind the login.

### 9.2 What a unit test asserts on

The testability of a Vault contract is a direct consequence of the restrictions in §6, and it is worth being precise about the unit of assertion. A hook is a function of:

- an **event** (a posting instruction, a parameter change with old and new values, a scheduled event with an effective date, an activation/deactivation/conversion),
- a **declared fetch** (specific balance observations/intervals, posting intervals, parameter timeseries, flags),
- the **contract's own parameters**, and
- the **contract's code**.

A **unit test** therefore calls the hook with a constructed event and stubbed fetched data and asserts on the **outputs the hook produces**: the posting instructions it instructs, the parameter changes it requests, the flags it sets, the rejection it raises. It does *not* assert on ledger state, because no ledger is running.

That is what Thought Machine's partner ecosystem describes. Virtusa's testing article is the most detailed public account: unit testing examines "the functions and hooks of each smart contract, including their respective boundary cases while excluding the parameters and metadata", "in isolation from other components", and its limits are "limited coverage, the inability to test against diverse environments, and API calls" (Virtusa, "Enhancing and simplifying smart contract testing through automation", retrieved 24 December 2026). The omission of metadata and parameters from unit tests is a telling detail: those are the things that only exist once the contract is instantiated.

**Where the boundary sits.** The testing estate these documents describe is a pyramid with four named levels, and the distinctions are architectural:

| Level | What runs | What it can prove | What it cannot (per Virtusa) |
|---|---|---|---|
| **Unit** | Hook functions in isolation, against stubbed data | The product's arithmetic and rules, boundary cases, fast | "inability to test against diverse environments, and API calls"; no metadata/parameters; no schedule engine |
| **Simulation** | The contract in an isolated copy of the engine, stepping through an account lifecycle; "validates functionalities over a timeframe"; past **and future** events | Scheduled events, accrual over time, the effect of parameter changes over a timeline | "inadequate API coverage, the incapacity to generate tangible entities, the inability to test RESTful and streaming APIs, and dependency on live environment connections" |
| **End-to-end** | The contract against "all associated services and interfaces", through the real APIs | The whole product in situ, including integration and events | Slow, resource-heavy, "leaves artifact products in the production environment", needs "a high level of configuration" |
| **Manual** | A person and a postman | Suspected corner cases | "the most costly and time-consuming" |

The **simulation level is the distinctive one** in this model, and the phrase that matters is "past and future events". Because the contract's time comes from events rather than the wall clock (§6.3), a simulator can advance an account to a future date and run the scheduled hooks, so a test can assert "after 15 days the accrued balance is X, after 30 days the applied interest is Y" without waiting a month. Partners describe this as **time-cursor testing** (Virtusa), and it is the capability that makes the promotional-rate-expiry scenario of §14 testable in seconds. The vendor sells the same capability for **customer-facing projections** (Swisscom), which is a nice illustration of the property: the same deterministic engine runs the future schedule for a test and for a quote.

**What no test at these levels can prove** — and this is the boundary that matters to a bank — is the semantics of the platform itself: whether the batch is atomic (§5.4), whether a rejected instruction surfaces as a violation with the code the bank expects (§5.5), whether the scheduler's grouping has the failure propagation the bank assumes (§7.2). Those are integration tests against real platform behaviour or questions answered in writing by the vendor. A bank that treats "our contract tests pass" as "our product is safe" has tested its own code and not its dependency.

For the general discipline of making code testable — seams, determinism, the test pyramid, contract tests between services — the repository's [../technology/testable_code_guide.md](../technology/testable_code_guide.md) is the reference; Vault is an unusually pure instance of its thesis, because the platform removed the two things that usually make financial code untestable (the clock and the network) by fiat.

### 9.3 Testing in the bank's own practice

The clearest evidence of what this looks like in a real bank comes from job specifications, not marketing. Shawbrook Bank's "Senior Smart Contract Engineer, Vault Core" role (careers.shawbrook.co.uk, retrieved 24 December 2026) asks the holder to "apply shift-left practices: write unit, simulation, integration and end-to-end tests for smart contracts alongside the code… build automated testing, static code analysis and dependency scanning into the CI/CD pipeline so that defects and vulnerabilities are found as early as possible", and lists "a strong grasp of testing strategies (unit, simulation and integration testing), CI/CD pipelines and engineering best practice, including source control and branching strategies" as essential. Similar specifications appear from delivery partners (GFT Technologies, ARM-sourced contract roles) demanding "unit/integration/e2e testing, Git branching strategies (Git Flow, Trunk, GitHub Flow)".

Afin Bank's CTO describes the payoff, with a concrete test list: "we run parameterised test scenarios against every contract before deployment: leap-year interest accrual edge cases, payment allocation under partial overpayment, ERC calculations across product-switch boundaries, arrears escalation sequences, rate resets at the BoE base-rate change boundary. These tests run in seconds, not hours" (FF News, 20 July 2026). That list is the useful thing in the whole article, because it is a bank naming the *banking* cases it tests — not coverage percentages. Note what is on it: leap-year day count, rate-reset boundaries. Those are the exact mechanics this guide's §14 makes arithmetic.

---

## 10. The Bank's Controls Over a Code-First Product

This section is where the guide must be careful about evidence, because regulators do not publish position papers on individual core vendors. I separate **verified** from **judgement** explicitly, and the reader should treat the second as an architect's argument, not a finding.

### 10.1 What is verified about the control surface

- **The product artefact goes through review and sign-off.** "The contract is the artefact that goes through review, testing, and sign-off. It is the single source of truth" (Afin Bank CTO, FF News, 20 July 2026). Note this is a customer describing its practice, not a vendor requirement.
- **Changes are API-driven and self-serviceable.** "Smart Contract upgrades and parameter changes are completely managed via the API and can be self-serviced without vendor intervention" (Celent profile, 2025, p. 5). This is the load-bearing sentence for control design: *self-serviceable* means the permissioning that used to be in the vendor's change-request process is now the bank's own IAM and release process.
- **Contract deployments are versioned and immutable as artefacts.** "Every contract version is an immutable artefact. Once deployed, it cannot be altered, only superseded" (Afin, 20 July 2026); the version number increments on each upload and is owned by the bank (training material, p. 31).
- **The vendor expects the bank to staff disciplines.** Partner delivery requires certifications in the "disciplines required for a successful Vault delivery"; the vendor runs certification exams and a Smart Contract College (thoughtmachine.net/delivery); there is a documented "Vault Delivery Framework".
- **Platform releases are annual and APIs are deprecated on a schedule** (Ikigai, 17 November 2023), i.e. the bank's product estate is coupled to a vendor release calendar it does not control.

### 10.2 What the controls have to become (judgement)

**Four-eyes moves to the pull request.** In a parameterised core, maker-checker is a workflow around a table edit: one user proposes, another approves, the audit log records both. In Vault, the equivalent control is a code review with two humans on the diff, plus evidence of the test run. That is a *stronger* control on the logic (a reviewer can read the rule and its boundary cases) and a *weaker* control on the data (a reviewer cannot see the million accounts affected). The bank needs both, and the second one — "what does this diff do to my book?" — requires a **simulation against a realistic estate**, which is why the simulator and the test levels in §9 are control artefacts, not just developer conveniences.

**The parameter/code boundary becomes a governance boundary.** The most consequential control decision in a Vault bank is the rule of thumb in §8.3: rates, limits, dates and promotions are **parameters** (API change, parameter hooks, maker-checker on a small value); structure is **code** (release, review, test, version). A bank that lets a promo become a code change has chosen slow; a bank that lets a structural rule become a parameter has chosen ungoverned. Writing that boundary down, and testing that it holds, is a control the CRO and the CIO can actually audit.

**Who may deploy.** Since uploads and parameter changes are API calls, the bank's control is an entitlement model: who may upload a contract version to which environment, who may promote to production, and whether production uploads require a second approver. None of this is in the vendor's product by default (to my knowledge; I did not verify a specific entitlement feature), and the bank should assume it must build: role-based access, environment segregation (sandbox → test → production), an auditable promotion record, and a prohibition on personal credentials holding production contract-upload rights. **This is judgement, offered as the minimum.**

**Audit and reconstruction.** The verified properties — immutable postings, versioned contracts, account-to-version pinning, deterministic execution — combine into an audit capability that is genuinely better than a parameter-driven core: for any posting, the bank can identify the contract version that produced it and reconstruct the calculation from the version's code and the inputs it fetched. But that capability only exists if the bank records **which version ran when** and retains the **source artefacts**, because "the code is the documentation" means the vendor's product library will not explain what Cymbal Bank's version 12 did in November 2026. Source control with retention is now a regulatory record, not a developer habit.

**Model risk.** A daily-accrual contract is a financial model: it takes balances, rates, day counts and conventions and produces a number that goes into the customer's statement and the bank's interest expense. The instinct to route it through model risk management is sound — validation of the formula, independent reimplementation, boundary testing (leap years, rate changes, rounding), and change control — but the **mechanism** differs: the model's specification is the code, and the validation artefact is a test suite plus an independent calculation, not a model document. Banks whose model-risk function requires a Word document will need to accept the contract and its tests as the model definition, or they will create a parallel written specification that drifts. **Judgement.**

**Operational risk and the EOD window.** The vendor's own performance paper documents the risk class: a contract whose *O(n)* complexity "would have stalled the EOD/EOM window" (TaaS blog, retrieved 24 December 2026). That is an operational-resilience exposure created by the bank's own code, running on the bank's own product, inside the vendor's scheduler — the bank cannot outsource it to the vendor because the vendor cannot see the next contract the bank writes. A performance standard for scheduled hooks (live on every account, every night) and a pre-release performance test belong in the bank's change standard. **Judgement supported by vendor evidence.**

**The regulator's view.** I found **no** published regulator statement, supervisory expectation, or enforcement note that addresses Vault smart contracts by name, and I am not going to manufacture one. What can be said without inventing: a supervisor examining a code-first product will ask the questions any change-risk and model-risk examination asks — what changed, who approved it, what was tested, how do you know the boundary cases, how would you reverse it, who is accountable for the code. The specific novelty is that the answers are software engineering artefacts (diffs, test reports, version history, CI logs), so the bank's evidence pack must be assembled from the SDLC rather than from an operations screen. Banks that keep their change management in the ITSM tool and their product logic in a repo with no linking identifier will fail that examination not because the product is wrong but because the evidence is fragmented. **Judgement, clearly labelled.**

**The certification signal.** It is worth reading the vendor's own certification programme as a control document. The Vault Fundamentals exam (per the vendor's own brochure, 45 multiple-choice questions, 60 minutes, pass mark 36/45 — figures from a copy of the "Vault Fundamentals Brochure" hosted on pdfcoffee.com, retrieved 24 December 2026, and flagged as a third-party copy) tests knowledge of architecture, smart contracts and workflows; the Professional level is offered in disciplines including smart contract engineering. When a vendor builds and sells a certification ladder for a bank's product staff, the vendor is telling you what the product requires: trained people, re-trained on a release cadence. That is a staffing model, and it has a cost the business case should carry.

---

## 11. What the Model Buys

Everything in this section is a **vendor claim or a customer claim**, marked as such. The mechanisms behind them are documented in §3–§9; the numbers are the claimants'.

**Launch speed.** The core vendor claim is a timeline claim: "Launch products in weeks, not years" (thoughtmachine.net/vault-core, retrieved 24 December 2026); "Slash product launch timelines from years to weeks via a fully programmable platform" (our-story). Customer-side evidence that a timeline was actually compressed:

- **Mox (Standard Chartered, Hong Kong)** went "from licensing to market deployment in just 18 months" (Thought Machine case study, retrieved 24 December 2026; Mox launched 22 September 2020).
- **Isybank (Intesa Sanpaolo)** went live "just 12 months after initiating the deal" (Thought Machine press release, 2023; deal announced 14 February 2022).
- **Trust Bank (Singapore)** launched on 1 September 2022 and acquired 100,000 customers in ten days (BusinessWire / Thought Machine, 29 November 2022) — a scaling claim rather than a product-build claim, but the launch included a credit card, savings and insurance product set built on the Product Library.
- **Afin Bank** "designed and launched a range of mortgage and savings products in just a matter of months" and moved from a licence with restrictions to a fully operational bank "in less than nine months" (Thought Machine case study, retrieved 24 December 2026).
- **C6 Bank** built a carbon-offset account "from scratch using a subset of Python code" (Thought Machine blog, retrieved 24 December 2026).

None of these is a controlled experiment; all are vendor-selected references. They collectively establish that the model **can** compress a launch when the bank has a small product set, a greenfield estate and an engineering team that already writes software. They say little about a tier-1 bank with 400 products.

**The library.** "Vault Core is shipped with more than 200 base smart contracts in our extensive Product Library" (Vault Core pre-NDA brochure, 2023); "hundreds of pre-built templates which can be adapted or extended" (Afin Bank case study). A bank starting from a library is buying the *tests and the edge cases* as much as the code — which is the strongest argument for the model on a greenfield build, because it inverts the usual objection: instead of writing a core product from nothing, the bank reads a working contract and changes it.

**The live-client statistic.** "With 80% of clients now live on Vault Core" (Thought Machine-commissioned Celent profile, 2025, p. 1). Vendor-commissioned; the denominator is the vendor's own client list.

**Real-time accruals.** The mechanism is verifiable even though the benefit is a claim: because accrual is posted daily to an address (§7.3), the accrued interest is a balance the bank can query and display at any time, rather than a batch-computed figure that appears overnight. The claim that "the real-time ledger shows accrued interest live" is consistent with the ledger model and appears in the sibling interest guide's vendor comparison (§7.4 there); the bank's own customer-facing decision of *whether to show it* is separate.

**The end of batch.** The vendor claims "Vault Core operates in real time, with no batch processing" (pre-NDA brochure, 2023). As §7.2 shows, this should be read as the end of the **closed batch period and batch files**, not the end of scheduled processing: EoD/EoM scheduled processes and a processing window exist (TaaS blog; Ikigai on Vault Core 5 "processing groups"). The honest claim is architectural: the bank is no longer frozen while a nightly run decides the day; it is doing scheduled work in windows that can be paused, observed and restarted. That is a real gain over a 1960s batch cycle. It is not the absence of a batch.

**Vendor independence of the product.** "The bank can develop these products quickly, make changes en masse without dependency on Thought Machine, and do so without any risk of touching critical platform code" (Thought Machine blog, retrieved 24 December 2026); "Products are created via configuration as code in the form of Smart Contracts… upgrades and parameter changes are completely managed via the API and can be self-serviced without vendor intervention" (Celent profile, 2025). The claim is of a different *kind* of dependency, not no dependency — a point §12 and §13 return to.

---

## 12. What It Costs

### 12.1 The skill shift, evidenced by the job market

The model's most visible cost is that the bank must **hire and retain contract engineers**. The evidence is not the vendor's opinion; it is the job advertisements.

- **Shawbrook Bank**, "Senior Smart Contract Engineer, Vault Core" (London): "design, build and maintain Vault smart contracts in Python within the Thought Machine framework"; "translate complex product, pricing and regulatory requirements into well-structured, testable smart contract logic"; essential: "strong experience developing smart contracts within the Thought Machine Vault platform", "proficiency in Python", "good understanding of core banking concepts, including product configuration, accounting events, interest and fee calculations, and ledger movements" (careers.shawbrook.co.uk, retrieved 24 December 2026).
- **GFT Technologies**, "Technical Lead (Smart Contract, Thought Machine)": "10+ years of backend development… 2+ years in Python", "2+ years hands-on experience developing smart contracts", "deep knowledge of Vault smart contract architecture, hooks, posting instructions, and version upgrades" (job listing retrieved 24 December 2026).
- Contract roles sourced by **ARM** for a "major Core Banking transformation programme" ask for "design, develop and maintain Thought Machine Vault Smart Contracts for Lending and Savings products" alongside "good understanding of Vault Core, including concepts such as: Smart Contracts; Contracts API / Vault APIs; Posting instructions; Balances and dimensions; Scheduled events; Hooks; Interest accrual and application; Account lifecycle management" (listing retrieved 24 December 2026).

What those specifications describe is a **hybrid persona**: a Python engineer who understands day counts, arrears, fees and postings. Afin Bank's CTO says the quiet part loudly: "It demands engineers who think in financial products, not just code. Writing a mortgage Smart Contract is not a standard software engineering exercise… The intersection of deep financial domain knowledge and software engineering craft is not a large talent pool" (FF News, 20 July 2026). The cost is not merely salaries; it is the **scarcity premium** and the **concentration risk** of a team small enough to know.

And it is not only the engineers. Afin's account of the organisational change: "Technical product managers cannot throw requirements over a wall and expect a configuration team to interpret them. Risk cannot review a product post-hoc by inspecting parameter tables. Everyone works on the contract, or at least reads it" (FF News, 20 July 2026). A bank that keeps the parameter-era separation of duties — analyst writes the spec, config team configures, risk reviews the config — will find that the spec is now code and the review has to move.

### 12.2 CI for products, and the testing estate as a running cost

The estate §9 described is not a one-off build. The evidence that it is continuous:

- Contracts are tested "as part of the CI/CD pipeline each time there is a change to the repository used in developing the contracts" (Virtusa, retrieved 24 December 2026).
- A bank's job spec makes static code analysis and dependency scanning part of the pipeline (Shawbrook).
- The vendor sells *Testing-as-a-Service* engagements — a "highly focused, three-week process" to build a "Production-Twin" — because most banks cannot maintain a realistic performance environment for their own contracts themselves (thoughtmachine.net/blog/testing-as-a-service). That a vendor has a business line for "your contracts might time out at your volumes" is a statement about the cost.
- Product version migrations are projects: three rewrite patterns, compatibility matrices, annual major releases, deprecations (Ikigai, 17 November 2023).

An honest business case should carry a line that most core-banking business cases do not: **product engineering capacity, forever**. It is not a project cost; it is the price of owning the product logic.

### 12.3 Dependency on the vendor's execution semantics

This guide's own research process is an instance of the problem. The public documentation is behind a login (`docs.thoughtmachine.net` returns an Okta gate to an unauthenticated request). The most precise public description of the hooks, lifecycle and parameters came not from the vendor's documentation but from a **copy of a confidential training ebook mirrored on Scribd**; the most precise account of the v4 hook names came from **exam braindumps**; the most precise account of the Posting API's field names came from a **third-party integration template**; the most precise account of the scheduler's failure behaviour came from a **partner's pre-release blog**. None of those is a substitute for the reference manual, and a bank making an architectural commitment on Vault is committing to *that* vendor's semantics — hook signatures, violation codes, batch atomicity, schedule group failure propagation — most of which a bank cannot inspect before signing an NDA.

This is a cost of the model, not a criticism of the vendor's openness: product-as-code means the contract's meaning is defined by the *platform's* hook contract, and that contract is proprietary and versioned. A parameter-driven core hides similar proprietary semantics inside a rules engine, but the bank interacts with them through a vendor-maintained UI that the vendor supports contractually. In Vault, the bank's engineers interact with them directly, in code, and the exact error behaviour of a rejected posting at 03:00 is the bank's problem.

### 12.4 The lock-in question

The strongest form of the lock-in objection is not "the code is in Python" — it is: **the contract is not portable.** A Vault contract imports the Contracts API, uses Vault's data fetchers, decorators and domain objects (balances, addresses, phases, posting instructions), and is executed by Vault's engine. Moving to another core means rewriting every product, re-deriving every test, and re-establishing every accrual history. Compare with a parameter-driven core: the *rules* are the vendor's, and the bank's exported asset is a pile of parameter tables that mean nothing without the same vendor's engine. Neither is portable. The difference is what the bank *owns* in the meantime — source it can read, diff, test and deploy — versus configuration it can only edit. The case against the thesis makes the stronger version of this argument in §13.1.

### 12.5 The version estate

A parameter-driven bank with 400 products has 400 product records, most of which change rarely and are reviewed in a screen. A Vault bank with 12 live contract versions and 400 parameter sets has 12 codebases to test against every platform release, and a product organisation that must decide, for each of the 12, whether to migrate, run in parallel, or retire. The bank can prune the estate — a version only live on closed accounts can be retired — but it cannot avoid the coupling between its code and the vendor's release train. The vendor's own partner programme names this as a discipline ("ever-greening"), which is another way of saying it is a permanent cost.

---


## 13. The Case Against the Thesis

This section exists because the thesis in §1.4 is a claim about where a bank's risk goes, and there is a serious case that it goes nowhere good. It is printed here at full strength and in the arguer's voice; it is **not** dismissed, and this guide does not declare a correct answer. A reader who finishes §13 convinced should go back to §11 and read the vendor claims with the same suspicion.

### 13.1 "Code-first is the same lock-in with a different lock"

The model is sold as independence — "the bank owns the product at code level without reliance on Thought Machine" (swisscom.ch) — and the independence is real but narrow. Look at what the bank actually owns: Python that imports `contracts_api`, decorated with `@fetch_account_data` and `@requires`, dispatched through hooks whose names changed between v3, v4 and v5, executed by an engine only Vault has, against data fetchers that exist only in Vault, and returned as posting instructions in a Vault-specific shape. The bank cannot take that file to a competitor's core. It cannot even take it to the next major Vault release without a migration project — the vendor's partners sell "ever-greening" services for exactly this reason, with a compatibility matrix and three rewrite patterns for a two-version API jump. So the bank has traded configuration lock-in, where its asset was parameter rows that meant nothing elsewhere, for source-code lock-in, where its asset is a codebase that means nothing elsewhere *and* must be maintained, tested and migrated on the vendor's release cadence.

The sharper form: **the switching cost went up.** In a parameter-driven core the switching cost is the cost of re-implementing products and migrating data. In a code-first core it is that *plus* the cost of an engineering organisation's accumulated tests, plus the accumulated version history it must keep for audit, plus the migration of every contract to a new API version before the old one is withdrawn. The vendor markets "no reliance on us for changes" and simultaneously ships an annual major release with deprecations that force changes. Reliance on the vendor for *permission* to change has been replaced by reliance on the vendor for the *runtime semantics* of every line the bank writes, and the second is harder to leave, not easier.

### 13.2 "Configuration was never the bottleneck"

The vendor's case rests on a straw man: a bank with a closed-box core cannot launch a product because it must ask the vendor for a change (Thought Machine blog, retrieved 24 December 2026). Banks that have actually launched products know what took the time: pricing and product approval, regulatory sign-off, channel and statement integration, financial crime systems, credit decisioning, and the testing of all of it together. The core's parameter screen was rarely the binding constraint.

The evidence is in the timelines the vendor itself publishes. Mox: 18 months from licensing to market, for a new virtual bank. Isybank: 12 months from deal to go-live, for a digital bank serving 4 million mass-market customers of an incumbent. Afin: "a mature suite of products in a matter of months" for a startup bank with mortgages and savings. These are good numbers, and none of them is a product-launch latency caused by a core; they are the timelines of *building a bank*. Meanwhile the tier-1 examples — JPMorgan Chase, Lloyds — are multi-year core-transformation programmes in which the product engine is a small part of a very large change. If configuration had been the bottleneck, the industry would not have taken a decade to notice.

The corollary is uncomfortable for the thesis: if the bottleneck was organisational and regulatory, then converting product analysts into Python engineers does not remove the bottleneck. It moves it into a queue for scarce engineers.

### 13.3 "The name was a marketing choice and it misfired"

"Smart contract" was a good 2015 name for "code that executes an agreement". It was a disastrous name for a bank product engine in a decade that discovered Bitcoin and then DeFi. The consequences are visible in this guide's own research trail. A 2018 trade-press report of the Lloyds investment describes Vault as having "cryptographic ledgers for watertight security" — a reading the name invites and the product does not support. A 2026 industry profile has to insert, unprompted, that the term "does not establish that an ordinary deposit account is running on a public blockchain". Every evaluation, every regulator conversation, every job advertisement has to spend its first paragraph on the disambiguation. Banks attract Solidity developers who are wrong for the role and repel product analysts who are right for it, because the name signals the wrong discipline. A vendor that called the artefact a "product contract", a "rate book", or a "product definition module" would have avoided a decade of explanation. That the name survives is evidence of branding triumph, not of design clarity.

And the confusion is not merely external. A customer's own CTO, describing the platform in 2026, calls it "a purpose-built language" — after years of the vendor saying "a subset of Python". If the people running banks on the platform cannot consistently describe what the artefact is *written in*, the naming has failed at its most basic job.

### 13.4 "Most banks cannot staff it"

The job advertisements are the evidence, and they are brutal. Shawbrook wants "strong experience developing smart contracts within the Thought Machine Vault platform" and "proficiency in Python" and "good understanding of core banking concepts". GFT wants 10+ years of backend development, 2+ in Python, 2+ hand-on Vault — for a *lead*. The contract market sources Vault smart contract developers at hundreds of pounds a day for six-month engagements. Afin's CTO: "The intersection of deep financial domain knowledge and software engineering craft is not a large talent pool."

Now look at who has adopted the model successfully on the public record: a challenger (Atom), a greenfield virtual bank built by a conglomerate (Mox, with PCCW/HKT/Trip.com and Standard Chartered behind it), a digital bank built by Italy's largest bank with a £40m investment and a 12-month dedicated programme (Isybank), a Singapore digital bank with Standard Chartered and FairPrice behind it (Trust), a UK start-up bank that went from a restricted licence to live in nine months (Afin). Every one of them is either greenfield or a fully-funded, tightly-scoped digital spin-out. The tier-1 incumbents on the list are in long programmes whose scope is a *portion* of the bank, not a core replacement. **The model's demonstrated fit is the greenfield and the greenfield-like programme**, where a small team can own a small product set, and where there is no legacy product estate to re-implement. That is a large market; it is not the market of a bank with 400 products, 30 million accounts and a 1960s ledger it cannot switch off.

A model that requires a scarce hybrid persona, a permanent product-engineering function, and a managed version estate is a model that **most banks cannot staff** at the scale at which their product factories actually run. They will buy the platform, build two contracts in a lab, and discover that the third and fourth products need a team they do not have.

### 13.5 "A product-as-code core may be harder to assure than a parameterised one"

Here is the argument that should most worry a CRO. In a parameter-driven core, the *engine* is shared: hundreds of banks run the same accrual code, so a day-count defect is found by someone, fixed once, and regressing everyone. The bank's exposure is in its parameters, which are visible, reviewable in a screen, and comparable across products. In Vault, **each bank writes its own accrual**. Two hundred banks can implement the same product to the same terms and produce two hundred different rounding behaviours, because the rounding policy is a line of code each bank writes. No one finds the defect but the bank's own customers; no shared engine will surface it; the vendor's Product Library reduces the risk only for banks that take the library unchanged, and the whole point of the model is that banks change it.

Worse, the failure modes are *idiosyncratic and silent*. The vendor's own evidence: a revolving line of credit contract with one-year-overdue logic that timed out at *O(n)* and "would have stalled the EOD/EOM window" — a defect that only appears at a bank's real volumes (TaaS blog). The rounding difference quantified in §14 is four cents per account per month, invisible in a test with round numbers, material across a million accounts. The mid-period version conversion in §8.4 can silently orphan an accrued balance while the ledger still balances to the penny, because the ledger's invariant (debits = credits) is about *postings*, not about whether the *right* postings were made. A parameter-driven core has defects of this kind too — but they are the vendor's defects, with the vendor's QA, the vendor's other clients as canaries, and the vendor's liability. In a code-first core they are the bank's.

And the assurance process has to run per product, per version, per platform release. Twelve live versions × the parameter ranges × the boundary cases (leap years, rate resets, cut-offs) is the validation estate §9 described, and it is the bank's assurance department that must sign it off — with no standard model, no shared test pack, and a test harness that the vendor does not publish offline.

### 13.6 "And the end-of-batch promise is already qualified"

The sales line is "no batch processing" (pre-NDA brochure, 2023). The vendor's own testing paper describes EoD and EoM scheduled processes and an "EOD/EOM window" that a bad contract can stall. Vault Core 5 added "processing groups", timezone awareness at group level, and pause/restart for schedules (Ikigai, 22 May 2023), and a Jobs application to triage schedule failures. That is the vocabulary of batch operations. The honest description of the claim is that Vault replaces a monolithic closed batch with *orchestrated scheduled windows* — an improvement, but the same category of thing. A bank that bought the promise of "no batch" and built its operations model on continuous real-time processing will find a nightly window, a dependency on synchronous exceptions from scheduled hooks, and a failure-triage process, exactly as before, wearing different clothes.

### 13.7 What would settle the argument

This guide does not resolve §13. It can, however, name the evidence that would discriminate between the thesis and the case against it, because that is more useful than a verdict:

| If this is true at the bank… | Then the code-first model is… |
|---|---|
| Product change volume is high and structural (new products, new fee mechanics), and the bank has a permanent product-engineering function with CI, review and release discipline | Its costs (§12) are largely sunk in capabilities the bank already has, and its versioning/audit properties (§8, §10) are a net gain |
| Products are commodity and parameter-driven within a stable library, and the bank cannot hire Python-plus-banking engineers | Its costs dominate: a parallel engineering estate for logic the vendor's library already had tested |
| The bank is launching greenfield with a small product set and a modern integration estate | Strongest verified case (§11 evidence is entirely of this kind) |
| The bank is an incumbent with a large legacy estate, outsourced IT and a configuration-based operating model | The staffing argument (§13.4) and the version-estate cost (§12.5) become the binding constraints |
| The bank's regulator demands reconstructible, version-pinned product behaviour per posting | The architecture is a direct answer (§6.6, §8) |
| The bank's assurance budget cannot grow by a product-engineering capability | The model is unaffordable in assurance terms, whatever the licence fee |

A reader deciding should test the *first* column against their own bank, not against the vendor's customer list. That is the only honest way to use §11 and §13 together.

---

## 14. Cymbal Bank Worked Example: A Promotional Rate That Expires Mid-Month

> All entities below are fictional; "Cymbal Bank" is the only bank named. The arithmetic was computed with 28-digit decimal precision and rounded per the stated policy; every figure in the tables was re-derived independently during writing. The contract behaviour is an *implementable design* on the platform vocabulary of §3–§5, not a quotation from vendor documentation — the platform's real hook signatures must be taken from the gated reference (§16).

### 14.1 The product and the two live versions

Cymbal Bank runs an everyday savings product, **Cymbal Saver**, on Vault Core. On 1 November 2026 two contract versions are live at the same time:

| | Contract version 12 | Contract version 13 |
|---|---|---|
| First live | 2024 | 1 November 2026 |
| Parameters | `base_rate` | `base_rate`, `promo_rate`, `promo_end_date` (a dated parameter timeseries) |
| Accrual addresses | `ACCRUED` | `ACCRUED_BASE`, `ACCRUED_PROMO` |
| Schedules | daily accrual; month-end apply | daily accrual; month-end apply |
| Rounding | daily accrual to 8 dp; application to 2 dp, half-up | same (deliberately unchanged) |
| Accounts | legacy accounts (vintage 2024–2025) | new accounts from 1 Nov 2026 |

Why v13 exists: Cymbal Bank's marketing wants a **promotional rate** — 4.10% p.a. for the first 15 days of an account, then 1.75% p.a. base — and wants the promotional accrual **visible separately** from base accrual so that the campaign's cost can be reported without reconstructing history. That is a *structural* change (a new address, new parameters), so it is a new contract version, not a parameter change. Both versions are live on 1 November because the bank will not migrate the legacy book in the middle of a campaign; new accounts go straight to v13, and the legacy book is scheduled for conversion on 12 November.

Three accounts illustrate the whole problem. All balances are 10,000.00 except where stated; November 2026 has 30 days; day count is ACT/365 fixed (each day is 1/365 of the annual rate regardless of month length).

| Account | Product version | Balance (SGD) | Opened | Promo | What happens in November |
|---|---|---|---|---|---|
| **1001** | v12 | 10,000.00 | Mar 2024 | none | Stays on v12 all month |
| **1002** | v13 | 25,000.00 | 1 Nov 2026 | 4.10% for 1–15 Nov | Stays on v13 all month |
| **1003** | v12 → v13 | 10,000.00 | Jun 2024 | becomes eligible 1–15 Nov at conversion | Converted to v13 on 12 Nov 2026, with the campaign applied retroactively from 1 Nov |

### 14.2 The scheduled code: what must be computed on each event

**Daily accrual (`scheduled_event_hook`, event = daily accrual, effective date `d`).** For each account, on each day:

1. Identify the event and its date `d`.
2. Read the principal balance as at `d` (an observation at the effective date, not "live" today) — in this example, the cleared balance at the savings address.
3. Read the rate **as at `d`** from the parameter timeseries: for v13, if `d ≤ promo_end_date` then `promo_rate`, else `base_rate`. For v12, `base_rate`.
4. Compute `balance × rate / 365`, round to 8 dp, and post it: debit Cymbal Bank's internal interest-expense account, credit the account's accrual address (`ACCRUED` on v12; `ACCRUED_PROMO` or `ACCRUED_BASE` on v13).
5. Nothing else. No application, no statements, no recalculation of past days.

**Month-end application (`scheduled_event_hook`, event = apply, last calendar day).** Read the accrual address(es), round the total to 2 dp half-up, post a transfer from the accrual address(es) to the customer's principal address (zeroing them), and record the applied amount. The apply hook **does not compute interest** — it moves a balance that the daily accrual already created. That is the single design decision that makes the version change safe (§8.4).

**The promo expiry is not an event.** Because `promo_rate` and `promo_end_date` are a dated parameter timeseries, the switch from 4.10% to 1.75% on 16 November happens inside step 3 of the daily accrual, with no schedule, no flag flip and no code deploy. A contract that stored the promo as a boolean flag and a scalar rate would need a scheduled "promo expiry" event on 16 November, and a failed or late firing of that event would accrue one wrong day at the promotional rate. **Data with an effective date beats an event; that is the design lesson of the example.**

### 14.3 The arithmetic, day by day

Per-day figures at 8 dp (the stated rounding policy):

| Component | 10,000 account | 25,000 account |
|---|---|---|
| Promo daily (4.10% / 365) | 1.12328767 | 2.80821918 |
| Base daily (1.75% / 365) | 0.47945205 | 1.19863014 |

**Account 1001 (v12, base only, 30 days):** 30 × 0.47945205 = 14.38356150 → **14.38** applied.

**Account 1002 (v13, promo for 15 days then base for 15 days):** 15 × 2.80821918 = 42.12328770; 15 × 1.19863014 = 17.97945210; total 60.10273980 → **60.10** applied.

**Account 1003 (v12 for 11 days, converted to v13 on 12 November, promo retroactive to 1 November):**

| Days | What ran | Movement into accrual |
|---|---|---|
| 1–11 Nov (v12) | v12 daily accrual at base 1.75% | 11 × 0.47945205 = 5.27397255 to `ACCRUED` |
| 12 Nov (conversion) | `conversion_hook` (i) moves the 5.27397255 from `ACCRUED` to `ACCRUED_BASE`; (ii) posts the promo top-up for days 1–11: 11 × (1.12328767 − 0.47945205) = **7.08219182** to `ACCRUED_PROMO` | 7.08219182 |
| 12–15 Nov (v13) | v13 daily accrual at promo 4.10% | 4 × 1.12328767 = 4.49315068 to `ACCRUED_PROMO` |
| 16–30 Nov (v13) | v13 daily accrual at base 1.75% | 15 × 0.47945205 = 7.19178075 to `ACCRUED_BASE` |
| **Month total** | | 5.27397255 + 7.08219182 + 4.49315068 + 7.19178075 = 24.04109580 → **24.04** applied |

Check the promo period independently: 15 days at promo = 15 × 1.12328767 = 16.84931505; the account's total for those days is 5.27397255 + 7.08219182 + 4.49315068 = 16.84931505. ✓ The base period adds 7.19178075. ✓ Total 24.04109580. ✓

**What the wrong designs would have produced for account 1003:**

| Wrong design | Accrual for Nov | Error vs 24.04 |
|---|---|---|
| Apply hook recomputes `balance × latest_rate × 30/365` using the base rate | 14.38356150 → 14.38 | −9.66 |
| Apply hook recomputes `balance × promo_rate × 30/365` for the whole month | 33.69863010 → 33.70 | +9.66 |
| v13 daily accrual rounds each day to 2 dp (policy changed at conversion) | 15 × 1.12 + 15 × 0.48 = 16.80 + 7.20 → **24.00** | −0.04 |
| Conversion hook forgets the promo top-up | 5.27397255 + 4.49315068 + 7.19178075 = 16.9589040 → 16.96 | −7.08 |

The first two errors are the classic restatement bug: they occur whenever the *amount to apply* is computed at apply time from a formula and the *current* rate, instead of being accumulated from posted daily accruals at the rate that applied on each day. The third is the rounding-policy trap of §8.4 — v13 did not change the policy, but if it had, every converted account would mix two regimes inside one month. The fourth is the orphaning bug: the ledger stays perfectly balanced while the customer is short by 7.08.

**Rounding-policy sensitivity, quantified.** If the product rounded **each daily accrual to 2 dp** instead of 8 dp:

- Account 1001: 30 × 0.48 = 14.40 vs 14.38 → **+0.02**.
- Account 1002: 15 × 2.81 + 15 × 1.20 = 42.15 + 18.00 = 60.15 vs 60.10 → **+0.05**.
- Account 1003: 24.00 vs 24.04 → **−0.04**.

At 1,000,000 accounts with an average 10,000 balance, a systematic 4-cent-per-account-per-month difference is roughly **SGD 40,000 a month, ~SGD 480,000 a year** — on one product, from one line of code. This is the concrete meaning of "an analyst's job becomes a developer's": someone must write that line down, someone must review it, and someone must test it, because the difference is real money and it is invisible unless you look for it.

### 14.4 Where versioning bites, and how the ledger stays consistent

**Where versioning bites.** In §14.3, in three specific places, each of which is a *change-control* event rather than a coding event:

1. **The conversion date splits the month.** Account 1003's November is produced by two contracts. The bank must be able to answer, for any posting, which version ran — which is why the account's version history is part of the audit record, not just the current version.
2. **The conversion hook carries financial state.** Moving `ACCRUED` (v12) into `ACCRUED_BASE` and posting the promo top-up to `ACCRUED_PROMO` is a *money movement* performed by a migration hook. It has to balance, it has to be idempotent (a re-run must not pay the top-up twice), and it has to be tested on the real parameter ranges (an account with no accrued balance, an account opened on 11 November, an account with a mid-month rate change).
3. **Retroactive eligibility is a parameter change with an effective date, plus an adjusting posting.** Account 1003 was not "eligible" on 1 November under v12; the bank decided at conversion to make it eligible. That is a backdated *parameter* (promo effective from 1 November) whose financial consequence is a top-up posting. The platform will not infer it; the bank's change process must authorise it, and the contract must post it. This is the sharpest illustration in the guide of the thesis: **a marketing decision became a code-path, a version, a parameter effective date and an adjusting posting, and it needed four-eyes on all four.**

**How the ledger stays consistent.** Four invariants, all satisfied by the design:

1. **Every accrual is posted, with balanced legs.** Each daily accrual debits Cymbal Bank's internal interest-expense account and credits a customer accrual address. The ledger's debits equal its credits by construction, every day, for every account.
2. **The applied amount is a balance, not a formula.** Apply moves what is in the accrual address to principal and zeroes it. If the apply schedule were re-run, it would find the accrual address at zero and post nothing — idempotent by construction. (It also means an apply failure is recoverable by re-running the schedule, which is what the vendor's "pause and restart" and Jobs application are for.)
3. **Conversion reclassifies and tops up; it never restates.** No posting is reversed or edited. Account 1003's days 1–11 remain on the ledger at the base rate as posted by v12; the promo difference is *added* as a new posting. Anyone reconstructing November from the ledger sees both, with the conversion event between them — which is exactly the audit story the bank wants.
4. **The invariant that must be reconciled daily:** `accrual address balance = sum of the daily accruals posted to it since it was last zeroed`. This is a trivial reconciliation (balance vs posted sum) and it is the control that catches the orphaning bug of §14.3 row 4 before a customer does. It should run as a scheduled reconciliation, not as a month-end surprise.

**What the scheduled code must not do**, restated as a checklist for the Cymbal Bank engineering team:

- It must not read "today" from any source but the effective date the event supplies.
- It must not recompute prior days; prior days are postings, not an inference.
- It must not read the current parameter value when an effective-dated value exists.
- It must not round differently in v13 than in v12 without a written, tested, disclosed decision.
- It must not assume the conversion hook will run once; it must be safe if re-run.
- It must not put the apply logic inside the daily accrual "to save a schedule" — the split is what makes the failure modes separable.

### 14.5 The runbook for the 12 November conversion (illustrative)

1. **Pre-cut:** freeze promo-parameter changes for the affected products; snapshot the affected accounts and their v12 accrual balances into the migration batch; reconcile the snapshot to the ledger (`ACCRUED` balances = sum of daily accruals).
2. **Convert:** run the conversion for the batch in a controlled window; the hook moves accrual balances to the new addresses and posts the promo top-up for eligible accounts; capture per-account before/after.
3. **Post-cut reconciliation:** per account, `old ACCRUED = new ACCRUED_BASE + new ACCRUED_PROMO + top-up`; batch totals tie; the interest-expense internal account movement equals the total top-up; zero exceptions escalate.
4. **First daily accrual after conversion:** verify that 12 November accrues at 4.10% for converted promo accounts and at 1.75% for non-promo accounts, and that no account accrues twice for 12 November (idempotency check on the event date).
5. **Month-end:** apply runs; applied total per account equals the accrual address balances; the day-count check (15 promo + 15 base days) ties to the formula; rounding policy check (8 dp daily, 2 dp applied) is run as a query over the month's postings.

This runbook is what "the product is code" means in practice: the bank is not approving a parameter table; it is approving a migration with financial effects and running an accounting control over it.

---


## 15. Claims Audit

Every material claim in this guide, with its verdict, its source, and the date of the source or retrieval. "Retrieved" dates are 24 December 2026 unless stated. Vendor marketing claims are marked as such even when accurately reported.

### 15.1 Verified

| # | Claim | Source and date |
|---|---|---|
| 1 | Thought Machine was founded in London in 2014; founder and CEO is Paul Taylor, a former Google engineer | Thought Machine, "Our Story" (thoughtmachine.net/our-story, retrieved 24 Dec 2026); repeated in Finextra, "JPMorgan Chase to replace US retail core with Thought Machine's Vault", 2021, and Reuters, 14 Feb 2022 |
| 2 | The current UK legal entity, Thought Machine Group Limited (11114277), was incorporated 15 Dec 2017 (as TW SHELFCO 4988 LIMITED until 11 Jan 2018) | Companies House, company 11114277, retrieved 24 Dec 2026 |
| 3 | Offered products are Vault Core (ledger + Universal Product Engine) and Vault Payments; Vault Payments launched 2022 | Thought Machine, Vault Core pre-NDA brochure (2023) p. 3; Thought Machine, "Our Story" timeline |
| 4 | Vault contracts are written in Python / a subset of Python and interact via the Contracts API | *Vault Fundamentals: Smart Contracts* (Thought Machine, © 2024), pp. 7, 14; Thought Machine blog "How does Vault Core compare to closed-box systems…" (retrieved 24 Dec 2026); Celent profile "tm-celent-2025" p. 5 ("strictly controlled and limited Python Code") |
| 5 | A version of the Contracts Language API v4 existed and was integrated into Vault Core 4.5 from late 2022 | Ikigai Digital, "Supercharge your Thought Machine Vault Core Smart Contract API v4 upgrades", 17 Nov 2023; Thought Machine Configuration Services page refers to "version 4.0 of the smart contract language API" (undated, retrieved 24 Dec 2026) |
| 6 | Vault Core 5 was launched in 2024 and Vault Core 5.0 introduced processing groups for EoD orchestration, group-level timezone awareness, and pause/restart for schedules | Celent profile (2025) p. 1; Ikigai Digital, "Seamless TM Vault Core and Smart Contract Upgrades", 22 May 2023 (pre-release summary) |
| 7 | The v5-era hook set is activation, pre-posting, post-posting, scheduled-event, pre/post-parameter-change, conversion and deactivation hooks, plus execution_schedules; metadata declares API version, contract version, display name, summary and T-side | *Vault Fundamentals* (© 2024), pp. 19–21, 30–33 |
| 8 | Hooks declare data in advance via `@fetch_account_data` with data fetchers; `@requires` covers parameters; over-fetching costs performance; pre-posting hook is blocking and on the hot path with limited data and no strict-SLA guarantee for other hooks | *Vault Fundamentals* (© 2024), pp. 22–28 |
| 9 | A Posting Instruction Batch contains many posting instructions; each posting instruction has at least two postings; postings are immutable and append-only; corrections require backdated postings | *Vault Fundamentals* (© 2024), pp. 8–11 |
| 10 | Balances have four dimensions (asset, denomination, address, phase) and three phases (Incoming, Outgoing, Committed), and a net whose sign depends on T-side; addresses are used for interest, savings sub-pots, fees | *Vault Fundamentals* (© 2024), pp. 11–12 |
| 11 | Customers: Lloyds Banking Group (invested £11m for 10% in an £18m Series A; partnership announced 7 Nov 2018); Atom bank (deal Nov 2018); Standard Chartered/Mox (working since Oct 2019; Mox launched 22 Sep 2020); JPMorgan Chase (selected Sept 2021); SEB (UNQUO); Intesa Sanpaolo (14 Feb 2022, £40m, Isybank); Trust Bank (live 1 Sep 2022; 100k customers in 10 days); Afin Bank (project year 2024) | Lloyds press release 7 Nov 2018; finextra.com 2018; Standard Chartered press release 22 Sep 2020; American Banker 21 Sep 2021; Intesa Sanpaolo press release 14 Feb 2022; BusinessWire / Thought Machine 29 Nov 2022; thoughtmachine.net/case-studies/afin-bank |
| 12 | Funding: Series C $200m (Nov 2021, >$1bn valuation); Series D $160m led by Temasek at $2.7bn valuation (18 May 2022), with Intesa Sanpaolo and Morgan Stanley | Finextra Nov 2021; Thought Machine press release 18 May 2022; BusinessWire 18 May 2022 |
| 13 | Thought Machine joined BIAN in August 2020; this repository's BIAN guide records Vault as explicitly less BIAN-aligned | coreless_banking_guide.md §2 (BIAN membership); bian_banking_architecture_guide.md §15.2 |
| 14 | Smart contract simulator exists and executes the product in an isolated copy of the engine; used for testing and customer projections | swisscom.ch, "Vault Core — hyper-configurable core banking system" (retrieved 24 Dec 2026) |
| 15 | Testing approaches documented publicly are unit (hooks, boundary cases, excluding parameters/metadata), simulation (over a timeframe, past and future events), end-to-end and manual; tests run in CI/CD on every change | Virtusa, "Enhancing and simplifying smart contract testing through automation" (retrieved 24 Dec 2026); swisscom.ch |
| 16 | Vault's Testing-as-a-Service paper describes EoD/EoM scheduled processes and an "EOD/EOM window", and a contract timing out at *O(n)* that "would have stalled the EOD/EOM window" | thoughtmachine.net/blog/testing-as-a-service (retrieved 24 Dec 2026) |
| 17 | Product Library ships "more than 200 base smart contracts" (vendor claim, 2023); "hundreds of pre-built templates" (vendor case study) | Vault Core pre-NDA brochure (2023); thoughtmachine.net/case-studies/afin-bank |
| 18 | Banks are hiring Vault smart contract engineers with Python plus banking-domain requirements, unit/simulation/e2e testing and CI/CD | Shawbrook Bank careers page (retrieved 24 Dec 2026); GFT Technologies and ARM-sourced listings (retrieved 24 Dec 2026) |
| 19 | Afin Bank: live on Vault; contract versions immutable once deployed; accounts pinned to the version they were originated under; contracts tested with parameterised scenarios including leap-year accrual and rate-reset boundaries | FF News, "We built this bank on Smart Contracts", 20 July 2026 (Afin Bank CTO Monica Velasquez); thoughtmachine.net/case-studies/afin-bank |
| 20 | The Vault documentation hub is login-gated (Okta) and not retrievable without an account | Direct retrieval attempt on docs.thoughtmachine.net, 24 Dec 2026 (login/paywall response); Ikigai Digital article notes the tutorial link "requires Okta access" |

### 15.2 Flagged — reported, but the source or the claim needs qualification

| # | Claim | Why flagged |
|---|---|---|
| F1 | v4-era hook names (`pre_posting_code`, `post_posting_code`, `scheduled_code`, `upgrade_code`, `post_activate_code`, `close_code`, `derived_parameters`, `pre/post_parameter_change_code`) | Sourced only from third-party exam-preparation material (docsity.com, Quizlet), not vendor documentation. Plausible and widely used in the field; treat as unverified until read in the Contracts API reference |
| F2 | "Vault supports supervisor contracts" that orchestrate child contracts | Customer claim only (Afin CTO, FF News, 20 Jul 2026); not found in vendor material |
| F3 | EOD schedule groups enforce ordering such that a failed accrue schedule blocks the apply schedule | Asserted in this repository's interest_engines_core_banking_guide.md §7.4; consistent with grouped, pausable schedules but not re-verified in any public source in this pass |
| F4 | Trust Bank's core is Vault Core | Four sources place it on Vault Core (TM/BusinessWire 29 Nov 2022 with Trust CIO quote; Finextra; IBS Intelligence; TM case study), but this repository's trust_bank_guide.md says Mambu. Conflict unresolved; flagged rather than smoothed |
| F5 | "80% of clients now live on Vault Core" | Vendor-commissioned Celent profile (2025); denominator is the vendor's client list |
| F6 | Thought Machine "named a Leader" in the 2025 Gartner Magic Quadrant for Retail Core Banking | Vendor's own timeline (retrieved 24 Dec 2026); the Gartner report was not retrieved |
| F7 | "American Banker / Finextra" sometimes describe the company as "set up in 2016" | Discrepancy in trade press; the company says founded 2014 and Vault was unveiled in 2016 (Computerworld UK, 25 Jan 2019). Both refer to different events |
| F8 | Vault Fundamentals certification: 45 questions, 60 minutes, pass mark 36/45; Professional certification disciplines | Sourced from a third-party-hosted copy of a "Vault Fundamentals Brochure" (pdfcoffee.com, retrieved 24 Dec 2026); the vendor's delivery page confirms a certification programme but not the exam parameters |
| F9 | The Vault Core pre-NDA brochure is dated 2023 | The PDF filename contains "2023"; the document itself carries no visible publication date on its first pages |
| F10 | "Smart contracts are configuration" (vendor framing) | The vendor and its customers use "configuration layer" for the contract; the guide treats this as *code in a configuration layer*, not as parameter configuration. Terminology friction, not an error by the source |
| F11 | Batch is the "unit of commit" | The batch is the API's unit of work; whether a partially rejected batch rolls back is not stated in any public source (see §16) |
| F12 | Vault's product library "covered" standard products | Vendor claim (2023 brochure); not audited against a product catalog in this pass |

### 15.3 Rejected

| # | Claim | Why rejected |
|---|---|---|
| R1 | Vault has "cryptographic ledgers for watertight security" | Finextra, 2018, reporting the Lloyds deal. No current vendor documentation supports it; the ledger is described as an append-only centralised ledger. Treated as period journalism |
| R2 | Vault contracts are written in "a purpose-built language" | Afin Bank CTO, FF News, 20 Jul 2026. Contradicted by the vendor ("subset of Python") and by the existence of a Python Contracts API package (Ikigai, 17 Nov 2023). Rejected as a description of the language; read charitably as "a restricted Python" |
| R3 | "No batch processing" as a literal description of Vault Core | Vendor claim (2023 brochure). Contradicted in substance by the vendor's own TaaS paper (EoD/EoM scheduled processes, "EOD/EOM window") and by Vault Core 5.0 processing groups and Jobs observability (Ikigai, 2023). Rejected as literal; accepted as "no monolithic closed batch period" |
| R4 | "Bucket" as a platform term for a balance compartment | Not used by any vendor source retrieved; the platform says address (and phase). Rejected as vendor vocabulary; retained only as a colloquialism |
| R5 | Thought Machine smart contracts are a form of blockchain/on-chain contract | No source supports it; the vendor's own framing and every technical source place contracts inside Vault Core, a centralised bank ledger. Rejected |

---

## 16. What Could Not Be Verified

The list below is deliberately specific, because "could not be verified" is only useful if the reader can see *what* was unavailable and *why*. In most cases the reason is the same: **docs.thoughtmachine.net is behind an Okta login**, so the Contracts API reference — the document that would settle the precise questions — could not be read.

1. **Hook signatures and the Contracts API surface.** The existence of the hooks is verified (§15, item 7); their arguments, return types, decorators' exact semantics, and the exception or mechanism a contract uses to reject a posting are not. Every public source I reached either paraphrases the training material, demos a code snippet without the platform, or is itself a copy of training material. A bank evaluating Vault must get the reference before writing code.
2. **The Python version and the import allow-list.** Sources say "Python" and "a subset of Python"; none states which version of Python, which standard-library modules are available, or which built-ins are removed. The v4-level claim that the Contracts API ships as an importable Python package (Ikigai, 17 Nov 2023) helps with the development experience but not with the runtime's restrictions.
3. **The numeric type for amounts and the rounding helpers.** No public source states the amount representation, the rounding function, or the precision. All arithmetic in §14 is stated in the guide's own explicit policy and is therefore reproducible from this document, but the *platform's* policy could not be confirmed.
4. **Batch-level atomicity and partial-failure semantics.** Whether one rejected posting instruction in a batch causes the other instructions to fail, and what the caller receives, is not described in any public source. §5.4 states the architectural implication without asserting the semantics.
5. **Scheduler details: expression grammar, event tags/groups, failure propagation, "schedule group" as an API object.** The training material confirms that events have tags and groups and that schedules are set at activation; Vault Core 5.0 is reported to add "processing groups" with group-level timezones and pause/restart (Ikigai, 2023); the exact API objects, the grammar, and whether a failed schedule blocks dependent schedules are not public.
6. **The date and authorised provenance of the training ebook.** *Vault Fundamentals: Smart Contracts* carries a "© 2024 Thought Machine" copyright line and is marked "Confidential"; the only copy I could retrieve is an unauthorised public mirror on Scribd. Its content is used here as a primary vendor source with that provenance flagged; a bank should obtain the authorised copy through its Vault portal.
7. **The publication date of the Configuration Services Project page** that references "version 4.0 of the smart contract language API". The page is undated; the "recent release" language cannot be anchored to a date.
8. **Supervisor contracts**, the vendor's **entitlement/RBAC model** for contract uploads, and whether there is a supported **offline test harness** package. None could be confirmed at source; the job advertisements and partner articles imply the testing practices but do not name a tool.
9. **Any regulator statement about Vault smart contracts.** I searched for supervisory material on the model and found none naming the product; §10's regulator paragraph is labelled judgement for that reason.
10. **The Gartner Magic Quadrant 2025 report** and the vendor's client-live percentage as an independently audited figure. Both were available only as vendor statements.

---

## 17. Glossary, Cross-References, and The Close

### 17.1 Glossary

| Term | Meaning in this guide |
|---|---|
| **Vault Core** | Thought Machine's cloud-native core banking platform: real-time ledger plus Universal Product Engine |
| **Smart contract (Vault contract)** | A financial-product program in restricted Python, versioned in Vault Core, executed on platform hooks. *Not* a blockchain contract |
| **Universal Product Engine** | The platform layer that hosts and executes contracts; "universal" because it is product-agnostic |
| **Account** | The container for a customer's position; always associated with a contract; carries metadata, parameters, flags, payment devices |
| **Balance** | The ledger's running total of postings for an account, defined by asset, denomination, address and phase |
| **Address** | A named compartment inside an account's balances (interest accrual, savings sub-pots, fees owed); colloquially a "bucket" |
| **Phase** | Incoming / Outgoing / Committed — the three states of each address |
| **T-side** | Whether the account is an asset or liability on the bank's balance sheet; declared in contract metadata |
| **Posting** | One credit or debit against one balance; immutable and append-only |
| **Posting instruction** | A balanced set of at least two postings; the unit the contract's hooks see |
| **Posting instruction batch** | The API object containing many posting instructions; the unit of work of the Posting API |
| **Internal account** | A bank-side ledger account (e.g. interest expense) referenced by `internal_account_id` |
| **Hook** | A function a contract defines that the platform calls on an event (activation, pre/post posting, scheduled event, parameter change, conversion, deactivation) |
| **Hot path** | The synchronous payment path where the pre-posting hook runs under latency SLAs and with limited data |
| **Parameter** | A value the contract reads, declared at template/instance level (and global; account and root from v5), optionally as a dated timeseries |
| **Flag** | A boolean on the account a hook may read/write |
| **Data fetcher** | A declaration of the balances, postings or parameters a hook may request; observations (point in time) or intervals (timeseries) |
| **Scheduled event** | A declared event the platform fires at a frequency/timing set by the contract, invoking the scheduled-event hook with an effective date |
| **Conversion hook** | The hook that runs when an account moves to a new contract version |
| **Violation** | A breach of contract or platform rules by a posting, surfaced to the caller (e.g. `account_violations` in integration mappings) |
| **Contracts API** | The library through which a contract interacts with the platform; versioned (v3 → v4 → v5) with a compatibility matrix |
| **Contract version / product version** | The bank-owned version number incremented on each contract upload; accounts are pinned to a version and moved by conversion |
| **Simulator** | An isolated copy of the contract engine used for testing, time-cursor scenarios and customer projections |
| **Cymbal Bank** | The fictional bank used for the worked example; the only fictional bank named in this guide |

### 17.2 Cross-references

**Sibling guides (banking/):**

- [coreless_banking_guide.md](coreless_banking_guide.md) — the coreless/composable debate, the vendor landscape table, and Thought Machine's BIAN membership history
- [core_banking_systems_guide.md](core_banking_systems_guide.md) — architecture patterns and core modernisation
- [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) — posting engines generally, including Vault postings and the "Understanding Vault Financial Principles and Postings" material
- [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) — §7.4 on Vault's contract-driven interest and the vendor comparison row
- [oracle_banking_microservices_architecture_guide.md](oracle_banking_microservices_architecture_guide.md) — the "product factory" contrast
- [bian_banking_architecture_guide.md](bian_banking_architecture_guide.md) — §15.2 vendor alignment snapshot
- [core_banking_data_migration_guide.md](core_banking_data_migration_guide.md) — migrating balances and history; the conversion problem in §8.4 is a migration problem in miniature
- [trust_bank_guide.md](trust_bank_guide.md), [us_bank_core_systems_guide.md](us_bank_core_systems_guide.md), [standard_chartered_guide.md](standard_chartered_guide.md), [gxs_bank_guide.md](gxs_bank_guide.md) — bank context and the Trust Bank vendor conflict flagged in §15.2

**Technology guides:**

- [../technology/smart_contracts_guide.md](../technology/smart_contracts_guide.md) — blockchain smart contracts (the other meaning)
- [../technology/solidity_guide.md](../technology/solidity_guide.md) — Solidity and EVM execution
- [../technology/testable_code_guide.md](../technology/testable_code_guide.md) — testability and the test pyramid

**Primary and external sources consulted:**

- Thought Machine, *Vault Fundamentals: Smart Contracts* (training ebook, © 2024, marked Confidential; unauthorised public mirror retrieved 24 December 2026)
- Thought Machine, "Our Story" (thoughtmachine.net/our-story); "Vault Core" (thoughtmachine.net/vault-core); "Deployment" (thoughtmachine.net/deployment); delivery partner page (thoughtmachine.net/delivery)
- Thought Machine, Vault Core pre-NDA brochure (2023); Thought Machine/Celent profile "tm-celent-2025" (2025)
- Thought Machine blog: "How does Vault Core compare to closed-box systems…"; "Testing-as-a-Service"; "Thought Machine redefining banking with Standard Chartered"
- Thought Machine case studies: Afin Bank, Mox Bank, Trust Bank (retrieved 24 December 2026)
- Thought Machine press releases: Lloyds strategic partnership (7 November 2018); Vault Payments launch (2022); Series D (18 May 2022); Trust Bank (29 November 2022); Intesa Isybank go-live (2023)
- Companies House, Thought Machine Group Limited, company 11114277 (retrieved 24 December 2026)
- Lloyds Banking Group press release, 7 November 2018; Standard Chartered press release, 22 September 2020; Intesa Sanpaolo press release, 14 February 2022
- American Banker, 21 September 2021; Finextra (2018, 2021, 2022); Reuters, 14 February 2022; fstech.co.uk, 7 November 2018; IBS Intelligence, 24 September 2021
- BusinessWire, Trust Bank, 29 November 2022; BusinessWire, Series D, 18 May 2022
- Ikigai Digital: "Supercharge your Thought Machine Vault Core Smart Contract API v4 upgrades" (17 November 2023); "Seamless TM Vault Core and Smart Contract Upgrades" (22 May 2023); "Enhance Collaboration and Clarity in Smart Contract Testing with BDD and Gherkin"
- Virtusa, "Enhancing and simplifying smart contract testing through automation" (retrieved 24 December 2026)
- swisscom.ch, "Vault Core — hyper-configurable core banking system" (retrieved 24 December 2026)
- Vacuumlabs, "Thought Machine Vault Core: Guide & Partners" (retrieved 24 December 2026)
- FF News, "We built this bank on Smart Contracts", Afin Bank CTO Monica Velasquez, 20 July 2026
- Shawbrook Bank careers, "Senior Smart Contract Engineer, Vault Core" (retrieved 24 December 2026); GFT Technologies and ARM-sourced job listings (retrieved 24 December 2026)
- MuleSoft Anypoint Exchange, "FINS Thought Machine Accounts System API — Data mappings" (retrieved 24 December 2026)
- A. F. G. M. Pinto, *Blockchain Interoperability with Banking Legacy Systems*, MSc thesis, Universidade de Lisboa, October 2024
- The Financial Current, "Thought Machine: programmable bank records and payments move into production" (retrieved 24 December 2026)
- Repository sibling guides as cited in-text

### 17.3 The Close

The interesting thing about Vault Core is not that a bank can write its products in Python. It is that the platform took the two things that make financial code dangerous — the outside world and the clock — and removed them, then handed the bank a contract that is, as a result, small enough to read and repeatable enough to audit. That trade is the architecture. What the bank gets back for it is a product it can diff, test, version and prove; what it pays is that it now has to run a software lifecycle for its products forever, with a talent pool that is thin, a documentation hub it cannot read without a login, and a vendor release train it does not drive.

The thesis of this guide was that the product stops being configuration and becomes a program, and that this inverts the risk rather than removing it. The strongest case against that thesis — that the lock is the same lock, the bottleneck was never in the core, the name was a marketing accident, the staff cannot be hired, and the assurance burden is heavier — is printed in §13 and remains standing. Which way it settles is a question about a particular bank's product change volume, engineering depth and assurance budget, not about the platform. What is not in doubt is that a bank which chooses product-as-code has chosen to be a bank that ships software; the contract is the product, the deploy is the change, and the posting batch is where the promise becomes money.

---

*This guide was written from primary vendor material, partner and customer sources, company filings and trade press retrieved on 24 December 2026. Where the vendor's documentation was behind a login or a claim could not be confirmed at source, that is stated in the text and recorded in §15 and §16 rather than filled from memory. All Cymbal Bank entities and figures in §14 are fictional; the arithmetic was independently re-derived at 28-digit decimal precision.*

**— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore**
