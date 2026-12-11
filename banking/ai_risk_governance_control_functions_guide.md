# AI Risk Governance for the Control Function

*The guide the repository was missing: not how a bank governs the AI its business uses, but how a bank governs the AI its **control function** uses to do the governing. Every other guide here treats the second line as the governor; this one treats it as the operating subject, and finds the hard problem there. The thesis has two halves: **governing the AI the business uses is a control-design problem, and governing the AI the control function itself uses is an independence problem - because a second line that automates its own testing with a model it also approved has begun to review its own work.***

Jack Liu Shurui, Solution Architect

> **What this guide is - and where it sits.** This is the repository's guide to **AI risk management and governance for risk and control functions**, written from the control function's side of the desk. It does not re-tell the framework landscape, the register, or GRC operations; three guides own those and are named below. What it does that none of them does is take the **control function as the operating subject**: the second line as a user of AI, as an approver of AI, and as the party whose independence is at stake when those two roles meet in the same tool.
>
> - **The governance layer above the models** - the instrument landscape (NIST AI RMF, ISO/IEC 42001, the EU AI Act, MAS FEAT), the three lines adapted to AI, model-risk integration and the committee lattice, lifecycle gates, data and third-party AI governance, and the banking regulatory mapping - is owned by [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) (Sec. 2-9). This guide does not restate it; it cites it, and it measures what that guide does not cover.
> - **The register** - the AI failure-mode inventory, the preventive and detective controls per row, the evidence each row must carry, and the rating and appetite mechanics - is owned by [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) (Sec. 3-6). This guide uses the register as a destination, not a subject.
> - **GRC operations** - the three lines as a working relationship, the compliance operating model, regulatory change management, control design, **control testing, RCSA and the assurance map**, issue management, KRIs, and board reporting - is owned by [banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) (Sec. 2-11). This guide assumes that machinery and asks what happens to it when a model enters it.
>
> **Verification discipline.** Every external fact in this guide comes from a single retrieval pass dated 2026-12-11 and is listed, with the URL that was actually opened, in [Sec. 13](#13-the-claims-audit). Where a source could not be opened, [Sec. 14](#14-what-could-not-be-verified) says so rather than smoothing it over. The repository measurements in [Sec. 1.3](#13-the-measured-gap) were run against this repository on the same date and are printed as measured, including the caveat that crude counts mislead. No regulator is asserted to require anything about AI in control testing, because none was found to.

---

### Contents

1. [The Overview, the Decoder, the Measured Gap, the Thesis and the Boundary](#1-the-overview-the-decoder-the-measured-gap-the-thesis-and-the-boundary)
2. [The Two Halves: Governing AI, and Governing the Control Function's AI](#2-the-two-halves-governing-ai-and-governing-the-control-functions-ai)
3. [What a Control Means for a Probabilistic Subject: The Envelope, Not the Output](#3-what-a-control-means-for-a-probabilistic-subject-the-envelope-not-the-output)
4. [AI Inside the Control Function's Own Workflow](#4-ai-inside-the-control-functions-own-workflow)
5. [The Independence Problem: The Loop, Three Arrangements, and Where the Mitigations Fail](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail)
6. [RCSA with an AI Population](#6-rcsa-with-an-ai-population)
7. [Where the Risk Actually Gets Recorded: Three Registers, Three Thresholds, and the Gap](#7-where-the-risk-actually-gets-recorded-three-registers-three-thresholds-and-the-gap)
8. [The Evidence Question: What a Control Owner Can Actually Show](#8-the-evidence-question-what-a-control-owner-can-actually-show)
9. [Human Oversight That Is Not Oversight](#9-human-oversight-that-is-not-oversight)
10. [The Second Half's Design Rule](#10-the-second-halfs-design-rule)
11. [The Failure Modes](#11-the-failure-modes)
12. [The Cymbal Bank Worked Example](#12-the-cymbal-bank-worked-example)
13. [The Claims Audit](#13-the-claims-audit)
14. [What Could Not Be Verified](#14-what-could-not-be-verified)
15. [The Glossary, the Cross-References, and the Closing Summary](#15-the-glossary-the-cross-references-and-the-closing-summary)
16. [The Closing Line](#16-the-closing-line)

---

## 1. The Overview, the Decoder, the Measured Gap, the Thesis and the Boundary

### 1.1 The overview

A bank that has done the obvious work has an AI governance framework, an AI risk register, a model inventory, an RCSA cycle, an assurance map and a control-testing plan. It can tell a supervisor who owns each AI system, which committee approved it, which risks it carries and which controls mitigate them. That is the state of the art in this repository, and three guides here describe it properly.

Then someone in the second line buys a tool.

A review assistant that reads a thousand policy documents and flags the ones that look non-compliant. A sampling engine that picks which control instances to test. A triage model that clusters last quarter's issues into themes. A drafting model that writes the first draft of the quarterly risk narrative. Each is bought or built to make the control function faster. None of them arrives through the AI governance gate, because the gate was built for the business's models, not for the oversight function's tools. That is the seam this guide is about.

### 1.2 The decoder

The vocabulary is fixed here and means the same thing in every section.

| Term | What it means in this guide |
|---|---|
| **Control function** | The organisational units whose job is to check rather than to do: risk management, compliance, financial crime, internal control, and the testing and assurance teams inside them. Referred to interchangeably as the second line, with the caveat in [Sec. 1.4](#14-why-the-counts-mislead) that "control function" is also a phrase from control theory and from access control, and those matches are not this subject. |
| **First line** | The business and technology units that own and operate the processes and the AI systems in them. They take the risk. |
| **Second line** | The oversight functions - risk, compliance, and the control/testing teams within them - that set frameworks, monitor, challenge, and independently test the first line. In this guide the second line is the subject, not the narrator. |
| **Third line** | Internal audit: independent of both, reporting to the audit committee, assuring that the first and second lines do what the board believes they do. |
| **RCSA** | Risk and control self-assessment: the process owner's own structured statement of the risks in a process and the controls addressing them. Its defining property is that it is *self*-assessment, performed by the owner, and therefore not independent ([banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 6.1 owns the mechanics). |
| **Assurance map** | The matrix that states, for each material risk or control, who assures it, by what method, at what depth and at what frequency - the one artefact that makes overlaps and gaps visible at once ([banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 6.4). |
| **Model risk** | The potential for adverse financial consequences from decisions made on model output, where magnitude reflects inherent risk in the context of model materiality, meaning exposure and purpose (SR 26-2's framing; [Sec. 7](#7-where-the-risk-actually-gets-recorded-three-registers-three-thresholds-and-the-gap)). |
| **Control envelope** | The declared operating range within which a model's output is considered acceptable: input domain, population definition, tolerance bands, refusal behaviour and change triggers. Defined fully in [Sec. 3](#3-what-a-control-means-for-a-probabilistic-subject-the-envelope-not-the-output). |
| **Independence** | The property that the party forming the conclusion has no stake in it: not the builder of the thing being tested, not the approver of the instrument used to test it, and not the beneficiary of a particular answer. The property this guide argues is structurally at risk in [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail). |

### 1.3 The measured gap

The repository is not short of writing about AI governance. It is short of writing about AI governance *for the control function as subject*. That claim is measurable rather than rhetorical, and the measurements are these, taken against this repository on 2026-12-11 across 702 markdown files:

| Measure | Files matched | Note |
|---|---|---|
| `RCSA` (word-boundary) | **14 files**, 79 occurrences repo-wide | The control function's core working artefact, in a repository of 702 markdown files |
| `control function` | **20 files** | Includes control-theory and access-control senses; see [Sec. 1.4](#14-why-the-counts-mislead) |
| `AI governance` | **86 files** | Most are technical AI guides using the phrase in passing |
| `three lines` | **49 files** | The vocabulary is everywhere; the operating consequences for the second line's own tooling are not |

All four counts were taken before this guide existed, which is why re-running them today returns one more file in every row: this one. The sharper measurement is inside the one guide that owns AI governance. In [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md), which runs to 707 lines:

| Pattern inside that guide | Count |
|---|---|
| `control function` or `second line` | **25** |
| `three lines` | **17** |
| `model risk` or `SR 11-7` | **34** |
| `RCSA` or `risk and control self` | **0** |
| `control testing` | **0** |

Read that table twice. The repository's AI governance guide discusses the second line twenty-five times and names the second line's core working artefact, the RCSA, zero times. It names control testing zero times. It is a guide about how a bank governs AI that says a great deal about who oversees and nothing about the machinery by which overseeing is done. That is not a criticism of the guide - it declared its scope honestly and covered it - it is the measurement of the space this guide occupies.

### 1.4 Why the counts mislead

Crude term counts are the cheapest form of lying with numbers, and the figures above are only usable with three warnings attached.

The first is polysemy. `control function` matches three unrelated things: the second line of a bank, the transfer function of a control system in engineering, and role-based access control in security architecture. A count of twenty files is not a count of twenty files about the second line. `AI governance` matches eighty-six files, most of them technical AI guides that use the phrase once to gesture at something they do not cover. Only the control-function sense counts for the claim being made, and that sense must be read for, not grepped for.

The second is that absence of a term is not absence of a concept. A guide can discuss self-assessment without the acronym. The zero counts for `RCSA` and `control testing` in the governance guide are meaningful because that guide's subject matter would ordinarily produce those words, not because a missing string proves a missing idea.

The third is that the numbers move. They were taken on one date against one tree; a later pass would produce different figures and the argument must not depend on the decimals. What the numbers support is a direction, not a precise quantity: the repository is dense in AI governance and thin in the operating discipline of the function that performs it. The rest of this guide is the argument that the thinness matters, and it does not rest on the counts.

### 1.5 The thesis, in two halves

The thesis is stated once here and developed for the remaining fifteen sections.

> **AI risk governance for control functions has two halves. The first is governing the AI the business uses, and it is a control-design problem: the familiar work of assessing risk, selecting controls, and testing them, applied to a subject whose output is not deterministic. The second is governing the AI the control function itself uses, and it is an independence problem: because a second line that automates its own testing with a model it also approved has begun to review its own work.**

The first half has a method, even if the method needs adaptation ([Sec. 3](#3-what-a-control-means-for-a-probabilistic-subject-the-envelope-not-the-output)). The second half has no settled method at all, and [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail) argues that the mitigations in circulation make the problem visible without closing it. A programme that does the first half well and the second half not at all is the normal state of the industry, and it is a programme that governs everyone's AI except its own.

### 1.6 The boundary, declared by name

This guide takes the control function as its operating subject and refuses to duplicate its neighbours. The boundary is declared by name, with what each neighbour owns.

| Neighbour guide | What it owns (not restated here) | How this guide uses it |
|---|---|---|
| [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) | The **instrument landscape** (Sec. 2-4), **the three lines adapted to AI** (Sec. 5), **model-risk integration and the committee lattice** (Sec. 6), **lifecycle gates and artefacts** (Sec. 7), **data and third-party AI governance** (Sec. 8), **the regulatory mapping for a bank** (Sec. 9) | Cited as the governance layer this guide sits beneath; its measured blind spot is the subject of [Sec. 1.3](#13-the-measured-gap) |
| [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) | **The register**: the failure-mode inventory (Sec. 3), the controls that do the work (Sec. 4), the evidence and audit question (Sec. 5), rating and appetite (Sec. 6), three lines and ownership (Sec. 7) | The register is where half of this guide's findings must land; [Sec. 7](#7-where-the-risk-actually-gets-recorded-three-registers-three-thresholds-and-the-gap) argues it does not |
| [banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) | **GRC operations**: the three lines as a working relationship (Sec. 2), the compliance operating model (Sec. 3), regulatory change (Sec. 4), control design (Sec. 5), **control testing, RCSA and the assurance map** (Sec. 6), the third line (Sec. 7), issue management (Sec. 8), KRIs (Sec. 9) | The machinery this guide assumes; [Sec. 4](#4-ai-inside-the-control-functions-own-workflow) and [Sec. 6](#6-rcsa-with-an-ai-population) ask what a model does to it |
| [banking/agentic_grc_guide.md](./agentic_grc_guide.md) | Agentic governance and the agentic-GRC paradox, including the loop where agents do GRC work (Sec. 6-7), evidence and the audit trail (Sec. 8) | The nearest existing treatment of the loop; this guide's [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail) is the control-testing-specific case of it |
| [banking/risk_management_models_guide.md](./risk_management_models_guide.md) | The model-risk discipline and validation lineage (Sec. 9), ML in risk (Sec. 10) | The discipline the tester's own model should enter and, per [Sec. 7](#7-where-the-risk-actually-gets-recorded-three-registers-three-thresholds-and-the-gap), does not |

So the arrangement is: the governance guide owns the layer above, the register guide owns the destination, the GRC guide owns the operating machinery, and this guide owns the one question none of them asks - whether the function doing the assuring can still assure once it is itself a model operator. Nothing here restates a neighbour's content. Where a neighbour owns a mechanism, this guide names the section and moves on.

---

## 2. The Two Halves: Governing AI, and Governing the Control Function's AI

### 2.1 The sentence that hides a second sentence

Almost every AI governance scope statement a bank writes says something like: *this framework governs the AI systems used by the bank in the delivery of its products and services.* It is a reasonable sentence. It is also a sentence with a hole in it, and the hole is exactly the size of the function that wrote it.

Read the sentence as a set. "AI systems used by the bank" is a set that contains the credit model, the chatbot, the fraud scorer, the document extractor in operations. Does it contain the review assistant that the compliance function bought last quarter? Formally, yes - compliance is part of the bank. Practically, no, because nothing in the intake, the tiering, the approval gate or the inventory was designed to catch a tool that the oversight function acquired for its own use, from a vendor, on a departmental budget, to make its own testing faster. The scope statement covers the tool in principle and misses it in every operational particular.

That is the failure of framing this guide exists to name. **An AI governance programme that scopes "AI used by the bank" and does not scope "AI used by the people who check the bank" has a hole exactly where its own credibility lives.** The programme's authority rests on the claim that someone independent is checking. If the checking is done with an ungoverned instrument, the claim is unbacked at precisely the point it is being relied upon.

### 2.2 The asymmetry: a design problem and a structural problem

The two halves are not the same kind of problem, and treating them as one is why the second half is neglected.

**Half one - the AI the business uses - is a design problem with a known method.** You assess the risk, you select controls, you test them, you monitor, you report. The method predates AI: it is the control-design and control-testing discipline that [banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 5-6 sets out and that every bank already runs. AI changes the subject matter of the method - the control cannot be a pass/fail predicate over a nondeterministic output, which is the whole argument of [Sec. 3](#3-what-a-control-means-for-a-probabilistic-subject-the-envelope-not-the-output) - but it does not change the shape of the work. There is a right answer to "what control should sit over this model", or at least a defensible one, and a reviewer can be argued out of a bad answer.

**Half two - the AI the control function uses - is a structural problem with no settled method.** The question is not "is this tool any good". The question is "does the use of this tool preserve the independence that makes the control function's conclusion worth anything". That is a question about the arrangement of approval, ownership, evidence custody and challenge among functions - not about the tool's accuracy. There is no equivalent settled method. No framework in the repository tells you how a second line should approve a model it will then rely on. No regulator whose text was opened in this pass addresses it ([Sec. 14](#14-what-could-not-be-verified)). The arrangements in [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail) are the best available and each of them fails somewhere.

The asymmetry explains the neglect. A design problem can be delegated to a competent team and comes back solved. A structural problem has no team to delegate it to, no template to fill in, and no obvious moment at which it is "done" - so it does not get scheduled, and the programme ships with half one complete and half two unstarted.

### 2.3 Why the same artefacts cannot serve both

The temptation is to say: we already have a register, an RCSA, a testing plan and an assurance map. Point them at the control function's tools and the second half is covered cheaply.

It is not, and the reason is that each artefact carries an assumption about who is speaking that the second half breaks.

- **The register** assumes an owner who is accountable for a risk they take. For the tester's own tool, the owner of the risk and the party benefiting from the tool's output are the same team. A register row owned by the team that relies on the tool records a risk the team has every incentive to rate low.
- **The RCSA** assumes a process owner assessing their own process, with the second line checking the assessment. For the second line's own tool, there is no independent second line: the assessor and the assessed are the same function ([Sec. 6](#6-rcsa-with-an-ai-population)).
- **The testing plan** assumes a tester independent of the tested. When the tester's instrument is a model the tester approved, the plan tests the first line with a tool whose own assurance is self-granted ([Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail)).
- **The assurance map** assumes it can name an assurer for each risk. For the second line's tooling, the honest cell reads "nobody independent", and an assurance map that prints that cell is doing its job - but only if someone thought to put the tool on it.

So the artefacts can serve both halves only with an **explicit split**: a separate scope, a separate owner-of-record outside the relying team, a separate approval route, and a separate evidence chain. The split is the whole content of [Sec. 10](#10-the-second-halfs-design-rule). Without it, reusing the artefacts produces the appearance of coverage and none of its substance, because every artefact is quietly answering a question about a party that is not the one at risk.

### 2.4 What the collapse looks like from inside

A bank that has collapsed the two halves does not experience it as a gap. It experiences it as success. The AI governance programme has an inventory, a risk taxonomy, a committee, a gate process, quarterly reporting and a clean audit opinion on its design. The control function has faster testing, better coverage, and a dashboard. Both look like progress, and both are progress - on half one.

The collapse is invisible because the second half has no natural owner. Half one has the AI governance office, the model risk function, the business sponsors. Half two has, at best, a control-testing head who does not think of their sampling tool as a model, and at worst nobody. The absence of an owner is not noticed as an absence, because nothing in the reporting asks the question that would reveal it. That is the mechanism by which a programme governs AI beautifully and never asks whether the assurance function can still assure: not by deciding to skip the question, but by never having a forum in which it is asked.

---

## 3. What a Control Means for a Probabilistic Subject: The Envelope, Not the Output

### 3.1 The predicate that no longer holds

A traditional control asserts a testable predicate over a process. *Every payment above the threshold has two approvals before release.* *Every reconciliation is signed by someone other than the preparer.* *Every new counterparty is screened against the sanctions list before onboarding.* Each of these is a statement about a population of instances, and for each instance the statement is either true or false. The control test is a sampling exercise: draw instances, check the predicate, count exceptions. The logic is clean because the subject is deterministic - the same input, run again, gives the same answer, so a passing sample means something about the population.

A model produces a different output on a different day. Ask the same question twice and get two answers; the classifier that scored a document 0.91 yesterday scores it 0.84 today after a provider update; the summariser phrases the same finding differently each time it is asked. The predicate *the output is correct* cannot be asserted over an individual instance, because there is no stable individual instance to assert it over, and it cannot be asserted over the output distribution in the way a payment process can, because the distribution moves.

This is the technical core of half one, and it is where most AI control language fails. The control does not disappear. What changes is its **subject**: the control moves from the output to the envelope around the output.

### 3.2 Four substitutions

Four substitutions replace the pass/fail predicate. Each is a real design decision with a cost, not a rhetorical comfort.

**(a) A bounded output space instead of an exact output.** The control asserts that outputs fall within a declared operating envelope: this input domain, this population, these tolerance bands, this refusal behaviour. The control is satisfied when the output is *inside the envelope*, not when it equals a specific value. This is the single most important shift, and [Sec. 3.4](#34-what-the-envelope-contains) sets out what an envelope must contain to be worth anything.

**(b) Monitored distribution instead of pass/fail.** Because no individual output can be declared correct, the control watches the *shape* of outputs over time: drift in the score distribution, a rising refusal rate, a change in the mix of categories the model assigns, a shift in the length or structure of generated text. The control's question changes from "did this instance pass" to "is the distribution still the one the envelope was derived from". Monitoring is the operating form of the envelope, and monitoring without an envelope is the anti-pattern in [Sec. 11](#11-the-failure-modes) FM-2.

**(c) Evidential samples instead of exhaustive populations.** Where a population of model outputs must be examined, the examination is a sample, and the sample must carry a **stated sampling basis**: what population it was drawn from, on what logic, at what size, and why that size supports the conclusion being claimed. A sample with no stated basis is not evidence of anything except that someone looked at some outputs. [banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 6.3 sets out why the gap between "operated in the sampled instances" and "operated throughout" is where testing rhetoric overreaches; the model case widens that gap because the population itself is partly constructed by the model.

**(d) The honest admission.** A control over a model is a control over its **envelope**, not over its output. This must be said in the control description itself, not buried in a methodology appendix. A control owner who believes their control asserts something about individual outputs will design evidence that cannot support the claim, and an auditor who believes it will accept evidence that does not.

### 3.3 The consequence for control language

The substitutions have a direct consequence for how a control is written, and it is the most practically useful thing in this section.

*The model is accurate* is not a control objective. It is a property claim, it is unverifiable at the level of an individual output, and it names no assertion an auditor could test. *The model is monitored* is not a control objective either - it names an activity, not a threshold, a response, or a record ([Sec. 11](#11-the-failure-modes) FM-2).

The control objective that survives is a statement about the envelope and the response to leaving it:

> **Outputs stay inside the declared envelope, and excursions outside it are detected and escalated within N.**

Every clause of that sentence is testable. The envelope is a document. "Inside" is a defined comparison. "Detected" is a monitoring record. "Within N" is a time bound. "Escalated" is a route with a named recipient. An auditor can ask for the envelope, the monitoring log, the list of excursions, and the disposition of each, and can determine whether the control operated without ever forming a view on whether the model is "accurate" - which is not the auditor's question and never was.

### 3.4 What the envelope contains

An envelope that is a paragraph of prose is decorative. A usable envelope has five components, and each exists because its absence produces a specific failure.

| Component | What it states | What fails without it |
|---|---|---|
| **Input domain** | The kinds of input the model was validated on and is permitted to receive: document types, languages, customer segments, transaction ranges, query intents | The model is applied to inputs outside its validation and the envelope silently does not cover them; nothing detects that the input changed |
| **Population definition** | The population the model's outputs are claims about, and how membership is determined | The sample is drawn from a population nobody defined, so the conclusion is about an unknown set ([Sec. 8](#8-the-evidence-question-what-a-control-owner-can-actually-show)) |
| **Tolerance bands** | The acceptable range for each monitored metric, and the thresholds at which an excursion is declared | Monitoring produces numbers with no line between normal and not, so every reading is either fine or a crisis |
| **Refusal and abstention behaviour** | What the model does when it is outside its domain: decline, escalate, return a low-confidence flag | The model answers confidently where it should abstain, and the failure is invisible because a confident wrong answer looks like a right one |
| **Change triggers** | The events that require the envelope to be re-derived: model version change, provider update, corpus change, population shift | The envelope describes a model that no longer exists ([Sec. 3.5](#35-the-envelope-that-is-never-re-derived)) |

The envelope is therefore a claim about a model at a version, applied to a population, with a defined response to the edges. It is not a description of the model's quality. It is the specification against which the control is tested.

### 3.5 The envelope that is never re-derived

An envelope derived once, at validation, and never revisited is the most common decorative artefact in AI control documentation. It is decorative because the thing it describes has moved.

The model's version changed with a provider update nobody in the bank controlled. The corpus was refreshed and now contains documents from a period the validation set never saw. The population shifted - a new customer segment onboarded, a product launched, a policy changed the definition of the thing being classified. In each case the envelope continues to be cited as if it still bounded the current system. The control test passes against a stale envelope and the pass is meaningless, because the envelope is answering a question about last year's model.

The design rule that follows is that the envelope carries a **derivation date and a version binding**, and that the change triggers in [Sec. 3.4](#34-what-the-envelope-contains) are themselves a monitored control. An envelope without a re-derivation trigger is an assertion about the past dressed as a control over the present.

### 3.6 The limit, stated honestly

The envelope has a limit that must be said plainly rather than mitigated away: **an envelope is a claim about the past distribution.** It is derived from what the model was observed to do on data that existed when it was derived. A control resting on it fails silently when the population shifts, because the envelope still describes the old population and the monitoring still compares against the old bands. The excursions that would reveal the shift are exactly the ones the stale envelope calls normal.

That is the drift problem, and this guide does not re-derive it. The drift mechanism, its types, detection methods and mitigation are owned by [technology/ai_llm/ai_agent_drift_guide.md](../technology/ai_llm/ai_agent_drift_guide.md), and the register entry that carries it is in [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) Sec. 3. What matters here is the consequence for control design: an envelope control is only as good as its change triggers, and a bank that treats the envelope as a fixed specification rather than a perishable one has a control that reads green while the thing it bounds has left.

---

## 4. AI Inside the Control Function's Own Workflow

### 4.1 The map, before the argument

Before arguing about independence ([Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail)), it is worth being concrete about where the control function actually puts a model. Five areas account for most of the real deployments observed in the shape of the work, and each has a three-part consequence: something it genuinely improves, something it merely accelerates while looking like improvement, and something it silently degrades. The distinction matters because the first column is the business case, the second column is what the vendor demo shows, and the third column is what the audit finds two years later.

| Workflow area | What it genuinely improves | What it merely accelerates | What it silently degrades |
|---|---|---|---|
| **Compliance monitoring and surveillance** | Coverage of unstructured channels that no rule could reach | Alert triage, by ranking and summarising | The definition of "alert", when the model's notion of suspicious displaces the policy's |
| **Control testing and sample selection** | Stratification and coverage of rare populations | Fieldwork, by extracting and pre-filling | The audit trail of *why* a sample was chosen; a biased control can be laundered into a passing test |
| **Issue triage and deduplication** | Consolidation of near-duplicate findings across functions | Routing to owners | The taxonomy, when the model's clusters become the issue hierarchy |
| **Regulatory change impact analysis** | Recall over long texts and many instruments | First-pass mapping of change to controls | The negative case: what the model does not mention, nobody assesses |
| **Risk reporting and narrative drafting** | Consistency of format and terminology | The deck, and the time to produce it | The reasoning, because the narrative is generated from the same data it is meant to interrogate |

Each row is developed below, and the fifth is developed at length because it is the one that dissolves the distinction between the control function's working papers and its conclusions.

### 4.2 Compliance monitoring and surveillance

**What it genuinely improves is coverage.** A surveillance rule set can only catch what someone thought to write a rule for. A model reading unstructured text - complaints, emails, chat transcripts, call notes, advisory correspondence - can surface patterns nobody specified in advance, and it does so across channels that were previously sampled by hand or not at all. This is a real gain and it is not a speed gain: it is the difference between monitoring a population and monitoring a sample of convenience.

**What it merely accelerates is triage.** Ranking alerts by likelihood and summarising each one before a human reads it makes the same alert queue move faster. Useful, but it consumes the same population and produces the same dispositions; the function is faster, not different. It is worth saying that a good triage model can *feel* like better surveillance, because the alerts that reach a human are the interesting ones - but the population of alerts is unchanged, and if the alert definition is wrong, triage makes the wrong queue more efficient.

**What it silently degrades is the definition of the alert.** A surveillance rule is a policy statement in executable form: this pattern, at this threshold, is reportable. A model does not have a policy, it has a notion of the suspicious derived from labelled examples that encode someone's judgment at a point in time. When the model's ranking becomes the operative definition - when what a reviewer sees is "the model's top 200" rather than "the alerts that meet the policy's criteria" - the policy has been replaced by a statistical proxy, and nobody decided to replace it. The degradation is silent because the output looks like surveillance and the volume looks manageable. The control question this produces is [Sec. 8](#8-the-evidence-question-what-a-control-owner-can-actually-show)'s: can the function show that the policy's definition, not the model's, determined what was reviewed?

### 4.3 Control testing and sample selection

**What it genuinely improves is stratification.** A sample drawn by hand from a control population tends to over-represent the instances that are easy to find and easy to read. A model can stratify on features the tester cannot easily enumerate - complexity, channel, product mix, exception history - and can deliberately reach rare populations that a random sample would touch once in a thousand draws. For a control whose failures concentrate in a thin slice of the population, this is the difference between a test that can find the problem and one that cannot.

**What it merely accelerates is fieldwork.** Extracting fields from documents, pre-populating a test script, summarising a population before a tester reads it: all of this compresses the hours per instance. It is genuine labour saving and it changes nothing about the conclusion's basis.

**What it silently degrades is the audit trail of why the sample was chosen.** This is the failure that [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail) and [Sec. 12](#12-the-cymbal-bank-worked-example) are built around, so it is stated precisely here. A test conclusion rests on a sample, and a sample rests on a selection rationale. When a model selects, the rationale is a model output, and unless the workflow retains it - the features used, the ranking, the strata, the seed - the tester cannot say why these instances and not others. The second half of the degradation is worse than the missing record: a selector that favours easy-to-test instances produces a **higher pass rate that measures the selector rather than the control**. A weak control can be laundered into a passing test by a selector that quietly avoids the instances where it fails. Nothing in the workflow is dishonest; the sample is real, the tests are real, the passes are real. Only the population is a fiction.

### 4.4 Issue triage and deduplication

**What it genuinely improves is consolidation.** The same underlying weakness is typically recorded three times by three functions in three vocabularies. A model that clusters near-duplicate findings produces one issue where there were three, which is the precondition for fixing it once. This is real: duplication is one of the largest sources of wasted remediation effort in a bank.

**What it merely accelerates is routing.** Sending each finding to the plausible owner faster is a queue improvement.

**What it silently degrades is the taxonomy.** An issue taxonomy is a governance structure: it determines what gets reported to which committee, what counts as a recurring theme, and which root causes are visible. When the model's clustering becomes the operative hierarchy - because the clusters are what the dashboard shows - the taxonomy has been redetermined by an unsupervised algorithm's notion of similarity. Two findings that the taxonomy separates for good reason (a control design failure and a control operation failure, say) may be merged because their text is similar, and a genuine recurring theme may be split because the model found two clusters. The degradation is invisible because the resulting hierarchy looks tidier than the one it replaced, and tidiness is the property the audience rewards.

### 4.5 Regulatory change impact analysis

**What it genuinely improves is recall over long texts.** A rule change arrives as a hundred pages, and the question is which of the bank's controls it touches. A model reading the whole instrument against the control library will surface candidate mappings that a human reading under time pressure would miss, particularly in the parts of the text nobody expects to matter.

**What it merely accelerates is the first-pass mapping.** Producing a draft impact assessment in an hour rather than a week is a real saving and it front-loads the human's work onto judgment rather than search.

**What it silently degrades is the negative case.** An impact assessment is as much a statement about what is *not* affected as about what is: the value of the artefact is that it certifies the parts of the control library that need no change. A model produces positive mappings - these clauses touch these controls - and says nothing about the clauses it did not surface. The reader sees a list and infers completeness. **What the model does not mention, nobody assesses**, because the artefact's shape implies the survey was exhaustive when it was a retrieval. The control that would fix this is a documented negative-case review: an explicit step in which a human states which parts of the instrument were considered and found not to map. Almost no workflow has that step, because the artefact that would prompt it is the one the model produced.

### 4.6 The subtle one: the narrative that records its own oversight

**What it genuinely improves is consistency.** Risk narratives drift in structure and vocabulary across quarters and across functions, which makes trend reading unreliable. A model drafting from a template produces a stable shape, consistent terminology, and comparable sections quarter to quarter. That is a genuine improvement in the artefact's usefulness.

**What it merely accelerates is the deck.** Time from data close to committee paper falls, and the paper is better formatted.

**What it silently degrades is the reasoning, and the mechanism deserves care.** A risk narrative is not a description of the data; it is an *interrogation* of the data. Its function in the governance chain is to state what the numbers mean, which requires the author to hold a view about whether the numbers are believable. When the narrative is generated from the same data the narrative is meant to interrogate, the interrogation is performed by a process that has no view - it has a distribution over plausible sentences. The output is fluent, internally consistent, and derived from the same source as the figures it is supposed to challenge. Nothing in it is false. Its failure is that it cannot disagree with the data, and disagreement is the only thing a risk narrative is for.

Then the sharper point, which is the reason this subsection is longer than the others. **A model that drafts the risk narrative is drafting the record of its own oversight.** The narrative is the artefact in which the control function states what it found and what it concluded. If the drafting model is itself a control-function instrument, then the document recording the oversight of the AI estate is produced by an AI the control function did not assess as such. And the only surviving evidence that a human exercised judgment over the draft is the **reviewer's edits** - the diff between what the model wrote and what was issued. If the workflow leaves no diff, the human's contribution is unprovable: the record shows a name against a document, and a name is not a judgment ([Sec. 9](#9-human-oversight-that-is-not-oversight)). This is the case that makes the second half unavoidable, and it is the case [Sec. 12](#12-the-cymbal-bank-worked-example) turns into a finding.

---

## 5. The Independence Problem: The Loop, Three Arrangements, and Where the Mitigations Fail

### 5.1 Assurance is a chain, not a conclusion

An assurance conclusion is not a fact about the world; it is a claim made by a party, and its worth depends on the chain that produced it. The chain has a structure that every audit discipline recognises:

- the **tester** must be independent of the **tested** - the party forming the conclusion must not own or operate the thing examined;
- the **approver** must be independent of the **builder** - the party certifying an instrument must not have built it;
- the **evidence** must be produced by someone with no stake in the conclusion - a record created by the party that benefits from a favourable reading is not evidence, it is advocacy with a timestamp.

Break any link and the conclusion is not wrong, it is *unauthorised*: it may be perfectly accurate and still not be something the bank can rely on, because no one in the chain had a reason to find the opposite. This is why the three lines exist as separate functions rather than as three job titles ([banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 2, Sec. 6.2), and it is why the AI governance guide's design rule - no second-line function that both builds standards and validates against them ([technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) Sec. 5.5) - is stated as a rule rather than a preference.

### 5.2 The new node

When a control function tests controls **with a model**, the chain acquires a new node. The tester is still independent of the tested, the evidence is still produced by the testing team. But the *instrument* the tester used has an owner, an approver and a validation history of its own, and that instrument sits between the tester and the conclusion.

The chain therefore now reads: the tester must be independent of the tested, the tester's instrument must be fit for purpose, and the instrument's approval must be independent of the tester. That third link is the one nobody designed, because nobody thinks of **model approval as part of testing**. Model approval is a model-risk activity that happens in a different committee, on a different cycle, with a different vocabulary. Control testing is a GRC activity that happens in the testing plan. The two meet only in the tool, and the meeting is unrecorded.

**And the node may be one the second line itself approved.** The second line typically contains, or is closely coupled to, the model risk function that approves models. A control-testing team inside the second line that uses a model approved by the second line's own model committee has closed the chain into a loop: the party that certified the instrument is the party relying on it, and the test result is **self-certified**.

### 5.3 Arrangement A: a model it did not approve and does not own

The control function uses a model built and approved elsewhere - a platform tool approved by model risk for a business use case, a vendor product validated by a third party, a model owned by another function.

This is the **acceptable arrangement, with conditions**. Independence is preserved in principle: the approver is not the user, and the chain has no loop. But the conditions are not decorative, and a bank that adopts the arrangement without them has independence on paper and dependency in practice. The conditions are five:

| Condition | Why it is required |
|---|---|
| **Documented reliance** | The control function records that its conclusion depends on an instrument approved for a different purpose; the reliance is explicit, not implicit in a tool someone installed |
| **Access to validation** | The tester can read the validation report and the envelope, so the reliance is informed rather than blind |
| **Notification of change** | The owner must tell the tester when the model changes version or behaviour, because a changed instrument silently invalidates prior test conclusions |
| **Right to challenge** | The tester can dispute the instrument's fitness for the testing purpose without needing the owner's permission |
| **Exit route** | A documented path to stop using the instrument and re-perform or fall back, so dependency is a choice rather than a trap |

Note what the arrangement does *not* give the tester: control over the instrument's envelope, its monitoring or its change cadence. Those sit with the owner. So the arrangement preserves independence by making the tester a **reliance party** - and a reliance party's assurance is only as good as the owner's diligence. That is a real weakness, but it is a weakness that can be named and monitored, which is more than can be said for the next two arrangements.

### 5.4 Arrangement B: a model it approved - the loop

The control function uses a model that its own approval body certified. This is the case most programmes miss, and it is missed for a structural reason: the approval and the use happen in different systems, different committees and different quarters, so no single artefact shows them together.

The loop is precise. Let the second line contain both the model risk approval function and the controls-testing function, which is the normal organisation. Then:

1. the testing team proposes an instrument - a sampling model, a document classifier, an alert ranker;
2. the model risk function inside the same second line approves it, applying the ordinary validation standard;
3. the testing team uses the approved instrument to test the first line's controls;
4. the test results feed the assurance map and the committee reporting.

At step 2 the approver and the beneficiary are the same function. The approval is **self-serving** in the precise sense that a favourable approval makes the function's own work easier, and there is no party in the loop with an interest in refusing. At step 3 the instrument's fitness is assumed because it was approved at step 2, and it was approved by the party that wanted it. The test result is therefore **self-certified**: the second line has issued a conclusion about the first line, resting on an instrument the second line approved for its own use.

Nothing in this sequence requires anyone to behave badly. The validation may be genuinely rigorous; the model may be genuinely good. The problem is not quality, it is **structure**: the arrangement removes the possibility of a party saying no, and an assurance conclusion depends on that possibility more than on the competence of the assurer. This is the same conflict SR 26-2 gestures at when it requires clear roles "including with respect to potential conflicts of interest (e.g., misalignment of incentives between different reporting lines, such as model development and validation groups)" - the guidance names the development/validation split; it does not name the approval/use split inside the second line, which is the one this arrangement creates.

### 5.5 Arrangement C: a model supplied or tuned by the audited function

The first line, or a vendor acting for it, supplies or tunes the model the second line uses to test it. A business unit offers its own analytics team's classifier "to help compliance test faster". A vendor configures the review tool on the bank's data as part of the deployment.

This is a **direct conflict**, and it is the worst of the three because it is the least visible. The tested party contributes the instrument of its own testing. Whatever the goodwill involved, the instrument's selection behaviour was shaped by a party with an interest in the sample being favourable, and the second line cannot demonstrate otherwise - it did not build the thing, did not validate it, and often cannot inspect it. ([Sec. 12](#12-the-cymbal-bank-worked-example) is an instance of arrangement B rather than C: the approval existed, which is what makes the case look defensible from inside.)

The distinguishing feature from Arrangement B: in B the loop is closed by the second line's own approval, which at least means a validation happened. In C there may have been no independent validation at all, and the second line's conclusion rests on an instrument whose provenance is the party being examined.

### 5.6 The three arrangements side by side

| | **A: approved elsewhere** | **B: approved by the user** | **C: supplied by the tested** |
|---|---|---|---|
| Independence of the instrument's approval from its use | Preserved | **Lost** - same function | **Lost** - and the approver is the audited party |
| Who bears diligence over the instrument | Its owner (with the conditions in [Sec. 5.3](#53-arrangement-a-a-model-it-did-not-approve-and-does-not-own)) | The user, i.e. the beneficiary | Nobody clearly |
| What the test conclusion actually asserts | That a valid instrument was applied | That the function approved its own tool and then trusted it | That the tested party's instrument found the tested party acceptable |
| How visible the problem is | Visible - the reliance is documentable | **Invisible** - split across two committees and two quarters | Invisible - the provenance is a project decision, not a governance record |
| Recoverable? | Yes, with the five conditions | Only by moving the approval out of the function | Only by discarding the instrument |

### 5.7 The mitigations, and where each fails

Every bank that has noticed the loop has reached for one of six mitigations. They are listed here with the failure mode of each, because a mitigation presented without its failure mode is a comfort, not a control.

**1. Separate approval by another function.** Move the approval of the tester's model to a function outside the testing team - model risk, or an independent validation group. *Where it fails:* when the approver lacks the technical capacity to challenge the instrument. A committee that cannot interrogate a sampling model's selection behaviour approves what it is shown, and the approval becomes a **signature** ([Sec. 9](#9-human-oversight-that-is-not-oversight)). Separation of the signature is not separation of judgment.

**2. A second, independently sourced model as a challenger.** Run a challenger model and compare. *Where it fails:* when both models share training data, the same foundation model, or the same vendor. Two models trained on the same corpus and built on the same base model agree because they are the same model twice, and **agreement is not corroboration**. This is the most seductive mitigation because it produces a number - a concordance rate - that looks like evidence of independence and is evidence of correlation.

**3. Separate evidence custody.** Put custody of the test evidence outside the testing team - a GRC platform, an evidence vault, an independent record-keeper. *Where it fails:* when the same platform produces and stores the evidence. If the selection model runs inside the platform that also holds the evidence, custody is a permission setting, not a separation; the party that could alter the record administers the record.

**4. External assurance or third-party review.** Bring in an external firm to review the testing approach and the instrument. *Where it fails:* on three grounds. Cost and **cadence** - external review is periodic, while the loop is continuous, so the review attests to a moment and the loop runs on either side of it. The third party's **own model dependency** - the reviewer increasingly uses models to review, so the independence being purchased is itself an unexamined instrument. And scope: a review of the methodology is not a review of each use, and it is the uses that produce the conclusions.

**5. Rotation and segregation of duties.** Rotate staff between building the instrument and using it; separate the roles. *Where it fails:* when the population of qualified people is small enough that rotation is **theatre**. In a specialist function of eight people, everyone has touched everything, and rotation re-arranges the same knowledge without creating a party with an independent view.

**6. Audit of the tester's tooling by the third line.** Internal audit examines the testing team's instrument and its use. *Where it fails:* partly, and it is the strongest of the six. It audits **the tool, not each use** - it can conclude that the instrument is fit and the workflow is designed correctly, while individual conclusions still rest on unexamined selections. And the third line may itself rely on models, in which case the auditor of the loop is inside a loop of its own. Its real value is that it makes the arrangement visible in the audit committee's minutes, which is not nothing: visibility is the precondition of every other fix.

### 5.8 The honest position

**None of these closes the loop.** Every one of them either separates a signature from a judgment, substitutes correlation for corroboration, buys periodic comfort for a continuous exposure, or depends on a population of people large enough that independence is possible. What they do is make the loop **visible** - and visibility is what allows a bank to state its position rather than assume it has none.

The honest position is therefore three statements, and this guide makes all three:

1. The arrangements are **unsettled**. No regulator whose text was opened in this pass addresses AI in control testing, sample selection by model, or assurance over a control function's own AI ([Sec. 14](#14-what-could-not-be-verified)). The absence of guidance is not permission; it means the bank is inventing its position.
2. Different regulators, if and when they opine, will plausibly accept **different answers** - some favouring separation of approval, some favouring disclosure of reliance, some favouring external challenge. A bank operating across jurisdictions should expect to hold more than one arrangement.
3. The defensible position today is not a claim that independence is preserved. It is a **documented statement of which arrangement applies to which instrument, what the residual conflict is, and what evidence exists that the conflict was managed**. A bank that can produce that statement is in a materially better position than one that believes it has no conflict because it never looked.

---

## 6. RCSA with an AI Population

### 6.1 What changes when the process has a model in it

The RCSA is the first line's structured self-assessment: identify the process, name the risks to its objectives, map the controls, score inherent and residual, commit to actions ([banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 6.1). Its value comes from a specific epistemic situation: a human who runs a process is asked what can go wrong with it, and answers from experience of the failures that have happened and the near-misses that almost did.

Three things about that situation change when a model is in the process, and only the third is usually noticed.

The first is that **the assessment is no longer a human's self-report about a human's process.** It is a human's account of a process in which a non-human actor performs the substantive step. The assessor did not see the model's reasoning, cannot reproduce the outputs it produced last month, and in the agentic case did not even observe each action. The self-report is therefore a report about *the process around* the model, plus an inference about the model, and the two are recorded in the same row as if they were the same kind of claim.

The second is that **some process owners are agents.** Where an agent performs a workflow - triaging alerts, drafting responses, assembling the testing pack - the accountable human remains accountable, but the actor whose behaviour the RCSA is supposed to describe is not the person filling in the form. This is not a reason to abandon the RCSA; it is a reason for the RCSA to distinguish the control *the human operates* from the control *the agent embodies*.

The third, and the one that decides whether the RCSA is worth anything: **who assesses.** The answer must be the accountable human in the first line, not the model owner's vendor and not the AI centre of excellence. A vendor's assessment of its own product is marketing with a control column. An assessment performed by the team that built the tool is a design document, not a self-assessment of operational risk. The RCSA belongs to the party that carries the consequence.

### 6.2 Residual risk when the control is a prompt

Consider the most common AI control in the estate: a prompt that instructs a model to check something - to confirm a document contains the required disclosure, to flag an email that appears to promise a return, to review a client file for suitability evidence. The RCSA row typically reads: *control: AI review of the client file for suitability evidence; residual: low.*

The residual is wrong, and it is wrong in a specific way. **Residual risk is not reduced by the prompt existing.** The prompt is a configuration, not a control operation. What reduces risk is the evidence that a competent party examined the prompt's output and did something with it: a reviewer who saw the flagged and unflagged cases, whose disposition is recorded, and whose disagreements with the model are visible. A prompt with no reviewer is an automated opinion with no accountability attached; a prompt with a reviewer who signs without checking is [Sec. 9](#9-human-oversight-that-is-not-oversight).

So the residual question for an AI control is always the same question: *what is the evidence that a human checked the output, and where is it recorded?* If the answer is "the model runs every night", the control is monitoring, not review, and the residual should be rated as if the control did not exist.

### 6.3 "The control is the model" produces an untestable RCSA

This is the central argument of the section. An RCSA entry must name two things to be usable: an **assertion** and a **test**. The assertion is what the control claims to achieve, stated so that it could be false. The test is how someone independent would determine whether it held.

*The model handles it* names neither. It has no assertion, because "handles" is not a predicate. It has no test, because there is nothing to examine except the model, and examining the model is validation, not control testing. An RCSA built from such rows is not a weak RCSA; it is a document that cannot be tested at all, and the second line's testing plan will either skip it (which is what usually happens) or test something adjacent and report a pass on a control nobody described.

The difference between a bad row and a good row is not the amount of detail. It is whether the row names an assertion a stranger could test.

| | **Bad row** | **Good row** |
|---|---|---|
| **Control description** | "AI reviews the alerts" | "All alerts scored by the model above threshold T are queued to a named reviewer; reviewer disposition is recorded; 100% of escalated dispositions are sampled monthly against policy" |
| **Assertion** | None - "reviews" is not falsifiable | Two: every alert above T reached a named reviewer; every escalated disposition was checked against policy |
| **Population** | Undefined | All alerts above T in the period; all escalated dispositions in the month |
| **Test** | None possible except examining the model | Examine the queue against the alert population for completeness; sample escalated dispositions and re-perform the policy check |
| **Evidence** | The model exists | Queue extract, reviewer disposition record, monthly sample with results |
| **What a failure looks like** | Undetectable | An alert above T with no reviewer; a disposition that contradicts policy |
| **Residual risk basis** | Assumed reduction from automation | Reduction attributable to the reviewer's recorded judgment, net of the sampling coverage |

The good row is longer because it describes an actual control. Note what it does *not* claim: it does not claim the model is accurate, and it does not require anyone to form a view on model quality. It claims that a routing rule fired, a human disposition exists, and a sample was checked - all three of which are examinable.

### 6.4 The second anomaly: the assessor is the assessed

There is a second RCSA problem, and it belongs to half two.

When the control function's own AI is in scope, the RCSA for it would be completed by... the control function. The party that owns the process is the party whose independence is at stake. This is the self-assessment problem in its most literal form: an RCSA is by definition a self-assessment, and here the self being assessed is the function whose job is to assess others. The result is a document that is structurally incapable of recording the one risk that matters - that the function's own tooling has compromised its assurance - because recording it would require the function to conclude against its own interest.

The structural answer is not better RCSA facilitation. It is that **the RCSA over the control function's own AI must be owned outside the control function**: by the third line, by an independent risk function, or by a governance body with the standing to write an unfavourable row. The content of the assessment can still come from the function - nobody else knows the tooling - but the ownership of the conclusion must sit elsewhere, and the row must be visible to the audit committee rather than only to the function's own management. This is the same design rule as [Sec. 10](#10-the-second-halfs-design-rule), applied to the RCSA specifically: the function may describe its own tooling; it may not be the party that concludes on it.

---

## 7. Where the Risk Actually Gets Recorded: Three Registers, Three Thresholds, and the Gap

### 7.1 Three registers, three admission rules

A bank of any size carries at least three registers that could hold an AI-related risk, and each has an admission rule that decides what gets in. The rules were written at different times for different purposes, and the differences are not cosmetic: they determine whether a given failure is recorded at all.

| Register | Who owns it | Admission threshold | What it is built to catch |
|---|---|---|---|
| **Model risk register** | Model risk management / validation | Materiality by exposure and purpose; the model must meet the definition of a model | Models whose output drives a decision with financial consequence |
| **Operational risk register** | Operational risk | A loss event or a process failure in the op-risk taxonomy | Failures that cost money, disrupt a process, or breach a control in a defined process |
| **AI risk register** | Often a newer AI governance or responsible-AI function | Often none, or a qualitative high/medium/low | AI-specific failure modes: fabrication, drift, bias, injection, third-party change ([banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) Sec. 3) |

The model risk register's threshold deserves precision, because it is the one most often misdescribed. SR 26-2 defines model risk as the potential for adverse financial consequences associated with models, which may result from decisions made based on model output, and states that the **magnitude** of model risk reflects inherent risk **in the context of model materiality**, meaning exposure and purpose. So the admission question is not "is this a model" alone, but "is this a model whose output matters enough, in this use, to be material". Two identical models can sit on opposite sides of that line depending on what they are used for.

### 7.2 Which failure lands where

Mapping the failure modes this guide cares about against the three registers produces a table in which several rows are empty. The empty rows are the subject of [Sec. 7.3](#73-the-gap-and-why-it-is-predictable).

| Failure | Model risk register? | Operational risk register? | AI risk register? |
|---|---|---|---|
| A credit model drifts and misprices | Yes - material, in scope | Only if a loss event follows | As a cross-reference |
| A customer chatbot fabricates a fee | No - not a model under the definition, typically | Only if the customer is compensated and a loss is booked | Yes - this is its home |
| A surveillance model's alert definition displaces the policy's ([Sec. 4.2](#42-compliance-monitoring-and-surveillance)) | Maybe - if it meets the model definition and is material | Only if a miss becomes a conduct event | Maybe - if the AI register exists and is scoped to it |
| A sampling model selects easy-to-test controls ([Sec. 4.3](#43-control-testing-and-sample-selection)) | **Often no** - see [Sec. 7.3](#73-the-gap-and-why-it-is-predictable) | **No** - no loss event, no process failure in the taxonomy | **Often no** - qualitative, and nobody put it in |
| The control function's review assistant is approved by its own committee ([Sec. 5.4](#54-arrangement-b-a-model-it-approved---the-loop)) | Possibly - if anyone classified it | No | Unlikely - it is the oversight function's own tool |
| A rules engine automates a control check | No - deterministic, excluded by definition | Only if it fails and causes a loss | Maybe - if it is "AI" in someone's taxonomy |

### 7.3 The gap, and why it is predictable

The gap is not hypothetical and it can be stated with a date and a quotation. **SR 26-2, issued 17 April 2026, states in footnote 3 that generative AI and agentic AI models "are not within the scope of this guidance".** The same footnote says the guidance's principles nonetheless apply "to traditional statistical and quantitative models and non-generative, non-agentic AI models", and that a bank's risk management and governance practices "should guide the determination of appropriate governance and controls for any tools, processes, or systems not covered in this document". The guidance is also explicitly non-enforceable: it "does not set forth enforceable standards or prescriptive requirements", and non-compliance "will not result in supervisory criticism". It is stated as most relevant to banking organisations with over $30 billion in total assets.

Put those two facts together with the register thresholds and the consequence for this guide is exact. **A GenAI control-testing tool may be outside the model inventory AND outside the model-risk register** - the first because GenAI is excluded from the guidance's scope, the second because if it is not in the inventory it cannot be rated. It may produce **no loss event**, so the operational risk register has nothing to admit. And it may be **rated only qualitatively**, or not at all, in an AI register whose admission rule is "is it AI we deployed for a business purpose" rather than "is it AI we rely on to form conclusions".

Which means: **the failure that matters most for this guide - a self-testing loop - can fall through all three registers.** The instrument is not a model for the purposes of the register that would demand validation, not a loss event for the purposes of the register that would demand a control, and not a business AI deployment for the purposes of the register that would demand an owner.

There is a second exclusion with the same effect. SR 26-2's definition of a model **excludes deterministic rule-based processes and software** where no statistical, economic or financial theories underpin their design - along with simple arithmetic such as spreadsheets. A rules engine that automates a control check - a decision table that passes or fails a document against a checklist - is therefore in nobody's model inventory either. This matters because a substantial part of what banks call "AI in the control function" is exactly this: deterministic automation with a vendor's AI label on it. It is excluded from model risk by definition, from op risk until it fails, and from the AI register if the AI register was scoped to models rather than to automation.

### 7.4 The gap is a consequence, not an oversight

It is tempting to read this as three registers each having a hole that a diligent bank would patch. That reading is wrong, and the wrongness matters because it points at the wrong fix.

The three registers were built for three vintages of the same problem. The model risk register was built for quantitative models whose outputs fed capital and pricing, when a model was a discrete artefact built by a modelling team. The operational risk register was built for process failure and loss, when automation was deterministic and its failures were incidents. The AI register was built recently, for a class of systems that behave probabilistically and fail in ways that are neither model-soundness failures nor loss events.

A GenAI instrument used by the control function is a fourth vintage: probabilistic, embedded in a workflow, used to form a conclusion rather than to make a customer decision, and owned by the function whose independence it affects. **No register was built for that**, and the fact that it falls through all three is the predictable consequence of three admission rules each answering a question from a different decade.

The practical implication is that the fix is not a fourth register. It is an explicit **inventory rule** that catches instruments by *function* rather than by *technology* - anything the control function relies on to form a conclusion, whatever its construction - recorded in whichever register the bank chooses, with the cross-register gap documented rather than left implicit. [Sec. 10.3](#103-what-it-may-not-automate-on-its-own-authority) states the rule; [Sec. 11](#11-the-failure-modes) FM-4 is the failure it prevents.

---

## 8. The Evidence Question: What a Control Owner Can Actually Show

### 8.1 The four artefacts

An auditor asking "show me the control" is asking for something specific, and for an AI control there are exactly four things that answer the question. Anything else is a claim about the model rather than evidence about the control.

**1. The declared envelope and its derivation.** The document that states the input domain, the population, the tolerance bands, the refusal behaviour and the change triggers ([Sec. 3.4](#34-what-the-envelope-contains)), together with the derivation: what data the bands were computed from, on what date, by whom, and against which model version. The derivation is what separates an envelope from an assertion. An envelope without a derivation is a set of numbers someone chose.

**2. The monitoring history, with excursions and their disposition.** Not the existence of monitoring - the record of it. Every excursion outside the bands, the date detected, the party notified, the decision taken (investigate, adjust, accept, escalate), and closure. A monitoring history with no excursions over a long period is either a very good control or a threshold set where nothing can cross it, and the auditor's job is to tell which ([Sec. 11](#11-the-failure-modes) FM-2).

**3. The sample: population, selection basis, size rationale, results.** Four fields, each independently examinable. What population, defined how, complete against what? What selection basis - random, stratified, risk-targeted - and who or what drew it? Why that size, supporting what confidence? And the results, including the exceptions and their resolution. [banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 6.3 sets out why population completeness and sample defensibility are the two questions a control test stands or falls on; the AI case adds the requirement that the selection basis be *recorded*, not reconstructed.

**4. The decision record: who saw what, when, and what they changed.** The human's contribution, in a form that shows what they were shown and what they did to it. For a flagged case, the disposition and its rationale. For a drafted document, the diff. For a sampled instance, the reviewer's conclusion and, where they disagreed with the model, the disagreement. This is the artefact that [Sec. 9](#9-human-oversight-that-is-not-oversight) is about, and it is the one most often missing.

### 8.2 What is not evidence

Three things are routinely offered in place of the above, and none of them is evidence about a control.

- **"The model is accurate."** A property claim at the wrong level of abstraction ([Sec. 3.3](#33-the-consequence-for-control-language)). It does not state an assertion about a population, a threshold, or a response, so nothing about the control follows from it.
- **A vendor benchmark.** A benchmark is a performance claim on a dataset the vendor chose, about a model the bank may not be running at the version benchmarked. It is diligence material, not control evidence.
- **A validation report alone.** A validation report is evidence about the model's soundness at a point in time. It says nothing about whether the control operated in the period under review, and citing it as control evidence is a category error that is very common in AI control files.

### 8.3 Where the depth lives

Two neighbouring treatments should be read rather than re-derived here. The **reproducibility discipline** - how a model's output is made re-examinable at all, given non-determinism, and what a test record must contain to be repeatable - is set out in [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) Sec. 7, and the verification methodology is in [technology/ai_verify_guide.md](../technology/ai_verify_guide.md). The **evidence and audit question** for register entries - what a row must carry so that it survives an audit - is [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) Sec. 5. This section's contribution is narrow: the four artefacts above are the control-level subset, and they must exist even when the register row is complete.

### 8.4 The addition that matters for half two

There is a fifth artefact when the tester used a model, and its absence invalidates the other four.

**The tester's own instrument must appear in the evidence: its identity, its version, and its approval status.** An auditor looking at a sample must be able to determine what drew the sample, at which version, approved by whom and when, and whether the approval covered this use. Without that, the auditor cannot tell whether the evidence came from an independent instrument or from the testing team's own unassessed tool - and a conclusion whose instrument is unknown is not a conclusion an auditor can rely on, however good the underlying control.

This is the single most concrete demand the second half makes of the first half's paperwork: **the testing file must name the tester's model the way it names the tester.** Version, approval, envelope, date. A testing file that records the human tester's name and not the instrument's version has recorded half the provenance of its own conclusion.

---

## 9. Human Oversight That Is Not Oversight

### 9.1 The signature and what it proves

The most common control in an AI workflow is a human approval step: a reviewer signs off on the model's output before it is used. In the documentation it appears as "human in the loop", "reviewed by", "approved by", and it is almost always accepted as a control without further examination.

What the signature proves is narrow: that a named person was present at a moment and clicked. It does not prove that they assessed anything, and it certainly does not prove the counterfactual - that they *would have* rejected the output had it been wrong. The gap between presence and assessment is where most AI oversight lives, and it is unbridgeable by any amount of sign-off volume.

The test for whether a review occurred is uncomfortable and simple: **can the reviewer say what would have made them reject the output?** If they cannot articulate the failure they were looking for, no review occurred - they read the output and it seemed fine, which is the same thing they would have done had it been wrong in a way they were not looking for.

### 9.2 Four tests of real oversight

Four questions distinguish oversight from its appearance. Each can be asked of any review step in any workflow, and each has a documentary answer rather than an interview answer.

| Test | The question | What a "no" tells you |
|---|---|---|
| **Articulation** | Can the reviewer state the specific failure they are looking for, in advance of seeing the output? | The review is a fluency check; the reviewer will approve anything that reads well |
| **Source access** | Does the reviewer have the underlying data needed to check the output, in the workflow, at the point of review? | The review is an opinion about a summary; the reviewer cannot detect a summarisation error |
| **Rejection record** | Is there a recorded instance of this reviewer rejecting an output? | Either the outputs are perfect, or the reviewer has never rejected one - and the first is implausible |
| **Adversarial test** | Would a deliberately wrong output, planted in the queue, be caught? | Nothing in the process is designed to catch error; the review is ceremonial |

The fourth test is the only one that produces knowledge rather than inference, and it is cheap to run: seed the queue with a known-bad item and see what happens to it. A review process that has never been tested this way has an unknown detection rate, and an unknown detection rate is not a control, it is a hope with a workflow.

### 9.3 The narrative case: the diff as the only evidence

Applied to the case from [Sec. 4.6](#46-the-subtle-one-the-narrative-that-records-its-own-oversight), the four tests give a precise result.

A model drafts the quarterly risk narrative from the risk data. A senior risk officer reviews and issues it. Does the review pass the tests? **Articulation**: possibly, if the officer knows what a bad narrative looks like. **Source access**: maybe - the officer has the data, though the draft is generated from the same data, so checking it against the data is checking one derivation against another. **Rejection record**: only if the workflow captures rejections, which it usually does not. **Adversarial test**: almost never run.

And here the structural problem appears. **The reviewer's edit history is the only surviving evidence of human judgment.** The published narrative is a joint product; the only part of it attributable to the human is what the human changed. If the workflow issues the draft without retaining the diff, then the record shows a name against a document and nothing else, and the oversight is **unprovable** - not absent, unprovable, which for governance purposes is the same thing.

The design consequence is unambiguous and appears again in [Sec. 10](#10-the-second-halfs-design-rule) and [Sec. 12](#12-the-cymbal-bank-worked-example): **a drafting workflow must leave a diff**. The diff is not a nice-to-have for audit convenience; it is the artefact in which the human's contribution exists at all. A workflow that overwrites the draft with the edited version has destroyed the only evidence that the control operated.

### 9.4 The uncomfortable implication for automated oversight

If a model reviews another model's output, the review can be genuinely rigorous - it can check every instance, apply consistent criteria, and catch errors a human would miss at volume. It can also be **evidence-free from a governance standpoint**, because the four tests are about a human's capacity and the record of their judgment, and a model's review satisfies none of them: there is no articulation of a looked-for failure that anyone can examine, no rejection record that proves a judgment rather than a threshold, and no counterfactual in which a different party could have concluded differently.

This is not an argument against automated review on quality grounds. It is an argument that automated review is **monitoring**, not oversight, and that a control described as "human oversight" but implemented as model-on-model review is misdescribed in the control library. The distinction matters because oversight is the thing regulators and boards are told exists. Substituting monitoring for oversight while keeping the label is the most consequential misdescription in the AI control estate, and it is invisible in every dashboard.

---

## 10. The Second Half's Design Rule

### 10.1 The rule

Everything in [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail) reduces to one rule, and the rule is worth stating as a rule rather than as a principle, because principles do not survive contact with a delivery deadline.

> **A control function may automate the work that produces its inputs. It may not automate, on its own authority, the work that produces its conclusions.**

The distinction is between labour and judgment. Labour is extraction, retrieval, assembly, drafting, ranking, clustering, monitoring. Judgment is the conclusion that a control operated, that a risk is acceptable, that an issue may close, that an instrument is fit to rely on. A function may use any tool it likes for the first; for the second, the tool may inform but may not conclude, and the party that approved the tool may not be the party relying on it.

Two lists make the rule operational. They are not exhaustive, and the boundary between them is a judgment - but naming both sides is what turns a principle into something a team can be held to.

### 10.2 What it may safely automate

| Activity | Why it is safe |
|---|---|
| **Extraction and retrieval over documents** | The output is a pointer to source material a human then reads; the human's conclusion rests on the source, not on the extraction |
| **Population and sample construction, with an auditable selection record** | Safe *only* with the record: the selection is a proposal, the record makes it examinable, and the tester can defend or override it |
| **Deduplication and clustering that a human confirms** | The model proposes groups, the human accepts or splits; the taxonomy remains the human's ([Sec. 4.4](#44-issue-triage-and-deduplication)) |
| **Drafting that always leaves a diff** | The human's contribution is preserved as an artefact, so oversight is provable ([Sec. 9.3](#93-the-narrative-case-the-diff-as-the-only-evidence)) |
| **Monitoring of its own internal pipeline** | The control function watching its own tooling's throughput, error rates and drift is self-interested in the right direction |

The common property is that every item leaves the judgment with a human and leaves a record of what the human did. Where the record is conditional in the list - the sample, the draft - the condition is the whole safety property, and dropping it moves the item to the second list.

### 10.3 What it may not automate on its own authority

| Activity | Why not |
|---|---|
| **The conclusion of a control test** | The conclusion is the assurance product; automating it makes the tester the tested ([Sec. 5.4](#54-arrangement-b-a-model-it-approved---the-loop)) |
| **The decision to close an issue** | Closure is a risk acceptance; a model cannot accept risk because it cannot be accountable for it |
| **The selection of which risks enter the assessment universe** | Scoping decides what is examined; a model choosing its own scope can exclude what it handles badly |
| **The approval of a model it will then use** | The loop, stated as a prohibition: the approving function must not be the relying function ([Sec. 5.4](#54-arrangement-b-a-model-it-approved---the-loop)) |
| **The risk narrative where no diff is retained** | Without the diff there is no evidence of human judgment, so the control does not exist ([Sec. 9.3](#93-the-narrative-case-the-diff-as-the-only-evidence)) |
| **Any judgement about the audited function's compliance** | The conclusion about the first line must come from a party with no stake and no instrument dependency |

Underlying both lists is the inventory rule from [Sec. 7.4](#74-the-gap-is-a-consequence-not-an-oversight): **an instrument is inventoried by the function it performs in the control chain, not by its construction.** A retrieval tool, a clustering engine, a drafting model and a sampling model are all "the tester's instrument" when the tester relies on them, whatever the vendor calls them and whatever register they would otherwise fall into. Inventory by function is the only rule that catches the GenAI and the rules-engine cases that [Sec. 7.3](#73-the-gap-and-why-it-is-predictable) shows falling through every register.

### 10.4 The four structural arrangements, with their costs

The rule excludes self-approval. It does not, by itself, tell a bank what to do instead. Four arrangements are available, and each carries a cost that must be accepted openly rather than discovered later.

| Arrangement | What it does | Its cost |
|---|---|---|
| **Separate approval** | A function outside the testing team approves the tester's model | **Capacity** - the approving function needs the technical depth to challenge a sampling model's selection behaviour, and that depth is scarce; without it the approval is a signature ([Sec. 9](#9-human-oversight-that-is-not-oversight)) |
| **Separate model** | An independently sourced challenger model is run alongside | **Double running** - two instruments to maintain, validate and reconcile, and the reconciliation itself needs a method; and it fails outright when both share a base model or vendor ([Sec. 5.7](#57-the-mitigations-and-where-each-fails)) |
| **Separate evidence** | Custody of test evidence sits outside the testing team | **Friction** - the team cannot move fast with its own working papers, and every hand-off is a delay in a process already under time pressure |
| **External assurance** | A periodic independent review of the testing approach and its instrument | **Cadence and money** - periodic review of a continuous exposure, plus the reviewer's own model dependency |

### 10.5 Arrangements, not a framework

These are **arrangements, not a framework**. They do not constitute a control standard, they are not mutually exclusive, and no combination of them has been validated by a regulator in anything that could be opened during this pass ([Sec. 14](#14-what-could-not-be-verified)). A bank that adopts all four has not solved the problem; it has made the problem visible in four places and bought some real protection at four real costs.

What can be said with confidence is narrower and still useful: an arrangement chosen explicitly, documented per instrument, with its residual conflict stated and its evidence defined, is defensible. An arrangement inherited by accident - the tool was installed, the committee that approved it was the committee that wanted it, and nobody wrote down which of the four applied - is not defensible even when the model is excellent, because the bank cannot say what it did. The rule and the arrangements exist to make that statement possible.

---

## 11. The Failure Modes

Eight failure modes follow. Each is stated with four fields: the **mechanism** (how it happens), **from inside** (why it passes review - the account a competent team would give of its own work), the **detection question** (what an auditor or the third line asks to find it), and the **structural fix** (what changes the arrangement rather than the behaviour).

### 11.1 FM-1: the programme governs AI and never notices the assurance function automating itself

**Mechanism.** The AI governance scope is written as "AI used by the bank in its products and services". Intake, tiering, the approval gate and the inventory are all designed around business deployments. The control function buys or builds tools on its own budget, for its own use, through procurement rather than through the AI gate, and nothing in the process was designed to catch a tool whose user is the oversight function.

**From inside.** The programme looks complete: an inventory, a taxonomy, a committee, gates, quarterly reporting, a clean design opinion. Nobody is concealing anything; the tool simply never entered a process built for a different population.

**Detection question.** *Which instruments does the control function itself rely on to form conclusions, and where are they recorded?* If the answer requires a search rather than a report, the gap exists.

**Structural fix.** Scope the framework by **reliance**, not by business use: anything the control function relies on to reach a conclusion is in scope. Then assign the inventory to a party outside the control function ([Sec. 10.3](#103-what-it-may-not-automate-on-its-own-authority)).

### 11.2 FM-2: "the model is monitored" as a control description

**Mechanism.** The control library records monitoring as the control. There is no envelope, no threshold, no escalation route and no record of an excursion - because there has never been an excursion, and the reason there has never been one is that nothing defined what would count.

**From inside.** Monitoring dashboards exist and are reviewed. The control owner can show a chart. A chart with no bands is not evidence of anything except that data is being collected.

**Detection question.** *Show me the last excursion and its disposition.* If no one can produce one, either the threshold is set where nothing crosses it or there is no threshold. Then: *what would have to happen for this chart to turn red, and who would be told?*

**Structural fix.** Rewrite the control as an envelope control with a detection and escalation clause ([Sec. 3.3](#33-the-consequence-for-control-language)), and require the excursion log as the evidence artefact rather than the dashboard.

### 11.3 FM-3: an RCSA whose control is a prompt

**Mechanism.** The control description is "AI reviews the document" and the residual risk is rated down because the review happens nightly. There is no assertion and no test, so the row cannot be examined and is quietly excluded from the testing plan.

**From inside.** The control is real in the sense that something runs. The residual looks lower than it did before the tool, and the reduction is attributed to automation.

**Detection question.** *What assertion does this row make, and how would an independent tester falsify it?* If the answer is a description of the model, the row is untestable ([Sec. 6.3](#63-the-control-is-the-model-produces-an-untestable-rcsa)).

**Structural fix.** Require every AI control row to name an assertion over a population plus an evidence artefact, on the pattern of the good row in [Sec. 6.3](#63-the-control-is-the-model-produces-an-untestable-rcsa). Rows that cannot are recorded as "automation, not control" and rated accordingly.

### 11.4 FM-4: the register gap between model risk and AI risk

**Mechanism.** The self-testing tool is GenAI, so SR 26-2's footnote 3 puts it outside that guidance's scope; it produces no loss event, so operational risk has nothing to admit; and the AI register's admission rule is about business deployments, so it does not catch an oversight tool. It sits in no register ([Sec. 7.3](#73-the-gap-and-why-it-is-predictable)).

**From inside.** Every register is complete against its own admission rule. Each function can show that it has recorded everything it is required to record. The gap exists between the rules, not inside any of them, so no single function's report reveals it.

**Detection question.** *Take one instrument the control function uses and trace it to a register row, an owner and a rating.* If the trace fails, the gap is real regardless of how complete each register looks.

**Structural fix.** Inventory by function rather than construction ([Sec. 7.4](#74-the-gap-is-a-consequence-not-an-oversight)), with the cross-register boundary documented explicitly rather than left to each register's own rule.

### 11.5 FM-5: oversight by signature

**Mechanism.** A review step exists, a named person signs, and the person cannot independently evaluate what they are signing because they lack the source data, the time, or the technical capacity to challenge a fluent output. Presence is recorded as judgment ([Sec. 9](#9-human-oversight-that-is-not-oversight)).

**From inside.** The workflow has a human in it, the audit trail shows approvals, and the reviewers are experienced. Volume is high, which is read as engagement.

**Detection question.** *Ask a reviewer what would have made them reject the last output they approved.* Then plant a deliberately wrong item and see whether it is caught.

**Structural fix.** Make review possible before making it mandatory: source access at the point of review, a stated failure criterion per review type, a recorded rejection channel, and periodic adversarial seeding.

### 11.6 FM-6: a model drafting the narrative of its own oversight

**Mechanism.** The quarterly risk narrative is generated from the risk data by a model the control function operates. The reviewer edits and issues it, and the workflow overwrites the draft, so the human's contribution leaves no trace ([Sec. 4.6](#46-the-subtle-one-the-narrative-that-records-its-own-oversight)).

**From inside.** The narrative is better written, more consistent quarter to quarter, and produced faster. The reviewer genuinely read it. Nothing in the document is false.

**Detection question.** *Where is the diff between the draft and the issued version, and what does it show the reviewer changed?* If there is no diff, oversight is unprovable.

**Structural fix.** Retain the diff as a mandatory artefact of the workflow, and treat the drafting model as an inventoried instrument with an approval route.

### 11.7 FM-7: sample laundering

**Mechanism.** The selector is trained or tuned on outcomes the testing team knows - which controls passed last time, which instances were easy to evidence - so it reliably surfaces testable instances. The pass rate rises and is reported as improvement in the control environment. The sample is representative of the selector's preferences, not of the population ([Sec. 4.3](#43-control-testing-and-sample-selection)).

**From inside.** Coverage is better, the sample is larger, and the tests are genuine. Every individual test result is true. The statistic that moves is the aggregate pass rate, and its movement is read as good news.

**Detection question.** *What is the selection basis, and does the pass rate differ between model-selected and randomly selected instances of the same control?* A gap between the two is the measurement of the selector.

**Structural fix.** A retained selection record, a mandatory random or challenger sample alongside the model-selected one, and pass rates reported by selection method rather than in aggregate.

### 11.8 FM-8: vendor inheritance

**Mechanism.** The tester's independence is only as good as the vendor's. The tool is a hosted service; its selection logic, its training data and its updates are the vendor's; the bank's validation covered the interface and the documented behaviour, not the mechanism. Independence is asserted of the bank's arrangement while the instrument's behaviour is someone else's decision ([Sec. 5.7](#57-the-mitigations-and-where-each-fails)).

**From inside.** Procurement did diligence, security reviewed the integration, and the contract has change-notification clauses. The tool is used as designed.

**Detection question.** *When the vendor changes the model, how does the bank find out, and what re-validation happens before the next test cycle?* If the answer is a release note, the instrument changed without an approval.

**Structural fix.** Treat vendor model change as a change trigger on the envelope ([Sec. 3.4](#34-what-the-envelope-contains)), with contractual notification, a re-derivation obligation and a right to suspend reliance.

---

## 12. The Cymbal Bank Worked Example

**This section is fiction. Cymbal Bank is an invented institution, used throughout this repository as a teaching device; there is no real bank, vendor, regulator or employer behind any number below, and every figure is illustrative.**

### 12.1 The setting

Cymbal Bank's second line had a controls-testing team of fourteen people covering the control libraries of the retail, payments and corporate businesses. The team's problem was not competence but coverage: the libraries held several thousand controls, the team could substantively test a fraction of them each year, and the sampling was manual - a tester opened a population extract, applied a filter, and picked instances by a mixture of random draw and judgment about what looked interesting.

The team lead had a budget and a mandate to improve coverage. In the first year of the programme the team built a **review assistant**: a model that read each control's description, read the population extract for the period, scored each instance for testing value, and ranked the population so that the testers worked down a prioritised list. The stated purpose was to spend the team's hours on the instances most likely to reveal a failure.

### 12.2 How it was approved - and how it was not classified

The assistant was built on the same model family that Cymbal's second-line model risk committee had approved a year earlier for a business use case in the payments division. The team's reasoning was reasonable and is worth stating as the team stated it: the model family was already approved, the validation existed, the use case was internal and advisory, and the assistant was a productivity tool rather than a decision system.

So the assistant **was never classified as a model**. It entered no model inventory, was not submitted to the model risk committee, and did not appear on any register. It was recorded, accurately, as an internal analytics application in the technology catalogue - a category with no validation obligation attached. The approval that mattered, in the team's mind, had happened a year earlier for something else.

This is arrangement B from [Sec. 5.4](#54-arrangement-b-a-model-it-approved---the-loop), arrived at without anyone deciding to adopt it: the approving function and the relying function were the same second line, the approval was for a different purpose, and the gap between the two was filled by an assumption.

### 12.3 What the numbers said

The assistant went live and the numbers moved. In the first full year, the proportion of tested controls that passed rose from 71 per cent to 94 per cent. Coverage rose too. The team reported both figures to the second-line risk committee, which received them as evidence that the testing programme had become both broader and better. Nobody in the room had a reason to doubt it: the tests were real tests, performed by real testers on real instances, and the conclusions were documented properly.

The 94 per cent figure is the artefact that made the underlying problem invisible. It was true. Every individual test result aggregated into it was true. The only false thing was the inference everyone drew from it, which was that the control environment had improved.

### 12.4 What the third line found

The third line's review of the testing function took place the following year, and it found two things. **Neither was model accuracy.** The assistant's accuracy was never in question - it did what it was built to do, competently.

**Finding one: the sample measured the selector.** The assistant had been tuned, during development, on the team's own historical test results, which is to say on instances the team had previously chosen and on outcomes the team had previously reached. The features that best predicted "worth testing" were therefore the features that correlated with the team's existing preferences - and, more damagingly, with the controls that were easiest to evidence: well-documented processes, clean system logs, cooperative business contacts. The selection was biased toward the testable. The rise in the pass rate was not a rise in control effectiveness; it was the difference between a sample of the population and a sample of the population the selector found convenient. This is FM-7, sample laundering ([Sec. 11.7](#117-fm-7-sample-laundering)), and it happened without a single dishonest act.

**Finding two: 41 sign-offs carried no possible evidence of review.** Each test conclusion carried a reviewer sign-off, and the sign-off screen displayed the conclusion, the tester's name and the assistant's recommendation - but not the selector's rationale for choosing that instance, and not the population context that would have shown the reviewer what the sample represented. Forty-one sign-offs in the period had therefore been given on a screen that contained no information against which the selection could be challenged. The reviewer could see that the instance had been tested and what the result was. They could not see why this instance, or what it stood for. By the tests in [Sec. 9.2](#92-four-tests-of-real-oversight), those sign-offs were presence, not oversight.

### 12.5 How the third line wrote it up

The finding was recorded as an **independence finding**, not a model-quality finding. That choice of wording was deliberate and it is the most instructive thing in this example.

Written as a model-quality finding, the report would have said something like "the selection model exhibits bias toward easily-testable controls" - which invites a remediation of tuning the model, and implies that the model was the problem. Written as an independence finding, the report said what was actually true: the second line had designed, approved, tuned and relied upon its own testing instrument, and had then accepted its output as assurance over the first line. The model's behaviour was a symptom. The arrangement was the finding.

The distinction is not academic. A model-quality framing would have been closed by re-tuning, and the loop would have survived the remediation with a better model inside it.

### 12.6 The remediation

Four changes were made, and each maps to an arrangement in [Sec. 10.4](#104-the-four-structural-arrangements-with-their-costs).

1. **Separate approval.** The assistant was classified as a model, submitted to the model risk committee, and thereafter approved by a validation group outside the controls-testing team, with a stated reliance and a documented envelope. The cost, accepted openly, was capacity: the validation group had two people qualified to challenge a selection model.
2. **A retained selection record.** Every sample now carries the selection basis, the features used, the ranking and the seed, stored with the test file. The tester can be asked why these instances and not others, and can answer.
3. **A diff-bearing review screen.** The reviewer's screen now shows the selector's rationale and the population context beside the conclusion, and the reviewer's edits and disagreements are captured as an artefact. This is the [Sec. 9.3](#93-the-narrative-case-the-diff-as-the-only-evidence) rule applied to test conclusions rather than narratives.
4. **An independent challenger sample.** Each quarter, a random sample is drawn alongside the model-selected one, and pass rates are reported **by selection method** rather than in aggregate. The cost is double testing on a small proportion of the population; the benefit is that a divergence between the two rates is now the visible signal that the selector is doing something.

### 12.7 The lesson, stated as the thing it is

**The model was fine.** It was accurate, well-built, and did exactly what it was asked. It was approved by a committee with the authority to approve it. Nothing about its quality was the cause of the failure.

**The control failed because the same function approved the instrument and relied on its output.** The loop was structural: approval and reliance sat in one function, so no party in the chain had an interest in refusing, and the assurance conclusion rested on an instrument whose fitness had been self-certified. The 94 per cent was not a lie; it was the honest output of a self-referential arrangement.

Which restates the thesis in its amended form. **The first half of AI risk governance is a control-design problem** - and Cymbal's testing programme had done that half reasonably well, with a defined population, a documented method and genuine tests. **The second half is an independence problem** - and Cymbal had not done it at all, because nobody had asked which function approved the thing that picked the sample. A bank can pass every test of the first half and fail the only test of the second, and the failure will look like a rise in the pass rate.

---

## 13. The Claims Audit

Status legend: ✅ verified during this pass - ⚠ flagged (verified in part, or a judgment call recorded openly) - ❌ could not be verified.

Every external claim below was checked against a page that was actually opened on 2026-12-11, and the URL in the fourth column is the page that was read - not a page cited by another page. Where a source is secondary, or where the claim is this guide's own reasoning rather than a fact about the world, the Kind column says so. Repository measurements were run in-tree on the same date and are marked as measurements rather than as external facts.

| # | Claim | Status | Kind | Source URL opened | Date |
|---|---|---|---|---|---|
| 1 | SR 26-2, "Revised Guidance on Model Risk Management", was issued 17 April 2026 by the Federal Reserve Board with the OCC and FDIC | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-11 (document dated 2026-04-17) |
| 2 | SR 26-2 supersedes and replaces SR 11-7 (4 April 2011) and SR 21-8 (9 April 2021) | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-11 |
| 3 | SR 26-2 states in footnote 3 that generative AI and agentic AI models "are not within the scope of this guidance", while its principles apply to "traditional statistical and quantitative models and non-generative, non-agentic AI models" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-11 |
| 4 | SR 26-2 defines effective challenge as critical analysis by objective experts with the expertise, "sufficient independence to maintain objectivity", and organisational standing and influence to effect change | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-11 |
| 5 | SR 26-2's definition of "model" excludes deterministic rule-based processes and software where no statistical, economic or financial theories underpin design or use | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-11 |
| 6 | SR 26-2 is non-enforceable: it "does not set forth enforceable standards or prescriptive requirements", and non-compliance "will not result in supervisory criticism" | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf | 2026-12-11 |
| 7 | SR 26-2 is stated to be most relevant to banking organisations with over $30 billion in total assets | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-11 |
| 8 | SR 26-2 defines model risk as the potential for adverse financial consequences from decisions based on model output, with magnitude reflecting inherent risk in the context of model materiality (exposure and purpose) | ✅ | supervisory guidance | https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm | 2026-12-11 |
| 9 | NIST AI RMF 1.0 (NIST AI 100-1) is dated January 2023, is outcome-focused and non-prescriptive, is law- and regulation-agnostic, and is a living document with review no later than 2028 | ✅ | standard | https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf | 2026-12-11 |
| 10 | AI RMF 1.0 states as a best practice that those building and using models are separated from those verifying and validating them | ✅ | standard | https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf | 2026-12-11 |
| 11 | The NIST AI RMF landing page now renders under the heading "SI Risk Management Framework" and states that on 9 December 2026 NIST released a draft Super Intelligence RMF 2.0, with comments solicited before 8 February 2027 | ⚠ | documented practice | https://www.nist.gov/itl/ai-risk-management-framework | 2026-12-11 |
| 12 | ISO/IEC 42001:2023, Edition 1, was published 2023-12-18, runs to 51 pages, and is an AI management system standard (catalogue metadata only; no clause read) | ✅ | standard | https://www.iso.org/standard/81230.html | 2026-12-11 |
| 13 | MAS co-created the FEAT principles with the financial industry in late 2018 to strengthen internal governance around AI and data | ✅ | documented practice | https://www.mas.gov.sg/schemes-and-initiatives/veritas | 2026-12-11 |
| 14 | The MAS Veritas initiative's phase 3 concluded on 26 June 2023, releasing Veritas Toolkit version 2 and Documents 5 and 6 | ✅ | documented practice | https://www.mas.gov.sg/schemes-and-initiatives/veritas | 2026-12-11 |
| 15 | The EU AI Act is Regulation (EU) 2024/1689, described by the Commission as the first comprehensive legal framework on AI, risk-based across four levels, prohibiting nine practices | ✅ | regulation | https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai | 2026-12-11 (page last updated 2026-11-27) |
| 16 | The AI Act's phased application dates: in force 1 August 2024; prohibitions and AI literacy 2 February 2025; GPAI and governance 2 August 2025; remainder 2 August 2026; Annex III high-risk provisions from 2 December 2027 | ⚠ | regulation | https://artificialintelligenceact.eu/implementation-timeline/ | 2026-12-11 (secondary tracker, last updated 2026-08-31; EUR-Lex not opened) |
| 17 | Repository-wide, `RCSA` on word boundaries matches 14 files and 79 occurrences out of 702 markdown files (measured before this guide existed; 15 files once it does) | ✅ | documented practice | n/a - measured in-tree at /home/ubuntu/research | 2026-12-11 |
| 18 | Repository-wide, `control function` matches 20 files, `AI governance` 86 files, and `three lines` 49 files | ✅ | documented practice | n/a - measured in-tree at /home/ubuntu/research | 2026-12-11 |
| 19 | In technology/ai_llm/ai_governance_framework_guide.md (707 lines): the pattern "control function" or "second line" 25 matches, "three lines" 17, "model risk" or "SR 11-7" 34, and both "RCSA or risk and control self" and "control testing" 0 | ✅ | documented practice | n/a - measured in-tree at /home/ubuntu/research | 2026-12-11 |
| 20 | The three neighbour guides exist with the section maps cited in [Sec. 1.6](#16-the-boundary-declared-by-name): ai_governance_framework_guide.md (707 lines, 13 sections), ai_risk_register_guide.md (816 lines, 16 sections), grc_in_banking_guide.md (967 lines, 16 sections) | ✅ | documented practice | n/a - headings and line counts inspected in-tree | 2026-12-11 |
| 21 | Model approval and reliance can sit in the same function, producing a self-certified test conclusion, and no mitigation in circulation closes the loop | ⚠ | inference | n/a - this guide's argument, built on [Sec. 5](#5-the-independence-problem-the-loop-three-arrangements-and-where-the-mitigations-fail) | 2026-12-11 |
| 22 | A GenAI instrument used in control testing can fall outside the model-risk register, outside the operational-risk register (no loss event), and outside a qualitatively-scoped AI register | ⚠ | inference | n/a - inferred from rows 3, 5 and 8 plus the register thresholds in [Sec. 7](#7-where-the-risk-actually-gets-recorded-three-registers-three-thresholds-and-the-gap) | 2026-12-11 |
| 23 | The design rule - automate inputs, not conclusions; separate approval, model, evidence or external assurance, each with a cost - follows from the independence argument rather than from any instrument | ⚠ | inference | n/a - this guide's argument, [Sec. 10](#10-the-second-halfs-design-rule) | 2026-12-11 |
| 24 | Any regulator's explicit guidance on AI in control testing, sample selection by model, or assurance over a control function's own AI | ❌ | supervisory guidance | none found - searches returned nothing and no opened text addresses it ([Sec. 14](#14-what-could-not-be-verified)) | 2026-12-11 |
| 25 | The text of the EU AI Act at article level, from EUR-Lex | ❌ | regulation | https://eur-lex.europa.eu/eli/reg/2024/1689/oj (failed to retrieve) | 2026-12-11 |
| 26 | The content of any ISO/IEC 42001 clause or Annex A control | ❌ | standard | https://www.iso.org/standard/81230.html (metadata only; standard paywalled) | 2026-12-11 |
| 27 | The content of the draft "SI RMF 2.0" | ❌ | standard | https://www.nist.gov/itl/ai-risk-management-framework (landing page only; draft not read) | 2026-12-11 |
| 28 | Cymbal Bank, its controls-testing team, its review assistant, and every figure in [Sec. 12](#12-the-cymbal-bank-worked-example) (71 per cent, 94 per cent, 41 sign-offs) | ✅ | inference | n/a - explicitly fictional and labelled illustrative in [Sec. 12](#12-the-cymbal-bank-worked-example) | 2026-12-11 |

The shape of this audit is the shape of the guide's honesty. The instrument claims in rows 1-15 are strong: they were read on the page that states them, and where the page was secondary (row 16) or where only metadata was available (rows 12, 11) the limitation is in the row rather than in a footnote. The repository measurements in rows 17-20 are exact and reproducible by the commands implied. The argument claims in rows 21-23 are marked as inference, because they are - they are this guide's reasoning, and a reader who disagrees with the reasoning should be able to see exactly which rows are at stake. And rows 24-27 are the ones that matter most for the guide's central caution: **no regulator's position on AI in control testing was found, which is why [Sec. 5.8](#58-the-honest-position) presents the arrangements as unsettled rather than as compliant.**

---

## 14. What Could Not Be Verified

Honesty flags beat fabrication. The following were not confirmed during this pass and are recorded rather than smoothed over. Each entry states what is missing and what follows from its absence.

1. **EUR-Lex could not be opened.** Both the ELI URL and the OJ legal-content URL for Regulation (EU) 2024/1689 failed to retrieve. The AI Act is therefore cited here only at the level of the Commission's own description ([Sec. 13](#13-the-claims-audit) row 15) and a secondary implementation tracker (row 16). **No article-level citation of the AI Act appears anywhere in this guide**, and the phased application dates in row 16 are from a tracker rather than from the instrument. A reader who needs the text must open EUR-Lex themselves.

2. **Whether any regulator has issued explicit guidance on AI in control testing: not found.** Nothing opened in this pass addresses control testing of AI systems, sample selection by a model, or assurance over a control function's own AI. This is the single most important entry in this section, and it must be read carefully: **the absence of evidence here is a limit of this pass, not proof that no such guidance exists.** Supervisory material on the topic may exist in a form that was not reached, in a jurisdiction not attempted, or in a speech or FAQ rather than a formal instrument. What can be said is narrower and is what [Sec. 5.8](#58-the-honest-position) says: no position was found, so the arrangements are presented as unsettled rather than as endorsed.

3. **The FCA's AI page could not be retrieved.** https://www.fca.org.uk/firms/artificial-intelligence failed on every retrieval attempt in this pass. No UK supervisory position is therefore cited, and none is implied. A guide that discusses independence arrangements across jurisdictions would ordinarily want the UK view, and this one does not have it.

4. **ISO/IEC 42001 clause content was not read.** The catalogue page confirms the standard's existence, edition, publication date, page count and committee ([Sec. 13](#13-the-claims-audit) row 12), and the standard itself is paywalled. **No clause, no Annex A control and no certification requirement is described in this guide**, and any statement here about 42001 is limited to its existence as a certifiable AI management system standard, Edition 1, published 2023-12-18.

5. **The content of the draft "SI RMF 2.0" was not read.** The NIST landing page was opened and reports that a draft was released on 9 December 2026 with comments due before 8 February 2027, and that the page has changed its heading from the AI RMF to "SI Risk Management Framework". **What the draft says is not characterised anywhere in this guide**, because it was not read. The observation is recorded because a reader relying on AI RMF 1.0 as current should know that a successor is out for comment at the retrieval date.

6. **`web_search` returned zero results on every query in this pass.** The backend reported a DuckDuckGo CAPTCHA and a suspended Google CSE quota. This is a **tool limitation of this run, not evidence about the world**: every "not found" statement in this section is weakened by it, and the primary sources cited in [Sec. 13](#13-the-claims-audit) were reached by direct URL rather than by search.

7. **The SR 11-7 letter itself now 404s.** Both the letter URL and its attachment failed. Its text was therefore not read, and this guide makes no claim about what SR 11-7 said beyond the one fact SR 26-2 itself states: that SR 26-2 supersedes and replaces it as of 17 April 2026. Where the repository's other guides discuss "the SR 11-7 lineage", that lineage is cited as history, not as current guidance.

8. **No regulator position was found on any of the independence arrangements.** No source opened in this pass states whether separate approval, a challenger model, separate evidence custody or external assurance is expected, sufficient, or inadequate for a control function that tests with a model. That absence is precisely why [Sec. 10.5](#105-arrangements-not-a-framework) calls them arrangements rather than a framework, and why [Sec. 5.8](#58-the-honest-position) says different regulators will plausibly accept different answers.

The honest summary: **the instrument facts are solid, the repository measurements are exact, and the independence argument is this guide's own.** The weakest ground is not the argument - it is the absence of any authority to appeal to on the one question the argument is about, which is also the most reliable signal that the question is genuinely open rather than settled and overlooked.

---

## 15. The Glossary, the Cross-References, and the Closing Summary

### 15.1 Glossary

| Term | Meaning in this guide |
|---|---|
| **AI risk register** | The register whose admission rule is AI-specific failure modes rather than model soundness or loss events; owned by [banking/ai_risk_register_guide.md](./ai_risk_register_guide.md) and, per [Sec. 7.3](#73-the-gap-and-why-it-is-predictable), often scoped in a way that misses the control function's own tooling. |
| **Assurance map** | The matrix stating who assures each material risk or control, by what method, at what depth and how often; the artefact that makes overlaps and gaps visible together ([banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 6.4). |
| **Control envelope** | The declared range in which a model's output is acceptable - input domain, population definition, tolerance bands, refusal behaviour, change triggers - plus its derivation and version binding ([Sec. 3.4](#34-what-the-envelope-contains)). |
| **Control function** | The second-line units whose job is to check rather than to do: risk, compliance, financial crime, internal control, and the testing teams inside them. The operating subject of this guide. |
| **Effective challenge** | Critical, objective analysis by a party with the expertise, independence and standing to change the outcome (SR 26-2's definition); the property an approval loses when approver and beneficiary are the same function ([Sec. 5.4](#54-arrangement-b-a-model-it-approved---the-loop)). |
| **Evidence custody** | Control over who may create, hold and alter a record; separate custody is one of the four independence arrangements and fails when one platform both produces and stores the evidence ([Sec. 5.7](#57-the-mitigations-and-where-each-fails)). |
| **First line** | The business and technology units that own and operate processes and the AI systems in them; they take the risk and complete the RCSA. |
| **Independence loop** | The arrangement in which the party that approves an instrument is also the party that relies on its output, so the approval is self-serving and the conclusion self-certified ([Sec. 5.4](#54-arrangement-b-a-model-it-approved---the-loop)). |
| **Model risk** | The potential for adverse financial consequences from decisions based on model output, with magnitude reflecting inherent risk in the context of model materiality ([Sec. 7.1](#71-three-registers-three-admission-rules)). |
| **RCSA** | Risk and control self-assessment: the process owner's structured statement of a process's risks and controls, valuable precisely because it is self-assessment and therefore not independent ([Sec. 6](#6-rcsa-with-an-ai-population)). |
| **Sample laundering** | The production of a favourable test result by a selector that systematically favours easily-testable instances, so the pass rate measures the selector rather than the control ([Sec. 4.3](#43-control-testing-and-sample-selection), FM-7). |
| **Second line** | The oversight functions - risk, compliance and their testing teams - that set frameworks, monitor, challenge and independently test the first line. In this guide the subject, not the narrator. |
| **Third line** | Internal audit: independent of both other lines, reporting to the audit committee, assuring that the first and second lines operate as the board believes ([banking/grc_in_banking_guide.md](./grc_in_banking_guide.md) Sec. 7). |

### 15.2 Cross-references

- [technology/ai_llm/ai_governance_framework_guide.md](../technology/ai_llm/ai_governance_framework_guide.md) - the governance layer above the models: the instrument landscape (Sec. 2-4), three lines adapted to AI (Sec. 5), model-risk integration and the committee lattice (Sec. 6), lifecycle gates and artefacts (Sec. 7), data and third-party governance (Sec. 8), the banking regulatory mapping (Sec. 9).
- [./ai_risk_register_guide.md](./ai_risk_register_guide.md) - the register itself: the failure-mode inventory (Sec. 3), the controls (Sec. 4), evidence and the audit question (Sec. 5), rating and appetite (Sec. 6).
- [./grc_in_banking_guide.md](./grc_in_banking_guide.md) - GRC operations: the three lines as a working relationship (Sec. 2), control design (Sec. 5), control testing, RCSA and the assurance map (Sec. 6), the third line (Sec. 7), issue management (Sec. 8), KRIs (Sec. 9).
- [./agentic_grc_guide.md](./agentic_grc_guide.md) - agentic GRC, including the agentic-GRC paradox (Sec. 6-7) and the evidence and audit trail for agent work (Sec. 8); the nearest existing treatment of a loop in which agents do the governing.
- [./risk_management_models_guide.md](./risk_management_models_guide.md) - the model-risk discipline and its validation lineage (Sec. 9), and machine learning in risk (Sec. 10): the discipline the tester's own instrument should enter and, per [Sec. 7](#7-where-the-risk-actually-gets-recorded-three-registers-three-thresholds-and-the-gap), does not.
- [technology/ai_llm/](../technology/ai_llm/) - reproducibility, drift, verification and red-teaming depth for the mechanisms this guide names but does not derive, in particular [ai_agent_drift_guide.md](../technology/ai_llm/ai_agent_drift_guide.md) for the limit in [Sec. 3.6](#36-the-limit-stated-honestly) and [ai_verify_guide.md](../technology/ai_verify_guide.md) for the testing evidence format.

### 15.3 Closing summary

This guide has argued that AI risk governance for control functions has two halves, and that almost every programme does the first and calls it the whole. The first half - governing the AI the business uses - is a control-design problem, and it is solvable with an adapted method: the control moves from the output to the envelope, from pass/fail to monitored distribution, from exhaustive population to a sample with a stated basis, and the control language has to say so. The second half - governing the AI the control function itself uses - is an independence problem, because the chain of assurance acquires a node that the second line may itself have approved, and none of the six mitigations in circulation closes that loop; they only make it visible. The failure is structural rather than technical: in the worked example the model was fine and the arrangement was not, and the finding had to be written as an independence finding because a model-quality finding would have been remediated by re-tuning and the loop would have survived. What a bank can do today is choose an arrangement explicitly per instrument, document the residual conflict, require the tester's instrument to appear in the evidence beside the tester's name, and accept that the arrangements are unsettled because no authority was found to settle them.

---

## 16. The Closing Line

**The first half of AI risk governance is a control-design problem; the second is an independence problem, because a second line that automates its own testing with a model it also approved has begun to review its own work.**

