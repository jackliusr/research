# CIPS: The Cross-Border Interbank Payment System

> **This guide is a deep-research reference on the Cross-Border Interbank Payment System (CIPS, 人民币跨境支付系统) — the People's Bank of China's approved wholesale system for cross-border and offshore RMB clearing and settlement, and the rail on which Bond Connect, the RMB clearing banks' surplus and a growing share of China's trade settlement resolve into central-bank money.** It owns CIPS *itself*: the operator and its governance, the rulebook and its three generations, participation and onboarding, accounts and liquidity, the settlement types (RTGS, timed net, PvP, DvP, CCP, clearing-institution lending, HKD), the information services, the message standard and ISO 20022 alignment, connectivity and certification, risk and finality, the 2026 statistics, and the comparison against the systems it is routinely confused with.
>
> **Author:** Jack Liu Shurui, Solution Architect
> **Context:** Payment system infrastructure — the cross-border RMB rail: operator, rules, participants, accounts, liquidity, settlement mechanics, windows, standards, risk, volumes
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Primary Sources:** the operator's own site, cips.com.cn — 了解CIPS, 规则指引, 申请加入, 资金托管, 上线接入, 常见问题, 业务统计, 公司概况 (all fetched 2026-12-27); 《人民币跨境支付系统业务规则》 (PDF listed 2025-12-30); 《人民币跨境支付系统业务操作指引》 (six parts, 2026) and 《人民币跨境支付系统港元业务操作指引（试行）》 (listed 2021-09-24), both read in full as PDFs this pass; 《人民币跨境支付系统参与者管理暂行办法》 as quoted on the operator's 常见问题 page; the operator's business-statistics PDFs (当年 and 历年)
> **Last Updated:** 2026-12-27
> **Companion guides:** [cnaps_guide.md](cnaps_guide.md) (CNAPS and the domestic leg; its §7 is the CIPS-in-CNAPS view), [financial_infrastructure_guide.md](financial_infrastructure_guide.md) (FMI taxonomy and settlement mechanics), [payment_rails_guide.md](payment_rails_guide.md) (rail landscape), [payments_hub_guide.md](payments_hub_guide.md) (hub architecture), [ibps_payment_connect_guide.md](ibps_payment_connect_guide.md) (the Payment Connect corridor), [nucc_netsunion_guide.md](nucc_netsunion_guide.md) (NetsUnion), [chinese_bank_core_systems_guide.md](chinese_bank_core_systems_guide.md) (core-banking systems)

---

## Table of Contents

