# Cybersecurity Governance Frameworks: The Crosswalk Is the Programme

**The Framework Estate and the Decoder; What Each Framework Is Actually For (NIST CSF 2.0, ISO/IEC 27001:2022, CIS Controls v8, COBIT, SOC 2, the NIST Risk Management Framework, MITRE ATT&CK); Why the Crosswalk Is the Work and Exactly Where the Mapping Loses Information; the Policy Hierarchy and the Failure Built Into Each Layer; Cyber Risk Appetite From Platitude to Breach; First Line or Second Line and Who Signs a Risk Acceptance; What a Board Can Actually Govern; Control Libraries, Evidence and Audit as Code; Regulatory Obligation Mapping (MAS TRM, NIS2, DORA, PCI DSS); Metrics and KRIs; Framework Currency and Drift; Seven Failure Modes; the Cymbal Bank Worked Example; the Claims Audit; and What Could Not Be Verified - the Final Word: Frameworks Are Free, Governance Is the Crosswalk**

> **Author:** Jack Liu Shurui, Solution Architect
> **Series:** Technology Guides
> **Audience:** Solution architects, security architects, risk and control professionals, and the technology-governance staff who have to make several frameworks, several regulators and one control estate agree with each other - the people who write the mapping rather than the press release.
> **Repo:** https://github.com/jackliusr/research
> **Primary Sources (read this pass, 29 November 2026):** nist.gov for the **NIST Cybersecurity Framework 2.0**, released **26 February 2024**, six functions with **Govern** new ✅; csrc.nist.gov for **NIST SP 800-37 Rev. 2** (published December 2018, final 20 December 2018) ✅ and **NIST SP 800-53 Rev. 5** (published September 2020, includes updates as of 10 December 2020; **Release 5.2.0 issued 27 August 2025**) ✅, including that page's own warning that relationship tables and crosswalks are not one-to-one and that relationship analysis can be subjective ✅; isaca.org, whose COBIT resource page now presents **COBIT 7** with **five domains and forty objectives** ✅ (no publication date on the page read - see section 11 and section 15); aicpa-cima.com for the **2017 Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality and Privacy (With Revised Points of Focus - 2022)**, established by the AICPA's Assurance Services Executive Committee ✅; cisecurity.org for **CIS Controls v8** and the current **v8.1** ✅; digital-strategy.ec.europa.eu for **Directive (EU) 2022/2555 (NIS2)** - in force January 2023, transposition deadline **17 October 2024**, NIS1 repealed from 18 October 2024, medium and large entities across 18 critical sectors ✅; eiopa.europa.eu for **DORA, Regulation (EU) 2022/2554**, in application from **17 January 2025**, covering 20 types of financial entity ✅; pcisecuritystandards.org for the PCI DSS v4.x line ✅ (exact current point release not stated on the page read); and the repository's own verified ledgers for **ISO/IEC 27001:2022 (93 Annex A controls in four themes)** and the **MAS Technology Risk Management Guidelines, published 18 January 2021**, with notices **FSM-N05** and **FSM-N22** ⚠-cross-reference.
> **Last Updated:** November 2026

*The dedicated deep-dive on cybersecurity governance frameworks as a governed estate rather than a reading list. The guide's subject is not any single framework - it is the machinery that makes several of them, and several regulators, resolve to one set of controls that somebody owns and can evidence. It covers what each framework is actually for and which question it answers; why the crosswalk between them is lossy and where exactly the loss occurs; the policy hierarchy and the characteristic failure of each layer; cyber risk appetite as the thing that makes a framework rankable; the first-line versus second-line question and who signs a risk acceptance; what a board can govern; the control library, the evidence problem and audit as code; regulatory obligation mapping across MAS TRM, NIS2, DORA and PCI DSS; metrics and KRIs for the framework estate itself; currency and drift; seven failure modes; a worked example at Cymbal Bank; and an honest ledger of what this pass could not verify. It deliberately does **not** re-derive the frameworks map it sits beside: that map is 41 lines in a 670-line sibling guide, and this guide's first job is to say so out loud.*

**Series / boundary:** the neighbouring guides own the material this guide consumes, and the division of labour is stated once, here, and honoured throughout. [Cybersecurity](cybersecurity_guide.md) owns **the frameworks map itself** - its section 6 spans the NIST CSF 2.0, ISO/IEC 27001:2022, CIS Controls v8 and MITRE ATT&CK in 41 lines, and its own 6.1 heading concedes the boundary as "the map, not the territory"; this guide cross-references section 6 rather than re-deriving those four, and its contribution is COBIT, SOC 2, the NIST RMF, and the governance argument that a map cannot carry. [Governance, Risk and Compliance (GRC) in Banking](../banking/grc_in_banking_guide.md) owns **the operating model** - the three lines as a working relationship, the compliance function, regulatory change, control design, RCSA and the assurance map, the third line, issue management, the KRI framework, the GRC platform and board reporting (its sections 5, 6, 9 and 11 are cross-referenced by name); it contains no cybersecurity framework at all. [Enterprise Risk Management](../banking/enterprise_risk_management_guide.md) owns **COSO ERM 2004/2017, ISO 31000:2009/2018, the risk taxonomy, the risk process and risk appetite** (section 6); this guide takes the appetite vocabulary from it and does not re-derive COSO. [Audit as Code](../technology/audit_as_code_guide.md) owns **evidence management** (section 8); this guide argues about what evidence failure does to governance and cross-references the mechanics. [Operational Resilience Framework](../banking/operational_resilience_framework_guide.md) owns **the DORA and MAS resilience frame**, important business services and impact tolerances (sections 2 and 5). [MAS Regulations and Guidelines](../banking/mas_regulations_guidelines_guide.md) owns **the Singapore instrument map** - TRMG, FSM-N05, FSM-N22, the notice families and the cancellation history (sections 3 and 4). [Security-by-Design](../technology/security_by_design_guide.md) owns **building security in** and holds the verified ISO/IEC 27001 ledger record (sections 6 and 8). [Data Governance](../technology/data_governance_guide.md) owns **the ownership, quality and lineage model** that any control library ultimately rests on. [Vendor Management](../management/vendor_management_guide.md) owns **third-party assessment and the assurance a supplier can hand you** - which is where most SOC 2 reports in a bank actually come from.

**Scope note on verification.** Every framework fact below carries a mark and a date. ✅ means verified this pass at the issuing body's own page (or in the repository's verified ledger, named as such); ⚠ means plausible, widely documented, and **not** primary-verified in this pass; ❌ means contradicted. The guide states no control total, no clause count, no certification count, no audit cost, no percentage and no benchmark that it did not read at a primary source, and where a figure would be needed to make a point it says that the figure is not stated here. There is exactly one institution in any worked example - Cymbal Bank - and it is fictional and illustrative. No real bank appears in an example, no vendor is ranked, and no framework is called best: a framework cannot be best in the absence of the question it is being asked to answer, which is the whole argument.

### Reading paths

- **Solution and security architects** - section 1 (decoder and boundary), section 2 (what each framework is for), section 3 (the crosswalk and its loss), section 8 (libraries and evidence), section 11 (drift), section 13 (the worked example).
- **Risk and control professionals** - section 3, section 4 (the hierarchy), section 5 (appetite), section 7 (reporting), section 10 (KRIs), section 12 (failure modes).
- **CISOs and heads of technology risk** - section 5, section 6 (the line question and who signs), section 7, section 10, section 11, section 13.
- **Auditors and assurance staff** - section 3 (where mapping is lossy), section 8 (evidence as the failure point), section 9 (obligations), section 14 (the claims audit as a worked verification).
- **General readers** - section 1, section 2, section 13, section 16.

---

## Table of Contents

