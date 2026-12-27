# IT Governance: The Decision Rights, the Board, the Frameworks, and the Refusals

> **Author:** Jack Liu Shurui, Solution Architect
> **Repository:** https://github.com/jackliusr/research · **Series:** Technology Research Guides · **Version:** 1.0 · **Date:** December 2026
> **Audience:** board and committee members and their company secretaries; CIOs, CTOs and heads of technology risk; internal audit; and the governance staff who draft the charters, the decision-rights matrix and the delegation schedule. This guide is written for the people who own the "who decides" — not the people who own the "what was decided".
> **Primary sources read this pass (27 December 2026):** isaca.org — the COBIT 7 framework page **and** the launch press release dated **19 November 2026** ✅, plus the ISACA Now commentary of 23 December 2026 ✅; isaca.org/resources/cobit confirms **five domains and forty objectives**, five framework sections and three assessment tiers ✅; itil.com's "New ITIL Explained" page confirming **ITIL (Version 5)**, a phased release, ITIL 4 still available ✅ (the page states no single release date ⚠); iso.org/standard/81684 for **ISO/IEC 38500:2024**, Edition 3, published **2024-02-23**, 21 pages, superseding the withdrawn 2015 edition ✅; the ISO/IEC JTC 1/SC 40 **white paper on the differences between ISO/IEC 38500:2015 and ISO/IEC 38500:2024** ✅ (principle count 6 → 11; six framework elements; the added model element); iso.org/standard/74358 for **ISO/IEC TR 38502:2017** ✅; **Regulation (EU) 2022/2554 (DORA)** — Articles 5 and 6 read in the EUR-Lex text ✅; **BCBS 239** at bis.org, published **09 January 2013**, Principle 1 and its paragraphs read in the PDF ✅; **UK Corporate Governance Code 2024** at frc.org.uk, published **22 January 2024**, Provision 29 from **1 January 2026** ✅; **SEC Release 33-11216**, 88 FR 51896, adopted **26 July 2023**, Item 106(c) and its compliance dates ✅; the **BPI/BITS board technology committee survey**, published **2 February 2026**, n=25 ✅; and the repository's own verified MAS ledger for the **Technology Risk Management Guidelines, 18 January 2021** ⚠ (cross-reference ledger).
> **Last Updated:** December 2026

*The deep-dive on IT governance as a decision system rather than a framework estate. It takes the decision-rights school ([it_strategy_guide.md](it_strategy_guide.md) §4) as given and does not re-derive COBIT, ITIL, TOGAF, the five decisions or the six archetypes; it does not re-teach the three lines, the compliance function, RCSA, the KRI framework or the mechanics of board pack construction ([../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md)). What it does is the part none of the existing guides carries: what changed in the frameworks while the sibling stood still, the standard that was written for the board and is cited nowhere in this repository, what regulators now make the management body sign, the committee architecture a bank actually runs, the delegation schedule that is the real governance document, the refusals a governance body must be able to make, and an honest ledger of what this pass could not verify.*

**Scope note on verification.** Every framework fact, date and structural claim below carries a mark. ✅ means read at the issuing body's own page, or in a statutory text, in this pass (27 December 2026). ⚠ means plausible, widely documented, and **not** primary-verified in this pass; ⚠ with a "cross-reference ledger" note means carried on a named sibling's verified ledger and not re-read here. ❌ means contradicted — no claim in this guide was found contradicted this pass. There is exactly one institution in any worked example — **Cymbal Bank** — and it is fictional and illustrative. No real bank appears in an example, no vendor is ranked, and no framework is called best. Nothing below reports a statistic that this pass did not read somewhere it can name.

---

**Table of Contents**

