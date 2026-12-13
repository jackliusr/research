# Model Risk Management: The Inventory Is the Programme

*The guide the repository was missing: not a guide to the risk models themselves, but to the programme that is supposed to govern them. Its argument is that model risk management is an **inventory discipline wearing a validation costume** - that everything downstream (tiering, validation depth, monitoring cadence, committee attention) is a function of what is on the list, and that the failures which actually matter are the models that were never on it. The second half of the argument is that the generative turn makes this harder, because it fills the inventory with things that cannot be validated the way the framework was written to validate - and the temptation is to leave them off the list rather than admit the method does not apply.*

Jack Liu Shurui, Solution Architect

> **What this guide is - and where it sits.** This is the repository's guide to **model risk management as a programme**: scope, inventory, tiering, validation, monitoring, lifecycle, committee, documentation, and the current collision with generative and agentic AI. It is deliberately *not* a guide to the mathematics of the models under management. Five neighbouring guides own adjacent territory and are named below; this one owns the programme and the list.
>
> - **The risk models themselves** - PD, LGD, EAD, VaR, expected shortfall, operational risk, capital, stress testing, and the validation discipline as it applies to each - are owned by [banking/risk_management_models_guide.md](./risk_management_models_guide.md) (703 lines; its Sec. 9 covers MRM in 51 lines). This guide is the programme, not the mathematics.
> - **Evaluation versus validation, and LLM validation specifically** - what it means to validate a language model, how evaluation differs from validation, benchmark and red-team method - is owned by [technology/ai_llm/llm_evaluation_vs_validation_guide.md](../technology/ai_llm/llm_evaluation_vs_validation_guide.md) (687 lines). This guide cross-references it and does not re-teach it.
> - **The AI risk register** - why an AI risk register is not the model-risk register, and how the two registers differ in unit of analysis and threshold - is owned by [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) (816 lines; Sec. 2 makes the boundary argument). This guide builds on that boundary rather than contradicting it.
> - **The AI governance instruments and the three-lines operating model for AI** - NIST AI RMF, ISO/IEC 42001, the EU AI Act, MAS FEAT, the committee lattice - are owned by [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) (707 lines).
> - **The control function's independence problem** - what happens when the second line uses the AI it approves - is owned by [banking/ai_risk_governance_control_functions_guide.md](./ai_risk_governance_control_functions_guide.md) (865 lines).
>
> **Verification discipline.** Every external fact in this guide comes from a retrieval pass dated 2026-12-13 and is listed, with the URL that was actually opened, in [Sec. 13](#13-the-claims-audit). Where a source could not be opened - and several could not - [Sec. 14](#14-what-could-not-be-verified) says so rather than smoothing it over. The repository measurements in [Sec. 1.3](#13-the-measured-gap) were run in-tree on the same date and are printed as measured. No claim in this guide is a statement of best practice, because none was found that would support one across jurisdictions.

---

### Contents

1. [The Overview, the Decoder, the Measured Gap, the Thesis and the Boundary](#1-the-overview-the-decoder-the-measured-gap-the-thesis-and-the-boundary)
2. [What Counts as a Model: The Definitional Problem and Seven Categories That Fall Off the List](#2-what-counts-as-a-model-the-definitional-problem-and-seven-categories-that-fall-off-the-list)
3. [The Inventory Is the Programme](#3-the-inventory-is-the-programme)
4. [Tiering: Where the Programme Is Quietly Negotiated](#4-tiering-where-the-programme-is-quietly-negotiated)
5. [Validation and Effective Challenge: The Five Domains](#5-validation-and-effective-challenge-the-five-domains)
6. [Ongoing Monitoring and Outcomes Analysis: The Part That Fails Silently](#6-ongoing-monitoring-and-outcomes-analysis-the-part-that-fails-silently)
7. [The Lifecycle and the Committee](#7-the-lifecycle-and-the-committee)
8. [The Model Package: Audit Evidence Versus Reconstruction Evidence](#8-the-model-package-audit-evidence-versus-reconstruction-evidence)
9. [MRM for AI and Generative Models: The Current Section](#9-mrm-for-ai-and-generative-models-the-current-section)
10. [Regulatory Expectations: What Is Actually Issued](#10-regulatory-expectations-what-is-actually-issued)
11. [The Failure Modes](#11-the-failure-modes)
12. [The Cymbal Bank Worked Example](#12-the-cymbal-bank-worked-example)
13. [The Claims Audit](#13-the-claims-audit)
14. [What Could Not Be Verified](#14-what-could-not-be-verified)
15. [The Glossary, the Cross-References, and the Closing Summary](#15-the-glossary-the-cross-references-and-the-closing-summary)
16. [The Closing Line](#16-the-closing-line)

---

## 1. The Overview, the Decoder, the Measured Gap, the Thesis and the Boundary

### 1.1 The overview

A bank with a mature-looking model risk management programme can produce, on request: a model inventory with a few hundred rows; a tiering policy that classifies them high, medium and low; a validation calendar that shows every high-tier model validated within the last twelve months; a findings log with remediation dates and closure evidence; a model risk committee pack with a heat map; and a policy, board-approved, that quotes the regulator's definition of a model almost verbatim.

Every one of those artefacts can be genuine. The validations can have been done by competent, independent people who found real things and made the developers fix them. And the programme can still be, in the only sense that matters, wrong - because the list it governs is not the list of things that behave like models.

This is the observation the guide is built on. Model risk management is usually described, and usually audited, as a **validation** discipline: the question asked is "was this model validated properly, by someone independent, with findings that were closed?" That question is answerable, and answering it produces a satisfying file. But validation depth, validation frequency, monitoring cadence, committee attention and documentation standard are all set by two upstream decisions that no validation report ever examines:

1. **Is this thing on the list at all?** If it is not, nothing downstream applies to it. No tier, no validation, no monitoring, no committee sight, no finding.
2. **What tier is it?** Tier determines how much of the programme applies. A high-tier model gets everything. A low-tier model may get a periodic check and a name in a spreadsheet.

Every failure that a validation programme cannot detect lives in one of those two decisions. That is what "an inventory discipline wearing a validation costume" means: the costume is the visible, well-documented, well-staffed validation function; the discipline underneath is the act of deciding what counts and how much it counts for. The costume is what gets inspected. The discipline is what determines whether the inspection means anything.

### 1.2 The decoder

Eight terms carry the whole argument. They are used consistently throughout, and where a regulator's usage differs from the working usage here, the difference is flagged in the text.

| Term | Working definition | Why it is load-bearing |
|---|---|---|
| **Model** | A quantitative method, system or approach that applies statistical, economic, financial or mathematical theory to turn input data into an output used for a decision. The definition is jurisdictional: SR 26-2 requires a *quantitative estimate* as output; PRA SS1/23 permits output that is quantitative *or qualitative*. | The definition is the scope of the entire programme. Every category in [Sec. 2](#2-what-counts-as-a-model-the-definitional-problem-and-seven-categories-that-fall-off-the-list) escapes through a seam in whichever definition the firm adopted. |
| **Model inventory** | The register of models in development, in use and decommissioned, carrying owner, developer, validator, tier, version, validation status, findings and next review date. | It is the programme's population. SR 26-2 describes a comprehensive inventory as "common industry practice" rather than as a requirement - a distinction [Sec. 3](#3-the-inventory-is-the-programme) treats as the most important sentence in the document. |
| **Tier** | A materiality and complexity rating that sets the intensity of validation, monitoring and control. Usually three to five bands. | Tier is the exchange rate between a model's existence and the programme's attention. Negotiating a tier down buys workload relief and is nearly invisible in the file. |
| **Validation** | Independent assessment of whether a model is sound, appropriately implemented and fit for its intended use, conducted by parties with no stake in the model's approval. | The visible half of the programme. It examines models; it does not examine the list. |
| **Effective challenge** | Critical analysis by objective experts with the expertise, independence and organisational standing to force a change. | SR 26-2's own phrasing, quoted in [Sec. 5](#5-validation-and-effective-challenge-the-five-domains). Challenge that cannot force a change is a comment, not a challenge. |
| **Outcomes analysis** | Comparison of model output against realised outcomes to test whether the model is still describing the world. | The only component of validation that can detect a model whose theory was fine and whose world moved. Expensive for non-numeric output, which is why [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section) treats it as the first casualty of generative models. |
| **Model owner** | The individual accountable for a model's development, implementation and use, and for its performance staying within expectation. | Ownership is the only mechanism that makes an inventory row a live obligation rather than a record. An ownerless row is a decommissioned model in waiting. |
| **Decommission** | Formal retirement: the model stops being used, its row is closed with a reason, and any dependent process is migrated. | The step everyone skips, and the reason a retired model can still be running in production, unaudited, years after its last validation. |

### 1.3 The measured gap

The repository talks about model risk management constantly and has no guide to it. Measured in-tree on 2026-12-13, `--include=*.md`, counting files:

| Pattern | Files matching |
|---|---|
| `model risk management` | 65 |
| `SR 11-7` | 73 |
| `model inventory` | 36 |
| `ongoing monitoring` | 49 |
| `model validation` | 46 |
| `\bMRM\b` (word boundaries) | 21 |
| `model owner\|model developer` | 16 |

The brief for this guide said 37 files for `model inventory`; the measured figure is **36**, and 36 is what is printed here. The discrepancy is one file and is noted rather than reconciled, because a single file could be a rename or a deleted draft and the measurement is the measurement.

Seventy-three files mention SR 11-7. Nothing in the repository is a guide to the programme those seventy-three files keep invoking.

The actual owner of the subject is [banking/risk_management_models_guide.md](./risk_management_models_guide.md) - 703 lines total - whose Sec. 9, "Model Risk Management: SR 11-7 and the Validation Discipline", occupies **lines 501 to 551, which is 51 lines**. The brief said 52; the measured figure is 51, and 52 is within a line of it. Fifty-one lines is not a small amount of text, but it is a section inside a guide about the models, and it contains exactly three things:

- **9.1** the MRM instrument table;
- **9.2** the three lines of defence and the validation organisation;
- **9.3** documentation standards: the model package.

That is the entirety of the repository's treatment of the programme: a table, an org chart, and a documentation list. Nothing on scope definition, nothing on inventory completeness, nothing on tiering as a negotiation, nothing on decommission, and nothing on what happens when the population stops being made of numbers.

Scattered mentions elsewhere confirm the same pattern - the vocabulary is everywhere, the programme is nowhere:

| File | Matches for `model risk` or `SR 11-7` (case-insensitive) |
|---|---|
| banking/ai_genai_banking_compliance_guide.md | 51 |
| technology/ai_llm/ai_governance_framework_guide.md | 34 |
| technology/ai_trust_assessments_guide.md | 27 |
| technology/responsible_ai_frameworks_guide.md | 13 |

**Crude counts mislead, and this must be said before any of the numbers above are used.** `model tier|tiering` matches roughly **81** files in this repository, and the overwhelming majority are about storage tiers, service tiers, cloud tiers and data tiers - not model materiality. `model inventory` also matches ML-platform guides where the "inventory" is a model registry or a feature store catalogue. `model validation` also matches software model validation (the Model-Driven Engineering sense) and LLM evaluation harnesses. Only the MRM sense of each phrase counts toward the gap. A reader who repeats these greps should expect the raw numbers to overstate the gap, not understate it, and the gap is large enough that the overstatement does not change the conclusion.

### 1.4 The two unresolved flags in Sec. 9.1

The Sec. 9.1 table in [banking/risk_management_models_guide.md](./risk_management_models_guide.md) carries two inline verification flags. Both are reproduced here verbatim, and both are addressed in this guide.

1. **The MAS row** reads: "MAS model risk expectations | Ongoing | Singapore banks | Applies international MRM expectations via supervision `[verify: specific MAS issuance]`". The row asserts a mechanism ("via supervision") without naming an instrument. This guide attempted to resolve it and **could not** - the MAS domain was unreachable throughout the retrieval pass. [Sec. 10.4](#104-mas-the-flag-that-stays-open) states the position and [Sec. 14](#14-what-could-not-be-verified) records it as an open item. What this guide does *not* do is invent an issuance.
2. **The OCC row** reads: "OCC guidance refresh | 2026 (reported) | Model risk, incl. AI/ML | Reported replacement/update of SR 11-7 letter `[verify: status]`". This one **is resolved**, and cleanly: the refresh is real, it is final rather than proposed, it is SR 26-2 dated 17 April 2026, it was issued by the Board with the OCC and the FDIC, and it supersedes SR 11-7 and SR 21-8. The exact scope line - which excludes generative and agentic AI - is quoted in [Sec. 2.2](#22-the-sr-26-2-exclusion-read-closely) and is the factual spine of [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section).

One flag resolved, one honestly left open. That ratio is the guide's own quality control.

### 1.5 The thesis

> Model risk management is an inventory discipline wearing a validation costume. Everything downstream - tiering, validation depth, monitoring cadence, committee attention - is a function of what is on the list, and the failures that matter are the models that were never on it.

Read the first sentence as a claim about where the difficulty lives. A validation function is hard to build and easy to inspect: it produces reports, ratings, findings and closure evidence, and a supervisor or auditor can sample those artefacts and form a view. An inventory is easy to build and hard to inspect, because its central property is **completeness**, and completeness cannot be established by sampling the rows that exist. You cannot sample your way to the absence of a row. Every inspection technique the programme owns is a technique for examining what is on the list; none of them examines the list.

Read the second sentence as a claim about the present moment:

> The generative turn makes this harder, because it fills the inventory with things that cannot be validated the way the framework was written to validate - and the temptation is to leave them off the list rather than admit the method does not apply.

This is not speculation about firm behaviour in the abstract. It is happening at the regulator, in the text. SR 26-2's footnote 3 places generative and agentic AI models expressly outside the scope of the guidance - not because they are unimportant, but because the guidance's method does not fit them. When the instrument that defines the discipline writes its hardest new subject out of scope in a footnote, it has demonstrated the thesis rather than refuted it. [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section) builds the section on that fact.

The two halves connect: if the programme is a list, and the new population cannot be processed by the programme, then the cheapest way to keep the programme looking healthy is to keep the new population off the list. That is the failure this guide is written to make visible.

### 1.6 The boundary: five neighbours, by name and path

This guide does not duplicate five neighbouring guides. The boundary is stated here and cross-referenced again in [Sec. 15.2](#152-cross-references).

**1. [banking/risk_management_models_guide.md](./risk_management_models_guide.md) (703 lines) owns the risk models themselves.** PD, LGD, EAD, VaR, expected shortfall, operational-risk capital, stress testing, the mathematics of each, and how validation applies to each model family. That guide's Sec. 9 is the MRM section this guide expands from 51 lines into a programme. **This guide is the programme, not the mathematics.** If you want to know whether a logistic scorecard's WoE binning is defensible, that guide is the one you want. If you want to know whether the scorecard is on a list that anyone reads, this one is.

**2. [technology/ai_llm/llm_evaluation_vs_validation_guide.md](../technology/ai_llm/llm_evaluation_vs_validation_guide.md) (687 lines) owns evaluation versus validation and LLM validation specifically.** Benchmarks, evals, red-teaming, judge models, statistical power in eval design. This guide cross-references it in [Sec. 9.4](#94-what-replaces-each-component) and does not re-teach LLM validation. The division is: that guide answers "how would you test this model?"; this guide answers "should this thing have been on the list, at what tier, and who signed?"

**3. [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) (816 lines) Sec. 2 argues why an AI risk register is not the model-risk register.** Its argument is that the two registers have different units of analysis - the model-risk register's unit is the model, the AI risk register's unit is the use case or system - and therefore different thresholds, owners and cadences. **This guide builds on that boundary and does not contradict it.** Where this guide says "the inventory", it means the model-risk inventory; where it says an AI register might be the only place a generative use case appears, it means the register that guide owns. See [Sec. 9.7](#97-what-firms-are-doing-instead-as-documented-practice-and-inference).

**4. [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) (707 lines) owns the AI governance instruments and the three-lines operating model for AI.** NIST AI RMF, ISO/IEC 42001, the EU AI Act as a governance instrument, MAS FEAT, the committee lattice for AI. This guide uses the three-lines structure as a given and does not restate the instrument landscape. Where the two guides touch - the EU AI Act - this guide takes only the narrow point needed in [Sec. 10.5](#105-the-eu-ai-act-regulates-systems-not-models).

**5. [banking/ai_risk_governance_control_functions_guide.md](./ai_risk_governance_control_functions_guide.md) (865 lines) owns the control function's independence problem.** That guide's subject is the second line as a *user* and *approver* of AI, and the self-review loop that results. This guide's independence discussion in [Sec. 5.5](#55-independence-and-why-structure-is-not-enough) is about validator independence from the developer - the classical MRM question - and hands the harder question to that guide by reference.

### 1.7 What this guide does not do

Three abstentions, stated up front because they are the difference between a guide and a pamphlet.

- **It does not declare best practice.** MRM frameworks are national in detail and differ on points that matter - whether the model definition permits qualitative output, whether the inventory is a requirement or an observed practice, whether validation must be pre-use, whether tiering is validated. AI has outrun most of them. The honest position, taken throughout, is that the frameworks are national in detail and that AI is currently ahead of all of them, not that one firm's arrangement is the right one.
- **It does not supply numbers it did not measure.** There are no percentages of models validated, no counts of regulatory findings, no cost figures, no "firms typically tier X per cent as tier 1". Every number here is a repository measurement reproducible with the command implied, a date, or a Cymbal Bank figure explicitly labelled illustrative in [Sec. 12](#12-the-cymbal-bank-worked-example).
- **It does not resolve the MAS question by assertion.** See [Sec. 1.4](#14-the-two-unresolved-flags-in-sec-91) and [Sec. 14](#14-what-could-not-be-verified).

---

## 2. What Counts as a Model: The Definitional Problem and Seven Categories That Fall Off the List

### 2.1 The definition decides the population, and the population decides everything

Every MRM framework begins with a definition, and every definition is a scope statement wearing a technical costume. The frameworks are explicit about this. PRA SS1/23's Principle 1.1 opens: "A formal definition of a model sets the scope of an MRM framework and promotes consistency across business units and legal entities." SR 26-2 places its definition in the Purpose and Scope section, before any principle, because the definition *is* the scope.

The two leading definitions are close but not identical, and the difference is where the argument lives.

**SR 26-2 (2026)**, from the attachment: "the term 'model' refers to a complex quantitative method, system, or approach that applies statistical, economic, or financial theories to process input data into **quantitative estimates**." Three constraints are packed into that sentence: the method must be *complex*, it must apply a *theory* (statistical, economic or financial), and its output must be a *quantitative estimate*.

**PRA SS1/23 (2023)**, Principle 1.1(a): "A model is a quantitative method, system, or approach that applies statistical, economic, financial, or mathematical theories, techniques, and assumptions to process input data into output. The definition of a model includes input data that are quantitative and / or qualitative in nature or expert judgement-based, and **output that are quantitative or qualitative**."

The differences are instructive. The PRA adds *mathematical* to the list of theories, drops the word *complex*, and - most importantly - permits **qualitative output**, with qualitative or expert-judgement input explicitly inside the definition. SR 26-2 keeps the output strictly quantitative and adds the complexity threshold.

Neither definition is wrong. But a firm that adopts the SR 26-2 wording inherits a narrower population than a firm that adopts the PRA wording, and a firm that adopts either inherits every seam in it. The seams are not bugs; they are the price of a definition that has to be operable by thousands of people.

### 2.2 The SR 26-2 exclusion, read closely

The SR 26-2 definition continues with an exclusion that deserves to be quoted in full, because the rest of this section is an argument about it:

> The term "model" in this guidance excludes simple arithmetic calculations, such as those found within spreadsheets, as well as deterministic rule-based processes and software where there are no statistical, economic, or financial theories underpinning their design or use.

So there are two exclusions. The first is **simple arithmetic in spreadsheets**. The second is **deterministic rule-based processes and software** where no statistical, economic or financial theory underpins design or use.

Both exclusions are defensible on their own terms. A spreadsheet that sums twelve monthly figures is not a model; there is no theory to validate and no estimate to compare against outcomes. A rules engine that applies a published fee schedule is not a model; the rule is the specification, and you test a specification by inspection, not by validation. Nobody sensible wants to validate an addition.

The problem is the word **simple**, and the problem is the phrase **where there are no theories underpinning their design or use**. Both are judgment calls, both are made by the model owner or the model risk function rather than by an independent party, and both are made **before** any validation exists to check them. That is the structural feature this section is about: the exclusions are evaluated at the point of lowest scrutiny in the entire lifecycle.

Note also what the PRA does differently, because the contrast is the best available evidence that the seam is real and that supervisors know it. SS1/23 Principle 1.1(b) says that where "material deterministic quantitative methods such as decision-based rules or algorithms that are not classified as a model have a material bearing on business decisions and are complex in nature, firms should consider whether to apply the relevant aspects of the MRM framework to these methods." And 1.1(c): "In general, the PRA expects the implementation and use of deterministic quantitative methods not classified as models to be subject to sound and clearly documented management controls."

That is a supervisor acknowledging, in the instrument, that the exclusion creates a gap and asking firms to close it by judgment rather than by rule. It is the most honest sentence in either document, and it is also the sentence that proves the gap cannot be closed by definition alone.

### 2.3 Seven categories that fall off the list

Each of the following is a model by any honest reading of either definition. Each is routinely absent from the inventory. Each absence is individually explicable and collectively fatal. This is the taxonomy the guide exists to supply.

**(a) The spreadsheet in a shared drive.** A discounted cash flow workbook with 40 tabs, a Monte Carlo add-in, a scenario switch, and a named owner who left two years ago. It prices a book, or it computes an impairment allowance, or it forecasts a liquidity buffer. It is a quantitative method applying financial theory to input data to produce quantitative estimates. It is a model. It is not on the list, because the list is maintained in a system that only accepts entries created through a workflow, and the workbook was created by someone who had never heard of the workflow. The PRA names this population explicitly - SS1/23 paragraph 2.2 includes "end-user computing (EUCs) applications and calculators" within the quantitative methods in scope, which is a regulator saying out loud that the spreadsheet is in. SR 26-2's exclusion of "simple arithmetic calculations" is not an exclusion of this workbook; but it is read as one, every day, by people who stop reading at the word "spreadsheets".

**(b) The vendor black box.** A credit decisioning engine, a market-risk analytics library, a fraud score, an AML transaction-monitoring scenario set, licensed from a vendor who will not disclose the model specification. The firm did not build it, cannot inspect it, and did not validate it. SR 26-2's Section VII addresses this population directly and does not exempt it: "because certain components may be proprietary, banking organizations may not receive from the vendor the underlying code, data, or methodology that they would have if a model were developed internally. **Nevertheless, the principles of model risk management remain applicable.**" The instrument is unambiguous that vendor status is not an exit. The inventory is frequently less clear, because the procurement system and the model inventory are different systems, and a licensed engine enters through procurement.

**(c) The embedded business rule.** A decision table inside a workflow tool that routes an application to manual review when three conditions hold. Written by a business analyst. Changed four times last year. Nobody calls it a model because it contains no regression. But the three conditions were chosen because they separated good from bad outcomes in historical data, which means a statistical theory - however informal - underpins the design, and the threshold values were fitted. Under SR 26-2's exclusion this is a *candidate* for exclusion, and the analyst will take the exclusion, because the alternative is a validation queue. Under PRA 1.1(b) the firm "should consider whether to apply the relevant aspects of the MRM framework" - a consideration that, in practice, is recorded as "considered, not applicable" with no evidence of what was considered.

**(d) The calibrated threshold.** A single number, chosen from a chart, that decides something expensive: the cut-off score above which an account is written off, the exposure limit that triggers escalation, the ratio below which a covenant is deemed breached. No model, says the owner; it is a parameter. But the number was derived from a distribution, it is maintained against a distribution, and it will be recalibrated when the distribution moves. A parameter maintained against a distribution is a model with a very small interface, and it is the purest example of the SR 26-2 exclusion being used as an escape: there is no "statistical, economic, or financial theory" in a single number, so the number is excluded, and the derivation that produced it is never examined.

**(e) The retrieval pipeline.** A chunking strategy, an embedding model, a vector index, a re-ranker, and a top-k cut-off, assembled to answer questions from a document corpus. Ask whether it is a model and the answer given is "it is infrastructure". But the chunk size was tuned, the re-ranker is a trained model, the top-k is a threshold with a precision/recall trade-off, and the retrieval quality determines the answer quality completely. It applies statistical theory (similarity in an embedding space) to input data (the query and the corpus) to produce an output (a ranked set) used for a decision (what the downstream system sees). By the PRA definition it is squarely in, since the output need not be numeric. By the SR 26-2 definition it is arguable, and the argument will be made by whoever does not want it on the list.

**(f) The generative endpoint.** A hosted large language model behind an API, with a prompt template, a retrieval step, a guardrail and a human review step, drafting customer correspondence or summarising a case file. This is the category SR 26-2 writes out in footnote 3: "Generative AI and agentic AI models are novel and rapidly evolving. As such, they are not within the scope of this guidance." The exclusion is explicit and deliberate, and [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section) is about what follows from it. For the purposes of this taxonomy the point is narrower: the exclusion is scoped to the *guidance*, and a firm that reads it as an exclusion from the *inventory* has converted a statement about method into a statement about population. Those are different statements and the footnote only makes the first.

**(g) The end-user-built model / low-code analytic.** A power user in a business unit who connects a data extract to a low-code platform, trains a gradient-boosted classifier with default hyperparameters, and puts it behind a dashboard. No IT involvement, no change record, no entry in any registry, and often genuinely useful. This is the category that most resembles a classical model and is least likely to be found, because it is built by someone outside the model-building population, in a tool the model risk function does not monitor, and it produces a number that people act on.

Seven categories. Each is a model. Each is plausibly absent. Nothing in the validation programme can find any of them, because the validation programme's input is the inventory.

### 2.4 Why the exclusion is exactly what lets (c) and (d) escape

The argument deserves to be made precisely, because it is the analytical centre of this section and it is easy to state loosely.

SR 26-2 excludes deterministic rule-based processes "where there are no statistical, economic, or financial theories underpinning their design or use". The exclusion is conditioned on an **absence of theory**. That condition is a factual question about how the rule came to be, and it is answered by the person who wrote the rule, at the moment of writing, with no independent check and no record.

Now consider categories (c) and (d). In both, a threshold or a rule set was derived from data. The derivation applied a theory - a separation between populations, a distributional cut, a fitted boundary - even if nobody wrote a regression. The rule is *deterministic in execution* and *statistical in origin*. That combination is precisely what the exclusion does not address, because the exclusion is written about the **process** (deterministic) and conditioned on a property of the **origin** (no theory). A rule that is deterministic in execution and statistical in origin falls into the gap between the two clauses, and the person classifying it will classify the execution, because the execution is what they can see.

The consequence is a stable equilibrium that favours exclusion:

- Excluding a thing costs nothing today and produces no finding.
- Including a thing costs a validation, a tier, a monitoring plan, an annual review, and a committee slot - forever.
- The exclusion decision is made by the owner, unrecorded, before any independent party sees the thing.
- The only party who could challenge the exclusion is the validator, and the validator only sees what is on the list.

Every incentive in that list points the same way. This is not a story about dishonest people. It is a story about a decision with asymmetric costs, made at the point of least scrutiny, by the party with the strongest interest in the outcome. A definition alone cannot fix it; only a recorded, challengeable, evidenced decision can, which is what [Sec. 3.4](#34-who-is-empowered-to-say-a-thing-is-not-a-model-and-what-evidence-must-they-produce) specifies.

---

## 3. The Inventory Is the Programme

### 3.1 The scope statement is the constitution

Every MRM policy has a scope section, and it is almost always the least-read section of the document. It should be the most-read, because it performs the one act that determines whether anything else has effect.

A scope statement does three things, and a firm that writes only the first has written a decoration:

1. **It adopts a definition.** "For the purposes of this policy, a model is..." - usually the regulator's wording, sometimes lightly edited. This is the easy part and the part everyone does.
2. **It states the inclusion test in operational terms.** Not "quantitative methods applying theory" but "any calculation, rule set, threshold, score, projection or generated output that meets any of the following criteria, and that is used to inform a decision with the following characteristics". This is the part that requires the firm to commit to specifics, and it is the part that most policies soften into restatement.
3. **It states the exclusion procedure, with an accountable role and an evidence requirement.** Not "simple calculations are out of scope" but "a candidate for exclusion must be recorded in the exclusion register with the reasoning, the basis for the judgment that no theory applies, and the name of the accountable executive; exclusions are reviewed annually and sampled by internal audit." This is the part almost nobody does.

The asymmetry is not accidental. Parts 1 and 2 are read by a supervisor in ten minutes and require no operational commitment. Part 3 creates work, creates a record that can be wrong, and creates an audit population that did not previously exist. A firm optimising for a clean supervisory conversation writes parts 1 and 2. A firm optimising for an accurate list writes part 3.

### 3.2 Materiality thresholds, and the two ways they are used

Materiality is where the scope statement meets arithmetic. SR 26-2 defines model materiality as a function of **model purpose and model exposure** - purpose being qualitative (what the model is for, how important that is) and exposure being quantitative (portfolio size, business impact). The magnitude of model risk is then the model's inherent risk read in the context of its materiality.

PRA SS1/23's Principle 1.3(b) is more prescriptive about the inputs, requiring materiality to consider "quantitative size-based measures. For example, exposure, book or market value, or number of customers" and "qualitative factors relating to the purpose of the model and its relative importance to informing business decisions".

Both frameworks therefore ask the same question and neither answers it numerically, because the number is firm-specific by construction. That is correct and it is also the opening for the failure in [Sec. 4](#4-tiering-where-the-programme-is-quietly-negotiated).

Materiality thresholds get used in two ways, and the difference matters more than the threshold itself:

- **As a gate on inclusion.** Below the threshold, the model is out of scope entirely. This is the harshest use and the one that most needs the exclusion record, because a model below the threshold receives nothing - no tier, no validation, no monitoring.
- **As a gate on intensity.** Every model is in; materiality sets the tier and therefore the depth. This is the softer use and the one the frameworks actually contemplate, since SR 26-2 says that for models deemed immaterial, "model risk management may consist of identifying those models and monitoring model performance and conditions under which the use of those models may become material" - note that even the immaterial ones are **identified** and **monitored**.

The distinction is worth stating plainly: SR 26-2's treatment of immaterial models still requires them to be on the list. A firm that uses its materiality threshold to keep models off the list has adopted the first use while citing the second. That is a measurable policy defect, and it is the first thing to look for when reviewing an MRM framework.

### 3.3 The shadow model problem

A shadow model is any model performing a function that the inventory says is performed by something else, or by nothing. Three species, in ascending order of invisibility:

- **The challenger that became the champion.** A model built to challenge an incumbent, run in parallel, never entered in the inventory because it was "just an analysis" - and then quietly adopted for a decision when it outperformed. The inventory still lists the incumbent. Both run.
- **The workaround.** A business unit that finds the central model too slow or too rigid builds its own version in a spreadsheet or a low-code tool, uses it for real decisions, and reports the central model's numbers upward. The inventory is accurate about what is reported and wrong about what is used.
- **The downstream copy.** A model's output is extracted, transformed and re-modelled in a reporting layer, and the reporting layer's transformation is itself a model (winsorising, scaling, a mapping table fitted to history). The transformation is nobody's model, because it is "reporting".

SR 26-2's aggregate-risk language is the hook that makes shadow models a supervisory concern rather than a housekeeping one: "Aggregate risk reflects interactions and dependencies among models; reliance on common assumptions, data, or methodologies; and any other factors that could adversely affect several models and their outputs simultaneously." A shadow model is, by definition, a dependency the aggregate view cannot see. Two models built on the same data by the same team, one listed and one not, are an undetected concentration.

PRA SS1/23 Principle 1.2(b) addresses the same risk structurally, requiring that even where lines of business keep their own inventories, "firms should maintain a firm-wide model inventory which would help to identify all direct and indirect model inter-dependencies in order to get a better understanding of aggregate model risk."

### 3.4 Who is empowered to say a thing is not a model, and what evidence must they produce

This is the governance question the whole guide turns on, and it is almost never asked explicitly in a policy. Ask it of any MRM framework and you will usually get one of four answers:

1. **"The model owner decides, in consultation with MRM."** Then the party with the strongest interest in exclusion holds the decision, and the consultation is advisory. This is the most common arrangement and the weakest.
2. **"The MRM function decides."** Better, but MRM is usually measured on the size and health of its own inventory, which creates a mild incentive in the same direction - a larger inventory is more work and more findings.
3. **"A model risk committee decides."** Better still, if the committee sees exclusions as a standing agenda item with the reasoning attached. Frequently the committee sees only inclusions, because exclusions never reach it.
4. **"Nobody decides; the definition is applied."** This is the answer that sounds most principled and is the least true. Somebody is applying it, and the application is a judgment.

A defensible arrangement has five properties, and they can be written into a policy in a page:

- **A named accountable role** for exclusion decisions, senior enough that the decision is visible - not the model owner, and not a delegate of the model owner.
- **A written record per exclusion**: what the thing is, what it decides, what data it uses, why no statistical/economic/financial theory underpins its design or use, and what would have to change for it to become a model.
- **A register of exclusions**, held alongside the inventory, reviewable as a population. An exclusion you cannot list is an exclusion you cannot audit.
- **A review trigger**, not just a review date: re-examine the exclusion when the thing's use changes, when its inputs change, when its materiality changes, or when the population around it changes.
- **An audit sampling right**, so that internal audit can test exclusions on the same basis as models. The question "show me ten things you decided were not models and defend the decision" is the single most productive question an auditor can ask of an MRM framework.

None of the instruments reviewed for this guide requires any of this. SR 26-2 requires nothing of the kind; PRA SS1/23 asks firms to "consider" applying aspects of the framework to material deterministic methods without specifying how the consideration is evidenced. So this is a design recommendation grounded in the structure of the problem, not a compliance obligation, and it is labelled as such in [Sec. 13](#13-the-claims-audit).

### 3.5 The list is the programme

The conclusion of this section is a reframing. A model risk programme is not best understood as a validation function with an inventory attached. It is an **inventory with a validation function attached**, and the validation function is the expensive, visible, inspectable part of a machine whose output is determined upstream.

Three consequences follow, and they run through the rest of the guide:

- **Investing in validation cannot fix a population problem.** A firm can double its validator headcount and improve nothing about a shadow model, because the shadow model is not in the queue. This is why [Sec. 12](#12-the-cymbal-bank-worked-example) is a story about a good validation function and a bad list.
- **The inventory's quality is measured by what is on it that nobody expected.** Row count, completeness of fields and validation currency are all measures of the list's *condition*. The measure that matters is whether the list contains things the firm did not intend to put there, which is a measure of its *reach*.
- **Every downstream control inherits the list's errors.** A tier inherits the inclusion decision. A validation inherits the tier. A monitoring plan inherits the validation. A committee pack inherits all of it. Error at the root is not diluted downstream; it is amplified, because each stage adds documentation that makes the whole edifice look more considered than it is.

The list is the programme. Everything after this section is about what the list does to the things on it.

---
## 4. Tiering: Where the Programme Is Quietly Negotiated

### 4.1 What tiering is for

Tiering exists because validation capacity is finite and models are not equally dangerous. The frameworks are unanimous on the principle and deliberately silent on the bands. SR 26-2 says the "nature and rigor of validation generally align with the model's approach, use, and materiality" and that "practices that are appropriate and effective for one banking organization may be inappropriate and ineffective for a banking organization with a different risk profile". PRA SS1/23 Principle 1.3 is the most explicit: "Risk-based model tiering should be used to prioritise validation activities and other risk controls through the model lifecycle", with materiality drawn from size-based measures and qualitative purpose factors, and complexity drawn from data quality, methodology, implementation integrity and frequency of use - and, "in particular with the use of newly advanced approaches or technologies", from the use of alternative and unstructured data and from "measures of a model's interpretability, explainability, transparency, and the potential for designer or data bias to be present".

That last clause is worth pausing on. The PRA is telling firms that unstructured data and opaque models should *raise* the tier. This is the opposite of what usually happens, and [Sec. 4.5](#45-the-observable-symptoms-of-a-negotiated-tier) explains why.

### 4.2 How the rating drives everything downstream

A tier is not a label; it is a multiplier on five separate obligations. A typical three-band scheme binds them roughly as follows, and the pattern is what matters rather than the specific values:

| Obligation | High tier | Medium tier | Low tier |
|---|---|---|---|
| Pre-use validation | Full independent validation, documented, signed before first use | Full or targeted validation, may be post-use with conditions | Light-touch review or none |
| Re-validation cadence | Annual, plus event-driven | 18-24 months, plus event-driven | On change only |
| Ongoing monitoring | Formal plan, defined metrics, monthly or quarterly reporting | Formal plan, quarterly or semi-annual | Periodic spot check |
| Committee visibility | Named in the model risk committee pack with findings | Summarised by exception | Not reported |
| Documentation | Full model package, reconstructable | Development document plus validation memo | Inventory row and owner confirmation |

The important property of this table is that **every column is a consequence of one cell**. Change the tier and five obligations change together, with no other decision required and no other record created. That is what makes tiering the highest-leverage and least-examined decision in the programme. A validation report examines whether a high-tier model met the high-tier standard. It does not examine whether the model should have been high tier.

### 4.3 Why tiering is where the programme is negotiated

Inclusion is a binary and it is argued once. A tier is a **continuous negotiation that recurs**, because:

- **Tier is set by people who feel the cost.** The model owner proposes the tier in the inventory request. The owner also bears the validation burden, the monitoring burden and the finding-remediation burden. The owner is therefore the party with the clearest view of what a tier costs and the least interest in a high one.
- **The evidence is qualitative at the margin.** Materiality has a quantitative component (exposure, customer count, book value) and a qualitative one (purpose, importance to decisions). Nobody argues about exposure; the exposure number is in a system. The argument is always about purpose, and purpose is a sentence written by the owner.
- **Complexity cuts both ways and gets used one way.** A complex model *should* be tiered up. In practice complexity is often used to tier *down*, on the reasoning that a complex model's behaviour is hard to characterise and therefore a full validation would not add much - which inverts the PRA's instruction that unstructured data and low interpretability raise the rating.
- **The bands are usually defined by example, not by rule.** A policy that says "high tier: models whose output materially affects capital, provisioning, pricing or customer outcomes" has defined nothing testable. A policy that says "high tier: any model whose output contributes to a figure reported externally, or whose output directly determines a customer outcome for more than N accounts" has defined something an auditor can test.

The negotiation is rarely visible as a negotiation. It appears in the minutes as "the committee approved the model inventory additions as presented", and in the inventory as a tier column with a value in it.

### 4.4 The failure mode: tiering down to reduce workload

The mechanism is simple and entirely rational at the individual level.

A validation function with fixed capacity and a growing population has one lever that does not require anyone to say no: move models down a band. Each move reduces the validation queue by a fraction of a person-year. Each move is defensible in isolation, because the materiality argument has a qualitative component and the qualitative component is a sentence. And each move is nearly invisible, because the only artefact is a changed value in a cell, and the previous value was not preserved in a way anyone looks at.

The aggregate effect is a programme that reports full validation coverage of its high tier while the high tier shrinks as a share of the population. Three things are true simultaneously and none of them is a lie: every high-tier model was validated; every validation was done properly; the population the programme actually covers deeply is smaller than it was last year.

There is a second, subtler version: **tiering by arithmetic rather than by consequence.** A firm sets a single exposure threshold - say, a portfolio value above which a model is high tier. Every model below it becomes medium. The model that decides which customers are escalated for financial-crime review has a tiny portfolio value and an enormous consequence, and it lands in medium. The threshold has replaced the judgment, and the judgment was the point.

### 4.5 The observable symptoms of a negotiated tier

Tiers are negotiated in language, so the symptoms are linguistic and structural. Seven that can be tested by reading a policy and an inventory together:

1. **The tier definitions are examples, not criteria.** "High tier models include PD, LGD, VaR and stress-testing models" - a list of model *types* rather than a test of *consequence*. Anything not on the list defaults downward.
2. **The qualitative factor has no required evidence.** The inventory has a "business importance: high/medium/low" field with no linked justification, no author, and no date.
3. **Tier changes are not versioned.** The inventory shows the current tier. Nothing shows what it was, when it changed, or who changed it. If tier history is not retained, tier cannot be audited.
4. **The tier distribution is stable while the population grows.** A population that doubles while the high-tier share stays flat is a signal, not a proof. It is worth asking which new models were assessed as low and why.
5. **Tier and validation findings are uncorrelated.** If low-tier models generate findings at the same rate as high-tier models when they are sampled, the tiering is not discriminating on risk.
6. **Newly advanced methods land in low tiers.** Generative, agentic and ML-based use cases are the ones the PRA says should be tiered up for opacity and unstructured data. If they arrive in the inventory at medium or low, the complexity factor is being applied backwards.
7. **Nobody can name the last time a tier was raised.** Downgrades happen quietly; upgrades require someone to volunteer more work. A programme with a long memory of downgrades and no memory of upgrades has answered the question.

PRA SS1/23 gives the auditor two direct hooks here, and they are the most useful tiering controls in any instrument reviewed for this guide. Principle 1.3(d) requires that "the firm-wide model tiering approach should be subject to periodic validation, or other objective and critical review by an informed party", covering "the accurate recording and maintenance of model tiering in the model inventory". Principle 1.3(e) requires that "individual model tier assignments... should be independently reassessed as part of the model validation and revalidation process". In other words: the tier is itself subject to challenge, by someone other than the person who set it, at the point of validation. That is the structural answer to the negotiation, and a firm that implements only 1.3(a) to (c) has implemented the table and skipped the check.

A tier assigned to reduce workload is not a documentation error. It is a decision to apply less of the programme to a thing, taken by someone with an interest in the outcome, recorded in a cell with no history, and examined by nobody. It is the second-order version of the problem in [Sec. 2](#2-what-counts-as-a-model-the-definitional-problem-and-seven-categories-that-fall-off-the-list): first you get on the list, then you get a cheap tier, and each step is individually reasonable.

---

## 5. Validation and Effective Challenge: The Five Domains

### 5.1 What a validation is for

Validation answers one question in five parts: **is this model sound, correctly built, and fit for the use it is being put to, and would we know if it stopped being any of those things?** The frameworks describe the parts slightly differently, and the difference is worth knowing before naming a canonical set.

- **SR 26-2** describes validation as evaluating "whether models perform as expected" and includes an assessment of "a model's reliability and its limitations", then sets out three components under the heading *Components of Model Validation*: **conceptual soundness**, **outcomes analysis**, and **ongoing model monitoring**.
- **PRA SS1/23** paragraph 2.10(ii) describes validation as "the set of activities intended to verify that models perform as expected" through three activities: "a review of the suitability and conceptual soundness of the model (independent review); verification of the integrity of implementation (process verification); ongoing testing to confirm that the model continues to perform as intended (model performance monitoring)".

Neither list is wrong and neither is complete for practical use. SR 26-2 folds implementation integrity into conceptual soundness and treats monitoring as a validation component; the PRA separates process verification and puts monitoring alongside validation as a lifecycle activity. A working programme needs both, plus the two things both frameworks imply but neither tabulates: whether the data is adequate for the purpose, and whether the model is being used the way it was validated.

This guide therefore names **five domains** and uses those five consistently for the rest of the document. The five are a synthesis, not a quotation, and [Sec. 13](#13-the-claims-audit) marks them as such.

### 5.2 The five domains

**Domain 1 - Conceptual soundness.** Is the theory right, and are the assumptions defensible for this use? Does the model's structure reflect a real relationship, or a convenient one? What are the key modelling choices, and were alternatives considered and rejected for reasons? SR 26-2's framing is that validating conceptual soundness "involves assessing and documenting model design (including key modeling choices, assumptions, qualitative judgments, and data selection)" and that "sound practice subjects modeling aspects to critical analysis by evaluating both the quality and extent of developmental evidence". It also concedes that the technique varies: "while evaluating theoretical construction may be important for some models, other assessments - such as interpretability measures or benchmarking to other models - may be more practical for other models." That concession is the crack through which generative models eventually fall; see [Sec. 9.3](#93-why-the-classical-method-does-not-transfer-component-by-component).

**Domain 2 - Data adequacy.** Is the data the model consumes fit for this purpose - complete, accurate, representative, lineage-clean, and available at the frequency the model needs? Did the development sample cover the population the model is applied to? Are the exclusions documented and do they bias the result? This domain is where BCBS 239 does its work in the background: the Principles for effective risk data aggregation and risk reporting (January 2013, current) are not a model-risk instrument, but they are the reason a validator can trace an input to a source system and back, and a validation that cannot do that has failed Domain 2 regardless of what the mathematics says.

**Domain 3 - Methodology and implementation integrity.** Does the deployed thing compute what the validated design says it computes? This is the PRA's "process verification" and it is the domain most often skipped because it is unglamorous. It covers: the specification-to-code trace, the treatment of missing values in production versus development, the treatment of outliers, the version of the library, the interface contracts (what happens when an input is null), the scoring schedule, and the change history. SR 26-2 folds this into conceptual soundness and describes validation as providing "insight into the reliability of a given model, based on its underlying assumptions, methods, data, and relevant theories" - the word *methods* carrying the implementation burden. The classic finding in this domain is drift between the development document and the deployed code, which no amount of theory review will catch.

**Domain 4 - Outcomes analysis.** Does the model's output match what actually happened? SR 26-2: "Outcomes analysis compares model outputs to corresponding real-world outcomes to assess model performance relative to model objectives and business use", and "can take many forms, including testing conducted during model development, reports or analysis performed as part of ongoing monitoring, or standalone activities such as back-testing or outlier analysis". One sentence in that section deserves to be quoted whenever someone argues that a model built on expert judgment needs no outcomes testing: "When a model's design relies substantially on expert judgment, quantitative outcomes analysis helps to evaluate the quality of that judgment." Expert judgment is not a substitute for outcomes analysis; it is the reason outcomes analysis is more necessary.

**Domain 5 - Use and use-test fit.** Is the model being used for the purpose it was validated for, on the population it was built for, by the process that was described? SR 26-2: "Using a model beyond its intended purpose introduces additional uncertainty and risk. When extending a model's use beyond its original application, sound practice involves considering additional analysis of the new usage and its limitations, along with review of existing controls to manage the resulting risk." PRA SS1/23's inventory requirement makes the same point structurally, requiring the inventory to capture "the intended use of the model with a comparison to its actual use, and the model operating boundaries under which model performance is expected to be acceptable". Domain 5 is the one that catches the model that was validated correctly and then quietly repurposed - the PD model used for pricing, the stress model used for limits, the fraud score used for onboarding.

### 5.3 Why "the validator disagrees" is not a finding

A validation report that concludes "the validator is not persuaded that the model is appropriate" is not a finding. It is an opinion with no address. Nothing can be remediated, nothing can be tracked to closure, and nothing can be tested by audit, because the report has not said what would have to change.

The five domains exist partly to fix this. **A finding is a statement that a named domain failed, with the evidence that shows it failed, and the change that would make it pass.** Written that way, every finding has an owner, a remediation, and a closure test. Four examples of the same underlying discomfort, written badly and then written as findings:

| Written as an opinion | Written as a finding |
|---|---|
| "The validator is uncomfortable with the model's stability." | "Domain 3 failed: the deployed scorecard uses linear interpolation on missing bureau attributes; the development document specifies mean imputation. A material share of the production population has at least one missing attribute. Remediation: align code to specification or re-validate the specification." |
| "The model's assumptions are questionable." | "Domain 1 failed: the model assumes a constant loss-given-default across the cycle. The development sample contains no downturn period. Remediation: either restrict use to non-downturn capital planning or add a downturn overlay with documented calibration." |
| "Data quality is a concern." | "Domain 2 failed: the exposure input is sourced from a manual adjustment file with no reconciliation to the general ledger. Lineage cannot be evidenced for the development sample. Remediation: establish reconciliation and re-run the development sample; suspend use for external reporting until closed." |
| "The model is being used outside its intended purpose." | "Domain 5 failed: the model was validated for origination decisions on the retail unsecured portfolio and is being applied to small-business lending, a population absent from the development sample. Remediation: restrict application or commission a use-extension validation." |

The right-hand column is not more rigorous because it is longer. It is more rigorous because it can be **wrong**, and a statement that can be wrong can be tested. The left-hand column cannot be tested and therefore cannot fail, which is precisely why it is popular.

### 5.4 What a validation report must contain

A validation report that satisfies an auditor is not necessarily one that satisfies Domain 1 through 5. The minimum contents, in the order that makes them checkable:

1. **Scope and independence statement** - what was validated, which version, which population, and who did it, with an explicit statement of the validator's reporting line and any prior involvement with the model.
2. **Model description as the validator understands it** - not copied from the development document, but written by the validator. Divergence between this section and the development document is itself a Domain 3 finding.
3. **Domain-by-domain assessment** - one section per domain, each with the evidence examined and a conclusion of pass, pass-with-conditions, or fail. A domain cannot be "not applicable" without a reason.
4. **Findings, each addressed to a domain**, with severity, owner, remediation and a closure test.
5. **Limitations of the validation itself** - what the validator could not examine and why. A report with no limitations section is a report that did not look.
6. **Overall opinion and conditions of use** - is the model fit for its stated use, on what conditions, and what would invalidate the opinion.
7. **Re-validation trigger** - which events require re-validation before the next scheduled cycle.

Items 5 and 7 are the two that distinguish a validation from an audit of a validation.

### 5.5 Independence, and why structure is not enough

The instruments are unusually direct here. PRA SS1/23 paragraph 2.14: "Validators should therefore not be part of any model development activities, nor have a stake in whether or not a model is approved." And on how to achieve it: "Ensuring model validators' impartiality can be achieved in various different ways, eg having separate reporting lines and separate incentive structures from the model developers, or an independent party could review the test results to support the accuracy of the validation."

SR 26-2 locates independence in the person rather than the org chart: effective challenge is "the critical analysis conducted by objective experts who evaluate model risk and effect appropriate changes throughout the model lifecycle", performed by individuals with "the appropriate expertise to conduct a critical and objective challenge, sufficient independence to maintain objectivity, as well as the organizational standing and influence to effect any change." And, notably, on structure: "The quality of validation process depends on the rigor and effectiveness of the review rather than on organizational structure of the banking organization's risk management function."

That last sentence is a deliberate relaxation compared with the older regime, and it should be read carefully rather than as permission. It says structure is not sufficient. It does not say structure is unnecessary. A validator who reports to the model owner, whose bonus depends on the model being approved, and who has "sufficient independence to maintain objectivity" in their own assessment is being asked to supply the one thing they cannot supply about themselves.

The three components of SR 26-2's definition of effective challenge are worth separating because firms usually have the first and lack the third:

- **Expertise** - can the challenger understand the model? Bought with hiring.
- **Independence** - is there a reason to be objective? Built with reporting lines and incentives.
- **Standing and influence to effect change** - can the challenger force the outcome? This is the rarest and the most important, and it is a function of committee rights, escalation routes and whether a validation "fail" actually stops a deployment. A validator with expertise and independence but no standing produces findings that are accepted and deferred.

Independence as an organisational puzzle - particularly where the second line both builds and approves - is the subject of [banking/ai_risk_governance_control_functions_guide.md](./ai_risk_governance_control_functions_guide.md) and is not re-argued here.

### 5.6 The standard-versus-finding distinction

The most common defect in mature validation functions is not a missed finding. It is a **standard presented as a finding**.

A standard is a statement of what the firm requires of all models: "all models must have a documented data lineage"; "all high-tier models must have an outcomes analysis at least annually". A finding is a statement that a specific model failed a specific standard, with evidence.

When a validation report lists standards as findings - "the model documentation does not meet the firm's documentation standard in the following respects" - three things go wrong:

1. **Remediation becomes cosmetic.** The fix is to add a section to a document, not to change the model. The finding closes and the underlying risk is untouched.
2. **Severity loses meaning.** A missing appendix and a broken implementation both appear as "documentation finding", and the committee learns to discount the category.
3. **The domain framework is bypassed.** If every finding is a documentation finding, Domains 1 to 5 are never tested, and the report is an audit of paperwork with a validation cover.

The test is simple: **can the finding be closed by editing a document?** If yes, it is either a documentation standard or a Domain 3 finding about the specification-to-code trace - and the two should not look the same in a report, because one is a housekeeping item and the other means the deployed model is not the validated model.

### 5.7 What validation cannot do

Two limits, stated plainly because [Sec. 12](#12-the-cymbal-bank-worked-example) depends on them.

- **Validation cannot examine a model it was not given.** The queue is the inventory. A perfect validation function applied to an incomplete list produces a perfect record of an incomplete population, and nothing in the record reveals the gap.
- **Validation cannot fix a tier.** A validation conducted to a low-tier standard is a low-tier validation regardless of the validator's ability. The standard was set upstream by the tier, and the tier was set by the negotiation in [Sec. 4](#4-tiering-where-the-programme-is-quietly-negotiated).

Both limits point the same way. Validation is the inspection of a population someone else defined. Which is why the costume metaphor is not a criticism of validators - it is a description of what they were hired to cover.

---

## 6. Ongoing Monitoring and Outcomes Analysis: The Part That Fails Silently

### 6.1 A validation is a snapshot

Validation produces a dated opinion: on this date, with this evidence, this model was sound, correctly implemented, and fit for this use. The opinion is true on the date it is signed and it decays from that moment, because the world the model describes keeps moving and the model does not.

Everything between one validation and the next is monitoring. SR 26-2 is clear that this is not optional garnish: "Ongoing model monitoring involves an evaluation of the extent to which a model is performing as expected given potential changes in products, exposures, activities, clients, data relevance, or market conditions. A model that no longer performs as expected may warrant overlays, adjustment, or redevelopment of the model depending on a banking organization's model risk management policy as it pertains to model deterioration." And: "An effective ongoing monitoring plan may also include regularly assessing any model limitations at the development stage and over time, along with procedures for responding to any issues that may occur, before and after a model is approved for use."

Monitoring is the only component of the programme that can detect a model whose *theory was right and whose world changed*. Conceptual soundness does not detect it; the theory is still correct. Implementation integrity does not detect it; the code still does what the specification says. Only outcomes - or a proxy for outcomes - reveal that the relationship the model encodes has stopped holding.

### 6.2 The four monitoring instruments, and what each one can and cannot see

**Benchmarking.** Run a challenger model on the same population and compare outputs. Cheap, fast, and it detects *divergence* rather than *error*: if both models are wrong in the same way, benchmarking shows nothing. Its real value is as a tripwire for implementation drift and for population shift, not as a test of truth.

**Backtesting.** Compare predicted to realised over a defined window. This is the strongest instrument and the most demanding, because it requires (i) an outcome that arrives with a lag, (ii) an outcome that is measured cleanly, and (iii) enough events to be statistically meaningful. A PD model backtests well because defaults arrive and are recorded. A VaR model backtests well because exceptions are countable - which is why the Basel traffic-light approach to backtesting exceptions is the archetype. A model that predicts a customer's lifetime value backtests badly, because the outcome is censored, contested and slow.

**Stability monitoring.** Track the distribution of inputs and outputs over time: population stability indices, characteristic-level drift, score distribution shift, the share of the population in each band. Stability does not tell you the model is wrong; it tells you the model is being applied to a population it was not built for, which is a Domain 5 problem surfacing as an early warning. It is the cheapest instrument and the most often run, and it is also the one most often run without a trigger attached - a chart that nobody has defined an action for.

**Outlier and exception analysis.** Examine the cases where the model's output is extreme or where it disagrees with a human decision, and ask why. This is where domain knowledge beats statistics, and it is the instrument most likely to catch the failure that no metric anticipates.

None of the four is sufficient. A monitoring plan built on stability alone will report a stable model right up to the point where the relationship collapses and the inputs have not moved - which is the worst case, because the model looks healthy and is wrong.

### 6.3 Trigger definitions: the difference between a dashboard and a control

A monitoring metric without a trigger is a number. A monitoring metric with a trigger is a control. The difference is a documented statement of the form: **if metric X crosses threshold Y for Z consecutive periods, then action A is taken by role R within N days, and the model's status changes to S.**

Four properties make triggers real, and each is commonly missing:

- **The threshold is pre-committed.** A threshold chosen after the metric moved is a rationalisation. It must be set at validation, recorded in the monitoring plan, and changed only through a documented change with a reason.
- **The action is specified and bounded.** "Escalate to the model risk committee" is not an action; it is a referral. "Suspend use for origination decisions, apply an overlay calibrated on the last four quarters, and commission a re-validation within 60 days" is an action.
- **The status changes.** A breach that does not change the model's status in the inventory means the inventory is lying about the model's condition. The status field is the interface between monitoring and governance, and it is the field most likely to be stale.
- **The trigger fires in practice.** A programme in which no trigger has fired in two years has either remarkably stable models or thresholds set where they cannot be hit. Both are worth investigating, and the second is more common.

### 6.4 Who reads them

The silent failure in monitoring is not usually the metric. It is the readership.

Three arrangements, in descending order of effectiveness:

1. **A named individual reads a defined report on a defined cadence and signs it.** The signature is the control. It creates a record that someone with a name looked at the numbers and formed a view, and it makes the "nobody noticed" defence unavailable.
2. **A committee receives an exception report.** This works only if the report is genuinely by exception - that is, if a clean report is a single line and a dirty report names the models. A committee that receives a 60-page pack every month reads none of it.
3. **A dashboard exists and is available.** This is the arrangement that looks like monitoring and is not. Availability is not readership, and a metric that no one is obliged to look at has no control properties at all.

SR 26-2 notes that "the frequency and scope of monitoring reports will depend on the nature of the model, the availability of new data or modeling approaches, and model materiality" - which is the framework declining to specify cadence and leaving it to the tier. That is consistent with everything in [Sec. 4](#4-tiering-where-the-programme-is-quietly-negotiated): the tier decides how often anyone looks.

### 6.5 Why this component fails silently

Validation failures are loud. A validation produces a document, a rating and a finding, and the finding has an owner and a date. If validation is not happening, the calendar shows it and the audit finds it.

Monitoring failures are silent for four structural reasons:

- **The absence of a report is not an event.** A validation that was not done leaves a gap in a schedule. A monitoring report that was not produced leaves nothing at all - no artefact, no overdue item, no exception. The control fails by not existing.
- **The model does not announce that it has drifted.** A model applied to a population it was not built for produces output that looks exactly like output. There is no error message. The failure surfaces as a business outcome that is slightly wrong, months later, and is attributed to the market.
- **Monitoring is the cheapest thing to cut.** When capacity is short, the choice is between validating a new model and running this month's monitoring. The new model has a deployment date and a sponsor. Monitoring has neither.
- **The metric can be technically green while the model is substantively wrong.** Stability in a stable population says nothing about the relationship between inputs and outcomes. A monitoring suite can pass every check while the model is failing, because the checks were designed to detect change in the inputs rather than error in the output.

This is why [Sec. 11](#11-the-failure-modes) treats "the outcomes analysis nobody ran" as a distinct failure mode with its own diagnostic, rather than as a subset of validation weakness. It is the failure that leaves the least trace.

---
## 7. The Lifecycle and the Committee

### 7.1 The six stages, and the decision each one makes

A model lifecycle is usually drawn as a loop with six stages. The stages are uncontroversial; what matters is that each one makes a decision, that the decision has a decider, and that the decider has something to read.

| Stage | The decision | The decider | What they must see |
|---|---|---|---|
| **Development** | What to build, on what data, with what assumptions | Model owner with the developer | A stated purpose, a population definition, and the alternatives considered |
| **Validation** | Is it sound, correctly built, fit for use | Validation function | The five domains, assessed, with findings |
| **Approval** | May it be used, under what conditions | Model risk committee or delegated approver | The validation opinion, the conditions of use, and the residual limitations |
| **Monitoring** | Is it still performing as validated | Model owner, with MRM oversight | Metrics against pre-committed triggers, and the status field |
| **Change** | Does this change require re-validation | MRM, on a defined materiality test | The change, its effect on the validated design, and the re-validation scope |
| **Decommission** | Is it retired, and is anything still depending on it | Model risk committee | The replacement, the migration evidence, and the residual-use check |

Two features of this table are worth stating because they are what makes it a lifecycle rather than a checklist. First, **approval is a separate decision from validation**. The validator says whether the model is sound; the approver says whether the firm will use it anyway, on what conditions. Conflating the two is how a "pass with conditions" becomes an unconditional deployment: the conditions were written by the validator and accepted by nobody.

Second, **change is a stage, not an event**. The question is never "was there a change" but "did the change alter anything the validation relied on". A recalibration on new data, a change of population, a change in the source system, a library upgrade, a change of use - each has a different answer, and the answer must be recorded before the change is deployed, not after.

### 7.2 Change control: the test nobody writes

Most frameworks say a material change requires re-validation and leave "material" undefined. The test that works is a short set of questions answered at the point of change and retained: does the change alter the model's outputs beyond a tolerance, the population it is applied to, the use it feeds, an input's source or transformation, the specification-to-code trace, or a documented assumption? Any yes defines a re-validation scope; all no is recorded as "no re-validation required" with the name of the decider. The reason to record it is that the commonest change-control failure is a series of individually immaterial changes that together constitute a new model - six library upgrades, a recalibration and a wider population are not six immaterial changes, they are a different model with the same identifier.

### 7.3 Why decommission is the step everyone skips

Decommissioning is the only lifecycle stage with no sponsor. Development has a business case. Validation has a queue and a team. Approval has a committee and a date. Monitoring has a report. Change has a release. Decommission has a person who wants to stop paying a licence, and a form.

Four mechanisms make skipping it the default:

- **Retirement is not an event in any system.** The model stops being used, but its scheduled jobs keep running, its outputs keep landing in a table, and something downstream keeps consuming them. Nobody decided to keep it; nobody decided to stop.
- **The re-validation clock keeps running, or stops silently.** If the model stays on the inventory as active, it accumulates overdue validations, which is noise. If it is quietly deleted from the inventory, its dependencies become invisible. Both are worse than a proper close.
- **The dependency is not mapped.** The inventory says what the model is, not what reads it. Without a dependency map, "can we retire this?" cannot be answered, so the question is not asked.
- **There is no residual-use check.** The model is retired from its primary use and remains in a secondary one - a report, a reconciliation, a legacy process - which nobody classifies as a use.

This is not a theoretical concern, and the instrument reviewed for this guide treats it as part of the inventory rather than as an afterthought. PRA SS1/23 Principle 1.2(a) requires firms to maintain "a complete and accurate set of information relevant to manage model risk for all of the models that are implemented for use, under development for implementation, **or decommissioned**." The footnote to that requirement explains why: "The rationale for decommissioning a model could help inform or improve future generations of model development or improvements or the decommissioned model may be used as a challenger model itself."

So the decommissioned model is not an ex-row. It is a row with a status and a reason, retained because the reason is evidence. A firm that deletes rows on retirement has destroyed the only record of why a model was retired, which is the record that would have shown whether it was retired for the right reason.

**A retired model that still runs is an unaudited model in production.** It has no tier, because it is not active. It has no validation, because it is retired. It has no monitoring, because the monitoring plan was closed with the model. And it is still producing numbers that something consumes. This is the purest form of the guide's thesis: the failure is not that the model was badly validated, it is that the model is no longer on the list while still being in the world.

### 7.4 What the committee actually sees

A model risk committee's effectiveness is determined almost entirely by what reaches it, and the filter is set by the tier. Three observations that hold across the frameworks reviewed:

- **The committee sees exceptions, and exceptions are defined by the tier.** A low-tier model's failure never reaches the committee because low-tier models are not reported. This is the tiering negotiation of [Sec. 4](#4-tiering-where-the-programme-is-quietly-negotiated) compounding: the model was tiered down, then excluded from reporting, and then fails invisibly.
- **The committee approves lists, not models.** A pack that presents 40 inventory additions for approval in a single line has not approved 40 models; it has approved a list. The substantive decision was made by whoever compiled the list.
- **The committee's most valuable standing item is the one it rarely has: exclusions and decommissions.** Inclusions are proposed by sponsors and arrive pre-argued. Exclusions and decommissions have no sponsor, and are therefore the items most likely to be wrong and least likely to be examined.

A committee that wants to test its own programme has one question available that requires no new data: *which models left the inventory in the last twelve months, and why?* The answer distinguishes a programme that retires models from one that forgets them.

---

## 8. The Model Package: Audit Evidence Versus Reconstruction Evidence

### 8.1 Two purposes, one folder

The model package is the documentation set attached to a model. It is asked to do two different jobs, and the jobs have different success criteria:

- **Audit evidence**: can I see that the required activities happened, in the required order, with the required sign-offs? This is answered by dates, names, versions, minutes and ratings. It is a question about the *process*.
- **Reconstruction evidence**: could a competent stranger, with no access to the original team, rebuild this model and get the same answers? This is answered by data definitions, specifications, parameter values, seeds, library versions and environment descriptions. It is a question about the *model*.

Most model packages are strong on the first and weak on the second, because the first is what gets inspected. An auditor samples for signatures; a stranger samples for sufficiency, and the stranger is not in the room.

SR 26-2's own description of documentation is modest and process-oriented: "Adequate documentation helps to support effective model risk management. For example, documentation can help maximize the likelihood of continuity of operations, including supporting the tracking of recommendations, responses, and exceptions; it can also be used to more effectively help manage any model remediation efforts." The word that carries the reconstruction burden is **continuity of operations** - documentation as the thing that lets the firm keep running a model when the people who built it leave. That is a reconstruction test in process language.

### 8.2 The reconstruction test

A useful and brutal test, applied to any model package: **could a new joiner, given the package and read access to the data warehouse, reproduce the model's output on a specified date to within a stated tolerance, without asking anyone a question?**

Every question they have to ask is a documentation defect, and the questions are remarkably consistent:

- Which exact dataset? (Not "the loan table" - which extract, as of which date, with which filters.)
- Which rows were excluded and why? (The development sample's exclusions are the single most under-documented element in most packages.)
- What was the default definition, and did it change mid-sample?
- Which library version, and did the algorithm's defaults change between versions?
- What were the random seeds, and was the split stratified?
- What was the final variable list and the coefficient values, as deployed rather than as estimated?
- What preprocessing is applied in production that was not applied in development?

A package that answers all seven is a reconstruction package. A package that answers the first three and asserts the rest is an audit package, and the difference will not show up in a completeness checklist, because the checklist was written against the audit purpose.

### 8.3 The five components and what each must carry

Extending the documentation list that [banking/risk_management_models_guide.md](./risk_management_models_guide.md) Sec. 9.3 sets out, with the reconstruction requirement made explicit:

1. **Purpose and use statement** - what decision the output informs, on what population, with what operating boundaries. Must state the *actual* use and compare it to the intended use, because Domain 5 of [Sec. 5](#5-validation-and-effective-challenge-the-five-domains) tests exactly that gap.
2. **Development document** - methodology and its rationale, alternatives considered and rejected, variable selection, parameter estimates, in-sample and out-of-sample performance, stated limitations. Reconstruction requirement: enough to re-estimate, not just enough to understand.
3. **Data appendix** - source systems, extract logic, sample window, exclusions with reasons, the default or event definition and its history, lineage to the warehouse, and the versioned dataset identifier. Reconstruction requirement: the sample must be reproducible from the appendix alone.
4. **Implementation specification** - scoring equations, interface contracts for nulls and out-of-range inputs, calculation schedule, dependency versions, and the change log. Reconstruction requirement: the deployed artefact must be identifiable by version and its behaviour specified independently of its code.
5. **Validation report and monitoring plan** - the five-domain assessment with findings and closure tests; the monitoring metrics with pre-committed triggers and named readers. Reconstruction requirement: the package must show what was tested and what would count as failure.

A sixth component belongs in the package and is usually missing: **the retirement record**. Why the model was retired, what replaced it, and what was verified about residual dependencies. It is the item that makes the inventory's decommissioned rows meaningful, and its absence is why firms cannot answer the committee question in [Sec. 7.4](#74-what-the-committee-actually-sees).

---

## 9. MRM for AI and Generative Models: The Current Section

### 9.1 The fact to start from

On 17 April 2026 the Board of Governors, with the OCC and the FDIC, issued SR 26-2, *Revised Guidance on Model Risk Management*, superseding SR 11-7 (4 April 2011) and SR 21-8 (9 April 2021). The guidance's scope section defines a model, excludes simple arithmetic and deterministic rule-based software, and then - in a footnote rather than in the body - addresses generative and agentic AI. Footnote 3 reads, in full:

> Generative AI and agentic AI models are novel and rapidly evolving. As such, they are not within the scope of this guidance. Nonetheless, a banking organization's risk management and governance practices should guide the determination of appropriate governance and controls for any tools, processes, or systems not covered in this document. However, the principles described in this guidance apply to traditional statistical and quantitative models and non-generative, non-agentic AI models.

That is the whole of the treatment. One footnote, three sentences, and a scope boundary that removes the fastest-growing category of model from the discipline's governing document.

This section is not an argument that the agencies were wrong. There is a defensible supervisory reason for the exclusion: the guidance's method is validation, validation assumes a specified model with estimable parameters and comparable outcomes, and generative models have none of those properties in the required form. Writing a method that does not fit into the guidance would have produced guidance that does not work. The agencies made the honest choice.

But the consequence at the firm is not honest, and that is the subject of this section. When the instrument that defines the discipline writes a category out, the category acquires a legitimate-sounding reason to be absent from the inventory. And the category is precisely the one where absence is most dangerous, because these systems are being deployed into customer-facing and decision-adjacent processes at a rate that no inventory can absorb by adding rows at the margin.

### 9.2 What the footnote does and does not do

Four readings, three of them wrong.

- **It excludes generative and agentic AI models from the guidance.** Correct, and it is all the footnote says on its face.
- **It excludes them from model risk management as a discipline.** Wrong. The footnote says the guidance does not cover them. The risk does not evaporate because the guidance declined it, and the second sentence says so explicitly: a banking organisation's "risk management and governance practices should guide the determination of appropriate governance and controls for any tools, processes, or systems not covered in this document." That is an instruction to govern, addressed to the firm, with the method left to the firm.
- **It excludes non-generative AI.** Wrong, and the third sentence is explicit: "the principles described in this guidance apply to traditional statistical and quantitative models and **non-generative, non-agentic AI models**." A gradient-boosted credit model, a neural network fraud score, an ML-based AML segmentation - all in scope. A firm that reads "AI is out of scope" has misread a sentence that goes out of its way to say the opposite.
- **It is a temporary carve-out pending further guidance.** Unknown. Nothing in the text says so, and nothing reviewed for this guide indicates a successor. The safe reading is that the exclusion is the current position and will remain until it is replaced.

The practical effect of the footnote, in firms, is a sorting question that lands on the inventory team: **is this thing generative or agentic?** If yes, the guidance does not apply, and the firm's own "risk management and governance practices" govern - which, in the absence of a documented method, means whatever the use-case approval process happens to do. If no, the full apparatus applies. The sorting question is now the most consequential classification decision in the programme, and it is being made by people who have read three sentences.

### 9.3 Why the classical method does not transfer, component by component

The five domains of [Sec. 5](#5-validation-and-effective-challenge-the-five-domains) were not designed for models whose reasoning is unspecified. Taken one at a time:

| Domain | What it assumes | Why it fails for a generative model |
|---|---|---|
| **1. Conceptual soundness** | That there is a specified concept to be sound: a model form, chosen assumptions, an argued rationale. | The reasoning is not specified. There is no model form to critique, no assumption list to challenge and no theoretical construction to evaluate. SR 26-2 itself concedes the technique varies and that "interpretability measures or benchmarking to other models" may be more practical - which is an admission that for some models the domain reduces to comparison, not soundness. |
| **2. Data adequacy** | A development sample that is defined, bounded and reproducible. | The training corpus is unknown to the deployer, of unknown provenance, of unknown licensing status, and not reproducible even by the developer at a later date. The deployer's "data" is the retrieval corpus and the prompt, which is a different population from the one that shaped the model's behaviour. |
| **3. Methodology and implementation integrity** | A specification-to-code trace: the validated design is implemented, and the implementation can be checked against it. | There is no specification to trace to. Non-determinism means the same input does not produce the same output, so "the implementation matches the design" has no observable meaning. Sampling settings, context assembly and model version all change the output without any code change. |
| **4. Outcomes analysis** | An outcome that is comparable to the output: a predicted default against an observed default, a predicted loss against a realised loss. | The output is not a number. It is text, a classification, a recommendation, a summary. Comparing it to "the corresponding real-world outcome" requires a judgment of quality, which requires a rater, which reintroduces the subjectivity the domain was designed to remove. It is expensive in a way numeric backtesting is not, and it is the first thing cut. |
| **5. Use and use-test fit** | A validated use, with operating boundaries, against which actual use can be compared. | The use is open-ended by construction. A general-purpose endpoint can be pointed at any task, and the boundary that would define misuse is not a data range but a semantic one - which nobody has specified, because the use cases are discovered by users rather than designed by developers. |

Five domains, five failures, and the failures are not of degree. They are failures of the assumption that makes each domain operable.

### 9.4 What replaces each component

If the classical components do not transfer, a firm still has to govern the thing. The replacements below are what the properties of these systems actually permit. They are **not** a framework, they are **not** required by any instrument reviewed here, and they are marked as inference in [Sec. 13](#13-the-claims-audit). They are the shape a method takes when the object is a behaviour rather than a specification.

**For Domain 1 (conceptual soundness), replacement: purpose specification and boundary declaration.** You cannot validate the reasoning, so you specify the job and the limits. What task, for which population, with what inputs permitted, with what outputs acceptable, and what is expressly out of bounds. The artefact is a written use specification that a reviewer can hold the system to, and it is the closest thing to conceptual soundness available: not "is the theory right" but "is the scope of permitted behaviour defined and defensible".

**For Domain 2 (data adequacy), replacement: corpus governance and provenance.** What documents the retrieval layer may draw on, who owns each source, how freshness is maintained, how access is controlled, and what happens when a source is withdrawn. Adequacy becomes a question about the corpus rather than about a training sample, and lineage becomes a question about document provenance rather than about extract logic.

**For Domain 3 (implementation integrity), replacement: version pinning plus behavioural regression suites.** Since non-determinism defeats output comparison, control moves to the inputs of behaviour: the pinned model version, the pinned prompt template, the pinned retrieval configuration, the pinned guardrail set. Then a fixed evaluation suite, run on every change, comparing against a stored baseline distribution rather than an exact prior answer. This is the operational form of what [technology/ai_llm/llm_evaluation_vs_validation_guide.md](../technology/ai_llm/llm_evaluation_vs_validation_guide.md) covers in depth; this guide takes only the MRM consequence, which is that **the change control record replaces the specification-to-code trace**.

**For Domain 4 (outcomes analysis), replacement: sampled quality review with a defined rubric, plus task-specific ground truth where it exists.** Where the output can be scored against a fact - did the summary contain the correct figure, did the classification match the adjudicated case - the review is an outcome analysis in the classical sense and should be run as one. Where it cannot, the substitute is structured human review against a published rubric, with inter-rater agreement reported, on a defined sample, at a defined cadence. It is weaker than a backtest, it is much more expensive per observation, and it is the only available instrument. A programme that skips it because it is expensive has decided to have no Domain 4 at all.

**For Domain 5 (use fit), replacement: invocation monitoring.** Log the actual uses, sample them, and classify them against the use specification. Misuse of a generative endpoint is not a matter of a population drifting out of range; it is a matter of someone asking it to do something the specification did not contemplate. The only way to see that is to read the traffic.

Two properties of this replacement set deserve emphasis. First, **every replacement is a control on the inputs to behaviour rather than on the outputs of behaviour**, because the outputs are not stable enough to control. Second, **every replacement is weaker than what it replaces**, in the specific sense that it detects less. A firm should know it is buying less assurance, not equivalent assurance by another route.

### 9.5 The foundation model as vendor dependency whose version changes without your consent

SR 26-2's vendor section anticipated the shape of this problem before generative models existed: "because certain components may be proprietary, banking organizations may not receive from the vendor the underlying code, data, or methodology that they would have if a model were developed internally. Nevertheless, the principles of model risk management remain applicable." It then requires understanding of "the vendor model, including its conceptual soundness, design, development data, and performance" and "ongoing monitoring and outcome analysis to assess whether vendor models are accurate, remain fit for purpose, and continue to be reliable."

For a licensed credit engine, that is demanding but tractable: the vendor discloses a specification under NDA, the model version changes on a release schedule the firm controls, and the firm re-validates on upgrade.

For a hosted foundation model, three of those assumptions break:

- **The conceptual soundness is not disclosable**, not because the vendor refuses but because it does not exist in the form the question presumes. There is no specification document to hand over.
- **The version changes without the firm's consent.** A hosted endpoint is updated on the provider's schedule. The model behind the same API name can change between calls a month apart, and the change may be announced as a minor revision or not announced at all. The firm's validated configuration was, in a precise sense, a model that no longer exists.
- **The performance envelope changes with the version**, so a monitoring baseline established against version N is not a baseline for version N+1. Every version change is a re-validation event that the firm did not schedule and may not detect.

The MRM consequence is a control that has to be built deliberately: **a version register maintained outside the vendor's release notes**, populated by testing a fixed probe set against the endpoint on a schedule, so that a silent change is detected by its effect rather than by an announcement. That is a monitoring control in the sense of [Sec. 6](#6-ongoing-monitoring-and-outcomes-analysis-the-part-that-fails-silently), pointed at the vendor rather than at the model.

### 9.6 "The model is a hosted LLM" is not a model description

An inventory row for a generative use case that reads `Model: GPT-class hosted endpoint, v4` has recorded a product, not a model. The row does not say what the system does, what it decides, what it reads, what it may not do, who is accountable, or how anyone would know it had failed.

A description that satisfies the purpose of an inventory row has to carry, at minimum:

1. **The task** - what function the system performs in the process, and what decision or action its output informs or triggers.
2. **The assembly** - the endpoint plus the prompt template plus the retrieval corpus plus the guardrails plus the human step. The endpoint is one component of a system, and the system is what has the behaviour. This is the single most important correction: the thing to be governed is the assembly.
3. **The permitted scope** - inputs, populations, tasks, and the declared out-of-bounds.
4. **The accountability** - who owns the assembly, who approves its use, who reads its monitoring.
5. **The failure definition** - what would count as this system failing, expressed concretely enough to be monitored.
6. **The dependencies** - endpoint version, prompt version, corpus version, guardrail version, and the register that tracks changes to each.

An inventory row with those six fields is governable. A row with the product name is a placeholder that makes the population look complete, which is worse than an absent row, because an absent row is at least honestly absent.

### 9.7 What firms are doing instead, as documented practice and inference

Nothing in this subsection is required by any instrument reviewed for this guide. Some of it is documented practice - arrangements described in published material; the rest is inference from the structure of the problem. The distinction is marked in [Sec. 13](#13-the-claims-audit) and the reader should treat the whole subsection as "what is being tried", not "what is expected".

- **Inventory extension.** Extending the model inventory's schema so that a generative use case can be a row: adding fields for assembly components, endpoint version, prompt version and corpus, and adding a "generative" model class. This is the most common response and the most conservative, because it keeps one population and one governance route. Its weakness is that the classical lifecycle does not fit the row, so the row sits in the inventory with stages that cannot be completed.
- **A parallel AI register.** Recording generative systems in the AI risk register instead, on the argument that its unit of analysis (the use case) matches the object (an assembly), leaving the model inventory for models. This is coherent, and it is the boundary that [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) Sec. 2 argues for. Its weakness is that two registers mean two populations, and a system can fall between them - which is the shadow-model problem of [Sec. 3.3](#33-the-shadow-model-problem) reproduced at the level of registers.
- **Pre-deployment assurance.** A gate before go-live that examines the assembly against a use specification, runs an evaluation suite, tests guardrails with adversarial inputs, and records the residual risks accepted. This substitutes for validation in the sense that it is a pre-use examination with a documented conclusion, and it is the arrangement closest in spirit to what the frameworks ask of classical models. It is not validation, because it produces a point-in-time judgement about a system that will change underneath it.
- **Continuous monitoring of behaviour.** Logging invocations, sampling outputs, tracking refusal rates, escalation rates, override rates and user-reported errors, and treating a shift in any of them as a trigger. This is the Domain 5 replacement of [Sec. 9.4](#94-what-replaces-each-component) run as a standing control, and it is the only one of the four that can detect a silent model version change.

The honest characterisation of this list is that it is a set of arrangements, not a framework, and that different firms have landed on different combinations for reasons of history and organisational structure rather than because one is superior. That is not a criticism of the firms. It is what happens when the governing instrument declines the subject and leaves the method to the governed.

### 9.8 The honest position

The position this section defends, stated so it can be disagreed with:

1. **The classical method does not transfer to generative models**, component by component, for the reasons in [Sec. 9.3](#93-why-the-classical-method-does-not-transfer-component-by-component). This is not a gap in firms' implementation; it is a property of the object.
2. **The governing US instrument says so**, in footnote 3, and then instructs firms to govern anyway through their own "risk management and governance practices". The instruction is real and the method is absent.
3. **The replacements available are weaker than what they replace**, and a firm should account for that rather than describe a behavioural regression suite as though it were a validation.
4. **The dangerous response is not a bad method; it is an empty inventory.** A use case left off the list because the framework could not accommodate it has no tier, no assurance, no monitoring and no owner, and it is in production. That is strictly worse than a use case on the list with an imperfect method attached.
5. **Therefore the MRM question for generative AI is an inventory question first.** Not "how do we validate it" but "is it on the list, with an owner, a scope and a failure definition". Everything else can be built incrementally. The row cannot.

That is the thesis's second half, arriving at the regulator before it arrives at the firm: when the method does not apply, the temptation is to leave the thing off the list rather than admit the method does not apply. The footnote is the regulator declining the method. The empty inventory row is the firm declining the population. Both are comprehensible; together they produce a governed-looking programme with an ungoverned subject.

---
## 10. Regulatory Expectations: What Is Actually Issued

### 10.1 The instrument map

Everything in this section was opened at source on 2026-12-13 unless marked otherwise. Where a source could not be opened, the row says so and [Sec. 14](#14-what-could-not-be-verified) records it. The last column is the one this guide cares about: what each instrument does about the **inventory**, and what it does about AI.

| Instrument | Issuer | Date | Status | On inventory | On AI |
|---|---|---|---|---|---|
| **SR 26-2**, Revised Guidance on Model Risk Management | Federal Reserve Board with OCC and FDIC | 17 April 2026 | Current; supersedes SR 11-7 and SR 21-8 | Describes a comprehensive inventory as "common industry practice", with "sufficient information to understand model risks" | Generative and agentic AI expressly outside scope (footnote 3); non-generative, non-agentic AI in scope |
| **SR 11-7**, Guidance on Model Risk Management | Federal Reserve Board with OCC | 4 April 2011 | Superseded 17 April 2026; letter page 404, text not read for this guide | Not characterised here - see [Sec. 10.2](#102-the-united-states-the-line-from-sr-11-7-to-sr-26-2) | Pre-dates the question |
| **SR 21-8**, Interagency statement on MRM for BSA/AML systems | Federal Reserve Board with OCC and FDIC | 9 April 2021 | Superseded 17 April 2026 | Applied MRM to BSA/AML systems (per its title in SR 26-2) | Pre-dates the generative question |
| **OCC 2011-12** | OCC | 2011 | Companion bulletin to SR 11-7 per the repository's other guides; page not opened (404) | Not verified at source | Pre-dates the question |
| **PRA SS1/23**, Model risk management principles for banks | Prudential Regulation Authority (UK) | May 2023, published as part of PS6/23; effective 17 May 2024 | Current | Principle 1 requires a definition, an inventory (including decommissioned models) and risk-based tiering | Silent; but its definition admits qualitative output and its complexity factors include unstructured data and interpretability |
| **BCBS 239**, Principles for effective risk data aggregation and risk reporting | Basel Committee on Banking Supervision | 9 January 2013 | Current | Not a model instrument; supplies the data-lineage substrate validation depends on | Silent |
| **Regulation (EU) 2024/1689** (AI Act) | European Union | In force 1 August 2024, phased | Current | Not a model inventory instrument | Regulates AI **systems** by risk tier, not models as such |
| **EBA model-risk guidance** | European Banking Authority | - | **None found** | - | - |
| **MAS model risk issuance** | Monetary Authority of Singapore | - | **Not established** - site unreachable | - | - |

### 10.2 The United States: the line from SR 11-7 to SR 26-2

SR 11-7 was issued on 4 April 2011 and is named in SR 26-2's supersession note as *Guidance on Model Risk Management*, issued by the Board with the OCC. **Its text was not read for this guide** - the letter page returns 404 - so nothing here characterises what it said. What can be said about the lineage is what SR 26-2 itself says: that the 2026 revision "reflects supervisory experience and industry feedback accumulated over the past fifteen years, as well as significant advancements in modeling practices". The fifteen years, the accumulated experience and the superseded letter are all SR 26-2's own account of its predecessor, and that is the whole of the lineage claim this guide makes.

SR 26-2 is worth reading closely on three points, because each is a change in emphasis rather than a change in substance, and the emphasis is where a programme can drift.

**(i) The model definition, and the exclusion.** As quoted in [Sec. 2.2](#22-the-sr-26-2-exclusion-read-closely): a "complex quantitative method, system, or approach that applies statistical, economic, or financial theories to process input data into quantitative estimates", excluding "simple arithmetic calculations, such as those found within spreadsheets, as well as deterministic rule-based processes and software where there are no statistical, economic, or financial theories underpinning their design or use."

**(ii) The inventory, described rather than required.** This is the most important sentence in the document for this guide's argument, and it is easy to read past:

> It is common industry practice for banking organizations to maintain a comprehensive set of information for models under development or in use to support effective model risk management. While the inventory may contain varying levels of information to reflect different levels of model complexity and a banking organization's overall level of model usage, an effective model inventory includes sufficient information to understand model risks, so as to support effective model risk management at the individual and aggregate levels.

Read the register: *common industry practice*, *may contain varying levels*, *sufficient information to understand model risks*. The inventory is described as something the industry does, with the content left to the firm's judgment about what "sufficient" means. That is consistent with the guidance's overall posture - "This guidance does not set forth enforceable standards or prescriptive requirements; accordingly, non-compliance with this guidance will not result in supervisory criticism against a banking organization" - and it is the opposite of a specification. A firm looking for a checklist of inventory fields will not find one, and a firm looking for permission to have a thin inventory will find that too.

**(iii) Effective challenge, defined by attributes.** "Effective challenge" refers to "the critical analysis conducted by objective experts who evaluate model risk and effect appropriate changes throughout the model lifecycle, from model development to ongoing monitoring", performed by individuals with "the appropriate expertise to conduct a critical and objective challenge, sufficient independence to maintain objectivity, as well as the organizational standing and influence to effect any change." Three attributes, and the third - standing and influence - is the one that is hardest to evidence and easiest to assert. See [Sec. 5.5](#55-independence-and-why-structure-is-not-enough).

Two further features belong in any summary. First, the guidance is explicitly **risk-based and proportionate**: "practices that are appropriate and effective for one banking organization may be inappropriate and ineffective for a banking organization with a different risk profile or that uses a model for a different purpose", and it is "expected to be most relevant to banking organizations with over $30 billion in total assets". Second, its **enforceability caveat is qualified**: although the guidance sets no enforceable standards, the footnote records that "supervisory action may result for any violations of law or unsafe or unsound practices stemming from insufficient management of model risk." The safe harbour is real but narrower than "not enforceable" sounds.

### 10.3 The United Kingdom: PRA SS1/23

SS1/23, *Model risk management principles for banks*, is a supervisory statement published in May 2023 as part of PS6/23 and effective **17 May 2024**. Its scope is narrower than SR 26-2's and its content is more prescriptive: it applies to "all regulated United Kingdom (UK)-incorporated banks, building societies and PRA-designated investment firms with internal model approval to calculate regulatory capital requirements", with an explicit note that firms without internal-model permission and third-country branches are out of scope but "may find the proposed principles useful".

Five principles, verified from the text:

1. **Model identification and model risk classification** - a definition that sets scope, a model inventory, and risk-based tiering.
2. **Governance** - board-approved MRM policy, model risk appetite, and an accountable senior manager (SMF) for the framework.
3. **Model development, implementation and use** - standards for design, implementation, selection and performance measurement.
4. **Independent model validation** - "ongoing, independent, and effective challenge to model development and use", with approval contingent on remediation being actioned.
5. **Model risk mitigants** - policies for post-model adjustments and their independent review.

Three features of SS1/23 matter more for this guide than the principles themselves.

**It names the spreadsheet.** Paragraph 2.2 brings "end-user computing (EUCs) applications and calculators" within "quantitative methods" in scope. This is the only instrument reviewed here that says out loud that the analyst's workbook is in the population, and it is the strongest available support for category (a) of [Sec. 2.3](#23-seven-categories-that-fall-off-the-list).

**It admits qualitative output.** The definition in Principle 1.1(a) includes "output that are quantitative or qualitative", which makes the definition usable for models whose output is a classification or a decision rather than an estimate. This is a materially wider net than SR 26-2's "quantitative estimates", and it is the reason [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section) says the frameworks are national in detail.

**It treats the deterministic exclusion as a gap to be closed by judgment.** Principle 1.1(b) and (c), quoted in [Sec. 2.4](#24-why-the-exclusion-is-exactly-what-lets-c-and-d-escape), ask firms to consider applying the framework to material deterministic methods and to keep them under "sound and clearly documented management controls".

On AI, SS1/23 is silent - it pre-dates the generative wave and does not address it. But its complexity factors are the most AI-ready text in any instrument reviewed: "measures of a model's interpretability, explainability, transparency, and the potential for designer or data bias" plus "the use of alternative and unstructured data" are expressly tier-raising considerations.

### 10.4 MAS: the flag that stays open

The Sec. 9.1 flag in [banking/risk_management_models_guide.md](./risk_management_models_guide.md) reads `[verify: specific MAS issuance]` against a row asserting that MAS "applies international MRM expectations via supervision". This guide attempted to resolve it and **could not**.

What was attempted, on 2026-12-13:

- `https://www.mas.gov.sg/regulation/guidelines` - returned a service-unavailable interstitial with an error identifier, not a page.
- `https://www.mas.gov.sg/regulation/notices/notice-637` (the internal-ratings-based approaches notice) - same interstitial.
- `https://www.mas.gov.sg/-/media/mas/notices/pdf/notice-637.pdf` - same interstitial.
- `https://www.mas.gov.sg` (the domain root) - same interstitial.

That is four attempts across two path patterns and a direct PDF, all returning the same wall. This is a **retrieval limitation of this pass, not evidence that MAS has issued nothing**. The distinction matters and is stated plainly in [Sec. 14](#14-what-could-not-be-verified).

What this guide therefore does **not** claim: that MAS has no model risk guidance; that MAS has guidance and it is Notice 637; that MAS handles model risk through ICAAP; that MAS applies SR 11-7 by reference; or anything else about MAS's position. **No MAS document was read, so no MAS position is attributed.** The flag is resolved only to the extent of being correctly re-labelled: it is not "verify: specific MAS issuance", it is "unverified - source unreachable, see Sec. 14".

A reader with access to the MAS site can close this in ten minutes. The question to ask is narrow and answerable: *is there a standalone MAS issuance on model risk management, or is model risk handled inside the capital-adequacy notices and ICAAP supervisory expectations?* Either answer resolves the flag. This guide does not have either.

### 10.5 The EU AI Act regulates systems, not models

Regulation (EU) 2024/1689, the AI Act, is the only binding legal instrument in this map, and the only one whose unit of analysis is not the model. Its risk-based structure classifies **AI systems** by the risk they pose in use - four levels, per the Commission's own description of the framework - and attaches obligations to providers and deployers of those systems.

The distinction matters for MRM in three ways, and each is a reason not to treat the AI Act as a model risk instrument:

- **A model is not a system.** A general-purpose model placed on the market is regulated as such under the Act's separate provisions for general-purpose AI models, but the credit-scoring system built on top of it is regulated as a system, and the obligations attach to the system's use. A firm's model inventory is organised by model. Its AI Act compliance is organised by system. The mapping between the two is not one-to-one, and the Act does not supply it.
- **The Act's obligations are about conformity, not about validation.** Risk management, technical documentation, logging, transparency, human oversight and accuracy are required of high-risk systems, and a firm can satisfy them without conducting anything a validator would recognise as validation. Conversely, a firm with an excellent validation programme may be non-compliant, because the Act asks different questions.
- **The Act does not resolve the generative exclusion.** A generative system can be a high-risk system under the Act and simultaneously outside the scope of SR 26-2. Both can be true, and a firm operating in both jurisdictions has to hold both facts at once.

This guide takes only that narrow point. The instrument landscape, and the Act's obligations in detail, are owned by [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md). Article-level text was not read for this guide; the position here rests on the Commission's framework description, and [Sec. 14](#14-what-could-not-be-verified) records that limitation.

### 10.6 The EBA: nothing found

No EBA guidance specific to model risk management was located during this pass. The EBA site was reachable - its homepage was opened - but its search function returned a CAPTCHA challenge, so no search could be completed, and no EBA publication on model risk management was identified or read.

This is recorded as **nothing found**, which is not the same as **nothing exists**. [Sec. 14](#14-what-could-not-be-verified) states it that way.

### 10.7 What the map shows

Read as a set, the instruments support three conclusions and no more.

1. **The inventory is universal in principle and unspecified in practice.** Every framework that addresses model risk requires a population to be identified. None specifies what a sufficient inventory contains, and the most recent US guidance describes the inventory as industry practice rather than as a requirement. The single most important control in the discipline is the least specified.
2. **The frameworks are national in detail.** They differ on whether the output must be quantitative, whether the inventory is a requirement or an observed practice, whether collection is pre-use, whether tiering is itself validated, and whether the deterministic exclusion is a boundary or a gap. A firm operating across jurisdictions is reconciling these differences, not applying one standard.
3. **AI has outrun all of them.** The most recent US guidance excludes generative and agentic AI from scope. The UK statement is silent and pre-dates the wave. The EU instrument regulates systems rather than models. No instrument reviewed here tells a firm how to validate a model whose reasoning is not specified, and the only instruction the firm receives is to govern it through its own practices.

That is the honest regulatory picture, and it is not a picture of best practice available to be copied. It is a picture of a discipline whose governing documents have, so far, declined its hardest current subject.

---

## 11. The Failure Modes

Seven modes, each named, with the mechanism that produces it and the diagnostic that would have caught it. They are ordered by how early in the lifecycle the failure is introduced, which is also roughly the order of how invisible they are to a validation programme.

### 11.1 The shadow model never inventoried

**Mechanism.** A model is built outside the inventory process - in a spreadsheet, a low-code tool, a reporting layer, or a vendor procurement - and used for real decisions. It is never classified, so it has no tier, no validation, no monitoring and no owner. It is not a governance failure in the sense of a control being bypassed; it is a failure of the population, which means no control was ever pointed at it. The seven categories of [Sec. 2.3](#23-seven-categories-that-fall-off-the-list) are the taxonomy of how this happens.

**Diagnostic.** Reconcile the inventory against an independent population. The three reconciliations that work: (i) the procurement and licence register against the inventory, which catches vendor black boxes; (ii) the data-access log against the inventory, which catches anything consuming warehouse data that is not a listed model; (iii) a business-unit walkthrough asking "what do you use to decide this?" and writing down every answer, including the workbook. A reconciliation that only compares the inventory against itself finds nothing.

### 11.2 The tier assigned to reduce workload

**Mechanism.** A model is classified into a band that under-states its materiality, because the qualitative component is a sentence written by the party who bears the cost of a higher tier, and because the tier history is not retained. The downstream effect is five obligations reduced at once, invisibly, with no finding and no exception. [Sec. 4.4](#44-the-failure-mode-tiering-down-to-reduce-workload) sets out the mechanism; the failure is a decision, not an error.

**Diagnostic.** Two tests. First, **tier history**: if the inventory cannot show what each model's tier was twelve months ago, tier cannot be audited and the failure is undetectable by construction. Second, **independent reassessment**: PRA SS1/23 Principle 1.3(e) requires individual tier assignments to be "independently reassessed as part of the model validation and revalidation process". A validation that accepts the stated tier without reassessing it has skipped the only structural check on the negotiation.

### 11.3 The validation that produced a document rather than a finding

**Mechanism.** Validation is performed, reported and filed, and the report contains no finding addressed to a domain. It contains observations, areas for improvement, documentation gaps and a favourable conclusion. The model is unchanged, the risk is unchanged, and the file is complete. The mechanism is usually incentive: a validator whose findings are contested spends the next quarter defending them, and a validator whose findings are documentation-shaped is left alone. The degeneracy is gradual and each individual report is defensible.

**Diagnostic.** Count findings by domain over a rolling twelve months. A portfolio of validations with zero Domain 1 findings and zero Domain 4 findings, and a distribution concentrated in documentation, is a programme that has stopped testing the model. The second diagnostic is the closure test of [Sec. 5.6](#56-the-standard-versus-finding-distinction): if every finding could be closed by editing a document, the validation examined paperwork. A third: ask a validator to name the last model they failed. A programme with no failures is not a programme with no problems.

### 11.4 The outcomes analysis nobody ran

**Mechanism.** The monitoring plan specifies outcomes analysis. The data to run it is not assembled, because assembling it requires a join across systems that no one owns. The quarterly report is produced with the outcomes section marked "data pending". The model is revalidated annually on conceptual soundness and implementation, the outcomes section is again marked pending, and the report is signed. Three cycles later the model has never been compared to reality and every document in the file says it is monitored. This is the failure of [Sec. 6.5](#65-why-this-component-fails-silently), and it is the one that leaves the least trace, because the control fails by not producing an artefact at all.

**Diagnostic.** For a sample of models, ask for the *last actual outcomes analysis artefact* - not the monitoring plan, not the report template, the completed analysis with numbers in it and a date. Then check the date against the plan. The diagnostic that catches it earlier is a data-readiness test at validation: if the outcome variable cannot be joined to the model output on a stated cadence, the monitoring plan is unfundable and should be a finding at approval, not a "pending" forever after.

### 11.5 The decommission that never happened

**Mechanism.** A model is retired from its primary use. The row is either deleted from the inventory or left as active. Its scheduled jobs keep running; its output table keeps being populated; a downstream report keeps reading it. Because it is retired, it has no tier, no validation and no monitoring. Because it still runs, its output still informs decisions. **A retired model that still runs is an unaudited model in production.** [Sec. 7.3](#73-why-decommission-is-the-step-everyone-skips) sets out why every incentive favours skipping the step.

**Diagnostic.** Two. First, a **residual-use check** at retirement: enumerate every consumer of the model's output, confirm each has been migrated or switched off, and record the confirmation. Second, an **orphan sweep**: list every scheduled job and every populated output table, and match them against active inventory rows. Anything running that is not on the active list is either a shadow model or a zombie, and the two are equally unaudited. PRA SS1/23's requirement that the inventory cover "decommissioned" models is the structural version of this control - the row is retained with a status, not deleted.

### 11.6 The generative use case declared out of scope

**Mechanism.** A generative or agentic use case is proposed. Someone reads SR 26-2 footnote 3, correctly concludes that the guidance does not apply, and records the use case as out of scope for model risk management. No inventory row, no owner, no failure definition, no monitoring. The reasoning is textually correct and the conclusion is wrong, because the footnote excludes the *guidance* and instructs the firm to govern through its own practices. The gap between "not covered by this document" and "not governed" is where the failure lives, and [Sec. 9.2](#92-what-the-footnote-does-and-does-not-do) is the argument against it.

**Diagnostic.** Search the use-case approval records for the phrase "out of scope" and read every instance. Each is either a documented exclusion with reasoning (acceptable, per [Sec. 3.4](#34-who-is-empowered-to-say-a-thing-is-not-a-model-and-what-evidence-must-they-produce)) or an unrecorded absence (a failure). The second diagnostic is a **traffic test**: does the firm know how many generative endpoints it invokes, from which applications, under whose ownership? A firm that cannot produce that number has an ungoverned population regardless of what its policy says.

### 11.7 The definition rewritten to shrink the list

**Mechanism.** The scope section of the MRM policy is revised - usually during a policy refresh, usually with a defensible rationale - in a way that narrows the population. A materiality floor is added. The word "material" is inserted before "model". The theory condition is tightened. The exclusion for deterministic methods is expanded to cover "business rules". Each edit is small, each is arguable, and together they remove a category from scope without any decision to remove it. This is the highest-leverage failure mode in the list because it operates on the definition, which is upstream of the inventory, which is upstream of everything.

**Diagnostic.** **Version the policy and diff the scope section.** A policy refresh that changes the scope definition is a population change and should be treated as one: an impact assessment naming which models or categories enter or leave scope, approved at the same level that approved the original policy. A firm that cannot show the diff has allowed its population to be changed by a drafting edit. The second diagnostic is arithmetic: if the policy's scope narrowed and the inventory did not shrink, the narrowing was ignored; if both narrowed, ask what left and why.

---

## 12. The Cymbal Bank Worked Example

*Cymbal Bank is fictional. Every figure in this section is invented for illustration and is labelled as such; none is a measurement, a benchmark or an industry norm. No other institution appears in this example, and the bank's name is used only to keep the narrative concrete.*

### 12.1 The programme that looked mature

Cymbal Bank had 640 models on its inventory and a model risk management function of 31 people. By every measure the firm used to assess itself, the programme was in good order:

- **Coverage.** 100 per cent of tier-1 models had been validated within the last twelve months. The validation calendar was published, tracked and met.
- **Findings.** 22 findings had been raised in the year, all closed, all with closure evidence, median time to closure 41 days.
- **Tiering.** 41 tier-1, 180 tier-2, 419 tier-3. The distribution had been stable for three years.
- **Documentation.** A model package completeness audit had scored 96 per cent against the firm's own checklist.
- **Committee.** The model risk committee met monthly, received a four-page pack, and had not had an unscheduled meeting in two years.
- **Audit.** Internal audit had rated the programme "satisfactory" for three consecutive cycles, with one low-severity observation about documentation currency.

Every one of those statements was true. The validation function was competent, independent and well led. Its validators found real things - a specification-to-code divergence in a provisioning model, an unsupported assumption in a stress satellite, a data-lineage break in a pricing model - and they made the developers fix them. There was no competence problem at Cymbal Bank.

### 12.2 The population

At the same time, Cymbal Bank had the following in production:

- **47 generative assistants**, built by business units on a shared internal platform, performing tasks that included drafting customer correspondence, summarising complaint case files, generating remediation notes for operations staff, and producing first-draft responses to regulatory information requests.
- **310 low-code analytics** built by analysts in the business, of which 64 produced a number that directly informed a credit, pricing or provisioning decision.
- **1,240 spreadsheets** classified in the firm's end-user-computing inventory as "high materiality", of which an unknown number contained a calculation that met the firm's own model definition.
- **A retrieval pipeline** in complaints handling that selected which prior cases an operator was shown before making a remediation decision.

None of these appeared on the model inventory. Not one. The inventory's 640 rows were correct and complete with respect to the population the inventory had been built to hold - which was the population of models built by the model development teams, through the model development process, in the model development platform.

The gap was not 47 plus 310 plus 1,240. It was structural: **the inventory was populated by a workflow, and the workflow only saw things that entered through it.** The generative assistants entered through a platform team. The low-code analytics entered through a business-unit tool. The spreadsheets entered through a finance inventory that reported to a different committee. The retrieval pipeline entered through an engineering backlog and was, in the language of the firm, "a search feature".

### 12.3 The event

A customer complaint about a mis-sold product was summarised by one of the 47 assistants. The summary omitted a material fact - that the customer had been advised in writing that the product was unsuitable - and the operator, reading the summary rather than the full file, closed the remediation with a cash payment at the wrong tier. The error surfaced eight months later in a conduct review.

The firm's response was to investigate the assistant. What it found was not a validation failure, because there had been no validation. There was:

- no inventory row, so no tier and no validation obligation;
- no owner: the platform team owned the platform, the business unit owned the use case, and the prompt had been written by a contractor;
- no failure definition: nobody had ever written down what it would mean for this assistant to fail;
- no monitoring: nobody logged the summaries, so nobody could say how often the omission pattern occurred;
- no change record: the endpoint behind the assistant had been updated twice since deployment, on the provider's schedule, with no notice to Cymbal;
- and a use-case approval file that recorded the assistant as "out of scope for model risk management - generative AI", citing the guidance's own footnote.

### 12.4 The diagnosis, which was about the list

The review's conclusion was uncomfortable for the firm because it exonerated the part of the organisation everyone had assumed was at fault.

**The validation function had done its job.** Every model it was given had been validated competently, independently and on schedule. Its findings were real, its closures were evidenced, and its independence was genuine. If the review had found that Cymbal's validators were weak, the fix would have been straightforward: hire better, pay more, escalate findings harder. That fix would have changed nothing about the event.

**The inventory had done exactly what it was designed to do**, which was to hold the models that came through the model development process. It was accurate about that population and silent about every other. The 640 rows were not a lie; they were a census of one route into production, published as though it were a census of the firm.

**The tiering had been stable for three years** because the tiering population had been stable for three years - the models that entered through the workflow. The generative assistants, had they been on the list, would have been strong candidates for tier 1 under the firm's own criteria, since they informed customer outcomes directly. They were never assessed, so the question never arose.

**The "out of scope" determination was textually correct and substantively wrong.** The person who recorded it had read the footnote accurately. What they had not done - because nothing required them to - was record what governed the assistant instead. The answer was: nothing.

The lesson is not that Cymbal's validators were weak. It is that **Cymbal's programme was a validation programme with an inventory attached, and the inventory covered one third of the population that behaved like models.** Every control the firm had was pointed at the 640. The exposure was in the 1,597 that were not there, and no amount of validation capacity could have found them, because validation is a queue and the queue is the list.

### 12.5 The remediation that would have worked, and the one that would not

The tempting remediation is to add the 47 assistants to the inventory. Cymbal did that. It was necessary and insufficient, because it treated an instance rather than a mechanism: the next generative use case would arrive through the same platform and the same approval route, and would be excluded by the same reasoning.

The remediation that addresses the mechanism has four parts, and each maps to a section of this guide:

1. **A reconciliation, not a review.** Match the inventory against the populations that generate models: procurement, data access, the end-user-computing inventory, the engineering backlog, and the platform logs. Run it quarterly, as a control with an owner, not as a one-off exercise. (See [Sec. 11.1](#111-the-shadow-model-never-inventoried).)
2. **An exclusion register with a named decider.** Every "not a model" determination recorded with reasoning and an accountable executive, reviewable as a population and sampleable by audit. The 47 assistants would have had 47 records, and at least one would have been challenged. (See [Sec. 3.4](#34-who-is-empowered-to-say-a-thing-is-not-a-model-and-what-evidence-must-they-produce).)
3. **A scope definition that names the assembly.** For generative use cases, the unit of the inventory row is the assembly - endpoint, prompt, corpus, guardrails, human step - not the endpoint, and the row must carry a task, a scope, an owner and a failure definition. (See [Sec. 9.6](#96-the-model-is-a-hosted-llm-is-not-a-model-description).)
4. **A control on the definition itself.** Any change to the policy's scope section treated as a population change, with an impact assessment and approval at the level that approved the policy. (See [Sec. 11.7](#117-the-definition-rewritten-to-shrink-the-list).)

The remediation that would not have worked is the one Cymbal's first instinct suggested: more validation. Hiring twelve more validators would have improved coverage of the 640 from 100 per cent to 100 per cent, faster.

### 12.6 How the example amends the thesis

The thesis as stated in [Sec. 1.5](#15-the-thesis) has two halves. The example sharpens both.

**The first half needs one amendment.** "Model risk management is an inventory discipline wearing a validation costume" could be misread as an accusation against validation - as though the costume were a disguise put on to deceive. Cymbal's validators were not deceiving anyone. The costume was worn in good faith, by competent people, because the costume is what the profession, the instruments and the auditors all describe as the job. **The amendment: the costume is not a disguise, it is a uniform - and the people wearing it believe it is the job, which is why the list is never questioned.** The failure is systemic rather than moral, which makes it harder to fix, because there is no one to blame and no misconduct to remediate.

**The second half is confirmed, and made concrete.** The generative population at Cymbal was absent for a reason that felt principled: the governing guidance excluded it, and the firm had a documented determination saying so. The temptation described in [Sec. 1.5](#15-the-thesis) - to leave things off the list rather than admit the method does not apply - was not experienced at Cymbal as a temptation. It was experienced as compliance. **That is the amendment to the second half: the exclusion does not feel like a shortcut, it feels like a correct reading of the scope, and that is precisely why it succeeds.** A firm that knows it is cutting a corner can be argued with. A firm that believes it is applying the definition cannot.

So the thesis, amended by the example: model risk management is an inventory discipline whose practitioners believe they are running a validation discipline, and the generative turn supplies a steady flow of things that are excluded for reasons that are textually correct, procedurally documented, and substantively wrong. The failure is not laziness, and it will not be found by inspecting the validation.

---
## 13. The Claims Audit

Status legend: ✅ verified during this pass - ⚠ flagged (verified in part, or a judgment call recorded openly) - ❌ could not be verified.

Every external claim below was checked against a page that was actually opened on 2026-12-13, and the URL in the fifth column is the page that was read - not a page cited by another page. Where a source is secondary, or where the claim is this guide's own reasoning rather than a fact about the world, the Kind column says so. Repository measurements were run in-tree on the same date and are marked as measurements rather than as external facts.

| # | Claim | Status | Kind | Source URL opened | Date |
|---|---|---|---|---|---|
| 1 | SR 26-2, "Revised Guidance on Model Risk Management", was issued 17 April 2026 by the Federal Reserve Board with the OCC and the FDIC | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-13 (document dated 2026-04-17) |
| 2 | SR 26-2 supersedes and replaces SR 11-7 (issued 4 April 2011) and SR 21-8 (issued 9 April 2021) | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-13 |
| 3 | SR 26-2 is "expected to be most relevant to banking organizations with over $30 billion in total assets" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-13 |
| 4 | SR 26-2 states in footnote 3 that "Generative AI and agentic AI models are novel and rapidly evolving. As such, they are not within the scope of this guidance", while "the principles described in this guidance apply to traditional statistical and quantitative models and non-generative, non-agentic AI models" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 5 | SR 26-2 defines a model as "a complex quantitative method, system, or approach that applies statistical, economic, or financial theories to process input data into quantitative estimates" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 6 | SR 26-2 excludes from the definition "simple arithmetic calculations, such as those found within spreadsheets, as well as deterministic rule-based processes and software where there are no statistical, economic, or financial theories underpinning their design or use" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 7 | SR 26-2 "does not set forth enforceable standards or prescriptive requirements; accordingly, non-compliance with this guidance will not result in supervisory criticism against a banking organization" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 8 | SR 26-2 footnote 1 qualifies that caveat: "supervisory action may result for any violations of law or unsafe or unsound practices stemming from insufficient management of model risk" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 9 | SR 26-2 describes a comprehensive model inventory as "common industry practice", requiring "sufficient information to understand model risks" at individual and aggregate levels | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 10 | SR 26-2 defines effective challenge as "the critical analysis conducted by objective experts who evaluate model risk and effect appropriate changes throughout the model lifecycle", requiring "sufficient independence to maintain objectivity" and "the organizational standing and influence to effect any change" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 11 | SR 26-2 sets out three components of model validation: conceptual soundness, outcomes analysis, and ongoing model monitoring | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 12 | SR 26-2 states that "when a model's design relies substantially on expert judgment, quantitative outcomes analysis helps to evaluate the quality of that judgment" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 13 | SR 26-2, on vendor products, states that proprietary components may not be disclosed but "nevertheless, the principles of model risk management remain applicable" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 14 | SR 26-2 states that "the quality of validation process depends on the rigor and effectiveness of the review rather than on organizational structure" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-13 |
| 15 | The SR 11-7 letter page and its attachment | ❌ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm (HTTP 404; attachment path also 404) | 2026-12-13 |
| 16 | OCC Bulletin 2011-12 as the OCC companion to SR 11-7, and whether the OCC has since replaced it | ❌ | supervisory guidance | https://www.occ.treas.gov/news-issuances/bulletins/2011/bulletin-2011-12.html (HTTP 404; .pdf variant also 404) | 2026-12-13 |
| 17 | PRA supervisory statement SS1/23, "Model risk management principles for banks", May 2023, published as part of PS6/23, effective 17 May 2024 | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 18 | SS1/23 applies to UK-incorporated banks, building societies and PRA-designated investment firms with internal model approval | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 19 | SS1/23 brings "end-user computing (EUCs) applications and calculators" within the quantitative methods in scope | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 20 | SS1/23's model definition permits input that is qualitative or expert-judgement-based and "output that are quantitative or qualitative" | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 21 | SS1/23 is structured around five principles: model identification and model risk classification; governance; model development, implementation and use; independent model validation; model risk mitigants | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 22 | SS1/23 Principle 1.2(a) requires the inventory to cover models "implemented for use, under development for implementation, or decommissioned" | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 23 | SS1/23 Principle 1.1(b) asks firms to "consider whether to apply the relevant aspects of the MRM framework" to material deterministic quantitative methods not classified as models | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 24 | SS1/23 Principle 1.3(d) and (e) subject the tiering approach and individual tier assignments to independent review and reassessment | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 25 | SS1/23 paragraph 2.14 states validators "should not be part of any model development activities, nor have a stake in whether or not a model is approved" | ✅ | supervisory guidance | https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf | 2026-12-13 |
| 26 | The PRA landing page cited in the brief for SS1/23 | ❌ | supervisory guidance | https://www.bankofengland.co.uk/prudential-regulation/publication/2023/may/model-risk-management-principles-for-banks-and-designated-investment-firms-ss (HTTP 404; text read from the ss123.pdf URL instead, row 17) | 2026-12-13 |
| 27 | BCBS, "Principles for effective risk data aggregation and risk reporting", published 9 January 2013, Guidelines series, status current, 28 pages | ✅ | published standard | https://www.bis.org/publ/bcbs239.htm | 2026-12-13 |
| 28 | The EU AI Act is Regulation (EU) 2024/1689, a risk-based framework with four risk levels, regulating AI systems rather than models | ⚠ | regulation | https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai (Commission description; page last updated 2026-11-27; article text not opened) | 2026-12-13 |
| 29 | AI Act phased application: in force 1 August 2024; prohibitions and AI literacy 2 February 2025; GPAI and governance 2 August 2025; remainder 2 August 2026 | ⚠ | regulation | https://artificialintelligenceact.eu/implementation-timeline/ (secondary tracker, last updated 2026-08-31; EUR-Lex not opened) | 2026-12-13 |
| 30 | Any MAS issuance on model risk management | ❌ | supervisory guidance | https://www.mas.gov.sg/regulation/guidelines and https://www.mas.gov.sg/regulation/notices/notice-637 and https://www.mas.gov.sg (all returned a service-unavailable interstitial) | 2026-12-13 |
| 31 | Any EBA guidance specific to model risk management | ❌ | supervisory guidance | https://www.eba.europa.eu (homepage opened; search returned a CAPTCHA challenge, so no search completed) | 2026-12-13 |
| 32 | Repository-wide, `model risk management` matches 65 files, `SR 11-7` 73, `model inventory` 36, `ongoing monitoring` 49, `model validation` 46, `\bMRM\b` 21, and `model owner\|model developer` 16 | ✅ | measurement | n/a - measured in-tree at /home/ubuntu/research | 2026-12-13 |
| 33 | banking/risk_management_models_guide.md is 703 lines and its Sec. 9 occupies lines 501-551, i.e. 51 lines | ✅ | measurement | n/a - measured in-tree at /home/ubuntu/research | 2026-12-13 |
| 34 | Scattered mentions of `model risk` or `SR 11-7`: ai_genai_banking_compliance_guide.md 51, ai_governance_framework_guide.md 34, ai_trust_assessments_guide.md 27, responsible_ai_frameworks_guide.md 13 | ✅ | measurement | n/a - measured in-tree at /home/ubuntu/research | 2026-12-13 |
| 35 | `model tier\|tiering` matches 81 files, mostly about storage, service and cloud tiers rather than model materiality | ✅ | measurement | n/a - measured in-tree at /home/ubuntu/research | 2026-12-13 |
| 36 | Neighbour guides exist at the stated lengths: risk_management_models_guide.md 703, llm_evaluation_vs_validation_guide.md 687, ai_risk_register_guide.md 816, ai_governance_framework_guide.md 707, ai_risk_governance_control_functions_guide.md 865 | ✅ | measurement | n/a - line counts inspected in-tree | 2026-12-13 |
| 37 | The five validation domains - conceptual soundness, data adequacy, methodology and implementation integrity, outcomes analysis, use and use-test fit - are a synthesis of SR 26-2's three components and SS1/23's three validation activities, not a quotation from either | ⚠ | inference | n/a - this guide's construction, built on rows 11 and 17-25 | 2026-12-13 |
| 38 | The seven categories of [Sec. 2.3](#23-seven-categories-that-fall-off-the-list) are each a model under a reasonable reading of SR 26-2 or SS1/23, and each is commonly absent from inventories | ⚠ | inference | n/a - this guide's argument, built on rows 5, 6, 19, 20 and 23 | 2026-12-13 |
| 39 | The replacement controls for generative models in [Sec. 9.4](#94-what-replaces-each-component) are what the properties of those systems permit, not what any instrument requires | ⚠ | inference | n/a - this guide's argument, built on row 4 | 2026-12-13 |
| 40 | The exclusion register and named-decider design in [Sec. 3.4](#34-who-is-empowered-to-say-a-thing-is-not-a-model-and-what-evidence-must-they-produce) is a design recommendation, not a compliance obligation, because no instrument reviewed requires it | ⚠ | inference | n/a - this guide's argument, built on rows 6, 9 and 23 | 2026-12-13 |
| 41 | Cymbal Bank, its 640-row inventory, 31-person MRM function, 47 generative assistants, 310 low-code analytics, 1,240 spreadsheets, 22 findings, 41-day median closure and every other figure in [Sec. 12](#12-the-cymbal-bank-worked-example) | ✅ | inference | n/a - explicitly fictional and labelled illustrative in [Sec. 12](#12-the-cymbal-bank-worked-example) | 2026-12-13 |

The shape of this audit is the shape of the guide's evidence. Rows 1 to 14 are strong: the SR 26-2 landing page and its attachment were both opened, and the quotations are from the text rather than from a summary of it - including footnote 3, which is the factual foundation of [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section) and which was confirmed in the PDF rather than taken on trust from a prior guide. Rows 17 to 25 are equally strong: SS1/23 was read as a PDF at a working URL, and the five principles, the EUC scope line, the qualitative-output definition, the decommissioned-model requirement and the tiering reassessment requirement are all quotations from that text.

Rows 15, 16, 26, 30 and 31 are the failures, and they are of two different kinds. Rows 15, 16 and 26 are 404s: the source exists in the world, the specific URL does not resolve, and a reader should treat the associated claims as unverified rather than as false. Rows 30 and 31 are retrieval walls: MAS returned a service-unavailable page at every attempt and EBA's search returned a CAPTCHA, which means the absence of a MAS or EBA finding is a limitation of this pass and not a statement about either authority. That distinction is the single most important thing to carry out of this table.

Rows 37 to 41 are marked as inference because they are. The five domains, the seven categories, the replacement controls for generative models, the exclusion register and the Cymbal narrative are this guide's construction, and a reader who disagrees with the construction should be able to see exactly which rows are at stake. Row 41 is marked ✅ for a narrow reason - the claim is that the figures are fictional, and that claim is verifiable by looking at the section that labels them.

The repository measurements in rows 32 to 36 are exact and reproducible with the greps and line counts implied, including the correction of the brief's 37 to the measured 36 for `model inventory` and the brief's 52 to the measured 51 for Sec. 9.

---

## 14. What Could Not Be Verified

Honesty flags beat fabrication. The following were not confirmed during this pass and are recorded rather than smoothed over. Each entry states what is missing, what was tried, and what this guide therefore does not claim.

1. **The MAS position on model risk management: not established.** Four attempts were made on 2026-12-13 - the guidelines index at `https://www.mas.gov.sg/regulation/guidelines`, Notice 637 at `https://www.mas.gov.sg/regulation/notices/notice-637`, the Notice 637 PDF under `/-/media/mas/notices/pdf/`, and the domain root - and every one returned a "service is currently unavailable" interstitial with an error identifier rather than content. This is a **retrieval limitation, not evidence about MAS**. The guide therefore makes **no claim whatsoever about MAS's position, instruments or supervisory practice**, and the `[verify: specific MAS issuance]` flag in [banking/risk_management_models_guide.md](./risk_management_models_guide.md) Sec. 9.1 is re-labelled rather than resolved: it is now "unverified - source unreachable on 2026-12-13", which is a more accurate flag than the original but is still a flag. A reader who can reach the MAS site can close this narrow question in minutes: is there a standalone MAS issuance on model risk management, or is model risk handled within the capital-adequacy notices and ICAAP supervisory expectations? Either answer resolves it. This guide has neither.

2. **The text of SR 11-7.** Both `https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm` and the attachment path returned HTTP 404, as did a `bankinforeg` variant. SR 11-7's content is therefore **not quoted anywhere in this guide**, and every statement about it is limited to what SR 26-2 itself states: that it was issued 4 April 2011, that it was titled *Guidance on Model Risk Management*, and that it is superseded and replaced as of 17 April 2026. Where the repository's other guides describe the SR 11-7 lineage, that lineage is cited here as history and not as current guidance. Anyone needing SR 11-7's actual text must find an archived copy.

3. **OCC Bulletin 2011-12, and whether the OCC has replaced it.** `https://www.occ.treas.gov/news-issuances/bulletins/2011/bulletin-2011-12.html` and two variant paths (`.pdf`, and the `occ.gov` host) all returned HTTP 404. The guide therefore does **not** assert at source that 2011-12 was the OCC companion to SR 11-7, and does **not** assert that the OCC has since replaced it. What can be said is narrower and comes from SR 26-2's own face: the OCC is a co-issuer of SR 26-2, and SR 26-2 supersedes SR 11-7 - which implies that whatever the OCC's 2011 companion was, the 2026 guidance is the document the OCC now stands behind. That is an inference from a co-issuance, not a verification of the bulletin.

4. **The PRA's own landing page for SS1/23.** The URL supplied in the brief - `.../publication/2023/may/model-risk-management-principles-for-banks-and-designated-investment-firms-ss` - returned HTTP 404, as did three variants. The statement's text **was** read, from `https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2023/ss123.pdf`, which is a Bank of England URL carrying the SS1/23 cover pages and full text. The facts in rows 17 to 25 of [Sec. 13](#13-the-claims-audit) are therefore verified; what is unverified is the publication *page* (its metadata, its consultation links, any subsequent amendments listed there). A reader citing the statement should cite the PDF that was actually read.

5. **Any EBA guidance specific to model risk management: none found.** The EBA homepage was opened successfully, so the site is reachable. Its search endpoint returned a CAPTCHA challenge ("Please confirm you are not a bot to continue to search"), so no search could be completed, and no EBA publication on model risk management was identified. **This is not a finding that the EBA has issued nothing.** It is a finding that this pass could not search the EBA's publications. Nothing in this guide should be read as characterising the EBA's position on model risk.

6. **The EU AI Act at article level.** EUR-Lex was not opened, and no article of Regulation (EU) 2024/1689 is quoted. The Act appears in this guide only at the level of the Commission's own framework description (four risk levels, risk-based obligations, systems rather than models) and a secondary implementation tracker for the phased dates. The narrow claim in [Sec. 10.5](#105-the-eu-ai-act-regulates-systems-not-models) - that the Act's unit of analysis is the system rather than the model - rests on the Commission's description and is marked ⚠ accordingly. A reader who needs the Act's text, or its definition of an AI system, must open EUR-Lex.

7. **Whether any regulator requires a specific inventory content.** No instrument reviewed specifies what a sufficient model inventory must contain. SR 26-2 leaves it at "sufficient information to understand model risks"; SS1/23 lists categories of information the inventory "should capture" without making any of them mandatory in terms. The guide's claim that the most important control in the discipline is the least specified is therefore **an observation about the instruments that were read**, not a claim that no supervisor anywhere has published inventory specifications - for instance in examination manuals, which were not consulted.

8. **Any BCBS paper on AI in banking.** A model-risk or AI-in-banking paper from the Basel Committee was sought and none was located or opened; BCBS 239 was the only Basel publication read. The guide therefore says nothing about the Basel Committee's position on AI, model risk in the generative sense, or the treatment of third-party models, beyond the vendor section of SR 26-2.

9. **Whether the SR 26-2 generative exclusion is interim.** Nothing in SR 26-2 indicates whether the footnote 3 carve-out is intended to be temporary, and no successor or consultation was located. The guide treats the exclusion as the current position and says so; it does not predict a replacement.

10. **`web_search` returned zero results on every query in this pass.** The backend returned an empty result array - `{"success": true, "data": {"web": []}}` - for a query on PRA SS1/23 that should obviously have matched. This is a **tool limitation of this run, not evidence about the world**. Every "not found" statement in this section is weakened by it, and every primary source cited in [Sec. 13](#13-the-claims-audit) was reached by direct URL rather than by search. The practical consequence is that this pass could only verify sources whose URLs were already known or guessable, which is exactly why MAS and EBA are the two gaps.

The honest summary: **the two documents that matter most were read properly, and three of the jurisdictions that matter were not reachable at all.** SR 26-2 and SS1/23 are quoted from their own text, including the footnote that carries the guide's central argument. MAS, the EBA and the AI Act's article text are not. The guide is therefore strongest exactly where the thesis is strongest - in the US and UK instruments that define the discipline - and weakest where the discipline's national variation is most likely to matter. That weakness is stated rather than hidden, and it is the reason [Sec. 10.7](#107-what-the-map-shows) claims only that the frameworks are national in detail, rather than claiming to have mapped them.

---

## 15. The Glossary, the Cross-References, and the Closing Summary

### 15.1 Glossary

| Term | Definition |
|---|---|
| **Conceptual soundness** | Domain 1 of validation: whether the theory is right and the assumptions defensible for the stated use. |
| **Decommission** | Formal retirement of a model, with its inventory row retained and closed with a reason, its dependencies migrated, and a residual-use check completed. |
| **Deterministic rule-based process** | A process whose output is fully determined by its inputs and rules, with no statistical, economic or financial theory underpinning design or use. Excluded from SR 26-2's model definition; addressed by SS1/23 Principle 1.1(b)-(c) as a gap requiring judgment. |
| **Effective challenge** | Critical analysis by objective experts with the expertise, independence and organisational standing to force a change. The third attribute is the one most often missing. |
| **End-user computing (EUC)** | An application built and maintained by a business user outside central IT - typically a spreadsheet or a low-code tool. Named expressly within scope by PRA SS1/23 paragraph 2.2. |
| **Exclusion register** | A record of things determined not to be models, with the reasoning and the accountable decision-maker. Not required by any instrument reviewed; recommended in [Sec. 3.4](#34-who-is-empowered-to-say-a-thing-is-not-a-model-and-what-evidence-must-they-produce). |
| **Model** | A quantitative method, system or approach applying statistical, economic, financial or mathematical theory to turn input data into output used for a decision. Jurisdictionally variable on whether the output must be quantitative. |
| **Model inventory** | The register of models in development, in use and decommissioned, carrying owner, tier, validation status, findings and review dates. The programme's population and therefore its scope. |
| **Model owner** | The individual accountable for a model's development, implementation and use, and for its performance remaining within expectation. |
| **Model package** | The documentation set attached to a model. Must serve two purposes: audit evidence (did the activities happen) and reconstruction evidence (could a stranger rebuild it). |
| **Model risk** | The potential for adverse financial consequences from decisions based on model output, reflecting inherent risk in the context of model materiality. |
| **Model tier** | A materiality and complexity rating that sets validation depth, re-validation cadence, monitoring frequency, committee visibility and documentation standard. |
| **Non-determinism** | The property of a system that produces different outputs for the same input. Defeats output comparison as a control and forces control onto the inputs of behaviour. |
| **Outcomes analysis** | Domain 4 of validation: comparison of model output against realised outcomes. The only component that detects a model whose theory is right and whose world has moved. |
| **Shadow model** | A model performing a function the inventory attributes to something else, or to nothing. Three species: the challenger that became the champion, the workaround, and the downstream copy. |
| **Validation** | Independent assessment of whether a model is sound, correctly implemented and fit for its stated use, by parties with no stake in its approval. |
| **Validation domain** | One of the five assessable questions this guide uses: conceptual soundness, data adequacy, methodology and implementation integrity, outcomes analysis, use and use-test fit. |

### 15.2 Cross-references

The five neighbouring guides, by relative path from this file:

- **[banking/risk_management_models_guide.md](./risk_management_models_guide.md)** (703 lines) - the risk models themselves: PD, LGD, EAD, VaR, expected shortfall, operational risk, capital, stress testing, and the validation discipline as applied to each model family. Its Sec. 9 is the 51-line MRM section from which this guide's programme is built out. Read it for the mathematics; read this for the list.
- **[technology/ai_llm/llm_evaluation_vs_validation_guide.md](../technology/ai_llm/llm_evaluation_vs_validation_guide.md)** (687 lines) - evaluation versus validation, and LLM validation specifically: benchmarks, evals, judge models, red-teaming, statistical power in eval design. Referenced in [Sec. 9.4](#94-what-replaces-each-component) as the source for behavioural regression suites; not re-taught here.
- **[banking/ai_risk_register_guide.md](./ai_risk_register_guide.md)** (816 lines) - the AI risk register, and its Sec. 2 argument that an AI risk register is not the model-risk register because the units of analysis differ. [Sec. 9.7](#97-what-firms-are-doing-instead-as-documented-practice-and-inference) builds on that boundary.
- **[technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md)** (707 lines) - the AI governance instruments and the three-lines operating model for AI. Owns the instrument landscape; this guide takes only the EU AI Act's systems-versus-models point in [Sec. 10.5](#105-the-eu-ai-act-regulates-systems-not-models).
- **[banking/ai_risk_governance_control_functions_guide.md](./ai_risk_governance_control_functions_guide.md)** (865 lines) - the control function's independence problem, where the second line both approves and relies on AI. Owns the harder independence question that [Sec. 5.5](#55-independence-and-why-structure-is-not-enough) deliberately stops short of.

Within this guide, four sections carry the argument and are worth reading together: [Sec. 2](#2-what-counts-as-a-model-the-definitional-problem-and-seven-categories-that-fall-off-the-list) (what falls off the list), [Sec. 3.4](#34-who-is-empowered-to-say-a-thing-is-not-a-model-and-what-evidence-must-they-produce) (who decides, on what evidence), [Sec. 9](#9-mrm-for-ai-and-generative-models-the-current-section) (why the new population cannot be processed and what happens instead), and [Sec. 11](#11-the-failure-modes) (the seven ways it goes wrong).

### 15.3 Closing summary

The argument, in six sentences.

Model risk management is presented, staffed and inspected as a validation discipline, but its output is determined by two decisions made before any validation exists: what is on the list, and what tier it carries. The instruments do not close those decisions - SR 26-2 describes a comprehensive inventory as industry practice and leaves its content to "sufficient information", while SS1/23 requires an inventory and a tiering approach but leaves the bands and the exclusion judgments to the firm. Seven categories of thing behave like models and routinely fall off the list, and the mechanism is not negligence but an asymmetric incentive: excluding something costs nothing today and produces no finding, and the decision is made by the party who bears the cost of inclusion, at the point of least scrutiny, with no requirement to record it. The generative turn makes this acute, because the governing US guidance writes generative and agentic AI out of scope in footnote 3 while instructing firms to govern it through their own practices - so the population that most needs a row is the population with the best-sounding reason to be absent. The replacements available - use specifications, corpus governance, version pinning, rubric-based quality review, invocation monitoring - are weaker than what they replace, and a firm should know it is buying less assurance rather than describing a regression suite as a validation. What follows is not more validation capacity but a different first question: not "was this validated properly" but "is this on the list, with an owner, a scope and a definition of failure" - because the list is the programme, and the failures that matter are the ones that were never on it.

---

## 16. The Closing Line

The guide has argued one thing in sixteen sections, and the argument is not that validation is unimportant. Validation is the most expensive, most skilled and most inspected part of model risk management, and a firm without it is worse off than a firm with it.

The argument is that validation is the part of the programme that examines models, and the programme's actual exposure is in the population. Scope definitions decide what exists. Tiering decides how much attention existence buys. Inventories decide what anyone can see. Decommission decides what stops. None of those four decisions is a validation question, all four are made earlier and by different people, and every one of them is cheaper to get wrong and harder to inspect than a validation report.

The generative turn has made the population question urgent rather than merely important, because the new population cannot be processed by the method the discipline was built on, and the governing instrument has said so in a footnote. The response that keeps the programme looking healthy is to leave those things off the list. The response that keeps the bank healthy is to put them on it with an honest account of what the method can and cannot do.

Model risk management is an inventory discipline wearing a validation costume - and the failures that matter are the models that were never on the list.
