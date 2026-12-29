# Integration Platform as a Service (iPaaS): The Rented Flow Engine — A Comprehensive Guide

**Jack Liu Shurui, Solution Architect**

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Series:** Integration / Middleware / Platform (technology/)
> **Audience:** Solution architects, integration architects, platform engineers, vendor-management and audit leads sizing the SaaS-connectivity layer of a bank's integration estate
> **Last Updated:** December 2026

*A deep-research guide to iPaaS as a category: what it actually is (a vendor-operated flow engine plus a connector catalogue), how the term came to exist and how it is being renamed, the architecture (control plane, runtime plane, and the on-premises agent that is the whole bank story), how the four pricing meters are really an architecture decision, the vendor landscape with ownership verified, the distinctions against ESB / API management / ETL / RPA / workflow, the bank's residency and audit constraints, the agentic repositioning of 2024–2026, the strongest case against the category's own claims, a Cymbal Bank worked example with the arithmetic shown, an eleven-question RFP checklist, and a claims audit that says what could not be verified.*

**Cross-references:** [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) (the **integration fabric** — its §2.4 modern era, §3.3 ESB vs API gateway vs iPaaS vs event backbone vs BPM, and §4 vendor landscape; this guide does not repeat that taxonomy), [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) (the **patterns** iPaaS flows implement), [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) (the **data-integration** landscape — ETL/ELT, pipelines where the boundary is contested), [talend_guide.md](talend_guide.md) (Talend), [microsoft_power_platform_guide.md](microsoft_power_platform_guide.md) (Power Platform / Power Automate), [api_governance_guide.md](api_governance_guide.md) (API **governance**), [non_human_identity_guide.md](non_human_identity_guide.md) (the **machine identity** problem every flow creates), [event_driven_architecture_guide.md](event_driven_architecture_guide.md) and [kafka_alternatives_guide.md](kafka_alternatives_guide.md) (the **event** side), [camel_camelk_research.md](camel_camelk_research.md) (the **open-source** alternative to a rented flow engine), [ai_platform_engineering_guide.md](ai_platform_engineering_guide.md) (the **platform-team** operating model), [../banking/kafka_guide.md](../banking/kafka_guide.md) (Cymbal Bank's event backbone), [../management/vendor_management_guide.md](../management/vendor_management_guide.md) (third-party **risk and exit**), [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) (the **MAS instrument map**).

**How to read this guide.** §1 is the overview — the measured gap, the boundary, the thesis, the one-paragraph answer. §2 is the definition and the not-definition. §3 is the term and its history. §4 is the architecture. §5 is the connector catalogue. §6 is the execution model. §7 is the price mechanisms and why they are the architecture. §8 is the vendor landscape. §9 is the distinctions and the convergence. §10 is the bank's constraints. §11 is security, identity and the non-human identity problem. §12 is the governance operating model. §13 is the agentic turn. §14 is the criticism and the case against this guide's own thesis. §15 is the Cymbal Bank worked example. §16 is the eleven-question RFP checklist. §17 is the claims audit, followed by What Could Not Be Verified, the glossary, the cross-references and the close. Cross-reference convention: sibling guides in `technology/` are plain filenames; guides in `banking/` and `management/` are prefixed `../banking/` and `../management/`. **Integrity convention:** ✅ = verified this pass against a primary or cited source (source and date given in §17); ⚠ = flagged / unverified / vendor or analyst claim; ⚠-knowledge = well-documented industry knowledge not re-verified live this pass; ❌ = checked and rejected. No prices, connector counts, founding dates or acquisition terms were invented. Vendor-published connector counts and pricing shapes are treated as **claims with a date**, not as facts.

---

## Table of Contents

1. [The Overview: The Gap, the Boundary, the Thesis](#1-the-overview-the-gap-the-boundary-the-thesis)
2. [What iPaaS Is, and What It Is Not](#2-what-ipaas-is-and-what-it-is-not)
3. [The Term and Its History](#3-the-term-and-its-history)
4. [The Architecture: Control Plane, Runtime, and the Agent](#4-the-architecture-control-plane-runtime-and-the-agent)
5. [The Connector Catalogue and the Long Tail](#5-the-connector-catalogue-and-the-long-tail)
6. [The Execution Model](#6-the-execution-model)
7. [The Price Mechanisms, and Why They Are the Architecture](#7-the-price-mechanisms-and-why-they-are-the-architecture)
8. [The Vendor Landscape](#8-the-vendor-landscape)
9. [The Distinctions, and the Convergence](#9-the-distinctions-and-the-convergence)
10. [The Bank's Constraints](#10-the-banks-constraints)
11. [Security, Identity and the Non-Human Identity Problem](#11-security-identity-and-the-non-human-identity-problem)
12. [The Governance Operating Model](#12-the-governance-operating-model)
13. [The Agentic Turn, 2024-2026](#13-the-agentic-turn-2024-2026)
14. [The Criticism and the Case Against the Thesis](#14-the-criticism-and-the-case-against-the-thesis)
15. [A Cymbal Bank Worked Example](#15-a-cymbal-bank-worked-example)
16. [The Decision Checklist: Eleven Questions Before an iPaaS RFP](#16-the-decision-checklist-eleven-questions-before-an-ipaas-rfp)
17. [The Claims Audit](#17-the-claims-audit)

**Closing apparatus (unnumbered):** [What Could Not Be Verified](#what-could-not-be-verified) · [Glossary](#glossary) · [Cross-References and Further Reading](#cross-references-and-further-reading) · [The Close](#the-close)

---

## 1. The Overview: The Gap, the Boundary, the Thesis

### 1.1 The Gap, Measured

This repository has a guide to the integration fabric, a guide to legacy integration patterns, a guide to data-integration frameworks, a guide to Talend, and a guide to Power Platform. It has no guide to **iPaaS as a category** — and the repository's own text proves it. Re-measured this pass (2026-12-29, 736 `.md` files in the repository):

```
$ find . -name '*.md' | wc -l
736
$ grep -rEic "\biPaaS\b" --include='*.md' . | sort -t: -k2 -nr | head -6
./technology/enterprise_middleware_integration_platform_guide.md:62
./technology/legacy_integration_patterns_guide.md:14
./technology/data_integration_frameworks_guide.md:6
./technology/microsoft_power_platform_guide.md:3
./personal/data_architect_skillgaps_guide.md:3
./technology/talend_guide.md:2
```

Eleven files mention iPaaS at all; **95 mentions in total across the repository**, 62 of them inside one sibling guide. `grep -rEic "celigo" --include='*.md' .` sums to **0** — the vendor is not mentioned anywhere in the repository. `find . -iname '*ipaas*' -o -iname '*mulesoft*' -o -iname '*boomi*' -o -iname '*workato*' -o -iname '*snaplogic*' -o -iname '*celigo*'` returns **no filenames** — there is no existing guide to collide with, and no file named for any of the category's vendors. The `technology/` directory alone holds 320 `.md` files. The dispatcher's prior measurement of this gap was accurate on every number; my re-run agrees exactly, including the line numbers of the sibling guide's relevant sections (§2.4 at line 131, §3.3 at line 190, §4 at line 257), which is why the sibling guide gives iPaaS exactly one taxonomy row (§3.1) and one bullet (§3.3) and no more.

That is the gap: the word appears 95 times and owns no document. This guide is that document.

### 1.2 The Boundary — What This Guide Owns, and What It Does Not

This guide owns **iPaaS as a category**: its definition, its runtime boundary, its connector economics, its pricing meters, its bank-specific constraints, its governance model, and its renaming. It deliberately does **not** re-teach the things its siblings own:

| Topic | Owner (do not duplicate) |
|-------|--------------------------|
| The integration-fabric taxonomy, the ESB/SOA history, ESB vs API gateway vs iPaaS vs event backbone vs BPM, the vendor ownership map | [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §2.4, §3.3, §4 |
| Integration patterns and styles (routing, transformation, strangler, anti-corruption layer) | [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) |
| The data-integration landscape (ETL/ELT, CDC, pipelines) | [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) |
| Talend specifically | [talend_guide.md](talend_guide.md) |
| Power Platform / Power Automate specifically | [microsoft_power_platform_guide.md](microsoft_power_platform_guide.md) |
| API governance, developer portals, API lifecycle | [api_governance_guide.md](api_governance_guide.md) |
| Non-human identity as a discipline | [non_human_identity_guide.md](non_human_identity_guide.md) |
| Third-party risk, contracting, vendor exit | [../management/vendor_management_guide.md](../management/vendor_management_guide.md) |
| The MAS instrument map (outsourcing, notices, TRM) | [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) |
| The event backbone (Kafka) as a bank platform | [../banking/kafka_guide.md](../banking/kafka_guide.md) |
| The open-source flow engine alternative (Apache Camel) | [camel_camelk_research.md](camel_camelk_research.md) |

Every link target above was checked with `test -f` before publication. Note that `kafka_guide.md` is **not** a `technology/` sibling: it lives at `../banking/kafka_guide.md`, which is how the middleware guide links it too.

### 1.3 The Thesis

**iPaaS is defined not by the word "cloud" but by who operates the flow engine and the connectors: the vendor runs the runtime, the customer owns the flows.** That boundary is the entire category. It is what separates an iPaaS from an ESB (you run it and you page for it at 03:00) and from SaaS (you model nothing — the vendor's logic is the product). Everything else in the category follows mechanically from that single line:

- The **connector catalogue** is the vendor's promise and its liability at the same time — the catalogue is what you are buying, and it is the part you cannot audit.
- The **pricing models** (per connection, per message, per run, per operation) are simply different ways of metering that boundary — every meter is a decision about what the vendor counts and the customer cannot see.
- The **on-premises agent** is a hole punched in a multi-tenant runtime so that a bank's data does not have to leave — it is the architectural admission that the multi-tenant default does not fit regulated data.
- The **bank's real risk** is not the vendor's uptime. It is that low-code moves integration logic — the routing, the field mapping, the conditional that decides whether a payment file is rejected — **outside the change-control regime a bank's audit requires**.

The second half of the thesis: the category is being renamed, again (integration → automation → agentic integration), and the buyer should anchor on **the runtime boundary and the exit**, not on the label. Corollary, stated here for the record and argued in §14: **an iPaaS that owns nothing the bank cannot export is a platform; one whose flows exist only in its own DSL is a lock-in with a rental licence.** §14 prints the case *against* this thesis at full strength, and this guide does not declare a correct option.

### 1.4 What iPaaS Is — the Paragraph a Banker Would Accept

> iPaaS is a subscription service in which a vendor operates the integration runtime and maintains a catalogue of prebuilt connectors to SaaS applications, databases and legacy systems, and the bank's own staff model the flows that use them — in a designer, in the vendor's cloud, subject to the vendor's release cycle and the vendor's invoice. The bank does not install middleware, does not patch it, and does not own the uptime. It does still own the logic, the data, the credentials, the change record and the exit. Everything an iPaaS contract argues about — residency, metering, connector coverage, audit logs, export — is a question about where those two sets of responsibilities are actually drawn.

### 1.5 The Key-Facts Table

| Fact | Value | Status |
|------|-------|--------|
| The term "iPaaS" | Coined by Gartner, 7 March 2011 (Pezzini & Lheureux, G00210747), per the sibling guide's ledger | ⚠ cross-referenced, not re-verified at gartner.com (§3.1, §17) |
| Wikipedia's iPaaS definition | "a suite of cloud services enabling customers to develop, execute and govern integration flows between disparate applications", citing the Gartner IT Glossary | ✅ Wikipedia retrieved 2026-12-29 (Gartner glossary itself blocked) |
| Boomi founded / launched / acquired | Founded 2000 in Berwyn, PA (Rick Nucci); services launched 2007; Dell announced 2 Nov 2010; Francisco Partners + TPG announced 2 May 2021 for US$4B | ✅ Wikipedia (Boomi, LP) 2026-12-29 |
| MuleSoft | Founded 2006 as MuleSource (Ross Mason, Dave Rosenberg), renamed 2009; Salesforce acquired in 2018 for US$6.5B cash-and-stock | ✅ Wikipedia (MuleSoft) 2026-12-29 |
| Workato | Founded 2013, Mountain View; founders Vijay Tella et al.; >US$200M Series E at a US$5.7B valuation (Nov 2021) | ✅ Wikipedia (Workato) 2026-12-29 |
| SnapLogic | Founded 2006 by Gaurav Dhillon (ex-Informatica CEO/co-founder), San Mateo; US$165M round at ~US$1B (Dec 2021); "over 1,000 Snaps" | ✅ Wikipedia (SnapLogic) 2026-12-29 |
| Informatica | Acquired by Salesforce — completion announced 18 Nov 2025 on informatica.com; price reported at US$8B | ✅ completion (vendor news release + footer "© 2026 Salesforce, Inc."); ⚠ price (reported) |
| Boomi connector count | "1,000+ prebuilt connectors" (boomi.com connector FAQ); Boomi Connect nav says "1000+ enterprise applications" | ⚠ vendor claim, retrieved 2026-12-29 |
| Workato connector count | "Connect to 17,000+ apps, APIs, databases, files, MCP servers" | ⚠ vendor claim, retrieved 2026-12-29 |
| Azure Logic Apps list rates | Actions $0.000025/execution (first 4,000 free per subscription); Standard connector $0.000125/call; Enterprise connector $0.001/call; data retention $0.12/GB-month; integration account $0.42–$1.37/hour | ✅ azure.microsoft.com pricing, retrieved 2026-12-29 |
| n8n list prices | Starter €20/mo (2.5K executions), Pro €50/mo (10K), Business €667/mo (40K, self-hosted only), Enterprise by sales; "unlimited steps" | ✅ n8n.io/pricing, retrieved 2026-12-29 |
| Tray.ai list prices | Free $0; Pro $500/mo; Team from $2,000/mo; Enterprise custom; "no seats"; "Connect to 12,000+ services" | ✅ tray.ai/pricing, retrieved 2026-12-29 |

---

## 2. What iPaaS Is, and What It Is Not

### 2.1 The Definition, and How Indirectly We Can Quote It

The canonical definition is Gartner's, and this guide could not read it in this pass: `gartner.com` returned an internal scraping error for the dispatcher and could not be retrieved here either (recorded in What Could Not Be Verified, not treated as evidence of absence). What can be quoted is the definition **as carried by others**:

- **Wikipedia** (the article the title "Integration platform as a service" redirects to, "Cloud-based integration"), retrieved 2026-12-29: "**Integration platform as a service** (**iPaaS**) is a suite of cloud services enabling customers to develop, execute and govern integration flows between disparate applications" — with a footnote to the **Gartner IT Glossary**, retrieved 6 July 2015. Wikipedia also lists the "essential features proposed by one marketing company", including "Deployed on a multi-tenant, elastic cloud infrastructure", "Subscription model pricing (operating expense, not capital expenditure)", "No software development (required connectors should already be available)", "Users do not perform deployment or manage the platform itself", and "Presence of integration management and monitoring features" ⚠ (Wikipedia's own banner flags the article as promotional).
- **IBM** (ibm.com/think, published 5 July 2024, updated 6 April 2026): iPaaS is "a suite of self-service, cloud-based tools and solutions used to integrate applications, systems and data sources across diverse IT environments and architectures" ✅. IBM also attributes a market figure to Gartner — "The iPaaS market grew by more than 23% in 2024" ⚠ (IBM's citation points at gartner.com, which was not readable).
- **Informatica "from Salesforce"** (informatica.com, retrieved 2026-12-29): iPaaS "is a unified platform that helps manage integrations and data flows across disparate cloud and on-premises applications" and — the sentence that matters most for this guide's thesis — "**the service provider does the work of configuration, deployment and optimization**" ✅.
- **AWS** (aws.amazon.com/what-is/ipaas, retrieved 2026-12-29): iPaaS is "a cloud-based software model for integrating data from multiple applications into a single solution" ✅ — and AWS, notably, "does not offer iPaaS services", pointing instead at AppFlow ✅. That is a useful fact for a bank: the hyperscalers' presence in this category is uneven.

The honest summary of the definition: every vendor's wording differs, and **the only sentence all of them share is the one about who operates the platform**. IBM's "self-service … cloud-based"; Wikipedia's "customers drive the development and deployment of integrations without installing or managing any hardware or middleware"; Informatica's "the service provider does the work of configuration, deployment and optimization"; Workato's "One elastic runtime … zero infrastructure management"; Boomi's "one control panel and a distributed runtime" (customer quote on boomi.com/platform/runtime/) ✅. None of them define iPaaS by a feature list; all of them define it by a division of labour.

### 2.2 The Five Things Every iPaaS Has

Strip the marketing and every product in this category — from n8n's Community Edition to Azure Logic Apps to Workato ONE — has the same five components (the vendor names differ; the shape does not):

1. **A runtime** — a managed execution engine that holds the state of an in-flight flow and executes its steps. Where that runtime lives is the subject of §4.
2. **A connector set** — prebuilt, vendor-maintained adapters to external systems. The catalogue's size is a claim; its depth (§5) is the real question.
3. **A flow designer** — a visual (or, for some vendors, code-plus-visual) environment where a human models the flow. This is the "low-code" part, and it is the part that collides with a bank's change control (§10, §12).
4. **An agent for the on-premises boundary** — a piece of software the customer installs inside its own network so the cloud runtime can reach systems that are not exposed to the internet. Verified in vendor documentation: Workato's "on-prem agent (OPA)", which "connects to Workato using outbound mutual TLS, so you can keep inbound ports closed" ✅; Azure's "on-premises data gateway", which "doesn't incur charges" itself but the operations through it do ✅; Boomi's Flex Runtime messaging about running "fully behind the firewall" ✅.
5. **A management console** — monitoring, run history, error queues, user administration. In a bank this component is really an evidence source: it is where the audit trail of what ran, when, with whose credentials, and with what payload is (or is not) retained (§10, §12).

### 2.3 The Two Things It May or May Not Have

Two capabilities are sold under the iPaaS label in some products and as separate products in others, and conflating this is the single most common error in an iPaaS business case:

- **API management.** Workato sells it independently: "You can buy iPaaS, API Management, Data Orchestration and AI Control Plane independently" ✅ (workato.com/pricing FAQ, retrieved 2026-12-29). Celigo publishes a guide titled "iPaaS and API management: Better together" (15 October 2024) — the title is the acknowledgement that they are two products ✅. Boomi has a full API Management nav section (API Management, API Governance, API Security, API Products) separate from Integration & Orchestration ✅. SnapLogic lists "API Management" as a distinct product ✅. The discipline itself belongs to [api_governance_guide.md](api_governance_guide.md); the point here is only that *iPaaS ≠ API management even when one vendor sells both*.
- **Event streaming.** Workato's Enterprise tier adds "Event Streams" ✅; Boomi's nav has "Event Streams: Stream events in real-time" ✅; the discipline belongs to [event_driven_architecture_guide.md](event_driven_architecture_guide.md) and [../banking/kafka_guide.md](../banking/kafka_guide.md). An iPaaS that claims "event-driven" usually means *event-triggered flows* (§6.2), not a durable log — and the difference is exactly replay, ordering, and retention.

### 2.4 What iPaaS Is Not

- **Not an ESB.** The ESB is a central mediation hub *you run*; you patch it, you size it, you page for it. MuleSoft is the historical bridge between the two (a 2003 open-source ESB lineage that became Anypoint Platform, and then a Salesforce division) ✅ Wikipedia; the taxonomy of what an ESB does versus an API gateway versus an iPaaS belongs to [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §3.3 and is not repeated here. The one distinguishing question is: **who is in the pager rotation for the flow engine?** For an ESB it is the bank. For an iPaaS it is the vendor.
- **Not API management.** See §2.3.
- **Not ETL/ELT — with a contested boundary.** Every major iPaaS now ships data movement: Workato's Business plan includes "ETL, ELT, and reverse ETL" ✅; SnapLogic's own pricing page markets "unlimited data movement" and lists "Data Integration … visual ETL/ELT" ✅; Boomi's nav has a whole Data Management column (Data Integration, Data Hub, Meta Hub, Knowledge Hub, CDC Replication) ✅; Informatica is an ETL/ELT company that also sells iPaaS ✅. This is a real convergence, not marketing noise, but it is a convergence of *products*, not of *purposes*: [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) owns the data-integration landscape, and a bank should still route bulk warehouse loading to its data platform rather than to the SaaS-connector runtime (§15 makes this concrete).
- **Not RPA.** Workato sells RPA as an add-on — "Automate desktop tasks such as entering orders in a system that has no API" ✅ — which is precisely the acknowledgement that an API-based integration platform cannot reach a screen. RPA is the neighbouring discipline for the no-API tail.
- **Not a workflow/BPM engine — though modern vendors do workflows.** Workato's Business plan is literally "Application integration and process automation" ✅; Boomi's nav has "Flow: Build user experiences with low-code" and "Task Automation" ✅; Workato ONE adds "Agent Orchestration" ✅. Long-running human-in-the-loop process with explicit state, timers and audit is still a BPM engine's job ⚠-knowledge (and the taxonomy belongs to the sibling guide §3.3). An iPaaS workflow is best understood as **a flow with an approval step bolted on**, which is exactly the thing that blindsides a bank's auditors when it turns out to be the systems of record for an approval.
- **Not SaaS.** SaaS is a product whose logic is the vendor's; the customer models nothing. In iPaaS the customer models everything and the vendor operates it. That is the boundary in §1.3, restated: **SaaS is rented software; iPaaS is a rented runtime for your own logic.**

### 2.5 The One-Sentence Test

**If you would have to fill in a pager rota when it breaks, it is not iPaaS; if you would have to write the mapping and the business rule, it is not SaaS.** Everything in the rest of this guide — architecture (§4), connectors (§5), meters (§7), residency (§10), exit (§12) — is a consequence of that sentence.

---
## 3. The Term and Its History

### 3.1 The Term

Gartner is credited with coining "Integration Platform as a Service" in a research note of **7 March 2011** — Pezzini and Lheureux, document **G00210747** — on the authority of the sibling guide's verification ledger ([enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §2.4, line 135, and its claims-audit row). **I could not verify this at gartner.com in this pass** — the site returned an internal scraping error — so the date is carried here as **⚠ cross-referenced to the sibling guide's ledger, not as a fresh ✅**. The upstream artefact is real and citable in the secondary literature: Wikipedia's "Cloud-based integration" article (the redirect target of "Integration platform as a service") cites Gartner's *"Gartner Reference Model for Integration PaaS"* by Massimo Pezzini, Paolo Malinverno and Eric Thoo, and its definition note cites the Gartner IT Glossary ✅ (Wikipedia, retrieved 2026-12-29). So the lineage — Gartner, 2011, Pezzini — is corroborated in two independent places; the exact date is not freshly confirmed.

A chronology of this term is worth stating plainly, because it explains the category's identity problem:

| Year | Event | Status |
|------|-------|--------|
| 2000 | Boomi founded in Berwyn, Pennsylvania by Rick Nucci | ✅ Wikipedia (Boomi, LP) |
| 2003 | Mule, the open-source ESB, created by Ross Mason | ✅ Wikipedia (MuleSoft) |
| 2006 | MuleSource founded (Mason, Dave Rosenberg); SnapLogic founded by Gaurav Dhillon | ✅ Wikipedia (MuleSoft; SnapLogic) |
| 2007 | Boomi "first launched its services" | ✅ Wikipedia (Boomi, LP) |
| 2009 | MuleSource renamed MuleSoft | ✅ Wikipedia (MuleSoft) |
| 2 Nov 2010 | Dell announces acquisition of Boomi | ✅ Wikipedia (Boomi, LP) |
| 7 Mar 2011 | Gartner coins "Integration Platform as a Service" | ⚠ sibling ledger |
| 2013 | Workato founded (Vijay Tella, Gautham Viswanathan, Harish Shetty, Dimitris Kogias) | ✅ Wikipedia (Workato) |
| 2018 | Salesforce acquires MuleSoft for US$6.5B cash-and-stock | ✅ Wikipedia (MuleSoft) |
| 2 May 2021 | Francisco Partners + TPG agree to buy Boomi from Dell for US$4B | ✅ Wikipedia (Boomi, LP), citing Reuters |
| 18 Nov 2025 | Salesforce completes acquisition of Informatica (price reported ~US$8B) | ✅ completion / ⚠ price |
| 2026 | Boomi Autopilot in Early Access; MuleSoft MCP Servers released; Workato Enterprise MCP platform | ✅ homepages/docs (see dates in §13) |

Two observations fall out of that table and they are the backbone of §14. First, **the label arrived after the products**: Boomi had been running cloud integration since 2007, SnapLogic since 2006, and Mule's lineage since 2003 — the 2011 Gartner note named a market that already existed. Second, the vendors' own homepages in December 2026 barely use the word: Workato's title says "#1 iPaaS" ✅ but its headline product story is "Govern & Scale Enterprise AI"; SnapLogic's is "The Agentic Integration and Applied AI Platform" ✅; Boomi's banner is "Autonomous Integration Is Here" ✅. The category name is now a search keyword, not a self-description.

### 3.2 The Arc, in Five Movements

Wikipedia's own history of the pre-iPaaS world is a useful anchor for the first movement: before cloud computing, "integration could be categorized as either internal or business to business (B2B)"; internal integration went through "an on-premises middleware platform and typically utilized a service bus", B2B went through "EDI gateways or value-added network (VAN)", and "The advent of SaaS applications created a new kind of demand which was met through cloud-based integration" ✅ (Wikipedia, 2026-12-29). That is the whole origin story in three sentences.

**Movement 1 — on-premises ESB (2000s).** The bus, run by the bank. Owned, patched and paged for by the bank. Its taxonomy and its twenty-year record belong to [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §2.3–§2.4 and [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md); they are not re-litigated here.

**Movement 2 — cloud integration, before the acronym (2000–2011).** Boomi (2000; services 2007), SnapLogic (2006), and MuleSoft's Anypoint turn (post-2009) built the shape the category still has: a designer in a browser, a runtime you do not own, and a catalogue of connectors to SaaS applications. A widely repeated characterisation is that Boomi grew up largely bootstrapped before Dell bought it — **⚠ this guide could not verify the bootstrapped claim at a primary source this pass**, and states it only as the industry's usual telling. What is verified is the funding outcome: Boomi raised very little before Dell, in contrast to the venture-funded SnapLogic (US$165M round at ~US$1B in December 2021) and Workato (>US$200M Series E at US$5.7B in November 2021) ✅ Wikipedia.

**Movement 3 — the iPaaS label (2011–2016).** Gartner names the market; the vendors take the acronym; the enterprise buys it for SaaS connection, which is what the connector catalogue does well and what an ESB could never do cheaply. Wikipedia's own description of the market's centre of gravity is precise: "iPaaS used to be regarded primarily as an integration tool for cloud-based software applications, used mainly by small to mid-sized business. Over time, a hybrid type of iPaaS — hybrid-IT iPaaS — that connects cloud to on-premises, is becoming increasingly popular" ✅. That single sentence is the origin of §4's on-premises agent: the category had to grow a tunnel into the bank to be sellable to the bank.

**Movement 4 — low-code, automation, hyperautomation (2013–2023).** Workato (2013) reframed the buyer: not the integration architect but the operations team, and not "integrate" but "automate". The artefacts of this movement are visible on the current pricing pages as plan features — "Application integration and process automation", "Enterprise Workbots for Slack and Teams", "Test automation and RecipeOps" ✅ (workato.com/pricing). The industry word for the movement, *hyperautomation*, is a Gartner-framed term this guide did not verify this pass ⚠-knowledge; the observable fact is the product convergence (§9).

**Movement 5 — the agentic era (2024–2026).** Vendors relabel themselves as agent platforms and sell governance of agent credentials (§13). Verified anchors: Boomi's "Autonomous Integration Is Here. Boomi Autopilot, Now in Early Access" banner ✅; Boomi's Agent Management nav ✅; SnapLogic's AgentCreator released October 2023 and SnapGPT in August 2023 ✅ (Wikipedia, citing Business Wire and CDP Institute); Workato's Enterprise MCP platform in 2026 ⚠ (Wikipedia citing Workato's own product hub); MuleSoft MCP Servers release notes dated 17 December 2026 ✅ (docs.mulesoft.com).

**Which histories I verified and which I carry:** every founding year, acquisition and price in §3.1 is ✅ from Wikipedia's cited record this pass except the 2011 Gartner date (⚠ sibling ledger) and the ~US$8B Informatica price (⚠ reported). The "bootstrapped Boomi" and "hyperautomation" framings are ⚠ and marked as such wherever they appear.

---

## 4. The Architecture: Control Plane, Runtime, and the Agent

### 4.1 The Three Planes

Every iPaaS is the same three planes. The vendor's marketing names them differently; the engineer should name them consistently, because contract clauses attach to planes, not to product names.

| Plane | What lives there | Who operates it | Where it physically is |
|-------|------------------|-----------------|------------------------|
| **Control plane** | The designer, the flow definitions (the DSL or JSON), the connector catalogue and its metadata, connections and credentials, environment configuration, deployment, users and roles, the integration register if the vendor has one | **Vendor** | Vendor's cloud (usually multi-tenant) |
| **Runtime plane** | The execution engine — trigger listeners, the scheduler, the flow engine, the queue, the retry logic, the state store, the run-history store | **Vendor** (in the shape the customer bought — see §4.3) | Vendor cloud, or vendor cloud + customer network, or customer cloud |
| **Agent / gateway** | A small, vendor-supplied process inside the customer network that dials out to the runtime and proxies calls to internal systems | **Customer installs it; vendor (or customer) patches it** | Customer's data centre or VPC |

The single most useful sentence about this table: **the control plane stays the vendor's in every deployment shape.** Even "Private Workato", which "runs in your own AWS account", is "Fully managed by Workato" ✅ (workato.com/pricing, retrieved 2026-12-29) — you get your own compute tenant and your own account boundary, not your own control plane. The same is true of Azure Logic Apps Standard Hybrid, where "Workflows are powered by the Azure Logic Apps runtime, which is hosted on your infrastructure as part of an Azure Container Apps extension" ✅ — but "Workflow run history, inputs, and outputs are stored in the SQL database that you provide" ✅ (learn.microsoft.com limits page, last updated 30 October 2026), which is the closest thing in this category to genuinely owning your own evidence. That is an important nuance for banks: **the agent moves the runtime boundary; the run-history store is a separate decision that determines who holds your audit trail.**

### 4.2 What the Runtime Actually Does

From vendor documentation rather than marketing, the runtime's job list:

- **Trigger listeners** for schedules, webhooks/inbound requests, polling endpoints, and queue or event sources. Azure Logic Apps documents polling triggers that "get records by regularly making outbound calls to an endpoint", where "the outbound call is metered and billed as a single execution, whether or not the trigger fires or is skipped" ✅ (learn.microsoft.com, logic-apps-pricing, last updated 10 July 2026). n8n documents the same shapes from the other direction: "Trigger from webhooks, queues" is a Starter-plan feature ✅.
- **State.** In-flight state has to live somewhere. Azure: "Azure Logic Apps uses Azure Storage for any required storage transactions, such as using queues for scheduling trigger operations or using tables and blobs for storing workflow states" ✅; stateful versus stateless workflows are a first-class distinction in the Standard plan, with a stateless default run limit of 5 minutes and a stateful default of 90 days ✅ (limits page).
- **Retry and error handling.** Azure's retry policies are documented, and so is their price consequence: "an action that executes with 5 retries is metered and billed as 6 executions" ✅. n8n lists "Automatic retries" and "Error workflows" on every plan (including Starter) ✅.
- **Run history, for as long as you paid for.** n8n's table publishes the actual retention tiers: "Max execution log retention 7 days (Starter) / 30 days (Pro) / Unlimited (Enterprise)", "Max saved executions 2.5k / 25k / 50k" ✅ (n8n.io/pricing, 2026-12-29). Workato's Enterprise plan adds "Configurable log retention" and "Data masking and activity audits" ✅ — both are listed only on Enterprise, which is the pricing-page way of saying "audit evidence is a paid tier".
- **Monitoring.** Workato's Business plan includes a "Log service and dependency graph"; Enterprise adds "Automation HQ" and "Platform APIs" ✅. n8n puts "Stream logs to external services (e.g. Datadog)" and "Audit logging" in Enterprise only ✅.

### 4.3 The Three Deployment Shapes (with verified vendor terms)

**Shape 1 — fully hosted, multi-tenant.** The default. Workato plans "Business", "Enterprise", "Workato ONE" on the hosted multi-tenant platform ✅. Azure's Consumption plan is explicitly this: "Running in a multi-tenancy environment"; "All logic apps **across Microsoft Entra tenants** share the same processing (compute), storage, network, and so on" ✅ (learn.microsoft.com limits page). Note what that sentence means for residency, because it is unusually candid: in Consumption, workflows that don't touch agents have their data "replicated in the paired region" with geo-redundant storage enabled ✅. **A multi-tenant integration runtime replicates for durability in a way a single bank's audit may not have anticipated.**

**Shape 2 — hosted runtime plus an on-premises agent.** The bank-side tunnel. Three vendor terms verified this pass:

- **Workato on-prem agent (OPA)** — "you install an on-prem agent (OPA) that connects to Workato using outbound mutual TLS, so you can keep inbound ports closed" ✅.
- **Azure on-premises data gateway** — "a separate Azure resource that you create so that your logic app workflows can access on-premises data by using specific gateway-supported connectors. The gateway resource itself doesn't incur charges, but operations that run through the gateway incur charges, based on the pricing and billing model used by your logic app" ✅ (logic-apps-pricing, 2026).
- **SnapLogic's "GroundPlex or CloudPlex"** — named on the pricing page as two deployment options with "the price is the same" ✅; this guide did not read the definitions of either ⚠, so the terms are recorded as names only.
- **Boomi** — the runtime page markets "Flex Runtime" and carries the customer description "one control panel and a distributed runtime" ✅, with blog titles on boomi.com about "Which Boomi Hosted Runtime Is Right for Your Business?" and "Scaling Control Over Digital Sovereignty with Hosted Runtimes" ⚠ (titles only). Boomi's Atom/Molecule runtime names were **not** verified this pass and are not asserted here.

**Shape 3 — the runtime in the customer's cloud.** Verified terms:

- **Workato "Virtual Private Workato"** — "Workato ONE runs in a **single-tenant Workato cloud**. Fully managed by Workato." ✅ And **"Private Workato"** — "Workato ONE runs in **your own AWS account**. Fully managed by Workato." ✅ Region choice is separately documented: "customers can select a supported region for storing and processing automation data, including recipes, connections and job history" ✅.
- **Azure Logic Apps Standard** — single-tenant, "Integrated support for virtual networks and private endpoints" ✅, "Data stays in the same region where you deploy your logic app" ✅, and a **Hybrid** hosting option on "Your own infrastructure … an Azure Container Apps extension" ✅, with run history in "the SQL database that you provide" ✅.
- **MuleSoft Anypoint Runtime Fabric** — verified as an existing named product in the docs release notes ("Anypoint Runtime Fabric 3.0.44901", "Anypoint Runtime Fabric Command-Line Tool (rtfctl) BYOK 1.0.9801", 23 December 2026) ✅. Its deployment model was not read this pass ⚠; docs.mulesoft.com works and is where a buyer would verify it.

### 4.4 The Agent's Job — and What It Does Not Do

**What it does.** It opens an outbound-only connection (mTLS, per Workato's OPA documentation ✅), so no firewall rule is opened inbound; it makes the internal system reachable from the vendor runtime without exposing it; and it is the mechanism by which the *payload* need not be staged in the vendor's cloud if the connector can be proxied to it. It typically also handles credential custody for internal systems. In bank terms: **the agent is the door, and the door is the thing your security review must read**, because it is the only component in the picture with a network path into the core.

**What it does not do.** Four things, and every one of them has cost a bank money:

1. **It does not make the control plane on-premises.** Your flow definitions, the connector catalogue, the deployment record and the user list still live in the vendor's cloud, on the vendor's release cycle ✅ (§4.1).
2. **It does not exempt you from metering.** Azure is explicit: "operations that run through the gateway incur charges, based on the pricing and billing model used by your logic app" ✅. The tunnel is not a discount.
3. **It does not move the run history by itself.** If the vendor's run-history store is multi-tenant, the audit evidence still resides there; Azure's Hybrid option is the exception that proves the rule, because the docs call out the customer-provided SQL database explicitly ✅.
4. **It does not make you the operator.** Even in the "your own AWS account" shape, Workato states it is "Fully managed by Workato" ✅. The agent changes where the network ends; it does not change who is accountable for the flow engine's availability.

### 4.5 The Metadata Layer, the Queue, and the Monitoring Plane

Three small architectural facts that decide large arguments:

- **The metadata layer is the vendor's schema, not an open format you chose.** Flow definitions are stored in the vendor's own representation (recipes, XML, JSON, workflow definition language). Whether that representation exports into something portable is the entire question of §12's exit test and §14's lock-in argument; the honest position is that this guide found no vendor publishing a portable interchange format, and that the presence of a documented API (`Workato "Platform APIs"` ✅, n8n `Control n8n via API` ✅) is a control interface, not an export guarantee. These are different things.
- **The queue is usually invisible, and it is where your data actually rests.** Azure documents it (storage queues for trigger scheduling; "tables and blobs for storing workflow states" ✅). For most vendors the queue's location, retention and encryption are not published. If a bank has a residency obligation over *data at rest*, the queue and the run-history store are the two places the obligation lands, and neither appears in a pricing page.
- **The monitoring plane is the audit plane, and it is tiered.** Workato: log service on Business, "configurable log retention" and "data masking and activity audits" on Enterprise ✅. n8n: `stream logs to external services` and `audit logging` on Enterprise; `workflow history` 1 day (Starter) / 5 days (Pro) / 365+ days (Enterprise) ✅. Azure: run history retention 90 days default, configurable 7–365 days in Consumption; 90 days default in Standard ✅. A bank's "show me the flow that moved this customer record in March" question is answered or unanswered by the tier it bought, not by the platform capability.

---
## 5. The Connector Catalogue and the Long Tail

### 5.1 How Vendors Describe Their Counts (all counts are claims, dated)

| Vendor | Count as published | What it actually counts | Date |
|--------|--------------------|-------------------------|------|
| Boomi | "Boomi offers **1,000+** prebuilt connectors" (boomi.com/connectors FAQ); "Explore any of our **1,000+** prebuilt connectors" | Application connectors across CRM, ERP, cloud storage, data platforms, messaging | 2026-12-29 ✅ |
| Boomi (Agent Management nav) | "Give AI instant governed access to **1000+** enterprise applications" | The same catalogue, relabelled for agents | 2026-12-29 ✅ |
| Workato | "Connect to **17,000+** apps, APIs, databases, files, MCP servers" | Everything — including raw API endpoints, databases, files and MCP servers, not just packaged connectors | 2026-12-29 ✅ |
| SnapLogic | "over **1,000 Snaps** covering databases, cloud services, SaaS applications and enterprise systems" | Snaps (its connector unit) | Wikipedia, 2026-12-29 ✅ |
| Tray.ai | "Connect to **12,000+** services — Prebuilt connectors, plus HTTP connections to any app with an API" | Services reachable by connector *or* generic HTTP | 2026-12-29 ✅ |
| MuleSoft | "hundreds" | Not stated numerically on any page this guide could read (docs.mulesoft.com/connectors is a paginated index with no total) | ⚠ not verified |
| Celigo | No number published; "access to the Celigo Marketplace, with prebuilt connectors, templates, AI agents, and MCP servers" | Marketplace assets | 2026-12-29 ✅ (as an absence) |
| n8n | No number published; "All integrations (nodes) — Included" on every plan | Nodes | 2026-12-29 ✅ (as an absence) |

Three cautions that a procurement team should carry into an RFP. First, **the numbers count different things** — Workato's 17,000+ includes files, databases, raw APIs and MCP servers, so it is not comparable to Boomi's 1,000+ "prebuilt connectors"; Tray.ai counts "services" reachable by its HTTP connector as well as by a packaged connector. Second, **the same vendor's number moves in the label, not in the catalogue**: Boomi's nav says "1000+ enterprise applications" on one page and "1000+ enterprise tools" on another, same day ✅ — evidence that the count is copy, not a specification. Third, **this guide found no vendor publishing a connector count with a date and a definition** — so every number above is a claim, and the only valid comparison is a list of *your* named target systems, resolved one by one against the vendor's catalogue, with the connector tier (Standard vs Enterprise in Azure's model) recorded per system.

Two claims from the brief for this guide did not survive verification and are recorded as such: the "300+ connectors" figure attributed to Boomi was **not found anywhere on boomi.com this pass** (the connectors page says 1,000+; marked ❌ in §17), and MuleSoft's "hundreds" could not be tied to a number (⚠).

### 5.2 What a Connector Actually Is

Strip the marketing and a connector is an HTTP (or SFTP, or TCP, or JDBC) client with six jobs. This is the checklist to read a connector page against — none of it is exotic, and all of it is where implementations fail:

1. **Authentication** — OAuth 2.0 with refresh, API keys, basic auth, mTLS, JWT-for-SAP, AWS SigV4, and the awkward ones (SAML assertion for NetSuite, encrypted password for legacy). Vendor evidence that this is the hard part: Azure's connector tiers are split Standard versus Enterprise precisely by the protocols and systems involved, and Enterprise connectors are priced at 8× the Standard rate (§5.3).
2. **Schema and metadata** — does the connector know its own object model, or does it hand you a raw endpoint? Boomi states that "Each connector detail page includes supported operations, setup documentation, and use case examples" ✅; Azure distinguishes **built-in** connectors (running "directly and natively with the Azure Logic Apps runtime"), **managed** connectors (running "separately in Azure"), and **custom** connectors ✅ — three different levels of abstraction with three different price and residency consequences.
3. **Pagination** — the connector either handles `nextPageToken` for you or it does not. Azure's documentation is candid that "if the operation has to make 10 calls to finish getting all the data, the operation is still metered and billed as a single execution, despite making multiple calls" in Consumption, whereas in Standard "the operation is metered and billed *per call*" ✅ (learn.microsoft.com, logic-apps-pricing, 10 July 2026). **Same connector, same pagination, different invoice, purely because of the hosting plan.**
4. **Rate-limit and quota handling** — back-off on 429, concurrency caps per tenant, and whether the retry consumes your quota. Azure's retry metering (5 retries = 6 executions) ✅ makes this a cost question as well as a reliability question.
5. **Error mapping** — does a vendor API error surface as a structured exception, or as a truncated body in a log you pay to retain?
6. **Transformation** — mapping and schema validation. Azure: XSLT Maps of 8 MB in an integration account ✅; Boomi: "Data mapping tools" ✅.

### 5.3 Tiers, SDKs, and the Custom Connector

Every serious vendor sells a **custom connector** path, because the catalogue cannot reach the last 10%. Verified: Boomi offers "tools like the Connector SDK and OpenAPI support" ✅; Workato lists "Connector SDK" on the **Business** plan ✅; Azure supports custom connectors and bills them "at the Standard connector rate" ✅, and in single-tenant (Standard) workflows custom connectors may be built as "custom built-in connector operations" ✅.

The tier price signal is worth reading as a statement of intent. Azure's list rates on 2026-12-29: **Standard connector calls $0.000125, Enterprise connector calls $0.001** — exactly **8×** ($0.001 ÷ $0.000125 = 8). The vendor is telling you where its cost lands: SAP, SAP HANA, MQ, Dynamics, Oracle-type enterprise systems are the connectors that need real engineering and real support, and you will pay for them by the call. For a bank whose estate is core banking, SWIFT-adjacent systems and SAP, **the Enterprise connector tier, not the headline Standard rate, is the correct unit price** — a fact that changes a business case by an order of magnitude (§15 uses both).

### 5.4 The Long Tail

The last 10% of the estate is the expensive part. It consists of: systems with no API at all (RPA's territory, or a file drop); systems whose "API" is a 2009-era SOAP service behind an IP allowlist; systems the bank will not expose (the core, the HSM, the card management platform); and systems whose vendor API is versioned so aggressively that any connector is a moving target.

For the bank, the long tail is where the on-premises agent gets its justification, and it is where **build-vs-buy has to be counted honestly** (§15.5 does the arithmetic: of 40 connections, 36 standard, 4 built by the bank). The rule of thumb this guide will defend: *the catalogue covers the SaaS estate; it does not cover the bank's differentiating systems, and it never will, because the vendor cannot be paid enough to maintain a connector to your CICS region.*

### 5.5 The Connector Lifecycle, as a Supply Chain

Connectors are versioned, vendor-released software with a cadence of their own. Evidence from the vendor docs: MuleSoft's release-notes index on 17 December 2026 lists "SFTP Connector 2.8.1" alongside "API Manager 2.5.37" and "Google Model Armor Guardrails Policy" ✅; Azure maintains both "built-in" and "managed" connector vintages and documents that "Preview Enterprise connector operations follow the Consumption Standard connector pricing" ✅ (i.e. tier and maturity are separate axes). Boomi's FAQ directs users to a per-connector operations page ✅.

Three consequences for a bank's change control:

- **The vendor pushes connector behaviour changes into your production flows.** A connector upgrade that changes pagination defaults, retry semantics or a deprecation path is a production change you did not raise a CR for. The mitigation is contractual and procedural (§12): pin versions where the platform allows, read the release notes, and require notification windows in the contract.
- **A SaaS provider's API deprecation becomes your incident.** When Workday or Salesforce retires an API version, the connector (or your custom connector) must move. The vendor's connector will move; your *data mapping assumptions* will not, and that is the part that breaks silently.
- **The connector is a supply-chain dependency and should be risk-rated like one.** It is third-party code executing with your credentials against your systems, updated by a third party, whose attestations you are relying on. Cross-ref [../management/vendor_management_guide.md](../management/vendor_management_guide.md) for the risk-rating frame; §11 covers the identity dimension.

---

## 6. The Execution Model

### 6.1 Triggers

An iPaaS flow starts for one of four reasons, and the reason is an architectural choice with a price attached:

| Trigger type | Example, from vendor documentation | Consequence |
|--------------|-------------------------------------|-------------|
| **Schedule** | n8n documents the arithmetic: "a daily schedule would result in 30 or 31 executions per month, while one that runs every 5 minutes would result in about 8,600–8,900 executions monthly" ✅ | Predictable cost, unpredictable latency; polling costs whether or not there is data |
| **Webhook / inbound request** | Azure "Request trigger (inbound) and webhook-based triggers — Content size limit per 5-minute rolling interval per workflow: 3,145,728 KB" ✅ | Near-real-time; exposes an endpoint; ingress rate limits are real |
| **Event / queue** | Azure Service Bus and Event Hubs triggers; n8n "Trigger from webhooks, queues" (Starter) ✅ | Fan-out and parallelism; the runtime's concurrency is the constraint |
| **Polling with change detection** | Azure: a polling trigger make outbound calls "whether or not the trigger fires or is skipped" and is "metered and billed as a single execution" ✅ | The most common cost surprise in the category |

### 6.2 Orchestration Versus Event/Trigger-Based Flows

Two shapes, often confused:

- **Trigger-based flow** — one event or one record starts one run. The flow is a script: read, transform, write, log. Cheap per event, but the concurrency model is the platform's, and the failure model is "retry the run".
- **Orchestration** — one flow owns a sequence of steps across several systems, often with waits, approvals and compensation. Workato markets exactly this split on its homepage: "Orchestration — Deterministic orchestration across agents, MCPs, data, apps, APIs" ✅, and its Enterprise/ONE tiers add "Data Pipeline", "Event Streams" and "Agent Orchestration" ✅. In this shape, the runtime's state store and long-run limits become the constraint, and the audit question becomes "who approved the branch this flow took?"

The default that trips banks up is Azure's: "By default, triggers that return an array have a **Split On** setting that's already enabled. This setting results in … a workflow instance *for each* array item. All the workflow instances run in parallel … Billing applies to all trigger events whether the trigger state is **Succeeded** or **Skipped**" ✅. A single daily inbound array of 15 records silently becomes 15 runs, 15 retry domains, and 15 audit records. That is fine — and it must be a *decision*, not a default.

### 6.3 Synchronous and Asynchronous

Synchronous flows (an API caller waits) are bounded by platform timeouts; asynchronous flows (stateful, with waits and compensation) are bounded by run-duration limits. The public numbers, from learn.microsoft.com (last updated 30 October 2026) ✅:

- **Run duration**: 90 days default (stateful) / 5 minutes default (stateless) in Standard. Consumption: 90 days default.
- **Run history retention in storage**: 90 days default in both; configurable in Consumption between 7 and 365 days, with a documented caveat that if "a run's duration exceeds the current run history retention limit, the run is removed from the run history in storage" ✅. **That footnote is a bank's nightmare in one sentence: a long-running flow can outlive its own evidence.**
- n8n's equivalents are tiered by plan: max execution duration 5 minutes (Starter) / 40 minutes (Pro, Enterprise); concurrent executions 5 / 20–50 / 200+ ✅.

### 6.4 Mapping and Transformation

Transformation happens inside the flow, in a mapping artefact whose limits are published: Azure XSLT Maps 8 MB in an integration account ✅; integration accounts come in Basic/Standard/Premium at $0.42 / $1.37 / $1.37 per hour ✅ (the Premium tier is "Bring Your Own Storage"). The governance point: **a map is code**. It belongs in review, in version control, and in the integration register (§12) because it is where canonical-model decisions hide.

### 6.5 Retry, Failure Paths, Dead Letters, and Idempotency

- **Retry is metered and is therefore a cost control.** "The original execution plus each retried execution are metered. For example, an action that executes with 5 retries is metered and billed as 6 executions" ✅ (Azure). §15.3 turns this into arithmetic: a 10% failure rate with 5 retries adds 40.7% to that month's bill.
- **Failure paths should be explicit flows or error workflows.** n8n ships "Error workflows" and "Automatic retries" even on Starter ✅; Azure documents retry policies per action ✅.
- **Dead-letter handling is platform-specific and, in most iPaaS products, not a feature but a flow you build.** The queue-level dead-letter concept belongs to the messaging layer ([../banking/kafka_guide.md](../banking/kafka_guide.md), [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) lineage ⚠-knowledge) and an iPaaS flow that writes to a queue inherits the destination queue's DLQ, not one of its own. Treat "where does a permanently failed record go?" as a design question with a named owner.
- **Idempotency is yours.** Retry semantics in this category are at-least-once in effect: the same record can be processed twice (Split On parallel instances, a retried write, a duplicated webhook delivery). Nothing on any vendor page read for this guide promises exactly-once end-to-end ⚠-knowledge — which means the **idempotency key must live in your target system or your flow**, not in the platform's good intentions.

### 6.6 The Published Limits Table (claims, vendor-documented)

| Limit | Azure Logic Apps (documented) | n8n (pricing page) |
|-------|-------------------------------|--------------------|
| Actions per workflow | 500 ✅ | Not published as a limit (flows have "unlimited steps") ✅ |
| Nesting depth | 8 actions ✅ | Not published |
| Message size | 100 MB ✅ | Not published |
| Chunked message size per action | 1 GB ✅ | Not published |
| Max execution duration | 90 days stateful / 5 min stateless (default) ✅ | 5 min (Starter) / 40 min (Pro, Enterprise) ✅ |
| Concurrent executions | Managed by the platform; documented throughput limits ✅ | 5 / 20–50 / 200+ by plan ✅ |
| Run history retention | 90 days default, 7–365 configurable (Consumption) ✅ | 7 / 30 / unlimited days by plan; 2.5k / 25k / 50k saved executions ✅ |
| Workflows per region per subscription | 1,000 (Consumption); unlimited subject to hosting (Standard) ✅ | "Max active workflows: Unlimited" on all plans ✅ |

Everything in that table is a **vendor claim from a vendor document**, quoted with its date; it is not an industry standard and it will move. But it has one enormous virtue over the marketing pages: it is the only place a buyer can see the shape of the constraint.

### 6.7 The One Architectural Question

**Where does the flow's state live, and what happens to a flow that is mid-execution when the vendor has an incident?**

Work through it: a flow has three kinds of state — the definition (control plane), the in-flight execution (runtime state store), and the history (run-history store). For a hosted-managed deployment, all three are the vendor's, in the vendor's region, on the vendor's backup schedule:

- Azure documents that the runtime uses Azure Storage "for any required storage transactions, such as using queues for scheduling trigger operations or using tables and blobs for storing workflow states" ✅, and that in Consumption data is "replicated in the paired region" with geo-redundant storage ✅.
- Azure's Hybrid shape is the counter-example: "Workflow run history, inputs, and outputs are stored in the SQL database that you provide" ✅.
- Workato's published comparison is the honest summary of the managed model: with Workato, "Workato plans and tests platform recovery"; with a self-managed runtime, "You maintain and test recovery procedures" ✅ (workato.com/pricing, 2026-12-29).

Three conclusions follow, and they are the ones a bank's resiliency review should require documented: (1) an in-flight flow during a vendor outage is **not** resumable on your side unless you run the runtime (§4.3 shape 3); (2) your business continuity plan must name, per flow, the **fallback** — a manual procedure, a file drop, a batch script — and the *decision time* at which it is invoked; (3) your recovery test evidence is the vendor's DR report, which means **the DR report is a contract deliverable**, not a marketing asset. Cross-ref [../management/vendor_management_guide.md](../management/vendor_management_guide.md) for the fourth-party and exit dimensions.

---

## 7. The Price Mechanisms, and Why They Are the Architecture

### 7.1 The Four Meters, and the Fee Underneath Them

Every iPaaS invoice is a platform fee plus one or more of four meters:

| Meter | What it counts | Verified instance |
|-------|----------------|-------------------|
| **Per connection** | Each distinct endpoint, workspace, or "app" | Workato's Business plan explicitly includes "Unlimited workspaces, users, and connections" ✅ — i.e. the vendor *chose not* to meter connections, which is itself the proof that metering this way is a choice |
| **Per message / event / task / step / operation / call** | Each step, or each connector call | Azure: actions $0.000025/execution (first 4,000 free per subscription); Standard connector $0.000125/call; Enterprise connector $0.001/call ✅ |
| **Per run / execution** | Each start-to-finish run of a whole flow | n8n: 2.5K / 10K / 40K executions by tier, "with unlimited steps" ✅ |
| **Per user** | Named users or seats | Tray.ai markets "Unlimited builders and end users … No seats on any plan" ✅; n8n "Users: Unlimited" on all plans ✅ |

Plus the two structural items that decide the invoice more than any meter: the **platform fee** (per month, per tier) and **overage** (what happens when the quota runs out). n8n's table lists "Overage fees: Capped / Capped / Custom" by tier ✅ and its FAQ states that if you exceed quota "your workflows will continue running without interruption, but overage charges may apply if you do not upgrade" ✅. Boomi publishes an entry point — "**$99 per month plus usage, billed monthly**" for Pay-As-You-Go ✅ (boomi.com/pricing, 2026-12-29) — which is a platform fee with a usage meter bolted behind it.

### 7.2 What Is Published, and What Is Not

This is the part of the category where the brief and the evidence diverge, and it is worth being precise. **Some vendors publish list prices; the enterprise tier of most do not.** Verified on 2026-12-29:

| Vendor | Publishes | Not published |
|--------|-----------|---------------|
| Azure Logic Apps | Full list rates (actions, connector calls, retention, integration accounts, hosting tiers) ✅ | — |
| n8n | Four plans with prices, executions, limits, feature tables ✅ | Enterprise (contact sales) ✅ |
| Tray.ai | Free $0, Pro $500/month, Team from $2,000/month, Enterprise custom, "no seats" ✅ | Enterprise (custom) ✅ |
| Boomi | Pay-As-You-Go $99/month plus usage; 30-day free trial ✅ | Everything above that (contact sales) ✅ |
| SnapLogic | "transparent packages" (Essential, Professional, Enterprise One), unlimited data movement, "whether you deploy on GroundPlex or CloudPlex, the price is the same" ✅ | Any price number ✅ |
| Celigo | Three editions (Standard, Professional, Enterprise) and feature lists ✅ | Any price number — every CTA is "Get pricing" ✅ |
| Workato | Plan *names* and feature lists (Business / Enterprise / Workato ONE, plus Virtual Private and Private) ✅ | Any price: "Our team builds a quote around your needs. It covers the platform plan, usage credits, and any add-ons." ✅ |
| MuleSoft | — | mulesoft.com was blocked this pass ⚠ |

The Workato case deserves quoting because it is the clearest statement of the enterprise pricing model in this category: the FAQ asks "**What goes into my quote?**" and answers that the quote covers "the platform plan, usage credits, and any add-ons" ✅; and "What is a credit?" answers "A credit is one single unit of usage across every Workato product, so one balance covers everything you run" ✅. So Workato's meter is not per connection, per user, per message or per run *individually* — it is a **vendor-defined credit that the vendor declines to define publicly**, linked only to a docs page. For a bank, that is the single most important pricing negotiation in the deal: **a credit whose conversion rate you cannot compute from public information is a rate the vendor can change.**

### 7.3 The Consequence: the Meter Is the Architecture

Read the meters as design constraints and each one flips an architecture decision:

- **Per-message or per-operation pricing turns a retry storm into an invoice.** Azure's own arithmetic: 5 retries = 6 executions ✅. A flaky downstream API does not just cause incidents, it causes spend. Architecture response: circuit-breakers *inside* the flow, idempotent targets, and a hard cap on retry attempts — which is to say, your flow design is partly a cost design.
- **Per-call (not per-execution) pricing punishes chatty and paginated flows.** In Azure Standard, "the operation is metered and billed *per call*, not per execution", so 10 pages of pagination is 10 charges ✅. In Consumption it is one ✅. Architecture response: **choose the hosting plan by measuring your flows' call profile, not by comparing tier names.** This single fact is the most useful thing in Azure's pricing documentation and it is invisible on the pricing page.
- **Per-connection pricing punishes the enterprise with 50 connections** — and, perversely, punishes the *consolidation* a bank wants: every flow that needs a new SaaS endpoint is a new line on the invoice, so a platform team is quietly motivated to keep point-to-point flows and avoid the shared connection. Architecture response: negotiate a connection pool, not a connection count; and ask for the vendor's list of what constitutes a "connection" in writing.
- **Per-run pricing rewards big flows and punishes decomposition.** n8n is explicit that "An execution is a single run of your entire workflow. It doesn't matter how many steps are in the workflow or how much data it processes. It's still a single execution" ✅, and claims "n8n workflows you can do things in a single execution that would take 10,000 operations in other tools" — quoted verbatim 2026-12-29 ✅, but flagged ⚠ as a vendor claim. The *architecture* consequence: on a per-run meter, modular design is a cost, so the vendor's meter fights the modular design that your governance needs.
- **Per-user pricing fights least-privilege.** If seats are the meter, the pressure is to share a login. Tray.ai and n8n both removing seat metering is a genuine architectural gift to a security team ✅.
- **Agent counts get metered even when connections do not.** Tray.ai Team includes "3 on-premises agents", Enterprise "Unlimited on-premises agents, with managed site-to-site VPN" ✅. High availability *requires* at least two agents per zone. **HA is a paid feature.** Ask for it to be priced explicitly as such rather than discovered at design review.

The rule that closes the section: **the meter is not a commercial detail that procurement settles after the architecture is chosen. The meter determines which architectures are affordable, and therefore it is chosen with the architecture.**

---
## 8. The Vendor Landscape

### 8.1 The Table

Ownership and founding facts are verified where a ✅ appears; "not verified this pass" means exactly that, and no founding year or price is asserted for those rows. The "strongest at" column is this guide's reading of vendor-published material, not an analyst rating, and should be read as opinion.

| Vendor | What it is | Who owns it | Strongest at (opinion) | Caveat |
|--------|-----------|-------------|------------------------|--------|
| **MuleSoft** | Anypoint Platform: integration, API management, Mule runtime; now also agent tooling ("Agent Fabric", "Agent Networks", "MuleSoft MCP Servers" in docs ✅) | Salesforce — acquired 2018 for US$6.5B cash-and-stock ✅ Wikipedia | The ESB-heritage enterprise integration and API estate; the deepest "developer-first" story | mulesoft.com blocked this pass ⚠; docs read instead. Highest lock-in risk of the set (proprietary flow DSL, deep Salesforce coupling) |
| **Boomi** | Boomi Enterprise Platform (integration, API management, data, agents); "Flex Runtime"; Pay-As-You-Go from $99/month plus usage ✅ | Francisco Partners + TPG Capital — agreed 2 May 2021, US$4B, from Dell ✅ Wikipedia; founded 2000 in Berwyn PA, services launched 2007 ✅ | Mid-market breadth and time-to-value; low-code mapping; a very large connector catalogue (1,000+ ✅) | Private-equity ownership since 2021 ✅; no IPO found in the Wikipedia record retrieved 2026-12-29 ⚠ (checked, not found — not evidence it cannot happen) |
| **Workato** | Enterprise automation platform: iPaaS, API Management, Data Orchestration, AI Control Plane sold independently ✅; Workato ONE adds Agent Studio, Agent Orchestration, Enterprise Context, Agent Hub, MCP Proxy ✅ | Private, venture-backed; founded 2013 ✅; >US$200M Series E at US$5.7B (Nov 2021) ✅; acquired DeepConverse (Mar 2025) and XMAD.ai (Aug 2025) ✅ Wikipedia | Enterprise automation and the "recipe" low-code model; the most complete governance packaging (credits, environments, DR table) ✅ | No public list prices ✅; the credit meter is vendor-defined ✅; "17,000+" counts APIs and MCP servers, not just connectors ✅ |
| **SnapLogic** | Data and application integration (iPaaS), API management, "SLIM" legacy moderniser, AgentCreator, Enterprise MCP ✅ | Private; founded 2006 by Gaurav Dhillon (ex-Informatica) ✅; US$165M round at ~US$1B (Dec 2021) ✅ Wikipedia | Data-heavy integration (its Snaps count "over 1,000" ✅) and legacy-pipeline migration | Package pricing published in shape, not in numbers ✅; "GroundPlex/CloudPlex" terms not defined on the page read ⚠ |
| **Informatica (from Salesforce)** | Data integration heritage plus iPaaS; site now branded "Informatica from Salesforce" with "© 2026 Salesforce, Inc." ✅ | Salesforce — acquisition completed 18 Nov 2025 per informatica.com news release ✅; ~US$8B reported ⚠ | Data integration / data management depth; now inside the Salesforce commercial envelope | Two integration platforms under one owner (MuleSoft and Informatica) is an obvious rationalisation question for any bank buying both ⚠ (analysis) |
| **Celigo** | "AI-powered integration platform"; editions Standard / Professional / Enterprise ✅; API management as a companion product ✅ | Private; founder and CEO Jan Arendtsz ✅; Redwood City HQ ✅; investors Omers, TVC Capital, NewSpring ✅ (celigo.com/about-us) | Mid-market SaaS-to-SaaS and B2B/EDI-style flows; user-friendly positioning | No list prices ✅; founding year not on the about page ⚠ |
| **Jitterbit** | iPaaS / API / EDI portfolio | Not verified this pass ⚠ | — | Excluded from any claim in this guide for want of a fetch ⚠ |
| **Azure Integration Services / Logic Apps** | Consumption (multi-tenant) and Standard (single-tenant) logic apps; built-in, managed and custom connectors ✅ | Microsoft | Published limits, published rates, and honesty about multi-tenant sharing ✅; the natural successor to BizTalk (per the sibling guide's ledger) | Consumption is explicitly multi-tenant with cross-tenant shared compute ✅ and paired-region replication ✅; agent data "can originate from any region" ✅ — a real residency caveat |
| **Oracle Integration Cloud** | Oracle's cloud integration service | A product of Oracle ⚠ (not fetched this pass) | Presumed Oracle ERP/HCM estate fit ⚠ | No verified facts this pass ⚠ |
| **SAP Integration Suite / Cloud Platform Integration** | SAP's integration suite | A product of SAP ⚠ (not fetched this pass) | Presumed SAP estate fit ⚠ | No verified facts this pass ⚠ |
| **Microsoft Power Automate / Power Platform** | Desktop and cloud automation; owned by Microsoft | Microsoft | See [microsoft_power_platform_guide.md](microsoft_power_platform_guide.md) — not re-taught here | Its own limits page exists (learn.microsoft.com/power-automate/limits-and-config) ✅ but is out of scope |
| **n8n** | Fair-code workflow automation; Community Edition self-hosted; hosted cloud in Frankfurt ✅ | n8n (company) — GitHub repo shows 215,841 stars on n8n.io/pricing ✅ (as displayed 2026-12-29) | Published prices and published limits ✅; self-hosting that a bank can actually audit | Business plan is self-hosted only ✅; 5-minute execution cap on Starter ✅; "unlimited steps" is a claim ✅ |
| **Tray.ai** (formerly Tray.io ✅) | Agentic automation platform; "no seats" ✅ | Not verified this pass ⚠ | Published prices, published include-lists, data residency US/EU/APAC on Enterprise ✅ | Smallest verified footprint in this survey; treat the price list as current only as of 2026-12-29 |
| **Make / Zapier** | SMB automation | Not verified this pass ⚠ | — | Named here for completeness only; no claims made ⚠ |

### 8.2 The Analyst Frame

What a Gartner Magic Quadrant for iPaaS is: a vendor-evaluation grid (Leaders, Challengers, Visionaries, Niche Players) on two axes — completeness of vision and ability to execute — with a companion *Voice of the Customer*. **This guide could not read any Gartner document** (gartner.com blocked, and gartner.com returned an internal scraping error for the dispatcher). What can be verified is what vendors say about it, which is enough for one conclusion:

- **The iPaaS Magic Quadrant still exists in 2026.** Workato's homepage carries "2026 Gartner® Magic Quadrant™ for Integration Platform as a Service" with the claim "8x a Leader, 3x Furthest in Vision" ✅; Tray.ai's pricing page claims "3× Visionary — Gartner Magic Quadrant for iPaaS, 2024, 2025 and 2026" ✅; Celigo's about page displays a "Gartner Magic Quadrant Visionary for iPaaS" badge ✅; SnapLogic claims a Leader position in the "2026 Magic Quadrant for Data Integration Tools" ✅. All four are **vendor-hosted** analyst claims and are labelled as such — but they converge on a dateable fact: **the category has not been renamed at the analyst house; there is still a 2026 iPaaS MQ.** That falsifies the tidy story that "the category was renamed because the old name stopped selling" (see §17, and §14 for the nuanced version).
- **An adjacent quadrant has appeared.** Boomi's blog headline: "Boomi Named a Visionary in First-Ever Gartner® Magic Quadrant™ for AI Agent Management Platforms" ✅ (vendor-hosted blog, headline only — the report was not read). Workato separately displays "2026 Gartner® Voice of the Customer for Business Orchestration and Automation Technologies" ✅. So the analyst response to the agentic turn is not to rename iPaaS but to add a **new** category beside it — which is exactly the pattern that happened when iPaaS was added beside ESB.
- **Forrester is in the same place**: Workato cites "The Forrester Wave™ Integration Platforms As A Service, Q3 2025" ✅ (vendor-hosted claim).

The buyer's reading: the analyst frame is still "iPaaS", with a new "AI agent management" frame growing beside it. **Vendors are positioning for two quadrants at once, which means the sales deck in 2027 may be for a product you did not evaluate in 2026.**

### 8.3 Who Owns Whom — and Why It Matters to a Bank

The ownership map (verified above): Salesforce owns MuleSoft and Informatica; Francisco Partners + TPG own Boomi; Microsoft owns Azure Integration Services and Power Automate; the rest of this survey (Workato, SnapLogic, Celigo, n8n, Tray) is privately held. Two consequences for a bank's vendor management:

1. **Two of the four largest names in enterprise integration now have the same owner.** A bank that standardises on MuleSoft for API-led connectivity and Informatica for data integration is, after November 2025, buying from one counterparty twice ✅ — a concentration risk and a negotiating advantage, and a question worth asking the vendor directly.
2. **Private-equity ownership is a roadmap fact.** Boomi's owner has been a PE consortium since 2021 ✅; PE ownership typically implies a liquidity event on a horizon (⚠-knowledge, not a claim about Boomi's actual plans — no IPO was found in the record retrieved 2026-12-29 ⚠). Contractual protection against ownership change (change-of-control, exit assistance, escrow, transition timelines) belongs in [../management/vendor_management_guide.md](../management/vendor_management_guide.md)'s frame.

---

## 9. The Distinctions, and the Convergence

### 9.1 The Distinction Table

| Category | The one question it answers | Where the runtime lives | Typical artefact |
|----------|-----------------------------|-------------------------|------------------|
| **iPaaS** | "How do we connect this SaaS app to that one, without installing anything?" | Vendor's cloud (plus an agent at the boundary) | The flow + the connector |
| **ESB** | "How do we mediate and transform between our own services, centrally?" | Yours — you run and page for it | The mediation route / orchestration |
| **API management** | "How do we expose, secure, version and meter an API?" | Usually the vendor's or yours (a gateway), at the edge | The API product, policy, portal |
| **ETL / ELT** | "How does bulk or changed data move into a warehouse or lake?" | Yours or the vendor's data plane | The pipeline / job |
| **RPA** | "How do we automate a task that has no API?" | Your desktop/VM fleet | The bot |
| **Embedded integration** | "How does *our* product ship integrations we do not have to build?" | The embedding vendor's platform, sold OEM | The embedded platform + OEM licence |
| **Workflow / BPM** | "How does a long-running, human-approved process move?" | Yours (or the vendor's workflow service) | The process model, tasks, timers |

The distinctions that matter most in a bank: **iPaaS versus ESB** is a difference of *operator* (the taxonomy belongs to [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §3.3); **iPaaS versus API management** is a difference of *purpose* even when one vendor sells both (§2.3); **iPaaS versus ETL/ELT** is now a difference of *provenance* rather than capability, because both ship each other's features (Workato's Business plan includes "ETL, ELT, and reverse ETL" ✅; SnapLogic markets "unlimited data movement" ✅). **Embedded integration** deserves a line because a bank will meet it inside its own vendors: Boomi sells "Embedded — Integrate capabilities into your own solutions" ✅; SnapLogic has an "OEM/Embedded" programme ✅; Tray.ai lists "Embedded integrations" on Enterprise ✅. The bank's question about an embedded integration is not "is it an iPaaS?" but "whose third-party risk assessment covers it, and what happens to my data when my SaaS vendor's embedded platform has an incident?"

### 9.2 The Convergence, Quoted From the Homepages

Three homepages, read on 2026-12-29, tell the same story with different nouns:

- **Boomi**: banner "🚀 **Autonomous Integration Is Here.** Boomi Autopilot, Now in Early Access" ✅; nav split into Platform, **Agent Management** (Agent Control Plane, Agentstudio, Boomi Connect, AI Gateway, Orchestrate), Data Management, API Management, Integration & Orchestration ✅; headline "Put AI into action." ✅; "The leader in the iPaaS Industry" still present further down the same page ✅.
- **Workato**: page title "**Govern & Scale Enterprise AI on the #1 iPaaS**" ✅; top-level nav split into "Control Plane" (Governance, Token Economics, AI Models) and "Execution Plane" (Orchestration, Context Graph, Connectivity, One Runtime) ✅; "Connect to 17,000+ apps, APIs, databases, files, MCP servers" ✅; and its pricing FAQ confirming that iPaaS, API Management, Data Orchestration and **AI Control Plane** are each purchasable separately ✅.
- **SnapLogic**: "**The Agentic Integration and Applied AI Platform**" ✅; "The only Agentic Integration and Applied AI Platform." ✅; "The iPaaS built for the agentic enterprise" ✅; "Every app, all data, any agent. Zero anarchy." ✅; nav splits into Integration (Data Integration, Application Integration, API Management, SLIM) and AI Development / AI Runtime & Orchestration (AgentCreator, SnapGPT, SnapCode, Enterprise MCP, SnapLogic MCP Server) ✅.

Note the structural sameness: **every one of them now sells a control plane, an execution plane, and a data/context layer, with an API/gateway product bolted on.** Boomi's nav has four data products (Data Hub, Meta Hub, Knowledge Hub, Agent Context) ✅; Workato's has a "Context Graph" ✅; SnapLogic has "Enterprise MCP" ✅. This is the same convergence that produced "iPaaS + API management" bundles a decade ago, repeated with "AI control plane" as the new bundle item.

### 9.3 What Convergence Means for a Buyer

Two sentences, and this is the whole point of the section:

1. **The label is a sales tool.** In December 2026 every major vendor's homepage would have you evaluate "agentic integration"; the products beneath the label are the same connector catalogue, flow engine, runtime and control plane they sold in 2024, with new names on the navigation bar.
2. **The runtime boundary is the fact.** Who runs the flow engine, where the state lives, what the logs say, what exports — the questions of §4 and §12 — are unchanged by the rebranding and are still the only questions that produce a defensible answer at an audit committee.

---

## 10. The Bank's Constraints

The constraints below are the ones that decide whether a bank's iPaaS can survive a supervisor's question. Regulatory instrument ownership sits with [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) and contract/exit mechanics with [../management/vendor_management_guide.md](../management/vendor_management_guide.md); this section states the *technical* facts that feed them.

### 10.1 Data Residency — Where the Flow Runs, Where the Payload Sits

Three different locations have to be asked about separately, and vendors answer only the first by default:

1. **Where the runtime executes.** Workato: "customers can select a supported region for storing and processing automation data, including recipes, connections and job history" ✅; and "Private Workato" puts the runtime in "your own AWS account" ✅. n8n: "For hosted plans, data is stored within the EU, on servers located in Frankfurt, Germany. For self-hosted plans, it's wherever you decide to host n8n" ✅. Tray.ai: "Data residency in the US, EU, or APAC" on Enterprise ✅. Azure Standard: "Data stays in the same region where you deploy your logic app" ✅.
2. **Where the payload rests, even briefly** — the queue and the run-history store (§4.5). Azure Consumption documents that data is "replicated in the paired region" and that geo-redundant storage is enabled for high availability ✅, and that "All logic apps **across Microsoft Entra tenants** share the same processing (compute), storage, network" ✅. This is the shape of a residency argument a bank will lose: the region is right, the *replication* is not what a strict reading of the obligation expects.
3. **Where the agent's data goes.** Azure states that "Any agents in a workflow use an Azure OpenAI model that can originate from any region, so data residency isn't guaranteed for the data that the model handles" ✅. That sentence, printed by the vendor, is the single most useful sentence in this guide for anyone signing off on agentic flows in a bank: **an AI node can silently move your data across a region boundary.** (See §13.)

### 10.2 Egress, and the Cloud-Connector Path

The egress path from the bank to the vendor is a firewall change, a data-transfer review, and — if the bank runs Private/own-account deployments — a cloud landing zone decision. Two specifics worth naming: the on-prem agent uses "outbound mutual TLS, so you can keep inbound ports closed" ✅ (Workato OPA), which is the pattern a security team should require *in writing*; and the agent count is metered (Tray.ai: 3 agents on Team, unlimited on Enterprise ✅), so **high availability of the tunnel is a pricing negotiation** (§7.3).

### 10.3 PII Crossing a Third-Party Multi-Tenant Runtime

Every customer record that transits a flow transits the vendor's runtime, and the question is what of it is retained. Vendor-published controls: Workato Enterprise adds "Data masking and activity audits" and "Configurable log retention" ✅; n8n Enterprise adds "Execution data redaction" and "Extended data retention" ✅; Azure lets a bank cap run-history retention at the low end (7 days minimum in Consumption, 90 days default) ✅. None of these is a substitute for the contract term that says **whether inputs and outputs are stored at all, in which region, for how long, and who can read them** — and that term must be written down, because the platform default (a 90-day run history retaining full inputs and outputs, per Azure's own documentation ✅) is a data-retention decision the bank did not consciously make.

### 10.4 The On-Premises Agent as "the Door"

For the security review, the agent is the single component with an inbound path to the core. Its control properties, as published: outbound-only mTLS ✅; gateway resource itself free in Azure but "operations that run through the gateway incur charges" ✅; and in Azure's case the gateway is "a separate Azure resource" that must be created and governed ✅. The review questions are the ones §16 asks: which systems can it reach, with which credential, logged where, patched by whom, and what happens to the flows that need it during a vendor outage (§6.7).

### 10.5 Logs and the Audit Trail

Retention is a paid tier in every product surveyed (§4.5): Workato's configurable retention and masking are Enterprise ✅; n8n's audit logging and external log streaming are Enterprise ✅; Azure defaults to 90 days with a documented caveat that a run exceeding retention is **deleted from run history** ✅. A bank that needs a seven-year evidence trail must design for export — "Stream logs to external services (e.g. Datadog)" (n8n Enterprise ✅), "Platform APIs" (Workato Enterprise ✅), or the Azure storage account of your own — because **the platform is not an archive, it is a buffer**.

### 10.6 Outsourcing Obligations

Two frames apply and both are owned elsewhere: the MAS outsourcing expectations and notices (cross-ref [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md)), and — for a bank with an EU presence — the DORA ICT third-party risk rules ⚠-knowledge (named, not verified this pass; instrument map belongs to the MAS sibling). What this guide contributes is the technical hook: **a multi-tenant flow engine is a material outsourcing arrangement if it carries customer data, because the vendor's control plane, runtime and logs are three separate services in the regulator's eyes** — the vendor's uptime (availability), the vendor's residency (data), and the vendor's retention (records) are three different risk assessments, and a bank's outsourcing register should have a line for each.

### 10.7 The Question a Bank Must Answer in Writing

**"What is the vendor's role in your regulatory perimeter, and what is your exit?"** Concretely, in a document the board can read:

- Is the vendor a **material service provider** for this flow, and under which instrument? (Instrument map: MAS sibling guide.)
- Which flows carry personal or regulated data, and which of them are **non-exportable**?
- If the vendor were unavailable for 30 days, which of those flows has a written manual fallback, who invokes it, and how long is the decision window?
- If the contract ended tomorrow, **what is the export artefact, in what format, and has it been produced once in a test** (§12.6)?
- Who holds the evidence (logs, run history, attestations), where, for how long, and under what clause?

If a vendor cannot support those five answers with documents, the pilot is not ready to leave the lab.

---
## 11. Security, Identity and the Non-Human Identity Problem

The discipline of non-human identity — service accounts, credential lifecycles, workload identity, the fact that a machine identity is an attacker's favourite because nobody gives it a birthday card — belongs to [non_human_identity_guide.md](non_human_identity_guide.md) and is not re-derived here. What this section owns is the **specific way an iPaaS multiplies it**: every flow is a machine identity with a credential, every connection is a credential store the vendor now holds, and every connector is code the vendor updates.

### 11.1 Authentication: the Connector's Real Work

The connector's job list in §5.2 starts with auth, and that is where a bank's security review should start too. The patterns an iPaaS must support, in the order a bank cares about them: OAuth 2.0 **client credentials** (machine-to-machine, no human, refreshable) for SaaS APIs; **JWT bearer / assertion** flows for SAP-class systems; **mTLS** where the counterparty demands it; and API keys for the residue. What a bank must *require* of the vendor:

- **Token rotation and refresh without manual re-entry** — a flow that fails at 02:00 because a refresh token expired is a change request, not an incident.
- **Least-privilege scopes per connection** — and a record of which scopes were granted, by whom, when. This is an authorisation question that the *vendor's* console must be able to answer, because the grant happens there.
- **No shared service accounts across flows.** The tempting pattern (one "integration" user with broad rights, used by forty flows) is the single most common finding in this category, and it is exactly the per-seat-pricing pressure of §7.3 producing a security failure.

### 11.2 Secrets Vaulting — Whose Vault

The vendor will offer its own encrypted credential store; the bank will want its own. What is verifiable: n8n includes an "Encrypted credential store" on every plan (including Starter) ✅ and "External secret store integration" **only on Enterprise** ✅, with "Credential sharing" on all plans ✅ and "End-user credentials (preview)" on Enterprise ✅. Azure's connections are Azure resources with their own access model, and the docs distinguish connector operations that run "natively with the Azure Logic Apps runtime" from those that "run separately in Azure" ✅ — i.e. **the credential's custodian differs per connector type**, which is a residency-and-audit fact as much as a security fact. The rule: **if the vault is not yours, the rotation policy is the vendor's**, and your contract must specify rotation, break-glass and revocation response times.

### 11.3 Tenant Isolation — a Vendor Claim to Be Read, Not Assumed

Multi-tenancy means your flow's payload, credentials and run history share infrastructure with other customers'. Azure is unusually explicit: in Consumption, "All logic apps **across Microsoft Entra tenants** share the same processing (compute), storage, network, and so on" ✅. Against that, Workato's Enterprise plan lists "**Per-customer encryption keys, rotated hourly**" ✅ — a strong claim, on a pricing page, not in an audit report. That is the model for how a bank should treat it: **isolation claims must be tied to evidence you can read** (the vendor's SOC 2 report, ISO 27001 certificate scope, penetration test summary, and the key-management description), not to the pricing page. Boomi's nav has a "Security & Compliance" entry at boomi.com/compliance ✅ (referenced; its content was not read this pass ⚠). Cross-ref [../management/vendor_management_guide.md](../management/vendor_management_guide.md) for the assurance-evidence clause.

### 11.4 IP Allowlisting and the Network Edge

Two edges, two mechanisms: the **inbound** edge (webhook triggers — Azure publishes its outbound/inbound IP lists per region ⚠-knowledge, and the limits page linked from Azure includes "Outbound IP addresses" tables per region ✅ as a pattern) and the **outbound** edge to the bank (the on-prem agent's outbound mTLS ✅). A bank that allowlists vendor IPs should note that in a multi-tenant SaaS the address pool is shared and changes: allowlisting is a *latency* control, not a *trust* control. The trust control is mTLS plus per-connection identity.

### 11.5 The Connector as a Supply Chain

Restated from §5.5 as a security issue rather than a change-control issue: connectors are third-party code that (a) executes with your credential, (b) is updated on the vendor's cadence, (c) is often shared infrastructure across tenants — Azure states managed connectors "run separately in shared global Azure" ✅ — and (d) may be at different maturity levels simultaneously ("Preview Enterprise connector operations follow the … Standard connector pricing" ✅ implies preview and GA connectors coexist). The controls a bank should ask for: a connector release-notes feed, a notification window for breaking changes, version pinning where available, and an inventory of which connector version each production flow uses.

### 11.6 The Non-Human Identity Sprawl, in Numbers

Do the count for a mid-sized estate: 40 connections × an average of one credential each = 40 machine identities held by the platform; 3 flow environments (dev/test/prod) × 40 = **120 credential instances** if environments are isolated the way Workato's Business plan promises ("Development, test, and production" ✅) and n8n's Enterprise promises ("Multiple environments" ✅); plus agents, plus custom connector API keys, plus the platform's own service principals. Two consequences: **the integration register (§12.4) is an identity register**, and **the offboarding of a SaaS application is now a four-part task** — delete the connection, rotate the credential, remove the flow, and remove the identity from the target system. If that last step is skipped, a "decommissioned" integration keeps a live credential in a vendor's vault.

---

## 12. The Governance Operating Model

This is the section the thesis says is the bank's real exposure: not the vendor's uptime but the fact that integration logic now lives outside the change-control regime the audit requires. The operating model below is the remediation, and each item names the vendor capability (or absence) that makes it necessary.

### 12.1 Flow Ownership and Naming

Every flow needs one named owner, one business purpose, one counterparty, one data classification. Naming convention that works: `<domain>-<source>-to-<target>-<verb>-<env>`, with the domain being the accountable business unit. The vendor will not enforce this; the vendor's names are colourful ("recipes", "Snaps", "logic apps", "workflows") and the platform's search is usually by name only. **The integration register is the only artefact that can make sense of a 400-flow estate** — and no vendor surveyed publishes an estate-wide register export as a first-class feature; the export path is the platform API or a script (§12.5).

### 12.2 Environments

Verified capabilities: Workato's Business plan includes "Development, test, and production" ✅ and "Test automation and RecipeOps" ✅; n8n's **Business** plan (self-hosted only ✅) includes "Multiple environments" ✅; Tray.ai's Team plan includes "Deploy from CI, and 3 on-premises agents" ✅; Azure Logic Apps Standard supports local development on Windows, Linux and Mac with a containerised runtime ✅. What this means for a bank: **environment separation is a paid feature in most of this category, and on n8n it is specifically a self-hosted Business-plan feature.** A dev/test/prod requirement in an RFP disqualifies the cheaper tiers of every product on the list; the RFP should price it explicitly.

### 12.3 Source Control for Flows — the Question That Decides the Exit

The question is not "does it have version control" but "**is the flow's source of truth in git, or in the vendor's database?**"

- n8n: "Version control using Git" appears on Business (self-hosted) and Enterprise ✅, and n8n's feature table lists "Workflow history", "Workflow Diff", "Named Versions" as premium features ✅. On the self-hosted product the workflow definitions sit in a database **you** run — which is the strongest position in this survey.
- Azure Logic Apps Standard: "The Logic Apps Standard plan supports local development on Windows, Linux and Mac, offers a new layout engine that supports complex workflows, and enables custom connector extensions" ✅, and the project configuration lives in files ("Edit app and environment settings for logic apps in single-tenant Azure Logic Apps") ✅ — i.e. code-first and source-controllable, with an ARM/Bicep deployment path (the limits page documents changing settings "via ARM template") ✅.
- MuleSoft: the flow is XML in a Mule application, held in a git repo and deployed by pipeline — the most conventional software-engineering model of the set ⚠-knowledge (supported by docs.mulesoft.com pages on Studio, MUnit testing and deployment strategies ✅ as product names, but the git workflow itself was not read this pass).

The test for any candidate: **can a branch, a pull request, a code review and a pipeline deploy a flow change?** If the answer is "the designer has an audit log and a restore button", the bank has audit evidence of *who clicked*, not of *what was reviewed* — and §14 will press exactly that point.

### 12.4 The Integration Register

A register with one row per flow, and these columns: flow ID; name; owner; business purpose; source and target systems; **counterparty** (which third party's data, if any); data classification; credentials/identity used; trigger type; volume per month; meter (which pricing unit it consumes); log retention; environment list; **export status** (see §12.6); DR/fallback procedure; last review date. It is the same register a bank needs for an outsourcing inventory (cross-ref [../management/vendor_management_guide.md](../management/vendor_management_guide.md)) and for its identity inventory (§11.6). No vendor provides this out of the box for a multi-vendor estate; it is built by the platform team and kept current by the change process.

### 12.5 Change Control: Four Eyes, and the Same Gate as Code

The concrete mechanism: flow changes enter the same change process as application changes — ticket, review, test evidence, approval, deployment window. What the vendor gives you to make that possible: n8n's "Workflow Diff" ✅ and "Deploy from CI" (Tray.ai) ✅; Azure's YAML/ARM deployment and local dev ✅; Workato's "Platform APIs" and "Automation HQ" on Enterprise ✅. What the vendor does **not** give you: a guarantee that a connector upgrade will not change production behaviour (§5.5). So the change calendar must include **vendor-induced changes** as a category, with a standing agenda item: read the connector release notes for every connector in the register.

### 12.6 The Exit Plan and the Export Test

This is the thesis's corollary turned into a test, and it should be run **before** contract signature, not at renewal:

> Produce, from a production flow, a complete export — the flow definition, its mappings, its connection metadata (not secrets), its schedule and its dependencies — in a form a second platform can parse. Time it. Read it. Hand it to an engineer who did not build the flow and ask them to explain what it does.

What this guide found: n8n can export workflow JSON (community edition, self-hosted, where the definitions are in your own database ✅-as-architecture); Azure defines workflows and app settings as project files deployable from an ARM template ✅; Workato exposes "Platform APIs" on Enterprise ✅ and a "dependency graph" ✅ but no published portable interchange format was found ⚠; MuleSoft's flows are XML in a repository you already own ⚠-knowledge. **The honest finding is that "export" in this category usually means "a JSON dump of the vendor's own DSL"** — an artefact you can read and keep but not run elsewhere. That may be sufficient (it is evidence, and evidence is what an exit needs); it is not portability, and a bank should not describe it as such to its regulator.

### 12.7 DR/BCP

The managed model's answer, in the vendor's own words: Workato's table compares "With Workato" (provisioning, traffic spikes, upgrades, high availability, disaster recovery: "Workato runs redundant infrastructure", "Workato plans and tests platform recovery") against "Self-managed runtime" ("You maintain standby systems and test failover", "You maintain and test recovery procedures") ✅. The bank's obligations that do not transfer: the **fallback procedure** per critical flow (§6.7), the **decision time** to invoke it, the **reconciliation** after the vendor returns (did the flow process the backlog twice?), and the **evidence** that a test happened. The DR test report is a contract deliverable; the recovery-time objective for a payments reconciliation feed is a board-level agreement, not a platform setting.

### 12.8 The "Shadow Integration" Problem

The economics of this category make shadow adoption nearly free: Tray.ai Free is "$0 … no time limit, and no credit card to sign up" ✅; Boomi's Pay-As-You-Go is "$99 per month plus usage, billed monthly" with "Self-service, frictionless signup via credit card" ✅; n8n Community Edition is "a standard, self-hosted version of n8n … available on GitHub" ✅. A line-of-business team can be running production flows in an afternoon, on a credit card, with a credential to a customer system, with no register entry, no classification, and no residency review. This is not a hypothetical: the vendors' own pricing design (self-serve tiers documented in §7.2) is engineered for it.

The defence is not prohibition (prohibition loses to a $99 credit-card purchase); it is **detection and domicile**: (1) an integration register with a *named* owner per flow, so a discovery exercise has a place to put the findings; (2) a policy that any flow touching a customer system must be on the enterprise platform, with a fast-track path so the platform team is not the reason people go around it; (3) egress monitoring and SaaS expiry monitoring (a new SaaS subscription that appears in the cloud spend report is the tell); (4) a grace period to migrate shadow flows rather than an amnesty that fails the audit.

---

## 13. The Agentic Turn, 2024-2026

### 13.1 What the Vendors Have Actually Shipped, and What They Call It

Read the homepages and pricing pages of 2026-12-29 side by side and the repositioning is explicit and specific:

| Vendor | Dated, verifiable claim | Status |
|--------|-------------------------|--------|
| Boomi | Banner: "Autonomous Integration Is Here. Boomi Autopilot, Now in Early Access" ✅ | **Announced** (Early Access) |
| Boomi | Nav: Agent Control Plane ("governing any agent, model, or data"), Agentstudio ("Build, govern and orchestrate all agents"), Boomi Connect ("Give AI instant governed access to **1000+** enterprise applications"), AI Gateway ("Control every AI & MCP interaction"), Orchestrate ("A whole new way to build agentic workflows") ✅ | **Shipped** (nav-level product pages exist) |
| Boomi | Blog headline: "Boomi Named a Visionary in First-Ever Gartner® Magic Quadrant™ for AI Agent Management Platforms" ✅ | **Claimed** (vendor-hosted blog; report not read) |
| Workato | Workato ONE plan adds "Agent Studio, Agent Orchestration, Enterprise Context, Agent Hub, MCP Proxy" ✅ | **Shipped**, top tier |
| Workato | Business plan includes "Managed MCP servers and enterprise skill builder" ✅ | **Shipped**, entry tier |
| Workato | AI Control Plane: "Route the traffic you want to govern through Workato gateways. The gateways **authenticate callers, enforce policies and record calls for audit**" ✅ | **Shipped** |
| Workato | Homepage title "Govern & Scale Enterprise AI on the #1 iPaaS" ✅; "AIRO, your AI engineering team, is available on every plan" ✅ | **Claimed** |
| SnapLogic | "The Agentic Integration and Applied AI Platform" ✅; AgentCreator (Oct 2023) and SnapGPT (Aug 2023) ✅ Wikipedia; nav: Enterprise MCP ("Turn pipelines into tools AI agents can call"), SnapLogic MCP Server ("Governed platform access for AI agents") ✅ | **Shipped** |
| MuleSoft | docs: "Learn About Agent Fabric", "Get Started with Agent Networks", "Importing Agentforce Agents", "Visualize Agent Networks", and release notes for **MuleSoft MCP Servers** (17 December 2026) ✅; connector index includes A2A, Agentforce and Amazon Bedrock connectors ✅ | **Shipped** (docs-level); `mulesoft.com` marketing pages blocked this pass ⚠ |
| n8n | "MCP Server Trigger", "MCP Client", "Instance-level MCP", "**Human approval for tool calls**" — on **all** plans including Starter ✅ | **Shipped**, entry tier |
| Tray.ai | Team plan: "API Management and MCP Gateway" ✅; Enterprise: "Embedded integrations", data residency US/EU/APAC ✅ | **Shipped** |

Two structural observations. First, **the MCP server/client is now a base-tier feature**, not a premium one: n8n ships MCP Server Trigger and MCP Client on its €20/month Starter plan ✅, and Workato ships "Managed MCP servers" on Business ✅. Second, **the control-plane idea has been imported wholesale from integration to agents**: Boomi has an "Agent Control Plane" ✅; Workato splits its homepage into "Control Plane" and "Execution Plane" ✅. That is the same architecture this guide described in §4 — and it is, for a bank, the most familiar thing in the entire section.

### 13.2 The Three Things That Are Real

1. **The connector catalogue feeding an LLM or an agent.** This is not marketing: it is the MCP server in the catalogue. Workato "Managed MCP servers and enterprise skill builder" ✅; SnapLogic "SnapLogic MCP Server — Governed platform access for AI agents" ✅; Boomi "MCP Support — Turn enterprise assets into governed MCP tools for agents" ✅; MuleSoft "MuleSoft MCP Servers" ✅; n8n "MCP Server Trigger / MCP Client" ✅. The architectural significance: **the 1,000-connector catalogue that was built to move data between apps is now also an access layer for a language model**, and the bank's existing per-connector risk assessment is the right unit of review for it.
2. **The agent as a new participant in the flow.** Workato ONE's "Agent Orchestration" ✅; Boomi's "Orchestrate — A whole new way to build agentic workflows" ✅; SnapLogic's "Agentic Integration" use case ✅; MuleSoft's "Agent Networks" ✅. In flow terms: a step that was previously a deterministic connector call is now a step that may be a non-deterministic agent call. **That is a genuine architectural change**, because a flow whose step can behave differently on the same input cannot be tested the way §6 assumes, and its failure mode is "plausible but wrong" rather than "error".
3. **Governance of agent credentials.** This is the most credible thing on the list, because it is a hard problem the bank already has (§11): Workato's gateways "authenticate callers, enforce policies and record calls for audit" ✅; Boomi's AI Gateway "Control every AI & MCP interaction" ✅; n8n's "Human approval for tool calls" ✅. An agent's identity, scope, and call log are the same problem as a flow's credential — the vendor's answer is an AI gateway in front of the model, and a bank's answer should be the same gateway plus its own non-human identity register (cross-ref [non_human_identity_guide.md](non_human_identity_guide.md)).

### 13.3 The Three Things That Are Marketing

1. **"Autonomous integration."** Boomi's banner is literally this phrase, and the same banner says "**Now in Early Access**" ✅. That is the status: announced, with a name. The shipped thing underneath (Boomi's Agent Management nav ✅) is a set of products for governing agents — not an engine that builds and operates integrations without a human.
2. **"Self-healing flows."** No vendor claim to this effect was verified from a page read this pass ⚠. What exists verifiably is retry policies, error workflows and run history ✅ — engineered retry, not self-repair. A bank's RFP should ask for a *demonstration on a real flow* and count the human interventions required.
3. **"AI builds your integrations."** What is verifiable: Boomi Autopilot (Early Access) ✅; SnapLogic SnapCode — "Build integrations from your AI coding environment" ✅; SnapLogic SnapGPT — "Agentic assistant for the SnapLogic Platform" ✅; Workato AIRO — "FDE that builds production-grade Agents, MCPs, Workflows, Integrations" ✅ (vendor claim); Tray.ai — "Build integrations, AI-built apps, and agents" ✅. A builder that drafts a flow is real and useful; the claim that it replaces integration engineers, or that its output passes a bank's change control without review (§12.5), is not.

### 13.4 The Residency Trap Inside the Agentic Turn

One verified sentence deserves its own subsection because it should be on every bank's agentic architecture diagram. Microsoft's documentation, on the Consumption plan: "Any agents in a workflow use an Azure OpenAI model that can originate from any region, so **data residency isn't guaranteed for the data that the model handles**" ✅. Read with §10.1: a well-designed multi-tenant iPaaS with a regional runtime can still send the payload of an agentic step to a model in another region. **The agentic turn does not just add a feature; it adds a data path the residency review was not written to see.**

---
## 14. The Criticism and the Case Against the Thesis

This is the section the guide owes its own argument. Both sides are printed at full strength; no verdict is declared.

### 14.1 The Strongest Case Against

**1. iPaaS is the ESB with a rental licence.** Look at the navigation bars. Boomi: Integration & Orchestration, Event Streams, B2B/EDI, Managed File Transfer, Task Automation, API Management, API Governance, API Security, Data Hub, Meta Hub, Knowledge Hub, Agent Control Plane, AI Gateway (all ✅ from the 2026-12-29 nav read). That is the ESB's feature list plus everything the industry built after it — in one commercial envelope. The pattern of use is the same as the ESB's: a central flow estate that accumulates, a "hub" through which everything passes, business rules living in the middle of the path, and a low-code designer that makes it cheap to add one more flow. Boomi's own customer describes the architecture as "one control panel and a distributed runtime" ✅ — which is a fair description of a bus. Nothing about moving the pager to the vendor changes the architecture; it changes the invoice and the escalation queue. The ESB's defining smell — logic in the middle — is now the iPaaS's defining feature, and low-code makes the smell cheaper to produce.

**2. The meters punish the behaviour you want.** §7.3 in one breath: per-connection meters penalise consolidation; per-operation meters penalise retries, pagination and chatty flows; per-run meters penalise modular decomposition; per-user meters penalise least privilege; even the on-premises agent count is metered so that high availability is a paid option (Tray.ai: 3 agents on Team, unlimited on Enterprise ✅). None of these meters is a secret (they are on the vendors' pages), but every one of them turns a design review into a negotiation with the finance function, and the party with the least information — the bank — is the one that cannot see the counter.

**3. The connector long tail is still yours.** The catalogue covers the SaaS estate; it does not cover the bank. The 8× price step from Standard to Enterprise connectors in Azure's list ✅ is the vendor telling you where the engineering is, and the Enterprise tier is exactly the bank's core systems. In the worked example (§15.5), 4 of 40 connections must be built and 1 in 10 is a permanent maintenance liability. And the catalogue is not stable: connectors are versioned and released on the vendor's cadence ✅, with preview and GA tiers priced differently ✅.

**4. The vendor's DSL is the lock-in.** The unavoidable finding of §12.3 and §12.6: flow definitions live in the vendor's own representation, and "export" produces a JSON/XML dump of that representation, not something a second engine can run. n8n's git integration matters precisely because it runs in your database — the export is the product ✅. Azure's project files are the exception that shows what the rule costs: file-based, source-controllable, deployable from an ARM template ✅. For Workato, "Platform APIs" are on the Enterprise tier ✅ — i.e. **programmatic access to your own flow definitions is a paid feature**. A platform whose flows can be exported only by a paid API and only in its own format is a rental licence with an inventory list.

**5. Low-code means the audit trail is a screenshot.** The designer's audit log records who clicked Save. It does not record the diff a reviewer approved, because there may have been no reviewer: Tray.ai's free tier has "no time limit" ✅, Boomi's entry point is "$99 per month plus usage" with "Self-service, frictionless signup via credit card" ✅, n8n's Community Edition is on GitHub ✅. The same product that a bank's central team governs is available to a business analyst at €0–€99 a month. §12.8's shadow integration is not an edge case; it is the pricing design. And when an auditor asks "show me the review of the change that mapped salary to the wrong cost centre", the platform's answer is a diff only where the platform has git, and a screenshot everywhere else.

**6. A multi-tenant runtime is a residency argument you will lose.** Microsoft says it outright: "All logic apps **across Microsoft Entra tenants** share the same processing (compute), storage, network" ✅; data in Consumption is "replicated in the paired region" with geo-redundant storage enabled ✅; and any agent step may use a model "that can originate from any region, so data residency isn't guaranteed" ✅. Vendors offer regional storage (Workato's region selection ✅), regional deployment (Azure Standard ✅), and even your-own-account deployment (Private Workato ✅) — but the control plane, the support access, the sub-processor list and the run history remain theirs, and the *default* tiers of every product surveyed are multi-tenant. A bank that buys the default tier and then argues about residency with its regulator is arguing about a fact it chose.

**7. The rename is the only part that is actually new.** Every vendor's home page in December 2026 leads with agents, autonomy or AI ✅; the feature lists underneath are the 2024 product (§9.2); and the agentic capabilities land on the top tier (Workato ONE adds Agent Studio, Agent Orchestration, Enterprise Context, Agent Hub, MCP Proxy ✅). If the category needed no new name, the navigation bar would not have changed. **Counter-evidence, offered honestly:** the Gartner iPaaS Magic Quadrant still exists in 2026 ✅ (three vendors advertise it), so the rename has not (yet) happened at the analyst house — the vendors are running two names in parallel while they test which one sells.

**8. The thesis itself is a spectrum, not a boundary.** The sharpest objection, and it is aimed at §1.3: if "Private Workato runs in your own AWS account", if Azure Logic Apps Hybrid runs the runtime "on your infrastructure as part of an Azure Container Apps extension" ✅, and if n8n runs entirely on your own servers ✅, then "the vendor runs the runtime" is not a definition of the category — it is merely the *default* tier of it. On this reading, the only invariant is the **control plane** (the designer, catalogue, deployment and credential store), which stays the vendor's in every shape ✅. The thesis concedes this in §4.1 but says "runtime boundary" in §1.3; a hostile reader is entitled to note the slippage.

### 14.2 The Case for, at the Same Strength

**1. The bank does not want to run a flow engine.** The ESB lesson was expensive and is in the sibling guide: a central bus becomes a bottleneck and a single point of change, and it is staffed by a skills pool that retires. A SaaS-connectivity flow engine needs an on-call rota, a patching cadence, a version-upgrade programme, a capacity model, a DR test and an engineer who understands the runtime — for a load profile that is a few tens of thousands of records a month, most of them at night (§15.4). Workato's own DR table is the argument: "Workato provisions the runtime", "Workato rolls out platform updates", "Workato plans and tests platform recovery" ✅. A bank that runs its own flow engine has made a choice to own all five of those lines, permanently, for every SaaS app it ever buys.

**2. Most of the catalogue is work you would repeat.** The claims are the vendors' (Boomi 1,000+ ✅, Workato 17,000+ counting APIs and MCP servers ✅, SnapLogic 1,000+ Snaps ✅, Tray.ai 12,000+ services ✅) and no vendor publishes a dated, definable count (⚠). But the arithmetic in §15.5 is the bank's own: 36 of 40 connections could be adopted rather than built, and building them would cost roughly 36 person-weeks (illustrative) before maintenance. "70–80% of a connector catalogue is work you would otherwise repeat" is, for Cymbal Bank, an estimate rather than a measured figure — and it is still the right order of magnitude for a mid-sized estate whose SaaS sprawl runs to dozens of applications. The other 20–30% is exactly the part §14.1.3 says you must build; both statements are true.

**3. The agent boundary keeps the data in.** Outbound mutual TLS with inbound ports closed ✅ (Workato OPA) is the correct control pattern for a bank, and it is the pattern a security team would have asked for anyway. Add regional selection ✅, virtual networks and private endpoints ✅ (Azure Standard), your own AWS account ✅ (Private Workato), and a run-history store in a SQL database you provide ✅ (Azure Hybrid) — and the bank can construct a deployment where the payload, the state and the evidence are all under its control while the flow engine's upkeep is still somebody else's problem. That combination did not exist in the ESB era at any price.

**4. The alternative is not a safer answer.** An on-premises ESB is the same central hub, the same flow sprawl, the same "logic in the middle" smell, run by the bank, with a pager. The genuine alternatives are not "no iPaaS" but (a) a self-hosted flow engine you operate — which returns the pager, the patching and the skills problem, and which [camel_camelk_research.md](camel_camelk_research.md) covers as a serious engineering option; (b) point-to-point custom code — which spreads the same logic into forty repositories with no register at all; or (c) doing nothing — which leaves the SaaS estate ungoverned, and the line-of-business credit-card purchase (§12.8) is what "doing nothing" looks like in practice. **"On-premises ESB" is not a safer answer; it is the same answer with a pager.**

**5. The meters can be negotiated, and the exit can be tested.** The published-price tiers (n8n's four plans ✅, Tray.ai's four ✅, Boomi's Pay-As-You-Go ✅) give a bank a negotiating anchor that installed middleware never offered. The exit test in §12.6 is a real, runnable procedure, and the components it needs (project files ✅, git ✅, platform APIs ✅) exist on at least three of the products surveyed. A bank that buys an iPaaS with a written export test, a per-flow register, a meter agreed in the contract and an agent design with mTLS and no inbound ports has addressed every criticism in §14.1 except the one about the DSL being the DSL — and that criticism applies with equal force to the ESB it is replacing.

### 14.3 What Is Not Decided Here

This guide does not say "buy iPaaS", does not say "don't", and does not rank vendors. It says: the boundary (§1.3) is the thing to contract for; the meter (§7) is the thing to design for; the export (§12.6) is the thing to test; and the register (§12.4) is the thing the auditor will read. Whether the answer is hosted, private, self-hosted or a hybrid of the three is a decision that depends on a bank's data, its regulator and its skills pool — and on none of the words on a homepage.

---

## 15. A Cymbal Bank Worked Example

**Cymbal Bank, Singapore-incorporated.** Estate: **40 connections** to be rationalised onto a candidate iPaaS. All rates below are either **published list rates** (Azure Logic Apps, n8n — verified 2026-12-29 ✅) or **explicitly labelled illustrative/stylised** where no public list rate exists. Every arithmetic step is shown; the derivations were re-checked (§15.6). Volumes are illustrative and labelled as such.

### 15.1 The Three Candidate Flows

| Flow | Purpose | Trigger | Notes |
|------|---------|---------|-------|
| **A. Salesforce → core, customer onboarding** | New or changed customer record in Salesforce creates or updates the customer in the core banking facade | Salesforce record change (webhook) | Carries customer PII; needs the core, so it needs the agent; ~2,500 events/month |
| **B. Payments reconciliation feed** | Daily settlement/clearing file reconciled against the core's postings; exceptions raised | Scheduled, 06:00 daily | Carries payment detail; bulk data; ~1,500 records/day |
| **C. HR → payroll SaaS** | Employee changes (joiners, leavers, cost centre) pushed to the payroll SaaS | HR system event or schedule | Carries employee PII; HR system is on-premises, so it needs the agent; ~1,200 records/month |

### 15.2 Cost Under the Published Per-Operation Meter (Azure Logic Apps list rates, 2026-12-29)

Rates used ✅: action executions $0.000025 each; Standard connector calls $0.000125 each; Enterprise connector calls $0.001 each; the first 4,000 built-in actions per subscription are free; data retention $0.12/GB-month.

**Flow A** — 2,500 events/month × 6 operations = **15,000 operations**, of which 3 are built-in (trigger, mapping, audit write) and 3 are Standard connector calls (2 Salesforce, 1 core facade): Standard calls = 2,500 × 3 = **7,500**.
- Actions: 15,000 × $0.000025 = **$0.375**
- Standard connectors: 7,500 × $0.000125 = **$0.9375**
- **Flow A total = $1.3125/month**

**Flow B** — 1,500 records/day × 30 days = **45,000 records/month** × 4 operations = **180,000 operations**, of which 2 are built-in (map/validate, status write) and 2 are connector calls: 45,000 Enterprise (core reconciliation API) and 45,000 Standard (SFTP/file).
- Actions: 180,000 × $0.000025 = **$4.50**
- Enterprise connectors: 45,000 × $0.001 = **$45.00**
- Standard connectors: 45,000 × $0.000125 = **$5.625**
- **Flow B total = $55.125/month**

**Flow C** — 1,200 records/month × 3 operations = **3,600 operations**, of which 2 are built-in and 1 is a Standard connector call (**1,200** calls).
- Actions: 3,600 × $0.000025 = **$0.09**
- Standard connectors: 1,200 × $0.000125 = **$0.15**
- **Flow C total = $0.24/month**

**Estate total for the three flows**
- Actions: 15,000 + 180,000 + 3,600 = **198,600** × $0.000025 = **$4.965**
- Standard connector calls: 7,500 + 45,000 + 1,200 = **53,700** × $0.000125 = **$6.7125**
- Enterprise connector calls: **45,000** × $0.001 = **$45.00**
- **Total = $4.965 + $6.7125 + $45.00 = $56.6775 ≈ $56.68/month**, before the 4,000 free actions (which offset 4,000 × $0.000025 = $0.10) and before retention (at $0.12/GB-month, 10 GB of run history would add $1.20 — illustrative volume).

**The single number that decides the design:** Flow B is **$55.125 of the $56.68** — **97.3%** of the bill (55.125 ÷ 56.6775 = 0.9725) for one of three flows, because 45,000 Enterprise connector calls at $0.001 are worth $45.00. **The Enterprise connector tier, not the action meter, is the architecture.**

### 15.3 The Retry Storm, Quantified

Assume 10% of Flow B's records fail at the core API and the retry policy is 5 attempts. Azure's documented behaviour ✅: "an action that executes with 5 retries is metered and billed as 6 executions" — i.e. 5 extra charges per failure.
- Failed records: 10% × 45,000 = **4,500**
- Extra Enterprise connector calls: 4,500 × 5 = **22,500** × $0.001 = **$22.50**
- Extra action executions: 22,500 × $0.000025 = **$0.5625**
- **Extra = $23.0625/month → new total $56.6775 + $23.0625 = $79.74/month, an increase of 40.7%** (23.0625 ÷ 56.6775 = 0.407).

A downstream core API degraded for a whole month costs Cymbal Bank 40% more on this estate, in addition to the incident. **A circuit-breaker and a retry cap are cost controls, not just resilience hygiene.**

### 15.4 The Same Three Flows Under Other Meters

**Per-execution (n8n's published structure ✅ — "An execution is a single run of your entire workflow … It's still a single execution"):**
- Flow A = 2,500 executions; Flow C = 1,200 executions; **Flow B = 30 executions** (one per daily file — the whole file is one workflow run, not 45,000).
- Total = 2,500 + 30 + 1,200 = **3,730 executions/month**, which exceeds Starter (2.5K) and fits Pro (10K) → **€50/month** at list ✅.
- **But** Cymbal needs environments and version control, which n8n lists on **Business** (€667/month, self-hosted only ✅) and Enterprise ✅. So the governance requirement costs **€667/month vs €50/month** — a 13.3× step (667 ÷ 50 = 13.34) for features that have nothing to do with volume. **On this meter, the cost of the platform is the cost of governance, not the cost of traffic.**

**Per-connection (stylised — no vendor published a per-connection list price this pass):** at an illustrative **$18 per connection per month**, 40 connections = 40 × $18 = **$720/month**, independent of volume. That is **12.7×** the per-operation bill for the three flows ($720 ÷ $56.6775 = 12.7) at today's volumes — and the *same* $720 if volumes were ten times higher. Per-connection pricing is a bet on your estate's growth; per-operation pricing is a bet on your traffic's growth. **Cymbal should know which bet it is making before it signs.**

**Per-message (stylised):** 2,500 + 45,000 + 1,200 = **48,700 messages/month** at an illustrative $0.0005 = **$24.35/month**. Invariant to internal steps (unlike per-operation), but note that whether a retry counts as a message is a contract term, not an engineering fact.

| Meter | Shape | Cymbal's three flows | What it punishes |
|-------|-------|----------------------|------------------|
| Per operation (published, Azure) | $0.000025/action + connector rates | **$56.68/month** (+40.7% under a retry storm) | retries, pagination (Standard), Enterprise connectors |
| Per execution (published, n8n) | €50 (Pro) / €667 (Business, self-hosted) | **€50–€667/month** | decomposition (big flows are cheaper); governance is the real price |
| Per connection (stylised $18) | 40 connections | **$720/month**, volume-independent | the size of the estate, and consolidation |
| Per message (stylised $0.0005) | 48,700 messages | **$24.35/month** | chatty flows; retry-counting is a contract question |

### 15.5 Build-Versus-Buy, Counted

40 connections. Assuming the vendor's catalogue covers the SaaS estate (claim: 1,000+ connectors ✅), **36 of 40** have a prebuilt connector; **4 must be built**: (1) the core banking facade (bespoke API, reached through the agent), (2) the clearing-house fixed-width file format over SFTP, (3) an internal staging database with a bank-specific schema, (4) one legacy vendor system with no API (RPA or file drop — the honest answer is "not this platform"). Illustrative effort at 1 week per standard connector and 3 weeks per custom one: building all 40 = (36 × 1) + (4 × 3) = **48 person-weeks**; buying the 36 = **12 person-weeks**. **Saved: 36 person-weeks** (36 × 5 = 180 person-days), before the ongoing maintenance of 36 connectors nobody would keep current. Coverage: **36/40 = 90%**, and the uncovered 10% is the part that carries the bank's differentiation.

### 15.6 On-Premises Agent, Residency, and the Recommendation

**Agent requirement.** All three flows touch the core or the HR system, so all three need the agent. High availability needs two agents (two zones), and dev/test needs its own, so **4 agents**. Under a published include-list of the kind Tray.ai publishes (Team: "3 on-premises agents"; Enterprise: "Unlimited on-premises agents" ✅), 4 agents forces the Enterprise tier. **HA plus two environments crosses a plan boundary — a fact that appears nowhere in a technical design document.**

**Residency.** All three flows carry Singapore-resident personal data. Region selection is available (Workato ✅; Tray.ai US/EU/APAC on Enterprise ✅); **n8n's hosted plans store data in Frankfurt ✅, so a Singapore residency requirement disqualifies n8n Cloud and forces self-hosted** — which is, ironically, the deployment where Cymbal owns its own database. Azure Standard keeps data "in the same region where you deploy your logic app" ✅, but Consumption replicates to a paired region ✅ and agent/AI steps may use a model in any region ✅. The written position Cymbal should take: *the runtime and the run history in Singapore; no agent step in a production flow until the residency of the model endpoint is contractually fixed.*

**Recommendation (with reasoning, and conditional on the meter).**
1. **Flow A → iPaaS, hosted Singapore region, agent for the core facade.** Volume is small, events are individual, the logic is the low-code sweet spot, and the connector to Salesforce is exactly what the catalogue is for. Cost at list rates: **$1.31/month**. The control question is credential scope on the core facade, not cost.
2. **Flow C → iPaaS, hosted Singapore region, agent for the HR system.** Same reasoning; **$0.24/month**; the payroll SaaS connector is a catalogue item.
3. **Flow B → not on a per-operation meter.** At Azure's published rates it is **97.3% of the bill** and carries **+40.7% retry exposure**; it is bulk data (the discipline of [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) and [../banking/kafka_guide.md](../banking/kafka_guide.md)), it runs once a day, and it needs the reconciliation to be replayable. Move it to the data/batch path, or accept it **only** if the vendor's meter is per execution (§15.4), in which case it costs 30 executions a month and becomes the *cheapest* flow on the platform.
4. **Total for A + C on the per-operation meter: $1.3125 + $0.24 = $1.5525/month** — which is not the point; the point is that the decision on B is worth **$55.13/month** (55.125 ÷ 56.6775 = 97.3%) and the decision on the meter is worth **everything else**.
5. **Whatever the platform, the 4 unbuildable connections stay on the bank's roadmap** (12 person-weeks, illustrative), and the register (§12.4) is the artefact that keeps them honest.

**The honest caveat that closes the worked example:** if Cymbal had picked a per-execution meter first, the recommendation for Flow B would flip. **The meter is upstream of the architecture** (§7.3), and a bank that lets procurement choose the meter after architecture review has, in effect, let the invoice choose the architecture.

---
## 16. The Decision Checklist: Eleven Questions Before an iPaaS RFP

Each question carries **the answer that should disqualify a vendor** — not "make them lose points", but end the conversation.

**1. Where does the flow run?** Ask for the specific region, the specific hosting model (multi-tenant, single-tenant, your cloud account), and which of the three shapes in §4.3 it is. Then ask what happens to an in-flight flow during an incident (§6.7). *Disqualifying answer:* "It's all in the cloud" — or a region answer that turns out to describe storage only, not execution.

**2. Where does the payload sit?** Ask separately about the payload in transit, the queue and state store, the run-history store, and any model endpoint an agent step calls. Azure's own docs are the benchmark for candour here: cross-tenant shared compute, paired-region replication, and "data residency isn't guaranteed for the data that the model handles" ✅. *Disqualifying answer:* a data-residency page that addresses only the database, or a refusal to name sub-processors and model endpoints in writing.

**3. What does export look like?** Ask for a live demonstration on a flow the bank built in the trial: export it, hand the file to an engineer who did not build it, and ask them to explain it (§12.6). *Disqualifying answer:* "you can screenshot the designer", or an export that requires a support ticket, or an export priced as an Enterprise-only premium with no contractual commitment to a format.

**4. What is metered?** Ask which of the four meters (connection, message/operation, execution, user) applies, what a retry costs, what pagination costs, whether an agent counts, and whether the credit definition is published (§7). *Disqualifying answer:* "credits" whose conversion rate is not in the contract, or a meter that charges retries at full rate with no cap the bank can configure.

**5. What happens at the vendor's outage?** Ask for the RTO/RPO, the DR test report, the incident history, the status-page and notification commitment, and — the question that matters — **what the bank's fallback is for the flows in the register** (§6.7). *Disqualifying answer:* an SLA expressed only in uptime percentage with no DR evidence and no named fallback for the flows the bank has identified as critical.

**6. Who holds the logs, for how long, and who can read them?** Ask about default retention, configurable retention, masking, export to the bank's SIEM, and support-access logging (§10.5). *Disqualifying answer:* "logs are included" without a retention number, or a retention default the bank cannot shorten, or admin access that the vendor's staff hold without a customer-visible audit record.

**7. What is the connector SDK story?** Ask what the bank can build itself, whether custom connectors are billed at Standard or Enterprise rates, what languages/runtimes, whether a custom connector can run inside the bank's network, and who patches it (§5.3). *Disqualifying answer:* no SDK, or a custom-connector path that only the vendor's professional services may use, or a rate that makes the bank's own 4 connections more expensive than its 36 catalogue ones.

**8. How are connector updates pushed?** Ask for the connector release-notes feed, the breaking-change notice window, version pinning, and the process when a SaaS provider deprecates an API (§5.5). *Disqualifying answer:* "updates are automatic and continuous" with no notification window and no pinning — that is a vendor holding production change authority over the bank's flows.

**9. What is the exit?** Ask for the exit assistance clause, the data-return format, the timeline, the post-termination deletion attestation, the cost of exit (including the API tier needed to extract your own definitions), and overlap rights. Cross-ref [../management/vendor_management_guide.md](../management/vendor_management_guide.md). *Disqualifying answer:* no export clause, or an exit fee tied to remaining contract term, or deletion attestation "on request" rather than on a schedule.

**10. Who owns the flow?** Ask whether the bank or the vendor holds the intellectual property in the flow definitions, the mappings and the custom connectors — and whether the vendor may use the bank's flow patterns as templates for other customers. *Disqualifying answer:* contract language vesting the flow definitions in the vendor, or a template/marketplace clause that turns the bank's design into a product without consent.

**11. What is the vendor's regulatory role?** Ask the vendor to state, in writing, whether it regards itself as a material service provider for this flow, what audit and access rights it will grant the bank's regulator, which jurisdictions its sub-processors are in, and what its own assurance evidence is (SOC 2, ISO 27001 scope, pen-test summary). Cross-ref [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md). *Disqualifying answer:* refusal to accept regulator access on standard terms, or an assurance report whose scope excludes the connectors.

**The checklist's one rule:** questions 1, 2, 3 and 9 are the questions that cannot be fixed later. The rest can be negotiated, migrated or lived with. Ask the four first, in writing, before the RFP document is even circulated.

---

## 17. The Claims Audit

✅ = verified this pass against a primary or cited source (URL and date given). ⚠ = flagged, unverified, vendor/analyst claim or analyst estimate. ❌ = checked and rejected. Cross-referenced sibling ledgers are marked "sibling". All retrievals 2026-12-29 unless stated.

| # | Claim | Status | Source |
|---|-------|--------|--------|
| 1 | Gartner coined "Integration Platform as a Service" on 7 March 2011 (Pezzini & Lheureux, G00210747) | ⚠ | Sibling ledger ([enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §2.4 line 135 + audit row); corroborated by Wikipedia's citation of the Gartner "Reference Model for Integration PaaS" (Pezzini, Malinverno, Thoo) ✅; gartner.com itself blocked |
| 2 | Wikipedia's iPaaS definition, sourced to the Gartner IT Glossary | ✅ | en.wikipedia.org/wiki/Cloud-based_integration (retrieved 2026-12-29) |
| 3 | IBM's definition of iPaaS; article published 5 Jul 2024, updated 6 Apr 2026 | ✅ | ibm.com/think/topics/ipaas |
| 4 | Informatica iPaaS definition and "the service provider does the work of configuration, deployment and optimization" | ✅ | informatica.com/resources/articles/what-is-ipaas.html |
| 5 | AWS "does not offer iPaaS services"; points to AppFlow | ✅ | aws.amazon.com/what-is/ipaas |
| 6 | Boomi founded 2000 in Berwyn, PA by Rick Nucci | ✅ | en.wikipedia.org/wiki/Boomi,_LP |
| 7 | Boomi "first launched its services in 2007" | ✅ | Same |
| 8 | Dell announced acquisition of Boomi 2 November 2010 | ✅ | Same (citing The Register, 2 Nov 2010) |
| 9 | Francisco Partners + TPG acquired Boomi from Dell, announced 2 May 2021, US$4B | ✅ | Same (citing Reuters, 2 May 2021) |
| 10 | Boomi is private; owners listed as Francisco Partners and TPG | ✅ | Same (infobox) |
| 11 | No Boomi IPO found in the record retrieved | ⚠ | Absence in Wikipedia article retrieved 2026-12-29 — noted, not asserted as a prediction |
| 12 | MuleSource founded 2006 (Ross Mason, Dave Rosenberg); renamed MuleSoft 2009 | ✅ | en.wikipedia.org/wiki/MuleSoft |
| 13 | Salesforce acquired MuleSoft for US$6.5B cash-and-stock in 2018 | ✅ | Same |
| 14 | MuleSoft docs include Agent Fabric, Agent Networks, MuleSoft MCP Servers, Runtime Fabric 3.0.44901 | ✅ | docs.mulesoft.com (release notes and featured topics, 2026-12-29) |
| 15 | MuleSoft connector count "hundreds" | ⚠ | Not stated numerically at docs.mulesoft.com/connectors; mulesoft.com blocked |
| 16 | Workato founded 2013, Mountain View; founders Vijay Tella, Gautham Viswanathan, Harish Shetty, Dimitris Kogias | ✅ | en.wikipedia.org/wiki/Workato |
| 17 | Workato >US$200M Series E at US$5.7B valuation (Nov 2021); DeepConverse (Mar 2025) and XMAD.ai (Aug 2025) acquisitions | ✅ | Same |
| 18 | Workato plan structure: Business / Enterprise / Workato ONE, plus Virtual Private and Private Workato | ✅ | workato.com/pricing |
| 19 | Workato: "You can buy iPaaS, API Management, Data Orchestration and AI Control Plane independently" | ✅ | workato.com/pricing FAQ |
| 20 | Workato: on-prem agent uses "outbound mutual TLS, so you can keep inbound ports closed" | ✅ | workato.com/pricing FAQ |
| 21 | Workato: Private Workato "runs in your own AWS account. Fully managed by Workato"; Virtual Private in a single-tenant Workato cloud | ✅ | workato.com/pricing |
| 22 | Workato: selectable region for "recipes, connections and job history" | ✅ | workato.com/pricing FAQ |
| 23 | Workato Enterprise: "Per-customer encryption keys, rotated hourly", "Configurable log retention", "Data masking and activity audits" | ✅ (quoted vendor claim) | workato.com/pricing |
| 24 | Workato Business: "Connector SDK", "Managed MCP servers", "Development, test, and production", "Unlimited workspaces, users, and connections" | ✅ (quoted vendor claim) | Same |
| 25 | Workato ONE adds Agent Studio, Agent Orchestration, Enterprise Context, Agent Hub, MCP Proxy | ✅ (quoted vendor claim) | Same |
| 26 | Workato AI Control Plane gateways "authenticate callers, enforce policies and record calls for audit" | ✅ (quoted vendor claim) | Same |
| 27 | Workato's published DR comparison table (Workato vs self-managed runtime) | ✅ (quoted vendor claim) | Same |
| 28 | Workato homepage title "Govern & Scale Enterprise AI on the #1 iPaaS" | ✅ (quoted) | workato.com, title element |
| 29 | Workato "Connect to 17,000+ apps, APIs, databases, files, MCP servers" | ✅ (quoted vendor claim) | workato.com |
| 30 | Workato pricing is quote-based: "Our team builds a quote around your needs"; a credit is "one single unit of usage across every Workato product" | ✅ | workato.com/pricing FAQ |
| 31 | SnapLogic founded 2006 by Gaurav Dhillon; San Mateo; US$165M at ~US$1B (Dec 2021); "over 1,000 Snaps" | ✅ | en.wikipedia.org/wiki/SnapLogic |
| 32 | SnapLogic SnapGPT (Aug 2023) and AgentCreator (Oct 2023) | ✅ | Same |
| 33 | SnapLogic pricing is package-based (Essential/Professional/Enterprise One), "unlimited pipelines, data movement", "GroundPlex or CloudPlex, the price is the same", no numbers published | ✅ | snaplogic.com/pricing |
| 34 | SnapLogic GroundPlex / CloudPlex definitions | ⚠ | Names only on the pricing page; definitions not read |
| 35 | SnapLogic homepage: "The Agentic Integration and Applied AI Platform" | ✅ | snaplogic.com |
| 36 | Informatica acquisition by Salesforce completed — news release dated 18 Nov 2025; site branded "Informatica from Salesforce", footer "© 2026 Salesforce, Inc." | ✅ | informatica.com (page and news-release URL in Wikipedia) |
| 37 | Informatica acquisition price ~US$8B | ⚠ | Reported figure (Wikipedia, citing Reuters 27 May 2025) |
| 38 | Informatica article claim: iPaaS market CAGR 25.6% 2023–2033 to US$53.88B | ⚠ | Vendor article, uncited forecast |
| 39 | Boomi "1,000+ prebuilt connectors"; "Explore any of our 1,000+ prebuilt connectors" | ✅ (quoted vendor claim) | boomi.com/connectors |
| 40 | Boomi offers a Connector SDK and OpenAPI support | ✅ (quoted vendor claim) | boomi.com/connectors FAQ |
| 41 | Boomi "300+ connectors" | ❌ | Not found on boomi.com this pass; the connectors page states 1,000+ |
| 42 | Boomi Pay-As-You-Go "$99 per month plus usage, billed monthly"; 30-day free trial | ✅ | boomi.com/pricing |
| 43 | Boomi nav: Agent Control Plane, Agentstudio, Boomi Connect ("1000+ enterprise applications"), AI Gateway, Orchestrate; Data Hub, Meta Hub, Knowledge Hub | ✅ | boomi.com/platform |
| 44 | Boomi banner "Autonomous Integration Is Here. Boomi Autopilot, Now in Early Access" | ✅ (quoted) | boomi.com (site-wide banner) |
| 45 | Boomi "Trusted by 30,000+ businesses worldwide" | ⚠ (vendor claim, quoted) | boomi.com |
| 46 | Boomi blog headline "Visionary in First-Ever Gartner Magic Quadrant for AI Agent Management Platforms" | ⚠ (vendor-hosted blog; report not read) | boomi.com/blog |
| 47 | Boomi Atom / Molecule runtime names | ⚠ | Not verified; Boomi's nav now shows "Flex Runtime" / hosted runtimes |
| 48 | Azure Logic Apps Consumption: actions $0.000025/execution, first 4,000 free per subscription; Standard connector $0.000125/call; Enterprise connector $0.001/call; retention $0.12/GB-month; integration account $0.42/$1.37/hour | ✅ | azure.microsoft.com/pricing/details/logic-apps |
| 49 | Consumption meters per execution; Standard (single-tenant) meters per call | ✅ | learn.microsoft.com/logic-apps/logic-apps-pricing (page updated 10 Jul 2026) |
| 50 | Retries: 5 retries = 6 executions; loop of 10 items = (10 × 1) + 1 = 11 executions | ✅ | Same |
| 51 | Azure limits: 500 actions/workflow, nesting 8, message 100 MB, 1 GB chunked per action, 90-day stateful / 5-min stateless default run duration, 90-day default retention, 1,000 workflows/region/subscription (Consumption) | ✅ | learn.microsoft.com/logic-apps/logic-apps-limits-and-config (updated 30 Oct 2026) |
| 52 | Azure Consumption: logic apps "across Microsoft Entra tenants" share compute/storage/network; paired-region replication with GRS; agent model "can originate from any region" | ✅ | Same |
| 53 | Azure on-premises data gateway: "The gateway resource itself doesn't incur charges, but operations that run through the gateway incur charges" | ✅ | learn.microsoft.com/logic-apps/logic-apps-pricing |
| 54 | Azure Standard: "Data stays in the same region where you deploy your logic app"; Hybrid runs on your infrastructure; Hybrid run history in your SQL database | ✅ | learn.microsoft.com limits page |
| 55 | n8n prices: Starter €20/mo 2.5K executions, Pro €50/mo 10K, Business €667/mo 40K (self-hosted only), Enterprise contact sales; "unlimited steps" | ✅ | n8n.io/pricing |
| 56 | n8n hosted data in Frankfurt; Community Edition on GitHub (215,841 stars as displayed) | ✅ | n8n.io/pricing |
| 57 | n8n Business/Enterprise: "Multiple environments", "Version control using Git"; Enterprise: "External secret store integration", "Audit logging"; Starter cap: 5-min execution duration | ✅ | n8n.io/pricing |
| 58 | n8n: "An execution is a single run of your entire workflow… It's still a single execution"; "Unlike other tools that charge per step or user" | ✅ (quoted vendor claim) | n8n.io/pricing FAQ |
| 59 | Tray.ai (formerly Tray.io) list prices: Free $0, Pro $500/mo, Team from $2,000/mo, Enterprise custom; "no seats"; "12,000+ services"; Team includes 3 on-premises agents, Enterprise unlimited; residency US/EU/APAC on Enterprise | ✅ | tray.ai/pricing |
| 60 | Celigo: editions Standard/Professional/Enterprise with no published numbers; founder/CEO Jan Arendtsz; HQ Redwood City; investors Omers, TVC Capital, NewSpring | ✅ | celigo.com/pricing; celigo.com/about-us |
| 61 | Celigo founding year | ⚠ | Not stated on the about page |
| 62 | Gartner Magic Quadrant for iPaaS still published in 2026 | ✅ (inference from vendor-hosted pages) | Workato "2026 Gartner MQ for iPaaS" + "8x a Leader" ✅ quoted; Tray.ai "3× Visionary … 2024, 2025 and 2026"; Celigo Visionary badge. Analyst reports not readable (gartner.com blocked) |
| 63 | "The iPaaS category has been renamed / the iPaaS Magic Quadrant no longer exists" | ❌ | Contradicted by #62 |
| 64 | "iPaaS vendors do not publish list prices" (as a blanket claim) | ❌ | Falsified by Azure (#48), Boomi (#42), n8n (#55), Tray.ai (#59); Workato, SnapLogic and Celigo publish none (#30, #33, #60) |
| 65 | Workato cites "The Forrester Wave Integration Platforms As A Service, Q3 2025" | ⚠ (vendor-hosted) | workato.com |
| 66 | Boomi customer quote "one control panel and a distributed runtime" | ✅ (quoted) | boomi.com/platform/runtime |
| 67 | IBM cites a 2025 Gartner analysis that the iPaaS market "grew by more than 23% in 2024" | ⚠ (secondary attribution; Gartner document not read) | ibm.com/think/topics/ipaas |
| 68 | Boomi raised little capital before Dell ("largely bootstrapped") | ⚠ | Not verified at a primary source |
| 69 | "Self-healing flows" as a shipped capability | ⚠ | No vendor page read evidenced it; retries/error workflows are engineered, not self-healing |
| 70 | "Hyperautomation" as a Gartner-framed term | ⚠-knowledge | Not verified this pass |
| 71 | DORA ICT third-party risk rules apply to EU-operating banks | ⚠-knowledge | Named only; instrument map owned by [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) |
| 72 | Jitterbit, Oracle Integration Cloud, SAP Integration Suite, Make, Zapier ownership/pricing details | ⚠ | Not fetched this pass; no claims made |
| 73 | Cymbal Bank volumes, person-week estimates and stylised per-connection/per-message rates (§15) | ⚠ illustrative | Derived or stylised for the example; not vendor prices |

---

## What Could Not Be Verified

- **gartner.com** — blocked: the dispatcher recorded an internal scraping error on the Gartner glossary, and it could not be read in this pass either. Consequences: the "iPaaS" definition is quoted **indirectly** (Wikipedia, which cites the Gartner IT Glossary; and the Gartner Reference Model note), the 7 March 2011 coining date rests on the sibling ledger, and no Magic Quadrant or Forrester report was read. The 2026 iPaaS MQ existence claim (#62) is an inference from vendor-hosted pages and is labelled as such.
- **mulesoft.com** — blocked to the dispatcher and not retrievable here. MuleSoft facts were taken from **docs.mulesoft.com** (which is reachable and was read: Agent Fabric, Agent Networks, MCP Servers release notes, Runtime Fabric 3.0.44901, the connector index) and from Wikipedia. MuleSoft's connector count and any published pricing or packaging could not be verified at all.
- **web_search returned empty on this host** — every retrieval in this pass was by direct URL or from the cached extracts supplied; no search-engine corroboration was possible. This affects the weakest claims (Boomi "bootstrapped", hyperautomation, DORA) which are the ones left at ⚠.
- **Boomi "300+ connectors"** — asserted in the brief for this guide; not found anywhere on boomi.com, whose connectors page states "1,000+". Recorded as ❌ rather than carried.
- **Boomi runtime names** — "Atom" and "Molecule" were candidates in the brief; the current boomi.com navigation shows "Flex Runtime" and hosted runtimes, so the older names are not asserted.
- **SnapLogic GroundPlex/CloudPlex** — named on the pricing page, definitions not read.
- **Jitterbit, Oracle Integration Cloud, SAP Integration Suite / CPI, Make, Zapier** — not fetched in this pass. Their table rows carry no founding dates, ownership facts or prices.
- **Celigo's founding year** — not on the about page.
- **Boomi IPO or ownership change 2025–2026** — none found in the Wikipedia record retrieved 2026-12-29; the infobox still lists Francisco Partners and TPG. Reported as "not found", not as "will not happen".
- **Informatica's US$8B price** — a reported figure, not a company-stated one as read here; the completion date (18 Nov 2025) and the Salesforce ownership are verified from informatica.com.
- **Market figures** — IBM's "23% growth in 2024" and Informatica's "US$53.88B by 2033" are vendor-published attributions and forecasts; no market-share or revenue-ranking claim is asserted anywhere in this guide.

---

## Glossary

- **iPaaS / integration platform as a service** — vendor-operated integration runtime plus a connector catalogue, with customer-modelled flows (Gartner term, 2011). §1.3, §2.1.
- **Connector / adapter** — prebuilt client for a specific system: auth, schema, pagination, rate limits, error mapping, mapping. §5.2.
- **Flow / recipe / snipped / workflow** — the customer-authored unit of integration logic, stored in the vendor's own representation. §4.5, §12.3.
- **Control plane** — designer, flow definitions, connector metadata, credentials, deployment, users. Vendor's in every deployment shape. §4.1.
- **Runtime plane** — execution engine: trigger listeners, scheduler, state store, queue, retry logic, run-history store. §4.2.
- **Agent / gateway** — customer-installed, outbound-only mTLS process that lets the vendor runtime reach internal systems (Workato OPA; Azure on-premises data gateway). §4.3, §10.4.
- **Multi-tenancy** — shared compute/storage/network across customers; the default shape, and the source of the residency argument. §11.3.
- **Per-connection pricing** — a meter on the number of endpoints/workspaces. §7.1.
- **Per-message / per-operation / per-call pricing** — a meter on steps or connector calls; punishes retries and (in Standard plans) pagination. §7.3.
- **Per-execution pricing** — a meter on whole-flow runs; "unlimited steps", so it rewards large flows. §7.3.
- **Credit** — a vendor-defined composite usage unit (Workato) spanning multiple products. §7.2.
- **Embedded integration** — the platform sold OEM so another vendor's product ships integrations. §9.1.
- **Event-driven iPaaS** — usually means event-*triggered* flows; a durable, replayable log is a different product. §2.3, §6.2.
- **Low-code / citizen integrator** — a designer accessible to non-engineers; the feature that creates the §12.8 governance problem. §12.8.
- **Connector SDK** — vendor tooling for custom connectors (Boomi, Workato Business plan, Azure custom connectors at Standard rates). §5.3.
- **MCP / agent gateway** — protocol and control point exposing catalogue tools to a model, with authentication, policy and call recording. §13.2.
- **Integration register** — the bank's row-per-flow inventory: owner, counterparty, data class, credential, meter, retention, export status. §12.4.
- **Export test** — producing a flow's definition from production and proving a second party can read it. §12.6.

---

## Cross-References and Further Reading

**Sibling guides (technology/):** [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) (the integration fabric; §2.4 modern era, §3.3 category distinctions, §4 vendor landscape — read this first), [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) (patterns), [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) (ETL/ELT/CDC), [talend_guide.md](talend_guide.md), [microsoft_power_platform_guide.md](microsoft_power_platform_guide.md), [api_governance_guide.md](api_governance_guide.md), [non_human_identity_guide.md](non_human_identity_guide.md), [event_driven_architecture_guide.md](event_driven_architecture_guide.md), [kafka_alternatives_guide.md](kafka_alternatives_guide.md), [camel_camelk_research.md](camel_camelk_research.md), [ai_platform_engineering_guide.md](ai_platform_engineering_guide.md).

**Banking and management guides:** [../banking/kafka_guide.md](../banking/kafka_guide.md), [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md), [../management/vendor_management_guide.md](../management/vendor_management_guide.md).

**Primary sources fetched this pass (2026-12-29):** en.wikipedia.org (Cloud-based integration; Boomi, LP; Workato; SnapLogic; MuleSoft; Informatica via cached extract); ibm.com/think (iPaaS); aws.amazon.com/what-is/ipaas; informatica.com (what-is-ipaas); celigo.com (iPaaS/API management guide, Oct 2024; pricing; about-us); boomi.com (platform, pricing, connectors, platform/runtime); workato.com (home, pricing); snaplogic.com (home, pricing); tray.ai/pricing; n8n.io/pricing; learn.microsoft.com (logic-apps-pricing; logic-apps-limits-and-config; single-tenant-overview-compare); azure.microsoft.com/pricing/details/logic-apps; docs.mulesoft.com (general, connectors, release notes).

**Blocked / unreadable this pass:** gartner.com; mulesoft.com.

---

## The Close

iPaaS is not a product category that can be settled by a feature list, because its feature lists are converging on everything: every vendor surveyed now sells a control plane, an execution plane, a connector catalogue, a data layer, an API gateway and an agent gateway, and every one of them is renaming itself in December 2026 while the 2026 Magic Quadrant for Integration Platform as a Service is still published under the old name. What has not converged is the boundary that made the category: **the vendor operates the flow engine, the bank owns the flows**, and every contract argument — residency, metering, retention, export, exit — is an argument about where that line is drawn. The bank that writes the line down, meters it, registers it, tests the exit and reads the connector release notes will be able to answer its auditor; the bank that buys the homepage will be explaining a screenshot.

*End of guide — the final word: rent the runtime, own the flows, and test the door before you sign for it.*