1. [The Overview, the Decoder, the Boundary and the Thesis](#1-the-overview-the-decoder-the-boundary-and-the-thesis)
2. [The Decision Rights: What the Matrix Fixes and What It Does Not](#2-the-decision-rights-what-the-matrix-fixes-and-what-it-does-not)
3. [The Board: What It Can Actually Govern, and What It Is Made to Sign](#3-the-board-what-it-can-actually-govern-and-what-it-is-made-to-sign)
4. [The Frameworks: What Changed While the Sibling Stood Still](#4-the-frameworks-what-changed-while-the-sibling-stood-still)
5. [ISO/IEC 38500: The Standard Written for the Board](#5-isoiec-38500-the-standard-written-for-the-board)
6. [The Regulators: What They Make the Management Body Sign](#6-the-regulators-what-they-make-the-management-body-sign)
7. [The Committee Architecture: Which Body Decides What](#7-the-committee-architecture-which-body-decides-what)
8. [The Delegation, the Exception and the Acceptance](#8-the-delegation-the-exception-and-the-acceptance)
9. [The Metrics: What Survives a Committee](#9-the-metrics-what-survives-a-committee)
10. [The Failure Modes: Governance Theatre and Its Variants](#10-the-failure-modes-governance-theatre-and-its-variants)
11. [The Assurance of Governance Itself](#11-the-assurance-of-governance-itself)
12. [The Refusals](#12-the-refusals)
13. [The Case Against, and the Shadow-IT Counter-View](#13-the-case-against-and-the-shadow-it-counter-view)
14. [The Cymbal Bank Worked Example](#14-the-cymbal-bank-worked-example)
15. [The Claims Audit](#15-the-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [The Glossary, the Cross-References and the Closing Summary](#17-the-glossary-the-cross-references-and-the-closing-summary)

---

## 1. The Overview, the Decoder, the Boundary and the Thesis

### 1.1 The Short Answer, the Thesis in One Line

Asked what IT governance is, most institutions answer with the things they own: the framework licence, the committee, the charter, the quarterly pack. All four are artefacts *about* governance. None of them is governance.

> **Thesis in one line: most institutions that believe they have IT governance have a committee calendar, a framework licence and a charter — three artefacts, none of which is a decision right.**

IT governance is the recorded answer to four questions, and only four: **who may decide this; who must be told before it is decided; who may refuse it; and who is answerable when it goes wrong.** A fifth question is the audit test of the first four: **where is that written down, in words a stranger could read and act on?**

That formulation is a compression of the canonical definition — Weill and Ross's "decision rights and accountability framework to encourage desirable behaviour in the use of IT" (2004), quoted in [it_strategy_guide.md](it_strategy_guide.md) §4.1 — but it is deliberately harder to satisfy, because it requires a *document* and it requires a *refusal*. Every governance estate in the world can produce the first three answers. Very few can produce the third and the fifth, which is why this guide spends a whole section on the refusal (§12) and a whole section on the recording (§8).

The distinction that makes the whole subject tractable is old and almost never stated in the practitioner literature: a board does not *manage* decisions, it *controls* them. Fama and Jensen's 1983 decomposition (⚠, widely documented and not primary-read this pass) splits the decision process into four rights — **initiation** and **implementation** (together: *decision management*), and **ratification** and **monitoring** (together: *decision control*). Management holds decision management. The board holds decision control. A governance body that has drifted into decision management is doing the executives' job badly and its own job not at all; a governance body that has drifted out of decision control is a rubber stamp. Almost every pathology in §10 is one of those two drifts.

### 1.2 The Decoder — Eleven Terms This Guide Will Not Use Loosely

The vocabulary is where the subject is lost. Nine of the eleven rows below are conflated with a neighbour in ordinary corporate usage.

| Term as used here | What it denotes | What to watch for |
| --- | --- | --- |
| **Decision right** | A recorded authority to take a named class of decision, or to refuse it | Not a job description and not an accountability statement; it must name the *class* of decision, not the department |
| **Decision management** | Initiation plus implementation of a decision | The executive's half. A board doing this has crossed the line (§3.1) |
| **Decision control** | Ratification plus monitoring of a decision | The board's half. A board that ratifies without a monitoring mechanism has not ratified |
| **Reservation** | A matter reserved to the board or a committee, and therefore *not* delegated | Reservations are the short list that makes the long delegation schedule safe; most institutions write the long list and never the short one |
| **Delegation of authority (DoA)** | The schedule stating who may commit money, sign contracts, accept risk and to what limit | The actual governance document. The charter describes it; the DoA *is* it (§8.1) |
| **Acceptance** | A decision to live with a known deviation, by a named person, within a limit, with an expiry | Not the same as an exception being *granted to a standard*; an acceptance is a risk decision and carries a risk owner |
| **Exception** | A time-bounded permission to depart from a standard, with conditions | If it has no expiry it is a policy amendment wearing a disguise |
| **Governance body** | A board, a committee of the board, or a formally constituted sub-committee with delegated authority | A "forum", "council" or "working group" with no delegation is not a governance body, whatever the charter says |
| **Framework** | A published reference structure (COBIT, ITIL, TOGAF, ISO/IEC 38500) that describes *what good looks like* | It cannot decide. A framework has no decision rights and cannot refuse anything (§4.6) |
| **Gap / drift** | The distance between the written decision right and the decision actually taken | The only governance metric that matters; everything in §9 is a proxy for it |
| **Governance theatre** | Governance activity whose function is to produce a record of oversight rather than oversight | Diagnosed by the question "what would have changed if this body had said no?" (§10.1) |

### 1.3 The Boundary Against the Neighbouring Guides

This guide consumes the neighbouring estate and does not re-derive it. Stated once, here, and honoured throughout.

| Guide | Owns | This guide's relation to it |
| --- | --- | --- |
| [it_strategy_guide.md](it_strategy_guide.md) §4 | The Weill–Ross definition; COBIT 2019 (40 objectives, EDM/APO/BAI/DSS/MEA); ITIL 4 (2019, 34 practices); TOGAF 10 (2022); the **five decisions**; the **six archetypes**; the three implementation mechanisms | Cited as prior work. **None of it is repeated here.** This guide starts where §4 stops: what the matrix does not settle, and what has changed since |
| [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) | Three lines as a working relationship (§2), the compliance function (§3), control design (§5), RCSA and the assurance map (§6), the third line (§7), issue and remediation management (§8), the KRI framework (§9), the GRC platform (§10), board and committee reporting mechanics (§11), individual accountability (§13) | Cross-referenced by section. This guide does not re-teach the pack, the KRI framework or the three lines |
| [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) | Security framework estate and the crosswalk (§2, §3), cyber risk appetite (§5), who signs a cyber risk acceptance (§6), what a board can govern over the framework estate and its four questions (§7), control libraries and evidence (§8) | Cross-referenced. §7.4 there asks four questions of the *framework estate*; §3.4 here asks four different questions of the *decision record* |
| [architecture/enterprise_architecture_guide.md](architecture/enterprise_architecture_guide.md) · [architecture/togaf_guide.md](architecture/togaf_guide.md) · [architecture/why_tech_bypasses_togaf_guide.md](architecture/why_tech_bypasses_togaf_guide.md) | The architecture discipline, the ADM, and the bypass problem | TOGAF is referenced, not re-explained; the bypass guide owns the failure mode where architecture governance is ignored |
| [ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md) · [ai_llm/ai_adoption_strategies_guide.md](ai_llm/ai_adoption_strategies_guide.md) | AI governance frameworks and AI adoption models | Cross-referenced where COBIT 7's new AI content and DORA-style oversight touch AI; the AI discipline is theirs |
| [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) | Service management and the operational support discipline | Referenced for where ITIL lives |
| [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) · [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md) · [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) | Resilience, ERM and the Singapore instrument map | Cross-referenced for the regulatory anchors used in §6 |
| [data/data_governance_framework.md](data/data_governance_framework.md) · [api_governance_guide.md](api_governance_guide.md) · [audit_as_code_guide.md](audit_as_code_guide.md) · [finops_guide.md](finops_guide.md) | Data governance, API governance, evidence automation, cloud unit economics | Referenced where a decision right attaches to data, interfaces, evidence or spend |

### 1.4 The Measured Gap, and What Changed While the Sibling Stood Still

**The governance section of the sibling is 67 lines in a 712-line guide** (measured this pass: [it_strategy_guide.md](it_strategy_guide.md) lines 216–282). That is not a criticism — 67 lines is a reasonable allocation in a guide about strategy — but it fixes the size of the gap this guide exists to fill, and it is worth stating numerically because the reader deserves to know how much of the subject the estate has already covered. The answer is: the definitions, the archetypes and the mechanisms. Not the board, not the delegation, not the regulators, not the refusals.

The more uncomfortable measurement is currency. Three of the four reference frameworks that a board-level IT-governance paper cites **were superseded after the sibling was written, and one of them was superseded nearly three years ago**:

| Framework | What the sibling records | What this pass found | Verdict |
| --- | --- | --- | --- |
| **COBIT** | "current: COBIT 2019", 40 objectives, five domains | **COBIT 7** launched by ISACA on **19 November 2026**; still **five domains and forty objectives**; now a five-section digital platform with three assessment tiers ✅ | Superseded 5 weeks before this pass |
| **ITIL** | "ITIL 4 (2019), 34 practices" | **ITIL (Version 5)**, in phased release through 2026, AI-native by design, ITIL 4 still available ✅ | Superseded; the successor's practice count could not be verified ⚠ |
| **TOGAF** | TOGAF 10 (2022) | No change found; TOGAF 10 still the current version ✅ (not re-verified at opengroup.org this pass) | Current |
| **ISO/IEC 38500** | **0 mentions** | **ISO/IEC 38500:2024**, Edition 3, published 23 February 2024, in force since; 2015 edition withdrawn ✅ | Absent from the estate |

Three of those four rows deserve a sentence each, because the last one is the most important.

**COBIT 7 exists, and the sibling's framework table is now wrong by one major version.** The cybersecurity sibling caught the product page on 29 November 2026 — ten days after the launch — and recorded, correctly, that the page showed COBIT 7 with five domains and forty objectives but carried **no publication date**. That open question is now closed: ISACA's press release is dated **19 November 2026** ✅ (§4.1, §16).

**ITIL has moved to "Version 5", and the naming moved with it.** The itil.com announcement page uses "ITIL (Version 5)" in training and certification contexts, explains that the odd phrasing is deliberate signalling of evolution rather than reset, describes a *phased* release with ITIL 4 remaining available, and confirms four headline shifts: AI-native by design, an end-to-end lifecycle for **digital products and services** (not just services), digital experience as a core focus, and a simpler qualification scheme ✅. The page states no single release date ⚠.

**ISO/IEC 38500 is the standard written for governing bodies, and it is cited zero times across four guides that govern IT.** Measured this pass: `ISO/IEC 38500` returns **0** hits in [it_strategy_guide.md](it_strategy_guide.md), [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md), [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) and [architecture/togaf_guide.md](architecture/togaf_guide.md). Every other framework in this subject is addressed to practitioners — to the CIO, the architect, the auditor. 38500 is addressed to **members of governing bodies**, and its 2024 revision changed the principle count from six to eleven and added "engage stakeholders" to the governance model (§5). A governance guide that never mentions it is a guide about IT management with a governance title.

### 1.5 Reading Paths

- **Board members and company secretaries** — §1, §3, §5, §6.7, §7.5, §12, §14.7.
- **CIOs, CTOs and heads of technology risk** — §2, §4, §7.2, §8, §9, §11.4.
- **Internal audit and assurance** — §2.4, §8.4, §11, §15.
- **Regulatory change and compliance** — §6, §7.2, §8.1, §16.
- **General readers** — §1, §3.1, §10, §12, §17.3.

---
## 2. The Decision Rights: What the Matrix Fixes and What It Does Not

### 2.1 What the Matrix Fixes

The decision-rights school is the most usable thing in this discipline, and [it_strategy_guide.md](it_strategy_guide.md) §4.4 has already set out its furniture: five decisions, six archetypes, three implementation mechanisms. There is no value in repeating any of it. What is worth stating is what the matrix *fixes* and what it leaves broken, because the second list is longer and is the reason governance programmes stall in year two.

The matrix fixes three things, and they are real:

1. **It converts an argument about competence into a question about allocation.** "The CIO should own this" is a status claim that cannot be settled. "This decision class is a business monarchy with IT consulted" is a proposition that can be written, minuted and tested.
2. **It makes variance legitimate.** One enterprise does not need one archetype, and pretending otherwise is how central functions become bottlenecks. Allocating different archetypes to different decision classes is the design, not a compromise.
3. **It forces the operating-model conversation before the architecture conversation.** Architecture rights are downstream of standardisation and integration ambition, which is why the matrix and the operating model are usually drawn on the same page.

### 2.2 What the Matrix Does Not Fix

| What the matrix leaves open | Why it bites | What this guide does about it |
| --- | --- | --- |
| **Archetypes are not people** | "IT monarchy" names a *category* of holder. If no role is named, the right belongs to whoever is in the room | §2.4 adds an owner column that must contain a role, not a body |
| **Archetypes are not decision classes** | "IT investment" is not a class. A $40k licence renewal and a $40m core replacement are the same archetype and should not be | §2.4 and §14.3 force the row to be a decision *class* with a threshold |
| **The rights within a decision are not allocated** | Allocation says *who* decides; it does not say who initiates, who ratifies, who monitors — so a body can hold the archetype and none of the control | §2.3 |
| **There is no record** | A matrix with no minute, no owner and no date is a poster. The sibling's own third test makes this point in one line | §8.1, §9.2 |
| **There is no refusal** | The matrix describes who may say yes. It is silent on who may say no, and on what happens to a decision taken outside the matrix | §12 |
| **There is no expiry** | Rights are reviewed annually at best; the matrix is usually written once, at a design workshop, and ages in place | §8.1 (review clause in the DoA) |
| **It assumes one enterprise with one matrix** | Subsidiaries, branches, joint ventures, outsourced functions and third-party providers each bring their own decision rights — and the regulator's, when a provider is critical | §8.2, §8.5 |

The last row is the one that breaks large banks. A group matrix written for the holding company encounters a subsidiary with its own board, its own local regulator and its own delegation schedule, and a service provider whose contract grants *them* the right to decide whether a change window is accepted. Three matrices, one decision.

### 2.3 The Four Rights Underneath a Decision

Fama and Jensen's decomposition (⚠, standard in the corporate-governance literature; the 1983 *Journal of Law and Economics* article was not read this pass) is the tool the practitioner literature routinely omits, and it explains most governance pathology in one table.

| Right | What it is | In an IT decision | The pathology when it is held by the wrong body |
| --- | --- | --- | --- |
| **Initiation** | Generating the proposal and the resource request | The business case, the architecture position, the risk assessment | A board that initiates becomes the sponsor; it can no longer ratify its own work |
| **Implementation** | Executing the authorised decision | Delivery, configuration, change | A board that implements is a project committee — governance has left the room |
| **Ratification** | Approving, refusing, or amending before execution | The reserved decision | A board that cannot refuse is not ratifying; it is witnessing |
| **Monitoring** | Measuring execution and reporting on it | Assurance, KRI, benefits tracking, audit | A body that monitors its own implementation is marking its own homework |

Three consequences follow, and they are worth saying plainly because they invert the usual complaint about boards:

- **Shadow IT is not a control failure; it is a ratification failure.** A business unit that specifies, buys, builds and runs a system has exercised initiation and implementation with no ratification and no monitoring. The decision was *managed* very well and never *controlled* — which is precisely what the four-rights split predicts, and why buying more control detection does not stop it. The governance fix is a decision class with a named right, not a scanner ([architecture/why_tech_bypasses_togaf_guide.md](architecture/why_tech_bypasses_togaf_guide.md) owns the architecture-side account of the same phenomenon).
- **Delivery reporting commonly conflates implementation and monitoring.** The team that builds the platform reports the platform's health, often to a body that has no other source. This is not corruption; it is a design gap. The remedy is that the monitoring right over a programme sits with a party who did not implement it (§11.1), or with a metric definition frozen before delivery started (§9.1).
- **The chair's dual-hat problem.** Where the same individual chairs the board and is also the executive sponsor of the programme under ratification, initiation and ratification sit in one chair. The rule is not "never" — in small institutions this is sometimes unavoidable — but it must be *recorded*: the reservation is ratified with the chair recused, or the body puts the conflict in the minute. Silence is the failure, not the arrangement.

### 2.4 Where the Knowledge Is: The Cost Argument Nobody Makes

Jensen and Meckling's argument of 1992 (verified as a citation: *Specific and General Knowledge, and Organizational Structure*, in Werin and Wijkander (eds.), *Contract Economics*; reprinted in the *Journal of Applied Corporate Finance*, 1995) is that decision rights should sit where the **specific** knowledge needed to exercise them sits — and that the cost of *moving the knowledge* is the thing organisations constantly forget. There are only two ways to make a decision well: bring the knowledge to the right, or bring the right to the knowledge.

Both are expensive, and they are expensive in different currencies. Bringing knowledge to the right costs latency, distortion and agenda time; bringing the right to the knowledge costs control and consistency. Every IT governance design is a bid in that auction, and the two failure modes are the two bids going the wrong way:

- **Centralise the decision, pay in latency.** A board that reserves every cloud workload decision gets a decision made with knowledge that is three weeks stale by the time it arrives, described by somebody who has already made the real decision in the paper's preparation. That is governance as *ratification of fait accompli* — the most common theatre in the whole subject.
- **Delegating the decision, pay in drift.** A body that grants product teams "autonomy over architecture" gets speed and an estate nobody chose. The sibling's operating-model argument (§3 there) is the *what*; this is the *why it costs*.

The resolution is not a compromise between the two prices. It is a **split of the object**: the specific knowledge required to choose *what to do* about a technical risk lives with the engineers who run the system; the specific knowledge required to judge *whether the residual is acceptable* lives with the business owner and, above that, the board's appetite. Those are different knowledges and therefore different rights. The design rule that follows is the most useful single line in this guide:

> **Delegate the choice. Reserve the acceptance.**

Say it in a delegation schedule and it reads as one clause: *the technology function may decide the treatment; the authority to accept the residual risk at a stated tolerance rests with the accountable executive, and above that threshold with the board.* Everything in §8 is machinery for making that clause work.

### 2.5 The Matrix as an Artefact — and the Four Tests It Must Pass

A matrix that a committee can approve in one sitting will be wrong in six months. The artefact below is deliberately narrow: nine columns, of which **three are the ones institutions omit**.

| Decision class | Initiator | Ratifier | Consulted | Monitor | Owner (role) | Threshold / limit | Review | Record |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| New third-party service in a regulated data class | Business sponsor | Technology risk committee | Risk, compliance, security | Internal audit (third line) | Head of Third-Party Risk | > $250k p.a. or any critical function | Annual | Register entry |
| Architecture exception (deviation from a standard) | Chief architect's delegate | Architecture review board | Domain architect, platform owner | EA function | Head of Enterprise Architecture | Any; > 90 days reviewed by committee | 90 days | Exception register |
| Production change, standard class | Delivery team | Change authority | Service owner | SRE / ops | Service owner | None — fully delegated | Continuous | Change record |
| AI model deployment to a customer surface | Product owner | AI review board + Risk | DPO, model risk, security | Model risk management | Chief Data Officer | All customer-facing | Annual | Inventory entry |
| Risk acceptance above appetite tolerance | Risk owner | Board risk committee | CRO, CIO | Internal audit | Accountable executive | Board-reserved, no delegation | Expiry date set | Risk register |
| Core platform roadmap change | CTO | Board (reserved) | CIO, business lines, Finance | Portfolio office | CTO | Reserved, any | Annual | Board minute |

**Four tests**, chosen because the sibling's three practical tests (§4.6 there — can any executive answer who decides, does cadence match strategy, are decisions recorded with owners and dates) do not reach them, and all four are the ones that fail first in practice:

1. **Granularity.** Does every row name a *decision class*, not a noun? "IT security" is a noun and has no answer; "acceptance of a critical-vulnerability exception past the remediation SLA" is a class and has exactly one.
2. **Separation.** Is the ratifier institutionally distinct from the initiator, in at least the reserved rows? Where the answer is no, the row must carry a recusal or a dual signature.
3. **Expiry.** Does every delegated right carry a review date? A right granted in 2019 with no review is not a decision right; it is a precedent.
4. **Enforcement.** What happens when a decision is taken outside the matrix? If the only consequence is the absence of a minute, the matrix is advisory. Some consequence must exist and be capable of being recorded — an exception raised at the next meeting, a finding, a required reversal, or a named escalation (§8.5).

---

## 3. The Board: What It Can Actually Govern, and What It Is Made to Sign

### 3.1 The Jurisdiction: Decision Control, Not Decision Management

A board governs by deciding, and it can only decide what is within its reach. Applied to IT, the reachable list is short and the unreachable list is long, and conflating them is the origin of the two worst board patterns: a board that tries to govern a firewall rule, and a board that governs nothing and calls it delegation.

**Within reach.** The appetite (how much residual risk the institution will carry); the *reservation list* and its annual review; the ratification of what is reserved; the adequacy of the function that reports to it (budget, headcount, reporting line, independence); the appointment, objectives and removal of the CIO and CISO; the escalation from any committee; and, where local law or code requires it, a forward-looking declaration on the effectiveness of internal control (§3.4).

**Outside reach, and outside competence.** Control design; a configuration; a technique; the acceptance of an individual vendor; a project schedule; the correctness of a test plan; and the technical merit of an architecture choice. The cyber sibling makes the same argument about a control environment ([cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §7.1) and it holds identically for IT.

There is a third category that neither list captures, and it is where most board frustration comes from: things the board *can* do but *should only do once*. Amending the delegation schedule to create a bespoke approval path after an incident is within reach; doing it quarterly produces a schedule nobody can memorise, which is the same as no schedule. The board's power is scarce and its use is governed by the same argument as the decision rights themselves: **the fewer the reservations, the more the reservations mean.**

### 3.2 The Committee Architecture, and What the 2026 Survey Shows

The mid-2020s structure is no longer the audit committee with technology bolted into its agenda. The Bank Policy Institute's BITS survey of board-level technology committees — published **2 February 2026**, **n=25** member institutions, a cohort of G-SIBs, super-regional US banks, trust and asset-servicing firms and insurers ✅ — is the most concrete evidence of the shift this pass found.

| Finding | Figure (n=25) |
| --- | --- |
| Have formed, or are considering forming, a technology committee | **64%** |
| Of those, are **standing** committees of the board (a change from prior surveys) | **94%** |
| Average committee size | **4–5 directors** |
| Committee meetings per year | **4 minimum for every respondent**; many 5–6; most with an additional annual meeting |
| Meeting length | **75–150 minutes** |
| Hold joint sessions with technology, risk and audit committees at least annually or as needed | **44%** |
| Provide regular updates or education on technology risk to the board, committee or not | **80%** |
| Reason: focused oversight of technology strategy, investments and major initiatives | **81%** |
| Reason: digital transformation, innovation and emerging technologies (incl. AI) | **56%** |
| Reason: cybersecurity, technology risk and operational resilience | **38%** |
| Reason: business–technology alignment and board-level engagement | **31%** |

Two details in that table matter more than the headline. **First, the 31% figure.** Business–technology alignment is now cited as a *reason to create a governance body* — which means the committee is being asked to do strategy alignment, a job the decision-rights literature would give to the operating model and the portfolio cycle. It is a warning: a technology committee without a decision class of its own will gravitate to the two things it can always be shown, budgets and dashboards.

**Second, the structure of the exceptions.** Of the firms without a direct board committee, one runs a **sub-committee of the risk committee** and one runs a **technology advisory group** of two directors with technology expertise that meets quarterly with management and reports to the full board ✅. The advisory group is a governance body with no decision rights at all. It is honest about that, and the question it raises is whether the institution also has somewhere for the decisions to happen — or whether the advisory group is the only place technology is discussed, which would be §10's failure mode in its most modern dress.

### 3.3 The Lineage: Comply or Explain, and Provision 29 From 1 January 2026

The Anglo-American governance architecture that a board-level IT system sits inside is not designed from first principles; it grew out of a reporting failure. The Cadbury Committee's report into the financial aspects of corporate governance (⚠: December 1992; widely documented, not re-read this pass) established the "comply or explain" tradition — a code of principles with disclosure of departures rather than statutory prescription. Two structural features follow and are load-bearing for IT:

- **Principles, not rules.** The code tells the board what it must be satisfied *about*, leaving the board to decide the evidence. This is why the shape of the pack (its mechanics are owned by [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §11) is a governance choice and not a compliance form.
- **Explanation is the sanction.** A departure with a reasoned explanation is compliant. This puts a premium on the quality of the explanation — and produces the specific pathology of a well-explained absence of oversight, which the FRC addressed again in guidance on the quality of "comply or explain" reporting (published 16 March 2026 ✅).

The current UK Code is the **2024** edition, published **22 January 2024** and applying to financial years beginning on or after **1 January 2025**; **Provision 29** applies to financial years beginning on or after **1 January 2026** ✅ — which means it is live for financial years beginning now. Provision 29 asks boards to **make a declaration in relation to the effectiveness of their material internal controls** ✅. The FRC has issued three provision-29 "mythbuster" documents in 2026, on preparation (29 January), on the auditor's responsibilities (24 June) and — the one an IT governance reader should read — **"Focus on Cyber"** (23 September 2026) ✅.

Provision 29 matters for this guide's argument for a reason that has nothing to do with the UK. It moves the board's IT-facing obligation from *process* ("we have a committee and it met") to *outcome* ("we declare the controls effective"). A declaration is a decision control in Fama–Jensen's sense; and a board that can only receive reports, never declare, has no way to make one.

### 3.4 The Four Questions a Board Can Ask of Its Decision Record

The cyber sibling supplies four questions for the *framework estate* ([cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §7.4) and they are the right questions for that subject. These four are different, because they test the *decision record* rather than the frameworks, and none of them can be answered with an adjective.

1. **Which decisions this year were reserved to us, and which of them did we actually refuse?** A body that has refused nothing in three years is either extraordinarily well managed or not deciding. The second is more common, and the question is designed to let a board discover which.
2. **Name the last decision we ratified that had no named owner on the paper.** If the answer is "none", the board can stop reading the ownership column; if the answer is one, the follow-up is who fixed it and when — and the board has just converted a rubber stamp into a monitoring right.
3. **Which of our committees can say no without coming to us, and up to what limit?** Most boards cannot answer this and then discover that the answer is "all of them, up to anything" or "none of them, which is why we have 40 papers a quarter".
4. **What is the one thing we were told was managed within appetite this year that we do not believe?** This is the question that requires a board member to hold a view, and it is the only one on the list that a management team cannot prepare an answer for in advance.

The four are cheap to ask and expensive to answer. That asymmetry is the point: a board that asks them annually is exercising more governance over IT than a board that receives a forty-slide pack, and the reason is structural rather than moral — the questions require the institution to have written its decision rights down.

### 3.5 What the Board Is Made to Sign, and the Disclosure That Was Refused

Two regulators, in the same period, took opposite approaches to the same problem — that boards were being asked to oversee technology they did not understand.

**Europe legislated the competence.** DORA Article 5(4) requires that "members of the management body … **actively keep up to date with sufficient knowledge and skills** to understand and assess ICT risk and its impact on the operations of the financial entity, **including by following specific training on a regular basis**, commensurate to the ICT risk being managed" ✅ (EUR-Lex text, read this pass). That is not a disclosure regime. It is a duty of continuing competence, on the individual member, with the word *actively* in it.

**The United States proposed the disclosure and then declined it.** The SEC's 2023 rule proposed a new Regulation S-K Item 407(j) to require disclosure about the cybersecurity expertise, if any, of a registrant's board members. It was not adopted. The adopting release states plainly: "we are **not adopting** the proposed requirement to disclose board cybersecurity expertise" ✅ (88 FR 51896, read this pass). What survived is **Item 106(c) — Governance**, which requires the registrant to describe the board's oversight of risks from cybersecurity threats and management's role in assessing and managing them ✅. The Commission kept the description of *process* and dropped the disclosure of *expertise* — a refusal worth studying, since the comment record had largely supported it.

The two regimes leave a board in different places. A US issuer can comply with Item 106(c) by describing a process it already has. A European financial entity must demonstrate that each member's knowledge is being maintained, on a schedule. Neither regime makes a board competent. Only one of them creates an obligation to try, and a board that wants the audit evidence for §3.4 question 4 will find that the BPI finding — **80% of surveyed institutions run board-level technology education** ✅ — is cheaper than a finding.

### 3.6 Where the Board Sits in the Matrix

It is worth being explicit, because "the board governs IT" is the vaguest sentence in the discipline. In the terms of §2, the board of a bank typically holds:

- **Ratification** of the reserved list: appetite, the top tier of investment, any risk acceptance above tolerance, material outsourcing, and the framework documents the regulator expects to see approved.
- **Monitoring** of those reserved items and of the committee structure's operation — not of the estate.
- **Initiation** of almost nothing, and this is correct. A board that initiates IT decisions has become the sponsor and has lost the ability to refuse.
- **The appointment right** over the executives who hold the delegated rights, which is the only lever that works on items deliberately outside reach.

The most common misallocation is not a board that over-reaches. It is a board that holds ratification over a list it has never reviewed and monitoring over a metric set it did not choose — which are variants 4 and 8 of §10.2, and which no amount of committee structure repairs.

---
## 4. The Frameworks: What Changed While the Sibling Stood Still

### 4.1 COBIT 7 — Launched 19 November 2026

The sibling's framework table says "current: COBIT 2019". That is now wrong, and the correction is recent enough that most governance papers in circulation are still citing the previous edition.

**What is verified this pass.** ISACA launched **COBIT 7** on **19 November 2026** (press release dated 19 November 2026; product page live at isaca.org/resources/cobit) ✅. The framework retains **five domains and forty objectives** ✅, and is now delivered as a digital platform with **five sections** — Introduction and Methodology; Framework: Governance and Management Objectives; Design Guide; Implementation Guide; Governance Assessment and Performance Management Guide ✅ — with **three assessment tiers** named on the product page: **Board-Level, High-Level and Detailed** ✅.

The launch release adds the changes that matter to a reader of this guide ✅:

| Change | Detail | Governance relevance |
| --- | --- | --- |
| **Board-Level assessment tier** | One of three downloadable assessment levels | The first COBIT artefact addressed to a board's own question rather than an assessor's — see §11.3 |
| **Design guide simplified** | Design workflow cut **from four steps to three** | The "design factors" conversation is shorter; a governance function that had a 4-step template needs to rebuild it |
| **Two new design factors** | **Organizational Health Context**; **Information/Data Management Strategies** | The first is a governance-culture factor in the framework; the second pulls data strategy into the design of the governance system |
| **New AI risk scenarios** | Added to the **I&T Risk Profile** design factor | AI risk enters COBIT as a *design input*, not a separate framework — relevant to [ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md) |
| **Objectives refreshed** | Expanded process-component activities; organisational structures presented **by role rather than task** | Roles are what a decision-rights matrix needs; tasks are what a procedure manual needs |
| **Scoring revised** | Indicates whether a design factor is forward-looking or reflects current state | A board-level maturity number can now be labelled as ambition or as fact — a distinction most packs blur (§9.4) |
| **Implementation methods** | Now consider AI and cloud | Implementation guidance no longer assumes a data-centre project |
| **Refreshed issue examples** | Covering AI, cybersecurity and other modern areas | The failure catalogue is no longer 2018's |

**What the press release does not say, and what I could not verify.** Whether COBIT 7 retains the **EDM / APO / BAI / DSS / MEA** domain *codes* ⚠: the product page confirms five domains and forty objectives, but the codes are not enumerated on the page read, and the sibling's COBIT 2019 claim is the only source in the estate for them. The total number of design factors after the two additions was not stated. Whether the forty objectives are the same forty, or refreshed in number but not in identity, was not stated. Each is flagged in §16 rather than guessed.

**The sibling's open question, closed.** The cybersecurity sibling read the same product page on 29 November 2026 and recorded, correctly, that it carried no publication date. The ISACA newsroom press release supplies it: **19 November 2026** ✅. This is the ordinary life-cycle of a claim in a governance guide — ten days before the sibling's pass, the artefact had no date on it; ten days after, the newsroom did.

**What the platform move costs, in money.** COBIT 7's access structure is published ✅: **Basic Access is complimentary for members and non-members** and includes the Introduction and Methodology, the Framework: Governance and Management Objectives, and the Implementation Guide; **Premium Access is US$300 for members / US$550 for non-members** and adds the three assessments and the design tool; the objectives workbook is US$75 / US$200; and a refreshed **COBIT 7 Foundation Certificate** accompanies the launch, with a **Design and Implementation Certificate "to come in 2027"** ✅.

That is a governance fact, not a commercial aside, and §4.6 argues why.

### 4.2 ITIL (Version 5) — Phased Through 2026

ITIL has moved, and the naming convention moved with it. itil.com's announcement page (read this pass) uses **"ITIL (Version 5)"** and gives the reason explicitly in its FAQ: the form is used "in training and certification contexts to clearly signal the evolution of the ITIL framework", because "each new version represents a meaningful step forward … rather than being replaced or reset" ✅.

| Verified ✅ | What it says |
| --- | --- |
| Release model | Introduced through a **gradual, phased release**, with new modules over time; **ITIL 4 remains available** for those continuing that journey |
| Positioning | "AI-native by design"; "AI-native means the framework is designed with AI in mind from the outset … practices, value streams, roles and ways of working are structured so AI can be integrated naturally" |
| Scope shift | An **end-to-end lifecycle for digital products and services** — previously the framework addressed services; it now addresses integrated products and services |
| New emphasis | **Digital experience** as a core focus; a simpler, more streamlined qualification scheme; continuity with ITIL 4's value system and guiding principles |
| On AI governance | States that it "provides guidance to help organizations govern AI responsibly by applying oversight, accountability, risk management, and trust across AI-enabled products, services, operations and organizational workflows" |
| Adjacency | Names PRINCE2, DevOps Institute and "other governance, project management and delivery frameworks" as complements |

**What could not be verified.** No single release date appears on the page ⚠ (a vendor community post says January 2026 and a training provider lists transition dates in April and May 2026 — both ⚠). **The practice count is not verified** and the sibling's "34 practices" is an ITIL 4 property which this pass could not confirm survives into Version 5 ⚠. This matters more than it sounds: if an institution's change authority, incident authority and problem-management definitions are written in ITIL 4 vocabulary, the vocabulary may now be a version behind.

**The governance consequence worth naming.** ITIL (Version 5) claims a slice of AI governance — "oversight, accountability, risk management, and trust" across AI-enabled operations ✅. So does COBIT 7, via the I&T Risk Profile design factor ✅. So does the AI-governance framework family ([ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md)). **Three reference frameworks now claim the same unowned territory.** That is not a reason to pick one; it is a reason for the governance function to own the *decision right* over which framework is authoritative for AI operations, because the frameworks will not settle it between themselves (§4.5).

### 4.3 TOGAF — No Change Found

TOGAF 10 (2022) is the version the sibling records and no successor was found in this pass; it was **not** re-verified at opengroup.org this pass, so treat the "current" as the sibling's claim rather than this guide's ⚠. One hand-off is worth naming because both guides border it: the ADM's **Phase G (implementation governance)** is where architecture compliance meets the decision rights of §2 — the phase that produces the architecture contract and the compliance review is a governance mechanism, and its absence from an institution's decision-rights matrix is the single most common cause of architecture governance being bypassed ([architecture/togaf_guide.md](architecture/togaf_guide.md), [architecture/why_tech_bypasses_togaf_guide.md](architecture/why_tech_bypasses_togaf_guide.md)).

### 4.4 The Framework-Currency Ledger

A governance function that does not check its own reference frameworks annually is asserting currency it does not have. This is the check-list, and the honest note that it is a check-list of *issuer pages*, not of consulting summaries.

| Reference | What the estate records | Version live at 27 December 2026 | Where to check (issuer only) |
| --- | --- | --- | --- |
| **COBIT** | COBIT 2019 | **COBIT 7**, 19 Nov 2026 ✅ | isaca.org/resources/cobit + newsroom |
| **ITIL** | ITIL 4, 2019 | **ITIL (Version 5)**, phased through 2026 ✅ | itil.com announcements; PeopleCert for certification |
| **TOGAF** | TOGAF 10, 2022 | TOGAF 10 (not re-verified) ⚠ | opengroup.org |
| **ISO/IEC 38500** | not recorded anywhere | **2024, Edition 3**, 23 Feb 2024 ✅ | iso.org/standard/81684 |
| **ISO/IEC TR 38502** | not recorded anywhere | 2017 (framework and model) ✅ | iso.org/standard/74358 |
| **BCBS 239** | not recorded in the IT estate | January 2013, current ✅ | bis.org (publications index) |
| **NIST CSF / 800-53 / MITRE ATT&CK** | owned by the cyber sibling | see [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §2 | nist.gov, csrc.nist.gov, attack.mitre.org |
| **ISO/IEC 27001 / 42001 / NIST AI RMF** | owned by the security and AI siblings | see [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §2.2, [ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md) | iso.org, nist.gov |

### 4.5 Framework Is Not Governance — Three Claims That Follow From the Version Table

The version churn above is not a reason to change frameworks. It is the clearest possible demonstration of three claims this guide relies on.

**1. A framework cannot hold a decision right.** COBIT 7 has no authority to decide anything in Cymbal Bank. It has authority to *describe* what a decision process looks like, and its assessment tiers can score a governance system. A board that adopts COBIT 7 has not delegated anything to it, and a board that says "we are COBIT-aligned" has made a claim about the estate, not about a decision.

**2. A framework cannot refuse.** No framework has ever declined an architecture exception, an exception past expiry, or a risk acceptance above tolerance. The body that decides does that (§12). This is why the frameworks keep being blamed for governance failures: they are blamed for not doing the one thing they are structurally incapable of.

**3. Version currency is the issuer's cycle, not the institution's decision.** ISACA releasing COBIT 7 does not expire an institution's COBIT 2019 governance system, and — as ISACA's own materials frame it — the release is a launch of a framework available on a platform, with no statement found in this pass of a mandatory migration ✅. The institution's decision, and the one its board should be asked to record, is *which* framework version its charter and its assessment programme cite, and when that citation will be reviewed. That is a one-line item in the governance calendar; almost nobody has the line.

### 4.6 The Product Question: a Framework Is Now a Third-Party Dependency

The pricing structure in §4.1 is worth its own short subsection because it changes the governance argument in a way that is not yet widely noticed.

COBIT 7's core *objectives* content and its Implementation Guide are complimentary ✅. Its *assessments* and its *design tool* are not: US$300/US$550 for Premium Access, plus US$75/US$200 for the workbook ✅. The framework has become a platform with a free tier and a paid tier, and the paid tier holds the parts a governance function would use to run its annual cycle.

Three consequences, stated as this guide's inference rather than as a finding:

- **The framework is a vendor relationship.** An institution that runs COBIT-assessed governance now has a supplier with a licence, a renewal cycle, a price and an access tier. That belongs in the third-party register and in the procurement authority of §8.1 — and it almost never is, because it arrives as a framework "adoption" rather than a purchase.
- **The licence question is now a decision-rights question.** Who may commit the institution to a governance framework version, and who pays for the tier that makes the assessment usable? By default this is delegated to whoever has a professional-certification budget. It should be a reserved item, or at least a named right, because the choice determines what the board is shown in §9.
- **Free access preserves the argument, not the machinery.** A governance function that will not buy Premium Access can still read the objectives and quote the framework. That is enough for the framework to be *cited* and not enough for it to be *operated* — which is the exact condition under which frameworks become decoration while still consuming the credibility of an institution that says it follows one.

### 4.7 IT4IT — the Framework Question Nobody Asks, and the Answer It Gives

`IT4IT` appears **0** times in this repository outside this guide, measured this pass over the 727 files of the estate before this guide was added (case-insensitive). It is The Open Group's reference architecture for IT: on the Group's own page "a standard of The Open Group", described as "an umbrella framework" and as "a flexible, value stream-based approach" for a digital enterprise, aimed at "aligning the strategy and digital product delivery" ✅ (opengroup.org/it4it, read 2026-12-27). Its version number, publication date and structure were not re-verified this pass ⚠.

Why does a governance guide mention it? Because it is the standard most often proposed as the *connector* between strategy and delivery — and the honest answer is that it connects **value streams**, not **decision rights**. IT4IT describes the functional components that must exist for a product to move from requirement to retirement; it names no one who may refuse funding, refuse an architecture, or accept a residual. Adopt it and the estate gains a map of its own plumbing; adopt it and nothing in §2, §8 or §12 is answered. That is the test for any framework offered as a governance answer: **which decision right does this name, and which refusal does it make possible?** If the answer is none, it is a management instrument and belongs in the architecture sibling, not in the charter.

---

## 5. ISO/IEC 38500: The Standard Written for the Board

### 5.1 What It Is, and Why Its Absence From the Estate Is Measured

**ISO/IEC 38500:2024**, *Information technology — Governance of IT for the organization* ✅ — Edition 3, published **2024-02-23**, 21 pages, CHF 155, committee ISO/IEC JTC 1/SC 40 ✅. Its abstract states that it "provides guiding principles for members of governing bodies of organizations and those that support them on the effective, efficient and acceptable use of information technology (IT) within their organizations", and that it applies to the governance of the organisation's current and future use of IT and to IT as a domain of the governance of organisations ✅. The 2015 edition is recorded as **withdrawn** on the same page ✅.

The measured absence from the estate, stated because it is a fact about the repository rather than an opinion about the standard: `ISO/IEC 38500` returns **0 hits** in [it_strategy_guide.md](it_strategy_guide.md), [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md), [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) and [architecture/togaf_guide.md](architecture/togaf_guide.md) — measured this pass. Every other framework in the estate is addressed to practitioners. This one is addressed to the readers of this guide.

### 5.2 The 2015 Six Principles, Which Is What Most Board Papers Still Cite

The 2015 edition's six principles remain the version that appears in the overwhelming majority of institution documents, so it is worth stating them precisely — together with the question each puts to a board.

| Principle (2015) | The question it puts to a governing body |
| --- | --- |
| **Responsibility** | Who is accountable for this use of IT, individually, and have they been told? |
| **Strategy** | Does the organisation's use of IT demonstrably serve the organisation's purpose and its strategy? |
| **Acquisition** | Is this acquisition the right choice, made for a sound reason, at a defensible price, compared against alternatives? |
| **Performance** | Is IT performing where the organisation needs it to, and is the measurement independent of the deliverer? |
| **Conformance** | Does the use of IT conform to obligations, policies and internal commitments — and is nonconformance visible? |
| **Human behaviour** | Does the design of the governance account for the behaviour of the people using and running IT, including their incentives? |

The last principle is the one that dates the standard as pre-2024 and the one that most repays attention. "Human behaviour" is not a soft addendum: it is the acknowledgement that a control design which assumes humans behave like control descriptions will fail, which is the same argument the cyber sibling makes about evidence and the same argument the sibling makes about governance mechanisms only working when communicated.

### 5.3 The 2024 Revision: Six Principles Become Eleven

The 2024 revision is where the standard stops treating IT governance as a specialty and treats it as part of organisational governance. The change is documented by the standard's own committee. The ISO/IEC JTC 1/SC 40 **white paper on the differences between ISO/IEC 38500:2015 and ISO/IEC 38500:2024** states ✅:

- The revision was initiated because, since the initial publication, "there have been significant changes in information technology, which have affected not only information and technology but also the pace and scope of organizational change", impacting "the structure and operations of organizations, stakeholder expectations and therefore the governance requirements".
- 38500:2024 "is now **aligned with ISO 37000 Organizational governance**", and explains the implications for the governance of IT of **ISO 37000's three outcomes**: **effective performance**, **responsible stewardship**, and **ethical behaviour** ✅.
- "38500:2024 has now adopted the principles within ISO 37000 with guidance on how they apply to the Governance of IT … **This change results in a move from six principles to eleven**" ✅.
- The governance **model** was updated, the "more noticeable change" being the **addition of "engage stakeholders"** as an element ✅.
- The **focus has shifted**: "Rather than primarily addressing the exercise of Governance by governing bodies, the new guidance stresses that **governance is exercised throughout the organization**, with management operating within the framework defined by the governing body" ✅.

**What this pass could not verify.** The **names of the eleven principles** are in an image on the white paper page and were not extracted ⚠; the eleven are the ISO 37000 principles, but this guide will not list them from inference. If you need the eleven, read ISO 37000 or the standard itself. Nor could this pass verify whether the 2024 edition retains an explicit "human behaviour" principle under another name ⚠. Both are in §16.

The shift matters for §2. The 2015 standard was written for a governing body that does governance *to* an organisation. The 2024 standard says governance is distributed, with management inside a framework the governing body defines. That is a direct statement of the delegation question — which is why the 2024 edition can name delegation as a framework element.

### 5.4 The Six Elements of a Governance Framework (2024) — and Delegation Is One of Them

The most operationally useful thing in the 2024 revision, and the only one in this guide that can be turned into a board paper this quarter, is the six-element framework. The white paper enumerates them ✅:

| Element | What the white paper says it is ✅ | The question it puts to a board |
| --- | --- | --- |
| **Direction** | "The direction for IT use is reviewed and aligned with organizational goals while considering emerging technologies and external stakeholder needs" | What did we direct this year, and against which goal? |
| **Capability** | "The digital capabilities essential for supporting organizational objectives are identified, orchestrated, and managed, ensuring alignment with overall capabilities" | Can the organisation actually do the thing it has directed? |
| **Policy** | "Governance policies are established to guide IT use, reflect strategic decisions, and provide parameters for effective management while allowing flexibility" | Which policies encode our decisions, and which encode somebody's preference? |
| **Delegation** | "Delegation of authority and responsibility for IT use is supported through governance practices, ensuring alignment with organizational requirements and careful oversight across the organization's ecosystem" | Who holds which right, up to what limit, and where is it written? |
| **Performance** | "Clear performance expectations are established, and proactive monitoring mechanisms are implemented to measure and improve IT performance" | Who measures, and do they deliver the thing measured? |
| **Accountability** | "Accountability and compliance with IT policies are demonstrated through effective mechanisms and considering factors like AI adaptation and automated assurance" | Who answers when it fails, and can the answer be evidenced? |

**Delegation is the element that is skipped.** A board self-assessment will produce confident answers on Direction, Policy and Performance, and silence on Delegation, because delegation is the only one of the six that requires an *artefact* — a schedule, a limit, a review date, a record. This is the join between the standard and §8 of this guide. It also explains why the standard's 2024 revision is worth the board's attention even though it contains no IT content at all: it converts delegation from a management practice into a governance element with a named place in a framework.

### 5.5 What 38500 Will Not Do

- **It will not give you objectives.** COBIT's forty objectives are a management system; 38500 has principles and elements. A governance function that needs an assessment instrument for the estate uses COBIT (§11.3) or the assessment guidance in the 38500 family (ISO/IEC TR 38502:2017 provides a framework and model "to establish the boundaries and relationships between") ✅; 38500 itself provides the language for the governing body.
- **It will not give you controls.** No control objectives, no test procedures, no evidence requirements. That is the COBIT and ISO/IEC 27001 territory ([cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §2, §8).
- **It will not certify you.** The abstract describes guiding principles for governing bodies, not requirements for a management system; no certification scheme for 38500 was found this pass ⚠. Treat any offer to "certify your organisation to ISO 38500" as a claim to be checked against ISO's own catalogue before it is accepted in a procurement paper.
- **It will not decide anything.** Same claim as §4.5, and it applies to the standard written for boards more than to any of the others: 38500 tells a board what its job is; it cannot do the job.

### 5.6 The Three Schools Side by Side

| | **ISO/IEC 38500** | **COBIT (7)** | **The decision-rights school** |
| --- | --- | --- | --- |
| **Addressed to** | Members of governing bodies and those who support them ✅ | Governance practitioners, assessors, assurance functions | Executives designing an operating model |
| **Unit of analysis** | Principles and six framework elements | Five domains, forty objectives, design factors, assessment tiers ✅ | Five decisions × six archetypes ([it_strategy_guide.md](it_strategy_guide.md) §4.4) |
| **Output** | A governing body's own practice, and a framework it can describe | An assessed governance system with maturity scoring | A written allocation of rights with limits |
| **Answers** | "Is the board doing governance of IT?" | "Is the governance system designed and operating?" | "Who decides this?" |
| **Cannot** | Assess the estate; supply controls | Allocate rights; refuse anything | Describe the governing body's duty; assess a system |
| **Where this guide uses it** | §5, §11.4, §14 | §4.1, §11.3 | §2, §7.2, §8 |

The three are not rivals. A board that adopts all three has a description of its own duties (38500), an instrument for the estate (COBIT) and a schedule of who decides (the matrix) — and it will still fail without the fourth thing none of them supplies, which is the subject of §12.

---
## 6. The Regulators: What They Make the Management Body Sign

### 6.1 DORA Article 5 — Nine Duties on the Management Body

The Digital Operational Resilience Act — Regulation (EU) 2022/2554, in application from **17 January 2025** (ledger entry: [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md)) — is the most detailed statutory specification of a management body's technology duties that this pass found. Article 5(2) requires that "the management body of the financial entity shall **define, approve, oversee and be responsible for the implementation** of all arrangements related to the ICT risk management framework" ✅ (EUR-Lex text, read 27 December 2026).

Four verbs, and the fourth is the one boards underrate: *be responsible for the implementation*. Not "receive assurance on". The nine sub-duties in Article 5(2) are the operative content:

| DORA Art. 5(2) | The duty ✅ | What it means in the committee calendar |
| --- | --- | --- |
| **(a)** | "bear the **ultimate responsibility** for managing the financial entity's ICT risk" | The body cannot delegate the responsibility, whatever it delegates the work to |
| **(b)** | put in place policies to ensure "high standards of **availability, authenticity, integrity and confidentiality**, of data" | Four properties, named, on data — a data-governance duty ([data/data_governance_framework.md](data/data_governance_framework.md)) |
| **(c)** | "set clear **roles and responsibilities** for all ICT-related functions and establish appropriate governance arrangements" for communication, cooperation and coordination | This is the decision-rights matrix, in statute, for ICT functions |
| **(d)** | bear overall responsibility for setting and approving the **digital operational resilience strategy**, including "the appropriate **risk tolerance level** of ICT risk" | Appetite is approved by this body, not by management |
| **(e)** | approve, oversee and **periodically review** the ICT business continuity policy and the ICT response and recovery plans | A review obligation, not an approval once |
| **(f)** | approve and periodically review the **ICT internal audit plans, ICT audits and material modifications** to them | The internal audit plan for ICT is a board-level approval |
| **(g)** | "allocate and periodically review the appropriate **budget**" for digital operational resilience, including awareness programmes, training and ICT skills | A budget approval power in a technology framework — the most unexpectedly concrete duty in the Article |
| **(h)** | approve and periodically review the **policy on ICT third-party arrangements** | The outsourcing policy is a reserved matter |
| **(i)** | put in place corporate-level **reporting channels** by which it is "duly informed" of third-party arrangements, planned material changes, their impact, and at least major ICT-related incidents with response, recovery and corrective measures | The channel is the duty; a body that is informed by accident has failed this |

Two further paragraphs complete the structure. Article 5(3) requires entities other than microenterprises to "establish a role in order to monitor the arrangements concluded with ICT third-party service providers" **or** to "designate a member of senior management as responsible for overseeing the related risk exposure" ✅ — a named-person requirement with an alternative, and note which alternative most institutions take: the named senior manager, because it is cheaper and, in a governance sense, harder to audit. Article 5(1) requires an "internal governance and control framework that ensures an effective and prudent management of ICT risk" ✅.

### 6.2 DORA Article 6(4) — the Three Lines, in Statute

The three lines of defence are usually discussed as a convention, a supervisory expectation, or a good idea ([../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §2 owns that discussion and this guide does not re-teach it). DORA puts the model in the operative text:

Article 6(4) requires entities other than microenterprises to "assign the responsibility for managing and overseeing ICT risk to a **control function** and ensure an appropriate level of independence of such control function in order to avoid conflicts of interest", and to "ensure appropriate **segregation and independence** of ICT risk management functions, control functions, and internal audit functions, **according to the three lines of defence model**, or an internal risk management and control model" ✅.

Three things in that sentence deserve to be read by anyone who writes a governance charter:

1. **The word "ensure".** Not "consider", not "align with". The institution must be able to show segregation and independence — which is a structural question, answerable by an organisation chart and a reporting line.
2. **The model is named but not mandated.** "according to the three lines of defence model, **or** an internal risk management and control model" ✅. The regulation requires the *property* (segregation and independence of the three functions) and permits the institution to describe it in its own vocabulary. An institution that has renamed its model to "three lines of assurance" is compliant if the property holds; one that has renamed it and collapsed the functions is not.
3. **It sits in Article 6, not Article 5.** The structural requirement is on the institution; the accountability for it sits with the management body under Article 5(2)(c). The two Articles are read together, which is the statutory form of the delegation rule in §2.4: *the choice is delegated, the acceptance is reserved*.

Two adjacent paragraphs complete the assurance loop: Article 6(5) requires the framework to be "documented and reviewed at least once a year … as well as upon the occurrence of major ICT-related incidents, and following supervisory instructions or conclusions derived from relevant digital operational resilience testing or audit processes" ✅; Article 6(6) requires internal audit by auditors who "possess sufficient knowledge, skills and expertise in ICT risk, as well as appropriate independence" ✅, with Article 6(7) requiring "a formal follow-up process, including rules for the timely verification and remediation of critical ICT audit findings" ✅. The latter is the statutory version of the issue-and-remediation discipline owned by [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §8.

### 6.3 Competence, Again — Article 5(4)

Article 5(4)'s duty of continuing competence was quoted in §3.5 and is not repeated here. What is worth adding is the drafting technique: the requirement attaches to **"members of the management body"** individually, uses **"actively"**, requires **"specific training on a regular basis"**, and calibrates it to **"the ICT risk being managed"** ✅. Four elements an institution can be examined on: who, how, how often, and proportionate to what. A board-education programme that cannot answer those four questions is an activity rather than a control — which is exactly the distinction the BPI finding that **80% of surveyed institutions run board technology education** ✅ invites an examiner to test.

### 6.4 BCBS 239 Principle 1 — the Board Approves the Data Architecture

Thirteen years before the current wave, the Basel Committee did something narrower and, in its way, more radical: it made the board approve a *data architecture* framework. *Principles for effective risk data aggregation and risk reporting*, published **09 January 2013** ✅ (bis.org, date on the publication page), Principle 1 (**Governance**): "a bank's risk data aggregation capabilities and risk reporting practices should be subject to strong governance arrangements consistent with other principles and guidance established by the Basel Committee" ✅.

The supporting paragraphs are the operative ones, and they are worth quoting because they are what an examiner reads:

- **Paragraph 28**: "A bank's board and senior management should **review and approve** the bank's **group risk data aggregation and risk reporting framework** and **ensure that adequate resources are deployed**" ✅.
- **Paragraph 27**: the board and senior management "should promote the identification, assessment and management of **data quality risks** as part of its overall risk management framework", including "agreed **service level standards** for both outsourced and in-house risk data-related processes" ✅.
- **Paragraph 29(a)**: the capabilities should be "fully documented and subject to high standards of validation", and that validation "should be **independent**", with "common practices suggest[ing] that the independent validation of risk data aggregation and risk reporting practices should be conducted using staff with **specific IT, data and reporting expertise**" ✅.
- **Paragraph 29(b)**: they should be "considered as part of any new initiatives, including acquisitions and/or divestitures, new product development, as well as broader process and IT change initiatives" ✅.

Two governance lessons. **First, the reserved matter can be an architecture.** Board approval of a "group risk data aggregation and risk reporting framework" is, in substance, board approval of a data model and a reporting pipeline — the clearest precedent that the line "boards do not approve architectures" is not a rule, it is a convenience. **Second, independences are specified at the level of skills.** The validator must have IT, data and reporting expertise, which is a competence requirement on an assurance function — the same drafting instinct as DORA Article 6(6), a decade earlier.

### 6.5 MAS: the Technology Risk Management Guidelines

The Singapore instrument sits in the same family and is the one a Singapore-incorporated bank reads first. Per the repository's verified MAS ledger: the **Guidelines on Risk Management Practices – Technology Risk** were **published 18 January 2021**, described by MAS as providing "risk management principles and best practices to guide financial institutions to establish **sound and robust technology risk governance and oversight**, as well as maintain IT and cyber resilience"; the content covers "technology risk governance and oversight (**board and senior-management ownership, risk appetite, three lines of defence**), IT resilience … [and] cyber resilience"; the binding instruments are the FSMA notices (including **FSM-N05** and **FSM-N22**), and the sectoral TRM notices were **cancelled with effect from 10 May 2024** ✅ (ledger) ([../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) §4.2, which owns the instrument map and was not re-extracted this pass).

The governance point that the ledger's own summary makes is the useful one: the guideline and the notice are read **together** — guideline as expectation, notice as binding — so a duty described as "should" in one and "shall" in the other is a duty an institution must staff for. This guide does not re-derive Singapore law; it takes the ledger's account and notes that MAS is the third jurisdiction, after the EU and the Basel Committee, to place board ownership of technology risk in the expectation set rather than in a vendor's reference model.

### 6.6 What a Framework Would Look Like If It Were a Regulation

Everything in §§6.1–6.5 is written in the second person to the institution ("financial entities shall"), and the subject is almost always the body. Set that beside the frameworks in §4, which are written in the third person about a system ("the framework describes"). The difference has consequences:

| | Regulator | Framework |
| --- | --- | --- |
| **Grammar** | "The management body shall define, approve, oversee" ✅ | "COBIT describes five domains and forty objectives" ✅ |
| **Subject** | A named role with a legal duty | A reference structure |
| **Evidence** | An examination, and in DORA's case a supervisory follow-up | An assessment score |
| **Consequence of failure** | Supervisory measure; in DORA, the Article 5 duties sit with the body | None, unless the institution has attached one |
| **What it cannot do** | Tell you how | Tell you who must sign |

The synthesis is the whole argument of this guide in one line: **the regulator names the signer; the framework writes the procedure; only the institution writes the schedule that connects them.** A governance function that has the first two and not the third has satisfied nothing — and §8 is about the third.

### 6.7 The Cross-Regime Table

| Regime | Instrument and date ✅ | What the body must do | The artefact it creates |
| --- | --- | --- | --- |
| **EU** | **DORA**, Reg. (EU) 2022/2554; in application 17 Jan 2025 | Define, approve, oversee and be responsible for the ICT risk framework; approve appetite, BCP/DR, audit plan, budget, third-party policy; maintain competence; ensure reporting channels (Art. 5) | Strategy, appetite statement, approved policies, audit plan, training record |
| **Basel** | **BCBS 239**, 09 January 2013 | Review and approve the group risk data aggregation and risk reporting framework; ensure adequate resources; independent validation with IT/data expertise | Approved framework, validation report |
| **UK** | **Corporate Governance Code 2024**, 22 Jan 2024; **Provision 29** from FY beginning on/after 1 Jan 2026 | Declare on the effectiveness of material internal controls; comply or explain | The Provision 29 declaration in the annual report |
| **US** | **SEC Reg. S-K Item 106(c)**; compliance from FY ending on/after 15 Dec 2023 | Describe the board's oversight of risks from cybersecurity threats and management's role | The governance narrative in the 10-K |
| **Singapore** | **TRMG**, 18 Jan 2021, plus FSMA notices (FSM-N05, FSM-N22) | Board and senior-management ownership of technology risk; appetite; three lines | Governance description; notice attestations |

### 6.8 The Direction of Travel: from "Oversee" to Four Verbs

Read across the column, the regulatory language has moved through four verbs in fifteen years, and the movement is the thing to plan for.

1. **Oversee** (pre-2013 statutory language, still the commonest verb in a charter). One word, no artefact, no test.
2. **Approve** (BCBS 239, 2013; DORA Art. 5(2)(d), (e), (f), (g), (h)). An approval leaves a paper and a date. This is the shift that made board packs necessary.
3. **Name and be trained** (DORA Art. 5(3), 5(4)). The duty attaches to a person and to their maintained competence, not to a meeting.
4. **Describe and declare** (SEC Item 106(c); UK Provision 29). The duty attaches to a *statement the institution makes about itself*, which is a different exposure entirely — a declaration can be wrong.

A board that is still organising its technology oversight around the first verb is two regimes behind. And the fourth verb is the one that makes §3.4's fourth question urgent: a body that has to declare will eventually be asked whether it believed what it declared.

What regulators have **not** done, in any of the five regimes, is prescribe the structure. No regulator in this pass mandates a technology committee, a named framework, COBIT, ITIL or TOGAF. The design freedom is real. The accountability is not.

---

## 7. The Committee Architecture: Which Body Decides What

### 7.1 The Bodies a Bank Actually Has

A governance map that shows only the board and its committees is showing a third of the structure. In a large bank, technology decisions are taken by at least six kinds of body, and only some of them are board-level — which is why the decision-rights matrix must record the **chain** of delegation, not just the endpoint.

| Body | Level | Typical authority | The characteristic failure |
| --- | --- | --- | --- |
| **Board** | Board | Reserved matters; appetite; appointment of executives; declaration | Reserves too much, ratifies without reviewing (§10.2 variant 4) |
| **Audit committee** | Board | Financial reporting, internal control assurance, internal audit oversight | Loaded with technology decisions it cannot assure (§7.6) |
| **Risk committee** | Board | Risk appetite, the risk framework, top-tier acceptances | Receives every risk; decides few |
| **Technology committee** (or technology & operations) | Board | Technology strategy, investment oversight, resilience, third parties (§7.2) | Becomes a strategy seminar with no decision class |
| **Architecture review board** | Management | Standards, target architecture, exceptions | Bypassed; the exception register becomes the architecture ([architecture/why_tech_bypasses_togaf_guide.md](architecture/why_tech_bypasses_togaf_guide.md)) |
| **Investment / portfolio committee** | Management | Funding, prioritisation, stage gates | Prioritises by sponsor seniority (§5 of the sibling owns the portfolio) |
| **Change authority / CAB** | Management | Production change approval | Exists as a queue; approves everything |
| **AI review board** | Management | Model deployment, use-case risk | Owned by [ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md) |

Two properties of that list matter for design. **First, the chain, not the node.** "The board has reserved this" is only true if the schedule that delegates to the management body says so; otherwise the management body inherited it by default, which is the most common way a reservation is lost. **Second, fora are not bodies.** `Cybersecurity council`, `data forum`, `digital steering group` and `technology risk working group` appear in almost every bank's governance map and almost never in its delegation schedule. They can be useful. They cannot refuse, and therefore they cannot be the last word on anything.

### 7.2 Which Body Should Hold Which Right

The mapping below is written in the decision-class vocabulary of §2.5 rather than the archetypes of the sibling, because a charter is written in classes. Read it as a default to be varied, not a template to be copied.

| Decision class | Ratifier | Consulted | Monitored by | Reserved to board? |
| --- | --- | --- | --- | --- |
| Technology strategy and 3-year investment envelope | Board | Risk, Finance, business lines | Portfolio office | Yes |
| Annual technology budget and run/change split | Board | CIO, CFO | Internal audit | Yes |
| New third-party service in a Critical/Important function | Risk committee on board recommendation | TPRM, security, compliance | Internal audit | Yes (DORA Art. 5(2)(h)) |
| Material architecture exception beyond 90 days | Technology committee | EA, platform owners | EA function | No (committee) |
| Standard architecture exception | Architecture review board | Domain architects | EA function | No |
| Cloud workload in a regulated data class | Technology risk committee | Security, data governance | Internal audit | No |
| AI use case, customer-facing | AI review board + Risk | DPO, model risk | Model risk | No |
| Risk acceptance above appetite tolerance | Board risk committee | CRO, CIO | Internal audit | Yes, no delegation |
| Production change, standard class | Change authority | Service owner | SRE | No — fully delegated |
| ICT internal audit plan | Board | Audit committee, CIO | — | Yes (DORA Art. 5(2)(f)) |
| Digital operational resilience strategy and ICT risk tolerance | Board | CRO, CIO, CISO | Internal audit | Yes (DORA Art. 5(2)(d)) |

### 7.3 Joint Sessions, Overlap and the Risk/Technology Interface

The BPI survey gives the structural detail that a governance map never does ✅: **44%** of respondents hold joint committee sessions with the technology, risk and audit committees at least annually or as needed; the most common interaction is between **technology and risk** committees, "more so than audit committees"; several institutions report **overlapping membership** between the risk and technology committees, with chairs or other directors formally serving on both; and one institution's technology committee "regularly receives technology risk updates prepared for the Risk Committee", while another notes the Risk Committee holds oversight of technology risk including cyber as a subset of operational risk and that the two "share risk insights and recommend changes to risk appetite statements" ✅.

The BPI authors summarise this as an "emerging governance ecosystem where technology, cyber and risk oversight are tightly integrated but not redundant" ✅. The design rule underneath it is more useful than the phrase: **the joint session is a coordination device, not a decision forum.** If jointly-sitting committees take decisions, there is no record of which body decided, and the reservation has been dissolved by good intentions. Where the overlap is real, the minutes must say which body is the ratifier and which is consulted — otherwise the same paper gets two approvals, one of which is a duplicate of the other and neither of which is a decision.

### 7.4 The Chair Problem

The BPI survey records that several institutions "emphasized the importance of having at least one **former CIO, CTO or cyber leader** serving as chair or principal member" ✅. The distinction between *former* and *sitting* is the whole of the chair question, and it is usually fudged.

- **A former CIO or CISO as committee chair, or as a principal member with deep expertise — good.** They bring the specific knowledge of §2.4 into the room, at no cost to independence, since their employment is over.
- **The bank's own sitting CIO chairing the board committee that ratifies the CIO's proposals — a decision-rights collision.** Initiation and ratification sit in one chair (§2.3). Where local law or practice requires the CIO to attend and present, the answer is to present, not to chair; the chair should be an independent director.
- **A technology committee chaired by the audit committee chair — common, and defensible** — provided the two committees' reserved lists are distinct. Where they are not, the audit committee has become the ratifier of the thing it also assures, which is the §7.6 collision in a different hat.

The general rule: **the chair of a ratifying body must not be the sponsor of the most material thing the body ratifies in that cycle.** That is checkable, minutable, and requires no philosophy.

### 7.5 The Cadence Arithmetic

The BPI data allow the arithmetic that governance papers seldom do ✅. Take the modal institution: a technology committee of four to five directors, meeting five to six times a year plus an annual meeting, at 75–150 minutes a meeting. That is **six to seven sessions and roughly seven to seventeen hours of collective committee time per year** — and it has to cover strategy, investment, resilience, third-party risk, AI and cybersecurity oversight.

Now count papers. At a dozen papers a meeting, that is seventy-plus papers a year after the committee has also read its risk and audit counterparts' updates. At ten pages each, seven hundred pages — for seven hours of meetings. The arithmetic explains nearly every pathology in §10 without any reference to competence or intent:

- **Papers are read as summaries because there is no time to read them as papers.** Which means the paper's first page is the decision and everything after it is defence. That is a legitimate design, but it must be *deliberate*: write the first page as a decision request with the recommendation, the cost, the risk and the owner, and put the material that would change the answer on page two.
- **The reservation list cannot be long.** A body with seven hours cannot ratify thirty decisions properly. If the schedule reserves thirty, it is either ratifying badly or ratifying nothing. Count the reservations and divide by the number of meetings: that ratio is the governance design, whether or not anyone chose it.
- **The one-page-per-decision rule.** Every reserved item should be capable of being ratified from a single page, with the full business case ([../management/business_case_development_guide.md](../management/business_case_development_guide.md)) as an annex. If an item cannot be reduced to one page, either it is two decisions or it is not ready to be taken.

### 7.6 The Single-Body Anti-Pattern

The commonest structure in institutions that have not yet formed a technology committee is that everything lands on the audit committee — technology spend, architecture exceptions, cyber, resilience, third-party risk. The BPI data show the shift away from this ("technology oversight was more frequently included as part of an audit or risk committee, or as a formalized subcommittee within these committees") ✅, and it is worth being precise about why the old structure fails, because "it's overloaded" is not the reason.

The audit committee's function is to oversee financial reporting and the **assurance** of internal control, with a membership that must be independent of management. When it also *ratifies* technology investment and architecture exceptions, it becomes the approver of the things it then receives assurance about — the maker of the decision and the recipient of the audit of that decision. In the terms of §2.3, it holds ratification and monitoring over the same object. That is not a workload problem. It is the structure that the four-rights split exists to prevent, and it is the reason a separate technology committee is not a fashion: **the split of ratifying from assuring is the design, and the extra committee is the price of it.**

---
## 8. The Delegation, the Exception and the Acceptance

### 8.1 The Delegation of Authority Schedule Is the Governance Document

A charter describes the intent of a governance body. The **delegation of authority (DoA) schedule** states the number, and the number is the only part anybody memorises. An institution's real IT governance is whatever its DoA says, with the qualifications its exception register has accumulated.

The schedule should have exactly these fields, and most have four of them:

| Field | Content | Why it is load-bearing |
| --- | --- | --- |
| **Decision class** | The class in the words of §2.5 — a class, never a noun | A noun ("cloud") cannot be approved or refused |
| **Who may decide** | A **role**, not a body, not a function | If no role is named, the right belongs to the room (§2.2) |
| **Limit** | Money, criticality, data class, residual risk — at least one number | The limit is the delegation |
| **Condition** | What must exist before the decision may be taken: a risk assessment, an architecture position, a security review | Conditions are how a delegation is made safe for the delegator |
| **Escalation trigger** | The fact that sends the decision up a level | Without it, the limit is tested only after the event |
| **Review date** | When the right is re-granted, and by whom | An unreviewed right is a precedent (§2.5) |
| **Record** | Where the decision must be recorded | The only test a stranger can apply |

Three design rules, each of which costs a governance function something to adopt:

1. **The reserved list is the short one.** A DoA is read as a permissions document by the people who use it and as a limits document by the people who own it. Both need the reserved list to be short, because only the reserved list is what the board actually sees.
2. **One sentence carries the acceptance rule, and it contains a number.** The §2.4 rule — *delegate the choice, reserve the acceptance* — becomes a line in the schedule: "the authority to **accept** residual risk identified in a technology delivery or operation sits with the accountable executive up to [limit]; above that limit it is reserved to the board risk committee." A DoA that delegates "technology risk" and reserves "IT strategy" has delegated the only thing that mattered.
3. **The schedule names the licence as a spending authority.** A framework is now a subscription (§4.6), a SaaS platform is a subscription, and a support contract is a subscription. An institution whose DoA has no class for *recurring technology subscription* finds that the largest technology budget lines have never been individually authorised above the level at which someone noticed.

### 8.2 The Acceptance: Four Fields and a Ladder

A risk acceptance is the point where the governance system either has a decision right or does not. It needs four fields, and the absence of any one converts it into a hope:

- **Who accepted it** — a named role, exercising a delegated right, not "the committee" as an undifferentiated voice.
- **How much** — the residual, expressed against the appetite line it sits under. An acceptance without an appetite line is a preference.
- **How long** — an expiry date. An acceptance with no expiry is a permanent amendment to the appetite, made without the board.
- **On what evidence** — the assessment the acceptance was taken on, in the register, in the version reviewed.

The ladder follows the DoA: executive (within limit) → risk committee (above limit, or below tolerance) → board (above tolerance, or any acceptance of a breach of an appetite line). The cyber sibling owns the question of who signs a cyber risk acceptance and the appetite vocabulary that makes the ladder meaningful ([cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §5, §6; [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md) §6); this section supplies only the machinery that makes the ladder real: the limit, the expiry and the record.

The most common defect is not a missing ladder. It is a ladder whose **top rung is never used** — every acceptance ends at the executive, and the board's tolerance line is a number in a statement rather than a boundary anyone has ever approached. That is not forbidden; it is a finding (§9.2).

### 8.3 The Exception Register, and Its Three Failure Modes

The register's mechanics — fields, ageing, ownership, closure — belong to [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §8, and the evidence problem behind it to [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §8. Three failure modes belong here because they are failures of *decision rights* rather than of record-keeping.

- **No expiry.** An exception granted "until the platform is retired" is not an exception; it is a policy amendment granted by a change authority that had no authority to amend policy. The fix is structural: the register refuses to accept a date more than one review cycle away, and the exception must be re-granted.
- **No owner.** An exception owned by a system is owned by nobody. The register's owner field takes a role, and the role must be the one that would be accountable if the exception crystallised.
- **The exception becomes the standard.** The test is a ratio: when the count of exceptions to a *single standard* exceeds the count of systems *in conformance with it*, the standard has been repealed without a decision. That is not a compliance number; it is a governance number, and it should be reported to the body that owns the standard rather than to the body that loves the register.

### 8.4 What Good Looks Like, in Five Rules

1. One schedule, one version, published internally, memorised at the level of the limit rather than the clause.
2. A reserved list short enough that a board member can recite it, and reviewed on the same date as the appetite statement.
3. Acceptance, not exemption: the word "accept" appears in the schedule with a number beside it.
4. Every exception has a date, an owner and a body that granted it — and the register can be sorted by all three.
5. Every delegated right has a review date, and the review produces a decision: re-grant, amend or withdraw. A review that produces silence has not happened (§11.2).

### 8.5 Escalate or Accept: There Is No Fourth Option

An institution's practice has four possible responses to a deviation: fix it, accept it, escalate it, or ignore it. The first three are decisions with owners. The fourth is the default and is never minuted, and every governance metric in §9 is, directly or indirectly, a measurement of how much of the fourth is happening.

Two mechanisms make the fourth visible without a surveillance programme:

- **The no-owner test on the register.** Anything in the register — exception, acceptance, issue, action — without a named role is by definition in the fourth state, whatever the register's status column says.
- **The sampling test on decisions** (§11.2). Take a quarter's material technology decisions from the systems that hold the evidence — the procurement system, the change record, the cloud billing line — and match them against the matrix. The decisions that appear in the systems and not in the matrix are the fourth option, enumerated.

**The rule, stated as a rule:** every deviation is either escalated to the body that holds the right, or accepted by the body that holds the right. There is no third state and no "noted". A body that "notes" a deviation has taken no decision at all, and the minute recording the noting is the most expensive paragraph in the pack.

---

## 9. The Metrics: What Survives a Committee

### 9.1 The Three Tests, Cited, and the Gap They Leave

The cyber sibling sets out the three tests a board-level metric must pass — does it move when the institution acts, is it tied to an appetite line, can the board name the decision it informs — and the reader should apply them unchanged ([cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §7.2). The KRI framework machinery is the GRC sibling's ([../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §9) and is not re-taught here.

The gap is what neither covers: **KRIs measure risk; they do not measure the decision system.** An institution can be inside appetite on every KRI and still have a governance system in which nothing was ever refused, nothing was ever escalated, and no decision right was ever exercised by the body that holds it. The five measures below are about the decision system, and none of them is a KRI.

### 9.2 Five Measures of the Decision System

| Measure | Definition | What a bad number looks like |
| --- | --- | --- |
| **Reservation coverage** | Of a sample of material decisions taken in the period, the share that was taken by the body holding the right | Anything under 100% is a finding — and the sample is drawn from the systems of record, not from the matrix (§11.2) |
| **Ratification latency** | Days from paper submitted to decision taken, reported as a distribution and a tail, not a mean | A tail above one cycle means the body is not the decision point; the decision is being taken in the preparation |
| **Refusals per body per year** | Count of reserved items refused, deferred or amended | **Zero, over three years, at every body** — a finding, not a compliment |
| **Exceptions past expiry** | Count of exceptions with a date in the past | A population that should be empty and is not |
| **Ownerless items** | Count of items in the exception, acceptance and issue registers with no named role | The fourth option (§8.5), counted |

Of these, **ratification latency is the one nobody reports and the one that predicts the rest**. A body with a two-week tail is a body whose papers are being amended in the meeting, which means the decision was taken before the meeting; a body with a one-day latency on every item is a body to which nothing is being escalated at all. The distribution is diagnostic in a way that a percentage is not.

### 9.3 Why Refusal Count Is the Single Best Indicator

It is cheap to compute (it is a count of minute items), it cannot be gamed by improving a process, and it is a direct observation of whether the body holds the right rather than merely the title. A body that has refused nothing has three possible explanations — the institution is exceptionally well managed, the body's reservations are trivial, or the body does not refuse. Two of the three are governance failures, and the questions in §3.4 are designed to tell them apart. A rising refusal count is not a deterioration in performance; it is usually the first sign that a governance redesign has started to work.

### 9.4 The Numbers to Refuse

Five that appear in almost every technology pack and should not:

1. **A maturity score without a rubric and a date.** COBIT 7's scoring change (design factors now marked forward-looking or current-state ✅) is exactly the right instinct: a maturity number that does not say whether it is describing the present or the ambition is not a number, it is an adjective with a decimal.
2. **Closure rates** — the share of actions or findings closed. This measures closing, not remediating, and the sibling's issue-management section explains why ([../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §8).
3. **Coverage percentages without a denominator.** "Assurance coverage 87%" is unfalsifiable and therefore useless.
4. **Activity counts** — meetings held, papers tabled, training completed. These are inputs, and an input can be increased by doing more of the wrong thing.
5. **Any number the board cannot tie to a decision it made.** The third test, restated, because it is the one that removes 80% of a typical pack.

---
## 10. The Failure Modes: Governance Theatre and Its Variants

### 10.1 The Diagnostic Question

One question separates governance from its performance: **what would have changed if this body had said no?** If the answer is "a delay", "a resubmission next quarter", or "nothing", the body is not deciding. The eleven variants below are all ways of producing the record of oversight without oversight, and each is stated as symptom, cause and guardrail so that it can be diagnosed in a specific minute rather than in general.

### 10.2 Eleven Variants

| # | Variant | Symptom | Cause | Guardrail |
| --- | --- | --- | --- | --- |
| 1 | **Ratification of a fait accompli** | The paper reports a decision already taken and asks the body to note it | The specific knowledge sits three levels below the body (§2.4), and the body has no earlier decision point | A decision point *before* the spend or the commitment; a condition in the DoA that a contract may not be signed without the recorded ratification |
| 2 | **The paper committee** | Minutes record "the committee approved the paper"; no decision, no owner, no date | The body was constituted without a decision class | A matrix row per body (§2.5); minute format requiring decision, owner, date |
| 3 | **The permanent exception** | The exception register has become a policy annex; ages are in years | No expiry field, or a date more than one cycle away | Register refuses dates beyond one review cycle (§8.3) |
| 4 | **Reservation inflation** | The board reserves everything and decides nothing well | Reserved list never written, or grown by incident | Short reserved list; count the reservations divided by meetings (§7.5) |
| 5 | **The single-body collapse** | Everything lands on the audit committee | No technology committee; or a technology committee with no decision class | Split ratifying from assuring (§7.6) |
| 6 | **The advisory body** | A forum with real authority in practice and no delegation in writing | Convenience: decisions are faster in the meeting that has the experts | Charter the forum, or accept that it is advisory and route the decision to the right holder |
| 7 | **The owned-by-nobody control** | Registers contain items whose owner is a system or a team | Owner field accepts anything | Owner must be a role; the no-owner test (§8.5) |
| 8 | **The unverifiable metric** | Maturity scores, coverage percentages, closure rates | A metric chosen for its appearance | The three tests, plus §9.4 |
| 9 | **Framework as alibi** | "We are COBIT-aligned, ITIL-aligned, TOGAF-conformant" offered as the answer to a governance question | Frameworks cannot refuse (§4.5); the institution has bought a reference instead of a decision | Ask which decisions were taken and which refused; framework alignment is not an answer to that |
| 10 | **Joint-session ambiguity** | Two committees each believe they approved the item, and no minute identifies the ratifier | Coordination mistaken for decision (§7.3) | One named ratifier per row; the other body is consulted |
| 11 | **Double counting of assurance** | The same system is assured by the second line and the third, and neither knows | Assurance map not built (owned by [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §6) | Assurance map before the next audit cycle; the map is a governance artefact |

### 10.3 The One Variant That Is Not a Failure

The twelfth thing that happens is that a body **says no**. It appears in minutes as a deferral, a refusal or a conditional approval, and it is routinely reported upward as a process problem — "the committee did not approve, we are reworking the paper". That is the only unambiguous observation that a governance system is functioning, and an institution should report the count upward rather than apologising for it (§9.3).

---

## 11. The Assurance of Governance Itself

### 11.1 The Third Line's View of Governance

The third line's independence, mandate and reporting line are owned by [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §7 and the evidence question by [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) §8. What belongs here is the scope question: **is the decision-rights matrix an auditable object?**

It is, and the audit is cheap, because a governance system leaves documents where a controlled process leaves records. The internal audit scope for IT governance should contain, at minimum, the seven tests below. An audit plan that audits the estate for a quarter and never audits the matrix has audited the victim of the governance, not the governance.

### 11.2 Seven Tests an Auditor Can Run

| Test | Procedure | What fails it |
| --- | --- | --- |
| **1. Charter against practice** | Read the charter and the DoA; list the rights each claims; compare with the minutes for the period | A body exercising a right it does not hold, or holding one it never exercised |
| **2. Systems-of-record sample** | Draw a sample of material technology decisions from the procurement system, the change record, the cloud billing line — not from the matrix — and match to the right holder | Decisions taken outside the matrix; the sample is the only test that finds the fourth option (§8.5) |
| **3. Reserved list review** | Test whether the reserved list was reviewed in the period and whether the review changed anything | A review with no decision in the minute (§8.4 rule 5) |
| **4. Refusal count over three years** | Count refusals, deferrals, amendments by body | Zero across all bodies (§9.3) |
| **5. Expiry compliance on the registers** | Sort the exception and acceptance registers by expiry | Past-dated items; items with no expiry |
| **6. Owner completeness** | Test every item for a named role | Systems, teams, blank fields |
| **7. Monitoring independence** | For each reserved item, identify who reports on delivery and who implemented it | Same party — implementation and monitoring rights in one holder (§2.3) |

Tests 2 and 7 are the ones that require an auditor who understands the institution rather than the framework, and they are the two that most audits omit. Test 2 is also the only test that can produce a number the board can act on directly: **the coverage rate in §9.2 is Test 2's output.**

### 11.3 The Assessable Artefacts: 38500 Elements and the COBIT 7 Board-Level Tier

Two instruments exist for a governance function that wants an assessment rather than an audit, and they answer different questions.

**The ISO/IEC 38500:2024 six-element framework** (§5.4) is the board's own self-assessment. It needs no licence beyond the standard (CHF 155 ✅) and no assessor: six elements, six questions, six pieces of evidence, and a governing body that has to say out loud which of the six it cannot evidence. The strongest version of this is not a maturity score at all — it is a one-page statement, signed by the chair, of which elements are evidenced and which are not.

**The COBIT 7 Board-Level assessment** is the newest instrument and the one this pass could verify only at the level of its existence: ISACA's product page lists **Board-Level, High-Level and Detailed** assessment tiers ✅, and the launch release describes "practitioner guidance, downloadable assessment tools at **three different levels**" plus a performance management and assessment module ✅. Whether the Board-Level tier is genuinely usable by a board without an assessor is **not verified this pass** ⚠: the content sits inside the platform, and the free tier does not include the assessment package (Premium Access, US$300/US$550 ✅).

**The assessment-guidance family** is where the 38500 line points for method: ISO/IEC TR 38502:2017 provides "a framework and model that can be used to establish the boundaries and relationships between" governance and management ✅ (iso.org/standard/74358). It is a Technical Report, not a certifiable standard, and this guide did not read its text this pass ⚠.

### 11.4 The Five Questions Behind Any Assessment

Whatever instrument is used, five questions are load-bearing, and a governance function should be able to answer them without an assessor:

1. **Which decisions did this body take, and which did it refuse?** (The only question that cannot be answered from the charter.)
2. **Which right does each body hold that no other body holds?** (Duplicated rights are the same as no rights.)
3. **When was the delegation schedule last reviewed, and what changed?** (A schedule that has never changed has never been tested.)
4. **Which exceptions exist because the standard is wrong rather than because the system is wrong?** (The question that converts the register from a compliance artefact into a policy-improvement input.)
5. **What would the auditor find if the sample came from the procurement system rather than from the matrix?** (The question that unsettles a governance function, and the one that most deserves an answer before an examiner asks it.)

### 11.5 The Examiner's View

Regulators do not assess governance systems against a framework — they assess the institution against their own instrument (§6). The practical consequence for a governance function is that its assessment evidence and its regulatory evidence are **the same documents viewed twice**: the approved framework (BCBS 239 ¶28, DORA Art. 5(2)(d)), the reviewed plan (Art. 5(2)(f)), the approved budget (Art. 5(2)(g)), the training record (Art. 5(4)), the declared internal control system (UK Provision 29), the described oversight (SEC Item 106(c)). An institution whose governance evidence is built for its own assessment will find it acceptable to an examiner; one built only for the examiner will find it useless to itself.

---

## 12. The Refusals

### 12.1 Why the Refusal Is the Operative Act

Governance is usually described by what it authorises. It is defined by what it can decline. An authorisation that would have been granted by a properly constituted body is an authorisation; an authorisation that could not have been refused is a formality. This is why §9.3 makes refusal count the single best indicator and why the matrix in §2 is incomplete without the refusal right written into it.

There is a second, harder reason, and it is the reason this section exists. A governance body is under continuous pressure to convert its refusals into conditions — "approved, subject to…", "approved in principle, noting…", "approved, provided that the following is addressed". Each of those is a refusal that was not made. Seven refusals are worth naming, because each is a specific place where the conversion happens.

### 12.2 Seven Refusals

| Refusal | What it declines | The mechanism that makes it possible | What proper exercise looks like |
| --- | --- | --- | --- |
| **1. The refusal to ratify an undated exception** | Any exception or acceptance without an expiry, or with an expiry beyond the review cycle | A register that will not accept the date; a register rule the chair can cite | The register rejects it before the meeting; the requester returns with a date |
| **2. The refusal to ratify a decision with no named owner** | Any paper whose ownership column is blank, a team, or "the business" | The paper template; a standing item the chair raises first | The paper is deferred, and the deferral is counted (§9.3) |
| **3. The refusal to accept an upward delegation it cannot take** | A decision the body has neither the knowledge nor the authority to make | A written reservation list that says what is *not* reserved to it | "This is a management decision; we are the wrong body" — minuted, with the right body named |
| **4. The refusal to be the assurance recipient and the approver** | Monitoring the thing it ratified | Structural: the split in §7.6 | The assurance comes from the third line and from a body that did not approve the design |
| **5. The refusal to accept "managed within appetite" without the number** | A risk statement with no line of appetite attached | The three tests (§9.1); the paper template | The paper is returned for the tolerance it sits against |
| **6. The refusal to accept a framework as an answer** | "We are COBIT-aligned" in place of a decision record | §4.5's three claims, known by the chair | The body asks which decision and which refusal; the alignment assertion is noted as context |
| **7. The refusal to keep a right it does not exercise** | A delegation schedule that reserves a class the body never decides on | The annual repapering of the reserved list (§8.4) | The right is delegated down, with a limit, and the board's list shortens |

The seventh is the least intuitive and the most valuable. A board that reserves something it never actually decides on has taken the right away from the body that could have exercised it, kept it in a drawer, and — because the drawer is a reservation — removed it from the delegation schedule's protections. **An unexercised reservation is not a control; it is an unowned decision (§2.2).**

### 12.3 What Governance Must Refuse to Be

- **Not a second management team.** It cannot be the body that initiates; it has neither the knowledge nor the time (§7.5).
- **Not a compliance function.** It does not map obligations to controls; that is the compliance and risk discipline ([../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) §3).
- **Not an assurance function.** It receives assurance; it does not produce it, and it must not receive assurance about the things it approved from the people who approved them.
- **Not a framework.** A body that says "COBIT decided" has no charter; a body that says "we decided" has one.
- **Not a forum.** A body without a decision class is §10.2's variant 6.

### 12.4 The Refusal Ledger for a CIO

A short, usable list for the executive who has to operate inside this system, and who is usually the person who loses when a governance body cannot refuse:

1. **Refuse to submit a paper with no number in it.** Cost, limit, tolerance, expiry — one of them must be present, or the paper is a narrative.
2. **Refuse to take a decision twice.** If the body will not decide, escalate rather than proceeding and asking to be noted.
3. **Refuse the sandwich.** A "noted" plus an "approved subject to" plus a "please proceed" on the same paper is a decision the body has declined to take; offer to withdraw it and bring a clean one.
4. **Refuse to be accountable for a right you do not hold.** If the schedule says the business owns the acceptance, the risk is not the CIO's to sign (§2.4).
5. **Refuse the undated.** Every acceptance you sign has an expiry, so that the next one is a decision rather than an inheritance.
6. **Refuse the framework as an alibi for yourself.** COBIT 7 does not make the choice; the choice is a decision right, and if you hold it, say so in writing.

---
## 13. The Case Against, and the Shadow-IT Counter-View

*The four objections below are put as a competent adversary would put them — a serving CIO, a non-executive director, or a supervisor — and are answered only to the extent this pass found evidence. Nothing in this section declares a correct option; it records what the evidence can and cannot settle.*

### 13.1 The Case Against the Thesis

**1. Governance exists to slow the bank, and that is the point.** Put adversarially: a refusal is a cost imposed on the business by people who will not carry the consequence of the delay, and the institutions that have won this century shortened the path from idea to system rather than lengthening it. The objection has a real mechanism — an approval queue is a tax, paid in the currency of decisions never taken — and this pass found no study that prices that tax against the loss it prevents. It is answered as a design *choice*, not as a fact: an institution that wants velocity should buy it explicitly, by setting a threshold, delegating the right below it, and being able to say which decisions it chose to make quickly. The difference between that institution and one that simply has not written the matrix is that the first can show the trade it made.

**2. Boards cannot govern what they do not understand, so the real governance is management's.** The strongest of the four, and this pass's own evidence supports it: the survey cohort in §3.2 meets four to five times a year for 75–150 minutes (§7.5's arithmetic), and a director who can read a decision record still cannot read a system. Ratification becomes a signature on a description written by the initiator — §2.4's stale knowledge, arriving as a paper. The concession is real, and it is why the design rule here is not "reserve more" but "delegate the choice, reserve the acceptance": the board is asked to judge the one thing it is competent to judge, which is how much residual it will live with. What the objection cannot do is abolish the right. Somebody signs for the residual either way; the question is whether the signature is on the record.

**3. The frameworks are consulting products and the artefacts are for the auditor.** Verified in this pass and largely conceded: COBIT 7's assessment and design content sits behind a paid tier (US$300/US$550; workbook US$75/US$200, §4.6), it ships with a certification path, and the artefacts it encourages — the 400-page policy, the maturity score (§9.4) — are produced because they are inspectable rather than because they decide anything. The objection is fatal to a framework-led governance programme and harmless to §8: a delegation schedule, an exception register and a refusal count are not products. They are records, and no vendor sells them.

**4. A regulator wants evidence of a process, not evidence of decisions.** A supervisor's instrument reads as process: DORA Art. 5(2)(a)–(i) makes the management body define, approve, oversee and be responsible for arrangements, and Art. 5(4) requires continuing competence — a policy, a review, a named owner (§6.1). An institution can therefore answer a first information request with a document, and this guide cannot supply the counter-example it would like, because no supervisory correspondence or inspection finding was available to read this pass ⚠ (§16.2). What the worked example shows (§14.2) is that the second request goes at the minutes; whether supervisors press that far, how often and in which jurisdiction is a question this pass could not answer.

### 13.2 What the Objections Do, and Do Not, Take From the Thesis

- **Objection 1 is a trade, not a refutation.** It establishes that refusal has a price — which §12 assumes, since a refusal must be recorded by a body with the authority to pay it. It does not establish that unrecorded decisions are cheaper.
- **Objection 2 removes the ambition, not the requirement.** The board's right is to the acceptance, not the choice; a design that asks a board to judge architecture has misread §2.4, and the objection is a correct diagnosis of that design.
- **Objection 3 removes the framework from the evidence chain and leaves the record untouched.** If the artefacts go, what is left is the register, the schedule and the minute — the three things §8 and §11 test.
- **Objection 4 is the one that could falsify this guide, and it is testable.** If a supervisor accepts a policy and never asks for the minutes, the refusal record matters less than this guide claims. This pass could not run that test; a reader who can should.

### 13.3 Shadow IT — the Signal in the Policy, and the Counter-View

Shadow IT is a reading of the matrix's blanks, not of the staff (§2.3): a unit that specified, bought, built and ran a system exercised initiation and implementation and was never asked to seek ratification, because no decision class existed to seek it under. Cymbal Bank's 12% of cloud spend on business-unit-tagged accounts (§14.1) is the number a detection programme reports; it is also the number that says the estate has a class of decision with no right attached. The response that does not simply widen the net is therefore not a scanner: write the class ("a cloud service with no existing enterprise agreement, any value"), name a right and a limit, publish a conditional pre-approval path with a short clock, and report self-ratified items to the same committee that reads the exception register. The bypass becomes a decision that is visible, priced and reviewed — which is what §8.3's register is for.

The counter-view deserves printing without softening: **shadow IT is where the bank's speed comes from.** A unit that can buy, configure and run a tool this quarter, having watched a committee approve a similar request over nine months, is not being irrational; it is being correctly incentivised by the design it was given. The proper path's latency is measured in quarters by construction — nine reservations for the board and twelve for the technology committee, against seven meetings a year (§7.5) — and a governance function that runs a queue has chosen that queue's throughput. On this view the ethical ordering inverts: the compliant path is the slow path, the exception register is a confession of it, and the fixed proposal (make the exception cheap, visible and reversible) concedes the point.

Both views agree on the useful part: neither believes detection is the answer, and both believe the fix is a decision class with a limit and a named right. They disagree on whether an exception should be cheap and visible or rare and expensive — a question of appetite, which is a decision for the board and not one this guide takes for it. The measurement that would separate them is the latency distribution of the compliant path; the honest illustration in §14.4 (a 90th percentile falling from 41 days to 9) is one fictional institution's number and no bank's measurement.

---

## 14. The Cymbal Bank Worked Example

*Cymbal Bank is fictional. Every number in this section is illustrative and chosen to make the mechanism visible, not measured from any institution. No real bank, regulator, vendor or finding is described.*

### 14.1 The Scenario

Cymbal Bank is a mid-sized bank with a Singapore head office, an EU subsidiary, roughly 1,900 applications in the estate, and a board of eleven directors. Two years ago it formed a **Technology Committee** of four directors chaired by a former CIO of a regional bank, with a charter that begins "the Committee shall oversee the Bank's technology strategy, technology risk, cybersecurity and digital transformation" and contains no decision class, no limit and no reservation.

Three facts about the estate, all of which the board could have known and none of which appeared in a pack:

- The **delegation schedule** reserves "all material technology investment" to the board. "Material" is not defined. The chief financial officer's interpretation is "above SGD 5 million". The chief information officer's interpretation is "above SGD 2 million, and anything that touches a regulated system". The committee's working practice is "whatever arrives".
- The **architecture exception register** holds 214 live exceptions, of which 31 have no expiry and 66 are older than two years. The register's owner field contains, for 41 of them, the word "platform".
- Twelve per cent of the cloud spend in the last quarter is on accounts tagged to business units rather than to the technology function. The procurement system shows 37 contracts in the period that never appear in any board or committee paper.

### 14.2 The Trigger (Illustrative)

An EU supervisor's information request on ICT third-party arrangements (the DORA Article 5(2)(i) channel, §6.1) asks Cymbal Bank's EU subsidiary for the approved policy on ICT third-party arrangements, the minutes evidencing its periodic review, and the reporting channel that informs the management body of planned material changes and their impact.

The subsidiary supplies a policy. It cannot supply the minutes — the policy was last reviewed 38 months ago by a management forum that was retitled twice since. It cannot supply the reporting channel, because the channel is an email distribution list to which the management body was, in the words of the head of technology risk, "copied on the big ones". The information request produces, in one paragraph, three of §10.2's variants: the advisory body (6), the paper committee (2) and the unverifiable metric (8).

### 14.3 The Redesign

Six changes, in this order, over eleven months. The order is the argument: the matrix before the chairs, the schedule before the papers, the metrics last.

| # | Change | What it fixed |
| --- | --- | --- |
| **1** | **One decision-rights matrix**, twenty-two decision classes, seven columns; every row a class, every owner a role; three bodies named as ratifiers and no more | Variants 2, 5, 6 |
| **2** | **A reserved list of nine items** for the board, twelve for the Technology Committee, with a rule that a reserved item must be decidable from one page | Variant 4 (§7.5 arithmetic: nine + twelve reservations against seven meetings) |
| **3** | **The delegation schedule rewritten** with limits, conditions, escalation triggers and a **review date of 1 October annually**; a single sentence for risk acceptance with a figure in it | Variant 1, §2.4 |
| **4** | **The exception register rebuilt** with four fields the chair can cite — expiry (max one review cycle), named role, granting body, evidence version — and a rule that no date beyond the cycle is accepted | Variant 3 |
| **5** | **The Technology Committee charter** rewritten around six reserved classes and one explicit statement of what it is *not* reserved (the architecture exceptions it consults on) | Variant 6, §12.2 refusal 3 |
| **6** | **Five decision-system measures** adopted (§9.2), reported to the board risk committee quarterly, with the sampling test the first test of the following audit plan | Variant 8, §11.2 |

### 14.4 The First Year, Illustratively

| Measure | Before | After 12 months |
| --- | --- | --- |
| Reserved board items (count) | "all material" — undefined | 9, each decidable from one page |
| Exceptions with no expiry | 31 | 0 |
| Exceptions older than two years | 66 | 19 (each with a named owner and a re-granted date) |
| Refusals, deferrals or amendments recorded by the Technology Committee | 0 | 6 |
| Ratification latency, 90th percentile | 41 days | 9 days |
| Reservation coverage (audit sample from systems of record) | 62% | 96% |
| Contracts in the period with no governing paper | 37 | 2 (both escalated under §8.5 and reported) |
| Cymbal decisions that cited a framework as the answer | 5 in minutes | 0 |

The two contracts that still have no paper are the honest part of the table. They are the residual fourth option, and they are what makes the 96% credible — a 100% would have meant the sample was drawn from the matrix.

### 14.5 The Refusals Cymbal Actually Exercised

- **A refusal to ratify an undated exception.** The CIO brought six architecture exceptions to the first meeting under the new charter. Two had no expiry. The committee deferred both; the register rejected them at intake thereafter, and the deferral appears in the minute as the first of the six.
- **A refusal to take an upward delegation.** A business unit escalated a decision to the Technology Committee because "the business owner does not have the risk appetite to sign". The committee minuted that acceptance of residual risk is the business owner's, within the schedule, and that the escalation was refused — and named the business owner and the limit in the minute.
- **A refusal to be the assurance recipient.** The committee declined to receive the second line's assurance report on the architecture exception process, on the grounds that it had approved four of the exceptions in the report, and directed it to the audit committee. This was the change that made the split in §7.6 visible to the board.

### 14.6 What Went Wrong Anyway

- **The committee became a strategy seminar in month five.** With twelve reservations a year and seven meetings, it had agenda time left, and the left-over time was filled by the CIO's transformation narrative. The fix was to hand the narrative to the full board twice a year and keep the committee's agenda to reserved items plus one deep dive per meeting. It was not obvious in advance that spare committee time is a governance hazard.
- **The first draft of the matrix had forty-seven rows.** Every function wanted its concern reserved to a body. Forty-seven rows out of seven meetings is 1.4 decisions per meeting, and the draft was rejected on arithmetic grounds alone — §7.5 as a veto, before any philosophy.
- **The AI review board was chartered before the AI decision classes existed.** It spent its first four meetings reviewing use cases rather than ratifying decisions, because no class had been written for it. It is now a ratifier of three classes from the matrix and consults on the rest ([ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md) owns the AI method).
- **A board member asked §3.4's fourth question and the answer was uncomfortable.** "What were we told was managed within appetite that we do not believe?" produced a list of three items, none of which had a named owner. All three were in the register, and all three now have one.

### 14.7 The Lessons

1. **Start with the schedule, not the charter.** The charter was the least useful document in the redesign and it was the one that existed on day one.
2. **The arithmetic is the design.** Seven meetings, 75–150 minutes and nine reservations is a governance system; nine reservations in a charter and forty-seven in the draft is a wish.
3. **Count refusals and publish the count upward.** Cymbal's first six refusals were reported to the board as the evidence that the redesign was working, which was the single most effective decision in the programme.
4. **Sample from the systems, never from the matrix.** The 62% was correct and the 100% would have been a lie.
5. **A regulator asking for minutes is asking about the decision record**, not about the framework. Cymbal's EU subsidiary could show COBIT alignment in a slide and not the minutes of a policy review; the information request went at the minutes.
6. **Reserve the acceptance, delegate the choice.** The sentence that did the most work in the whole redesign was the one clause in the schedule with a figure in it.

---
## 15. The Claims Audit

Every claim of consequence, with its verdict, its source and the date this pass read it. Kinds: **standard/framework** (a publisher's own page or release), **regulator** (a statute, code or regulator's instrument), **measurement** (counted or read directly from a file this pass), **inference** (this guide's reasoning), **illustrative** (Cymbal Bank). Verification pass: **27 December 2026**. Marks as defined in the scope note: ✅ verified, ⚠ not verified at the primary source.

| # | Claim | Where cited | Verdict | Verification basis, quality, kind |
| --- | --- | --- | --- | --- |
| 1 | ISACA launched **COBIT 7** on **19 November 2026** | §1.4, §4.1 | ✅ | isaca.org press release, dated 19 Nov 2026, read 2026-12-27. Framework. Primary, dated, direct |
| 2 | COBIT 7 comprises **five domains and forty objectives** | §4.1, §4.5 | ✅ | isaca.org/resources/cobit read 2026-12-27, "five domains and forty objectives". Framework page. Primary. Stronger than the sibling's 2026-11-29 record: same page, same counts, five weeks later |
| 3 | COBIT 7 is delivered in **five sections** with **three assessment tiers — Board-Level, High-Level, Detailed** | §4.1, §11.3 | ✅ | Same product page, read 2026-12-27: three tier buttons named in text; five sections enumerated. Framework |
| 4 | Design guide cut **from four steps to three**; **two new design factors** (Organizational Health Context; Information/Data Management Strategies); new **AI risk scenarios** in the I&T Risk Profile; structures **by role not task**; scoring flags forward-looking vs current-state | §4.1 | ✅ | Press release, 19 Nov 2026, read 2026-12-27. Framework. Direct quotation |
| 5 | COBIT 7 access: **Basic free** (members and non-members); **Premium US$300 / US$550**; workbook **US$75 / $200**; Foundation certificate refreshed; Design and Implementation Certificate "**to come in 2027**" | §4.1, §4.6 | ✅ | Press release and product page, read 2026-12-27. Framework. Commercial terms, primary |
| 6 | COBIT's first publication was **1996** | §4.1 (context) | ⚠ | Recorded in [it_strategy_guide.md](it_strategy_guide.md) §4.2; ISACA's 2026 material says "for 30 years", which is consistent. Not re-read at ISACA this pass |
| 7 | COBIT 7 retains the domain codes **EDM / APO / BAI / DSS / MEA** | §4.1 | ⚠ | **Not stated** on the page read. The five-and-forty counts are verified; the codes are the sibling's COBIT 2019 record. Do not rely on the codes for COBIT 7 |
| 8 | **ITIL (Version 5)** exists; phased release; **AI-native by design**; lifecycle for **digital products and services**; digital-experience emphasis; **ITIL 4 remains available**; the "Version" naming is deliberate | §1.4, §4.2 | ✅ | itil.com "New ITIL Explained", read 2026-12-27. Framework publisher. Direct quotation |
| 9 | ITIL (Version 5) release date, and the practice count | §4.2 | ⚠ | The publisher's page states **no** single release date; a vendor community post says January 2026 and a training provider lists April/May 2026 transitions. Practice count not stated anywhere read |
| 10 | **ISO/IEC 38500:2024**, Edition 3, published **2024-02-23**, 21 pages, CHF 155, JTC 1/SC 40; 2015 edition **withdrawn** | §5.1 | ✅ | iso.org/standard/81684 read 2026-12-27: edition, publication date, page count, price, lifecycle entry, committee |
| 11 | 38500:2024 moved **from six principles to eleven**, adopted the **ISO 37000** principles, aligned to ISO 37000's **three outcomes**, added **"engage stakeholders"** to the model, and reframed governance as exercised **throughout the organization** | §5.3 | ✅ | ISO/IEC JTC 1/SC 40 white paper "differences between ISO/IEC 38500:2015 and ISO/IEC 38500:2024", read 2026-12-27. Committee publication. Direct quotation |
| 12 | 38500:2015's six principles are **Responsibility, Strategy, Acquisition, Performance, Conformance, Human Behaviour** | §5.2 | ✅ | Preview pages of the 2015 standard (ANSI webstore preview; iTeh sample) showing "Principle 1: Responsibility … Principle 6: Human Behaviour"; plus a secondary summary listing the six. Standard text preview, not the full standard |
| 13 | The **names of the eleven principles** in the 2024 edition | §5.3 | ⚠ | The white paper's list is an image and was not extracted. Not inferred in this guide |
| 14 | **ISO/IEC TR 38502:2017** exists to provide a framework and model "to establish the boundaries and relationships between…" | §5.5, §11.3 | ✅ | iso.org/standard/74358, read 2026-12-27, abstract. Standard (Technical Report) |
| 15 | 38500 carries no certification scheme | §5.5 | ⚠ | No scheme found in this pass, and the abstract describes guiding principles rather than management-system requirements. Absence of evidence, flagged |
| 16 | **DORA Art. 5**: the management body shall **define, approve, oversee and be responsible for** arrangements; the nine sub-duties (a)–(i); Art. 5(3) named role or senior manager; Art. 5(4) continuing competence | §3.5, §6.1, §6.3 | ✅ | EUR-Lex CELEX:32022R2554 HTML read 2026-12-27; quoted exactly. Regulator |
| 17 | **DORA Art. 6(4)** requires a control function with independence and "segregation and independence of ICT risk management functions, control functions, and internal audit functions, according to the three lines of defence model, **or** an internal risk management and control model"; Art. 6(5) annual review; Art. 6(6) audit expertise and independence; Art. 6(7) formal follow-up | §6.2 | ✅ | Same EUR-Lex text, read 2026-12-27. Regulator. Direct quotation |
| 18 | DORA in application from **17 January 2025** | §6.1 | ⚠ | Repository ledger ([../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md)); corroborated by the cyber sibling's 2026-11-29 record (eiopa.europa.eu). Not re-read at eiopa this pass |
| 19 | **BCBS 239** published **09 January 2013**; Principle 1 (Governance); ¶28 board and senior management "review and approve" the group risk data aggregation and risk reporting framework and "ensure that adequate resources are deployed"; ¶27 data-quality risks and SLAs; ¶29(a) independent validation with specific IT, data and reporting expertise; ¶29(b) new initiatives | §6.4 | ✅ | bis.org publication page (date, status "Current") and the PDF itself, ¶¶26–29 read, 2026-12-27. Regulator/standard-setter. Direct quotation |
| 20 | **UK Corporate Governance Code 2024** published **22 January 2024**; applies FY beginning on/after **1 Jan 2025**; **Provision 29** from FY beginning on/after **1 Jan 2026**; Provision 29 asks boards to declare on the effectiveness of material internal controls; FRC Provision 29 mythbusters dated **29 Jan 2026**, **24 Jun 2026**, **23 Sep 2026 ("Focus on Cyber")** | §3.3, §6.7 | ✅ | frc.org.uk Code page, read 2026-12-27: publication date, application dates, Provision 29 description, document list with dates. Regulator/code |
| 21 | Cadbury Report (December 1992) established comply-or-explain | §3.3 | ⚠ | Widely documented; not re-read this pass |
| 22 | **SEC** release 33-11216, 88 FR 51896, published 4 Aug 2023, adopted 26 Jul 2023, **effective 5 Sep 2023**; **Item 106(c)** requires describing the board's oversight and management's role; compliance for annual reports with FY ending on/after **15 Dec 2023**; Item 1.05 from **18 Dec 2023** (SRCs **15 Jun 2024**); proposed **Item 407(j)** board cybersecurity expertise disclosure **not adopted** | §3.5, §6.7 | ✅ | Federal Register, 2023-16194, read 2026-12-27: dates, compliance table, and the sentence "we are not adopting the proposed requirement to disclose board cybersecurity expertise". Regulator. Direct quotation |
| 23 | **BPI/BITS** survey published **2 Feb 2026**, **n=25**: 64% formed/considering a technology committee; 94% standing committees of the board; 4–5 directors on average; ≥4 meetings/yr, many 5–6, most an additional annual meeting; 75–150 minutes; **44%** joint sessions; **80%** board education; reasons 81/56/38/31%; one risk-committee sub-committee; one two-director advisory group meeting quarterly; emphasis on a former CIO/CTO/cyber leader as chair or principal member | §3.2, §7.3, §7.4, §7.5 | ✅ | bpi.com article, read 2026-12-27. Industry-survey data from a member cohort — self-selected, concentrated, n=25. Not a random sample; the guide treats it as indicative of large-institution practice, not as a population estimate |
| 24 | Nolan and McFarlan, "Information Technology and the Board of Directors", HBR October 2005, 83(10), 96–106 | §7.4 (context) | ⚠ | hbr.org returned a technical-difficulty page this pass; the citation is confirmed by several independent bibliographic records and an hbr.org search hit. **Text not read**; no specific argument is attributed to it here |
| 25 | **Fama–Jensen** four-right decomposition (initiation/implementation = decision management; ratification/monitoring = decision control) | §1.1, §2.3 | ⚠ | Standard in the corporate-governance literature; the 1983 *Journal of Law and Economics* article was not read this pass. Used as a framework, not as a quotation |
| 26 | Jensen and Meckling, "Specific and General Knowledge, and Organizational Structure" (1992), in Werin & Wijkander (eds), *Contract Economics*; reprinted *JACF* 1995 | §2.4 | ✅ | Citation verified across several independent records including the Wiley JACF record (DOI 10.1111/j.1745-6622.1995.tb00283.x). **Archival citation verified; the argument is this guide's reading of it** |
| 27 | "Companies with effective IT governance have profits that are **20%** higher than other companies pursuing similar strategies" | §16 | ⚠ | Sentence appears in the indexed text of Weill & Ross, *IT Governance on One Page* (MIT Sloan WP 4517-04). The PDF would not render this pass; secondary citations drift to "at least 20%" and one blog to "25%". **Not used as a premise in this guide** |
| 28 | The sibling's IT governance section is **67 lines** in a **712-line** guide; `ISO/IEC 38500` appears **0** times in it_strategy, cyber frameworks, grc_in_banking and togaf; **COBIT 7** appears 12 times in the cyber guide only; **ITIL 5** appears 0 times in all four | §1.4, §5.1 | ✅ | Measured this pass: `wc -l`, line range 216–282, and string counts over the four files. Primary measurement |
| 29 | MAS **TRMG** published **18 January 2021**; covers board and senior-management ownership, risk appetite, three lines; binding notices **FSM-N05**, **FSM-N22**; sectoral TRM notices cancelled 10 May 2024 | §6.5 | ⚠ | Repository ledger ([../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) §4.2), itself verified from a MAS page extract; not re-extracted this pass. Ledger cross-reference |
| 30 | Cymbal Bank, its committee, its 214 exceptions, its 62%→96% coverage, its six refusals | §14 | Illustrative | Fictional. No real institution, figure, finding or regulator is described |
| 31 | **IT4IT** is The Open Group's reference architecture — "a standard of The Open Group", an "umbrella framework", "a flexible, value stream-based approach" aimed at "aligning the strategy and digital product delivery"; cited **0** times in the repository outside this guide | §4.7 | ✅ | opengroup.org/it4it read 2026-12-27 (quotations as shown); `grep -ril it4it` over 727 files. Version, date and structure not verified ⚠ |
| 32 | The four objections in §13, and their answers, are this guide's construction | §13 | Inference | No study pricing governance latency was found in this pass; the objections are printed as a competent adversary would put them, not as survey findings |
| 33 | Latency 41 days → 9 days (90th percentile) | §13.3, §14.4 | Illustrative | Fictional, as claim 30. No bank's measurement |

### 15.1 What the Audit Shows

**The verified core is version metadata, and it is recent enough that it constitutes the guide's finding.** Claims 1–5, 8, 10, 11, 16, 17, 19, 20 and 22 all come from a primary page or a statutory text read on one day, with dates attached. The single most consequential of them — COBIT 7's launch on 19 November 2026 — was published five weeks before this pass and is the reason the sibling's framework table is now wrong.

**The weakest claims are the ones a reader is most likely to treat as settled.** Fama–Jensen's four rights, the Cadbury lineage, and Nolan–McFarlan are all load-bearing in the prose and all ⚠. Two of the three were unavailable at source for mechanical reasons (a journal paywall, a site returning a technical error); one is so standard that it is usually cited without reading. A reader who is going to rest an argument on the four-rights decomposition should read the 1983 article; the framework here is robust to that reading, but the citation should carry the weight, not this guide.

**The statistic that circulates most is the one this guide refuses to use.** The "20% higher profits" figure (claim 27) is quotable, flattering to the discipline, and unstable across its own secondary literature — "20%", "at least 20%", "25%". It is not used as a premise anywhere in this guide. It appears only in this audit and in §16.

**The survey data is indicative, not representative.** Claim 23 is a large-institution, self-selected cohort of 25. Every use of it in §3, §7 and §14 is accordingly about *practice among large institutions that responded*, never about the population. The BPI authors say the same thing in their own introduction.

**The argumentative claims are marked.** The reserve-the-acceptance rule (§2.4), the arithmetic of §7.5, the four refusals story, the "refusal count is the best indicator" claim (§9.3) and the product-dependency argument (§4.6) are inferences. They are offered with mechanisms, not with data, and a reader who rejects a mechanism can say where.

---

## 16. What Could Not Be Verified

Nothing below is guessed. Each entry states what was sought, why it could not be read at a primary source in this pass, and what a reader should do before relying on the point.

### 16.1 What the Pass Could Not Reach

| Limitation | Consequence for this guide |
| --- | --- |
| **COBIT 7's framework content sits behind an access tier** | The counts (five domains, forty objectives), section list, assessment tiers, design changes and pricing are read from ISACA's public pages and press release. The **text** of the objectives, the design factor total, the EDM/APO/BAI/DSS/MEA codes and whether the forty objectives are the same forty could not be read without Premium Access. Claim 7 is flagged for exactly this |
| **The ISO/IEC 38500:2024 standard text is paywalled (CHF 155)** | Everything about the 2024 edition rests on ISO's catalogue page and the committee's own white paper. The eleven principle names (an image) and the full model diagram were not extracted |
| **hbr.org returned a technical-difficulty page** | Nolan–McFarlan (2005) is cited from independent bibliographic records only. No argument in this guide depends on its content |
| **The *IT Governance on One Page* PDF would not render (SSRN)** | The 20% figure is recorded as a claim with a drift problem, not adopted |
| **Financial Times / press coverage of COBIT 7 was not searched for** | This pass verified the launch at ISACA and in one ISACA-authored commentary (23 Dec 2026). Independent third-party reporting on COBIT 7 may exist and was not read |
| **itil.com states no release date** | ITIL (Version 5) is described as a phased release; a specific date is attributed only to third parties and flagged |
| **MAS and UK sources were partly carried on ledgers** | The TRMG content is the repository's verified ledger, not a fresh extract; the same applies to DORA's application date |

### 16.2 Specific Items Left Unverified

| Item | Status | What would settle it |
| --- | --- | --- |
| COBIT 7's domain codes (EDM/APO/BAI/DSS/MEA) | ⚠ — not enumerated on the page read | COBIT 7 Framework: Governance and Management Objectives (free tier), or the workbook |
| The number of COBIT 7 design factors after two additions | ⚠ — not stated | The Design Guide (Premium) or the press release's underlying materials |
| Whether COBIT 7's forty objectives are the same forty | ⚠ — counts verified, identities not | Same |
| Whether the COBIT 7 **Board-Level** assessment is usable without an assessor | ⚠ — no sample seen | Premium Access assessment package |
| Whether COBIT 2019 remains supported, and for how long | ⚠ — no statement found | ISACA support/transition statement; the Foundation certificate transition path |
| ITIL (Version 5) release date; module dates | ⚠ — third-party only | PeopleCert / itil.com release notice |
| ITIL (Version 5) practice count, and whether the 34 practices survive | ⚠ — not stated anywhere read | The Version 5 Foundation publication |
| The eleven ISO 37000 principles as applied in 38500:2024 | ⚠ — image on the white paper page | The standard, or ISO 37000 |
| Whether 38500:2024 retains a "human behaviour" principle under another name | ⚠ | Same |
| Whether ISO/IEC 38500 has any certification scheme | ⚠ — none found | ISO's catalogue and certification pages |
| The text of ISO/IEC TR 38502:2017 | ⚠ — abstract only | The Technical Report |
| Weill & Ross's 20% profit figure in its original context | ⚠ — indexed text only; secondary drift | The working paper PDF or the 2004 book, p. ~4 |
| Fama & Jensen's four-rights wording | ⚠ — not read at source | *Journal of Law and Economics* 26(2), 1983 |
| Whether any regulator mandates a technology committee | ⚠ — none found in the five regimes read | A European or US instrument not read this pass |
| Whether TOGAF 10 remains current at 27 Dec 2026 | ⚠ — sibling's record | opengroup.org |
| What a supervisor actually asks for in an information request, and how hard it presses for minutes | ⚠ — no supervisory correspondence, inspection finding or enforcement notice was read this pass | A published inspection finding or information-request template (MAS, ECB, EBA) |

### 16.3 The One Thing This Section Refuses to Do

It refuses to convert a **not verified** into a **false**, and an **absent from the sources** into **absent from the world**. The framework version churn in §1.4 is the case that matters: the absence of ISO/IEC 38500 from four guides is a measurement and a fair criticism of the estate; it is not evidence that the guides are wrong, because none of them claims to cover it. The distinction is the whole discipline of a claims audit, and a guide that treats its own reach as the world's boundary manufactures confidence out of search gaps.

---
## 17. The Glossary, the Cross-References and the Closing Summary

### 17.1 Glossary

| Term | Definition as used in this guide |
| --- | --- |
| **Decision right** | A recorded authority to take, or refuse, a named class of decision. Must name a role and a limit |
| **Decision management** | Initiation plus implementation of a decision — the executive's half (Fama–Jensen) |
| **Decision control** | Ratification plus monitoring — the governing body's half |
| **Ratification** | Approval, refusal or amendment of a reserved decision before execution |
| **Reservation** | A matter reserved to the board or a committee and therefore not delegated. The short list that makes the long schedule safe |
| **Delegation of authority (DoA)** | The schedule stating who may commit money, sign, accept risk, up to what limit, with what conditions and for how long |
| **Acceptance** | A decision to live with a known residual, by a named role, within a limit, with an expiry |
| **Exception** | A time-bounded, conditional departure from a standard, granted by the body that owns the standard |
| **Governance body** | A board, board committee or formally constituted sub-committee with delegated authority. A forum is not a governance body |
| **Framework** | A published reference structure describing what good looks like. Cannot decide or refuse |
| **Governance theatre** | Governance activity whose function is to produce a record of oversight rather than oversight |
| **Shadow IT** | Initiation and implementation without ratification — a ratification failure, not a control failure |
| **Orphan decision / system** | An item whose owner field names a system, a team, or nothing |
| **Appetite** | The level and type of risk the institution is willing to accept, in writing, approved by the board |
| **Tolerance** | The boundary on a specific appetite line, against which a residual is judged |
| **Accountable executive** | The named role holding the acceptance right below the board threshold. The DoA's answer to "who signed this" |
| **COBIT 7** | ISACA's framework, launched 19 November 2026; five domains, forty objectives, five sections, three assessment tiers |
| **ITIL (Version 5)** | The service and digital product management framework, in phased release through 2026, AI-native by design; ITIL 4 still available |
| **TOGAF** | The Open Group's architecture framework; TOGAF 10, ADM including Phase G (implementation governance) |
| **ISO/IEC 38500** | *Governance of IT for the organization*. 2024 edition (Edition 3, 23 February 2024) superseded the 2015 edition; principles moved from six to eleven; six framework elements including **Delegation** |
| **ISO 37000** | *Governance of organizations* — the parent standard whose principles and three outcomes 38500:2024 adopted |
| **ISO/IEC TR 38502:2017** | Technical Report providing a framework and model for the boundaries between governance and management of IT |
| **BCBS 239** | *Principles for effective risk data aggregation and risk reporting* (9 January 2013). Principle 1 makes the board approve the group framework |
| **DORA** | Regulation (EU) 2022/2554; Article 5 sets the management body's duties; Article 6(4) puts the three-lines segregation in the text |
| **Management body** | DORA's term for the body with ultimate responsibility for ICT risk — board or equivalent |
| **Comply or explain** | The code model: comply with the provision, or explain the departure. Cadbury lineage; UK Code 2024 |
| **Provision 29** | UK Code 2024 provision requiring a board declaration on the effectiveness of material internal controls; applies FY beginning on/after 1 January 2026 |
| **Item 106(c)** | SEC governance disclosure: describe the board's oversight of cybersecurity risk and management's role. Effective for FY ending on/after 15 December 2023 |
| **Three lines of defence** | The model named in DORA Article 6(4) — and the property (segregation, independence) the Article actually requires |
| **Design factor** | COBIT's parameter for tailoring a governance system; two were added in COBIT 7 |

### 17.2 Cross-References

All confirmed present on disk at the time of writing (27 December 2026).

| Guide | Owns | This guide's use of it |
| --- | --- | --- |
| [it_strategy_guide.md](it_strategy_guide.md) | §4: the Weill–Ross definition, COBIT 2019, ITIL 4, TOGAF 10, the five decisions, the six archetypes, the three mechanisms; §3 the operating models; §5 the portfolio | Cited throughout; never repeated. §4 of this guide is the currency update to §4 there |
| [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) | §2 three lines, §3 compliance function, §5–6 control design and RCSA, §7 third line, §8 issue management, §9 KRI framework, §10 GRC platform, §11 board reporting mechanics, §13 individual accountability | Referenced in §1.3, §3.3, §6.2, §8.3, §9.1, §9.4, §11.1 |
| [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) | §2–3 framework estate and crosswalk, §5 cyber appetite, §6 who signs a cyber acceptance, §7 what a board can govern, §8 evidence | Referenced in §1.3, §3.1, §3.4, §5.5, §8.2, §9.1, §11.1 |
| [architecture/enterprise_architecture_guide.md](architecture/enterprise_architecture_guide.md) · [architecture/togaf_guide.md](architecture/togaf_guide.md) · [architecture/why_tech_bypasses_togaf_guide.md](architecture/why_tech_bypasses_togaf_guide.md) | The architecture discipline, ADM, and the bypass failure | Referenced in §1.3, §2.3, §4.3 |
| [ai_llm/ai_governance_framework_guide.md](ai_llm/ai_governance_framework_guide.md) · [ai_llm/ai_adoption_strategies_guide.md](ai_llm/ai_adoption_strategies_guide.md) | AI governance frameworks and adoption models | Referenced in §4.1, §4.2, §7.1, §14.6 |
| [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) | Service management and operational support | Referenced in §1.3 for where ITIL lives |
| [data/data_governance_framework.md](data/data_governance_framework.md) · [api_governance_guide.md](api_governance_guide.md) · [audit_as_code_guide.md](audit_as_code_guide.md) · [finops_guide.md](finops_guide.md) | Data governance, API governance, evidence automation, cloud unit economics | Referenced in §1.3, §6.1 |
| [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) · [../banking/enterprise_risk_management_guide.md](../banking/enterprise_risk_management_guide.md) · [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) | Resilience, ERM, the Singapore instrument map | Referenced in §6.1, §6.5, §8.2 |
| [../management/business_case_development_guide.md](../management/business_case_development_guide.md) · [../management/directly_responsible_individual_guide.md](../management/directly_responsible_individual_guide.md) | Investment-case machinery; named accountability for outcomes | Referenced in §7.5; the DRI guide is the individual-accountability counterpart to §12 |

### 17.3 The Closing Summary

**One page.** IT governance is the recorded answer to four questions — who may decide, who must be told, who may refuse, who is answerable — and the audit test of the four: where is that written, in words a stranger could read. Everything else in the subject is machinery for producing, recording or testing those answers.

- **The frameworks moved and the estate did not notice.** COBIT 7 launched 19 November 2026, keeping five domains and forty objectives; ITIL is on "Version 5" in phased release; **ISO/IEC 38500:2024 has been the standard for boards since February 2024 and is cited nowhere in this repository.** Three of the four reference frameworks a board paper cites were superseded after the sibling's §4 was written.
- **The standard written for the board makes delegation a governance element.** 38500:2024's six framework elements — Direction, Capability, Policy, **Delegation**, Performance, Accountability — are the closest thing the discipline has to a board-level checklist, and Delegation is the element institutions cannot evidence because it requires an artefact rather than an assertion.
- **Regulators have moved from "oversee" to four verbs.** Approve (BCBS 239, 2013: the board approves the data framework), name and be trained (DORA Art. 5(3), 5(4)), and describe-and-declare (SEC Item 106(c); UK Provision 29 from 1 January 2026). The design freedom is untouched: no regulator in this pass mandates a committee, a framework or a standard.
- **The decision-rights matrix is necessary and insufficient.** It names archetypes, not roles, and classes, not nouns; it allocates no rights inside a decision (Fama–Jensen's four); it has no expiry, no record and no refusal. The four tests in §2.5 — granularity, separation, expiry, enforcement — are what make it auditable.
- **Delegate the choice; reserve the acceptance.** The one rule that resolves the cost of moving knowledge against the cost of moving the right. It is a single sentence in a delegation schedule with a figure in it, and it is the sentence that does the most work in any redesign.
- **Governance is defined by the refusal.** Count refusals per body per year and report the count upward. A body that has refused nothing in three years is either exceptionally well run or not deciding; the four questions in §3.4 are how a board tells which. Seven refusals are worth writing down (§12.2), and the seventh is the least intuitive: an unexercised reservation is not a control, it is an unowned decision.

**The final word.** The frameworks will keep arriving — COBIT 7 this November, ITIL 5 this year, whatever succeeds 38500:2024 on the committee's own review cycle. None of them will hold a decision right, none will refuse anything, and none will sign the schedule. A board that understands that has already done the difficult part, because the question it will then ask is not "which framework should we adopt" but the only one that matters: **who decides this, and where is that written?**

---

*End of guide. Re-check the framework versions on the same date you review the delegation schedule — and count the refusals.*
