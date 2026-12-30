# Blockchain Micropayments and the Providers That Serve Them — the Fee Floor, the Rails, and the Verdict

**The Fee Floor as One of Five Problems — What a Micropayment Is and Why the Fixed Component Bites — the Blockchain Claim Restated — Bitcoin Lightning (Channels, Capacity, the Open/Close Boundary) — Ethereum L2s and the Blob — Alternative L1s (Solana, Nano, XRP Ledger, Hedera) — Stablecoins as the Rail That Actually Won (Circle Gateway Nanopayments and the Batched-Netting Ledger) — the Provider Landscape — x402 and the HTTP 402 Revival — Interledger, Open Payments and Web Monetization — Machine Payments and the Agentic Turn (Tempo, MPP, the Runtime-Authorisation Join) — the Economics of an Actual Deployment — Regulation and Compliance — the Case Against and the Case For — a Cymbal Bank Worked Example — the Provider Selection Checklist — the Claims Audit**

> **Author:** Jack Liu Shurui, Solution Architect — Cymbal Bank, Singapore
> **Context:** Banking Domain / Payments Infrastructure — blockchain micropayments and the providers that serve them: the fee floor and the break-even arithmetic, the promise of near-zero marginal settlement cost inside a channel or a rollup and the boundary cost that comes back at its edge, the rail-by-rail state of Lightning, Ethereum L2s, Solana, Nano, the XRP Ledger and Hedera, the stablecoin rail that displaced volatile-asset micropayments, the provider categories (OpenNode, BTCPay Server, Lightning Labs, x402, Interledger/Open Payments, Tempo, Circle), the 2025–26 revival as **agent** payments rather than content tipping, the economics of an actual deployment, the regulatory frame, a full-strength case against the thesis, a Cymbal Bank worked example, an eleven-question provider selection checklist, and the claims audit.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Primary Sources:** all retrieved **2026-12-30** by this pass, listed in §17 with their dates and their status: **x402.org** (the standard's homepage and FAQ), **docs.cdp.coinbase.com/x402** (Coinbase Developer Platform x402 documentation), **circle.com/nanopayments** and **developers.circle.com/gateway/nanopayments** (Circle's nanopayment product and its developer documentation — the batching design is described there), **tempo.xyz** and **tempo.xyz/docs** (the vendor page, its partner logo strip, and the MPP documentation); **eips.ethereum.org/EIPS/eip-4844** (the EIP text itself, for the blob parameters); **en.wikipedia.org/wiki/Lightning_Network** (the article's own "as of March 2026" figures, oldid 1389479113), **en.wikipedia.org/wiki/Nano_(cryptocurrency)**, **en.wikipedia.org/wiki/XRP_Ledger**, **en.wikipedia.org/wiki/Solana_(blockchain_platform)**; **docs.hedera.com/hedera/networks/mainnet/fees** (Hedera's published fee tables, USD and HBAR); **docs.nano.org**; **lightning.engineering**; **opennode.com**; **btcpayserver.org**; **interledger.org**; **openpayments.dev**; **webmonetization.org**. **NOT usable this pass and recorded as such in §17:** the **BIS Quarterly Review, March 2025** (retrieved, read, and found to contain no tokenisation or micropayment claim — dropped as a source rather than cited for something it does not say); **ap2.dev** (scrape failed); **xrpl.org/docs/concepts/payment-channels** (404, three attempts on two paths); **solana.com/docs/core/fees** (scrape failed); **docs.stripe.com/payments/machine-payments** (404); a guessed MAS stablecoin-framework page (404). **The legacy sibling note is treated throughout as an unverified secondary source** — see §1.1 and §17.
> **Last Updated:** 2026-12-30
> **Companion guides (sibling, same folder — the payments cluster):** [micropayment_options_research.md](micropayment_options_research.md) (the legacy research note — the broad landscape: cards, wallets, aggregated billing, the subscription umbrella, the regional map; this guide cross-references it and does not rewrite its sections, and states in §1.1 what it lacks), [payment_rails_guide.md](payment_rails_guide.md) (domestic rails — FAST/PayNow, SEPA Instant, UPI, Pix — the owner of rail mechanics), [real_time_payments_at_scale_guide.md](real_time_payments_at_scale_guide.md) (RTP engineering), [tokenized_assets_guide.md](tokenized_assets_guide.md) (stablecoins, tokenised deposits, institutional platforms — the owner of money tokenisation, not re-taught here), [penny_test_guide.md](penny_test_guide.md) (the penny-test idea), [safr_guide.md](safr_guide.md) (MAS runtime governance for agentic finance), [singapore_fintech_payments_guide.md](singapore_fintech_payments_guide.md), [open_source_payment_systems_guide.md](open_source_payment_systems_guide.md), [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md) (MAS regulation detail), [adyen_guide.md](adyen_guide.md) (the one other guide in this folder that names x402 — line 362, as a company claim)
> **Companion guides (technology/, prefix `../technology/`):** [blockchain_technology_guide.md](../technology/blockchain_technology_guide.md) (blockchain fundamentals — consensus, keys, wallets, smart contracts; this guide does not re-teach them), [agentic_web3_guide.md](../technology/agentic_web3_guide.md), [ai_llm/autonomous_agents_guide.md](../technology/ai_llm/autonomous_agents_guide.md), [vendor_management_guide.md](../management/vendor_management_guide.md) (vendor and outsourcing management)

---

**How to use this guide:** §1 states the gap, the boundary and the thesis, and answers "what is a blockchain micropayment?" in one paragraph. §2 is the arithmetic that the rest of the guide depends on — if you read one section, read §2. §3 restates the blockchain claim and prices each thing it hides. §4–§6 are the rails, one section each for Lightning, the Ethereum L2/blob layer, and the alternative L1s, with a table that marks every cell it could not verify. §7 is the rail that actually won and the design move inside it. §8 is the provider landscape by category. §9–§11 are the 2025–26 revival: x402, the older Interledger answer, and the agentic turn. §12–§13 are the deployment economics and the regulatory frame. §14 prints the case against the thesis and the case for it at full strength and declares no winner. §15 is a Cymbal Bank worked example with five designs and the full arithmetic. §16 is an eleven-question provider checklist. §17 is the claims audit, what could not be verified, the glossary, the cross-references and the close.

**Integrity convention:** ✅ = verified in this pass against a primary source retrieved on 2026-12-30, or against the EIP text or the Wikipedia article cited, which is itself dated in the text. ⚠ = flagged: uncertain, vendor-claimed, undated at source, member-restricted, or not establishable at source this pass. **Every fee, capacity, node count, protocol parameter and quotation in this guide is either sourced with a date below, or marked ⚠ as unverified, or labelled "assumed for illustration".** No fee is invented. No capacity is invented. No partner relationship is asserted from a logo. Where a figure comes from a vendor's own page, the guide says so in the sentence. Where the only source is a Wikipedia article, the guide says that too, and repeats the article's own "as of" wording rather than converting it into a present-tense fact.

---

## Table of Contents