1. [The Overview, the Decoder, the Measured Gap and the Thesis](#1-the-overview-the-decoder-the-measured-gap-and-the-thesis)
   - 1.1 [The Short Answer, and the Thesis in One Line](#11-the-short-answer-and-the-thesis-in-one-line)
   - 1.2 [The Decoder - Ten Terms This Guide Will Not Use Loosely](#12-the-decoder--ten-terms-this-guide-will-not-use-loosely)
   - 1.3 [The Measured Gap - 41 Lines in a 670-Line Guide](#13-the-measured-gap--41-lines-in-a-670-line-guide)
   - 1.4 [The Concession, Printed Before the Argument](#14-the-concession-printed-before-the-argument)
   - 1.5 [The Boundary Against the Neighbouring Guides](#15-the-boundary-against-the-neighbouring-guides)
2. [The Frameworks, and What Each Is Actually For](#2-the-frameworks-and-what-each-is-actually-for)
   - 2.1 [Seven Documents, Seven Different Questions](#21-seven-documents-seven-different-questions)
   - 2.2 [The Four the Sibling Owns - Cross-Referenced, Not Re-Derived](#22-the-four-the-sibling-owns--cross-referenced-not-re-derived)
   - 2.3 [COBIT - the IT-Governance Axis, Absent From Both Neighbours](#23-cobit--the-it-governance-axis-absent-from-both-neighbours)
   - 2.4 [SOC 2 - an Assurance Report, Not a Framework You Adopt](#24-soc-2--an-assurance-report-not-a-framework-you-adopt)
   - 2.5 [The NIST RMF - the Process, and the Named Person at the End of It](#25-the-nist-rmf--the-process-and-the-named-person-at-the-end-of-it)
   - 2.6 [MITRE ATT&CK - Not a Governance Framework, and Saying So](#26-mitre-attck--not-a-governance-framework-and-saying-so)
   - 2.7 [The Axis Table](#27-the-axis-table)
3. [The Crosswalk Is the Work](#3-the-crosswalk-is-the-work)
   - 3.1 [One Library, Many Views](#31-one-library-many-views)
   - 3.2 [Where the Mapping Loses Information - Three Exact Places](#32-where-the-mapping-loses-information--three-exact-places)
   - 3.3 [The Direction Rule and the Confidence Tag](#33-the-direction-rule-and-the-confidence-tag)
   - 3.4 [The Decay Table - Every Publisher Moves on Its Own Cycle](#34-the-decay-table--every-publisher-moves-on-its-own-cycle)
4. [The Policy Hierarchy and the Failure Built Into Each Layer](#4-the-policy-hierarchy-and-the-failure-built-into-each-layer)
5. [Cyber Risk Appetite: From Platitude to a Statement That Can Be Breached](#5-cyber-risk-appetite-from-platitude-to-a-statement-that-can-be-breached)
6. [First Line or Second Line: Where Security Sits, and Who Signs](#6-first-line-or-second-line-where-security-sits-and-who-signs)
7. [Board and Committee Reporting: What a Board Can Actually Govern](#7-board-and-committee-reporting-what-a-board-can-actually-govern)
8. [Control Libraries, Evidence, and Audit as Code](#8-control-libraries-evidence-and-audit-as-code)
9. [Regulatory Obligation Mapping: Many Regimes, One Control Set](#9-regulatory-obligation-mapping-many-regimes-one-control-set)
10. [Metrics and KRIs for the Framework Estate](#10-metrics-and-kris-for-the-framework-estate)
11. [Framework Currency and Drift](#11-framework-currency-and-drift)
12. [The Failure Modes: Symptom, Cause, Guardrail](#12-the-failure-modes-symptom-cause-guardrail)
13. [The Cymbal Bank Worked Example](#13-the-cymbal-bank-worked-example)
14. [The Claims Audit](#14-the-claims-audit)
15. [What Could Not Be Verified](#15-what-could-not-be-verified)
16. [The Glossary, the Cross-References and the Closing Summary](#16-the-glossary-the-cross-references-and-the-closing-summary)

---

## 1. The Overview, the Decoder, the Measured Gap and the Thesis

### 1.1 The Short Answer, and the Thesis in One Line

A governance framework is a document. A governed framework estate is a system: a control library that exists once, a crosswalk that maps it outward to every framework and every obligation that applies, an owner for each mapping, and an evidence trail that makes each control provable over a period rather than on a day.

Almost every organisation that says it has "adopted" several frameworks has done the first thing and not the second. The frameworks were free; the wallcharts were free; the mapping was the only part that cost anything, and the mapping is the part that did not get funded.

The thesis of this guide is one line:

> **frameworks are free and largely interchangeable; governance is the crosswalk - and an organisation that cannot maintain the mapping has not adopted a framework, it has collected one.**

Three claims sit inside that sentence and each is argued separately. *Frameworks are free* - all seven documents in section 2 are downloadable at no charge, and the marginal cost of adding the eighth is a licence to read, not a programme. *Largely interchangeable* - not because they say the same thing, but because they answer different questions about the same estate, so substitution within a question is cheap and translation between questions is where the labour is (section 2.7, section 3). *Governance is the crosswalk* - because a framework on its own tells you nothing about your organisation; the value appears only when an element of the framework resolves to a control you own, in a system you can point at, with evidence you can retrieve, and a person who answers for it.

The fourth clause carries the sting. *Collected, not adopted* is a diagnosable condition, and section 12 gives it a symptom, a cause and a guardrail. The short form: if you cannot produce, for a randomly chosen element of a framework you claim to follow, the control that satisfies it, the owner of that control, the last piece of evidence it produced and the date the mapping was reviewed - you have a library of documents and no governance.

### 1.2 The Decoder - Ten Terms This Guide Will Not Use Loosely

The vocabulary of this field is badly overloaded: "framework" means at least four different things in common use, "standard" means both a mandatory rule and a voluntary specification, and "control" is used for a document, a device, a team and an intention. The decoder fixes the sense in which this guide uses each term.

| Term | What it means here | The trap it invites |
|---|---|---|
| **Framework** | A structured set of outcomes, objectives or requirements, organised so an organisation can describe and assess its posture against them. It says what should be true, not what you must do | Treating a framework as a requirement. It is a reference model until somebody - a regulator, a customer, a board - makes it binding |
| **Standard** | A document that states requirements with a defined scope and usually a conformity route: certification (ISO/IEC 27001), validation (PCI DSS), or examination (SOC 2). "Shall", not "should" | Confusing a standard with the certificate. The certificate attests that a system exists, not that the estate is secure |
| **Control** | A measure that modifies the likelihood or impact of a risk. An action or a mechanism, never a document or an intention | Counting policies as controls, which inflates the library and empties it at the same time |
| **Control library** | The institution's own catalogue of controls as testable objects: identifier, statement, owner, frequency, population, evidence, test procedure, obligations satisfied | Building the library as a copy of a framework's clause list. Then the library is a second framework, not a library |
| **Crosswalk** | The maintained mapping between the library and each framework element, and between the library and each regulatory obligation, with an owner, a confidence and a review date | Treating the crosswalk as a one-off spreadsheet produced for an audit. A crosswalk without a review date is a historical document |
| **Policy** | A statement of intent and mandatory requirements at the highest level, approved by the board or its delegate, binding on the institution | A policy that cannot be tested, because it states an attitude rather than a requirement (section 4) |
| **Risk appetite** | The amount and type of risk the organisation is willing to pursue or retain, expressed so that a breach is identifiable (ISO Guide 73 and FSB usage, held by the ERM guide; see section 5) | An appetite that nobody can breach is a slogan with a font |
| **Assurance** | Independent evidence and challenge directed at somebody else's accountability - the product of the second and third lines (GRC guide, section 16 glossary) | Assurance that the assurer also performs. The control and its test must not share an owner |
| **First line** | The function that owns and runs the risk, including the controls that manage it | Calling security "first line" while giving it no engineering capacity inside delivery (section 6) |
| **Second line** | The independent oversight function that sets the framework, monitors, advises and challenges, and does not own the business's risk | A second line that builds the controls it later assures, which is the self-review problem in a different costume |

Three further terms recur and are defined once: **attestation** (a named person's signed declaration that a defined state is true at a stated date), **evidence** (the artefact that lets a third party conclude a control operated, for a defined population, over a defined period), and **materiality** (the threshold above which an item must reach a committee). The glossary in section 16 carries the full set.

### 1.3 The Measured Gap - 41 Lines in a 670-Line Guide

This guide exists because of a measurement, taken by the parent of this pass on 29 November 2026, and the measurement is the opening justification rather than a rhetorical flourish.

[Cybersecurity](cybersecurity_guide.md) is **670 lines**. Its section 6, "The Frameworks Map", spans **exactly lines 392 to 432 - 41 lines** - and covers six sub-sections: 6.1 "Why Frameworks - the Map, Not the Territory", 6.2 the NIST CSF 2.0, 6.3 ISO/IEC 27001:2022, 6.4 the CIS Controls v8, 6.5 MITRE ATT&CK, and 6.6 the map table. Its own 6.1 heading concedes the boundary in five words: *the map, not the territory*. That concession is honest and it is the reason this guide is not a duplicate - a 41-line map cannot carry the crosswalk, the policy hierarchy, the appetite translation, the evidence model or the regulatory overlay, and it does not claim to.

The counts inside the three neighbouring guides make the gap precise. These are string counts over the files as they stood on 29 November 2026, not judgements.

| Guide | Lines | NIST CSF or "Cybersecurity Framework" | ISO 27001 | CIS Controls | MITRE ATT&CK | COBIT | SOC 2 | NIST RMF or SP 800-37 |
|---|---|---|---|---|---|---|---|---|
| technology/cybersecurity_guide.md | 670 | 16 | 10 | 16 | 17 | **0** | **0** | **0** |
| banking/grc_in_banking_guide.md | 967 | **0** | **0** | **0** | **0** | 5 | **0** | **0** |
| banking/enterprise_risk_management_guide.md | 725 | **0** | 2 | **0** | **0** | **0** | **0** | **0** |

The two further counts matter for the boundary argument: the cyber guide uses "risk appetite" 8 times and "three lines" 15 times, which is to say it gestures at governance without owning it, while the GRC guide - 967 lines on the operating model - contains no NIST CSF, no ISO/IEC 27001, no CIS Controls, no ATT&CK and no SOC 2 at all.

Four conclusions follow, and they are the guide's premise rather than its finding:

1. **COBIT is absent from both.** The cyber guide does not mention it once. The GRC guide mentions it five times, but as the enterprise-IT governance anchor in a framework list - not as a cybersecurity framework, and not with its structure described.
2. **SOC 2 is absent from the framework map entirely** - zero mentions in all three guides. This is a striking omission for a banking estate, because SOC 2 is the report a bank is most often *asked for* by a counterparty and most often *receives* from a supplier.
3. **The NIST Risk Management Framework is untested there** - zero mentions of "NIST RMF" or "SP 800-37" across all three. The process that ends in a named authorising official, which is the closest thing in the standards world to the risk-acceptance signature this guide cares about, appears nowhere.
4. **The neighbouring guides own the operating model but not the frameworks.** GRC owns the three lines, the control library, the assurance map, the KRI framework and the board pack. ERM owns COSO, ISO 31000, the taxonomy and the appetite. Neither owns the question this guide asks: how do seven frameworks and four regulators resolve to one control set, and who maintains the resolution.

The gap is therefore not a shortage of words about frameworks. It is the absence of the connective tissue between the frameworks and the operating model - and connective tissue is exactly what a 41-line map cannot supply.

### 1.4 The Concession, Printed Before the Argument

The thesis says frameworks are "largely interchangeable". That word is doing precise work and it would be dishonest to let it stand unqualified, so the qualification goes here, before the argument rather than in a footnote after it.

**The choice of framework is not always voluntary, and where it is not voluntary it is not interchangeable at all.**

- **PCI DSS is mandatory if you handle card data.** The Council's own page states the position without ambiguity: the standard's intended audience is "entities that store, process, or transmit cardholder data and/or sensitive authentication data or could impact the security of the cardholder data environment", and whether an entity must validate compliance is decided by the payment brands, acquirers and other compliance programmes - not by the entity's preference ✅ (pcisecuritystandards.org, read 29 November 2026). An acquirer can require it as a condition of doing business. There is no substitution available.
- **NIS2 applies by sector and jurisdiction.** Directive (EU) 2022/2555 covers 18 critical sectors and, as a rule, medium-sized and large entities within them, with Member States transposing it into national law by 17 October 2024 ✅ (European Commission, read 29 November 2026). An entity in scope does not choose whether to be governed by it, and the national transposition means the applicable text varies by Member State.
- **A regulator can impose a framework by name.** Supervisory practice across jurisdictions includes requiring an institution to adopt a named framework, or the parent group's framework, or a specified standard as a condition of a licence, an approval or the closure of a finding. Where that happens, the framework has stopped being voluntary and the institution's preference is irrelevant.

So the claim is narrowed to what it can defend, and the narrowed claim is the one the guide actually argues:

> **Among *voluntary* frameworks - the ones an organisation picks because it wants a structure, not because somebody will examine it - the choice is close to interchangeable, and the mapping work is where the value and the cost both sit. Where a framework is mandated, the mapping work does not disappear; it becomes the only way to satisfy the mandate without running a second, parallel control estate.**

That last clause is the practical point. A mandated framework does not remove the crosswalk problem - it sharpens it, because now the mapping has a deadline, an examiner and a consequence. The bank that treats PCI DSS as a separate universe from its ISO/IEC 27001 estate ends up with two control libraries, two evidence trails and one very tired team.

### 1.5 The Boundary Against the Neighbouring Guides

The neighbouring guides own adjacent territory, and the boundary is stated here once and then honoured; section 16 repeats it as a cross-reference list with the specific sections named. Nine of them are the guides this one was written beside; four more touch the same territory from adjacent angles and are listed with them, because a reader who follows a cross-reference should find the guide named on both ends.

| Neighbour | What it owns | What this guide does instead |
|---|---|---|
| [Cybersecurity](cybersecurity_guide.md) | The frameworks map (section 6, 41 lines), the threat landscape, security operations, the security organisation, the domains map | Cross-references section 6 for CSF, ISO/IEC 27001, CIS and ATT&CK; contributes COBIT, SOC 2, the RMF and the governance argument |
| [GRC in Banking](../banking/grc_in_banking_guide.md) | The operating model: three lines as a working relationship, compliance function, regulatory change, control design, RCSA and assurance map, third line, issues, KRI framework (section 9), GRC platform, board reporting (section 11) | Supplies the framework-to-operating-model join the GRC guide does not attempt; takes the KRI and board-pack disciplines by reference |
| [Enterprise Risk Management](../banking/enterprise_risk_management_guide.md) | COSO ERM 2004/2017, ISO 31000, risk taxonomy, risk governance, risk appetite (section 6), the risk process, ICAAP and BCBS 239 | Takes the appetite vocabulary (capacity, appetite, tolerance, limits) by reference and translates it into cyber terms |
| [Audit as Code](../technology/audit_as_code_guide.md) | Evidence management (section 8): automated collection, immutable storage, hashing, packaging for auditors | Argues the governance consequence of evidence failure; does not re-derive the mechanics |
| [Operational Resilience Framework](../banking/operational_resilience_framework_guide.md) | The DORA and MAS resilience frame, important business services, impact tolerances, third-party resilience, testing | Names DORA as an obligation source in section 9; leaves the resilience machinery where it lives |
| [MAS Regulations and Guidelines](../banking/mas_regulations_guidelines_guide.md) | The Singapore instrument map: statutes, notices, guidelines, TRMG, FSM-N05, FSM-N22, the cancellation history | Uses the TRM Guidelines as one obligation source among several, at the granularity the mapping argument needs |
| [Security-by-Design](../technology/security_by_design_guide.md) | Building security in: threat modelling, design principles, secure coding, testing, DevSecOps, the verified ISO 27001 ledger record (sections 6 and 8) | Treats design-time discipline as the source of controls the library catalogues, not as a subject of its own |
| [Data Governance](../technology/data_governance_guide.md) | Ownership, quality, lineage and the metadata model | Relies on it: a control library is a metadata problem wearing a compliance hat (section 8.4) |
| [Vendor Management](../management/vendor_management_guide.md) | Third-party assessment, the assurance a supplier can provide, exit | Explains why the SOC 2 report in that folder is a period report and what a bank may and may not conclude from it (section 2.4) |
| [InfoSec Release Readiness](../technology/infosec_release_readiness_guide.md) | The release gate: the evidence set, the go/no-go decision, risk acceptance and exceptions, gate theatre, the metrics that tell you whether a gate is real (sections 4, 5, 8, 11, 12) | Treats the gate as one of the places where library evidence is produced and where a risk acceptance is signed; does not re-derive the gate design |
| [Zero Trust Network Architecture](../technology/zero_trust_network_architecture_guide.md) | NIST SP 800-207, the pillars, the reference architecture, the vendor landscape, the implementation path (sections 3 to 7) | Treats a zero-trust programme as a set of control claims that must resolve to library entries with owners and evidence - an architecture, not a governance framework |
| [Agentic GRC](../banking/agentic_grc_guide.md) | The agent estate, the autonomy question, the control framework adapted for non-deterministic actors, the evidence and audit trail for agent actions (sections 5, 8, 9) | Notes that an agent population adds a register and a non-deterministic evidence class to the library, and that the crosswalk must say which controls an agent may operate |
| [Data Compliance Frameworks](../technology/data/data_compliance_frameworks.md) | The data-protection regime family: the framework-by-framework deep dive, cross-border transfer, common obligations across regimes, the comparison matrix (sections 2 and 5) | Uses it as proof that "many regimes, one control set" is already the repository's settled position, and keeps the data-protection regimes out of section 9 rather than half-covering them |

One overlap is worth naming before a reader finds it and suspects concealment. The [GRC guide](../banking/grc_in_banking_guide.md) owns the control library as an operating artefact (its section 5), and this guide also discusses the control library (section 8). The division: the GRC guide owns how a control is designed, tested and assured inside the operating model; this guide owns why the library is the only object that can carry several frameworks and several regulators at once, and what its entries must contain for a crosswalk to be possible at all. Same artefact, two questions.

---
## 2. The Frameworks, and What Each Is Actually For

### 2.1 Seven Documents, Seven Different Questions

The seven documents that matter to a bank's cybersecurity governance are routinely listed as if they were alternatives on a menu. They are not. Each answers a different question, and the question is the only thing that tells you when the document is the right tool and when it is the wrong one.

| Framework or standard | The question it answers | Verified |
|---|---|---|
| **NIST CSF 2.0** | What outcomes should a cybersecurity programme achieve, and how do we describe our posture in a vocabulary a board can hold? | ✅ nist.gov, 26 February 2024 |
| **ISO/IEC 27001:2022** | Is there a management system that sets objectives, assesses risk, treats it, checks itself and improves - and will a third party certify that it exists? | ⚠ structure held in the repository ledger; iso.org did not render this pass |
| **CIS Controls v8 / v8.1** | In what order should a resource-constrained team implement controls, and what does "we have done the essentials" mean? | ✅ cisecurity.org, this pass (v8.1 current); counts via the sibling guide |
| **COBIT** | Who decides about enterprise IT, who is accountable, and is the governance of IT producing value and managing risk? | ✅ isaca.org, this pass (COBIT 7, five domains, forty objectives) |
| **SOC 2 (2017 TSC)** | Will an independent practitioner give our customer or supplier an opinion that our controls were suitably designed and operated over a period? | ✅ aicpa-cima.com, this pass (five categories); Type I/II detail ⚠ |
| **NIST RMF (SP 800-37 Rev. 2)** | What is the process by which a system is authorised to operate, and which named person accepted the residual risk? | ✅ csrc.nist.gov, December 2018 |
| **MITRE ATT&CK** | What do adversaries actually do, and does our detection and testing cover those behaviours? | ✅ via the sibling's ledger (cybersecurity_guide.md section 6.5) |

The table is the guide's first substantive claim in miniature: nothing in the right-hand column overlaps with anything else in it. Two frameworks do not compete unless they answer the same question, and almost none of these do.

### 2.2 The Four the Sibling Owns - Cross-Referenced, Not Re-Derived

[Cybersecurity](cybersecurity_guide.md) section 6 covers the NIST CSF 2.0, ISO/IEC 27001:2022, CIS Controls v8 and MITRE ATT&CK in 41 lines, and this guide does not re-derive them. What follows is the minimum needed to make the governance argument, with the sibling's sections named so a reader can go to the source of the detail.

**NIST CSF 2.0 - the outcome axis.** Released **26 February 2024**, organised around **six functions**: Identify, Protect, Detect, Respond, Recover, and the newly added **Govern** ✅ (nist.gov news release, read 29 November 2026; cross-ref cybersecurity_guide.md section 6.2). Three properties matter for governance rather than for posture. First, the framework's scope was deliberately widened: NIST describes 2.0 as "designed for all audiences, industry sectors and organization types", not only critical infrastructure. Second, Govern is a first-class function, which means the framework now has a place to put the thing this guide is about - NIST describes the governance component as encompassing "how organizations make and carry out informed decisions on cybersecurity strategy", with cybersecurity treated as "a major source of enterprise risk that senior leaders should consider alongside others such as finance and reputation" ✅. Third, and least remarked: NIST ships a **searchable catalog of informative references** that cross-references CSF guidance to "more than 50 other cybersecurity documents" ✅. NIST itself publishes a crosswalk, at scale, because a framework without one is a vocabulary with no connection to anybody's controls.

**ISO/IEC 27001:2022 - the management-system axis.** The certifiable information security management system: the machinery of context, leadership, planning, support, operation, performance evaluation and improvement, wrapped around an Annex A control set that the repository's sibling guides record as **93 controls in four themes** (organisational, people, physical, technological) ⚠ - the 93/4 figure is the sibling's verified record, cross-referenced here, because iso.org did not render for this pass (section 15, item 1). The point that matters for this guide is not the count but the artefact the standard forces into existence: a **Statement of Applicability**, in which the organisation lists each Annex A control, says whether it applies, and gives its justification ⚠ (documented practice; the clause text was not read this pass). That document is a crosswalk with a reasons column, required by the standard itself. ISO/IEC 27001 is therefore the one framework in the set that already asks for the work this guide says is the work - and the one whose certificate is most often obtained without the work being done properly.

**CIS Controls v8 / v8.1 - the implementation-priority axis.** **18 controls**, organised into **three implementation groups** ✅ (verified live in the sibling's pass; cybersecurity_guide.md section 6.4), with **v8.1** the current release ✅ (cisecurity.org, read 29 November 2026, which also confirms the v8.1 emphasis on hybrid and fully cloud environments and on supply-chain security). The design principles are verified in the Council's own words: **offense informs defense** (controls "selected, dropped, and prioritized based on data and on specific knowledge of attacker behavior"), **focus** (avoid adding "good things to do"), **feasible** ("specific and practical to implement"), **measurable**, and **align** - the last explicitly described as creating "peaceful co-existence" with other governance, regulatory and process schemes, and pointing to existing independent standards including NIST, CSA, SAFECode, MITRE ATT&CK and OWASP ✅. That fifth principle is the Council admitting, in its own design document, that the value of a control list depends on its mapping to everything else.

**MITRE ATT&CK - the adversary axis.** Covered in section 2.6 below, because the interesting governance question about ATT&CK is not what it contains but what it is not.

### 2.3 COBIT - the IT-Governance Axis, Absent From Both Neighbours

COBIT is the framework neither neighbouring guide carries. The cyber guide does not mention it; the GRC guide mentions it five times and describes it, accurately, as the framework for the governance and management of enterprise IT, but does not describe its structure. So this section states what it is, carefully, because the issuing body's own page has moved.

**What the issuing body currently presents.** ISACA's COBIT resource page, read on **29 November 2026**, presents **COBIT 7** as "the latest evolution of ISACA's globally recognized enterprise IT governance framework", built as a digital platform rather than a document, with **five essential sections**: Introduction and Methodology; Framework: Governance and Management Objectives; Design Guide; Implementation Guide; and Governance Assessment and Performance Management Guide ✅. Under the framework section the page states: "Explore the **five domains and forty objectives** that form the COBIT governance system" ✅. The page carries **no publication date** for COBIT 7, and this guide therefore does not state one (section 15, item 2).

**What that means for the edition question.** The repository's GRC guide records COBIT 2019 as the edition it references, flagged [verify] precisely because a definitive current-edition statement was not extracted at the time (GRC guide, section 16.1). This pass resolves the *direction* of that flag without resolving the *date*: the issuing body's page now presents COBIT 7, so a guide that says "COBIT 2019 is current" is at best unverified and at worst stale. What the page still states, and what the 2019 edition also documented, is the structural frame - **five domains and forty governance and management objectives**. Whether COBIT 7 renames, adds to or regroups those objectives is not stated on the page read, and this guide does not assume it either way. The domain codes widely used with COBIT 2019 (**EDM** for evaluate, direct and monitor; **APO** for align, plan and organise; **BAI** for build, acquire and implement; **DSS** for deliver, service and support; **MEA** for monitor, evaluate and assess) are ⚠ - documented across the literature and consistent with the page, but **not enumerated on the page read this pass**, and not asserted here as COBIT 7's own domain names.

**What COBIT is actually for.** COBIT is the layer above controls. Where the CSF asks "what outcomes should the programme achieve" and ISO/IEC 27001 asks "is there a management system", COBIT asks whether there is a **decision system** for enterprise IT at all: who is accountable for what, how value from technology is determined and measured, how performance is assessed, how resources are optimised, and how IT risk is governed rather than merely managed. Its unit is the governance or management objective, not the control, and its output is an assessment of governance capability rather than a certificate of conformity.

That is precisely why its absence from both neighbours matters. A bank can hold a large control library, pass an ISO audit, produce a CSF heat map, and still have no answer to "who decided that this system would be built this way, and who is accountable for that decision". The control estate does not contain that answer. The governance layer does, and COBIT is the only document in the set that asks for it.

**The honest caveat.** COBIT is the heaviest of the seven in proportion to what a mid-sized institution can use, it is a commercial publication rather than a free download, and its assessment machinery is easy to buy and hard to operate. Its value here is conceptual as much as practical: it names the governance questions that a control library cannot answer, and a reader who takes only that from it has taken the most useful part.

### 2.4 SOC 2 - an Assurance Report, Not a Framework You Adopt

SOC 2 is the framework-map omission that hurts a bank most in practice, and it is also the most commonly misunderstood of the seven.

**What is verified.** The AICPA's **2017 Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality and Privacy (With Revised Points of Focus - 2022)** presents "control criteria established by the AICPA's Assurance Services Executive Committee (ASEC) for use in attestation or consulting engagements to evaluate and report on controls over the security, availability, processing integrity, confidentiality, or privacy of information and systems used to provide products or services" ✅ (aicpa-cima.com resource page, read 29 November 2026). Five categories, then: **Security**, **Availability**, **Processing Integrity**, **Confidentiality**, **Privacy**. Security is the category present in every SOC 2 engagement; the other four are added when they are in scope for the engagement ⚠ (documented practice; the criterion-level text sits behind the AICPA's download and was not read this pass).

**Type I versus Type II.** A **Type I** report addresses the fairness of the description of the system and the **suitability of the design** of controls at a **specified date**. A **Type II** report additionally addresses **operating effectiveness** of those controls **throughout a period** ⚠ (documented practice; the definitional text was not read at a primary source this pass - see section 15, item 4). The distinction is the single most consequential thing about SOC 2 for governance, and section 3.2 shows why: it changes what a mapping to a SOC 2 criterion can possibly mean.

**What SOC 2 is for.** It is the report a service organisation gives its user entities so that those user entities can place some reliance on the service organisation's controls. In a bank, SOC 2 appears in two directions and readers routinely conflate them:

- **Inbound** - the bank receives a supplier's SOC 2 Type II and reads it as third-party assurance. What it may conclude is bounded: the report covers the controls the service organisation defined in its system description, for the period stated, examined against the criteria in scope. It says nothing about controls the bank itself must operate (**complementary user entity controls** are typically carved out and listed precisely so the user entity cannot pretend they are covered ⚠ documented practice), and a Type II with an unqualified opinion over a period ending eleven months ago is a historical document.
- **Outbound** - the bank's own platform business is asked by a corporate customer for a SOC 2 Type II. The bank does not "adopt SOC 2" in the way it adopts a framework; it defines a system, maps its controls to the criteria, operates them for a period, and is examined.

**Why it is not a framework you adopt.** There is no maturity model, no implementation order, no governance objectives, and no scope statement about an organisation. It is a **criteria set plus an examination regime**. An organisation that says "we are SOC 2 compliant" is saying something slightly incoherent: compliance is not the object; an opinion about a described system over a period is. The correct sentence is "we hold a SOC 2 Type II report covering this system, for this period, with these criteria in scope, and here are the exceptions".

### 2.5 The NIST RMF - the Process, and the Named Person at the End of It

**Verified**: **NIST SP 800-37 Rev. 2**, *Risk Management Framework for Information Systems and Organizations: A System Life Cycle Approach for Security and Privacy*, **published December 2018**, final dated **20 December 2018** ✅ (csrc.nist.gov, read 29 November 2026). The publication's own abstract describes a "disciplined, structured, and flexible process for managing security and privacy risk that includes information security categorization; control selection, implementation, and assessment; system and common control authorizations; and continuous monitoring", and states that it "establishes responsibility and accountability for the controls implemented within an organization's information systems" ✅. The keywords include **authorizing official**, **authorization to operate**, **control baseline**, **continuous monitoring** and **ongoing authorization** ✅.

**The process.** The RMF is conventionally described in seven steps - prepare, categorize, select, implement, assess, authorize, monitor - and the abstract substantiates every one of them in substance, including the prepare activities ✅ (the exact seven-step labels are ⚠ as a labelling convention, not as content).

**Why it belongs in a governance guide.** The RMF's contribution to this argument is not its control catalogue - that is SP 800-53, a separate document - but its **decision structure**. The framework ends in an **authorization decision** taken by a named **authorizing official**, who accepts the residual risk of operating the system on the evidence assembled. That is the same structural idea the release-readiness guide argues for at the release boundary and that this guide argues for at the framework boundary: **the process produces evidence, the evidence informs a decision, and the decision is taken by a person who can be asked why**. A framework does not accept risk. A committee does not accept risk. A named human being does.

**The catalogue underneath it.** **NIST SP 800-53 Rev. 5** is *Security and Privacy Controls for Information Systems and Organizations*, **published September 2020** with updates as of **10 December 2020** ✅ (csrc.nist.gov, read 29 November 2026). Two facts from that page matter here and neither is a count. First, the catalogue is maintained: a **Release 5.2.0** was issued on **27 August 2025**, adding new controls and control enhancements and revising others ✅ - which is exactly the drift problem of section 11, on the fastest-moving document in the set. Second, and more important, the page carries NIST's own caution about mapping: mappings and crosswalks "provide a general indication" of coverage, and "**Do not assume equivalency based solely on relationship tables; mappings and crosswalks are not always one-to-one and relationship analysis can be subjective**" ✅. That sentence, from the issuing body of the most-mapped control catalogue in existence, is the best available authority for section 3's central claim.

### 2.6 MITRE ATT&CK - Not a Governance Framework, and Saying So

ATT&CK appears in every list of "frameworks" and belongs in none of them as a governance instrument. It is an adversary-behaviour knowledge base: **tactics** (the adversary's objective at a stage), **techniques and sub-techniques** (how the objective is pursued), **groups** (who), and **software** (what) ✅ (via the sibling's verified ledger; cybersecurity_guide.md section 6.5). Its home discipline is detection engineering, threat hunting, red-team emulation and purple-team gap reporting.

Why it is not a governance framework, stated plainly:

- It contains **no governance objectives** - nothing about accountability, decision rights, value or performance.
- It contains **no control requirements** - it describes behaviour to be defended against, not measures to defend with. The mapping from technique to control is a judgement made by the defender.
- It contains **no assurance criteria and no scope statement** about an organisation, so nothing can be certified, validated or examined against it.
- Its unit is the technique, which is a property of the attacker, not of the institution. An institution cannot "comply" with a description of its adversary.

Used well, ATT&CK does one thing no other document in the set does: it lets an institution test whether the controls it claims are real against the behaviours it fears. A detection-coverage map written in technique identifiers is not governance, but it is an unusually honest form of evidence about whether a control library's claims about detection survive contact with an adversary. That is its place - in section 8's evidence discussion, not in section 9's obligation mapping.

### 2.7 The Axis Table

| Framework or standard | Axis | Question it answers | What it cannot tell you | Verified at / date |
|---|---|---|---|---|
| **NIST CSF 2.0** | Outcome | What should the programme achieve, in a vocabulary the board can hold? | Which controls to implement, in what order, or whether they work | ✅ nist.gov, 26 Feb 2024 |
| **ISO/IEC 27001:2022** | Management system | Does a certifiable system exist that plans, checks and improves? | Whether the estate is secure; certification is of the system | ⚠ 93/4 via sibling; iso.org unreadable this pass |
| **CIS Controls v8.1** | Implementation priority | What do we do first, and what is "the essentials"? | Whether the essentials are sufficient for this threat model | ✅ cisecurity.org, 29 Nov 2026 |
| **COBIT 7** | IT governance | Who decides, who is accountable, and is IT governed at all? | Nothing about technical control content | ✅ isaca.org, 29 Nov 2026 (no date on page) |
| **SOC 2 (2017 TSC)** | Assurance | Will a practitioner opine on design and operating effectiveness over a period? | Whether the criteria chosen were the right ones for the risk | ✅ aicpa-cima.com, 29 Nov 2026 |
| **NIST RMF (SP 800-37r2)** | Process | How is a system authorised, and who accepted the residual risk? | Whether the control baseline chosen was adequate | ✅ csrc.nist.gov, Dec 2018 |
| **MITRE ATT&CK** | Adversary behaviour | What does the attacker do, and do we detect it? | Anything about governance, requirements or assurance | ✅ via sibling ledger |

**The interchangeability claim, made precise.** Substitution *within* an axis is nearly free. If an institution wants a prioritised control list, CIS Controls is one choice among several and swapping it for another costs a mapping exercise and nothing else. If it wants an outcome vocabulary, the CSF is one choice and the replacement cost is the same. Substitution *across* axes is not free at all, because the axes are not alternatives - they are dimensions, and translating between dimensions is the labour this guide is about. "Frameworks are largely interchangeable" therefore means: no axis is mandatory, every axis has substitutes, and the cost of changing your mind about a framework is small compared with the cost of maintaining the connections between the frameworks you kept.

---

## 3. The Crosswalk Is the Work

### 3.1 One Library, Many Views

The organising idea is simple and it is routinely inverted in practice. There is **one control library**; each framework is a **view** of it; each regulator is another view. The library is the asset. The frameworks are lenses, and a lens has no content of its own.

The inversion happens because frameworks arrive first. An organisation buys or downloads a framework, builds a spreadsheet whose rows are the framework's clauses, fills in "compliant / partially / not yet", and calls that the control library. It is not a library - it is a **second copy of the framework**, and the moment a second framework arrives the organisation has two spreadsheets whose rows cannot be joined, and a mapping exercise begins between two documents neither of which describes the institution.

A control library that can carry several frameworks looks different. Each entry carries, at minimum:

| Field | Why it exists | What goes wrong without it |
|---|---|---|
| **Control identifier and statement** | The stable name, so mappings survive rewording | Frameworks' clause numbers become the identifiers, and every framework revision renames everything |
| **Owner** | A named role, not a team | An orphan control: tested by whoever runs the test, fixed by nobody (section 12, failure 5) |
| **Frequency and trigger** | Continuous, daily, per-change, annual | The control is assumed to run "always" and is tested once |
| **Population** | The complete set of instances the control should have applied to | No sample can be drawn, so completeness cannot be shown, so the evidence proves nothing |
| **Evidence artefact and location** | What the control produces and where it is retrievable from | Evidence exists in a system that has already rotated it away (section 8) |
| **Test procedure** | How a second party would independently conclude it worked | Testing becomes an interview, and an interview is a recollection |
| **Framework mappings** | Each element of each framework this control supports, with confidence | The mapping lives in somebody's head, or in a spreadsheet with no owner |
| **Obligation mappings** | Each regulatory obligation it contributes to | The regulator's question is answered by rebuilding the analysis each time |

Eight fields, and only the last two are about frameworks at all. That proportion is the argument: six-eighths of the library is about the institution, and the frameworks are the thin layer on top. An organisation that builds the library from the framework downwards has built the thin layer and skipped the substance.

### 3.2 Where the Mapping Loses Information - Three Exact Places

A crosswalk is not a translation; it is a **lossy projection**, and the honest thing is to say where the loss occurs rather than to present a matrix of green ticks. Three losses matter enough to name.

**Loss 1 - a CSF outcome does not decompose into one ISO control, and sometimes not into any control.** A CSF subcategory is an outcome statement at programme level. Take the identity-and-access family of outcomes in the Protect function: "identities and credentials are issued, managed, verified, revoked and audited" is one outcome, and satisfying it takes several Annex A controls (access provisioning, privileged access, authentication, logging), plus something that is not a control at all: a **joiner-mover-leaver process** with approvals, a ticket trail and a review cadence. The process is where the risk actually lives, and processes do not appear in control libraries unless somebody deliberately puts them there. The mapping therefore runs one outcome to *n* controls plus *m* processes, and any single arrow drawn from the outcome to one control is a fiction of convenience.

The consequence for governance is direct: a crosswalk that shows one-to-one coverage overstates readiness, because the gaps between the controls - the handoffs, the timing, the approval - are exactly where control failures occur, and those gaps have no row in the matrix.

**Loss 2 - a CIS safeguard satisfies only part of an ISO Annex A theme.** The two documents are built at different granularities. An Annex A control is a broad requirement covering an outcome across the estate; a CIS safeguard is a specific, practical, measurable action. The implication runs one way only:

- A safeguard implemented well is **partial evidence** that the corresponding Annex A control is satisfied - partial because the Annex A control usually has dimensions (policy, ownership, review, exception handling) that a technical safeguard does not touch.
- An Annex A control satisfied is **no evidence at all** that any particular safeguard is implemented, because the control can be satisfied by a different mechanism entirely.

A crosswalk that treats the relationship as bidirectional will report full coverage from a technical implementation and will be wrong in the direction that flatters the institution. The fix is not a better matrix; it is a **direction on the arrow** and a **confidence tag**, which is section 3.3.

**Loss 3 - SOC 2 criteria are about evidence over a period, not control presence.** This is the category error, and it is the one that costs banks money. A SOC 2 Type II opinion addresses whether controls operated effectively **throughout a period**. A mapping that says "control X satisfies criterion Y" answers a design question at a moment. Two consequences:

- A control that exists and is mapped can still fail a Type II, because the failure mode is inconsistency across the period - the control ran in ten of twelve months, or ran but with an exception population nobody documented.
- The criteria set includes **governance, risk-assessment, monitoring and vendor-management criteria** that no technical control satisfies at all. A bank mapping its technical estate to SOC 2 will find a set of criteria with no rows pointing at them, and the correct response is to add governance controls to the library, not to leave the rows blank.

There is a fourth loss worth one sentence, because it is where the regulatory mapping in section 9 does its work: **an obligation written in a regulator's language does not map mechanically to a control**, because the obligation carries a scope test (does it apply to this entity, this service, this jurisdiction) and an intent that requires interpretation. The interpretation is an opinion, it should be recorded as one, and it should have a name against it.

### 3.3 The Direction Rule and the Confidence Tag

Two disciplines make a crosswalk maintainable, and both are cheap.

**The direction rule.** Build the library from the institution outward and map **obligation to control**, never **control to obligation as the primary direction**. The reason is combinatorial: a bank has one control estate and many obligation sources, and many obligations are satisfied by the same control. Mapping outward from the control means re-deriving the analysis for every new regime; mapping inward from each obligation means the control estate is analysed once and each new regime adds arrows rather than a parallel structure. Where a control satisfies nothing in any framework or obligation, that is a finding - either the control is unnecessary or its requirement is undocumented (section 4).

**The confidence tag.** Every arrow carries one of four values, and the register is only useful if the tags are used honestly:

| Tag | Meaning | What a reader may conclude |
|---|---|---|
| **Direct** | The control's statement and the framework element address the same thing at the same granularity | The control can be cited as evidence for the element without further argument |
| **Partial** | The control addresses a stated part of the element | Coverage is real but incomplete; the remaining part needs another control or a documented acceptance |
| **Inferred** | The connection is a professional judgement, not a textual correspondence | Treat as an argument, not a fact; the inference should be recorded with its reasoning |
| **Not applicable** | The element does not apply, with a stated reason | The justification is the evidence; an unjustified "N/A" is a gap wearing a label |

The tag matters because it converts an unarguable matrix into a reviewable one. A reviewer cannot challenge "we are compliant with PR.AA"; a reviewer can challenge "this arrow is tagged direct, and I think it is inferred, because the control does not cover the review cadence".

**And the authority for all of this.** NIST's SP 800-53 page, discussing its own published mappings to the CSF, the Privacy Framework and ISO/IEC 27001:2022, states that such mappings "provide a general indication" of coverage, that they are "not always one-to-one", and that "relationship analysis can be subjective" ✅ (csrc.nist.gov, read 29 November 2026). If the issuing body of the catalogue cannot claim equivalence from its own crosswalk, no bank should claim it from its own spreadsheet.

### 3.4 The Decay Table - Every Publisher Moves on Its Own Cycle

A crosswalk is not built once. Every document in section 2 revises on its own schedule, under its own governance, for its own reasons, and each revision invalidates some arrows. The table below records the movement this pass could verify, and it is the factual basis for section 11.

| Document | Movement verified this pass | Verified at |
|---|---|---|
| **NIST CSF** | 2.0 released 26 February 2024, adding Govern as a sixth function and widening scope beyond critical infrastructure | ✅ nist.gov, read 29 Nov 2026 |
| **NIST SP 800-53** | Rev. 5 published September 2020, updated 10 December 2020; **Release 5.2.0 on 27 August 2025** adding controls SA-24, SA-15(13), SI-02(07) and revising others | ✅ csrc.nist.gov, read 29 Nov 2026 |
| **COBIT** | Issuing body's page now presents **COBIT 7** with five domains and forty objectives; no publication date on the page | ✅ isaca.org, read 29 Nov 2026 |
| **SOC 2 TSC** | Criteria set is the **2017 TSC**, with **Revised Points of Focus - 2022** already incorporated into the title of the current resource | ✅ aicpa-cima.com, read 29 Nov 2026 |
| **ISO/IEC 27001** | Edition is **2022**; the ISO catalogue also lists an **Amendment 1:2024**, whose text was not read this pass | ⚠ search-index entry at iso.org; page would not render |
| **CIS Controls** | v8 superseded in practice by **v8.1**, which the Council's own page presents as the version to download | ✅ cisecurity.org, read 29 Nov 2026 |
| **NIS2** | In force January 2023; transposition deadline 17 October 2024; **targeted amendments proposed by the Commission on 20 January 2026** | ✅ European Commission, read 29 Nov 2026 |
| **DORA** | Regulation (EU) 2022/2554, in application from **17 January 2025**; a stack of level-2 instruments in force or in progress | ✅ EIOPA, read 29 Nov 2026 |

Read the table as a rate, not as a list. Seven of the eight rows record a change at or after 2022, and four record a change at or after 2024. An institution maintaining arrows between all of these has a mapping whose inputs changed, on average, more than once a year per document - and each change requires somebody to ask, element by element, whether the arrow still points at the right control. That question is the whole maintenance burden, and it is a question no tool answers on its own.

---
## 4. The Policy Hierarchy and the Failure Built Into Each Layer

### 4.1 Five Layers and One Direction of Authority

Every governance framework assumes a document hierarchy, and almost every institution has one. The hierarchy is not bureaucracy; it is the mechanism by which an intention at board level becomes a testable action at operator level, and by which an operator's failure can be traced back to the intention it violated.

| Layer | The question it answers | Typical owner | How it is tested | The failure built into it |
|---|---|---|---|---|
| **Policy** | What does the institution require, and why? | Board or its delegate | Through the standards and controls beneath it; a policy is never tested directly | A policy that cannot be tested because it states an attitude |
| **Standard** | What specifically must be true, measurably? | CISO or domain owner | By inspection against a defined population | A standard that names a product |
| **Procedure** | Who does what, in what order, with what record? | Process owner | By observation of the performer and the record produced | A procedure nobody performs |
| **Guideline** | What is recommended where judgement applies? | Domain expert | Not tested; it is advice | A guideline treated as mandatory |
| **Control** | What mechanism produces the required state and its evidence? | Named control owner | By test of design and operating effectiveness | A control with no owner |

Authority runs **downward**: a standard may not contradict its policy, a procedure may not contradict its standard. Traceability runs **upward**: every control traces to a standard, every standard to a policy, every policy to an obligation or an appetite statement. The two directions are not symmetric and both are necessary. When authority runs downward but traceability does not run upward, the institution has rules that nobody can explain - and rules nobody can explain are the first ones abandoned under pressure.

A control that traces to nothing is a finding in itself. Either it is unnecessary (in which case it costs money and produces noise) or the requirement it serves is undocumented (in which case the institution is relying on a control it has not decided to require, which means the next reorganisation can remove it without anyone noticing).

### 4.2 The Policy That Cannot Be Tested

The characteristic failure of the policy layer is the statement of attitude in the grammatical form of a requirement.

"Information shall be protected in accordance with its classification." "Access shall be appropriate to business need." "The institution takes information security seriously." Each of these is defensible as a preamble and useless as a policy, because none of them yields a **population**. A test needs a set of things to test: which information, classified by whom, protected how, checked when. The sentence does not tell you, so the test becomes a conversation about whether the institution seems to care, and a conversation is not a control.

The diagnostic is one question: **can a population be drawn from this sentence?** If not, the sentence is a preamble and should be labelled one. The remedy is not to make the policy technical - a policy that descends to configuration detail has stopped being a policy and become a standard in the wrong document. The remedy is to make the policy state a **testable requirement at the level it operates**, and to push the measurability down to the standard where it belongs: "information is classified before storage, using the classification scheme in the data governance standard, and controls are applied per the classification matrix" is a policy statement that can be traced and tested through the layers beneath it.

There is a second-order cost that is rarely counted. An untestable policy teaches the organisation that policy compliance is a matter of opinion, and once that lesson lands, the genuinely testable policies are read the same way. The untestable policy does not fail on its own; it degrades the credibility of the layer.

### 4.3 The Standard That Names a Product

A standard exists to constrain a choice: "administrative access requires multi-factor authentication", "endpoint detection must be present on all servers and report to a central console within a stated interval". The moment the standard names a product - "all endpoints shall run Vendor X" - three things happen, none of them good.

First, the requirement is converted into a **procurement decision**, and the institution loses the ability to change its mind about the product without amending its standard. Second, the control library inherits a dependency on a **contract**: when the product is replaced, the control statement is false until somebody edits it, and the edit is a governance act that nobody scheduled. Third, and most corrosive, the standard stops describing a property of the estate and starts describing a line item on an invoice, which means the estate can be compliant with the standard and unprotected by it - the product is installed, the licence is current, and the coverage is eighty per cent of the servers because the rest were built after the rollout and nobody checked.

The remedy is a naming discipline: standards name **properties and outcomes**, with a product reference permitted only as an approved implementation note, dated, owned, and explicitly replaceable. Where a regulator or a customer genuinely requires a named product or a named certification, that is an obligation and belongs in the obligation register (section 9), not in the standard's requirement text.

### 4.4 The Procedure Nobody Performs

A procedure is the only layer that describes what actually happens, and it fails in a specific and detectable way: it is written by the person who designed the process rather than the person who performs it, and the two have never watched each other work.

The symptom is a documented procedure that is complete, sensible and unused. The real procedure lives in a queue, a runbook, a chat channel and one experienced person's memory. The documented version is opened twice a year: once to train a new joiner, and once to show an auditor.

The test is cheap and rarely performed: **ask the person who does the work to walk through the documented steps and mark every point where they deviate.** Every deviation is one of two things, and both are findings. Either the procedure is wrong (the designer did not know the work) or the control is being bypassed (the performer cannot follow it and has invented a path). A procedure with a dozen deviations is not a procedure; it is a description of a process that no longer exists, retained because deleting it would require explaining why it was never true.

The governance consequence is larger than it looks. A procedure that nobody performs produces **no evidence**, and a control that depends on it therefore fails the first time it is tested against a real population - which is why the failure is often discovered during an audit rather than before it, and why the audit finding says "control not operating" when the truth is "control never existed as documented".

### 4.5 The Guideline Treated as Mandatory, and Its Inverse

The guideline is the layer where judgement is allowed, and it is the layer most often abused in both directions.

**Treated as mandatory** is the common abuse, and it happens because guidelines are written by the same people who write standards and read the same way. A control test that scores a team as non-compliant against a "should" has enforced advice without authority: the team has no sanction to appeal, no budget line for the recommendation, and no way to know which parts of the document were optional. The damage is twofold. The immediate finding is unfair. The durable damage is that the organisation learns the hierarchy is arbitrary, and a workforce that believes "should" and "shall" are decorative will treat the genuinely mandatory layers the same way - which is a far more expensive problem than the original finding.

**The inverse** is rarer and worse: a mandatory rule buried in a guideline. "Staff should avoid storing cardholder data on local drives" is, in most card-handling institutions, a prohibition with a real risk behind it, written in the mood of a suggestion and filed in the document nobody tests. It is unenforceable (no sanction basis), invisible to the control library (guidelines are not mapped), and it produces a genuine exposure with no control, no evidence and no owner.

The discipline is mechanical rather than cultural: **the modal verb must match the document class**, with "shall" confined to policy and standard, "should" to guideline, and any "must not" in a guideline promoted immediately to a standard or deleted. A periodic scan for modal-verb mismatches is a cheap and revealing control in its own right.

### 4.6 The Control With No Owner

The last failure is the one that makes all the others durable. A control with no owner is tested by whoever runs the test, remediated by nobody, and retired by nobody. It survives because removing it would require somebody to decide, and nobody has the authority to decide about a control nobody owns.

The symptoms compound predictably. The assurance function starts performing the control instead of testing it - because somebody has to, and the tester is the only person who looks at it - which destroys the independence of the test and converts the second line into an operator. The control's failures are attributed to the control ("the backup test keeps failing") rather than to a person, so nothing changes. And the control appears in every framework mapping, giving the crosswalk the appearance of coverage in an area where nobody is actually responsible.

Ownership means a **named role** - not "IT", not "the security team", not a shared mailbox - and it means the owner can answer three questions: what population does this control cover, where is its evidence, and when did you last look at it. A control whose owner cannot answer the third question is unowned in everything but the register.

### 4.7 The Hierarchy Table

| Symptom | Layer | What it looks like | The one-question diagnostic | The guardrail |
|---|---|---|---|---|
| Cannot draw a population | Policy | Attitude in requirement grammar | "Which things, tested how often?" | Policy states requirement at its own level; measurability delegated to the standard |
| Names a product | Standard | Requirement becomes a line item | "If we replaced the product tomorrow, would this sentence still be true?" | Properties not products; product references live in dated implementation notes |
| Nobody performs it | Procedure | Complete, sensible, unused | "Show me where you deviate from this document" | Procedure written with the performer, reviewed against observation |
| Enforced without authority | Guideline | Non-compliance findings against advice | "What sanction does this document carry?" | Modal verb matches document class; periodic mismatch scan |
| Mandatory but filed as advice | Guideline | A prohibition in a "should" | "Where is the prohibition written as a requirement?" | Promote to standard or delete |
| No named owner | Control | Tested by assurance, fixed by nobody | "Who answers for this control, by name?" | Owner field mandatory; orphan report reviewed quarterly |

---

## 5. Cyber Risk Appetite: From Platitude to a Statement That Can Be Breached

### 5.1 The Vocabulary Is Already Owned

[Enterprise Risk Management](../banking/enterprise_risk_management_guide.md) section 6 owns the appetite vocabulary and this guide does not re-derive COSO or re-argue it. What is taken by reference: **risk capacity** (the maximum the institution could assume given its resources), **risk appetite** (the amount and type it is willing to assume to achieve its strategy), **risk tolerance** (the readiness to bear risk after treatment), and **risk limits** (the binding operational thresholds) - nested **capacity > appetite > tolerance > limits**; the **risk appetite statement** as the board-approved written expression; and the observation that a **RAG** presentation without calibrated bands and a defined response per level is decoration rather than monitoring (ERM guide, sections 6.2 to 6.4, which also flags RAG as industry convention rather than a framework component).

What this section adds is the cyber-specific problem: appetite in credit or liquidity risk has a natural unit, and cyber risk does not.

### 5.2 Why Cyber Appetite Is Harder Than the Framework Suggests

Four properties make cyber risk resistant to the standard appetite treatment, and each one explains a failure mode of cyber appetite statements in practice.

**It is not additive.** Two medium cyber exposures in different systems do not sum to a large one; they may be perfectly correlated (the same identity provider, the same cloud region, the same vendor) or entirely independent. A limit structured like a credit concentration limit - a percentage of something - is expressing an intuition about additivity that does not hold.

**It has no natural unit.** Loss frequency and severity are estimated, not observed, and the tail is where the risk lives. An appetite expressed as an expected loss is an appetite for the middle of a distribution nobody can calibrate.

**It is correlated with everything.** Cyber risk is a vector by which credit risk, liquidity risk, conduct risk and reputational risk all arrive. An appetite that treats it as a separate family misses that it is also a transmission mechanism for the others.

**It moves faster than the reporting cycle.** A credit appetite can be monitored monthly because the portfolio moves monthly. An exposure created by a configuration change exists within minutes of the change, and a quarterly indicator on it is a lagging indicator wearing a leading indicator's label (GRC guide, section 9.3, makes the same point about frequency matching).

### 5.3 The Platitude and the Test That Separates It From a Statement

"We take security seriously." "Security is a top priority." "We have a low tolerance for cyber risk." Each of these is unfalsifiable: no state of the world can breach it, so no decision can be driven by it, so it is not an appetite. It is a sentiment with a signature block.

The test is a single question, asked of any candidate statement:

> **What condition would breach this, who must be told, and by when?**

Three parts, and all three are required. If the condition cannot be named, the statement is a platitude. If the person who must be told cannot be named, the statement has no escalation path and therefore no consequence. If the time is not stated, the statement cannot be distinguished from a good intention discovered at the annual review.

A breachable statement has a form: **subject + measurable condition + boundary + consequence**.

> "No internet-facing system may carry a critical-severity vulnerability beyond the remediation window set in the vulnerability management standard. Any instance beyond the window is a breach: the system owner is named in the exception register, the CISO reports the population to the technology risk committee at its next meeting, and the exposure is carried as an accepted risk with an expiry until remediated."

Note what the template does **not** contain: a number of days. The remediation window is a bank-specific decision that depends on the estate, the threat model and the regulator's expectations, and this guide does not state one, because a plausible-looking number in a governance guide becomes a benchmark in somebody's slide deck within a month. What the template supplies is the **structure** that makes whatever number the institution chooses enforceable.

### 5.4 Three Registers, Because One Will Not Hold

A cyber appetite that is expressed only in metrics is unenforceable at the edges, and one expressed only in prohibitions is unmeasurable in the middle. A workable statement uses three registers at once.

| Register | Form | Example shape (no figures asserted) | What it governs |
|---|---|---|---|
| **Prohibition** | A state that must never exist | "No production system with an unowned privileged account" | The floor; breaches are binary and reportable |
| **Threshold** | A metric with a boundary tied to a tolerance band | "Critical vulnerability exposure beyond the standard's window", "exception ageing beyond the approved term" | The trajectory; breaches are graded and trended |
| **Commitment** | A process the institution promises to operate | "Every material change is assessed against the control library before release", "Every framework revision is impact-assessed within a stated period" | The machinery; breaches are process failures rather than outcomes |

The third register is the one most often omitted and the one this guide most cares about, because it is where the crosswalk lives. An institution with no appetite commitment about maintaining its mappings has an appetite for collecting frameworks (section 12, failure 1) whether it intends to or not.

### 5.5 The Appetite's Real Function in the Framework Estate

Here is the argument that connects this section to the thesis. **Every framework states its elements as though they mattered equally.** The CSF does not say that identity matters more than awareness; ISO/IEC 27001 does not rank its Annex A themes; CIS Controls ranks by attack prevalence but not by this institution's exposure. A framework is, by construction, undirected.

The appetite is the only instrument that directs it. It says which outcomes the institution will not trade, which thresholds it will not cross, and which commitments it will not defer - and therefore which parts of the crosswalk get attention when attention is scarce, which is always.

That produces a design requirement that is easy to state and rarely met: **the appetite must be expressible against the control library**. If the library cannot report the population, the exposure and the trend for each appetite statement, then the appetite is not operational, and the KRI set (section 10) is the join between the two. An appetite statement with no corresponding library query is a sentence the board approved and the institution cannot measure - which is a more comfortable failure than an untestable policy and a more expensive one, because it is the sentence the board will rely on.

---

## 6. First Line or Second Line: Where Security Sits, and Who Signs

### 6.1 The Question, Stated Properly

The question is not "should security report to the CIO or the CRO". That is org-chart trivia with a real answer that depends on the institution. The question is: **which of the three functions - owning, overseeing, assuring - does the security organisation perform for a given control, and is the same organisation doing two of them?**

The [GRC guide](../banking/grc_in_banking_guide.md) owns the three-lines model as a working relationship (sections 2 and 5) and this guide does not re-explain it. What it takes from that model is the one property that cannot be traded away: **the function that owns a control must not be the function that assures it.** Everything else about the placement of security is negotiable; that is not.

### 6.2 The Position

This guide takes a position, because a guide that lists trade-offs without choosing is a reading list rather than an argument.

> **Security engineering belongs in the first line, inside delivery. Control ownership belongs with the business process that the control protects. The framework, the appetite translation, the assurance and the challenge belong in the second line. The risk acceptance signature belongs to the accountable business executive - not to the CISO.**

Four claims, and each has a reason that is about the crosswalk rather than about org design.

**Engineering in the first line, because controls designed by the people who will be tested on them are designed to be testable.** A control authored by an oversight function is authored against an idealised process; a control authored by the team that runs the pipeline is authored against the pipeline, with its evidence already in mind. The difference shows up two years later, in whether the control's evidence exists for the population or only for the sample somebody assembled.

**Ownership with the business, because the crosswalk needs an owner inside the delivery organisation.** Change happens in the first line. A control library maintained entirely by a second-line team is maintained by people who learn about change after it ships, which means every mapping is a reconstruction. This is the single strongest practical argument for first-line engineering: the mapping decays at the rate of unreported change, and only the first line knows what changed.

**Assurance in the second line, because a function that builds a control cannot independently conclude that it works.** This is the non-negotiable. The failure it prevents is the self-review problem, and it appears in a specific institutional form: the security team builds the control, tests the control, reports that the control works, and is believed because it is the security team.

**The signature with the accountable executive, because an acceptance signed by somebody who cannot fund the fix transfers nothing.** If the CISO signs the acceptance of a risk in a system owned by the payments division, the CISO has recorded an opinion. The person who could have stopped the change, or paid for the control, has signed nothing - and when the risk crystallises, the institution discovers that the accountability was held by somebody with no authority over the thing that failed.

### 6.3 The Trade-Offs, Stated Honestly

The position has real costs, and the honest version of the argument names them.

**The costs of first-line engineering.** Fragmentation: each team solves locally, and the estate accumulates four ways to do secrets management. Skills dilution: security depth is hard to build inside a delivery team whose engineers rotate. Authority mismatch: the CISO accountable for the estate may have no line authority over the engineers who build it, which is a governance gap disguised as an operating model. And the classic: "security is everyone's job" becomes "security is nobody's job" once it is distributed without a centre that sets the standard and measures it.

**The costs of second-line security.** The review queue: security becomes a gate that delivery routes around, with the approval as the product rather than the control. Design authority exercised by people who do not operate: the reviewer cannot see the failure mode because they have never run the system. Risk acceptance migrating upward by default: because the security team is the only party that looked, it becomes the party that signs, and the business learns that security owns the risk. And the deepest one: the first line stops thinking about security at all, because there is a function for that.

**The hybrid that fails silently.** Security sits in the second line organisationally but is asked to deliver first-line engineering - build the platform, run the tooling, operate the monitoring - and then also assure it. This is the most common arrangement in mid-sized institutions and it is the worst of the three, because it looks like the position argued above (security is close to the technology) while violating the one property that matters (the builder is the assurer). The symptom is a security function whose assurance reports are always clean and whose incidents are always surprising.

### 6.4 The Model Table

| Model | Designs | Operates | Assures | Signs the acceptance | Characteristic failure |
|---|---|---|---|---|---|
| **Security in the first line (this guide's position)** | Delivery teams with security engineering embedded | Delivery teams | Second line, independent | Accountable business executive | Fragmentation and skills dilution; needs a centre that sets standards |
| **Security in the second line** | Security function | Business, on security's design | Security function | Security function, by default | Review queue; security owns a risk it cannot fund; first line disengages |
| **Hybrid: second line that also builds** | Security function | Security function | Security function | Security function | Self-review; clean assurance reports and surprising incidents |
| **Fully federated, no centre** | Every team | Every team | Nobody | Unclear | "Everyone's job"; no standard, no library, no crosswalk |

### 6.5 What This Settles About the Crosswalk

The placement decision has a direct consequence for the mapping, and it is the reason this section sits in a guide about frameworks rather than in a guide about org design.

A crosswalk has to be maintained by somebody who knows when a control changes. If the control is built and operated by the first line, the first line is the only party that knows. A second-line-maintained crosswalk is therefore always a reconstruction from artefacts - tickets, change records, configurations - and reconstructions are lossy in exactly the way section 3.2 describes. The institution that puts engineering in the first line and the mapping's stewardship in the second line is not making a mistake; it is accepting a specific, manageable delay between change and mapping. The institution that puts *both* in the second line has removed the source of truth and kept the obligation to report on it.

---

## 7. Board and Committee Reporting: What a Board Can Actually Govern

### 7.1 The Jurisdiction of a Board

A board governs by deciding, and it can only decide things within its reach: the appetite it sets, the risks reserved to it, the adequacy of the control environment in aggregate, the escalations brought to it, and the adequacy of the function that reports to it. It cannot govern a control, a configuration or a technique, and a pack that invites it to try is a pack that has misunderstood its reader.

[GRC in Banking](../banking/grc_in_banking_guide.md) section 11 owns the pack's structure and its central finding - **a pack that reports everything reports nothing** - and section 11.3 there owns the traceability requirement: every red or amber traceable to the appetite line it relates to, every material issue to the obligation and control it implicates. This section adds the framework-estate view that the GRC guide, by its own boundary, does not carry.

### 7.2 Metrics That Carry Signal

A board-level cyber metric earns its place by passing three tests, and most fail at least one.

1. **Does it move when the institution acts?** A metric driven by the adversary's volume moves for reasons outside the institution's control, and a board reading it is reading the weather.
2. **Is it tied to an appetite line?** A number with no boundary cannot be judged, and an unjudgeable number consumes attention without producing a decision.
3. **Can the board name the decision it informs?** If the honest answer is "none, but it is interesting", it belongs in the appendix or nowhere.

The metrics that pass, in a framework-governed estate:

| Metric | Why it carries signal | Failure mode it detects |
|---|---|---|
| **Appetite position, with breaches named** | Binary and tied to a board-approved statement; each red has an owner and an escalation | Appetite that has drifted into decoration (section 12, failure 4) |
| **Material issues by age and owner** | Ageing is the one dimension that cannot be argued with; ownership makes it personal | Issue management that closes on attestation rather than remediation |
| **Exceptions past expiry** | A countable population that should be empty | The exception register becoming a permanent amendment to the standard |
| **Controls with no named owner** | A countable population that should also be empty | The orphan control (section 12, failure 5) |
| **Framework elements whose mapping predates the last revision** | Measures the crosswalk's decay directly, and is the only metric here that is about governance itself | The crosswalk nobody maintains (section 12, failure 2) |
| **Assurance gaps (named), not coverage percentages** | A gap is actionable; a percentage without a denominator is not | Coverage theatre: "assurance is in place" with no map behind it |
| **Decisions taken on the framework estate this quarter** | The hardest to game cheaply, because a decision leaves a record | Collection without use (section 12, failures 1 and 7) |

### 7.3 Why "Phishing Emails Blocked" Is Not a Metric

The number of phishing emails blocked fails all three tests, and it is worth being precise about why, because it is the most common cyber number in board packs.

**It measures the adversary and the gateway, not the institution.** A month in which the number doubles is a month in which the institution was attacked twice as hard. Presented as a bar chart trending upward, it reads as improving defence and it is in fact deteriorating exposure.

**It has no threshold that implies an action.** What number of blocked emails would require the board to do something? None. The metric has no boundary, so it cannot be judged, so it cannot inform a decision - and a metric that cannot inform a decision is a dashboard ornament.

**It has no owner at the level that reports it.** The number is produced by the mail security stack. The board cannot change it by deciding anything; the people who can change it are the mail team.

The contrast case shows what the test produces. "Click rate on phishing simulation in the finance function, and remediation completion for the cohort that clicked" is closer to a board metric, because it has a population, an owner (the function head), a boundary (the appetite's awareness tolerance, if one exists) and an action (targeted training, or a control change in the payment approval path). It is still a weak metric - simulation click rates are a proxy and are gameable - but it passes the three tests, which is more than the blocked-email count does.

### 7.4 The Four Questions a Board Can Ask

The framework estate's specific contribution to board oversight is a short set of questions that a management team cannot answer with adjectives. They are worth stating because they are the practical form of this whole guide.

1. **Which frameworks do we claim to follow, and why those?** A list with reasons, distinguishing voluntary adoption from mandated obligation (section 1.4).
2. **Who owns the mapping between them and our controls, by name and by role?**
3. **When was each mapping last reviewed, and what did the review change?** A review that changed nothing is a review that did not happen; a mapping that has never changed has never been tested against a revision.
4. **What did the last framework revision cost us in mapping work, and who did it?** This is the question that reveals whether the estate is governed or merely decorated, because an institution with no answer has never done the work.

A board that asks these four questions once a year, and receives specific answers, is exercising more governance over its cybersecurity frameworks than a board that reads a forty-slide pack of coverage heat maps. The questions are cheap; the answers are not, which is why they are rarely asked.

---

## 8. Control Libraries, Evidence, and Audit as Code

### 8.1 The Load-Bearing Claim

> **Most governance failure is evidence failure, not control absence.**

This is the claim the section defends, and it is counter-intuitive enough to be worth arguing rather than asserting. The intuition is that institutions fail audits because they did not do the thing. The observation, in most institutions most of the time, is that they did the thing and cannot show it.

Patching happened - the scanner ran, the tickets were raised, most were closed. Access reviews happened - badly, late, with a spreadsheet that was signed by somebody who did not read it, but they happened. Backups were tested. The failure is that when a second party asks "show me, for every server, over the last twelve months, that the patch window was met", the institution cannot produce it: the scanner's data has rotated, the ticket system records closure but not compliance, and the spreadsheet was overwritten in place.

What happens next is the expensive part. The institution **re-performs the control under audit pressure** - a scramble in the fortnight before the audit, producing an artefact dated to the fortnight rather than to the period. A competent auditor discounts exactly this, because a control that operates only when observed is not a control. And the institution, having produced something, concludes that the audit was unreasonable.

### 8.2 Four Mechanisms of Evidence Failure

The failure is not random. It has four mechanisms, and each is a design defect that the control library's fields exist to prevent (section 3.1).

**Retention.** The evidence lives in the system that performed the control, and that system retains for its own operational reasons - thirty days, ninety days, one year - not for the assurance period. By the time the question is asked, the answer has been deleted by a lifecycle policy nobody set with this purpose in mind.

**Definition.** The control statement does not name its evidence, so each performer produces a different artefact. One team exports a CSV, another screenshots a dashboard, a third writes a paragraph in a ticket. None is comparable, none is complete, and the test becomes an exercise in averaging incomparable things.

**Population.** No population is defined, so no sample can be drawn and no completeness claim can be made. Evidence for twelve servers out of four hundred proves that twelve servers were patched. It does not prove the control operated, and the difference between those two statements is the difference between assurance and anecdote.

**Self-attestation.** The evidence is produced by the person being assured, with no system trace. A signed statement that access was reviewed is a claim about the signer's diligence, not a record of the review. It is admissible as evidence of an attestation and inadmissible as evidence of a control.

### 8.3 What Audit as Code Changes, and What It Does Not

[Audit as Code](../technology/audit_as_code_guide.md) section 8 owns the mechanics: automated collection on a schedule, immutable storage (object lock in compliance mode, immutable blob storage, bucket lock), versioning, per-artefact hashing with a root manifest, and a packaged bundle per audit period with a chain of custody that lets an auditor replay a scan against the recorded profile versions. That material is not re-derived here. What matters for this guide is its effect on the economics of the crosswalk.

**The economics bend.** A single machine-readable control result can serve several frameworks' criteria and several obligations at once. One configuration-compliance scan result may evidence a CIS safeguard, part of an ISO Annex A control, a CSF outcome, a DORA ICT risk-management expectation and a PCI DSS requirement - and it does so with one artefact, produced once, retained once. That is the crosswalk's cost curve bending: the marginal cost of the second framework's evidence drops close to zero when the first framework's evidence is machine-produced and the mapping is maintained.

**A new failure mode appears.** Automation converts an evidence failure into a monitoring problem. If the pipeline that collects evidence breaks, the control still runs and the evidence does not. Nobody notices, because nobody is watching the collector - they are watching the control. The failure surfaces at the audit, twelve months later, as a gap in the record for a period during which everything actually worked. The guardrail is prosaic and often missing: the evidence pipeline is itself a control, with an owner, a heartbeat check and an alert on absence.

**Not everything can be automated.** The audit-as-code guide says so directly, noting that organisational policies, physical security and subjective judgements do not lend themselves to it. The library therefore needs a **class** on every control: machine-evidenced, hybrid (a machine produces the population and a human records the judgement), or attestation-only (a named person signs, for a stated period, and the signature is the evidence). The third class is legitimate and it is where most governance failure hides, because an attestation-only control with no named attestor, no period and no template is indistinguishable from no control.

### 8.4 The Library Is a Metadata System

The final point in this section is the one that explains why control libraries fail so often and why [Data Governance](../technology/data_governance_guide.md) is a dependency rather than a neighbour.

Every field in section 3.1 is a **data definition**. "Population" is a definition of a set: which servers, identified how, from which inventory, as at what date. "Evidence artefact" is a pointer to a location with a retention rule. "Owner" is a reference to a role in an authoritative source. A library without those definitions is a list of sentences, and a list of sentences cannot be queried, so it cannot answer an appetite question, so it cannot be tested, so it is documentation.

The practical consequence: an institution that cannot say how many servers it has, identified by which inventory, cannot test a server control at population level - and no amount of framework adoption will fix that. The crosswalk's quality is bounded above by the estate's metadata quality, which is an unglamorous dependency and the actual constraint in most programmes that stall.

---
## 9. Regulatory Obligation Mapping: Many Regimes, One Control Set

### 9.1 Three Mappings Per Obligation, Not One

A regulatory obligation is not the same kind of object as a framework element, and treating it as one is the most common error in compliance mapping. Each obligation needs three separate mappings, and institutions routinely do only the second.

| Mapping | The question | Where it is recorded | What goes wrong if it is skipped |
|---|---|---|---|
| **Scope** | Does this instrument apply to this entity, this service, this jurisdiction? | The obligation register, with the scope test and its reasoning | The institution implements obligations that do not apply and misses ones that do; scope creep in one direction, blind spots in the other |
| **Substance** | Which controls in the library satisfy it? | The crosswalk, obligation to control, with confidence tags | The compliance analysis is rebuilt from scratch each time the question is asked |
| **Evidence** | What would this supervisor accept as proof? | The control's evidence field, plus a per-regime evidence note | The institution produces auditor-grade evidence for a supervisor who wanted a narrative, or vice versa |

The third mapping is the one that surprises architects. Auditors and supervisors do not ask for the same artefacts: an auditor samples a population against a criterion, while a supervisor is more likely to ask for the control environment in narrative, the register behind it, and then a small number of samples chosen to test the narrative. The same control can therefore need two evidence forms, and the library must say so rather than leaving the difference to be discovered during an interview.

### 9.2 The Four Regimes, Verified

The table records only what this pass could verify, and deliberately does not state applicability thresholds, clause numbers or penalty amounts beyond what the cited page says.

| Regime | Instrument and status | Scope as stated at source | What it demands, in shape | Verified at / date |
|---|---|---|---|---|
| **MAS technology risk** | **Guidelines on Risk Management Practices - Technology Risk**, published **18 January 2021**; binding notices **FSM-N05** (banks) and **FSM-N22** (cyber hygiene) under the FSMA, with the sectoral TRM notices cancelled with effect from **10 May 2024** | Financial institutions supervised by MAS, per licence class and per notice | "Sound and robust technology risk governance and oversight, as well as ... IT and cyber resilience" - the guidelines' own description | ✅ repository ledger (MAS guide, section 4.2); ⚠ instrument text not re-extracted this pass |
| **EU NIS2** | **Directive (EU) 2022/2555**; in force January 2023; transposition deadline **17 October 2024**; NIS1 repealed from 18 October 2024 | As a rule, medium-sized and large entities in **18 critical sectors**, including finance | Cybersecurity risk-management measures, incident notification to national authorities, management accountability, supply-chain security | ✅ European Commission page, read 29 Nov 2026 |
| **EU DORA** | **Regulation (EU) 2022/2554** of 14 December 2022; in application from **17 January 2025** | **20 types** of financial entity plus ICT third-party providers | ICT risk management, ICT third-party risk, digital operational resilience testing (including threat-led penetration testing), incident reporting, information sharing, oversight of critical providers | ✅ EIOPA DORA page, read 29 Nov 2026 |
| **PCI DSS** | **PCI DSS v4.x** line; the Council's page confirms the v4.x generation and its audience | Entities that store, process or transmit cardholder data or sensitive authentication data, **or could impact** the cardholder data environment; validation required at the discretion of payment brands, acquirers and compliance programmes | A baseline of technical and operational requirements to protect payment account data | ✅ pcisecuritystandards.org, read 29 Nov 2026; exact current point release not stated on the page |

### 9.3 The Instrument Type Changes the Obligation

Four regimes, four different kinds of instrument, and the difference is not pedantry - it determines how much the mapping must carry.

**A guideline** is not directly enforceable, and the MAS guide's own pyramid makes the point: contravention of a guideline "is not a criminal offence and attracts no civil penalty - but how well an institution observes them affects MAS's overall risk assessment of it" ✅ (MAS guide, section 1). The mapping consequence: a guideline obligation needs a **narrative** mapping (how the institution meets the spirit) as well as a control mapping, because the supervisory question is about the quality of the approach, not the presence of a control.

**A notice** is binding on a class of institutions, and the mapping is closer to a requirement trace: each notice requirement resolves to a control, and a gap is a breach rather than a weakness.

**A directive** binds the Member State, which transposes it, so the applicable text varies by jurisdiction even though the instrument is European. NIS2 is this shape, and an institution operating in several Member States is mapping to several national texts, not one ✅ (the Commission's page records the transposition deadline and the repeal of NIS1 as distinct events).

**A regulation** applies directly and uniformly. DORA is this shape ✅ (EIOPA describes it as entering into application on a given date, with level-2 instruments beneath it). The mapping is to one text, but the text is long and is being elaborated by a stack of regulatory technical standards, implementing technical standards and guidelines - EIOPA's page alone lists more than ten ✅ - so the mapping has to be maintained against a moving stack rather than a single document.

### 9.4 The Overlap Problem, Handled Honestly

NIS2 and DORA both reach European financial entities, and their requirements overlap substantially on ICT risk management, incident handling and supply-chain security. What this guide will **not** do is assert the precise legal interaction between them: whether one operates as the more specific instrument for a given entity, and how a Member State's transposition treats the overlap, are questions of law that turn on text this pass could not read (section 15, item 6). The mapping consequence is stated structurally instead: where two instruments overlap, the crosswalk should record **one control satisfying two obligations**, with both obligations named against the control. That is exactly the payoff of a single library, and it is also the point at which a mapping error is most expensive, because a control believed to satisfy both and satisfying neither is invisible until one of the two regulators asks.

### 9.5 The Payoff, and Its Limit

The payoff of one control set across many regimes is real and it is the reason to do the work: a bank in scope of a domestic technology-risk regime, a European regulation, a directive in two Member States and a card-industry standard is answering to four or five authorities from one estate. Where the estate is mapped, a new regime is an intake exercise - read the instrument, map its requirements to existing controls, identify the genuine deltas, and evidence the deltas. Where it is not mapped, a new regime is a project.

The limit is that a shared control does not mean a shared **obligation**. Each regime keeps its own reporting cadence, its own incident-notification clock, its own definition of a material incident, and its own audience. The control can be one; the reporting cannot. An institution that collapses the reporting into one process because the controls are shared will notify one regulator late and the other twice.

---

## 10. Metrics and KRIs for the Framework Estate

### 10.1 What the GRC Guide Already Owns

[GRC in Banking](../banking/grc_in_banking_guide.md) section 9 owns the KRI discipline: the distinction between a KRI and a KPI, the trap of compliance-activity metrics masquerading as risk indicators, leading versus lagging, the requirement for a threshold, an action, an owner and a frequency matched to how fast the risk moves, and the pruning discipline by which indicators that have never triggered a response are retired. None of that is re-derived here.

What this section adds is a small set of indicators about the **framework estate itself** - the part of the governance system that the GRC guide's KRI framework does not instrument, because its subject is the operating model rather than the frameworks.

### 10.2 The Estate Indicators

| Indicator | What it measures | Threshold shape | Why it is a leading indicator |
|---|---|---|---|
| **Crosswalk coverage** | Share of framework elements with at least one mapped control | A floor, set by the institution; no industry figure is asserted here | Unmapped elements are the ones nobody is watching |
| **Crosswalk staleness** | Elements whose mapping predates the most recent revision of their framework | Zero tolerance is the only defensible setting | A stale mapping is a false statement in a committee paper |
| **Orphan controls** | Controls with no named owner | Zero, and any non-zero is reportable | An unowned control cannot be remediated, only discovered |
| **Attestations without evidence** | Attestation-only controls whose attestor signed with no supporting artefact | Zero | The signature is the whole control; without evidence it is an opinion |
| **Exception ageing** | Exceptions past their approved expiry | Zero, with the population named | The register becoming a permanent amendment to the standard |
| **Review currency by framework** | Days since each framework's last impact assessment | A cadence the institution sets per framework | Publisher drift is invisible until somebody looks |
| **Decisions taken** | Changes to the estate in the period: retirements, re-mappings, acceptances, control changes | Not a threshold; a trend | An estate that produces no decisions is not being governed |

### 10.3 The Gaming Problem, Stated Plainly

Every one of these indicators is a **measure of governance activity**, not of security outcome, and activity measures are the most gameable class of metric in existence. Set "crosswalk coverage" as a target and the coverage will rise, because the cheapest way to raise it is to add arrows - including inferred arrows labelled direct. Set "zero orphan controls" as a target and controls will be assigned to a name that never looks at them, which is worse than an honest orphan because it defeats the report.

Two disciplines follow, and both come from the GRC guide's pruning argument rather than from anything novel here.

**Keep them in the CISO's report to the risk committee, not in the board pack** - except the breaches, which are board-relevant precisely because they are breaches. The board's four questions (section 7.4) are the board-level form of these indicators; the numbers behind them belong one level down.

**Audit the indicator, not just the estate.** A sample of the mapping register, checked against the controls it claims, tells you whether the register is true. That check is itself a control, it belongs to the second line or the third, and it is the only thing that keeps a governance metric from becoming a governance decoration.

### 10.4 The One Indicator That Is Hard to Fake

Of the seven, **decisions taken** is the hardest to game, and it is worth saying why rather than presenting it as a slogan. A decision leaves a record: a control retired with a reason, a mapping re-tagged with a justification, an exception accepted with an owner and an expiry, a standard amended because a framework moved. To fake the number you must fabricate the decisions, and fabricated decisions have to name people and dates and reasons - which is a different order of dishonesty from shading a percentage, and is correspondingly rarer.

It is not unfakeable. An institution can manufacture trivial decisions to fill the column. But the cost of doing so is visible in the record itself: a quarter's decisions that are all cosmetic is a finding a reviewer can make by reading them, which is exactly the property a good governance metric should have.

---

## 11. Framework Currency and Drift

### 11.1 Three Kinds of Drift

A crosswalk decays in three ways, and institutions typically watch only the first.

**Publisher drift.** The framework's owner revises the document. Elements are added, removed, renamed, re-scoped or renumbered. Every arrow touching a changed element is now of uncertain validity until somebody checks it. The decay table in section 3.4 is this drift, measured.

**Estate drift.** The institution's systems change and the control a mapping points at no longer exists, or no longer covers the population it used to cover. The framework did not move; the estate moved underneath the arrow. This is the more dangerous of the two, because nothing external triggers a review: the mapping is stale and nobody has been told to look.

**Interpretation drift.** The same clause is read differently by a new auditor, a new supervisor, a new head of risk, or the same people a year later. Interpretations are not recorded as opinions in most registers, so they change silently and the mapping's confidence tags no longer describe what the current reader believes.

### 11.2 The Evidence From This Pass

The argument does not need to be hypothetical, because four publishers moved while the repository's guides stood still, and each movement was observed at source on 29 November 2026.

- **COBIT.** The repository's GRC guide references **COBIT 2019** and flags the edition as [verify]. The issuing body's page now presents **COBIT 7** with five domains and forty objectives ✅. Whatever the release date, the direction is unambiguous: a guide asserting 2019 as current is now unverified at best.
- **NIST SP 800-53.** Rev. 5 was published in September 2020 and updated in December 2020 - and a **Release 5.2.0** followed on **27 August 2025**, adding three new control or enhancement entries and revising several others ✅. Any mapping written against "SP 800-53 Rev. 5" in 2021 has not been checked against the 2025 release unless somebody did it deliberately.
- **NIS2.** The directive is in force and transposed, and on **20 January 2026** the Commission proposed targeted amendments "to increase legal clarity" and simplify compliance ✅. An obligation register built at transposition is already mapping to a text that is being amended.
- **ISO/IEC 27001.** The 2022 edition is current and the ISO catalogue also lists an **Amendment 1:2024** ⚠ (search-index entry only; the page would not render this pass). An amendment can be narrow and still invalidate a mapping if the mapping was written at control-theme granularity.

Four movements, four different mechanisms, one conclusion: the estate's inputs change on a schedule the institution does not control.

### 11.3 Why Stale Is Worse Than Absent

An absent crosswalk is an honest gap. A stale crosswalk is a **false statement with a date on it**, and it is cited in committee papers, used to answer counterparty questionnaires, and shown to supervisors. The institution does not merely lack information; it asserts information that is wrong, with the confidence that comes from having a document.

This is the point at which the guide's thesis stops being rhetorical. A collected framework is harmless decoration. A **decayed crosswalk is an active liability**, because it is the artefact through which the institution makes claims about itself.

### 11.4 What a Live Register Requires

Four mechanisms, and the absence of any one of them is enough to turn the register into fiction.

| Mechanism | What it is | What happens without it |
|---|---|---|
| **A named owner** | One role accountable for the register's truth, plus a steward per domain | The register is everyone's and nobody's; reviews happen when somebody complains |
| **A cadence per framework** | A stated review interval, differentiated by how fast each document moves | All frameworks reviewed annually in a batch, which means the fast-moving ones are reviewed too late and the slow ones too often |
| **A change-intake trigger** | A defined process that fires when a publisher issues a revision, a new instrument is published, or a material estate change is approved | Reviews happen on the calendar rather than on the event, and the event is what invalidates the mapping |
| **An impact assessment record** | For each revision: what changed, which arrows are affected, what was re-tagged, who decided | The review leaves no trace, so the next review repeats it |

The third mechanism is the one most often missing and the cheapest to add, because the trigger is usually a subscription: every one of the seven documents in section 2 publishes its changes, and the institution already receives the notifications. What it does not have is a process that turns a notification into an impact assessment with a name against it.

### 11.5 The Random-Element Test

There is a single test that tells an institution whether its register is a system or a document, and it takes ten minutes.

> **Pick a framework element at random. Ask for four things: the control that satisfies it, the control's owner, the last evidence the control produced, and the date the mapping was last reviewed.**

Four answers, or the register is not live. Two or fewer, and the institution has a document.

The test is worth running in front of the committee that owns the framework, because the answer is not arguable. A management team can describe its framework estate fluently for twenty minutes; the random-element test takes ten and settles the question. It is the same structural move as the release-readiness guide's "a gate that has never stopped anything is not a gate" - a claim about a control system that is tested by exercising it rather than by describing it.

---

## 12. The Failure Modes: Symptom, Cause, Guardrail

Seven failures account for most of what goes wrong with framework estates. Each has a symptom that is observable, a cause that is structural rather than personal, and a guardrail that is a design change rather than an exhortation.

| # | Failure | Symptom | Cause | Guardrail |
|---|---|---|---|---|
| 1 | **Collected, not adopted** | Many frameworks named in strategy documents; no library, no owner, no mapping | Frameworks are free and visible; the mapping is expensive and invisible | Fund the library before the second framework; make "which control satisfies this?" a standing question |
| 2 | **The crosswalk nobody maintains** | A mapping spreadsheet with no owner and no review date, cited in committee papers | Built as an audit deliverable, not as an operating asset | Named owner, cadence per framework, change-intake trigger, impact-assessment record (section 11.4) |
| 3 | **The untestable policy** | Policies that read well and cannot be sampled | Attitude written in requirement grammar | Population test on every policy statement (section 4.2) |
| 4 | **The risk appetite nobody can breach** | An appetite statement that has never been red | No named breach condition, no threshold, no escalation | The three-part test: condition, who is told, by when (section 5.3) |
| 5 | **The control with no owner** | Controls tested by assurance and remediated by nobody | Library built from framework clauses, so ownership was never assigned | Owner field mandatory; orphan report reviewed quarterly |
| 6 | **The audit passed on evidence assembled once** | Clean audit reports, surprising incidents | Evidence re-performed under audit pressure rather than produced in the period | Evidence defined in the control, retention set for the assurance period, pipeline monitored (section 8) |
| 7 | **The framework adopted to answer a question** | A framework named in a client or regulator response that appears nowhere afterwards | Adoption treated as a communication act | Adoption requires a library delta and an owner, or it is recorded as a statement not a control |

**Failure 1 - collected, not adopted.** The defining symptom is a vocabulary without a library. The institution can discuss CSF functions, Annex A themes and implementation groups, and cannot answer what control satisfies any of them. The cause is economic: a framework is a download and a wallchart, while a library is a role, a register and a review cycle, and only one of those appears in a strategy slide. The guardrail is sequencing - do not adopt the second framework until the first one's mapping is owned and current - which is unpopular because it delays the visible part.

**Failure 2 - the crosswalk nobody maintains.** Almost every institution has one, produced for an audit or a regulatory review, accurate on the day it was produced, and unnamed since. The cause is that the crosswalk was commissioned as a **deliverable** rather than established as an **asset**, and deliverables are finished while assets are maintained. The guardrail is not effort but structure: an owner, a cadence, a trigger and a record (section 11.4). Without the trigger, the cadence is a calendar reminder that gets declined.

**Failure 3 - the untestable policy.** Discussed in section 4.2. The governance form of the failure is that untestable policies teach the organisation that policy compliance is a matter of opinion, which contaminates the testable ones.

**Failure 4 - the risk appetite nobody can breach.** An appetite with no breach condition is not a weak appetite; it is not an appetite. The cause is that appetite statements are drafted by committee and committees converge on language nobody can disagree with. The guardrail is the three-part test, applied in the drafting room rather than at the approval meeting: name the condition, name who is told, name the deadline. A statement that cannot survive that test should be relabelled as a principle and moved to the policy preamble where it belongs.

**Failure 5 - the control with no owner.** Discussed in section 4.6. Its structural cause is the direction of library construction: a library built from framework clauses assigns no ownership because clauses do not have owners, and the omission is invisible until the first test.

**Failure 6 - the audit passed on evidence assembled once.** The most expensive failure, because it converts a working control estate into a recurring annual scramble and simultaneously destroys the institution's ability to learn from its own evidence. Discussed in section 8.1. The guardrail has three parts and all three are needed: the control names its evidence, the retention matches the assurance period, and the evidence pipeline is monitored for silence.

**Failure 7 - the framework adopted to answer a question.** A counterparty asks whether the bank follows a named framework; the bank says yes; the framework appears in the response pack, the security strategy and the intranet, and nowhere in the library, the test plan or the roadmap. The cause is that adoption has no admission criterion, so a sentence is sufficient. The guardrail is procedural and blunt: an adoption claim requires a library delta (which controls, mapped, owned) and an owner, or it is recorded as a **statement** rather than a control - and statements are not evidence.

### 12.1 The Common Root

Six of the seven failures share a root: **the institution treated a document as the unit of governance**. A framework document, a policy document, a crosswalk document, an appetite document, an audit report document. Documents can be produced, approved, filed and cited; they cannot be operated, and governance is an operation.

The seventh - the control with no owner - is the same error in miniature: a control treated as a row rather than as an assignment of responsibility to a person. Which is why the remedy in every case is a shift of unit: from the document to the control, from the control to the owner, from the owner to the evidence, and from the evidence back to the appetite statement that says why any of it matters.

---
## 13. The Cymbal Bank Worked Example

*Cymbal Bank is fictional. Every artefact, role, sequence and outcome below is illustrative and constructed to show the argument at work; no real institution, vendor, regulator finding or cost is described. Costs are stated qualitatively and deliberately: no currency figure, headcount total, percentage or duration benchmark is asserted, because none was verified and a plausible-looking number in a worked example becomes a budget line in somebody's business case.*

### 13.1 The Situation

Cymbal Bank is a mid-sized institution with a domestic banking licence, a card-acquiring business, a small corporate platform business, and a subsidiary in a second jurisdiction. Its framework estate had grown by accretion, which is to say it had grown the way most estates grow: one document at a time, each for a defensible local reason.

- The **board** received a cyber dashboard in CSF 2.0 language, because the CISO had adopted the CSF as the reporting vocabulary when Govern was added and the board found six words easier than forty.
- The **subsidiary** held an **ISO/IEC 27001** certificate, obtained to satisfy a corporate customer in its market; the certification body audited the subsidiary's management system, and the parent bank's estate was outside that scope.
- The **card business** was in **PCI DSS** scope, validated through its acquirer, and maintained a separate evidence pack because the assessor asked for different artefacts than the ISO auditor.
- The **technology risk function** reported against the domestic **technology risk guidelines** and the binding notices, with a control self-assessment that had been built years earlier and amended annually.
- The **corporate platform** business had begun receiving **SOC 2** questionnaires from prospective customers, and had answered the first two by hand.

Five surfaces, five vocabularies, and three spreadsheets. The spreadsheets had been produced for three different purposes - the ISO certification, a regulatory review, and a customer questionnaire - and none of them had an owner after the engagement that produced it. The bank could describe its posture in five languages and could not answer, for any single control, whether it was mapped, who owned it, or when it had last produced evidence.

### 13.2 The Decision

The bank's technology risk committee was asked to approve a programme to "adopt a unified framework". The proposal on the table was to standardise on one document - the CSF as the reporting layer, ISO/IEC 27001 as the control set - and retire the rest where possible.

The committee rejected the framing, and the reasoning is the argument of this guide in one paragraph. Standardising on two documents would not have removed the other three: PCI DSS was mandatory for the card business, the SOC 2 questions were coming from customers, and the domestic notices were binding. What the bank needed was not fewer frameworks but **one library that all five surfaces could be views of** - and that meant the programme was the crosswalk, not the framework.

Three decisions followed, and each was a governance decision rather than a technical one.

1. **Build the library first, from the institution outward.** Every control in the bank's estate - inherited from the three spreadsheets, the ISO scope, the PCI evidence pack and the self-assessment - was entered as a library object with the fields in section 3.1: owner, frequency, population, evidence artefact and location, test procedure. The frameworks were then mapped to the library, not the other way round.
2. **Name an owner for the register, and a steward in each domain.** The register's truth became one role's accountability, with a named steward in each of the technology domains who knew when controls changed because they were in the change path.
3. **Set the cadence by document, and the trigger by event.** Each framework got a review interval proportional to how fast it moved; and a change-intake process was defined so that a publisher's revision, a new instrument, or a material estate change fired an impact assessment with a name against it.

### 13.3 What Was Built

The library came out at a size the committee found uncomfortable and the stewards found reassuring: fewer controls than the three spreadsheets had rows between them, because the spreadsheets had counted policies, procedures and duplicate entries as controls. The reduction was not the point; the point was that every remaining entry had an owner who could be asked the third question in section 4.6 - when did you last look at it - and could answer.

The register carried, for every arrow, four things: the framework or obligation element, the control, a confidence tag (direct, partial, inferred, not applicable with justification), and a last-reviewed date. The tags did the most work of anything in the programme. The first pass produced a large number of arrows tagged **partial**, and the committee's initial reaction was that the programme had failed; the second reaction, after a fortnight of argument, was that the bank had just discovered, in a countable form, the difference between what it claimed and what it could show. Several of the partial arrows were closed by adding a control. Several were closed by re-tagging as inferred with a recorded reason. A small number were closed by accepting the gap, with a name and an expiry, which is what a risk acceptance looks like when it is real.

### 13.4 What It Cost to Maintain

The programme's ongoing cost was not the build. It was the maintenance, and the honest description of that cost is four things, none of them a number.

**People.** One role accountable for the register's truth, with the authority to refuse a mapping that had no owner. A steward in each domain, part-time, whose job was to know what changed. And a forum - monthly, short, with a standing agenda of intake items and stale arrows - which is where the cost actually landed, because a forum is a recurring claim on senior attention and senior attention is the scarcest resource in the programme.

**Cadence.** Three cycles running at different speeds: the per-event intake (a publisher's revision, a new instrument, a material change), a quarterly examination of a sample of the register against the controls it claimed, and an annual re-attestation of the whole register by its owners. The quarterly sample was the mechanism that kept the register honest, because it was the only one that could find a mapping that had quietly become false.

**Register discipline.** No arrow without an owner, a confidence tag and a date. No exception without an expiry. No control without a population. This was the cheapest of the four and the one most often abandoned under delivery pressure, because it produces no visible artefact - it only prevents a class of failure that is invisible until it is expensive.

**The foregone alternative.** The cost that never appears in a business case: the bank could have kept answering each surface separately, which is cheaper in any single quarter and more expensive across every quarter, because each answer is rebuilt from scratch and none of them improves the next one.

### 13.5 The Moment It Nearly Failed

Eighteen months in, the corporate platform business went for its first SOC 2 Type II examination, and the bank discovered the failure this guide calls evidence assembled once (section 8.1, failure 6) - in its most expensive form.

The controls were mapped. The controls had operated. But the mapping had been built to prove **design**, and the examination asked about **operation over a period** (section 3.2, loss 3). Three of the mapped controls produced their evidence in systems whose retention had been set for operational convenience, and by the time the examination sampled the first month of the period, the evidence for that month no longer existed. The bank could show that the control existed on the day the examiner asked; it could not show that it had operated in the fourth month of the period.

The recovery was not more controls. It was two changes to the library's entries: **every control's evidence artefact got a retention period set against the longest assurance period it served**, and **every control's population got a definition** so that a sample could be drawn rather than assembled. Both changes were cheap. Both were invisible in any framework document, because no framework tells you to do either - which is the section 8 argument in one sentence: the framework was satisfied; the evidence was not.

The programme survived the examination with findings rather than a qualified opinion, and the committee's minute recorded the useful lesson: the crosswalk had been built to answer a question about coverage, and the examination had asked a question about time. A mapping that does not record the period a control's evidence covers is a mapping that will fail the second question while passing the first.

### 13.6 What Changed

Three things changed, and none of them was the frameworks.

**Questions stopped being projects.** A counterparty questionnaire, a supervisory request or a board question that would once have triggered a fortnight of rebuilding analysis now ran as a query against the register. The answer was not always complete - a new question usually found an unmapped area - but it was **traceable**, and the unmapped area became an intake item rather than a crisis.

**The frameworks became views.** The bank did not retire any of the five; it stopped treating them as five estates. The CSF remained the board's vocabulary because the board had learned it. ISO/IEC 27001 remained the subsidiary's certificate. PCI DSS remained mandatory and unchanged in its demands. SOC 2 became a report the platform business could produce rather than a questionnaire it answered by hand. The technology risk guidelines remained the domestic frame. Five views, one library, one set of owners.

**The governance conversation changed subject.** The committee stopped asking "are we compliant with framework X" and started asking the questions in section 7.4 - which frameworks, who owns the mapping, when was it last reviewed, what did the review change. That is a smaller conversation and a harder one, and it is the conversation the committee had been trying to have for three years without the artefact that made it possible.

### 13.7 The Amended Thesis, Restated

The programme cost people, cadence and discipline, and it bought one thing: the ability to answer, for any framework element the bank claimed to follow, which control satisfied it, who owned that control, what evidence it last produced, and when the claim was last checked.

That is what adoption means. Everything else - the five documents, the mappings, the certificate, the report, the dashboard - is a view of that one capability, and the capability is not in any of them.

> **frameworks are free and largely interchangeable; governance is the crosswalk - and an organisation that cannot maintain the mapping has not adopted a framework, it has collected one.**

Cymbal Bank collected five before it noticed. The concession stands: at least two of the five were not optional in any sense, and the bank could not have declined them. But the mandated ones were not the problem. The problem was that none of the five had a library behind it, and the library is the only thing that makes a mandate satisfiable without building a second estate beside the first.

---

## 14. The Claims Audit

Every factual claim of consequence, with its verdict, its source, the date this pass read it, the version it applies to, and the kind of claim it is. Kinds: **standard** (a published standard or framework document), **regulator** (a statute, regulation, directive or supervisory instrument), **documented practice** (widely described, not attributable to a single primary source read this pass), **inference** (this guide's reasoning), **illustrative** (the Cymbal Bank example). Verification pass: **29 November 2026**.

| Claim | Where cited | Verdict | Verification basis and its quality (source, date, version, kind) |
|---|---|---|---|
| NIST CSF 2.0 was released on **26 February 2024**, with six functions - Identify, Protect, Detect, Respond, Recover and the new **Govern** | 1.3, 2.2, 3.4 | ✅ | nist.gov news release, read 2026-11-29, CSF 2.0. Standard. Primary, dated, high quality |
| CSF 2.0 widened scope to "all audiences, industry sectors and organization types", treats cybersecurity as enterprise risk senior leaders should weigh alongside finance and reputation, and provides a searchable catalogue cross-referencing "more than 50 other cybersecurity documents" | 2.2 | ✅ | Same nist.gov release, read 2026-11-29. Standard. Direct quotation; high quality |
| ISO/IEC 27001:2022 is the certifiable ISMS standard with **93 Annex A controls in four themes** (organisational, people, physical, technological) | 2.2 | ⚠ | Recorded in the repository's sibling ledgers (cybersecurity_guide.md section 6.3; security_by_design_guide.md section 8.6). iso.org would not render on three URL forms this pass (2026-11-29). Standard; version 2022. Cross-reference, not primary-read |
| ISO/IEC 27001 requires a Statement of Applicability listing each Annex A control with applicability and justification | 2.2 | ⚠ | Documented practice; the clause text was not read this pass (2026-11-29). Standard; version 2022. Plausible, unverified at source |
| The ISO catalogue lists **ISO/IEC 27001:2022/Amd 1:2024** | 11.2, 15 | ⚠ | Search-index entry at iso.org only; the page would not render, 2026-11-29. Standard. Existence probable, text unread |
| CIS Controls v8 comprises **18 controls** in **three implementation groups**, with **v8.1** current | 2.2, 3.4 | ✅ | cisecurity.org/controls/v8 read 2026-11-29 confirms v8 and v8.1 as the current download and states the design principles; the 18/3 counts are the sibling's verified record (cybersecurity_guide.md section 6.4). Standard. Mixed: primary for version, cross-reference for counts |
| CIS design principles are **offense informs defense, focus, feasible, measurable, align**, the last explicitly creating "peaceful co-existence" with other schemes and pointing to NIST, CSA, SAFECode, MITRE ATT&CK and OWASP | 2.2 | ✅ | cisecurity.org/controls/v8, read 2026-11-29. Standard. Direct quotation; high quality |
| ISACA's COBIT page now presents **COBIT 7**, with **five domains and forty objectives** and five framework sections | 2.3, 11.2 | ✅ | isaca.org/resources/cobit, read 2026-11-29. Standard-body publication page. Primary for the presentation; **no publication date on the page** |
| COBIT 2019 comprises 40 governance and management objectives across five domains coded **EDM, APO, BAI, DSS, MEA** | 2.3 | ⚠ | Widely documented; the domain codes are **not** enumerated on the page read (2026-11-29). Inference from secondary sources. Not to be relied on for COBIT 7 |
| COBIT is absent from cybersecurity_guide.md (0 mentions), mentioned 5 times in grc_in_banking_guide.md, and SOC 2 appears 0 times across cyber, GRC and ERM | 1.3 | ✅ | String counts over the three files as they stood 2026-11-29: cyber 16/10/16/17/0/0/0; GRC 0/0/0/0/5/0/0; ERM 0/2/0/0/0/0/0. Measured this pass |
| cybersecurity_guide.md is **670 lines** and its section 6 spans **exactly lines 392-432 (41 lines)** | 1.3 | ✅ | Measured this pass: file line count and section heading positions read directly. Primary measurement |
| SOC 2 criteria are the **2017 Trust Services Criteria** for Security, Availability, Processing Integrity, Confidentiality and Privacy, with **Revised Points of Focus - 2022**, established by the AICPA's Assurance Services Executive Committee for attestation engagements | 2.4, 3.2 | ✅ | aicpa-cima.com resource page for the 2017 TSC, read 2026-11-29. Standard. Direct quotation of the resource description; high quality |
| A **Type I** report addresses design at a date; a **Type II** report addresses operating effectiveness over a period | 2.4, 3.2, 13.5 | ⚠ | Documented practice; the definitional text sits behind the AICPA download and was not read this pass (2026-11-29). Standard; 2017 TSC. Plausible and universally used; unverified at source |
| SOC 2 engagements carve out **complementary user entity controls** for the user entity | 2.4 | ⚠ | Documented practice; not read at AICPA this pass. Standard; 2017 TSC |
| **NIST SP 800-37 Rev. 2** was published **December 2018**, final dated **20 December 2018**, and describes a process covering categorisation, control selection, implementation and assessment, system and common-control authorisations, and continuous monitoring, establishing responsibility and accountability | 2.5 | ✅ | csrc.nist.gov/pubs/sp/800/37/r2/final, read 2026-11-29. Standard. Publication metadata plus abstract quotation; high quality |
| The RMF's seven steps are conventionally labelled prepare, categorize, select, implement, assess, authorize, monitor, and **authorizing official** is a defined role | 2.5 | ✅ (substance) / ⚠ (labels) | csrc.nist.gov 800-37r2 page: abstract substantiates every step in substance and lists "authorizing official" in keywords; the seven-label enumeration is a convention. Standard |
| **NIST SP 800-53 Rev. 5** published **September 2020** with updates as of **10 December 2020**; **Release 5.2.0** issued **27 August 2025** adding SA-24, SA-15(13), SI-02(07) and revising others | 2.5, 11.2 | ✅ | csrc.nist.gov/pubs/sp/800/53/r5/upd1/final, read 2026-11-29. Standard. Publication metadata and planning note; high quality |
| NIST cautions that mappings and crosswalks "provide a general indication" of coverage, are "not always one-to-one", and that "relationship analysis can be subjective" | 2.5, 3.3 | ✅ | Same CSRC page, read 2026-11-29. Standard. Verbatim quotation; the guide's strongest single citation |
| MITRE ATT&CK comprises tactics, techniques and sub-techniques, groups and software; it contains no governance objectives, control requirements or assurance criteria | 2.6 | ✅ (structure) / inference (the negative claim) | Structure verified via the sibling ledger (cybersecurity_guide.md section 6.5); the "not a governance framework" conclusion is this guide's argument. Standard plus inference |
| **NIS2** is Directive (EU) 2022/2555, in force **January 2023**, transposition deadline **17 October 2024**, covering **18 critical sectors** and as a rule medium and large entities, with NIS1 repealed from 18 October 2024 and **targeted amendments proposed 20 January 2026** | 1.4, 9.2, 11.2 | ✅ | digital-strategy.ec.europa.eu NIS2 page, last updated 2026-11-23, read 2026-11-29. Regulator. Official EU source; no article numbers cited |
| **DORA** is Regulation (EU) 2022/2554 of 14 December 2022, in application from **17 January 2025**, covering **20 types** of financial entity plus ICT third-party providers, across ICT risk management, third-party risk, testing, incident reporting, information sharing and oversight | 3.4, 9.2 | ✅ | eiopa.europa.eu DORA page, read 2026-11-29. Regulator. Official EU agency source; the level-2 instrument list was read, not the regulation text |
| **PCI DSS** applies to entities that store, process or transmit cardholder data or sensitive authentication data **or could impact** the cardholder data environment, and validation is required at the discretion of payment brands, acquirers and compliance programmes | 1.4, 9.2 | ✅ | pcisecuritystandards.org PCI DSS page, read 2026-11-29. Standard. Direct quotation of the audience and validation statements |
| The current PCI DSS point release is **v4.0.1** | 1.4, 15 | ⚠ | The Council's page read this pass describes the **v4.x** line and links v4.x resources but does not state the current point release; v4.0.1 is the repository's ledger record (release-readiness guide, 2026-09-25). Standard |
| **MAS** TRM Guidelines - *Guidelines on Risk Management Practices - Technology Risk* - were published **18 January 2021**; **FSM-N05** and **FSM-N22** are the binding notices; sectoral TRM notices were cancelled with effect from **10 May 2024** | 9.2 | ✅ (cross-reference) | Repository's verified MAS ledger (mas_regulations_guidelines_guide.md sections 3 and 4.2, from mas.gov.sg extracts). Regulator. Held in cross-reference, not re-extracted this pass |
| A guideline's contravention attracts no criminal offence or civil penalty but affects the supervisor's risk assessment of the institution | 9.3 | ✅ (cross-reference) | Same MAS ledger, section 1. Regulator. Recorded, not re-read |
| The four registers of a control library must include owner, frequency, population, evidence, test procedure and mappings | 3.1, 8.2 | Inference | This guide's design argument; consistent with the GRC guide's control-library description. Practice design, not standards text |
| **Most governance failure is evidence failure, not control absence** | 8.1 | Inference | Argued in 8.1-8.2 from the four mechanisms; not a measured statistic and not presented as one |
| A stale crosswalk is worse than an absent one because it is a false statement with a date | 11.3 | Inference | Structural argument; no measurement claimed |
| Automated evidence changes the crosswalk's economics because one machine-readable result can serve several criteria and obligations | 8.3 | Inference | Reasoning from the mechanics recorded in audit_as_code_guide.md section 8 (cross-reference, not re-derived) |
| Cymbal Bank, its five surfaces, its register, its examination findings and its costs | 13 | Illustrative | Fictional worked example; no real institution, vendor, regulator finding, currency figure or headcount total is asserted |

### 14.1 What the Audit Shows

Three patterns are worth naming, because a claims audit that is only a table has not done its job.

**The verified core is the standards' version metadata.** Every date, release number and structural claim about the seven documents came from the issuing body's own page on one day, with the exception of ISO/IEC 27001, whose site would not render and whose structure is therefore carried on the sibling's ledger with a ⚠. That is the strongest part of the guide and it is the part a reader should trust without re-checking.

**The weakest claims are the definitional ones.** SOC 2 Type I versus Type II and complementary user entity controls are used throughout the argument and are ⚠, because the AICPA's criterion-level text sits behind a download. They are universally understood in practice and that is precisely why they are dangerous: a claim everyone believes is a claim nobody verifies. Treat them as documented practice and check the current TSC if the distinction is load-bearing for a decision.

**The argumentative claims are labelled as arguments.** The thesis, the "evidence failure" claim, the "stale is worse than absent" claim and the library design are inferences. They are presented as reasoning with a mechanism, not as findings, and a reader who disagrees with the mechanism can say where.

---
## 15. What Could Not Be Verified

Nothing below is guessed. Each entry states what was sought, why it could not be verified at a primary source in this pass, and what a reader should do before relying on the point. The list is longer than five because the gaps are real and hiding them would make the guide's confident sections less trustworthy, not more.

**1. ISO/IEC 27001:2022 - the standard's own page.** *Sought:* the publication date, the Annex A control count and the four themes, at iso.org. *Why it failed:* three URL forms were attempted (`/standard/27001`, `/standard/27001.html`, the ISO/IEC 27001 family page, and the ISO news article of 25 October 2022) and every one returned a server-side failure rather than content, so this is a site-access limitation rather than evidence that the pages do not exist. *What the reader should do:* the 93-controls-in-four-themes figure is carried in this guide on the repository's sibling record (cybersecurity_guide.md section 6.3; security_by_design_guide.md section 8.6) and marked ⚠ here. Verify at iso.org before citing a count in any document that will be audited; a control count is exactly the kind of number that gets quoted onward without re-checking.

**2. COBIT 7 - the release date and the edition status of COBIT 2019.** *Sought:* the publication date of COBIT 7 and a statement of whether COBIT 2019 remains available or is withdrawn. *Why it failed:* the ISACA COBIT resource page read on 29 November 2026 presents COBIT 7 and its structure in detail but carries **no publication date**, and no withdrawal statement for COBIT 2019 appears on the page. *What the reader should do:* this guide asserts only what the page states - COBIT 7 is presented as the current framework, with five domains and forty objectives - and asserts no date. If an edition reference matters (a procurement, a training commitment, a certification), confirm with ISACA directly. Note also that the repository's GRC guide references COBIT 2019 and flags it [verify]; that flag is now better read as "stale until re-checked" than as "uncertain".

**3. COBIT 2019's domain names and their assignment.** *Sought:* the five domain codes (EDM, APO, BAI, DSS, MEA) as COBIT 7's own domain names. *Why it failed:* the page read states "five domains and forty objectives" without enumerating them, and the codes are widely documented for COBIT 2019 rather than for COBIT 7. *What the reader should do:* treat the codes as ⚠ and as belonging to the 2019 edition until read at ISACA. The structural claim this guide actually needs - that COBIT's unit is the governance objective, not the control - does not depend on the codes.

**4. SOC 2 - the criterion-level text, Type I versus Type II, and complementary user entity controls.** *Sought:* the AICPA's own definitions of Type I and Type II and its treatment of complementary user entity controls. *Why it failed:* the **2017 Trust Services Criteria** resource page was readable and verified the five categories and the ASEC's authorship, but the criterion-level document sits behind a download that requires an account, and the SOC 2 topic pages returned only a consent-management shell to this tooling. *What the reader should do:* the Type I / Type II distinction and the CUEC carve-out are marked ⚠ as documented practice. They are used here because the argument depends on the period-versus-date distinction, which is not in serious dispute - but a governance decision that turns on the exact wording (for example, what a report's scope statement permits a user entity to conclude) should be checked against the current TSC.

**5. CIS Controls - the safeguard count and the implementation-group composition.** *Sought:* an independent count of safeguards and the IG membership. *Why it failed:* deliberately not sought at the Council's download, because the repository's sibling already verified the 18 controls and three implementation groups (cybersecurity_guide.md section 6.4), and re-deriving a count from a downloaded spreadsheet is precisely the duplication this guide argues against. *What the reader should do:* the 18/3 figures are ✅ **via the sibling's verified record**, and the version currency (v8.1) is ✅ at cisecurity.org this pass. A guide that needs per-safeguard detail should go to the Council's download, not to any summary.

**6. EUR-Lex - the NIS2 and DORA texts.** *Sought:* the Official Journal text of Directive (EU) 2022/2555 and Regulation (EU) 2022/2554, for article-level references. *Why it failed:* EUR-Lex would not render for this tooling (the ELI URL for NIS2 returned a server-side failure). *What the reader should do:* the instrument numbers, dates, sector and entity counts and transposition deadline in this guide come from the **European Commission's** NIS2 page and **EIOPA's** DORA page - both official EU sources, both read on 29 November 2026 - and **no article numbers are cited anywhere in this guide**, precisely because article-level text was not read. The legal interaction between NIS2 and DORA for a financial entity is flagged in section 9.4 as a question of law and is not asserted.

**7. PCI DSS - the current point release.** *Sought:* a statement on the Council's own page of which point release is current. *Why it failed:* the PCI DSS page read this pass describes the v4.x generation, links v4.x resources and the document library, but does not state the current point release in the text returned. *What the reader should do:* **v4.0.1** is the repository's ledger record (release-readiness guide, 2026-09-25) and is marked ⚠ here rather than ✅. Confirm at the Council's document library before quoting a version in a validation-scoping document. No PCI DSS requirement number appears anywhere in this guide, deliberately - the requirement-level text was not read, and an invented requirement number is the exact failure mode section 3.3's confidence tags exist to prevent.

**8. NIST SP 800-53 - any control count.** *Sought:* nothing, deliberately. *Why:* a control count is the single most-quoted and least-verified number in this field, it changes with every release (5.2.0 added three entries in 2025), and it answers no question this guide asks. *What the reader should do:* if a count is needed, take it from the current release at csrc.nist.gov on the day it is needed, and record the release number beside it. The same discipline applies to any framework's element count in this guide: where a number appears, it is a count the source states, and where none appears, none was read.

**9. The MAS instrument texts.** *Sought:* the TRM Guidelines text and the FSM-N05 / FSM-N22 wording. *Why it failed:* not re-extracted this pass; the facts are held in the repository's verified MAS ledger from an earlier pass's mas.gov.sg extracts. *What the reader should do:* sections 9.2 and 9.3 cite the MAS material at the level the mapping argument needs - instrument type, publication date, notice identifiers and the cancellation date of the sectoral notices - and no clause text. A compliance decision needs the instrument, from mas.gov.sg, and the MAS guide's section 4 is the better starting point than any summary.

**10. Any cost, benchmark, threshold or coverage figure.** *Sought:* nothing, deliberately. *Why:* this guide argues that governance costs people, cadence and discipline, and it makes that argument without a single currency figure, headcount total, percentage or industry benchmark, because none was verified at a primary source and a plausible invention would be cited onward as fact within a quarter. *What the reader should do:* where a decision needs a number - a remediation window, a coverage floor, a review interval - the number is institution-specific and belongs in the institution's own standard, with the reasoning recorded. This guide supplies the structures that make such numbers enforceable (sections 5.3, 11.4, 12) and deliberately supplies none of the numbers.

**11. The ISO/IEC 27001:2022 Amendment 1:2024.** *Sought:* what the amendment changes. *Why it failed:* the amendment's catalogue entry was visible in a search index, but the page itself would not render, so neither its scope nor its text was read. *What the reader should do:* treat its existence as ⚠ and its content as unknown. If a mapping was written at control-theme granularity, an amendment is unlikely to invalidate it; if it was written at control-statement granularity, check.

**A note on the tooling.** `web_search` worked on this host during this pass, and it was used to locate primary URLs; the verifications themselves were performed by extracting the issuing body's own pages. Where an extraction failed (ISO, EUR-Lex, the AICPA criterion document), the failure is recorded above as a **site-access limitation, not as evidence of absence** - the pages exist, and a reader with a browser will very likely be able to read them.

---

## 16. The Glossary, the Cross-References and the Closing Summary

### 16.1 The Glossary

| Term | Definition | Section |
|---|---|---|
| **Adoption (versus collection)** | Adoption means the framework's elements resolve to owned, evidenced controls in a maintained library. Collection means the document is named and nothing else changed | 1.1, 12 |
| **Assurance** | Independent evidence and challenge directed at somebody else's accountability; the product of the second and third lines, not a substitute for ownership (GRC guide, section 16) | 1.2, 6.2 |
| **Attestation** | A named person's signed declaration that a defined state is true at a stated date; its value is bounded by the evidence behind it and the signer's accountability | 8.3, 10.2 |
| **Axis** | The dimension of the estate a document addresses - outcome, management system, priority, governance, assurance, process, adversary behaviour. Frameworks on different axes are not alternatives | 2.1, 2.7 |
| **COBIT** | ISACA's framework for the governance and management of enterprise IT; presented at isaca.org as **COBIT 7** with five domains and forty governance and management objectives (read 2026-11-29; no date on page) | 2.3 |
| **Confidence tag** | The value on a crosswalk arrow - direct, partial, inferred, not applicable with justification - which converts an unarguable matrix into a reviewable one | 3.3 |
| **Control** | A measure that modifies the likelihood or impact of a risk; an action or mechanism, never a document or an intention | 1.2, 4.1 |
| **Control library** | The institution's structured catalogue of controls as testable objects - owner, frequency, population, evidence, test procedure, mappings - of which every framework is a view | 3.1, 8.4 |
| **Crosswalk** | The maintained mapping between the library and each framework element and each obligation, carrying an owner, a confidence tag and a review date | 3.1, 3.3 |
| **CSF** | The NIST Cybersecurity Framework 2.0, released 26 February 2024, six functions including the new Govern function, outcome-based rather than control-prescriptive | 2.2 |
| **CIS Controls** | The CIS Critical Security Controls, v8 with 18 controls in three implementation groups, current release v8.1; the implementation-priority axis | 2.2 |
| **DORA** | Regulation (EU) 2022/2554 on digital operational resilience for the financial sector, in application from 17 January 2025, covering 20 types of financial entity | 9.2 |
| **Drift** | Decay of a crosswalk by three mechanisms: publisher drift (the document revises), estate drift (the systems change), interpretation drift (the reading changes) | 11.1 |
| **Evidence** | The artefact that lets a third party conclude a control operated, for a defined population, over a defined period; not a recollection and not an attestation without a record | 8.1, 8.2 |
| **First line** | The function that owns and runs the risk, including the controls that manage it. In this guide's position, also where security engineering sits | 1.2, 6.2 |
| **Framework** | A structured set of outcomes, objectives or requirements for describing and assessing posture; a reference model until somebody makes it binding | 1.2, 1.4 |
| **Guideline** | The layer where judgement is permitted; advice, not requirement. Its characteristic failure is being enforced as mandatory | 4.5 |
| **ISO/IEC 27001:2022** | The certifiable information security management system standard, wrapping a 93-control Annex A in four themes (⚠ via the sibling ledger) and requiring a Statement of Applicability | 2.2 |
| **KRI** | Key risk indicator - a metric giving an early or current signal of a risk's level or trajectory, with a defined threshold, owner and action (GRC guide, section 9) | 10.1 |
| **Materiality** | The threshold above which an item must reach a committee; the editorial discipline that keeps a pack readable (GRC guide, section 11.4) | 1.2, 7.1 |
| **NIS2** | Directive (EU) 2022/2555 on cybersecurity, in force January 2023, transposition deadline 17 October 2024, 18 critical sectors, medium and large entities as a rule | 1.4, 9.2 |
| **NIST RMF** | The Risk Management Framework of NIST SP 800-37 Rev. 2 (December 2018): a system-level process ending in an authorization decision by a named authorizing official | 2.5 |
| **PCI DSS** | The card industry's Data Security Standard, current v4.x line; mandatory for entities handling cardholder data, with validation required at the discretion of brands and acquirers | 1.4, 9.2 |
| **Policy** | A statement of intent and mandatory requirements at the highest level, board-approved; testable only through the layers beneath it | 4.1, 4.2 |
| **Population** | The complete set of instances a control should have applied to; without it no sample can be drawn and no completeness claim can be made | 3.1, 8.2 |
| **Second line** | The independent oversight function that sets the framework, monitors, advises and challenges, and does not own the business's risk | 1.2, 6.2 |
| **SOC 2** | The AICPA's examination regime against the 2017 Trust Services Criteria - Security, Availability, Processing Integrity, Confidentiality, Privacy; a report, not a framework, and Type II addresses a period | 2.4 |
| **Standard** | A document stating requirements with a defined scope and usually a conformity route: certification, validation or examination | 1.2, 4.1 |
| **Statement of Applicability** | The artefact ISO/IEC 27001 requires, listing each Annex A control with applicability and justification - a crosswalk with a reasons column, demanded by the standard itself | 2.2 |
| **MITRE ATT&CK** | The adversary-behaviour knowledge base of tactics, techniques, groups and software; an evidence and testing tool, not a governance framework | 2.6 |

### 16.2 Cross-References - the Neighbouring Guides, by Section

Each neighbour with the specific sections this guide draws on, and what is taken.

- **[Cybersecurity](cybersecurity_guide.md)** - **section 6** (the frameworks map, lines 392-432: 6.1 the map-not-the-territory concession, 6.2 CSF 2.0, 6.3 ISO/IEC 27001:2022, 6.4 CIS Controls v8, 6.5 MITRE ATT&CK, 6.6 the map table), plus section 7 (the domains map) and section 5 (the security organisation). Taken: the verified framework detail for the four documents this guide does not re-derive. Given: COBIT, SOC 2, the RMF and the governance argument the 41-line map cannot carry.
- **[GRC in Banking](../banking/grc_in_banking_guide.md)** - **section 9** (the KRI framework: KRI versus KPI, leading versus lagging, threshold and escalation design, pruning), **section 11** (board and committee reporting: the pack, the appetite linkage, "a pack that reports everything reports nothing"), **section 5** (control design and the control framework) and **section 6** (RCSA and the assurance map). Taken: the operating-model disciplines and their vocabulary. Given: the framework-to-operating-model join, and the estate indicators in section 10.
- **[Enterprise Risk Management](../banking/enterprise_risk_management_guide.md)** - **section 6** (risk appetite: capacity, appetite, tolerance, limits; the RAS; the RAG as convention needing calibration) and section 5 (risk governance and the three lines). Taken: the appetite vocabulary, not re-derived. Given: the cyber-specific translation in section 5 and the argument that appetite is what ranks a framework.
- **[Audit as Code](../technology/audit_as_code_guide.md)** - **section 8** (evidence management: automated collection, immutable storage, versioning, hashing, manifest and packaging, retention). Taken: the mechanics. Given: the governance consequence in section 8.3 - the economics of the crosswalk, and the new failure mode of a silent evidence pipeline.
- **[Operational Resilience Framework](../banking/operational_resilience_framework_guide.md)** - **section 2** (the regulatory landscape: MAS, PRA/FCA, DORA, BCBS), section 3 (governance and accountability) and section 5 (important business services and impact tolerances). Taken: DORA as an obligation source and the resilience framing. Given: the mapping treatment in section 9.
- **[MAS Regulations and Guidelines](../banking/mas_regulations_guidelines_guide.md)** - **section 4.2** (the Technology Risk Management Guidelines, 2013/2021, published 18 January 2021), **section 3** (the notices, including FSM-N05 and FSM-N22) and section 1 (the instrument pyramid, including what a guideline's contravention does and does not attract). Taken: the Singapore instrument facts, in verified cross-reference. Given: the obligation-mapping method in section 9.
- **[Security-by-Design](../technology/security_by_design_guide.md)** - **section 8** (the regulatory frame and the verified ISO/IEC 27001 ledger record at 8.6) and section 6 (DevSecOps, where the controls this guide catalogues are actually built). Taken: the ISO record and the design-time provenance of controls. Given: the treatment of those controls as library objects with owners and evidence.
- **[Data Governance](../technology/data_governance_guide.md)** - the ownership, quality and lineage model. Taken: the argument in section 8.4 that a control library is a metadata system, and that population definitions are data definitions. Given: nothing - this is a dependency, not a division of labour.
- **[Vendor Management](../management/vendor_management_guide.md)** - third-party assessment, the assurance a supplier can provide, and exit. Taken: the context for section 2.4's inbound SOC 2 discussion - the report a bank receives from a supplier is the most common SOC 2 artefact in the estate. Given: the reading discipline (what a Type II over a period does and does not permit a user entity to conclude).
- **[InfoSec Release Readiness](../technology/infosec_release_readiness_guide.md)** - **section 4** (the standards frame: SSDF, ASVS, SAMM, SLSA, CRA), **section 5** (the record and the audit trail), **section 8** (risk acceptance and exceptions) and **section 12** (the metrics that tell you whether the gate is real). Taken: the release boundary as a control point whose evidence the library cites. Given: the framework-estate view - the gate is one producer of evidence among several, and its acceptances are one column of the register.
- **[Zero Trust Network Architecture](../technology/zero_trust_network_architecture_guide.md)** - **section 3** (NIST SP 800-207), **section 4** (the pillars) and **section 8** (the banking angle). Taken: the architecture's control content and its banking constraints. Given: the point that an architecture is not a governance framework - a zero-trust roadmap is a set of control claims, and each claim needs an owner, a test and a mapping, which is what section 3's library fields supply.
- **[Agentic GRC](../banking/agentic_grc_guide.md)** - **section 5** (the autonomy question), **section 8** (evidence and the audit trail) and **section 9** (the control framework adapted). Taken: the treatment of non-deterministic actors as governed objects. Given: the library consequence - an agent population adds a register entry and an evidence class whose determinism cannot be assumed, so the crosswalk must record which controls an agent may operate and which it may only report on.
- **[Data Compliance Frameworks](../technology/data/data_compliance_frameworks.md)** - **section 2** (the framework-by-framework deep dive) and **section 5** (common obligations across frameworks). Taken: the data-protection regime family, held where it lives. Given: the confirmation that "many regimes, one control set" is already the repository's position in an adjacent domain, and the reason section 9 covers four technology and cyber instruments rather than re-listing the privacy regimes.

### 16.3 The Closing Summary

This guide began with a measurement: a 670-line guide on cybersecurity contains 41 lines on frameworks, and its own heading concedes that this is the map rather than the territory. The measurement is not a criticism of that guide. It is the shape of the discipline: the frameworks are a map, and a map is genuinely useful, and a map is not a governance system.

The argument that follows from it is narrow and, I think, hard to escape. Seven documents, each answering a different question about the same estate. None of them is expensive. Each of them is replaceable within its own question at the cost of a mapping exercise. What is expensive, what is not replaceable, and what nobody sells in a box, is the resolution between them: one control library, owned by named people, mapped outward to every framework element and every obligation with an honest confidence tag, and reviewed on a cadence that keeps pace with publishers who revise on their own schedules.

That resolution is the crosswalk, and it fails in a specific and undramatic way. Not with a breach, but with a document that was true once, is cited anyway, and slowly becomes the institution's account of itself. The failure modes in section 12 are all versions of the same mistake: treating a document as the unit of governance when the unit is a control, an owner and a piece of evidence, over a period, against a statement of appetite that says why any of it matters.

Two things in this guide are worth carrying away if nothing else is. First, the concession: not every framework is voluntary, and where one is mandated - PCI DSS because you handle card data, NIS2 because of your sector and jurisdiction, a named framework because a supervisor said so - the mapping work does not vanish. It becomes the only way to satisfy the mandate without building a second control estate beside the first. Second, the test: pick a framework element at random and ask for the control, the owner, the last evidence and the date the mapping was reviewed. Four answers or the register is a document.

The frameworks will keep arriving. There will be a CSF 2.x, a COBIT 8, an ISO edition after 2022, a further NIS2 amendment, and each will be free and each will be presented as the thing to adopt. An institution that has built the library can absorb each of them as an intake exercise with a name against it. An institution that has not will collect another one.

**frameworks are free and largely interchangeable; governance is the crosswalk - and an organisation that cannot maintain the mapping has not adopted a framework, it has collected one.**
