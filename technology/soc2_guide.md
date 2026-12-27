# SOC 2: The Scoping Question Is the Assurance Question

**The AICPA's Trust Services Criteria and the Attestation Report Built on Them; What a CPA Firm Actually Opines On; Type I Against Type II; the Report's Anatomy; the System Boundary, Carve-Out and the Complementary Controls Nobody Reads; the Period, the Gap and the Bridge Letter; Exceptions, Qualified Opinions and What a Reader May Infer; Becoming the Auditee Without Inventing Fees; Reading a Supplier's Report as a Bank Under MAS Notice 658; ISO/IEC 27001, CSA STAR, PCI DSS and ISAE Against SOC 2; the Criticism Printed as Strongly as It Deserves; the Case Against This Guide's Own Thesis; the Cymbal Bank Worked Example; the Claims Audit; and What Could Not Be Verified**

> **Author:** Jack Liu Shurui, Solution Architect
> **Series:** Technology Guides
> **Audience:** Vendor-risk and technology-risk staff, security and solution architects, internal auditors, and the engineers who have to produce evidence for a report they did not scope - the people who read the report rather than the logo.
> **Repo:** https://github.com/jackliusr/research
> **Primary Sources (read this pass, 27 December 2026):** aicpa-cima.com for the **2017 Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy (With Revised Points of Focus - 2022)**, ASEC-established, resource page read live (the PDF itself is a free-account download; the criteria text was read from an archived copy of **TSP Section 100**, version including **March 2020** updates) ✅; aicpa.org's **SOC 2**, **SOC 1** and **SOC 3** topic pages and the SOC for Service Organizations resources page, read from Internet Archive snapshots dated **26 September 2023** (SOC 2), **28 February 2024** (SOC 1), **23 December 2023** (SOC 3) and **27 September 2022** (resources page) ✅; the AICPA's **SOC for Cybersecurity** topic page, snapshot **14 December 2026** ✅; **DC Section 300, 2020 Description Criteria** for SOC for Supply Chain, issued **March 2020** ✅; mas.gov.sg for **Notice 658** and the **Guidelines on Outsourcing (Banks)**, both published **11 December 2023** and effective **11 December 2024** ✅, and the cancelled cross-sector **Guidelines on Outsourcing** (last revised **5 October 2018**) ✅; pcisecuritystandards.org document library (**PCI DSS v4.0.1** featured) ✅; cloudsecurityalliance.org **STAR** pages ✅.
> **Last Updated:** December 2026

*The dedicated guide on SOC 2 as an assurance product rather than a security badge. Its subject is not "how to pass SOC 2" - it is what the report is, who writes it, what the opinion covers, who chose what, and what a reader is entitled to conclude on the day they read it. It covers the Trust Services Criteria and their counts; the report's anatomy; the scoping decisions that determine whether the report is worth anything; the period, the gap and the bridge letter; testing, sampling and exceptions; the readiness-to-report sequence; how a bank reads a supplier's report under its own outsourcing rules; how SOC 2 sits beside ISO/IEC 27001, CSA STAR, PCI DSS and the ISAE family; the strongest case against the report and the strongest case against this guide's own argument; a worked example at Cymbal Bank with every number shown; and an honest ledger of what this pass could not read.*

**Series / boundary.** This guide owns **SOC 2**: the Trust Services Criteria, the report's anatomy, the opinion, the scoping decisions, the period and the subservice question, and how a bank reads one. Four neighbouring documents own the material it consumes, and the division is stated once, here: [Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md) **section 2.4** owns the framework-estate comparison - the NIST CSF 2.0, ISO/IEC 27001, CIS Controls and COBIT map, and SOC 2's place in it - and this guide cross-references that placement rather than repeating it; it does not re-derive the seven-framework axis table at all. [Vendor Management](../management/vendor_management_guide.md) owns **third-party risk management and exit**: segmentation and tiering (sections 2 and 8.3), security evidence at onboarding (section 5.2), vendor audits and the right to audit (8.5), fourth-party risk (8.6), the regulatory TPRM frame (8.8) and offboarding (9). [Audit as Code](audit_as_code_guide.md) owns **evidence automation** (its section 8); this guide argues about what an auditor does with the evidence and cross-references the mechanics. [Data Compliance Frameworks](data/data_compliance_frameworks.md) owns **the data-compliance landscape**; the privacy category of the Trust Services Criteria is a control-criteria category, not a privacy regime, and the two are not interchangeable. [MAS Regulations and Guidelines](../banking/mas_regulations_guidelines_guide.md) section 4.4 owns the Singapore outsourcing instrument map in detail; this guide cites the two instruments it needs and does not re-teach them.

**Scope note on verification.** Every title, date, edition, count and quotation below carries a mark and a date. ✅ means verified this pass at the issuing body's own page, or at an archived copy of the issuing body's own document, which is named as such; ⚠ means plausible, widely documented, and **not** primary-verified in this pass; ❌ means contradicted. Where a document was gated, a form was required or a PDF would not download, the guide says so rather than filling the gap from memory: no criterion count, no fee, no timeline and no opinion sentence in this guide was written from recollection. The only institution in any example is **Cymbal Bank**, which is fictional and illustrative; no real bank, no real supplier, no real auditor and no real regulator finding appears in it.

### Reading paths

- **Vendor-risk and third-party staff** - section 2 (what it is not), section 7 (scoping), section 8 (the gap), section 11 (the five questions), section 15 (the worked file).
- **Security and solution architects** - section 4 (criteria), section 6 (anatomy), section 9 (testing), section 10 (becoming the auditee), section 12 (adjacent assurance).
- **Internal audit and assurance** - section 5 (Type I against Type II), section 9 (exceptions and opinions), section 13 (the criticism), section 16 (the claims audit).
- **CISOs, CROs and boards** - section 1, section 11, section 13, section 14.
- **General readers** - section 1, section 2, section 3, section 15.

---

## Table of Contents

