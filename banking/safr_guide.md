# MAS SAFR: The Governance Checkpoint at the Point of Action — A Guide

> **Author:** Jack Liu Shurui, Solution Architect
> **Series:** Banking & Financial Technology Guides — the governance, risk and compliance cluster
> **Audience:** Solution architects and platform engineers who must put a checkpoint on an agent's request path; risk and compliance leads who must sign the thresholds; internal audit and assurance practitioners who must test the record; AI-governance leads reading the 2026 Singapore material directly instead of its blurbs.

*This guide is about one document: MAS's **Safeguards for Agentic Finance at Runtime (SAFR)** white paper, read in both its versions — **v1.0 (July 2026)** and **v1.1 (October 2026)**. It is the first runtime, per-action governance specification written for financial agents by a financial authority together with the industry, and it is written as a reference architecture rather than a rule. This guide takes it seriously enough to argue with it, and prints the argument against its own thesis at full strength in §14.*

**The gap this guide fills, measured.** Across the repository's 737 Markdown files as measured before this guide was written (738 with it), the string `SAFR` (word-boundary, case-insensitive) appears in exactly **two**: [agentic_grc_guide.md](agentic_grc_guide.md) (6 mentions) and [../technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) (5 mentions). No filename contains `safr`. **Neither file has read the paper.** Both quote the same one-paragraph description from MAS's publications index, and `ai_governance_framework_guide.md` is honest about it: its claims-audit row 22 marks SAFR `⚠` with the note "Referenced on MAS's FEAT publications page listing; date and text not reviewed". Both are also **version-blind**: they cite SAFR as an information paper published 3 July 2026. That was correct — on 3 July 2026, v1.0 was the only version. On **9 October 2026** MAS quietly replaced the file with **v1.1**, adding a contributor cohort (8 firms to 11), a fourth case-study domain, and a materially rewritten paragraph about who verifies the envelope. The index page still reads "Published Date: 03 July 2026". Anyone citing "SAFR, 3 July 2026" is citing a superseded text without saying so.

**Boundary declared by name.** This guide owns the SAFR framework and its two 2026 versions — nothing else.

- [agentic_grc_guide.md](agentic_grc_guide.md) owns agentic governance, risk and compliance **structurally** (the agent register, the autonomy question, the break-point requirement, the run artefact) and already cites SAFR in §10.4 and audit row 8. This guide cross-references that argument and does not repeat it. Where the two disagree on what SAFR is, this guide states the correction in §2.
- [ai_genai_banking_compliance_guide.md](ai_genai_banking_compliance_guide.md) owns the **binding** regulatory landscape (EU AI Act, MAS instruments, US federal guidance). SAFR creates no obligation, and §14 says so plainly.
- [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md) owns the MAS instrument map. Where SAFR touches a MAS instrument (the 2025 AI Risk Management Guidelines, Project MindForge, FEAT, BuildFin.ai) this guide names the instrument and defers the map.
- [ai_risk_register_guide.md](ai_risk_register_guide.md) owns the AI risk register — failure modes, controls, and the evidence test.
- [../technology/ai_llm/agent_decision_policy_guide.md](../technology/ai_llm/agent_decision_policy_guide.md) owns the four **human-facing postures** (Ask / Recommend / Act / Wait). §6 sets SAFR's four outcomes beside them and asks whether they are the same four. They are not; the reason is worth the section.
- [../technology/non_human_identity_guide.md](../technology/non_human_identity_guide.md) owns non-human identity and agent registration. SAFR's Agent Identity component is a consumer of that discipline, not a substitute for it.
- [../technology/ai_llm/agentops_guide.md](../technology/ai_llm/agentops_guide.md) owns agent observability and guardrails — the layer above SAFR, not the same layer (§10).
- [../technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) owns the AI governance frameworks landscape; this guide supplies the SAFR detail that file currently marks unverified.

**Sources read this pass.** The primary document in both versions — v1.1 at `/tmp/safr_v11.pdf` (29 pages, PDF created 10 October 2026) and v1.0 retrieved this pass from the MAS media library at `…/ai-safr/safr.pdf` (25 pages, PDF created 2 July 2026); the MAS publications page; the MAS media release of 3 July 2026; the MAS written parliamentary reply of 5 August 2026; the Ashurst ADTLaw / Ashurst Perkins Coie note of 17 August 2026; the DeepInspect commentary of 8 August 2026; The Edge via Yahoo Singapore, 2 July 2026. **Every quote, date, version, contributor name, citation and footnote below was checked against the paper's own text during this pass**, and page numbers are the printed page numbers of v1.1 unless stated. Where a fact came from a secondary source it is marked ⚠ and the source is named.

**Persona and honesty rules.** Every fictional institution in this guide is **Cymbal Bank** — a Singapore-incorporated bank, invented for the worked example. Contributor names (Ant International, Circle, DBS, Google, HSBC, J.P. Morgan Chase, Manulife, Mastercard, OCBC, UOB, Visa) are real firms and are named factually, as the paper's acknowledgement page names them. **No adoption statistic, no market size, no deadline and no penalty appears in this guide**, because SAFR is not an obligation and the paper contains no such number. Every quantity in §15 is labelled illustrative or derived, and the arithmetic is shown.

**Status legend:** ✅ verified at a primary source during this pass · ⚠ partially verified (secondary source, or the primary source confirms only part) · ❌ could not be verified.

---

### Table of Contents