1. [Overview — the Coverage Gap, the Boundary and the Thesis](#1-overview--the-coverage-gap-the-boundary-and-the-thesis) — [1.1 The Coverage Gap, With the Counts](#11-the-coverage-gap-with-the-counts) · [1.2 What Is a Blockchain Micropayment?](#12-what-is-a-blockchain-micropayment) · [1.3 The Thesis](#13-the-thesis) · [1.4 The Boundary](#14-the-boundary--what-this-guide-does-not-own)
2. [What a Micropayment Is, and Why the Fee Floor Is the Whole Problem](#2-what-a-micropayment-is-and-why-the-fee-floor-is-the-whole-problem) — [2.1 Definition and Range](#21-the-definition-and-the-amount-range) · [2.2 The Anatomy of a Card Fee](#22-the-anatomy-of-a-card-fee-and-where-the-fixed-component-bites) · [2.3 The Break-Even Arithmetic](#23-the-break-even-arithmetic) · [2.4 Why It Is Supply-Side](#24-why-it-is-a-supply-side-problem)
3. [The Blockchain Claim, Restated](#3-the-blockchain-claim-restated) — [3.1 The Promise](#31-the-promise-in-one-sentence) · [3.2 What Actually Costs What](#32-what-actually-costs-what) · [3.3 The One-Line Formulation](#33-the-one-line-formulation)
4. [Bitcoin Lightning Network](#4-bitcoin-lightning-network) — [4.1 Channels and Routing](#41-channels-routing-and-what-the-article-actually-says) · [4.2 Capacity and Node Counts, With Dates](#42-capacity-and-node-counts-with-dates--and-the-divergence) · [4.3 The Open and Close](#43-the-open-and-close-why-the-boundary-is-expensive) · [4.4 Liquidity and the Honest State](#44-liquidity-rebalancing-and-the-honest-state-of-the-network) · [4.5 What Lightning Labs Sells](#45-what-lightning-labs-sells)
5. [Ethereum L2s and the Blob](#5-ethereum-l2s-and-the-blob) — [5.1 Rollups](#51-rollups-as-a-cheap-settlement-layer) · [5.2 EIP-4844 Parameters](#52-eip-4844-the-parameters-from-the-eip-text) · [5.3 Account Abstraction](#53-account-abstraction-and-pay-per-action) · [5.4 USDC on an L2](#54-usdc-on-an-l2-as-the-de-facto-micropayment-asset)
6. [Alternative L1s Built for Cheap Settlement](#6-alternative-l1s-built-for-cheap-settlement) — [6.1 Solana](#61-solana) · [6.2 Nano](#62-nano--feeless-and-the-attack-history) · [6.3 XRP Ledger](#63-xrp-ledger) · [6.4 Hedera](#64-hedera--usd-denominated-base-fees) · [6.5 The Cross-Rail Table](#65-the-cross-rail-table-with-every-unverified-cell-marked)
7. [The Rail That Actually Won: Stablecoins](#7-the-rail-that-actually-won-stablecoins) — [7.1 The Unit of Account](#71-why-the-unit-of-account-decided-it) · [7.2 Circle Gateway and Nanopayments](#72-circle-gateway-and-nanopayments) · [7.3 The Deferred Netting Ledger](#73-the-design-move-a-deferred-netting-ledger-behind-an-api)
8. [The Provider Landscape](#8-the-provider-landscape) — [8.1 The Categories](#81-the-four-categories) · [8.2 The Provider Table](#82-the-provider-table) · [8.3 What a Vendor Page Is Worth](#83-what-each-vendors-own-page-is-worth)
9. [x402 and the HTTP 402 Revival](#9-x402-and-the-http-402-revival) — [9.1 The Spec and the Foundation](#91-the-spec-and-the-foundation) · [9.2 How the Flow Works](#92-how-the-flow-works) · [9.3 The Stablecoin Dependency](#93-the-stablecoin-dependency) · [9.4 The Agent as Buyer](#94-the-agent-as-buyer) · [9.5 Honest Status](#95-honest-status-as-of-this-pass)
10. [Interledger, Open Payments and Web Monetization](#10-interledger-open-payments-and-web-monetization) — [10.1 The Older Answer](#101-the-older-non-blockchain-answer) · [10.2 Open Payments and Web Monetization](#102-open-payments-and-web-monetization) · [10.3 Why It Stayed Niche](#103-why-it-stayed-niche--what-the-sources-do-and-do-not-say)
11. [Machine Payments and the Agentic Turn](#11-machine-payments-and-the-agentic-turn) — [11.1 Tempo](#111-tempo) · [11.2 MPP](#112-mpp-and-the-acronym-question) · [11.3 AP2](#113-ap2) · [11.4 The Join to the Agentic Guides](#114-the-join-to-the-agentic-guides) · [11.5 Protocols Versus Products](#115-protocols-versus-products)
12. [The Economics of an Actual Deployment](#12-the-economics-of-an-actual-deployment) — [12.1 Batching](#121-batching-and-why-fixed-fees-cancel-out) · [12.2 On-Ramps and Off-Ramps](#122-channel-liquidity-on-ramps-and-off-ramps) · [12.3 Non-Financial Costs](#123-the-non-financial-costs) · [12.4 The Per-Rail Break-Even Table](#124-the-per-rail-break-even-table)
13. [Regulation and Compliance](#13-regulation-and-compliance) — [13.1 Licensing](#131-licensing) · [13.2 Stablecoin Frameworks](#132-stablecoin-frameworks) · [13.3 The Travel Rule](#133-the-travel-rule-and-de-minimis) · [13.4 AML on Tiny Amounts](#134-aml-on-tiny-amounts--structuring-in-reverse) · [13.5 Settlement Finality](#135-settlement-finality-in-a-banks-books) · [13.6 The Outsourcing Obligation](#136-the-third-party--outsourcing-obligation)
14. [The Case Against "Blockchain Micropayments", and the Case For It](#14-the-case-against-blockchain-micropayments-and-the-case-for-it) — [14.1 The Case Against](#141-the-case-against-at-full-strength) · [14.2 The Case For](#142-the-case-for-at-full-strength) · [14.3 What Would Settle It](#143-what-would-settle-it)
15. [A Cymbal Bank Worked Example](#15-a-cymbal-bank-worked-example) — [15.1 The Situation](#151-the-situation) · [15.2 Five Designs](#152-five-designs-with-the-arithmetic) · [15.3 The Threshold Per Rail](#153-the-threshold-per-rail) · [15.4 The Recommendation](#154-the-recommendation-and-the-residual-exposure)
16. [The Provider Selection Checklist](#16-the-provider-selection-checklist)
17. [The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-the-claims-audit-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close) — [17.1 The Claims Audit](#171-the-claims-audit--verified-flagged-rejected) · [17.2 What Could Not Be Verified](#172-what-could-not-be-verified) · [17.3 The Glossary](#173-the-glossary) · [17.4 The Cross-References](#174-the-cross-references) · [17.5 The Close](#175-the-close)

---

## 1. Overview — the Coverage Gap, the Boundary and the Thesis

### 1.1 The Coverage Gap, With the Counts

This repository had no guide to blockchain micropayments. It had a research note, and the research note has a shape that matters for how this guide must be read. Measured in this pass, on 2026-12-30:

| Measurement | Count | How measured |
|---|---|---|
| `micropayment_options_research.md` total length | **539 lines** | `wc -l` |
| Its section 3, "Cryptocurrency & Blockchain Micropayments" | **89 lines** (lines 107–195) | line range |
| Its section 5, "Dedicated Micropayment Platforms" | **70 lines** (lines 227–296), of which the blockchain-provider part (OpenNode, BTCPay Server, Coil/Interledger) is **55 lines** (229–283) | line ranges — the rest is Satispay (5.4) and Singapore/Asia (5.5) |
| "stablecoin" mentions: this note / `tokenized_assets_guide.md` | **8** / **106** | `grep -ci` |
| "Lightning" mentions in this note | **28** | `grep -ci` |
| Guides in this folder naming "x402" before this one | **2** — `adyen_guide.md` line 362 (a company claim) and `safr_guide.md` lines 146, 536 (a paper's mechanism) | repo grep |

So the existing blockchain coverage in the repository is **144 lines across two sections of one research note**, plus two passing mentions of x402 elsewhere. That coverage has five defects (the sixth point below is provenance, not a defect of the coverage), and they are the reason this guide exists:

1. **No dates on the statistics.** The note prints "Network capacity ~2,977 BTC (~$190M)" headed "Value (mid-2026)", and separately "Peak capacity (Dec 2025) 5,637 BTC". A figure attributed to a half-year, with no source, is a claim from a date — and "mid-2026" is a season, not a date. §4.2 prints those next to Wikipedia's "as of March 2026" figures retrieved on 2026-12-30, which are materially different (17,000+ nodes, ~40,000 channels, ~4,900 BTC). Neither is silently reconciled.
2. **No per-claim sources at all**, despite a "Data Sources" section. Every number in it is an unsourced assertion.
3. **No claims audit** — nothing graded verified, flagged or rejected.
4. **No "What Could Not Be Verified"** — no record of what was looked for and not found.
5. **No worked example** — no arithmetic beyond the card-fee table and a three-row OpenNode comparison. **Byline.** The note is signed "Research Agent (for Jack Liu Shurui)", author line literally "Research Agent". It is a machine-written research note, not a house-standard guide, and this guide therefore **treats it as an unverified secondary source throughout** — including its fee figures (the "1% flat" OpenNode fee at line 235 is not on OpenNode's homepage on 2026-12-30; see §8.2 and §17).

### 1.2 What Is a Blockchain Micropayment?

A **blockchain micropayment** is a payment whose value is small enough that the fixed component of a conventional payment fee would exceed the payment itself, settled — or accounted as settled — on a distributed ledger whose marginal cost per settlement can fall to a few millionths of a currency unit. The definition has two halves and most confusion comes from hearing only the first. The first half is an amount: below some threshold, roughly a few dollars, a fixed per-transaction fee turns a sale into a loss. The second half is a claim about cost structure: that a ledger, a payment channel, or a rollup can move value at a marginal cost that is not merely small but **asymptotically zero**. The claim is true inside the channel or the rollup, and false at its edge — and the edge is where the money enters, leaves, and gets legally owned. A "blockchain micropayment" is accordingly less a payment instrument than a **settlement-interval design**: a decision about how many tiny obligations you accumulate before you incur the cost of a real settlement, taken on a rail whose real settlement is cheap but not free, and whose boundary — opening a channel, bridging, off-ramping, holding keys, converting a volatile asset into the currency the books are kept in — has a price that does not shrink with the size of the obligation. Everything else in this guide is that sentence with the numbers attached.

### 1.3 The Thesis

**The fee floor is real, and it is the least interesting of the five problems.**

A card charge has a fixed component that swamps a one-cent payment; §2.3 shows it consuming 3,002.9% of a $0.01 charge at the arithmetic the legacy note itself uses. Blockchain rails answer this by moving settlement inside a channel or a rollup, where the marginal cost really is near zero. And then they buy that back at the boundary: channel open and close and rebalancing on Lightning; a bridge and an off-ramp with their own fees and their own KYC; custody of keys; FX between the volatile asset and the unit of account; and accounting that has to explain every wei to an auditor.

So the economics work only in a **narrow band**:

- **volume high enough to amortise the boundary** — the open/close, the deposit, the off-ramp, the integration;
- **transaction size low enough that aggregation would be simpler** — because if you are already issuing a monthly invoice, the marginal fee on the second item is zero and no new rail is needed;
- and, crucially, **a payer that is a machine, not a person** — because a machine does not read an invoice, does not accept a net-30 term, and cannot be billed monthly at a granularity of one API call.

That third condition is why the 2025–26 revival of "blockchain micropayments" is not content tipping. It is **agent payments**: x402 on HTTP, Circle Gateway's nanopayments, Tempo's stablecoin chain, and Interledger's older attempt at the same shape. Content tipping needed a human to feel generous; an agent needs to buy a result, and the result costs a fraction of a cent.

The second half of the thesis is organisational rather than technical. **For a bank the answer is not a rail, it is a threshold** — a number below which you aggregate and above which you settle per rail — and the interesting engineering is in choosing that threshold per rail, with the boundary costs as the input. §12.1 shows that for a purely fixed-fee rail the threshold is a **count of items per settlement, not an amount**; the amount that does bind is the rail's minimum settlement unit and the credit exposure you carry between settlements. That inversion is the guide's most useful single result, and §15.3 computes it for four rails.

### 1.4 The Boundary — What This Guide Does Not Own

This guide owns: the fee-floor arithmetic as it applies to sub-dollar settlement; the blockchain rails (Lightning, L2/rollup and blob, Solana, Nano, XRP Ledger, Hedera); the stablecoin micropayment rail and the batched-netting design move; the provider categories; x402, Interledger/Open Payments/Web Monetization, and the machine-payment turn; the economics of a deployment; the provider checklist. It **does not rewrite** any of the following, and each is named with what it owns:

- **[micropayment_options_research.md](micropayment_options_research.md)** — the legacy note owns the broad landscape: cards, PayPal, Stripe, Square (§2), aggregated billing and wallets (§4), web monetization and the subscription umbrella (§6.1, §6.3), the comparison table (§7), the regional landscape (§8). Not rewritten here; audited here (§1.1, §17).
- **[payment_rails_guide.md](payment_rails_guide.md)** — domestic rails (FAST/PayNow, SEPA Instant, UPI, Pix); the per-call domestic fee in §15 is priced from its frame. **[real_time_payments_at_scale_guide.md](real_time_payments_at_scale_guide.md)** — RTP engineering.
- **[tokenized_assets_guide.md](tokenized_assets_guide.md)** — stablecoins, tokenised deposits, institutional platforms (106 stablecoin mentions). **Money tokenisation is not re-taught here**: a stablecoin is treated as a given settlement asset, and the guide asks what it costs to use one per call.
- **[penny_test_guide.md](penny_test_guide.md)** — the penny-test idea. **[safr_guide.md](safr_guide.md)** — MAS runtime governance for agentic finance, the authorisation half of §11.4. **[mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md)** — MAS regulation detail; **[../management/vendor_management_guide.md](../management/vendor_management_guide.md)** — vendor/outsourcing management.
- **[singapore_fintech_payments_guide.md](singapore_fintech_payments_guide.md)**, **[open_source_payment_systems_guide.md](open_source_payment_systems_guide.md)** (BTCPay Server's open-source context), **[../technology/blockchain_technology_guide.md](../technology/blockchain_technology_guide.md)** (blockchain fundamentals — consensus, keys, wallets, contracts), and, where useful, **[../technology/agentic_web3_guide.md](../technology/agentic_web3_guide.md)** and **[../technology/ai_llm/autonomous_agents_guide.md](../technology/ai_llm/autonomous_agents_guide.md)**.

---

## 2. What a Micropayment Is, and Why the Fee Floor Is the Whole Problem

### 2.1 The Definition and the Amount Range

A **micropayment** is a payment small enough that the fixed component of the fee exceeds, or consumes an intolerable fraction of, the amount. The legacy note defines it as "a financial transaction involving a very small sum of money — typically under $1–5 USD, and in some proposed systems as low as fractions of a cent ($0.001)" (micropayment_options_research.md, line 13, July 2026).

**That $0.001–$5 band is the legacy note's working range for its own research.** It is not a standard, it is not a regulatory boundary, and no scheme in this guide defines a micropayment by an amount. Treat it as a useful heuristic and nothing more: the band that actually matters for a given rail is computed in §15.3, and it is a property of the rail's fee structure rather than of the amount.

The definition worth carrying is therefore structural:

> A micropayment is a payment for which the **per-settlement cost** of the cheapest available rail is a non-trivial fraction of the **per-payment value**, so that the decision "settle now" versus "accumulate" changes the economics.

That formulation is deliberately rail-independent, and it is the reason a $0.001 payment can be a micropayment on a card rail and a perfectly normal payment on a domestic instant rail with a per-item fee your bank absorbs.

### 2.2 The Anatomy of a Card Fee, and Where the Fixed Component Bites

The legacy note gives a cost breakdown for a card charge (micropayment_options_research.md, lines 20–26): interchange 1.5–2.4%, scheme fee 0.1–0.2%, acquirer markup 0.3–0.5%, and a fixed transaction fee of **$0.10–$0.30 per transaction**. Its worked arithmetic uses "2.9% + $0.30" as the standard, and §2.3 uses the same figure so that the arithmetic is comparable with the note's own table (its lines 245–251).

Two things must be said about that figure before it is used. First, **it is the legacy note's assumption, not a verified acquirer schedule retrieved in this pass**; no card-scheme or acquirer fee schedule was fetched on 2026-12-30, and this guide does not present it as current market pricing. Second — and more important — **the conclusion does not depend on the exact number.** It depends on the existence of a fixed component. Every figure in this section is therefore labelled as the legacy note's arithmetic, and the structural argument (a fixed component cannot be amortised over one item) is what the guide relies on.

The structure of the fee is:

```
fee(amount) = fixed + rate × amount
```

The fixed component is **per settlement**, not per unit of value. It is the same $0.30 on a $0.01 charge as on a $50 charge, which is why the *ratio* — not the fee — is the thing that explodes as the amount falls. The rate component is proportional and therefore harmless at any amount; at $0.001 an interchange rate of 2.9% is $0.000029, a figure that would embarrass no rail.

The **break-even amount** where the two components are equal is where `fixed = rate × amount`:

```
amount = fixed / rate = 0.30 / 0.029 = $10.34
```

Below **$10.34**, the fixed component is the larger half of the fee. Below roughly **$1**, the fixed component is more than 90% of it (0.30 / 0.329 = 91.2%). Below **$0.10**, the fee exceeds the payment. That is the fee floor, and it is a property of the fee's *shape*, not of any particular rate.

### 2.3 The Break-Even Arithmetic

Using the legacy note's own fee formula `0.30 + 0.029 × amount`, the arithmetic for four amounts. **Every number in this table is derived, in this pass, from the legacy note's assumed card formula and is illustrative of the structure, not a quotation of any current acquirer's schedule.**

| Amount | Fixed | Rate × amount | Total fee | Fee as % of amount | Arithmetic shown |
|---|---|---|---|---|---|
| **$0.01** | $0.30 | 0.029 × 0.01 = $0.00029 | **$0.30029** | **3,002.9%** | 0.30 + 0.00029 = 0.30029; 0.30029 / 0.01 = 30.029 × 100 |
| **$0.10** | $0.30 | 0.029 × 0.10 = $0.0029 | **$0.3029** | **302.9%** | 0.30 + 0.0029 = 0.3029; 0.3029 / 0.10 = 3.029 × 100 |
| **$1.00** | $0.30 | 0.029 × 1.00 = $0.029 | **$0.329** | **32.9%** | 0.30 + 0.029 = 0.329; 0.329 / 1.00 = 0.329 × 100 |
| **$10.00** | $0.30 | 0.029 × 10.00 = $0.29 | **$0.59** | **5.9%** | 0.30 + 0.29 = 0.59; 0.59 / 10.00 = 0.059 × 100 |

Three readings of that table:

- **The fee exceeds the payment** at $0.01 and $0.10. The merchant does not merely earn less; the merchant pays for the privilege of selling. A rational merchant at those amounts does not raise its price, it blocks the sale, bundles it, or moves to a different rail.
- **The floor is a floor on the instrument, not a floor on the price**, and **the percentage component never motivated anyone to look at a blockchain.** A $0.01 sale can still be profitable if it is one of ten thousand items on one charge — that is aggregation, and §12.1 shows it is the default answer, which is precisely why the blockchain argument has to beat "put it on a monthly invoice", not "put it on a card". And at $0.001, 2.9% is $0.000029: a rail that charged only a percentage, at any ordinary rate, would already be viable at micropayment sizes. The blocking term is the fixed component, and only the fixed component.

### 2.4 Why It Is a Supply-Side Problem

It is tempting to call micropayments a demand problem — that people would buy more small things if only they could pay for them. The arithmetic above does not support that reading.

The fee floor is a statement about the **cost of supplying a payment**. It is the seller, not the buyer, who eats the $0.30; the buyer's complaint is that the thing costs $0.31 or that the minimum purchase is $5. A buyer who "would have paid $0.01" is not blocked by a price, he is blocked by a **minimum** — the merchant's rational refusal to sell below the point where the fee takes the proceeds. And the merchant's refusal is a **supply-side** decision, taken because the instrument's cost curve does not descend to $0.01, not because demand is absent.

This matters for how the blockchain claim must be evaluated. If the problem were demand (nobody wants to buy a $0.01 article) then cheaper settlement would not help, and the entire category would be dead regardless of technology. If the problem is supply (the instrument cannot be sold at $0.01 without a loss) then a rail whose marginal cost approaches zero removes the *stated* obstacle, and the interesting question becomes whether what is left — the boundary costs of §3.2 — permits a business at the frequency and size the demand actually has. §14.1 pushes the demand-side objection at full strength anyway, because "the demand was never there" is a real and respectable argument and this guide does not get to assume its own conclusion. One further consequence of the supply-side framing: **the relevant buyer is whoever bears the per-settlement cost** — on a card rail the merchant (net of interchange, paid by the acquirer), on an agent payment the caller, the script that must pay per call or be cut off — and that distinction drives §14.1's strongest argument, because a script has a different willingness to pay a boundary cost than a person does.

---

## 3. The Blockchain Claim, Restated

### 3.1 The Promise in One Sentence

The claim, stated as cleanly as its proponents state it: **a bearer asset on a public ledger can settle from payer to payee without an acquirer, with no fixed per-transaction component, so that the marginal cost of an additional tiny payment approaches zero.**

Each clause is doing work and each clause has a checkable consequence: "bearer asset" asserts that the holder of the key holds the value, with no ledger-entry claim on an institution (keys and custody: `../technology/blockchain_technology_guide.md`); "without an acquirer" asserts that no sponsor bank, scheme or interchange sits in the flow (tested in §8 and §13: who issues the asset, who operates the rail, who must be licensed); "no fixed per-transaction component" asserts a fee that is a function of the transaction's shape rather than of its existence (tested against the rail fee tables in §4–§6); and "marginal cost approaches zero" asserts that the *nth* payment costs ~nothing — true inside the channel or rollup, false at the boundary (§3.3).

### 3.2 What Actually Costs What

The promise prices the *inside* of the rail and leaves the *boundary* unpriced. Here is the boundary, item by item, with the section that treats it.

| Cost | Where it bites | Typical bearer | Treated in |
|---|---|---|---|
| **On-chain fee (L1)** | every settlement that touches the base ledger: channel open/close, rollup proof, withdrawal | whoever posts the transaction | §4.3, §5.2 |
| **Channel open/close (Lightning)** | opening or closing a channel is an on-chain transaction; the fee is set by the Bitcoin fee market at that moment, not by the amount being settled | the operator (the merchant, or the processor) | §4.3 |
| **Rebalancing (Lightning)** | moving liquidity between inbound and outbound so payments keep flowing; a cost in fees and in working capital | the operator | §4.4 |
| **Bridge / cross-chain** | moving an asset from the chain it is on to the chain the counterparty wants | the party holding the asset | §7.3, §8 |
| **Off-ramp** | converting the settlement asset into the currency the business is paid in; carries a fee **and** a KYC event | the merchant | §12.2, §13 |
| **FX / unit of account** | if the settlement asset is volatile, the exposure between receipt and conversion; if it is a stablecoin, the spread on entry and exit | the merchant (or its treasury) | §5.4, §7.1 |
| **Key custody** | holding the key that controls the funds; hardware, quorum, backup, insurance, and the operational risk | the operator, or a custodian it hires | §8.2, §16 |
| **Accounting and reconciliation** | explaining every wei to an auditor; the number of ledger entries is now the number of payments, not the number of invoices | the finance function | §7.3, §12.3, §13.5 |

Two of these are frequently omitted from vendor pages and are worth naming explicitly. The **off-ramp is a KYC event**: the moment a business turns USDC into USD, or BTC into SGD, it enters a regulated counterparty's onboarding, and that onboarding is a fixed cost per counterparty, per year, not per payment. And **key custody is a licence question before it is a security question**: whether the party holding the keys is "holding" money for someone else is the substance of the licensing analysis in §13.1, and the answer is often that a "non-custodial" rail has simply moved the custody to the customer whose risk appetite is smaller than the vendor's.

### 3.3 The One-Line Formulation

> **Near-zero marginal cost holds only inside a channel or a rollup, never at its boundary.**

Everything in §4–§7 is an instance of that sentence. Lightning makes the tenth payment in a channel cost a routing fee measured in satoshis, and the first and last payment (open, close) cost an on-chain transaction whose fee is decided by a fee market nobody controls. A rollup makes the thousandth USDC transfer cost a share of a blob, and the entry into the rollup and the exit from it cost a bridge fee, an L1 transaction, and a withdrawal delay. A batched-netting ledger (Circle's, §7.3) makes the per-call fee effectively zero by **not settling per call at all** — which is the honest version of the claim, because it prices the boundary explicitly and moves settlement to where its cost can be amortised.

The practical consequence for a bank is §12's threshold: if the boundary costs are fixed per period and the marginal costs are zero inside it, then the optimal design is to choose **how many obligations to accumulate before paying the boundary cost** — and that is a quantity that can be computed per rail, which is what §15.3 does. The next four sections are the inputs to that computation.

---

## 4. Bitcoin Lightning Network

### 4.1 Channels, Routing and What the Article Actually Says

Lightning is a second layer over Bitcoin's chain of payment channels. The description that this pass can support at source, from the Wikipedia article "Lightning Network" (retrieved 2026-12-30, oldid 1389479113):

- **Origin and operators.** Joseph Poon and Thaddeus Dryja published a white paper in **February 2015**; Lightning Labs launched the network in **2018**. The article states that the bitcoin blockchain "can only process around 7 transactions per second" against Visa's "around 24,000". ✅ (article text)
- **Channels.** Participants "transfer money to each other without having to make all their transactions public on the blockchain", secured by penalising uncooperative participants; opening a channel requires committing an amount on the blockchain in a **funding transaction**. Time-based script extensions (`CheckSequenceVerify`, `CheckLockTimeVerify`) make the penalties possible. ✅
- **Closing.** "If either party closes a channel, the final state is settled on the Bitcoin blockchain." ✅ — and the article immediately draws the consequence: "the necessity of on-chain transactions to open and close channels introduces scalability constraints." ✅
- **Routing and implementations.** The network uses **onion routing**: "each node in the path decrypts only enough information to determine the next hop, without knowledge of the payment's origin or final destination." ✅ Three major implementations — **LND** (Lightning Labs), **Core Lightning / CLN** (Blockstream), **Eclair** (ACINQ) — plus **LDK**, maintained by Spiral, a subsidiary of Block, Inc. ✅
- **What the article says about fees.** Nothing. It records Antonopoulos's claims on granularity ("some implementations … allow for payments that are smaller than a satoshi"), privacy, speed ("under a minute and can occur in milliseconds") and throughput ("no fundamental limits … limited by the capacity and speed of each node") — all attributed to him — and it names a "premium" concern indirectly through the fee-market mechanism, but **no fee figures are stated in the version retrieved**. ✅/⚠ (any Lightning fee figure quoted as fact in this repository comes from the legacy note and is unverified; see §17)
- **HTLCs.** ⚠ **Flagged.** The mechanism by which a routed Lightning payment is made conditional across hops — a hash time-locked contract — is not named in the article text retrieved on 2026-12-30; the term appears only inside a citation title ("Chapter 8: Routing on a Network of Payment Channels", Mastering Lightning, github.com/lnbook). The plain-English explanation of HTLC routing is standard background, but it was **not** verified against a primary description in this pass, and the guide marks it rather than asserting it.

### 4.2 Capacity and Node Counts, With Dates — and the Divergence

Two sets of figures exist in this repository's sources and they **do not agree**. Both are printed, both are dated, and neither is reconciled. This is the single largest discrepancy in the guide and it is left visible.

| Metric | Legacy note (micropayment_options_research.md, lines 111–119) | Wikipedia article (retrieved 2026-12-30, "As of March 2026") |
|---|---|---|
| Public nodes | ~6,176 (headed "mid-2026") | **over 17,000** |
| Public payment channels | ~20,624 (headed "mid-2026") | **approximately 40,000** |
| Network capacity | ~2,977 BTC (~$190M) (headed "mid-2026") | **around 4,900 BTC** |
| Peak capacity | 5,637 BTC (~$490M), dated "Dec 2025" | not stated |
| Average fee | $0.0001–$0.01 per transaction | not stated |
| Minimum transaction | ~1 satoshi (~$0.0006) | "smaller than a satoshi" in some implementations, per Antonopoulos |

Reading that table honestly:

1. **The legacy note's figures are undated in the sense that matters.** "mid-2026" is not a date. It names no metric provider, no methodology, and no measurement moment, and it gives no link. It is not possible to check it.
2. **The Wikipedia figures are dated, by the article's own wording.** They are an "as of March 2026" statement in an encyclopaedia article whose useful-life and citation quality the article itself flags: the version retrieved carries a maintenance banner, "Some of this article's listed sources **may not be reliable**" (July 2025). They are better than the legacy note's because they can be dated and checked; they are not a network telemetry feed. **Neither figure should be used as an operational input.** A capacity of 4,900 BTC and "over 17,000 public nodes" describe a network whose *public* component is counted; private channels and unannounced nodes are by construction excluded, and node counts in particular are known to be sensitive to measurement definition (a "public node" is a node with announced channels). The guide prints them because the trend direction is the point (§14.1), not because the level is precise.
3. **The direction differs.** The legacy note records capacity *falling* from a December 2025 peak of 5,637 BTC to ~2,977 BTC by mid-2026 — a 47% decline — while the article's March 2026 figure of ~4,900 BTC is above the mid-2026 legacy figure. The two cannot both describe the same network at the same time. One of them is wrong, or they measure different things, and this pass could not determine which: **no node, no channel, no capacity telemetry was retrieved directly in this pass**, only the article and the note. That is recorded in §17.2 as unresolved.

**What the divergence means for the argument.** The thesis in §1.3 says the fee floor is the least interesting problem. If Lightning's capacity is around 4,900 BTC and has moved by tens of percent within a year, then the network's *size* — the working capital locked in channels — is itself a variable that a merchant's liquidity position depends on. That is a boundary cost (§3.2), not a fee. A rail whose total capacity is on the order of a few thousand bitcoin cannot be the settlement layer for a bank's high-volume agent payments; it can be a rail for a narrow, well-defined flow. Both the "against" and the "for" columns of §14 use this.

### 4.3 The Open and Close: Why the Boundary Is Expensive

The design's cost structure, stated as an identity rather than a number:

```
cost per payment  =  routing fee
                   + (on-chain open fee + on-chain close fee) / (payments per channel)
                   + rebalancing cost / (payments per channel)
```

The first term is the one the marketing quotes; the second and third are the boundary. Three properties of the boundary matter:

1. **The open/close fee is priced at the time of the open/close, at the then-current Bitcoin fee market rate.** It is not a function of the amounts that will flow through the channel. In a period of high on-chain fee pressure, opening a channel costs many times what it costs in a quiet period — which means **the boundary cost of a Lightning deployment is a variable with its own price series**, and any business case that amortises a fixed dollar amount over a year is assuming something the network does not promise. The guide therefore does not print a dollar figure for channel open/close: none was verified this pass, and printing one would be inventing a fee (§17.2).
2. **The boundary cost is paid by the party who opens the channel**, and is amortised over the number of payments that channel will actually carry. §15.2(e) computes the amortisation with an explicitly labelled assumed figure, and §15.3 shows what happens as payments-per-channel varies. The sensitivity is extreme: at 1,000 payments per channel an assumed $1.00 open-plus-close boundary is $0.001 per payment, which is the same size as a $0.001 payment itself; at 1,000,000 payments per channel it is $0.000001. **A Lightning micropayment deployment is only viable at the top of that range**, and the top of that range requires either one very large merchant with one very large channel or a hub that nets everyone else's flows.
3. **The close is a settlement event with legal weight.** The final channel state is settled on-chain (Wikipedia, §4.1 above). That makes the close the moment at which the ledger and any book of record must agree — which is a reconciliation obligation (§13.5), and a cost in the finance function that never appears in a fee schedule.

### 4.4 Liquidity, Rebalancing and the Honest State of the Network

The article's own "Limitations" paragraph is short — the scalability constraint from on-chain opens and closes — and it does not discuss liquidity management. The legacy note does, in two places, and flags it as the practical obstacle: "UX still requires understanding wallets and channel management; inbound/outbound liquidity balance is non-trivial; routing reliability varies for larger payments" (line 132) and, for BTCPay Server's self-hosted case, "Lightning node liquidity management (inbound/outbound channel balance)" (line 267). Those are the legacy note's characterisations, not verified at source this pass.

The mechanism is not controversial and can be stated as design logic rather than as a sourced claim:

- A channel has capacity in one direction until it is rebalanced. A merchant who *receives* all day accumulates inbound capacity at the peer and exhausts the peer's outbound; a merchant who *pays* all day does the reverse. So a pure receiver — which is what a merchant selling API calls is — must periodically **spend or rebalance** to keep receiving, or open new channels.
- Rebalancing is either a circular payment (pay out over one path, receive back over another, paying routing fees at each hop) or a new on-chain transaction. **Both are boundary costs.** The "zero marginal cost" payment inside the channel is being subsidised by a rebalancing strategy that is not zero-cost, and the more asymmetric the flow, the more often the subsidy must be paid.

The **honest state of the network** at the time of this pass, restricting to what the sources support:

- It works, at small scale, for payments whose value is large relative to the routing fee. ✅ (design + article's speed claim)
- Its *public* capacity is on the order of thousands of bitcoin and its public node count in the article retrieved is over 17,000 "as of March 2026". ✅ (dated article claim)
- Its three major implementations are LND, CLN and Eclair, with LDK as a library. ✅
- The article records that "reports on social media of failed transactions, security vulnerabilities, and over-complication led to a decline in interest" after the 2018 launch. ✅ (that is the article's characterisation of a period, not a measurement)
- The legacy note asserts capacity declined 47% from a December 2025 peak to mid-2026 — unverified, undated at source. ⚠

### 4.5 What Lightning Labs Sells

From **lightning.engineering**, retrieved 2026-12-30 (a thin page — 2,257 clean characters, so it is a landing page, not a product catalogue — the guide says so rather than reading more into it than is there):

| What the page states | Status |
|---|---|
| Lightning Labs "develops software that powers the Lightning Network" — "open source, secure, and scalable Lightning systems" | ✅ page text |
| "We also offer a series of verifiable, non-custodial Lightning-based financial services" | ✅ page text — the commercial model is non-custodial services, on the vendor's own claim |
| **Lightning Terminal** — "a simple web UI for node operators to improve the quality and liquidity of their node", with a dashboard, a network explorer and "our suite of liquidity tools" | ✅ page text — this is the liquidity-management product the §4.4 discussion implies must exist |
| **LND** (Lightning Network Daemon) — linked as the open-source implementation | ✅ |
| A news item headlined **"Announcing pi402: Your Agent Can Now Pay for Inference with Bitcoin"**, carried on the page's news slot, whose URL slug is dated **2026-11-12** | ⚠ **headline and date verified; the announcement itself was not fetched** — so what pi402 is, whether it composes with x402, and its terms are all unverified. It is named here because it is evidence of the direction of travel: Lightning's own vendor shipped an agent-payment announcement in November 2026 |

Note the product gap that the page's thinness implies and that §16 will turn into a checklist question: the page sells **node operation and liquidity tooling** to operators, and "non-custodial financial services". It does not present a hosted merchant processing product with a published fee schedule. A bank evaluating Lightning should therefore not assume a processor exists in the Lightning Labs product line; it should look at which of the provider categories in §8 it is actually buying.

---

## 5. Ethereum L2s and the Blob

### 5.1 Rollups as a Cheap Settlement Layer

The layer-2 argument is different from Lightning's in one structural respect: a rollup does not require the user to open anything. The user submits a transaction to the rollup, the rollup posts compressed data to Ethereum, and the user's cost is a share of that posting. There is still a boundary — getting assets into the rollup (a deposit or a bridge) and getting them out — but the per-transaction path has no channel concept and therefore no open/close per payer.

The EIP-4844 text retrieved in this pass states the rollup position in the proposers' own words — the strongest statement available at source:

> "Rollups are in the short and medium term, and possibly in the long term, the only trustless scaling solution for Ethereum. … Rollups are significantly reducing fees for many Ethereum users: Optimism and Arbitrum frequently provide fees that are ~3-8x lower than the Ethereum base layer itself, and ZK rollups, which have better data compression and can avoid including signatures, have fees ~40-100x lower than the base layer." ✅ (EIP-4844, Motivation)

Those multipliers are **relative**, not absolute: they are multiples of the L1 base layer's fee *at the time the EIP was written* (created 2022-02-25). The guide does not convert them into dollar fees, because doing so would require an L1 fee figure for a date that was not retrieved.

### 5.2 EIP-4844: the Parameters From the EIP Text

**EIP-4844: Shard Blob Transactions** — status **Final**, category **Standards Track: Core** ✅; created **2022-02-25** ✅; authors Vitalik Buterin, Dankrad Feist, Diederik Loerakker, George Kadianakis, Matt Garnett, Mofi Taiwo, Ansgar Dietrichs ✅ (all as printed in the EIP header, retrieved 2026-12-30). It requires EIP-1559, EIP-2718, EIP-2930 and EIP-4895 ✅.

The parameters, verified from the EIP's own Parameters table ✅:

| Parameter | Value in the EIP | Plain meaning |
|---|---|---|
| `GAS_PER_BLOB` | `2**17` = **131,072** | blob gas consumed by one blob |
| `TARGET_BLOB_GAS_PER_BLOCK` | **393,216** | 393,216 / 131,072 = **3 blobs** target per block |
| `MAX_BLOB_GAS_PER_BLOCK` | **786,432** | 786,432 / 131,072 = **6 blobs** maximum per block |
| `MIN_BASE_FEE_PER_BLOB_GAS` | **1** | the floor of the blob base fee |
| `BLOB_BASE_FEE_UPDATE_FRACTION` | **3,338,477** | controls how fast the blob base fee responds |
| `BLOB_TX_TYPE` | `Bytes1(0x03)` | the transaction type byte for a blob transaction |
| `VERSIONED_HASH_VERSION_KZG` | `Bytes1(0x01)` | version byte for the KZG commitment hash |

And the EIP states the size implication directly: the parameters "are chosen to correspond to a target of **3 blobs (0.375 MB)** and maximum of **6 blobs (0.75 MB)** per block", with the target and limit described as intentionally small, "expected to be increased in future upgrades" ✅. Data availability is temporary: the blobs must be kept for `MIN_EPOCHS_FOR_BLOB_SIDECARS_REQUESTS` epochs, "which is around **18 days**" ✅.

Three things this pass **could not** verify and therefore marks:

- **The activation date.** The widely-repeated claim that EIP-4844 went live in **March 2024** (the Dencun upgrade) is **not** stated in the EIP text retrieved, and no second source was fetched for it. ⚠ **Activation date unverified.** What is verified is the EIP's own status (Final) and creation date (2022-02-25).
- **Blob counts as they stand in December 2026.** The EIP's target of 3 and maximum of 6 are the parameters *of the EIP as written*. Whether later upgrades raised them was not checked this pass; the guide prints the EIP's numbers and does not claim they are today's. ⚠
- **The blob base fee in dollars.** Not fetched, not computed. ✅ (the parameters) / ⚠ (the price)

What the blob change did for the micropayment argument is structural: it created a fee market **separate from execution gas**, with its own EIP-1559-style self-correcting base fee and its own target. The EIP's rationale says the update rule "is intended to approximate the formula `base_fee_per_blob_gas = MIN_BASE_FEE_PER_BLOB_GAS * e**(excess_blob_gas / BLOB_BASE_FEE_UPDATE_FRACTION)`" ✅ — meaning the *cost of posting data* became its own market, and a rollup's per-transaction fee became a share of a blob whose price a rollup cannot control. That is the rollup's boundary: the rollup's marginal cost inside is near zero and the blob it must buy is a market purchase, with a floor of 1 (in blob-gas units) and no ceiling.

### 5.3 Account Abstraction and Pay-Per-Action

The proposition behind "pay per action" rather than "pay per transaction" is that the account, not the transaction, is programmable: a wallet can be told to authorise a payment only when a described condition holds, can hold a spending limit, can batch several calls into one payment. This is the property that makes an agent-mediated payment distinguishable from a card charge.

What this pass verified, and what it did not:

- ✅ **EIP-3009 is named in Circle's developer documentation** (§7.2): the buyer "signs an EIP-3009 payment authorization (offchain, zero gas)". That is the primitive itself — an off-chain signature authorising a transfer — and Circle's docs name it.
- ✅ **ERC-1271 is named in the same documentation**, in a negative: "Gateway Nanopayments and x402 batch settlement require EOA signatures and **do not support ERC-1271**."
- ⚠ **ERC-4337 was not verified in this pass.** No primary source naming it was retrieved. The guide therefore does not describe ERC-4337's mechanics or its bundler/entry-point architecture; it records only that "account abstraction" is the general term in circulation, that the two numbered primitives actually retrieved are EIP-3009 and ERC-1271, and that a claim about 4337 in any vendor document should be checked against the EIP itself.
- ✅ Worth reading precisely: Circle's sentence is a **limitation**, not a feature. Batch settlement over x402 accepts signatures from externally owned accounts (ordinary key addresses) and not from contract accounts (smart-contract wallets). That is the kind of detail a bank's architecture review needs and that a landing page will never say. It is the strongest reason in this guide to read developer documentation rather than marketing (§8.3).

### 5.4 USDC on an L2 as the De-Facto Micropayment Asset

The legacy note reaches the same conclusion this guide does — "the combination of Circle's USDC (stable value, pegged 1:1 to USD) on cheap L2s (Base, Arbitrum, Optimism) is arguably the strongest current blockchain micropayment option" (line 148) — and then supports it with a table of L2 average fees ("Base $0.002–$0.01", "Arbitrum $0.003–$0.02", and so on, lines 138–146).

**Those per-chain fee ranges are undated, unsourced, and unverified in this pass.** No L2 fee telemetry was retrieved; the numbers move daily, and per-transaction fee on an L2 is a joint function of blob base fee, L2 execution gas, and congestion. The guide prints the legacy note's table as the legacy note's claim and does not use it in any calculation. §15's L2 arithmetic uses an **assumed** per-settlement figure, labelled as such, precisely because the verified path yields parameters, not prices.

What *is* defensible at source is the structural claim, which does not need a fee number:

- ✅ A stablecoin issuer's own documentation treats USDC as the settlement asset for sub-cent payments: Circle's nanopayments page says transfers "as small as **$0.000001**" and names **USDC, EURC and cirBTC** (§7.2). USDC is the only one of the three that is a dollar unit of account.
- ✅ The x402 standard's own FAQ says "Stablecoin payments are the primary use case." ✅ (x402.org FAQ, retrieved 2026-12-30)
- ✅ Coinbase's x402 documentation reports its own processed volume "**more than 100 million x402 payments across Base and Solana**" — Base being Coinbase's L2. ✅ (vendor page, undated, retrieved 2026-12-30)

So: the de-facto micropayment asset is a **dollar-denominated ERC-20 on a rollup**, and the two independent pieces of evidence for it are (i) the issuer's minimum-payment specification and (ii) the standard's own "primary use case" statement. Neither of those is a fee figure, and both are statements by the parties who benefit from the claim. That distinction — the design is evidenced, the economics is not — is the guide's recurring discipline.

---

## 6. Alternative L1s Built for Cheap Settlement

### 6.1 Solana

**What is verified.** From `en.wikipedia.org/wiki/Solana_(blockchain_platform)` (retrieved 2026-12-30, oldid 1387581256): Solana is a proof-of-stake public blockchain with smart-contract support, native token SOL, founded 2018 by Anatoly Yakovenko and Raj Gokal, network launched **March 2020** (first block 16 March 2020), software under the **Apache 2.0** licence ✅. The article's opening states that the architecture "aims to provide faster transaction speeds and lower costs than other major blockchains" and that "the high volume of transactions has also contributed to several notable network outages that have impacted its stability and reliability" ✅ — and it records specific incidents: a wallet hack on 3 August 2022 (9,231 wallets, ~$8 million), an SEC action naming SOL among tokens alleged to be securities (June 2023), the FTX-related price collapse (November 2022) ✅.

**What could not be verified.** Solana's **fee model, priority-fee mechanics, transaction-fee levels, validator count and throughput** — none of it. `solana.com/docs/core/fees` failed to scrape, and the Wikipedia article retrieved contains no fee or validator-count statement. **Every Solana cell in §6.5's table is therefore marked UNVERIFIED**, and the legacy note's Solana figures ("Average fee $0.0002–$0.001 per transaction", "Finality ~400 ms", "TPS capacity ~5,000", "> $1 trillion 2025 stablecoin volume", lines 154–159) are recorded as the legacy note's claims and used in **no** calculation. This is a trap worth naming: Solana is the chain most often named in agent-payment marketing, and Coinbase's own documentation reports x402 volume across "Base and Solana" ✅ — a bank that has to underwrite a Solana settlement will need the fee model and the validator set from primary sources, and **this pass produced neither**, so the honest position is that the rail's economics are unevidenced in this repository rather than that they are good or bad.

### 6.2 Nano — Feeless, and the Attack History

**What is verified** from `en.wikipedia.org/wiki/Nano_(cryptocurrency)` (retrieved 2026-12-30):

| Claim | Status |
|---|---|
| Nano is a cryptocurrency using a **block-lattice** — "every account has its own blockchain" — with a DAG data structure | ✅ article text |
| It "implements no-fee transactions and achieves confirmation in under one second" | ✅ article text |
| Consensus: voting "with weight based on the amount of currency an account holds"; weight can be delegated to a representative; a double-spend is resolved by the first transaction to reach **67%** of voting weight | ✅ article text ("Open Representative Voting", a form of proof-of-stake) |
| Launched October 2015 as RaiBlocks by Colin LeMahieu; rebranded Nano in 2018; faucet distribution ended 2017; supply fixed at **133,248,297**; licence **FreeBSD**; latest release **V28.2, 15 September 2025** | ✅ article text and infobox |
| Precision: **10⁻³⁰ (raw)** | ✅ infobox — i.e. the smallest unit is far below any fiat amount |
| **BitGrail hack.** On **9 February 2018** the Italian exchange BitGrail announced a hack and shutdown; users' assets "collectively worth 17 million Nano, about $170 million at the time"; in January 2019 the bankruptcy division of the Court of Florence held BitGrail's owner, not the developers, responsible; a technical report for the court found BitGrail's own software had sent the node several requests "and the node had no way to recognise them as duplicates" | ✅ article text |

**What could not be verified — and this is a correction to the brief.** The task brief anticipated that the Wikipedia article records Nano's **spam / denial-of-service attack history**. It does not. The version retrieved on 2026-12-30 has sections History, BitGrail hack, Design and References, and the string "spam" does not occur in it. ✅ (absence verified by reading the retrieved article) What the article *does* record is the BitGrail exchange failure, whose technical finding — a node that could not recognise duplicate requests — is a scaling/robustness story about a feeless network's attack surface but is not the spam history. **The spam history is therefore recorded here as unverified.** ⚠ It is a serious gap in this guide's coverage: a feeless network has no fee to price out spam, and any claim that "feeless works" must answer how it does so; the sources retrieved here do not answer it.

**What the feeless property means for the thesis.** Nano is the cleanest test of the "marginal cost approaches zero" claim because it is not a channel and has no boundary for a payment at all: no open, no close, no rollup, no batched settlement — the fee is zero by protocol, not by amortisation. ✅ (article text: "no-fee transactions") The costs that remain are the ones that a fee schedule never prices: the unit of account (XNO is not a stablecoin), the on-ramp/off-ramp, custody, and the trust model (voting weight follows holdings, which concentrates over time, and 67% of weight is the confirmation threshold — an article assertion about the protocol, not an audit of current concentration) ✅. And a feeless network's availability is a *common-pool* resource: the absence of a fee is what made it attractive and what makes it contestable. Whether that has been exploited in practice is exactly what this pass could not establish.

### 6.3 XRP Ledger

**What is verified** from `en.wikipedia.org/wiki/XRP_Ledger` (retrieved 2026-12-30, oldid 1388571388):

- XRP Ledger, also called the Ripple Protocol, launched **2012** by Ripple Labs; original authors Jed McCaleb, Arthur Britto, David Schwartz; release **June 2012**; software **ISC licence**; stable release **2.3.0 on 2 November 2024** ✅.
- It is typed in the infobox as **real-time gross settlement**, currency exchange and remittance ✅ — a description of the ledger's design intent.
- Transactions "are validated by a network of independent validators who reach consensus every 3 to 5 seconds"; users rely on "a trusted list of validators known as the **Unique Node List (UNL)**", and the article notes that "this approach … has led to discussions about centralization within the network" ✅.

**What could not be verified.** **Payment channels and escrow on XRPL.** The brief asked for both. `xrpl.org/docs/concepts/payment-channels` returned **404** twice before this pass and a third time on 2026-12-30 (also on the trailing-slash path), which is recorded in §17.2. What the 404 page's own navigation did confirm, as an observation only, is that `xrpl.org` publishes an **Escrow** page under payment types (`xrpl.org/docs/concepts/payment-types/escrow`) ✅ (navigation observed, page not read). **Nothing about XRPL payment channels was verified**, and the legacy note's XRPL figures ("Fee: $0.0001–$0.0002 per transaction", "Finality: 3–5 seconds", "TPS: ~1,500", line 181) are unverified except the consensus interval, which agrees with the article's "every 3 to 5 seconds" ✅ for finality only.

### 6.4 Hedera — USD-Denominated Base Fees

Hedera is the one alternative L1 in this guide whose **fee schedule was verified at source this pass**, and it verified in a form more specific than the legacy note's summary. From `docs.hedera.com/hedera/networks/mainnet/fees` (retrieved 2026-12-30):

- Fees are published as **USD amounts per operation**, "charged in HBAR, converted from USD at the live exchange rate"; the schedule is "identical across mainnet and testnet" apart from the currency paid; fees are "subject to change" ✅. Denominations are HBAR/Tinybar (1 ℏ = 100,000,000 tℏ) ✅.
- Fees follow "a **base fee + extras** model defined by **HIP-1261 (Simple Fees)**", described as the current model, with the published HIP listing an earlier version of the extras set and the live fee schedule (system file `0.0.113`) as the source of truth ✅.
- **Base fees (a sample, USD per operation, from the published tables)** ✅: `CryptoTransfer` **$0.0001**; `CryptoTransfer (custom fees)` **$0.002**; `CryptoGetAccountBalance` **$0.00**; `TokenTransfer` **$0.001**; `TokenAssociate` **$0.05**; `ConsensusSubmitMessage` **$0.0008**; `TokenCreate` **$1.00**.
- **Extras (USD, from the table the docs say reflects the live fee schedule)** ✅: Signatures **$0.00001**; Accounts **$0.0001**; Records **$0.0001**; TokenTransferBase **$0.0009**; Keys **$0.01**; Gas **$0.0000000852** — with the docs noting that a **high-volume flag** applies a variable-rate multiplier scaling from 1.0× at idle to a governance-configured maximum at full utilisation, so "high-volume fees can be significantly higher than the standard fees listed in these tables" ✅.
- A **fee estimator** exists at hedera.com/fees; the docs caution that "estimations may not be 100% accurate and the underlying prices are subject to change without prior notice" ✅.

Two observations that the legacy note's summary ("Fee: $0.0001 (fixed, denominated in HBAR)", line 185) gets wrong in detail, and that matter for a micropayment business case:

1. **The fee is fixed in USD, collected in HBAR.** That inverts the volatility objection — Hedera's price for a transfer is a fixed number of dollars, so the *operator's* cost is predictable and the *payer's* HBAR exposure is the exchange-rate conversion at the moment of payment. It is a genuinely different design from a fee denominated in a volatile asset, and it is the closest thing in this guide to a fixed per-operation price a finance function can budget: **$0.0001 per `CryptoTransfer`**, plus **$0.00001 per signature** (a single-signature transfer is the base assumption of the published table) ✅.
2. **The base + extras structure, and the high-volume multiplier, mean the headline number is a floor, not a price.** A transaction with more signatures, a memo, or a storage component costs more; an operator at volume can pay more, not less, into the high-volume regime. ✅

**What could not be verified.** **The Hedera Governing Council and its membership** — the legacy note lists "Google, IBM, Boeing, ServiceNow, Deutsche Telekom" (line 185). The Wikipedia page for "Hedera" retrieved on 2026-12-30 returned the article on the **plant genus** *Hedera* (ivy), not the network ✅ (a retrieval error, recorded), and no council page was fetched. **Council membership, the number of council members, and the governance model are unverified in this pass** ⚠. The `docs.hedera.com` page additionally refers to "governance-configured" multipliers ✅, which confirms a governance mechanism exists without establishing who governs.

### 6.5 The Cross-Rail Table, With Every Unverified Cell Marked

Columns: **the unit the fee is charged in** / **what the fee depends on** / **the minimum sensible payment on this rail** / **trust model (validator set)**. Every cell is marked ✅ (verified), ⚠ (unverified or vendor-claimed), or "—" (not applicable). Where a rail's fee was not retrieved, the cell says so rather than being filled from the legacy note.

| Rail | Fee unit | Fee depends on | Minimum sensible payment | Trust model / validator set |
|---|---|---|---|---|
| **Bitcoin Lightning** | ⚠ routing fee in satoshis (no sourced figure this pass); **on-chain BTC fee** at open/close ✅ (mechanism) | ⚠ path/liquidity for routing; **Bitcoin fee market at the moment of open/close** ✅ (mechanism) | ✅ article: "smaller than a satoshi" possible in some implementations, per Antonopoulos; the boundary (§4.3) sets the practical floor | ✅ Bitcoin proof-of-work base layer (~7 tps per article); ✅ "over 17,000 public nodes" as of March 2026; ⚠ miner set size not retrieved |
| **Ethereum L2 (rollup)** | ✅ blob gas, priced by the blob base fee (`MIN_BASE_FEE_PER_BLOB_GAS = 1`, update fraction 3,338,477); L2 execution gas in ETH | ✅ blob base fee (EIP-1559-style, target 3 blobs / max 6 blobs per block per the EIP); L2 congestion | ⚠ not verified; bounded below by the rollup's per-transaction fee plus the (shared) blob cost. Circle's $0.000001 minimum is Circle's floor, not the chain's | ⚠ rollup sequencer + Ethereum L1 validators; validator count not retrieved this pass |
| **Solana** | **UNVERIFIED** ⚠ | **UNVERIFIED** ⚠ | **UNVERIFIED** ⚠ | ⚠ proof-of-stake per the article's white-paper attribution; **validator count not retrieved**; ✅ outages attributed to high transaction volume |
| **Nano** | **zero** — "no-fee transactions" ✅ | nothing ✅ | ✅ raw precision 10⁻³⁰; effectively any amount | ✅ Open Representative Voting, weight by holdings, delegate-able, **67% weight confirms**; ⚠ current concentration not retrieved |
| **XRP Ledger** | **UNVERIFIED** ⚠ (legacy note's $0.0001–$0.0002 unsourced) | **UNVERIFIED** ⚠ | **UNVERIFIED** ⚠ | ✅ independent validators, consensus **every 3–5 seconds**, **Unique Node List**; ✅ article notes centralisation discussion; ⚠ validator count not retrieved |
| **Hedera** | ✅ **USD base fee, charged in HBAR** at the live rate; ✅ base + extras (HIP-1261); ✅ `CryptoTransfer` base **$0.0001**, `TokenTransfer` **$0.001**, signature extra **$0.00001** | ✅ operation type + extras (signatures, keys, bytes, records); ✅ **high-volume multiplier** from 1.0× upward | ✅ the fee is **fixed in USD** — so a payment below ~$0.0001 costs more in fees than it moves; at $0.0001 base a $0.001 payment is 10% fee | ⚠ **council and validator set unverified** (Wikipedia retrieval returned the plant article); ✅ a "governance-configured" multiplier implies governance exists, membership unknown |

The table's honest summary: **of the six rails, exactly one (Hedera) has a fee schedule verified at source in this pass, and exactly one (Nano) has a zero fee verified at source.** Lightning's mechanism is verified and its prices are not; the L2's parameters are verified and its prices are not; Solana's and XRPL's fee models are entirely unverified. Any table in the legacy note that compares these rails on fee (its §7) inherits that gap.

---

## 7. The Rail That Actually Won: Stablecoins

### 7.1 Why the Unit of Account Decided It

Volatile-asset micropayments were technically viable years before stablecoin micropayments were, and the reason the second displaced the first is not a fee. It is **the unit of account**.

The mechanics are unglamorous. A merchant that quotes an API call at $0.001 and settles in bitcoin has a price in bitcoin that changes with the bitcoin price. It can hedge the exposure with a forward, or it can convert at the moment of payment — and both are costs. The legacy note lists volatility as one of five crypto-micropayment challenges (its §3.7, line 190), and it is the only one that a *stablecoin* solves outright rather than improves. The other four it lists — user experience, regulatory uncertainty, tax complexity, merchant adoption — are all still present, in some form, in 2026: the off-ramp is still a KYC event (§3.2), every chain transfer can still be a taxable event in some jurisdictions, and merchant acceptance of stablecoins for retail is still thin.

The claim that stablecoins are the winning settlement asset for sub-cent payments is supported, at source, by exactly two statements, and they are both parties to the outcome:

- ✅ **The standard**: "Stablecoin payments are the primary use case." (x402.org FAQ, retrieved 2026-12-30)
- ✅ **The issuer**: Circle's product is a USDC (and EURC, and cirBTC) rail at **$0.000001** minimum granularity (circle.com/nanopayments and developers.circle.com/gateway/nanopayments, retrieved 2026-12-30)

And a third, weaker, from the coinbase documentation: "CDP has processed more than 100 million x402 payments across **Base and Solana**" ✅ (vendor page, retrieved 2026-12-30, no date given on the page for the count).

What is *not* established is the thing a business case needs: **the all-in cost per dollar settled**. Nothing retrieved in this pass states Circle's or Gateway's fee, the conversion spread, or the off-ramp cost for any jurisdiction. The Circle docs say "neither party pays per-transaction fees" for batched nanopayments ✅ — which is a statement about the *batch*, not about a monthly platform price, a mint/redeem spread, or the cost of turning USDC into SGD at the other end. Those are the boundary costs of §3.2, and the guide refuses to fill them in from memory. §15.2(d) uses an assumed per-settlement figure precisely because the vendor's own figures are absent.

### 7.2 Circle Gateway and Nanopayments

From **circle.com/nanopayments**, retrieved 2026-12-30 — headline "**Nanopayments for agents**", and the sentence the brief asked to quote:

> "Nanopayments, powered by **Circle Gateway**, enables **permissionless, programmable, and gas-free high-frequency USDC, EURC, and cirBTC agentic transactions**." ✅ (circle.com/nanopayments, retrieved 2026-12-30)

Other claims on the same page, all **vendor claims on the vendor's own page**:

| Claim | Status |
|---|---|
| "gas-free transfers as small as **$0.000001**" | ✅ page text — a **design** claim about minimum granularity; this is the single most concrete number on the page and it is 1,000× smaller than a $0.001 API call |
| "gas-free transfers mean the cost of a transaction will never exceed its value" | ✅ page text — note this is asserted for the *transfer*, and does not price the deposit, the withdrawal, or the fiat conversion |
| "Each transaction is verified instantly by Nanopayments" (sub-second experience) | ✅ page text |
| "Supports x402 and multichain interoperability" | ✅ page text |
| "Fund a USDC, EURC, or cirBTC balance and request payment. Sign it. Submit it. Verify it. Confirm it." | ✅ page text — the whole flow in one sentence, and it is a **balance** model: the buyer pre-funds a Gateway balance, which is a deposit (one on-chain transaction) |
| The process is "done in milliseconds"; the quote "The agentic economy will run on trust, speed, and scale…" — **Jeremy Allaire**, Co-Founder, CEO & Chairman | ✅ page text |

**cirBTC.** The brief asked specifically what cirBTC is. It is verified, from the page's own footnote, and the guide prints exactly what the footnote says rather than inferring more:

> "cirBTC is issued by **Circle International Bermuda Limited**, a Class F Digital Asset Business licensed and regulated by the **Bermuda Monetary Authority**. Circle Mint and related distribution services are provided by Circle Internet Financial, LLC, NMLS # 1201441." ✅ (circle.com/nanopayments footnote, retrieved 2026-12-30)

So cirBTC is a token issued by a Bermuda-licensed Circle entity, named alongside USDC and EURC as a settlement asset on the nanopayments rail ✅. **What it is *backed by* was not stated on the pages retrieved** and this guide does **not** assert that it is bitcoin-backed, despite the ticker. ⚠ That is a guess the ticker invites and the source does not support; it is recorded in §17.2.

**The Gateway entity disclosure** — the most important paragraph on the page for §13, and the one a landing page buries:

> "Gateway is software infrastructure provided by **Circle Technology Services, LLC** ('CTS'). **Gateway is non-custodial**; CTS does not hold, control, manage, or transfer user assets or act as a transfer agent, registrar, broker-dealer, investment adviser, or clearing agency. **Gateway is not a financial, payment, or advisory service** and has not been reviewed or approved by **NYDFS** or any other regulatory authority. … Source-chain burns are irreversible. **USDC only.** Eligibility and geographic restrictions apply. **Developers are responsible for their own compliance obligations.** CTS may modify or discontinue this feature at any time." ✅ (circle.com/nanopayments footer, retrieved 2026-12-30)

That paragraph does a lot of work. It is a **vendor disclaiming that it is the regulated party** — the rail is "software infrastructure", non-custodial, not a payment service, not approved by a regulator, and the developer carries the compliance obligation. For a bank this is the operative fact: **a non-custodial batched-netting rail moves the licensing question onto the bank**, and §13.1 and §16's question 1 are where that lands. Note the tension with the same page's "USDC only" in the footer against "USDC, EURC, and cirBTC" in the body — printed here rather than resolved, because the page says both ✅.

**From the developer documentation** (`developers.circle.com/gateway/nanopayments`, retrieved 2026-12-30) — this is where the design is actually described, and it is materially more informative than the marketing page:

> "Circle Gateway enables gas-free USDC nanopayments by **batching thousands of payments into a single onchain transaction**. Instead of settling each payment individually, buyers sign offchain authorizations and **Gateway settles net positions in bulk**, eliminating per-transaction gas costs and making sub-cent payments economically viable." ✅

> "Buyers sign payment authorizations **offchain at zero gas cost**. Gateway settles in bulk, so **neither party pays per-transaction fees**." ✅

> "Send as little as **$0.000001 USDC** per payment. Batched settlement keeps fees from exceeding the payment itself." ✅

> "Sellers receive payments in their **Gateway balance** and can withdraw to **any supported blockchain**." ✅

And the seven-step flow the documentation prints ✅, in one sequence: a buyer deposits USDC into a Gateway Wallet contract (a one-time on-chain transaction); requests a paid resource from a seller's API; the seller responds `402 Payment Required` with payment details; the buyer signs an **EIP-3009** payment authorization offchain at zero gas; retries the request with the signed authorization attached; the seller verifies the signature and serves the resource **immediately**; and Gateway "collects authorizations and **settles them in batches onchain**, crediting the seller's Gateway balance."

Plus the limitation already noted in §5.3: "Gateway Nanopayments and x402 batch settlement require **EOA signatures and do not support ERC-1271**" ✅.

### 7.3 The Design Move: a Deferred Netting Ledger Behind an API

§7.2's flow contains the whole design, and it is worth naming because it is the template every serious "blockchain micropayment" product has converged on — Circle's version, x402's facilitators, Tempo's MPP all share its shape:

> **Put a ledger in front of the chain. Record every call against that ledger exactly, immediately, and off-chain. Settle the net of the ledger on-chain at intervals, in bulk. Make the API payer's copy of the ledger the authoritative per-call accounting record, and make the on-chain settlement the periodic proof.**

This is not a blockchain idea — it is a **netting arrangement with a cryptographic authorisation step**, which is what correspondent banking has done for decades and what a card scheme does nightly. What the chain adds is (i) a bearer settlement asset that settles whenever the batch runs, including on a weekend, and (ii) a signature (EIP-3009's, per the docs) that makes the authorisation non-repudiable per call rather than per invoice.

**The arithmetic of the interval.** Take the Cymbal case in §15 — 40,000,000 calls per month at $0.001. Thirty days is 2,592,000 seconds. If the batch runs every *I* seconds, the network sees `2,592,000 / I` settlements per month, and the cost is the number of settlements times the cost per settlement. Using an **assumed** per-settlement on-chain cost of **$0.005** (labelled assumed for illustration — no L2 fee was verified this pass, §5.4) and the per-call price of $0.001:

| Batch interval | Settlements / month | Cost / month at assumed $0.005 per settlement | Implied fee per call | Calls per batch | **Value settled per batch** (accrual = exposure) |
|---|---|---|---|---|---|
| **1 second** | 2,592,000 | $12,960 | $0.000324 (3.24 × 10⁻⁴) | 15.4 | **$0.0154** |
| **10 seconds** | 259,200 | $1,296 | $0.0000324 | 154.3 | **$0.154** |
| **1 minute** | 43,200 | $216 | $0.0000054 | 925.9 | **$0.93** |
| **10 minutes** | 4,320 | $21.60 | $0.00000054 | 9,259.3 | **$9.26** |
| **1 hour** | 720 | $3.60 | $0.00000009 | 55,555.6 | **$55.56** |
| **1 day** | 30 | $0.15 | $0.0000000037 | 1,333,333 | **$1,333.33** |

Reading the table (all columns derived in this pass; the $0.005 input is assumed):

- **The cost column is not the constraint.** Even at one-second batching, $12,960 on $40,000 of revenue is 32% — bad — but at one minute it is $216 (0.54%) and at ten minutes it is $21.60 (0.054%). The *fee* problem is solved by any interval longer than about a minute at this volume.
- **The exposure column is the constraint.** The value that has been earned and authorised but not yet settled is the amount the seller is carrying as unsecured credit to the buyer. At ten-minute batching it is **$9.26 per batch** — trivially small, and the reason ten minutes is the natural default. At one-day batching it is **$1,333** per day per client, which is fine for a known corporate and absurd for an anonymous agent.
- **The interval is therefore a credit decision, not a cost decision.** Choose the interval from the counterparty's credit standing: an unfunded agent with a $5 balance should be batched at seconds or pre-funded; a treasury-approved corporate client can be batched daily. This is the sentence that turns §7.3 into §12 and §15.

One further property the flow makes explicit and that is easy to miss: **step 6 serves the resource before settlement**. The seller verifies a signature and delivers. The seller is therefore extending credit for the interval *and* relying on Gateway to collect — the documentation's phrase is that Gateway "collects authorizations and settles them in batches" ✅. Whether an unsettled authorisation can fail (insufficient balance at settlement, a reverted batch) is **not** addressed on the pages retrieved, and it is a question a bank's counterparty-risk review should ask before it relies on this rail for anything material. ⚠ Recorded in §16, question 6, and §17.2.

---

## 8. The Provider Landscape

### 8.1 The Four Categories

The providers differ less in technology than in **who holds the money and who carries the licence**. Four categories, plus the issuer's own rail:

1. **Custodial processor** — you send invoices; it receives the asset, converts, settles to your bank account. It holds funds, at least transiently. OpenNode is the archetype.
2. **Self-hosted software** — you run it; it never holds your funds; you hold the keys, the funds and the node. BTCPay Server is the archetype, and it is also a case for `open_source_payment_systems_guide.md`.
3. **Wallet / SDK / node tooling** — the software layer a payer or operator uses: LND, Lightning Terminal, LDK, BTCPay's wallet. Nothing financial is outsourced; everything operational is your problem.
4. **Protocol layer** — a standard, not a company: x402 (now under a foundation), Interledger/Open Payments (under a foundation), Tempo's MPP (a vendor's protocol). **The issuer's own rail** — Circle Gateway/nanopayments, where the settlement asset's issuer also operates the batched-settlement layer and disclaims being a payment service (§7.2).

The distinction between 1 and 4/5 is the one that changes a bank's answer. A protocol has no licencee and no balance sheet; a processor does. A rail operated by the issuer is a **single-counterparty arrangement** with the issuer of the money — which is a concentration question as much as a licensing one.

### 8.2 The Provider Table

"What it charges **if published**" is strictly what was retrieved on 2026-12-30. Where a vendor does not publish a figure on the page retrieved, the cell says so.

| Provider | Category | What it is (page text) | Who operates it | Who holds the funds | Licence to touch money | The exit |
|---|---|---|---|---|---|---|
| **OpenNode** | Custodial processor | "lightning-fast, low-cost bitcoin payments and payouts for your business", via "API, ecommerce plugins, or hosted payment pages"; "instant (Lightning Network) or near instant (on-chain) final settlement"; **automatic conversion** to local currency ✅ (opennode.com, retrieved 2026-12-30) | OpenNode (company) | **OpenNode, at least transiently** — it offers settlement and conversion, so it touches the funds and is the regulated party in the flow ⚠ (the page does not say **which** licence; not verified) | ⚠ **not stated on the page retrieved**; the page points to a Pricing page and to Terms & Conditions, neither fetched | ⚠ Not established on the page: a processor relationship typically does not export flows. Page links an API and integrations; no portability claim. Treat as **hosted, not portable** until the terms are read |
| **OpenNode fees** | — | **No fee figure appears on the homepage retrieved.** "Pricing" is a link (`opennode.com/pricing/`) ✅ (link present) / ⚠ (figure not retrieved) | | | | **The legacy note's "1% flat per transaction" (line 235) is therefore unverified this pass** ⚠ |
| **BTCPay Server** | Self-hosted software | "a self-hosted, open-source cryptocurrency payment processor. It's secure, private, censorship-resistant, and free"; "Start Accepting Bitcoin Payments With **0% Fees & No Third-party**" ✅ (btcpayserver.org, retrieved 2026-12-30) | **The operator who runs it** — "Launch a server in a cloud, your own hardware device, or use an existing host"; a "shared server" option exists ✅ | **You do** — "Funds arrive directly to your connected wallet"; built-in wallet with hardware-wallet support ✅ | **None attaches to the software.** You are the party receiving; the licensing analysis of §13 applies to your own activity, not to BTCPay ✅ (no licence claimed on the page) | **Total** — you hold the node, the keys, the data and the invoice history; there is nothing to export from a vendor ✅ |
| **BTCPay Server licence note** | — | The site footer reads "**Content** Released under MIT license" ✅ — that is a statement about the **website content**, not the software | | | | ⚠ **The software licence for BTCPay Server was not verified this pass** (no repository licence file fetched); the legacy note's "self-hosted, open-source" is confirmed by the page, the specific licence is not |
| **Lightning Labs** | Wallet / SDK / node tooling (+ non-custodial services) | "We also offer a series of verifiable, **non-custodial** Lightning-based financial services"; **LND**; **Lightning Terminal** — "a simple web UI for node operators to improve the quality and liquidity of their node" ✅ (lightning.engineering, retrieved 2026-12-30; thin page, 2,257 chars, §4.5) | Lightning Labs | For LND/Terminal, **you** — non-custodial by the vendor's own description ✅ | ⚠ Not stated; the page claims non-custodial services, which invites the question of which services are custodial (none described on the page retrieved) | **High** for the software: LND is open source, the node is yours ✅; the "services" have no exit documented on the page retrieved ⚠ |
| **x402** | Protocol | "an **open, neutral standard** for internet-native payments"; "built-in to existing HTTP requests"; "**Zero protocol fees** — x402 is free for the customer and the merchant—just pay nominal payment network fees"; "a neutral standard, not tied to any specific network" ✅ (x402.org, retrieved 2026-12-30) | A foundation, not a company: page carries the **Linux Foundation Projects** banner, a link to "Read x402 Foundation Announcement", and the footer "x402 a Series of LF Projects, LLC" ✅ | **Nobody** — it is a standard. Funds move on whatever chain/asset the scheme names (§9) | **None** — a standards body does not take deposits ✅ | **Highest** — the spec is public and the codebase is on GitHub (`github.com/x402-foundation/x402`, linked) ✅ |
| **Interledger / Open Payments** | Protocol (foundation) | "We steward open standards and build infrastructure so financial systems can connect once, and integrate with many"; "The Interledger Protocol and Open Payments are stewarded by a foundation with **no commercial stake** in either. We have **no fees, no investors**, and no business model that benefits from closing what was built openly." ✅ (interledger.org, retrieved 2026-12-30) | Interledger Foundation | **Nobody** — standards; the funds sit at the participating institutions | **None** at the protocol level ✅ | **Highest** — open specs, and the foundation publishes separately that its grants total "$21M+", "270+ projects worldwide", "40+ countries with active tech", "1,000+ students skilled" ✅ (page counters, retrieved 2026-12-30; undated ⚠) |
| **Tempo** | Protocol + chain + platform (a vendor's own) | "a purpose-built **blockchain for stablecoin financial products**"; "Move money at internet speed"; products named on the page: **Routes**, **Zones** (privacy), **Earn**, **MPP**, **Mercator** ✅ (tempo.xyz, retrieved 2026-12-30) | Tempo (commercial) | ⚠ Not stated on the pages retrieved. Tempo is a chain, so the funds sit in on-chain addresses; the identity and licensing of whoever operates the product surfaces (MPP, Routes, Zones) is **not** stated in the pages retrieved | ⚠ Not stated | ⚠ Not stated; the chain is a chain (addresses are portable by construction) but the product surfaces (`api.tempo.xyz`, the console) are not documented as portable; the docs index lists "Open source on GitHub" (`github.com/tempoxyz`) ✅ |
| **Circle Gateway / Nanopayments** | The issuer's own rail | "Nanopayments, powered by Circle Gateway…"; and the footer's disclosure that Gateway is "software infrastructure provided by Circle Technology Services, LLC", **non-custodial**, "not a financial, payment, or advisory service", not approved by NYDFS ✅ (§7.2) | Circle Technology Services, LLC (Gateway) / Circle International Financial, LLC (Circle Mint); USDC & EURC issued by "regulated affiliates of Circle" with a licence list at circle.com/legal/licenses ✅; cirBTC issued by Circle International Bermuda Limited (Class F, Bermuda Monetary Authority) ✅ | **Non-custodial** per the disclosure ✅ — but the buyer's funds sit in a **Gateway Wallet contract** (docs, step 1) ✅, which is a pooled contract balance; who bears a contract failure is not addressed ⚠ | **Disclaimed**: "not a financial, payment, or advisory service … Developers are responsible for their own compliance obligations" ✅ | ⚠ Withdrawal is to "any supported blockchain" from a Gateway balance ✅; whether the **per-call ledger** (the thing an auditor would want) is exportable is not stated ⚠ |

### 8.3 What Each Vendor's Own Page Is Worth

Every row of §8.2 rests, for most of its substance, on a **vendor page retrieved on one day**. Three distinctions the guide keeps: a vendor's own page is **authoritative for what the vendor sells and for the vendor's own disclosures** (the Circle footer, BTCPay's "0% fees & no third-party", x402's "zero protocol fees") — statements the vendor can be held to, useful precisely because they are self-limiting; it is **not evidence for a fee, a partnership or a market statistic the vendor benefits from** (Tempo's "$90+ billion" and its logos are marketing, and the legacy note's OpenNode "1%" is a case where a third-party note asserted a fee the vendor's page does not print); and where the landing page and the developer documentation differ in specificity, **the documentation is the better source and the disagreement is a finding** — §5.3's ERC-1271 limitation, §7.2's "USDC only" against "USDC, EURC, and cirBTC", and the Gateway "not a financial, payment, or advisory service" sentence were all found in documentation or in a footer, not in the hero copy.

---

## 9. x402 and the HTTP 402 Revival

### 9.1 The Spec, and the Foundation

**x402** is a protocol that uses the HTTP status code `402 Payment Required` as the negotiate-and-pay step for a web resource. From **x402.org**, retrieved 2026-12-30, the page's own words:

> "x402 is an **open, neutral standard for internet-native payments**. It absolves the Internet's original sin by natively making payments possible between clients and servers, creating win-win economies that empower agentic payments at scale." ✅

Four properties the same page asserts, worth separating because they are claims about *governance* rather than performance ✅:

- "**HTTP-Native** — x402 is built-in to existing HTTP requests, with no additional communication required."
- "**Zero protocol fees** — x402 is free for the customer and the merchant—just pay nominal payment network fees."
- "**Zero friction** — No accounts or personal information needed."
- "**Zero centralization** — Anyone on the internet can build on or extend x402"; and "x402 is a neutral standard, not tied to any specific network."

**Governance, verified.** Two independent marks on the page retrieved establish the foundation relationship, with a third (the GitHub repository) named within them:

1. The page carries a **Linux Foundation Projects** banner image linking to `linuxfoundation.org/projects`.
2. The page carries a link labelled "**Read x402 Foundation Announcement**" whose destination URL is `x402.org/linux-fundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications/` — i.e. the announcement the site links to is of the **operational launch of the x402 Foundation**, to standardise internet-native payments for AI agents and applications — and the footer reads "Copyright © x402 a **Series of LF Projects, LLC**", with a link to `lfprojects.org` for project policies, GitHub at `github.com/x402-foundation/x402`. ✅

**What is *not* verified: the foundation's launch date.** The announcement headline is inferable from the link's URL slug; the **date on which the foundation launched is not present in the cached page text** and the announcement itself was not fetched. ⚠ **Any date for the x402 Foundation's operational launch is unverified in this pass.** What can be dated is: the page as retrieved (2026-12-30) shows the Foundation as live, with a conference scheduled, and the phrase "operational launch" in the announcement link. The predecessor provenance — x402 originating at Coinbase, which the Coinbase Developer Platform documentation's hosting of the x402 docs corroborates ✅ — is consistent with a project being contributed to a foundation, but the *transfer* itself is not described on the pages retrieved. ⚠

### 9.2 How the Flow Works

Two sources give the flow: the standard's own page and Coinbase's developer documentation. They agree.

**The server side** (x402.org, code sample) ✅:

```js
app.use(paymentMiddleware({
  "GET /weather": {
    accepts: [...], // As many networks / schemes as you want to support
    description: "Weather data", // What your endpoint does
  },
}));
```

with the page's explanation: "That's it. Add one line of code to require payment for each incoming request. **If a request arrives without payment, the server responds with HTTP 402, prompting the client to pay and retry**." ✅

**The buyer side.** x402.org's own "new way" sequence ✅:

1. "AI agent sends HTTP request and receives **402: Payment Required**" — "No account setup, instant onboarding".
2. "AI agent pays instantly with **stablecoins**" — "No signups or approvals required".
3. "API access granted" — "No API key management and related security risks".

**The settle side.** This is where x402 stops being self-contained and borrows the design of §7.3. From Coinbase's documentation ✅: x402 "turns an API or digital service into a paid resource. A buyer sees the price, pays, and gets access without leaving the request flow. There is no checkout page, card form, or signup flow." A **facilitator** does the settlement: "The CDP Facilitator **verifies and settles payments**", and "Sellers receive at any address they control — including CDP custodial wallets, Coinbase Business, Prime, or a self-custody wallet — and buyers can pay from a CDP wallet or another signer." ✅

Note the architectural fact that the Coinbase documentation makes plain and the standard's page does not: **the protocol is silent; the facilitator is a business.** The "verify and settle" step is performed by an operator (CDP Facilitator, or Circle's Gateway in §7.2's flow, or a self-run facilitator). That is where the fee, the licence, the custody question and the batching interval all live. A bank adopting x402 is adopting **the facilitator arrangement** far more than it is adopting the header format.

### 9.3 The Stablecoin Dependency

x402 is asset-agnostic by assertion and stablecoin-dependent in practice. Both halves are on the page ✅:

- "x402 is **blockchain-agnostic** and supports all EVM-compatible chains, Solana, and more. **Stablecoin payments are the primary use case.** x402 is also **extensible to traditional payment methods**." ✅ (FAQ)
- "x402 is a neutral standard, not tied to any specific network." ✅

Read carefully, the FAQ contains a limitation inside a boast: the standard supports "all EVM-compatible chains, **Solana**" — which, on the evidence of §6.1, is two families rather than the universe, and the two families' fee models are not verified in this repository. And "extensible to traditional payment methods" is an aspiration stated without a scheme, a rail or a scheme rule; the guide records it as the page's claim and notes that **no traditional-payment x402 scheme was verified** ⚠.

The dependency is therefore: the standard's primary use case is a stablecoin; the stablecoin has an issuer who may also be the batched-settlement layer (§7.2); the facilitator may be the same group again. **The "zero centralization" claim on the standard's page and the "one group issues the asset and batches the settlement" structure of the reference implementation are in tension** — and the tension is not evidence of bad faith, it is evidence that the standard solves a different problem (the API-level negotiation) from the one that determines cost, licence and custody. §14 prints both readings.

### 9.4 The Agent as Buyer

x402's argument for why 2026 differs from 2024 is that the buyer is no longer a person. The evidence at source:

- ✅ x402.org's "why the old way fails" list: "Create account with new API provider — time consuming setup"; "Add payment method — **KYC required**, delaying access and requiring approval"; "Buy credits or subscription — prepaid commitment → overpay or run out of funds"; "Manage API key — security risk"; "Make payment — slow transactions, chargebacks, fees". Its claimed alternative: no account, no API key, payment per request.
- ✅ Coinbase's docs: "Whether the buyer is a human or a machine, x402 covers both: a user unlocking premium content, a backend consuming metered data, or **an agent purchasing a tool call mid-task**." And a dedicated "Agentic Accounts" path: "Give your own agent an account it can use to pay for x402 services."
- ✅ The standards page's purpose sentence names it directly: "empower **agentic payments** at scale", and the Foundation's announced scope is "internet-native payments **for AI agents and applications**" (from the announcement link's slug).

The economic argument is the one §2.4 anticipated: an agent purchasing a tool call mid-task has **no mechanism** to accept a monthly invoice for $0.0004, and no capacity to work through a 30-day payment term. It must pay per call or be denied the call. That is a buyer for whom the fee floor is a hard constraint rather than an inconvenience — and it is the only buyer in the guide for whom that is true, since a human buying 40 million API calls is a business that can sign a contract.

### 9.5 Honest Status as of This Pass

The guide separates what is **shipped and evidenced**, what is **claimed by a party with an interest**, and what is **announced**:

| Status | Item | Source |
|---|---|---|
| ✅ **Exists at stated volume, per the operators' own reports** | "CDP has processed **more than 100 million x402 payments** across Base and Solana"; "production-ready and has processed **millions of transactions** … **audited for security**"; a **foundation** exists (LF Projects footer, banner, announcement link); the **documentation is real and technical** (seller and buyer quickstarts, agentic accounts, facilitator, "how it works") | docs.cdp.coinbase.com/x402 and x402.org, retrieved 2026-12-30 — **vendor pages, no date on the counts; the audit report was not retrieved** |
| ✅ **A conference is scheduled** | "**x402{payload} North America 2027** — February 8 – 9, 2027 · San Francisco, CA · #x402payload", "the inaugural gathering of the global x402 community" | x402.org, retrieved 2026-12-30 — **a conference, not a product milestone** |
| ⚠ **Foundation launch date** | Not captured | §9.1 |
| ⚠ **Independent adoption evidence** | None in this pass. The named deployments are Coinbase's (CDP), Circle's (Gateway supports x402) and Lightning Labs' `pi402` headline (Nov 2026). Adyen's own claim to have "joined the x402 Foundation and Open Standard" is recorded in **adyen_guide.md line 362** as company-reported | ⚠ |

The honest summary: **x402 is the best-documented protocol in this category, its supporting cast is the issuer of the money and the largest crypto exchange's developer platform, its volume figures are the operators' own, and its independent adoption is not evidenced.** That is a real thing and a modest thing at the same time.

---

## 10. Interledger, Open Payments and Web Monetization

### 10.1 The Older, Non-Blockchain Answer

Interledger is the earlier attempt at the shape §9 describes: a protocol for moving value between ledgers that do not trust each other, with the amounts small and the per-payment overhead assumed negligible. It is **older than the current revival** and it is **not a blockchain** — it is a routing and settlement-agreement layer that can span banks, mobile-money operators and chains without requiring a shared ledger.

**What this pass could verify.**

- ✅ The **Interledger Foundation** exists and states its programme on `interledger.org` (retrieved 2026-12-30): "We build open infrastructure, fund the people implementing it, and **collaborate with regulators and institutions** to make open financial systems work in the real world"; "We steward **open standards** and build infrastructure so financial systems can connect once, and integrate with many"; the standards are stewarded by "a foundation with no commercial stake in either. We have **no fees, no investors**, and no business model that benefits from closing what was built openly."
- ✅ **Scale, self-reported and undated:** the page's counters read "$21 **M+** In Grants", "**270+** Projects worldwide", "**40+** Countries with active tech", "**1,000+** Students skilled" ✅ (page text, retrieved 2026-12-30). ⚠ The counters carry no "as of" date and no methodology; they are the foundation's own. (The legacy note's "$21M+ invested across 40 countries as of 2025", line 282, is consistent with the page; the page itself does not date it.)
- ✅ **Partner logos** are displayed "In partnership with" — including Ripple, Mojaloop, the Open Wallet Foundation, W3C, the Social Web Foundation, three universities, and others ✅ (image alt text, retrieved 2026-12-30). As everywhere in this guide, **a logo is a logo**, not a verified partnership with verified scope.
- ❌ **Wikipedia has no Interledger article.** The URL `en.wikipedia.org/wiki/Interledger` retrieved on 2026-12-30 returned the page "**Wikipedia does not have an article with this exact name**" ✅ (verified absence). The brief anticipated a Wikipedia article as a source; there is none, which is itself a data point about the subject's encyclopaedic footprint.

**What this pass could NOT verify: the protocol mechanics.** The three-mechanism description that a practitioner would expect — **ILP packets** (the packetised value transfer — prepare/fulfil/reject), **connectors** (routers that quote and forward, holding liquidity), and **settlement agents** (the parties that settle the net position between connectors on the underlying ledger) — **is not described on the foundation's homepage retrieved, and no specification, RFC or technical overview page was fetched.** ⚠ The guide records those mechanisms as **background that this pass did not verify at source**. The legacy note asserts the protocol stack as "Interledger Protocol (ILP) + SPSP + STREAM" and describes STREAM as "continuous payment streaming" (lines 276–280) — an unverified secondary source, flagged. Any bank document that describes ILP packet flows in detail should cite the specification, not this guide.

### 10.2 Open Payments and Web Monetization

**Open Payments** is the API standard sitting on top. From **openpayments.dev**, retrieved 2026-12-30 — the page is a **stub of 434 characters**, and this is the one sentence on it:

> "Open Payments is an **open API standard that can be implemented by financial service providers** to facilitate interoperability in the setup and completion of payments for different use cases." ✅ (openpayments.dev homepage, retrieved 2026-12-30; the page links to docs at `/overview/getting-started/` and to a GitHub repository, `github.com/interledger/open-payments`)

That is all the homepage says. The brief's warning was correct — **the homepage is a stub**; the substance had to come from the foundation's site (§10.1). The sentence is nevertheless the most precise description of the product in this whole section: it is an **API standard implemented by providers**, i.e. a specification of the interface between a wallet-holder and a financial service provider — a **wallet address and an authorisation grant**, in the shape of an OAuth-like flow, but the flow itself was not retrieved ⚠.

**Web Monetization** is the browser-side standard. From **webmonetization.org**, retrieved 2026-12-30:

- "Web Monetization connects publishers, creators and their audiences, turning engagement into revenue." ✅
- "Support can take many forms: from a one-time contribution to a continuous, **pay-as-you-browse** model." ✅
- "Built as a growing, open protocol **web standard proposal**, Web Monetization enables real-time wallet-to-wallet transfers through its free-to-use, frictionless model." ✅
- "The Web Monetization standard proposal is **actively stewarded by the Interledger Foundation**. The **Web Monetization extension** and the tools for publishers, supporters and developers are led by the community. The extension serves as a **wallet-agnostic browser extension** that allows users to support web monetized sites while **the native browser implementation continues to be developed**." ✅
- **Compatible wallets: one is listed** — GateHub ✅ — with an invitation to "Add them by creating a PR" at `github.com/WICG/webmonetization` ✅.

The last two bullets are the most informative facts on the page. The standard is **not** a native browser capability yet ("the native browser implementation continues to be developed") ✅, and the implementation path is **a browser extension with a listed wallet** ✅.

### 10.3 Why It Stayed Niche — What the Sources Do and Do Not Say

**The sources retrieved do not state a reason for Interledger's or Web Monetization's limited adoption.** The foundation's homepage does not discuss why adoption has been slow; the Web Monetization page does not; there is no Wikipedia article to summarise a reception section. Neither does the legacy note offer a sourced explanation — it asserts "Coil shut down in 2024" (line 274) and "Coil shut down in 2024" again under "Current state" (line 282), which is **unverified this pass** ⚠ (Coil was not fetched, and no primary source for the shutdown was retrieved).

Rather than assert a cause, the guide offers **three design observations**, each a fact about the pages retrieved with an inference drawn from it — labelled as an inference:

1. **The client is a browser extension** ("the extension serves as wallet-agnostic browser extension … the native browser implementation continues to be developed" ✅). Adoption therefore requires a user to install software, and a publisher to embed a payment pointer — a two-sided install neither side does for a tenth of a cent per page view. *Observation, not a sourced cause.*
2. **The steward has "no fees, no investors" and a grant budget** ✅. That is a strength for neutrality and a weakness for adoption: there is no operator whose revenue grows when a merchant adopts it, which is precisely the agent that drove card, instant-rail and stablecoin adoption; and **one compatible wallet is listed** ✅ — a payment standard with a single implementation path is a standard in name until a second exists. *Observation.* **The micropayment unit is time/engagement, not a call or a deliverable** — "pay-as-you-browse", "the moment someone engages", "in real time" ✅, against §9's model where the unit is a request that returns a value. An engagement-second is a metric a publisher cannot dispute with a user, and a buyer cannot condition on a delivered result — and §14.2's "programmability" argument turns precisely on that difference. *Observation.*

**Why this matters for the thesis.** Interledger is the control experiment. It had the near-zero-marginal-cost claim, a neutral foundation, a competent spec, a decade of effort — and it did not become the rail for machine payments. The reason the 2025–26 wave looks different is not that the idea is new. It is that the **buyer** is different (a script that must pay per call) and the **asset** is different (a dollar stablecoin, §7.1). If the same idea failed with a browser and a volatile asset and is now being tried again with an agent and a stablecoin, then the thesis in §1.3 is *testable*: the variable that changed is the buyer and the unit of account, not the fee. That is a stronger form of the argument than "the fees went to zero".

---

## 11. Machine Payments and the Agentic Turn

### 11.1 Tempo

**Tempo** is a commercial chain and platform positioned at exactly the machine-payment use case. From **tempo.xyz**, retrieved 2026-12-30 ✅:

- "**Move money at internet speed**" — "**Tempo is a purpose-built blockchain for stablecoin financial products.**"
- Scale claims, all **vendor claims on the vendor's own page** ✅: "Annualized stablecoin payment volume on Tempo — **$90+ billion**"; "Stablecoins and tokenized asset value on Tempo — **$1+ billion**"; "Available through on and offramps on Tempo — **95 currencies**". ⚠ **These are self-reported, undated on the page, and unaudited in this pass.**
- The customer-story rail on the page names DoorDash ("pays its merchants instantly with stablecoins on Tempo"), Deel ("lets contractors in 80+ countries get paid"), Stripe ("helps businesses across 100+ countries hold and spend money"), Meow, and Felix ("powers 5% of all US to Mexico remittances with stablecoins") ✅ (headline text on Tempo's page). ⚠ **All are Tempo's own customer stories.**

**The partner logo strip.** The page displays a strip of partner logos: **Coupang, Deel, DoorDash, Fifth Third, MoneyGram, Shopify, SoFi, Standard Chartered, Stripe, UBS, Visa** ✅ (image files under `/content/partners/`, retrieved 2026-12-30). **These are logos on a vendor page and nothing more.** The guide states them as logos. It does **not** state them as verified partnerships, does not state their scope, and does not state that any of these institutions has signed an agreement, integrated, or is in production. Several of the names (Standard Chartered, UBS, Visa) are the exact names a bank reader will over-read; the guide deliberately lists them in one flat sentence with the word "logos" attached.

**One quotation that is stronger than a logo**, and it is still vendor-page evidence: the page carries an attributed quote, "**Tempo is now Stripe's default blockchain for new features.**" — **Patrick Collison, CEO, Stripe** ✅ (quoted on tempo.xyz, retrieved 2026-12-30). That is a statement by a named executive, reproduced on the vendor's page, linked to a Stripe case study on the same site. It is **a quotation on a vendor page** ⚠ — not a Stripe press release, and not verified against Stripe's own material (no Stripe page was fetched; `docs.stripe.com/payments/machine-payments` returned 404, §17.2).

**Tempo's product surfaces** ✅ (tempo.xyz and tempo.xyz/docs, retrieved 2026-12-30): **Routes** ("Move stablecoins across chains and currencies in a single API", with "Accept Deposits — give each sender a deposit address on another network and track delivery to Tempo"); **Zones** ("Keep your business and customers payments private while using the best features of Tempo", documented as "Lock stablecoins in a Zone portal and confirm the private credit"); **Earn** ("Earn up to 7% APY on stablecoins…", a vendor claim ✅, a yield claim ⚠); **MPP**; **Mercator**, described as "A discovery layer and tool-router for agentic workflows" ✅. The docs also show an agent-facing surface: a **Tempo MCP server** and a console with API keys, SDKs for TypeScript, Rust, Go, Python, Foundry, and a CLI ✅ — and the docs' own instruction to coding agents is to read the Markdown pages rather than the rendered site ("add .md to any tempo.com URL, and never open the rendered pages") ✅, a detail that says something about who Tempo expects its developer to be.

### 11.2 MPP, and the Acronym Question

The brief flagged "the MPP acronym" as terminology to be careful with. The pass resolved it at source, and the source is the vendor:

> "**MPP** — A protocol for machine payments that gives agents the ability to pay for API services." ✅ (tempo.xyz, retrieved 2026-12-30; the entry links out to `mpp.dev`)

And the documentation's own framing ✅: "**MPP — Charge for Your API** — Get paid per request, per session, or streamed", and "**MPP — Pay for an API** — Pay for a request from an app, an agent, or the CLI." (tempo.xyz/docs, retrieved 2026-12-30)

So, precisely:

- **MPP = "machine payments protocol"**, spelled out on Tempo's page as "a protocol for machine payments" ✅. The acronym itself is Tempo's; the expansion follows the page's own words.
- **It is a protocol in the vendor's own description** ✅ — not merely an internal product name.
- **It is not, in the pages retrieved, a standards-body standard.** `mpp.dev` is linked but **was not fetched**, and no foundation, no governance page, and no independent specification were retrieved. ⚠ So: **a protocol announced by one commercial vendor, with a dedicated site not read in this pass.** Compare x402, which has a Linux Foundation banner and an LF Projects footer on its own homepage ✅ (§9.1).
- **It is the acronym as used in this guide's dispatch** — the brief used "the MPP acronym" without expansion, and this pass supplies the expansion from Tempo's page rather than from an assumption.

### 11.3 AP2

**AP2 was not verified in this pass.** `ap2.dev` could not be retrieved (the scraper failed on both engine paths, 2026-12-30); no other primary source for it was fetched; and no document in the retrieved corpus names it. ⚠ **The guide therefore records AP2 as unverified and does not describe its design, its governance, its participants or its relationship to x402.** This is a gap, not a judgement: it is named in the brief as a candidate standard for this section, and a bank evaluating the space should check it directly. Recorded in §17.2.

### 11.4 The Join to the Agentic Guides

Everything in §9–§11 is a payment mechanism. What makes it *agentic* is a different set of properties, and they are the properties this repository already has guides for.

**The payer is a script.** Both x402.org ("AI agent sends HTTP request and receives 402") ✅ and Coinbase's docs ("an agent purchasing a tool call mid-task") ✅ make the same point: the buyer is code with a budget and no signature authority in the human sense. A script cannot sign a contract, cannot be invoiced, cannot approve a variance, and cannot be relied on to stop. Two consequences follow, and they are both in the repo already:

1. **Authorisation at runtime, not at onboarding.** A card-on-file is authorised once and then charged repeatedly; an agent payment is authorised per call and must be bounded per call, per period, and per counterparty. Tempo's documentation surfaces exactly these controls: "**Set Permissions & Limits** — Limit what an access key spends, which calls it makes, and when it expires" and "**Collect Owner Approvals** — Require two or more owners to approve a payment from one account" ✅ (tempo.xyz/docs, retrieved 2026-12-30). That is runtime governance implemented on a vendor rail; the governance framework for it — MAS's runtime-governance framing for agentic finance — is owned by **[safr_guide.md](safr_guide.md)**, and this guide does not re-derive it. Read the two together: SAFR for who authorises what at runtime, this section for the rail that executes it.
2. **The authorisation must be recorded, per call, in a form an auditor accepts.** This is the boundary cost of §3.2 that no fee schedule shows. A per-call signature (EIP-3009, §5.3) is a *cryptographic* record of authorisation; it is not yet an *accounting* record. §13.5 is where the two have to be reconciled, and §16 question 7 is the checklist version. And the counterparty risk is unbounded by relationship: a human counterparty is a customer with a KYB file, while an agent may be a script holding a $5 Gateway balance operated by nobody the bank has met — which §12.3 and §14.1 make the strongest argument against the category.

**The join, in one line:** the payment rail decides *whether the money arrives*; the agentic-governance layer decides *whether this call was authorised to happen*. A bank that builds only the first has built a faster way to lose money on a script's mistake.

### 11.5 Protocols Versus Products

| Thing | Is it a protocol, a product, or both? | Governance | Verified |
|---|---|---|---|
| **x402** | **Protocol** (spec + reference middleware), with **products** built on it by Coinbase (CDP Facilitator, CDP SDK, Agentic Accounts), Circle (Gateway nanopayments) and others | **Foundation** — LF Projects footer, Linux Foundation banner, announcement link ✅; launch date ⚠ | ✅ |
| **Interledger / Open Payments** | **Protocols**; the foundation builds "infrastructure" too | **Foundation** — "no fees, no investors", stewards the standards ✅ | ✅ structure; mechanics ⚠ |
| **Web Monetization** | **Protocol** (a "web standard proposal") + a **product** (the community-led browser extension) | Stewarded by the Interledger Foundation ✅; community-led implementation, PRs to `WICG/webmonetization` ✅ | ✅ |
| **MPP; Tempo** | **MPP** a **protocol** per the vendor's own description; **Tempo** a **product and platform** (chain, Routes, Zones, Earn, MPP, Mercator) | **Vendor** (Tempo) for both, with a separate site `mpp.dev` not fetched ⚠ | ✅ description; spec ⚠ |
| **Circle Gateway / Nanopayments** | **Product** (a batched-settlement rail for an issuer's own assets) | Vendor (Circle Technology Services, LLC) ✅ | ✅ |
| **Lightning / Lightning Labs products; BTCPay Server; OpenNode** | **Protocol** (Lightning, open source, three implementations) + **products** (LND, Terminal, non-custodial services); **BTCPay Server** a **product** (self-hosted software, open source ✅); **OpenNode** a **product** (hosted processor) | Open source for the first two; vendor for the third ✅ | ✅ (BTCPay licence ⚠; OpenNode fees ⚠) |
| **AP2** | Unknown | Unknown | ⚠ not verified |

The pattern in the table is the interesting general fact: **the protocols are the ones under foundations, and the products are the ones that batch, hold, convert and take the fee.** A bank's procurement decision is about §8's products; its architecture decision is about §9–§10's protocols. Buying the protocol does not buy the rail; buying the rail does not buy neutrality.

---

## 12. The Economics of an Actual Deployment

### 12.1 Batching, and Why Fixed Fees Cancel Out

This is the guide's central piece of arithmetic and it produces a result most readers do not expect.

Let a rail charge **F** per settlement (a fixed component), **v** a percentage of the amount (a variable component), and let a payment be of amount **A**. Let **B** be the boundary cost per settlement — the on-chain open/close amortised, the bridge fee, the deposit amortised over the deployment. Let **G** be what it costs to raise one aggregated invoice (issuing it, reconciling it, collecting it — a real cost, and usually an internal one rather than a fee).

Over **N** payments:

```
Per-call settlement:   cost = N × (F + B) + v × N × A
Aggregated (one invoice, one settlement):  cost = (F + B) + G + v × N × A
```

Aggregation is cheaper when:

```
(F + B) + G  <  N × (F + B)
        ⇒      N  >  1 + G / (F + B)          ← call this N*
```

Two consequences, and each one inverts a common intuition:

1. **The amount A cancels.** The percentage fee `v × N × A` appears on both sides, identically. **A percentage fee is not a reason to aggregate**, at any amount. The fixed component is the only fee term that argues for batching, and it argues in terms of the **count** of items, not the size.
2. **The threshold is a count of payments per settlement, not an amount.** So "the amount below which aggregation wins" — the column a procurement business case typically wants — is, for a purely fixed-fee rail, a column with **no answer**: aggregation wins for *every* amount when N exceeds N*, and per-call wins for *every* amount below it. §15.3 states this for four rails with numbers, and it is the reason the brief's requested column is answered as "no amount threshold; the count threshold is N*" plus the two things that do bind in amount. **The larger the boundary cost, the fewer calls you need before aggregation wins.** `N*` falls as `(F + B)` rises. So the rails with the most expensive boundaries are the ones where aggregation is most obviously right — which is another way of saying that a rail whose boundary is expensive should not be used for per-call settlement at all.

**The plug-in values are in §12.4's table**, which carries `F`, the assumed `B`, the `F + B` total, and the resulting **N\*** for the card rail, a domestic instant rail, Hedera, a batched USDC rail on an L2, Lightning and Nano. Read it there: the numbers are the input to §15.3, and the pattern is that the larger the boundary cost, the fewer calls you need before aggregation wins.

**What does bind in amount.** Three things, and they are the ones a bank actually cares about:

- **The rail's minimum settlement unit.** Circle's documented floor is **$0.000001 per payment** ✅ (docs.circle.com, §7.2); Lightning can, per the article's citation of Antonopoulos, carry payments smaller than a satoshi ✅; Nano's smallest unit is 10⁻³⁰ ✅. Below the floor, per-call settlement is not a cheaper choice, it is an impossible one — you cannot represent the amount. Hedera's economics give a different floor: at a **$0.0001** fixed fee ✅, a payment of $0.0001 costs 100% of itself in fees, so the *economic* floor on Hedera is "an amount worth paying 0.01 cents to transfer" — around a cent, where the fee is 1%.
- **Credit exposure.** The value the seller has delivered but not yet been paid for is `A × (calls per batching interval)`. §7.3's table computes it: $9.26 per ten-minute window on the §15 workload, $1,333 per day. That figure is a credit limit, not a fee, and it is the number that should set the interval against an unknown counterparty.
- **The minimum payment the counterparty will accept.** A merchant that invoices monthly has one customer relationship; a buyer settling per call must hold a funded balance (Circle's step 1: "deposit USDC into a Gateway Wallet contract" ✅) and the size of that balance is a working-capital cost. §12.2.

### 12.2 Channel Liquidity, On-Ramps and Off-Ramps

Three working-capital facts that no fee schedule shows:

1. **A Lightning receiver needs inbound capacity, not just a wallet.** A merchant receiving all day depletes the peer's outbound capacity (§4.4) and must rebalance or pay the maintenance cost of new channels. The working capital is the channel capacity itself — locked in a channel, not in a bank account — and the cost of it is an opportunity cost plus the on-chain fee to move it.
2. **A Gateway-style rail needs a pre-funded balance.** Circle's docs: step 1 is "A buyer deposits USDC into a Gateway Wallet contract (one-time onchain transaction)" ✅. The balance is the buyer's prefunding; the docs' own "crosschain liquidity" bullet says "Sellers receive payments in their Gateway balance" ✅ — so the seller is also carrying a Gateway balance until it withdraws to "any supported blockchain" ✅. **Both sides pre-fund.** For an agent with a $5 balance, the amount of credit the seller extends is bounded by the balance, which is a nice property; for a corporate client, it is a treasury decision about how much idle USDC to hold.
3. **The off-ramp is a KYC event and its fixed cost is annual, not per payment.** Converting USDC to SGD, or BTC to USD, means an account with a regulated counterparty: onboarding, periodic review, source-of-funds questions. **No off-ramp fee was retrieved in this pass for any jurisdiction** ⚠; what can be said with certainty is that the *event* exists and recurs per counterparty relationship, not per payment. A micropayment deployment therefore has a fixed cost per year per currency that has nothing to do with volume, and it is invisible in every vendor comparison table in this repository.

The **on-ramp** has the mirror properties: it is how a machine gets funded. Tempo's docs describe it explicitly: "**Accept Deposits** — Give each sender a deposit address on another network and track delivery to Tempo" ✅ and "**On-Ramp to a Zone** — Lock stablecoins in a Zone portal and confirm the private credit" ✅. Every one of those steps is a boundary: each deposit address is a counterparty, a chain, a confirmations policy, and a reconciliation.

### 12.3 The Non-Financial Costs

These are the five the thesis names, and the guide prices none of them in dollars because no source does. What it does is name what the cost *is* and who pays it.

| Cost | What it consists of | Who pays | Verified? |
|---|---|---|---|
| **Key custody** | Hardware, quorum (multi-signature), backup, recovery, insurance, and the operational discipline of not losing the key. Circle's disclosure makes the point from the other side: Gateway "is **non-custodial**; CTS does not hold, control, manage, or transfer user assets" ✅ — so **somebody's** key controls the Gateway Wallet contract, and that somebody is the developer | the operator, or a custodian it hires | ✅ the non-custodial character; ⚠ the cost |
| **Reconciliation** | The entry count. A monthly invoice produces one ledger entry per client per month; per-call settlement produces one per call. §15 is 40,000,000 entries per month. An auditor will sample them; the accounting system must accept them | the finance function | ✅ (structural: §7.2's flow credits a **balance**, not entries, which is how the count is contained) |
| **FX / unit of account** | If the asset is volatile: exposure between receipt and conversion (§7.1). If the asset is a stablecoin: the mint/redeem spread, the off-ramp spread, and the **counterparty risk of the issuer** | the merchant's treasury | ⚠ no rate retrieved |
| **Loss / error** | A mis-signed authorisation, a wrong address, a reverted batch. Circle's own warning: "**Source-chain burns are irreversible**" ✅ | whoever made the error | ✅ the irreversibility; ⚠ the loss experience |
| **Tax** | Where every crypto receipt is a disposal, 40 million disposals is a compliance event. The legacy note asserts this for the US, Australia and the UK (line 192) | the finance function | ⚠ legacy claim, not verified this pass |

### 12.4 The Per-Rail Break-Even Table

The brief asked for: rail / fixed cost per settlement / variable per item / boundary cost / **amount below which aggregation wins**. The last column is answered honestly: for every rail in this table the answer is "**no amount threshold** — the fee comparison is amount-independent (§12.1)", followed by the count threshold and the two amount limits that do bind.

| Rail | Fixed cost per settlement | Variable per item | Boundary cost | **Amount below which aggregation wins** | **Count threshold N\*** (with G = $0.30 assumed) |
|---|---|---|---|---|---|
| **Card** (`0.30 + 2.9%`; legacy note's assumption ⚠) | $0.30 ⚠ | 2.9% ⚠ (cancels) | none (already an account relationship) | **No amount threshold** — aggregation wins for all amounts at N > 2 | **2** |
| **Domestic instant rail** (FAST/PayNow, SEPA Instant, UPI, Pix — see `payment_rails_guide.md`) | ⚠ **not retrieved this pass**; assumed $0.20 for illustration | none | none (account relationship) | **No amount threshold**; with the assumed $0.20, N\* = 2.5 | **2.5** (assumed) |
| **Hedera** (`CryptoTransfer`) | **$0.0001 US base** ✅ + $0.00001 per signature ✅; high-volume multiplier ✅ | extras per operation (keys, bytes, records) ✅ | **account creation $0.05 ✅; token associate $0.05 ✅** | **No amount threshold**; economically the floor is the fee itself: at $0.0001 a payment below ~$0.01 pays >1% | **3,001** |
| **USDC on an L2, batched** | ⚠ assumed $0.005 per batched settlement (no L2 fee verified, §5.4) | none stated by Circle ("neither party pays per-transaction fees" ✅, for batched settlement) | Wallet deposit (one on-chain tx) ✅; withdrawal to another chain ✅; **off-ramp KYC** ⚠ | **No amount threshold**; the rail's own floor is **$0.000001** ✅ | **61** |
| **Lightning** | ⚠ routing fee not retrieved; on-chain fee at open/close ✅ (mechanism) | none | **on-chain open + close** ✅ (fee-market priced ⚠); **rebalancing** ⚠ | **No amount threshold**; the floor is sub-satoshi per the article's citation ✅ | **300,001** (at an assumed $10⁻⁶ boundary) |
| **Nano** | **$0** ✅ | $0 ✅ | account/wallet setup, off-ramp ⚠ | **Aggregation never wins on fee** — N\* unbounded | **∞** |

The table's summary sentence: **the fixed fee does not set a minimum amount; it sets a maximum settlement frequency.** Above the count threshold you aggregate, because the fixed fee would otherwise be paid once per payment; below it you settle per call, because the fixed fee is small enough per payment. The amount only enters through the rails' minimum units (verified for Circle at $0.000001 and Nano at 10⁻³⁰) and through the credit exposure you are willing to carry.

---

## 13. Regulation and Compliance

**Scope note, stated before the section.** No MAS page, no FATF page, and no statutory text was retrieved in this pass on 2026-12-30; the one guessed MAS stablecoin-framework URL returned **404** (§17.2). This section therefore **does not re-derive** the licensing or scheme detail. It states the frame, the questions a deployment raises, and points at the two guides that own the answers: **[mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md)** and **[../management/vendor_management_guide.md](../management/vendor_management_guide.md)**. Where this guide would otherwise have to cite a rule, it cites the sibling instead, and where the sibling's subject matter is the licensing class itself, it says so.

### 13.1 Licensing

The question a bank must answer first is not "is this rail regulated?" but "**which party in this flow is the licensee, and is that party me?**" The evidence for why this is the first question is §7.2's disclosure, and it is unusually explicit:

> Gateway "**is not a financial, payment, or advisory service** and has not been reviewed or approved by NYDFS or any other regulatory authority … **Developers are responsible for their own compliance obligations**." ✅ (circle.com/nanopayments footer, retrieved 2026-12-30)

If the operator of the batched-settlement layer disclaims being a payment service, then the bank that uses it to receive value for services is the party performing the regulated activity — receiving money, holding it for its clients, converting it — with the licence analysis that follows from whatever jurisdiction it is in. In Singapore that analysis runs through the **Payment Services Act 2019**, whose service classes (including digital payment token services and e-money issuance) are **owned by [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md) and by [tokenized_assets_guide.md](tokenized_assets_guide.md) §13.2 ("The Payment Services Act and DPT Licensing")**; this guide does not restate the classes, the thresholds or the conditions, because it retrieved no MAS source this pass ⚠.

Two structural points that are not jurisdiction-specific and therefore safe to state:

1. **"Non-custodial" is a claim about the vendor, not a resolution of the question.** Circle's own description of the flow has a buyer depositing USDC into a **Gateway Wallet contract** ✅ (§7.2 step 1). Whether a contract balance is "held for" the buyer, and by whom, is a legal characterisation the vendor has already made for itself and which a bank must make independently for its own books.
2. **OpenNode-shaped processors do hold the funds transiently**, since they settle and convert ✅ (§8.2), which puts them in a different licensing position from a self-hosted deployment of BTCPay Server where no third party touches the money ✅. **No page retrieved this pass states a licence held by Tempo, OpenNode, or Lightning Labs** ⚠. Every one of those cells is a question for the vendor, not a gap to be filled by inference. §16 question 1 turns it into a disqualifier.

### 13.2 Stablecoin Frameworks

The brief names the **MAS 2023 stablecoin framework** and instructs the guide to mark it unverified if the MAS page cannot be reached. It could not: the guessed MAS URL returned 404 on this pass ⚠. **No claim about the MAS stablecoin regulatory framework is made in this guide.** The same subject in the sibling — **[tokenized_assets_guide.md](tokenized_assets_guide.md) §2.4, "Regulated Stablecoin Regimes"** — is the repository's owner for that content and should be cited in its place.

What can be said from the pages that *were* retrieved, and only that:

- ✅ USDC and EURC are "issued by **regulated affiliates** of Circle", with a licence list at `circle.com/legal/licenses`; the page invites the reader to check it.
- ✅ **cirBTC** "is issued by **Circle International Bermuda Limited**, a **Class F Digital Asset Business** licensed and regulated by the **Bermuda Monetary Authority**". That is a specific licence and a specific regulator, stated on the issuer's own page — and it means the three assets on the nanopayments rail do **not** share a regulatory domicile.
- ⚠ What the *Singapore* treatment of any of the three is, was not retrieved.

A bank deploying a stablecoin rail should therefore establish, per asset: the issuer, the issuer's licence and jurisdiction, the redemption right and its terms, and whether the asset's balance on the rail is a claim on the issuer or a contract position. §16 question 2 and question 11.

### 13.3 The Travel Rule and De-Minimis

**Not verified this pass.** No FATF recommendation text, no MAS notice, and no travel-rule guidance was retrieved on 2026-12-30; the brief's requirement to reach the travel rule and its de-minimis thresholds cannot be met from this pass's sources. ⚠ Recorded in §17.2. The guide does not state a threshold and warns against assuming one: the existence of a de-minimis in some transfers is not the same as a de-minimis in the obligation to identify the counterparty.

What can be said from verified page text is that the *product* is designed to avoid the counterparty-identification step, and that this is a design choice with a compliance consequence rather than a compliance exemption:

> "**Zero friction** — **No accounts or personal information needed**" ✅ (x402.org, retrieved 2026-12-30)

> "1. AI agent sends HTTP request and receives 402 … **No account setup, instant onboarding**; 2. AI agent pays instantly with stablecoins — **No signups or approvals required**" ✅ (x402.org)

> "the buyer … pays … **without leaving the request flow**. There is no checkout page, card form, or signup flow." ✅ (docs.cdp.coinbase.com)

A rail whose design goal is that nobody supplies identity is in tension with an obligation whose purpose is that somebody does. The tension is real and it is **not** resolved by the amounts being small: §13.4. How a bank resolves it — whose obligation it is, at which hop, on which party's identity — is a legal question this pass did not source. ⚠

### 13.4 AML on Tiny Amounts — Structuring in Reverse

This is analysis, not a citation, and it is labelled as such.

Three properties of a per-call micropayment rail change the AML risk profile, and the third is the one that is usually missed:

1. **Value per event is trivial; value per month is not.** §15's workload is $40,000 a month at $0.001 a call. No individual transaction looks like anything. The aggregate is a normal business receipt. This is not new — it is what an e-commerce merchant's nightly batch looks like — but it means **per-transaction monitoring at the payment level has almost no signal**, and monitoring must work at the customer and pattern level. That is the same conclusion the repository already reached for the card-testing typology: **[penny_test_guide.md](penny_test_guide.md) §5, "The Dual-Use Problem in the Bank's Own Monitoring"**, and its §4 on card testing as the cheapest way to validate an instrument.
2. **The rail makes a legitimate micro-charge look like a fraud probe, and a fraud probe look like a legitimate micro-charge.** A $0.001 authorisation is exactly what a card tester sends (§2 of `penny_test_guide.md`) and exactly what a legitimate agent pays for an API call. **The amount carries no signal** — the information a payment yields does not scale with its value, which is that guide's entire thesis. This guide's contribution is the second instance of the same collision: the collision is now not only card-testing versus micro-deposit, it is **agent-payment versus instrument-probing**, on rails where the *authorisation* is a signature that can be replayed by whoever holds it.
3. **Structuring in reverse.** A threshold — any threshold, in any regime — is avoided either by breaking a large amount into smaller ones *or* by turning a large flow into many individually meaningless ones. A per-call rail is a machine for producing the second. The party doing it may be entirely legitimate: an API seller billing per call has no way to issue fewer than 40 million charges if its buyer makes 40 million calls. **The legitimate operator and the structuring operator produce the same pattern.** The controls that separate them are the ones outside the amount: the customer relationship and its KYB, the pattern's stability, the counterparty, and the wallet's history — the same list `penny_test_guide.md` §5.2 arrives at.

**Credit and chargeback risk.** OpenNode's page asserts "Say goodbye to fraud and chargebacks. We transfer value" ✅ (opennode.com, retrieved 2026-12-30) — a vendor claim. Irreversibility removes the chargeback *and* removes the reversal, which is the customer-protection question §16 question 8 turns into a disqualifier.

### 13.5 Settlement Finality in a Bank's Books

**The question:** when a confirmed on-chain transfer has happened, is the bank's entry final — can the bank mark the exposure discharged, the revenue recognised, the client's balance credited?

What this pass verified:

- ✅ **Irreversibility is asserted explicitly by the operator**: "**Source-chain burns are irreversible**" (circle.com/nanopayments footer). And the Lightning article's "if either party closes a channel, the final state is settled on the Bitcoin blockchain" ✅.
- ✅ **The batched rail credits a balance, not the bank's book**: Gateway "settles them in batches onchain, **crediting the seller's Gateway balance**" ✅ (docs.circle.com). The seller's Gateway balance is a **claim on a software provider's contract arrangement**, not a bank deposit, and the provider has disclaimed being a financial or payment service ✅.
- ⚠ **No source retrieved states the legal finality position**, in Singapore or anywhere else — the point at which a confirmed ledger transfer is recognised as final settlement for a bank's books, the effect of a reorganisation, or the treatment of a reverted batch. This is a legal opinion and a supervisor conversation, not a vendor page.

The operational conclusion the guide can draw without the legal opinion: **there are three distinct "finalities" in one of these flows and they are not the same event** — (i) the buyer's off-chain signature (§7.2 step 4) is final from the seller's *service* point of view (the seller delivers on it ✅ step 6), but not from the *money* point of view; (ii) the on-chain batch settlement is final on the ledger; (iii) the credit to the seller's Gateway balance is final in the *provider's* records. A bank's books sit at (iii), and (iii) is the one that isn't a bank. Assuming (i) or (ii) is "settlement" for accounting purposes is the mistake that a reconciliation policy must prevent. §16 question 6 makes the vendor's finality claim evidence, not a statement.

### 13.6 The Third-Party / Outsourcing Obligation

The moment a vendor operates the rail, the bank has an outsourcing arrangement to assess — regardless of the vendor's own view that it is "software infrastructure" ✅. The obligations this triggers (due diligence, contract terms, exit plans, audit rights, sub-contracting, concentration, notification of change) are owned by **[../management/vendor_management_guide.md](../management/vendor_management_guide.md)** and this guide does not re-derive them.

A rail-specific point the standard outsourcing checklist will not ask, and that the sources retrieved make necessary: **"CTS may modify or discontinue this feature at any time"** ✅ (circle.com/nanopayments footer). An outsourced rail that can be discontinued at the vendor's discretion is an **exit-plan problem on day one**, and the exit plan must include the per-call ledger — the record of 40 million authorisations the bank may need for its own audit. Whether that ledger is exportable is **not stated on the pages retrieved** ⚠ (§8.2, "the exit"). **Concentration with the issuer** compounds it: if the asset is USDC and the batched-settlement layer is Circle's, then the bank's counterparty for the money, the rail and (if it uses Circle Mint) the conversion is **one group**. The "no centralization" claim on x402.org ✅ and the structure of the reference implementation are in tension (§9.3); for a bank, the tension is a single-counterparty exposure that the risk register should name.

---

## 14. The Case Against "Blockchain Micropayments", and the Case For It

Both cases are printed at full strength. **The guide declares no correct option.**

### 14.1 The Case Against, at Full Strength

**1. The fee floor is one of five problems, and it is the one with a solution already.** The legacy note's own challenge list (its §3.7) names user experience, volatility, regulatory uncertainty, tax complexity and merchant adoption. Blockchain rails address the fee problem and inherit, or relocate, the other four: the off-ramp is still a KYC event (§3.2), every transfer can be a taxable event (§12.3), liquidity and channel management is a support burden (§4.4), and the wallet-and-seed-phrase experience has not been solved for a merchant's finance team. If the industry's actual complaint in 2015 was "my card fee is 2.9% + 30 cents", the industry's answer in 2016 was **a monthly invoice and a stored card**, and in 2026 it is an instant domestic rail. The blockchain rail arrives at a problem that the financial system already solved twice.

**2. Fast domestic rails plus a monthly invoice solved most human commerce.** A human buying a $0.50 article or a $2.99 game does not need a channel; he needs a subscription, a wallet balance, or a domestic instant transfer whose per-item fee the merchant has negotiated. The legacy note itself reaches the same conclusion three times: "Subscriptions Have Largely Solved the Micropayment Problem for Content" (its §9.1); "Fast Payment Rails (UPI, PayNow, Pix, SEPA Instant) Are the True Micropayment Success Stories" (§9.3); "Gaming Microtransactions Remain the Largest Micropayment Market by Volume" (§9.5) — and gaming runs on platform wallets, not chains. ⚠ (those are the legacy note's section titles; the guide quotes them as the note's own conclusions, not as verified findings).

**3. Lightning's capacity trend is not a growth story.** The two figures this repository holds for Lightning's total capacity are ~4,900 BTC "as of March 2026" (Wikipedia, ✅ dated) and the legacy note's mid-2026 ~2,977 BTC from a December 2025 peak of 5,637 BTC (⚠ undated, unverified). Either reading supports the same conclusion for an argument that Lightning is the settlement layer for the agent economy: **the network's total capacity is measured in thousands of bitcoin, and it moved by tens of percent inside a year.** A rail that a merchant's working capital depends on must have capacity that grows with adoption and varies less than the demand it is meant to serve. Whichever figure is right, neither says "this is where 40 million daily payments will settle" (§4.2 leaves the discrepancy unresolved rather than picking).

**4. The custodial exit re-creates an acquirer with worse licensing.** The moment a business needs to convert, it needs a counterparty: OpenNode holds funds and settles in local currency ✅, BTCPay requires you to be your own bank ✅, and a Gateway balance is a claim on a non-custodial software arrangement operated by the issuer's affiliate ✅. In every case the "no acquirer" claim ends at the point the merchant needs dollars. What has been re-created is **an acquirer, chosen for its licensing and its balance sheet, usually with more concentration and less supervision than an existing one** — and Circle's own footer is the clearest admission of what is left for the bank to do: "**Developers are responsible for their own compliance obligations**" ✅. A bank taking that route has not removed a regulated intermediary; it has moved to a jurisdiction where its own licence analysis is now doing the work.

**5. Volatility and the unit of account were not a detail.** The blockchain micropayment story spent a decade settling in assets whose price moved. That objection is answerable now (a dollar stablecoin), but **the answer required a regulated issuer**, which re-introduces the counterparty, the licence, the reserve and the redemption right that the bearer-asset pitch was supposed to eliminate. The stablecoin rail that "won" (§7) is not the decentralised one; it is the one with an issuer, a licence list and a footer disclaiming that it is a payment service ✅. If the cost of solving volatility was to re-introduce an issuer, then the original argument — that a bearer asset settles without an acquirer — **does not describe the rail that is actually being deployed**.

**6. The marginal-cost claim holds only inside the boundary, and the boundary is where the costs are.** §3.3's formulation is the against-case's best sentence, not the for-case's. Open/close is priced by a fee market at the moment of opening ✅, rebalancing is a recurring cost ✅, the deposit into a batched rail is an on-chain transaction ✅, the withdrawal is a chain withdrawal ✅, the off-ramp is a KYC event ✅, and the audit of every call is a new cost that did not exist before ✅. §12.1's arithmetic is not a defence: it shows the fee comparison is a **count** comparison, so any deployment with a small number of calls has no fee case for the rail at all, and any deployment with a large number has a large reconciliation cost instead.

**7. The strongest form of "the demand never arrives".** The evidence for 2025–26 demand is: 100 million x402 payments processed through CDP ✅ (its own report, undated), "$90+ billion annualized" on Tempo ✅ (its own page), Circle's page (its own page), and Interledger's grant counters ✅ (its own page). **Every single number in this guide's evidence base for the machine-payment thesis is a self-reported figure from a party that benefits.** Compare the standard's own claim pattern: it is "production ready" and has "processed millions" ✅, it is "audited for security" with no audit report retrieved ⚠, and its "zero centralization" slogan belongs to a rail whose reference implementations are operated by the issuer of the money ✅. The demand may be arriving; nothing here independent of the vendors shows that it is. And a demand that only exists because a vendor pays for impressions (Tempo's partner logos ✅ are logos) is not demand.

**8. The worst-case is not that it fails; it is that it succeeds in an unsupervised corner.** A bank that stands up a per-call rail for agents has created a facility that: cannot identify the counterparty by design ✅, moves value irreversibly ✅ ("source-chain burns are irreversible"), can be discontinued by the vendor at any time ✅, and produces 40 million entries per month whose aggregate is $40,000 ✅ (§15). If the agent's operator makes a mistake, the bank has extended credit for the billing interval (§7.3) to a script. §13.4's reverse-ordering problem and §7.3's $1,333-per-day exposure are the same argument seen from two ends.

### 14.2 The Case For, at Full Strength

**1. Machine-to-machine payments at a frequency no card network's fixed fee can survive.** The arithmetic is not subtle. At $0.001 per call (§15's assumed price, for a volume the guide treats as illustrative), a card charge at the legacy note's rate consumes 3,002.9% of the payment (§2.3, derived). No negotiation, no subscription and no invoice can be issued per call by a machine that must pay *inside* a request. **The buyer is not choosing between a card and a chain; the buyer is choosing between a chain and not transacting.** §9.4 is the whole argument: an agent purchasing a tool call mid-task has no mechanism for a monthly invoice. The demand is not "cheaper payments for what we already do" — it is "payments at a granularity that was never previously possible", and that distinction is why the count threshold in §12.1 matters: at N = 40,000,000 per month the fixed fee is paid 40,000,000 times in the per-call design and **13 times** in the aggregated design (30,000 invoices a year would be 360). The for-case is not about the card: it is about the fact that the number of parties who must transact per call is now in the millions and each one is a script.

**2. The stablecoin unit of account removed the volatility objection.** This is the counter to the against-case's strongest point, and it is a factual answer: the asset is a dollar, the issuer is regulated and publishes its licence list ✅, the minimum transfer is $0.000001 ✅, and the standard's own FAQ says stablecoins are the primary use case ✅. The objection was "you cannot price in a volatile asset"; the answer is "we do not". What remains is the issuer's credit risk, which is the same class of risk as any bank deposit and is priced in the same way (§13.2).

**3. Programmability — the actual reason agents need this.** This is the argument the fee floor never made and the against-case never answered. A card charge is an unconditional payment taken after the fact; a x402 payment is a payment **inside the request that returns the result** ✅ ("If a request arrives without payment, the server responds with HTTP 402, prompting the client to pay and retry"; "the seller verifies the signature and serves the resource immediately"), and a Tempo payment can carry a spending limit, a counterparty restriction and an expiry on an access key ✅ ("Limit what an access key spends, which calls it makes, and when it expires"). **A payment conditional on a delivered result** is a primitive no card scheme offers, and it is the primitive an autonomous agent needs — because the agent cannot pay first and dispute later. The economics of §12 do not make this valuable; the *conditionality* does. A bank building for agentic commerce will need it whether or not the fee floor ever mattered.

**4. Auditability of a ledger.** A per-call signature (EIP-3009, named in Circle's docs ✅) is a non-repudiable record of what was authorised, by whom, for what, at what time — per call, not per statement. A card printout cannot do this; a monthly invoice cannot either. For a bank's fraud and disputes functions, and for a corporate client's own audit of an agent's spend, this is a genuine improvement in the *evidence* even where it is a cost in the *entries* (§12.3). SAFR's runtime-governance frame (§11.4) presumes a record of exactly this kind; a per-call rail is the substrate that makes it possible rather than theoretical.

**5. The uncertainty is symmetric and the option is cheap.** Standing up a *test* of the rail costs a competent engineer some weeks, not a licence: BTCPay Server is self-hosted and free ✅, x402 is a middleware line ✅, and a stubbed facilitator is a mocked HTTP 402. The against-case's cost argument is about production, and it is correct about production; it says nothing about the cost of a **probe**. Compare **[penny_test_guide.md](penny_test_guide.md)**'s discipline: the cheapest test is the one you run before you commit. A bank that decides "agent payments are not a real demand" by argument rather than by measurement is choosing an unfalsifiable position; §14.3 offers the falsifiers, and they are all cheap.

**6. The threshold design is the bank's natural instrument, and it is arguably a better answer than either rail.** §12.1's `N*` and §15.3's per-rail thresholds are **a policy the bank can compute, document and revise** — aggregate when the count exceeds the threshold and settle per call when it does not, with the boundary costs as inputs and the exposure as the constraint. That is what a bank is for. The industry's argument (rails) is not a bank's answer; the bank's answer is a decision rule, and the industry has not built one because it does not have to.

### 14.3 What Would Settle It

Four tests, each cheap, each falsifiable, in the spirit of `penny_test_guide.md`, and this guide offers no verdict on any of them: **the count threshold in production** — run §15's workload in aggregate and per-call for a quarter and compare all-in cost including the finance function's entries and the off-ramp, which counts against the rail if aggregation's all-in cost is lower at the actual call count; **independent volume** — a figure for x402 or MPP that is not self-reported by CDP, Circle, Tempo or the Foundation, which counts against the thesis if none exists by end-2027; **counterparty identity** — whether any production agent-payment rail in a regulated jurisdiction can pass a KYB and travel-rule review per §13.3, which cuts both ways, since if "no accounts or personal information needed" ✅ survives a regulator the against-case's compliance cost is overstated and if it does not, the zero-friction promise is a marketing artefact; and **capacity and reliability** — Lightning's capacity with a dated, sourced methodology, resolving §4.2's discrepancy by telemetry rather than by an article, which counts against the settlement-layer claim if capacity stays in the thousands of BTC and moves tens of percent a year.

**The guide's position is only this:** the fee floor is real, the boundary is where the costs are, the count threshold is the instrument, and the case against is strong enough that a bank should measure before it commits. Neither rail wins on this evidence.

---

## 15. A Cymbal Bank Worked Example

**Every number in this section is either labelled "illustrative" (a scenario input), "assumed for illustration" (a fee the guide does not have), or "derived" (arithmetic on the two). No assumed input is presented as a real fee.**

### 15.1 The Situation

**Illustrative:** Cymbal Bank corporate clients sell API and data services. Aggregate volume across the client base: **40,000,000 calls per month at $0.001 per call = $40,000 per month** (40,000,000 × 0.001 = 40,000). The bank is asked to recommend how these clients should be billed and settled. Five designs follow; each is costed per month over 30 days.

### 15.2 Five Designs, With the Arithmetic

**(a) Card, per call.** Legacy note's card rate `0.30 + 2.9%` ⚠ (assumption, §2.2). Fee per call = 0.30 + (0.029 × 0.001) = **$0.300029**. Monthly = 40,000,000 × 0.300029 = **$12,001,160** — **300 times the revenue**. There is no version of this that a merchant accepts; it is the fee floor, priced.

**(b) Domestic instant rail, per call.** The rail's fee was **not retrieved this pass** ⚠ (§12.4). **Assumed for illustration: $0.20 per transfer.** Monthly = 40,000,000 × 0.20 = **$8,000,000** — **200 times the revenue**. Same conclusion, different instrument. Note the design also hits the rail's own minimum-payment and message-volume constraints, neither verified here.

**(c) Monthly aggregated invoice.** One invoice per client per month; 40,000,000 calls on it, 0 per-call fees. Cost: one settlement at the assumed $0.20 (b) + an assumed **G = $0.30** to raise and collect the invoice = **$0.50 per month** for the whole volume, before the finance function's own cost. **Per call: $0.0000000125** ($0.50 / 40,000,000). Fee as % of revenue: **0.00125%**. The finance function carries one receivable; the client carries one payable; the bank carries no new ledger.

**(d) USDC on an L2, batch-settled every 10 minutes.** Per Circle's documentation the rail is a **Gateway balance** with off-chain authorisations settled in batches ✅ (§7.2); this design needs no per-call on-chain event at all. Thirty days = 2,592,000 seconds; at a 600-second interval → **4,320 settlements per month**. **Assumed for illustration: $0.005 per on-chain settlement** (no L2 fee verified, §5.4) → 4,320 × 0.005 = **$21.60**. Plus one Gateway deposit and one withdrawal per month at the same assumed $0.005 = $0.01 → **$21.61 per month**. **Per call: $0.00000054** ($21.61 / 40,000,000). Note the per-call payment of $0.001 sits 1,000× above the rail's documented **$0.000001** minimum ✅, so the minimum is not a constraint here. Fee as % of revenue: **0.054%**. Exposure carried between batches: **9,259.3 calls × $0.001 = $9.26** per window (§7.3).

**(e) Lightning, with channel open/close amortised.** **Assumed for illustration: $1.00 for an on-chain channel open plus close** (Lightning's boundary fee was not retrieved, §4.3, and it is fee-market priced ⚠). Capacity: 40 channels at $1,000 of monthly flow each (40 × $1,000 = $40,000). Boundary cost, amortised in the month it is incurred: 40 × $1.00 = **$40.00**; amortised over 12 months: 40 × $1.00 / 12 = **$3.33**. Routing fee: **assumed zero** (one direct channel per client; any routed hop carries a fee ⚠, unverified). Monthly: **$40.00** (or $3.33 on the 12-month view). **Per call: $0.000001** (or $0.00000083). Fee as % of revenue: **0.10%** (or 0.0083%). Working capital: ~$40,000 of channel capacity for a month's gross, with the inbound/outbound split and the bitcoin price exposure over the holding period (§4.4, §12.2).

**The five designs, compared on the two numbers that matter.** (a) and (b) cost **300× and 200× the revenue** respectively; (c) costs **$0.50 a month, 0.00125% of revenue**, with the client owing the whole month; (d) costs **$21.61, 0.054%**, with the seller holding **$9.26 per window**; (e) costs **$40.00, 0.10%**, with ~**$40,000** of channel capacity tied up.

Read across: **(c) is the cheapest and (d)/(e) are not competitive with it on fee** — because (c) pays the fixed fee once and (d)/(e) pay theirs thousands of times or once. The case for (d) or (e) is therefore **not** cost. It is that (c) requires the client to be invoiced and settle monthly — which is exactly what an agent cannot do (§9.4), and exactly what credit exposure forces into a ten-minute window (§7.3). This is the thesis of §1.3 in five lines: **the fee floor is real and it is the least interesting problem; the interesting problem is that (c) is unavailable to a script.**

### 15.3 The Threshold Per Rail

From §12.1, `N* = 1 + G / (F + B)` with **G = $0.30 assumed**. Using §12.4's inputs:

| Rail | F + B per settlement | **N\*** | At 40,000,000 calls/month, you need **at most this many invoices/month** for aggregation to beat per-call (equivalently, at least this many calls per invoice) | Actual invoices in the five designs |
|---|---|---|---|---|
| Card | $0.30 ⚠ | **2** | 20,000,000 | 1 — aggregation wins |
| Domestic rail (assumed $0.20) | $0.20 ⚠ | **2.5** | 16,000,000 | 1 — aggregation wins |
| Hedera `CryptoTransfer` | $0.0001 ✅ | **3,001** | 13,329 | 1 — aggregation wins |
| USDC/L2 batched | $0.005 ⚠ | **61** | 655,738 | up to 4,320 — per-call *and* aggregation both beat 61 per invoice; see note |
| Lightning (boundary at $10⁻⁶) | ~$10⁻⁶ ⚠ | **300,001** | 133 | 40 channels' opens — borderline |
| Nano | $0 ✅ | **∞** | never | aggregation never wins on fee |

**The note on the L2 and Lightning rows is the answer to the brief's question, and it inverts it.** With 40,000,000 calls a month and 4,320 settlements, each settlement carries **9,259 calls** — far above N* = 61 — so the batched design is aggregation by §12.1's definition and it beats per-call settlement by three orders of magnitude: per-call settlement would be 40,000,000 × $0.005 = **$200,000 a month** against the batching's $21.60. One invoice per client ($0.50) would be cheaper again and is the right answer wherever a client can be invoiced; it is unavailable here only because the buyer is a script (§9.4), which is the whole reason the batched rail is in the comparison. **The threshold amount where per-call settlement stops beating aggregation does not exist for any rail in this table**, because the amount cancels after the four lines of algebra in §12.1. What exists, per rail, is:

1. **A count threshold** (the table above): aggregate when calls-per-invoice > N*, settle per call when < N*.
2. **A minimum representable amount**: Circle's documented **$0.000001** ✅ — below that the payment cannot be expressed; at $0.001 the case is 1,000× clear. Hedera's **$0.0001** base fee ✅ gives an *economic* floor: a $0.001 payment costs 10% in fee, a $0.01 payment 1%, so per-call settlement on Hedera is only sensible above ~$0.01.
3. **A maximum amount per call for a given credit limit**, which is the derived number the brief's column was reaching for: with an exposure cap `E` and `k` calls per batch, `A_max = E / k`. At E = $100 and the 10-minute batch's 9,259 calls, **A_max = $0.0108**. Above ~$0.0108 per call, a $100 exposure cap forces a shorter batch interval or aggregation. **This is the threshold in amount, and it is a credit threshold, not a fee threshold.**

### 15.4 The Recommendation and the Residual Exposure

**Aggregate when the count exceeds the threshold, settle per call when it does not** — with the threshold being the count N* and the exposure cap, not an amount:

1. **Agent clients (unfunded, script-initiated): settle per call on the batched rail, batched every 10 minutes.** Cost $21.61/month on the illustrative volume; the **residual exposure is $9.26 per window per client**, which is the number to put in the credit memo. The authorisation is off-chain and the settlement is on-chain, per Circle's documented flow ✅.
2. **Corporate clients that accept an invoice: keep design (c).** $0.50 a month, one receivable, no new ledger — and, crucially, they can be invoiced because a human at the client signs it. **Do not pay a blockchain boundary cost for a client that a monthly invoice already serves** (§12.1: aggregation wins above N* regardless of amount).
3. **Do not deploy design (e) for this workload.** Its boundary is $40.00 in the month of opening (or $3.33 amortised) against a $40,000 revenue, i.e. 10× design (d)'s cost, and it additionally requires ~$40,000 of channel capacity with a bitcoin price exposure over the month. **Lightning is the right rail when the counterparty is a Lightning-only payer, not when it is a client Cymbal is already onboarding.**
4. **The residual exposure that remains under the recommendation**: (i) $9.26 per ten-minute window per client (§7.3); (ii) the pre-funded Gateway balance — the bank must decide whether it or the client funds it, since Circle's step 1 is a buyer deposit ✅; (iii) the **off-ramp**: converting received USDC to SGD is a KYC event with a fixed annual cost that this pass could not price ⚠ (§12.2), and it is the same for 1 client or 100; (iv) the **settlement-asset risk**: the balance is a claim in Circle's non-custodial arrangement, not a bank deposit ✅ (§13.5); (v) the **vendor-discontinuation risk**: "CTS may modify or discontinue this feature at any time" ✅.

**The one sentence for the credit committee:** the fee problem is solved at any interval above a minute; the exposure problem is solved at ten minutes; the licence problem is not solved by the rail at all — **it is the bank's, because the operator of the rail says so in writing** ✅.

---

## 16. The Provider Selection Checklist

Eleven questions, one paragraph each, each ending with the answer that disqualifies a provider.

**1. Who holds the funds, and under what licence?** Ask for the entity, the licence, the licence number and the permitted activities — in writing. BTCPay Server's answer is "you do, and no third party is in the flow" ✅. Circle's answer is unusually precise: the settlement layer is "software infrastructure provided by Circle Technology Services, LLC", non-custodial, "not a financial, payment, or advisory service", not reviewed by NYDFS, and USDC/EURC are issued by "regulated affiliates" with a published list ✅, while cirBTC is issued by a Bermuda Class F licensee ✅. OpenNode's and Tempo's pages retrieved say nothing about either entity's licence ⚠. **Disqualifying answer: the provider cannot name the licensed entity and the licence, or names itself as non-custodial while its own documentation shows user funds sitting in a contract it deploys and controls.**

**2. Settlement asset and unit of account?** Which asset is credited, who issues it, what unit the invoice and the accounting are kept in, and whether the asset's issuer is a different entity from the rail's operator. Circle's rail settles "USDC, EURC, and cirBTC" in its hero text but the footer says "USDC only" ✅ (§7.2) — ask which one is true. **Disqualifying answer: the settlement asset is not the unit of account, and no conversion right, rate or counterparty for the conversion is identified.**

**3. Fee model and minimum amount?** Ask for the fee per settlement, any percentage, any monthly platform fee, the minimum payment, and the minimum withdrawal. A published minimum is the strongest form of answer — Circle's documentation states **$0.000001 per payment** ✅, Hedera's fee schedule states a **$0.0001** base fee in USD ✅. **Disqualifying answer: no published fee model, no published minimum, or a minimum above the per-call price the client will actually charge.** (The legacy note's "1% flat" OpenNode fee is exactly this failure of sourcing: no fee figure appears on the page retrieved ⚠.)

**4. Boundary cost?** What does it cost to get in, and to get out: a channel open and close, deposit, bridge, withdrawal, conversion. Ask the provider to price a **round trip of one dollar** in and out, and separately the round trip of the monthly volume. Circle's step 1 is explicitly "one-time onchain transaction" ✅; Lightning's open/close is fee-market priced ✅ (and was **not** priced in this pass — ask for a recent invoice, not a quote). **Disqualifying answer: the provider cannot price the round trip, or quotes the inside-of-the-rail fee and calls it the total.**

**5. Who holds the keys?** Ask which keys control the funds, who can unilaterally move them, whether there is a quorum, how backup and recovery work, and what happens if the key is lost. Circle's non-custodial disclosure ✅ moves this question to you; Tempo's docs show an "access key" with permissions, limits and expiry ✅, which is the right shape of answer for an agent. **Disqualifying answer: "our platform secures it" with no key architecture — because that is a custodial arrangement (question 1) described in non-custodial language.**

**6. Finality claim and evidence?** At which event is the payment final — the off-chain signature, the batch settlement, the credit to the balance — and what is the evidence: a transaction hash, a signed authorisation, a receipt, a batch report. Circle's flow serves the resource on the signature and settles later ✅, and states "source-chain burns are irreversible" ✅; the docs do not say what happens if a batch fails ⚠. **Disqualifying answer: "instant and final" with no statement of which of the three events is which, no evidence format, and no answer on a failed or reverted batch.**

**7. Reconciliation story?** How does a per-call ledger reach the bank's books: one entry per call (40 million a month in §15), a daily batch summary, a balance, or a statement? What is the file format, the unique reference per call, and how is a duplicate prevented. Circle's model credits a "Gateway balance" ✅ which contains the entry count — but **whether the per-call record is exportable is not stated** ⚠, and an auditor will ask. **Disqualifying answer: reconciliation is "via our dashboard", with no per-call unique reference and no machine-readable statement.**

**8. Dispute and reversal?** If the service was not delivered, or the agent paid twice, or the batch settled twice — what is the remedy, who bears the loss, and how long does it take. The rail's irreversibility is a feature ✅ and a liability: OpenNode advertises "Say goodbye to fraud and chargebacks. We transfer value" ✅, which is simultaneously a promise to the merchant and the absence of a remedy for the payer. **Disqualifying answer: "payments are irreversible" offered as an answer rather than as a constraint with a contractual remedy attached.**

**9. Travel-rule and AML obligation?** Which party performs the customer due diligence, on whom, and what does the provider's own beneficiary/counterparty identification look like. x402's page advertises "**No accounts or personal information needed**" ✅ and "no signups or approvals required" ✅, and Circle's footer says "developers are responsible for their own compliance obligations" ✅ — so the answer to expect is "you". **Disqualifying answer: the provider's design goal is that no identity is collected, and it has not told you in writing that you are the obliged party.** (The rules' thresholds were not retrieved this pass ⚠ — §13.3 — so this question asks for the provider's position, not an adjudication.)

**10. The exit?** Data portability and flow portability: can you export the per-call ledger, the customer records, the balances, and can the flows move to another provider without re-papering your clients. "CTS may modify or discontinue this feature at any time" ✅ means the exit plan is a day-one deliverable, and the question is what you would have if it happened tomorrow. **Disqualifying answer: no export of the per-call record, or a flow that only exists inside the provider's product.**

**11. What does the regulator see?** And, from the other side, what does the supervisor see when it asks how this facility is governed: whose licence, whose risk register line, whose audit trail, whose outsourcing assessment. The provider's own words are the starting point — Gateway "has not been reviewed or approved by NYDFS or any other regulatory authority" ✅ — and **[mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md)** and **[../management/vendor_management_guide.md](../management/vendor_management_guide.md)** own the framework. **Disqualifying answer: the provider cannot describe the regulatory characterisation of its own rail, or describes it with a claim (a licence, an approval) that it cannot evidence.**

---

## 17. The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close

### 17.1 The Claims Audit — Verified, Flagged, Rejected

**Verified (✅) — retrieved 2026-12-30 unless otherwise dated**

| Claim | Source and date |
|---|---|
| **x402** is "an open, neutral standard for internet-native payments"; "Zero protocol fees"; "not tied to any specific network"; stablecoin payments "the primary use case"; supports "all EVM-compatible chains, Solana"; "production-ready and has processed millions of transactions … audited for security" (claim); **under a foundation**: Linux Foundation Projects banner, "Read x402 Foundation Announcement" link (URL slug names "operational launch of x402 Foundation … for AI agents and applications"), footer "x402 a Series of LF Projects, LLC", GitHub `x402-foundation/x402`; **`x402{payload} North America 2027`, 8–9 February 2027, San Francisco — a conference** | x402.org / events.linuxfoundation.org, retrieved 2026-12-30 |
| CDP has processed "more than 100 million x402 payments across Base and Solana"; facilitator verifies and settles; no checkout page or signup flow | docs.cdp.coinbase.com/x402/welcome, retrieved 2026-12-30 (vendor claim, undated) |
| Circle: "permissionless, programmable, and gas-free high-frequency USDC, EURC, and cirBTC agentic transactions"; transfers "as small as $0.000001"; supports x402; process "done in milliseconds" | circle.com/nanopayments, retrieved 2026-12-30 |
| Gateway is "software infrastructure provided by Circle Technology Services, LLC"; **non-custodial**; "not a financial, payment, or advisory service"; not reviewed by NYDFS; "developers are responsible for their own compliance obligations"; "source-chain burns are irreversible"; "USDC only" (footer) | circle.com/nanopayments, retrieved 2026-12-30 |
| cirBTC "is issued by Circle International Bermuda Limited, a Class F Digital Asset Business licensed and regulated by the Bermuda Monetary Authority"; Circle Mint by Circle Internet Financial, LLC, NMLS # 1201441 | circle.com/nanopayments footnote, retrieved 2026-12-30 |
| Gateway batches "thousands of payments into a single onchain transaction", settles **net positions in bulk**, "neither party pays per-transaction fees", **EIP-3009** off-chain authorisation, requires **EOA signatures and does not support ERC-1271** | developers.circle.com/gateway/nanopayments, retrieved 2026-12-30 |
| Tempo: "Move money at internet speed — Tempo is a purpose-built blockchain for stablecoin financial products"; partner **logos** include Coupang, Deel, DoorDash, Fifth Third, MoneyGram, Shopify, SoFi, Standard Chartered, Stripe, UBS, Visa; self-reported $90+ bn annualised volume, $1+ bn stablecoin/tokenised value, 95 currencies; quote "Tempo is now Stripe's default blockchain for new features" attributed to **Patrick Collison, CEO, Stripe**; **MPP** described as "a protocol for machine payments that gives agents the ability to pay for API services", linking `mpp.dev`. Docs: MPP "Charge for your API" / "Pay for an API"; "Set Permissions & Limits" on access keys; "Collect Owner Approvals"; SDKs, CLI, MCP server | tempo.xyz and tempo.xyz/docs, retrieved 2026-12-30 |
| EIP-4844: status **Final**, Standards Track: Core, created **2022-02-25**, seven named authors; `GAS_PER_BLOB` = 2¹⁷ = 131,072, target 393,216 (**3 blobs**, 0.375 MB), max 786,432 (**6 blobs**, 0.75 MB), `MIN_BASE_FEE_PER_BLOB_GAS` = 1, `BLOB_BASE_FEE_UPDATE_FRACTION` = 3,338,477, `BLOB_TX_TYPE` = 0x03; blobs kept ~18 days | eips.ethereum.org/EIPS/eip-4844, retrieved 2026-12-30 |
| Lightning: white paper February 2015, Lightning Labs launched the network 2018; **as of March 2026** "over 17,000 public nodes and approximately 40,000 public payment channels, with a total network capacity of around 4,900 BTC"; closing a channel settles final state on the Bitcoin blockchain; onion routing; implementations LND, CLN, Eclair, LDK; bitcoin ~7 tps. Lightning Labs: "non-custodial Lightning-based financial services", Lightning Terminal, LND; news headline "Announcing pi402: Your Agent Can Now Pay for Inference with Bitcoin" (URL dated 2026-11-12) | en.wikipedia.org/wiki/Lightning_Network (oldid 1389479113 — article carries a "sources may not be reliable" banner) and lightning.engineering (page is thin: 2,257 chars), retrieved 2026-12-30 |
| Nano: "no-fee transactions and … confirmation in under one second"; block-lattice; Open Representative Voting, 67% weight; supply 133,248,297; precision 10⁻³⁰; FreeBSD; V28.2, 15 September 2025; BitGrail hack 9 February 2018, 17 million Nano ~$170 million | en.wikipedia.org/wiki/Nano_(cryptocurrency), retrieved 2026-12-30 |
| XRP Ledger: launched 2012; validators reach consensus **every 3 to 5 seconds**; **Unique Node List**; discussion of centralisation; ISC licence; 2.3.0 on 2 November 2024 | en.wikipedia.org/wiki/XRP_Ledger, oldid 1388571388, retrieved 2026-12-30 |
| Solana: launch March 2020; Apache 2.0; "several notable network outages" attributed to transaction volume; 3 August 2022 wallet hack | en.wikipedia.org/wiki/Solana_(blockchain_platform), oldid 1387581256, retrieved 2026-12-30 |
| Hedera: fees published in **USD**, charged in HBAR at the live rate; **base fee + extras** model per **HIP-1261 (Simple Fees)**; `CryptoTransfer` **$0.0001**, `TokenTransfer` **$0.001**, `TokenAssociate` $0.05, `CryptoCreate` $0.05; signature extra **$0.00001**; high-volume multiplier from 1.0×; live schedule in system file 0.0.113 | docs.hedera.com/hedera/networks/mainnet/fees, retrieved 2026-12-30 |
| BTCPay Server: "self-hosted, open-source … 0% Fees & No Third-party"; funds arrive in your wallet; hardware-wallet support; site footer "**Content** Released under MIT license". OpenNode: "lightning-fast, low-cost bitcoin payments and payouts"; instant (Lightning) or near-instant (on-chain) settlement; automatic conversion; "no fraud and chargebacks"; API/plugins/hosted pages; **no fee figure on the page** | btcpayserver.org and opennode.com, retrieved 2026-12-30 |
| Interledger Foundation: "no fees, no investors"; stewards Interledger Protocol and Open Payments; $21M+ in grants, 270+ projects, 40+ countries, 1,000+ students (undated counters); partner logos incl. Ripple, Mojaloop, Open Wallet Foundation, W3C. **Open Payments**: "an open API standard that can be implemented by financial service providers to facilitate interoperability in the setup and completion of payments for different use cases" (homepage is a **434-character stub**). **Web Monetization**: "open protocol web standard proposal", stewarded by the Interledger Foundation, implemented as a **wallet-agnostic browser extension** — "the native browser implementation continues to be developed" — one compatible wallet listed (GateHub) | interledger.org, openpayments.dev, webmonetization.org, retrieved 2026-12-30 |

**Flagged (⚠)**

| Claim | Why it is flagged |
|---|---|
| **x402 Foundation launch date** | Not in the cached page text; the announcement page was not fetched. Only the "operational launch" phrasing in the link's slug is available |
| **EIP-4844 activation date (March 2024 / Dencun), and the blob target/maximum in force today** | Activation date not stated in the EIP text and no second source fetched; the EIP's 3/6 blobs are as-written and later upgrades were not checked |
| **ERC-4337, the `mpp.dev` specification, AP2** | ERC-4337 not named in any source retrieved (only EIP-3009 and ERC-1271 were); `mpp.dev` is linked from Tempo's page and not fetched, and no governance body was retrieved for MPP; `ap2.dev` failed to scrape and AP2 has no source in the corpus |
| **Hedera Governing Council membership; Nano's spam / DoS history** | Wikipedia's "Hedera" page retrieved the **plant** article and no council page was fetched (the docs confirm only that a "governance-configured" multiplier exists); and the Wikipedia Nano version retrieved has no spam section and does not contain the word — the BitGrail failure is the only attack history present |
| **All Lightning fee levels and the open/close cost in dollars; the capacity discrepancy** | No fee figure in the retrieved article, and the legacy note's "$0.0001–$0.01 per transaction" is unsourced; legacy note (mid-2026: 2,977 BTC, peak 5,637 BTC Dec 2025) against Wikipedia **as of March 2026**: ~4,900 BTC — printed side by side in §4.2 and **not reconciled**, with no telemetry retrieved |
| **Solana fee model, priority fees, TPS and validator count; XRPL payment channels, escrow and fee; Stripe's machine-payments page** | `solana.com/docs/core/fees` failed to scrape and the Wikipedia article has none; three 404s on the XRPL docs path (the 404 page's nav confirms an Escrow page exists, page not read); `docs.stripe.com/payments/machine-payments` 404 |
| **Hedera's legacy-note "fixed $0.0001 in HBAR"; BTCPay Server's software licence; OpenNode's fee (legacy "1% flat"); licences held by OpenNode, Tempo, Lightning Labs** | Superseded: Hedera's fee is fixed in **USD**, collected in HBAR, on a base+extras model. BTCPay: only the site's "Content Released under MIT license" was retrieved, which is website content. OpenNode: no fee published on the homepage retrieved (the Pricing page was not fetched). Licences: not stated on any page retrieved |
| **cirBTC's backing; whether an unsettled Gateway authorisation can fail; whether the per-call ledger is exportable** | Not stated on the pages retrieved. The ticker suggests bitcoin and the guide does not assert it; the other two are material to the exit and the reconciliation story |
| **Tempo's $90+ bn / $1+ bn / 95 currencies; CDP's "100 million x402 payments"; x402 "audited for security"; Adyen's claim to have joined the x402 Foundation; Lightning Labs' `pi402`; the legacy note's regional, subscription, tax and market-share claims** | Vendor pages, undated and unaudited; the x402 audit report was not retrieved; Adyen's claim is recorded in `adyen_guide.md` line 362 as company-reported; `pi402` is a headline and slug date only; the legacy note is unverified secondary throughout and not used in any calculation here |
| **MAS Payment Services Act detail; MAS 2023 stablecoin framework; FATF travel rule and any de-minimis; all off-ramp, FX and conversion costs** | No MAS or FATF page retrieved (the one guessed MAS URL 404'd); nothing on off-ramp or FX costs retrieved in any jurisdiction. Owned by [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md) |

**Rejected (❌) or dropped**

| Item | Why |
|---|---|
| **BIS Quarterly Review, March 2025 (11 March 2025)** | Retrieved and read: it contains no tokenisation, micropayment or crypto-payment claim. **Dropped as a source** — cited for nothing (the brief asked for exactly this check) |
| **Three Wikipedia expectations in the brief: an Interledger article, Nano's spam history, and a "Hedera" page about the network** | `en.wikipedia.org/wiki/Interledger` returns "Wikipedia does not have an article with this exact name"; the Nano article has no spam section; the "Hedera" page retrieved the plant genus. All verified 2026-12-30 |
| **The legacy note's "OpenNode 1% flat"; its per-chain L2 fee ranges, Solana metrics, Hedera $0.0001 HBAR, XRPL $0.0001–$0.0002, Nano 0.5–2 s, and its "~$190M / ~$490M" capacity valuations** | Not on the vendor page retrieved; and the rest are undated, unsourced, and in several cases contradicted by a dated source. Printed only as the note's claims |
| **Any assertion that Tempo's logo strip represents verified partnerships; `docs.stripe.com/payments/machine-payments`** | Rejected as a class — logos are logos (§11.1). Stripe's machine-payments page returned 404, so Stripe appears here only as a name on Tempo's and OpenNode's pages |

### 17.2 What Could Not Be Verified

Recorded in full, because the gaps are as much a part of this pass's result as the verified claims.

**The failed retrievals.** (i) **`solana.com/docs/core/fees`** — the scrape failed; Solana's fee model is therefore unverified and every Solana cell in §6.5 is marked. (ii) **`xrpl.org/docs/concepts/payment-channels`** — 404 on the path, twice before this pass and a third time on 2026-12-30, and a fourth attempt on the trailing-slash path; **XRPL payment channels are unverified**, and **escrow** was confirmed only as a navigation entry. (iii) **`docs.stripe.com/payments/machine-payments`** — 404; **Stripe's machine-payments page could not be verified**. (iv) **A guessed MAS stablecoin-framework page** — 404; **no MAS source was retrieved at all this pass**, so the MAS 2023 stablecoin framework, the PSA service classes, and MAS outsourcing expectations are all unverified here and cross-referenced to [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md). (v) **`openpayments.dev` homepage** — a 434-character stub (§10.2); substance taken from interledger.org. (vi) **`ap2.dev`** — scraper failed; AP2 unverified. (vii) **`mpp.dev`** — linked, not fetched. (viii) **`en.wikipedia.org/wiki/Interledger`** — no article exists. (ix) **`en.wikipedia.org/wiki/Hedera`** — retrieved the plant article.

**The substantive gaps, by subject.** (i) **Lightning**: no fee figure exists in the retrieved article; the on-chain open/close is priced by a fee market that no source quoted, so §15.2(e) uses an assumed $1.00 and says so; and the capacity discrepancy — 2,977 BTC (legacy, mid-2026) against ~4,900 BTC (article, as of March 2026) — cannot describe one network at one time, with no telemetry retrieved, so §4.2 leaves it standing rather than picking a winner. (ii) **Every L2 fee**: the blob parameters are verified, the blob *price* is not, and neither is any L2's per-transaction fee (the legacy note's per-chain ranges are undated); §15.2(d) uses an assumed $0.005. (iii) **The blob target/maximum in force today**: the EIP's 3/6 blobs are as-written. (iv) **Hedera's council and governance**: the docs confirm governance-configured parameters exist; membership and voting are unverified. (v) **Nano's spam and attack history**: absent from the article retrieved, and a real hole, because a feeless network's availability argument depends on it. (vi) **cirBTC's backing**: the issuer, the licence and the regulator are verified; the reserve asset is not, and the guide does not infer it from the ticker. (vii) **Whether a Gateway authorisation can fail at settlement, and whether the per-call ledger is exportable**: neither is addressed on the pages retrieved, and both are material to the exit and the reconciliation story (§12.3, §16 questions 7 and 10). (viii) **All off-ramp, on-ramp, FX and conversion costs**: none retrieved, in any jurisdiction — so every business case here prices the *rail* and not the *round trip*, and says so. (ix) **Any licence held by OpenNode, Tempo or Lightning Labs**: not on the pages retrieved. (x) **The MAS framework content and the FATF travel rule and de-minimis**: no source retrieved (§13.2, §13.3). (xi) **x402 Foundation launch date, any x402 audit report, and independent (non-vendor) adoption or volume evidence for x402, MPP or the batched rails**: §14.3 turns this into the test that would settle the argument. (xii) **Legal finality**: no source retrieved addresses whether a payment in this guide's sources is a *settled* final payment in a bank's books, in any jurisdiction (§13.5). (xiii) **Cost of keys, custody, reconciliation, tax and audit**: named (§12.3) and not priced; no source prices them.

### 17.3 The Glossary

| Term | Meaning as used in this guide |
|---|---|
| **Micropayment** | A payment for which the per-settlement cost of the cheapest available rail is a non-trivial fraction of the amount, so that "settle now" versus "accumulate" changes the economics (§2.1). The legacy note's $0.001–$5 is a working range, not a standard |
| **Fee floor** | The amount below which a rail's fixed per-settlement component makes the payment uneconomic; at the legacy card arithmetic, the point where the fee equals or exceeds the amount (§2.3) |
| **F, v, A, B, G, N, N\*** | Per-settlement fixed fee; percentage fee; payment amount; boundary cost per settlement; cost of one aggregated invoice; calls per settlement; the count above which aggregation wins, `1 + G/(F+B)` (§12.1) |
| **Boundary (of a rail)** | Everything outside the near-zero-marginal-cost interior: open/close, deposit/withdrawal, bridge, off-ramp, keys, reconciliation (§3.2) |
| **Channel (Lightning) / HTLC** | A bidirectional payment channel between two nodes, funded by an on-chain transaction and closed by settling the final state on-chain ✅. HTLC — hash time-locked contract, the conditional-payment primitive of routed Lightning payments — ⚠ **is not named in the article retrieved** (§4.1) |
| **Facilitator** | The party that verifies and settles x402 payments (CDP's term) ✅; a business, not a property of the protocol (§9.2) |
| **Batched netting ledger** | The design move of §7.3: exact off-chain per-call accounting, periodic on-chain settlement of the net, the API's copy authoritative per call |
| **Blob / blob gas / proto-danksharding** | The EIP-4844 data-availability unit: `GAS_PER_BLOB` = 131,072; target 3 blobs and max 6 per block in the EIP as written ✅; "proto-danksharding" is the EIP's own stop-gap — the transaction format of sharding without sharding the data ✅ |
| **Stablecoin / cirBTC** | A stablecoin is a token designed to hold a unit of account, treated here as a given settlement asset with its issuance, reserves and regulation owned by [tokenized_assets_guide.md](tokenized_assets_guide.md). cirBTC is a token issued by Circle International Bermuda Limited, a Bermuda Monetary Authority Class F licensee ✅, **backing not verified** ⚠ |
| **EIP-3009 / ERC-1271 / ERC-4337** | EIP-3009: the off-chain transfer authorisation named in Circle's documentation ✅; ERC-1271: a contract-signature standard Circle names as **not supported** for nanopayments ✅; ERC-4337: ⚠ not verified this pass, not described here |
| **x402 / MPP / AP2** | x402: the HTTP-402-based standard under an LF Projects entity ✅, "zero protocol fees" per its own page ✅; MPP: "a protocol for machine payments that gives agents the ability to pay for API services" — Tempo's own description ✅, spec not fetched ⚠; AP2: ⚠ not verified this pass |
| **ILP / Open Payments / Web Monetization** | Interledger's protocol family and its API standard ✅ (as descriptions on foundation pages); the protocol mechanics were **not** verified ⚠; the browser-side standard, stewarded by the Interledger Foundation, implemented as an extension ✅ |
| **Non-custodial (vendor usage)** | A vendor's claim that it does not hold or control user assets ✅ (Circle's words); it does **not** resolve who is the regulated party (§13.1) |
| **Finality (three of them)** | The signature is final to the *service*; the batch is final on the *ledger*; the balance credit is final in the *provider's records*. The bank's books sit at the third (§13.5) |
| **Residual exposure / structuring in reverse** | Residual exposure: the value delivered but not yet settled, `A × calls per batch` — §7.3's $9.26 per ten-minute window on the §15 workload. Structuring in reverse: producing a large flow as millions of individually trivial payments, where the legitimate per-call operator and the evader produce the same pattern (§13.4) |

### 17.4 The Cross-References

**Owned by this guide:** the fee-floor arithmetic applied to sub-dollar settlement; the blockchain rails as micropayment rails (Lightning, L2/blob, Solana, Nano, XRPL, Hedera); the stablecoin micropayment rail and the batched-netting design move; the provider categories; x402, Interledger/Open Payments/Web Monetization, and the machine-payment turn; the count threshold `N*` and its per-rail values; the eleven-question provider checklist.

**Cross-referenced and not re-derived:** [micropayment_options_research.md](micropayment_options_research.md) (§2 cards, §3 blockchain — the legacy coverage this guide supersedes and audits, §4 aggregated billing, §5 providers, §6.1/6.3 web monetization and subscriptions, §7 comparison, §8 regions); [payment_rails_guide.md](payment_rails_guide.md) (domestic rails, the per-call domestic fee); [real_time_payments_at_scale_guide.md](real_time_payments_at_scale_guide.md); [tokenized_assets_guide.md](tokenized_assets_guide.md) (money tokenisation, §2.4 regulated stablecoin regimes, §13.2 the Payment Services Act and DPT licensing); [penny_test_guide.md](penny_test_guide.md) (§4 card testing, §5 the dual-use monitoring problem); [safr_guide.md](safr_guide.md) (MAS runtime governance for agentic finance — the authorisation half of §11.4); [singapore_fintech_payments_guide.md](singapore_fintech_payments_guide.md); [open_source_payment_systems_guide.md](open_source_payment_systems_guide.md) (BTCPay Server's open-source context); [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md); [adyen_guide.md](adyen_guide.md) (line 362 — Adyen's x402 claim); [../management/vendor_management_guide.md](../management/vendor_management_guide.md); [../technology/blockchain_technology_guide.md](../technology/blockchain_technology_guide.md); [../technology/agentic_web3_guide.md](../technology/agentic_web3_guide.md); [../technology/ai_llm/autonomous_agents_guide.md](../technology/ai_llm/autonomous_agents_guide.md).

### 17.5 The Close

**The fee floor is real and it is the least interesting of the five problems.** A card charge at the legacy note's own rate consumes 3,002.9% of a $0.01 payment (§2.3); nothing about blockchain rails changes that card's arithmetic, and nothing needs to — a monthly invoice at $0.50 for 40 million calls beats every alternative in §15 on cost.

**What blockchain rails actually sell is a change in the settlement interval**, and the interval is what an agent needs. Inside a channel or a rollup the marginal cost is genuinely near zero, and at the boundary the costs reappear: the open and the close priced by a fee market ✅, rebalancing ✅, the deposit ✅, the withdrawal ✅, the off-ramp that is a KYC event ✅, the keys ✅, and 40 million ledger entries a month ✅. The honest formulation is §3.3's: **near-zero marginal cost holds only inside a channel or a rollup, never at its boundary** — and the design that admits this, the batched-netting ledger in front of the chain (§7.3), is the one that has actually been deployed, by the issuer of the money, with a $0.000001 floor ✅ and a footer that hands the compliance obligation back to the developer ✅.

**The 2025–26 revival is agent payments, not content tipping**, and the evidence for it is that the buyer, the unit of account and the delivery model all changed at once: a script that must pay inside a request (§9.4), a dollar stablecoin instead of a volatile asset (§7.1), and a payment conditional on a delivered result (§14.2). That is a better-founded case than "the fees went to zero" — and it is still a case whose every volume figure in this guide is a vendor's own ⚠.

**For a bank the answer is a threshold, not a rail.** `N* = 1 + G/(F+B)` is a countable, documentable, revisable rule; the amount does not enter it, because a percentage fee cancels and a fixed fee is paid per settlement. What binds in amount is the rail's minimum unit (verified at $0.000001 for Circle ✅ and 10⁻³⁰ for Nano ✅) and the credit exposure you will carry between settlements (§7.3's $9.26 per window, or its $1,333 per day). **Aggregate when the count exceeds the threshold, settle per call when it does not, and price the boundary before the interior.**

**And the case against is strong enough that the bank should measure.** The fee floor has already been solved twice by simpler things; the capacity evidence for Lightning is contested and unresolved in this repository (§4.2); the custodial exit re-creates an acquirer with the licence analysis moved onto the bank ✅; the strongest demand argument requires a buyer that no vendor has yet shown to be anything but its own customer; and the worst outcome is not failure but a facility that cannot identify its counterparty by design and can be switched off by a vendor at will ✅. Both cases are printed in §14, neither is declared the winner, and §14.3 lists the four cheap tests that would settle it. **A bank that measures before it commits is not being timid; it is doing the one thing the vendors in this guide have not published.**

— Jack Liu Shurui, Solution Architect, Cymbal Bank