1. [The Overview, the Boundary and the Thesis](#1-the-overview-the-boundary-and-the-thesis)
   - 1.1 [The One Paragraph a Banker Would Accept](#11-the-one-paragraph-a-banker-would-accept)
   - 1.2 [The Thesis and Its Corollary](#12-the-thesis-and-its-corollary)
   - 1.3 [The Gap This Guide Fills](#13-the-gap-this-guide-fills)
   - 1.4 [The Decoder - Terms This Guide Will Not Use Loosely](#14-the-decoder---terms-this-guide-will-not-use-loosely)
2. [What SOC 2 Is and What It Is Not](#2-what-soc-2-is-and-what-it-is-not)
3. [The AICPA SOC Suite and What Each Report Is For](#3-the-aicpa-soc-suite-and-what-each-report-is-for)
4. [The Trust Services Criteria and the Counts](#4-the-trust-services-criteria-and-the-counts)
   - 4.1 [The Five Categories and the Common Criteria](#41-the-five-categories-and-the-common-criteria)
   - 4.2 [The Arithmetic, Done Out Loud](#42-the-arithmetic-done-out-loud)
   - 4.3 [Where CC1 to CC9 Come From, and What Points of Focus Are](#43-where-cc1-to-cc9-come-from-and-what-points-of-focus-are)
   - 4.4 [The Criteria, Read Aloud](#44-the-criteria-read-aloud)
5. [Type I and Type II](#5-type-i-and-type-ii)
6. [The Anatomy of the Report](#6-the-anatomy-of-the-report)
7. [Scoping and the System Boundary](#7-scoping-and-the-system-boundary)
   - 7.1 [The Five Components and the Boundary](#71-the-five-components-and-the-boundary)
   - 7.2 [Carve-Out Against Inclusive, and CSOCs Against CUECs](#72-carve-out-against-inclusive-and-csocs-against-cuecs)
8. [The Period, the Gap and the Bridge Letter](#8-the-period-the-gap-and-the-bridge-letter)
9. [Evidence, Testing and Exceptions](#9-evidence-testing-and-exceptions)
   - 9.1 [A Reader's Checklist for the Tests Section](#91-a-readers-checklist-for-the-tests-section)
10. [Becoming the Auditee](#10-becoming-the-auditee)
11. [Reading a Supplier Report as a Bank](#11-reading-a-supplier-report-as-a-bank)
    - 11.1 [The Five Questions](#111-the-five-questions)
    - 11.2 [Where the Answer Lands in the File, and the Obligation It Meets](#112-where-the-answer-lands-in-the-file-and-the-obligation-it-meets)
    - 11.3 [Sentences a Reader Should Refuse to Accept](#113-sentences-a-reader-should-refuse-to-accept)
    - 11.4 [What the File Should Record](#114-what-the-file-should-record)
12. [Adjacent Assurance and Where It Differs](#12-adjacent-assurance-and-where-it-differs)
13. [The Criticism and the Counter-Argument](#13-the-criticism-and-the-counter-argument)
14. [The Case Against the Thesis](#14-the-case-against-the-thesis)
15. [The Cymbal Bank Worked Example](#15-the-cymbal-bank-worked-example)
16. [The Claims Audit](#16-the-claims-audit)
17. [What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Boundary and the Thesis

### 1.1 The One Paragraph a Banker Would Accept

SOC 2 is an **attestation report** that a service organisation commissions from an independent CPA firm. Management writes a **description** of a system it defines, chooses which of five **Trust Services Criteria categories** the examination will address, picks a **period** (or a single date), and decides whether subcontractors are examined inside the report or excluded from it; the CPA firm - the **service auditor** - then examines that description and the controls in it and issues an **opinion**. The opinion is narrow and it is worth stating exactly: it addresses the **fairness of the presentation of the description**, the **suitability of the design** of the controls described, and, for a Type II, whether those controls **operated effectively throughout the period**. It is not a certificate, not a validation, not a statement that the supplier is secure, and not a statement about anything outside the boundary management drew. It is addressed to **user entities and their auditors**, and its use is **restricted** - which is why the general-purpose sibling, SOC 3, exists.

### 1.2 The Thesis and Its Corollary

The thesis of this guide is that **SOC 2 is not a standard an organisation adopts and not a certificate it holds**. It is an attestation report commissioned over a population of controls that management itself scoped: a system description management wrote, against criteria management chose from five categories, for a period management picked, with subservice organisations management decided to carve out or include.

The consequence is that the questions which decide whether a given SOC 2 is worth anything are **scoping questions, not security questions**: what is inside the system boundary, which criteria, which period, which subservice organisations, which complementary user entity controls, and what happened in the gap between the period end and the day you read it. A reader who asks "is this supplier secure?" has asked a question the report does not answer. A reader who asks "what did management put inside the boundary, what did it leave out, and who tested the controls in the description over what dates?" is asking the question the report was designed to answer.

**The corollary.** The report is an opinion about **evidence over a period**. The single most expensive error a bank makes is reading it as a statement that **the control exists**. A control that exists is a design fact. A Type II opinion is a claim, tested on a sample, that the control operated as described, for the dates stated, out of the population the service organisation defined. The distance between those two statements is where a bank discovers, eighteen months into an outsourcing arrangement, that the encryption control in the report applies to the storage tier and not to the tape export, that the incident process tested is the security-incident process and not the payment-incident one, and that the review control found no exceptions because nobody had defined an exception to find.

A bank lives on **both sides** of this. Inbound, it reads suppliers' reports as a user entity and files them as third-party evidence. Outbound, if it operates a platform whose customers need assurance, it may have to **produce** one, which means becoming the management that writes the description and makes the scoping decisions - and discovering how much of the assurance the market thinks it is buying is actually a choice it made itself.

### 1.3 The Gap This Guide Fills

The framework-estate guide gives SOC 2 **one subsection** (its section 2.4) and one row of its axis table, and it is explicit about the limit: its own section 15 records that the criterion-level text, the Type I/Type II definitions and complementary user entity controls were all **⚠** in that pass, because the AICPA's criterion document sits behind a download and the topic pages returned a consent shell. That flag was honest and it is now partly resolvable, and this guide resolves what can be resolved:

- The **criteria text and counts are now verified** from the AICPA's own TSP Section 100 document (archived copy, read this pass), so the counts in section 4 are arithmetic on a primary document rather than on a vendor's summary.
- The **definitions of the engagement types are verified** from the same document's glossary, including the type 1 / type 2 distinction.
- The **SOC suite's five reports and their audiences** are verified from the AICPA's own topic pages, read from named archive snapshots.
- What **still could not be read** - the 2018 Description Criteria PDF, the current 2022-revision PDF itself, the AT-C section text, the standard for ISAE 3402, and the ISO catalogue entries - is listed in section 17 with the reason and the consequence.

Two things this guide deliberately does **not** do. It does not repeat the seven-framework comparison: that is [Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md) section 2.4 and its axis table, and the reader who wants "where does SOC 2 sit among the frameworks" should read that. And it does not run the third-party risk process: tiering, due diligence, contract terms, monitoring cadence, exit plans and the register are [Vendor Management](../management/vendor_management_guide.md) sections 2, 3.6, 4, 8 and 9. What this guide adds is the reading discipline that goes into that process's evidence field.

### 1.4 The Decoder - Terms This Guide Will Not Use Loosely

| Term | What it means here | The loose usage it is often confused with |
|---|---|---|
| **Attestation** | An engagement in which a practitioner expresses a conclusion on subject matter against criteria; a SOC 2 is one | "Attestation" as a synonym for "certificate", as in "we have SOC 2 attestation" |
| **Certification** | A conformity determination by a certification body against a standard - not what the AICPA produces for SOC 2 ✅ | "SOC 2 certified" |
| **Examination** | The AICPA engagement type under AT-C section 205 that produces an opinion; a readiness review is neither ✅ | "We passed the examination" (there is no pass) |
| **Opinion** | The service auditor's conclusion, bounded by the description, the criteria and the period ✅ | "The auditor approved our controls" |
| **Description criteria** | The 2018 AICPA criteria governing management's description ✅ | The Trust Services Criteria (a different document, governing the controls) |
| **Trust Services Criteria** | The 61-criterion AICPA set; 33 common criteria plus four category series ✅ | "The SOC 2 checklist" |
| **Common criteria** | CC1.1-CC9.2, the Security category, shared by all categories ✅ | "The mandatory controls" (they are criteria, not controls) |
| **Points of focus** | Guidance on characteristics of a criterion; may be customised and need not each be assessed ✅ | Requirements |
| **Period** | The window the Type II opinion is about ✅ | The report date |
| **Report date** | The date the service auditor signs; later than the period end | The period end |
| **Carve-out** | Disclosing a subservice organisation and excluding its controls from testing ✅ | "We excluded our cloud provider from scope" in a sentence of apology |
| **CUEC** | A control the **user entity** must operate | A control the supplier operates |
| **CSOC** | A control the **subservice organisation** is assumed to operate | A tested control |
| **Bridge letter** | A management letter covering the gap after a period end ⚠ | An extension of the report's opinion |

---

## 2. What SOC 2 Is and What It Is Not

**Who issues it.** The report is issued by a **CPA firm** acting as the service auditor - an "independent service auditor" in the report's own language - and it is the firm's report, not the service organisation's. The AICPA's SOC 2 topic page describes the product with the title "Report on Controls at a Service Organization Relevant to Security, Availability, Processing Integrity, Confidentiality or Privacy", intended "to meet the needs of a broad range of users that need detailed information and assurance about the controls at a service organization" and playing "an important role in: Oversight of the organization; Vendor management programs; Internal corporate governance and risk management processes; Regulatory oversight" ✅ (AICPA SOC 2 topic page, archived 26 September 2023, read 27 December 2026). The criteria are promulgated by the AICPA's **Assurance Services Executive Committee (ASEC)**, and the AICPA's resource page for the TSC states that they were established by ASEC "for use in attestation or consulting engagements to evaluate and report on controls over the security, availability, processing integrity, confidentiality, or privacy of information and systems used to provide products or services" ✅ (aicpa-cima.com resource page, read 27 December 2026).

**Who it is addressed to.** User entities and their auditors - the customers of the service organisation, and the CPAs who audit those customers. The AICPA states the point most explicitly for SOC 1, whose reports "are specifically intended to meet the needs of entities that use service organizations (user entities) and the CPAs that audit the user entities' financial statements (user auditors)" and whose "use of these reports is restricted to the management of the service organization, user entities, and user auditors" ✅ (AICPA SOC 1 topic page, archived 28 February 2024). For SOC 2 the AICPA's page states the restriction without enumerating the addressees: "Use of these reports are restricted" ✅ (SOC 2 topic page, same snapshot). The practical reading is the same: a SOC 2 is a document passed hand to hand between a supplier and its customers and their auditors, which is why every SOC 2 a bank receives arrives as a PDF with a distribution legend on it rather than as a public web page.

**What the opinion covers.** The AICPA's own glossary defines the engagement precisely: "**SOC 2 engagement.** An examination engagement to report on the fairness of the presentation of management's description of the service organization's system, the suitability of the design of the controls included in the description, and, in a type 2 engagement, the operating effectiveness of those controls." ✅ (2017 TSC, TSP Section 100, glossary). Three separate matters, then - the description, the design, and (Type II only) operating effectiveness - and **all three are bounded by the phrase "included in the description"**. The auditor opines on the controls management put in the description. There is no residual category of "other controls the auditor happened to notice".

**What it is not.** Four corrections, each of which is a sentence a bank will hear from a supplier:

| The sentence | What is wrong with it | The verified basis |
|---|---|---|
| "We are SOC 2 **certified**." | There is no certification. A CPA firm performs an examination and expresses an opinion on a description and a set of controls for a stated period; it issues no certificate and confers no designation. The AICPA's own vocabulary is "report", "examination engagement", "opinion" | AICPA SOC 2 page and TSC glossary ✅ |
| "Our SOC 2 **certifies** our security." | The opinion is on the fairness of a description and the design (and, Type II, operating effectiveness) of the controls **in that description**, against the criteria **selected**. It is not an opinion on the system's security, on residual risk, or on the adequacy of the criteria chosen | TSC glossary definition of SOC 2 engagement ✅ |
| "Our SOC 2 is a **public** document." | The AICPA states that use of these reports is restricted; the freely distributable product is SOC 3, whose "general use reports ... can be freely distributed" | AICPA SOC 2 and SOC 3 pages ✅ |
| "Our SOC 2 **has no exceptions**." | An unqualified opinion and exceptions noted in the tests of controls can coexist in the same report; the tests section reports deviations whether or not the opinion is modified | documented practice ⚠ (see section 9) |

**Why the restricted-use point matters commercially.** A SOC 3 report is a **seal**, not a report: it is the same examination expressed for a general audience. The AICPA's SOC 3 page says SOC 3 reports "are designed to meet the needs of users who need assurance about the controls at a service organization relevant to security, availability, processing integrity confidentiality, or privacy, but do not have the need for or the knowledge necessary to make effective use of a SOC 2 Report. Because they are general use reports, SOC 3 reports can be freely distributed" ✅ (AICPA SOC 3 topic page, archived 23 December 2023). The TSC glossary adds the engagement-level definition: "**SOC 3 engagement.** An examination engagement to report on the suitability of design and the operating effectiveness of an entity's controls over a system relevant to one or more of the trust services categories" ✅. So when a supplier's website displays a SOC 3 seal and its sales team claims "SOC 2 Type II", the seal proves only that a general-use report exists; the Type II claim is a claim about a restricted-use document the bank has to ask for, and read.

**The one thing the report is genuinely good for.** It is the only artefact in the third-party file that a **third party with a licence and a liability** has signed, about controls, over a period, having done work a questionnaire cannot do: inspected evidence, observed operation, reperformed a control, drawn a sample from a defined population. Everything in section 13's indictment is compatible with that sentence, and it is the reason a bank should not throw the report away - only read it for what it says.

---

## 3. The AICPA SOC Suite and What Each Report Is For

The suite is not a maturity ladder. Each report answers a different reader's question, and the questions are not interchangeable. The table below is built from the AICPA's own glossary definitions of the five engagements ✅ (2017 TSC, TSP Section 100, glossary, read 27 December 2026) and from the AICPA's topic and resource pages for each product ✅ (archive snapshots dated September 2023 to December 2026).

| Report | The AICPA's own definition (quoted) | The reader | Use | What it is not |
|---|---|---|---|---|
| **SOC 1** | An examination under **AT-C section 320**; reports "on controls at a service organization relevant to user entities' internal control over financial reporting (ICFR)" ✅ | User entities **and the CPAs who audit the user entities' financial statements** ✅ | Restricted to management of the service organisation, user entities and user auditors ✅ | Not a security report. It exists to help an auditor of financial statements, and its criteria are the user entity's ICFR |
| **SOC 2** | "An examination engagement to report on the fairness of the presentation of management's description of the service organization's system, the suitability of the design of the controls included in the description, and, in a type 2 engagement, the operating effectiveness of those controls" ✅ | User entities and their auditors; "a broad range of users that need detailed information and assurance about the controls at a service organization" ✅ | **Restricted** ✅ | Not a certification; not a public document; not an opinion on security |
| **SOC 3** | "An examination engagement to report on the suitability of design and the operating effectiveness of an entity's controls over a system relevant to one or more of the trust services categories" ✅ | Users who "do not have the need for or the knowledge necessary to make effective use of a SOC 2 Report" ✅ | **General use; freely distributed** ✅ | Not the detailed report. It carries the seal, not the control-by-control testing |
| **SOC for Cybersecurity** | "An examination engagement to report on whether (a) management's description of the entity's cybersecurity risk management program is presented in accordance with the description criteria and (b) the controls within that program were effective to achieve the entity's cybersecurity objectives based on the control criteria" ✅ | Boards, management, and a general audience of stakeholders; it is an **entity-level** programme report, not a system-level one ✅ | The AICPA describes the framework as one that "assists organizations as they communicate relevant and useful information about the effectiveness of their cybersecurity risk management programs", through which "a CPA reports on an organizations' enterprise-wide cybersecurity risk management program" ✅ | Not a service organisation's system report; not a substitute for SOC 2 and explicitly distinguished from it by the AICPA ✅ |
| **SOC for Supply Chain** | "An examination engagement to report on whether (a) the description of the entity's system is presented in accordance with the description criteria and (b) the controls stated in the description, which are necessary to provide reasonable assurance that the entity achieved its principal system objectives, were effective based on the applicable trust services criteria" ✅ | Customers of producers, manufacturers and distributors; its description criteria are a separate AICPA document (DC section 300, **2020**) ✅ | Issued **March 2020**; the 2017 TSC's own Notice to Readers records the March 2020 issuance of the new SOC examination and the conforming changes made to the criteria for it - while stating that those changes "do not alter in any way the trust services criteria used to evaluate controls in a SOC 2, SOC 3, or SOC for Cybersecurity examination" ✅ | Not a SOC 2. It reports on controls relevant to producing, manufacturing or distributing products |

**Three observations that the table makes visible.**

*First, SOC 1 is the only member whose standard is named on the AICPA's own page.* SOC 1 reports are "prepared in accordance with AT-C section 320, Reporting on an Examination of Controls at a Service Organization Relevant to User Entities' Internal Control Over Financial Reporting" ✅, and the AICPA's resource page identifies that section as part of **SSAE No. 18, Attestation Standards: Clarification and Recodification** - the clarity-redrafted attestation standards using the "AT-C" identifier ✅ (AICPA SOC for Service Organizations resources page, archived 27 September 2022). SOC 2 is performed "in accordance with the attestation standards" plus the AICPA's SOC 2 guide ✅; the TSC document itself references **AT-C section 205** and **AT-C section 105** (Concepts Common to All Attestation Engagements, the title the TSC document gives it) ✅ (2017 TSC, Notice to Readers and paragraph .A44 references). The international counterparts - **ISAE 3402** for a SOC 1-type report and the **ISAE 3000-series** for a SOC 2-type report - are ⚠ in this guide: the AICPA's own resource page confirms that its SOC 2 guide contains "a new appendix for performing and reporting on a SOC 2 examination in accordance with International Standards on Assurance Engagements (ISAEs)" ✅, which verifies that ISAE-based SOC 2 reporting exists and is supported by the AICPA, but neither the IAASB's ISAE 3402 page nor the standard text could be retrieved this pass (two IAASB/IFAC URLs returned 404; see section 17, item 3).

*Second, the suite splits by audience, not by rigour.* SOC 3 is the same examination compressed for a public reader; SOC for Cybersecurity is the same discipline applied to a whole enterprise rather than to one system; SOC for Supply Chain is the same discipline applied to a physical production system. A bank that receives a SOC for Cybersecurity report and tries to file it against a payment processor's system controls has a category error, not a documentation gap.

*Third, the naming is a trap for procurement.* "SOC 2 Type II" and "SOC 2 Type 2" are the same thing; "SOC 1" and "SSAE 18" are not synonyms but are used as if they were, because SSAE 18 is the standard the SOC 1 report is prepared under. A requirement written as "supplier must hold SSAE 18" tells a supplier with a valid AT-C 320 SOC 1 report exactly what it needs to hear, and tells a bank nothing about whether that report is relevant to a security risk it is trying to mitigate - which is section 11's problem.

---

## 4. The Trust Services Criteria and the Counts

### 4.1 The Five Categories and the Common Criteria

The current document, at the AICPA's resource page, is **"2017 Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy (With Revised Points of Focus - 2022)"** ✅ (aicpa-cima.com resource page, read 27 December 2026; the page shows "Sep 30, 2023 · 554.3 KB" and gates the download behind a free account). The 2017 criteria were established by ASEC, and the criteria text read for this guide is **TSP Section 100**, a copy of the 2017 criteria "including revisions made in March 2020" ✅. The 2022 revision changed the **points of focus**; it did not change the criteria themselves as far as this pass could verify, and the count below is taken from the March-2020 version and flagged accordingly (section 17, item 2).

The five categories, and the AICPA's own description of how they are composed, are stated in the criteria document's paragraphs .06 to .08 ✅:

- **Security** - the only category present in every SOC 2 engagement. Its criteria are the **common criteria**, and "the common criteria are suitable for evaluating the effectiveness of controls to achieve an entity's system objectives related to security; no additional control activity criteria are needed" ✅.
- **Availability, Processing Integrity, Confidentiality and Privacy** - each is examined as "a complete set of criteria" consisting of (a) the common criteria plus (b) the control activity criteria specific to that category ✅. The criteria table in paragraph .07 shows exactly this: Security carries the common criteria and "N/A" under additional category-specific criteria; the other four carry the common criteria **and** an additional series (A, PI, C, P) ✅.
- Paragraph .08 adds the important qualification: for each category addressed, all criteria for that category are usually addressed, but "in limited circumstances ... one or more criteria may not be applicable" - the document's own example is **P3.1**, which does not apply to a service organisation that does not directly collect personal information from data subjects ✅.

### 4.2 The Arithmetic, Done Out Loud

The counts are not quoted from a vendor summary. They are counted off the criteria table of TSP Section 100, and every number below is a count of criterion identifiers present in that document:

| Series | What it covers | Identifiers present | Count |
|---|---|---|---|
| **CC1** | Control environment | CC1.1 - CC1.5 | 5 |
| **CC2** | Communication and information | CC2.1 - CC2.3 | 3 |
| **CC3** | Risk assessment | CC3.1 - CC3.4 | 4 |
| **CC4** | Monitoring of controls | CC4.1 - CC4.2 | 2 |
| **CC5** | Control activities | CC5.1 - CC5.3 | 3 |
| **CC6** | Logical and physical access controls | CC6.1 - CC6.8 | 8 |
| **CC7** | System operations | CC7.1 - CC7.5 | 5 |
| **CC8** | Change management | CC8.1 | 1 |
| **CC9** | Risk mitigation | CC9.1 - CC9.2 | 2 |
| | **Common criteria total** | | **33** |
| **A** | Availability | A1.1 - A1.3 | 3 |
| **PI** | Processing integrity | PI1.1 - PI1.5 | 5 |
| **C** | Confidentiality | C1.1 - C1.2 | 2 |
| **P** | Privacy (P1.1, P2.1, P3.1-P3.2, P4.1-P4.3, P5.1-P5.2, P6.1-P6.7, P7.1, P8.1) | P series | 18 |

**33 + 3 + 5 + 2 + 18 = 61 criteria in the whole set.** ✅ (counted from TSP Section 100, criteria table and appended criteria series, read 27 December 2026). A **Security-only** SOC 2 therefore addresses **33** criteria; a **Security + Availability** SOC 2 addresses **33 + 3 = 36**; the maximum, all five categories, is 61. The privacy series is the one that surprises people: it is the largest single block in the set and it is absent from the default engagement. (Counting the privacy series requires care: the series is indexed by sub-heading P1 to P8, so the naive identifier count includes eight heading numbers and overstates the criteria; the 18 above excludes those headings.)

### 4.3 Where CC1 to CC9 Come From, and What Points of Focus Are

The criteria are **aligned to the COSO framework**. The AICPA states it in terms that can be checked: "The trust services criteria presented in this document have been aligned to the 17 criteria (known as principles) presented in the COSO framework, which was revised in 2013. In addition to the 17 principles, the trust services criteria include additional criteria supplementing COSO principle 12" ✅ (TSC paragraph .05). The mapping is explicit in the document, criterion by criterion: CC1.1 is COSO Principle 1, CC1.2 is Principle 2, and so on through CC1.5; CC2.1-CC2.3 are Principles 13-15; CC3.1-CC3.4 are Principles 6-9; CC4.1-CC4.2 are Principles 16-17; CC5.1-CC5.3 are Principles 10-12 ✅. That accounts for all **17** principles, each once, in CC1 to CC5.

CC6 to CC9 are the **supplemental criteria** the same paragraph describes, and the document names them in the order the identifiers use: "Logical and physical access controls" (CC6), "System operations" (CC7), "Change management" (CC8) and "Risk mitigation" (CC9) ✅. This is the structural fact most summaries get wrong in a way that matters: CC6 to CC9 are not arbitrary added controls. They are what the AICPA added to COSO principle 12 so that a service organisation's access, operations, change and vendor-risk controls become testable criteria rather than descriptions.

**Points of focus** are guidance, and the AICPA says so three times in the first four paragraphs. Points of focus "represent important characteristics of the criteria" per COSO; "the points of focus in this document may assist management when designing, implementing, and operating controls" and "may assist both management and the practitioner when they are evaluating whether the controls were suitably designed and operated effectively" ✅ (paragraph .03). Then the sentence that decides how a reader should treat them: "**Some points of focus may not be suitable or relevant to the entity or to the engagement to be performed.** In such situations, management may customize a particular point of focus or identify and consider other characteristics based on the specific circumstances of the entity. **Use of the trust services criteria does not require an assessment of whether each point of focus is addressed.**" ✅ (paragraph .04).

That single paragraph licenses two opposite readings, and both appear in the market. The defensible reading is that the **criteria** are the requirement and the **points of focus** are a prompt list: a service organisation must address CC6.1, and it is free to demonstrate that it has done so by means other than the point of focus the AICPA illustrates beside it. The indefensible reading, in either direction, is that a point of focus is a control requirement (it is not) or that anything not named in a point of focus is outside the criteria (it is not - the criteria text is the requirement, and CC6.1 is one sentence wide). Section 13 returns to this, because "the criteria are broad and the points of focus are not requirements" is the criticism's strongest single card and it is true.

### 4.4 The Criteria, Read Aloud

The quickest way to see why the criteria cannot be a checklist is to read a few of them verbatim. These are the AICPA's own sentences ✅ (TSP Section 100, criteria table, read 27 December 2026):

- **CC6.1** - "The entity implements logical access security software, infrastructure, and architectures over protected information assets to protect them from security events to meet the entity's objectives."
- **CC7.2** - "The entity monitors system components and the operation of those components for anomalies that are indicative of malicious acts, natural disasters, and errors affecting the entity's ability to meet its objectives; anomalies are analyzed to determine whether they represent security events."
- **CC8.1** - "The entity authorizes, designs, develops or acquires, configures, documents, tests, approves, and implements changes to infrastructure, data, software, and procedures to meet its objectives."
- **A1.1** - "The entity maintains, monitors, and evaluates current processing capacity and use of system components (infrastructure, data, and software) to manage capacity demand and to enable the implementation of additional capacity to help meet its objectives."
- **C1.1** - "The entity identifies and maintains confidential information to meet the entity's objectives related to confidentiality."

Three things follow from the text itself, and none of them needs a vendor's summary.

*The criteria are entity-level outcome statements.* Every one begins "The entity ...". They say what the entity must achieve; the **control** that achieves it is management's design, and it is the control that the auditor tests. This is why two reports on the same category can look unrecognisable beside each other, and why a bank cannot compare reports control-by-control without reading the descriptions.

*Some series are very short.* The **Confidentiality** series is **two criteria** - C1.1 and C1.2 ✅ - and C1.1 is the sentence above. "We have included Confidentiality" is therefore a claim about two criteria, one of which says the entity identifies and maintains confidential information to meet its objectives. Whether that means anything to a bank depends entirely on the controls management wrote against it. The **Availability** series is **three criteria** ✅, the **Processing Integrity** series **five** ✅, and the **Privacy** series **eighteen** ✅ - so "we covered three categories" can mean **38** criteria (Security, Availability and Confidentiality: 33+3+2), **40** (Security, Processing Integrity and Confidentiality: 33+5+2) or **41** (Security, Availability and Processing Integrity: 33+3+5), and "we covered all five" means 61.

*Breadth is mitigated by a rule, not by the criteria text.* A reader who wants to know whether a broad criterion was taken seriously must look at the **controls described against it** - the population, the frequency, the owner and the evidence the auditor tested. The criteria text was never going to carry that information, and a supplier that answers "CC6.1" to the question "how do you manage access?" has answered with a sentence from a standard rather than with a control.

---

## 5. Type I and Type II

**The distinction, in the AICPA's words.** "Similar to a SOC 1 report, there are two types of reports: A type 2 report on management's description of a service organization's system and the suitability of the design and operating effectiveness of controls; and a type 1 report on management's description of a service organization's system and the suitability of the design of controls. Use of these reports are restricted." ✅ (AICPA SOC 2 topic page, archived 26 September 2023). The glossary definition of the engagement repeats it: the SOC 2 engagement reports on the description and the suitability of design, "and, in a type 2 engagement, the operating effectiveness of those controls" ✅.

| | **Type I** | **Type II** |
|---|---|---|
| Description of the system | Yes | Yes |
| Suitability of **design** of controls | Yes - **at a specified date** | Yes - over the period |
| **Operating effectiveness** | **No** | **Yes**, over a stated period |
| The report's date line | A single date | A period, with a separate report date |
| What a reader can conclude | That the description was fairly presented and the controls were suitably designed on that day | That the description was fairly presented and the controls were suitably designed **and operated effectively throughout the period** ✅ (TSC glossary: type 2 addresses operating effectiveness) ✅ |

**How the period is chosen, and what happens just before and just after it.** The period is management's choice, negotiated with the service auditor, and it is usually chosen to align with the supplier's own reporting calendar (a fiscal year end, a common reporting cycle for its customers) rather than with any customer's risk appetite. Two boundaries matter more than the middle:

- **Just before the period starts.** Design and implementation must be in place before the first day, because a Type II can only evidence operating effectiveness where there was something to operate. A control implemented in month two of a twelve-month period has, at best, ten months of operation to test; the auditor either excludes the pre-implementation months or tests from implementation, and the report's period is the period stated, not the period the reader assumes.
- **Just after the period ends.** Nothing is examined. The report says nothing - and can say nothing - about the day after the period ends, or about the day the reader opens the file. This is the entire subject of section 8, and it is the most consequential sentence in this guide: **a Type II report is a historical document about a closed period**.

**Why a Type I is not a lighter Type II.** The tempting reading is that Type I is "SOC 2 lite" and Type II is "SOC 2 complete", so a supplier who is too small or too new for a Type II gets partial credit with a Type I. That reads the reports as points on one scale. They are different claims:

- A Type I addresses **design** at a date. Design is a question about what the control is and whether it would work if performed: does the change-management policy require approval, does the access-review procedure specify a reviewer, does the backup procedure define a restore test. A Type I opinion can be unqualified for a set of controls that has **never once been operated**.
- A Type II addresses **operation**. It asks whether the control was performed, on the population, throughout the period, and it reports what the auditor found when it sampled. That is a different kind of evidence and it fails in a different kind of way: design flaws are visible in a read of the documentation, while operating failures are visible only in a sample.
- The failure mode that matters to a bank is the one a Type I cannot see. A control that exists on paper, is documented, is approved, and is performed by nobody is **unqualified at Type I**. Reading a Type I as a small Type II converts a design statement into an operating claim that no one made.

A Type I has legitimate uses: as a first-year artefact while the first Type II window accumulates; as a snapshot for a system whose controls have just been redesigned; as a scoping device when a supplier and a customer are arguing about whether the boundary is right. What it cannot do is close a question about whether a control that protects a bank ran for the last twelve months. Both types are restricted-use documents ✅, and the AICPA places no ordering between them - the two-type structure is stated as a fact about the report, not as a maturity sequence ✅.

**Spotting which one you have, in under a minute.** Four discriminators, in order of reliability:

1. **The opinion's object.** A Type I opinion is tied to a **date**; a Type II opinion is tied to a **period** ✅ (AICPA SOC 2 page: type 2 is on "the suitability of the design and operating effectiveness of controls", type 1 on "the suitability of the design of controls"). If the sentence carries only a date, there is no operating claim in it.
2. **Whether the period line exists.** A Type II report has a period, a start and an end, stated in the auditor's report ✅ (TSC glossary) ⚠ as to layout.
3. **Whether a tests-of-controls section exists with populations and sample sizes.** A Type I has no operating test to report, so a report with a tests section full of sample sizes is not a Type I whatever the cover page says ⚠.
4. **The cover-page self-description and the supplier's own summary.** These are the least reliable and the most frequently wrong; where they conflict with the opinion's object, the opinion wins.

The practical rule for a bank's file: **record the report type from the opinion's object, not from the supplier's email**, because "SOC 2 Type II" has been used by suppliers to describe both, and the difference is a whole class of assurance.

---

## 6. The Anatomy of the Report

A SOC 2 report is a bundle, not a document. The sections appear in a conventional order, and the order is a reading order: the opinion first, then the claim it is about, then the account the claim describes, then the controls, then the tests. The section list below is **documented practice** ⚠ - the illustrative report structure lives in the AICPA's SOC 2 guide, a purchased publication that could not be read this pass - while the substance of sections 1, 2 and 3 is verified from the AICPA's own definitions ✅. The two documents that govern the halves of the report are named and verified: the **2018 Description Criteria for a Description of a Service Organization's System in a SOC 2 Report** governs the description ✅, and the **2017 Trust Services Criteria (TSP section 100)** governs the criteria ✅ (AICPA SOC for Service Organizations resources page, archived 27 September 2022).

| # | Section | Whose words | What it is for | Verified status |
|---|---|---|---|---|
| 1 | **Independent service auditor's report** | The CPA firm | The opinion, on the description's fairness, the design's suitability and (Type II) operating effectiveness; the period; the report date; the restriction on use | ✅ engagement definition; wording of the opinion itself ⚠ (see section 17, item 4) |
| 2 | **Management's assertion** | The service organisation's management | Management's written statement that the description is fairly presented and that the controls were suitably designed and, for Type II, operated effectively. This is the claim the auditor's opinion attaches to | ⚠ documented practice; the TSC glossary's definition of the engagement is consistent with it ✅ |
| 3 | **Description of the system** | Management | The system boundary, the five components, the services, the criteria, the incidental matters the description criteria require, the subservice organisations and the complementary user entity controls | ✅ description criteria document verified by name; content ⚠ |
| 4 | **Description of controls** | Management | The control objective and the control for each criterion, in the service organisation's own words - the population the auditor tests | ⚠ |
| 5 | **Tests of controls and results** | The CPA firm | Nature, timing and extent of the test for each control; the sample; the exceptions found; whether the control operated as described | ⚠ |
| 6 | **Other information** | Management | Material management attached that is not covered by the opinion (a description of a service, a statement about a future roadmap, a management letter). The auditor states that it is not covered by the opinion | ⚠ (a real and frequently ignored section: it is the part of the PDF the opinion explicitly does not reach) |
| 7 | **Management's response to exceptions** | Management | The remediating action, the date, and the promised consequence - which no auditor audits | ⚠ |

**Reading the bundle in the order it is written.** Three habits, and they are what distinguishes a reader who gets value from a reader who files the PDF:

*Read section 1 for the date and the opinion, before reading anything else.* The report date is not the period end, and the difference is dealt with in section 8. The opinion paragraph is a formula, and the formula varies: whether the opinion is on the description alone, on the description and design, or on description, design and operating effectiveness, tells you which report you have. A reader who starts at section 3 will read twenty pages of management's carefully written account of a system before learning that the period ended eleven months ago.

*Read section 2 for the claim, and section 5 for the test, and compare the two.* Management asserts; the auditor tests. An assertion paragraph is not evidence; the tests section is the auditor's account of the evidence. Where the assertion says "operated effectively" and the tests section reports two deviations in one control, both sentences are true and only one is the finding.

*Read section 6 last and read it as an advertisement.* Other information sits outside the opinion by construction. It is the natural home of "we are pursuing ISO/IEC 27001 certification next year" and "we have not experienced a material security incident" - sentences with no work behind them.

**Which document governs what, and why the confusion is common.** Two AICPA documents do two different jobs, and the report's two long sections are each governed by one of them:

- **The description criteria (2018)** govern **whether the description is fairly presented**: what management must describe, and with what candour. The AICPA's own page describes them as "intended for use by service organization management in preparing the system description and by CPAs to report on management's description in a SOC 2 examination", and as "designed to be used in conjunction with the 2017 Trust Services Criteria set forth in TSP section 100" ✅ (AICPA SOC for Service Organizations resources page, archived 27 September 2022). The same page records the transition: for descriptions dated on or before **15 December 2018**, either the 2018 or the 2015 description criteria could be used; for descriptions dated **16 December 2018 or later**, the 2018 criteria "should be used" ✅.
- **The trust services criteria (2017, TSP section 100)** govern **whether the controls are suitable and operating**. They are the yardstick for the controls, not for the prose.

The confusion is common because both documents are AICPA publications about the same examination, and because "the criteria" in a report covers both: a SOC 2 report names its **criteria for controls** (the TSC) and its **description criteria** (the DC) on the first page. A bank's requirement should name both if it is writing one, and should not accept a report that names neither.

---

## 7. Scoping and the System Boundary

### 7.1 The Five Components and the Boundary

The AICPA's list of system components is **infrastructure, software, people, procedures and data** ✅ - verified this pass in the AICPA's 2020 Description Criteria for SOC for Supply Chain (DC section 300, paragraph DC5), which requires disclosure of "Components of the system, to include i. infrastructure, ii. software, iii. people, iv. procedures, and v. data" ✅ (read 27 December 2026). The SOC 2 description criteria were not readable this pass, so the statement that the same five appear there is ⚠ (section 17, item 1); that they do is the premise of every published SOC 2 report this guide has seen, and the DC 300 text is the AICPA's own articulation of the concept.

| Component | What the AICPA's guidance says belongs in it | What a bank needs to hear it say |
|---|---|---|
| **Infrastructure** | The collection of physical or virtual resources supporting the system: the physical environment, systems, IT and related hardware, facilities, servers, storage, environmental monitoring, data storage devices and media, mobile devices, internal networks and connected external telecommunications networks ✅ (DC 300 implementation guidance) | That the environment is the one the bank's data is actually in. A description that names "cloud infrastructure" without naming regions, tenants or the provider is a boundary drawn in fog |
| **Software** | Application programs, programmable logic, system software (operating systems, middleware, utilities), database types, external-facing applications, and the nature of in-house-built applications ✅ | Which software is in scope, and therefore which change-management controls are being tested |
| **People** | The personnel involved in the governance, management, operation, security and use of the system ✅ | Whether the people in the control are the supplier's or a subcontractor's |
| **Procedures** | The automated and manual procedures ✅ | Whether the procedure described is the one performed |
| **Data** | The data flows, and as DC 300 also requires, the significant inputs used by the system ✅ | Which data the boundary covers - because a report on the system is not a report on every copy of the data |

**What is in and what is out.** The system description draws a boundary, and the boundary is management's. Nothing outside it is examined; nothing inside it is presumptively safe. The questions a bank can answer from the description are shallow and decisive: does the description name the production environment the bank's data sits in, or a subset of it? Does it name the authentication service the bank's engineers log in through? Does it name the subservice organisations the bank believes it is relying on? If the answer to any of those is no, then the report is silent on a dependency the bank has, and the silence is not a finding of safety.

### 7.2 Carve-Out Against Inclusive, and CSOCs Against CUECs

A service organisation very often runs on other service organisations - a hyperscaler, a card-network tokenisation service, a managed identity provider, a KYC utility. Management must decide, for each, whether the subcontractor's controls are **inside** the report or **carved out**. The AICPA itself calls the carve-out the common case: in the description criteria for SOC for Supply Chain, the disclosure requirements turn on whether "the entity is using the **carve-out method (most common)**" ✅ (DC section 300, DC8, read 27 December 2026).

| | **Carve-out method** | **Inclusive method** |
|---|---|---|
| What it does | The description discloses the nature of the services provided by the subservice organisation and the controls the subservice organisation is expected to perform, and **excludes** that subservice organisation's controls from the controls the auditor tests | The subservice organisation's controls are included in the description and tested |
| What the reader gets | A list of **complementary subservice organisation controls (CSOCs)**: what the supplier is assuming the subcontractor does | An opinion that reaches the subcontractor's controls |
| What the reader cannot conclude | That anyone tested the subcontractor | That the subcontractor's own other dependencies were tested |
| Which AICPA text supports it | "carve-out method (most common)" ✅ | ⚠ documented practice; the inclusive method is the alternative the description criteria contemplate |

Two pairs of acronyms get conflated, and they are the two pairs the reader most needs separated:

- **CSOCs (complementary subservice organisation controls)** are controls the **subservice organisation** is expected to have implemented. With a carve-out, the supplier's controls are designed on the assumption that these exist. The bank has to find out whether they do, usually by obtaining the subcontractor's **own** SOC 2 - which is what makes the fourth-party question in [Vendor Management](../management/vendor_management_guide.md) section 8.6 a documentary chain rather than a checkbox.
- **CUECs (complementary user entity controls)** are controls the **user entity** - the bank - is expected to implement for the supplier's controls to be effective. The supplier's controls are designed on the assumption that the customer will, for example, provision and deprovision its own users, enforce its own MFA on its single-sign-on configuration, review reports, and notify the supplier of changes to its contact list.

**What a carve-out leaves the reader unable to conclude.** This is worth stating flatly, because it is the single most overstated conclusion in third-party files:

1. **That the subcontractor's controls were tested.** They were not. The auditor tested the supplier's controls, and the supplier's controls may include a vendor-monitoring control (reviewing the subcontractor's SOC 2, tracking its certifications, reviewing its incident notices) - which is a real control, and is a control over **documentation about** the subcontractor, not a test of the subcontractor's encryption, access review or incident response.
2. **That the subcontractor's control environment supports the supplier's claims.** The CSOC list is a list of assumptions. A supplier that lists "the subservice organisation is responsible for encrypting data at rest" has told the bank where the risk is; it has not told the bank that the risk has been addressed.
3. **That the subcontractor even has a report.** A CSOC list can be satisfied by a subcontractor with an ISO/IEC 27001 certificate, a SOC 1, or nothing a bank would accept. The chain has to be walked.
4. **That the inclusive method would have solved it.** Inclusive reports are rarer, harder to produce (the supplier needs the subcontractor's cooperation and often needs to rely on the subcontractor's own auditor), and the controls tested are still the controls management wrote down.

**The scoping decision a bank should make explicit, in its own words.** Not "do you have a SOC 2?" but: *which of your subservice organisations are carved out, what are the CSOCs for each, who audits them and to what standard, and what is the evidence that the CSOCs exist?* A supplier that cannot answer the fourth clause has a CSR list rather than a control chain, and the bank's file should say so.

---

## 8. The Period, the Gap and the Bridge Letter

**The example that makes the arithmetic unavoidable.** A Type II report dated **14 November 2026** for a period ending **30 September 2026** says:

- Its period is the **365 days from 1 October 2025 through 30 September 2026**.
- Its opinion is expressed on the description, design and operating effectiveness **for that period** ✅ (TSC glossary, type 2 engagement).
- It was **issued 45 days after the period ended** (30 September 2026 to 14 November 2026 = 45 days).
- On **1 December 2026**, when the bank reads it, the report is **62 days past its period end** (30 September to 1 December 2026 = 62 days) and **17 days past its report date**.

So what does it say about 1 December 2026? **Nothing.** Not "the controls still work", not "the controls have not changed", not "we consider the report current". The report's own opinion sentence is bounded by its period. Everything a reader asserts about the 62 days after 30 September is an assertion the report does not support - and this is the mechanism by which a vendor file becomes a file of stale assurance: the PDF does not change, the calendar does, and the file date drifts away from the evidence date by a year if nobody re-reads it.

**What a bridge letter is.** A bridge letter (also called a gap letter) is a **management letter** covering the interval between the end of the last report's period and a later date. Vendor-published guidance describes the practice precisely and this guide marks it ⚠ because it is vendor-documented rather than AICPA-witnessed: the letter states the report period, states that there have been no material changes to the system of internal controls that management believes would adversely affect the conclusions in the report, explains material changes if there were any, and is typically not used to cover more than three months (Secureframe, "What is a SOC 2 Bridge Letter?", read 27 December 2026, a **vendor document**).

**Who writes it, and what it is not.** The same vendor source is unusually candid and worth quoting for the mechanism: bridge letters "are issued and signed by the organization's management and sent directly to customers. **The CPA firm that conducted the SOC audit is not involved**" - because, as the page puts it, if the supplier changed its cloud infrastructure after the audit window, the auditor "can no longer attest that the customer's environment operates in the same fashion" ✅ (vendor document, read 27 December 2026). The logical consequences:

| A bridge letter is | A bridge letter is not |
|---|---|
| A management representation about the current state, from the party being relied on | An audit opinion, or any opinion |
| Evidence that management asserts no material change since the period end | Evidence that a CPA firm tested anything after the period end |
| A short bridge (the vendor guidance says typically ≤ 3 months) | A substitute for an up-to-date report (the same vendor page says so explicitly) |
| A document with a date of its own, and an expiry | A renewal of the report it bridges |

**Roll-forward and interim testing.** Service auditors commonly test controls **interim** - over a substantial part of the period, before period end - and then **roll forward** their conclusions to the period end by enquiry about, and testing of, the intervening weeks. That is a legitimate and normal technique, and it has a consequence a reader should hold in their head: the evidence for the last part of a period may be thinner than the evidence for the middle of it, and the tests section is where the reader sees whether the report describes interim testing, reperformance at period end, or a combination ⚠ (documented practice; the AT-C section 205 requirements were not read this pass). A service organisation that changes a control between the interim test date and the period end will produce a report whose tests section contains an awkward paragraph - which is exactly why the tests section, not the opinion, is the section to read for control-level truth.

**The stale-report problem, quantified in the vendor file.** The file date, the report date and the period end are three different dates, and a bank's third-party evidence store usually records only one of them. A practical discipline, and the one section 15 applies:

1. File the **period end**, the **report date** and the **date read** as three separate fields.
2. Compute the **age at read** (report period end to date read) and treat anything past the bank's own threshold as stale, whatever the PDF says.
3. Treat a Type II plus a current bridge letter as **a weaker form** of current assurance, and record why.
4. Require a **new report on a fixed cadence** - and remember that if the supplier issues on an annual cycle, there will always be a gap, and the gap is the Bank's exposure window rather than an administrative detail.

For a bank that is outsourcing, "stale" is not a filing-quality complaint. Under the Singapore outsourcing regime discussed in section 11, the bank's own obligation is to obtain and rely on evidence about the service provider over the life of the arrangement ✅ - and a 14-month-old report with a bridge letter is an answer to a question that was asked last year.

---

## 9. Evidence, Testing and Exceptions

**How the service auditor tests.** The procedures are the ordinary procedures of an examination engagement, and the AICPA's criteria document gives them their object without naming a methodology: the practitioner is evaluating "whether the controls were suitably designed and operated effectively to achieve the entity's objectives based on the trust services criteria" ✅ (TSC paragraph .03). The four procedures in practice are **inquiry, observation, inspection and reperformance** ⚠ (documented practice; the AT-C section 205 requirements were not read this pass), and the distinctions matter to a reader because they carry different weight:

| Procedure | What it establishes | What it does not |
|---|---|---|
| **Inquiry** | That a person says the control happens | That it happened |
| **Observation** | That the control happened while the auditor watched | That it happened the other 364 days |
| **Inspection** | That a record of the control exists, with a date and a name | That the record was not created after the fact, without corroboration |
| **Reperformance** | That the auditor, doing it themselves, got the same result | That the control owner does it that way every time |

A tests-of-controls section that says "inquired of management and inspected the policy" for a control that is supposed to run monthly is a design statement dressed as an operating test, and the reader is entitled to notice. A tests section that says "reperformed for 25 of 540 terminations selected from the population" and reports two exceptions is a different category of evidence, and a better one.

**Sampling, and the denominator.** The sentence "no exceptions were noted" is meaningless without a population and a sample. The population is the complete set of instances the control should have applied to over the period (all terminations, all change tickets, all backup jobs, all alerts), and the sample is the subset tested. The reader's question is not "how many did they test?" but "**what was the population, and is it the population I care about?**" A sample drawn from the ticketing system excludes every request that arrived by email and was never ticketed; a sample drawn from the financial system excludes the shadow process. The population definition is where a control's real coverage is decided, and it is written by the service organisation ⚠ (documented practice; sampling methodology is not fixed by the TSC ✅ in the sense that the criteria prescribe no sample size).

**The definition of a deviation.** A deviation (an exception) is an instance in which the control did not operate as described, on an item in the sample. Three things follow that a reader should not blur:

- A deviation is a **finding about an instance**, not a conclusion about the control. Two of twenty-five is a rate of 8% in that sample; the auditor's conclusion about whether the control operated effectively throughout the period is a judgement, and the report states it.
- A deviation is not necessarily a **misstatement** of the description, and it is not necessarily a modification of the **opinion**. An unqualified opinion can stand beside exceptions noted in the tests, when the auditor concluded the control still operated effectively despite them ✅ as a structural possibility; ⚠ on the precise thresholds, which live in the AT-C sections and the AICPA guide.
- A deviation in a **key control** with no compensating control is the one that should change a bank's mind. A deviation in a key control with a documented compensating control is a paragraph to read slowly, not to skim.

**Qualified, adverse, and "exceptions noted": three different things, and what each permits the reader to infer.**

| What appears | Where it appears | What a reader may infer | What a reader may not infer |
|---|---|---|---|
| **Unqualified opinion** | The auditor's report, section 1 | The auditor concluded the description was fairly presented, the controls suitably designed and, Type II, operated effectively throughout the period | That no deviations were found. The tests section may report exceptions that did not, in the auditor's judgement, change the conclusion |
| **Exceptions noted in the tests of controls** | The tests section, section 5 | Specific instances in which a control did not operate as described, with management's response and, usually, remediation status | That the opinion is modified. It may not be |
| **Qualified opinion** | The auditor's report | The auditor's conclusion is qualified: the matter described is a departure that is material but not so pervasive as to void the report. It is usually stated as "except for" the matter described | That the rest of the report is unaffected in substance. The qualification names the area; the reader should treat the qualified area as unassured |
| **Adverse opinion** | The auditor's report | The auditor concluded the description is not fairly presented, or the controls were not suitably designed or did not operate effectively, and the matter is pervasive | That the report is worthless. An adverse opinion is *information*: it tells the reader exactly what failed and that somebody independent concluded it failed |

⚠ The three opinion forms and the terminology above are **documented practice**: the AT-C section prescribing the modification language was not read this pass, and this guide deliberately prints no opinion sentence, no paragraph number and no illustrative wording (section 17, item 4). What **is** verified is that the opinion's subject matter is bounded as stated ✅ and that exceptions are reported in the tests ✅ as a matter of the report's structure ⚠. The practical instruction, and the one that survives the flag: **read the tests section before the opinion, and read the opinion's scope sentence before anything else.**

### 9.1 A Reader's Checklist for the Tests Section

The tests section is where the report stops being a description and becomes an account of work. For each control, a reader should be able to find the following; the right-hand column is what its absence usually means.

| Element | What to look for | What its absence usually means |
|---|---|---|
| **Criterion reference** | Which criterion the control addresses | The control is decorative, or the mapping was left to the reader |
| **The control, in management's words** | The described control, matching section 4 of the report | A mismatch between description and test - the auditor tested something else |
| **Nature of the test** | Inquiry, observation, inspection, reperformance - and which combination | A design statement offered as an operating test |
| **Population** | The complete set of instances the control should have applied to | A sample of convenience, or a test that cannot fail |
| **Sample size and selection** | How many, and how chosen | A number with no denominator |
| **Exceptions** | Instances, dates, what happened, how it was handled | "No exceptions" with no sample |
| **The auditor's conclusion per control** | Effective, or effective notwithstanding, or not effective | A conclusion stated only for the whole report |
| **Management's response** | Remediation, date, owner | An exception with no response - which no reasonable file should accept |

A tests section that answers all eight for every control is expensive to produce and is the reason a report costs what it costs. A tests section that answers two or three of them for a handful of controls is a description with a signature on it, and the file should record that as the reader's judgement rather than as the auditor's.

---

## 10. Becoming the Auditee

**Readiness assessment against examination.** The two are different engagements with different outputs, and the cleanest primary basis for saying so is the AICPA's own sentence about the criteria: they are established "for use in **attestation or consulting engagements** to evaluate and report on controls" ✅ (aicpa-cima.com TSC resource page, read 27 December 2026). An **attestation** yields an opinion and a restricted-use report; a **consulting** engagement yields advice and no opinion. A readiness assessment is the consulting kind: it maps the organisation's existing controls to the criteria, finds the gaps, and produces a plan. It is **not a pre-audit** that guarantees a result, and it produces no document a bank should accept as assurance.

This is worth stating because the market blurs it. One compliance-automation vendor's page describes a readiness assessment as "**an examination performed by a service auditor**" and says the auditor will "issue a letter summarizing their findings" ⚠ (vendor document, read 27 December 2026 - a vendor claim, not an AICPA position). A readiness assessment that issues a letter is a consulting deliverable with a letter; the word "examination" is an AICPA term of art for an engagement that produces an opinion, and a vendor using it for a readiness exercise is using the vocabulary of assurance for a service that carries none. The bank should ask for the report and the period, not the letter. (Whether the AICPA publishes separate readiness-assessment guidance could not be verified this pass - section 17, item 5.)

**The sequence from boundary to first report.** Six steps, in order, and the order is not optional because each step consumes the previous one's output:

1. **Decide whether to be examined at all**, and for whom. This is a commercial question (which customers are asking, and what will they accept) before it is a control question.
2. **Draw the boundary.** Which services, which environments, which entities, which locations. Everything downstream - controls, evidence, tests - is scoped by this paragraph. A boundary drawn to make the first report cheap is a boundary the first customer will read through.
3. **Choose the categories** and therefore the criteria: Security alone (33 common criteria ✅), or Security plus Availability, Processing Integrity, Confidentiality and/or Privacy (up to 61 criteria in the full set ✅). Choose Privacy only if the organisation is prepared for the 18-criterion P series ✅, and do not write "Confidentiality" into the description as prose without putting the C series (2 criteria ✅) in scope.
4. **Write the description to the description criteria and build the control set** to the criteria: for each criterion in scope, at least one control, an owner, a frequency, a population, an evidence artefact.
5. **Operate the controls for a period**, collecting the evidence. This is the step that cannot be compressed, because a Type II is an opinion about a period and the auditor needs a period to sample from. A Type I can be obtained faster because it tests design at a date ✅; a first Type II cannot.
6. **Choose the auditor and the period, then be examined.** The period should align with the customer cycle if the objective is a continuously current report rather than a single good year.

**What drives effort and cost - named, not numbered.** This guide prints no fee, no timeline and no headcount, because none was verified at a primary source and a plausible number would be quoted onward as fact. (The same discipline is stated in the framework-estate guide's section 15, item 10.) What drives cost, in the order it drives it:

- **The boundary.** A boundary that includes every environment, every region and every subsidiary multiplies populations, and populations drive sample sizes and therefore testing hours.
- **The number of categories.** Each additional category adds criteria (3, 5, 2 or 18 ✅) and therefore controls, and the Privacy series in particular is a large commitment.
- **The number of controls and the quality of the population data.** Populations that must be assembled by hand for every test are the largest single driver of auditor hours and of management's own effort.
- **The state of the evidence, not the state of Security.** This is the counter-intuitive one: the cost driver is whether the evidence already exists in a system of record. An organisation with excellent controls and no evidence pipeline pays more than an organisation with adequate controls and good pipelines.
- **The number of subservice organisations and the method chosen.** Inclusive scoping requires cooperation that is political as much as technical; carve-out requires CSOC management and a chain of subservice reports to maintain.
- **Prior-year findings and remediation.** A first year after a bad year is more expensive than a first year.
- **The auditor's model and the organisation's maturity.** Scaled audit approaches and readiness support change the shape of the cost, which is where the automation platforms sit (below).

**The evidence set a first-year auditee has to produce.** The criteria say what must be achieved; they do not say what the auditor will ask to see. The recurring evidence classes, in the order they usually become a problem ⚠ (documented practice, not a criteria requirement):

| Control family | The evidence the auditor will sample from | Why first-year programmes fail here |
|---|---|---|
| Access provisioning and removal | Terminations list with dates; tickets; the review sign-off | The terminations list is assembled from HR, the tickets live in IT, and nobody kept the join |
| Access review | The campaign export, the reviewer's decisions, the remediation tickets | The review happened in a spreadsheet that was overwritten next quarter |
| Change management | Change tickets, approvals, test evidence, deploy logs | Deployments that bypassed the ticket (hotfixes, configuration changes) |
| Monitoring and alerting | Alert records, triage timestamps, escalation evidence | The population is 40,000 alerts and nothing separates the security ones |
| Incident response | Incident register, post-incident reviews, notification records | The register begins when the audit begins |
| Backup, restore and availability | Job logs, restore-test records, capacity reports | Backups were never restored, so there is no evidence the test happened |
| Vendor management | Vendor register, reviews, the vendors' own reports | The reviews are a file of PDFs with no dates and no conclusions |
| Training and policy | Completion records, policy approvals and version history | The policy was rewritten for the audit, with one version in the repository |
| Encryption and key management | Configuration exports, key rotation records, key ceremony minutes | Key management was outsourced and the supplier's CSOCs were never obtained |

Two observations. First, the pattern of first-year failures is **evidence failure, not control absence** - the same point the [framework guide](cybersecurity_governance_frameworks_guide.md) section 8.1 makes about governance. Second, the auditor samples from the population; a population assembled from four systems is the single most expensive artefact to produce.

**Whether the compliance-automation tools change what the auditor does.** No, and the honest answer has two halves. The tools (Vanta, Drata, Secureframe and the rest) change what the **auditee** does: they connect to cloud and identity systems, collect configuration evidence continuously, hold policies and training records, and produce a control register and an evidence store that an auditor can sample from. Their own marketing claims exactly this - "integrations, evidence collection, and built-in auditor access" ⚠ (Vanta, "SOC 2 compliance requirements", vendor document, read 27 December 2026) - and it is a real reduction in the cost of *producing* evidence, which is one of the cost drivers above.

What they do **not** change is the examination: the criteria are the same 33-to-61 ✅, the opinion is the same opinion ✅, the tests are the auditor's, the sample is the auditor's, and the report is the auditor's. Three failure modes follow, and a bank receiving a report from a supplier that uses a platform should expect to see them in the tests section:

- **Evidence volume mistaken for evidence quality.** A dashboard screenshot is evidence of a configuration at a timestamp; it is not evidence that the control was performed by a person, on a population, throughout the period. Controls that are inherently manual (access reviews, incident response, change approval) are not automated by the platform.
- **The same tool on both sides.** Where the auditor consumes the auditee's platform directly, the reader should ask what independent procedure the auditor applied to the platform's output. The platform is the auditee's system of record; the auditor's reperformance is what makes it evidence.
- **Controls rewritten to fit the tool.** A criterion is satisfied by a control, and a tool can only evidence what its integrations see. Where the described control is "the platform checks it", the reader should ask who reads the check and what happens when it fails.

The evidence-automation mechanics - collection, immutability, versioning, hashing, manifests - are [Audit as Code](audit_as_code_guide.md) section 8 and are not re-derived here. The reading discipline this guide adds is short: **automation changes who carries the cost of the evidence, not who carries the risk of the opinion.**

---

## 11. Reading a Supplier Report as a Bank

### 11.1 The Five Questions

A bank reading a supplier's SOC 2 Type II asks five questions, in this order, and each one is answerable from the report in under five minutes. This is the operational form of the thesis.

| # | Question | Where the answer is | The most common wrong answer |
|---|---|---|---|
| 1 | **Which criteria?** | The auditor's report and the description: which of the five categories are named, and therefore whether the criteria in scope are 33, 36 or up to 61 ✅ | "It's a SOC 2, so it's Security" - when the bank's requirement was Confidentiality and the C series (2 criteria ✅) is not in scope |
| 2 | **Which period?** | The opinion sentence and the period line | "It's dated November, so it's current" - the date is the report date, not the period end (section 8) |
| 3 | **Which opinion?** | The opinion paragraph, read for its scope sentence and for any qualification | "It's unqualified, so there were no exceptions" - the tests section decides that (section 9) |
| 4 | **Which subservice organisations were carved out?** | The description's subservice section and the CSOC list | "Our cloud provider is covered" - it is listed as an assumption, not tested (section 7.2) |
| 5 | **Which CUECs apply, and are they ours?** | The description's complementary user entity controls, mapped to the bank's own control register | "The vendor covers this" - the CUEC list is usually the place where the bank's own obligation is written down and unowned |

### 11.2 Where the Answer Lands in the File, and the Obligation It Meets

The five answers land in the third-party risk file, and the process that owns that file is [Vendor Management](../management/vendor_management_guide.md) - section 5.2 for the onboarding evidence, section 8.4 for continuous monitoring, section 8.5 for the right to audit, section 8.6 for fourth-party risk, section 8.8 for the banking regulatory frame, section 9 for exit. This guide does not re-teach the process. It supplies the reading that goes into the evidence field, and it names the Singapore obligation that makes the reading a requirement rather than a preference.

**The Singapore instruments, verified this pass** ✅ (mas.gov.sg, read 27 December 2026):

- **MAS Notice 658, Management of Outsourced Relevant Services for Banks** - published **11 December 2023**, effective **11 December 2024**, issued pursuant to Banking Act 1970 section 47A(2), (4), (6), (7) and (12). It sets out "the requirements that a bank in Singapore has to comply with for the purposes of managing the risks associated with the bank's outsourced relevant services" ✅.
- **Guidelines on Outsourcing (Banks)** - published **11 December 2023**, effective **11 December 2024**, applying to all banks and merchant banks in Singapore, excepting the exempted Outsourced Relevant Services in Annex D of Notices 658 and 1121 ✅.
- The older cross-sector **Guidelines on Outsourcing** is marked **[Cancelled]** on MAS's own page, last revised **5 October 2018** ✅. A bank still citing "the MAS Guidelines on Outsourcing" without qualification is citing a withdrawn document; the Crossref: [MAS Regulations and Guidelines](../banking/mas_regulations_guidelines_guide.md) section 4.4 and its notice table (Notices 658 and 1121, the 11 December 2024 FAQ).

**What the instruments actually say about audit reports** - the paragraphs that turn a SOC 2 from a nice-to-have into a documentary obligation ✅ (read from the Notice and Guidelines PDFs, 27 December 2026):

| Provision | What it requires |
|---|---|
| **Notice 658, paragraph 7.1(d)** | Before obtaining a material ongoing outsourced relevant service, the bank must have an outsourcing agreement containing terms achieving the effect of a requirement that the Authority, or an auditor appointed by the Authority, be allowed to audit the books, systems and premises of the service provider ✅ |
| **Notice 658, paragraph 9.1** | "A bank in Singapore must conduct independent audits on each of its material ongoing outsourced relevant services ... at least once every three years" ✅ |
| **Notice 658, paragraph 9.3** | The bank must, on request by the Authority, provide copies of, or access to, the reports of those independent audits within such time as MAS specifies ✅ |
| **Guidelines on Outsourcing (Banks), paragraph 3.9.2** | A bank "should also obtain copies of any report and finding made on the service provider and its sub-contractors, whether produced by the service provider's or its sub-contractors' internal or external auditors, or by agents appointed by the service provider and its sub-contractor, in relation to the outsourcing arrangement" ✅ |
| **Guidelines 3.9.4** | Independent audits and/or expert assessments should be conducted; scope "should include an assessment of the service providers' and its sub-contractors' security and control environment, incident management process ... and the Bank's observance of the expectations in these Guidelines" ✅ |
| **Guidelines 3.9.5** | The independent audit or expert assessment "may be performed by the Bank's internal or external auditors, **the service provider's external auditors** or by agents appointed by the Bank (e.g. audits commissioned by multiple Banks using the same service provider)" ✅ |

That last row is the whole SOC 2 question in a sentence: a supplier's external auditor's report is a **recognised form** of the evidence a bank may use to meet its independent-audit expectation - which is precisely why the report has to be read for period, criteria, opinion, carve-out and CUECs rather than filed as a badge. And paragraph 3.9.5 ends with the obligation that most often falls through: "Actions taken by the service provider to address the audit findings should be appropriately **validated by the Bank before closure**" ✅. An exception noted in a tests section is not closed by the supplier's remediation paragraph; it is closed by the bank's validation.

### 11.3 Sentences a Reader Should Refuse to Accept

A short table, because these sentences arrive in writing, in emails and in supplier questionnaires, and each has a correct replacement.

| The sentence | Why to refuse it | What to ask for instead |
|---|---|---|
| "We are SOC 2 Type II certified." | Not a certification; a report with an opinion for a period ✅ | The report: opinion, period, report date |
| "SOC 2 means we are secure." | The opinion covers the description, design and operating effectiveness of the controls **in the description**, against the criteria selected ✅ | The system description's boundary and the criteria list |
| "Our SOC 2 covers everything." | The boundary is management's; the description criteria require the boundary to be described ✅ | The boundary statement, and the subservice list |
| "The report is current." | Dated reports have period ends; the period end is the date that matters (section 8) | Period end, report date, bridge letter date and its expiry |
| "There were no exceptions." | Exceptions are reported in the tests section; an unqualified opinion does not imply their absence ⚠ | The tests-of-controls section, in full |
| "Our cloud provider is included." | If carved out, its controls are assumptions (CSOCs), not tested controls ✅ | The carve-out list, the CSOCs, and the subcontractor's own report |
| "The auditor reviewed our subprocessors." | A vendor-monitoring control is a control over evidence about the subprocessor ⚠ | Evidence of the control's population and sample |
| "It's fine for our outsourcing register." | The bank's obligation is to obtain, read and validate - Notice 658 paragraph 9.1/9.3 and Guidelines 3.9.2/3.9.4 ✅ | The five answers in 11.1, recorded against the vendor entry |
| "The readiness assessment was an examination." | ⚠ A vendor usage; an examination produces an opinion, a readiness exercise produces advice ✅ (TSC: attestation **or consulting**) | The report itself, or nothing |

### 11.4 What the File Should Record

The vendor record should carry the answers as fields, not as a link to a PDF. A minimum set, and each one exists because the badge hides it:

| Field | Why it exists |
|---|---|
| Report type and opinion, with the opinion's scope sentence | Type I and a qualified Type II are different products, and "SOC 2 Type II" spans both |
| Period start, period end, report date, date read | Three dates, not one. Age at read is computed from the period end (section 8) |
| Categories in scope, and criteria count | 33 at the minimum, 61 at most, 36 for the common Security-plus-Availability scope ✅ - the bank's requirement is compared against the count, not the label |
| Categories the bank required but the report does not cover | The scope gap is a risk decision with an owner, not a note |
| Boundary: services, environments, locations | What the report is even about |
| Carved-out subservice organisations, CSOC count, and whether each subcontractor's own report is held | The fourth-party chain (section 7.2; [Vendor Management](../management/vendor_management_guide.md) section 8.6) |
| CUECs: count, mapped controls, evidence status | Usually the only place the bank's own obligations appear |
| Tests: controls tested, controls with exceptions, exceptions per control, bank validation status | An exception is closed by the bank's validation, not by the supplier's response ✅ (Guidelines 3.9.5) |
| Bridge letter date, coverage and expiry | A 61-day letter read on day 62 is an expired letter |
| Next report expected, and the refresh owner | The file's own expiry date |
| Outsourcing classification (material ongoing outsourced relevant service or not) and the paragraph relied on | Notice 658 paragraph 9.1's three-year expectation ✅ is met by evidence, not by a filing |

A bank that holds these fields has done the ten-minute read once and can defend it; a bank that holds a PDF and the word "SOC 2" has the marketing document.

---

## 12. Adjacent Assurance and Where It Differs

A bank's vendor file receives several artefacts that all look like "security assurance". They are not substitutes for each other, and the substitution errors run in both directions.

| Instrument | Who issues | What it asserts | What it does not do | Status |
|---|---|---|---|---|
| **SOC 2 Type II** | CPA firm (service auditor) | Opinion on the fairness of management's description, the suitability of design and the operating effectiveness of the controls in it, over a period, against the criteria selected ✅ | Certify; cover the boundary's outside; cover carved-out subservice organisations | ✅ this guide |
| **SOC 2 Type I** | CPA firm | Description and suitability of design **at a date** ✅ | Say anything about operation over a period | ✅ |
| **SOC 3** | CPA firm | Suitability of design and operating effectiveness, in a **general use** report ✅ | Provide the detail a bank needs; carry the tests | ✅ |
| **ISO/IEC 27001 certificate** | An accredited certification body | That an information security management system conforms to the standard, within a stated scope, for a certification cycle ⚠ | Express an opinion on a described set of controls over a period; carry a tests-of-controls section with populations and samples. Certification is of the **management system**, not of the control population | ⚠ (iso.org would not render this pass; the repository's verified record for the standard - 93 Annex A controls in four themes - is carried at [Security-by-Design](security_by_design_guide.md) section 8.6 and in the [framework guide](cybersecurity_governance_frameworks_guide.md) section 2.4) |
| **ISO/IEC 27017 and ISO/IEC 27018** | ISO/IEC | Cloud-specific information security controls and controls for personally identifiable information in public clouds, expressed as additions to the ISO/IEC 27001 family ⚠ | Stand alone as an assurance report. They are standards, not opinions: an organisation "applying" 27017 is claiming alignment, and a certificate against them is still a certificate of a management system | ⚠ not verified at iso.org this pass (section 17, item 6) |
| **CSA STAR** | CSA, with a certification body or auditor for Level 2 | **Level 1**: a published CAIQ self-assessment, "without a third-party audit" ✅. **Level 2 Certification**: "extends an existing ISO/IEC 27001 certification with cloud-specific controls" ✅. **Level 2 Attestation**: "adds cloud-specific assurance to the SOC 2 reporting model" ✅ | Level 1 asserts nothing independently verified. STAR listing is public by design, which is a different use case from a restricted report | ✅ cloudsecurityalliance.org STAR pages, read 27 December 2026 |
| **PCI DSS AoC** | The assessed entity, with a QSA or ISA validating adherence | That the entity's PCI DSS assessment for a defined scope was completed and, where applicable, that a QSA "validate[d] an entity's adherence to PCI DSS" ✅ | Act as a SOC 2. The scope is the cardholder data environment, the requirement set is prescriptive, and the document is a compliance attestation rather than an opinion on a described system | ✅ QSA programme page read 27 December 2026; the AoC form itself ⚠ (not read); the Council's document library features **PCI DSS v4.0.1** ✅ |
| **ISAE 3402 / ISAE 3000 (Revised)** | Practitioner under IAASB standards | The international counterparts of the SOC 1-type and SOC 2-type engagements ⚠ | Anything different in kind from their AICPA counterparts. The AICPA's SOC 2 guide includes an appendix "for performing and reporting on a SOC 2 examination in accordance with International Standards on Assurance Engagements (ISAEs)" ✅; the standard texts were not retrievable this pass | ⚠ (section 17, item 3) |

**What a bank should not substitute for what.**

- **A certificate is not a report.** An ISO/IEC 27001 certificate and a SOC 2 Type II answer different questions - "does a management system conform" against "did these controls operate over this period, on this population, against these criteria". Where a supplier offers a certificate in place of a report, the correct response is not "we don't accept certificates" but "we asked a different question: the certificate's scope is the ISMS, not the population". The [framework guide](cybersecurity_governance_frameworks_guide.md) section 2.4 and the [vendor management guide](../management/vendor_management_guide.md) section 8.7 both make the point that the certification layer is evidence of a programme, and a programme is not a control population.
- **A SOC 3 seal is not a SOC 2 report.** It is a public compression of it ✅. Accepting the seal in a due-diligence file because the full report is "available on request" means the file contains an assertion that a report exists and no evidence about what is in it.
- **A STAR Level 1 listing is not assurance.** The CSA's own page says it is a self-assessment published "without a third-party audit" ✅. STAR Level 2 Attestation is closer to usable because it is "SOC 2 + CCM" ✅ - a SOC 2 with cloud controls matrix criteria added - and the bank still reads the report beneath it.
- **A PCI DSS AoC is not a security report.** It is scoped to cardholder data, it is prescriptive, and its validation route is a QSA's assessment rather than an opinion on a described system ✅. A supplier that is PCI compliant and has no SOC 2 can be perfectly appropriate for a card-processing function and inappropriate for a system that holds the bank's customer records.
- **An ISAE 3402 report is not a SOC 1 the bank should accept blind.** ISAE 3402 is the international counterpart ⚠, so for a supplier audited in another jurisdiction it may be the only available report type; the reading is identical (period, criteria, opinion, carve-out, complementary controls), and the bank should be aware that the reporting threshold and terminology differ from AT-C section 320's ⚠.

---

## 13. The Criticism and the Counter-Argument

Stated as a competent adversary would state it, in their strongest form rather than a straw one.

**The indictment.** SOC 2 is a document that management commissions and management scopes, and the market treats it as a certificate. Its parts:

1. **The criteria are broad and the points of focus are not requirements.** CC6.1 is a single sentence about logical access; the substance a reader imagines sits in the points of focus, and the AICPA says in terms that "use of the trust services criteria does not require an assessment of whether each point of focus is addressed" ✅. A service organisation can satisfy the criteria text at a level of abstraction that satisfies nothing.
2. **Management chooses the criteria.** Security is mandatory ✅, but Availability, Processing Integrity, Confidentiality and Privacy are chosen ✅, and a supplier whose customers wanted Confidentiality will report on Security and describe confidentiality in prose.
3. **Management chooses the period.** Twelve months, three months, or the six weeks since a redesign. The examiner does not choose the window; the report is about the window management picked ✅ (the period is a property of the report as stated).
4. **The system description is management's own account.** It is management's words about management's boundary, and the first twenty pages of a SOC 2 are an argument, not a finding.
5. **A clean report over a quiet period proves little.** A small supplier with a narrow boundary, no incidents, one environment and 33 criteria has a report whose "no exceptions" reflects the sample and the population far more than the risk.
6. **The reader cannot see the workpapers.** The populations, the sampling rationale, the exception judgements and the auditor's reasoning are behind the opinion. The reader sees the conclusion and the tests table, and the tests table is management-and-auditor prose.
7. **The cost is real and the assurance is narrow.** The money is spent, the report is restricted-use ✅, the period ends, and the value to the customer is a historical opinion about a boundary it did not audit.
8. **"The report is a marketing document with an opinion stapled to it."** The description is written to be shown to prospects; the "other information" section is outside the opinion by construction; the remediation paragraphs in the tests section are un-audited; and the whole artefact is usually distributed with a "please read the fine print about restricted use" and a sales email.
9. **The examiner is paid by the examined.** The service organisation selects the CPA firm, negotiates the scope, pays the fee and receives the report. That is the standing structural critique of every management-commissioned attestation, and it is not answered by saying that practitioners have independence rules - it is answered only by the fact that the rules exist and are enforced, which is a claim about the profession rather than about this report.

Every one of those nine is true, and none of them is rebutted by saying "SOC 2 is the industry standard".

**The counter-argument, printed with equal force.**

1. **It is the only independent check most suppliers will ever submit to.** A supplier's alternative evidence, in practice, is a questionnaire it answers about itself, or a certificate about a management system. SOC 2 is the only artefact in which a licensed third party who owes a duty to professional standards has inspected evidence, observed operation, selected a population and reported what it found.
2. **Some scoping constraints are not management's to set.** Security is mandatory in every SOC 2 ✅; the 33 common criteria include control environment, risk assessment, monitoring, access, operations, change and vendor risk ✅; and for any category selected, the AICPA's position is that a complete set of criteria for that category is addressed unless a criterion is genuinely inapplicable by the document's own rule ✅. "Management picks the criteria" overstates the freedom to the point of caricature for the mandatory core.
3. **The description is constrained too.** The description is written against the AICPA's own description criteria ✅, and the auditor opines on the **fairness of its presentation** ✅. A boundary that omits a production environment or a subservice organisation with material controls is a misdescription, and a misdescribed scope is the auditor's finding to make.
4. **Points of focus are not the only substance.** The AICPA added CC6 to CC9 to COSO principle 12 precisely so that access, operations, change and vendor risk became criteria rather than prose ✅: 18 supplemental criteria in the common set ✅. The criteria are broad because they must apply to a one-product SaaS company and a global payments processor, not because they are empty.
5. **The opinion is about operation, not about frames.** Type II addresses "operating effectiveness" over a period ✅ - tested by an independent party on a sample the reader can see described. That is a different and stronger claim than the certificate the criticism compares it against, which addresses a management system's conformity.
6. **The criticism is an argument for reading, not for discarding.** Everything in the indictment above - which criteria, which period, which opinion, which carve-out, which CUECs - is a check a customer can make in ten minutes on documents it already has (section 11.1). The critique that scoping determines value is the strongest possible argument for a scoping checklist, not for falling back on a questionnaire, which is strictly worse: less independent, less specific and less falsifiable.
7. **The alternative to a narrow opinion is not a broad opinion; it is no opinion.** A bank that requires "SOC 2 plus everything it does not cover" has either to run 200 supplier audits a year itself or to accept the same report it rejected. The narrowness is the price of the user entity being able to rely on something specific.
8. **The independence critique is a critique of the profession, not of the reporting format.** The engagement is performed under the AICPA's attestation standards ✅ and by a firm subject to independence requirements and peer review; a bank can ask which firm signed and check it. That does not dissolve the fee motive - a known, regulated conflict is still a conflict - but it distinguishes this artefact from a self-assessment, where the payer writes the answer with no third party in the room.

**The honest settlement.** The report is not worthless and it is not a guarantee. It is a **scoped, dated, independent opinion about a described population of controls**, and its value to a bank is almost entirely a function of whether the bank does the ten-minute read. A bank that does not do the read is buying the marketing document; a bank that does is buying the opinion, and the opinion is the only thing in the file that a third party with a licence signed.

---

## 14. The Case Against the Thesis

This guide's thesis is that SOC 2 is a scoping instrument rather than a security attestation, and that the decisive questions are scoping questions. Printed as strongly as the evidence allows, the case against it is this.

**1. The thesis understates the opinion.** The opinion is not only about a description. For a Type II, the practitioner reports on the **operating effectiveness** of the controls over a period ✅, having tested them. "Management's scoping document with an opinion stapled to it" (the adversary's line in section 13) and "a scoping decision dressed as a report" (the thesis) both do the same thing: they describe the wrapper and ignore the tests. The tests are the product. A reader who accepts the thesis wholesale can talk themselves out of the only third-party evidence on the file.

**2. The word "attestation" is doing more work than the thesis admits.** The criteria are promulgated by a senior technical committee of the AICPA with the authority to make public statements, and the TSC's own Notice to Readers records that criteria "promulgated by a body designated by the Council of the AICPA under the AICPA Code of Professional Conduct are, by definition, considered suitable" ✅. So the criteria are not management's opinion of what good looks like; they are considered suitable by construction. What management chooses is the **set** (which categories, over what boundary, for what period), not the **content** of the criteria. The thesis's sentence "criteria management chose from five categories" is accurate only if "chose" reads as "selected the applicable set".

**3. Scoping is not arbitrary, because mis-scoping is an audit finding.** The description criteria govern what a fair description must contain ✅, and the auditor's opinion reaches the fairness of the presentation ✅. If the thesis means "management can put whatever it likes in the boundary and the auditor will bless it", that is a claim about auditor behaviour, not about the framework, and it is the kind of claim that needs evidence this guide does not have.

**4. The thesis is least true where it matters most - the mandatory core.** Security is required in every SOC 2 ✅ and brings 33 criteria ✅ covering the control environment, risk assessment, monitoring, access, operations, change and vendor risk. A bank whose real questions are about access, change, incident response and vendor oversight will find them **inside the mandatory core** more often than the thesis's emphasis on optional categories suggests. "It's only Security" is frequently the wrong instinct.

**5. The comparison the thesis invites is unfair to SOC 2.** Set beside a self-assessment questionnaire or an ISO/IEC 27001 certificate, a SOC 2 Type II is the strongest commonly available artefact: it has a period, a population, a sample, tests and an independent opinion ✅. The thesis's warnings apply with more force to the alternatives, and a guide that only warns about SOC 2 risks pushing readers to worse evidence.

**6. The corollary is right but the conclusion drawn from it is a non sequitur.** "The most expensive error is reading the report as a statement that the control exists" is a claim about **readers**, not about the instrument. The same could be said of any assurance product - that a certificate is often read as a statement about controls that were never tested. The failure is in the reading discipline, and the remedy is the five questions (section 11.1), which the thesis itself supplies.

**7. What would falsify the thesis.** Two things would: a class of suppliers whose SOC 2 reports are so homogeneous in boundary and criteria that management's choices carry no information, and evidence that banks' losses on outsourced arrangements concentrate in areas that the reports' boundaries **did** include. Neither is asserted here, and neither has been measured. The thesis is an argument about where the information in a SOC 2 report lives; it should be held as an argument, not as a finding, and it should be abandoned by any reader who finds that boundaries in their own vendor file are consistently tight and consistently well read. The [framework guide](cybersecurity_governance_frameworks_guide.md) section 1.4 prints a comparable concession for its own thesis, and the discipline is the same.

---

## 15. The Cymbal Bank Worked Example

**The situation.** Cymbal Bank, a Singapore-incorporated bank, is onboarding a SaaS payment processor - **Pelican Payments Pte. Ltd.** - to process inbound settlement instructions for its corporate banking clients. Pelican is fictional and every figure below is illustrative; no real supplier, auditor, regulator or bank is represented. The bank's vendor-risk function has received Pelican's **SOC 2 Type II** report and a bridge letter. This section reads the file the way section 11.1 says it should be read, with every number shown.

**Step 1 - the dates, and the age of the evidence.**

| Field | Value | How it is derived |
|---|---|---|
| Period start | 1 October 2025 | Stated in the auditor's report |
| Period end | 30 September 2026 | Stated in the auditor's report |
| Length of period | **365 days** | 1 Oct 2025 to 30 Sep 2026 inclusive: 31+30+31+31+28+31+30+31+30+31+31+30 = 365. (2026 is not a leap year, so February 2026 has 28 days) |
| Report date | 14 November 2026 | The auditor's report date |
| Days from period end to report date | **45** | 30 Sep 2026 to 14 Nov 2026 = 31 days of October + 14 days of November |
| Date read by the bank | 1 December 2026 | This pass's reading date |
| Days from period end to date read | **62** | 31 + 30 + 1 |
| Days from report date to date read | **17** | 14 Nov to 1 Dec |
| Bridge letter | Dated 27 November 2026, signed by Pelican's CFO, covering 1 October 2026 to 30 November 2026 | Management letter; the CPA firm is not a party to it (section 8) |
| Bridge letter coverage | **61 days** | 1 Oct 2026 to 30 Nov 2026 |

Recorded conclusion on dates: the report is **current as at 30 September 2026 and silent thereafter**; on 1 December 2026 the bank has 62 days of unexamined exposure bridged by a 61-day management letter that expires on 30 November 2026 - i.e. it has already expired by the date of reading.

**Step 2 - the criteria.**

| Item | Pelican's report | Cymbal's requirement |
|---|---|---|
| Categories in scope | **Security** and **Availability** | Security, Availability and **Confidentiality** |
| Criteria in scope | **36** | 33 (common) + 3 (A) + 2 (C) = **38** |
| Arithmetic | 33 common criteria + 3 A-series criteria = 36 ✅ (counts: section 4.2) | 33 + 3 + 2 = 38 |
| Confidentiality (C series, 2 criteria ✅) | **Not in scope** | Required by the bank's own data-handling classification for settlement data |
| Privacy (P series, 18 criteria ✅) | Not in scope | Not required for this service (the bank remains the data controller) |

Recorded conclusion on criteria: the report covers **36 of the 61 criteria** in the AICPA's set ✅ and **2 of the 3 categories** the bank required. The gap is the **C series - 2 criteria** ✅ - which the bank either accepts with a documented risk acceptance or requires to be added at the next examination. It is not a documentation defect; it is a scope gap, and the file says so.

**Step 3 - the boundary and the carve-outs.**

| Item | Pelican's description |
|---|---|
| Services described | Payment initiation and settlement-file processing for financial-institution clients; one production environment, one region |
| Controls described | **74 controls**, mapped to the 36 criteria in scope (74 / 36 = 2.06 controls per criterion on average) |
| Subservice organisations **carved out** | **2**: (a) a hyperscale IaaS provider for compute, storage and key management; (b) a card-network tokenisation service |
| CSOCs listed | **8** in total: 5 for the IaaS provider, 3 for the tokenisation service |
| Method stated | Carve-out - the method the AICPA's description criteria call "most common" ✅ (DC 300, DC8) |
| Complementary user entity controls | **7** (below) |

Recorded conclusion on carve-outs: the bank cannot conclude from this report that either subcontractor's controls operated. For the IaaS provider the bank holds the provider's **own SOC 2 Type II** (period ending 31 August 2026) and files it as the CSOC evidence. For the **tokenisation service**, Pelican's report lists 3 CSOCs and the tokenisation service's own report is described as "available under NDA" - the bank does **not** hold it. That is recorded as an **open fourth-party item**, not as a satisfied CSOC, and it is the sort of item that [Vendor Management](../management/vendor_management_guide.md) section 8.6 exists to hold.

**Step 4 - the seven CUECs, mapped to Cymbal's own controls.**

| CUEC | What Pelican assumes the bank does | Cymbal control | Status at 1 December 2026 |
|---|---|---|---|
| CUEC-01 | Provisions and deprovisions its own users in the bank's identity provider | IAM-04 (joiner/mover/leaver, quarterly review) | Evidenced - last review 7 October 2026 |
| CUEC-02 | Enforces multi-factor authentication on all accounts it administers | IAM-07 (MFA enforcement, exception register) | Evidenced - 0 exceptions for the domain in scope |
| CUEC-03 | Restricts settlement-file transfer configuration to authorised staff | OPS-12 (file-transfer configuration change control) | Evidenced - 2 changes, both approved |
| CUEC-04 | Monitors and acts on settlement job notifications | OPS-19 (batch monitoring runbook) | **Partial** - runbook exists; two of six weeks of notification evidence missing |
| CUEC-05 | Reviews the SOC 2 annually and raises gaps with Pelican | TPR-02 (annual vendor report review) | Evidenced - this review |
| CUEC-06 | Notifies Pelican of changes to authorised contacts and signatories | TPR-05 (vendor contact register) | Evidenced - last update 3 September 2026 |
| CUEC-07 | Manages the bank-side customer-managed encryption keys | CRY-03 (key ceremony and rotation) | **Not yet implemented** - scheduled with the 1 February 2027 go-live |

Recorded conclusion on CUECs: of 7, **5 are evidenced**, **1 is partial** and **1 does not exist yet** (5 / 7 = 71% evidenced). The two open items are the bank's own obligations, which is the point of the list: a bank that files a CUEC list without mapping it has filed a list of its own potential control failures under someone else's cover.

**Step 5 - the opinion and the tests.**

| Item | Content |
|---|---|
| Opinion on the description | **Unqualified** - fairly presented in accordance with the description criteria ✅ (subject matter verified; wording ⚠, section 17 item 4) |
| Opinion on design | **Unqualified** - controls suitably designed ✅ |
| Opinion on operating effectiveness | **Unqualified** - controls operated effectively throughout 1 October 2025 to 30 September 2026 ✅ |
| Tests of controls | 74 controls tested; **one control carries exceptions** |
| The exception | **CC7.2**, monitoring of system components: **2 deviations in a sample of 25** sampled security alerts (2 / 25 = 8%), triaged at 14 hours and 41 hours against a 24-hour SLA (both from a single detection rule) |
| Auditor's conclusion on that control | Control operated effectively notwithstanding the two deviations (documented compensating detection on the downstream SIEM) |
| Management's response | Rule tuned 12 October 2026; runbook updated; two analysts retrained; monitoring added to the monthly operations review |
| Remediation status at 1 December 2026 | Claimed complete by Pelican; **not yet validated by Cymbal** |

Recorded conclusion on the opinion: the opinion is **unqualified**, and the file contains **an exception**. Both facts go in the file, in that order, with the sample and the population (25 of the alert population; the population definition is stated in the tests section). Under [MAS Guidelines on Outsourcing (Banks) paragraph 3.9.5](../banking/mas_regulations_guidelines_guide.md) - "Actions taken by the service provider to address the audit findings should be appropriately validated by the Bank before closure" ✅ - the exception stays **open** until Cymbal's own validation, whatever the remediation paragraph says.

**Step 6 - the conclusion the bank records.**

| # | Recorded item | Status |
|---|---|---|
| 1 | Period end and report date filed as separate fields; report age at read **62 days**; bridge letter covered 61 days and expired 30 November 2026 | Recorded - request the next report on issue |
| 2 | Criteria gap: **C series (2 criteria) out of scope** against the bank's requirement of Confidentiality; risk acceptance or scope change required | Recorded - risk acceptance drafted, owner: Head of Third-Party Risk |
| 3 | Boundary accepted: 74 controls, 36 criteria, one environment, one region | Recorded |
| 4 | Carve-outs: 8 CSOCs, 2 subservice organisations; tokenisation service's own report **not held** | **Open** - request under NDA before go-live |
| 5 | CUECs: 5 of 7 evidenced; **OPS-19 partial**, **CRY-03 not implemented** | **Open** - both tied to the 1 February 2027 go-live gate |
| 6 | CC7.2 exception: 2 of 25 sampled alerts outside SLA; remediation claimed, not validated | **Open** - bank validation scheduled |
| 7 | Outsourcing classification: **material ongoing outsourced relevant service**; the supplier's external auditor's report is the independent audit evidence relied on under Guidelines 3.9.5 ✅, recorded against Notice 658 paragraph 9.1's three-year expectation ✅ | Recorded |
| 8 | Overall recommendation | **Approve with conditions** - four open items, all with owners and dates; no fee, timeline or cost figure is recorded in this guide because none was verified |

**What the file now says that the badge would not.** It says: a CPA firm examined a description of one production environment, drawn by management, against 36 of 61 criteria, for a 365-day period ending 62 days before this reading, expressed an unqualified opinion, reported two deviations in one control out of a sample of 25, and left two subcontractors and seven user-entity obligations to be looked after by the reader. None of that is in the sentence "Pelican is SOC 2 Type II certified", and all of it was in the PDF the bank already had.

---

## 16. The Claims Audit

Every claim of consequence in this guide, with its verdict, the source read this pass, the date, and the kind of claim it is. Kinds: **primary document** (an AICPA or regulator publication, read directly, or read from a named archive snapshot of the publisher's own document), **publisher page** (the issuing body's web page), **vendor document** (a compliance-automation vendor's page, labelled as such), **inference** (this guide's reasoning), **illustrative** (Cymbal Bank and Pelican Payments). Verification pass: **27 December 2026**.

| Claim | Where cited | Verdict | Basis |
|---|---|---|---|
| The current criteria are the **2017 Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy (With Revised Points of Focus - 2022)**, established by the AICPA's ASEC, for use in "attestation or consulting engagements" | 1.1, 4.1, 10 | ✅ | aicpa-cima.com resource page, read 2026-12-27; page shows "Sep 30, 2023 · 554.3 KB"; PDF requires a free account |
| The criteria document is **TSP Section 100**; the copy read is the version "including revisions made in March 2020" | 4.1, 4.2, 4.3 | ✅ | AICPA TSP Section 100, archived copy of the AICPA-hosted PDF, read 2026-12-27 |
| There are **33 common criteria** (CC1.1-CC9.2), **3** Availability (A1.1-A1.3), **5** Processing Integrity (PI1.1-PI1.5), **2** Confidentiality (C1.1-C1.2), **18** Privacy (P series) - **61 in the set** | 4.2, 11.1, 15 | ✅ | Counted from the criteria table and appended series of TSP Section 100, read 2026-12-27. Arithmetic: 5+3+4+2+3+8+5+1+2 = 33; 33+3+5+2+18 = 61 |
| The criteria are aligned to the **17 principles of the COSO framework, revised in 2013**, with CC1.1-CC5.3 mapping to principles 1-17 and **CC6-CC9 added as supplemental criteria to COSO principle 12** | 4.3 | ✅ | TSP Section 100 paragraphs .05-.07 and the criterion headings ("CC1.1 COSO Principle 1" through "CC5.3 COSO Principle 12"), read 2026-12-27 |
| "**Use of the trust services criteria does not require an assessment of whether each point of focus is addressed**" | 4.3, 13 | ✅ | TSP Section 100 paragraph .04, verbatim, read 2026-12-27 |
| Security is the category required in every SOC 2; the other four may be added, and a complete set for a category is the common criteria plus that category's additional criteria | 4.1, 13, 15 | ✅ | TSP Section 100 paragraphs .06-.08 and the category table at .07, read 2026-12-27 |
| A **type 2** report addresses operating effectiveness; a **type 1** report addresses design only; use is restricted | 5, 2 | ✅ | AICPA SOC 2 topic page, snapshot 2023-09-26, read 2026-12-27; TSP Section 100 glossary definition of a SOC 2 engagement |
| SOC 1 is prepared under **AT-C section 320**, is for user entities and their auditors, and its use is restricted to management, user entities and user auditors | 3 | ✅ | AICPA SOC 1 topic page, snapshot 2024-02-28 |
| **SSAE No. 18, Attestation Standards: Clarification and Recodification**, is the standard that recodified the attestation standards into AT-C sections; AT-C section 320 sits within it | 3 | ✅ | AICPA SOC for Service Organizations resources page, snapshot 2022-09-27; TSP Section 100 references AT-C sections 105 and 205 |
| SOC 3 is a **general use** report that "can be freely distributed" | 2, 3, 12 | ✅ | AICPA SOC 3 topic page, snapshot 2023-12-23 |
| The **2018 Description Criteria for a Description of a Service Organization's System in a SOC 2 Report** govern the description, are to be used with the 2017 TSC in TSP section 100, and are required for descriptions dated 16 December 2018 or later | 6 | ✅ | AICPA SOC for Service Organizations resources page, snapshot 2022-09-27 |
| The AICPA's list of system components is **infrastructure, software, people, procedures and data** | 7.1 | ✅ (for DC 300) / ⚠ (for the SOC 2 DC) | DC Section 300, 2020 Description Criteria (SOC for Supply Chain), DC5, read 2026-12-27; the SOC 2 description criteria PDF could not be downloaded |
| The **carve-out method** is described by the AICPA as "most common" | 7.2, 15 | ✅ | DC Section 300, DC8, read 2026-12-27 |
| **CSOCs** are the subservice organisation's assumed controls under a carve-out; **CUECs** are the user entity's assumed controls | 7.2, 11.1 | ⚠ | Documented practice. The SOC 2 description criteria and the AT-C section text were not read; the equivalent concepts (DC7 customer controls, DC8 supplier controls) are verified in DC 300 ✅ |
| A **bridge letter** is a management letter, the CPA firm is not involved, it typically covers no more than three months, and it is not a substitute for a report | 8 | ⚠ (vendor-documented) | Secureframe "What is a SOC 2 Bridge Letter?", read 2026-12-27, a **vendor document** |
| An unqualified opinion and exceptions noted in the tests can coexist; a deviation in a sample is a finding about an instance | 9 | ⚠ | Documented practice; the AT-C section prescribing opinion modification was not read |
| "Qualified" and "adverse" are opinion modifications; exceptions in the tests section are not modifications | 9, 15 | ⚠ | Documented practice; no opinion wording is printed in this guide |
| A **readiness assessment** is a consulting engagement with no opinion; the TSC may be used in "attestation or consulting engagements" | 10 | ✅ (the TSC sentence) / ⚠ (readiness practice) | TSC resource page, read 2026-12-27; no AICPA readiness-assessment guidance was verified |
| One vendor describes a readiness assessment as "an examination performed by a service auditor" | 10, 11.3 | ⚠ | Secureframe readiness page, read 2026-12-27, **vendor document**; quoted as a vendor claim |
| Compliance-automation tools change evidence collection, not the criteria or the auditor's tests | 10 | ⚠ inference | Vendor claims of "integrations, evidence collection, and built-in auditor access" (Vanta, read 2026-12-27, **vendor document**) plus this guide's reasoning; no auditor-side verification |
| **MAS Notice 658** was published **11 December 2023**, effective **11 December 2024**, under Banking Act 1970 section 47A; paragraph 9.1 requires independent audits of material ongoing outsourced relevant services at least every three years; 9.3 requires copies of or access to those reports for MAS; 7.1(d) requires an audit-access clause | 11.2, 15 | ✅ | mas.gov.sg Notice 658 page and the Notice PDF, read 2026-12-27 |
| **Guidelines on Outsourcing (Banks)** were published **11 December 2023**, effective **11 December 2024**; 3.9.2 requires obtaining copies of reports by the service provider's or its subcontractors' auditors; 3.9.5 permits the service provider's external auditors to perform the independent audit or expert assessment and requires the bank to validate remediation before closure | 11.2, 15 | ✅ | mas.gov.sg Guidelines page and the Guidelines PDF, read 2026-12-27 |
| The cross-sector **Guidelines on Outsourcing** is cancelled, last revised **5 October 2018** | 11.2 | ✅ | mas.gov.sg guidelines page marked "[Cancelled]", read 2026-12-27 |
| A **QSA** is "qualified by the PCI Security Standards Council to validate an entity's adherence to PCI DSS"; the Council's document library features **PCI DSS v4.0.1** | 12 | ✅ | pcisecuritystandards.org QSA page and document library, read 2026-12-27 |
| **CSA STAR** offers Level 1 self-assessment "without a third-party audit", Level 2 Certification on ISO/IEC 27001 + CCM, and Level 2 Attestation on SOC 2 + CCM | 12 | ✅ | cloudsecurityalliance.org STAR and "about STAR" pages, read 2026-12-27 |
| **ISAE 3402** is the international counterpart of the SOC 1-type engagement and the ISAE 3000-series of the SOC 2-type engagement | 3, 12 | ⚠ | IAASB/IFAC pages returned 404 this pass; the AICPA's SOC 2 guide's ISAE appendix is verified ✅ via the AICPA resources page |
| **ISO/IEC 27017 and 27018** are the cloud-security and cloud-PII standards; **ISO/IEC 27001** certification covers the management system, not a tested control population | 12 | ⚠ | iso.org would not render this pass; the repository's ledger record (93 Annex A controls in four themes) is carried ⚠ |
| "SOC 2 is a certification an organisation holds" | 2, 13 | ❌ | Contradicted by the AICPA's own vocabulary: a SOC 2 engagement is an "examination engagement" producing an opinion in a "report", and the AICPA's pages speak of "use of these reports", not of certification ✅ (SOC 2 topic page, snapshot 2023-09-26; TSP Section 100 glossary) |
| "A Type I supports the same conclusion as a Type II" | 5, 11.3 | ❌ | Contradicted by the AICPA's definition: Type I addresses the suitability of design, Type II adds operating effectiveness over a period ✅ |
| "The other four categories add no criteria beyond the common criteria" | 4.1, 4.2 | ❌ | Contradicted by the criteria table: Availability 3, Processing Integrity 5, Confidentiality 2, Privacy 18 additional criteria ✅ (TSP Section 100, paragraph .07 and appended series) |
| Cymbal Bank, Pelican Payments, the 365-day period, the 36-criteria scope, 74 controls, 7 CUECs, 8 CSOCs, 2 deviations in 25, and every date and day-count in section 15 | 15 | Illustrative | Fictional worked example; arithmetic shown and recomputed 2026-12-27 |
| The thesis, the corollary and the reading discipline are this guide's argument, not findings | 1, 13, 14 | Inference | Argued, with the counter-case printed at section 14 |

### 16.1 What the Audit Shows

**The counts are the strongest claims in the guide.** 33, 3, 5, 2, 18 and 61 were counted off the AICPA's own criteria table and its COSO mapping, not from a vendor's summary, and the arithmetic is printed so a reader can disagree with a specific number. The AICPA's own statements about points of focus, about what constitutes a complete set of criteria, and about what the opinion covers are quoted rather than paraphrased. That is the part a reader can rely on without re-checking.

**The weakest claims are the procedural ones.** Bridge letters, readiness assessments, opinion modification and sampling methodology are the places where the guide has practice and vendor documentation rather than standards text. They are used because the argument needs them - a guide about the gap cannot omit the bridge letter - and every one is flagged. A decision that turns on the exact wording of a modified opinion or on what a bridge letter may legitimately assert should go to the AT-C sections and the current AICPA guides, not to this table.

**The rejected claims are the ones that circulate in supplier material, not in auditor material.** Three rows are marked ❌ - "SOC 2 is a certification", "a Type I supports the same conclusion as a Type II", and "the other four categories add no criteria beyond the common criteria". Each is contradicted by a sentence on the AICPA's own pages or by the criteria table, and each is used in the market. Rejecting them is the cheapest form of quality assurance a vendor-risk function can run: the supplier that says "we are SOC 2 certified" and cannot produce a period has told you something about its file before you open it.

**Two vendor documents were used and both are quoted as vendor documents.** The bridge-letter page and the readiness page are, in different ways, evidence about the market rather than about the standard: the first describes a practice accurately, the second uses the vocabulary of assurance for a service that carries none. Neither is cited for a fact about the AICPA's requirements.

---

## 17. What Could Not Be Verified, the Glossary, the Cross-References and the Close

### 17.1 What Could Not Be Verified

**1. The 2018 Description Criteria for SOC 2 - the document itself.** *Sought:* the criterion-level text (DC1-DC9 or equivalent) and confirmation that the five components and the carve-out/inclusive distinction appear there as they do in DC 300. *Why it failed:* the AICPA's resource page for the description criteria returned an empty resource ("Jan 01, 1970"), several guessed download paths returned 404, and the Internet Archive had no snapshot of the 2018 SOC 2 description-criteria PDF under the filenames tried. *What the reader should do:* the document's **name, its effective date and its pairing with the 2017 TSC are verified** ✅ from the AICPA's own resources page; its **content** is quoted in this guide only from the SOC for Supply Chain sibling (DC section 300, 2020) and marked accordingly. Do not cite a DC number from this guide as if it were a SOC 2 criterion.

**2. The 2022 revision's own text.** *Sought:* the PDF of the 2017 TSC "With Revised Points of Focus - 2022", to confirm that the criteria numbering and counts are unchanged from the March 2020 version and to date the revision. *Why it failed:* the aicpa-cima.com download requires a free account ("FREE ACCOUNT ACCESS", "File name: Trust-services-criteria.pdf"), and the earlier aicpa.org PDF path now 301-redirects to that gated page. *What the reader should do:* treat **33 / 3 / 5 / 2 / 18 / 61** as verified against TSP Section 100 including the March 2020 revisions, and confirm against the 2022 edition before quoting the counts in a document that will itself be audited. The revision's subject - points of focus - is stated in its title ✅; its date and its full effect are ⚠.

**3. ISAE 3402 and ISAE 3000 (Revised).** *Sought:* the IAASB's own pages for the two standards, to verify the numbers as the international counterparts. *Why it failed:* two IAASB/IFAC URL forms returned 404 and an older IFAC PDF path returned a 302 with no retrievable document; web search returned empty results on this host during the pass. *What the reader should do:* the AICPA's support for ISAE-based SOC 2 reporting is verified ✅ (its SOC 2 guide contains an appendix for reporting under ISAEs); the **ISAE 3402** designation is ⚠ here and should be confirmed at iaasb.org or in an auditor's own report before it is written into a requirement.

**4. The AT-C sections themselves - opinion modification, report elements, sampling.** *Sought:* AT-C section 205's requirements for the elements of an examination report and the modification of opinions, and AT-C section 320's parallel provisions. *Why it failed:* the AICPA's professional-standards text is a paid/gated product; the archived topic pages quote the engagement definitions but not the standard's paragraphs. *What the reader should do:* every opinion form in section 9 and every report element in section 6 is ⚠ documented practice. This guide prints **no opinion wording**, no paragraph reference and no illustrative report sentence, deliberately: an invented opinion sentence is the exact failure this flag exists to prevent.

**5. AICPA guidance on readiness assessments.** *Sought:* an AICPA publication or page stating what a SOC 2 readiness assessment is and whether the AICPA publishes guidance on performing one. *Why it failed:* the topic pages returned consent shells and no AICPA resource page on readiness was located this pass. *What the reader should do:* the verified basis for the distinction used in section 10 is the TSC's own "attestation **or consulting** engagements" sentence ✅; the practice of firms selling readiness assessments is market practice ⚠, documented here only through a vendor page labelled as such.

**6. ISO/IEC 27001, 27017 and 27018 at iso.org.** *Sought:* the standards' catalogue entries, editions and current status. *Why it failed:* iso.org returned a server-side failure for the ISO/IEC 27001 family page this pass, on more than one URL form. *What the reader should do:* the statements in section 12 about the scope of a certificate and the nature of 27017/27018 are marked ⚠ and are deliberately edition-free. For a control count or an edition year, go to iso.org; the repository's own record for ISO/IEC 27001:2022 (93 Annex A controls in four themes) is ⚠ in [Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md) as well, for the same reason.

**7. Any fee, timeline, headcount or sample size.** *Sought:* nothing, deliberately. *Why:* this guide argues that cost is driven by boundary, categories, controls, populations and the state of the evidence, and it makes that argument without a single currency figure, month count, headcount or sample-size prescription, because none was verified at a primary source. *What the reader should do:* where a decision needs a number - a report refresh interval, an evidence age limit, a sampling floor - the number belongs in the institution's own standard with its reasoning recorded. The guide supplies the structures that make such numbers enforceable (sections 8 and 11) and supplies none of the numbers. Note that a vendor page read this pass quotes a fee range for readiness assessments ⚠; it is a vendor's figure and is not reproduced here.

**8. The SOC 2 guide's illustrative report.** *Sought:* a real illustrative SOC 2 Type II report, from the AICPA guide or a vendor's sample, to pin the section order and headings in section 6. *Why it failed:* the AICPA guide is a purchased publication; no public sample report was located this pass (web search returned empty results). *What the reader should do:* treat section 6's seven headings as the conventional structure ⚠ rather than as a mandated table of contents, and read any report received against the AICPA definitions quoted in section 2, which are verified ✅.

**A note on the tooling.** `web_extract` worked on aicpa-cima.com resource pages, on mas.gov.sg and on vendor pages, and returned only consent-management shells for the AICPA's topic pages, which were therefore read from named Internet Archive snapshots of aicpa.org's own pages. `web_search` returned empty results on this host throughout the pass, which is why the primary documents were located by direct URL and by archive path rather than by search; that is a **site-access and search limitation, not evidence of absence**, and a reader with a browser will very likely be able to open the documents this pass could not.

### 17.2 The Glossary

| Term | Definition | Section |
|---|---|---|
| **AT-C section 205 / 320** | The AICPA attestation standards for examination engagements (205) and for examinations of controls at a service organisation relevant to user entities' ICFR (320, the SOC 1 standard) ✅ | 3 |
| **Bridge (gap) letter** | A management letter covering the interval after a report's period end; the CPA firm is not involved; typically ≤ 3 months; not a substitute for a report ⚠ | 8 |
| **Carve-out method** | The description discloses the subservice organisation and the CSOCs and excludes its controls from testing; described by the AICPA as "most common" ✅ | 7.2, 15 |
| **Common criteria** | The 33 criteria CC1.1-CC9.2 that comprise the Security category and are shared by all categories ✅ | 4.1, 4.2 |
| **Complementary subservice organisation controls (CSOCs)** | Controls the subservice organisation is assumed to have implemented; untested by the service auditor under a carve-out | 7.2 |
| **Complementary user entity controls (CUECs)** | Controls the user entity (the bank) is assumed to implement for the service organisation's controls to be effective | 7.2, 11.1 |
| **Description criteria** | The AICPA's 2018 criteria governing management's description of the system; paired with the 2017 TSC in TSP section 100 ✅ | 6 |
| **Deviation (exception)** | An instance in the sample in which the control did not operate as described; reported in the tests section | 9 |
| **Inclusive method** | The alternative to carving out: the subservice organisation's controls are described and tested | 7.2 |
| **Points of focus** | AICPA guidance on important characteristics of each criterion; "use of the trust services criteria does not require an assessment of whether each point of focus is addressed" ✅ | 4.3 |
| **Restricted use** | The AICPA's statement about SOC 1 and SOC 2 reports: their use is restricted ✅ | 2 |
| **Service auditor** | The CPA firm that examines the service organisation's description and controls and issues the opinion ✅ | 2 |
| **SOC 1** | Examination of controls relevant to user entities' ICFR, under AT-C section 320, for user entities and user auditors ✅ | 3 |
| **SOC 2 Type I** | Opinion on the fairness of the description and the suitability of design **at a date** ✅ | 5 |
| **SOC 2 Type II** | Opinion on the description, the design and the **operating effectiveness** over a period ✅ | 5 |
| **SOC 3** | The general use report that "can be freely distributed" ✅ | 2, 3 |
| **SOC for Cybersecurity** | An examination of an entity's enterprise-wide cybersecurity risk management programme, against separate description criteria ✅ | 3 |
| **SOC for Supply Chain** | An examination of controls relevant to a production, manufacturing or distribution system, with its own 2020 description criteria ✅ | 3 |
| **Subservice organisation** | An organisation providing services to the service organisation that are part of the system; carved out or included by management's choice | 7.2 |
| **System description** | Management's account of the system: boundary, the five components (infrastructure, software, people, procedures, data) ✅, criteria, subservice organisations, CUECs | 6, 7.1 |
| **Tests of controls** | The auditor's account of the nature, timing and extent of testing, the sample, and the results | 6, 9 |
| **Trust Services Criteria (TSC)** | The AICPA's criteria for Security, Availability, Processing Integrity, Confidentiality and Privacy, promulgated by ASEC; TSP Section 100, 2017, with revised points of focus dated 2022 ✅ | 4 |

### 17.3 Cross-References

- **[Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md)** - **section 2.4** (SOC 2 as an assurance report, not a framework you adopt; the framework-estate placement this guide does not repeat) and its **section 2.7 axis table** (SOC 2's row, described there as the assurance axis). Taken: the framework comparison and the definition of assurance. Given: the verified criteria counts, the report anatomy, the scoping discipline and the reader's checklist that the one-subsection treatment could not carry.
- **[Vendor Management](../management/vendor_management_guide.md)** - **section 5.2** (security assessment and compliance checks at onboarding), **section 8.3** (tiering), **8.5** (vendor audits and the right to audit), **8.6** (fourth-party risk), **8.8** (regulatory TPRM in banking), **section 9** (offboarding and exit). Taken: the process that the SOC 2 evidence feeds. Given: the reading discipline for that evidence and the MAS paragraph-level obligations in section 11.2.
- **[Audit as Code](audit_as_code_guide.md)** - **section 8** (evidence management: automated collection, immutable storage, versioning, hashing, manifest and packaging). Taken: the mechanics of evidence. Given: what the auditor does with it and why automation moves the cost, not the opinion (section 10).
- **[Data Compliance Frameworks](data/data_compliance_frameworks.md)** - the data-compliance landscape. Taken: the privacy-regime family. Given: the reminder that the Privacy category of the TSC ✅ is a control-criteria category and not a privacy regime.
- **[MAS Regulations and Guidelines](../banking/mas_regulations_guidelines_guide.md)** - **section 4.4** (the Outsourcing Guidelines), and **section 3** (the notices, including 658 and 1121). Taken: the Singapore instrument map, the cancellation history and the notice family. Given: the audit-access and independent-audit paragraphs applied to a supplier report (section 11.2).
- **[Security-by-Design](security_by_design_guide.md)** - **section 8.6** (the repository's verified ISO/IEC 27001 ledger record). Taken: the ISO record, so this guide does not re-derive it. Given: the distinction between a management-system certificate and a tested control population (section 12).
- **[Cybersecurity](cybersecurity_guide.md)** - **section 6** (the frameworks map, including the frameworks' own documents). Taken: the underlying framework detail. Given: the one framework-adjacent product that is a report rather than a framework.

### 17.4 The Close

This guide set out to take SOC 2 away from the logo and give it back to the reader as a document. The argument had a single hinge: the opinion is bounded - by a boundary management drew, criteria management selected from a fixed set, a period management chose, subcontractors management carved out, and user-entity controls management assumed the customer would operate. Verified counts make that hinge concrete: 33 common criteria, 3 for Availability, 5 for Processing Integrity, 2 for Confidentiality, 18 for Privacy, 61 in the set; and a bank's supplier commonly holds an opinion on 36 of them over a period that ended before the bank read it.

Two things are worth carrying away if nothing else. The first is the **five-question read** in section 11.1 - criteria, period, opinion, carve-out, CUECs - which takes ten minutes and is the whole of the difference between a file that holds evidence and a file that holds a badge. The second is the **case against the thesis** in section 14: the report's narrowness is real, but it is the narrowness of an actual test by a party with a licence, and a bank that discards it in favour of a questionnaire has not raised its standard, it has lowered it. The [framework guide](cybersecurity_governance_frameworks_guide.md) makes the same concession about frameworks, and the discipline is the same: hold the argument, print the counter-case, and let the reader decide with the numbers in front of them.

What the report cannot do is answer the question a bank most wants to ask. It cannot say the supplier is secure, because the opinion reaches only the controls management wrote down, against criteria management selected, over a closed period, with two subcontractors left as assumptions and seven obligations left with the bank. What it can do is put a date, an independent signature, a population and a sample in front of the reader - which is more than any other document in the vendor file, and less than the badge on the website.

**the report is an opinion about evidence over a period; the scoping question is the assurance question - and a bank that cannot name the boundary, the criteria, the period, the carve-outs and the CUECs has a vendor file, not evidence.**

*End of guide - Jack Liu Shurui, Solution Architect, December 2026.*
