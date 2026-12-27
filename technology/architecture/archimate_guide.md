# ArchiMate — The Constraint Is the Language: the element catalogue, the eleven relationships, the viewpoints, and a Version 4 that deleted seven elements

> **Author:** Jack Liu Shurui, Solution Architect
> **Version:** 1.0
> **Last Updated:** December 2026
> **Context:** Solution Architecture, Cymbal Bank — Financial Services

## Table of Contents

1. [Overview — the gap, the boundary, the thesis](#1-overview)
2. [What ArchiMate Is](#2-what-archimate-is)
3. [The Versions and the Dates](#3-the-versions-and-the-dates)
4. [The Metamodel](#4-the-metamodel)
5. [The Element Catalogue, Part 1: Motivation and Strategy](#5-the-element-catalogue-part-1-motivation-and-strategy)
6. [The Element Catalogue, Part 2: Business, Application, Technology](#6-the-element-catalogue-part-2-business-application-and-technology)
7. [The Element Catalogue, Part 3: Implementation and Migration, and the Physical](#7-the-element-catalogue-part-3-implementation-and-migration-and-the-physical)
8. [The Relationships](#8-the-relationships)
9. [The Viewpoints](#9-the-viewpoints)
10. [The Exchange Format and the Tools](#10-the-exchange-format-and-the-tools)
11. [What Changed in Version 4, and What Migration Costs](#11-what-changed-in-version-4-and-what-migration-costs)
12. [ArchiMate and the Neighbours](#12-archimate-and-the-neighbours)
13. [Practice: A Model that Survives an Audit](#13-practice-a-model-that-survives-an-audit)
14. [The Criticism](#14-the-criticism)
15. [The Case Against the Thesis](#15-the-case-against-the-thesis)
16. [A Cymbal Bank Worked Example](#16-a-cymbal-bank-worked-example)
17. [The Claims Audit, What Could Not Be Verified, the Glossary, Cross-References and the Close](#17-the-claims-audit)

## 1. Overview

### 1.1 The gap, measured

This repository holds **733 markdown files** and not one of them is about ArchiMate. Measured on 2026-12-27, case-insensitive, `--include='*.md'`, from the repository root:

| Grep | Result |
|---|---|
| Files containing "archimate" | **4** |
| `technology/architecture/togaf_guide.md` | 19 mentions — all inside its section 9, "TOGAF and ArchiMate" |
| `technology/architecture/enterprise_architecture_guide.md` | 14 mentions — its section 4.4, one entry in the framework landscape |
| `technology/architecture/bian_standard_guide.md` | 8 mentions — the BIAN + TOGAF + ArchiMate adoption pattern |
| `technology/architecture/capability_engineering_guide.md` | 3 mentions |
| Files whose *name* contains archimate | **0** |
| Files containing "ArchiMate 4" | **0** |
| Files containing "ArchiMate 3.2" | **2** |
| Files containing "Exchange File" | 6 |
| Files containing "metamodel" | 7 |
| Files containing "motivation layer" | **0** |
| Files containing "viewpoint" | 13 |

The numbers confirm the dispatch, and confirm something worse than a gap. The repository's total ArchiMate knowledge is a five-row comparison table, an ADM-phase-to-viewpoint list, and a tools table — and in those four files **ArchiMate 3.2 is presented as current**, including a reference line in [togaf_guide.md](togaf_guide.md) at line 538 reading "ArchiMate 3.2 Specification (2023)". The Open Group's own library page for C226 gives the publication date as **19 October 2022**, and the ArchiMate Forum's pages now carry a banner reading "Read the ArchiMate® 4 Specification". The standard moved on 27 April 2026. This repository has not noticed.

### 1.2 The boundary

Four sibling guides already own the neighbouring ground. This guide owns ArchiMate itself — the language, the metamodel, the element catalogue by domain, the relationship types, the viewpoints, the exchange format, version 3.2 against version 4, the certification, and the modelling practice.

| Sibling | What it owns | What this guide does not repeat |
|---|---|---|
| [togaf_guide.md](togaf_guide.md) **section 9** | The TOGAF-vs-ArchiMate comparison table and the ADM phase → viewpoint mapping | Section 12 here cross-references it in one line |
| [enterprise_architecture_guide.md](enterprise_architecture_guide.md) **section 4.4** | ArchiMate's place in the EA framework landscape; the tools table around line 470 | Section 10 here covers tool *fitness for purpose*, not a market list |
| [bian_standard_guide.md](bian_standard_guide.md) | BIAN, and the BIAN + TOGAF + ArchiMate adoption pattern | Section 12 here states only what BIAN answers that ArchiMate cannot |
| [capability_engineering_guide.md](capability_engineering_guide.md) | Capability engineering | Section 5 lists the Capability element; the method of capability engineering belongs there |
| [why_tech_bypasses_togaf_guide.md](why_tech_bypasses_togaf_guide.md) | Why technology work routes around TOGAF | Referenced in section 13.4 on governance |

Cross-reference discipline: where a sibling has the answer, this guide gives a link and the one sentence that makes the link worth following.

### 1.3 The thesis

**ArchiMate's value is the constraint, not the pictures.** A small, fixed set of element types and relationship types is what makes a model checkable, queryable, and capable of answering an impact question — and the standards body has just proved the point by cutting. Version 4 (Open Group document C260, published 27 April 2026) removes seven elements, merges the behaviour types across domains into one service/process/function/event set, replaces the layer-by-aspect matrix with a concentric layered hexagon, and renames *layer* to *domain*.

The claim in this guide, stated so it can be tested: **a bank that treats ArchiMate as decoration — boxes in colours, a picture per committee — gets nothing from it; a bank that treats it as a schema — element types, relationship types, viewpoints chosen for a purpose, a repository the tool can query — gets an architecture that survives the question changing from "what do we have?" to "if this fails, what breaks?"**

There is a corollary the guide argues throughout and does not soften: **the constraint is also the cost.** A language that cannot express the exception forces the exception into prose, and a model that is not maintained is worse than no model, because it is believed. Version 4 is, read carefully, an admission of both halves: it deleted the elements that were duplicating each other, and it did not add a single one to express the exception.

### 1.4 What ArchiMate is, said to a banker

ArchiMate is a controlled vocabulary for enterprise architecture, owned by The Open Group and standardised since 2009. It fixes a small set of nouns — about four dozen after Version 4 — each with a definition, and a fixed set of eleven verbs between them, each with a direction and a meaning. A payment capability is a **capability**; the process that delivers it is a **process**; the application that executes it is an **application component**; the ledger table it writes is a **data object**; the cluster it runs on is a **node**; the version of the payment that settles 99% of the day's volume this quarter instead of next is a **plateau**. Draw those five boxes without the vocabulary and you have a diagram that says what the author meant, and nothing a machine can check. Draw them with it and the tool can answer, without a meeting, "which nodes does a failed payment instruction depend on, and which delivery package is due to remove that dependency?" That is the entire proposition. Everything else in this guide — the versions, the counts, the viewpoint catalogue, the criticism — is about whether the vocabulary can actually carry that load, and what it costs an organisation to make it.

## 2. What ArchiMate Is

### 2.1 The language, the owner, the status

The Open Group owns the standard and describes it this way in the ArchiMate Forum pages fetched this pass: "the open and independent modeling language for Enterprise Architecture, supported by different tool vendors and consulting firms… a common language for describing the construction and operation of business processes, organizational structures, information flows, IT systems, and technical infrastructure." ✅ (ArchiMate Forum landing page, fetched 2026-12-27)

| Fact | Value | Where verified |
|---|---|---|
| Owner | The Open Group, through the **ArchiMate Forum** | `opengroup.org/archimate-forum` ✅ |
| Status of the current specification | **Adopted** | Library page for C260, "Status: Adopted" ✅ |
| Type | The Open Group Standard | Library page for C260 ✅ |
| Current version | **4**, published 27 April 2026, US ISBN 1-957866-75-8, document C260 | Library page for C260 ✅ |
| Previous version | **3.2**, published 19 October 2022, US ISBN 1-957866-02-4, document C226 | Library page for C226 ✅ |
| Trademark | ArchiMate is a registered trademark of The Open Group | Library pages show the ® marks throughout ✅ |

The Forum exists to develop and disseminate the standard "open to all Member organizations of The Open Group that apply Enterprise Architecture in practice or support its use and development." ✅ It celebrated its fifteenth anniversary in July 2024, per the Forum's own podcast episode 24 listing naming Kelly Canon, Marc Lankhorst, Jean-Baptiste Sarrodie and Leos Mates. ✅ That July 2024 anniversary is the data point behind the claim that the standard is not a vendor artefact: it has been a multi-organisation consensus document for two decades, and the two named authors of the Version 4 change rationale — Marc Lankhorst and Jean-Baptiste Sarrodie — are both long-standing contributors, one from the original research lineage, one from the open-source tool that implements the language. ✅ (C260's related product W262 lists "Author(s): Marc Lankhorst and Jean-Baptiste Sarrodie", published 27 Apr 2026, 22 pages.)

### 2.2 What Version 3.2 says the framework is: layers × aspects

The 3.x structure is a matrix, and it is the picture most architects carry in their heads:

- **Three core layers:** Business, Application, Technology. Version 3.2 folded the **Physical** elements into the Technology chapter of the specification rather than a separate chapter — stated explicitly in C226's change list: "Made the Physical elements part of the Technology Layer chapter instead of a separate chapter" ✅.
- **Three aspects:** active structure (who or what does the work), behaviour (the work), passive structure (what the work is done to). The [enterprise architecture guide](enterprise_architecture_guide.md) section 4.4 states the same three-by-three structure as "Three layers… × three aspects… plus Motivation and Implementation & Migration extensions."
- **Beyond the core:** **Motivation** (why), **Strategy** (where — added in 3.0), and **Implementation and Migration** (how we get there) sit outside and above the three-layer core.

So the full 3.2 language is three layers crossed with three aspects, plus four other groupings, and it is drawn as a matrix. Every diagram in the repository that was ever called "the ArchiMate pyramid" or "the ArchiMate layers picture" is that matrix.

### 2.3 What Version 4 changes about that picture

C260's list of the main changes between 3.2 and 4 includes two structural statements:

> "The depiction of the language has been updated and is no longer a matrix combining aspects and layers, but a concentric layered hexagon diagram" ✅

> "The term *layer* has been replaced by the more generic term *domain*" ✅

Two things to hold about that. First, **the aspects survive.** The official Pocket Guide to the Version 4 specification (document G265, April 2026, ISBN 978-94-018-1480-5) has a chapter 2, "Language Structure", with subsections 2.1.1 "Domains of the ArchiMate Language" and 2.1.2 "Aspects of the ArchiMate Language", and its preface describes the chapter as covering "the top-level structure, aspects, domains, the ArchiMate core language, and the ArchiMate full language." ✅ So Version 4 keeps active/behaviour/passive aspects and keeps the core-versus-full language distinction; what changed is **the name on the columns and the picture on the cover**, not the analytical axes. Anyone who tells you "Version 4 abandoned the aspects" has not read the table of contents. ⚠ (That statement is about the table of contents; the specification's own chapter text is behind the Open Group login and could not be read in this pass — see section 17.2.)

Second, **the word changed because the thing it named was too narrow.** "Layer" implies a stack in which business sits above application above technology. Domains are also reasons why one reads the same element type differently: a **process** in the Business domain and a **process** in the Technology domain are now the *same* element type in the Common Domain, distinguished by the domain they are placed in, not by their type. That single change is the reason the element count falls (section 6) and it is the change that costs a bank money to migrate (section 11).

### 2.4 A notation, not a method

ArchiMate is a language with no method attached. The specification "provides a notation to enable Enterprise Architects to describe, analyze, and visualize the relationships among business domains in an unambiguous way" ✅ (C260, library description). It does not tell you what to model first, who approves a model, when a model is retired, or which of eleven relationships to prefer when two could be argued. The repository's [TOGAF guide](togaf_guide.md) makes the same distinction from the other side, quoting the file, the method, the governance and the deliverables, and leaving the notation here.

Read the consequences of that honestly:

- Every claim that "ArchiMate will make our architecture governed" is a claim about **the bank's process**, not about the standard. The standard supplies the checkability; the bank supplies the check.
- Every claim that "ArchiMate is heavy" is a claim about a **tool's palette** and a **team's habits**, not about the catalogue. After Version 4 the catalogue is 42 element types — fewer than version 2.0 had, on the count in this guide (section 6.4).
- Every failure of a model to answer an impact question is a failure of **relationship discipline**, which the standard can only define, not enforce.

### 2.5 The vocabulary a reader needs

| Term | What it is | Note for a banker |
|---|---|---|
| **Element** | A typed thing in the model — an actor, a process, a node, a piece of a data object | "Element type" is the important word. "Box" is not a type |
| **Relationship** | A typed, directed link between two elements, from a fixed set of eleven | The relationship carries the meaning; the line does not |
| **Junction** | An **and**/**or** junction used to fan several relationships of one type in or out | Not an element; not a decision in the business sense |
| **Metamodel** | The rules about which elements may exist and which relationships may connect which pairs | In 3.2 this is the "Generic Metamodel" chapter; in 4 it is chapter 4, "Common Domain" |
| **Aspect** | Active structure, behaviour, or passive structure — the analytical axis | Survives Version 4 ✅ (G265 table of contents) |
| **Domain** | Version 4's replacement for "layer": Common, Motivation, Strategy, Business, Application, Technology, Implementation & Migration | "Domain" is the word from 27 April 2026 onwards |
| **Viewpoint** | A named, defined selection of element types and relationships assembled to answer one stakeholder's question | A viewpoint is a *specification*; a view is one drawing made to it |
| **View** | One rendering that conforms to a viewpoint | The diagram everyone argues about |
| **Exchange format** | The XML file format that carries a model between tools, with its XSD | The portability promise, as delivered (section 10) |
| **Repository** | The store of elements and relationships that views are drawn from | The thing that can be queried; the thing a diagram is not |
| **Core / full language** | The core language is the three-layer Business/Application/Technology subset; the full language adds Motivation, Strategy and Implementation & Migration | Both terms are used in the 4 Pocket Guide's description of chapter 2 ✅ |

### 2.6 What it is not

- **Not a methodology.** No phases, no roles, no review gates.
- **Not a repository product.** ArchiMate is a file format plus a metamodel; the repository is a tool decision (section 10).
- **Not a data model.** It has a **data object**, a **business object** and an **artifact**; it does not have columns, keys or cardinalities, and it should not be doing a data architect's job. This is one of the standing criticisms and it is fair (section 14).
- **Not a diagram style.** The colours are opinions: the Forum publishes both a **classic colour palette** and, in 2026, an **alternative colour palette**, described as a complement to the classic one ✅ (ArchiMate Forum page, "Update for 2026 — Color Palettes"). Nothing about the language depends on the palette; everything about the meeting's comprehension does.

## 3. The Versions and the Dates

### 3.1 The chronology, with the verification status of each row

Every date below was checked at the Open Group Library page for that document on 2026-12-27 unless the row says otherwise. Rows that could not be checked at the Library are marked ⚠ and say what the source was.

| Version | Document | US ISBN | Published | Pages | Supersedes | Verified |
|---|---|---|---|---|---|---|
| Research project | — | — | July 2002 – December 2004 | — | — | ⚠ Wikipedia, citing Telematica Instituut / Novay publications |
| **1.0** | C091 | 9789087535025 | **9 Feb 2009** | 122 | — | ✅ `publications.opengroup.org/c091` |
| **2.0** | — | — | January 2012 | — | 1.0 | ⚠ Wikipedia ("In January 2012 the ArchiMate 2.0 standard") |
| **2.1** | — | — | 2013 | — | 2.0 | ⚠ Wikipedia ("and in 2013 the ArchiMate 2.1 standard"); the 2.1 exchange format C154 exists in the Library ✅ |
| **3.0** | C162 | — | **June 2016** | — | 2.1 | ✅ from C179's own page text: "since the publication of Version 3.0 in June 2016". The `c162` page now returns 404 |
| **3.0.1** | C179 | 1-937218-95-9 | **9 Aug 2017** | 187 | C162 (3.0) | ✅ `publications.opengroup.org/c179` |
| **3.1** | C197 | 1-947754-30-0 | **5 Nov 2019** | 206 | C179 (3.0.1) | ✅ `publications.opengroup.org/c197` |
| **3.2** | C226 | 1-957866-02-4 | **19 Oct 2022** | — | C197 (3.1) | ✅ `publications.opengroup.org/c226` |
| **4** | C260 | 1-957866-75-8 | **27 Apr 2026** | — | C226 (3.2) | ✅ `publications.opengroup.org/c260` |

Four date details worth having:

- **3.0.1 was a corrigendum, not a new language.** C179's page states it "is a minor update from Version 3.0, containing the set of corrections from ArchiMate 3.0 Technical Corrigendum No. 1", and records that the document was "Updated November 2017 to correct the definition of Aggregation Relationship (§4.1, Table 1), and to replace Example 31 since the assignment relationship from facility to material is not allowed." ✅ Two things follow: the standard has corrected itself at the level of a *single relationship definition*, and the notation for a relationship can be a table cell, not a chapter.
- **3.1 added one element.** C197's change list opens "Introduced a new strategy element: value stream". ✅ A version's headline change can be one element.
- **3.2's headline changes are metamodel changes.** C226's list includes "Changed the Technology Layer metamodel, making device, system software, facility, and equipment no longer subtypes of node but of technology internal active structure element, and adding composition and aggregation relationships with node" and "Added realization from material to equipment". ✅ Read that as evidence for the thesis: the Open Group spent a point release changing *inheritance*, not adding pictures.
- **4 has already been corrected.** "Errata 1 for the ArchiMate® 4 Specification", document **U262**, published **21 December 2026**, 11 pages ✅ (`publications.opengroup.org/u262`, fetched 2026-12-27). An 11-page errata six days before this guide was written, eight months after publication, is the most honest single fact in this section: a standard this size does not ship perfect.

Two metadata discrepancies found this pass and worth recording rather than resolving:

- **Van Haren's page for the ArchiMate 4 Specification** (ISBN 9789401814744) gives the publication date as **Apr 24, 2026** while the Open Group Library gives **27 Apr 2026**, and its "Author" field reads "Alan Calder, The Open Group". ⚠ The Open Group Library is the standard's own catalogue and its date is used throughout this guide; the Van Haren page is a retailer record and its author field is evidently a template error. A buyer should treat the Library as authoritative.
- The Van Haren description of the 4 Specification lists contents including "The generic metamodel of the language" — language that does not match C260's own change statement that the Generic Metamodel chapter was *replaced* by chapter 4, Common Domain. ⚠ The retailer's blurb is carried over from the 3.x description; the Pocket Guide's table of contents (a 2026 document, section 3.2) is the better evidence of what Version 4 actually contains.

### 3.2 What the version 4 document family is

Version 4 is not one document. Recorded at the Library on 2026-12-27:

| Document | What it is | Published | Pages |
|---|---|---|---|
| **C260** | ArchiMate 4 Specification. Status Adopted | 27 Apr 2026 | — |
| **I260** | ArchiMate 4 Specification, 90-day evaluation licence | — | — |
| **I260M** | ArchiMate 4 Specification, member licence | — | — |
| **U262** | Errata 1 for the ArchiMate 4 Specification | **21 Dec 2026** | 11 |
| **W262** | The Motivation for Changes in the ArchiMate 4 Specification, by Marc Lankhorst and Jean-Baptiste Sarrodie | **27 Apr 2026** | 22 |
| **G265** | ArchiMate 4 Specification – A Pocket Guide, fifth edition, ISBN 978-94-018-1480-5 | April 2026 | — |

W262 matters most for section 11. It is the Open Group's **own** account of why the specification changed, written by two people who have worked on the language since its research lineage ✅, and it is a free PDF. It is the closest thing to published migration rationale that exists. It is **not** a migration guide, and this guide does not pretend it is.

### 3.3 The certification position: the credential lags the standard

The ArchiMate certification page, fetched 2026-12-27, states plainly:

> "The latest version of the program is for the ArchiMate 3 certification, covering the 3.2 release of the specification." ✅

Everything on that page is consistent with it: the program summary and the Foundation and Practitioner factsheets are all named "ArchiMate3"; the syllabus is **X238, "The Open Group Certification for People: ArchiMate® 3 Conformance Requirements (Multi-Level), Version 3.2"**, published **5 Oct 2023**, 23 pages ✅; the program configuration is X237, Version 3.2 ✅; the trainer credential is **"ArchiMate Essentials 3.2"**, which the page describes as proving "up-to-date knowledge and understanding of the changes introduced to the ArchiMate Body of Knowledge in the ArchiMate Specification, Version 3.2" ✅.

Put the dates side by side:

| Event | Date | Interval |
|---|---|---|
| ArchiMate 3.2 specification published (C226) | 19 Oct 2022 | — |
| Conformance requirements for 3.2 (X238) | 5 Oct 2023 | **+11.5 months** |
| ArchiMate 4 specification published (C260) | 27 Apr 2026 | — |
| This guide written | 27 Dec 2026 | **+8 months, and the programme still covers 3.2** ✅ |

So the market's credential is one full version behind, and the precedent from 3.2 predicts roughly a year between a specification and its conformance requirements. A bank hiring in 2027 will find candidates certified against a language the standard has already superseded. That is not a scandal — it is a foreseeable property of a certification programme with a syllabus and exams — but it is a fact a hiring manager should hold before writing "ArchiMate 4 experience required" into a job description (section 11.4).

## 4. The Metamodel

### 4.1 Why the metamodel is the interesting part

A box-and-line diagram is a set of nouns and verbs chosen by the author. A metamodel is the rulebook: which noun types exist, which verb types may join which pairs, what a verb may carry (a direction, an access type, an influence strength), and which relationships may be **derived** from other relationships. Everything a tool can check and everything an impact query can traverse comes from the metamodel. Strip the metamodel out and ArchiMate is a suggestion; keep it and the repository becomes a graph with typed edges.

### 4.2 3.2's Generic Metamodel

In the 3.x line the rulebook is the **Generic Metamodel**, and it is a chapter of the specification: the 3.1 Pocket Guide's own preface says "Chapter 3 describes the Generic Metamodel for the language" ✅ (G196 preview, fetched 2026-12-27). C260 confirms what happens to it in 4: "The 'Generic Metamodel' chapter has been replaced by a chapter describing all the previously mentioned generic elements; see Chapter 4, Common Domain" ✅.

What the Generic Metamodel covers, to the extent that is verifiable in public documents this pass:

| Mechanism | What it does | Evidence |
|---|---|---|
| **Structure / behaviour / service core** | Defines the active structure (who), behaviour (does) and passive structure (is done to) trichotomy, and treats a **service** as the externally accessible unit of behaviour | The aspects survive into 4 ✅ (G265 §2.1.2); "Common Domain" in 4 contains Service, Process, Function, Event as behaviour ✅ (G265 ch. 3) |
| **Specialization** | A kind-of relationship inside a type, used to build taxonomies | One of the eleven relationships, in its own family: "Other Relationships → Specialization" ✅ (G265 §4.4.1) |
| **Composition and aggregation** | Whole/part, with the distinction that composition parts do not outlive the whole | "Structural Relationships → Aggregation, Composition, Assignment, Realization" ✅ (G265 §4.1) |
| **Derivation of relationships** | Rules that let a relationship be inferred from a chain of others, so a repository need not store every edge | "4.8 Derivation of Relationships" ✅ (G265); C226's 3.2 change list cites "the restrictions on derivation rules described in **Section B.3.5**" and adds "a derivation rule for grouping" ✅ — so in 3.x the derivation rules sit in Annex B |
| **Relationship definitions in a table** | The definition and notation of a relationship can live in one table cell | C179's update note cites **"§4.1, Table 1"** for the definition of Aggregation ✅ |

The evidence that this is a *working* schema, not ceremony, is that the Open Group keeps editing it at the level of individual facts:

- 3.0.1 corrected "the definition of Aggregation Relationship (§4.1, Table 1)" and replaced Example 31 "since the assignment relationship from facility to material is not allowed" ✅.
- 3.2 made **device, system software, facility and equipment no longer subtypes of node**, but subtypes of "technology internal active structure element", adding composition and aggregation relationships with node ✅; added "composition and aggregation relationships from plateau to outcome" ✅; added "realization from material to equipment" ✅; improved "the restrictions on derivation rules described in Section B.3.5" ✅; added "a derivation rule for grouping" ✅.
- 4 replaces the whole chapter with Common Domain and moves **Path** into it ✅.

Note the pattern: every one of those is a change to what a tool may accept. Not one of them is a change to how a diagram looks.

### 4.3 The three aspects, and the cross-layer relationships

Two ideas carry more weight than the rest of the metamodel, and a reader who holds only these two can read most models.

**The three aspects.** Active structure is who or what performs; behaviour is what is performed; passive structure is what is performed upon. In 3.x these are crossed with Business, Application and Technology; from Version 4 they are crossed with the domains, and the picture is a concentric layered hexagon rather than a matrix ✅ (C260). The aspects are the reason a bank can see the same process handled at three levels of abstraction without inventing a terminology per level: the *process* is behaviour, the *actor/role/component* is active structure, the *business object/data object/artifact* is passive structure.

**The cross-domain relationships.** Both editions devote a chapter to relationships that cross between domains: 3.1's Pocket Guide has "Chapter 11 Relationships between different layers of the language" ✅ and 4's Pocket Guide has "Chapter 10 Relationships Between Core Domains" ✅. These chapters exist because the interesting architecture questions are all crossing questions — "which application serves this process?", "which node hosts this component?", "which data object does this process access?" — and because the crossing relationships are the ones that carry impact when something fails. The three families that do the crossing work are **realization**, **serving** and **access** (section 8.3). ⚠ The specific permitted pairs per relationship are defined in the specification text, which is behind the Open Group login; this guide describes the mechanism and the direction, and flags pair-level rules as unverified in this pass.

### 4.4 What Version 4 puts in its place: Chapter 4, Common Domain

C260's change list, quoted:

> "The 'Generic Metamodel' chapter has been replaced by a chapter describing all the previously mentioned generic elements; see Chapter 4, Common Domain" ✅
> "Path is now a part of the Common Domain" ✅

The consequence is visible in the 4 Pocket Guide's table of contents, which is the most detailed public view of the Version 4 language available without a login ✅. Chapter 3 "Common Domain" is organised exactly as the Generic Metamodel was — by aspect — and its contents are elements, not meta-elements:

- **Active structure (3.1.1–3.1.3):** Role, Collaboration, **Path**
- **Behaviour (3.2.1–3.2.4):** Service, Process, Function, Event
- **Composite (3.3.1–3.3.2):** Grouping, Location

That is **nine element types in the Common Domain** ✅, and they are the *same element types* the Business, Application and Technology chapters then use. Chapter 7 (Business Domain) adds only Business Actor, Business Interface, Business Object and Product: there is no Business Process in Version 4's Business chapter, because the process is now the common one. This is the metamechanism of the version: **the generic layer stopped being a rulebook above the language and became a domain inside it.** A "generic role" in Common Domain can be assigned to any internal active structure element ✅ (C260: "Business role has been replaced by a generic role element to which any internal active structure element can be assigned").

Whether that is a simplification or a loss is argued in section 14. The mechanical effect on the count is not arguable, and it is computed in section 6.

### 4.5 Multiplicity, and the one relationship that became its opposite

Two Version 4 metamodel changes change what a tool can say, and both are worth memorising before a vendor demo:

1. **"Relationships can now have multiplicity to express the constraints put on the instances of elements on their ends."** ✅ Until Version 4 a relationship asserted only that a link existed; the cardinality of the link — one-to-many, many-to-many — had nowhere to go but a note. Multiplicity is the standard's most direct answer to the criticism that ArchiMate cannot express a data-model fact, and it arrives with the smallest possible syntax: an annotation on an existing edge (section 8.4).
2. **"Aggregation from path to technology internal active structure element has been replaced by a realization from active structure element to path."** ✅ Read this twice. In 3.x a **path** aggregated the technology structure it passed through, so the path owned the parts. In 4 the direction of the claim flipped: the active structure **realizes** the path. The same drawing, the same elements, a different assertion about what is primary.

Both are metamodel edits. Both will break a naive import. Both are invisible in a screenshot.

## 5. The Element Catalogue, Part 1: Motivation and Strategy

### 5.1 How these lists were counted

This matters more than it sounds, because "the ArchiMate element catalogue" is a number people quote differently. Two independent public artefacts were used, and the counts here are **my own count of those artefacts**, not a quotation from the specification:

1. **For Version 3.2:** the XML Schema published by The Open Group for the Model Exchange File Format, `archimate3_Model.xsd`, served from `opengroup.org/xsd/archimate/3.1/` under the page title "ArchiMate® Model Exchange File Format for the ArchiMate 3.1/3.2 Modeling Language", last updated 15 November 2019 ✅ (fetched 2026-12-27). Its `ElementTypeEnum` enumerates every element and relationship type the format can carry.
2. **For Version 4:** the table of contents of the official *ArchiMate 4 Specification – A Pocket Guide*, document **G265**, fifth edition, April 2026, as published in the Van Haren preview PDF of ISBN 978-94-018-1480-5 ✅ (fetched 2026-12-27). The Pocket Guide is a derivative document by The Open Group ("material derived from The Open Group ArchiMate documentation") and its chapter structure names every element type in the Version 4 catalogue.

Neither is the specification text, which is behind the Open Group login. Both are published by the standards body or its publisher. The reconciliation in section 6.4 shows the two agree exactly, which is the reason to trust the number.

### 5.2 Motivation elements — 10 in 3.2, 9 in Version 4

The 3.2 list, from the schema enumeration ✅ (10 elements), with the Version 4 status from G265 chapter 5 ✅ (9 elements):

| 3.2 element | What it models | In Version 4 |
|---|---|---|
| **Stakeholder** | The role or organisation with an interest in the architecture | Kept — §5.2.1 |
| **Driver** | An external or internal factor that motivates change | Kept — §5.2.2 |
| **Assessment** | The result of an analysis of a driver | Kept — §5.2.3 |
| **Goal** | A high-level statement of intent, direction or desired end state | Kept — §5.3.1 |
| **Outcome** | A result that has been (or is to be) achieved | Kept — §5.3.2 |
| **Principle** | A normative property that applies to all architecture in scope | Kept — §5.3.3 |
| **Requirement** | A statement of need that must be realised | Kept — §5.3.4 |
| **Constraint** | A restriction on the way a need may be realised | **Removed** ✅ (C260 bullet 1) |
| **Meaning** | The meaning of a passive structure element, from the business point of view | Kept — §5.4.1 |
| **Value** | The relative worth of a service or product | Kept — §5.4.2 |

Nine of ten survive. Now state what the tenth did, because this is the deletion with the clearest consequence for a bank.

**The requirement-to-constraint chain.** In 3.x, a **requirement** is what the architecture must *achieve* and a **constraint** is a limit on *how* it may achieve it. That distinction is the whole reason a bank models regulation at all: "the payment instruction must be settled within the national scheme's cutoff" is a requirement; "the instruction data must not leave the national jurisdiction" is a constraint, and it is the kind of statement that eliminates design options rather than describing a goal. With the constraint element deleted, a bank's options are to model a jurisdiction limit as a **requirement** (which loses the semantics: it now reads as a goal to be met rather than a restriction to be respected), as a **principle** (which is global and normative, wrong granularity), as an **assessment** (which is an opinion, not a rule), or in a text attribute on the model (which no query can traverse).

The honest reading of the deletion is not that the Open Group decided constraints do not matter. It is that a language element which is used mostly as a labelling device — a box with the word "GDPR" in it, connected by association to a process — adds types without adding checkability. C260's own framing of the version is "housekeeping to clean up and streamline the standard to improve its ease of adoption and use" ✅. The reader who needs the Open Group's own reasoning will find it in **W262, "The Motivation for Changes in the ArchiMate 4 Specification"** (Lankhorst and Sarrodie, 27 Apr 2026, 22 pages) — which is free but behind an account registration and could not be read for this guide ✅⚠ (see section 17.2). This guide reports the change and the consequence; it does not attribute a motive it could not read.

### 5.3 Strategy elements — 4 in both, and the one that arrived in 3.1

| 3.2 element | What it models | In Version 4 |
|---|---|---|
| **Resource** | An asset owned or controlled, needed to perform a course of action | Kept — §6.2.1 (the Structure element of the Strategy Domain) |
| **Capability** | An ability that an organisation, person or system possesses | Kept — §6.3.1 (behaviour) |
| **Value Stream** | A sequence of activities that creates an overall result for a customer, stakeholder or end user | Kept — §6.3.2 (behaviour) |
| **Course of Action** | An approach or plan for configuring capabilities and resources to achieve a goal | Kept — §6.3.3 (behaviour) |

The Strategy aspect entered in 3.0 (C179's description of the 3.0 changes: "New features in Version 3 include elements for modeling the enterprise at a strategic level, such as capability, resource, and outcome" ✅) and gained exactly one element since: the **value stream**, added in 3.1 ✅ ("Introduced a new strategy element: value stream", C197). Version 4 keeps all four and classifies three of them as behaviour ✅ (G265 §6.3).

Read the strategy list as an argument. Four element types to express "where the bank is going and with what" is the smallest set that can carry a capability map, a value stream and a roadmap. It is also the set that made the 3.0 criticism possible — that adding a layer above the business layer made the language bigger without making the models truer (section 14.3).

## 6. The Element Catalogue, Part 2: Business, Application and Technology

### 6.1 The 3.2 element types, counted off the schema

Counted from `ElementTypeEnum` in `archimate3_Model.xsd` ✅, grouped by the domain the specification puts them in:

| Group | Count | Elements |
|---|---|---|
| Business | **13** | BusinessActor, BusinessRole, BusinessCollaboration, BusinessInterface, BusinessProcess, BusinessFunction, BusinessInteraction, BusinessEvent, BusinessService, BusinessObject, Contract, Representation, Product |
| Application | **9** | ApplicationComponent, ApplicationCollaboration, ApplicationInterface, ApplicationFunction, ApplicationInteraction, ApplicationProcess, ApplicationEvent, ApplicationService, DataObject |
| Technology | **13** | Node, Device, SystemSoftware, TechnologyCollaboration, TechnologyInterface, Path, CommunicationNetwork, TechnologyFunction, TechnologyProcess, TechnologyInteraction, TechnologyEvent, TechnologyService, Artifact |
| Physical (3.2: inside the Technology chapter) | **4** | Equipment, Facility, DistributionNetwork, Material |
| Motivation | **10** | (section 5.2) |
| Strategy | **4** | (section 5.3) |
| Implementation & Migration | **5** | (section 7.2) |
| Composite | **2** | Grouping, Location |
| **Total element types** | **60** | |
| Junctions | 2 | AndJunction, OrJunction |
| Relationship types | 11 | (section 8) |

**60 element types, 2 junction types, 11 relationship types.** That is the 3.2 language. Note what the schema also carries that a diagram does not: an access type per access relationship (Access, Read, Write, ReadWrite ✅), an influence strength per influence relationship (+, ++, −, −−, 0–10 ✅), and a datatype attribute (string, boolean, currency, date, time, number ✅). The transport format is more expressive than the palette.

### 6.2 Business layer: 13 element types in 3.2, 4 remain business-specific

| 3.2 element | What it models | In Version 4 |
|---|---|---|
| **BusinessActor** | An organisational entity able to perform behaviour | **Kept** — Business Domain §7.2.1 ✅ |
| **BusinessRole** | The responsibility for performing behaviour | **Replaced** by the generic **Role** in the Common Domain, "to which any internal active structure element can be assigned" ✅ |
| **BusinessCollaboration** | Two or more roles cooperating | **Merged** into a single **Collaboration** element ✅ |
| **BusinessInterface** | A point where a business service is made available | **Kept** — §7.2.2 ✅ |
| **BusinessProcess** | A behaviour expressed as a sequence of activities | **Merged** into the generic **Process** ✅ |
| **BusinessFunction** | Behaviour grouped by required skills and knowledge | **Merged** into the generic **Function** ✅ |
| **BusinessInteraction** | Behaviour performed by a collaboration of two or more roles | **Removed** ✅ |
| **BusinessEvent** | A significant state change in the business | **Merged** into the generic **Event** ✅ |
| **BusinessService** | Behaviour explicitly defined and exposed to the environment | **Merged** into the generic **Service** ✅ |
| **BusinessObject** | A passive element conveying information | **Kept** — §7.3.1 ✅ |
| **Contract** | A formal or informal specification of an agreement between a provider and a consumer | **Removed** ✅ |
| **Representation** | A perceptible form of the information carried by a business object | **Removed** ✅ |
| **Product** | A coherent collection of services and/or passive elements, with a contract | **Kept** — §7.4.1, the composite element of the Business Domain ✅ |

Business-specific survivors in Version 4: **4** (Business Actor, Business Interface, Business Object, Product) ✅ — plus a service or process "in the Business domain", drawn with the common element types.

### 6.3 Application and Technology layers: 9 and 17 in 3.2; 3 and 10 business-specific in Version 4

**Application (9 in 3.2):**

| 3.2 element | In Version 4 |
|---|---|
| **ApplicationComponent** | **Kept** — §8.2.1 ✅ |
| **ApplicationCollaboration** | **Merged** into Collaboration ✅ |
| **ApplicationInterface** | **Kept** — §8.2.2 ✅ |
| **ApplicationFunction** | **Merged** into Function ✅ |
| **ApplicationInteraction** | **Removed** ✅ |
| **ApplicationProcess** | **Merged** into Process ✅ |
| **ApplicationEvent** | **Merged** into Event ✅ |
| **ApplicationService** | **Merged** into Service ✅ |
| **DataObject** | **Kept** — §8.3.1 ✅ |

Application-specific survivors: **3** (Application Component, Application Interface, Data Object) ✅.

**Technology, including the Physical elements (13 + 4 = 17 in 3.2):**

| 3.2 element | In Version 4 |
|---|---|
| **Node** | **Kept** — §9.2.1 ✅ |
| **Device** | **Kept** — §9.2.3; no longer a subtype of Node, per C226 ✅ |
| **SystemSoftware** | **Kept** — §9.2.4; no longer a subtype of Node ✅ |
| **TechnologyCollaboration** | **Merged** into Collaboration ✅ |
| **TechnologyInterface** | **Kept** — §9.2.2 ✅ |
| **Path** | **Kept, moved to the Common Domain** ✅ (C260: "Path is now a part of the Common Domain") |
| **CommunicationNetwork** | **Kept** — §9.2.7 ✅ |
| **TechnologyFunction** | **Merged** into Function ✅ |
| **TechnologyProcess** | **Merged** into Process ✅ |
| **TechnologyInteraction** | **Removed** ✅ |
| **TechnologyEvent** | **Merged** into Event ✅ |
| **TechnologyService** | **Merged** into Service ✅ |
| **Artifact** | **Kept** — §9.3.1 ✅ |
| **Equipment** | **Kept** — §9.2.5 ✅ |
| **Facility** | **Kept** — §9.2.6 ✅ |
| **DistributionNetwork** | **Kept** — §9.2.8 ✅ |
| **Material** | **Kept** — §9.3.2 ✅ |

Technology-specific survivors: **10** (Node, Technology Interface, Device, System Software, Equipment, Facility, Communication Network, Distribution Network, Artifact, Material) ✅ — with **Path** now shared from the Common Domain.

### 6.4 The count for Version 4, and the reconciliation that proves it

**From the Pocket Guide's table of contents ✅ (my count of G265 chapters 3 and 5–11):**

| Domain | Count | Element types |
|---|---|---|
| Common | **9** | Role, Collaboration, Path, Service, Process, Function, Event, Grouping, Location |
| Motivation | **9** | Stakeholder, Driver, Assessment, Goal, Outcome, Principle, Requirement, Meaning, Value |
| Strategy | **4** | Resource, Capability, Value Stream, Course of Action |
| Business | **4** | Business Actor, Business Interface, Business Object, Product |
| Application | **3** | Application Component, Application Interface, Data Object |
| Technology | **10** | Node, Technology Interface, Device, System Software, Equipment, Facility, Communication Network, Distribution Network, Artifact, Material |
| Implementation & Migration | **3** | Work Package, Deliverable, Plateau |
| **Total** | **42** | |

**The reconciliation, from the other end.** Start from the 3.2 total of 60 and apply C260's change list ✅:

| Operation | Count | Arithmetic |
|---|---|---|
| 3.2 element types | 60 | — |
| Removed outright: Business interaction, Application interaction, Technology interaction, Constraint, Contract, Gap, Representation | −7 | 60 − 7 = 53 |
| Behaviour merged across layers: 3.2 had Business, Application and Technology each carrying process, function, event and service (3 × 4 = 12) plus ImplementationEvent (1) = 13; Version 4 has Process, Function, Event, Service (4) | −9 | 53 − 9 = 44 |
| Collaborations merged: Business, Application and Technology collaboration (3) become one Collaboration | −2 | 44 − 2 = 42 |
| BusinessRole → generic Role; Path → Common | 0 | 42 — the element survives, the label or the domain does not |

**42 = 42.** Two independent derivations — a specification's own change list applied to a schema enumeration, and a table of contents counted chapter by chapter — land on the same number. That agreement is the strongest count in this guide, and it also quantifies the thesis: **Version 4 removed 18 element types' worth of distinctiveness (30% of 60) to make a 42-element language.** On the count, Version 4 is the smallest ArchiMate since before 3.0 (which, per C179, added the strategic elements) and a smaller catalogue than the "about 50" the language had at version 2.0 ✅⚠ (Wikipedia's figure for 2.0, flagged as secondary).

## 7. The Element Catalogue, Part 3: Implementation and Migration, and the Physical

### 7.1 Physical elements: 4 in 3.2, 4 in Version 4, moved house once

The Physical elements arrived in 3.0 ("It also includes support to model the physical world of materials and equipment", C179 ✅) and then moved: C226 records "Made the Physical elements part of the Technology Layer chapter instead of a separate chapter" ✅. The 3.1 Pocket Guide still lists "Chapter 10 describes the Physical Elements" ✅, which is the "before" photograph of that change.

| Element | What it models | In Version 4 |
|---|---|---|
| **Equipment** | One or more physical machines, tools or instruments | **Kept** — Technology Domain §9.2.5 ✅ |
| **Facility** | A physical structure or environment | **Kept** — §9.2.6 ✅ |
| **DistributionNetwork** | A physical network of equipment or facilities, used to transport material | **Kept** — §9.2.8 ✅ |
| **Material** | Tangible matter or physical goods | **Kept** — §9.3.2 ✅ |

All four survive Version 4 and all four are now drawn inside the Technology Domain ✅ (G265 chapter 9). The Physical elements matter to this repository for a specific reason: they are the only place the language can express a **mainframe site, a data centre cage or a courier run** as a first-class thing rather than as an attribute on a node. A bank with a physical cash or cheque operation and a Singapore data-centre footprint should use them, and most do not.

Two 3.2-era edits to this group, from C226 ✅, are the clearest examples of the metamodel being edited while the boxes stay the same: "Added realization from material to equipment" and "Changed the default color of the plateau and gap elements to the same pink as the other Implementation and Migration elements" — one semantic, one purely visual, both in the same change list, which is a fair picture of what a specification point release contains.

### 7.2 Implementation and Migration elements: 5 in 3.2, 3 in Version 4

| 3.2 element | What it models | In Version 4 |
|---|---|---|
| **WorkPackage** | A series of actions to achieve a result within a period | **Kept** — §11.2.1 ✅ |
| **Deliverable** | A result produced by a work package | **Kept** — §11.2.2 ✅ |
| **Plateau** | A relatively stable state of the architecture during a period | **Kept** — §11.2.3 ✅ |
| **Gap** | A difference between two plateaus, in the baseline or the target | **Removed** ✅ (C260 bullet 1 includes gap) |
| **ImplementationEvent** | A state change in implementation or migration | **Replaced** by the now-generic **Event** ✅ (C260: "Implementation event has been replaced by the now generic event element") |

Version 4's Implementation and Migration Domain is therefore 3 elements: Work Package, Deliverable, Plateau ✅ (G265 §11.2), with events drawn using the Common Domain's Event.

Consider what the removal of **Gap** costs, because it is the deletion a programme manager will notice first. In 3.x a gap is an object: it sits between part of a plateau and the plateau it is meant to become, and it can be counted, assigned and tracked. In Version 4 the gap is a *relationship pattern* — something that is not yet — and the difference between the two plateaus has to be expressed by the elements themselves. That is arguably more honest (a gap has no independent existence) and it is undeniably less convenient for a migration dashboard. It is also, precisely, the shape of the thesis: the language is saying "we will model the things that exist and the links between them; the things that do not exist yet are your problem."

## 8. The Relationships

### 8.1 The inventory: eleven, in both versions

The complete relationship inventory of 3.2, counted off `ElementTypeEnum` in the exchange-format schema ✅, with the family classification from the Version 4 Pocket Guide's chapter 4 ✅ and a plain-language statement of direction and meaning. The definitions below are restated in this guide's own words; the specification's wording is behind the login and is not quoted.

| # | Relationship | Family ✅ | Direction | What it asserts |
|---|---|---|---|---|
| 1 | **Aggregation** | Structural | whole → part | The part is included in the whole, and can exist independently of it |
| 2 | **Composition** | Structural | whole → part | The part is included in the whole, and cannot exist independently of it |
| 3 | **Assignment** | Structural | behaviour ← active structure | An active structure element performs the behaviour, or another active structure element is assigned to it |
| 4 | **Realization** | Structural | concrete → abstract | The concrete element is a realization (implementation) of the more abstract one; also used for the part that realizes a composite |
| 5 | **Serving** | Dependency | provider → consumer | One element provides functionality to another: the serving relationship |
| 6 | **Access** | Dependency | behaviour → passive structure | Behaviour accesses passive structure. Carries an access type: **Access, Read, Write, ReadWrite** ✅ (schema `AccessTypeEnum`) |
| 7 | **Influence** | Dependency | influencing → influenced | One element affects the motivation of another. Carries a strength: **+, ++, −, −−, 0–10** ✅ (schema `InfluenceStrengthEnum`) |
| 8 | **Association** | Dependency | undirected | An unspecified relationship. The escape hatch — and the most abused type in the language |
| 9 | **Triggering** | Dynamic | trigger → triggered | One behaviour triggers another, or an event triggers behaviour |
| 10 | **Flow** | Dynamic | source → destination | One element transfers something (a value or information) to another |
| 11 | **Specialization** | Other | kind → superkind | One element is a kind of another; used to build taxonomies |

Plus **junctions** — AndJunction and OrJunction ✅ (schema) — which are not elements and not relationships but let several relationships of one type converge on or diverge from a point: "Junctions" is a subsection of the Version 4 relationships chapter ✅ (G265 §4.5). Plus **Grouping** and **Location**, which are elements rather than relationships but exist only to aggregate or locate ✅.

Count discipline: 11 relationship types, 4 families, 2 junction types, 2 access-carrying and 1 strength-carrying annotations in 3.2. Nothing in Version 4 changes the 11. What Version 4 changes is what a relationship can carry and, in one case, its polarity (section 8.4).

### 8.2 Derived relationships: why a model does not need every edge

Some relationships can be **inferred** from a chain of others. If a process is assigned to a component and the component is assigned to a node, the process is implicitly assigned to that node; the repository need not store the third relationship, and the model gets smaller and stays consistent. Both editions keep this machinery: G265 has a subsection "4.8 Derivation of Relationships" ✅ and 3.2's change list references the derivation rules by section number — "Improved the restrictions on derivation rules described in **Section B.3.5**" — and added "a derivation rule for grouping" ✅.

Two practical rules follow, and they are the ones that keep a repository from accumulating fiction:

- **Store what you assert; derive what follows.** A model stuffed with every derived edge becomes a model where the drawer's opinions and the tool's inferences are indistinguishable. When someone asks "who said this?", nobody can answer.
- **A derivation rule is a metamodel fact.** The fact that the Open Group can add a derivation rule for grouping in a point release tells you these are checkable rules, not conventions — which means a tool can flag models that contradict them, and most tools do not.

### 8.3 Cross-domain relationships: the traceability spine

Both editions give the cross-layer case its own chapter: the 3.1 Pocket Guide has "Chapter 11 Relationships between different layers of the language" ✅ and 4's Pocket Guide has "Chapter 10 Relationships Between Core Domains" ✅. Three families do almost all the work across a boundary:

- **Realization** — the concrete thing below realizes the abstract thing above: the application service realizes the business service, the andon board's data object realizes the business object, the plateau contains the elements that will realize the target.
- **Serving** — the thing below *provides functionality to* the thing above: the application component serves the business process, the technology service serves the application component.
- **Access** — behaviour reaches passive structure: the process reads the business object, the application function writes the data object, and the access type (Read / Write / ReadWrite) says what it does to it ✅.

A chain read in words, which is the whole point of the language:

> "Cymbal Bank's *PayNow credit-screening* **process** *(behaviour, Business domain)* is realised by an *application service* on the payment orchestrator, which is realised by *application components*; those components are served by a *technology service* provided by a *node*; the process **accesses** (Write) the *payment instruction data object* and (Read) the *screening result*; the node is the one whose failure would be reported by a **serving** chain between two *technology services*; and the whole chain sits inside a *plateau* that a *work package* intends to replace."

Every word in that sentence that is italicised is a typed node, and every relationship word is one of the eleven. That is why the sentence is queryable and a paragraph of prose is not. Read the sentence again and note how few types it needed — and how, on the day the node is decommissioned, the question "what breaks?" is a graph traversal, not a workshop.

### 8.4 What Version 4 adds and changes

**Multiplicity.** C260: "Relationships can now have multiplicity to express the constraints put on the instances of elements on their ends" ✅. This is the most consequential addition in Version 4 for anyone modelling anything with a count in it — a payment instruction that maps to many ledger entries, a screen that many operators serve, a node that hosts one and only one instance of a system software element. Before Version 4, "one-to-many" was an attribute in a tool or a sentence in a note; from Version 4 the standard's own relationship can carry it. The 4 Pocket Guide lists it as a subsection of the relationships chapter ✅ (G265 §4.6).

**The path reversal.** C260: "Aggregation from path to technology internal active structure element has been replaced by a realization from active structure element to path" ✅. Read against the 3.2 behaviour, this is a change of assertion, not of drawing: the path no longer *owns* the nodes and communication networks it passes through; those active structures *realize* the path. A model migrated mechanically will have the arrow pointing the other way, and a query that walked "what does this path aggregate?" will return nothing.

**The count is unchanged.** Eleven types before, eleven after, in the same four families ✅ (G265 §4.1–§4.4). Anyone claiming "Version 4 simplified the relationships" is comparing the *number* of relationships in a bad 3.2 model with the number in a good 4 model.

**Derivation survives.** "4.8 Derivation of Relationships" is still a subsection of the Version 4 relationships chapter ✅. The vocabulary shrank; the inference machinery did not.

## 9. The Viewpoints

### 9.1 What a viewpoint is: the mechanism, not the menu

A **viewpoint** is a defined selection of element types and relationship types, assembled to answer one stakeholder's question. A **view** is one drawing that conforms to it. The point of separating them is governance: the viewpoint is reusable and reviewable ("what does a Technology view show?"), the view is disposable ("the technology diagram in the March pack"). Both editions treat this as a mechanism with its own chapter and its own subsection: G265 has chapter 12 "Architecture Views and Viewpoints" with §12.1 Introduction, §12.2 Architecture Views and Viewpoints, §12.3 **Viewpoint Mechanism**, §12.4 Example Viewpoints ✅; the 3.1 Pocket Guide has chapter 13 with §13.1 and §13.2 "Viewpoint Mechanism" ✅.

The mechanism, as distinct from the list, is three moves:

1. **Name the concern.** A stakeholder, a question, a decision to be supported.
2. **Fix the selection.** Which element types and which relationships this viewpoint permits (and, by omission, forbids). A viewpoint is a whitelist; a view that shows an element outside it is out of conformance.
3. **Fix the rendering.** Notation, colours, layout conventions — and this is where the ArchiMate Forum's 2026 *alternative colour palette* and the *classic colour palette* come in ✅: the palettes are a viewpoint-rendering decision published by the Forum, not part of the metamodel.

Once the viewpoint is fixed, the view becomes checkable: a tool can tell whether the diagram in the committee pack contains an element type the viewpoint does not admit. That is the mechanism working. What it cannot do is check that the *concern* was the right one, or that the person who chose the viewpoint understood the question — the limit section 13 and 14 return to.

### 9.2 The catalogue, and what could be verified this pass

The Version 4 Pocket Guide's table of contents organises the example viewpoints into **four groups** ✅:

| Group | Pocket Guide section |
|---|---|
| Basic viewpoints | §12.4.1 ✅ |
| Motivation viewpoints | §12.4.2 ✅ |
| Strategy viewpoints | §12.4.3 ✅ |
| Implementation and Migration viewpoints | §12.4.4 ✅ |

The individual viewpoint names in those four groups are **not** in the public preview of G265 (the preview ends at page xii, before chapter 12), and the specification's own chapter 12 sits behind the Open Group login. This pass therefore verified the four group headings and **could not** verify the specification's own list item by item. That is recorded in section 17.2.

What can be verified is the authoritative implementation. **Archi 5.12.1**, the MIT-licensed open-source ArchiMate tool, ships a viewpoint definition file (`com.archimatetool.model/model/viewpoints.xml`, fetched 2026-12-27) whose root element declares `version="3.0"` and which defines **25 viewpoints**, each as a whitelist of permitted element types ✅. Counted from that file:

**25 viewpoints:** Organization, Business Process Cooperation, Product, Application Cooperation, Application Structure, Application Usage, Implementation and Deployment, Technology, Technology Usage, Information Structure, Service Realization, Physical, Stakeholder, Goal Realization, Requirements Realization, Motivation, Strategy, Capability Map, Value Stream, Outcome Realization, Resource Map, Project, Migration, Implementation and Migration, Layered ✅.

Three honest observations about that list:

- It is a **tool's file**, not the specification. The ArchiMate standard's example viewpoints are the source the file implements, but the two cannot be checked line by line from outside the login, and this guide does not claim they are identical.
- The file's concepts include **BusinessCollaboration, BusinessInteraction, Contract, Representation, BusinessRole** — all removed or replaced in Version 4 ✅. So Archi, in December 2026, still encodes a **pre-Version-4** viewpoint whitelist; the same is true of the tool itself, whose download page states "This version of Archi supports the ArchiMate® 3.2 specification" (Archi 5.12.1, 10 December 2026) ✅. That is the tool lag, in a file.
- **25 is a menu, not a mandate.** A bank that adopts all 25 has adopted 25 review committees' worth of disagreement.

### 9.3 A practical short-list for a bank

Nine views built from **nine** of the above viewpoints, chosen so that each answers exactly one question for one audience. This short-list is this guide's recommendation, derived from the four verified group headings and the verified names; it is not a quotation from the standard.

| Viewpoint (name as in the verified list ✅) | The one question it answers | Audience | Rebuilt when |
|---|---|---|---|
| **Motivation** | Why are we doing this, and what does success mean? | ELT, regulators, internal audit | The driver, goal or requirement changes |
| **Goal Realization** | Which goals does this capability or course of action serve? | Head of Payments, change sponsor | A goal is added or a capability's contribution changes |
| **Capability Map** | What can the bank do in this domain? | Business architecture, operations | Quarterly, or on a capability retirement |
| **Value Stream** | What does the customer experience, end to end? | Product, retail operations | When the process changes the customer sees changes |
| **Business Process Cooperation** | Which actors and roles cooperate in this process? | Process owner, operations, risk | Process change; role change |
| **Application Cooperation** | Which applications exchange what with which, and through what interface? | Solution architects, integration team | Interface or integration change |
| **Application Usage** | Which application serves this business process, and which data does it touch? | Change board, solution architects | A dependency is added (the highest-value view for impact analysis) |
| **Technology** | Which nodes, networks and interfaces carry the estate? | Infrastructure, data-centre team, resilience | Infrastructure change; site or DR change |
| **Implementation and Migration** | Which work packages deliver which plateaus, and when? | Programme office, PMO, ELT | Every programme gate |

Two rules for using the table, both learned by failure:

- **A view that answers two questions answers neither in the meeting.** If the goal map and the migration plan share a canvas, the reader takes away the layout, not the dependency.
- **The question is the interface.** When a reader asks "can you also show the applications on the goal view?", the right answer is a *second* view built from a *different* viewpoint, not more boxes on the first. A view is cheap; a viewpoint is a contract.

## 10. The Exchange Format and the Tools

### 10.1 The exchange format: what it is, verified

The **ArchiMate Model Exchange File Format** is a separate Open Group Standard, not a chapter of the specification. It exists so that a model can leave one tool and arrive in another "while retaining information describing the model in the file and how it is structured, such as a list of model elements and relationships." The standard, quoted from its own Library page, "focuses on the packaging and transport of ArchiMate models" ✅.

| Document | Title | ISBN | Published | Pages | Notes |
|---|---|---|---|---|---|
| **C154** | ArchiMate Model Exchange File Format (for ArchiMate Version 2.1) | — | — | — | ✅ listed as a related product on `c174` |
| **C174** | ArchiMate Model Exchange File Format for the ArchiMate Modeling Language, **Version 3.0** | 1-937218-89-8 | **26 May 2017** | 33 | For ArchiMate **Version 3** models ✅; three schema definition deliverables **C174A** (Model Exchange), **C174B** (View Exchange), **C174C** (Diagram Exchange), plus a ZIP of XSD schemas and examples ✅ |
| **C19C** | ArchiMate Model Exchange File Format for the ArchiMate Modeling Language, **Version 3.1** | 1-947754-39-3 | **15 Nov 2019** | 39 | "This version of the format is aligned to the ArchiMate 3.1 Specification" ✅ |

Both C174 and C19C are Adopted ✅ and both are downloadable as free PDFs (with the XSD zip) ✅ — which is unusual in this standard's family and important: **the type system of ArchiMate is the publicly checkable part of the standard.** The prose specification is gated; the schema that enumerates every element and relationship type is free.

The implementor resource site is explicitly versioned: `opengroup.org/xsd/archimate/` is titled **"ArchiMate® Model Exchange File Format for the ArchiMate 3.1/3.2 Modeling Language"**, is stamped **"Last updated 15 November 2019"**, and serves `3.1/archimate3_Model.xsd`, `archimate3_View.xsd`, `archimate3_Diagram.xsd` plus an examples directory ✅ (fetched 2026-12-27).

Two facts that follow, and that a change board needs:

1. **There is no Version 4 exchange format.** As of 2026-12-27 the Library's ArchiMate family lists no exchange-format document newer than C19C (whose "related products" show only C174 and the guide G204) ✅, and the implementor site still describes the format for 3.1/3.2 ✅. The Library's **ArchiMate Models** category — 12 items of contributed models — states that it holds models "in The Open Group Exchange File Format, **Version 3**" ✅. So a v4 model has three shapes: the tool's native format, a proprietary export, or a v3 exchange file that cannot express multiplicity or the new generic element types. **The lag is not only in certification and in tools; it is in the interchange format.**
2. **The exchange format's last two versions track the specification by about two years.** 3.0 format → 26 May 2017 (spec 3.0.1: 9 Aug 2017). 3.1 format → 15 Nov 2019 (spec 3.1: 5 Nov 2019 — ten days apart). Then 3.2's format was never issued: the implementor site simply widened the 3.1 schema's label to "3.1/3.2". If that is the pattern, a v4 exchange format is neither imminent nor an exception when it is late.

### 10.2 What the format means for portability

**What is genuinely portable.** Elements, their types, their names and attributes; relationships with their types, directions, access types and influence strengths; and (through the View and Diagram schemas) the viewpoints and the diagram layout. That is more than most standards promise, and the exchange format has done real work: the eighteen years of Archi's file compatibility, and the Open Group's own model library, both rest on it ✅.

**What is not.** Anything the receiving tool does not implement; the semantics of custom attributes and profiles; derived relationships a tool computed but the exporter did not write; and — after 27 April 2026 — the two shapes Version 4 introduced, because no v4 exchange schema exists to carry them. A bank planning a repository consolidation should budget for the round trip, not the export.

### 10.3 The tools, and what each is good at

The [enterprise architecture guide](enterprise_architecture_guide.md) section 4.4 owns the repository's tools table; this is fitness-for-purpose, not a market list. One licence was checked at source this pass; the rest are described and flagged.

| Tool | Licence, as verified | What it is good at | The honest caveat |
|---|---|---|---|
| **Archi** | **MIT** — verified in the repository `archimatetool/archi`'s `License.txt` via the GitHub API, copyright "2013–2027 Phillip Beauvoir, Jean-Baptiste Sarrodie, The Open Group" ✅. Latest release tag `release_5.12.1`; the download page says "Archi 5.12.1, December 10 2026 … supports the ArchiMate® 3.2 specification" ✅ | The fastest route from nothing to a conformant model; implements the exchange format; its viewpoint file is the reference for the 25-viewpoint list in section 9.2 ✅; the natural tool for a bank's first capability map | **Still on 3.2 in December 2026**, eight months after Version 4 ✅; and its viewpoint whitelists still name removed element types ✅ |
| **Sparx Enterprise Architect** | Commercial ⚠ (no licence checked this pass) | A repository *and* a modelling suite; strong when the bank also models UML/SysML/BPMN; scripting and document generation | The ArchiMate profile is one of many, so a modeller can violate the metamodel without noticing |
| **BIZZdesign** | Commercial ⚠ | The suite built around ArchiMate as its native language; strongest on the "viewpoints per audience" mechanism and on connecting models | Cost and lock-in; the licence is per-seat and the repository is theirs |
| **iServer / Orbus** | Commercial ⚠ | Process and capability governance around the model, with workflow and approval attached — the governance half ArchiMate does not supply | The repository is the product; the metamodel is a guest |
| **Diagramming tools (draw.io-class)** | ⚠ | A picture fast, and the ArchiMate shape libraries exist | **There is no metamodel underneath.** A diagramming tool will let you connect a data object to a process with a triggering relationship. It is a view with no repository behind it — see section 13.7 |

If a bank adopts exactly one thing from this section, it should be the sentence in the Archi row: the market's leading free tool is, on its own download page, still a 3.2 tool. Plan the 2027 runway around that, not around a vendor's forward-deployment promise.

## 11. What Changed in Version 4, and What Migration Costs

### 11.1 The change list, verbatim from the publisher

C260's public page lists "the main changes between Version 3.2 and Version 4" ✅, with the caveat that "various other minor improvements in definitions, explanations, and examples have been made". Quoted:

> - Business interaction, application interaction, technology interaction, constraint, contract, gap, and representation have been removed
> - Behavior elements have been merged across layers, leading to a single set of service, process, function, and event
> - Implementation event has been replaced by the now generic event element
> - Business, application and technology collaborations have been merged into a single collaboration element
> - Business role has been replaced by a generic role element to which any internal active structure element can be assigned
> - The depiction of the language has been updated and is no longer a matrix combining aspects and layers, but a concentric layered hexagon diagram
> - The term *layer* has been replaced by the more generic term *domain*
> - The "Generic Metamodel" chapter has been replaced by a chapter describing all the previously mentioned generic elements; see Chapter 4, Common Domain
> - Path is now a part of the Common Domain
> - Aggregation from path to technology internal active structure element has been replaced by a realization from active structure element to path
> - Relationships can now have multiplicity to express the constraints put on the instances of elements on their ends

Eleven bullets. Seven removed elements; four element types collapsed into a common set of behaviour; one element replaced; one collaboration merged from three; one role generalised; one chapter replaced; one element moved; one relationship reversed; one new capability; one term renamed; one picture redrawn.

### 11.2 What breaks in a bank's existing 3.2 models, one change at a time

| Change | What a 3.2 model that uses it looks like | What happens on a strict migration |
|---|---|---|
| **Business / application / technology interaction removed** | Common in process models: the "customer and bank cooperate" box, the "two applications interchange" box | The element type disappears. The modeller must choose between a **collaboration** (active structure) and a **process** (behaviour). An interaction was often doing both jobs at once, which is exactly why it was removable — and why its removal produces a design argument in every model file |
| **Constraint removed** | A box labelled with a jurisdiction or a regulation, linked to a requirement, a goal or a process | Must become a requirement, a principle, an assessment, or prose. The restriction-vs-goal distinction is lost; see §5.2 |
| **Contract removed** | A box between a provider and a consumer, typically in product or outsourcing models | Must become a business object or a data object, or prose. Outsourcing models — a bank's most audit-relevant kind — lose their named artefact |
| **Representation removed** | A box representing the document form of a business object (a statement, a passbook, a form) | Must become an artifact or a business object |
| **Gap removed** | A pink box between two plateaus in every migration view | The gap becomes a relationship-phrased assertion; migration dashboards that counted gaps lose their counter |
| **ImplementationEvent → generic Event** | Implementation and Migration views with event boxes | Type label changes; the element survives. Cheap |
| **Behaviour merged across layers** | BusinessProcess, ApplicationProcess, TechnologyProcess; BusinessFunction, ApplicationFunction, TechnologyFunction; the four services; the four events | **Every one of these element types is re-typed, not removed.** An export that groups by type name breaks; a saved query that filters `BusinessProcess` returns nothing; a colour scheme keyed on type now has three domains sharing one type |
| **Collaborations merged** | Three collaboration types | Same shape as the behaviour merge: re-typed, three domains' worth of whitelists now point at one type |
| **BusinessRole → generic Role** | Roles everywhere | Label change plus a semantic gain: a role can now be assigned to any internal active structure element ✅ |
| **Layer → domain** | Folder names, report headings, saved filters, training slides, job descriptions, the phrase "business layer" | The most superficial change and the most pervasive. Every artefact that says "layer" is now using superseded vocabulary |
| **Path: aggregation → realization** | The path aggregating the nodes and networks it passes | The arrow flips. A query that walked "what does this path aggregate?" returns nothing; an impact analysis that climbed from node to path cannot |
| **Multiplicity available** | Nothing breaks | New: a relationship may now carry the cardinality of its ends ✅ |
| **Hexagon instead of matrix** | The poster on the wall | Training material, induction decks, certification syllabi, and the shape of the diagram every new joiner is taught |

The pattern to notice: **most of the migration cost is re-typing, not re-drawing.** Nine of the eleven bullets that touch a model change *what a box is called in the tool*, and only four delete a box outright.

### 11.3 What a tool vendor has to do

Read the list above as a work item for a vendor, because the tool lag is a product of it:

1. **Remap 60 element types to 42.** The mappings are mostly many-to-one (three interactions → none; three collaborations → one; twelve scoped processes/functions/events/services → four), so every import from a 3.2 file needs a decision record, not just a table.
2. **Add multiplicity** to the relationship model — a schema change, not a checkbox.
3. **Flip the path relationship** and migrate existing files accordingly.
4. **Rewrite the viewpoint whitelists** for the merged types (the file in section 9.2 names BusinessCollaboration, BusinessInteraction, Contract, Representation and BusinessRole — all now invalid ✅).
5. **Decide what to do about exchange.** There is no v4 exchange schema ✅, so the vendor must either extend the 3.1 namespace (and become silently incompatible with everyone else) or wait. A vendor that ships "4 support" in 2026 is shipping a native format and calling it portability.
6. **Redraw the framework** as the hexagon, and re-issue every help page that references chapters by the 3.2 numbering (the Generic Metamodel chapter is now chapter 4, Common Domain ✅).

Archi's own version history is the reference implementation of that list, and in December 2026 Archi is at item zero: still on 3.2 ✅.

### 11.4 What the certification lag means for hiring

Section 3.3 established the position: the certification programme's latest version covers **3.2** ✅, and the 3.2 precedent suggests about a year from specification to conformance requirements. Three consequences for a hiring manager in 2027:

- **"ArchiMate 4 certified" is not a credential that can exist yet** (as at 2026-12-27). A CV claiming it is either ahead of the programme or using the wrong word.
- **A Foundation or Practitioner certificate is evidence of 3.2 vocabulary.** That is still 36 of the 42 element types' worth of useful knowledge, and it is where the tool support is.
- **Ask the version question in the interview**, not in the job description: "which version did you model in, and have you read C260's change list?" separates a practitioner from a certificate.

### 11.5 What the Open Group has published about migration

Two documents, and neither is a migration guide:

- **W262, "The Motivation for Changes in the ArchiMate 4 Specification"** (Lankhorst and Sarrodie, 27 Apr 2026, 22 pages, free PDF behind an account registration) ✅ — the *why*. Not readable in this pass ⚠ (section 17.2).
- **U262, "Errata 1 for the ArchiMate 4 Specification"** (21 Dec 2026, 11 pages) ✅ — the corrections.

No Open Group migration guide, mapping spreadsheet or "moving from 3.2 to 4" document was located in the Library's ArchiMate family this pass. This guide therefore **invents no migration guidance**; sections 11.2 and 11.3 are its own analysis of the published change list, and the only remedy it recommends is the one it can support: know which of your element types are in C260's bullet list before a vendor tells you your model migrated cleanly.

### 11.6 What an architect should do in 2027

The guide does not declare a correct option, because the right answer depends on facts only the reader's institution has. What it can do is state the conditions under which each option is defensible.

**Stay on 3.2, deliberately, while these hold:**
- the tooling in use does not yet write v4 models (December 2026: the leading free tool does not ✅);
- there is no v4 exchange format to move models between two tools or two suppliers ✅;
- the certification programme, the conformance requirements and the trainer community are on 3.2 ✅;
- your models are used for impact analysis and somebody would be misled by a half-migrated repository.

**Move to 4 first, deliberately, when:**
- you are starting a **new** repository or a new domain with no 3.2 inheritance, where the typing cost of 4 is paid at once and the vocabulary is never wrong;
- you need **multiplicity** to express a fact the business keeps raising (one instruction, many ledger entries);
- you are modelling something where the deleted element types were the problem rather than the solution — a model that was drowning in nominal contracts, constraints and representations.

**Either way, do three things in 2027 that cost nothing and cannot be wrong:**
1. **Write the version on the model.** Every model's header should state which specification version it conforms to. A repository that does not know which version a file is, is a repository that cannot be migrated.
2. **Stop using "layer".** Say domain from now on, even in 3.2 models — the word survives the change and the habit costs nothing.
3. **Read C260's change list yourself and mark your own models against it.** It is eleven bullets on a public page, and it is the whole of section 11.2 above. Nothing in it is a secret a vendor needs to interpret for you.

## 12. ArchiMate and the Neighbours

### 12.1 What each answers that ArchiMate does not

| Language / framework | The question it answers that ArchiMate cannot | Relationship to ArchiMate |
|---|---|---|
| **TOGAF** | *How* do we do architecture — phases, governance, deliverables, the ADM? | Complementary. The repository's [TOGAF guide](togaf_guide.md) **section 9** owns the comparison and the ADM-phase-to-viewpoint mapping; not repeated here |
| **BPMN** | *Exactly* how does this process flow, with gateways, events, timers, exceptions and the role that performs each step? | BPMN is executable-ish process semantics; ArchiMate's process is a box with behaviour. Model the process in BPMN, reference it from the ArchiMate application-usage view |
| **UML** | How is this system structured in classes, objects, sequences, state machines? | UML is design; ArchiMate is the whole-estate map. They meet at the component/interface boundary |
| **SysML** | How do the requirements, blocks, ports, and physical behaviour of a *system* relate? | SysML is systems engineering; stronger than ArchiMate on parametric and requirement traceability inside one system |
| **C4** | What does a software architect draw on a whiteboard for a developer: context, containers, components, code? | C4 is a diagramming convention with four zoom levels, not a metamodel. It has no typed relationships and no repository |
| **Zachman** | What *kinds* of architecture artefact exist, across what/where/who/when/why/how? | Zachman is a taxonomy. It classifies; ArchiMate types. The repository's [EA guide](enterprise_architecture_guide.md) section 4.4 places both |
| **Cloud-provider icon sets** (AWS/Azure/GCP architecture icons) | What does *this provider's* service catalogue offer, and what is deployed to it? | Icon sets are brand vocabularies with no metamodel. A cloud diagram is a view whose types belong to one vendor |
| **BIAN** | What are the *standard service domains, business objects and service operations of a bank*? | BIAN is a reference model for one industry; the repository's [BIAN guide](bian_standard_guide.md) owns it and the BIAN + TOGAF + ArchiMate adoption pattern. ArchiMate gives BIAN a notation; BIAN gives ArchiMate a content row |

### 12.2 A language is not a method, and the discipline comes from elsewhere

Two statements worth printing on the wall of an architecture practice, because both are routinely denied:

**A language is not a method.** ArchiMate tells you what a *capability* is and which relationships may connect it to a *goal*. It does not tell you which capabilities to model, who approves a capability definition, whether a capability must map to a budget line, or what happens when two teams disagree about the boundary of "payments". Those are the method's questions, and if the bank has no answer, the answer on offer will be *the loudest modeller wins*.

**ArchiMate's discipline comes from governance, not notation.** The notation supplies checkability: a tool can tell you a data object is not a valid target of a triggering relationship. It cannot tell you that the model is stale, that the owner left the bank, that the diagram in the audit pack was exported six months ago, or that the relationship was drawn by someone who was told to make the boxes connect. All four are governance properties. Section 13 is entirely about them, and it is the section that determines whether the rest of this guide was worth writing.

With that established, the tools-and-frameworks picture in the repository is coherent: the [EA guide](enterprise_architecture_guide.md) section 4.4 places ArchiMate in the landscape, [TOGAF](togaf_guide.md) section 9 provides the method, [BIAN](bian_standard_guide.md) provides the banking content, and this guide provides the language underneath them.

## 13. Practice: A Model that Survives an Audit

Seven rules. Each is stated as a rule, then the anti-pattern that the rule exists to prevent.

### 13.1 Name the elements so the query can find them

**Rule:** one naming convention per element type, enforced by the tool if it can: `<Domain>.<Capability>.<Element>` for capabilities and processes, a registry key for applications and nodes, and never a sentence in a name field. Names are the query surface; if a node is called "the mainframe (old one, ask Dave)", no query will ever find it.

**Anti-pattern:** *the meeting-room name.* Element names that only make sense to the people who were in the room where the model was drawn. Six months later the model is not wrong — it is unreadable, which is the same thing.

### 13.2 One viewpoint per audience, chosen before the drawing

**Rule:** pick the viewpoint from the concern, as in section 9.3, and record which viewpoint each view conforms to. When a view is requested by a committee, the first question is "which question is this answering?", and the answer names a viewpoint or the request is refused.

**Anti-pattern:** *the universal view.* One diagram that is meant to satisfy the regulator, the change board and the infrastructure team, and therefore satisfies none. It is usually large, and usually described as "the overview".

### 13.3 Refuse the 400-box poster

**Rule:** set a size ceiling per view — a view over some thirty elements is a map, not an argument — and split by viewpoint, not by zoom. A poster with four hundred boxes has lost the relationships to the layout: the eye reads adjacency, and adjacency is not a relationship type.

**Anti-pattern:** *the poster as deliverable.* Printed at A0 for a committee, photograph taken, file never opened again. The measure of success was the print, not the question.

### 13.4 Count elements per domain as a health metric

**Rule:** report the counts every quarter, next to the counts from the quarter before: elements per domain, relationships per element, and — most revealing — **orphan count** (elements with no relationships) and **stale count** (elements with no change and no review in N months). A domain whose element count doubles in a quarter is being modelled by someone new; a domain whose element count has not changed in four quarters is either stable or abandoned, and the review date tells you which.

**Anti-pattern:** *counting the models instead of the elements.* "We have 140 artefacts" is not a fact about the architecture; it is a fact about the file system. Section 16 does this arithmetic properly for one payment service.

### 13.5 Make the cross-domain relationships the spine

**Rule:** for every business process on the short-list, there must be a path of typed relationships from a **business service** through a **realization** to an **application service**, through **serving**, to a **technology service** and a **node**, with the **access** relationships to the data objects carried along it. That chain (section 8.3) is what makes "if this fails, what breaks?" answerable. Every break in the chain is a place where the impact question will return "we think so, but".

**Anti-pattern:** *the three disconnected layers.* A beautiful business model, a beautiful application model, a beautiful infrastructure model, in three files, with no relationship crossing the boundaries. Each is internally consistent; together they answer nothing. It is the most common failure in the field and the least visible, because the pictures look excellent.

### 13.6 Own it, review it, change it under control

**Rule:** every model has a named owner (a role, not a person's name), a review cadence tied to the thing's rate of change (monthly for a live payment flow, annually for the customer master), and a change control path: proposed → reviewed by the owner → merged, with the date on the model. And the one question that reveals whether this exists: *who decided this relationship?* — answerable from the model's history, or the governance is a document, not a practice.

**Anti-pattern:** *the orphan model.* Built once in a project, cited in one business case, owner left, file still openable, still believed. A model nobody owns decays in place and is quoted long after it stopped being true. This is the anti-pattern that makes "a model that is not maintained is worse than no model" true, and it is why the [Togaf bypass guide](why_tech_bypasses_togaf_guide.md) exists in this repository at all: technology teams route around governance that cannot answer.

### 13.7 Know the difference between a diagram and a repository

**Rule:** a diagram is one view of a model; a repository is the set of elements and relationships that views are generated from. The test is simple: **if you change an element's name, does the change appear in every view that shows it?** If yes, you have a repository. If no, you have drawings that will disagree within a quarter, and the disagreement will be discovered by an auditor.

**Anti-pattern:** *the exported picture as the single source of truth.* A PDF in a document store, dated, believed, and unfalsifiable. It cannot be queried, cannot be diffed, cannot be reviewed by anyone who was not shown it, and its staleness is invisible. The repository the Open Group's own phrasing points at — "the architecture repository holds ArchiMate models as the authoritative representation" (as [togaf_guide.md](togaf_guide.md) section 9 puts it) — is the opposite of the picture, and the picture is what most banks actually keep.

### 13.8 The one-paragraph version

If a reader remembers one thing from section 13, it is that **the repository is the deliverable and the diagram is a projection of it**. Everything else — naming, viewpoints, size ceilings, counts, the spine, ownership — is a way of making the repository worth querying. A bank that draws beautiful pictures and cannot answer "what breaks if the node goes down" has spent the money and bought the poster.

## 14. The Criticism

The case a practitioner makes, stated as its own strongest advocate would state it. Each point is real, and several are fatal to someone's programme.

### 14.1 The language does not stop you drawing anything

ArchiMate has rules, and no one enforces them. A modeller can connect a data object to a process with a triggering relationship and the tool will draw it. Every tool allows this; the metamodel forbids it; the visual difference between a conformant and a non-conformant diagram is one arrowhead, which no committee will notice. The result is that "an ArchiMate model" in most banks means "a diagram in ArchiMate colours", and the typed-relationship value proposition — the whole thesis of this guide — never starts.

The counterpoint, offered honestly: enforcement exists and is cheap. The flagship open-source tool ships a validation component whose source tree includes a **`ViewpointChecker`** and a validation module called Hammer ✅ (verified in the `archimatetool/archi` repository tree, fetched 2026-12-27). The gap between "the language is a schema" and "the language is a schema nobody validates" is a governance decision, not a language defect — but the criticism stands as a description of how the language is actually used.

### 14.2 It has no method, and none is implied

Section 2.4 argued this is a design decision. The practitioner says it is an abdication. A bank that adopts ArchiMate has adopted a vocabulary and a diagram standard and has bought nothing about *what* to model, *when*, *who approves*, or *what makes a model finished*. Two banks, both fully ArchiMate-conformant, can have one useful repository and one expensive picture gallery, and the standard has no opinion about which. Read against the [TOGAF guide](togaf_guide.md), this is why the two were always sold together: ArchiMate without a method makes prettier pictures than it makes decisions.

The counterpoint: a notation that carried a method would be unsellable to the half of the market that already has one (TOGAF, SAFe, an internal SDLC). Standardisation on the interchangeable part is not abdication; it is the only way a language gets adopted by banks that disagree about everything else.

### 14.3 The 3.0 expansion made the catalogue bigger without making models truer

Version 3.0 added the Strategy elements (capability, resource, outcome ✅ from C179) and Motivation elements; 3.1 added exactly one (value stream ✅). A capability map is a pleasant artefact, and it is the single most-faked diagram in enterprise architecture: a rectangle per capability, no relationships, no measurable property, no link to money. The expansion gave the decoration school a new row of colours to draw in, and the models did not get truer.

This criticism is the one Version 4 partially concedes. A version that deletes seven elements and merges thirteen types into four is a standards body saying the language had grown faster than the models. The counterpoint is that the 3.0 addition of **Strategy** was also the only way the language could express a value stream or a capability at all — and that a bank mapping BIAN service domains to capabilities (see the [BIAN guide](bian_standard_guide.md)) genuinely needed those types. Both things are true: the elements were necessary and their use was mostly cosmetic. Version 4's answer was to keep the elements and delete the noise around them.

### 14.4 Viewpoint proliferation

Twenty-five example viewpoints in the implementation (section 9.2 ✅), each with its own whitelist, its own layout conventions, its own palette decision. In practice this produces either one view per committee (each a negotiation) or the universal poster (section 13.3). The mechanism is sound and the economics are bad: every viewpoint is a contract with an audience, and an architecture practice with twenty-five audiences has twenty-five contracts and no capacity to honour them.

The counterpoint: the menu exists so that a bank can choose six. Section 9.3 argues the short-list is the product, and that the standard's job is to make the whitelists explicit so the six can be enforced. This is the same pattern as a programming language's standard library: nobody is expected to use all of it.

### 14.5 The ambiguity of association

**Association** is one of the eleven relationships ✅ and it asserts nothing beyond "these are related". In practice it becomes the default for three different things: a relationship nobody could classify, a relationship whose real type was inconvenient, and a note rendered as a line. In the one place where the language is weakest — expressing a hand-off that is not quite serving, not quite flow — the escape hatch is available and it destroys the queryability that justified the language.

The counterpoint is that the other ten exist precisely so association is not needed, and that a review which asks "why is this not serving, realization or access?" is a five-minute review that improves the model every time. The standard can provide the taxonomy; it cannot make a modeller choose.

### 14.6 The certification lag after Version 4

Section 3.3: the programme covers 3.2 ✅, the syllabus is the 3.2 conformance requirements ✅, the trainer credential is "ArchiMate Essentials 3.2" ✅, and the specification the bank should be modelling in has been 4 since 27 April 2026. A market that trains 3.2 and models 4 produces people who are certified in vocabulary the tool does not yet implement either.

The counterpoint: the lag is a feature of any examination programme, the delta is a change list of eleven bullets (section 11.1) that fits on one page, and a competent practitioner reads it. The 3.2 precedent gives an expected interval of about a year, so a 4 conformance document in 2027 would be on schedule, not a scandal.

### 14.7 The cost of a repository nobody queries

A repository is a product with a licence, an owner, a backup regime, and a licence renewal. If the only thing that ever reads it is a human looking at an exported picture, then a folder of pictures would have done, and the licence is a cost with a story attached. This is the criticism that survives every counterpoint best, because it is arithmetic: a repository exists to be queried, and the queries arrive only when the organisation has committed to answer impact questions from it.

The counterpoint is the thesis: the moment somebody asks "if this fails, what breaks?" the folder of pictures cannot answer and the repository can, and that moment is the reason a bank funds any of it. Neither side wins on the general case; the question is whether the moment ever arrives, and that is decided by governance, not by standards.

### 14.8 The architecture theatre indictment

The strongest form of the criticism, and the one to take to the next committee: the enterprise architecture function produces documents that nobody in a decision uses, and ArchiMate is the costume of a theatre in which the play has no audience. The models are demanded by a governance process, produced to satisfy it, filed, and never read by a person who then changed a decision. On that account, learning the language better is like learning to declaim more beautifully.

The counterpoint, offered without certainty, because the guide has no data on which bank reads which model: the indictment is a statement about a **function**'s position, not about a **notation**'s quality. A notation can be perfectly adequate and its use theatrical. The remedy for theatre is to tie the model to a decision — a change approval, a resilience test, a decommissioning sign-off — which is section 13's subject. If the model is not in the path of any decision, nothing said about element types will save it.

### 14.9 What the criticism adds up to

Nine criticisms, and they point somewhere specific: **ArchiMate's failures are governance failures with a notation attached.** The elements were removed in Version 4 because the language had grown types whose use was ceremonial; the viewpoints proliferate because nobody chose; association is abused because reviews allow it; repositories are unread because nothing queries them; certifications lag because the market needed a credential before the standard needed a version. A reader who concludes "therefore the notation is worthless" has drawn the wrong inference — the notation is cheap, available, and correctable. A reader who concludes "therefore adopt ArchiMate" has drawn an even worse inference, because the notation is the part that arrives for free and the rest is the work.

## 15. The Case Against the Thesis

This section exists because the thesis of this guide is not a fact, and a reader should have the strongest available case against it.

**The thesis under test:** the value of ArchiMate is the constraint, because a fixed set of element and relationship types is what makes a model checkable, queryable, and able to answer an impact question.

**Objection 1 — the constraint is not what makes ArchiMate valuable to the people who use it.** The evidence that it is valuable is adoption, and adoption in banks is for **communication**, not query. A shared vocabulary lets a business architect, an application architect and an infrastructure architect point at the same rectangle and mean the same thing in a PowerPoint. That works with element types and relationship *shapes*; the direction of an arrow is rarely the point. On this account Version 4's cut of 18 element types' worth of distinctiveness ✅ is a straightforward improvement in the thing that actually earns the standard its use, and the thesis has mistaken a side effect for the cause.

**Objection 2 — the impact question is already answered by systems that are better than the model.** "If this fails, what breaks?" is the question a bank answers from a **CMDB**, a dependency/APM capability, a service map, a mainframe workload graph, or a lineage tool — systems of record fed by automation, with a freshness an architecture repository will never have. An ArchiMate repository that answers the same question answers it from a model last touched in a workshop, and a stale answer is worse than no answer because it is believed. If the query matters, the bank builds the instrument; the ArchiMate model is then a *documentation* of the instrument, valued for its readability, not its traversability.

**Objection 3 — the constraint did not prevent the failures that the thesis blames on its absence.** Nine criticisms in section 14, every one of them about a good language badly used. If constraint were the value, conformant models would be good models; in the field they are frequently not, because the constraint operates on the **shape** of the assertion and not on its **truth or relevance**. A perfectly typed relationship between two elements somebody made up is a perfectly typed relationship.

**Objection 4 — the cost is exactly what the thesis understates.** Section 13 lists seven rules; obeying them is a governance programme with a headcount. A bank that cannot staff an owner-per-model, a quarterly count and a change control path has one honest option: draw pictures. "Decoration" is what a competent person does when given a notation and no governance budget, and the thesis's rebuke is then an admonishment of the under-resourced rather than the inaccurate.

**Objection 5 — the 3.0 experience.** The 3.0 expansion added Motivation and Strategy and made the language *bigger*; models did not get truer ✅ (section 14.3). The 4.0 contraction is therefore evidence that the standards body can learn, not evidence that the constraint was the source of value — the cutting is housekeeping, and housekeeping produces the same models with fewer labels.

**What the objections do not overturn.** Three facts survive all five objections, and they are why this guide keeps the thesis: (a) the types and the relationships are the only part of an ArchiMate deliverable a machine can check, and everything else is prose; (b) Version 4 spent its change budget entirely on the type system — 60→42 element types, re-typed behaviour, a reversed relationship, multiplicity added ✅ — rather than on colours, palettes or documentation, which is not what a standards body does if the type system is not the product; (c) a model built with typed relationships answers a specific class of question in an hour that a folder of pictures answers never. The reader should hold the thesis at the strength the evidence supports: **the constraint is necessary and not sufficient, and it is the only part that a bank can buy without also buying a consulting programme.**

## 16. A Cymbal Bank Worked Example

*Every number in this section is illustrative: invented for the arithmetic and labelled as such. No real bank, vendor or person is named.*

**The subject.** Cymbal Bank, Singapore-incorporated, runs an outbound instant credit transfer service (`Instant Transfer`). This is the model a solution architect would build for a change board asking: *"we are replacing the settlement adapter; what breaks, and what must we re-model?"*

### 16.1 The model in 3.2 vocabulary — 56 elements

| Domain | Count | Composition of the count |
|---|---|---|
| **Motivation** | **6** | 1 Stakeholder (Head of Retail Payments), 1 Driver (24×7 instant settlement expectation), 1 Goal (99.5% of transfers under 10 seconds), 2 Requirements (scheme cutoff compliance; sanction-screening before settlement), 1 Constraint (instruction data must not leave the national jurisdiction) |
| **Strategy** | **5** | 1 Resource (core banking platform), 2 Capabilities (Instant Payment Execution; Payment Fraud Screening), 1 Value Stream (peer-to-peer transfer), 1 Course of Action (move settlement to the real-time adapter) |
| **Business** | **12** | 1 Business Actor (customer), 2 Business Roles (payer, payee), 3 Business Processes (initiate, screen, post), 1 Business Function (payment operations), 1 Business Service (instant credit transfer), 1 Business Object (payment instruction), 1 Business Collaboration (bank and national switch), 1 Business Interaction (customer-initiated transfer), 1 Business Event (instruction submitted) |
| **Application** | **12** | 4 Application Components (channel app, payment orchestrator, core ledger, fraud engine), 3 Application Services, 2 Application Interfaces (scheme gateway; ledger API), 3 Data Objects (payment instruction, ledger entry, screening result) |
| **Technology** | **14** | 3 Nodes (application cluster, database cluster, scheme gateway host), 2 Devices (HSM, mainframe), 2 System Software (application server, database), 3 Technology Services, 1 Communication Network, 1 Path (the two circuits to the national switch), 1 Artifact (deployable), 1 Technology Interaction (HSM and gateway cooperating) |
| **Implementation & Migration** | **7** | 2 Work Packages (adapter build; DR cutover), 2 Deliverables, 1 Plateau (target state Q3), 1 Gap (baseline → target), 1 Implementation Event |
| **Total** | **56** | |

Arithmetic: 6 + 5 + 12 + 12 + 14 + 7 = **56** ✅ (the domain subtotals are the sums of the listed items; the total is the sum of the subtotals).

### 16.2 The relationships — 74

| Relationship | Count | Where the count comes from |
|---|---|---|
| Assignment | 9 | 6 behaviour elements assigned to structure + 3 role assignments |
| Realization | 12 | application services → business service, services → services across domains, capabilities → value-stream steps, deliverables → plateaus |
| Serving | 14 | the cross-domain spine: process ← application service, component ← technology service, node ← component |
| Access | 8 | 5 Read, 2 Write, 1 ReadWrite on the three data objects |
| Composition | 7 | components in nodes, system software in devices, artifacts in components |
| Aggregation | 3 | path → 2 active structure elements; node → 1 system software |
| Triggering | 5 | business event → process, and four within-application |
| Flow | 4 | value stream steps; instruction → orchestrator |
| Association | 6 | the six the modeller could not classify — recorded here to be honest about it |
| Influence | 4 | driver on goal, two requirements on goal, constraint on course of action |
| Specialization | 2 | two capability kinds |
| **Total** | **74** | 9+12+14+8+7+3+5+4+6+4+2 = **74** |

Fifteen relationships per element (56 elements, 74 relationships): the ratios elsewhere in section 13 are the point of this — one element with zero relationships would have shown as an orphan, and there are none in this tally.

### 16.3 The six questions this model can answer, and the one it cannot

Answerable from the repository, by query: which technology services serve the payment orchestrator; which data objects the process writes (Access, Write); which work packages touch the target plateau; which requirements the goal is influenced by; which node a component is composed in; what the path aggregates (3.2 semantics).

Not answerable: **how many payment instructions per second the orchestrator handles.** That is a capacity fact and it belongs in a monitoring system. The model says what depends on what; it does not say how much.

### 16.4 The Version 4 arithmetic on this model

Applying C260's change list ✅ to the 56 elements and 74 relationships above. Every count below is this guide's own arithmetic.

| Fate | Count | Which |
|---|---|---|
| **Ceases to exist** | **4** | 1 Constraint, 1 Business Interaction, 1 Technology Interaction, 1 Gap |
| **Survives, re-typed** | **16** | 2 Business Roles → Role; 1 Business Collaboration → Collaboration; 3 Business Processes + 1 Business Function + 1 Business Service + 1 Business Event → Process/Function/Service/Event (= 6 business behaviour); 3 Application Services → Service; 3 Technology Services → Service; 1 Implementation Event → Event. (2+1+6+3+3+1 = 16) |
| **Untouched** | **36** | Motivation 5 (stakeholder, driver, goal, 2 requirements) + Strategy 5 + Business 2 (actor, object) + Application 9 (4 components, 2 interfaces, 3 data objects) + Technology 10 (3 nodes, 2 devices, 2 system software, 1 network, 1 path, 1 artifact) + Implementation 5 (2, 2, 1) |
| **Total** | **56** | 4 + 16 + 36 = 56 |
| **Relationships re-typed** | **2** | of the 3 aggregations, 2 are path → active structure and become realizations; the node → system software aggregation is unchanged |
| **Relationship type changes overall** | **2** | 74 relationships, 2 changed |

Expressed as rates: 4 ÷ 56 = **7.1%** of elements deleted; 16 ÷ 56 = **28.6%** re-typed; 36 ÷ 56 = **64.3%** untouched. Items needing an edit: 4 + 16 + 2 = **22** of 130 model objects (56 elements + 74 relationships) = **16.9%**.

### 16.5 The domain, and what the change costs

The payment domain repository holds **8 models**, at last review, with element counts 12, 18, **56**, 34, 22, 15, 9, 6.

- Sum: 12 + 18 = 30; + 56 = 86; + 34 = 120; + 22 = 142; + 15 = 157; + 9 = 166; + 6 = **172 elements**.
- The worked model's rate is 1 deletion per 14 elements (56 ÷ 4) and 1 re-type per 3.5 elements (56 ÷ 16 = 3.5). Applied to 172 elements: 172 ÷ 14 = **12 deletions**; 172 ÷ 3.5 = **49 re-types**.
- Relationship density from the worked model: 74 ÷ 56 = 1.32 relationships per element. Applied: 172 × 1.32 = **227 relationships**. Path reversals at the worked model's rate (2 ÷ 74 = 2.7%): 227 × 0.027 = **6 reversals**.
- Total edits across the domain: 12 + 49 + 6 = **67** — which is 67 ÷ (172 + 227) = 67 ÷ 399 = **16.8%**, agreeing with the 16.9% measured on the single worked model (the small difference is rounding).

**Effort, illustrative.** At 20 minutes per edit — a labelled assumption, not a measured rate — 67 × 20 = 1,340 minutes = 22.3 hours = **about 3 person-days of mechanical edits**. Then add the part no tool automates: **8 models re-reviewed** by their owners, because a re-typed element still has to be read, and a deleted constraint has to be re-expressed in words by someone who knows what the regulation says. The estimate that matters is not the 3 days; it is the 8 owner reviews plus the one conversation about the 4 deleted elements.

### 16.6 The viewpoint inventory

Nine views at last review, each conforming to one viewpoint, named as in the verified Archi list (section 9.2 ✅):

| View | Viewpoint | Question at Cymbal Bank |
|---|---|---|
| V1 | Motivation | Why is Instant Transfer being rebuilt? |
| V2 | Goal Realization | Which goals do the two capabilities serve? |
| V3 | Capability Map | What can Payments do? |
| V4 | Value Stream | What does the customer experience? |
| V5 | Business Process Cooperation | Which roles cooperate, and where does the switch sit? |
| V6 | Application Cooperation | What does the orchestrator exchange, and through which interface? |
| V7 | Application Usage | Which application serves which process step, and which data does it touch? |
| V8 | Technology | Which nodes, devices and circuits carry the estate? |
| V9 | Implementation and Migration | Which work packages reach which plateau? |

The gap in this inventory is instructive: **V7 is the only view a change board actually needs, and it is the hardest to keep current.** The other eight are cheaper to draw and more often requested.

### 16.7 What the worked example is for

Three things, and none of them is the numbers:

1. **The migration is 17%, not 100%.** A reader told "ArchiMate 4 changes the language" imagines a re-draw. The arithmetic says 84% of the objects in a representative payment model are untouched, 17% need an edit, and 7% of the elements disappear and must be re-expressed in prose or another type. The cost is not the editing; it is the *decisions* about the 4 deleted elements and the 2 flipped arrows.
2. **The four deletions are the four judgement calls.** Constraint, Business Interaction, Technology Interaction and Gap are exactly the four elements a bank's modellers reach for when they want to say "it depends". Version 4 has made "it depends" cost a decision. That is the constraint working — and it is also, precisely, the cost the thesis said the constraint would have.
3. **Nobody queries V1–V6.** Nine views, one query. That is the criticism of section 14.7, measured on one payment service: the repository justifies itself on V7 and is paid for by V1–V6.

## 17. The Claims Audit

Legend: ✅ verified at a primary source this pass (2026-12-27) · ⚠ flagged: secondary source, or a practitioner judgement stated as such · ❌ rejected.

### 17.1 Verified, flagged and rejected

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | ArchiMate 4 Specification is C260, US ISBN 1-957866-75-8, published **27 Apr 2026**, status Adopted, supersedes C226 | ✅ | `publications.opengroup.org/c260` |
| 2 | ArchiMate 3.2 Specification is C226, US ISBN 1-957866-02-4, published **19 Oct 2022**, supersedes C197 | ✅ | `publications.opengroup.org/c226` |
| 3 | The repository's [togaf_guide.md](togaf_guide.md) line 538 cites "ArchiMate 3.2 Specification (2023)" — one year out | ✅ **corrected** in this pass to (19 Oct 2022) | repo grep + c226 |
| 4 | The 11-bullet change list from 3.2 to 4 (removals; behaviour merge; implementation event; collaboration merge; generic role; hexagon; layer→domain; Generic Metamodel → ch. 4 Common Domain; Path in Common; path realization reversal; multiplicity) | ✅ | C260 page, quoted in §11.1 |
| 5 | ArchiMate 3.1 is C197, ISBN 1-947754-30-0, 5 Nov 2019, 206 pp | ✅ | `c197` |
| 6 | ArchiMate 3.0.1 is C179, ISBN 1-937218-95-9, 9 Aug 2017, 187 pp; corrected the aggregation definition at §4.1 Table 1 | ✅ | `c179` |
| 7 | ArchiMate 3.0 was published June 2016 | ✅ | C179 page text: "since the publication of Version 3.0 in June 2016" |
| 8 | ArchiMate 1.0 is C091, ISBN 9789087535025, 9 Feb 2009, 122 pp | ✅ | `c091` |
| 9 | ArchiMate 2.0 (January 2012) and 2.1 (2013); the ArchiMate project ran July 2002–December 2004 at the Telematica Instituut | ⚠ | Wikipedia, citing Telematica Instituut / Novay publications; not verified at a primary source |
| 10 | Version 2.0 had "about 50" concepts | ⚠ | Wikipedia; used only as a comparison, and the ×3.2/×4 totals here do not depend on it |
| 11 | The certification programme's latest version covers **3.2** | ✅ | `opengroup.org/certifications/archimate` |
| 12 | X238 ArchiMate 3 Conformance Requirements (Multi-Level) v3.2, 5 Oct 2023, 23 pp | ✅ | `publications.opengroup.org/x238` |
| 13 | ArchiMate Essentials 3.2 is the trainer credential | ✅ | certification page |
| 14 | U262 Errata 1 for the ArchiMate 4 Specification, **21 Dec 2026**, 11 pp | ✅ (metadata only; content gated) | `publications.opengroup.org/u262` |
| 15 | W262 The Motivation for Changes in the ArchiMate 4 Specification, Lankhorst & Sarrodie, 27 Apr 2026, 22 pp | ✅ (metadata only; content account-gated) | `publications.opengroup.org/w262` |
| 16 | G265 ArchiMate 4 Specification – A Pocket Guide, 5th edition, April 2026, ISBN 978-94-018-1480-5 | ✅ | Van Haren preview PDF, title and copyright pages |
| 17 | **3.2 element types = 60**; plus 2 junction types and 11 relationship types | ✅ my count | `ElementTypeEnum` in `archimate3_Model.xsd` (3.1/3.2 schema) |
| 18 | **Version 4 element types = 42** (Common 9, Motivation 9, Strategy 4, Business 4, Application 3, Technology 10, Impl. 3) | ✅ my count, and reconciles: 60 − 7 − 9 − 2 = 42 | G265 table of contents |
| 19 | Access types are Access/Read/Write/ReadWrite; influence strengths +, ++, −, −−, 0–10; datatypes string, boolean, currency, date, time, number | ✅ | schema enums |
| 20 | The relationship families are Structural (4), Dependency (4), Dynamic (2), Other (1) = 11 | ✅ | G265 §4.1–§4.4 |
| 21 | Exchange format 3.0 = C174, ISBN 1-937218-89-8, 26 May 2017, 33 pp, with C174A/B/C schema deliverables | ✅ | `c174` |
| 22 | Exchange format 3.1 = C19C, ISBN 1-947754-39-3, 15 Nov 2019, 39 pp, aligned to 3.1 | ✅ | `c19c` |
| 23 | No Version 4 exchange format exists as at 2026-12-27; the implementor site is titled "for the ArchiMate 3.1/3.2 Modeling Language", last updated 15 Nov 2019 | ✅ (two independent signals: no newer document listed; site versioning) | `c19c`, `opengroup.org/xsd/archimate/` |
| 24 | Archi is MIT-licensed; latest release 5.12.1 (10 Dec 2026) "supports the ArchiMate® 3.2 specification" | ✅ | GitHub `License.txt` API response; `archimatetool.com/download` |
| 25 | Archi's viewpoint file declares `version="3.0"` and defines **25 viewpoints**, whose whitelists still name BusinessCollaboration, BusinessInteraction, Contract, Representation, BusinessRole | ✅ my count | `archimatetool/archi` `model/viewpoints.xml` |
| 26 | The 4 Pocket Guide groups example viewpoints into Basic, Motivation, Strategy, Implementation and Migration | ✅ | G265 §12.4.1–12.4.4 |
| 27 | Both `pubs.opengroup.org/architecture/archimate4-doc/` and `archimate32-doc/` redirect to the Open Group identity login | ✅ (measured: HTTP 200 landing on `identity.opengroup.org`) | curl, 2026-12-27 |
| 28 | Architecture Repository "holds ArchiMate models as the authoritative representation" | ⚠ | quoted from the repository's own [togaf_guide.md](togaf_guide.md) §9, not from a TOGAF document this pass |
| 29 | "Version 4 keeps the three aspects" | ✅ to the level of the table of contents (G265 §2.1.2 "Aspects"); ⚠ as to the chapter text | G265 |
| 30 | Tool fitness statements for Sparx EA, BIZZdesign, iServer and draw.io; all commercial licences | ⚠ practitioner judgement; no licence, price or version was checked this pass except Archi | — |
| 31 | "Version 4 removed 18 element types' worth of distinctiveness (30% of 60)" | ✅ arithmetic on claims 17 and 18 | this guide |
| 32 | A bank that treats ArchiMate as decoration gets nothing from it | ⚠ **thesis**, argued not proven; the case against it is printed in §15 | this guide |

**Rejected or corrected.**

| Claim | Verdict |
|---|---|
| "ArchiMate 3.2 Specification (2023)" in [togaf_guide.md](togaf_guide.md) line 538 | ❌ date — corrected to (19 Oct 2022), the C226 publication date ✅ |
| "Version 4 keeps the Generic Metamodel" (a reading available on a retailer's blurb) | ❌ the chapter was replaced by chapter 4, Common Domain per C260 ✅ |
| "Version 4 added new element types" | ❌ no bullet in C260 adds an element type; the change list removes, merges, renames and moves; the one addition is *multiplicity on relationships* ✅ |
| "Version 4 simplified the relationships" | ❌ the count is eleven before and after ✅; the changes are multiplicity and the path reversal |
| "ArchiMate is owned by a vendor consortium" | ❌ The Open Group, via the ArchiMate Forum, status Adopted ✅ |

### 17.2 What Could Not Be Verified

**1. The specification text itself.** *Sought:* the chapter text, figures, element definitions, viewpoint enumeration, and the 3.2 chapter numbering. *Why it failed:* `pubs.opengroup.org/architecture/archimate4-doc/` and `archimate32-doc/` both redirect to the Open Group identity login (measured this pass: HTTP 200 landing on `identity.opengroup.org/authenticationendpoint/login.do`) ✅, and each Library page offers its HTML and PDF editions only after sign-in. *What the reader should do:* every element and relationship **definition** in this guide is restated in this guide's own words and is ⚠ rather than quoted ✅; every **count** comes from a public artefact named in section 5.1; every **chapter number** quoted is one that appears in a public document (C260's change list, G265's table of contents, C179's update note).

**2. W262, "The Motivation for Changes in the ArchiMate 4 Specification".** *Sought:* the Open Group's own reasoning for the removals, to answer "why was constraint deleted rather than fixed?". *Why it failed:* the document is free but the page redirects to account creation (`before_auth_url=…/w262`) ✅; no copy is mirrored elsewhere that this pass could locate. *What the reader should do:* read W262 (22 pages, Lankhorst and Sarrodie) before forming a view on the deletions. This guide deliberately **does not attribute a motive** to any removal.

**3. U262, Errata 1.** *Sought:* what the 11 pages of errata correct — which is a statement about how settled the Version 4 text is. *Why it failed:* the same account gate. *What the reader should do:* treat any Version 4 chapter reference in this guide as subject to U262, and check the errata before quoting the specification paragraph.

**4. The specification's own viewpoint list.** *Sought:* the item-by-item example viewpoints of 3.2's chapter 12 and of 4's chapter 12. *Why it failed:* not in the G265 preview (which ends at page xii); gated in the specification. *What the reader should do:* the 25 names in §9.2 are **Archi's** file, dated by its own `version="3.0"` attribute, and use pre-4 element types ✅ — treat that list as an implementation of the standard's viewpoint idea, not as the standard's enumeration.

**5. Any statement of totals by The Open Group.** *Sought:* a published "ArchiMate has N element types" sentence, to quote instead of counting. *Why it failed:* none located; neither the Library pages, the certification page, the Forum pages nor the 4 Pocket Guide preview states a total. *What the reader should do:* treat 60 and 42 as **this guide's counts** (§5.1, §6.4). The reconciliation (60 − 7 − 9 − 2 = 42) is the reason to trust them; the source for both is public.

**6. Whether an ArchiMate 4 exchange format is planned.** *Sought:* any Open Group statement of intent, roadmap or draft. *Why it failed:* none located; the implementor site shows no v4 branch ✅. *What the reader should do:* treat the absence as an absence of publication, not a decision — the Open Group has published no plan this pass could find, in either direction.

**7. Version dates before 3.0, at primary source.** *Sought:* Library pages for 2.0, 2.1 and the `c162` page for 3.0. *Why it failed:* `c162` now returns 404 ✅; the 2.x documents were not located by direct ID this pass. *What the reader should do:* rows 2.0 and 2.1 in §3.1 are ⚠ Wikipedia; row 3.0 has a primary-source anchor inside C179's own text ✅.

**8. Two retailer metadata defects.** *Sought:* agreement between the Open Group's catalogue and its publisher's. *Why it failed:* Van Haren lists the 4 Specification's publication date as **Apr 24, 2026** against the Library's **27 Apr 2026**, and its author field as "Alan Calder, The Open Group" ⚠; its contents blurb still describes a "generic metamodel" chapter. *What the reader should do:* use `publications.opengroup.org` for dates, ISBNs and document numbers. The Pocket Guide's own copyright page (G265) is clean and was used instead.

**9. ArchiMate 2.0's concept count and the early history.** *Sought:* a primary source for the 2002–2004 development figures (about 35 person-years, about €4 million, funded by the Dutch government and business partners) and for "about 50 concepts" in 2.0. *Why it failed:* Wikipedia's citations point at Telematica Instituut/Novay documents that are no longer served. *What the reader should do:* treat §3.1's first row and the 2.0 comparison as ⚠ history, which is all they are used for.

**A note on tooling.** `web_search` returned empty results on this host throughout the pass, so every source was reached by direct URL, by document-number guess-and-check on `publications.opengroup.org`, or via the GitHub REST API. That is a **search limitation, not evidence of absence**: a reader with a browser will likely open W262, U262 and the specification where this pass could not. Two useful discoveries came from reading "related products" blocks rather than from search: C19C (the 3.1 exchange format) from C174's page ✅, and U262 and W262 from C260's page ✅.

### 17.3 The Glossary

| Term | Definition | Section |
|---|---|---|
| **Aspect** | Active structure, behaviour or passive structure; the analytical axis that survives Version 4 ✅ | 2.2, 2.5, 4.3 |
| **Association** | The unspecified relationship; one of the eleven, and the language's escape hatch ✅ | 8.1, 14.5 |
| **Capability** | A Strategy element: an ability an organisation, person or system possesses ✅ | 5.3 |
| **Common Domain** | Version 4's chapter 4 (and domain) holding the generic elements all domains share: Role, Collaboration, Path, Service, Process, Function, Event, Grouping, Location ✅ | 4.4, 6.4 |
| **Composition / Aggregation** | Structural relationships: whole and part, the part not outliving / outliving the whole respectively ✅ | 8.1 |
| **Constraint** | A 3.2 Motivation element restricting how a need may be realised; **removed in Version 4** ✅ | 5.2 |
| **Derived relationship** | A relationship inferred from a chain of others rather than stored; rules in 3.2's Annex B (§B.3.5 cited by C226) ✅ | 8.2 |
| **Domain** | Version 4's term replacing *layer* ✅ | 2.3, 4.4 |
| **Element** | A typed node in the model; 60 types in 3.2, 42 in Version 4 (this guide's counts) ✅ | 6, 6.4 |
| **Exchange format** | The XML/XSD file format for tool-to-tool transfer; C174 (3.0) and C19C (3.1); no 4 version ✅ | 10.1 |
| **Gap** | A 3.2 Implementation and Migration element: a difference between two plateaus; **removed in Version 4** ✅ | 7.2 |
| **Hexagon** | Version 4's depiction of the language: a concentric layered hexagon replacing the aspect-by-layer matrix ✅ | 2.3 |
| **Influence** | A dependency relationship from a motivation element to another; carries a strength ✅ | 8.1 |
| **Junction** | And/or junction used to fan relationships of one type in or out ✅ | 8.1 |
| **Metamodel** | The rules of types and permitted relationships; 3.2's "Generic Metamodel" chapter, replaced by Version 4 chapter 4 ✅ | 4 |
| **Multiplicity** | Version 4's addition: a relationship may express constraints on the instances at its ends ✅ | 4.5, 8.4 |
| **Plateau** | An Implementation and Migration element: a relatively stable state of the architecture over a period ✅ | 7.2 |
| **Repository** | The store of elements and relationships from which views are generated; distinct from a diagram | 13.7 |
| **Path** | An active structure element for a route through a technology estate; moved to the Common Domain in Version 4, and no longer aggregating the structure it passes ✅ | 4.4, 8.4 |
| **Realization** | A structural relationship: the concrete element realizes the more abstract one; also the Version 4 direction replacing path aggregation ✅ | 8.1, 8.4 |
| **Serving** | A dependency relationship: the provider provides functionality to the consumer ✅ | 8.1, 8.3 |
| **Specialization** | A kind-of relationship inside a type ✅ | 8.1 |
| **Value stream** | A Strategy element added in 3.1: a sequence of activities creating an overall result for a customer ✅ | 5.3 |
| **View / viewpoint** | A view is a rendering; a viewpoint is the defined selection of types and relationships it conforms to ✅ | 9.1 |

### 17.4 Cross-References

- **[TOGAF](togaf_guide.md)** — **section 9** (the TOGAF-vs-ArchiMate comparison table, the ADM-phase-to-viewpoint mapping, the content-metamodel mapping, and the repository line quoted in this guide's §13.7) and **section 10** (the framework comparison where ArchiMate's row reads "Notation only"). Taken: the method and the comparison. Given: the language itself — the metamodel, the element counts, the eleven relationships, the viewpoint mechanism and the version-4 position. This guide also **corrected one parenthetical** in that file's reference list: line 538 "(2023)" → "(19 Oct 2022)" ✅.
- **[Enterprise Architecture](enterprise_architecture_guide.md)** — **section 4.4** (ArchiMate's place in the framework landscape: three layers × three aspects plus the extensions) and its tools table. Taken: the landscape placement. Given: the domain-by-domain element catalogue, the relationship inventory, and the licence-checked tools note in §10.3.
- **[BIAN](bian_standard_guide.md)** — the BIAN + TOGAF + ArchiMate adoption pattern. Taken: the banking content model. Given: the notation that pattern assumes, and the strategy-domain elements (capability, value stream) that make a BIAN service domain mappable at all.
- **[Capability Engineering](capability_engineering_guide.md)** — the capability discipline. Taken: how capabilities are engineered. Given: the Capability element's place in the Strategy Domain and its Version 4 status (kept, behaviour, §6.3.1 ✅).
- **[Why Technology Bypasses TOGAF](why_tech_bypasses_togaf_guide.md)** — the governance failure mode this guide's section 13 and 14.8 both describe from the notation's side.
- **[Enterprise Architecture](enterprise_architecture_guide.md)** and the repository's **business architecture** material for the capability and value-stream content that ArchiMate only types.

### 17.5 The Close

This guide set out to put a language in a repository that had a comparison table. It found that the repository's four mentions of ArchiMate all treat it as a subordinate of something else, that one of them dated the current specification a year late, and that not one of the 733 files mentioned Version 4 — a version that had been Adopted for eight months and had already been corrected once, 11 pages of errata, on 21 December 2026.

Three things are worth carrying away.

**The counts, because they are the argument.** 60 element types in 3.2 against 42 in Version 4, reconciled two ways (a schema enumeration and a table of contents) and landing on the same number; eleven relationships before and after, in the same four families, with multiplicity added and one polarity reversed; 25 viewpoints in the leading tool's file, still naming element types Version 4 deleted. A bank can argue with a thesis; it can also check a count.

**The version position, because it will be the reader's problem in 2027.** The standard is on 4; the certification programme is on 3.2; the exchange format is on 3.1, aligned to a specification two versions old; the leading free tool is on 3.2, eight months after publication. The honest answer to "should we move?" is a decision rule (§11.6), not a recommendation, because the answer depends on a bank's inheritance and its tools — and the one thing a bank can do that is never wrong is to write the version on the model.

**The constraint, which is the thesis and also the cost.** Version 4 deleted seven elements, merged thirteen behaviour types into four and reversed one relationship — and every one of those deletions took away a place where a modeller could previously write "it depends". That is the language being a schema instead of a colouring book, and it is why a model can be queried. It is also why the four deleted elements in the Cymbal payment model (Constraint, Business Interaction, Technology Interaction, Gap — exactly 7.1% of 56 ✅) are precisely the four places where the business will have to decide something now.

The case against all of it is printed in section 15 at its strongest: a CMDB answers "what breaks" with fresher data, the constraint does not make a model true, and the governance that makes any of it work costs a headcount the architecture function may not have. A reader who weighs that and still writes typed relationships has made a considered choice. A reader who weighs it and concludes the opposite has too — and has, at least, been given the arithmetic to say so in the committee that is about to pay for a licence.

**the constraint is the language — and a bank that cannot say which version its models conform to, which viewpoint each view answers to, and what breaks when a node goes down, has bought the poster and not the schema.**

*End of guide - Jack Liu Shurui, Solution Architect, December 2026.*
