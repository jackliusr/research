# ISO/IEC 38500:2024 — The Standard Read Closely: A Board's Question Book, Not a Board's Decision

> **Author:** Jack Liu Shurui, Solution Architect
> **Repository:** https://github.com/jackliusr/research · **Series:** Technology Research Guides · **Version:** 1.1 · **Date:** December 2026 — updated 27 December 2026 after the published document preview (iteh.ai sample 81684) was read
> **Audience:** board and technology-committee members and their company secretaries; CIOs, CTOs and heads of technology risk; internal audit; and the standards-and-policy staff who are asked, usually in one line of a board paper, to confirm that "the bank applies ISO/IEC 38500". It is also for the reader who has been handed the standard's cover page, its CHF 155 price and no more, and wants to know what is inside before buying.
> **Primary sources read this pass (27 December 2026):** iso.org/standard/81684 for **ISO/IEC 38500:2024** — Edition 3, published 2024-02 (stage 60.60 dated 2024-02-23), 21 pages, CHF 155, ISO/IEC JTC 1/SC 40, ICS 35.020, and its full life-cycle table ✅; iso.org/standard/62816 for **ISO/IEC 38500:2015** — Edition 2, 12 pages, Withdrawn 95.99, and its life cycle ✅; iso.org/standard/51639 for **ISO/IEC 38500:2008** — Edition 1, 15 pages, ISO/IEC JTC 1, ICS 35.080, Withdrawn 95.99 ✅; iso.org/committee/5013818 and its catalogue (iso.org/committee/5013818/x/catalogue/p/1/u/0/w/0/d/0) for **ISO/IEC JTC 1/SC 40** and the whole 3850x family ✅; the individual standard pages for **38501-1:2026** (92237), **TS 38501-2:2026** (92238), **TS 38501:2015** (45263), **TR 38502:2017** (74358), **AWI 38502** (94963), **38503:2022** (75547), **TR 38504:2016** (56638), **38505-1:2017** (56639), **38505-1:2026** (87195), **TS 38505-3:2021** (56643), **38506:2020** (56640), **TS 38508:2024** (82288), **TR 38509:2026** (89911) ✅; iso.org/standard/56641 for **ISO/IEC 38507:2022** and the SC 42 catalogue, which is where it sits ✅; iso.org/standard/65036 and iso.org/committee/6266703 for **ISO 37000:2021** and ISO/TC 309 ✅; **committee.iso.org** (ISO/TC 309's own committee file store) for the slide deck that enumerates ISO 37000's eleven principles and their three categories ✅; the published document preview of **ISO/IEC 38500:2024** distributed by the standards reseller iTeh (**standards.iteh.ai sample 81684**) — contents pp. ii–iv, Foreword p. v, Introduction p. vi, Scope, clause 2, the ten terms of clause 3 and clause 4 to §4.2, read 27 December 2026 ✅ (clauses 5–7 are not in it); a publicly posted copy of the **ISO 37000:2021 content overview** (© ISO 2021), which carries the standard's Table 1 and the three governance outcomes verbatim ✅ (not an ISO-hosted URL; treated as secondary); **store.standards.org.au** for **AS 8015-2005** and **AS/NZS ISO/IEC 38500:2010** ✅; **EUR-Lex** CELEX:32022R2554 (DORA) opened, Article 5 text outside the extracted window — the nine duties are therefore carried on the sibling's ledger and are **not** restated here ✅ (cross-reference ledger); and [it_governance_guide.md](it_governance_guide.md) §5–§6 and §11 as the repository's verified ledger for the SC 40 white paper and DORA ⚠ (cross-reference ledger).
> **Last Updated:** December 2026

*The deep-dive on one document: ISO/IEC 38500:2024, the six-principle 2015 edition it replaced, the eleven principles it imported from ISO 37000, the eleven other members of its family, and the question the standard exists to put to a board. The discipline — decision rights, committees, delegations, refusals, the regulator's expectations — is owned by [it_governance_guide.md](it_governance_guide.md); the service-management discipline by [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md); the security framework estate by [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md). None of that is re-taught here. What this guide does is read the standard as a document: where it came from, what it says, what it does not require, who it is now addressed to, and why a 21-page document priced at CHF 155 cannot be failed by anyone.*

**Scope note on verification.** Every edition, date, page count, price, committee, title, stage and principle name below carries a mark. ✅ means read at the issuing body's own page (iso.org, committee.iso.org, the Standards Australia store), in a statutory text, or in the published document preview of the standard (iteh.ai sample 81684) in this pass (27 December 2026). ⚠ means plausible, widely documented, and **not** primary-verified in this pass; ⚠ with a "cross-reference ledger" note means carried on a named sibling's verified ledger and not re-read here. ❌ means contradicted — one claim in this guide is contradicted (§9.5) and is marked as such. There is exactly one institution in any example — **Cymbal Bank** — and it is fictional and illustrative. No real bank appears in an example, no vendor is ranked, and no framework is called best. Nothing below reports a statistic that this pass did not read somewhere it can name. Where the paywall at CHF 155 blocked the text, the guide says so rather than filling the gap from memory. The preview (§2.3) closed most of that gap: the clause map, the ten terms, the three outcomes, the eleven principle names and order, the four model elements and the six framework elements are now read from the standard itself; the wording of the eleven principle statements, and of the subclauses under clauses 5–7, is still carried from ISO 37000's own committee material and labelled as such (§6.1).

---

**Table of Contents**

1. [The Overview, the Boundary and the Thesis](#1-the-overview-the-boundary-and-the-thesis)
2. [The Document: What Twenty-One Pages Are](#2-the-document-what-twenty-one-pages-are)
3. [The Lineage: AS 8015 to Edition 3](#3-the-lineage-as-8015-to-edition-3)
4. [The 2015 Edition: Six Principles and the Model Most Board Papers Cite](#4-the-2015-edition-six-principles-and-the-model-most-board-papers-cite)
5. [The 2024 Revision: What the Committee Says Changed](#5-the-2024-revision-what-the-committee-says-changed)
6. [The Eleven Principles: What Was Verified and What Was Not](#6-the-eleven-principles-what-was-verified-and-what-was-not)
7. [The Model: Engage Stakeholders, Evaluate, Direct, Monitor](#7-the-model-engage-stakeholders-evaluate-direct-monitor)
8. [What the Standard Does Not Require](#8-what-the-standard-does-not-require)
9. [The Family: 3850x and Its Neighbours](#9-the-family-3850x-and-its-neighbours)
10. [38500 against COBIT and against DORA Article 5](#10-38500-against-cobit-and-against-dora-article-5)
11. [Using It in a Bank: The Question Book](#11-using-it-in-a-bank-the-question-book)
12. [The Competence and the Evidence Problem](#12-the-competence-and-the-evidence-problem)
13. [What the Standard Does Not Answer](#13-what-the-standard-does-not-answer)
14. [The Case Against the Thesis](#14-the-case-against-the-thesis)
15. [The Cymbal Bank Worked Example](#15-the-cymbal-bank-worked-example)
16. [The Claims Audit](#16-the-claims-audit)
17. [What Could Not Be Verified, the Glossary, the Cross-References and The Close](#17-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Boundary and the Thesis

### 1.1 The Gap, Measured

This repository contains **729** markdown files as at this pass. The string `ISO/IEC 38500` appears in **two** of them: [it_governance_guide.md](it_governance_guide.md) (36 occurrences, concentrated in §5) and [data_governance_guide.md](data_governance_guide.md) (one occurrence, in a framework table, citing the **2017** edition of ISO/IEC 38505-1 — an edition the ISO catalogue now records as withdrawn, §9.4).

There is **no guide in the repository whose subject is ISO/IEC 38500**. That is the gap this file fills, and it is a gap with a shape: the one standard in the international library that is addressed to *the readers of this series* — board and committee members — was summarised in a section of a guide about decision rights, and never read as a document. The discipline was covered. The standard was not. (Measured 27 December 2026, `grep -rl "38500" --include=*.md .`)

The gap matters for a second, more uncomfortable reason: the 2024 edition of the standard is **the edition that changed its addressee**, and the estate has nine hundred words on the 2015 principles and none on that change (§5).

### 1.2 The Boundary

This guide owns **the standard**: the document, its lineage, its principles, its model, its family, what it does and does not require, and how a bank would use it. It does not own the surrounding discipline.

| Subject | Owner | What this guide does with it |
| --- | --- | --- |
| The discipline of IT governance: decision rights, the board's real powers, committees, the delegation schedule, refusals, governance theatre | [it_governance_guide.md](it_governance_guide.md) §2–§12 | Cross-referenced. Its refusals framing, its decision-rights matrix, its committee architecture and its COBIT survey are **not** repeated |
| ISO/IEC 38500 as a line item in the governance estate — the 2015 six principles, the white-paper claims, the six framework elements | [it_governance_guide.md](it_governance_guide.md) §5.1–§5.6 | Re-verified where possible, extended substantially here, and not reprinted. Where the white paper could not be re-read this pass, the claims are carried on that guide's ledger and marked ⚠ |
| DORA Article 5, the management body's nine duties, Article 6's three lines | [it_governance_guide.md](it_governance_guide.md) §6 | Cross-referenced for the statutory counterpart in §10. The nine duties are **not** restated |
| IT service management: ITIL, the service value system, the practices, the service desk | [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) | Referenced for where ITIL lives; ITIL is not a 38500 subject |
| The security framework estate, the crosswalk, cyber risk appetite | [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) | Cross-referenced where a 3850x sibling touches security or classification |
| IT strategy and the framework history (COBIT, ITIL, TOGAF) | [it_strategy_guide.md](it_strategy_guide.md) §4 | Cited for the five decisions and the COBIT 2019 domain codes; not re-derived |
| Governance of data, classification, data quality | [data/data_governance_framework.md](data/data_governance_framework.md) · [data_governance_guide.md](data_governance_guide.md) | Cross-referenced for the 38505 parts, which are data standards that lean on 38500 |

### 1.3 The Thesis, Stated Plainly

> **Thesis: ISO/IEC 38500:2024 is twenty-one pages that tell a governing body what to ASK, not what to do. It is a principles standard, which means it cannot be failed, only cited. The 2024 revision therefore matters less for the advice — there is no new advice — than for the ADDRESSEE: it imported ISO 37000's eleven principles, added "engage stakeholders" to its model, and declared governance is "exercised throughout the organization" rather than by the governing body alone. What changed in 2024 is not who is governed; it is who is governing. Consequence, stated plainly: a standard addressed to everyone is a standard nobody can be held to — so its value is exactly the quality of the questions it puts at the top, and its liability is that it produces alignment as a substitute for decisions.**

Three parts, each separately testable, each tested in this guide:

1. **A principles standard cannot be failed.** Tested against the ISO catalogue's own contents in §8 and §9: there is no certification-requirements standard in the 3850x family, an explicit "not intended or appropriate for certification purposes" disclaimer in the newest sibling, and — the strongest piece of evidence — a Technical Report whose entire subject is how to write a principles-based standard, to which one family member declares itself conformant.
2. **There is no new advice; the addressee changed.** Tested in §5, §6 and §7: the standard's own Foreword says the principles were "elaborated" and aligned to ISO 37000's, that the model was "updated to include 'engage stakeholders'" and that the framework was "updated from ISO/IEC TR 38502"; its Introduction says it "is addressed primarily to the governing body but recognizes that governance occurs throughout the organization"; and its contents lists eleven principles in ISO 37000's order and a model of four elements.
3. **It produces alignment as a substitute for decisions.** Tested against what a board minute can actually record (§11, §15) and against the statutory alternative that does produce fail-able duties (§10).

And §14 puts the strongest form of the case **against** this thesis and does not pick a winner.

### 1.4 The Document, for Someone Who Has Never Seen It

One paragraph, assembled from the catalogue abstract and — since 27 December 2026 — from the standard's own front matter read in the published preview (§2.3): **ISO/IEC 38500:2024** is a 21-page international standard, published on **23 February 2024**, priced **CHF 155**, titled *Information technology — Governance of IT for the organization*, and prepared by subcommittee **ISO/IEC JTC 1/SC 40**, whose title is "IT service management and IT governance" ✅. It "provides guiding principles for members of governing bodies of organizations and those that support them on the effective, efficient and acceptable use of information technology (IT) within their organizations" ✅ — the Scope clause word for word, and its one normative reference is **ISO 37000** ✅. It defines **ten terms** (§2.3.1), then states **three governance outcomes** — effective performance, responsible stewardship, ethical behaviour — and then its **eleven principles**, which the contents lists at 5.2–5.12 in ISO 37000's order and with ISO 37000's names ✅: purpose, value generation, strategy, oversight, accountability, stakeholder engagement, leadership, data and decisions, risk governance, social responsibility, viability and performance over time. Each principle is a three-part unit — statement, governance implications for use of IT, outcomes — of which only the names were readable. It carries a **model** whose four elements are engage stakeholders, evaluate, direct and monitor ✅ (§7.1) and a **framework** of **six elements**: direction, capability, policy, delegation, performance, accountability ✅ — both imported from ISO/IEC TR 38502, per the Foreword (§5.1). It says, in its Introduction, that it "is addressed primarily to the governing body but recognizes that governance occurs throughout the organization" ✅. It contains **no requirements** in the certification sense, no controls, no metrics, no maturity method, no annex and no audit procedure (§8). Its 2015 predecessor was withdrawn on the same day it was published ✅. If you have read one sentence of it before this guide, you have read the abstract.

### 1.5 What This Guide Does Not Do

- It does not summarise the *content* of the eleven principles' clause text, because that text is behind the paywall and this pass will not invent it (§6). What it does quote is the part it could read: the Foreword, the Introduction, the ten terms and clause 4 (§2.3).
- It does not re-teach COBIT, ITIL, TOGAF or DORA's duties (§1.2).
- It does not recommend adoption, and it does not say a board should or should not buy the standard. It says what the standard is for, and what a board gets for CHF 155, and what it still has to write itself.
- It does not commit, push, or amend any sibling. The link conventions of `technology/` hold throughout: siblings are plain filenames, `data/` is `data/…`, `architecture/` is `architecture/…`, `ai_llm/` is `ai_llm/…`, and other series are `../banking/…` or `../management/…`.

---

## 2. The Document: What Twenty-One Pages Are

### 2.1 The Catalogue Record, Verified

Read at iso.org/standard/81684 on 27 December 2026 ✅:

| Field | Value |
| --- | --- |
| Reference | **ISO/IEC 38500:2024** |
| Title | *Information technology — Governance of IT for the organization* |
| Edition | **3** |
| Publication date | **2024-02**; stage **60.60** dated **2024-02-23** |
| Status | Published (60.60 "International Standard published") |
| Pages | **21** |
| Price | **CHF 155** (catalogue price, Swiss francs, before any national-body resale mark-up) |
| Technical committee | **ISO/IEC JTC 1/SC 40** (iso.org/committee/5013818) |
| ICS | **35.020** (Information technology (IT) in general) |
| Copyright line on the page | © ISO 2026 |

Two notes on that table. **CHF 155 is a catalogue price**, not a universal one: the same content resold through a national member body carries that body's price and currency, and the Australian storefront prices the 2010 adoption of the 2008 edition at **AUD 134.77** ✅ (store.standards.org.au, §3.2) — a different edition through a different channel, quoted here only to establish that the Swiss figure is one price among several. And **21 pages at CHF 155 is CHF 7.38 a page** (arithmetic this pass); the 2015 edition was **12 pages** ✅, so the revision added **9 pages**, a **75%** increase in length. Nine pages is what "aligning to ISO 37000" looks like on the cover sheet.

### 2.2 The Abstract, Quoted

Verbatim from the catalogue page ✅:

> "This document provides guiding principles for members of governing bodies of organizations and those that support them on the effective, efficient and acceptable use of information technology (IT) within their organizations.
>
> This document is applicable to:
> — the governance of the organization's current, and future, use of IT;
> — the governance of IT as a domain of governance of organizations.
>
> In terms of audience, this document is applicable to:
> — all organizations, including public and private companies, government entities, and not-for-profit organizations;
> — organizations of all sizes, from the smallest to the largest, regardless of the extent of their use of IT."

Four things are in that abstract and two are not. **In:** "guiding principles" (not requirements); the addressee ("members of governing bodies … and those that support them"); the scope (current and future use of IT; IT as a domain of organisational governance); and universality (all organisations, all sizes). **Not in:** any mention of the number of principles, the model, the framework elements, or the eleven names.

**The abstract is not a summary: it is clause 1 word for word** ✅ — read in the published preview (§2.3), the Scope clause carries the same two paragraphs and the same four bullets, in the same order. What the catalogue page shows, therefore, is the whole of the standard's scoping and nothing of its content.

### 2.3 The Structure, Read From the Published Preview

The catalogue page states the scope and the audience and nothing else: no normative references, no terms, no clause map, no preview. The ISO Online Browsing Platform link on the page returned **HTTP 403** ✅. What closed most of that gap is a **document preview of the standard in circulation** — the publisher-sample PDF distributed by the standards reseller iTeh (`standards.iteh.ai`, sample 81684 for this edition), read on 27 December 2026 ✅. It carries the front matter — contents (pp. ii–iv), **Foreword** (p. v), **Introduction** (p. vi) — and pages 1 to 4: clause 1 Scope, clause 2 Normative references, clause 3 Terms and definitions (3.1–3.10), and clause 4 *Good governance of IT* down to §4.2. It stops at the opening paragraph of §4.2 — Table 1, which the paragraph introduces, is not shown — and **the text of clauses 5, 6 and 7 is not in it**. Those clauses are readable only as contents entries, which is enough to establish their headings, their numbering and their order.

| Clause | Title | Subclauses as the contents lists them | Page |
| --- | --- | --- | --- |
| **1** | Scope | — | 1 |
| **2** | Normative references | **ISO 37000, *Governance of organizations — Guidance*** — and nothing else | 1 |
| **3** | Terms and definitions | 3.1–3.10 (§2.3.1) | 1 |
| **4** | Good governance of IT | 4.1 Outcomes of good governance of IT (4.1.1 Overview · 4.1.2 Effective performance · 4.1.3 Responsible stewardship · 4.1.4 Ethical behaviour) · 4.2 Principles, model and framework | 3 |
| **5** | Principles for the governance of IT | 5.1 Overview · **5.2 Purpose · 5.3 Value generation · 5.4 Strategy · 5.5 Oversight · 5.6 Accountability · 5.7 Stakeholder engagement · 5.8 Leadership · 5.9 Data and decisions · 5.10 Risk governance · 5.11 Social responsibility · 5.12 Viability and performance over time** — each with three subclauses: *x.1 Principle*, *x.2 Governance implications for use of IT*, *x.3 Outcomes* | 5 |
| **6** | Model for the governance of IT | 6.1 Introduction · 6.2 Governance of IT practice (**6.2.1 Engage stakeholders · 6.2.2 Evaluate · 6.2.3 Direct · 6.2.4 Monitor**) · 6.3 Management of IT practice · 6.4 Framework for the governance of IT | 14 |
| **7** | Framework for the governance of IT | 7.1 General · 7.2 Elements of the framework (7.2.1 General · **7.2.2 Direction · 7.2.3 Capability · 7.2.4 Policy · 7.2.5 Delegation · 7.2.6 Performance · 7.2.7 Accountability**) | 16 |
| **—** | Bibliography | — | 21 |

Five things read off that map, before a line of the clause text is read:

1. **The eleven names and their order are 38500:2024's own** ✅ — not an inference from ISO 37000. The contents lists them at 5.2–5.12, in the same order as ISO 37000's clauses 6.1–6.11 (§6.2). What is still unread is how 38500:2024 *words* each one; the name is the standard's, the sentence is still ISO 37000's (§6.1).
2. **Every principle carries the same three-part structure** — a statement, its governance implications for the use of IT, and its outcomes. A principle in this standard is not a paragraph; it is a three-cell unit.
3. **The model's order is the change**: Engage stakeholders (6.2.1) comes *first*, then Evaluate, Direct, Monitor (6.2.2–6.2.4) ✅.
4. **Governance and management are two clauses** — 6.2 "Governance of IT practice" and 6.3 "Management of IT practice" — the standard's own governance/management split, placed inside the model clause rather than argued in an annex.
5. **There are no annexes.** The contents runs from 7.2.7 straight to the Bibliography on p. 21. Whatever else is true of this edition, it has no appendix for the questions a reader would want answered.

**What the preview closed, and what it did not.** Closed ✅: the clause structure and numbering; the normative reference (ISO 37000, and only ISO 37000); the ten defined terms (§2.3.1); the three governance outcomes and their content (§2.3.3); the eleven principle names and order; the model's four elements and their order; the six framework elements by name; the Foreword's list of the three main changes (§5.1); and the Introduction's statement of who the standard is addressed to (§2.3.2). **Still behind the paywall ⚠:** the text of clauses 5 to 7.2.7 — the wording of the eleven principle statements, every *Governance implications for use of IT* and *Outcomes* subclause, and the definitions of the six framework elements. This guide quotes none of them, and cites ISO 37000's clause numbers for the principle statements for exactly that reason.

### 2.3.1 The Ten Defined Terms, Quoted

Clause 3 defines ten terms. All ten, verbatim ✅ (preview pp. 1–2):

| § | Term | Definition (verbatim) | What the wording carries |
| --- | --- | --- | --- |
| 3.1 | **direct** | "communicate desired purposes and outcomes" | A transmission verb — and the Note adds that management "can" set objectives, strategies and policies if authority has been delegated |
| 3.2 | **evaluate** | "consider and make informed judgements" | "Judgements", not measurements |
| 3.3 | **governance** | "human-based system comprising directing, overseeing and accountability" | A **system** made of people; three nouns, one of them not a verb |
| 3.4 | **governance of IT** | "system by which the current and future use of IT is governed" | Note 1: "a component or a domain of governance of organizations". Note 2 lists the synonyms: corporate, enterprise and organizational governance of IT |
| 3.5 | **information technology (IT)** | "resources used to acquire, process, store and disseminate information or data" | The Note extends "resources" to sensors, software, cloud computing and other software-based services |
| 3.6 | **investment** | "allocation of resources to achieve defined objectives and other benefits" | — |
| 3.7 | **management** | "fulfilment of the organization's objectives within the authority and accountability established by governance" | Management is defined **by its boundary**: authority and accountability are set by governance. This is the governance/management distinction in one line |
| 3.8 | **monitor** | "review as a basis for appropriate decisions and adjustments" | The Note adds "reviewing compliance with relevant legislation, regulations and organizational policies" |
| 3.9 | **use of IT** | "planning, design, development, deployment, operation, management and application of IT to fulfil business objectives and create value for the organization" | The Note: "the use of IT includes both the demand for, and the supply of, IT" |
| 3.10 | **digital capability** | "IT to enable or support a service, product or process of the organization" | The newest term in the list; it does not appear in the 2015 edition's vocabulary as this guide could read it |

Three of the ten are worth pausing on. **3.3 defines governance as a "human-based system"** — the phrase is unusual in a standards glossary and it is the definition this guide's thesis leans on: a *human* system is one that can produce a minute without a decision. **3.7 defines management only by subordination** — "within the authority and accountability established by governance" — which is the cleanest statement in the family of where the line lies. And **3.4's Note 2** settles a question a reader may have about the title: "corporate governance of IT", "enterprise governance of IT" and "organizational governance of IT" are declared equivalents of the phrase the standard uses.

### 2.3.2 The Introduction, Quoted: Three Tools and One Sentence

Two passages of the Introduction (p. vi) do work that no catalogue abstract does. First, the **three tools**:

> "It utilizes three tools for the governing body and associated governance and management practices to achieve good governance of IT:
> 1) Principles for the governance of IT — applying these principles to the responsible and strategic use of IT can lead to an organization that is more agile and adaptive.
> 2) Model for the governance of IT — the model shows the main governance tasks and interactions throughout the organization, leading to a clarity of decision-making and responsibilities for all aspects of the use of IT.
> 3) Framework for the governance of IT — the framework describes the elements through which the organization's governance of IT arrangements operate, which helps to ensure the critical actions of governance are considered and applied to the use of IT by the organization." ✅

And, two paragraphs earlier: **"This document provides principle-based guidelines and therefore does not include specific implementation detail."** ✅ That is the standard's own statement, in the standard, that it is not an implementation document — not an inference from the abstract's word "guiding".

Second, the **addressee sentence** — the line on which §5 of this guide rests:

> "This document is addressed primarily to the governing body but recognizes that governance occurs throughout the organization. It therefore provides guidance on the practice of governance of IT across the organization including the interaction and collaboration of all personnel, regardless of their job description." ✅

Read it against its own verb: the document is "addressed primarily to the governing body" *and* "recognizes that governance occurs throughout the organization". It does not say governance is *exercised* by everyone; it says the *practice* extends across the organisation "including the interaction and collaboration of all personnel, regardless of their job description". The 2024 claim survives, and the wording is more careful than the white paper's summary of it (§5.2).

The Introduction also places the document: "As the governance of IT is a domain of the governance of organizations, this document aligns to ISO 37000 and its principles of governance", and adds that it "can be used independently or to upgrade current governance based on the previous edition of ISO/IEC 38500" ✅.

### 2.3.3 Clause 4: the Three Outcomes in 38500's Own Words

Clause 4 (*Good governance of IT*, pp. 3–4) is the part of the standard that most readers do not reach, and it is the only place where 38500:2024 states what good governance is *for* — before any principle is named. Its opening sentence is the one the thesis leans on:

> "While the governing body retains ultimate accountability for the whole organization, the practice of governance of IT can occur throughout the organization." ✅ (§4.1.1)

And the scope of the subject, one paragraph later: the governance of IT "is applied broadly to the use of information technology including emerging technology, data and digital capabilities" ✅ — the phrase "data and digital capabilities" appears in the *scope of the subject*, not only in a title. The clause then defines the three outcomes (§4.1.2–4.1.4) in terms that are 38500's own and are not the ISO 37000 wording quoted in §5.3:

- **Effective performance** — "determined by the governing body and its understanding of the organization's context and stakeholder expectations", and measurable, says the standard, "by evaluating the following points": alignment of digital capabilities to the fulfilment of purpose; appropriate investment in IT "including degree of digitalization and innovation"; "appropriate value extraction from resources", including data, digital services and "the people creating, maintaining and using the digital capabilities"; "the linkage between data costs and how data use delivers better decision-making"; and "the degree to which digital capabilities are delivering agility and adaptability". ✅
- **Responsible stewardship** — expectations "can include" ensuring "that automated decisions are reasonable and justified (see **ISO/IEC 38507**)", protecting and using stakeholder data appropriately, "ensuring the security and resilience of the digital capabilities and data", "demonstrating appropriate risk governance, duty of care and good decision-making", and "adapting to the changing stakeholder requirements of transparency, explainability and impact assessments". ✅
- **Ethical behaviour** — expectations "can include" "consideration of IT asset ownership and data rights and obligations", access and rights of use, "consideration of social and environmental issues", confidentiality, "integrity and transparency in fulfilling obligations and commitments", and "compliance to regulations". ✅

Two things in that clause are worth carrying forward into §6. **The phrase "including human behaviour" survives the revision** — it appears in §4.1.4, in the sentence that says expectations are stated "to ensure that use remains within these parameters (including human behaviour)". It is no longer a principle; it is a parenthesis inside *Ethical behaviour*. ✅ And **clause 4 cites ISO/IEC 38507:2022** — the SC 42 standard on AI governance — by name, in §4.1.3, for automated decisions. 38500:2024 does not write its own AI clause; it points at a sibling held by another committee (§9.2). ✅

What clause 4 does **not** contain is equally verifiable from the preview: no metric, no threshold, no maturity level, no assessment and no control objective ✅. The word "shall" appears on pages 1–4 only in the Foreword's boilerplate about patents. The claim in §8.3 is now a reading, not an inference from an abstract.

### 2.4 The Development Timeline, Which Is on the Record

The life-cycle table is public ✅, and it is more interesting than a birth date: it shows a project that took **three and a half years**, a DIS that went to the FDIS stage **backwards from a full report** (see 40.99), and a long wait in publication.

| Stage | Date | Meaning on iso.org |
| --- | --- | --- |
| 10.99 | 2020-08-31 | New project approved |
| 20.00 | 2020-08-31 | New project registered in TC/SC work programme |
| 20.20 | 2021-02-08 | Working draft (WD) study initiated |
| 30.00 | 2021-12-13 | Committee draft (CD) registered |
| 30.20 | 2021-12-15 | CD consultation initiated |
| 30.60 | 2022-02-19 | Close of comment period |
| 30.99 | 2022-08-10 | CD approved for registration as DIS |
| 40.00 | 2022-08-11 | DIS registered |
| 40.20 | 2022-10-14 | DIS ballot initiated: 12 weeks |
| 40.60 | 2023-01-07 | Close of voting |
| 40.99 | 2023-04-28 | Full report circulated: DIS approved for registration as FDIS |
| 50.00 | 2023-05-04 | Final text received or FDIS registered for formal approval |
| 50.20 | 2023-06-28 | Proof sent to secretariat or FDIS ballot initiated: 8 weeks |
| 50.60 | 2023-08-24 | Close of voting. Proof returned by secretariat |
| 60.00 | 2023-08-24 | International Standard under publication |
| **60.60** | **2024-02-23** | **International Standard published** |

Two readings of that table. First, the **ballot was clean**: 40.99 is recorded as "DIS approved for registration as FDIS" on 2023-04-28, and 50.60 closed with the proof returned, both on time. Nothing in the life cycle shows a failed ballot or a referred-back draft — a contrast with its own 2015 edition, whose life cycle records a **30.92 "CD referred back to Working Group"** on 2013-05-23 and a **second** CD consultation ✅, and with ISO/IEC 38503:2022, referred back twice ✅ (iso.org/standard/75547). The 2024 revision was a document the committee could agree on.

Second, **six months in publication**: 60.00 on 2023-08-24, 60.60 on 2024-02-23. For a board that wants a standard to settle a live disagreement, that is the relevant number, not the ballot: the committee had approved the text by the end of August 2023, and the document could not be bought until the following February.

### 2.5 Who Holds It

**ISO/IEC JTC 1/SC 40**, "IT service management and IT governance" ✅ (iso.org/committee/5013818): secretariat **SA (Australia)**; created **2013**; chairperson **Ms Patricia Kenyon**, until end **2028**; scope "Governance of IT, Governance of data, IT service management, IT enabled services – business process outsourcing"; working groups WG 1 *Governance of Information Technology*, WG 2 *Service management*, WG 3 *IT-enabled services / Business Process Outsourcing*; **36 published standards, 4 under development** (the site notes the count "includes updates"); **liaison category A: ISACA**, itSMFI, OASIS, and the European Commission; **ISO/TC 309 (Governance of organizations)** is among the committees whose documents SC 40 can access, and vice versa ✅. Next meetings: **Delft, 7–11 June 2027**, and June 2028 ✅.

Two of those facts do real work later. **ISACA is a category-A liaison to the committee that writes 38500** ✅ — the same ISACA whose COBIT carries a domain called *Evaluate, Direct, Monitor* (§7.3). And **TC 309 is in the room** ✅ — the committee that wrote ISO 37000, whose principles 38500:2024 adopted (§6).

---

## 3. The Lineage: AS 8015 to Edition 3

### 3.1 The Chain, With Dates

ISO/IEC 38500 did not begin as an ISO standard. It began as an Australian one, and the Australian storefront still records the transitions.

| Step | Document | Date | Pages | Status this pass | Source |
| --- | --- | --- | --- | --- | --- |
| 0 | **AS 8015-2005**, *Corporate governance of information and communication technology* | Published **31/01/2005** | **9** | **[Superseded]** | store.standards.org.au ✅ |
| 1 | **ISO/IEC 38500:2008**, *Corporate governance of information technology* | Edition 1, **2008-06** (60.60 **2008-06-03**) | **15** | **Withdrawn** 95.99 **2015-02-11** | iso.org/standard/51639 ✅ |
| 2 | **AS/NZS ISO/IEC 38500:2010**, *Corporate governance of information technology* (Australian/New Zealand adoption of the 2008 edition) | Published **01/03/2010** | **15** | **[Superseded]** | store.standards.org.au ✅ |
| 3 | **ISO/IEC 38500:2015**, *Information technology — Governance of IT for the organization* | Edition 2, **2015-02** (60.60 **2015-02-11**) | **12** | **Withdrawn** 95.99 **2024-02-23** | iso.org/standard/62816 ✅ |
| 4 | **AS ISO/IEC 38500:2016** (Australian adoption of the 2015 edition) | — | — | **[Superseded]** | store.standards.org.au (listed in "Content history") ✅ |
| 5 | **ISO/IEC 38500:2024**, *Information technology — Governance of IT for the organization* | Edition 3, **2024-02** (60.60 **2024-02-23**) | **21** | **Published** 60.60 | iso.org/standard/81684 ✅ |

The succession is **same-day at each handover**: 2008's withdrawal is dated 2015-02-11, the day the 2015 edition was published ✅; 2015's withdrawal is dated 2024-02-23, the day the 2024 edition was published ✅ (iso.org/standard/62816). There is no gap in the lineage and no period in which two editions were simultaneously current.

### 3.2 What AS 8015 Was, and What It Was Not

**AS 8015-2005** is recorded by Standards Australia as *Corporate governance of information and communication technology*, published **31 January 2005**, **9 pages**, now superseded, with the scope line: "Provides guiding principles for Directors on the effective, efficient, and acceptable use of Information and Communication Technology (ICT) within their organization" ✅ (store.standards.org.au/product/as-8015-2005). Note the two differences that survive into every later edition: the addressee is **"Directors"**, and the subject is **"guiding principles"**, not requirements. The 2005 document's own drafting committee is not named on that page; the committee identifier IT-030 is widely reported ⚠ and not verified here.

The page also records the 2005 standard's own price today, **AUD 91.21**, and its status as **[Superseded]** ✅ — a nine-page document superseded by a fifteen-page one, which was superseded by a twelve-page one, which was superseded by a twenty-one-page one. The lineage alternates in length; only the last step is a large expansion (§2.1).

### 3.3 The 2008 Edition: The Title Was Different

**ISO/IEC 38500:2008** is titled ***Corporate governance of information technology*** — *not* "Governance of IT for the organization" ✅ (iso.org/standard/51639). It was Edition 1, published **2008-06**, **15 pages**, held by **ISO/IEC JTC 1** (the parent committee — SC 40 did not exist until 2013 ✅), classified **ICS 35.080** (software), and withdrawn on **2015-02-11** ✅. Its abstract: "provides guiding principles for directors of organizations (including owners, board members, directors, partners, senior executives, or similar)" and applies "to the governance of management processes (and decisions) relating to the information and communication services used by an organization", with guidance to "those advising, informing, or assisting directors" — a list including senior managers, monitoring groups, specialists, vendors, service providers and "IT auditors" ✅.

Three things changed between 2008 and 2015, and none of them is a principle: the **title** gained "Information technology — … for the organization"; the **ICS code** moved from 35.080 to 35.020; and the **owning committee** moved from JTC 1 to SC 40, which was created in 2013 ✅. That is a document being reclassified, not re-framed. The re-framing — "a subset or domain of organizational governance" — appears in the 2015 abstract ✅ and was already implicit.

### 3.4 The 2015 Edition: Twelve Pages, and a Vocabulary

**ISO/IEC 38500:2015** (Edition 2, **2015-02**, **12 pages**, ICS 35.020, SC 40, withdrawn 2024-02-23) ✅ expanded the abstract in three directions that the 2008 edition did not take:

- **The audience is enumerated**: "executive managers; members of groups monitoring the resources within the organization; external business or technical specialists … internal and external service providers (including consultants); auditors" ✅.
- **The scope is widened** to "the governance of the organization's current and future use of IT **including management processes and decisions** related to the current and future use of IT", with the note that those processes "can be controlled by IT specialists within the organization, external service providers, or business units" ✅.
- **The purpose is stated in three bullets**: "assuring stakeholders that, if the principles and practices proposed by the standard are followed, they can have confidence in the organization's governance of IT", "informing and guiding governing bodies in governing the use of IT", and "**establishing a vocabulary** for the governance of IT" ✅.

That third bullet is the one that dates the 2015 edition as a *governance-vocabulary* project. It is **absent** from the 2024 abstract ✅. So is the enumerated audience list. The 2024 edition's only addressee phrase is "members of governing bodies of organizations **and those that support them**" ✅ — a shorter, broader, vaguer phrase than "auditors, consultants, vendors, specialists". Set beside the committee's claim that 2024 "stresses that governance is exercised throughout the organization" ⚠, the change is a trade: the named list of outsiders (auditors, consultants, providers) drops out, and everyone inside the organization comes in.

### 3.5 A Lineage Question This Guide Cannot Answer

A standard titled *Governance of IT for the organization* published in 2024, whose principles are nine years younger than its model and whose model is fifteen years younger than its title, inevitably carries **layers**. The 2015 edition had one layer (2008's principles, plus a vocabulary purpose); the 2024 edition has at least two (37000's principles, plus a dissolved addressee). Whether the 2024 text still carries material inherited from 2008 that sits awkwardly beside the 37000 principles — for example, whether "acquisition" survives in any form (§6.4) — cannot be determined without the text. It is recorded as an open question in §17, not resolved by inference.

---

## 4. The 2015 Edition: Six Principles and the Model Most Board Papers Cite

### 4.1 Why the Withdrawn Edition Still Matters More in Practice

The 2015 edition is withdrawn ✅, and it is still the edition that appears in board papers, policy libraries, tender documents and training decks — because it was current for **nine years** (2015-02-11 to 2024-02-23) ✅, because the six principles are short enough to quote, and because a bank's IT governance policy written in 2017 was written to it. **Nine years against two.** Any bank that adopted 38500 before 2024 has a 2015-shaped policy. This section states the 2015 edition precisely, because a policy audit will find it.

### 4.2 The Six Principles, With the Question Each Puts

The six principle names and their question form are carried on the sibling's verified ledger ([it_governance_guide.md](it_governance_guide.md) §5.2) ⚠ (cross-reference ledger). This pass could not read them at a primary source: the 2015 text is withdrawn and paywalled, the catalogue abstract does not enumerate them ✅, and the OBP is blocked ✅. They are reproduced here to make the guide self-contained, and **not** presented as a fresh verification.

| Principle (2015) | The question it puts to a governing body |
| --- | --- |
| **Responsibility** | Who is accountable for this use of IT, individually, and have they been told? |
| **Strategy** | Does the organisation's use of IT demonstrably serve the organisation's purpose and its strategy? |
| **Acquisition** | Is this acquisition the right choice, made for a sound reason, at a defensible price, compared against alternatives? |
| **Performance** | Is IT performing where the organisation needs it to, and is the measurement independent of the deliverer? |
| **Conformance** | Does the use of IT conform to obligations, policies and internal commitments — and is nonconformance visible? |
| **Human behaviour** | Does the design of the governance account for the behaviour of the people using and running IT, including their incentives? |

Two of the six are unusual among international standards and both are load-bearing: **Acquisition** is the only principle that puts a price on a governance decision; **Human behaviour** is the only principle that admits that a control description is not a control (§4.4).

### 4.3 The Model: Evaluate, Direct, Monitor

The 2015 edition's model is the triad **Evaluate — Direct — Monitor**. Verified here at a primary source only indirectly, and the guide says so: the 2015 text is paywalled, while **ISO/IEC TS 38508:2024** (published 23 February 2024 ✅) describes its own purpose as guiding governing bodies "to **evaluate, direct and monitor** the introduction and use of a digital service platform, **applying the governance principles of ISO/IEC 38500**" ✅ (iso.org/standard/82288). A family member published the same day as 38500:2024 uses the triad as 38500's model vocabulary — which is evidence that the triad survived the revision (see §7.2), and the nearest a paywall-blind pass can get to the 2015 diagram.

What each element is for, in the plainest terms and **as this guide's construction, not as quoted text**:

| Element | The act | The artefact it should leave |
| --- | --- | --- |
| **Evaluate** | Form a view on the organisation's present and future use of IT, its options and its constraints | An assessment with a date on it — not an opinion |
| **Direct** | Assign the work, the authority, the limits and the accountability | A delegation schedule, a policy, a named owner |
| **Monitor** | Check performance against what was directed, through measures not supplied by the deliverer | A measure, a review date, a report to the body |

The model's defect is visible in the middle column: **Monitor has no unit, no period and no threshold.** It says a governing body must monitor; it does not say what a good number looks like. That is the gap that ISO/IEC 38503:2022 and TS 38501-2:2026 exist to fill, ten and twelve years later (§8.4, §9.3).

### 4.4 "Human Behaviour" Is the Principle That Dates the Edition

Of the six, **human behaviour** is the one that most repays a reader in 2026, and it is the one with the least obvious successor in the 2024 list (§6.4). Its argument is not soft: a control description assumes a person behaves as the description says, and the principle is the standard's acknowledgement that the assumption fails. It is the same argument the security sibling makes about evidence and the same argument the governance sibling makes about mechanisms that only work when they are communicated ([it_governance_guide.md](it_governance_guide.md) §4.6).

The 2024 edition replaced six named principles with eleven adopted from a document about organisational governance in general. Whether "human behaviour" survived as a sub-clause of **Leadership** (which in ISO 37000 addresses "an ethical and values-based organizational culture" ✅) or vanished is **not verified** — the ISO 37000 list contains no principle of that name ✅ (§6.4). The 2015 principle's question is still the right question. The 2024 edition does not appear to ask it under that name.

### 4.5 The 2015 Family: What a Bank Bought in 2017

A bank that adopted 38500 in 2017 was buying a **package**, because the family was already there: **ISO/IEC TS 38501:2015** *Implementation guide* (published 2015-04-02, 15 pages, withdrawn **2026-10-27**) ✅, **ISO/IEC TR 38502:2014 then 2017** *Framework and model* (Edition 2, 2017-12, 11 pages) ✅, and **ISO/IEC 38505-1:2017** for data ✅. If the policy library is from that period, the assessment question is not "does our policy cite 38500" but "which edition of which sibling does it cite" — because most of that package has since been withdrawn or revised (§9).
---

## 5. The 2024 Revision: What the Committee Says Changed

### 5.1 The Standard's Own Account: the Foreword's Three Changes

The primary account of what changed between the two editions is now the **Foreword of the 2024 edition itself** (p. v), read in the published preview ✅ (iteh.ai sample 81684, 27 December 2026). It is short enough to quote in full:

> "This third edition cancels and replaces the second edition (ISO/IEC 38500:2015), which has been technically revised.
>
> The main changes are as follows:
> — the principles for governance of IT and alignment to the principles of governance in ISO 37000 have been elaborated;
> — the model has been updated to include "engage stakeholders";
> — a framework for the governance of IT has been updated from ISO/IEC TR 38502." ✅

The Foreword also names the authoring body: the document "was prepared by Joint Technical Committee ISO/IEC JTC 1, Information technology, Subcommittee SC 40, IT service management and IT governance" ✅.

Read those three lines as a committee's statement, because they are the whole of it:

- **"Elaborated", not "replaced".** The principles were worked up and aligned to ISO 37000's. The foreword does not say the 2015 six were abolished — and it does not say what became of *acquisition*, *conformance* or *responsibility* either (§6.4, §2.3.3 for "human behaviour").
- **The model change is stated exactly**: "updated to include 'engage stakeholders'". Nothing about its position — which the contents page supplies (§2.3): 6.2.1, first.
- **A third change the white paper's summary does not lead with**: **the framework was "updated from ISO/IEC TR 38502"** — the six-element framework the standard now carries is imported from the Technical Report, not written afresh. §5.4's table is therefore the standard's own element names, confirmed at 7.2.2–7.2.7 (§2.3) ✅.

What the foreword does **not** contain: no sentence "six principles to eleven", and nothing about the addressee. Those two statements come from the white paper (§5.2) and, for the addressee, from the standard's own Introduction, which is quoted at §2.3.2 ✅.

Corroboration from other documents, kept because each is checkable independently of the preview:

| Corroboration available at a primary source this pass | Mark |
| --- | --- |
| 38500:2024 has **eleven principles** — "for each of the 11 principles listed in ISO/IEC 38500" | ✅ TS 38501-2:2026 abstract (iso.org/standard/92238) |
| ISO 37000:2021 exists, is *Governance of organizations — Guidance*, is 36 pages / CHF 196, held by ISO/TC 309, and was **confirmed in 2026** (90.93, 2026-08-04) | ✅ iso.org/standard/65036 |
| ISO 37000:2021 has **eleven principles** in three categories (1 primary, 4 foundational, 6 enabling) | ✅ committee.iso.org, ISO/TC 309 slide deck; ✅ Table 1 of the content overview |
| SC 40 and TC 309 are formally connected — each can access the other's documents | ✅ iso.org/committee/5013818; iso.org/committee/6266703 |
| 38500's model vocabulary is **evaluate, direct, monitor** | ✅ TS 38508:2024 abstract (iso.org/standard/82288) |

### 5.2 The Claims, as the Committee Put Them, on the Sibling's Ledger

⚠ Cross-reference ledger — [it_governance_guide.md](it_governance_guide.md) §5.3, which read the SC 40 white paper on the differences between the two editions. **This pass still could not re-read that white paper** (not linked from the committee page as retrieved; committee file-store paths 400/404; three web queries empty), so its wording stays on the sibling's ledger. Five claims, each now set against what the standard's own pages say:

1. **Why the revision happened**: since the initial publication "there have been significant changes in information technology, which have affected not only information and technology but also the pace and scope of organizational change", impacting "the structure and operations of organizations, stakeholder expectations and therefore the governance requirements". — ⚠ white paper only; the standard's Introduction gives a shorter version in its own words ("The growing threat of cybersecurity and risks emanating from emerging technologies increases this focus") ✅.
2. **Alignment**: 38500:2024 "is now aligned with ISO 37000 Organizational governance", and explains the implications for the governance of IT of ISO 37000's **three outcomes**. — ✅ now also the standard's own words: "As the governance of IT is a domain of the governance of organizations, this document aligns to ISO 37000 and its principles of governance" (Introduction; §2.3.2), and the Foreword's first change bullet.
3. **The count**: "38500:2024 has now adopted the principles within ISO 37000 with guidance on how they apply to the Governance of IT … This change results in a move from six principles to eleven". — ✅ for the eleven (contents 5.2–5.12, in ISO 37000's order); ⚠ for "six" as the 2015 count, which this pass still carries on the sibling's ledger (the 2015 text was not read).
4. **The model**: the "more noticeable change" was the addition of **"engage stakeholders"** as an element. — ✅ now the Foreword's own words, verbatim (§5.1), and the contents (6.2.1).
5. **The addressee**: "Rather than primarily addressing the exercise of Governance by governing bodies, the new guidance stresses that **governance is exercised throughout the organization**, with management operating within the framework defined by the governing body". — ✅ now corroborated by the standard itself, with a careful wording: "addressed primarily to the governing body but recognizes that governance occurs throughout the organization" (Introduction; §2.3.2). The white paper's stronger verb ("exercised") is the white paper's.

Number 3 is the load-bearing claim for the thesis and it is the one corroborated at a primary source ✅ (§5.1). Number 5 is the claim that changes what the document *is*, and it is now verified at the standard's own page — with "occurs" where the white paper said "exercised".

### 5.3 The Three Outcomes, Verified at Source

The three outcomes the white paper says 38500:2024 explains are ISO 37000's, and they appear, with their sub-items, in the ISO 37000:2021 text. Read at a publicly posted copy of the standard's content overview (© ISO 2021) ✅ secondary, and recorded in the sibling ✅:

| Outcome | What the organisation is, in ISO 37000's words ✅ |
| --- | --- |
| **Effective performance** | "is true to its purpose; performs as required; generates value for stakeholders; remains in alignment with its policies and relevant stakeholder expectations" |
| **Responsible stewardship** | "makes use of resources in a responsible manner; effectively balances positive and negative impacts; considers the global context; ensures its contribution to sustainable development; engenders the trust and confidence of the communities within which it operates, and beyond" |
| **Ethical behaviour** | "behaves in accordance with accepted principles of right or good conduct … including demonstrating: an ethical culture; accountability through accurate and timely reporting on its performance and stewardship of resources; fairness in the treatment of, and engagement with, stakeholders; integrity and transparency in fulfilling its obligations, and commitments; competence and probity in the manner in which it makes decisions" |

Read that third outcome's last sub-item again: **"competence and probity in the manner in which it makes decisions"** ✅. The outcome the 2024 revision imported into IT governance names *competence* — in the general governance standard. Whether 38500:2024 carries that word into its own text is unverified (§12).

### 5.4 The Six Framework Elements

The Foreword states that "a framework for the governance of IT has been updated from ISO/IEC TR 38502" ✅ — the framework is imported from the Technical Report. The contents of clause 7 lists the elements at **7.2.2 to 7.2.7**, in this order and with these names, so the names are now the standard's own ✅ (preview p. iv, §2.3):

| Element (38500:2024 §) ✅ | The question this guide would put to a board | Where a bank's evidence usually fails |
| --- | --- | --- |
| **Direction** (7.2.2) | What did we direct this year, and against which goal? | A direction with no date and no addressee |
| **Capability** (7.2.3) | Can the organisation actually do the thing it has directed? | Capability asserted from a headcount chart |
| **Policy** (7.2.4) | Which policies encode our decisions, and which encode somebody's preference? | Policy with no approval minute |
| **Delegation** (7.2.5) | Who holds which right, up to what limit, and where is it written? | The schedule does not exist, or is not reviewed |
| **Performance** (7.2.6) | Who measures, and do they deliver the thing measured? | The measurement comes from the supplier |
| **Accountability** (7.2.7) | Who answers when it fails, and can the answer be evidenced? | Accountability named to a committee, not a person |

The **wording** of each element's subclause (7.2.2–7.2.7) is in the text the preview does not carry, and the question column is **this guide's construction**, not the standard's. What is verified is the count, the six names and their order. The sibling's §5.4 carries the white paper's quoted wording of the same six ⚠ (cross-reference ledger).

**Delegation is the element a self-assessment skips**, and the reason is structural: it is the only one of the six that requires an artefact — a schedule with a limit and a review date. The other five can be answered with a sentence. That is the join between this guide, §8, and [it_governance_guide.md](it_governance_guide.md) §8's delegation schedule.

### 5.5 What the Revision Did *Not* Change

This is the part a reader who has been told "the standard was revised" never hears:

- **The title, the committee, the ICS code and the price band.** Title unchanged since 2015 ✅; SC 40 unchanged ✅; ICS 35.020 unchanged ✅; 21 pages at CHF 155 ✅ against 12 pages at an unpublished 2015 price.
- **The status of guidance.** "Guiding principles" in 2015 ✅, "guiding principles" in 2024 ✅. No "requirements", no "shall" claimed in either abstract — and the readable text of clauses 1–4 contains no "shall" either (§2.3.3).
- **The absence of a certification route.** No certification-requirements standard exists in the 3850x family before or after (§8.1).
- **The scope of application.** Both editions apply to "all organizations … and all sizes, from the smallest to the largest" ✅.
- **The absence of numbers.** Neither abstract mentions a metric, a threshold, a maturity level or an assessment. The family added assessment *in other documents* (§9.3), not in 38500.

The revision changed **the source of the principles, their number, the model's elements, and the addressee**. It changed nothing a board could point to as a new duty.

---

## 6. The Eleven Principles: What Was Verified and What Was Not

### 6.1 What Is Verified, and Where

Four facts are verified at a primary source:

1. **38500:2024 lists eleven principles, and the names and order are the standard's own** ✅ — read on the contents page of the published preview (pp. iii–iv, §2.3): clause 5 runs **5.2 Purpose · 5.3 Value generation · 5.4 Strategy · 5.5 Oversight · 5.6 Accountability · 5.7 Stakeholder engagement · 5.8 Leadership · 5.9 Data and decisions · 5.10 Risk governance · 5.11 Social responsibility · 5.12 Viability and performance over time**. Each is a three-part unit — *x.1 Principle*, *x.2 Governance implications for use of IT*, *x.3 Outcomes* — and the contents shows them **flat**: eleven in a row, with no group heading between them.
2. **The count is independently corroborated** by ISO/IEC TS 38501-2:2026's abstract: "sample governance of IT characteristics **for each of the 11 principles listed in ISO/IEC 38500** (see Annex A)" ✅ (iso.org/standard/92238).
3. **The order is ISO 37000's.** The eleven names at 5.2–5.12 stand in the same sequence as ISO 37000's clauses 6.1–6.11 ✅ — compare the table below.
4. **ISO 37000:2021's eleven principles, by name, category, clause and statement, were read this pass** ✅ — at **committee.iso.org** (ISO/TC 309's own file store, slide 4 and slide 10 of the TC 309 presentation, February 2022) and in the standard's **Table 1** as reproduced in the content overview ✅.

**What is still not verified, and why the Statement column is ISO 37000's.** The preview stops before clause 5, so the text of each 38500:2024 principle — its statement, its governance implications, its outcomes — was not read. Therefore: whether 38500:2024 **words the eleven exactly as 37000 words them**; whether it **groups** them (the 38500 contents shows no group headings, where ISO 37000's table has three categories); whether it **adds, drops or renames** anything in the statement. The statements below are **ISO 37000's wording**, quoted as the source document's. Cite the **names and order** as 38500:2024's ✅ and the **statements** as ISO 37000's.

### 6.2 The Eleven Names, at ISO's Own Committee Store

Statement column read at committee.iso.org (ISO/TC 309, *ISO 37000:2021 Governance of organizations — Guidance*, presentation v1 February 2022) ✅ and confirmed against Table 1 of the content overview ✅; the 38500:2024 clause numbers are from the standard's own contents page ✅ (§2.3):

| # | Principle | 38500:2024 § (preview contents) ✅ | ISO 37000 § | Category (ISO 37000) | Statement (ISO 37000 wording) ✅ |
| --- | --- | --- | --- | --- | --- |
| 1 | **Purpose** | **5.2** | 6.1 | Primary | "The governing body should ensure that the organization's reason for existence is clearly defined as an organizational purpose … The governing body should also ensure that an associated set of organizational values is clearly defined." |
| 2 | **Value generation** | **5.3** | 6.2 | Foundational | "The governing body should define the organization's value generation objectives such that they fulfil the organizational purpose in accordance with the organizational values and the natural environment, social, and economic context within which it operates." |
| 3 | **Strategy** | **5.4** | 6.3 | Foundational | "The governing body should direct and engage with the organizational strategy, in accordance with the value generation model, to fulfil the organizational purpose." |
| 4 | **Oversight** | **5.5** | 6.4 | Foundational | "The governing body should oversee the organization's performance to ensure that it meets the governing body's intentions for, and expectations of, the organization, its ethical behaviour and its compliance obligations." |
| 5 | **Accountability** | **5.6** | 6.5 | Foundational | "The governing body should demonstrate its accountability to the organization as a whole and hold to account those to whom it has delegated." |
| 6 | **Stakeholder engagement** | **5.7** | 6.6 | Enabling | "The governing body should ensure that the organization's stakeholders are appropriately engaged and their expectations considered." |
| 7 | **Leadership** | **5.8** | 6.7 | Enabling | "The governing body should lead the organization ethically and effectively and ensure such leadership throughout the organization." |
| 8 | **Data and decisions** | **5.9** | 6.8 | Enabling | "The governing body should recognize data as a valuable resource for decision-making by the governing body, the organization and others." |
| 9 | **Risk governance** | **5.10** | 6.9 | Enabling | "The governing body should ensure that it considers the effect of uncertainty on the organizational purpose and associated strategic outcomes." |
| 10 | **Social responsibility** | **5.11** | 6.10 | Enabling | "The governing body should ensure that decisions are transparent and aligned with broader societal expectations." |
| 11 | **Viability and performance over time** | **5.12** | 6.11 | Enabling | "The governing body should ensure that the organization remains viable, and performs over time, without compromising the ability of current and future generations to meet their needs." |

Three observations on the list, all factual, none of them a mapping:

- **It has a centre.** ISO 37000 says "the pursuit of purpose is at the centre of all organizations and of primary importance for the governance of organizations … All other principles are to be read in the context of the application of this principle" ✅. A list with a primary principle is not a checklist; it is a hierarchy, and a board reading it top-down gets a different document from a board ticking it left-to-right.
- **Three of the eleven are IT-shaped without being IT-specific**: *Data and decisions*, *Risk governance*, *Viability and performance over time*. A 2024 IT-governance standard built on this list can speak to data and to risk without adding a single clause of its own — which is exactly what the SC 40 documents 38505-1:2026 and 38507:2022 do from outside (§9).
- **None of the eleven is called "acquisition", "conformance", "responsibility" or "human behaviour"** ✅ — the four 2015 names that do not reappear in the 37000 list. *Strategy* reappears by name; *performance* appears as half of *Viability and performance over time*. What happened to the other four in 38500:2024's transposition is **not verified** and is not inferred here (§6.4).

### 6.3 How the Names Were Finally Confirmed

For most of this pass the eleven names could not be got from 38500:2024 at all: they appear **in an image** on the white paper page (the sibling's finding ✅ cross-reference ledger), and images are not text. They are not in any catalogue abstract ✅, not on the SC 40 committee page ✅, and not in 38500:2024's abstract ✅; the ISO Online Browsing Platform returned **HTTP 403** ✅. The route that worked first was **ISO 37000's own material on ISO's committee server** — a primary source for the source document, not for 38500.

They were then confirmed **from the standard itself**: the contents page of the published preview (pp. iii–iv) lists all eleven at 5.2–5.12, in ISO 37000's order, with the three subclauses under each (§2.3) ✅. The names and the order are therefore now 38500:2024's own and no longer need to be carried from 37000. What is still carried is the **sentence** under each name (§6.1).

### 6.4 The Question of the Missing Four

A reader can see the problem without the paywall: four principles the 2015 edition named do not appear among the eleven ✅ — *acquisition*, *conformance*, *responsibility*, *human behaviour* — and neither the 2024 edition's abstract nor its Foreword says what became of them. Three possibilities, all consistent with the evidence, one now eliminated:

- **Possibility one — folded into the guidance under other principles** (a conformance requirement inside *Oversight*, an acquisition test inside *Value generation*). Not verified; the clause text is behind the paywall.
- **Possibility two — dropped as IT-specific advice a generic governance standard should not carry.** Not verified as a decision, though the absence of the names from the contents is a fact ✅.
- **Possibility three — retained in an annex.** **Eliminated** ✅: the contents runs from 7.2.7 straight to the Bibliography on p. 21; there is no annex (§2.3).

And one of the four has been **traced to a sentence**: **"human behaviour" appears verbatim in §4.1.4** — "expectations are clearly stated to ensure that use remains within these parameters (including human behaviour)" ✅ (§2.3.3). It is no longer a principle; it is a parenthesis inside *Ethical behaviour*. That is the only one of the four this pass could find, and it is a phrase, not a clause.

What can be said without the remaining text: the question *"is this acquisition the right choice, at a defensible price, compared against alternatives?"* — the 2015 principle's question, and the only one of the six with a price in it — is not the name of any principle in the 2024 list ✅, so a board that relied on a 2015-shaped policy for its procurement gate is relying on a principle the new edition does not name.

---

## 7. The Model: Engage Stakeholders, Evaluate, Direct, Monitor

### 7.1 The Four Elements, and Their Order, From the Contents

The model is now read at the source. The contents (p. iii) puts clause 6, *Model for the governance of IT*, as: 6.1 Introduction · **6.2 Governance of IT practice**, with four subclauses in this order — **6.2.1 Engage stakeholders · 6.2.2 Evaluate · 6.2.3 Direct · 6.2.4 Monitor** · **6.3 Management of IT practice** · 6.4 Framework for the governance of IT ✅ (§2.3).

Three readings of that ordering, and none of them needs the clause text:

1. **Engagement comes first.** The 2024 addition is not an appendix at the end of the cycle: it is 6.2.1, before *evaluate*. A board that engages after it has evaluated is consulting on a decision it has already formed; one that engages before is evaluating with the stakeholders' expectations as an input.
2. **The triad survives intact beneath it** — evaluate, direct, monitor at 6.2.2–6.2.4 — and they are *subclauses of a practice*, not the model's name: the clause is called "Governance of IT practice", and the four verbs are what the practice consists of.
3. **Management gets its own practice clause** (6.3, "Management of IT practice") beside governance's (6.2) — the governance/management split of §2.3.1 term 3.7, carried into the model clause rather than argued in an annex.

There is a fourth fact, in clause 3: **the standard defines its own model verbs as terms** — *direct* is 3.1, *evaluate* is 3.2, *monitor* is 3.8 — each with a Note on what it means "within the context of the governance of IT" (§2.3.1) ✅. The model is a glossary before it is a diagram.

Corroborated at one remove, as before: ISO/IEC TS 38508:2024 (published 2024-02-23 ✅, the same day as 38500:2024) describes itself as guiding governing bodies "to **evaluate, direct and monitor** the introduction and use of a digital service platform, applying **the governance principles of ISO/IEC 38500**" ✅ (iso.org/standard/82288) — which is what that standard does with the triad; it does not contradict the four-element model.

Note what TS 38508 shows about how the model is used: **it is used for a single decision** — "the introduction and use of a digital service platform" — which is the use this guide puts it to in §11 and §15. The model is a cycle for one decision, not a calendar.

### 7.2 The 2024 Addition: "Engage Stakeholders"

Now verified at the source rather than carried: the Foreword says "the model has been updated to include 'engage stakeholders'" ✅, and the contents names 6.2.1 *Engage stakeholders* ✅ — the phrase is the standard's own, and it sits first (§7.1). What remains unverified is the **content** of the subclause (the text of 6.2.1 is not in the preview), the diagram the standard carries, and whether the elements are joined in a loop — the node names are readable, the arrows are not ⚠.

What can be said on the names alone is that the addressee change (§5.2 claim 5, §2.3.2) and the model change are the same change: if the standard "recognizes that governance occurs throughout the organization", then the parties whose expectations the governing body must consider include the people doing the governing. A model with three verbs for the board and no verb for the organisation is a model whose addressee is only the board — and 2024 supplied exactly that missing verb, first in the list.

### 7.3 The COBIT Question: EDM Is the Same Three Words

COBIT's governance domain is called **EDM — Evaluate, Direct, Monitor**; the sibling's strategy guide records it, with the four management domains, and the sibling governance guide records that **COBIT 2019 has 40 governance and management objectives across five domains** ([it_strategy_guide.md](it_strategy_guide.md) §4.2) ✅ (cross-reference ledger). The same three verbs appear in both documents. This is the most common confusion in the field and it is worth being exact about:

| | **ISO/IEC 38500's model** | **COBIT's EDM domain** |
| --- | --- | --- |
| What it is | A model of what a **governing body does** with respect to IT: engage stakeholders, evaluate, direct, monitor | A **domain of an objectives framework** — one of five, containing governance objectives (the sibling records 5 EDM objectives within 40) |
| Granularity | Four elements, 6.2.1–6.2.4 ✅ | Named objectives, each with purpose, guidance and evidence expectations |
| What it produces | A description of the body's practice | An assessable governance system with capability levels |
| Can it be audited? | Not as a statement; only its artefacts can be examined | Yes — against the objectives and the assessment programme |
| Who wrote it | ISO/IEC JTC 1/SC 40, with **ISACA as a category-A liaison** ✅ | ISACA, the same organisation |

**The mapping question, stated honestly.** There is **no mapping document between ISO/IEC 38500 and COBIT in the SC 40 catalogue** read this pass ✅ — no SC 40 standard or technical report has mapping or crosswalk in its title (the family is listed in §9). ISO/IEC TS 20000-11:2021 maps ISO/IEC 20000-1 to ITIL, not 38500 to COBIT ✅. So any 38500↔COBIT crosswalk a bank is handed in a vendor pack is **somebody's construction**, and the only formal connection on the record is the liaison: **ISACA, category A, at the committee** ✅ (iso.org/committee/5013818). A bank that needs the crosswalk should build it and label it, as §11 does, rather than buy one.

### 7.4 What the Model Asks That a Framework Cannot

Three sentences that a board can test itself against, all this guide's construction:

1. **Has this body evaluated anything this year, in writing, with a date?** Not "received an assessment" — evaluated.
2. **Has it directed anything — assigned it, limited it, named the person?** A direction without a name and a limit is a wish.
3. **Has it monitored anything through a measure it did not receive from the party measured?** If the number came from the supplier, it monitored the supplier's number.

If the answer to all three is no, the body has a framework estate and no model. That is the failure mode [it_governance_guide.md](it_governance_guide.md) §10 calls governance theatre, and 38500 is the document that would let the body say so about itself.

---

## 8. What the Standard Does Not Require

### 8.1 No Certification Scheme: What the Catalogue Shows

A certification scheme leaves fingerprints: a standard of *requirements*, and a standard of **requirements for bodies providing audit and certification** of that system. SC 40's catalogue shows the second kind for its other product line and **not** for the 3850x family:

- **ISO/IEC 20000-6:2017**, *Information technology — Service management — Part 6: Requirements for bodies providing audit and certification of service management systems*, stage **90.93** — in the **same committee's** catalogue ✅.
- **ISO 37304:2026**, *Compliance management systems — Requirements for bodies providing audit and certification of compliance management systems*, stage 60.60 — in the **liaison committee's** catalogue (TC 309) ✅.
- **Nothing equivalent** for 38500, 38501, 38502, 38503 or any 3850x — the SC 40 catalogue listing read this pass contains no such entry ✅.

And one explicit disclaimer, in the newest sibling: **ISO/IEC TR 38509:2026** states "It is **not intended or appropriate for certification purposes or for regulatory or contractual use**" ✅ (iso.org/standard/89911). That is a Technical Report's disclaimer, not 38500's own — 38500:2024's abstract makes no such statement ⚠ (it says "guiding principles", which is weaker than either). Treat any offer to "certify your organisation to ISO 38500" as a claim with no scheme behind it in the ISO catalogue ✅.

### 8.2 But Assessment *Does* Exist — and It Is Not Nothing

Here is the correction this guide owes to any reader who has been told "a principles standard has no instruments". It has them; they are just **not in 38500**:

| Instrument | What it is | Why it is not a certification scheme |
| --- | --- | --- |
| **ISO/IEC 38503:2022**, *Governance of IT — Assessment of the governance of IT* (24 pages, CHF 135, SC 40, published 2022-01-17) ✅ | "approaches for conducting the assessment, the criteria against which the assessment can be made, guidance on the evidence that can be used for the assessment, as well as **a method for determining the maturity of the organization's governance of IT**" ✅ | An assessment guidance with a maturity method; no requirements, no certifying body |
| **ISO/IEC TS 38501-2:2026**, *… implementation guidance — Part 2: Assessment scheme and examples* (15 pages, CHF 100, published 2026-08-25) ✅ | "guidance on the **assessment scheme** … establishes the **assessment framework and rating scale** appropriate for principles-based governance of IT, and provides **sample governance of IT characteristics for each of the 11 principles** listed in ISO/IEC 38500 (see Annex A)" ✅ | It is an **assessment scheme** for a principles-based standard — a rating scale, not a pass mark |
| **ISO 37004:2023**, *Governance of organizations — Governance maturity model — Guidance* (TC 309, 60.60) ✅ | A maturity model at the **organisational governance** level | Not IT, not 38500, and not a scheme |

Note the phrase **"rating scale appropriate for principles-based governance of IT"** ✅ (TS 38501-2:2026). A rating scale is what you build when you cannot build a pass mark. That is the family admitting, in ISO's own words, that the parent standard has nothing to fail against — and building a way to *grade* it instead. This is the single most useful sentence in the family for a board, and it is in a 15-page Technical Specification, not in the 21-page standard.

### 8.3 No Controls, No Metrics, No Thresholds

The catalogue abstracts of 38500:2015 and 38500:2024 ✅ contain no control objectives, no metric, no threshold, no maturity level and no audit procedure. The family's abstract for 38503 is where "criteria" and "maturity" first appear ✅. And the readable pages of the 2024 text — contents, Foreword, Introduction, Scope, Terms and clause 4 down to §4.2 ✅ — confirm it: no metric, no threshold, no maturity level, no assessment, no control objective; the word "shall" appears only in the Foreword's boilerplate about patents (§2.3.3). So: **38500 names none of the three things a board paper needs to be decided** — no number, no limit, no test. A bank that wants a number buys 38503 or builds one; a bank that wants a limit takes it from its risk appetite framework; a bank that wants a test takes it from internal audit or COBIT.

### 8.4 "Principles Cannot Be Failed" — the Argument, Concretely

The argument is usually made loosely. Here it is in four steps, each resting on something ISO published:

1. **A principle is a statement of what a governing body should attend to, not a requirement.** 38500:2024's abstract says "guiding principles" ✅. ISO's drafting convention reserves "shall" for requirements standards; a document with no requirements has no nonconformity to find. (This pass could not read 38500:2024's clauses to confirm the absence of "shall" — the absence is inferred from the document type and the abstract ⚠.)
2. **ISO has a Technical Report about how to write this kind of document.** **ISO/IEC TR 38504:2016**, *Governance of information technology — Guidance for principles-based standards in the governance of information technology*, 8 pages, confirmed (90.93, 2023-08-25) ✅, whose abstract: it "provides guidance on the information required to support **principles-based standards** in the area of governance and management of information technology", including "general recommendations, identification of elements and advice for their formulation", and "does not describe the detail of specific principles" ✅. ISO wrote an instruction manual for principles documents. That is the strongest available evidence that "principles-based" is a deliberate document class, not an accident of drafting.
3. **A family member declares itself written to that manual.** ISO/IEC 38506:2020: "This document is **written in accordance with the principles of ISO/IEC TR 38504:2016**" ✅ (iso.org/standard/56640). A principles standard that meets a principles-standard house style is a genre.
4. **Therefore the only thing that can go wrong is failure to cite.** An auditor examining a bank against 38500 finds a board that discussed eleven/ six principles and nothing that says it did not. Which is why the sibling guide's whole discipline (§12 there: the refusal) is not in 38500: the standard that cannot be failed is also the standard that cannot refuse.

### 8.5 What Is *Not* Missing, and Should Not Be Read Into It

Three things 38500 does not contain and is sometimes criticised for: a **maturity model** (it has none; 38503:2022 does ✅), **evidence requirements** (38503:2022 carries "guidance on the evidence that can be used" ✅), and **implementation steps** (38501-1:2026 and TS 38501-2:2026 carry them ✅). All three were **published outside 38500**, some of them twelve years later. The criticism "38500 has no method" is true of 21 pages and false of the family; a reader who stops at 38500 has not seen the family, and the family is §9.

---

## 9. The Family: 3850x and Its Neighbours

### 9.1 The Table, Verbatim From ISO's Catalogue

Titles, stages and statuses below are as they stand on iso.org on 27 December 2026 ✅. Prices and page counts are from the individual standard pages read this pass where shown; "—" means the page did not show the field.

| Reference | Title (as catalogue) | Type | Stage / status | Pages | CHF | URL id |
| --- | --- | --- | --- | --- | --- | --- |
| ISO/IEC 38500:2015 | Information technology — Governance of IT for the organization | IS, Ed. 2 | **95.99 Withdrawn** (2024-02-23) | 12 | — | 62816 |
| **ISO/IEC 38500:2024** | Information technology — Governance of IT for the organization | IS, Ed. 3 | **60.60 Published** (2024-02-23) | 21 | 155 | 81684 |
| ISO/IEC TS 38501:2015 | Information technology — Governance of IT — Implementation guide | TS, Ed. 1 | **95.99 Withdrawn** (2026-10-27) | 15 | — | 45263 |
| **ISO/IEC 38501-1:2026** | Information technology — Governance of IT implementation guidance — **Part 1: General approach** | IS, Ed. 1 | **60.60 Published** (2026-10-07) | 13 | 100 | 92237 |
| **ISO/IEC TS 38501-2:2026** | Information technology — Governance of IT implementation guidance — **Part 2: Assessment scheme and examples** | TS, Ed. 1 | **60.60 Published** (2026-08-25) | 15 | 100 | 92238 |
| ISO/IEC TR 38502:2014 | Information technology — Governance of IT — Framework and model | TR, Ed. 1 | **95.99 Withdrawn** | — | — | 50962 |
| ISO/IEC TR 38502:2017 | Information technology — Governance of IT — Framework and model | TR, Ed. 2 | **90.92 "to be revised"** (catalogue) / 90.93 on its own page, confirmed 2023-08-25 | 11 | — | 74358 |
| ISO/IEC AWI 38502 | Information technology — Governance of IT — **Model and Framework** | AWI, Ed. 1 | **20.00 Under development** (new project approved 2026-11-06) | — | — | 94963 |
| ISO/IEC 38503:2022 | Information technology — Governance of IT — Assessment of the governance of IT | IS, Ed. 1 | **60.60 Published** (2022-01-17) | 24 | 135 | 75547 |
| ISO/IEC TR 38504:2016 | Governance of information technology — Guidance for principles-based standards in the governance of information technology | TR, Ed. 1 | **90.93 Confirmed** (2023-08-25) | 8 | — | 56638 |
| ISO/IEC 38505-1:2017 | Information technology — Governance of IT — Governance of data — Part 1: Application of ISO/IEC 38500 to the governance of data | IS, Ed. 1 | **95.99 Withdrawn** (2026-08-20) | 20 | — | 56639 |
| **ISO/IEC 38505-1:2026** | Information technology — Governance of data — Part 1: Application of ISO/IEC 38500 to the governance of data | IS, Ed. 2 | **60.60 Published** (2026-08-20) | 20 | 135 | 87195 |
| ISO/IEC TR 38505-2:2018 | Information technology — Governance of IT — Governance of data — Part 2: Implications of ISO/IEC 38505-1 for data management | TR, Ed. 1 | **90.93 Confirmed** | — | — | 70911 |
| ISO/IEC TS 38505-3:2021 | Information technology — Governance of data — Part 3: Guidelines for data classification | TS, Ed. 1 | **90.93 Confirmed** (2025-07-21) | 17 | 100 | 56643 |
| ISO/IEC 38506:2020 | Information technology — Governance of IT — Application of ISO/IEC 38500 to the governance of IT enabled investments | IS, Ed. 1 | **90.93 Confirmed** (2025-07-21) | 14 | 100 | 56640 |
| ISO/IEC TS 38508:2024 | Information technology — Governance of IT — Governance implications of the use of a shared digital service platform among ecosystem organizations | TS, Ed. 1 | **60.60 Published** (2024-02-23) | 16 | 100 | 82288 |
| ISO/IEC TR 38509:2026 | Information technology — Governance of IT — Responsible governance of IT for digital inclusion | TR, Ed. 1 | **60.60 Published** (2026-11-25) | 24 | 135 | 89911 |
| ISO/IEC 38507:2022 | Information technology — Governance of IT — Governance implications of the use of artificial intelligence by organizations | IS, Ed. 1 | **60.60 Published** (2022-04-08) — **ISO/IEC JTC 1/SC 42**, not SC 40 | 28 | 179 | 56641 |

### 9.2 Four Things the Table Says That a Title List Does Not

**(a) The family has been rebuilt in the last fourteen months.** As at this pass, SC 40's catalogue shows **38501-1:2026, TS 38501-2:2026, 38505-1:2026 and TR 38509:2026 all published since August 2026**, a **new work item** AWI 38502 opened on **2026-11-06** ✅, and the old TS 38501:2015 withdrawn on **2026-10-27** ✅. The 2015 implementation guide died and was replaced by a **two-part 2026 series** — one part general approach, one part assessment scheme. The committee did not revise 38500 again; it built instruments around it. That is a hypothesis about the committee's strategy supported by four publication dates ✅, and it is consistent with the thesis (§1.3) and with §8.2.

**(b) The stage field disagrees with itself on TR 38502:2017.** The SC 40 catalogue listing shows **90.92 "International Standard to be revised"** ✅ (and the parent recorded the same), while the standard's own page shows **90.93 "International Standard confirmed", confirmed 2023-08-25** ✅. The resolution is visible in the same catalogue: **ISO/IEC AWI 38502 "Model and Framework"**, stage 20.00, new project approved **2026-11-06** ✅ — a revision is now under way, which makes 90.92 the accurate forward-looking status and 90.93 the last recorded review outcome. Both marks stand; a policy that cites 38502:2017 should expect a new edition.

**(c) The naming convention has drifted, which is how a reader can date a document.** 38501-1:2026 is "Information technology — **Governance of IT implementation guidance** — Part 1"; 38505-1:2026 dropped the "Governance of IT —" prefix entirely ("Information technology — **Governance of data** — Part 1") ✅; TR 38504:2016 uses the older "Governance of information technology" ✅; 38503 and 38506 keep "Governance of IT —". A policy bibliography that quotes one of these prefixes is quoting a particular edition.

**(d) 38507 is not SC 40's.** ISO/IEC 38507:2022, *Governance implications of the use of artificial intelligence by organizations*, 28 pages, CHF 179, published 2022-04-08, technical committee **ISO/IEC JTC 1/SC 42 (Artificial intelligence)** ✅ (iso.org/standard/56641). It does **not** appear in the SC 40 catalogue listing ✅; it appears in the **SC 42** catalogue ✅. Its number sits inside the 3850x sequence because the sequence follows the subject, not the committee. Anyone listing "SC 40's family" must exclude it, and anyone governing AI must not: it carries the 38500 vocabulary and is the only 3850x document held by a committee other than SC 40 ✅.

### 9.3 What Each Sibling Is For, in One Line

| Document | The one question it answers |
| --- | --- |
| 38500:2024 | What should a governing body attend to in the use of IT? |
| 38501-1:2026 | How do we stand up the arrangements? ("the key activities that an organization can undertake and provides guidance on the design and establishment of the supporting and enabling arrangements … clarifying the roles and responsibilities of key organizational stakeholders" ✅) |
| TS 38501-2:2026 | How do we assess against those principles, and with what scale? ✅ |
| TR 38502:2017 (and AWI 38502) | Where is the boundary between governance and management, and what is the relationship? ("guidance on the nature and mechanisms of governance and management together with the relationships between them" ✅) |
| 38503:2022 | How do we assess the governance of IT, and what is its maturity? ✅ |
| TR 38504:2016 | How should a principles-based standard in this area be written? ✅ |
| 38505-1:2026 · TR 38505-2:2018 · TS 38505-3:2021 | How does 38500 apply to **data**; what does that imply for data management; how do we classify data? ✅ |
| 38506:2020 | How does 38500 apply to **IT-enabled investments**? ✅ |
| TS 38508:2024 | What changes when the platform is **shared across ecosystem organisations**? ✅ |
| TR 38509:2026 | What does **digital inclusion** imply for governing bodies? ✅ |
| 38507:2022 (SC 42) | What does 38500 imply for **AI**? ✅ |

### 9.4 The Bank's Own Bibliography, Measured

One finding about this repository, recorded because it is the sort of thing an audit finds. [data_governance_guide.md](data_governance_guide.md) cites, in a framework table, "**ISO/IEC 38505-1:2017**" for the governance of data ✅, and its bibliography renders the title as "Governance of IT — Part 1: Governance of data". Two things are wrong with that line as at 27 December 2026: the **2017 edition is withdrawn** (95.99, 2026-08-20) ✅ and the **title as printed is not the title** — the catalogue title is *Information technology — Governance of IT — Governance of data — Part 1: Application of ISO/IEC 38500 to the governance of data* ✅. Marked ❌ in §16 as a contradiction found in the estate, not in ISO. The fix is a one-line amendment in that file, outside this guide's scope; it is recorded here so the parent can schedule it.

### 9.5 What the Family Does Not Contain

No document in the SC 40 catalogue read this pass is titled as a **mapping** to another framework ✅; none is a **certification scheme** for the 3850x series ✅; none is an **audit standard** for the governance of IT (the audit-requirements entry in SC 40 is for service management, 20000-6 ✅). The family is: guidance, assessment, implementation, and extensions to data, investment, shared platforms, inclusion and AI. Twelve standards, one subject.

---

## 10. 38500 against COBIT and against DORA Article 5

### 10.1 Three Questions, Three Documents

The most common error in a bank's technology-governance pack is treating these three as alternative answers. They answer different questions.

| | **ISO/IEC 38500:2024** | **COBIT** | **DORA Article 5** |
| --- | --- | --- | --- |
| The question it answers | "Is this governing body attending to the right things in the use of IT?" | "Is the governance *system* designed and operating, objective by objective?" | "Did the management body do these nine things, and can you show when?" |
| Addressee | "Members of governing bodies … and those that support them" ✅ | Governance practitioners, assessors, assurance functions | "The management body of the financial entity" ✅ (sibling §6.1) |
| Form | Guidance; principles; six framework elements ✅ (7.2.2–7.2.7) | Framework: five domains, forty objectives, five sections, three assessment tiers ✅ (cross-reference ledger) | Regulation: binding duties on named office-holders ✅ |
| Output | A practice and a vocabulary | An assessed governance system with capability levels | An enforceable duty, with supervisory consequences |
| Can it be failed? | No (§8.4) | Against its objectives, yes | Yes — and it is a statutory obligation |

### 10.2 Which a Supervisor Would Accept as Evidence

Direct answer, and it is not a compliment to the standard: **a supervisor accepts the Article 5 artefact, not the 38500 principle.** The evidence a supervisor reads is a minute in which the management body approved a named policy, an approved budget line, a named senior manager with an oversight role, and a reporting channel that had been used — the nine duties of Article 5(2), on the sibling's ledger ✅ ([it_governance_guide.md](it_governance_guide.md) §6.1, not restated here). A paper that says "the bank applies ISO/IEC 38500" is **not evidence of anything**, because under §8.4 nothing in 38500 can be breached; it is a claim of method, and supervision asks for the artefact.

What 38500 can contribute to that examination is **the shape of the question**, not the answer. Take one duty from the sibling's table — **Article 5(2)(c)**, "set clear roles and responsibilities for all ICT-related functions and establish appropriate governance arrangements" ✅ (sibling §6.1) — and the standard's **Delegation** element asks exactly the question the supervisor will ask: who holds which right, up to what limit, where is it written? The standard supplies the interrogation; the bank must still produce the schedule.

### 10.3 Where COBIT Beats 38500 in a Supervisory Conversation

COBIT's forty objectives, its assessable capability levels and its evidence expectations are what an internal-audit function can test against. 38500 has no objectives, no levels and no evidence expectations ✅. So in the sequence a bank actually runs — *decide* (board, with 38500's questions), *design and operate* (management, with COBIT's objectives), *assess* (second and third line, with 38503:2022 or COBIT's assessment programme), *demonstrate* (DORA Article 5's artefacts) — **38500 is at the front and is the weakest of the four in an examination**. That ordering is this guide's construction, not the standard's; it is the practical answer to "which one do we buy" (§16).

### 10.4 The One Honest Asymmetry

DORA Article 5, per the sibling's ledger, requires the management body to "define, approve, oversee and be responsible for the implementation" of the ICT risk management framework ✅ — four verbs, and the fourth is the one boards underrate (sibling §6.1). 38500's model has three verbs and no verb for *implementation* ✅, because implementation is 38501's subject and because a governing body that implements is doing management's job. **The statutory duty and the standard disagree about the boundary** — and the statute wins, because it is a statute. That disagreement is the clearest evidence for the thesis: the document written for governing bodies cannot tell you what a governing body is legally required to do, and the document that can is not addressed to you in the language of governance at all.
---

## 11. Using It in a Bank: The Question Book

### 11.1 The Method, and the Label

The mapping below is **this guide's construction**, and it is labelled so that no reader mistakes it for the standard's own text. What is from the source: the eleven principle **names** and their order (38500:2024's own contents, 5.2–5.12 ✅); the six framework elements ✅ (7.2.2–7.2.7); the model's four elements ✅ (6.2.1–6.2.4). What is the guide's: the question column, the evidence column and the minute column. The standard supplies none of the three — 38500:2024's abstract states guidance, not questions, and the text is paywalled ✅.

### 11.2 The Question Book, One Line per Principle

| Principle (names as 38500:2024 lists them, 5.2–5.12 ✅; statements from ISO 37000) | The question a technology committee can ask | The artefact that answers it | The minute line it produces |
| --- | --- | --- | --- |
| **Purpose** | What in this decision serves the bank's purpose, and what would we tell depositors? | The business case's "why this, why now" section, one page | "The Committee considered the purpose served by the investment as set out in §1 of the paper" |
| **Value generation** | What value, measured how, over what period, against which alternative? | A quantified case with a comparator and the assumptions | "The Committee noted the expected value of CHF … over … years against a do-nothing comparator" |
| **Strategy** | Which approved strategy line does this execute, and which does it contradict? | The strategy map reference, with the line number | "The Committee confirmed alignment with Strand 3 of the technology strategy dated …" |
| **Oversight** | What assurance exists that this will be delivered and controlled as described? | An assurance report not produced by the deliverer | "The Committee relied on the internal audit review of … dated …" |
| **Accountability** | Who, by name and role, answers if this fails — and have they accepted it in writing? | A named risk owner's acceptance, dated | "The Committee recorded the accountable executive as …" |
| **Stakeholder engagement** | Who outside this room has been asked — supervisor, customers, staff — and what did they say? | A consultation record with dates and responses | "The Committee noted the engagement record at Appendix …" |
| **Leadership** | Does this decision set the tone we have said we set? What culture does it reward? | A statement of the incentive the decision creates, or its absence | "The Committee recorded its view that the decision was consistent with the bank's stated …" |
| **Data and decisions** | What data does this decision depend on, who owns its quality, and what if it is wrong? | A data dependency list with owners and quality evidence | "The Committee noted the three data dependencies at §4 and the owner of each" |
| **Risk governance** | What risk is being accepted, against which appetite, up to what limit, by whom? | The risk acceptance with a number and a limit | "The Committee approved acceptance of … within the limit of …" |
| **Social responsibility** | What does this decision change for customers who cannot migrate, or for the communities the bank serves? | An impact note, even a short one | "The Committee noted the inclusion impact assessment at §6" |
| **Viability and performance over time** | Does this leave the bank viable — technically, financially, contractually — in year seven? | A horizon test: exit cost, concentration, skills, obsolescence | "The Committee required a horizon test covering years 5–10" |

Read the last column. That is all a board minute can hold. Every row is a sentence a secretary can write; not one of them is a number, a limit or a test — because the standard supplied none (§8.3).

### 11.3 The Six Elements as a Committee Calendar

The six elements of clause 7.2 ✅ bear on frequency, which a question book does not. This is the guide's construction:

| Element | When it appears in a committee's year | Artefact the committee holds |
| --- | --- | --- |
| **Direction** | Annual strategy cycle | The year's technology direction, minuted with a date and an addressee |
| **Capability** | Annual, with the workforce plan | A capability statement the committee can test against delivery |
| **Policy** | On approval and on review | The approved policy portfolio, each with an approval minute and a review date |
| **Delegation** | Annual review, and on every exception | The delegation schedule extract, with limits and review dates |
| **Performance** | Quarterly | A measure set, at least one of which the deliverer does not produce |
| **Accountability** | Every decision | A named owner's acceptance per material decision |

**The committee that fills the Direction, Policy and Performance rows and leaves Delegation blank has done exactly what §5.4 predicts** — and the blank is where the examination finds it (§15).

### 11.4 What the Question Book Cannot Do

It cannot supply the answer, the measure or the trade-off. It cannot convert a committee that meets four times a year into a governing body that evaluates; and it cannot make a decision irreversible. On 38500's own vocabulary, a committee with this question book still has to do the one thing no ISO document does — **decide, on a date, with a name, and record that it declined a thing.** That act is owned by [it_governance_guide.md](it_governance_guide.md) §12 and this guide does not restate it.

---

## 12. The Competence and the Evidence Problem

### 12.1 Does 38500:2024 Address Governing-Body Competence?

**Still unverified, and the honest answer is that this pass could not find out.** What was checked:

- 38500:2024's catalogue abstract ✅ — no mention of competence, skills, training or qualification.
- 38500:2015's abstract ✅ — none either.
- SC 40's committee page ✅ and catalogue listing ✅ — no SC 40 document with competence, training or qualification in its title.
- **The pages of 38500:2024 that are readable** — contents, Foreword, Introduction, Scope, Terms and clause 4 ✅ (§2.3): the words "competence", "competent", "skill", "training" and "qualification" do not appear. Clauses 5–7 remain behind the paywall ⚠.

What the **source** document says: ISO 37000:2021 has a clause explicitly headed **"4.3.2 Competence"** under "4.3 The governing body" ✅ (content overview table of contents), and one of its three governance outcomes, *Ethical behaviour*, includes **"competence and probity in the manner in which it makes decisions"** ✅. So the general governance standard from which 38500:2024 adopted its principles **does** address competence. Whether the IT standard carried the clause across, abbreviated it, or left it out is exactly the kind of transposition this pass could not read. Recorded in §17; not inferred.

What the regulator says: DORA Article 5(4)'s duty of continuing competence attaches to members of the management body individually, requires specific training on a regular basis, and is calibrated to the ICT risk being managed — on the sibling's ledger ✅ ([it_governance_guide.md](it_governance_guide.md) §6.3, not restated). The statutory duty exists whether or not the standard contains a clause.

### 12.2 The Gap Between "Questions Asked" and "Evidence Produced"

The gap is not a gap in the standard; it is a gap in what a committee meeting produces. A committee can put all eleven questions and leave nothing behind, because each question is answerable by a sentence of narrative. The test is whether the artefact exists, is dated, and is attributable.

| The question was asked | What "asked" leaves | What "answered" leaves | What the committee can prove six months later |
| --- | --- | --- | --- |
| "Is this aligned to strategy?" | "Management confirmed alignment" | The strategy line and its date, in the paper | That a named strand was cited — or nothing |
| "Who is accountable?" | "The CIO's area" | A named role accepting in writing, dated | That a person accepted — or that a department was named |
| "What's the risk?" | "Low to medium" | A number, a limit, an owner, an expiry | That a limit was set — or that an adjective was used |
| "Will it be monitored?" | "Quarterly reporting" | The measure, who produces it, the threshold | That a measure exists — or that reporting was promised |
| "Has the supervisor been engaged?" | "In the normal way" | A consultation record with dates and responses | That engagement happened — or that it was assumed |

The right-hand column is the difference between a governance record and a narrative of governance. **Every row's failure mode produces the same artefact: a minute that records the question and not the evidence.** That is what a principles standard cannot prevent, and what an assessment scheme with a rating scale (TS 38501-2:2026 ✅) is designed to detect.

### 12.3 Three Ways a Committee Manufactures Comfort

Named because they are common and none of them is dishonest in intent:

1. **The principle-as-virtue substitution.** "We apply Principle 3, so the decision is aligned." The principle is cited instead of the evidence. §8.4 explains why the standard permits this: cited, not failed.
2. **The framework-inventory substitution.** The board approves an IT governance framework document, and the document's existence is reported upward as governance. The inventory grows; the decisions do not change.
3. **The assessment-as-assurance substitution.** A 38503:2022 assessment produces a maturity rating. A rating is a description; it is not an assurance opinion. Only an independent auditor's opinion is an opinion — and there is no 38500 audit standard (§9.5).

### 12.4 The Competence Question a Board Should Ask Itself

Not from the standard, from the statute's logic applied to the standard's subject: **can the members of this body read the paper without the CIO in the room?** A board that cannot evaluate a hosting contract, a concentration limit or an exit cost without its executive present has a model (evaluate–direct–monitor) and no competence. The model does not detect this. Nothing in ISO's 3850x family, on this pass's evidence, detects it ✅ — the family's documents address the organisation's arrangements, not the members' knowledge, and the one clause that might (§12.1) sits in ISO 37000, not confirmed in 38500.

---

## 13. What the Standard Does Not Answer

### 13.1 Measurement

38500:2024 names no measure ✅. The nearest ISO documents, both outside it:

- **ISO 37005:2024**, *Governance of organizations — Developing indicators for effective governance*, TC 309, 60.60 ✅ — indicators at the level of organisational governance, not IT.
- **ISO/IEC 38503:2022** ✅ — criteria, evidence guidance, a maturity method.
So a bank asking "what number shows our IT governance is working" gets nothing from 38500 and a method from two other documents, one of which is not about IT.

### 13.2 Risk Appetite — and a Correction to the Standard Criticism

It is often said that principles standards leave risk appetite out. True of the 2015 edition's six names; **not** true of the list 2024 adopted: *Risk governance* is one of the eleven ✅, and ISO 37000's treatment of it, read at ISO's committee slides, states that "the governing body ensures the systematic assessment of risks and defines the risk criteria, in particular the appetite for risk and risk limits" ✅ (committee.iso.org, slide 14). So the standard names appetite as a governing-body duty. What it does **not** do is supply a method, a scale, or a boundary for IT-specific appetite, and it does not tell a bank how IT appetite relates to its financial risk appetite. The statutory version — Article 5(2)(d) of DORA requires the body to approve "the appropriate risk tolerance level of ICT risk", on the sibling's ledger ✅ — is more concrete than the standard, again.

### 13.3 Sanctions

Nothing. A guidance standard has no sanction mechanism and 38500 has none ✅ (§8.4). The sanctions that attach to technology governance in a bank come from the supervisor, from the statutory duties of the management body (DORA Article 5, sibling §6), from the audit requirement, and from the listing venue. A board that wants a consequence for a missed review will not find it in ISO.

### 13.4 The Speed of Decisions

Nothing — and this is the gap the guide considers most damaging in practice. The model has no clock: no maximum interval between evaluate and direct, no review frequency, no expiry on a direction. Compare what the sibling records from DORA: ICT risk management framework "documented and reviewed **at least once a year** … as well as upon the occurrence of major ICT-related incidents" ✅ (Article 6(5), sibling §6.2). The regulation has a frequency; the standard has a verb.

### 13.5 A Table of What Is Left, and to Whom

| Question a board will ask | 38500:2024's answer | Where the answer is |
| --- | --- | --- |
| What does "good" look like for our IT governance? | A rating scale exists in the family; the standard has none | ISO/IEC 38503:2022 ✅; TS 38501-2:2026 ✅ |
| How do we design the arrangements? | Not in 38500 | ISO/IEC 38501-1:2026 ✅ |
| What objectives must the estate meet? | Nothing | COBIT (forty objectives, five domains) ✅ (cross-reference ledger) |
| What is our IT risk appetite? | Names appetite as a duty | Risk governance principle ✅ (via ISO 37000); DORA 5(2)(d) ✅ (sibling) |
| How often must we review? | Nothing | DORA Article 6(5), annually ✅ (sibling) |
| Who is answerable in law? | "Members of governing bodies" | DORA Article 5(2)(a), ultimate responsibility ✅ (sibling) |
| What is the evidence? | Nothing | 38503:2022's evidence guidance ✅; internal audit; COBIT |
| What happens if we do not? | Nothing | The supervisor |

Eight rows; the standard occupies one of them happily ("names appetite as a duty") and one ambiguously. That is what a 21-page principles document is: **a description of the questions, and no answer to any of them.**

---

## 14. The Case Against the Thesis

### 14.1 The Case, Printed as Strongly as the Evidence Allows

The thesis says the standard cannot be failed, that the revision changed the addressee rather than the advice, and that it risks producing alignment instead of decisions. Each of those can be turned. The turning is not weak.

**Argument 1 — "A 21-page standard that says responsibility is not a governance system."**
The charge that 38500 is empty assumes that a governing body lacks the *vocabulary*. Most do not lack the vocabulary; they lack the *sequence* — the discipline of evaluating before directing, and of monitoring something they did not commission. A 21-page document that fixes an order of operations, and names six framework elements including delegation, changes what a board asks in the room. The 2015 edition was 12 pages and still moved procurement gates in institutions that adopted it. Brevity is a feature: 21 pages is a document a board member will read. The critique that "it gives no answers" is a critique that applies to any constitution, and constitutions are not thereby useless.

**Argument 2 — "It is paywalled, so the one audience it addresses cannot read it."**
This is the strongest argument on this side and it is not refuted by saying "boards can afford CHF 155". A board member is not going to buy a Swiss standard; the standard reaches that audience through **national adoptions** (Australia adopted it twice: AS/NZS ISO/IEC 38500:2010 and AS ISO/IEC 38500:2016 ✅), through **training bodies**, through **consultants**, and through **the bank's own policy** — which is exactly why the 2015 edition survived nine years in policy libraries ✅. On this view the paywall does not gate the audience; it gates the *citation economy*, which is a different, narrower problem. And one answer to it exists in the family: 38501-1:2026 and TS 38501-2:2026 were written, at 13 and 15 pages, as the documents a practitioner can buy for CHF 100 each ✅.

**Argument 3 — "Aligning to ISO 37000, which few boards have read, made it less usable."**
Turn it: a bank's board *has* read a corporate-governance code, and ISO 37000 is the international analogue; the 2024 revision moved 38500 from a document addressed to IT specialists in governance clothing to a document in the same language as the rest of the board's reading. That is an accessibility gain, not a loss. The four 2015 names that disappear (§6.4) were IT-specific; a board that wants "acquisition" has its own procurement policy, with a limit in it, which is a better instrument than a principle. The 2024 edition may have traded a few useful verbs for coherence with the governance the board already does. Nothing in this pass's evidence shows that trade was a mistake.

**Argument 4 — "The principles are too abstract to enumerate a single decision."**
Also turnable: §11 and §15 of this guide **enumerate a decision from them** — eleven questions, one hosting contract, a finding, a refusal. If a construction made in an afternoon produces a decision, the abstraction is doing work. And the family built the missing instruments in 2026: an assessment framework and rating scale, per-principle characteristics for all eleven ✅. An abstraction that produces a rating scale is not empty.

### 14.2 Two Further Arguments, Which the Evidence Itself Supplies

**Argument 5 — the thickening family refutes the "cannot be failed" claim.**
TS 38501-2:2026 provides "sample governance of IT characteristics for each of the 11 principles" and "a rating scale" ✅. Once an organisation can be rated against eleven principles on a scale, there is a **failing grade** even if there is no failing *certificate*. The thesis says "cannot be failed, only cited". The family says: cannot be *certified*, can be *rated*. This is the cleanest factual objection to the thesis available in the ISO catalogue, and it is twelve months old.

**Argument 6 — the committee's conduct shows it knows.**
SC 40 published 38503 in 2022, 38501-1 and TS 38501-2 in 2026, opened AWI 38502 on 2026-11-06 ✅, and left 38500:2024 alone. A committee serially surrounding a 21-page standard with assessment and implementation instruments **believes the standard needs those instruments** — which supports the thesis — but it also believes the standard is the anchor, which does not. Both readings fit the same dates; the dates adjudicate neither.

### 14.3 Where the Evidence Leaves the Argument

Four things the evidence settles:

- 38500:2024 is guidance with eleven principles named and ordered as ISO 37000's, a model of four elements (engage stakeholders, evaluate, direct, monitor) and a framework of six elements (direction, capability, policy, delegation, performance, accountability) — all four read on the standard's own contents ✅.
- There is no certification scheme for it in the ISO catalogue ✅, and an explicit certification disclaimer in one family member ✅.
- The family now contains assessment instruments with a rating scale ✅ and a maturity method ✅.
- The statutory duty that a supervisor enforces is DORA Article 5's, and it is more concrete than anything in the standard ✅ (sibling).

Two things it does not settle, and this guide declares neither: **whether being rated is the same as being governed**, and **whether a board that puts eleven questions and records no evidence has governed or described**. A reader who wants the second question answered should read [it_governance_guide.md](it_governance_guide.md) §12 and §13 — this guide will not declare a correct option.

---

## 15. The Cymbal Bank Worked Example

*Illustrative. Cymbal Bank is fictional; the numbers are invented for consistency and prove nothing.*

### 15.1 The Decision

**Cymbal Bank**, technology committee of the board, Q1 2027. Management seeks approval to **renew the primary data-centre and mainframe hosting contract with its incumbent provider for five years**, total contract value **CHF 42 million** (CHF 8.4 million a year), with an exit plan that, on management's own paper, would take **18 months** to execute.

What management's paper contains: a business case with a 4% efficiency claim against the current baseline; a note that the platform "remains aligned with the technology strategy"; an assurance statement from the provider's own service-reporting pack; a statement that the "CIO's area" is accountable; a statement that concentration risk is "low to medium"; and a request that the committee "note the residual risk".

### 15.2 The Questions, Drawn From the Principles

Using §11's question book (names from ISO 37000 ✅; questions this guide's construction):

| Principle | Question put in the room | What the paper offered | Found |
| --- | --- | --- | --- |
| **Purpose** | What does a five-year mainframe renewal do for customers? | "Continuity of core banking" | Acceptable as stated |
| **Value generation** | 4% against what comparator, and over what period? | Against the incumbent's own last invoice | **Gap — the comparator is the party being paid** |
| **Strategy** | Which strand? | "Aligned with the strategy" | **Gap — no strand cited, no date** |
| **Oversight** | What assurance exists that is not the provider's? | The provider's service-reporting pack | **Gap — the assurance is the deliverable** |
| **Accountability** | Who by name accepts this? | "The CIO's area" | **Gap — a department was named** |
| **Stakeholder engagement** | Was the supervisor engaged on a five-year single-provider commitment? | "In the normal way" | **Gap — no record** |
| **Leadership** | What incentive does a five-year lock-in create for the team that will re-tender in 2032? | Not addressed | Noted, not a finding |
| **Data and decisions** | Which cost and demand data drives the 4%? | The provider's volumetric report | **Gap — the data is the incumbent's** |
| **Risk governance** | "Low to medium" against which limit? | No number | **Gap — an adjective, no limit** |
| **Social responsibility** | What happens to customers if exit takes 18 months during a migration? | Not addressed | Required in the re-paper |
| **Viability and performance over time** | What is the position in year seven — exit cost, skills, obsolescence? | No horizon test | **Gap** |

Six of eleven produced a gap; the two that did not were answered by narrative, which is itself the point.

### 15.3 The Two Gaps That Stopped the Decision

**The delegation gap.** The committee asked for the delegation schedule extract. It showed the accountable executive's authority to approve IT contracts up to **CHF 10 million a year**. A five-year contract at CHF 8.4 million a year sits **inside that limit** on its face ✅ (arithmetic: 8.4 < 10) — and represents CHF 42 million of commitment. The schedule aggregated *annual* value, not *total contract* value. So the decision was, in the schedule's terms, a management decision that had come to the board for noting. **The Delegation element of §5.4 is exactly this failure**, and no principle in the eleven names it directly; the *element* did, and the committee found it only because someone asked the question the element implies.

**The accountability gap.** The paper asked the committee to "note the residual risk". A note is not an acceptance and a committee is not a person. Under the delegation schedule, risk acceptance above the "low" band requires a named risk owner. The committee declined to convert its note into an acceptance on the ground that no individual had been named to hold it.

### 15.4 What the Committee Did

Minuted as follows (illustrative wording, consistent with the findings above):

> "The Committee **declined to approve** the five-year renewal. It **directed** that the proposal be re-presented within 60 days with: (a) a value case benchmarked independently of the incumbent; (b) the technology strategy strand and its date; (c) an assurance opinion from internal audit or an independent assessor; (d) a named accountable executive who has accepted the residual risk in writing, with an expiry; (e) an external consultation record covering the supervisor; (f) a quantified concentration measure and a proposed limit for the Board's risk appetite approval; and (g) a horizon test covering exit cost, skills and obsolescence in year seven. The Committee **recorded** that the accountability named in the paper was a department rather than an individual, and that the delegation schedule aggregated authority by annual value; it directed the company secretary to bring an amendment aggregating total contract value to the next meeting."

Then, at the next meeting, the schedule was amended (threshold: total contract value), the risk owner was named and accepted the residual within a stated limit, and the renewal came back **approved for three years, not five**, with a re-tender decision required at month 24 — a decision the committee could only take because it had evaluated. **Number of minutes spent: two meetings. Number of pages of the standard opened in either meeting: zero.** The standard's contribution was the question book; the committee's contribution was to refuse.

### 15.5 What the Example Shows, and What It Does Not

- **Shows**: the eleven questions are a workable agenda for one decision (§11.2); the six framework elements detect a failure none of the eleven questions catches on its own — the aggregation error in the delegation schedule (§5.4); and a refusal is a recordable event.
- **Does not show**: that 38500 would have caught the aggregation error. It would not. A committee caught it because it asked "who, up to what limit"; the *element* Delegation gave the question a name, which is all a principles standard can do.
- **Does not show**: that the outcome was better than what a COBIT-driven assessment or a supervisor's challenge would have produced. Both might have found the same gap. This is an illustration of a use, not evidence of superiority.

---

## 16. The Claims Audit

Verified means read at the issuing body's own page, in a statutory text, or in the published document preview of the standard (iteh.ai sample 81684) this pass (27 December 2026). Every row carries its source.

| # | Claim | Section | Mark | Source read this pass |
| --- | --- | --- | --- | --- |
| 1 | ISO/IEC 38500:2024 is Edition 3, published 2024-02, stage 60.60 dated 2024-02-23, 21 pages, CHF 155, SC 40, ICS 35.020, Published | §2.1 | ✅ | iso.org/standard/81684 |
| 2 | Its title is *Information technology — Governance of IT for the organization* | §2.1 | ✅ | iso.org/standard/81684 |
| 3 | Its abstract is as quoted, incl. "guiding principles" and "those that support them" | §2.2 | ✅ | iso.org/standard/81684 |
| 4 | Life-cycle stages and dates as tabulated (10.99 2020-08-31 … 60.60 2024-02-23) | §2.4 | ✅ | iso.org/standard/81684 |
| 5 | ISO/IEC 38500:2015 is Edition 2, 2015-02, 12 pages, Withdrawn 95.99, withdrawn 2024-02-23 | §3.1 | ✅ | iso.org/standard/62816 |
| 6 | ISO/IEC 38500:2008 is Edition 1, 2008-06, 15 pages, ISO/IEC JTC 1, ICS 35.080, Withdrawn 2015-02-11, title *Corporate governance of information technology* | §3.1, §3.3 | ✅ | iso.org/standard/51639 |
| 7 | The 2015 abstract enumerates its audience and states a "vocabulary" purpose the 2024 abstract omits | §3.4 | ✅ | iso.org/standard/62816 vs 81684 |
| 8 | AS 8015-2005 is *Corporate governance of information and communication technology*, 31/01/2005, 9 pages, Superseded, with the "guiding principles for Directors" scope line | §3.2 | ✅ | store.standards.org.au/product/as-8015-2005 |
| 9 | AS/NZS ISO/IEC 38500:2010, 01/03/2010, 15 pages, Superseded; AS ISO/IEC 38500:2016 exists and is Superseded | §3.1 | ✅ | store.standards.org.au (product page + content history) |
| 10 | ISO/IEC 38500:2024 has **eleven principles and lists them** | §6.1 | ✅ | iso.org/standard/92238 (TS 38501-2:2026 abstract) |
| 11 | The eleven names, categories, clauses and statements of **ISO 37000:2021** are as tabulated | §6.2 | ✅ | committee.iso.org (TC 309 slides, Feb 2022); ISO 37000:2021 Table 1 in the content overview |
| 12 | ISO 37000:2021 is 36 pages, CHF 196, TC 309, confirmed 90.93 on 2026-08-04 | §5.1 | ✅ | iso.org/standard/65036 |
| 13 | ISO 37000 states its three governance outcomes as quoted | §5.3 | ✅ | content overview (© ISO 2021) — secondary host |
| 14 | 38500:2024 adopted ISO 37000's principles; "engage stakeholders" added to the model; governance "occurs throughout the organization" | §5.1, §5.2, §7.2 | ✅ (Foreword; Introduction; contents) — ⚠ only for the "six" the 2015 edition had | preview pp. iii–iv, v, vi (iteh.ai sample 81684) |
| 15 | The six framework elements are direction (7.2.2), capability (7.2.3), policy (7.2.4), delegation (7.2.5), performance (7.2.6), accountability (7.2.7); the framework was "updated from ISO/IEC TR 38502" | §5.4 | ✅ | preview p. iv (contents) and p. v (Foreword) |
| 16 | The 2015 six principles are responsibility, strategy, acquisition, performance, conformance, human behaviour | §4.2 | ⚠ | cross-reference ledger, sibling §5.2 |
| 17 | 38500's model has the verbs evaluate, direct, monitor — at 6.2.2, 6.2.3, 6.2.4 — and 38508:2024 uses that triad as 38500's model | §7.1 | ✅ | preview p. iii (contents); iso.org/standard/82288 |
| 18 | The 38501 series: TS 38501:2015 withdrawn 2026-10-27; 38501-1:2026 published 2026-10-07 (13 pp, CHF 100); TS 38501-2:2026 published 2026-08-25 (15 pp, CHF 100) | §9.1 | ✅ | iso.org/standard/45263 · 92237 · 92238 |
| 19 | TR 38502:2017 is 11 pages, Ed. 2, catalogue stage 90.92, own page 90.93 confirmed 2023-08-25; AWI 38502 opened 20.00 on 2026-11-06 | §9.1, §9.2(b) | ✅ | iso.org/standard/74358 · 94963 · SC 40 catalogue |
| 20 | 38503:2022 provides approaches, criteria, evidence guidance and "a method for determining the maturity" of governance of IT | §8.2 | ✅ | iso.org/standard/75547 |
| 21 | TR 38504:2016 is 8 pages, 90.93 confirmed 2023-08-25, and provides guidance for principles-based standards | §8.4 | ✅ | iso.org/standard/56638 |
| 22 | 38506:2020 declares itself "written in accordance with the principles of ISO/IEC TR 38504:2016" | §8.4 | ✅ | iso.org/standard/56640 |
| 23 | 38505-1:2017 withdrawn 2026-08-20; 38505-1:2026 published 2026-08-20, 20 pages, CHF 135, "Governance of IT —" dropped from the title | §9.1, §9.2(c) | ✅ | iso.org/standard/56639 · 87195 |
| 24 | TS 38508:2024 (16 pp, CHF 100) and TR 38509:2026 (24 pp, CHF 135, 2026-11-25) published; 38509 states it is "not intended or appropriate for certification purposes" | §9.1, §8.1 | ✅ | iso.org/standard/82288 · 89911 |
| 25 | ISO/IEC 38507:2022 is held by ISO/IEC JTC 1/**SC 42**, 28 pages, CHF 179, published 2022-04-08, and does not appear in the SC 40 catalogue | §9.2(d) | ✅ | iso.org/standard/56641 · SC 42 catalogue |
| 26 | SC 40: secretariat SA, created 2013, chair Ms Patricia Kenyon to end 2028, WG 1–3, 36 published / 4 under development, ISACA category-A liaison, TC 309 document access, Delft June 2027 | §2.5 | ✅ | iso.org/committee/5013818 |
| 27 | No certification-requirements standard for the 3850x family exists in SC 40's catalogue, while 20000-6:2017 (SC 40) and 37304:2026 (TC 309) exist | §8.1 | ✅ | SC 40 catalogue · TC 309 catalogue |
| 28 | ISO 37004:2023 governance maturity model and ISO 37005:2024 governance indicators exist in TC 309 | §8.2, §13.1 | ✅ | iso.org/committee/6266703/x/catalogue |
| 29 | The 21-page 2024 edition is 9 pages / 75% longer than the 12-page 2015 edition; CHF 155 over 21 pages is CHF 7.38 a page | §2.1 | ✅ | arithmetic on the verified figures |
| 30 | The repository holds 729 markdown files, of which 2 mention "38500" (it_governance_guide.md ×36, data_governance_guide.md ×1) | §1.1 | ✅ | repository measurement this pass |
| 31 | data_governance_guide.md cites 38505-1:**2017** (withdrawn) and prints a title that is not the catalogue title | §9.4 | ❌ | iso.org/standard/56639 · 87195 · data_governance_guide.md |
| 32 | The SC 40 white paper's own wording (the differences paper) | §5.1, §5.2 | ⚠ | still not read this pass — carried on the sibling's ledger |
| 33 | The Foreword's three main changes are as quoted, and the edition "cancels and replaces" the 2015 edition | §5.1 | ✅ | preview p. v |
| 34 | Clause 2's sole normative reference is ISO 37000 | §2.3 | ✅ | preview p. 1 |
| 35 | Clause 3 defines ten terms (3.1–3.10) as quoted, incl. governance = "human-based system comprising directing, overseeing and accountability" and management = "within the authority and accountability established by governance" | §2.3.1 | ✅ | preview pp. 1–2 |
| 36 | Clause 4 states the three outcomes; §4.1.1 says the practice "can occur throughout the organization" while the governing body "retains ultimate accountability"; §4.1.4 contains "(including human behaviour)"; §4.1.3 cites ISO/IEC 38507 | §2.3.3 | ✅ | preview pp. 3–4 |
| 37 | The eleven principle names and order (5.2–5.12) and the three-part subclause structure (Principle · Governance implications for use of IT · Outcomes) | §2.3, §6.1 | ✅ | preview pp. iii–iv (contents) |
| 38 | The model is four elements: 6.2.1 Engage stakeholders, 6.2.2 Evaluate, 6.2.3 Direct, 6.2.4 Monitor; 6.3 Management of IT practice is a separate clause | §7.1 | ✅ | preview p. iii (contents) |
| 39 | There are no annexes; the contents runs from 7.2.7 to the Bibliography on p. 21 | §2.3, §6.4 | ✅ | preview pp. iii–iv |
| 40 | The catalogue abstract is clause 1 (Scope) verbatim | §2.2 | ✅ | preview p. 1 vs iso.org/standard/81684 |
| 41 | The Introduction says the document "is addressed primarily to the governing body but recognizes that governance occurs throughout the organization" and provides "principle-based guidelines … does not include specific implementation detail" | §2.3.2 | ✅ | preview p. vi |

---

## 17. What Could Not Be Verified, the Glossary, the Cross-References and The Close

### 17.1 What Could Not Be Verified

Honest ledger, most material first. **Rewritten 27 December 2026 after the published preview of the standard was read (§2.3).** Items the preview closed are kept in place and marked **closed**, with the item's new status, so that a reader of an earlier draft can see what changed and what it changed to.

| # | Item | What was tried | Status |
| --- | --- | --- | --- |
| 1 | **The wording of the eleven principle statements, and of the *Governance implications for use of IT* and *Outcomes* subclauses under each** | preview pp. i–4 (clause 5 is not included); OBP → HTTP 403 | ⚠ — the **names and order are now read** (§2.3, §6.1); the sentence under each name is not |
| 2 | **38500:2024's clause structure, terms and definitions, and its normative reference** | catalogue page showed none; **preview pp. i–2** | **closed** ✅ — clause map (§2.3), ten terms (§2.3.1), ISO 37000 the sole normative reference |
| 3 | **Whether 38500:2024 contains a "shall"** | **preview pp. 1–4** | **partly closed** ✅ — no "shall" in clauses 1–4 (the only occurrence on those pages is the Foreword's patent boilerplate); clauses 5–7 unread ⚠ |
| 4 | **Whether 38500:2024 retains "human behaviour", "acquisition", "conformance" or "responsibility"** | **preview §4.1.4 and the contents** | **partly closed** ✅ — "human behaviour" appears verbatim in §4.1.4 as a parenthesis inside *Ethical behaviour* (§6.4); the other three are not in the readable pages; **no annex exists** to retain them in |
| 5 | **Whether 38500:2024 addresses governing-body competence** | abstracts of both editions ✅; SC 40 catalogue ✅; **preview pp. i–4 — no mention of competence, skill, training or qualification**; ISO 37000 has clause 4.3.2 ✅ | ⚠ — not reported either way (§12.1); clauses 5–7 unread |
| 6 | **The SC 40 white paper's exact wording and page** | not linked from the committee page ✅; file-store paths 400/404; three web queries empty | ⚠ — **no longer load-bearing**: the Foreword and Introduction give the same changes in the standard's own words (§5.1, §2.3.2) |
| 7 | **The position of "engage stakeholders" in the 2024 model, and whether further elements were added** | white paper unreachable; **preview contents p. iii** | **closed** for the position ✅ — 6.2.1, first of four (§7.1); the content of that subclause is still unread ⚠ |
| 8 | **AS 8015-2005's drafting committee** (widely reported as IT-030) | Standards Australia store page names no committee | ⚠ |
| 9 | **The 2015 edition's price** | withdrawn; page shows none | ⚠ — irrelevant to a purchase but relevant to comparisons |
| 10 | **ISO/IEC TR 38505-2:2018's abstract** | page failed to load twice (HTTP error) | ⚠ — title/stage taken from the SC 40 catalogue ✅ |
| 11 | **Whether any national body republishes the 2024 text or a preview** | Australia: adoptions of 2008 and 2015 found ✅; no 2024 adoption found. **A commercial document preview (a standards reseller's sample PDF) does exist and was read ✅** | ⚠ for national bodies; ✅ that a third-party preview exists (§2.3) |
| 12 | **Any official 38500↔COBIT crosswalk** | SC 40 catalogue ✅ — none exists | ✅ as a negative finding, but it means any crosswalk in use is a third party's |

**17.1.1 On the national-body question.** The parent asked whether any national body or standards body republishes the 2024 text or a preview. What this pass found: **Standards Australia's storefront carries the 2005, 2010 and 2016 Australian adoptions, all marked Superseded** ✅, and **no Australian adoption of the 2024 edition appeared** in the two product pages read ✅. No preview of the 2024 text was found at any national body; ISO's own preview route (OBP) returned 403 ✅. **A preview does exist commercially**: the sample PDF distributed by the reseller iTeh (`standards.iteh.ai`, sample 81684) carries the front matter and pages 1–4 and was read on 27 December 2026 (§2.3). It is a reseller's sample, not an ISO or national-body publication, and this guide treats it as the document's own text — the pages carry the ISO/IEC copyright line and the edition's page numbering. Its coverage stops at §4.2, so no claim is made about pages it does not include.

### 17.2 Glossary

| Term as used here | What it denotes |
| --- | --- |
| **38500** | ISO/IEC 38500, *Information technology — Governance of IT for the organization*; Edition 3 is 38500:2024 ✅, Edition 2 is 38500:2015 ✅, withdrawn |
| **3850x family** | The SC 40 series numbered 3850x, plus the extension documents 38505-x and 38507 (the last held by SC 42 ✅) — twelve documents, one subject (§9) |
| **Principles-based standard** | A standard of guidance built on principles rather than requirements; ISO's own house-style document for the genre is TR 38504:2016 ✅ |
| **Requirement** | A binding "shall" in a standard designed for conformity assessment; 38500's abstract claims guidance, not requirements ✅ |
| **Certification scheme** | A scheme by which a body certifies conformity to a requirements standard; none exists for the 3850x family in ISO's catalogue ✅ |
| **Assessment scheme** | An instrument for rating an organisation against principles without certifying it — TS 38501-2:2026 ✅ |
| **Rating scale** | The scored vocabulary an assessment scheme needs when there is no pass mark — TS 38501-2:2026's own phrase ✅ |
| **EDM (38500's model)** | **Evaluate, Direct, Monitor** — the triad of the standard's model (6.2.2–6.2.4) ✅, with **engage stakeholders** added in 2024 as 6.2.1, first ✅ |
| **EDM (COBIT's domain)** | One of COBIT's five domains, of the same name; an objectives domain, not a model (§7.3) ✅ (cross-reference ledger) |
| **Framework element** | One of the six in clause 7.2: direction, capability, policy, delegation, performance, accountability ✅ (names and order; the subclause text is paywalled) |
| **Addressee** | The party a standard is written for; 38500:2024's is "members of governing bodies … and those that support them" ✅, and the Introduction adds that the document "is addressed primarily to the governing body but recognizes that governance occurs throughout the organization" ✅ |
| **Governance of IT** | In the standard's words, a "domain of governance of organizations" ✅ — not a synonym for IT management |
| **Delegation schedule** | The written allocation of authority with limits; the one framework element that cannot be answered without an artefact (§5.4); owned in depth by [it_governance_guide.md](it_governance_guide.md) §8 |
| **Question book** | This guide's construction: the eleven principles turned into questions with required artefacts (§11) — not the standard's text |
| **Alignment** | The state of a decision matching a stated direction; the thesis's complaint is that alignment is recorded where a decision is required (§1.3) |
| **Governance theatre** | Governance activity whose function is the record of oversight rather than oversight; owned by [it_governance_guide.md](it_governance_guide.md) §10 |
| **Cymbal Bank** | The single fictional institution in this guide's examples; illustrative only |

### 17.3 The Cross-References

| Guide | What it owns that this guide used |
| --- | --- |
| [it_governance_guide.md](it_governance_guide.md) | §5 (the 38500 summary, the white-paper claims, the six elements — this guide's ⚠ ledger), §6 (DORA Articles 5 and 6 — the nine duties, not restated), §8 (the delegation schedule), §10 (governance theatre), §12 (the refusals) |
| [it_strategy_guide.md](it_strategy_guide.md) | §4 (Weill–Ross, COBIT 2019's five domains and forty objectives, the EDM domain name, ITIL, TOGAF) |
| [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) | ITIL 4 and the service-management discipline — the neighbour 38500 does not cover, and the subject the other half of SC 40 writes standards for |
| [cybersecurity_governance_frameworks_guide.md](cybersecurity_governance_frameworks_guide.md) | The security framework estate, the crosswalk, cyber risk appetite, who signs an acceptance |
| [data/data_governance_framework.md](data/data_governance_framework.md) · [data_governance_guide.md](data_governance_guide.md) | The governance-of-data discipline the 38505 parts belong to (and the §9.4 ❌ amendment) |
| [architecture/togaf_guide.md](architecture/togaf_guide.md) | Architecture governance, which 38500 does not address |
| [../banking/grc_in_banking_guide.md](../banking/grc_in_banking_guide.md) | Board packs, KRIs, the three lines, the assurance map — where a 38500 question book would actually be recorded |
| [../management/business_case_development_guide.md](../management/business_case_development_guide.md) | The value case that §15's finding (a) requires |

### 17.4 The Close

The document is 21 pages, CHF 155, published 23 February 2024, and it tells a governing body what to ask about IT, not what to decide about it. It cannot be failed: no certification scheme, no requirements, an explicit disclaimer in one sibling, and a Technical Report whose entire subject is how to write a document of its kind. In 2024 it changed its source of principles — ISO 37000's eleven — its model — adding "engage stakeholders" — and, most importantly, its addressee: from the governing body to governance "exercised throughout the organization". The advice did not change, because there was no new advice to give.

**The consequence is stated once more in the plainest words available: a standard addressed to everyone is a standard nobody can be held to.** Its value is exactly the quality of the questions it puts at the top — and those questions, asked in a committee room about one contract, found that a five-year CHF 42 million commitment sat inside a CHF 10 million annual authority and that nobody by name had accepted the risk. Its liability is that a board can cite eleven principles, record eleven minutes, and decide nothing at all. Being rated against it is not the same as being governed by it. Both facts are true, and this guide does not choose between them.

**What the preview changed is the evidence, not the argument.** Read on 27 December 2026 (§2.3), it supplied the clause map, the ten defined terms, the three outcomes, the eleven names in their order, the four verbs of the model (engage stakeholders first) and the six framework elements — and it confirmed that the one word the 2015 edition leaned on, "human behaviour", survives only as a parenthesis inside *Ethical behaviour*. What it did not change: the sentences under the eleven names are still ISO 37000's, the decision is still the board's, and the standard still names no number.

The discipline is elsewhere: the decisions, the committee architecture, the delegation and the refusal. This is the standard read closely, and it is a question book. Nothing else.

---

*Jack Liu Shurui, Solution Architect — Technology Research Guides, December 2026.*