1. [Overview: The Gap, the Boundary, the Thesis](#1-overview-the-gap-the-boundary-the-thesis)
2. [The Document Itself](#2-the-document-itself)
3. [The Problem SAFR Sets Out To Answer](#3-the-problem-safr-sets-out-to-answer)
4. [The Four Components](#4-the-four-components)
5. [The Governance Envelope](#5-the-governance-envelope)
6. [The Disposition Engine and the Four Outcomes](#6-the-disposition-engine-and-the-four-outcomes)
7. [The Controls Repository and the Mandate](#7-the-controls-repository-and-the-mandate)
8. [Escalation That Is Substantive, Not Nominal](#8-escalation-that-is-substantive-not-nominal)
9. [The Audit Log and the Record at the Point of Decision](#9-the-audit-log-and-the-record-at-the-point-of-decision)
10. [Where SAFR Sits in the Stack, and What It Is Not](#10-where-safr-sits-in-the-stack-and-what-it-is-not)
11. [The Two Implementation Patterns](#11-the-two-implementation-patterns)
12. [The Case Studies](#12-the-case-studies)
13. [SAFR Among the Instruments](#13-safr-among-the-instruments)
14. [The Case Against SAFR, and the Case For It](#14-the-case-against-safr-and-the-case-for-it)
15. [A Cymbal Bank Worked Example](#15-a-cymbal-bank-worked-example)
16. [A SAFR Readiness Questionnaire](#16-a-safr-readiness-questionnaire)
17. [The Claims Audit](#17-the-claims-audit)

---

## 1. Overview: The Gap, the Boundary, the Thesis

**What SAFR is, in one paragraph.** SAFR is a design for a governance checkpoint that sits between a financial AI agent's decision and its execution. It has four runtime components — **Agent Identity**, a **Controls Repository**, a **Disposition Engine**, and an **Audit Log** — which exchange a single structured record, the **Governance Envelope**, and which together produce one of four outcomes — **Deny, Escalate, Auto-Execute, Observe** — written to an append-only log before the action executes. It was published by the Monetary Authority of Singapore on 3 July 2026 as an industry white paper developed under its **BuildFin.ai** initiative, with contributions from eleven firms in the current version, and it says of itself that it "does not constitute regulatory guidance or supervisory expectations" (p.5). It is a reference architecture for a control, not a control framework, and not a rule.

**The thesis this guide tests.** SAFR's intellectual move is a refusal to trust the agent at the exact point where trust is most tempting — the point of action. Two sentences carry that move, and they are the two most quotable lines in the paper:

- "The governance envelope **should not be treated as self-verifying**." (p.9)
- The Audit Log "is the authoritative record, **independent of any party with an interest in how events are characterised after the fact**." (p.13)

Its institutional move is equally deliberate. The paper states that it "does not constitute regulatory guidance or supervisory expectations, nor does it prescribe or anticipate future directions for such guidance or expectations" (p.5) — and on 5 August 2026, answering a parliamentary question that asked directly whether MAS intends to move SAFR toward mandatory requirements, MAS's Chairman described SAFR as the "current industry-led" framework and committed to nothing (⚠ answer read at MAS's own site, §13, §14).

**This guide's own argument, which §14 exists to attack.** The four components are the **smallest set that answers a supervisor's three questions**: who authorised this, on what basis, and what did you record at the time. Every other plausible component — model registry, evaluation harness, kill switch, incident manager — either answers a different question or is a delivery mechanism for one of the four. But the hard part is **not** the Disposition Engine; the Disposition Engine is a decision table. The hard part is the **Controls Repository**, because its thresholds — exposure limits, rate limits, and above all the **evidence-quality threshold** — are set **at design time** ("The calibration is set at design time through the governance parameters of the controls", p.12) by a human who signs a number that will later decide, millions of times, whether a customer's payment waits for a person. That converts a governance problem (who signs, who is accountable for the calibration, what happens when the calibration drifts) into something that looks like an engineering configuration task. And the Escalate path carries an **economics** problem the paper names in three dimensions — escalation volume, review turnaround, reviewer authority (p.19) — without quantifying any of them. §15 does the arithmetic the paper does not.

**Why the paper still matters after §14's critique.** Because it is the only public specification, so far, of the three questions a supervisor will ask an agentic deployment, written as architecture rather than as principle. A bank can decline the specification and still has to answer the questions. That is the case for, printed in §14 beside the case against.

---

## 2. The Document Itself

**Everything about the artefact, verified.** This section exists because the repository currently cites the artefact wrongly in four places — wrong document class, wrong version, wrong contributor count, and an unread-text flag — and a guide about a document that does not get the document right is not worth the lines.

| Attribute | What the source says | Status |
|---|---|---|
| Title | "Safeguards for Agentic Finance at Runtime" — cover, v1.1 | ✅ |
| Subtitle / class on the cover | "**White paper**", cover page, both versions | ✅ |
| Publisher | "Copyright © Monetary Authority of Singapore. All rights reserved." (p.27) | ✅ |
| Issuing initiative | "SAFR is jointly developed by the financial industry under MAS' BuildFin.ai initiative" (publications page) | ✅ |
| MAS index class | "**Monographs / Information Papers**" — the listing under which the page appears | ✅ |
| Index published date | "Published Date: 03 July 2026" (publications page, and the media release, both still reading 3 July 2026) | ✅ |
| Document version table | v1.0 — 3 July 2026 — "First publication"; v1.1 — 9 October 2026 — "Clarify scope and implementation approach; Additional case studies" (p.2) | ✅ |
| Cover version string | v1.0: "Version 1.0, July 2026"; v1.1: "Version 1.1, October 2026" | ✅ |
| PDF metadata | v1.0 created 2 July 2026 (25 pages); v1.1 created 10 October 2026 (29 pages) | ✅ |
| Media release wording | "an industry **white paper** on developing safeguards for AI agents in Finance" (3 July 2026) | ✅ |
| Reference code | "Access to the reference code can be requested from Build_Fin_AI@mas.gov.sg" (publications page) | ✅ |
| Annex A — List of Contributors | "Annex A - List of Contributors (237.2 KB)" linked from the release | ❌ fetch returned a maintenance page this pass (§17) |

**Three names for one document, all correct.** The MAS index files it as a **Monograph/Information Paper**; the document calls itself a **White paper**; the media release calls it an **industry white paper**. This is not a contradiction — the index is a publication taxonomy, the cover is the document's self-description, and the release is the institutional framing. But it matters for citation discipline: [agentic_grc_guide.md](agentic_grc_guide.md) calls SAFR an "information paper", which is the index's word, not the document's. Cite the cover (`White paper, Version 1.1, October 2026`) and note the index class if you need to find it on the site.

**The v1.0 → v1.1 delta, measured.** This is the part no file in the repository currently records. Both PDFs were downloaded from the same URL this pass and diffed at the text level:

| | v1.0 | v1.1 |
|---|---|---|
| Pages | 25 | 29 |
| Cover version | "Version 1.0, July 2026" | "Version 1.1, October 2026" |
| Version table | absent | present (p.2) |
| Contributor list (p.27) | **8**: Ant International, Circle, HSBC, J.P. Morgan Chase, Manulife, Mastercard, OCBC, Visa | **11**: adds **DBS, Google, UOB** |
| Case studies | **7** | **8** — adds the Risk and Compliance investigation agent (pp.23–24) |
| Governance Envelope integrity paragraph | present, in an adversarial-injection framing (below) | rewritten as *"should not be treated as self-verifying"* with an independent-records cross-check |
| Action trace definition | "the **actual** steps the agent executed" | "the **observable** steps the agent executed" |
| Scope word | "in-scope" occurs 2 times | "in-scope" occurs 5 times — e.g. "Before any in-scope agentic action can be executed" (p.9) |
| Special thanks | Gary Ang (Quaintitative); Maxim Afanasyev (NUS) | identical |

**The one substantive rewrite.** v1.0 said, of envelope integrity: *"An agent that produces a governance envelope cannot guarantee that its contents faithfully represent what the original instruction produced. The action trace and action details are both agent-declared contents of the same envelope, and both can be fabricated together by a sophisticated adversarial injection that maintains internal consistency while departing from the original task. The envelope is therefore treated as a document to be authenticated against its origin, not merely as a record of what the agent reported."* (v1.0, p.8 printed — §5 of this guide quotes the v1.1 replacement.) The v1.0 sentence is arguably the sharper statement of the threat; the v1.1 sentence is the more *actionable* one, because it names a control (cross-check against records the agent did not produce) rather than a stance. Read both if you are citing the paper's threat model — this is the "Clarify scope and implementation approach" the version table promises, and it is a real change of words, not a typo fix.

**The disclaimer.** The paper is "made available on an 'as-is' basis without warranties of any kind"; its content "does not constitute regulatory, financial, legal or any other professional advice and should not be acted on as such"; and "None of its authors and contributors shall be liable for any damage or loss of any kind howsoever caused as a result of the use of the information contained or referenced in this report." ✅ (p.1, both versions). That is a standard publication disclaimer, not a legal shield for a bank that adopts SAFR and suffers a loss — and it is worth being explicit about the direction of the risk: **the disclaimer protects MAS and the contributors from you, not you from MAS.**

**The status sentence, in full.** From p.5 of v1.1 (identical wording in v1.0):

> "Developed through collaboration among financial industry members, SAFR supports a more consistent way of designing, governing, and implementing agentic AI systems across use cases. **It does not constitute regulatory guidance or supervisory expectations, nor does it prescribe or anticipate future directions for such guidance or expectations** [the paper omits the full stop here — *sic*] Each institution remains responsible for determining how its deployment aligns with applicable supervisory expectations and internal governance requirements."

**Institutional context.** SAFR sits under **BuildFin.ai**, MAS's collaborative programme bringing financial institutions, technology providers and research institutes together to co-develop AI solutions, described on the media release's own linked page (✅ link verified on the release). It builds on **Project MindForge**, whose Phase 2 was launched in November 2024 and published at the Singapore FinTech Festival in November 2025; the paper states that the MindForge toolkit "produced an AI Risk Management toolkit, at the centre of which is an operationalisation handbook that explicitly addresses agentic AI as a distinct category" (p.5), and its footnote 4 lists the practices SAFR operationalises: "least privilege for agent tool and data access, agent certification for reusable components, accountability division at design time, kill switches and timeouts for autonomous action containment, and traceability through searchable logging" (p.5, fn.4). Adoption support is promised through the **Future of Finance Institute (FFI)**, which "will support future adoption of the SAFR framework through the facilitation of industry pilots and sandbox experimentation" (media release, 3 July 2026). **Neither the white paper nor the media release says the FFI will make SAFR mandatory**, and the word "mandatory" does not appear in either.

**Contributors — the acknowledgement page, verbatim.** "This paper is written with contributions from" ✅ (p.27, v1.1): Ant International · Circle · DBS · Google · HSBC · J.P. Morgan Chase · Manulife · Mastercard · OCBC · UOB · Visa. With special thanks to Gary Ang (Quaintitative) and Maxim Afanasyev (National University of Singapore). The v1.0 list is the same minus DBS, Google and UOB. The paper does **not** attribute any case study to a named contributor in text; the case-study tables are unwritten as to authorship (§12 flags this).

**Reference code on request only.** "Access to the reference code can be requested from Build_Fin_AI@mas.gov.sg" (publications page) ✅. There is no repository, no schema file, no licence, no version tag. That is a real adoption cost for a bank that wants to test conformance, and §14 counts it.

---

## 3. The Problem SAFR Sets Out To Answer

**The shift the paper names.** "Financial institutions are increasingly deploying AI agents that can initiate actions rather than merely support decisions. These systems may initiate payments, submit trading orders, approve credit applications, file regulatory reports, and settle insurance claims, in some cases at high frequency and without human review of each individual action." (p.4) SAFR's own framing of why this is a different problem: "Agentic systems are capable of pursuing specified objectives by planning intermediate steps, selecting tools, and initiating actions without continuous human direction. This differs in a material respect from earlier AI deployments in financial services, which were generally limited to generating outputs for subsequent human review and execution." (p.4) The risk triad it draws out: "Risks may arise from actions taken outside the intended scope, from actions that are difficult to reverse, or from incomplete records of the basis on which actions were taken." (p.4)

**The financial multiplier.** "Actions in this sector are regulated, have direct effects on customers, carry legal and economic consequences, and are often difficult to reverse." (p.4) And the systemic argument: "A further systemic concern arises where multiple institutions deploy similar models or rely on a small number of common AI service providers: behaviours may become correlated under stress conditions, a dynamic the Financial Stability Board (FSB) has identified as a potential source of systemic vulnerability." (p.4, citing FSB 2024 and FSB 2026 in fn.3) SAFR's own claim about why per-action control answers that: "By operating at the level of individual agent actions, SAFR's controls are designed to limit the scope of harmful actions that may correlate and propagate across institutions or amplify system-wide stress." (p.5) That claim is an assertion with no model behind it — flag it in §14.

**The three gaps — the paper's own problem statement.** Stated at p.7, and they are the best part of the motivation:

1. **No pre-execution assurance.** "Model risk management frameworks are calibrated to pre-deployment validation. They assess the model before it goes live, not the decisions it makes in production. Audit processes are retrospective, reviewing sampled transactions hours or days after execution. Neither catches a problematic agent decision before it executes. By the time an issue appears in the audit log, the action has already occurred and its consequences are already in motion." (p.7)
2. **No human-agent governance interface.** "There are no consistent standards for defining when a human should be in the loop. The mechanism is typically ad hoc: a notification, an email alert, or a dashboard flag, with no defined deadline for response, no standard format for what needs to be decided, and no audit record of the decision made. **This gives the appearance of human oversight without the substance of it.**" (p.7) — note that the phrase reappears at p.19 as a test of escalation design (§8).
3. **Fragmentation.** "Where institutions have built agentic guardrails, they have done so independently for each deployment. The controls are not interoperable, not auditable in a consistent format." (p.7)

Plus the cascade scenario: "A misconfigured data feed, a corrupted instruction, or an adversarially crafted input can trigger a cascade of autonomous actions across multiple agents that is detected only after the harm has occurred." (p.7)

**The guardrails critique.** This is the paper's sharpest technical argument and it is short: "A growing focus on guardrails has accompanied this shift, with controls intended to shape what AI systems say or do in individual interactions. These controls can reduce certain classes of error, but they are typically **probabilistic** and may not, on their own, enforce the precise **structural, numerical, or policy** constraints that many financial actions require. In contexts such as transaction thresholds, or covenant checks, an output that is plausible but incorrect can still carry material consequences." (p.6) Read it against the Disposition Engine's own claim: "The Disposition Engine evaluates the proposed action **deterministically** against the controls retrieved from the Controls Repository." (p.11) — the determinism is aspirational, because the Controls Repository explicitly admits "AI-specific controls (e.g., evidence quality, envelope integrity checks)" which "may involve **probabilistic or semantic** assessment" (p.11). The paper's own architecture therefore contains the probabilistic element it criticises, one layer down. §14 uses this.

**The citation chain.** SAFR's references (p.26) and its footnotes (pp.4–6) build a specific intellectual lineage. Every one was checked against the paper's own reference list this pass:

| Cited work | SAFR's use of it | Where |
|---|---|---|
| Kasirzadeh & Gabriel (2026), "Agentic profiles for effective AI governance", *Nature* 656, 320–328 | Agents characterised across four dimensions — autonomy, efficacy, goal complexity, generality — "provid[ing] a basis for calibrating governance measures" | p.4, fn.1 ✅ |
| Davidovic & Tourpe (2026), IMF Note 2026/004, "How agentic AI will reshape payments" | Traceability, opacity, systemic effects, cybersecurity, legal uncertainty in agent-mediated payment flows; and a three-layer model (intent/orchestration, control/authorisation, settlement) with the control layer as "the critical governance point" | p.4 fn.2; p.6 fn.7 ✅ |
| Aldasoro & Desai (2025), BIS Working Paper 1310, "AI agents for cash management in payment systems" | Prompt-based experiments on a generative agent supporting intraday liquidity management | p.4, fn.2 ✅ |
| FSB (2024), *The financial stability implications of artificial intelligence*; FSB (2026), *Sound practices for responsible adoption of AI: consultation report* | Correlated model behaviour as a systemic vulnerability; concentration amplifying correlated exposures; herding and procyclicality | p.4, fn.3 ✅ |
| IMDA (2026), *Model AI Governance Framework for Agentic AI (Version 1.5)* | Four core components of agentic systems (models, memory, tools, actions); four-part governance model (use-case bounding, access limitation, human oversight, principal-hierarchy accountability) | p.6, fn.5 ✅ |
| NIST (2023), *AI RMF 1.0* (NIST AI 100-1) | Three characteristics of AI risk (complexity, emergence, systemic impact); Map/Measure/Manage/Govern | p.6, fn.6 ✅ |
| See & Tan (2026), "Compliance-aware agentic payments on stablecoin rails", arXiv:2605.00071 | Mandate-based authorisation using x402 cryptographic signatures and programmable compliance constraints on stablecoin rails | p.6, fn.8 ✅ |
| Szpruch, Sudjianto, Bhatti & Ang (2026), "Scalable runtime governance for agentic AI in financial services", working paper | Decomposing workflows into reusable 'capabilities' with explicit authority, constraints and evidence requirements; governance-semantic telemetry, continuous authorisation, tiered containment | p.6, fn.9 ✅ |
| Dennis & Van Horn (1966); Hardt (2012), OAuth 2.0 RFC 6749 | The capability-based security lineage behind the mandate | p.11, fn.11 ✅ |
| MindForge Consortium (2025a, 2025b) | The Executive Handbook (17 Considerations across four sections) and the Operationalisation Handbook (agentic practices) | p.5, fn.4 ✅ |
| MAS (2023), Purpose Bound Money technical whitepaper; Pham et al. (2026), Global Layer One, "Programmable compliance" | Programmable conditions on tokenised asset transfer; extending those conditions to regulatory compliance | p.16, fn.14 ✅ |
| MAS (2025), *Guidelines on artificial intelligence risk management* | Reference list only — the paper cites the guidelines without substantive reliance | p.26 ✅ |

**One thing the citation chain does not contain: a finance-specific empirical base.** SAFR cites no measured incident, no loss figure, no deployment statistic, and no survey. Every supporting citation is a framework, a working paper, or a conceptual argument. That is normal for a specification, and it is why §14 can say the paper's case for its own necessity is reasoned, not evidenced. Do not cite SAFR for numbers; it contains none.
---

## 4. The Four Components

**The setup sentence.** "SAFR introduces a governance checkpoint between material agent decision and its execution. It consists of four runtime components interacting through the Governance Envelope as a single, structured record of what the agent proposes to do, the action trace supporting the proposal, and the evidence needed to assess it" (p.8). The paper's compact definitions, verbatim (p.8):

- **Agent Identity** — "Binds each proposed action to a recognised, registered agent, verified against that agent's registry entry before any other evaluation proceeds."
- **Controls Repository** — "The institution's configurable rulebook: the controls — drawn from sources such as organisational policies, regulatory requirements, product rules, and user-provided mandates — against which a proposed action is checked."
- **Disposition Engine** — "Evaluates each in-scope action against the controls retrieved from the Controls Repository and resolves it to one of the possible outcomes."
- **Audit Log** — "A tamper-evident, append-only record of every governance decision."

And the claim about the set: "Together, these ensure that no agentic action reaches execution without having been declared, authorised, and assessed. SAFR is an industry reference model where each mechanism defines a condition that should hold for every consequential agentic action, leaving the form of implementation to the deployment context." (p.8) Note the register: *defines a condition that should hold*, not *must hold*. The whole paper speaks in conditions that should hold (§14).

**Component by component, with the failure path each one owns:**

| Component | The condition it guarantees | Input | Output | Failure path in the paper |
|---|---|---|---|---|
| **Agent Identity** | The action is bound to a registered, resolvable agent before any other assessment runs | Governance Envelope (claimed identity), registry entry | Confirmed identity binding, carried forward to the Controls Repository | "An envelope that fails this check results in the proposed action being rejected at this stage." (p.10). "An envelope that fails this check is rejected immediately and the failure logged." (p.13) |
| **Controls Repository** | The controls applicable to *this* agent and *this* action type are retrievable and current | Verified identity + action type; institution's policies, regulatory requirements, product rules, user mandates | The control set to be evaluated, with parameters | Not specified as a failure path. The paper describes retrieval and validity periods (p.11) but not what happens if retrieval fails or a control has expired mid-flight — §14 |
| **Disposition Engine** | A defined, binding outcome exists for every proposed consequential action | Envelope + retrieved controls + configured thresholds | One of four outcomes, with "a specific reason recorded" (p.12) | Not specified. No fail-open, fail-closed, timeout or degraded-mode behaviour — §14 |
| **Audit Log** | The decision and its basis survive, unchangeable, independent of the agent | Envelope as submitted, mandate, outcome, rules applied, basis, stage timings | An append-only entry usable by compliance systems and for reconstruction | "Once written at the point of decision, an entry cannot be modified by the agent or by any downstream system without detection" (pp.12–13). Nothing is said about the log being unavailable — §14 |

**Agent Identity: what it is not for.** The paper is unusually explicit, and this is the line the brief asked for:

> "**Agent Identity should not be understood as a mechanism for trusting the agent's reasoning or output.** SAFR assumes that an agent's proposed action still requires independent governance assessment. The purpose of Agent Identity is to bind the proposed action to a recognised agent, determine which controls apply to that agent and action type, verify whether the agent is authorised to invoke the relevant capability, and preserve an accountable audit record." (p.10)

Read that against the non-human-identity discipline in [../technology/non_human_identity_guide.md](../technology/non_human_identity_guide.md): identity is a *binding* and a *lookup key*, not a trust signal. A bank that has built agent identity as "the agent authenticated, therefore proceed" has built the opposite of what SAFR asks for. The paper's own logic chain is worth reproducing because it is the tightest reasoning in the document: "An outcome produced by the Disposition Engine is only as reliable as the identity that was presented to it. If the agent's identity cannot be verified, the Controls Repository cannot be correctly consulted, and the Audit Log cannot capture an accountable record." (p.10) Identity is a *precondition of correct control selection*, not a security control over the agent's behaviour.

**The registry problem the paper raises and does not solve.** SAFR distinguishes two network contexts:

- **Closed-loop**: "where the agent acts entirely within a single institution's infrastructure — the relevant registry may be the institution's own, and identity resolution is a direct lookup against it." (p.10)
- **Open network**: "An agent may be registered with **multiple identity databases** (e.g., the deploying institution's internal registry, a payment network's agent registry, or an inter-institutional directory). In these settings, the Agent Identity component **must also determine which registry is authoritative** for the context of the proposed action and retrieve the appropriate identifier accordingly." (p.10)

That is the whole treatment. The paper names the hard question — *which registry is authoritative* — states it as a requirement on the component, and stops. There is no resolution protocol, no precedence rule, no statement about what happens when two registries disagree, no revocation-propagation model, and no reference to any registry standard. It is the clearest example of a gap the paper knows about: a component is required to determine an answer the specification does not supply. The nearest partial answers live in the paper's own contributor case studies — Circle's ERC-8004 on-chain identity resolvable by "the institution's own registry or, in open-network transactions, through the Circle Payments Network" (p.21), and Visa's Token Requester Identifiers identifying "a registered agent acting on behalf of a consumer" at the network level (p.21) — but those are three different vendor answers to the same unresolved question, which is the definition of the fragmentation problem SAFR set out to fix in its own §"the third gap" (p.7).

**What the paper does not say about the four components.** It does not specify: the envelope schema (fields, types, encoding); the registry API; how controls are versioned or how a mid-flight control change is handled; the ordering semantics when a Deny and an Escalate condition both fire; how the four components are separated in a single institution (process, network, or trust boundary); or any conformance test. Those are the gaps a bank fills when it implements — and they are where §16's questionnaire bites.

---

## 5. The Governance Envelope

**Why the envelope is the centre of the design.** Four components exchanging one record is a design choice with a consequence the paper never states outright: the envelope is the *only* interface, so the quality of the governance is bounded by the quality of the record. If the envelope is thin, the Disposition Engine has nothing to decide on; if the envelope is agent-authored, the Audit Log records the agent's story about itself. The paper is aware of the second risk. This section is about how far its answer goes.

**The three classes, verbatim (p.9).** "Before any in-scope agentic action can be executed, it should be packaged with the context needed to assess it. This package is the governance envelope. The envelope captures three classes of information:"

- **Action** — "the action type, and the scope and parameters of the proposed action."
- **Action trace** — "the **observable** steps the agent executed in arriving at the proposed action, for example, the tool calls made, data retrieved, checks performed, and evidence relied on."
- **Context metadata** — "the agent identity, applicable mandate, current account or system state, and operative policy constraints."

Note the word *observable* (a v1.1 change — v1.0 said *actual*, §2). "Observable" concedes that what cannot be observed is not in the trace. That is honest, and it also means the trace's completeness is bounded by the observability stack, which is [../technology/ai_llm/agentops_guide.md](../technology/ai_llm/agentops_guide.md)'s territory rather than SAFR's.

**Why capturing a trace is supposed to matter.** "Capturing the action trace makes the envelope a governance artefact: the observable basis for the proposed action is preserved at the point of proposal, available for validation and subsequent review **without reconstructing or relying on the agent's internal reasoning**." (p.9) The last clause is the whole point of the envelope: a bank should never have to ask a model why it did something. That is a defensible and important standard, and it is stronger than most agent-governance documents state it.

**The sentence that carries the intellectual move, and the control attached to it:**

> "**The governance envelope should not be treated as self-verifying.** Where the action details and action trace are supplied by the agent, consistency between them does not establish that they accurately reflect the action proposed or the steps actually performed. Where feasible, these fields should therefore be checked against records captured independently of the agent, such as the initiating instruction, the actual action payload, and system-generated records of tool calls and data access." (p.9)

Three things to notice, and they are the difference between a citation and a reading:

1. **"Where feasible"** is the escape hatch. The control is conditional on feasibility, and feasibility is undefined. A bank can read this as optional at exactly the point where it is hardest — an agent whose tool calls are not independently logged.
2. **"consistency between them does not establish that they accurately reflect..."** is a precise statement of a threat: internal consistency is not evidence of truth. It is the same argument a bank's audit function already makes about self-attested controls.
3. **The cross-check is against records the agent did not produce**: the initiating instruction, the actual action payload, system-generated tool-call and data-access records. This is the paper's most implementable demand on the platform layer, and it is **new in v1.1** — v1.0 framed the problem as adversarial injection and called the envelope "a document to be authenticated against its origin" without naming the independent records (§2).

**Binding and protection.** "The envelope should also be bound to the verified agent, session and applicable mandate, and protected against subsequent alteration." (p.9) ✅ Two mechanisms are named here and neither is specified: *binding* (what cryptographically, at what granularity, to what key) and *protected against subsequent alteration* (hash, signature, append-only store, or all three — the footnote list in §9 is where the technical controls finally appear). The required *function* is stated; the *form* is left to the institution, consistent with p.8's "leaving the form of implementation to the deployment context".

**What the envelope must contain, as the paper puts it.** "The governance envelope is intended to provide a complete and coherent representation of the proposed action at the point it is submitted for governance. It should contain the fields needed to identify the agent, describe the action, capture the action trace, and supply the relevant context for assessment. The action trace should document how the agent arrived at the proposal, including the steps taken, tools used, data retrieved, and checks performed, and evidence relied on. The proposed action should be understandable from that record, so that the envelope functions as a faithful declaration of what the agent intends to do and the basis on which it reached that proposal." (pp.9–10)

**What the envelope does not capture — the paper does not say.** This is a genuine gap, verified by search: the paper never enumerates what an envelope is *not* required to carry. It also does not say:

- whether the envelope includes the **model identity and version** that produced the proposal (it is not named in any of the three classes; the agent identity is, the model is not). For an agent estate under [../technology/ai_llm/agent_versioning_guide.md](../technology/ai_llm/agent_versioning_guide.md), that omission matters: an audit log that cannot tie a decision to a model build cannot support the reconstruction the paper promises.
- whether the envelope carries **prompt/context payloads** or only a reference to them, and how data minimisation (§9) applies to the action trace when the trace contains customer data.
- whether **negative evidence** — the checks the agent says it performed and did not find — is in scope. The trace is described as "checks performed", which is ambiguous between performed-and-passed and performed-and-reported.
- **how the envelope is generated by a gateway** (a gateway sees the API call, not the reasoning that produced it — §11 flags this as a question the paper leaves open).
- **latency or size budgets.** No bound is given, in a section whose entire value depends on the envelope arriving before execution.

Flag all five as gaps rather than defects: a reference architecture is allowed to leave form open. But a bank should write down its own answer for each, because the paper's silence will be read by a supervisor as the bank's choice.

---

## 6. The Disposition Engine and the Four Outcomes

**The engine's job, as the paper describes it.** "The Disposition Engine evaluates the proposed action deterministically against the controls retrieved from the Controls Repository. Not all in-scope actions warrant the same treatment: an instruction to retrieve a document carries materially different consequences from an instruction to execute a payment or suppress a compliance alert. The Disposition Engine makes this differentiation explicit and systematic, producing a defined, binding outcome for every proposed consequential action calibrated to the specific risk it presents, whether realised as a fixed threshold lookup or a multi-factor risk assessment." (pp.11–12) The last clause is a significant admission: **"whether realised as a fixed threshold lookup or a multi-factor risk assessment"** — the engine is deterministic in *resolution*, not necessarily in *evaluation*, and the paper permits either a table or a model.

**The four outcomes, verbatim (p.12):**

- **Deny** — "the proposed action violates a hard regulatory or policy constraint, or presents a risk profile above defined thresholds. The action is rejected before execution, with a specific reason recorded."
- **Escalate** — "the proposed action is within scope and below hard constraints, but above the threshold for autonomous execution. The action is held pending human review before proceeding."
- **Auto-Execute** — "the proposed action is within scope, below hard constraints, and within defined risk thresholds. The action proceeds without requiring human intervention."
- **Observe** — "the proposed action is permitted to proceed but is flagged for monitoring; the action executes while a structured observation is logged for subsequent review. This outcome is used where the action does not meet the threshold for escalation but presents a pattern or signal the institution has configured as warranting attention."

And the invariant that makes the log independent of the outcome: "All four outcomes feed into the Audit Log, which operates independently of which outcome was reached." (p.12)

**The five calibration factors, verbatim (p.12):** **action reversibility** ("whether the action can be undone if it produces an unintended result") · **financial materiality** ("the monetary value and potential loss exposure of the action") · **customer impact severity** ("the potential effect on customers if the action is erroneous or unauthorised") · **regulatory sensitivity** ("whether the action type is subject to specific regulatory obligations or heightened scrutiny") · **novelty or anomaly** ("whether the action departs from established patterns within the mandate"). Direction of travel: "Higher-risk profiles shift outcomes toward Deny or Escalate. Lower-risk profiles receive Auto-Execute or Observe." (p.12)

**The design-time rule — the paper's most consequential governance claim:**

> "**The calibration is set at design time through the governance parameters of the controls, ensuring that threshold-setting is subject to appropriate review before deployment.**" (p.12)

Three consequences, none of them drawn by the paper:

1. **The number is signed by a human before it does any work.** A threshold set at design time is a decision made under uncertainty, with no data yet on what it will produce — which is exactly the class of decision a second line exists to make, and exactly the class that tends to get delegated to whoever owns the configuration file.
2. **"Subject to appropriate review"** is the whole control, and it is not a control. What review, by whom, with what evidence, recorded where, re-performed how often — the paper says none of it. §7's Controls Repository discussion is where this lands; §16 asks who signs.
3. **Design time is not the same as approval time.** SAFR says nothing about recalibration cadence, drift detection, or the board-level question of how a bank knows its thresholds still reflect its risk appetite months after deployment. Compare the control-testing machinery in [agentic_grc_guide.md](agentic_grc_guide.md) — whose own thesis is that an agent testing a control is itself a control that needs testing — and note that SAFR leaves the recalibration loop entirely unspecified.

**The line that matters most to a workflow designer.** Verbatim, p.13:

> "**In multi-step agentic workflows, each consequential action should be evaluated independently. An Auto-Execute or Observe outcome at one step carries no authority into the next** (i.e., prior authorisation should not carry forward as the agent adapts to intermediate results and changing conditions)."

Read this slowly, because it invalidates a design pattern that is extremely common in agent frameworks, where a plan is authorised once and then executed step by step. Under SAFR, the authorised thing is the **action**, not the **plan**; every consequential step re-enters the checkpoint, re-retrieves the mandate, and re-resolves an outcome. The parenthetical is the rationale: adaptation between steps is precisely what makes prior authorisation unsafe. Two implications the paper does not spell out:

- **Cost scales with steps, not with decisions.** A three-step workflow with three consequential steps is three envelopes, three disposition evaluations, and three log entries. For a workflow whose steps are individually trivial but collectively material, the paper has no aggregation rule — and no statement that a sequence of individually below-threshold actions could constitute a breach. Rate limits (p.18) are the only mechanism pointed at that, and rate limits are per time window, not per intent.
- **No "de minimis" exemption.** "Each consequential action" — with *consequential* undefined. Who decides which steps are consequential? The Controls Repository's permitted-action-type list (p.11) implicitly answers it, which means the definition of "consequential" is itself a control, set at design time, by the same person.

**SAFR's four outcomes versus the repository's four postures.** [../technology/ai_llm/agent_decision_policy_guide.md](../technology/ai_llm/agent_decision_policy_guide.md) owns four human-facing postures — **Ask, Recommend, Act, Wait**. SAFR owns four outcomes — **Deny, Escalate, Auto-Execute, Observe**. The four-against-four symmetry is seductive and mostly false. The leaf's judgement, and this guide's:

| SAFR outcome | Nearest posture | The same? | Why |
|---|---|---|---|
| **Auto-Execute** | **Act** | Essentially yes | The agent performs the action without a human in the loop. Both are permissive outcomes with a threshold condition. |
| **Escalate** | **Ask** | Yes on the mechanism, no on the subject matter | Ask is a posture the *agent* adopts toward a *user*; Escalate is the *checkpoint* holding the action for *review*. In Ask, the human is part of the workflow's design; in Escalate, the human is an exception path with a timeout. Same shape, different party and different clock. |
| **Deny** | **(no equivalent)** | No | None of Ask/Recommend/Act/Wait is a *refusal*. Wait is "do not act yet"; Deny is "never, here is the rule". SAFR's Deny is a control outcome about a constraint; the postures are about autonomy. |
| **Observe** | **no equivalent** | No | Observe is the outcome with no posture analogue: it permits the action *and* creates an obligation to look at it later. It is a disposition about the *record*, not about the *decision*. |
| — | **Recommend** | No | Recommend is a posture in which the agent produces a proposal for a human to execute. SAFR has no equivalent outcome because an agent that only recommends never reaches the checkpoint at all — by construction it is not initiating an action. |

**Conclusion: they are not the same four, and the mismatch is informative.** Two of SAFR's four (Deny, Observe) have no posture analogue; one posture (Recommend) has no outcome analogue; and the one pair that looks like a match (Escalate/Ask) differs in who is asking and what deadline applies. The postures answer *how much autonomy does the agent have in this workflow*; the outcomes answer *what did the checkpoint decide about this action, right now*. A bank needs both, and the mapping table above is the cheapest way to see which vocabulary it is missing. Use the postures for design (what does this agent's job look like), and the outcomes for the record (what did the checkpoint say at 14:03:07 on this payment).

**Note on the ambiguity the paper leaves.** Observe is defined as an outcome that permits an action "while a structured observation is logged for subsequent review" — but nothing says who performs that review, when, or what the consequence of failing to perform it is. §14 makes this the "duty to act" critique. It is also the outcome most likely to be overused, since it is the only one that lets a workflow proceed without a human *and* without a clean conscience.

---

## 7. The Controls Repository and the Mandate

**Why this is the hard component.** The Disposition Engine is a decision table; the Audit Log is an append-only write; Agent Identity is a lookup. The Controls Repository is where a bank has to write down, in machine-readable form, what it will and will not allow an agent to do — and that is the one component for which the institution, not the specification, is the source of truth. The paper's own description concedes the point: it is "the institution's configurable rulebook" (p.8), and "Configuration of the controls should be owned by the institution's **risk and compliance leadership**" (p.18) — the one place the paper names a human function with an ownership duty over the components.

**Sources of controls.** "the controls — drawn from sources such as organisational policies, regulatory requirements, product rules, and user-provided mandates" (p.8). Controls "take different forms depending on their source": "regulatory requirements impose categorical constraints that apply broadly across action types; product rules define operational boundaries for specific classes of action; and user-provided authority captures the scope that a user has delegated to a specific agent" (pp.10–11).

**Generic versus AI-specific controls.** "Controls may be broadly categorised by their nature. **Generic controls** (e.g., authorisation checks, exposure limits) apply to any actor and are typically deterministic as they evaluate against fixed thresholds or categorical rules. **AI-specific controls** (e.g., evidence quality, envelope integrity checks) apply specifically to agentic actions and may involve probabilistic or semantic assessment." (p.11) The distinction is the paper's most useful conceptual contribution to control design, because it separates the controls a bank already has (authorisation, limits) from the controls it does not (evidence quality, envelope integrity) and it says plainly that the second class may not be deterministic. Everything a bank currently calls "a limit" is in the first class and migrates cheaply; everything that makes SAFR novel is in the second and does not.

**Table 1, verbatim (p.18) — the four named categories and what the institution decides:**

| Control category | What the institution decides (verbatim) |
|---|---|
| **Authorisation** | "Which agents are permitted to act for which principals. Who can delegate authority to whom, and to what depth. Which action types each agent class is permitted to initiate." |
| **Exposure Limits** | "Per-action and aggregate value threshold. Below the threshold, autonomous actions are permitted. Above it, human review is required or the action is blocked. These mirror existing delegated authority frameworks and should be set to match them." |
| **Rate Limits** | "Maximum action rate per time window. Protects against runaway agents, data feed errors, and adversarial prompt injections that cause agents to act at abnormal speed or volume." |
| **Evidence Quality** | "Minimum confidence threshold and required evidence for autonomous execution. Actions where the agent's **stated confidence** falls below the threshold are routed to human review regardless of value." |

Two sentences in that table deserve a marker pen. In **Exposure Limits**, "**These mirror existing delegated authority frameworks and should be set to match them**" — so the exposure thresholds are *not* a new instrument; they are the existing delegated-authority limits expressed in a place a machine can read. That is the paper's strongest continuity argument and its most actionable instruction: if your treasury mandate says an agent may release payments to SGD 250,000, SAFR asks you to write 250,000 somewhere a Disposition Engine reads.
In **Evidence Quality**, the threshold keys off the agent's "**stated confidence**" — a number the agent supplies about itself. This is the deepest unresolved problem in the paper. A confidence threshold that is self-reported is a threshold the agent's own output can satisfy; the paper elsewhere refuses to treat the envelope as self-verifying (p.9) and here builds a control category on a self-reported field. A bank implementing this should ask whether "confidence" is calibrated (does 0.9 mean 90%?) before it sets a threshold on it, and should expect the honest answer to be no. §14 carries this as the sharpest internal contradiction in the document.

**The control parameters — five, verbatim (p.11).** "Controls encode the parameters of an agent's permitted authority, such as: **Permitted action types** — the action types the control governs. **Decision logic** — the rules and thresholds to be evaluated against. **Escalation conditions** — the circumstances under which review is required before execution. **Validity period** — the timeframe within which the control is operative. **Principal authority** — the hierarchy from which the control derives its force, and the authority retained to update or revoke it."

`Principal authority` is the field that answers "who signed this threshold". It is the fifth field, it is described in one clause, and it is the one that turns a configuration table into an accountability artefact. If a bank implements four of the five fields and skips this one, it has implemented the engine and lost the governance. Rebuild the question as a data-model requirement: *every control row must carry the identity of the authority that set it and the authority that can revoke it, and that field must be populated from an authoritative record, not typed by the implementer.* Compare [agentic_grc_guide.md](agentic_grc_guide.md), which owns the accountability-attribution argument; this guide's contribution is only the field-level observation.

**The mandate: delegation as a machine-readable object.** "A mandate is the mechanism through which delegated authority is scoped and expressed in machine-readable form. Where a principal authorises an agent to act on its behalf, the mandate records that delegation explicitly, capturing what the agent may do, within what limits, and under what conditions." (p.11) Note what a mandate is *not* in SAFR: it is not a contract, not a policy document, not a prompt instruction. It is a data structure the Controls Repository can resolve against, and §6's independent-evaluation rule means it is re-read on every consequential action.

**The capability-based security lineage.** "This draws on a well-established paradigm in access control: **capability-based security**, in which authority is held in a discrete, bounded token that confers specific rights on its bearer without requiring consultation of a global permissions registry." (p.11) The footnote gives the ancestry: Dennis and Van Horn (1966), where "a capability identifies an object and the permitted operations over it", and the principle "that authority should be expressed in an unforgeable token or reference that carries authority directly rather than resolved against a global permissions registry at runtime, underlies modern access delegation standards including OAuth 2.0 (Hardt, 2012)" (p.11, fn.11). ✅

The lineage is honest, and it exposes a tension in the paper's own architecture that the paper does not resolve. A capability is *self-contained authority*: presenting the token is sufficient. SAFR's mandate is described as a capability ("without requiring consultation of a global permissions registry") — and yet SAFR's own Agent Identity component requires exactly a **registry lookup**, and in open networks a determination of *which* registry is authoritative (p.10). So SAFR's delegation model is capability-shaped while its identity model is registry-shaped. Both can be true at once (a capability bound to a registry-verified identity), but the paper never says how the two compose, and the composition is a design decision with real consequences for revocation: a capability presented without a registry lookup cannot be revoked; a capability that requires the lookup can be. Write down which one you have built.

**The AP2 example.** "A prominent example is the **Agent Payments Protocol (AP2), which uses cryptographically signed 'mandates' to establish an AI agent's spending authority. These mandates capture user instructions and operational constraints, providing counterparties with verifiable, non-repudiable proof that a machine-to-machine transaction is fully authorized and within scope.**" (p.11, fn.10) ✅ That is the only named external standard SAFR points to as an implementation of its mandate concept — and the paper gives it a footnote, not a section. A bank building to AP2 should note that the paper treats AP2 as *an* example, not as *the* mandate format; SAFR's mandate is a design requirement, and no wire format is specified anywhere in either version.

**The rule that closes the loop on agent agency.** Verbatim, p.11:

> "**An agent cannot extend the scope of a mandate through its own reasoning or inference.** Authority is explicit, structured, and defined by the mandate, not inferred by the agent."

This is the sentence that makes SAFR architecturally different from prompt-level guardrails, and it is the one to put in front of a development team that has been told "make sure the assistant only does what it's allowed to do". A guardrail asks the model to respect a boundary; a mandate makes the boundary a data structure the agent has no write access to. The claim is about *scope*: an agent cannot widen *what* it may do. It says nothing about an agent choosing *among* the actions in scope in a way its principal would not have chosen — that is the discretionary problem, and SAFR's answer to it is the calibration of the risk profile (§6), not the mandate.

**What the repository does not specify, and a bank must.** Field-level schema; where the mandate lives and who writes it; how a mandate is revoked and how revocation reaches an in-flight agent; the relationship between the mandate and the customer's underlying authority (for a payment agent acting for a corporate client, whose mandate is it — the bank's authority over its own agent, or the client's authority over the bank's agent? SAFR's "principal" is ambiguous here and the case studies do not settle it); and how a mandate expires safely when the Controls Repository is unreachable (§14).
---

## 8. Escalation That Is Substantive, Not Nominal

**The paper's own test.** "When defining the controls to determine the thresholds required for escalation to a human reviewer, institutions **must** assess three operational dimensions to ensure that escalation is substantive rather than nominal." (p.19) ✅ — note that this is one of the eight *must*s in the document (§14). It is also the only place where the paper imposes a duty of assessment rather than of design, and it does so with a phrase that should be quoted in every escalation design review:

> "...an escalation function that generates more reviews than the institution can meaningfully process defeats its own purpose." (p.19)

**The three dimensions, verbatim (p.19):**

1. **Escalation volume.** "Institutions should assess the volume of actions it can manually assess. An escalation function that generates more reviews than the institution can meaningfully process defeats its own purpose."
2. **Review turnaround.** "Escalations to a human reviewer should include a timeout window. **If no decision is made within that period, the action should default to block or be escalated to a senior reviewer.** The window should reflect realistic reviewer availability, including overnight and weekend coverage for time-sensitive domains."
3. **Reviewer authority.** "Reviewers must have clear authority to approve, modify, or decline escalated actions. **Their decisions should carry the same institutional weight as the original agent decision.** Escalating to someone without authority creates the appearance of oversight without making it effective."

**Note the two echoing sentences.** The second gap in the problem statement (p.7) ends "This gives the appearance of human oversight without the substance of it." The third dimension here ends "creates the appearance of oversight without making it effective." The paper uses the same construction twice, once to diagnose an existing failure and once to test a new design. That is deliberate and it is the correct test: **an escalation path is a failure if its reviewers cannot say no.** A bank that routes escalations to a service desk, a team lead with no limit authority, or a rota nobody has told about the mandate has built the appearance and not the substance.

**The timeout default is the most consequential operational rule in the paper.** "If no decision is made within that period, the action **should default to block** or be escalated to a senior reviewer." Two things follow:

- **The default is not "proceed".** SAFR's escalation path is fail-closed *by design at the workflow level* — a timeout blocks. This matters because the paper never says anything about failing closed at the *component* level (§14): the one fail-closed statement it makes is about a human not answering. If you are looking for SAFR's answer to "what happens when the checkpoint is down", this sentence is the nearest you get, and it is about a different failure.
- **"Overnight and weekend coverage for time-sensitive domains"** is an instruction to design the rota. A 24/7 payments agent under a mandate that escalates at 02:00 either has a covered reviewer, or defaults to block, or escalates to a senior reviewer who may also be asleep. The paper names the requirement and leaves the staffing to the institution — which is where §15's arithmetic comes in.

**The arithmetic a bank should do before it signs the thresholds.** The paper asks institutions to "assess the volume of actions it can manually assess" (p.19). It does not supply the formula. The formula a bank needs, in five lines:

```
escalations per month   = actions per month × escalation rate
escalations per day     = escalations per month ÷ business days
reviewer-hours per day  = escalations per day × minutes per review ÷ 60
reviewers needed        = reviewer-hours per day ÷ review hours per shift
timeout rate            ≈ 1 − (reviewer capacity per window ÷ arrivals per window)
```

And the step everyone skips: **the timeouts are work too.** A block-by-timeout returns the action to the queue, where it is reviewed a second time, at a lower customer-service standard, often the next morning. So the effective load is:

```
queue load = escalations + timeouts (re-presented after block)
```

§15 works these numbers for a payments agent at Cymbal Bank. The result is not a rounding error: at a 5% escalation rate on 240,000 monthly actions, a bank needs ~15 full-time reviewers at 12 minutes per review, and a six-person team leaves ~58% of escalations to time out into block. **The difference between a 2% and a 5% escalation threshold is the difference between six reviewers and fifteen** — an eight-figure annual decision made by whoever typed the exposure limit into the Controls Repository. That is the governance-economics loop the paper identifies and does not close: tight thresholds buy safety with headcount, and the headcount is not in any budget the paper names.

**One more question the paper does not answer: who reviews the reviewer?** The three dimensions cover capacity, turnaround, and authority. There is no monitoring dimension: no requirement that escalation outcomes be sampled, that override rates be tracked, or that a reviewer who approves 100% of escalations be identified. Reviewer override rate is the obvious KRI for this control and it appears nowhere in SAFR. A bank adopting SAFR should add it, because an escalation path with a time-limited human and no override monitoring is an escalation path that will converge on "approve and move on" under volume — which is precisely the "nominal" outcome the three dimensions were written to prevent.

---

## 9. The Audit Log and the Record at the Point of Decision

**The definition.** "Every governance decision produces an entry in the Audit Log, which serves as an **immutable, tamper-evident record** that captures the complete history of every in-scope action an agent takes, and every decision made about it. Once written at the point of decision, **an entry cannot be modified by the agent or by any downstream system without detection**, supported by appropriate integrity and confidentiality controls. The governance history is preserved exactly as it occurred." (pp.12–13) ✅

Note the phrase "by the agent **or by any downstream system**" — the threat model includes the bank's own systems, not only the model. That is a stronger statement than most operational logging makes, and it implies separation of duties between the component that writes the log and the systems that read it.

**The required fields, verbatim.** "Each log entry should capture the essential elements of a governance decision: **the governance envelope as submitted, the mandate against which the action was checked, the outcome produced by the Disposition Engine, the specific rules applied, the basis for that outcome, and the time elapsed at each stage**, subject to appropriate data minimisation, access controls, and retention requirements. Beyond these essentials, institutions have flexibility in how they structure and extend their log to fit their own compliance infrastructure and operational context." (p.13) ✅

Six fields, and the sixth is the one that makes the record operationally interesting: **"the time elapsed at each stage."** Stage timings turn the audit log into the only dataset from which a bank can answer *is the checkpoint fast enough* and *is the escalation queue the bottleneck*. The paper never says so; a bank building to this should treat the timings as a telemetry asset, not an audit by-product.

**The two purposes, verbatim.** "The Audit Log serves two distinct purposes. **Operationally**, it provides the structured governance record that existing compliance platforms, AML/KYC systems, transaction monitoring, and sanctions screening can draw on in order to assess agent-initiated actions. **For accountability**, it is designed to ensure that every action an agent takes, and every decision to allow, deny, escalate, or observe that action, can be fully reconstructed and reviewed **without relying on the agent's own account of what occurred**. The log is the authoritative record, independent of any party with an interest in how events are characterised after the fact." (p.13) ✅

That last sentence is the one this guide quotes in §1 as SAFR's second load-bearing claim. It is worth noting its exact scope: it is a statement about the log's *independence*, not about its *completeness* or *correctness*. The log is authoritative about what the checkpoint decided; it is not thereby authoritative about what the agent actually did, because the envelope's action trace is agent-supplied unless cross-checked (p.9). The two sentences together give you the right reading: **the log is authoritative; the envelope inside it is evidence that requires corroboration.** A reviewer who reads a log entry as "what happened" rather than "what was recorded" has mis-read the paper.

**The integrity controls, verbatim from footnote 12 (p.13):** "Types of integrity and confidentiality technical controls include **cryptographic hashing, digital signatures, append-only storage, timestamping, encryption, key management, and permissioned access**." ✅ Seven controls, all named, none specified. This is the paper's characteristic move: enumerate the function, delegate the form. For a bank, the list is a checklist to map to its own reference architecture — and the interesting item is **key management**, because the others depend on it and it is the one that cannot be locally bootstrapped by an agent-side team.

**The tension the paper names and does not resolve: retention versus minimisation.** The same sentence that lists the six essential fields qualifies them "**subject to appropriate data minimisation, access controls, and retention requirements**" (p.13). But the fields include **the governance envelope as submitted**, which includes the action trace, which includes "data retrieved" (p.9) — i.e. potentially customer data, and potentially the very data whose retention is minimised everywhere else in the bank. So the paper creates two pulls on the same record: keep everything needed to reconstruct the decision ("the complete history of every in-scope action", p.12; "preserved exactly as it occurred", p.13), and hold only what is necessary. It does not say how the two are reconciled, it names no retention period, and it does not distinguish the retention of the *decision record* (outcome, rules, timings — low-PII) from the retention of the *envelope* (trace content — high-PII). The obvious implementation is to separate the two stores with different retention clocks and a pointer between them; that is a design choice, not a paper requirement, and it should be documented as the bank's own answer. §15 does the volume arithmetic for a seven-year retention.

**What the Audit Log is not.** The paper does not position it as a systems of record replacement: the compliance platforms keep their own records (p.16: SAFR's purpose "is to generate the structured governance record needed to assess agent-initiated actions, not to replicate the compliance assessments those platforms already perform"). Nor is it a regulator-reporting mechanism, a model-monitoring log, or an incident register. It is the record of **the checkpoint's decision**, and the paper's claim to novelty is that no such record exists today at the point of action.

---

## 10. Where SAFR Sits in the Stack, and What It Is Not

**The layer sequence, as the paper walks it.** "No layer is a substitute for any other. SAFR operates after model-level guardrails and before the proposed action is executed, delivered, or otherwise relied upon in a financial-services workflow." (p.15) The walk, from top to bottom:

- **Application and agent guardrails.** "What the agent can propose may already be constrained by controls built into the application and the agent itself, including capability restrictions, content filtering, prompt defences, and other guardrails that limit available actions and screen out harmful, malformed, or policy-violating outputs before they leave the model. These controls are important, but they do not by themselves determine whether a proposed financial action should proceed." (p.15) The reason given: "Many financial actions require additional evaluation against delegated authority, institutional policies, regulatory requirements, client-specific constraints, or supporting evidence. An action may fall within an agent's permitted capabilities yet still require assessment as to whether it is authorised, appropriate, and sufficiently justified in its particular context." (p.15)
- **SAFR.** "SAFR sits between the agent and the execution environment, taking the proposed action and evaluating it deterministically against the relevant controls to decide whether it can be executed by the agent, must be escalated for human decision, or must be rejected. This is the point at which the institution determines, before execution, whether the agent is permitted to do what it proposes to do and under what conditions it may proceed." (p.16)
- **Settlement rails and downstream systems.** "Where value moves, settlement layer enforcement, network rules, and scheme compliance come into effect... Card network rules, SWIFT message standards, ACH operating rules, machine-to-machine execution protocols like the Machine Payments Protocol (MPP), and programmable settlement conditions such as Purpose Bound Money (PBM) or stablecoin controls determine whether and how the transaction is processed once submitted." (p.16) ✅ with fn.13 (MPP "co-developed by Stripe and Tempo") and fn.14 (PBM, MAS 2023).

**The non-payments downstream list — this is what makes the paper more than a payments story.** "However, not all consequential financial outputs involve payment rails. Where the agent produces an investment recommendation, credit assessment, compliance disposition, insurance claims decision, regulatory filing, or customer communication, the relevant downstream environment may instead be an **advisory platform, trading system, credit engine, compliance case-management system, claims platform, regulatory-reporting system, or client communication channel**. These downstream controls remain essential, but they operate after SAFR has determined whether the agent may take, transmit, or rely on the proposed action in the first place." (p.16) ✅ Seven downstream environments mapped to seven output types, and the mapping is the useful artefact: it tells a bank which systems its checkpoint must sit *in front of*, and it is the list an architecture team should copy into a design document verbatim.

**"What SAFR is not" — the pair the brief asked for, quoted.** ✅ (p.16)

> - "**Payment schemes and settlement rails move money; SAFR governs the decision to move it.** Systems such as SWIFT, card networks, and multilateral payment platforms handle transmission, while SAFR performs the pre-execution evaluation that comes first."
> - "**Existing compliance platforms serve a different function.** SAFR may incorporate checks such as sanctions screening and AML triggers, but its purpose is to generate the structured governance record needed to assess agent-initiated actions, not to replicate the compliance assessments those platforms already perform."

Plus two more the paper adds (pp.16–17):

> - "**The same distinction applies to LLM safety tools.** Content moderation, prompt-injection defences, and output filtering operate at the model's input/output layer, governing what the model produces. SAFR operates at the execution layer, governing whether the proposed action is authorised and executable before it proceeds downstream. These layers are complementary and not interchangeable."
> - "**Nor is SAFR a managed service.** It serves as an industry reference for institutions to implement within their own infrastructure, using their own rule configurations and governance arrangements."

The "not a managed service" line is the one that sets the adoption bill. There is no vendor to buy SAFR from, no hosted validator, no certification body. A bank implements four components, or it does not adopt.

**The honest reading of the layer claim.** SAFR's claim to a distinct layer is sound and its boundary statements are unusually careful — but the boundary against *existing compliance platforms* is the one with the most practical friction. "SAFR may incorporate checks such as sanctions screening and AML triggers" (p.16) means the checkpoint *calls* those systems. If it calls them before execution, SAFR's Disposition Engine is now on the critical path of a screening system that was already latency-bounded, and its "time elapsed at each stage" field (p.13) will record that. If it does not call them and only records that they were called, then "may incorporate" means "may duplicate", and the bank has two places where a sanctions decision is made. The paper leaves this open, and it is a design decision that should be recorded in the Controls Repository's own documentation.

---

## 11. The Two Implementation Patterns

**The framing.** "Institutions adopt SAFR by integrating its components into their existing technology and governance infrastructure. The degree of change required depends on where an institution is starting from." (p.17) And the anti-topology statement, which is the paper's most quoted implementation line:

> "**SAFR does not require implementation as a single central platform within an institution.** It is a reference architecture for runtime governance, and its components may be implemented centrally, embedded within individual agent deployments, exposed as shared institutional services, or combined through a hybrid model. **What matters is not the topology of implementation, but that each in-scope agentic action is subject to the required SAFR functions before execution or downstream reliance.**" (p.17)

Four topologies named — central, embedded, shared services, hybrid — and a refusal to prefer one. The reason for the refusal is stated: "For some institutions, a central SAFR service may provide consistent policy management, common audit records, and reusable escalation workflows across multiple agents. For others, especially where agents operate in different business lines, technology stacks, or latency-sensitive environments, SAFR functions may be implemented at the agent or workflow level, provided they conform to common institutional standards for governance envelopes, disposition outcomes, control semantics, and auditability." (p.17)

**Those four artefacts are the conformance surface.** Read the clause: "provided they conform to common institutional standards for **governance envelopes, disposition outcomes, control semantics, and auditability**" (p.17) ✅. That is the only conformance language in the paper, and it is the list a bank should build its internal standard from. If a bank writes four internal specifications — envelope schema, outcome vocabulary and its semantics, control taxonomy and its semantics, and audit-log format with retention — it has built everything SAFR requires to permit a hybrid topology. Nothing else in the paper is a conformance requirement.

**Pattern 1 — Native Integration, verbatim (p.17):** "The agent is instrumented to emit a Governance Envelope before each proposed action. The SAFR validator evaluates the envelopes against the institution's controls repository and returns an outcome decision before the agent takes any action. **This pattern is recommended for new agent deployment.** It provides the tightest integration, the most granular governance record and the cleanest audit trail. Any agent built on a modern API or developed in-house can be instrumented with minimal engineering efforts."

**Pattern 2 — Gateway Integration, verbatim (p.18):** "A SAFR gateway intercepts outbound API calls at the infrastructure layer, wrapping each call in a Governance Envelope and evaluating it without any changes to the agent code itself. This pattern is designed for **legacy systems, third party agents or existing deployment where modifying agent code is not feasible**. It allows an institution to bring its existing agents under governance without re-engineering individual systems or blocking development teams. For institutions with many existing agents, the gateway pattern serves as a practical starting point by establishing coverage first and native instrumentation can follow for new builds."

| | **Native** | **Gateway** |
|---|---|---|
| Where the envelope is made | By the agent, before it acts | By the gateway, wrapping the outbound call |
| Agent code change | Required | None |
| Paper recommends for | New deployments | Legacy systems, third-party agents, existing deployments where code change is not feasible |
| Claimed advantages (paper's words) | "tightest integration, the most granular governance record and the cleanest audit trail"; "minimal engineering efforts" | "bring its existing agents under governance without re-engineering individual systems or blocking development teams"; "a practical starting point by establishing coverage first" |
| Sequencing the paper suggests | The destination for new builds | "native instrumentation can follow for new builds" |
| The property neither version states | — | — |

**What a gateway can and cannot see — the paper does not say, and this is the gap that undoes the symmetry.** Verified by search: the paper states no limitation on the gateway pattern, and does not compare the completeness of a gateway-generated action trace against a native one. That silence is a real problem, because the two patterns produce different envelopes by construction:

- A gateway sees **the outbound API call** — destination, payload, headers, timing. It can wrap that in an envelope, and the "actual action payload" (p.9) is exactly what it sees. This is why the gateway is strong on the *Action* class of the envelope.
- A gateway does **not** see the **action trace**: the tool calls the agent made internally, the data it retrieved before deciding, the checks it believes it performed. Those happened inside the agent, before any outbound call. Unless the agent's internal tool calls also leave through the gateway (a real design possibility for tool-using agents, and a design question a bank must answer explicitly), a gateway-generated trace is a *reconstruction from the outside*, not a record of the steps.
- A gateway also does not see the agent's **proposed-but-abandoned** actions, or its reasoning. It cannot populate "checks performed" or "evidence relied on" (p.9) with anything the agent did not emit.
- And if the subject matter of the action is an *internal* call that never leaves the estate — a database write, a queued instruction, an email drafted inside the bank — the gateway may not intercept it at all, which puts the "each in-scope agentic action is subject to the required SAFR functions" requirement (p.17) at risk for a whole class of actions.

The consequence is that **the gateway pattern is not a lower-cost implementation of the same specification; it is a partial implementation of the envelope**. The paper's own standard — the envelope "should not be treated as self-verifying" (p.9) — is *satisfied more easily* by a gateway (its action class is independently observed) and *harder* by native integration (the trace is agent-declared and must be cross-checked). That inversion is not in the paper. A bank choosing a gateway for coverage should write down, in its own words, which envelope fields it is not populating and what compensating evidence it holds. A bank choosing native should write down how it cross-checks the agent-declared trace (p.9's "where feasible").

**The latency question neither pattern answers.** The paper says nothing about how long the checkpoint may take, and nothing about how to handle an action whose deadline is shorter than the evaluation. In a payments path where the downstream rail has a cutoff, "evaluate before execution" and "execute within the window" are competing requirements; the paper names no budget, no priority ordering, and no degraded mode. The stage-timing field (p.13) implies that someone should be measuring it, and §15's arithmetic shows what the queue does when the measurement is high. Flag this as the operational gap that a bank's own non-functional requirements must fill.

---

## 12. The Case Studies

**What these are, and what they are not.** v1.1 contains **eight** case studies (v1.0 contained seven; the Risk and Compliance study is new — §2), each a four-column table mapping a deployment onto Agent Identity, Controls Repository, Disposition Engine and Audit Log. **They are contributors' descriptions of their own deployments — self-reported and in several cases describing a contributor's own commercial product.** The paper presents no verification of any of them, names no assessor, gives no deployment date, no volume, no outcome data, and no indication of which contributor supplied which table. Read them as **illustrations of the four components in a commercial idiom**, not as evidence of adoption or effectiveness. That is a status caveat, not an endorsement, and it is the same standard this guide applies to any vendor case study.

**1. Ant International — Agentic Treasury Protocol (p.20).** Domain: "AI agents autonomously execute treasury functions within policy limits set by a human principal."
- *Agent Identity*: "Each agent holds a **Digital Agent Passport** that identifies it, links it to a named human principal, and records its permitted capabilities. The level of verification required scales with the size and risk of the transaction."
- *Controls Repository*: "The human principal authors a **mandate** specifying what the agent may do, up to what financial limits, and under what conditions. These rules are encoded digitally as **signed, machine-readable policy** rather than held as manual procedures, and remain operative for a defined period."
- *Disposition Engine*: "Policy rules are checked before any payment or trade reaches settlement. Where limits are exceeded, the action is blocked. **Circuit breakers** can halt agent activity at the agent, principal, or counterparty level. **Where instructions are ambiguous, the agent defaults to inaction.**"
- *Audit Log*: "Every transaction produces a tamper-evident record carrying the authorising mandate, the rules applied, and the outcome reached."

Note the two mechanisms that do most of the work here and are *not* in the SAFR specification: **circuit breakers** at three levels, and **default to inaction on ambiguity**. Both are stronger than SAFR's own text, which contains no circuit breaker and whose only "block" default is at a human timeout (p.19). Ant's deployment is doing something SAFR does not require.

**2. Mastercard Agent Pay (p.20).** Domain: "A system enabling registered AI agents to transact on behalf of consumers, with agent identity bound to the payment token."
- *Agent Identity*: "AI agents must undergo a **rigorous registration and identity verification process analogous to KYC**. Each registered agent is assigned an **Agentic Token**: a unique digital identity credential cryptographically bound to the agent's operator and the end-user it represents. Only registered, vetted agents may operate on the Mastercard network."
- *Controls Repository*: "Each Agentic Token is bound to the scope of authority the consumer has granted (e.g., specific merchant or category, maximum amount, and time frame) under a **principle of least privilege**. The consumer's consent is required for each use of the agent's authority, and the agent cannot exceed the limits encoded in its token."
- *Disposition Engine*: "At the point of transaction, the agent presents its **full scope of intent** for validation. The transaction then flows through Mastercard's standard network co-authorisation and fraud screening, augmented by the Agentic Token's identity and intent data — visible to both the network and the issuer — enabling real-time, risk-informed approval."
- *Audit Log*: "The system creates a tamper-resistant record of the consumer's authorisation when an AI agent acts on their behalf, aligned with Mastercard's co-developed **Verifiable Intent** framework. This shared record supports dispute resolution and audit across the ecosystem, while preserving existing consumer protections such as chargeback rights."

**3. Visa Intelligent Commerce (VIC) (p.21).** Domain: "AI agents help consumers and businesses discover, initiate, and complete transactions securely, while retaining the trust, controls, and protections of traditional Visa payments."
- *Agent Identity*: "Agents are formally registered in the Visa ecosystem, with business and legal checks applied at onboarding. Agent-initiated transactions are identified at the network level through **Token Requester Identifiers**, enabling issuers to recognise a registered agent acting on behalf of a consumer and apply risk-based approval decisions accordingly."
- *Controls Repository*: "The consumer's instruction is confirmed via **Passkey** — a FIDO-standard biometric — and converted into a **digital rule stored on the Visa network** specifying permitted amount, merchant scope, and validity period. The agent cannot modify these limits; any attempt to exceed the authorised amount is declined at the network level before the transaction is processed."
- *Disposition Engine*: "At payment, Visa checks the transaction in real time against the stored instruction. Transactions within the mandate (including amount and date) proceed automatically; those outside it are declined without human intervention."
- *Audit Log*: "All key moments are recorded by design, from instruction capture and mandate validation through to disposition outcome and settlement. Post-transaction, the agent submits merchant acknowledgements to Visa as **Signals**, providing a structured record that supports dispute resolution across the ecosystem."

This is the case study that most directly implements the mandate as a **network-resident rule**: the consumer's biometric consent becomes a stored, immutable rule at the network, and the network declines at the edge. It is also the fullest illustration of SAFR's open-network registry problem (§4) — the registry here is Visa's, and its authority comes from being the network, not from any resolution protocol.

**4. Circle — an agent paying for API services (p.21).** Domain: "An AI agent autonomously discovers and pays for API services on a per-use basis, covering fraud scoring, FX data, and KYC checks, holding and spending digital currency through an Agent Wallet."
- *Agent Identity*: "Each agent holds a portable, verifiable identity registered on-chain under the **ERC-8004** standard and bound to its Agent Wallet. The agent's identity is resolvable by the institution's own registry or, in open-network transactions, through the Circle Payments Network, making the acting agent traceable across both closed and open settlement environments."
- *Controls Repository*: "**Agent Wallet policy** sets per-transaction and aggregate spending caps and defines the permitted recipients and contracts at **build time**, so the agent acts only within pre-authorised bounds. Each call carries a signed per-call authorisation. Separately, institutional compliance controls (e.g., Circle's **Compliance Engine**) screens transactions against sanctions and other applicable requirements."
- *Disposition Engine*: "Before each action executes, the Agent Wallet's policy layer checks each action against its caps and permitted recipients, and compliance screening (e.g. Circle's Compliance Engine) conducts checks against sanctions and other applicable requirements. In-policy, approved-list actions proceed automatically; flagged patterns are monitored; those above value or novelty thresholds are escalated; and **sanctions hits, blocklisted addresses, expired mandates, or cap breaches are declined**."
- *Audit Log*: "Each action produces an append-only record of the intent submitted, the rules applied, and the outcome reached. Circle's Compliance Engine and identity validation records feed into this trail, reconciled against on-chain settlement. Legal terms and recourse are captured via the **Legal Context Protocol**, providing a complete governance trail for each autonomous transaction."

This table is the most complete mapping of all four outcomes onto a live product, and "expired mandates" in the deny list is the only occurrence of mandate expiry in the whole paper (§7 flags its absence from the specification).

**5. OCBC — Source of Wealth Assistant (SOWA) (p.22).** Domain: "An AI agent parses client financial documents and drafts a source of wealth memo to support compliance review." Footnote 15: "**Developed together with Bank of Singapore, a wholly owned private banking subsidiary of OCBC.**" ✅
- *Agent Identity*: "Agents are narrowly defined to perform specific task in the document analysis and memo drafting workflow. Agents are identified to ensure that the acting agent is bound to the actions that it is permitted to perform." *(quoted as printed, including the paper's grammar.)*
- *Controls Repository*: "Agents perform narrowly scoped tasks (extraction, drafting, checking), not end-to-end decisions. Agents can only act when they have been authorised to do so based on pre-defined workflow triggers."
- *Disposition Engine*: "**There is human review at critical decision points, including after the income and financial documents have been assessed to ensure plausibility.** Ultimately, outputs are advisory and subject to human validation."
- *Audit Log*: "Each assessment produces a standardised, structured memo capturing the documents reviewed and conclusions drawn against internal guidelines, which serves as the institution's record of the source of wealth assessment for compliance review."

The audit-log answer here is unusual and worth noting: the artefact is the **memo**, not a decision record. It is a document a human signs. That is closer to [ai_risk_register_guide.md](ai_risk_register_guide.md)'s evidence test than to SAFR's append-only entry, and it shows a contributor reading "auditability" as *the work product*, which is a legitimate reading the specification does not forbid.

**6. Corporate banking — an internal agent preparing market and client intelligence briefs (p.22).** Note: the paper gives this study **no contributor name and no product name** — the row is labelled only "An internal AI agent prepares market and client intelligence briefs for senior bankers ahead of client meetings."
- *Agent Identity*: "Each agent is uniquely identified within the institution's systems. Agents performing critical tasks autonomously are assigned a **named, accountable human owner** with clear responsibility for the agent's output."
- *Controls Repository*: "The agent's permitted scope is defined by predefined constraints — limited to accessing designated news sources — and the principle that impactful and material actions require human approval."
- *Disposition Engine*: "The workflow distinguishes between tasks that the agent may execute autonomously and material actions (e.g., delivering the brief), which requires explicit approval from a human."
- *Audit Log*: "Agent actions are subject to enterprise-level monitoring, with clear visibility and traceability of each agent's action, enabling the institution to trace what was done back to a **named, accountable human owner**."

This is the only case study that introduces **a named human owner per agent** as an identity field — an accountability mechanism absent from SAFR's own four components and the one an auditor is most likely to ask for. Compare [agentic_grc_guide.md](agentic_grc_guide.md) on the agent register, which owns that field; SAFR's Agent Identity component does not require it, and this table quietly says it should.

**7. Manulife — a GenAI-powered sales enablement tool (p.23).** Domain: "A GenAI-powered sales enablement tool to support preparation, insight generation, and customer engagement."
- *Agent Identity*: "Each request records the adviser identity, linking every action to a known, identified human principal."
- *Controls Repository*: "Only approved enterprise content can be used by the agent for retrieval and synthesis. Outputs are validated through **content filtering, retrieval controls, and LLM-as-a-Judge evaluation** against answers curated by subject matter experts."
- *Disposition Engine*: "Once proposed agent actions are evaluated, **out-of-scope or low-confidence responses are blocked or escalated**. System provides no autonomous execution pathway into financial systems."
- *Audit Log*: "Material events across each interaction — request, retrieval, generation, evaluation outcome, and adviser usage — are systematically captured in a structured audit trail."

Note the honesty of the disposition column: "no autonomous execution pathway into financial systems" means this deployment's outcome is never Auto-Execute in any consequential sense. The table is included to show the four components applied to a read-only, advisory agent, and it is the case study that most clearly shows *Observe* used as a monitoring outcome rather than an autonomy outcome. Also note the paper prints "**info** financial systems" where "into" is meant, and "task" for "tasks" in the OCBC table (both *sic* in the original — quoted above as printed).

**8. Risk and Compliance — an investigation agent (pp.23–24).** New in v1.1. Domain: "AI agents investigate flagged transactions and propose whether a suspicious transaction report (STR) should be filed."
- *Agent Identity*: "Each investigation agent is registered in the institution's **agent registry** and assigned to a **named compliance owner**. Its registry entry records the business lines and alert types it may investigate. Each proposed disposition is bound to the verified agent, so the applicable controls can be retrieved."
- *Controls Repository*: "Authorisation controls set which agents may investigate alerts in each business line. Investigation controls, defined by operational risk and compliance, set the **mandatory steps for each alert type and the minimum evidence needed for each conclusion**. Mandatory steps include customer due diligence review, sanctions and adverse media screening, and review of related accounts and prior alerts. **Tipping-off restrictions bar any customer-facing action while a case is open.**"
- *Disposition Engine*: "The proposed disposition is checked against these controls. Its **action trace is cross-checked against system-generated records of the tool calls and data access the agent actually performed.** Dispositions from agents not authorised for the business line, or with missing steps or insufficient evidence, are denied and returned to the queue. Proposals to file an STR are escalated to a compliance officer, who approves the filing. Ambiguous, high-risk or low-confidence cases are escalated for additional human review. Low-risk cases with complete evidence are closed as false flags and monitored through quality-assurance sampling."
- *Audit Log*: "Each case produces a tamper-evident record. It covers the originating alert, the action trace, the controls applied, the outcome and its basis, and any human decision. **Decisions not to file are kept alongside filed STRs** to support internal audit, model validation and supervisory review. Access is restricted because STR information is confidential."

This is the strongest of the eight, and it is new in v1.1 — worth stating why: it is the only table that **implements p.9's cross-check** ("its action trace is cross-checked against system-generated records of the tool calls and data access the agent actually performed"), the only one that uses the paper's own "mandatory steps + minimum evidence" language as an Evidence Quality control with content, and the only one that records the **negative** decisions ("Decisions not to file are kept alongside filed STRs"). All three are the details an auditor asks for. If a bank reads one case study, read this one — and note that the sequence of the three new elements suggests v1.1's authors had a reviewer's objections in mind.

**The pattern across the eight.** Every table is strong on Agent Identity and on the Disposition Engine; the Controls Repository column is where the deployments differ most (a signed mandate, a consumer consent scope, a network-stored rule, build-time caps, predefined workflow triggers, a news-source constraint, approved-content retrieval, mandatory investigation steps); and the Audit Log column is where the *purpose* differs most — from a tamper-evident record (Ant, Mastercard, Visa, Circle, Manulife, Risk and Compliance), to a structured compliance memo (OCBC), to enterprise monitoring traceable to a named human (corporate banking). Eight deployments, eight readings of what an audit log is for. That is the clearest evidence in the paper that SAFR is not yet a standard: it is a shape, and the contributors are still filling it in.

---

## 13. SAFR Among the Instruments

**The status taxonomy, and why it is the first column.** Most of the confusion about SAFR in circulation comes from treating instruments of different status as comparable. In Singapore alone there are now five distinct statuses in play: **principles** (FEAT, 2018), **guidelines** (MAS AI Risk Management Guidelines, 2025 — proposed, not final), an **industry toolkit** (Project MindForge handbooks, 2025), an **industry white paper** (SAFR, 2026 — the weakest status of the set), and a **voluntary national framework** (IMDA's Model AI Governance Framework for Agentic AI, 2026). None of the four after FEAT creates an enforceable obligation. A table that puts them in one column without the status column is misleading, so the status column is first.

| Instrument | Who | When | Status | What it does that SAFR does not |
|---|---|---|---|---|
| **FEAT Principles** | MAS | 12 Nov 2018 ⚠ (MAS release; not cited by SAFR) | **Principles** — aspirational, non-binding | Sets the fairness/ethics/accountability/transparency vocabulary for the whole Singapore AI conversation. SAFR never uses the word "fairness". |
| **Guidelines on AI Risk Management** | MAS | 2025 (SAFR reference list ✅); consultation published Nov 2025, closed 31 Jan 2026 ⚠ (per Ashurst/PQ); "will be finalised soon" per the 5 Aug 2026 parliamentary reply ✅ | **Proposed guidelines** — supervisory expectations once final; a 12-month transition period proposed ⚠ | Sets board and senior-management oversight expectations, risk-management frameworks, and AI life-cycle controls for **all** AI use cases including agentic AI. SAFR says nothing about board oversight, model inventory, or fairness testing. |
| **Project MindForge — AI Risk Management Executive Handbook & Operationalisation Handbook** | MindForge Consortium (MAS with banks, insurers, asset managers, tech firms) | Phase 2 launched Nov 2024, published at SFF Nov 2025 ✅ (SAFR p.5 fn.4) | **Industry toolkit** — implementation guidance, not obligation | The 17 Considerations across four sections (Scope and Oversight, AI Risk Management, AI Lifecycle Management, Enablers); agentic practices including least privilege for agent tool and data access, agent certification, accountability division at design time, kill switches and timeouts, searchable logging. SAFR operationalises five of these at runtime and inherits the rest. |
| **Safeguards for Agentic Finance at Runtime (SAFR)** | MAS with 11 industry contributors | v1.0 3 Jul 2026; v1.1 9 Oct 2026 ✅ | **Industry white paper** — "does not constitute regulatory guidance or supervisory expectations" (p.5) | *The subject of this guide.* The only one of these that specifies a per-action runtime checkpoint. |
| **Model AI Governance Framework for Agentic AI** | IMDA (with MCI/MDDI) | Launched 22 Jan 2026 at the WEF ⚠ (Ashurst); **Version 1.5 per SAFR's own reference list** ✅; Ashurst dates v1.1→v1.5 to 20 May 2026 ⚠ | **Voluntary national framework** — compliance voluntary; organisations remain legally accountable ⚠ | Economy-wide, not finance-specific: four dimensions (bound risk upfront, meaningful human accountability, technical controls, end-user responsibility); four components of agentic systems (models, memory, tools, actions). Does not specify a per-action disposition mechanism — the gap SAFR claims to fill. |
| **NIST AI RMF 1.0** | NIST (US Dept of Commerce) | 2023 ✅ (SAFR reference list, NIST AI 100-1) | **Voluntary framework** — US, cross-sector | Map/Measure/Manage/Govern; the risk-characteristics trio (complexity, emergence, systemic impact). A management-system frame, not a runtime control. |
| **FSB, *The financial stability implications of artificial intelligence*** | Financial Stability Board | 2024 ✅ | **International report** — no binding force | Correlated model behaviour as a systemic vulnerability; concentration risk. |
| **FSB, *Sound practices for responsible adoption of AI: consultation report*** | Financial Stability Board | 2026 ✅ (SAFR reference list); 10 Jun 2026 ⚠ (Ashurst) | **Consultation report** | Twelve sound practices across governance and the AI life cycle, with a dedicated agentic-AI discussion. A direction-of-travel document, not a control specification. |
| **BIS Working Paper 1310, *AI agents for cash management in payment systems*** | Aldasoro & Desai, BIS | 2025 ✅ | **Research working paper** | Prompt-based experiments on whether a generative agent can support intraday liquidity management in wholesale payments. Empirical; SAFR has no empirical content. |
| **IMF Note 2026/004, *How agentic AI will reshape payments*** | Davidovic & Tourpe, IMF | 2026 ✅ | **Institutional note** | The three-layer payments model — intent and orchestration, control and authorisation, settlement — and the case that the control layer is the critical governance point. This is SAFR's direct ancestor; SAFR moves from the model to the mechanism. |
| **Global Layer One, *Programmable compliance: compliance architecture for regulated tokenised assets*** | Pham, Davidovic, Toh, See, Chang & Vicary | 2026 ✅ | **Industry/standards paper** | Programmable compliance conditions on tokenised asset rails. Answers the settlement-layer question SAFR deliberately leaves to the rail. |
| **See & Tan, *Compliance-aware agentic payments on stablecoin rails*** | arXiv:2605.00071 | 2026 ✅ | **Preprint** | Mandate-based authorisation with x402 cryptographic signatures and programmable compliance on stablecoin rails. A mechanism, at the rail, that SAFR describes at the governance layer. |
| **Szpruch, Sudjianto, Bhatti & Ang, *Scalable runtime governance for agentic AI in financial services*** | Working paper | 2026 ✅ | **Working paper** | Reusable "capabilities" with explicit authority, constraints and evidence requirements; governance-semantic telemetry, continuous authorisation, tiered containment. The closest conceptual competitor — it decomposes the workflow where SAFR decomposes the action. |
| *(not cited by SAFR)* **Agent Reliability Profiles in Financial Services** | Hsu, Bankhwal, Moissinac, Werbach, Szpruch & Hillenbrand, arXiv:2610.04123 | Submitted 2 Oct 2026 ✅ (read at arXiv) | **Preprint** | A per-agent assurance *artefact* — a bounded claim that the agent stays within its operating boundary (autonomy tier, operational design domain, action classes, control envelope), with a three-level assurance ladder (Asserted → Validated → Verified). SAFR asks what the checkpoint decided; this asks how you know the agent is reliable, and who proved it. |
| *(not cited by SAFR)* **Attribution Infrastructure for Autonomous Financial Agents** | SSRN working paper | 24 Sep 2026 ⚠ (search result; abstract cites SAFR) | **Working paper** | Attribution of autonomous actions; cites SAFR as an industry information paper. ⚠ not read in full this pass. |
| *(not cited by SAFR)* **Written reply to Parliamentary Question on agentic AI in financial services** | MAS; Gan Kim Yong, Chairman; question from Ms Mariam Jaafar, Sembawang GRC | 5 Aug 2026 ✅ (read at MAS's site) | **Parliamentary reply** — a statement of position, not an instrument | The only authoritative statement on whether SAFR becomes mandatory. Answer: "MAS is taking a principles-based approach"; the proposed Guidelines "apply to all AI use cases by FIs, including agentic AI, and will be finalised soon"; SAFR "sets out a potential approach to how agent actions are authorised, how human oversight is activated, and what is recorded at the point of every consequential decision"; MAS "will also continue to review our supervisory expectations and update them where necessary". **No commitment to make SAFR obligatory; no timeline; no commitment not to.** |

**Reading the table.** Two things stand out when the instruments are laid side by side. First, **SAFR sits at the lowest status in the set and is the most technical** — an inversion of the usual pattern, where binding instruments are specific and voluntary ones are vague. Second, **the direction of travel is towards binding instruments built on top of a voluntary technical one**: the parliamentary reply ties SAFR to the Guidelines ("SAFR builds on..."), and the Guidelines are pending. That is the strategic fact behind every "should we build to SAFR" decision: SAFR creates no obligation, and its four components are the most plausible language in which the pending expectations about agentic AI will be phrased. Ashurst's reading of the direction — "SAFR's co-authorship by major global banks and payment networks suggests MAS is deliberately using industry capability to set the technical bar before it writes the rulebook" ⚠ (Ashurst, 17 Aug 2026) — is a lawyer's inference, not a MAS statement. This guide records it as an inference.

**What the September–October 2026 literature added.** Two preprints after v1.1 (the arXiv reliability-profile paper of 2 October 2026 and the SSRN attribution paper of 24 September 2026 ⚠) show SAFR being metabolised by the research literature as *the* reference point for runtime agent governance in finance. Neither is cited by SAFR (v1.1's reference list closes at Szpruch et al.). A bank building now should read them as the frontier of the argument, not as authority: arXiv:2610.04123's "control envelope" is a different object from SAFR's "governance envelope" (it bounds an *agent*, not an *action*), and conflating the two would be a real error in a design document.

---

## 14. The Case Against SAFR, and the Case For It

Both cases, at full strength. This guide does not declare a correct option, because the correct option depends on whether the bank's own supervisory expectations eventually require what SAFR describes — and that question is open (5 August 2026: "will be finalised soon"). What follows is the argument on each side, so that a reader can put both in front of a decision-maker.

### 14.1 The case against

**1. It creates no obligation and says so twice.** "It does not constitute regulatory guidance or supervisory expectations, nor does it prescribe or anticipate future directions for such guidance or expectations." (p.5) And the disclaimer (p.1): as-is, no warranty, not advice, no liability. Legally, SAFR is a publication. A bank that adopts it commits to work with no compliance return — except the optional one: if the pending Guidelines are finalised, the components are the language in which they are most likely to be written. That is a bet on a regulator's next document, and the paper disclaims that it "anticipate[s] future directions for such guidance" (p.5), which weakens the bet's own evidentiary basis.

**2. The grammar of the document is the grammar of a suggestion.** Measured across the v1.1 text as extracted: "**should**" occurs **25 times**, "**must**" **8** (24 of the 25 "should" occurrences fall on the body pages 4–25; one is in the front-matter disclaimer). The eight *must*s are worth listing in full, because they show where the paper is prepared to be mandatory and where it is not: **two** in the Agent Identity section — "the agent proposing an action must be who it claims to be" and the open-network requirement that the component "must also determine which registry is authoritative" (both p.10); **two** in one sentence describing SAFR's position in the stack — a proposed action "must be escalated for human decision, or must be rejected" (p.15); **two** in the escalation section — "institutions must assess three operational dimensions", "Reviewers must have clear authority" (both p.19); **one** inside the Mastercard case study — "AI agents must undergo a rigorous registration and identity verification process analogous to KYC" (p.20); and **one** in the conclusion — "governance infrastructure must keep pace" (p.25). **Only two of the eight impose a duty on the adopting institution** (both on p.19, both about escalation); the rest are descriptive claims, a case-study description, or a rhetorical close. Every load-bearing architectural claim is conditional: the envelope "**should** not be treated as self-verifying" (p.9); a timed-out escalation "**should** default to block" (p.19); "the calibration is set at design time" (p.12). A document that says "should" where a guideline says "must" is not a rulebook; it is a design opinion with an index. *(Note: the dispatcher for this run put the "should" count at 23; the count on the v1.1 text is 25 in total, 24 in the body, against 8 "must". The 23 figure is not reproducible from the PDF; use 25/24 against 8.)*

**3. There is no answer to "what happens when the checkpoint itself is unavailable" — verified by search.** Grep of the v1.1 text for `fail-open`, `fail-closed`, `unavailable`, `unavailability`, `downtime`, `outage`, `degraded`, `fallback`, `business continuity` returns **zero hits**. So does `resilience of` and `if the disposition/audit`. The paper specifies no behaviour for: the Controls Repository unreachable; the Disposition Engine timing out; the Audit Log unable to write; the identity registry unavailable; the checkpoint itself down. Given that the paper's entire promise is that "no agentic action reaches execution without having been declared, authorised, and assessed" (p.8), this is a hole in the middle of the promise: an unavailable checkpoint either blocks everything (an operational-risk event with a customer-visible face) or lets everything through (the promise is void). The paper does not choose. The nearest statement is the *human* timeout default (p.19, "default to block"), which addresses a different failure. §16 marks this as a question the paper does not answer, and §15 shows how a bank's own availability target has to be derived from its action volume, not from SAFR. **Nothing in the repository, in the secondary commentary read this pass (Ashurst, DeepInspect, The Edge), or in the parliamentary reply addresses it either** — DeepInspect argues *for* a fail-closed default as a design position, which is evidence that the gap is real and that implementers are filling it themselves.

**4. The rulebook cannot be complete, and the unanticipated action has no path.** The four outcomes are exhaustive only for actions that *match* a control. The Disposition Engine "evaluates the proposed action deterministically against the controls retrieved" (p.11); the Controls Repository encodes "permitted action types", "decision logic", "escalation conditions" (p.11); the permitted-action-type list is an enumeration (p.18). An action outside the enumeration — a new tool the agent has acquired, a payment type not contemplated, a novel workflow step — falls outside the control set. The paper never states the default for an unmatched action. "Novelty or anomaly" exists as a *calibration factor* (p.12), which presupposes a baseline and a judgement, and "Observe... where... the institution has configured as warranting attention" (p.12) presupposes configuration. There is no `default: Escalate` in SAFR. A bank implementing it must write that rule itself — and the choice between "unknown ⇒ deny", "unknown ⇒ escalate", and "unknown ⇒ observe" is a material risk decision that the specification appears to have already decided in favour of silence.

**5. The trace is agent-supplied, and the cross-check is optional.** "Where feasible, these fields should therefore be checked against records captured independently of the agent" (p.9). "Where feasible" is the qualifier; feasibility is undefined; and the paper's own v1.0 called the envelope's contents capable of being "fabricated together by a sophisticated adversarial injection that maintains internal consistency" (v1.0, p.8). v1.1 replaces that vivid threat statement with a gentler one and adds the cross-check — the right control, conditionally required. In a deployment where the agent's internal tool calls do not leave the process boundary, the cross-check is not feasible, and the trace remains the agent's testimony. One of the eight case studies (the new Risk and Compliance one) actually implements the cross-check; the other seven do not mention it. Seven of eight is what "where feasible" produces.

**6. Observe creates a duty-to-act nobody owns.** Observe "permits the action to proceed but is flagged for monitoring; the action executes while a structured observation is logged for subsequent review" (p.12). The paper names no reviewer for observations, no service level, no consequence for a review that never happens, and no record of whether the observation was ever looked at. Observe is therefore the outcome that lets a bank discharge the *appearance* of diligence cheaply: the action executed, the flag was set, the log is complete. Compare the escalation path, which has three named dimensions and a timeout. The observation path has none. §15 shows what 12% Observe looks like at volume — 28,800 observations a month against no defined reviewer.

**7. The design-time threshold problem: the hard governance decision is disguised as configuration.** "The calibration is set at design time through the governance parameters of the controls, ensuring that threshold-setting is subject to appropriate review before deployment" (p.12). "Appropriate review" is the entire control, and the only role named in the document is "the institution's risk and compliance leadership" (p.18: "Configuration of the controls should be owned by the institution's risk and compliance leadership"). There is no requirement that a named individual signs a threshold; no register of thresholds with owners; no change control; no recalibration cadence; no drift monitoring; no requirement that the thresholds be tested against historical data before deployment; no requirement to review the escalation volume the thresholds produce (p.19 says the institution "should assess the volume" — a duty of assessment, with no artefact). A threshold is a policy decision. SAFR describes it as a parameter. That is the guide's central criticism in §1, and it stands: the paper makes a governance problem look like an engineering one.

**8. The Evidence Quality threshold keys off self-reported confidence — which contradicts the paper's own refusal of self-verification.** "Actions where the agent's **stated confidence** falls below the threshold are routed to human review regardless of value." (p.18) A stated confidence is the agent's own account of its own certainty — the one thing a governance layer has independent reason to distrust, since the paper's entire posture is that "an agent's proposed action still requires independent governance assessment" (p.10). If confidence is uncalibrated (and nothing in the paper requires calibration, or even defines the scale), the control is a number the agent can satisfy by asserting it. A bank implementing this should either calibrate the confidence signal against outcomes (a hard, data-hungry task) or substitute a deterministic evidence-completeness check for the confidence threshold — as the Risk and Compliance case study effectively does by naming "minimum evidence needed for each conclusion" (p.23). The paper offers both, in different places, without noticing that they are different kinds of control.

**9. The case studies are self-reported and unverifiable.** Eight tables, contributor-authored, no assessor, no dates, no volumes, no outcomes, several describing the contributor's own commercial product (Ant International's treasury protocol, Mastercard's Agent Pay, Visa's VIC, Circle's Agent Wallet, Manulife's enablement tool). No table states that the deployment is in production; no table reports an incident, an override, or a Deny rate. SAFR offers no evaluation of its own framework, no pilot results, no metrics — which is honest for a v1.0 and striking for a v1.1 carrying eight deployments. **A bank cannot use these tables as evidence of anything except that eleven firms are willing to be named.**

**10. The reference code is on request, by email, with no licence and no schema.** "Access to the reference code can be requested from Build_Fin_AI@mas.gov.sg" (publications page). There is no public schema for the governance envelope, no API, no conformance suite, no test vectors, no version-control repository. For a specification whose value is interoperability — "The controls are not interoperable, not auditable in a consistent format" is its own diagnosis of the status quo (p.7) — the absence of a machine-readable schema is the gap between the paper's stated purpose and its deliverable. Two banks building "SAFR-aligned" checkpoints have, on the evidence, no way to check they are compatible, because the four conformance artefacts (p.17: governance envelopes, disposition outcomes, control semantics, auditability) are named but not specified.

**11. It names the systemic problem and claims a remedy it does not model.** "By operating at the level of individual agent actions, SAFR's controls are designed to limit the scope of harmful actions that may correlate and propagate across institutions or amplify system-wide stress." (p.5) There is no model, no measurement, and no cross-institutional mechanism anywhere in the paper — no shared registry, no shared control taxonomy, no inter-institutional information exchange. Individual institutions implementing individually does not produce the systemic effect claimed; the paper's own open-network section concedes that registry authority is unresolved (§4). The systemic benefit is asserted; the mechanism for it is absent.

**12. Everything the specification leaves to "the institution".** Envelope schema, registry resolution, control versioning, latency budget, availability behaviour, evidence-quality calibration, observation review, recalibration cadence, conformance testing, the definition of "consequential", the definition of "in-scope". Each is a defensible delegation for a reference architecture; taken together they mean the specification does about 30% of the design work. A bank that adopts SAFR must do the other 70% and then cannot call the result "SAFR compliant", because there is nothing to comply *with* — only conditions that should hold.

### 14.2 The case for

**1. The four components are the smallest set that answers the supervisor's question.** Ask the question any supervisor will ask about an agent-initiated action: *who authorised this, on what basis, and what did you record at the time?* Agent Identity answers the first; Controls Repository and Disposition Engine answer the second; Audit Log answers the third. Remove any one and the question becomes unanswerable: without identity, no control can be selected; without a rulebook, no basis exists; without a decision, nothing to record; without a log, nothing to show. The set is minimal and sufficient *as an answer to a question* — which is a stronger property than being well-specified, and it is why the architecture is worth adopting even before the schema exists.

**2. The two load-bearing sentences are the two a bank would want in writing.** "The governance envelope should not be treated as self-verifying" (p.9) and the log "is the authoritative record, independent of any party with an interest in how events are characterised after the fact" (p.13). Both are *against* the vendor's commercial interest — a mandate-as-a-service provider would rather its mandate be trusted and its log be the record. A regulator-written specification that tells banks not to trust the agent, and that requires the record to be independent of anyone with an interest in the narrative, is doing the governance work rather than the marketing work. That is the difference between SAFR and a product brochure, and it is the reason the paper is citable at all.

**3. It is the first per-action runtime specification written for finance by a financial authority with the industry, and the only public one.** Ashurst's assessment — "a first-of-its-kind, runtime, per-action governance standard based on the frameworks publicly available as at August 2026" ⚠ — is a lawyer's view but it is consistent with what this pass found: the EU AI Act regulates at the model and risk-management-system level, US SR 26-2 ⚠ (17 April 2026, per Ashurst) explicitly excludes generative and agentic models from its scope, and IMDA's framework operates at the deployment-and-accountability level. There is no competing specification to compare it with. A bank that wants a runtime control vocabulary in 2026 has one source.

**4. Eleven named contributors, including three of Singapore's four large local banks plus the two global card networks and the largest US bank.** The acknowledgement page (p.27) lists Ant International, Circle, DBS, Google, HSBC, J.P. Morgan Chase, Manulife, Mastercard, OCBC, UOB, Visa. v1.1 added DBS, Google and UOB — the list grew rather than shrank between versions, which is a signal about the initiative's momentum, and the contributor base covers payments, banking, insurance, digital assets and cloud. The institutional weight is the paper's strongest argument for durability: this is not a consultative draft from a vendor; it is what the industry said when asked to write the runtime question down.

**5. It is designed to evolve, and it has already evolved.** "It should evolve through industry input and implementation experience" (p.25); "FinTechs and financial institutions are invited to contribute to SAFR and the BuildFin.ai working group by sharing pilot findings, identifying gaps in the specification, and raising domain requirements not yet addressed" (p.25). v1.1 is evidence that the mechanism works: three new contributors, one new case study domain, a rewritten envelope-integrity paragraph, and clarified scope, four months after publication, without a change of status or a change of medium. A bank adopting SAFR is adopting a document with a change history and a named forum, not a fixed text. Compare the alternative: nothing.

**6. Its four outcomes converge with the repository's four postures — and the residual gap is the useful part.** §6 maps Auto-Execute↔Act and Escalate↔Ask as the same shape with a different party and clock, and identifies Deny and Observe as outcomes with no posture analogue. The convergence means a bank that has already adopted the postures in [../technology/ai_llm/agent_decision_policy_guide.md](../technology/ai_llm/agent_decision_policy_guide.md) can map its design onto SAFR with two additions (a refusal outcome and a monitoring outcome). It also means the institution has to say out loud what it meant by "Ask" — who is asked, by when, and with what authority — which is exactly the human-agent interface gap SAFR's problem statement names (p.7).

**7. The mandate and capability lineage is correct and old.** Dennis & Van Horn (1966), OAuth 2.0 (2012) — the claim that authority should sit in a bounded, unforgeable token rather than be resolved against global registry at runtime is not a 2026 fashion; it is a fifty-year-old result, and SAFR's use of it is the right frame for delegated agent authority. The one-sentence rule — "An agent cannot extend the scope of a mandate through its own reasoning or inference" (p.11) — is the clearest architectural statement in the document and the one that makes the checkpoint enforceable rather than advisory.

**8. It is honest about its own status, which makes it citable.** A document that says "does not constitute regulatory guidance or supervisory expectations" and then builds a reference architecture is usable by a bank in a way that an ambiguous half-regulation is not: the bank can adopt it, cite it, and say plainly what it is. The category error this guide warns against (§1, §14.1.1) is one SAFR itself avoids, in the same sentence where it could have claimed more. That restraint is worth something: it is what allows an internally-owned SAFR programme to be governed as an engineering and risk standard rather than being mistaken for compliance with a rule that does not exist.

### 14.3 The two cases are not symmetric, and that is the finding

The case against is about **completeness and force**; the case for is about **scope and reliability**. SAFR is simultaneously the only specification of its kind and not yet a specification — a shape with conditions that should hold, eight self-reported illustrations, no schema, no availability answer, no calibration governance, and a status its own author has declined to convert into obligation.

The posture this supports is neither adoption nor dismissal but **the written gap analysis**: answer §16's questionnaire on the record, build the two components whose value is independent of SAFR's future (the mandate-as-data and the log independent of the agent), and let the pending Guidelines decide the rest. That is a recommendation about sequencing, not a verdict, and §16 is written so that a bank can disagree with it question by question.

---

## 15. A Cymbal Bank Worked Example

**The setup.** **Cymbal Bank** is a fictional Singapore-incorporated bank. It operates one **payments agent** inside a **treasury mandate**: the agent initiates SGD outbound payments on behalf of corporate clients, within limits and conditions a human principal authored. This is the deployment shape SAFR's own Treasury and Payments case studies describe (Ant International, Mastercard, Visa, Circle — §12), chosen because it is the one where the four outcomes have different money attached.

Every number in this section is **illustrative** (an assumption) or **derived** (arithmetic on an assumption). No number is from SAFR, because SAFR contains no numbers. Where a rule from the paper is applied, the page is cited.

### 15.1 Assumptions

| Assumption | Value | Status |
|---|---|---|
| Consequential actions per month | **240,000** | illustrative |
| Business days per month | **21** | illustrative |
| Actions per business day | 240,000 ÷ 21 = **11,428.6** | derived |
| Outcome split: Auto-Execute / Observe / Escalate / Deny | **82% / 12% / 5% / 1%** | illustrative |
| Reviewer minutes per escalated case (read, decide, record) | **12** | illustrative |
| Reviewers staffed | **6** | illustrative |
| Reviewer shift | **8 hours** of review time per day | illustrative |
| Escalation timeout window | **30 minutes** (§8; p.19 requires a window, not its length) | illustrative |
| Audit-log bytes per governance decision | **8 KB** (breakdown in §15.5) | illustrative |
| Retention | **7 years** | illustrative |

### 15.2 The four-outcome split

| Outcome | Share | Per month | Per business day |
|---|---|---|---|
| **Auto-Execute** | 82% | 196,800 | 9,371.4 |
| **Observe** | 12% | 28,800 | 1,371.4 |
| **Escalate** | 5% | 12,000 | 571.4 |
| **Deny** | 1% | 2,400 | 114.3 |
| **Total** | 100% | 240,000 | 11,428.6 |

The paper's direction of travel is "Higher-risk profiles shift outcomes toward Deny or Escalate. Lower-risk profiles receive Auto-Execute or Observe" (p.12) — so this split encodes a judgement that most of this agent's traffic is low-risk, which is exactly the judgement a Cymbal Bank risk owner signs. Note that **Deny is 1%** and is doing something specific: it is the population of hard-constraint violations (sanctions hits, expired mandates, cap breaches — circle's list at p.21 gives the canonical enumeration). 2,400 denials a month is not an error rate; it is the control working, and each one carries "a specific reason recorded" (p.12).

**The Observe problem, costed.** 28,800 observations a month is 1,371 a business day. Observe is defined as an action that "executes while a structured observation is logged for subsequent review" (p.12) — and the paper names no reviewer, no service level, no owner (§14.1.6). If Cymbal Bank were to review observations at **2 minutes each**: 28,800 × 2 = 57,600 minutes = 960 reviewer-hours per month = 960 ÷ 21 = **45.7 hours a day = 5.7 FTE**. That is the *same* headcount as the escalation queue at a 2% escalation rate (§15.3). The framework's "monitoring" outcome is not free; it is a second queue, and Cymbal Bank has to staff it or admit it is not reviewing what it observes.

### 15.3 The escalation queue arithmetic

```
escalations/month            = 240,000 × 5%              = 12,000
escalations/business day     = 12,000 ÷ 21                =   571.4
arrivals per review hour     = 571.4 ÷ 8                  =    71.4

capacity per reviewer        = 60 ÷ 12 min                =     5.0 cases/hour
capacity per reviewer/day    = 5.0 × 8 h                  =    40   cases/day
capacity of 6 reviewers      = 40 × 6                     =   240   cases/day

share served within window   = 240 ÷ 571.4                =    42.0%
timeout share                = 1 − 0.42                   =    58.0%
timeouts per day             = 571.4 × 0.58               =   331.4
reviewers for full coverage = 571.4 ÷ 40                  =    14.3 → 15
```

**Three readings of the same number.**

1. **Staffing.** Full coverage of a 5% escalation rate needs **15 reviewers** at 12 minutes a case. At 6 reviewers the bank is staffed for a **2%** rate, not a 5% one.
2. **The timeout default.** At 6 reviewers, **58% of escalations — 331 a day — hit the timeout**. SAFR's rule applies: "If no decision is made within that period, the action should default to block or be escalated to a senior reviewer" (p.19). So the default-block rate is not an exception; at these volumes **it is the majority disposition of the escalation path**.
3. **The queue diverges.** A timeout that blocks an action and returns it to the queue does not remove the work — it doubles it. Arrivals next day are 571 new + 331 carried = **902**; capacity is still 240; carried becomes 662; the day after, 1,233 arrive. The queue grows by ~331 a day with no equilibrium. **The only ways out are to add reviewers, to stop re-presenting, or to loosen the thresholds — and the third is the one that costs nothing this quarter.** That is the governance-economics loop, drawn out of SAFR's own three dimensions.

If Cymbal Bank instead *abandons* timed-out actions rather than re-presenting them, the arithmetic is different and no better: 331 corporate payments a day are declined by clock, with no human decision and no customer conversation, and the "default to block" has become the bank's de facto limit.

**The sensitivity that matters — the threshold is a headcount decision.**

| Escalation rate | Escalations/month | Per business day | Reviewer-hours/day @12 min | Reviewers @8 h | Timeout share with 6 reviewers |
|---|---|---|---|---|---|
| **1%** | 2,400 | 114.3 | 22.9 | **2.9** | 0% (capacity surplus) |
| **2%** | 4,800 | 228.6 | 45.7 | **5.7** | ~5% (capacity 240/day vs arrivals 228.6/day; 30/h vs 28.6/h) |
| **5%** | 12,000 | 571.4 | 114.3 | **14.3** | **58%** |
| **8%** | 19,200 | 914.3 | 182.9 | **22.9** | **74%** |

Read the last two columns against the first. **A 2% escalation rate is workable with 6 reviewers; a 5% rate needs 15; an 8% rate needs 23.** At a loaded S$60 per reviewer-hour (illustrative), the monthly reviewer cost is:

- 2%: 45.7 h/day × 21 days × S$60 = **~S$57,600/month**
- 5%: 114.3 h/day × 21 days × S$60 = **~S$144,000/month**

**The difference between a 2% and a 5% escalation threshold is roughly S$86,000 a month and 9 full-time reviewers** — and the threshold is one line in the Controls Repository, set at design time (p.12), signed by "risk and compliance leadership" (p.18), with no requirement in SAFR that anyone compute this table before signing. If there is a single practical argument for reading §8 of the paper carefully, it is this table: **the Exposure Limits row in Table 1 (p.18) and the Escalation conditions parameter (p.11) are the same decision viewed twice**, once as a risk appetite and once as a headcount.

**On the "mirror existing delegated authority" instruction.** Table 1 says the Exposure Limits "mirror existing delegated authority frameworks and should be set to match them" (p.18). So a first pass at Cymbal Bank's thresholds should not be invented: take the mandate's existing value bands and count how many actions each band produces. If the top band (human approval required above SGD 250,000, say) contains 5% of the agent's traffic, the bank now knows it has just created 571 approvals a day — and it can decide whether to raise the agent's limit, tighten the definition of the band, or staff the queue. The point of the example is that **this conversation happens at design time, in the Controls Repository, before any of the 240,000 actions is attempted** — which is exactly what p.12's design-time rule is for, and exactly the conversation SAFR's silence about thresholds permits a bank to skip.

### 15.4 The calibration table for the five factors

The five factors are SAFR's (p.12, quoted in §6). The bands below are **illustrative** — they show the shape a Cymbal Bank Controls Repository entry takes, and they show that each factor has to be *operationalised* into a testable predicate before a Disposition Engine can use it.

| Factor (SAFR p.12) | Operative question for a SGD payments agent | Illustrative low band → outcome | Illustrative high band → outcome |
|---|---|---|---|
| **Action reversibility** | Can the payment be recalled or cancelled after release? | Recalled before cut-off, or not yet submitted → Auto-Execute | Irreversible: released to the scheme, or to an instant rail → Escalate |
| **Financial materiality** | Value of the payment, and value at risk per counterparty per day | ≤ SGD 250,000 per action and within the client's daily aggregate → Auto-Execute | > SGD 250,000, or would breach the client's daily aggregate → Escalate; > SGD 2,000,000 → Deny without a mandate amendment |
| **Customer impact severity** | Consequence to the client if the payment is wrong or late (payroll, tax deadline, supplier dispute, credit-event clause) | No contractual deadline, damage recoverable → Auto-Execute | Payroll, statutory or financial-covenant payment → Escalate regardless of value |
| **Regulatory sensitivity** | Does the payment type attract a specific obligation (cross-border reporting, sanctions geography, tax withholding)? | No specific obligation → Auto-Execute or Observe | Sanctions-adjacent geography, or a payment type on the bank's heightened-scrutiny list → Deny or Escalate |
| **Novelty or anomaly** | Does the action depart from the agent's established pattern within the mandate? (new counterparty, new corridor, unusual frequency or timing) | Counterparty and corridor seen ≥ N times in 90 days and within tolerance → Observe | New counterparty, new corridor, or frequency/amount outside tolerance → Escalate |

Three observations on the table itself:

- **Four of the five factors do not depend on the agent's own report.** Reversibility, materiality, customer impact and regulatory sensitivity are all derivable from the instruction, the payload and the customer record. **Only novelty depends on a baseline you have to build** — and only the Evidence Quality control (§7) depends on the agent's self-report. That is a better architecture than the paper's own framing suggests: a bank could implement four of five calibration factors entirely on system-generated data, and treat novelty and evidence quality as the two that need separate validation.
- **The factor set does not assign weights or precedence.** What happens when an action is irreversible *and* low value, or high value *and* trivially reversible? The paper says higher-risk profiles shift toward Deny or Escalate (p.12) and never says how the five combine. Every implementation must write this rule, and it is a policy decision: "any hard constraint fails ⇒ Deny; any of the five in a high band ⇒ Escalate" is the pattern the case studies describe, and it is the bank's choice, not SAFR's.
- **Observe is doing real work here.** It appears in two bands (low materiality with a novelty signal, and the novelty row's baseline case). That is how the outcome earns its existence: it is the place where a bank records "we saw something worth looking at, and we let it through". The cost table in §15.2 is the price of that choice.

### 15.5 The audit log volume arithmetic

**Per-decision bytes (illustrative breakdown).**

| Element | Bytes |
|---|---|
| Action class (type, scope, parameters) | 0.5 KB |
| Action trace (tool calls, data retrieved, checks performed, evidence relied on) | 4.0 KB |
| Context metadata (agent identity, mandate reference, account/system state, policy constraints) | 1.0 KB |
| Cryptographic binding / signature / timestamp overhead | 0.5 KB |
| **Envelope subtotal** | **6.0 KB** |
| Decision record (outcome, mandate as checked, specific rules applied, basis, elapsed time per stage) | 1.5 KB |
| Index and integrity metadata | 0.5 KB |
| **Per decision** | **8.0 KB** |

```
monthly volume  = 240,000 × 8 KB        = 1,920,000 KB = 1,875 MB = 1.83 GB
annual volume   = 1.83 GB × 12          = 22.0 GB
7-year raw      = 22.0 × 7              = 153.8 GB
7-year entries  = 240,000 × 12 × 7      = 20,160,000 entries
with 2× replication and index           ≈ 308 GB
```

**The finding is that the log is not the problem.** 1.8 GB a month, 154 GB over seven years, ~308 GB with replication: at these volumes the Audit Log is a storage line item a bank will not notice. The paper's four fields make the record cheap; what is expensive is *reading* it — 20 million envelope records over seven years, of which the reviewable population is the escalations (12,000 a month) and the observations (28,800 a month). **The binding constraint in a SAFR implementation is human attention, not storage.** That is the opposite of the intuition most architecture teams bring to an audit requirement, and it follows from the arithmetic.

**Two constraints the arithmetic exposes.**

1. **Retention versus minimisation, in bytes.** The 6 KB envelope carries the action trace, which by definition includes "data retrieved" (p.9) — customer data. The paper qualifies the record with "appropriate data minimisation, access controls, and retention requirements" (p.13) while also requiring it be "preserved exactly as it occurred" (p.13). A seven-year retention of 20.16 million envelopes containing retrieved customer data is a personal-data question disguised as a logging decision; the implementation answer is to split the decision record (low-PII, 2 KB, retain 7 years) from the envelope (higher-PII, 6 KB, retain shorter with a pointer, or tokenise the trace). That split is Cymbal Bank's design decision, not SAFR's, and it should be recorded as such.
2. **The unavailable-checkpoint question at this volume.** 11,429 actions a business day is ~14 actions a minute in a 13-hour operating window. A checkpoint outage of one hour is ~860 actions either blocked (if fail-closed) or ungoverned (if fail-open). SAFR specifies neither (§14.1.3). Cymbal Bank's availability target therefore has to come from its own operational-risk appetite, not from the paper — and the number to put in front of the risk committee is that **one hour of checkpoint unavailability is 860 payments of exposure in either direction.**

---

## 16. A SAFR Readiness Questionnaire

Thirteen questions a bank answers **in writing** before adopting SAFR — twelve design and capacity gaps, plus one closing conformance check. Each carries the reason it is asked and what the paper says; where the paper is silent, the entry says so. The output of this questionnaire is the most useful artefact of a SAFR programme, because it is the document a supervisor will ask for and the one the paper does not provide.

| # | Question | Why it matters | What SAFR says |
|---|---|---|---|
| 1 | **Is each agent registered, in which registry, and by whom?** For an open-network agent, which of its registries is authoritative? | §4: identity is the precondition of correct control selection. If two registries disagree, the Controls Repository retrieves the wrong controls and the log records the wrong agent. | "verified against that agent's registry entry before any other evaluation proceeds" (p.8); open networks "must also determine which registry is authoritative" (p.10). **No resolution protocol.** |
| 2 | **Who authors a mandate, who approves it, and who can revoke it?** What is the revocation propagation time to an in-flight agent? | §7: a mandate is authority in machine-readable form. Revocation that takes a day is not revocation for an agent that acts in seconds. | Mandate described (p.11); "Principal authority — the hierarchy from which the control derives its force, and the authority retained to update or revoke it" (p.11). **No propagation mechanism; "expired mandates" appear only in Circle's case study (p.21).** |
| 3 | **Who owns the Controls Repository, and who signs each threshold?** By name, for exposure limits, rate limits, and the evidence-quality threshold. | §1, §15.3: the threshold is a headcount and risk-appetite decision. An unsigned threshold is an unowned risk. | "Configuration of the controls should be owned by the institution's risk and compliance leadership" (p.18); calibration "set at design time... subject to appropriate review before deployment" (p.12). **No named-individual requirement, no register of thresholds, no change control.** |
| 4 | **What is the evidence-quality threshold, on what scale, and is the agent's stated confidence calibrated?** | §7, §14.1.8: the control keys off a self-reported number, in a paper that refuses self-verification. | "Actions where the agent's stated confidence falls below the threshold are routed to human review regardless of value" (p.18). **No calibration requirement, no scale defined.** |
| 5 | **What is the escalation capacity arithmetic — escalations per day against reviewers × cases per hour?** And who computed it before the threshold was signed? | §8, §15.3: the difference between 2% and 5% is 6 reviewers against 15. | "Institutions should assess the volume of actions it can manually assess" (p.19). **A duty to assess, no artefact, no method.** |
| 6 | **What are the timeout defaults, and who covers overnight and weekends?** | §8: the timeout default is the majority disposition of an under-staffed escalation path. | "If no decision is made within that period, the action should default to block or be escalated to a senior reviewer. The window should reflect realistic reviewer availability, including overnight and weekend coverage for time-sensitive domains" (p.19). |
| 7 | **Do escalated reviewers have authority to approve, modify or decline — and does their decision carry the same institutional weight?** | §8: the paper's own test of substance over appearance. | "Reviewers must have clear authority... Their decisions should carry the same institutional weight as the original agent decision" (p.19). |
| 8 | **What does the audit log hold, for how long, under whose custody, and how are the retained envelope and retained decision record separated?** | §9, §15.5: 20.16 million entries over seven years; minimisation and "exactly as it occurred" pull against each other. | Six essential fields, "subject to appropriate data minimisation, access controls, and retention requirements" (p.13); integrity controls listed in fn.12. **No retention period, no custody model.** |
| 9 | **Native or gateway, per agent?** If gateway: which envelope fields are not populated, and what compensating evidence is held? | §11: a gateway cannot see the internal action trace, so the envelope is partially filled. | Native "recommended for new agent deployment"; gateway "designed for legacy systems, third party agents or existing deployment where modifying agent code is not feasible" (pp.17–18). **No statement of the gateway's observability limits.** |
| 10 | **What is the cross-check of the agent-supplied trace against independently captured records — and is it feasible for this agent?** | §5, §14.1.5: "where feasible" is the qualifier that decides whether the envelope is evidence or testimony. | "Where feasible, these fields should therefore be checked against records captured independently of the agent, such as the initiating instruction, the actual action payload, and system-generated records of tool calls and data access" (p.9). |
| 11 | **Who reviews Observe, to what service level, and what happens to an observation nobody reviews?** | §15.2: 28,800 observations a month is 5.7 FTE at 2 minutes each, and the paper assigns no owner. | Observe defined (p.12). **No reviewer, no service level, no consequence.** |
| 12 | **What happens when the checkpoint itself is unavailable — the Controls Repository unreachable, the Disposition Engine down, the Audit Log unable to write?** Fail-closed or fail-open, decided by whom, at what volume? | §14.1.3, §15.5: **the question the paper does not answer.** | **Nothing.** The v1.1 text contains no occurrence of *fail-open, fail-closed, unavailable, downtime, outage, degraded, fallback* or *business continuity* (§14.1.3, verified by search). Cymbal Bank must answer this itself, and record that it is its own answer. |
| 13 | *(closing question, not a numbered gap)* **Which of the four conformance artefacts has the bank actually specified — governance envelopes, disposition outcomes, control semantics, auditability?** | §11: this is the only conformance language in the paper, and it is what makes a hybrid topology defensible. | "provided they conform to common institutional standards for governance envelopes, disposition outcomes, control semantics, and auditability" (p.17). |

**How to use it.** Questions 1–4 are *design*; 5–7 are *capacity*; 8–10 are *evidence*; 11–12 are *the paper's silences*. Answers should name a person, a document and a date, or say "not yet decided" — a written "not yet decided" is a better governance artefact than an oral assumption, and questions 11, 12 and 13 are the ones where most institutions will write exactly that.

**The one question to ask first.** Question 12. Because if the bank cannot answer what happens when the checkpoint is down, it has not decided whether SAFR is a control or a single point of failure — and at 11,429 actions a business day, that is a question about 14 payments a minute, not a theoretical one.

---

## 17. The Claims Audit

**Every claim in this guide that a reader might check, with the source and the date it was checked.** ✅ verified at a primary source this pass · ⚠ partially verified or secondary source · ❌ could not be verified. All primary-source checks were run on 29 December 2026 against `/tmp/safr_v11.pdf` (v1.1, 29 pages), the v1.0 file retrieved this pass from the same MAS media-library URL (25 pages), the MAS publications page, the MAS media release of 3 July 2026, and the written parliamentary reply of 5 August 2026.

| # | Claim | Verdict | Source (date) |
|---|---|---|---|
| 1 | SAFR exists, is published by MAS, and is filed under Monographs/Information Papers with a published date of 03 July 2026 | ✅ | MAS publications page (read 29 Dec 2026) |
| 2 | The document calls itself a **White paper** | ✅ | Cover, both versions (v1.0 "Version 1.0, July 2026"; v1.1 "Version 1.1, October 2026") |
| 3 | The media release calls it an "industry white paper" | ✅ | MAS media release, 3 Jul 2026 |
| 4 | v1.0 dated 3 July 2026, "First publication"; v1.1 dated 9 October 2026, "Clarify scope and implementation approach; Additional case studies" | ✅ | Version table, p.2 (v1.1) |
| 5 | The publications index still shows 3 July 2026 while the file served is v1.1 | ✅ | Publications page read 29 Dec 2026; version table p.2 |
| 6 | v1.0 is 25 pages and v1.1 is 29 pages | ✅ | PDF page counts; v1.0 PDF created 2 Jul 2026, v1.1 PDF created 10 Oct 2026 |
| 7 | v1.0 was retrieved this pass from the same URL path (`…/ai-safr/safr.pdf`) | ✅ | Downloaded 29 Dec 2026, 947,042 bytes |
| 8 | Eleven contributors in v1.1; eight in v1.0 (DBS, Google, UOB added) | ✅ | Acknowledgement, p.27 (v1.1) and v1.0 equivalent |
| 9 | v1.1 contains eight case studies; v1.0 contains seven (no Risk and Compliance) | ✅ | pp.20–24 (v1.1); v1.0 has no occurrence of "Risk and Compliance" / "STR" |
| 10 | "does not constitute regulatory guidance or supervisory expectations, nor does it prescribe or anticipate future directions for such guidance or expectations" | ✅ | p.5 (and v1.0) |
| 11 | "The governance envelope should not be treated as self-verifying" | ✅ | p.9 — and **new in v1.1**; v1.0 phrased it as authentication "against its origin". "self-verifying" occurs 0 times in v1.0 |
| 12 | The Audit Log "is the authoritative record, independent of any party with an interest in how events are characterised after the fact" | ✅ | p.13 |
| 13 | Four components: Agent Identity, Controls Repository, Disposition Engine, Audit Log | ✅ | p.8 |
| 14 | Four outcomes: Deny, Escalate, Auto-Execute, Observe, fully defined | ✅ | p.12 |
| 15 | Five calibration factors: reversibility, financial materiality, customer impact severity, regulatory sensitivity, novelty or anomaly | ✅ | p.12 |
| 16 | "The calibration is set at design time through the governance parameters of the controls" | ✅ | p.12 |
| 17 | Multi-step rule: an Auto-Execute or Observe outcome at one step "carries no authority into the next" | ✅ | p.13 |
| 18 | Table 1 has four control categories: Authorisation, Exposure Limits, Rate Limits, Evidence Quality | ✅ | p.18 |
| 19 | Evidence Quality keys off the agent's "stated confidence" | ✅ | p.18 |
| 20 | Three escalation dimensions and the timeout default to block or senior escalation | ✅ | p.19 |
| 21 | "should" occurs 25 times, "must" 8 times (24 "should" in the body, pp.4–25; the eight "must" at pp.10 ×2, 15 ×2, 19 ×2, 20, 25) | ✅ | Counted on v1.1 text this pass. **Dispatcher's figure of 23 "should" does not reproduce** |
| 22 | No occurrence of fail-open / fail-closed / unavailable / downtime / outage / degraded / fallback / business continuity anywhere in v1.1 | ✅ | Verified by grep, 29 Dec 2026 — **zero hits** |
| 23 | "where feasible" qualifies the independent-records cross-check | ✅ | p.9 |
| 24 | Gateway integration's observability limits are not discussed | ✅ | Verified by search; pp.17–18 describe benefits only |
| 25 | The envelope's three classes are Action, Action trace, Context metadata; the model version is not among them | ✅ | p.9 |
| 26 | Capability-based security lineage: Dennis & Van Horn (1966); OAuth 2.0 (Hardt, 2012) | ✅ | p.11, fn.11; p.26 references |
| 27 | AP2 is cited as the prominent example of signed mandates | ✅ | p.11, fn.10 |
| 28 | Open-network registry authority is raised as a requirement on the component and left unresolved | ✅ | p.10 |
| 29 | MAS parliamentary reply of 5 August 2026 confirms a principles-based approach and that the proposed Guidelines "will be finalised soon"; no commitment on mandatory SAFR and no timeline | ✅ | MAS Parliamentary Replies page, published 5 Aug 2026 (read 29 Dec 2026); question from Ms Mariam Jaafar, Sembawang GRC; answer by Mr Gan Kim Yong |
| 30 | MAS describes SAFR as the "current industry-led" framework and "a potential approach" | ✅ | Same reply, paras 3 |
| 31 | The Guidelines consultation was published in November 2025 | ✅ | Same reply, para 2 |
| 32 | Consultation closed 31 January 2026; a 12-month transition period proposed; FFI announced 25 June 2026 | ⚠ | Ashurst ADTLaw / Ashurst Perkins Coie note, 17 Aug 2026 — not independently verified at MAS this pass |
| 33 | IMDA's Model AI Governance Framework for Agentic AI v1.0 launched 22 January 2026 at the WEF; updated to v1.5 on 20 May 2026 | ⚠ | Ashurst, 17 Aug 2026; SAFR's reference list confirms existence of "Version 1.5" (p.26) but not the dates |
| 34 | FSB consultation report *Sound practices for responsible adoption of AI* published 10 June 2026 | ⚠ | Ashurst, 17 Aug 2026; SAFR's reference list confirms the 2026 consultation report (p.26) |
| 35 | US agencies issued SR 26-2 on 17 April 2026 and it excludes generative and agentic models from scope | ⚠ | Ashurst, 17 Aug 2026 — not verified at a US agency this pass |
| 36 | EU AI Act high-risk obligations deferred to December 2027 / August 2028 | ⚠ | Ashurst, 17 Aug 2026 — not verified at an EU source this pass |
| 37 | DeepInspect characterises SAFR as three runtime questions and argues for a fail-closed inline default | ✅ (as a characterisation of the blog) | DeepInspect blog, "MAS SAFR: Runtime Controls for Agentic Finance" — the cached copy carries no visible date; 8 Aug 2026 is the date supplied with this run's seeds ⚠ |
| 38 | "The Edge" reported the release on 2 July 2026 (a day before the MAS published date) | ✅ | Yahoo Singapore / The Edge, dated 2 Jul 2026 — the publication-date discrepancy is noted but unexplained |
| 39 | arXiv:2610.04123 *Agent Reliability Profiles in Financial Services*, submitted 2 October 2026, defines an "operating boundary" and a three-level assurance ladder; not cited by SAFR v1.1 | ✅ | arXiv abstract page, read 29 Dec 2026 |
| 40 | SSRN *Attribution Infrastructure for Autonomous Financial Agents* (24 Sep 2026) cites SAFR | ⚠ | Search result snippet only — full text not read |
| 41 | MAS FEAT Principles dated 12 November 2018 | ⚠ | Not cited by SAFR; date taken from the sibling [agentic_grc_guide.md](agentic_grc_guide.md) §10.4 which verified it at MAS's release |
| 42 | Project MindForge Phase 2 launched November 2024, published at SFF November 2025; Executive Handbook 17 Considerations across four sections | ✅ | SAFR p.5 and fn.4 |
| 43 | Reference code available on request from Build_Fin_AI@mas.gov.sg | ✅ | Publications page |
| 44 | The media release states the FFI "will support future adoption of the SAFR framework through the facilitation of industry pilots and sandbox experimentation" | ✅ | MAS media release, 3 Jul 2026 |
| 45 | Neither the white paper nor the media release uses the word "mandatory" of SAFR | ✅ | Verified by search of both texts |
| 46 | SAFR cites no empirical data, no adoption statistic and no loss figure | ✅ | Verified across v1.1; reference list p.26 and all footnotes |
| 47 | v1.1's Risk and Compliance case study is the only one that implements p.9's independent cross-check, the only one naming mandatory steps and minimum evidence, and the only one recording decisions *not* to file | ✅ | pp.23–24, compared against the other seven tables |
| 48 | The corporate-banking case study names no contributor and no product | ✅ | p.22 row is labelled "An internal AI agent..." only |
| 49 | The repo contained 2 files mentioning SAFR (6 and 5 mentions) and no file with `safr` in its name before this guide | ✅ | Grep of 737 files, 29 Dec 2026 |
| 50 | Cymbal Bank worked-example arithmetic (240,000 actions; 82/12/5/1; 571.4 escalations/day; 15 reviewers at 12 min; 58% timeout at 6 reviewers; 1.83 GB/month; 153.8 GB over 7 years; 20.16 M entries) | ✅ (arithmetic) | Computed this pass; every input is labelled illustrative in §15.1 |

**One correction the repository now needs.** [agentic_grc_guide.md](agentic_grc_guide.md) §10.4 describes SAFR as an "information paper published 3 July 2026" and says it "does not convert SAFR into a set of obligations, because it is an information paper developed with industry and this pass did not verify that it creates any." The second half is right and remains right (this pass verified that it creates none). The first half is now stale in two respects: the document's own cover says **White paper**, and the current file is **Version 1.1, 9 October 2026**. [../technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) audit row 22 can also move from `⚠` ("date and text not reviewed") to verified — the text has now been read, in both versions. Neither file was edited by this pass; this guide records the correction for the next edit.

### 17.1 What Could Not Be Verified

Five honest entries, and each is a real gap rather than a formality:

1. **Annex A — List of Contributors (release, 237.2 KB): ❌ not retrieved.** The MAS media release of 3 July 2026 links an "Annex A - List of Contributors" PDF; fetching it returned a maintenance page this pass. The contributor list in this guide is therefore taken from the paper's own acknowledgement page (p.27), which is the better source anyway — but the Annex A list may name more firms or different roles than the acknowledgement page, and that difference was not checked.
2. **Baker McKenzie note, "Singapore MAS Publishes Agentic AI Safeguards": ❌ not retrieved.** Another independent legal commentary on SAFR is known to exist (reported as 17 July 2026), and its page blocked extraction on both attempts this pass (all scraping engines failed). This guide is therefore built on one law-firm note (Ashurst), one vendor blog (DeepInspect), and one news report (The Edge) — a narrower secondary base than it could have had. The reader should expect at least one important reading of SAFR in that note that this guide does not reflect.
3. **The reference code: ❌ not requested.** "Access to the reference code can be requested from Build_Fin_AI@mas.gov.sg" (publications page). No request was made for this pass, so this guide says nothing about the code, its language, its licence, or whether a governance-envelope schema exists inside it. That is the single largest unverified question about SAFR's implementability (§14.1.10): if the code contains a schema, the interoperability critique softens considerably.
4. **Szpruch, Sudjianto, Bhatti & Ang (2026), "Scalable runtime governance for agentic AI in financial services": ⚠ cited from SAFR's own description only.** The working paper is in SAFR's reference list and its footnote 9 (p.6) summarises it; the paper itself was not retrieved. Where §13 describes it, the description is SAFR's characterisation of it, not a reading of it.
5. **The SSRN item *Attribution Infrastructure for Autonomous Financial Agents* (24 September 2026): ⚠ search snippet only.** Confirmed to exist and to cite SAFR; not read. Treated in §13 as a signal of the literature's direction, not as a source.
6. **When v1.0 stopped being the served file: ❌ not determined.** This pass established that both versions exist at the same URL path and that v1.0's PDF was created on 2 July 2026 while v1.1's was created on 10 October 2026. It did **not** establish that v1.0 was the file served between 3 July and 9 October 2026 — that is an inference from the metadata and the version table, not a record. Anything said about "what the paper said in July" in this guide rests on that inference, although the v1.0 file itself is in hand and was read.
7. **Three dates carried on Ashurst's authority only** (Guidelines consultation close and transition period; IMDA v1.5 date; FSB 10 June 2026; SR 26-2; EU AI Act deferral) — marked ⚠ in the table above, and not verified at the issuing bodies during this pass.

### 17.2 Glossary

- **SAFR (Safeguards for Agentic Finance at Runtime)** — MAS's industry white paper (v1.0 3 Jul 2026; v1.1 9 Oct 2026) specifying a runtime governance checkpoint for agentic AI in financial services. A reference approach, not regulatory guidance (p.5).
- **Governance Envelope** — the single structured record a proposed action is packaged in, with three classes of content: action, action trace, context metadata (p.9). "Should not be treated as self-verifying" (p.9).
- **Agent Identity** — the component that binds each proposed action to a recognised, registered agent, verified against a registry entry before any other evaluation (pp.8, 10). Not a mechanism for trusting the agent's reasoning or output (p.10).
- **Controls Repository** — "the institution's configurable rulebook" (p.8); the control set, resolution of which is a precondition of correct disposition. Owned by "risk and compliance leadership" (p.18).
- **Disposition Engine** — the component that evaluates a proposed action against the retrieved controls and resolves it to one of four outcomes (pp.8, 11–12).
- **Audit Log** — the tamper-evident, append-only record of every governance decision; "the authoritative record, independent of any party with an interest in how events are characterised after the fact" (p.13).
- **Mandate** — "the mechanism through which delegated authority is scoped and expressed in machine-readable form" (p.11): what the agent may do, within what limits, under what conditions. An agent cannot extend it through its own reasoning or inference.
- **Capability-based security** — the access-control paradigm in which authority is held in a discrete, bounded token conferring specific rights without consulting a global permissions registry (p.11); formalised by Dennis & Van Horn (1966), reflected in OAuth 2.0 (2012).
- **Disposition outcome** — the result of the Disposition Engine: Deny, Escalate, Auto-Execute, or Observe (p.12). Written to the Audit Log regardless of which is reached.
- **Escalate** — the action is within scope and below hard constraints but above the threshold for autonomous execution; held pending human review (p.12), with a timeout window that "should default to block or be escalated to a senior reviewer" (p.19).
- **Observe** — the action is permitted to proceed but flagged for monitoring; it "executes while a structured observation is logged for subsequent review" (p.12). No reviewer, owner or service level is specified.
- **Native integration** — the agent is instrumented to emit a Governance Envelope before each proposed action; "recommended for new agent deployment" (p.17).
- **Gateway integration** — a checkpoint intercepts outbound API calls at the infrastructure layer, wrapping each call in an envelope "without any changes to the agent code itself"; intended for "legacy systems, third party agents or existing deployment where modifying agent code is not feasible" (p.18).
- **In-scope action** — SAFR's unit of governance; used in the paper without a definition. "Before any in-scope agentic action can be executed" (p.9); "each in-scope agentic action is subject to the required SAFR functions" (p.17).
- **BuildFin.ai** — MAS's collaborative initiative bringing together financial institutions, technology providers and research institutes to co-develop AI solutions; SAFR is developed under it (publications page; media release).
- **Future of Finance Institute (FFI)** — MAS's institute that "will support future adoption of the SAFR framework through the facilitation of industry pilots and sandbox experimentation" (media release, 3 Jul 2026).

### 17.3 Cross-references

- **Agentic governance, structurally — the sibling that owns the argument this guide does not repeat:** [agentic_grc_guide.md](agentic_grc_guide.md) — §5 the autonomy question, §7 the agentic-GRC paradox and the break-point requirement, §8 evidence and the audit trail, §10.4 the instruments (SAFR's existing treatment, with the correction noted in §17 above).
- **The binding regulatory landscape:** [ai_genai_banking_compliance_guide.md](ai_genai_banking_compliance_guide.md).
- **The MAS instrument map:** [mas_regulations_guidelines_guide.md](mas_regulations_guidelines_guide.md).
- **The AI risk register — failure modes, controls, the evidence test:** [ai_risk_register_guide.md](ai_risk_register_guide.md).
- **The four human-facing postures, compared with SAFR's four outcomes in §6:** [../technology/ai_llm/agent_decision_policy_guide.md](../technology/ai_llm/agent_decision_policy_guide.md).
- **Non-human identity and the agent register — the discipline SAFR's Agent Identity consumes:** [../technology/non_human_identity_guide.md](../technology/non_human_identity_guide.md).
- **Agent observability and guardrails — the layer above SAFR:** [../technology/ai_llm/agentops_guide.md](../technology/ai_llm/agentops_guide.md).
- **The AI governance framework landscape:** [../technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md).
- **Model and agent versioning — relevant to the missing model-version field in the envelope (§5):** [../technology/ai_llm/agent_versioning_guide.md](../technology/ai_llm/agent_versioning_guide.md).
- **Agentic workflow design — where the multi-step rule of §6 has its consequences:** [../technology/agentic_workflows_guide.md](../technology/agentic_workflows_guide.md).

### 17.4 The Close

SAFR is a specification with one good idea and a great many open questions. The good idea is exact and, once seen, hard to unsee: **do not let the actor be the authority on its own authorisation, and do not let the record of what happened be the actor's account of it.** Everything else in the paper — the four components, the four outcomes, the mandate, the eight case studies — is an elaboration of that refusal, and the elaboration is more honest than most: it admits in v1.1 that the envelope is self-declared and needs a cross-check, it names the three dimensions of escalation that separate substance from appearance, and it says in the sentence that matters most that it is not regulatory guidance and does not anticipate any.

What it does not do is finish. There is no answer to the unavailable checkpoint, no default for the action nobody anticipated, no owner for the observation nobody reads, no calibration governance for the thresholds that decide everything, no schema for the envelope, and no mechanism for the systemic benefit it claims. The thresholds are the sharpest case: a number signed at design time that silently becomes a headcount, a queue and a customer's declined payment — and the paper describes it as "the governance parameters of the controls".

So this guide ends where a bank's architecture review would: **build the two things whose value does not depend on SAFR's future** — the mandate written as data an agent cannot edit, and the log written by something the agent has no custody over — **answer the thirteen questions in writing**, and let the pending Guidelines decide the rest. That is not enthusiasm and it is not dismissal. It is what reading a white paper carefully, in both versions, produces: a map of what is specified, a list of what is not, and a number the paper never computes.

The one number, for the record: at 240,000 actions a month and a 5% escalation rate, a bank needs **15 reviewers** — and the difference between signing 2% and signing 5% is nine of them.

*— Jack Liu Shurui, Solution Architect*