1. [Overview](#1-overview)
2. [What CIPS Is and What It Is Not](#2-what-cips-is-and-what-it-is-not)
3. [The Operator and Its Governance](#3-the-operator-and-its-governance)
4. [The Rulebook: Three Generations](#4-the-rulebook-three-generations)
5. [Participation: Direct, Indirect and the Funds Custodian](#5-participation-direct-indirect-and-the-funds-custodian)
6. [Accounts, Money and the Domestic Leg](#6-accounts-money-and-the-domestic-leg)
7. [Settlement: RTGS, Timed Net, PvP, DvP, CCP and the Clearing-Institution Lending Business](#7-settlement-rtgs-timed-net-pvp-dvp-ccp-and-the-clearing-institution-lending-business)
8. [The Calendar, the Windows and the Cutoffs](#8-the-calendar-the-windows-and-the-cutoffs)
9. [The HKD Business and the FX Leg](#9-the-hkd-business-and-the-fx-leg)
10. [The Information Services](#10-the-information-services)
11. [Message Standards, ISO 20022 and Connectivity](#11-message-standards-iso-20022-and-connectivity)
12. [Risk, Finality and the PFMI Frame](#12-risk-finality-and-the-pfmi-frame)
13. [Volumes, Participants and the Arithmetic of Growth](#13-volumes-participants-and-the-arithmetic-of-growth)
14. [The Comparison](#14-the-comparison)
15. [The Criticism and the Case Against the Thesis](#15-the-criticism-and-the-case-against-the-thesis)
16. [A Cymbal Bank Worked Example](#16-a-cymbal-bank-worked-example)
17. [The Claims Audit](#17-the-claims-audit)

---

## 1. Overview

### 1.1 The Gap: 75 Lines Inside Another Guide

Until this file, the repository's most detailed treatment of CIPS was 75 lines — §7 ("Cross-Border Dimension") of [cnaps_guide.md](cnaps_guide.md), lines 538–614 — written as the last chapter of a guide about a different system. Those 75 lines are accurate and I re-read them before writing this one; §7.2 through §7.5 of that guide already establish the zero-balance account, the operator's PBOC clearing account, the two participant tiers plus custodian, the hybrid settlement model, the DvP question and the four corridor routes. **This guide cross-references all of that rather than re-deriving it.** What those 75 lines could not do is what a system-level guide has to do. They could not read the 2025 rulebook article by article against the operating guide that implements it; could not set out the seven-state timetable from the operator's own 运行时序; could not describe the HKD business, which runs on a completely different settlement mechanism (an agent settlement bank, not the PBOC); could not enumerate the six information services and the six message categories; could not compute a 2015–2025 volume series or reconcile the monthly statistics against the headline; and could not follow the onboarding path through 联调测试, 验收, 投产前准备, 合规保证金 and 资金托管关系 to the day the CIPS bank code is issued.

### 1.2 The Boundary

This guide owns **CIPS itself**: operator and governance, rulebook generations, participation and onboarding, accounts and liquidity, the settlement types, the information services, message standards and ISO 20022, connectivity and certification, risk and finality, the 2026 statistics, and the comparison.

Everything adjacent is another guide's property:

- [cnaps_guide.md](cnaps_guide.md) owns **CNAPS** — HVPS, BEPS, IBPS, the settlement accounts, the domestic windows. **Its §7 already owns the CIPS-in-CNAPS view**: §7.1 history, §7.2 the domestic leg, §7.3 participant tiers and standards, §7.4 DvP, §7.5 the four corridor routes (代理行 / 清算行 / NRA / 接入CIPS). Read that guide for the domestic leg, the routes and the tier taxonomy; this one does not repeat them.
- [payment_rails_guide.md](payment_rails_guide.md) owns the rail landscape; [payments_hub_guide.md](payments_hub_guide.md) owns the hub that connects to rails; [ibps_payment_connect_guide.md](ibps_payment_connect_guide.md) owns the Payment Connect corridor; [nucc_netsunion_guide.md](nucc_netsunion_guide.md) owns NetsUnion — which matters here only because clearing-institution lending is NetsUnion's and UnionPay's RMB settlement path.
- [financial_infrastructure_guide.md](financial_infrastructure_guide.md) owns the FMI taxonomy, the general treatment of settlement finality and the PFMI frame; [chinese_bank_core_systems_guide.md](chinese_bank_core_systems_guide.md) owns the bank-side systems that sit above the clearing layer.

### 1.3 The Thesis

**CIPS is a message-and-ledger layer over other people's central-bank money, not a system that holds value.** The proof is in the rules, not the marketing:

- CIPS accounts are **zero-balance accounts** — no interest, no overdraft, **zero at end of day** — and a direct participant may hold **exactly one** (Article 8).
- The operator may open a clearing account at the PBOC, segregated from its own funds, that also closes at zero, and **may not open accounts at commercial banks for CIPS settlement funds nor allow clearing funds to accumulate (不得形成清算资金沉淀)** (Article 9).
- The settlement asset is the **same PBOC settlement-account money that HVPS moves** — and, as the operating guide states it, a direct participant holding a CIPS account is *itself* an HVPS indirect participant whose direct participant is CIPS (§6.3 below). ✅ (操作指引 Parts 1, 4)

That single design choice is what makes CIPS a wholesale FMI rather than a closed ledger. It explains the strengths — it cannot fail as a credit risk because it holds no credit — and the limits: its liquidity is somebody's PBOC account, and its calendar depends on the domestic system. **Second half of the thesis: growth is a reach story, not a technology story.** What moves the 2026 numbers is the participant network and the corridors, so a bank's decision is not "is CIPS good" but "which of the four routes, and at what liquidity and compliance cost." **Corollary:** CIPS is not a SWIFT replacement (it clears and settles; SWIFT messages) and it is not a competitor to the dollar system; it is the RMB corridor's own rail. §15 prints the case against all of this at full strength.

### 1.4 What CIPS Is, in One Paragraph a Banker Would Accept

CIPS is the PBOC-approved wholesale system for cross-border and offshore RMB clearing and settlement, operated by a company — 跨境银行间支付清算有限责任公司 (CIPS Co., Ltd., 跨境清算公司) — rather than by a PBOC department. A direct participant holds one zero-balance CIPS account and a CIPS bank code; it prefunds that account each session through HVPS from its own PBOC clearing account or from a funds custodian bank's if it has none; payments it initiates one by one settle in real time gross against that prefunded balance, batches net on a timetable the operator can change with same-day effect, and whatever is left or queued is swept back to the PBOC account at the day-end of each session. Because the money is PBOC money and never CIPS's own, CIPS is a wholesale FMI with no credit risk of its own — and a liquidity and calendar dependency on the domestic system that no amount of 24-hour messaging removes. ✅ (了解CIPS; 规则 Articles 5–10, 17–19; 操作指引 Parts 1, 3, 4)
---

## 2. What CIPS Is and What It Is Not

### 2.1 The Definition, and Where It Comes From

The operator's own 了解CIPS page is the shortest accurate definition available, and it is worth quoting in the original because every word is load-bearing:

> 人民币跨境支付系统（Cross-border Interbank Payment System, 简称CIPS）是经中国人民银行批准专司人民币跨境支付清算业务的批发类支付系统 … 是我国重要的金融市场基础设施。
> ✅ (cips.com.cn 了解CIPS, fetched 2026-12-27)

Read the components: **经中国人民银行批准** (approved by the PBOC — approval, not ownership), **专司** (dedicated exclusively to), **人民币跨境支付清算业务** (cross-border RMB payment clearing business), **批发类支付系统** (a wholesale payment system), **我国重要的金融市场基础设施** (an important financial market infrastructure of China). The same page dates Phase 1 to **October 2015** and Phase 2 full production to **May 2018**, and asserts that CIPS follows the PFMI and the Core Principles for Systemically Important Payment Systems "in system design, rule-making and other respects" (§2.4 and §12.4 examine that claim). Note what the definition does *not* say. It does not say "RTGS" (CIPS is hybrid), does not say "24 hours" (it is 5×24+4), does not call CIPS a component of CNAPS, and does not call it a bank. Those absences are the subject of the rest of this section.

### 2.2 Not a PBOC Department, Not a CNAPS Component

Three negative formulations matter for anyone drafting a corridor paper:

- **Not a PBOC department.** Article 3 of the business rules defines the operating institution (运营机构) as **a company-form legal person approved by the PBOC** that provides cross-border RMB clearing and settlement services to onshore and offshore participants, and adds that **the PBOC supervises and guides its business in accordance with law** (中国人民银行依法对运营机构的业务进行监督和指导). ✅ (《人民币跨境支付系统业务规则》 Article 3, 2025) The operating guide repeats it and adds that the company "负责建设和运营 CIPS". ✅ (操作指引 Part 1, §1.5) Contrast CNAPS, where the systems are run by the PBOC's own settlement institution — see [cnaps_guide.md](cnaps_guide.md) §1.1.
- **Not a CNAPS component.** Legally it is a separate system with its own operator, its own rulebook and its own participant register. Operationally it *rides* CNAPS: its settlement funds sit in a PBOC clearing account, and it moves them over HVPS with HVPS message types (§6.3). The distinction between *legal separateness* and *operational dependence* is the whole story of this guide.
- **Not a bank, not a securities depository, and not a holder of value overnight.** Article 8: funds in a CIPS account **belong to the direct participant that opened it, not to the operator's own property** (CIPS 账户内资金属于开立该账户的直接参与者，不属于运营机构自有财产). ✅ The securities leg of any DvP lives in the domestic CSDs; CIPS settles the cash leg only (see [cnaps_guide.md](cnaps_guide.md) §7.4 and [financial_infrastructure_guide.md](financial_infrastructure_guide.md)).

### 2.3 Clears, Settles, or Transmits: Three Words Used Loosely

Trade usage blurs three distinct things, and the rule text is precise about which CIPS does:

| Function | Does CIPS do it? | Evidence |
|---|---|---|
| **Transmit the message** between participants | Yes | Information business (信息类业务) is expressly defined: using CIPS "as a message transmission channel" for queries, cancellations, status enquiries and free-format messages ✅ (操作指引 Part 5, §3) |
| **Clear** — compute what each participant owes, net batches, organise the settlement of DvP/PvP/CCP legs | Yes | Timed net settlement of batch payments; batch packets are netted and the net result submitted to the queue ✅ (规则 Article 17; 操作指引 Part 5, §2.3) |
| **Settle** — discharge the obligation in final, irrevocable money | Yes, by **debiting and crediting CIPS accounts** whose funding is PBOC money | 规则 Article 19 §2: RTGS payments become irrevocable "after successfully debiting the initiating direct participant's CIPS account and crediting the receiving direct participant's CIPS account" ✅ |
| **Hold the settlement asset** | **No** | Articles 8–9; zero balance at 场终/日终 |

So the accurate sentence is: **CIPS clears and settles RMB obligations by book-entry across zero-balance accounts, and transmits messages; the value it moves is central-bank money that lives in PBOC clearing accounts and is swept in and out over HVPS.** Anyone who writes "CIPS holds the liquidity" or "CIPS is a nostro" has the mechanism wrong.

### 2.4 The PFMI Claim, Examined

The 了解CIPS page states that CIPS's construction and operation have always complied with unified international standards and that, in system design and rule-making, CIPS complies with and implements the **Principles for Financial Market Infrastructures (PFMI)** and the **Core Principles for Systemically Important Payment Systems**. ✅ (了解CIPS, fetched 2026-12-27) Three observations, stated plainly:

1. **It is a self-declaration.** It appears on the operator's marketing/definition page. No *assessment* by the PBOC, a foreign central bank or an independent assessor is cited on that page, and the phrase "遵守统一国际准则" is a claim about its own conduct.
2. **The rulebook supports the substance without naming PFMI.** No article of the 30 mentions "PFMI", "ISO 20022", "SWIFT", "5×24+4", sanctions or fees ✅ (rule text, read in full this pass). The PFMI-relevant provisions are there in substance — legal basis (Art. 1, 3), money settlement in central-bank money (Art. 9–10), finality (Art. 19), credit/liquidity risk controls (Art. 12, 17–18, 22), operational risk and BCP (Art. 23–26), access and tiered participation (Art. 5–7), governance and transparency (Art. 6, 15, 28, 29) — but they are expressed in Chinese regulatory language, not in PFMI numbering.
3. **No PFMI disclosure report was found.** See §12.4 and §17.2. The operator's 信息公开 section, as published, carries only one document (《跨境清算公司所属全级次企业名单》, a list of group companies); there is no PFMI disclosure report, no annual report with a risk section, and no quantitative disclosure of net debit caps, liquidity requirements or loss-sharing. **The claim is not false; it is unverified at the granularity the PFMI expects of a systemically important payment system.**

---

## 3. The Operator and Its Governance

### 3.1 Names, Places, People

The operator's full name is **跨境银行间支付清算有限责任公司**, rendered by the company itself as **CIPS Co., Ltd.** and shortened on its own pages to **跨境清算公司**. ✅ (公司概况, fetched 2026-12-27) A third rendering circulates in English-language material — "Cross-border Interbank Payment Clearing (Shanghai) Co., Ltd." — which is how [cnaps_guide.md](cnaps_guide.md) §7.1 refers to it; the company's own site uses "CIPS Co., Ltd." This guide uses **CIPS Co., Ltd. (跨境清算公司)**. As published on the 公司概况 page (fetched 2026-12-27):

- **Headquarters:** 上海市黄浦区中山南路100号金外滩国际广场, postcode 200010; contact@cips.com.cn; service hours Mon–Fri 09:00–17:30 UTC+8.
- **Beijing branch:** 北京市西城区闹市口大街1号院长安兴融中心4号楼12层, 100031.
- **Mission line:** "哪里有人民币，哪里就有CIPS服务" (Wherever there is RMB, there is CIPS service), with the framing 市场化、法治化、国际化 (market-oriented, rule-of-law, internationalised).
- **Leadership, as named on the page:** 党委书记、董事长 **汪洪波**; 党委副书记、总裁 **陈劲**; 党委委员、纪委书记 毛广玉; 党委委员、副总裁 谢铉洋、万泰雷、张明珅. ⚠ Leadership rosters change; this is what the site said on the fetch date, and nothing more.
- **Not published:** the founding date and registered capital are absent from the 公司概况 page. ⚠ Do not source either from this guide.

The site's 公司新闻 listing (first page read 2026-12-27) shows a working corporate calendar: a 2026年第二次董事会和股东会会议 held under chairman 汪洪波 with "董事和股东单位代表" (directors and shareholder-unit representatives) attending; meetings with the Bank of Georgia deputy governor, the National Bank of Kazakhstan governor, the HKMA deputy chief executive; a September 2026 signing with 11 foreign institutions covered by CCTV. ⚠ These are press items, dated and cited, and they evidence that a board, a shareholders' meeting and a shareholder-unit channel exist — they do not name the shareholders.

### 3.2 Ownership: What Is Published and What Is Not

**The company does not publish its ownership list.** The 信息公开 section carries only 《跨境清算公司所属全级次企业名单》 (a list of companies in the group, PDF dated 2023-09-12). The 公司概况 page does not state shareholders, and the 公司新闻 items refer to "股东单位" generically. ✅ (信息公开 and 公司概况, fetched 2026-12-27)

This is a gap worth naming rather than filling. CIPS's shareholder question is asked constantly in corridor papers because it bears on governance and on the plausible answer to "whose institution is this?" — and the honest answer from primary sources is: **a company-form legal person with a board and a shareholders' meeting, under PBOC supervision and guidance by rule, whose shareholder register the operator does not publish.** Anyone asserting a shareholding structure is working from a source this guide could not verify. ⚠ Cross-referenced from no source; treat as unknown.

What *is* published about governance: the rules establish the regulatory relationship, not the corporate one. Article 3 (PBOC approves; PBOC supervises and guides), Article 29 (PBOC interprets the rules), Article 6 (the operator makes participant management measures and **files them with the PBOC for record** after assessment and consultation), Article 27 (operating guides and participant agreements are **reported to the PBOC**), Article 28 (the operator formulates and publishes the message standard). ✅

### 3.3 What "Operator" Means in Rule Language

**运营机构** is a defined term with duties attached, and the rulebook assigns them rather than assuming them: it **is** the PBOC-approved company-form legal person, supervised and guided by the PBOC (Art. 3); **shall open** CIPS accounts for bank-type direct participants and, as business requires, for FMI-type ones (Art. 5); **shall formulate** participant management measures covering admission, exit, reporting and risk, and **file them with the PBOC** (Art. 6); **manages** the admission and exit of funds custodian banks (Art. 7); **shall publish** the business calendar and operating sequence (Art. 15); **may adjust** netting sessions and times **with same-day effect** (Art. 17); **may cancel** queued urgent items on instruction, except netting results and CCP business (Art. 19); **shall build** a risk-management framework and systems covering liquidity, business, operational and other risks (Art. 22); **shall issue** operating guides and **sign agreements** with direct participants, reporting both to the PBOC (Art. 27); and **formulates and publishes** the message standard, which must implement AML requirements (Art. 28). Articles 23–26 add BCP, incident warning, **backup systems and periodic production/backup switchover drills**, and mutual notification on failure.

Plus, from the operating guide: the operator is the party that **evaluates acceptance (验收)**, **issues the CIPS bank code**, **sets the minimum funding limit** and **notifies the funds custodian bank** when an overseas direct participant goes live. ✅ (操作指引 Part 2 §2.1.3; Part 4 §3.1)

Read the list as a whole and the "operator" in CIPS is narrower than a central bank and wider than a utility: it is a licensed rule-maker with a delegated gatekeeping function, whose rules and participant agreements go to the PBOC for record, whose interpretation disputes go to the PBOC (Art. 29), and whose system settles nothing except by moving PBOC money.

### 3.4 The Role Table

| Actor | Legal position | What it holds | What it can do | What it cannot do |
|---|---|---|---|---|
| **PBOC** | Approves the system, supervises and guides the operator (Art. 3), interprets the rules (Art. 29), holds the clearing account (Art. 9), approves funds-custodian **mechanism** rules via filing (Art. 6) | The settlement money (in the operator's segregated clearing account) | Make the rules; interpret them; supervise; extend/adjust HVPS windows that CIPS's calendar depends on | It is not the operator; it does not run CIPS day to day |
| **Operator (CIPS Co., Ltd.)** | Company-form legal person approved by the PBOC (Art. 3) | No participant money; its own fee account; a segregated PBOC clearing account | Open CIPS accounts; admit and exit participants and custodian banks; set minimum funding limits; change netting sessions same-day; publish calendar; issue message standard; run acceptance | May not hold participant settlement funds at commercial banks or let clearing funds accumulate (Art. 9); may not overdraw its PBOC account |
| **Direct participant** | Onshore or offshore institution with a CIPS account and a CIPS bank code (Art. 5) | **Its own** CIPS account balance (Art. 8); either its own PBOC clearing account or a custodian relationship | Initiate payments RTGS or in batches; request message permissions per function (Art. 12); reorder its queue within a priority (Art. 18); cancel queued urgent items except netting/CCP (Art. 19); use its local date as client value date (Art. 20) | One CIPS account only; may not overdraw; must be logged in through processing hours (bank-type, Art. 13); must fund to the minimum limit or cannot transact |
| **Indirect participant** | Institution with a CIPS bank code but **no CIPS account**, entrusting a direct participant (Art. 5) | Nothing at CIPS; an RMB account with its direct participant in practice | Send payments through its direct participant; hold relationships with more than one direct participant | Holds no CIPS account (Art. 8); registers only via a direct participant (§5.5) |
| **Funds custodian bank** | A qualifying **bank-type direct participant** acting for another direct participant (Art. 7) | Nothing of its own in the arrangement; it uses its PBOC clearing account on the principal's behalf | Inject, pre-inject, increase and decrease liquidity for its principal; receives the operator's notices on its behalf | Must be an HVPS direct participant with a PBOC clearing account and meet six conditions (§5.6); must have a signed service agreement |
| **Agent settlement bank (HKD business only)** | A bank entrusted by the operator to settle the HKD clearing results CIPS sends it | Direct participants' HKD special accounts | Settle HKD clears; provide overdraft and pledged financing to direct participants | Distinct from the PBOC-account model used for RMB — see §9.2  ✅ (规则 Articles 3, 5–10, 12, 13, 15, 17–20; 操作指引 Parts 1, 2, 4; 港元业务操作指引 Articles 3–9, 26–27) |
---

## 4. The Rulebook: Three Generations

### 4.1 2015, 2018, 2025

| Generation | Instrument | Status | Verification |
|---|---|---|---|
| **Phase 1 rules (2015)** | The original business rules issued with Phase 1, October 2015 | Superseded | ⚠ **text and document number not obtained**; existence implied by the 2018 revision and the 2025 repeal clause. Do not cite a number for these from this guide |
| **2018 revision** | **《人民币跨境支付系统业务规则》, 银发〔2018〕72号** | **Repealed 1 February 2026** | ✅ number verified **from the 2025 rule text**: Article 30 — "《人民币跨境支付系统业务规则》（银发〔2018〕72 号文印发）同时废止". ⚠ the 2018 *text* was not obtained |
| **2025 revision** | **《人民币跨境支付系统业务规则》, 银发〔2025〕248号**, effective **1 February 2026** | **In force** | ✅ effective date and repeal: Article 30. ✅ document number: cited on the operator's 常见问题 page against Article 5. ⚠ the PDF prints the 附件 only, **no number and no signature date**; the 2025-12-19 date and 国务院公报 2026年第5号 are cross-referenced from [cnaps_guide.md](cnaps_guide.md) §7.1 and **not re-verified this pass** |

State the gap precisely, because corridor papers get it wrong: **the site lists the rules PDF as dated 2025-12-30; secondary sources say issued 2025-12-19; the PDF itself carries neither date.** The only date the text fixes is the effective date. ✅ (Article 30) It is a PBOC *institutional* document (银发), not a State Council regulation: Article 1 gives its basis as the Law of the People's Bank of China and relevant laws and regulations. ✅

### 4.2 What the 2025 Rules Govern

**30 articles, 6 chapters**: 总则 (Art. 1–4), 账户管理 (Art. 5–10), 业务处理 (Art. 11–16), 结算机制 (Art. 17–21), 风险管理与应急处置 (Art. 22–26), 附则 (Art. 27–30). ✅ (read in full) The scope is narrow by design (Article 2: the operating institution and CIPS participants). The rules govern **who may participate, what they hold, how they process, how settlement works, how the system is kept running, and how the text is interpreted and repealed.** They do **not** govern fees, sanctions, the number of netting sessions, the hours, the message catalogue or the PFMI. Commit the dispatch note to memory: **no article mentions "5×24+4", ISO 20022, PFMI, SWIFT, sanctions or fees.** ✅ Two articles do the legal work the marketing does not. **Article 6** obliges the operator to issue participant management measures covering admission, exit, reporting and risk, to carry "participant management subject responsibility", and to **file them with the PBOC for record** after assessment and consultation. **Article 27** obliges it to issue operating guides, sign agreements with direct participants, and **report both to the PBOC**; it is also the hook for foreign-currency business (§9). The rulebook is thin because the detail lives in a filing-governed instrument the PBOC sees and the public mostly does not.

### 4.3 The Companion Instruments

| Instrument | Listed | Structure | What it adds |
|---|---|---|---|
| **《人民币跨境支付系统业务操作指引》** | **2026-07-15** | **6 parts**: 总体要求, 业务准备, 运行时序安排, 账户与流动性管理, 业务处理, 计费管理 | Timings to the minute; the five liquidity operations; funding and queue formulas; message identifiers (cips.xxx, hvps.xxx); 圈存资金 and 净借记限额 mechanics; fee *categories* |
| **《…港元业务操作指引（试行）》** | **2021-09-24** | **12 chapters, 65 articles** + 2 annex forms | The HKD business: agent settlement bank, HKD special accounts, two settlement sessions, a four-state timetable |
| **《人民币跨境支付系统参与者管理暂行办法》** | The 常见问题 page dates it to **November 2023**, issued by 跨境清算公司 under PBOC guidance | Articles cited: 5, 6, 7, 15, 16, 21, 24 | The admission tests, application materials, indirect registration, relationship changes. **This, not the 业务规则, is what the application pages cite**  ✅ (both guides read in full this pass; 常见问题 and 申请 pages) |

That third point is a frequent citation error: **the application pages cite the 办法 (Articles 6, 7 for direct; 16 for indirect; 21 and 24 for changes), not the 业务规则.** A paper that says "the CIPS Business Rules require the applicant to submit…" is citing the wrong instrument. ✅ The operating guide adds a fact no secondary source carries: the technical access requirements live in **《人民币跨境支付系统技术接入指南》 (Q/CIPS 0002)** — a company standard, where leased-line counts, PMTS-CAE deployment and the acceptance checklist are specified ✅ (操作指引 Part 2 §2.1.1).

### 4.4 What Changed, and What I Cannot Prove Changed

**I do not have the 2018 text, so I cannot diff it against the 2025 text.** What follows lists provisions a reader should check against 银发〔2018〕72号, with why each matters — not a verified change list. ⚠ Inference from the 2025 text alone.

| # | Provision | In one line | Why it looks like a revision target |
|---|---|---|---|
| 1 | **Art. 5** | **Bank-type** (account *shall* be opened) vs **FMI-type** (account **as business requires**); indirect participants hold a bank code and no account | The two-type split is structural; FMI-type accounts are opened only where needed |
| 2 | **Art. 7** | An **overseas** applicant **may entrust** a qualifying direct participant as **funds custodian bank**; operator manages custodians' entry and exit | The provision that makes the overseas-direct model work |
| 3 | **Art. 8** | Zero-balance, no interest, no overdraft, end-of-day zero; funds belong to the participant; **one account per direct participant** | Account discipline tightened; governs how a group structures participation |
| 4 | **Art. 9** | Segregated **PBOC** clearing account, zero at day-end; **no commercial-bank accounts; no accumulation of clearing funds** | The clearest statement of design philosophy in the rulebook |
| 5 | **Art. 11** | Bank-type act on client instruction or indirect entrustment, individually or in batches; FMI-type act for their systems' functions **and may not expand scope, objects or business scenarios without approval** | An explicit mandate fence on FMI-type participants |
| 6 | **Art. 12** | Message permissions **by business function**; **netting permission additionally requires the operator's settlement risk management requirements** | Ties netting access to a risk standard |
| 7 | **Art. 15** | Operator **shall publish** calendar and operating sequence; participants submit within published times | Makes the timetable a legal obligation (§8) |
| 8 | **Art. 17** | Hybrid: RTGS individually, **timed net** for batches; **operator may adjust netting sessions and times, same-day effect**; PvP, DvP, CCP supported | The same-day adjustment power is operationally striking |
| 9 | **Art. 18** | Two queues, priorities within urgent, **FIFO within priority**; reorder **within** a priority only | A precise, reportable queue discipline |
| 10 | **Art. 19** | Cancellation of queued urgent items except netting and CCP; RTGS irrevocable on debit/credit; **timed net irrevocable once netted**; queued and unconfirmed returned at end of day | The finality article (§7.3) |
| 11 | **Art. 20** | The processing notice is the **booking basis**; the participant **may use its own local date** as client value date | An offshore-friendly value-dating rule |
| 12 | **Art. 27** | Operator issues guides and reports them to the PBOC; **separate guides for cross-border HKD and other foreign-currency business** | A foreign-currency mandate grounded in the rules |
| 13 | **Art. 28** | Operator formulates and publishes the message standard; **must implement AML requirements**; participants adapt to the latest | Cites AML in the message-standard article ✅ (all 13 quoted from the 2025 text) / ⚠ ("revision target" is inference). Two supporting dates: the operator dates the 参与者管理暂行办法 to **November 2023** ✅ (常见问题) — i.e. the 办法 predates the 2025 rules and the 2025 rules adopt it as an implementation layer rather than writing the tests into the rulebook. |

---

## 5. Participation: Direct, Indirect and the Funds Custodian

### 5.1 Two Tiers and a Workaround

Article 5 draws exactly two tiers: **direct participants** (account + CIPS bank code + direct access) and **indirect participants** (bank code, no account, access through a direct participant); Article 7 adds the **funds custodian bank**, which is not a tier but a service one direct participant buys from another. ✅ [cnaps_guide.md](cnaps_guide.md) §7.3 covers this taxonomy and its industry shorthand; this section adds what the rulebook and the 办法 specify.

**The CIPS bank code (CIPS 行号)** is **the participant's unique identity in CIPS**, generated and assigned by 跨境清算公司 from the information submitted at application ✅ (操作指引 Part 1 §1.4). Two operational details from the acceptance process: the go-live notice carries **the CIPS bank code, the HVPS indirect-participant bank code, the effective date, the business permissions and the minimum funding limit**, and the operator then completes set-up (create code, open account, grant permissions, set date) with the participant becoming active automatically on the date ✅ (操作指引 Part 2 §2.1.3; 上线阶段 page). The pairing of CIPS bank code with HVPS indirect-participant bank code is not a coincidence — §6.3.

### 5.2 Bank-Type and FMI-Type Direct Participants

Article 5 distinguishes them by whether the operator **shall** or **may** open an account: "运营机构应当为银行类直接参与者开立 CIPS 账户，应当根据业务需要为金融市场基础设施类直接参与者开立 CIPS 账户" ✅. Article 11 distinguishes them by mandate: bank-type process payments **per client instruction or indirect participants' entrustment**, individually or in batches; FMI-type act **according to their trading, securities-settlement or central-counterparty systems' needs** and **may not expand scope, objects or scenarios without approval** ✅. Article 13 distinguishes them by login duty: bank-type must be logged in **throughout CIPS processing periods**; FMI-type **during overlapping business hours** ✅ (compare the HKD guide, where an FMI-type participant not moving its own funds need not open an agent-bank account — §9.2). In practice the FMI-type category is where the **securities settlement systems** (the SSS in the message name), **central counterparties** (cips.131/132) and **clearing institutions** for e-wallets (cips.151) sit — which is why §7 describes four settlement flows.

### 5.3 The Access Tests: What the 办法 Actually Requires

The strongest citable finding in this chapter, quoted on the 常见问题 page against 《参与者管理暂行办法》第五条 ✅ (fetched 2026-12-27).

**Direct participants — six conditions:**

1. A **lawfully established banking financial institution or FMI operator** etc., with legal-person status or being a branch designated by the legal person;
2. **Good RMB settlement capability** — for a banking institution, **any one** of: **≥ top 10%** of legal entities globally or in its own country/region, by **business volume processed through CIPS in the previous year**; **top 15% with average annual business growth above 20% over two years**; **top-ranked or distinctive** in international settlement volume in its country/region last year; **a business speciality** facilitating international RMB use and cross-border settlement;
3. Infrastructure and technology capability;
4. A **workable liquidity risk prevention and resolution plan**;
5. Sound business, compliance, risk and system management;
6. Good financial standing, credit and reputation.

**Application materials (Article 6):** application form; operating qualification proof (business licence, financial permit, or overseas registration documents with Chinese translations); **audited financial reports for the last three years plus the most recent credit rating**; business management systems; contingency plan. **Applicants within the same financial group are exempt from items (2) and (3)** — the qualification proof and the three years of accounts. **Assessment:** completeness plus business, technical, risk and compliance capability; the operator notifies admissions and gives reasons for refusals. ✅

Read the four capability routes as a banker would: **route 1 is a volume test, route 2 a growth test, route 3 a ranking test, route 4 a "policy fit" test.** Only the first two are quantifiable before applying. That is deliberate: it admits a bank whose CIPS volume is small if it is systemically important to RMB internationalisation in its market, and screens out a bank whose only case is size at home.

### 5.4 "Class 1 / Class 2" and Why the Rule Does Not Use It

Market material splits direct participants into "class 1" (CNAPS/HVPS account **and** CIPS account) and "class 2" (CIPS account only, funding through a custodian). [cnaps_guide.md](cnaps_guide.md) §7.3 flags this correctly: **trade shorthand, not the rule's taxonomy** ✅. The rule's categories are bank-type vs FMI-type direct participants, plus the presence or absence of a PBOC clearing account via a custodian (Article 10). Say "direct participant with its own PBOC clearing account" or "direct participant using a funds custodian" — "class 1/2" invites the error that a "class 2" participant holds something at the PBOC (it does not) or that it is a lesser legal status (it is the same status, different funding route).

### 5.5 Indirect Participants

**Conditions (办法 Article 15):** a lawfully established banking financial institution or similar with legal-person status or designated branch; good RMB settlement capability; sound business, compliance, risk and system management; good reputation ✅ (常见问题). **Mechanics (Article 16):** the applicant **must entrust a direct participant to submit the registration**; the **direct participant vets it against the indirect-participant conditions**; then submits the 间接参与者资格注册表 to the operator ✅. Non-bank financial institutions must contact the direct participant in advance for supplemental material requirements ✅. On registration the operator **creates the bank code and an effective date** and **broadcasts the new indirect participant to all direct participants** before it takes effect ✅.

Three consequences to plan for. **The direct participant is the gatekeeper** — an indirect relationship is a credit and compliance decision for the sponsor, not an entitlement. **Information and relationship changes route the same way**: indirects change base information (Article 24) and add or cancel a relationship (Article 21) **through their direct participant**, with cancellation requiring the sponsor's agreement ✅ (申请 pages). And **one indirect participant may hold relationships with more than one direct participant** — the rule text, the operating guide and the HKD guide (Article 19) agree ✅; [cnaps_guide.md](cnaps_guide.md) §7.3 says the same, and it is the most useful fact about indirect participation for a bank seeking redundancy.

### 5.6 The Funds Custodian Bank

**The rule (Article 7):** an overseas institution applying to be a direct participant **may entrust a qualifying direct participant as its funds custodian bank (资金托管行)**; custodian admission and exit is the operator's ✅.

**When it is mandatory.** The 资金托管 page is unambiguous: **an overseas bank applying to be a direct participant that has not joined the HVPS and has not opened a PBOC clearing account shall choose a funds custodian bank** to handle injection and injection increase on its behalf ✅. "As needed" in the onboarding step name means *as needed by this rule* — for such a bank it is not optional.

**Six conditions to be a custodian bank** ✅ (资金托管 FAQ, fetched 2026-12-27): (1) a **direct participant of the PBOC HVPS holding a PBOC clearing account**; (2) good financial standing and credit; (3) a sound internal liquidity risk control system; (4) **experience providing RMB agency clearing to overseas banks**; (5) a defined target client base or plan; (6) **no record of violating CIPS business rules and seriously disrupting business order in the last 3 years**. Application: form + business plan; operator evaluates; on passing the applicant **completes system modification and passes acceptance**. Contact qsb@cips.com.cn.

**The list — 17 banks as of November 2026:** 中国工商银行, 中国建设银行, 中国银行, 中国农业银行, 交通银行, 渣打银行（中国）, 兴业银行, 中国民生银行, 汇丰银行（中国）, 江苏银行, 中信银行, 中国银行（香港）, 星展银行（中国）, 中国光大银行, 大华银行（中国）, 招商银行, 厦门国际银行. ✅ (资金托管 page)

**The composition is the point.** All Chinese-headquartered, plus four **onshore entities** of foreign banks (Standard Chartered China, HSBC China, DBS China, UOB China) and one offshore Chinese group entity (BOCHK). **No purely offshore bank appears.** A Singapore-incorporated applicant must use a Chinese bank or the **onshore entity** of a bank it already deals with — which is why this is the practical route for most overseas direct participants, and why §15 calls it a workaround rather than a fix.

**Registration:** the overseas direct participant and the custodian submit a registration form, a copy of the service agreement, and anything else required; **submission is expected no later than three months after the direct participant signs the 参与者服务协议** ✅ (建立资金托管关系（按需） page).

### 5.7 The Eight-Step Onboarding Flow

| # | Step | What the sub-page requires |
|---|---|---|
| 1 | **制定接入方案和工作计划** | A plan and schedule against the 技术接入指南 and 报文交换标准, **both latest edition** |
| 2 | **系统开发和资源准备** | **Leased lines** — three access centres: **Shanghai and Wuxi primary/backup, Hong Kong transit**; connect with **2 or 4 leased lines**, or via Hong Kong. **Transport** — dedicated software **PMTS-CAE**. **Message layer** — modify or build an internal system against the latest 报文标准, integrated for STP. **Two environments** — test and production, separate |
| 3 | **联调测试** | Connect test environments; apply through the **CIPS automated test service platform (atp.cips.com.cn)**, opened by emailing itsupport@cips.com.cn from an institutional-domain address with "Chinese name + BIC + public IP"; the IP must be **fixed and internet-reachable** |
| 4 | **验收** | Apply on the **CIPS 全球统一服务平台 (service.cips.com.cn)**; **onsite and remote acceptance**: **technical** (site/机房/hardware/operations check; PMTS-CAE network and host environment; client-software validation across business scenarios) and **business** (message specification, automatic sorting, automatic conversion, linked posting — **STP capability is tested**) |
| 5 | **投产前准备** | Calibrate the **minimum funding limit** (§6.5); production-environment checklist; **digital certificates** (two codes issued, certificate downloaded and imported into the signing server); **business-permission application** |
| 6 | **合规保证金（按需）** | §5.8 |
| 7 | **建立资金托管关系（按需）** | §5.6 |
| 8 | **上线阶段** | Confirm the date; operator generates the **PMTS-CAE production configuration**; connectivity and **redundancy verification**; **base data package**; then the **go-live notice** with CIPS bank code, HVPS indirect bank code, effective date, permissions and minimum funding limit  ✅ (上线接入 page and its eight sub-pages, dated 2025-12-11/15, read this pass) |

Three deadlines are contractual rather than advisory: **12 months** from signing the service agreement to completed access — missing it without written notice at least a month ahead and an agreed revised plan means **re-applying from the start** ✅ (Part 2 §2.1.1); **3 months** from first acceptance attempt to passing, beyond which **re-apply** ✅ (Part 2 §2.1.2, §2.2.3); and **batch (netting) permission requires at least 3 months on CIPS with no violation of the participant conduct rules in the last 3 months** ✅ (Part 2 §2.2.1.1) — the operational expression of Article 12's "netting permission requires meeting the operator's settlement risk management requirements".

### 5.8 The Compliance Deposit

The 合规保证金 sub-page (fetched 2026-12-27) is short, specific and almost never quoted:

> 合规保证金适用于在中华人民共和国境内无商业存在的CIPS境外银行类直接参与者，用于保证其遵守人民币跨境业务相关法律法规、规章制度、CIPS相关规则，以及承担因其违规违约所造成的损失。… **合规保证金金额应不低于注资最低限额的15%**，特殊情形报相关金融监管部门同意后核定。

In English: **it applies to CIPS overseas bank-type direct participants with no commercial presence in the PRC; it secures compliance with RMB cross-border laws, regulations, rules and CIPS rules, and liability for losses caused by breach; and it must be at least 15% of the minimum funding limit**, special cases being set after agreement of the relevant financial regulator. "Commercial presence" is defined on the page as a legal person or branch established and operating in the PRC to provide services, **including parent, branch and subsidiary** (包括母行、分行和子行). ✅

**This entry cost appears in no summary of CIPS participation**: a bank with no PRC entity posts a bond sized off its own liquidity requirement, **on top of** the liquidity itself. Whether the deposit is cash, a guarantee or a pledge is **not stated** — ⚠ do not assume. Note the asymmetry: a foreign bank *with* a PRC subsidiary is outside the deposit's scope but inside the onshore regulatory perimeter instead.

---

## 6. Accounts, Money and the Domestic Leg

[cnaps_guide.md](cnaps_guide.md) §7.2 explains how CIPS settles inside CNAPS and §3.3 the PBOC settlement account at the centre of CNAPS. This section adds what the rule text and the operating guide specify about the accounts themselves, without re-deriving the CNAPS mechanics.

### 6.1 The Zero-Balance Account

**Article 8, in full, is the constitution of the account:**

> 运营机构为直接参与者开立的 CIPS 账户应当为零余额账户，该账户不计息、不得透支，场终（日终）余额为零。CIPS 账户内资金属于开立该账户的直接参与者，不属于运营机构自有财产。
> 运营机构应当统一管理参与者的账户。一个直接参与者在 CIPS 只能开立一个零余额账户。间接参与者在 CIPS 不开立账户。

Six rules in two paragraphs: **zero balance; no interest; no overdraft; zero at 场终 and again at 日终; the funds are the participant's, not the operator's; one account per direct participant; none for indirect participants.** ✅ The double-zero matters because CIPS has **two clearing points per 24-hour cycle** — the day session's 17:00–17:30 and the night session's 08:00–08:30 — with the account **re-funded between them**. A participant's liquidity therefore exists in two self-contained shots per cycle, not one continuously rolled balance. ✅ (操作指引 Part 3 §4.1–4.2) And "one account only" means **a group cannot give two entities under the same legal person two CIPS accounts**: different legal persons need different participants, the same legal person cannot hold two. Volume is pushed onto one direct participant per legal entity, or onto indirect participation. ✅ (Article 8)

### 6.2 The Operator's PBOC Account and the No-Accumulation Rule

**Article 9:**

> 根据 CIPS 业务需要，运营机构可在中国人民银行开立清算账户，用于集中存放参与者办理 CIPS 业务的结算资金，与运营机构其他用途资金分户核算。直接参与者依据其 CIPS 账户余额享有相应权益。该账户不得透支，场终（日终）余额为零。
> 运营机构不得在商业银行开立账户存放 CIPS 参与者办理 CIPS 业务的结算资金、不得形成清算资金沉淀。

Three design statements: the operator's account at the PBOC is **segregated by sub-ledger** from its other funds; **direct participants' rights follow their CIPS balances** (the beneficial interest is theirs, held pooled at the PBOC); and **the operator may not hold CIPS settlement funds at commercial banks and may not allow clearing funds to accumulate (不得形成清算资金沉淀)**. ✅ Read the prohibition for what it forbids: (a) commercial-bank deposit-taking of the float, and (b) any accumulation of a clearing float at all. Combined with the zero-balance rule there is **no point in the day at which CIPS holds participant value**; what sits in the PBOC account is a transient position collateralising the day's clearing. That is why §15's "credit risk" criticism has nothing to bite on.

### 6.3 A Direct Participant Is an HVPS Indirect Participant of CIPS

This is the mechanism, from the operating guide, and the most illuminating passage in the corpus:

> 在 CIPS 开立账户的直接参与者，应当同时作为 HVPS 间接参与者，**且其所属的直接参与者为 CIPS**。CIPS 账户流动性管理通过 HVPS 实现。 ✅ (操作指引 Part 4 §1.2)

**CIPS is itself an HVPS direct participant, and every CIPS direct participant is registered in HVPS as an indirect participant whose direct participant is CIPS.** The message flow makes it concrete:

- **Fund (注资)**: the participant — or its custodian bank on its behalf — sends HVPS a "金融机构发起汇兑业务报文" (**hvps.112**) with **business type A200 (行间资金汇划)** and **type code 02126 (其他资金汇划)**; **the receiving clearing bank field is CIPS's own HVPS direct-participant code** and **the receiving bank field is the participant's HVPS indirect-participant code**. HVPS checks the pair, credits **CIPS's HVPS clearing account**, forwards to CIPS, which credits the CIPS account and sends a 资金调整通知报文 (cips.352). ✅ (操作指引 Part 4 §2.1)
- **Withdraw (调减)**: reversed — CIPS debits the CIPS account and sends hvps.112 with CIPS as payer clearing bank and the participant or custodian as payee; HVPS credits the PBOC clearing account and returns saps.604. ✅ (操作指引 Part 4 §2.3)
- **Sweep (清零)**: the same for the residual, back to **the HVPS clearing account that originally injected it** — "原发起注资（预注资）的 HVPS 清算账户". ✅ (操作指引 Part 4 §2.8)

CIPS validates that **the payer clearing bank and receiving bank are the same institution or in a funds-custodian relationship**, returning any funding message that fails ✅ — which is how the custodian mechanism is enforced at message level: you cannot fund another participant's CIPS account unless you are its custodian. **What to take from this.** The domestic leg is not a vague "CIPS settles through CNAPS". CIPS is an HVPS direct participant; its participants are its HVPS indirect participants; funding, defunding and sweeping **are HVPS transactions of business type A200/02126 into and out of CIPS's own settlement account**; and an HVPS timetable failure is a CIPS funding failure — the mechanism behind §8's schedule dependency.

### 6.4 Liquidity: The Five Operations

| Operation | Message | Session | Constraint |
|---|---|---|---|
| **注资 (injection)** | hvps.112 | Before 09:00; **before 05:00 on an S day** | Must reach the **minimum funding limit**; else 待注资 and no payment business |
| **预注资 (pre-injection)** | hvps.115 (expected settlement date = HVPS's next working day) | **16:00–17:00**, for the night session | Same; funds **frozen** in the participant's HVPS account |
| **调增 / 预注资调增** | hvps.112 / hvps.115 | Intraday / night | Same flow; used to **release queued items** or add liquidity |
| **调减 / 预注资调减** | cips.350 / cips.351 | Intraday / night | Post-operation balance **≥ minimum funding limit + 圈存资金**; pre-injection decrease ≤ total pre-injected |
| **预注资转注资 (conversion)** | automatic | When HVPS enters the next day session | Releases the pre-injection cap; CIPS balance unchanged |
| **清零 (sweep)** | hvps.112 | 场终 and 日终 | Returns balance to the origin HVPS account |

Two rules shape behaviour: **"待注资" blocks** — at 09:00 (05:00 on S days, 17:00 for the night session) CIPS checks every balance and participants short of the minimum **cannot process payment business** until topped up (§2.1.2, §2.4.2); and **injection is whitelisted** — funding anyone other than yourself or your custodian principal is **returned** (injection) or **rejected** (pre-injection) (§2.1.3, §2.4.3). Fees run through the same account. On the first system working day of the month CIPS issues the fee list (计费清单, cips.611) and, if the participant has enabled auto-debit, **debits its CIPS account at 09:10**; otherwise the participant pays against an invoice. The charge **categories** are **年费, 系统运行费, 报文处理费** — and **no amounts are published**. ✅ (操作指引 Part 6 §2.1–2.5) "体内计费、体内外缴费" is a small but real instance of CIPS being a book-entry system: the fee is a debit on the same zero-balance account it just funded. ✅ (操作指引 Part 1 §1.4; Part 4 §2)

### 6.5 The Minimum Funding Limit, the Queue and the Warning

[cnaps_guide.md](cnaps_guide.md) does not cover these; they are CIPS-specific and the rules leave them to the operator. **Minimum funding limit (注资最低限额)** — defined as **the minimum liquidity a direct participant must inject to meet RTGS needs at the start of the day and night sessions** ✅ (操作指引 Part 1 §1.4), managed as follows (Part 4 §3.1):

- set **dynamically** on business volume; the 投产前准备 page gives the calibration: **average and peak business volume over the most recent 90 days**; for a participant joining timed net settlement the limit **also includes 圈存资金** ✅ (投产前准备 page, fetched 2026-12-27);
- where the value must change, **the operator notifies the participant 14 working days before the effective date**;
- a participant **may request a temporary adjustment for a local holiday that is a CIPS system working day** — an explicit accommodation for overseas participants. ✅

**Ring-fenced funds (圈存资金) and the net debit cap (净借记限额)** — for timed-net participants CIPS freezes a 圈存资金 amount as collateral. The chain ✅ (Part 4 §3.2–3.3):

1. **09:00–14:00** the participant may report **bilateral netting originator limits** (发起限额, 接收限额) for the *next* working day (cips.371);
2. **14:00** CIPS computes and issues the **debit floor (借记下限)** and the limit notice (cips.372);
3. **15:00–07:30** the participant reports next day's 圈存资金 (cips.373), **not below the floor**; if below or not reported, CIPS takes the floor;
4. the value **takes effect in the next working day's business preparation**.

**Net debit cap = the 圈存资金 amount.** CIPS nets only within the **available net debit cap**, where *available = cap − submitted-unsettled net debit − this session's current net debit + this session's current net credit*; instructions failing the check are **rejected, not queued** ✅ (Part 4 §3.3). The asymmetry is deliberate: an RTGS payment with insufficient balance **queues**; a batch instruction breaching the net debit cap is **rejected**. Netting is a permission granted on a risk standard (Article 12), and the cap enforces it mechanically.

Queue management and the balance warning are in §7.2 and §12.3, being the participant-side half of those mechanics.

---

## 7. Settlement: RTGS, Timed Net, PvP, DvP, CCP and the Clearing-Institution Lending Business

### 7.1 The Hybrid Model in Rule Language

**Article 17:**

> CIPS 应当支持混合结算模式，满足不同支付业务的结算需要。CIPS 应当对直接参与者逐笔发起的支付业务实时全额结算，对直接参与者批量发起的支付业务定时净额结算。运营机构可以根据业务需要调整定时净额结算的轧差场次和时间，当日调整当日生效。
> CIPS 应当根据不同金融交易的资金结算需要，支持人民币付款、人民币对外币同步交收（PvP）、券款对付（DvP）结算、中央对手集中清算和其他跨境人民币交易结算等业务。

Fixed by rule: **RTGS for individually initiated business; timed net for batch business; and the operator's power to adjust netting sessions and times with same-day effect.** ✅ The single-payment paths are **客户汇款 (cips.111)** and **金融机构汇款 (cips.112)**, both RTGS, and **退汇 (cips.114)**, also RTGS ✅ (操作指引 Part 5 §2.1, §2.2, §2.6). **Batch (cips.113)** settles by timed net, with **the per-item amount cap in a packet and the netting session times set as operator parameters and notified through the system** — so the policy stance is visible in a parameter table whose values are not public ✅ (Part 5 §2.3). **Which payments are gross and which are net is determined by how the participant initiates them — individually or as a batch packet — not by payment size or business type.** ✅

### 7.2 The Five Priority Levels and the Two Queues

**Article 18:** if the CIPS-account balance suffices, CIPS processes the payment in real time; if not, **it is queued in a prescribed order**; there are **two queues, urgent (加急) and normal (普通)**; within the urgent queue **different priorities for different business types**; within a priority, **first-in-first-out**; a participant may reorder **within the same priority** but **not across queues or priorities**. ✅ The operating guide supplies the priorities and **is more precise than the FAQ** ✅ (操作指引 Part 4 §3.4, §3.5.1) — **highest to lowest:**

1. **Batch netting results** (批量业务净额轧差结果);
2. **DvP/PvP (SSS) initiated by an FMI-type direct participant**;
3. **DvP/PvP (SSS) initiated by a bank-type direct participant**;
4. **CCP fund settlement and clearing-institution lending**;
5. **Real-time gross settlement**. ⚠ The 常见问题 page compresses this to four levels (merging 2 and 3). Where they differ the operating guide is the finer text and should be quoted.

**Queue mechanics:** the **normal queue holds batch business**; at **the netting cut-off the net result goes to the urgent queue** ✅. A **bank-type participant's SSS payment with insufficient balance is rejected outright, not queued** — whereas FMI-type SSS, CCP, clearing-institution lending and RTGS queue ✅ (a bank cannot park a bond-settlement payment waiting for funds, which forces pre-positioning). **Queue operations:** 查询 (cips.313/314), 调整 (cips.353, to head or tail within a priority), 撤销 (cips.303/304 — for queued or forwarded business, with **clearing-institution lending cancellable item by item while netting results and CCP business are not**), 解救 (automatic on an increase, pre-injection increase or incoming payment, by priority then FIFO), and 退回 (automatic at 场终/日终) ✅ (Part 4 §3.5.2–3.5.6). **圈存资金 is released after the batch cut-off** for other business ✅ (Part 4 §3.2).

**Design intent:** the priority stack is a **risk ordering, not a customer-service ordering**. Netting results first because they are multilateral and irreversible; DvP/PvP next because a securities leg is waiting on the cash leg; CCP and clearing-institution lending next because they are tied to other systems; ordinary RTGS last. A corporate's "urgent" payment ranks below a bond settlement. ✅ (inference; the ordering itself is verified)

### 7.3 Finality: Article 19 Quoted

> 第十九条 CIPS 可以根据直接参与者发起的指令，撤销加急队列中的排队业务，但净额轧差结果和中央对手业务除外。
> CIPS 实时全额结算的支付业务，**在成功借记发起直接参与者 CIPS 账户并贷记接收直接参与者 CIPS 账户后，该支付业务不得撤销**。
> CIPS 定时净额结算的支付业务，**一经轧差不得撤销**。
> CIPS 应当在场终（日终）对加急队列中的排队业务和直接参与者未确认的业务作退回处理，但净额轧差结果除外。

I.e. **an RTGS payment becomes irrevocable upon successful debit of the payer's CIPS account and credit of the receiver's; a timed-net payment once netted; at 场终/日终 queued and unconfirmed items are returned, netting results excepted.** ✅

Four observations on the draft:

1. **Finality is book-entry finality at CIPS, not at the PBOC.** The rule locates the moment at the debit/credit of *CIPS accounts*, while the money sits at the PBOC and the accounts go to zero at session end — so the "final" position is then swept. Coherent (the sweep returns the participant's own asset to its own PBOC account) but a lawyer must read Article 19 with Articles 8–9 to say where the value is.
2. **No statutory settlement-finality override against insolvency** appears in the 30 articles — no shield against unwinding, no settlement-finality directive, no insolvency carve-out. ⚠ I am **not** asserting such protection does not exist elsewhere in Chinese law (the Enterprise Bankruptcy Law and PBOC rules are outside this pass); I am reporting that **the rulebook does not itself provide it**, which is a different statement and one to make carefully.
3. **Netting finality precedes funding finality.** A netted batch is irrevocable *once netted*, before the net result settles; if the net result queues and is excluded from the end-of-day return ("但净额轧差结果除外"), the netting stands while settlement of the net result is still outstanding. ⚠ What happens to an unsettled netting result is **not spelled out** — the operating guide's §3.5.6 says queued and pending business is returned at 场终/日终 with no exception cited. A genuine gap worth a query to the operator.
4. **Article 20 adds the booking rule:** the **payment-processing notice or payment message CIPS sends is the booking basis**, and a participant **may use its local date as its client's value date** ✅ — the rule-level reflection of CIPS's design for time-zone coverage.

### 7.4 PvP, DvP and the "SSS" Messages

The operating guide calls these **SSS business** and splits them by initiator ✅ (操作指引 Part 5 §2.4.1):

| Mode | Initiation | Messages | Mechanics |
|---|---|---|---|
| **Bank-type initiated** | A bank requests settlement | **cips.133** / **cips.134** | Validates and checks the queue — **a higher-priority queued item means outright rejection**. If the available balance suffices, CIPS **freezes the amount** (双边业务冻结金额) and forwards to the receiver and the trading settlement system; "agree" receipt → unfreeze, debit/credit; "reject" → unfreeze |
| **FMI-type initiated** | The trading settlement system requests | **cips.135** / **cips.136** | Forwards to payer and receiver; the payer's "agree" triggers queue and balance checks; **insufficient funds queue**; confirmed with cips.601 |

The available-balance formula appears here and throughout:

> **可用余额 = CIPS 账户余额 − 圈存资金 − 双边业务冻结金额 − 中央对手业务应付总金额** ✅ (Part 5 §2.1, §2.4.1)

That one line is the liquidity architecture: the minimum funding limit is *the floor you must fund to*; the ring-fenced amount is *netting collateral*; the frozen amount is *the cash leg of a securities settlement in flight*; the CCP payable total is *the CCP's reserved outgoing obligations*. Only the remainder is free for ordinary payments.

**CIPS does not hold the securities.** The "trading settlement system" is a party to the message exchange and returns the receipt: CIPS freezes cash, the securities system moves securities, CIPS releases cash on the receipt. A genuine DvP arrangement — but the asset leg and its collateral live outside CIPS ✅ (Part 5 §2.4; [cnaps_guide.md](cnaps_guide.md) §7.4).

### 7.5 Central Counterparty Settlement

Initiated by the CCP with **cips.131** and confirmed with **cips.132** ✅ (Part 5 §2.4.2). Two stages:

1. **Receivables first.** CIPS runs a queue and balance check per paying participant; if the available balance suffices it debits the payer and credits **the CCP's CIPS account**, notifying the payer with **cips.622**; if insufficient, **that receivable detail queues**.
2. **Then payables, in one shot.** Once receivables are done, CIPS tests whether the CCP's own available balance covers **the total payable amount reserved in advance** — the `中央对手业务应付总金额` parameter on the CCP's account, equal to **the sum of all amounts the CCP owes** in that settlement. If yes, CIPS debits the CCP and credits receiving participants item by item, marking each "已结算"; **if below, all payable details are marked "待结算"** and the batch waits. ✅ (Part 5 §2.4.2; Part 1 §1.4). **The CCP's incoming flows are collected before its outgoing flows are released**, and its account is reserved against the aggregate it owes. CIPS supplies the cash; the CCP supplies the netting and the obligation, and keeps its own margining and default fund. CIPS's exposure is an intraday liquidity sequence it can interrupt. ✅

### 7.6 Clearing-Institution Lending Business

**Purpose (operator's words):** "为支持粤港澳大湾区'电子钱包'业务跨境资金结算，CIPS 推出清算机构借贷业务功能，以满足网联、银联等转接清算机构通过 CIPS 办理'电子钱包'业务跨境人民币资金结算需要" ✅ (CIPS服务 page) — **to support Greater Bay Area e-wallet cross-border settlement, enabling switch/clearing institutions such as NetsUnion and UnionPay to settle cross-border RMB e-wallet funds through CIPS.** A **switch clearing institution (转接清算机构)**, an FMI-type direct participant, sends **cips.151**; receivable details are debited from paying participants into **the switch institution's CIPS account**, then payable details from the switch institution to receiving participants ✅ (Part 5 §2.5).

Two modes: **直接借记 (direct debit)** — CIPS debits the payer's account on the switch institution's instruction, notifying both with **cips.153**; **借记确认 (debit confirmation)** — CIPS notifies first, the payer returns **cips.154**, and only on "agree" does CIPS run the queue and balance check ✅. **Cancellation is the distinguishing feature:** details may be cancelled **individually** (cips.303) — unlike netting results or CCP business ✅ (Part 4 §3.5.4).

**Why it matters beyond e-wallets:** it is the one place where **retail-scale cross-border flows (wallet top-ups across the mainland–Hong Kong/Macau boundary) settle in CIPS** — through the switch institutions, not the wallet providers. It is the bridge to [nucc_netsunion_guide.md](nucc_netsunion_guide.md) and [ibps_payment_connect_guide.md](ibps_payment_connect_guide.md), and it shows the FMI-type category used exactly as Article 11 contemplates: a switch clearing institution acting for its function, not expanding into general payments.

### 7.7 What Settles Where

| Business | Message | Mechanism | Settlement asset |
|---|---|---|---|
| Customer / FI remittance; return | cips.111 / .112 / .114 | **RTGS** | CIPS balance (PBOC money), swept at session end |
| Batch | cips.113 | **Timed net**, operator-parameterised sessions; **圈存资金** collateral; net debit cap = ring-fenced amount | same; net result settled via the urgent queue |
| DvP / PvP / SSS | cips.133–136 | RTGS with **freeze → confirm → settle** (bank) or **queue on insufficiency** (FMI) | same |
| CCP fund settlement | cips.131 / .132 | Two-stage: receivables then payables against a reserved total | same |
| Clearing-institution lending | cips.151 / .153 / .154 | Two-leg; direct debit or debit confirmation; **item-level cancellable** | same |
| Fee collection between participants | cips.109 → cips.112 | RTGS with the fee referenced | same |
| **HKD payments** | HKD message set | **Different mechanism** — agent settlement bank, HKD special accounts (§9) | **HKD commercial-bank money at an agent settlement bank**  ✅ (操作指引 Part 5; CIPS服务 page; 港元业务操作指引). Note the last row: **the HKD business is the one product whose settlement asset is not central-bank money** — a structural difference, not a detail, and why §9 and §15 exist. |

---

## 8. The Calendar, the Windows and the Cutoffs

### 8.1 5×24+4, and How to Read It

CIPS runs **5×24 hours + 4 hours** and supports a hybrid settlement model ✅ (了解CIPS; 操作指引 Part 3 §1.2). The honest way to state the schedule is not as a product but as a timetable: **each system working day has a day session (08:30–17:30) and a night session (17:00–08:30 next morning) that overlap**, so each calendar day holds roughly 24 hours of processing and the week holds five of them — plus the "4", visible most clearly as **the 04:30 start on the first system working day after a system holiday (S day)**. ✅ The slogan is therefore **not "24/7"**. It is **five system working days a week, each covered nearly end to end, with an early opening once a week after a holiday**. Weekends and system holidays are closed, and the calendar is published. Two rules make the calendar a legal matter. **Article 15:** the operator **shall publish** the CIPS business calendar and operating sequence, and direct participants **shall submit within the published times** ✅. And **Part 3 §1.2**: the operator **updates the next year's calendar at year end and notifies direct participants**, who **must update their internal system calendars** ✅ — a bank that does not load the calendar will submit into a closed system and be refused.

**The relationship to HVPS.** CIPS's timetable is not independent of the domestic system's: **pre-injection conversion (预注资转注资) is triggered when HVPS enters the next working day's day session**, not at a CIPS-chosen time ✅ (操作指引 Part 3 §3.1; Part 4 §2.7). That dependency explains why the HVPS window extensions documented in [cnaps_guide.md](cnaps_guide.md) §2.4 were a precondition for CIPS's time-zone coverage, and why the operating guide describes that event by HVPS's *state* rather than a clock time — the minute moves with HVPS's calendar. The 了解CIPS page dates the phases: **Phase 1 October 2015; Phase 2 full production May 2018** ✅; 5×24+4 is a Phase 2 property (Phase 1 was 5×12; [cnaps_guide.md](cnaps_guide.md) §7.3 records this, ⚠ from secondary sources, not re-verified here).

### 8.2 The Seven States and the Clock

The operating guide's timetable is authoritative; the 常见问题 summary matches it (操作指引 Part 3 §1.2 table, §2–§4; 常见问题) ✅ (操作指引 Part 3; 常见问题). **Seven states:** 营业准备, 日间处理, 日间业务截止, 场终处理, 夜间处理, 夜间业务截止, 日终处理.

| Time (Beijing, UTC+8) | State | What happens |
|---|---|---|
| 08:30–09:00 | **营业准备** | Switch system working day; parameters take effect; **injection accepted**. On an **S day: 04:30–05:00** |
| 09:00–17:00 | **日间处理** | Day business. **16:00: batch and CCP settlement stop being accepted; night pre-injection begins**; **16:30: day-cut-off warning** |
| 17:00 | **日间业务截止** | Day payments stop; night processing begins and session-end processing runs in parallel |
| 17:00–17:30 | **场终处理** | **Sweep of day balances**, return of queued items, reconciliation with HVPS, participant reconciliation messages |
| 17:00–08:00 next day | **夜间处理** | Night business. When **HVPS enters the next working day's day session**: pre-injection, pre-injection increase/decrease stop and **conversion is automatic**; **07:00 next day: batch and CCP stop**; **07:30: night-cut-off warning** |
| 08:00 next day | **夜间业务截止** | Night payments stop |
| 08:00–08:30 next day | **日终处理** | **Sweep of night balances**, return of queued items, reconciliation, participant messages |

- **Funding deadline 09:00** (05:00 on an S day); participants not funded to the minimum limit are 待注资 and **cannot transact** ✅ (Part 3 §2.1).
- **Netting limits 09:00–14:00** for the *next* working day; **14:00** the operator issues the debit floor; **15:00–07:30** ring-fenced funds are reported ✅ (Part 3 §2.2; Part 4 §3.2). A participant's netting capacity for tomorrow is fixed **before tomorrow's business exists** — a planning constraint for anyone operating netting flows.
- **Fee collection 09:10** on the first system working day of the month, auto-debit ✅ (Part 3 §2.2; Part 6 §2.4).
- **Year-end:** on the last working day the operator **adjusts processing times and notifies participants in advance**; year-end processing completes and the next year's first working day begins with business preparation ✅ (Part 3 §4.3).

**Status changes are broadcast:** at each state switch CIPS sends a **系统状态变更通知报文 (cips.801)** to all direct participants, and a missed notice can be re-requested ✅ (Part 3 §1.2). A bank building a CIPS clock should key off those messages, not its own scheduler.

### 8.3 The Domestic Holiday and the Overseas Working Day

The rulebook is silent on holidays; the operating guide and the FAQ are not. **CIPS runs 24 hours a day on statutory working days and additionally supports external service during domestic holidays when the overseas market is working (支持境内节假日、境外工作日期间对外服务), with the specific schedule as published.** ✅ (操作指引 Part 3 §1.2; 常见问题) In practice, and narrower than it sounds:

- **CIPS may open on a Chinese public holiday if a foreign market is working** — the extra sessions that make "5×24+4" more than a slogan, existing to cover days when China is closed and London or New York is not.
- **Funding is the participant's choice on those days:** "境内节假日、境外工作日期间，参与者可根据自身业务办理需求选择是否注资" ✅ (Part 4 §2.1.1) — CIPS being open obliges nobody to fund.
- **And the converse:** on a CIPS system working day that is a **local holiday** for an overseas participant, it **may apply for a temporary adjustment of its minimum funding limit** ✅ (Part 4 §3.1). The system accommodates the mismatch from both directions. ⚠ **Not published:** the specific 2026–2027 holiday sessions, the notice format, or the lead time for an announcement. Neither the calendar itself nor an announcement archive was retrieved in machine-readable form this pass.

### 8.4 What a Bank in Singapore or London Must Know

Beijing is UTC+8. Converting the official timetable (verified by calculation; offsets computed from UTC+8, London and New York in winter time):

| Beijing (UTC+8) | London (GMT, winter) | New York (EST, winter) | Singapore (SGT) |
|---|---|---|---|
| 04:30 (S-day opening) | 20:30 previous day | 15:30 previous day | 04:30 |
| 08:00 (night cut-off) | **00:00** | 19:00 previous day | 08:00 |
| 09:00 (day opening; funding deadline) | 01:00 | 20:00 previous day | 09:00 |
| 16:00 (batch/CCP stop) | 08:00 | 03:00 | 16:00 |
| 17:00 (day cut-off; night opens) | 09:00 | 04:00 | 17:00 |

1. **For a London bank the night session is the business day.** A London desk's 08:00–17:00 GMT falls entirely inside CIPS's **night session** (17:00–08:00 Beijing = 09:00–00:00 GMT). **Batch/CCP deadline 23:00 GMT; payment deadline 00:00 GMT.** The binding cut-offs land at the end of London's own day — the opposite of the usual Asia-cutoff pain.
2. **Singapore sits on Beijing time.** Day session 09:00–17:00 SGT is the Chinese day session; batch/CCP deadline 16:00 SGT, payment deadline 17:00 SGT. No advantage, no penalty — but **no overlap with a European afternoon**: a Singapore bank sending at 16:00 SGT is sending at 08:00 GMT.
3. **New York's whole trading day is inside the night session**, batch/CCP deadline **18:00 EST**, payment deadline **19:00 EST**. But the funding call for that session is the **16:00–17:00 Beijing window = 03:00–04:00 EST** — the hardest operational fact in the schedule for a North American direct participant.
4. **The funding deadline is not the payment deadline.** Funding to the minimum limit is due **09:00 Beijing (01:00 GMT)** for the day session and checked again at **17:00 Beijing (09:00 GMT)** for the night session. A bank can be fully funded for the day, be swept at 17:00–17:30 Beijing, and be unfunded for the night if its pre-injection missed the **16:00–17:00 Beijing (08:00–09:00 GMT)** window. **The sweep is the exposure.** ✅ (操作指引 Part 3 §2.2, §2.4; Part 4 §2.4) ⚠ **Do not quote any minute not in the table above.** The operating guide fixes those times; anything else circulating (a specific "customer cut-off") is either a per-participant practice or an invention. The only participant-specific deadlines the guide contemplates are set **in the agreement between an agent settlement bank and a participant**, and only for the HKD business (§9.3).

---

## 9. The HKD Business and the FX Leg

### 9.1 Why HKD Exists

> 为支持"债券通"（南向通）跨境资金结算，CIPS 推出港元业务，提供跨境券款对付（DvP）结算与汇款服务，并逐步完善港元业务功能。 ✅ (CIPS服务 page)

**Purpose: cross-border DvP settlement and remittance in HKD for Bond Connect Southbound (债券通南向通).** Note what this is: a **HKD** service, provided by a **RMB** system, to enable **Hong Kong-bond** settlement — because the Southbound leg settles HKD securities and needs a cross-border cash leg that is not RMB. CIPS was asked to carry a second currency for its own market's connect scheme.

The legal hook is explicit: **Article 27 of the business rules** — "for cross-border HKD and other foreign-currency payment business processed through CIPS, the operator shall issue separate operating guides" — and **Article 17** contemplates foreign-currency legs. ✅ The instrument is **《人民币跨境支付系统港元业务操作指引（试行）》**, listed as dated **2021-09-24**, **12 chapters and 65 articles** plus two annex forms, effective on publication (Article 65). ✅ (read in full this pass)

### 9.2 The Mechanism: Agent Settlement Bank, Not the PBOC

The most important structural difference in the catalogue, and invisible from the website's summaries. **In the RMB business the settlement asset is PBOC money and the operator's clearing account is at the PBOC (Article 9). In the HKD business the settlement asset is HKD held at an agent settlement bank.** The definitions:

- **代理结算银行 (agent settlement bank)** — "a banking financial institution entrusted by 跨境清算公司 which, under this guide and its agreements with direct participants, is responsible for settling the clearing results CIPS sends it" ✅ (Article 8).
- **Direct participant (HKD)** — an institution that **has HKD business permission and an HKD special account at the agent settlement bank**; indirects have no special account there ✅ (Article 7).
- **HKD special account** — mandatory for direct participants, **exclusive to CIPS HKD business**; **an FMI-type direct participant not involving its own funds need not open one**; **if two agent settlement banks exist they must open mutual accounts with each other for inter-bank transfer** ✅ (Article 26). "If there are two agent settlement banks" is the only public indication of how many there are; ⚠ **the operator does not publish their identity**.

**HKD liquidity is therefore commercial-bank money and commercial-bank credit:**

> 第九条 可用额度…由直接参与者的**圈存资金、授信额度以及已清算的港元业务的金额**组成。
> 圈存资金 = funds the agent bank ring-fences in the participant's HKD special account on instruction; 授信额度 = a credit line granted under the bank's agreement with the participant.

And the agent settlement bank **supplies overdraft facilities and pledged financing** to direct participants against liquidity risk (Article 27), reporting each participant's opening available limit to CIPS via **cips.359** in the business-preparation state; **if it fails to report in time, CIPS temporarily refuses that participant's business** (Article 28). The day's limit is then computed in real time:

> 直接参与者日间可用额度 = 日初可用额度 + 可用额度调整值 + 已结算来账累计发生额 − 已结算往账累计发生额 ✅ (Article 29)

**Say it plainly: the HKD business is not central-bank money.** It is book-entry settlement against a participant's HKD balance drawn on a commercial agent settlement bank, with intraday credit from that bank, coordinated by CIPS — closer to a correspondent arrangement with a centralised clearing layer than to the RMB business. That is also why it runs in two short daytime sessions rather than a 24-hour cycle: the agent bank must be open and must be able to fund.

**Participation is layered onto existing CIPS participation, not a separate admission:** a **direct participant already offering RMB may apply to add HKD**, and **domestic institutions must also submit a copy of the foreign-exchange business permit (外汇经营许可证)** ✅ (Article 20) — a candid admission that the HKD business is a *foreign-exchange* business under Chinese law. An **indirect participant may reuse its direct/indirect relationship** (Article 21). **Within one jurisdiction only one entity of the same legal person may be designated for HKD direct participation** (Article 18) — the mirror of Article 8's one-account rule. One direct may have **multiple** indirects, one indirect **multiple** directs (Article 19). Exit is by application (Article 25), with permissions withdrawn and all participants and the agent bank notified ✅.

### 9.3 The HKD Timetable

**Statutory working days only, Beijing time**, calendar published at year end (Article 10). **Business accepted 09:00–17:00**, and **four states** — 营业准备, 日间处理, 日间业务截止, 日终处理 — not seven ✅ (Articles 11–12).

| Time (Beijing) | State | What happens |
|---|---|---|
| Previous day-end to 09:00 | 营业准备 | Agent bank reports opening available limits (cips.359); CIPS updates them. **A participant not reported in time has business refused** |
| 09:00–13:00 | 日间处理, session 1 | Transact within permissions; request increases/decreases of ring-fenced funds (cips.362/363) |
| **13:00** | **interim settlement point** | CIPS sends 09:00–13:00 details to the agent bank **for accounting**; the bank posts and returns a notice (cips.366) |
| 13:00–17:00 | 日间处理, session 2 | As session 1 |
| **17:00** | **日间业务截止** | HKD business stops |
| 17:00 → day-end | 日终处理 | CIPS **returns queued and pending business**, sends 13:00–17:00 details to the agent bank, issues reconciliation messages (cips.711, cips.716) ✅ (Articles 12–16, 47–51) |

**Queue policy is simpler than the RMB one:** two classes — FMI-initiated bilateral business above customer and financial-institution remittances — FIFO within a class (Article 43). At the 13:00 settlement point CIPS runs a **trial balance** across participants' debit and credit clearing totals and, if balanced, sends the details to the agent bank; if not, the operator investigates (Article 47). On the last working day of the year, as in RMB, processing times are **adjusted and notified in advance** (Article 52). ✅ ⚠ **What the guide does not publish:** the agent settlement bank's identity; the HKD message set beyond the identifiers quoted above; and **HKD volumes** — the operator's statistical series is RMB-business only, and no HKD series exists on cips.com.cn. Treat "the size of the HKD business" as unknown.

### 9.4 PvP and the FX Leg

**Rule-level verified:** CIPS "supports RMB payment, **payment versus payment with foreign currency (PvP)**, delivery versus payment (DvP), central counterparty central clearing and other cross-border RMB transaction settlement" — 了解CIPS and Article 17, implemented through the SSS message pair in §7.4. ✅ **Product-level verified:** the **HKD** business is the one foreign-currency business with a published operating guide, a published purpose (Bond Connect Southbound) and a published message set. ✅

**Not verified:** which foreign currencies are supported for PvP against RMB, which providers are involved, and whether "PvP" in the RMB business is used for anything beyond the SSS flows in §7.4. ⚠ No published PvP currency list, volume series or product page was found. **Describe PvP as "an express settlement type in the rules, exercised through the SSS message flow", and stop there.**

One distinction worth making, because it is often blurred: **the HKD business is not PvP.** It is a single-currency (HKD) book-entry settlement with a DvP hook for Bond Connect. PvP is a *pair* of currencies moving against each other; the HKD business settles HKD. Whether PvP is used between RMB and HKD for a given bond settlement depends on the settlement infrastructure, not on the existence of the HKD product. ✅/⚠

---

## 10. The Information Services

### 10.1 The Six Products

The 信息服务 section of the CIPS服务 page lists six products; descriptions below are quoted or closely paraphrased from that page (fetched 2026-12-27). ✅

**1. 全额汇划 — full-amount remittance.** "全额汇划服务是跨境清算公司为满足市场主体对锁定到账金额的需求，基于 ISO 20022 等国际通行标准，联合银行推出的增值服务。该服务基于统一标准和业务处理流程，实现收款全额到账，参与机构汇款完成后可通过指定账户收取相关费用。" A **value-added service (增值服务)** launched jointly with banks on ISO 20022 and other international standards: **the beneficiary receives the full amount**, and participants **collect the related charges through a designated account**. It solves the correspondent habit of deducting fees in transit, which makes the received amount unknowable to the payer — and it implies **the charge is settled separately from the payment**, which is what the operating guide's **索费业务** does (fee request **cips.109**; the payer then sends **cips.112** with the fee referenced in the narrative, quoting the original detail identifier where the fee relates to a batch detail) ✅ (操作指引 Part 5 §3.1). ⚠ The two documents do not explicitly say the 索费 flow *is* the full-amount mechanism; the consistency is suggestive, not stated.

**2. 跨行账户集中可视 — multi-bank account visibility.** "…参与服务银行，可基于统一的 CIPS 标准，向客户提供账户基础信息、账户余额及交易明细等，满足跨国集团对下属经营机构多个银行账户进行集中管理的需要。" Participating banks provide, **on a unified CIPS standard**, account basic information, balances and transaction details so **multinational groups can manage multiple bank accounts of subordinate units centrally**. CIPS is neither the account-holder nor the data owner: it sets **the standard** and the banks report through it — the classic account-information service, aimed at corporate treasury centres, and the product least connected to settlement and most connected to *data standards*.

**3. 支付透镜 — payment lens.** "…支持参与机构向 CIPS 反馈、获取跨境汇款业务处理状态信息，了解支付信息及支付进程。" Participants can **feed back to and obtain from CIPS the processing status of cross-border remittances**. This is CIPS's answer to SWIFT gpi tracking, scoped to the CIPS leg: it shows where a payment is *inside CIPS* (queued, settled), not where it is in a correspondent chain before arrival. Its natural message analogues are the status enquiry (**cips.305/306**) and queue enquiry (**cips.313/314**), but the page describes a service, not a specification — ⚠ no product spec located.

**4. 国际信用证 — international letter of credit.** "…通过制定符合国际标准的信用证业务报文，支持银行与银行之间、银行与企业之间，信用证开证、修改、寄单、到单、闭卷等流程的信息交互，提供标准化、一体化的全球信息交互。" An L/C message set "conforming to international standards" supporting **bank-to-bank and bank-to-corporate** exchange across the L/C life cycle: **issuance (开证), amendment (修改), presentation of documents (寄单), arrival of documents (到单), closure (闭卷)**. The most significant item for a bank's architecture: it is **trade finance**, not payments (different rules — UCP 600 — different data, different law); it goes **bank-to-corporate** as well as bank-to-bank, so CIPS is now hosting **corporate-facing message exchange**; and it implies a corporate access channel the rest of the product set does not require (⚠ how corporates connect is not stated).

**5. 汇路指南 — corridor guide.** "…为解决跨境人民币支付汇路信息不对称、汇路不全、更新滞后以及因汇路错误造成支付不成功等市场痛点，推出的汇路解决方案。" A **routing solution** for **information asymmetry about RMB payment routes, incomplete routes, stale routing data, and payments failing because the route was wrong**. Read against [cnaps_guide.md](cnaps_guide.md) §7.5, this is the operator conceding the thing that actually causes RMB payment failure: **not settlement, routing.** It is a data product about which institution goes through which route. ⚠ No data model, coverage or interface is published.

**6. 数据洞察 — data insights.** "…为参与者提供本行业务统计查询、多维度、多视角业务数据分析功能，以及定制化数据服务报告等可视化数据展示功能。" Per-bank statistics queries, multi-dimensional analysis and **customised data reports**, presented visually, backed by the **CIPS data service platform at data.cips.com.cn**. ⚠ That platform is behind authentication; no machine-readable public content was retrievable this pass.

### 10.2 What They Imply

Read together: **the direction of travel is from carrying value to carrying information about value, and then to carrying the standards on which others carry information.**

- **Two are payments-adjacent** (全额汇划 is a payment product with a fee mechanism; 支付透镜 is status on the payment leg).
- **Two are data/standards products with no settlement function** (跨行账户集中可视, 汇路指南) — they sell a **CIPS standard** as much as a service.
- **One is a different business line** (国际信用证, trade finance).
- **One is analytics** (数据洞察), monetising the operator's position as the central observer of the RMB corridor.

Three implications: **(1) None of the six changes the settlement design.** Every one sits on top of the zero-balance, no-accumulation, PBOC-money architecture of §6 — the counter-argument in §15.2: the information services are optional and do not touch the core, which is the conservative case for the design. **(2) The direction matters competitively.** CIPS is not trying to be SWIFT; it is trying to be the **standards body and the data source** for the RMB corridor — the L/C message set, the account-visibility standard and the routing directory all aim to have the *schemas* be CIPS's even where the *transport* is someone else's. That is a more realistic strategy than replacing a messaging network. **(3) The L/C product signals ambition beyond interbank settlement.** A payment system hosting bank-to-corporate L/C messaging is proposing to sit in the corporate trade-finance workflow; if that succeeds, "CIPS" stops being a rail in a bank's architecture diagram and becomes a channel.

---

## 11. Message Standards, ISO 20022 and Connectivity

### 11.1 The Six Categories

> 人民币跨境支付系统报文标准…遵循国际通用做法并具有中国特色…**基于 ISO 20022 所定义的报文制定方法编制**，按照业务领域划分为**支付清算类、金融市场类、账户与现金管理，流动性管理，系统管理和通用信息类**。 ✅ (CIPS服务 page, 报文标准)

| # | Category | Role |
|---|---|---|
| 1 | **支付清算类** | cips.111 customer remittance, .112 FI remittance, .113 batch, .114 return, .109 fee request; .6xx confirmations |
| 2 | **金融市场类** | cips.131/.132 CCP; .133/.134 bank SSS; .135/.136 FMI SSS; .151/.153/.154 clearing-institution lending |
| 3 | **账户与现金管理** | cips.350–.356 (decrease, pre-injection decrease, adjustment notice, balance warning, account query), .358, .374 |
| 4 | **流动性管理** | cips.371–.373 (originator limits, limit notice, ring-fenced reporting), .383/.384 (net debit cap query) |
| 5 | **系统管理** | cips.801 system status change, .611 fee list, .612 fee debit notice |
| 6 | **通用信息类** | cips.301–.309 (query, reply, status, signed info, free format), .900 general confirmation, .912 discard notice |

⚠ The category **assignment** of identifiers is **my mapping** from the operating guide's descriptions; the operator publishes the six category names and the message identifiers separately, without a public cross-walk. The identifiers themselves are verified throughout 操作指引 Parts 2–6 and the HKD guide ✅. An observation on the numbering, useful when reading a message trace: **cips.1xx** payment and market business, **cips.3xx** queries and information, **cips.6xx** confirmations and notices, **cips.7xx** reconciliation (701, 711, 716, 717), **cips.8xx** system (801), **cips.9xx** general (900, 912) — a SWIFT-MT-like family structure. ⚠ My reading of the number distribution, not a documented scheme; the published categories do not map one-to-one onto numeric families.

### 11.2 What the Rules Say About Messages

**Article 28** is the only article on standards, and it is short:

> 第二十八条 运营机构负责制定和发布 CIPS 报文标准，相关标准应落实反洗钱法律规定的有关要求。
> 直接参与者应当按照运营机构发布的最新报文标准，及时对其相关业务系统进行改造。

Two obligations: **the operator formulates and publishes the standard and must implement AML legal requirements; direct participants must adapt to the latest published standard in timely fashion.** ✅ **Article 12** adds the entitlement model: permissions are **applied for by business function**, and **netting permissions additionally require meeting the operator's settlement risk management requirements** ✅. **Article 14** adds an obligation with teeth: a participant **must fill in the business type (业务种类) in accordance with the rules**. The operating guide amplifies this into an anti-avoidance clause: participants must ensure business information is **true, accurate and complete** and must not use **fabricated, imitated or altered** information to evade legal requirements or CIPS's and other parties' risk monitoring; in principle they should truthfully fill in the business type consistent with the actual business ✅ (操作指引 Part 5 §1.2). That is the corpus's closest thing to an anti-miscoding control, and it puts the obligation on the participant's data, not only the operator's screening.

**What the rules do not say:** no article mandates ISO 20022 by name, names a message standard version, states a migration timetable, or mentions SWIFT ✅ (read in full). Article 28's AML requirement is the only substantive content constraint.

### 11.3 ISO 20022: What the Evidence Supports

| Claim | Status | Evidence |
|---|---|---|
| The standard is **compiled using the message-development methodology defined by ISO 20022** | ✅ | 报文标准: "基于 ISO 20022 所定义的报文制定方法编制" |
| CIPS **uses the ISO 20022 message set** itself | ⚠ **not stated** | The wording is about the **methodology** (制定方法), not the repository; the visible identifiers are CIPS's own (cips.xxx) |
| 全额汇划 is built on ISO 20022 "and other international standards" | ✅ | 信息服务 page, 全额汇划 |
| **ISO 20022-based messaging at launch**; SWIFT–CIPS MoU **25 March 2016** | ⚠ **cross-referenced** from [cnaps_guide.md](cnaps_guide.md) §7.1 / §7.3 — **not re-verified** (web_search empty; §17.2) | — |
| Migration to **ISO 20022 2019 or 2026 version alignment** | ❌ **no evidence** | Nothing on cips.com.cn states a version alignment; **do not assert either way** |

Two governance facts: the operator is **procuring third-party testing for a "报文标准优化项目"** (tender notice dated 2026-06-26 on the 集采公告 listing) — the standard is under active revision; and the participant-facing rule is that **"the latest version prevails"** (均以最新版为准) against the latest 《报文交换标准》 and technical access guide ✅ (制定接入方案和工作计划 page; 集采公告 listing).

**Practical consequence:** the binding document is **the operator's own message standard, latest edition, obtained from the CIPS 全球统一服务平台**, and certification is against *that* — not against an ISO publication. Anyone planning an ISO 20022 migration should ask CIPS for the version and change policy in writing.

### 11.4 How a Direct Participant Connects

| Layer | What it is | Detail |
|---|---|---|
| **Network** | **Leased lines to CIPS data centres** | Three access centres: **Shanghai and Wuxi primary/backup data centres, Hong Kong a network transit centre**; **2 or 4 leased lines** to the primary/backup centres, or via Hong Kong; requirements in 《技术接入指南》 (**Q/CIPS 0002**) |
| **Transport** | **PMTS-CAE** | Dedicated communications software CIPS provides; acceptance separately verifies the **network and host environment for PMTS-CAE deployment**, and the go-live process has the operator generate the **PMTS-CAE production configuration** with the participant verifying **redundancy** |
| **Message** | The **CIPS message standard** | The participant parses and processes messages in an internal system it modifies or builds, integrated for **straight-through processing**, against the latest edition |
| **Environment** | **Separate test and production** | "经过测试和验收后，方可接入生产环境" |

**Certification** has three sequential gates, each document-gated ✅:

1. **联调测试** — connect test environments; apply and register through the **CIPS automated test service platform (atp.cips.com.cn)**, opened by email with Chinese name, BIC and a **fixed, internet-reachable public IP**.
2. **验收** — apply on the **CIPS 全球统一服务平台 (service.cips.com.cn)**; **onsite and remote acceptance**: **technical** (site/机房/hardware/operations check; PMTS-CAE network and host environment; **client software message validation across business scenarios**) and **business** (message specification, **automatic sorting, automatic conversion, linked posting — STP is tested**, not merely connectivity).
3. **投产前准备** — production checklist, **digital certificates** (two codes issued; public-key certificate downloaded and imported into the signing server), **business-permission application**.

Then: confirm the date, receive the PMTS-CAE production configuration, verify redundancy, receive the base data package and the **go-live notice** ✅ (上线阶段 page). **Read for cost and effort.** This is materially heavier than a SWIFT connection to a correspondent: **2–4 leased lines including a Hong Kong transit option, dedicated communications software, certificates on a signing server, a built-or-modified message application, separate test and production environments, message-level acceptance across every business scenario, and STP tested as a condition of going live.** For a bank with small CIPS volume that is the argument that kills the direct option in §16 — and why §13 shows so few direct participants relative to indirect ones.

### 11.5 SWIFT's Role, Precisely Stated

CIPS is a **message-and-ledger** system: it defines its own message standard (Article 28), transmits over its own network and software (PMTS-CAE), and **maintains the ledger** — the debit and credit of CIPS accounts that constitutes settlement (Article 19) ✅. SWIFT is a **messaging** cooperative: it holds no accounts, nets nothing, settles nothing, provides no finality. On this corridor SWIFT carries messages **to and from CIPS** where the originator is outside the CIPS network, and carries the **correspondent leg** of payments that touch the corridor. The 2016 MoU and CIPS's presence in SWIFTRef from September 2017 ⚠ (cross-referenced from [cnaps_guide.md](cnaps_guide.md) §7.1, not re-verified) reflect coexistence, not substitution. **The sentence for a corridor paper: CIPS clears and settles RMB; SWIFT messages. They are not substitutes and neither replaces the other.** What is miscast as a "CIPS vs SWIFT" debate is really about **message-carriage share and standards influence** on the RMB corridor — a real contest, but a different one, conducted on standards and routing rather than settlement. See §14, §15.

---

## 12. Risk, Finality and the PFMI Frame

### 12.1 The Principles That Bear on CIPS

The 了解CIPS page claims PFMI and Core Principles compliance (§2.4). Measured against the principles that matter for a wholesale payment system, here is where the verifiable evidence lands. **"Verified" means the mechanism is in the rulebook or operating guide; it does not mean an assessor has validated it.**

| PFMI principle | What CIPS has, verifiably | Verdict |
|---|---|---|
| **Legal basis** | Rules made under the PBOC Law (Art. 1); operator approved, supervised and guided (Art. 3); interpretation reserved to the PBOC (Art. 29) | ✅ in a PBOC instrument. ⚠ **Article 19 is the only finality provision and is not a settlement-finality shield** against insolvency |
| **Governance** | Company-form legal person with a board and a shareholders' meeting; board and shareholder-unit representatives met twice in 2026 ✅ (公司新闻 2026-12-24) | ⚠ **no published shareholder list, board composition, committee structure or risk appetite** (§3.2) |
| **Comprehensive risk framework** | Art. 22: framework and systems; **liquidity, business, operational and other risks** monitored, assessed, managed | ✅ in rule |
| **Credit risk** | Holds no credit: no proprietary position, no float (Arts. 8–9), no commercial-bank deposits (Art. 9), settlement in PBOC money | ✅ structurally strong. ⚠ The exposure that *does* exist is in the **multilateral legs** — netting (cap = ring-fenced funds), CCP settlement (reserved payable total), clearing-institution lending — and the rules state **no loss-allocation or default waterfall** for a participant that fails between netting and settlement |
| **Liquidity risk** | Minimum funding limit; 待注资 blocking; ring-fenced funds; net debit cap; queue with priority and release; balance warning; HKD: agent-bank overdraft and pledged financing (HKD Art. 27) | ✅ the most developed area in the corpus |
| **Money settlements** | **RMB: central-bank money** ✅. **HKD: commercial-bank money at an agent settlement bank**, with commercial credit lines (§9.2) | ✅ RMB / ⚠ **HKD departs from central-bank money**; whether the operator considers it material is nowhere stated |
| **Settlement finality** | Art. 19 as quoted (§7.3) | ✅ as written. ⚠ see §7.3 for the drafting gaps |
| **Operational risk** | Arts. 23–26; dedicated software (PMTS-CAE); **Shanghai/Wuxi primary-backup data centres with a Hong Kong transit centre**; 2–4 leased lines; certificates on a signing server; separate test and production; scenario-level message acceptance | ✅ documented and redundant by design. ⚠ no published RTO/RPO, incident history or drill results |
| **Access and participation** | The 办法 tests (§5.3); published materials list and assessment dimensions; indirect registration gated by the direct participant; the **15% compliance deposit** | ✅ criteria published in substance. ⚠ Two of four capability routes are **judgement tests** ("top-ranked **or distinctive**", "**business speciality**"); and the 办法 is **not published as a document** — a real transparency gap |
| **Tiered participation** | Two tiers plus custodian; one indirect may hold several direct relationships; the direct participant vets and sponsors; new indirects broadcast to all direct participants | ✅ tiering explicit and managed. ⚠ **no published indirect volumes or concentration** |
| **General business risk** | Not addressed in the published corpus | ❌ **nothing published**: no capital, recovery plan or wind-down arrangement |
| **Transparency** | Rules published in full; the operating guide and HKD guide published in full as PDFs; monthly statistics with monthly/daily detail; calendar publication required (Art. 15) | ✅ unusually good document-level transparency. ⚠ offset by the absence of a **disclosure report**, of the 办法 as a document, and of any quantitative risk disclosure |

**Summary judgement: CIPS is conservative where it counts for systemic risk — it cannot fail as a credit risk because it holds no credit, its settlement asset is central-bank money, and its liquidity controls are enforced by blocking.** Its weak spots are the ones a PFMI assessor cares about and a marketing page does not mention: **no published governance or ownership, no disclosure report, discretionary access criteria, a commercial-bank-money HKD leg, and no default waterfall for the multilateral legs.**

### 12.2 The Operator's Risk Controls in the Rules

| Control | Article | Requirement |
|---|---|---|
| Participant management | **Art. 6** | Measures on admission, exit, reporting and risk; operator carries "participant management subject responsibility"; business monitoring and risk prevention; **filed with the PBOC** after assessment and consultation |
| Risk standards on permissions | **Art. 12** | Message permissions per business function; **netting permissions only where the participant meets the operator's settlement risk management requirements** |
| Custodian oversight | **Art. 7** | Operator manages admission and exit of custodian banks |
| Risk framework | **Art. 22** | Framework plus systems; liquidity, business, operational and other risks |
| BCP | **Art. 23** | Operator and direct participants each establish failure handling and emergency response, ensuring continuity, data integrity, safety of funds and information |
| Incident warning | **Art. 24** | Collect, analyse and report abnormal-running and emergency information; warning mechanism |
| Backup and drills | **Art. 25** | **Backup systems; periodic production/backup switchover drills** |
| Failure notification | **Art. 26** | CIPS failure: operator notifies participants and relevant parties. Participant failure: **participant notifies the operator**. Both cooperate to restore service |
| Message standard and AML | **Art. 28** | Operator publishes; **must implement AML legal requirements**; participants adapt to the latest standard |
| Business-type integrity | Art. 14 + Part 5 §1.2 | Business type filled per the rules; **no fabricated, imitated or altered business information** to evade regulation or CIPS's risk monitoring  ✅ (rule text read in full). **Absent:** no article gives the operator a power to suspend a participant *for risk reasons* (that lives in the 办法 and the guides — §12.3), no loss-sharing, and no sanctions screening as such beyond Article 28's AML requirement. |

### 12.3 Participant-Side Controls

- **Fund or be blocked.** The minimum funding limit is checked at 09:00 (05:00 S day) and 17:00; below it, 待注资 and **no payment business**. ✅
- **Two queues, five priorities, FIFO within priority**; reorder only within a priority (§7.2). ✅
- **Net debit cap = ring-fenced funds**, with **rejection (not queueing)** for batch items that breach it. ✅
- **Balance warning:** the participant sets a warning value (**cips.354**); when its balance **or** its available net debit cap falls below it, CIPS opens a warning window and sends **cips.355**; the window closes on recovery ✅ (Part 4 §3.6).
- **Queue release (解救)** is automatic on an increase, pre-injection increase or incoming payment — **incoming funds rescue your queue without action by you**, the mechanism that makes prefunding work at the margin ✅.
- **Query surfaces:** account (cips.356), queue (cips.313/314), net debit cap (cips.383/384), status (cips.305/306), re-send requests ✅.

**The enforcement ladder.** The rules are silent on sanctions; the **HKD trial guide has the most explicit ladder in the published corpus** and is the best available indication of the operator's posture (HKD Arts. 58–62) ✅:

| Step | Trigger | Action |
|---|---|---|
| **提示 (prompt to rectify)** | Breach causes complaints from other participants or clients | Prompt and require rectification |
| **通报 (circulate a notice)** | Abnormal system state, failure to report in time | Circulate a notice |
| **观察名单 (observation list)** | Prompted or circulated beyond a threshold, or fails to develop, upgrade and pass acceptance on time | **Put on an observation list**; rectification within a fixed period |
| **Suspend permissions** | Long connection interruption for its own reasons, or a security/confidentiality failure seriously affecting CIPS's HKD systems | Suspend part or all permissions; seek recovery as appropriate |
| **Cancel permission or qualification** | No longer meets access conditions, or a major risk to safe operation | Cancel the permission, then the **participant qualification**; seek recovery as appropriate |

The RMB guide references the same instruments by name: batch permission is refused where the applicant committed a violation **"listed in the participant conduct measures" (参与者行为管理办法)** in the last three months ✅ (Part 2 §2.2.1.1). ⚠ **That measure is not published**; the existence of the conduct regime is verified, its contents are not.

### 12.4 Transparency: The Missing Disclosure

**No PFMI disclosure report was found on cips.com.cn.** The 信息公开 section, as reviewed on 2026-12-27, carries **one document** — 《跨境清算公司所属全级次企业名单》 (PDF dated 2023-09-12). There is no annual report, risk disclosure, PFMI disclosure or self-assessment, no capital statement, and nothing on governance. ✅ (公司概况 / 信息公开) Two qualifications so the finding is not overstated: **(1)** a PFMI disclosure report is a practice, not a universal legal obligation, and CIPS already publishes its **rules** in full, which is more than many systems do; **(2)** the compliance claim is therefore **unassessable from outside** rather than false. For diligence, ask the operator in writing for (a) the PFMI or equivalent risk disclosure, (b) the 参与者管理办法 and 参与行为管理办法, (c) the loss-allocation arrangements for netting and CCP legs, and (d) the settlement-finality position under Chinese insolvency law. None is on the public site; all four belong in a normal FMI questionnaire. ⚠ Absence of a public document is not absence of a document.

---

## 13. Volumes, Participants and the Arithmetic of Growth

### 13.1 November 2026 and the Year to Date

From the 业务统计 page (fetched 2026-12-27) and the 当年 statistics PDF:

| Metric | **November 2026** | **January–November 2026** |
|---|---|---|
| Payments (笔) | **875,049** | **8,570,729** (headline 857.1万笔) |
| Amount (亿元) | **269,402.6** | **2,097,138.9** (headline 209.7万亿元) |
| Amount in RMB | **RMB 26.94 trillion** | **RMB 209.71 trillion** |
| Working days | **21** | **243** |
| Payments per working day | **41,669** | **35,270** |
| Amount per working day (亿元) | **12,828.7** | **8,630.2** |
| Average ticket | **RMB 30.8 million** | **RMB 24.5 million**  ✅ (headline figures from the 业务统计 page; per-month rows from the 当年 PDF; sums, per-day figures and tickets computed by me). The arithmetic: 269,402.6 ÷ 875,049 = **0.3079 亿元 = RMB 30.8m per payment**; 875,049 ÷ 21 = **41,667** (the PDF prints 41,669 — a 2-payment discrepancy, both reported) ⚠; 269,402.6 ÷ 21 = **12,828.7** (matches the PDF). Jan–Nov: 8,570,729 ÷ 243 = 35,270; 2,097,138.9 ÷ 243 = 8,630.2; ticket 24.5m. The 243 working days reconcile with the rows (22×6 + 23×3 + 21×2 = 243) ✅. |

### 13.2 The Monthly Series, Reconciled

| Month 2026 | Payments | Amount (亿元) | Days | Per day | Per day (亿元) | Ticket (RMB m) |
|---|---|---|---|---|---|---|
| Jan | 731,130 | 169,858.0 | 22 | 33,233 | 7,720.8 | 23.2 |
| Feb | 571,403 | 136,343.8 | 22 | 25,973 | 6,197.4 | 23.9 |
| Mar | 786,441 | 202,500.9 | 22 | 35,747 | 9,204.6 | 25.7 |
| Apr | 794,697 | 170,321.9 | 22 | 36,123 | 7,741.9 | 21.4 |
| May | 701,130 | 148,250.7 | 22 | 31,870 | 6,738.7 | 21.1 |
| Jun | 810,563 | 182,127.0 | 22 | 36,844 | 8,278.5 | 22.5 |
| Jul | 836,827 | 193,509.3 | 23 | 36,384 | 8,413.4 | 23.1 |
| Aug | 791,214 | 194,011.4 | 21 | 37,677 | 9,238.6 | 24.5 |
| Sep | 865,045 | 225,893.6 | 23 | 37,611 | 9,821.5 | 26.1 |
| Oct | 807,230 | 204,919.7 | 23 | 35,097 | 8,909.6 | 25.4 |
| **Nov** | **875,049** | **269,402.6** | **21** | **41,669** | **12,828.7** | **30.8**  ✅ (当年 PDF; ticket column computed by me) |

**Reconciliation against the headline — the two agree.** The eleven rows sum to **8,570,729** and **2,097,138.9 亿元**; the headline says **857.1万笔** (8,571,000) and **209.7万亿元** (2,097,000 亿元). The differences are rounding at the headline's precision (0.003% of count; 0.007% of amount). **No discrepancy to report.** ✅ **Month on month (October → November 2026):** payments **+8.4%** (875,049 vs 807,230); amount **+31.5%** (269,402.6 vs 204,919.7). **Because November had 21 working days against October's 23, per-day growth is much larger: +18.7% in payments per day (41,669 vs 35,097) and +44.0% in amount per day (12,828.7 vs 8,909.6).** ✅

**Year on year is not computable from primary sources this pass.** The 历年 file gives annual totals only; no monthly 2025 series was found, so **a November 2026 vs November 2025 comparison cannot be made without inventing one** ⚠. The nearest legitimate comparison is against **2025's full-year average ticket** (§13.4): November 2026's RMB 30.8m is **+44.3%** above 2025's RMB 21.3m — which says ticket size is rising, not that volume is rising year on year. ✅

### 13.3 The 2015–2025 Annual Series

| Year | Payments | Amount (亿元) | RMB tn | YoY payments | YoY amount | Ticket (RMB m) |
|---|---|---|---|---|---|---|
| 2015 | 86,703 | 4,809.0 | 0.48 | — | — | 5.5 |
| 2016 | 636,146 | 43,617.8 | 4.36 | +633.7% | +807.0% | 6.9 |
| 2017 | 1,259,063 | 145,539.6 | 14.55 | +97.9% | +233.7% | 11.6 |
| 2018 | 1,442,382 | 264,463.2 | 26.45 | +14.6% | +81.7% | 18.3 |
| 2019 | 1,884,288 | 339,255.4 | 33.93 | +30.6% | +28.3% | 18.0 |
| 2020 | 2,204,912 | 452,719.2 | 45.27 | +17.0% | +33.4% | 20.5 |
| 2021 | 3,341,641 | 795,998.9 | 79.60 | +51.6% | +75.8% | 23.8 |
| 2022 | 4,400,375 | 966,962.1 | 96.70 | +31.7% | +21.5% | 22.0 |
| 2023 | 6,613,290 | 1,230,635.6 | 123.06 | +50.3% | +27.3% | 18.6 |
| 2024 | 8,216,891 | 1,754,928.1 | 175.49 | +24.2% | +42.6% | 21.4 |
| **2025** | **8,441,897** | **1,801,526.9** | **180.15** | **+2.7%** | **+2.7%** | **21.3**  ✅ (历年 PDF; conversion at 10,000 亿元 = RMB 1tn; growth and ticket computed by me) |

**Something worth noticing: 2025 grew only 2.7% in both count and value** — a sharp break from a decade of double- and triple-digit growth (2024 was +24.2% / +42.6%). ⚠ I cannot explain it: the operator publishes no commentary, and the obvious candidates (base effects, a reporting change, a plateau in participating banks' routing) are unverifiable. **Flag it; do not explain it.** It also means the 2026 comparison in §13.6 is against a flat prior year, which flatters the 2026 numbers.

**CAGR 2015→2025:** payments **58.1%** per year ((8,441,897/86,703)^(1/10) − 1); amount **80.9%** (4,809.0 → 1,801,526.9 亿元) ✅. **Caveat: 2015 was a partial year** — Phase 1 went live in October 2015 — so a CAGR measured from 2016 (the first full year) would be materially lower. ✅

### 13.4 Average Ticket and What It Means

Average ticket: **RMB 5.5m (2015) → 11.6m (2017) → 18.3m (2018) → 23.8m (2021) → 21.3m (2025) → 30.8m (November 2026)** ✅ (computed). Ticket **quadrupled 2015–2021**, **fluctuated between RMB 18m and 24m for four years**, then **jumped to RMB 30.8m in November 2026** — the highest monthly average in the 2026 series and above every annual average published. Two inferences:

1. **CIPS is not a retail rail and is moving further from one.** A RMB 25–31m average ticket is corporate/treasury/interbank scale; the batch and round-the-clock features serve **bulk corporate and treasury flow**, not remittances.
2. **The 2026 jump may be a mix shift** toward large-value treasury or bond-settlement flows rather than a broad increase in payments. ⚠ **The operator does not publish volumes by business type**, so this cannot be verified — and that is the real limitation: CIPS publishes totals only (笔数, 金额, 工作日数量, 日均笔数, 日均金额), so "what is the composition of the flow?" cannot be answered publicly. ✅

### 13.5 Participants and Reach

The statistics pages carry no participant counts; those are published as participant announcements. ⚠ **This pass could not re-verify them** — web_search returns empty on this host, and the 公司新闻 listing's first page (reviewed 2026-12-27) carries no participant-count article. The figures below are **cross-referenced from [cnaps_guide.md](cnaps_guide.md) §7.1 and flagged**:

| Date | Direct | Indirect | Source and status |
|---|---|---|---|
| **End-October 2025** | **187** | **1,559** | CIPS announcement #114; indirects Asia 1,143 (mainland 566), Europe 261, Africa 64, N. America 34, S. America 33, Oceania 24; 122 countries — ⚠ **cross-referenced, not re-verified** |
| **End-June 2026** | **210** | **1,619** | CIPS announcement #118; reported as the first time direct passed 200 — ⚠ **cross-referenced, not re-verified** |
| Reach claim | — | "4,900+ banking institutions, 187+ countries" | ⚠ operator/press claim, unaudited, not reconciled to the counts above |

**No participant number is invented here, and none has been rounded or interpolated.**

Three observations that do not depend on the exact numbers. **The tier ratio is roughly 8:1 indirect-to-direct** (1,619 : 210), the arithmetic signature of a heavily outnumbered entrant tier — and with ~8 indirect participants per direct participant, average indirect volume must be very small, which is what makes §15's criticism worth taking seriously. **If 210 direct participants carry 8.57m payments in 11 months**, that is **~3,710 payments per direct participant per month — 177 per working day** ✅ (8,570,729 / 210 / 11; / 21): not trivial, but nowhere near a domestic RTGS participant, and certainly concentrated in the largest banks (distribution unpublished). And **"187 countries" and "122 countries" are different claims** (reach via the network vs countries with a registered participant) and should not be used interchangeably.

### 13.6 The 2026 Run Rate Against 2025

- **Jan–Nov 2026 alone exceeds 2025's full year on both axes**: 8,570,729 ÷ 8,441,897 = **101.5%** of 2025's count, and 2,097,138.9 ÷ 1,801,526.9 = **116.4%** of its value, with December to spare ✅.
- **Annualised on eleven months:** 8,570,729 × 12/11 = **9.35m payments** (vs 8.44m, **+10.8%**) and 2,097,138.9 × 12/11 = **2,287,788 亿元 = RMB 228.8tn** (vs 180.15tn, **+27.0%**) ✅ (plain 12/11 annualisation, ignoring December's typically strong month-end).
- **November alone was 15.0% of 2025's entire year's value** (269,402.6 ÷ 1,801,526.9) ✅.
- **Per day:** 2026 Jan–Nov averaged 35,270 payments and 8,630.2 亿元. For reference, 2024's 8,216,891 over **269 working days** (the CIPS count in PBOC's 2024 report, ⚠ cross-referenced from [cnaps_guide.md](cnaps_guide.md) §12 item 36) gives **30,546 per day and 6,523.9 亿元** — so the 2026 run rate is roughly **+15% in payments per day and +32% in value per day over 2024** ✅.

**The disciplined statement:** CIPS in 2026 runs at about **9.3–9.4m payments and RMB 229tn a year**, a step up from a flat 2025, with value growing about twice as fast as count — consistent with the ticket rise in §13.4. **Whether that is broad growth or a big-ticket tail cannot be determined without the business-type data the operator does not publish** ⚠. And any growth claim that omits (a) count or value, (b) the base year and (c) whether the base was partial should be treated as a claim, not a fact.

---

## 14. The Comparison

### 14.1 The Axis Table

[financial_infrastructure_guide.md](financial_infrastructure_guide.md) owns the international comparative frame (Fedwire, T2, CHAPS, MEPS+ and the PFMI taxonomy) and [cnaps_guide.md](cnaps_guide.md) owns CNAPS. This table keeps to the axes that decide a corridor design, and marks what is cross-referenced rather than re-verified.

| Axis | **CIPS** | **SWIFT** | **CNAPS HVPS** | **Clearing-bank / correspondent / NRA routes** | **USD clearing (Fedwire / CHIPS)** |
|---|---|---|---|---|---|
| **What settles** | RMB obligations between CIPS participants; DvP/PvP cash legs, CCP settlement, clearing-institution lending; **HKD** on a separate mechanism | **Nothing** — messages only | RMB obligations between onshore participants | RMB obligations, settled inside the correspondent's, clearing bank's or onshore bank's own CNAPS position | USD obligations between US participants |
| **Whose money** | **PBOC central-bank money** (operator's segregated PBOC clearing account + participants' PBOC clearing accounts). **HKD: commercial-bank money at an agent settlement bank** | None | PBOC central-bank money, in participants' own settlement accounts | The intermediary's central-bank money; the client's claim is a **commercial credit claim on that intermediary** | US central-bank money (Fedwire); CHIPS nets and settles over Fedwire |
| **Who can join** | Direct: PBOC-approved, with the 办法's six conditions and four capability routes (§5.3). Indirect: via a direct participant's vetting. Custodian: 17 banks, six conditions | Any SWIFT member (a messaging community) | Chinese banking institutions and licensed participants; closed | Any bank with a counterparty willing to take it — no membership of anything | US chartered banks and licensed foreign banking offices; CHIPS: participating banks |
| **Operating hours** | **5×24+4** — day session 08:30–17:30, night session 17:00–08:30 Beijing, two sweeps a day, seven states (§8) | Messaging continuously available | **5×21+12, extended to 5×22.5+13.5 from October 2026** ⚠ cross-referenced from [cnaps_guide.md](cnaps_guide.md) §12 | The intermediary's hours, plus its cutoffs | Historical 21.5-hour RTGS day for Fedwire ⚠ not re-verified this pass |
| **Message standard** | **CIPS's own standard**, compiled using the ISO 20022 **methodology** ( Article 28; §11.3) | SWIFT MT and ISO 20022 (CBPR+) | PBOC's own specifications ⚠ ISO status not verified | SWIFT or proprietary, bilateral | ISO 20022 (Fedwire migrated; CHIPS likewise) ⚠ not re-verified this pass |
| **Legal finality** | **Article 19**: RTGS irrevocable on debit/credit; **timed net irrevocable once netted**; queued items returned at 场终/日终. ⚠ No insolvency shield stated in the rulebook (§7.3, §12.1) | None — SWIFT provides no finality | RTGS final on settlement-account debit/credit | **No settlement finality at the client level** — a credit claim on the intermediary | Final on Fedwire debit/credit (Regulation J / UCC 4A-403 in the US) ⚠ not re-verified this pass |
| **What it is in one line** | A wholesale FMI that clears and settles RMB in PBOC money | A messaging cooperative | The domestic final-settlement spine | A set of commercial arrangements *over* the spine | The USD equivalents of HVPS + a netter |

**Cleanest way to say the CIPS/SWIFT difference:** CIPS **mutates a balance**; SWIFT **moves a message**. Everything else about the two — membership, standards, hours, governance — follows from that. **Cleanest way to say the CIPS/CNAPS difference:** CNAPS is **the money**; CIPS is **a way of telling the money to move**, executed through CNAPS. This is why CIPS can be legally separate and operationally dependent at the same time, and why CIPS's calendar is a function of HVPS's (§8.1). **mBridge and other multi-CBDC projects:** ⚠ **not assessed this pass** — no primary source was retrieved, so this guide states nothing about their current design, participants or status beyond this note. CIPS's rulebook, operating guide and HKD guide contain no reference to them ✅ (read in full), which is the only thing this pass can say with confidence: they are not part of CIPS's published architecture.

### 14.2 What CIPS Does Not Replace

Five flat statements, each defensible on the evidence above:

1. **It does not replace SWIFT.** Different function (§11.5). A bank still needs messaging for everything that is not a CIPS message — and for every payment that is not CIPS-eligible. CIPS's own standard is **its own**, not SWIFT's; the two coexist and the 2016 MoU ⚠ (cross-referenced) reflected coexistence, not substitution.
2. **It does not replace the RMB clearing-bank network or the correspondent relationship.** The four routes in [cnaps_guide.md](cnaps_guide.md) §7.5 are alternatives and complements: a clearing bank is often itself an indirect or direct CIPS participant, and most banks' first RMB corridor is still a correspondent. CIPS is the *fourth* route, not the replacement of the first three.
3. **It does not replace CNAPS.** CIPS cannot settle without HVPS; there is no CIPS money, only CIPS messages over PBOC money (§6).
4. **It does not replace a bank's own liquidity operation.** Direct participation **creates** a liquidity obligation: two funding deadlines a day, a 16:00–17:00 pre-injection window, a minimum funding limit calibrated on 90 days of history, ring-fenced funds reported the day before, and a sweep at each session end (§6.4, §8.2). The correspondent route delegates that; the direct route internalises it.
5. **It does not replace, or compete with, the dollar clearing system.** CIPS settles RMB (and, separately, HKD for one connect scheme). It is not a multi-currency settlement system, and its members' USD business runs on Fedwire/CHIPS. The comparative claim worth making is narrower and more accurate: **CIPS is the RMB corridor's own rail** — the infrastructure that makes the RMB a currency with a domestic-independent cross-border settlement institution, the way the dollar has one and the euro has one. That is a structural claim about currency infrastructure, not a claim about displacing the dollar in payments.

---

## 15. The Criticism and the Case Against the Thesis

### 15.1 The Case Against, at Full Strength

Nine arguments, each stated as its best proponent would state it. **None of these is dismissed here.** Their evidence basis is given so a reader can weigh them.

**1. Reach is not volume.** The headline "210 direct, 1,619 indirect" ⚠ (cross-referenced) is a **membership** number. The volume number is 8.57 million payments in eleven months of 2026 — across roughly 1,829 participants that is **about 430 payments per participant per month**, or **about 20 payments a working day per participant** on a flat average. ✅ (computed: 8,570,729 / 1,829 / 11 = 426; 426 / 21 = 20.3) Because the distribution is unpublished and is certainly concentrated in a handful of Chinese banks, **the median participant's volume is probably in the low tens of payments a day or fewer.** "4,900 banking institutions in 187 countries" ⚠ is a reach claim that cannot be audited from the operator's own statistics. The critic's line: *a network is measured by what flows through it, not by its directory.*

**2. 209.7 trillion is turnover, not a balance, and turnover is counted in a system that sweeps twice a day.** The January–November 2026 figure of RMB 209.7 trillion is a **flow** — annualised, about 228.8 trillion. A flow says nothing about how much RMB is standing behind it. Worse, the architecture **inflates the flow relative to the stock**: because CIPS accounts go to zero at 场终 and 日终 and are re-funded for the night session, **the same balance can support two full cycles of volume in one day** (§6, §8.2). The critic's line: *do not read 229 trillion as "RMB internationalisation"; it is a gross turnover figure on a system that empties twice a day.* ✅ (the zero-balance and two-sweep facts are verified; the inference about gross-up is arithmetic, not assertion)

**3. The participant count includes banks that route a handful of payments — and the rulebook invites it.** The access tests admit a bank whose CIPS volume is in the top 15% of its home market with 20% growth, or whose claim rests on being "distinctive" or having "a business speciality" (§5.3) — **i.e. banks admitted for strategic reasons, not volume.** The funds custodian mechanism (§5.6) makes it cheap for a small overseas bank to become a direct participant. Meanwhile the 8:1 indirect-to-direct ratio means indirect volume per relationship is tiny. The critic's line: *membership is a strategic asset for the operator; it is not evidence of traffic.*

**4. The system's liquidity rests on PBOC accounts that most foreign banks cannot hold, and the funds custodian is a workaround, not a fix.** Read the custodian conditions: to be a custodian you must be **an HVPS direct participant with a PBOC clearing account, with RMB agency-clearing experience, three clean years, and a target client base** (§5.6). The published list of 17 is **all Chinese-headquartered or onshore-incorporated** — four are the onshore entities of foreign banks (Standard Chartered China, HSBC China, DBS China, UOB China), one is BOCHK. So a Singapore or London bank wanting direct participation must:
- **buy liquidity access from a Chinese competitor's onshore entity**, and
- **post a compliance deposit of at least 15% of its minimum funding limit** because it has no PRC commercial presence (§5.8), and
- fund **before 09:00 Beijing and again in the 16:00–17:00 Beijing window**, in a currency it may have to source, through a bank it does not control.

The critic's line: *CIPS has not solved the access problem; it has outsourced it to 17 banks, all of which are on one side of the market.*

**5. The HKD business and the information services are small relative to the messaging, and the operator does not publish their volumes.** The HKD business exists for one scheme (Bond Connect Southbound), runs two short daytime sessions, settles in **commercial-bank money with a commercial credit line** (§9.2), and **has no published volume series since its 2021 trial guide** ✅ (业务统计 publishes RMB only). The six information services are described in marketing paragraphs with **no published adoption or usage figures**. The critic's line: *if these products were material, the operator would publish their numbers — it publishes the RMB series monthly.* ⚠ (absence of publication is not proof of small size; it is a legitimate inference about priority)

**6. Direct participation is expensive, and the costs are front-loaded.** Take the published requirements as a bill of materials: the 办法's six conditions and four capability routes; **three years of audited accounts plus a current credit rating**; a **12-month** system build against Q/CIPS 0002; **2 or 4 leased lines** with a Hong Kong transit option; **PMTS-CAE** plus digital certificates on a signing server; a built-or-modified message application with STP; **separate test and production environments**; **scenario-level message acceptance plus business acceptance**; **3 months of live operation before batch/netting permission**; the **15% compliance deposit**; and an ongoing two-deadline-per-day liquidity operation. And then the participant gets **177 payments a day on average** (§13.5). The critic's line: *the fixed cost of direct participation is institutional-scale; the variable benefit is retail-scale.*

**7. "Nobody is paid in RMB, so the corridor is only as big as China's trade."** The demand-side criticism: RMB internationalisation stalls at the point where an exporter wants to be paid and an importer wants to pay, because invoicing currency follows the invoicing party's power, not the settlement rail's quality. Build a perfect rail and the corridor is still China's trade plus offshore RMB asset flows. ⚠ **This pass retrieved no evidence on RMB invoicing share, so this argument is stated as an argument, not asserted as fact.** Its force is logical rather than empirical: CIPS volume should scale with trade and portfolio settlement, not with the ambition of the rail.

**8. The PFMI claim is self-declared, and there is no disclosure report.** §2.4 and §12.4. No published ownership, no capital, no governance detail, no quantitative risk disclosure, no loss-allocation, the participant management measures not published as a document, and two of four access tests discretionary. The critic's line: *"complies with the PFMI" is a marketing sentence until there is a document a foreign risk officer can put in front of a supervisor.*

**9. "5×24+4 sounds continuous; the domestic calendar and the end-of-day zero still bind."** The real constraints: two sweeps a day (§6.1); a **funding deadline of 09:00 and a pre-injection window of 16:00–17:00** (§8.2); a **pre-injection conversion triggered by HVPS's state, not by a CIPS clock** (§8.1); seven states, one of which (`S`-day 04:30) is a calendar artefact; a calendar published once a year that participants must load; holidays where CIPS may be open but funding is voluntary (§8.3); and netting capacity fixed **the day before** by the 15:00–07:30 ring-fencing report (§8.2). The critic's line: *the system's availability is continuous; the participant's liquidity is not, and liquidity is what settles payments.*

### 15.2 The Case For

Six counter-arguments, equally at strength.

**1. The design choices are conservative and correct, and they are the reason the criticism in 15.1(2) does not bite.** A settlement system that **holds no credit**, **cannot overdraw**, **may not take deposits at commercial banks** and **may not accumulate a clearing float** (Articles 8–9) has eliminated the failure mode that destroyed confidence in correspondent banking: the settlement institution becoming a counterparty. The critic's "turnover is not a balance" is true — and it is a *feature*. The correct comparison is not to a deposit stock; it is to **every other RTGS system**, whose turnover also dwarfs its participants' balances. No central bank's RTGS is criticised for gross turnover; CIPS should not be either.

**2. The architecture is unusually transparent for a payment system.** The **entire rulebook is published** on the operator's site in full, along with the **six-part operating guide** and the **65-article HKD guide** — with message identifiers, formulas for available balances and net debit caps, minute-level timetables and the fee *categories*. Most payment systems publish a fraction of that. The 15% deposit is **published** (§5.8) rather than negotiated; the custodian conditions are published; the access tests are published. The transparency gap is about **governance and risk disclosure**, not about the mechanics.

**3. It went ISO 20022-methodology from the start, and its standard is under active revision.** The requirement to adapt to the "latest published standard" (Article 28) is a standing obligation, the standard has a six-category structure covering payments, financial markets, account/cash management, liquidity, system and general information (§11.1), and the operator is procuring third-party testing for a **"message standard optimisation project"** ✅ (集采公告, 2026-06-26). A bank that builds to it once has a standards path; a bank that builds to MT has a migration ahead of it.

**4. 5×24+4 genuinely covers every session of the trading day — as §8.4 shows on the clock.** London's entire business day falls inside the night session; New York's entire trading day falls inside the night session; Singapore is on Beijing time. The batch deadline lands at **23:00 GMT** and **18:00 EST**, and the payment deadline at **00:00 GMT** and **19:00 EST** — later than most correspondents' RMB cutoffs. Add the S-day 04:30 opening after a Chinese holiday, and the "extra 4 hours" is a real gift to the markets that are working when China is not. **The availability claim is not spin; the timetable is better than the slogan.**

**5. Participant growth is real, and the custodians and compliance deposit are evidence of institutionalisation, not of failure.** 210 direct participants by mid-2026 ⚠ (cross-referenced), up from 187 at end-October 2025 ⚠; **17 funds custodian banks** as of November 2026 ✅, including four onshore foreign banks and BOCHK — an admitted and staffed mechanism rather than an improvisation; a **published compliance deposit rule**; a **published participant management measure** under a PBOC filing. A system that did not expect overseas direct participation would not have built the custodian role, published its conditions, and priced the deposit. **The workaround is a design feature with a published price.**

**6. The information services are optional and they do not change the settlement design — which is exactly the conservative case.** 全额汇划, 跨行账户集中可视, 支付透镜, 汇路指南 and 数据洞察 are value-added services bolted on to a settlement core that remains zero-balance, no-accumulation, central-bank-money. **A bank can ignore all six and lose nothing in settlement.** That is the right way round: innovate at the edges, keep the core boring. And the L/C product is a genuine expansion of the addressable corridor — into trade finance, bank-to-corporate — that no competitor is attempting in RMB.

**7. Scale, on the operator's own numbers, is not in dispute.** Payments went from 86,703 in a partial 2015 to **8,441,897 in 2025** — roughly **97×** — and value from 4,809 亿元 to **1,801,526.9 亿元** — roughly **375×** ✅ (computed). 2026 is running at **101.5% of 2025's full-year count and 116.4% of its value in eleven months** ✅. Even allowing for the flat 2025, the decade is the fastest growth curve of any wholesale payment system for which I have a series in this repository.

### 15.3 Where That Leaves the Question

Both cases are true, at different levels, and the disagreement is mostly about **what a payment system is for.** **No correct option is declared here.** The defensible position after this evidence is: **the settlement design is conservative and sound; the value it moves is real but is a flow on a system that empties twice a day; the growth is a reach-and-corridor story; and the binding constraints for a foreign participant are liquidity access, calendar discipline and compliance cost — which is a per-bank arithmetic question, worked in §16.**

- If the question is **"is the architecture sound?"** the answer is yes: zero balance, no accumulation, central-bank money, PBOC supervision, published rules, detailed liquidity controls, scenario-level acceptance testing with STP as a condition of going live. The criticism of the architecture mostly restates its design.
- If the question is **"is the reach real?"** the answer is yes and the answer is also "reach is not the same as volume". The 8:1 ratio and the missing distribution data are the strongest single criticism in this guide.
- If the question is **"is the growth real?"** the arithmetic says yes for 2026 and yes over a decade, with a flat 2025 that nobody has explained and a 2026 that is running at +10.8% in count and +27.0% in value annualised (§13.6).
- If the question is **"can a foreign bank use it cheaply?"** the answer is no, and that is where the custodian mechanism, the 15% deposit, the 12-month build and the two-deadline liquidity operation all point.

---

## 16. A Cymbal Bank Worked Example

### 16.1 The Situation

**Cymbal Bank** is a Singapore-incorporated bank with an APAC hub in Singapore. It holds no PBOC clearing account, has no PRC subsidiary, and is not an HVPS direct participant. It routes its RMB cross-border payments through a correspondent that is a CIPS participant. It is being offered **indirect** and **direct** CIPS participation. The assumptions, all illustrative:

| Assumption | Value |
|---|---|
| Monthly RMB cross-border volume | **40,000 payments** |
| Monthly value | **RMB 60 billion** (600 亿元) |
| Average ticket | **RMB 1.5 million** |
| Working days per month | 21 |
| PRC commercial presence / PBOC account / HVPS participation | **none / none / no** |
| Current route | correspondent bank (CIPS indirect participant)  ⚠ **Every figure in this section is an illustrative assumption unless marked otherwise.** No real bank, vendor or person is named; no vendor price list is used. |

### 16.2 The Volume Arithmetic

| Derived figure | Arithmetic | Result |
|---|---|---|
| Payments per working day | 40,000 ÷ 21 | **1,905** |
| Value per working day | RMB 60bn ÷ 21 | **RMB 2.857 bn** |
| **Share of November 2026 CIPS payments** | 40,000 ÷ 875,049 | **4.57%** |
| **Share of November 2026 CIPS value** | 600 ÷ 269,402.6 (both 亿元) | **0.223%** |
| Annualised payments | 40,000 × 12 = 480,000 | **5.1%** of annualised 2026 count (9,349,886) |
| Annualised value | 720 bn = 7,200 亿元 | **0.031%** of annualised 2026 value (2,287,788 亿元) |
| Cymbal ticket vs CIPS November average | RMB 1.5m vs RMB 30.8m | **~1/20th** of the network's  ✅ (arithmetic shown; CIPS denominators from §13)  By count Cymbal is roughly one payment in twenty; by value a rounding error — the consequence for the decision is in §16.7. |

### 16.3 The Liquidity Arithmetic

A direct participant funds a **zero-balance account** to a **minimum funding limit** calibrated on the **average and peak of the last 90 days** (§6.5), before **09:00** and again in the **16:00–17:00** window, and is **swept at 17:00–17:30 and 08:00–08:30** (§6.1, §8.2). The operator publishes the method but not the formula or value, so:

| Item | Assumption | Arithmetic | Result |
|---|---|---|---|
| One day's average outflow | 1 day | 40,000 ÷ 21; 60bn ÷ 21 | 1,905 payments; **RMB 2.857 bn** |
| Illustrative minimum funding limit | ~1 day's average outflow (⚠ the operator sets the real figure; peak days may be 2–3×) | 2.857 bn × 1 | **~RMB 2.86 bn** |
| Illustrative peak-day limit | 3× average (⚠ assumption) | 2.857 bn × 3 | **~RMB 8.57 bn** |
| Ring-fenced funds if netting | operator-computed debit floor from reported originator limits (§6.5) | ⚠ not modelled | separate amount |
| **Compliance deposit** (published: ≥15% of the minimum funding limit) | 15% × 2.857 bn | **≥ RMB 428.6 m** | ✅ the 15% rule is published; the base is illustrative |

**It is not a balance Cymbal loses**; it is a balance it must place at 09:00 and 16:00–17:00 Beijing and recover at 17:00–17:30 and 08:00–08:30. Over 250 working days that is roughly **RMB 714 bn of gross prefunding turnover a year** (2.857 bn × 250) for RMB 720 bn of annual flow. The cost is operational, not a loss: **two funding calls** at 09:00 and 16:00 SGT; **sweep discipline** (a missed pre-injection means 待注资 and no night business); **the custodian dependency** (§16.6) — Cymbal cannot inject, so its custodian must send hvps.112 on its behalf (§6.4); and **the deposit**, a locked RMB amount whose nature (cash, guarantee, pledge) the operator does not state ⚠.

### 16.4 Hours and Cutoffs

| | **Correspondent route** | **Direct participation** |
|---|---|---|
| Published cutoffs | **No** — set by the correspondent, unpublished, changeable at its discretion | **Yes** — Article 15 obliges publication; the schedule is the same for every participant (§8.2) |
| Day session | the correspondent's | **09:00–17:00 SGT**; batch/CCP stop 16:00 SGT; payment cut-off 17:00 SGT |
| Night session | the correspondent's | **17:00–08:00 SGT**, pre-injection **16:00–17:00 SGT** |
| Coverage per system working day | the correspondent's | **23 of 24 hours** (two sweeps account for the rest) |
| Queue visibility / control | the correspondent's | **own queue** — query (cips.313/314), reorder (cips.353), cancel (cips.303) |
| Holiday arrangement | the correspondent's | S-day **04:30 SGT** opening; extra sessions on domestic holidays when an overseas market works (§8.3)  ✅ (CIPS times from 操作指引 Part 3; Singapore on Beijing time, so conversions are the identity) |

**What Cymbal gains, stated without inflation:** published uniform cutoffs, hands-on queue control, a **16:00 SGT batch cut-off** (batch submitted in its own day settles that day), and the whole Singapore evening inside a CIPS session. It does **not** gain "24/7": after 17:00 SGT it is in the night session, whose funding is due at **16:00–17:00 SGT** — **before its day session closes**. That is the practical trap for a Singapore bank. ⚠ **Do not put a number on the correspondent side:** its cut-off is a commercial term, unpublished, and obtaining it in writing is itself the argument — Cymbal cannot see or change it.

### 16.5 Cost: What Is Published and What Is Not

| Published | Detail |
|---|---|
| Fee **categories** | **年费, 系统运行费, 报文处理费** — 操作指引 Part 6 §2.1, §2.3 |
| Fee **mechanism** | "体内计费、体内外缴费": monthly fee list (cips.611), auto-debit from the CIPS account ~09:10 on the first system working day, or payment against invoice |
| Fee **amounts** | ❌ **not published** |
| Compliance deposit | **≥15% of the minimum funding limit** for an overseas bank-type direct participant with no PRC commercial presence ✅ |
| Custodian fees, network, software, build | ❌ **not published** — Q/CIPS 0002 and the message standard come from the CIPS 全球统一服务平台; implementation is the participant's own build  A cost comparison cannot be sourced and this guide will not fabricate one; operator-side amounts must be quoted in writing (§16.7). |

### 16.6 The Custodian Question

**As a Singapore bank, Cymbal cannot inject into a CIPS account itself** — no PBOC clearing account, not an HVPS participant. Under Article 10 and the 资金托管 FAQ, an overseas direct participant in that position **shall appoint a funds custodian bank** (§5.6). So the direct option arrives **with a mandatory dependency**:

- **The custodian must be one of the 17** ✅ (as of November 2026) — all Chinese-headquartered or onshore-incorporated: the large Chinese banks, Standard Chartered China, HSBC China, DBS China, UOB China, BOCHK, Xiamen International Bank (§5.6). **There is no purely offshore option**: Cymbal would buy its RMB liquidity access from a competitor's onshore entity or a Chinese bank, at unpublished terms.
- **The custodian holds the PBOC-side liquidity.** Its PBOC clearing account funds Cymbal's CIPS account, so Cymbal's claim is against the custodian's intraday position — **a new intraday counterparty exposure** (illustratively RMB 2.86 bn) alongside an account with no credit of its own. That is a **credit assessment of the custodian**, not of CIPS.
- **The relationship is slow to change and validated at message level:** registration form, service-agreement copy and other materials filed **within three months of signing the 参与者服务协议** ✅ (§5.6); and CIPS returns any injection whose payer clearing bank and receiving bank are not the same institution or **in a funds-custodian relationship** ✅ (§6.3). No one else may fund Cymbal.
- **The 15% deposit compounds it.** With **no PRC commercial presence** Cymbal is squarely inside the 合规保证金 rule ✅ (§5.8): at least 15% of its minimum funding limit, locked, securing its compliance and its liability for losses from breach. A bank with a PRC subsidiary would face neither the deposit (it is inside the onshore perimeter instead) nor, possibly, the custodian requirement — ⚠ the interaction is not spelled out on the published pages and should be confirmed with the operator.

### 16.7 The Recommendation

**For Cymbal Bank, on this arithmetic: take indirect participation now, and set an explicit, quantified trigger for direct participation later.**

1. **The flow does not justify the fixed cost.** 480,000 payments and RMB 720 bn a year is **5.1% of the network's count and 0.031% of its value**. Direct participation brings a 12-month build, 2–4 leased lines, dedicated communications software, certificates, STP-tested acceptance, a 3-month seasoning before netting, a mandatory custodian, a **≥15% compliance deposit** and a two-call-a-day liquidity operation. **None of that varies with volume; the flow does not cover it.** The arithmetic is not close.
2. **Indirect participation captures most of the service gain.** Cymbal's benefit case in §16.4 was published cutoffs, queue visibility, the 16:00 SGT batch cut-off and night coverage. An indirect participant sends through its sponsor's CIPS account and **inherits the sponsor's sessions and business permissions** — so the session coverage comes with the sponsor, with **no custodian, no deposit and no liquidity operation** ✅ (Article 8: no account; Article 11: the direct participant processes on the indirect participant's entrustment). What it gives up is queue control and the timing of its own pre-injection — real, but second-order for a RMB 1.5m-ticket customer flow.
3. **The ticket size argues against building a treasury-scale liquidity operation.** At RMB 1.5m average Cymbal is a **customer-remittance participant** (cips.111); the machinery that would justify direct access — DvP/PvP SSS, CCP settlement, batch netting, the priority stack's top four levels — is **not its business**, and RTGS payments like Cymbal's rank **last** in the priority order ✅ (§7.2).
4. **The custodian dependency is the decisive artificial obstacle.** Cymbal cannot become direct without buying liquidity access from one of 17 banks, all Chinese or onshore-incorporated, at unpublished prices, with a mandatory three-month registration and a message-level rule that no one else may fund it. **An institution should not build an operational dependency on a competitor's onshore entity to move 0.03% of a network's value.**

**The trigger to write down now.** Revisit direct participation when **any two** of these hold: (a) Cymbal's flow grows in **value**, not just count — the 0.03% of value is the problem, not the 5.1% of count; (b) the business mix shifts to treasury, bond settlement or netting-eligible bulk payments, where the sessions, the queue and the priority stack change outcomes; (c) Cymbal acquires a **PRC subsidiary**, removing both the deposit and most of the custodian case; (d) custodian terms become acceptable for the intraday exposure Cymbal would take. **One action worth more than the decision:** request from the operator, in writing, (i) the 年费 / 系统运行费 / 报文处理费 schedule, (ii) the minimum funding limit formula and 90-day calibration method, (iii) an FMI-equivalent risk disclosure and the 参与者管理办法, and (iv) the netting/CCP loss-allocation and settlement-finality position (§12.4). **All four are absent from the public site**, and all four move the arithmetic above. ⚠

---

## 17. The Claims Audit

### 17.1 Claims Audit Table

| # | Claim | Verdict | Source | Quality | Date |
|---|---|---|---|---|---|
| 1 | CIPS is a PBOC-approved wholesale system dedicated to cross-border RMB clearing; a financial market infrastructure of China | ✅ | 了解CIPS | Operator primary | 2026-12-27 |
| 2 | CIPS claims compliance with the PFMI and the Core Principles for SIPS | ✅ claimed / ⚠ substance unassessed | 了解CIPS | Self-declaration | 2026-12-27 |
| 3 | 《业务规则》: **30 articles, 6 chapters**; effective **2026-02-01**; repeals **银发〔2018〕72号** | ✅ | Rule PDF, read in full (Articles 30) | Primary rule text | listed 2025-12-30 |
| 4 | Document number **银发〔2025〕248号** | ✅ | 常见问题 citing Article 5 | Operator primary | 2026-12-27 |
| 5 | Issuance **2025-12-19**; **国务院公报 2026年第5号** | ⚠ **cross-referenced** from [cnaps_guide.md](cnaps_guide.md) §7.1 — not re-verified (the PDF prints no date or number) | — | Secondary | — |
| 6 | Accounts zero-balance, non-interest, non-overdrawable, end-of-day zero; funds belong to the participant; one per direct participant; none for indirect | ✅ | Article 8 | Primary | — |
| 7 | Operator's **segregated** PBOC clearing account, zero at end of day; **no commercial-bank accounts; no accumulation of clearing funds** | ✅ | Article 9 | Primary | — |
| 8 | **A direct participant is an HVPS indirect participant whose direct participant is CIPS**; funding moves over HVPS as A200/02126 into CIPS's own HVPS clearing account | ✅ | 操作指引 Part 4 §1.2, §2.1 | Operator primary | 2026-12-27 |
| 9 | Minimum funding limit from **90-day average and peak**; 14 working days' notice; local-holiday adjustment; 圈存资金, 借记下限, **net debit cap = ring-fenced funds**; available-limit formula | ✅ | 投产前准备 page; Part 4 §3.1, §3.2–3.3; Part 5 §2.1 | Operator primary | 2025-12-15 / 2026 / — |
| 10 | **Five** priority levels; two queues; FIFO within priority; bank-type SSS payment with insufficient balance is **rejected, not queued** | ✅ | Part 4 §3.4, §3.5.1 | Operator primary | — |
| 11 | Finality: RTGS irrevocable on debit/credit; timed net irrevocable **once netted**; queued/unconfirmed returned at 场终/日终, netting results excepted | ✅ | Article 19 | Primary | — |
| 12 | Processing notice is the booking basis; participant may use its local date as client value date | ✅ | Article 20 | Primary | — |
| 13 | Operator publishes the message standard; **AML requirements**; adapt to latest; six categories | ✅ | Article 28; CIPS服务 报文标准 | Primary | — |
| 14 | Standard compiled **using the ISO 20022 message-development methodology** | ✅ | 报文标准 ("基于 ISO 20022 所定义的报文制定方法编制") | Operator primary | 2026-12-27 |
| 15 | Alignment to **ISO 20022 2019/2026 version** | ❌ no evidence | Nothing on cips.com.cn states a version alignment | — | — |
| 16 | SWIFT–CIPS MoU **25 March 2016**; CIPS in SWIFTRef Sept 2017 | ⚠ cross-referenced from [cnaps_guide.md](cnaps_guide.md) §7.1 — not re-verified | — | Secondary | — |
| 17 | HKD guide listed **2021-09-24**, **12 chapters, 65 articles**; operates through an **agent settlement bank**; HKD 09:00–17:00 Beijing, **two sessions (09:00–13:00, 13:00–17:00)**, four states; direct participant holds an **HKD special account at the agent bank** | ✅ | HKD guide read in full; 规则指引 listing; HKD Articles 7, 11–16, 26 | Operator primary | listed 2021-09-24 / — |
| 18 | Identity of the HKD agent settlement bank(s) | ❌ not published | only the conditional "if there are two" (Art. 26) | — | — |
| 19 | **17 funds custodian banks as of November 2026**, named | ✅ | 资金托管 page | Operator primary | 2026-12-27 |
| 20 | **合规保证金 ≥ 15% of the minimum funding limit**; overseas bank-type direct participants **with no PRC commercial presence** | ✅ | 合规保证金 page | Operator primary | 2026-12-27 |
| 21 | 《参与者管理暂行办法》: **November 2023**; direct tests in Art. 5 (top 10% / top 15% with >20% two-year growth / leading-or-distinctive / business speciality); materials in Art. 6 (three years' audited accounts + credit rating; group exemption); indirect in Art. 15; registration via a direct participant in Art. 16 | ✅ | 常见问题; 申请 pages | Operator primary | 2026-12-27 |
| 22 | The 办法 is **not published as a document**; text appears only as quotations | ✅ finding of absence | Site review | — | 2026-12-27 |
| 23 | Three network access centres (**Shanghai/Wuxi primary-backup, Hong Kong transit**); **2 or 4 leased lines**; **PMTS-CAE**; technical guide **Q/CIPS 0002** | ✅ | 系统开发和资源准备, 验收 pages; Part 2 §2.1.1 | Operator primary | 2025-12-15 |
| 24 | **Nov 2026: 875,049 payments / 269,402.6 亿元 / 21 days / 41,669 per day / 12,828.7 亿元 per day** | ✅ | 业务统计 page + 当年 PDF | Operator primary | 2026-12-27 |
| 25 | **Jan–Nov 2026 headline 857.1万笔 / 209.7万亿元 equals the sum of the monthly rows** (8,570,729 / 2,097,138.9 亿元) | ✅ **reconciled** | rows summed by me | Operator + my arithmetic | 2026-12-27 |
| 26 | November per-day: PDF prints **41,669**; my division gives **41,667** | ⚠ 2-payment discrepancy, both reported | 当年 PDF | Operator primary | 2026-12-27 |
| 27 | **2025: 8,441,897 / 1,801,526.9 亿元 (RMB 180.15 tn)**; growth **+2.7%** on both axes; 2015–2025 series as tabulated; CAGR 58.1% (count) / 80.9% (value), 2015 partial-year caveat | ✅ | 历年 PDF; growth computed | Operator primary | 2026-12-27 / — |
| 28 | **187 direct / 1,559 indirect** (end-Oct 2025); **210 / 1,619** (end-June 2026); 122 countries | ⚠ **cross-referenced** from [cnaps_guide.md](cnaps_guide.md) §7.1 (#114, #118) — not re-verified | — | Secondary | — |
| 29 | Reach "4,900+ banking institutions, 187+ countries" | ⚠ claim, not auditable from operator statistics | cross-referenced | Press claim | — |
| 30 | No shareholder list published; 信息公开 carries only 《所属全级次企业名单》 (2023-09-12); no founding date or registered capital | ✅ finding of absence | 公司概况 / 信息公开 | Operator primary | 2026-12-27 |
| 31 | Leadership: 董事长 汪洪波, 总裁 陈劲, 纪委书记 毛广玉, 副总裁 谢铉洋、万泰雷、张明珅 | ✅ as published | 公司概况 | Operator primary | 2026-12-27 |
| 32 | **No PFMI disclosure report found on cips.com.cn** | ✅ finding of absence | Site review | — | 2026-12-27 |
| 33 | PvP an express settlement type; HKD the only foreign-currency business with a published guide | ✅ / ⚠ currency list and PvP volumes not published | Article 17; 规则指引 | Primary | — |
| 34 | mBridge and multi-CBDC projects | ❌ **not assessed this pass** — no primary source; no reference in the rulebook, operating guide or HKD guide | — | — | — |

### 17.2 What Could Not Be Verified

1. **The 2025-12-19 issuance date and the 国务院公报 2026年第5号 citation.** The PDF prints the article text only; Article 30 fixes the effective date. The document number is confirmed by the operator's FAQ; date and gazette are **cross-referenced from [cnaps_guide.md](cnaps_guide.md) §7.1 and flagged**. `pbc.gov.cn` and `gov.cn` were probed without locating a matching notice.
2. **The 2018 rule text (银发〔2018〕72号) and the 2015 text.** Neither obtained; neither document number for 2015 obtained. **Therefore §4.4 is inferred from the 2025 text alone** and is a list of provisions to check, not a verified diff.
3. **The 2026 participant counts.** Cross-referenced only: the 公司新闻 listing's first page (reviewed 2026-12-27) carried no participant-count article.
4. **Any PFMI disclosure, self-assessment, risk disclosure, capital figure or governance disclosure.** None found; 信息公开 carries one document.
5. **The 办法 as a document, and the 参与行为管理办法 referenced by the operating guide.** Conditions quoted on the FAQ; full text not published; conduct measures not located at all.
6. **The HKD agent settlement bank's identity, and HKD volumes** — no HKD series exists in the operator's statistics.
7. **Volumes by business type, participant or corridor.** Totals only (笔数, 金额, 工作日, 日均). The flow's composition cannot be derived.
8. **Year-on-year monthly comparison.** No monthly 2025 series located; the 历年 file is annual only.
9. **The fee schedule and the compliance deposit's nature** (cash, guarantee, pledge), and the interaction of a PRC subsidiary, HVPS participation and the custodian requirement.
10. **Search.** `web_search` returned empty on this host throughout (probed 2026-12-27) — **a limitation, not evidence of absence**. `web_extract` on cips.com.cn worked (the site is slow); `pbc.gov.cn` worked at listing level only; `data.cips.com.cn` is authenticated with no public machine-readable content retrieved.
11. **Why 2025 grew only 2.7%** — no operator commentary; flagged, not explained. **mBridge** likewise not assessed. **The 2015–2016 monthly series** does not exist publicly, so the partial first year distorts CAGR.
12. **Whether PvP is used other than through the SSS flow**, which currencies it covers, and any PvP volume series.

### 17.3 Glossary

| Chinese | English | Notes |
|---|---|---|
| 人民币跨境支付系统 | Cross-Border Interbank Payment System (CIPS) | The system; the operator's own English abbreviation |
| 跨境银行间支付清算有限责任公司 / 跨境清算公司 | CIPS Co., Ltd. | The operator; its own English rendering |
| 《人民币跨境支付系统业务规则》 | CIPS Business Rules | 30 articles, 6 chapters; 银发〔2025〕248号; effective 2026-02-01 |
| 《人民币跨境支付系统业务操作指引》 | CIPS Operating Guide | 6 parts, 2026; the operational detail |
| 《…港元业务操作指引（试行）》 | HKD Business Operating Guide (trial) | 12 chapters, 65 articles; listed 2021-09-24 |
| 直接参与者 / 间接参与者 | Direct / indirect participant | Account + bank code / bank code only, via a direct participant |
| 资金托管行 | Funds custodian bank | Bank-type direct participant funding another direct participant's CIPS account |
| 代理结算银行 | Agent settlement bank | **HKD only**: settles the HKD clearing results CIPS sends |
| CIPS 行号 | CIPS bank code | Unique participant identifier |
| 零余额账户 | Zero-balance account | No interest, no overdraft, zero at 场终 and 日终; one per direct participant |
| 注资最低限额 | Minimum funding limit | 90-day average and peak; 14 working days' notice |
| 圈存资金 | Ring-fenced funds | Batched-netting collateral; **equals the net debit cap** |
| 净借记限额 | Net debit cap | Limits net debit in batch settlement |
| 定时净额结算 / 实时全额结算 | Timed net / real-time gross settlement | Batch / individually initiated |
| 场终 / 日终 / S 日 | Session-end / day-end / S day | 17:00–17:30; 08:00–08:30; first day after a system holiday, opens 04:30 |
| 券款对付 / 同步交收 | DvP / PvP | Cash leg only; securities leg in the CSD |
| 中央对手集中清算 | CCP central clearing | Two-stage: receivables then payables |
| 清算机构借贷业务 | Clearing-institution lending business | GBA e-wallet cross-border settlement via NetsUnion / UnionPay |
| 合规保证金 | Compliance deposit | ≥15% of the minimum funding limit; no PRC commercial presence |
| PFMI | Principles for Financial Market Infrastructures | Claimed; no disclosure report published |

### 17.4 Cross-References and Further Reading

- [cnaps_guide.md](cnaps_guide.md) — CNAPS, HVPS/BEPS/IBPS, PBOC settlement accounts, domestic windows. **Its §7 is the CIPS-in-CNAPS view** (7.1 history, 7.2 domestic leg, 7.3 tiers and standards, 7.4 DvP, 7.5 the four corridor routes). Cross-referenced throughout; not re-derived.
- [financial_infrastructure_guide.md](financial_infrastructure_guide.md) — FMI taxonomy, finality, the PFMI frame, the international comparative set.
- [payment_rails_guide.md](payment_rails_guide.md) · [payments_hub_guide.md](payments_hub_guide.md) — the rail landscape and the hub that orchestrates rails.
- [ibps_payment_connect_guide.md](ibps_payment_connect_guide.md) — the Payment Connect corridor; the retail cross-boundary rail this guide's clearing-institution lending business touches.
- [nucc_netsunion_guide.md](nucc_netsunion_guide.md) — NetsUnion, the switch clearing institution in that mechanism.
- [chinese_bank_core_systems_guide.md](chinese_bank_core_systems_guide.md) — the bank-side systems and the message application layer a direct participant must build.
- [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md) — the Singapore regulatory frame relevant to the Cymbal Bank persona.

**Primary sources verified this pass (2026-12-27 unless dated):** cips.com.cn — 了解CIPS; 规则指引; 申请加入; 资金托管; 上线接入 and its eight sub-pages (2025-12-11/15); 常见问题; CIPS服务; 公司概况; 信息公开; 公司新闻 and 政策动态 listings; 合规保证金（按需）; 建立资金托管关系（按需）; 投产前准备; 上线阶段; 联调测试; 验收; 系统开发和资源准备; 制定接入方案和工作计划. Plus 《人民币跨境支付系统业务规则》 (listed 2025-12-30), 《人民币跨境支付系统业务操作指引》 (listed 2026-07-15), 《人民币跨境支付系统港元业务操作指引（试行）》 (listed 2021-09-24), and the 当年 / 历年 statistics PDFs.
**Not obtained:** the 2018 and 2015 rule texts; the 办法 as a document; the 参与行为管理办法; a PFMI disclosure or risk report; the HKD agent bank identity and HKD volumes; the fee schedule; the PBOC notice text for 银发〔2025〕248号; the gov.cn gazette text.

### 17.5 The Close

CIPS works because it is not clever. It holds nothing: no balance overnight, no float at a commercial bank, no accumulated clearing fund, no credit of its own. It borrows the only money that cannot fail — the PBOC's — and moves it between zero-balance accounts that are empty at 17:30 Beijing and again at 08:30, over the same HVPS plumbing that moves everything else in China. Its participants are its HVPS indirect participants, its operator is an HVPS direct participant, its calendar is the domestic calendar with a 04:30 start once a week, and its settlement finality is a book-entry sentence in Article 19 that fits in three lines. That is a conservative architecture, and it is why a decade of volume — 86,703 payments in a partial 2015, 8.44 million in 2025, on track for 9.3 million in 2026 — could be cleared without ever asking whether CIPS itself could fail.

The growth is real, and the growth is reach. What moved the 2026 numbers was a network of 1,600-odd indirect participants and 200-odd direct ones, seventeen custodian banks, a HKD product built for one connect scheme and six information services bolted to the side — not a new settlement mechanism. A foreign bank's question is therefore not whether the architecture is sound, and certainly not whether CIPS will replace SWIFT; it is which of the four routes, funded from whose PBOC account, at what compliance cost, with a custodian chosen from a list of seventeen. The arithmetic settles it more often than the ambition does: five per cent of the payments and three hundredths of a per cent of the value buys a service, not a seat at the table.

Read the rulebook, not the slogan. It says what the system is — a message and a ledger over somebody else's central-bank money, the RMB corridor's own rail.
