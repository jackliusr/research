# Risk-Based Testing: Product Risk as the Currency for Test Effort

> **Author:** Jack Liu Shurui, Solution Architect  
> **Reviewed:** 2026-12-29  
> **Repository:** https://github.com/jackliusr/research

---
## Table of Contents

1. [Overview: The Gap, The Boundary, The Thesis](#1-overview-the-gap-the-boundary-the-thesis)
2. [What Risk-Based Testing Is, and What It Is Not](#2-what-risk-based-testing-is-and-what-it-is-not)
3. [The Vocabulary This Guide Uses](#3-the-vocabulary-this-guide-uses)
4. [The Arithmetic of Risk, and the Limit of the Arithmetic](#4-the-arithmetic-of-risk-and-the-limit-of-the-arithmetic)
5. [The Methods, Read at Source](#5-the-methods-read-at-source)
6. [From Risk Class to Test Intensity](#6-from-risk-class-to-test-intensity)
7. [Risk-Based Testing Across the Lifecycle](#7-risk-based-testing-across-the-lifecycle)
8. [The Human Factors: Who Sets the Number Seats the Bias](#8-the-human-factors-who-sets-the-number-seats-the-bias)
9. [Evidence-Based Scoring With the Data You Already Hold](#9-evidence-based-scoring-with-the-data-you-already-hold)
10. [Regulated, Safety-Critical and Validation Contexts](#10-regulated-safety-critical-and-validation-contexts)
11. [Risk-Based Testing Inside a Bank's Change Process](#11-risk-based-testing-inside-a-banks-change-process)
12. [Metrics, and Their Abuse](#12-metrics-and-their-abuse)
13. [Test Design Under Risk](#13-test-design-under-risk)
14. [The Case Against Risk-Based Testing, and the Case For It](#14-the-case-against-risk-based-testing-and-the-case-for-it)
15. [A Cymbal Bank Worked Example: Twelve Features, Twenty-Four Person-Days](#15-a-cymbal-bank-worked-example-twelve-features-twenty-four-person-days)
16. [The One-Page Risk-Based Test Strategy](#16-the-one-page-risk-based-test-strategy)
17. [The Claims Audit, What Could Not Be Verified, Glossary and The Close](#17-the-claims-audit-what-could-not-be-verified-glossary-and-the-close)

---
**Verification note for this pass.** Every quotation, date, standard number and citation below was checked at source on 2026-12-29 against on-disk extracts of the pages named. Web search returned empty results on every probe in this environment, so all research was done by direct fetch. Where a source could not be reached — the ISO catalogue pages, the ISTQB glossary, the ISTQB syllabus PDFs, the Polteq PRISMA pages — this guide says so and does not print the content it could not see. §17 is the audit of every claim made here, including the ones withdrawn.

## 1. Overview: The Gap, The Boundary, The Thesis

### 1.1 The Gap in This Repository

This repository has **eight** testing-adjacent guides, several of them a thousand lines long, and the question *which tests should we run, how deep, and on what evidence* has no owner. The literal term does not appear anywhere. Coverage was measured on 2026-12-29 between 13:52 and 13:58 UTC across 738 `.md` files; the counts below are the parent pass's measurement, with a re-check run for this guide in the right-hand column. Zero counts agreed exactly; three non-zero counts differed slightly between the two passes and both numbers are shown rather than one being picked.

| Search term | Files (parent, 738 `.md`) | Files (re-check, 738 `.md`) |
|---|---|---|
| `risk-based test` | 0 | 0 |
| `test prioritisation` | 0 | 0 |
| `exploratory testing` | 0 | 0 |
| `ISTQB` | 0 | 0 |
| `defect leakage` | 0 | 0 |
| `test intensity` | 0 | 0 |
| `ISO/IEC 29119` | 0 | 0 |
| `FMECA` | 0 | 0 |
| `GAMP` | 0 | 0 |
| `TMap` (case-sensitive) | 0 | 0 |
| `test management` | 1 | 1 |
| `risk matrix` | 1 | 0 |
| `IEC 61508` | 1 | 1 |
| `test strategy` | 6 | 6 |
| `test pyramid` | 8 | 6 |
| `product risk` | 11 | 11 |
| `risk-based` | 64 | 58 |

Read the last two rows carefully, because they are the trap. `risk-based` is not scarce in this repository — 58 to 64 files carry it — but the great majority are regulatory: risk-based supervision, risk-based capital, the regulator's risk-based approach to supervising a firm. `product risk` appears 11 times and is usually a governance noun, not a number attached to a feature. The word is everywhere; the practice is nowhere. That gap is the entire reason this guide exists, and §10 returns to it because the collision between the regulator's "risk" and the tester's "risk" is the single most consequential confusion in this domain.

The eight guides that do exist cover everything around the decision and nothing of it:

| Existing guide | Lines | What it owns | Why it does not answer the question |
|---|---|---|---|
| [testable_code_guide.md](testable_code_guide.md) | 1091 | Designing for testability: the four dependencies, seams, test doubles | Testability decides whether a test is *possible*. It says nothing about whether the test is *worth writing* |
| [test_orchestration_guide.md](test_orchestration_guide.md) | 545 | Execution infrastructure, grid orchestration, scheduling, retries | Orchestration assumes the test set has already been chosen and asks what runs when |
| [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) | 1076 | Deterministic simulation of time, network, disk and faults | A simulation is a capability. It multiplies what you *could* test, which makes the allocation problem worse, not better |
| [chaos_engineering_guide.md](chaos_engineering_guide.md) | 899 | Deliberate failure injection in production-like systems | Asks what to break in a running system; assumes the riskiest path is already identified |
| [penetration_testing_execution_standard_guide.md](penetration_testing_execution_standard_guide.md) | 983 | Pen-test execution standard, scoping, rules of engagement, reporting | Security testing has its own scoping logic; it does not allocate functional test effort |
| [bash_testing_in_industry_guide.md](bash_testing_in_industry_guide.md) | 955 | Shell-test harnesses in industry | Language-specific |
| [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md) | 1084 | Comparison of shell test frameworks | Tooling comparison |
| [../banking/penny_test_guide.md](../banking/penny_test_guide.md) | — | The penny test as a reconciliation check | A single technique for a single control; not an allocation rule |

None is about **which tests to run, in what depth, and on what evidence**.

### 1.2 The Boundary, Stated Explicitly

This guide owns **the allocation decision**: which test conditions get attention, how much depth they get, what evidence justifies that choice, when testing stops, and who signed for it.

It deliberately does not re-derive:

- **Designing for testability** — seams, doubles, the four dependencies → [testable_code_guide.md](testable_code_guide.md).
- **Execution infrastructure and grid orchestration** → [test_orchestration_guide.md](test_orchestration_guide.md).
- **Deterministic simulation** → [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md).
- **Production failure injection** → [chaos_engineering_guide.md](chaos_engineering_guide.md).
- **Shell testing** → [bash_testing_in_industry_guide.md](bash_testing_in_industry_guide.md) and [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md).
- **Pen-test execution** → [penetration_testing_execution_standard_guide.md](penetration_testing_execution_standard_guide.md).

And on the risk side of the house, three guides already exist and none of them is this one:

- **The regulatory instrument map and the regulator's "risk-based approach"** → [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md).
- **Operational resilience** → [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md).
- **Model risk** → [../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md).

Event-driven delivery, where risk-based allocation shows up most often in practice as "which consumer we test first", is covered structurally in [event_driven_architecture_guide.md](event_driven_architecture_guide.md) and is referenced here only for that purpose.

### 1.3 The Thesis

**Risk-based testing is not "test the risky things". It is an allocation rule.**

When the effort you can spend is fixed and the surface you could test is not, testing is a portfolio decision. The only currency that makes two features comparable — a payment limit change against a branch-locator refresh — is *product risk*: the likelihood that a defect exists and will be reached, multiplied by the impact if it escapes into production. Nothing else is commensurable across features that differ in every other respect: one is Java, one is COBOL; one has a test oracle, one has none; one has a year of defect history, one was written last month.

Because the currency is an estimate and the allocation is a decision, **the discipline is not the matrix. It is the paper trail behind the estimate**: who set the likelihood, on what evidence — defect history, change size, complexity, the last incident — who disagreed with them, when the number was revised, and which decision the number actually changed. A risk register with no disputed cells and no changed decisions is not a risk-based strategy. It is a spreadsheet.

The characteristic failure mode follows from that: it is not a *wrong* score, it is a score that **changes nothing**. An all-High matrix. A workshop whose output no test plan references. A "Low" that means "we ran out of time" rather than "we judged the impact bounded". Risk-based testing fails quietly, because a plan that looks exactly the same before and after the analysis passes every review.

And the deeper failure for a bank is the word itself. The risk function's "risk" is **the firm's**: operational, conduct, regulatory capital, the loss that hits the P&L and the supervisory finding that hits the licence. The tester's "risk" is **the product's**: a defect escapes and a customer sees the wrong number. Unless the two vocabularies are mapped, the test strategy and the risk register are two documents that never meet in a meeting, and the audit finds **no line from a control to a test**. That is the finding that gets written up, and it is not about testing method at all.

**Corollary, and it is the test of whether any of this is real: a risk-based strategy is only real if it is falsifiable.** You must be able to point at a feature you tested *less than the average*, say what band you put it in, and show the evidence you had for doing so. If every feature received the same effort and the register records twelve Highs, the strategy was equal allocation with an elaborate costume, and a reviewer who asks for one example of a reduction will find that none exists.

### 1.4 A One-Paragraph Answer to "What Is Risk-Based Testing?"

Risk-based testing is the practice of spending a fixed test budget as a portfolio: every candidate test condition is assigned a product-risk estimate — usually a likelihood and an impact, each anchored to written criteria rather than a free integer — the estimates are ranked, and the ranking drives a set of explicit decisions about test design technique, coverage depth, review intensity, the amount of exploratory testing, the exit criteria and the sign-off authority. It is a *sampling* strategy, because exhaustive testing is impossible by definition (§2.5), and a *documented* one, because the estimate is a judgement and the only defence against a judgement is its provenance. It is distinguished from test prioritisation by scope (it re-allocates effort, not just execution order), from a risk workshop by output (it changes a plan, verifiably), and from a risk matrix by substance (the matrix is one notation for the ranking, and the weakest one — §4). Read on in the order §2–§17 appears: §3 is the vocabulary, and half the arguments in this field are two people using "risk" for different objects; §5 names the sources that could not be opened; §6 is the operational core; §14 argues the case against this guide's own thesis at full volume and then the case for it, and declines to pick a winner.

---
## 2. What Risk-Based Testing Is, and What It Is Not

### 2.1 The Definitions That Exist, Read at Source

The secondary literature here is thin enough that the encyclopedia entry carries a maintenance banner. The Wikipedia article **Risk-based testing** (cached 2026-12-29) opens with a notability notice dated February 2012 — "The topic of this article may not meet Wikipedia's general notability guideline" — and closes with the stub template. The banner is not a fact about the topic's importance; it is a fact about the *literature*, and §14 treats it as evidence in the case against. What the article says, in its own words:

> "Risk-based testing (RBT) is a type of software testing that functions as an organizational principle used to prioritize the tests of features and functions in software, based on the risk of failure, the function of their importance and likelihood or impact of failure."

> "In theory, there are an infinite number of possible tests. Risk-based testing uses risk (re-)assessments to steer all phases of the test process, i.e., test planning, test design, test implementation, test execution and test evaluation."

> "Risk can be identified as the probability that an undetected software bug may have a negative impact on the user of a system."

Note what those three sentences establish. First, RBT is described as an **organizational principle** for prioritisation — the article's frame is prioritisation, not allocation, which is the narrower claim this guide argues against. Second, the phrase "in theory, there are an infinite number of possible tests" is the budget problem stated in one line: the article itself connects the method to the impossibility of exhaustive testing. Third, the second sentence is the strong version — risk *re-assessments* steering *all phases* — which is exactly the distinction §2.6 draws between risk-based testing and a risk-based approach to test management.

The article then separates two weights of assessment, and the separation is more useful than it looks:

> "Lightweight risk-based testing methods mainly concentrate on two important factors: likelihood and impact. Likelihood means how likely it is for a risk to happen, while impact measures how serious the consequences could be if the risk actually occurs. Instead of using complicated math, these techniques rely on simple judgments and scales."

> "Heavy-weighted risk-based testing is a method used to test software by focusing on the areas where problems are most likely to happen. The testing team looks for the most important parts of the software that might fail and concentrates on testing those parts more thoroughly."

The second of those two sentences carries a `[citation needed]` tag in the cached extract. That is worth recording: the *definition of the heavyweight method* is, on Wikipedia's own marking, unsourced. The article then lists four heavyweight methods: **Cost of Exposure** ("how likely a problem is and how much it might cost"), **FMEA**, **QFD** (quality function deployment, "risks that might come from not understanding what the users really want") and **Fault Tree Analysis**. It also enumerates four families of risk dimension — business or operational (high use of a subsystem; criticality including cost of failure), technical (geographic distribution of the development team; complexity), external (sponsor or executive preference; regulatory requirements), and an e-business failure-mode list (static content defects, page integration, functional behaviour, availability and performance, usability and accessibility, security vulnerability, large-scale integration). The external family is the one practitioners forget: **"sponsor or executive preference" is listed by the source as a risk dimension.** §8 is largely about that.

### 2.2 The Certification Board's Version, Read at Source

The ISTQB **Certified Tester Foundation Level (CTFL) v4.0** overview page (cached 2026-12-29) is thin but decisive on one point: risk is a *named syllabus chapter*, not a footnote. Under **Managing The Test Activities** the page lists, in order: Test Planning; **Risk Management**; Test Monitoring, Test Control & Test Completion; Configuration Management; Defect Management. The stated business outcomes include:

> "Understand the impact of risk on testing"

> "Identify the test approach and activities to be implemented depending on the context of testing"

The exam is 40 questions, 26 to pass, 60 minutes, per the same page. The syllabus text itself — the chapter prose, the definitions, the worked examples — is in downloadable PDFs whose links the page exposes only behind a download endpoint; this pass did not retrieve them, so **no clause or figure number from the CTFL syllabus is printed in this guide**.

The advanced-level picture is sharper. The **Certified Tester Advanced Level Test Management (CTAL-TM) v3.0** overview page (cached 2026-12-29) lists a content block headed *Risk-based Testing* with six sub-topics:

> Testing at a Risk Mitigation Activity · Identification of quality Risks · Quality Risks Assessment · Quality Risks Mitigation through Appropriate Testing · Techniques for Risk-based Testing · Success Metrics and Difficulties Associated with risk-based Testing

Two things follow. The certification body whose vocabulary the industry uses treats "risk-based testing" **as a whole chapter of test management** — not as a prioritisation trick — and its own sub-topic list names *difficulties* as a topic. Notice also the noun: the CTAL-TM page says **quality risks**, not "product risks". The terminology in the industry's teaching material is not even stable between its own documents and the Wikipedia article's "product risk". §3 fixes one vocabulary for this guide and §5 flags the drift.

For the record on the board itself: Wikipedia's **ISTQB** article (cached 2026-12-29) states it was "Founded in Edinburgh in November 2002" and is "a non-profit association legally registered in Belgium", with "more than 1.4 million ISTQB exams ... delivered and over 1 million certifications issued as of April 2025, with the organization consisting of 69 member boards worldwide representing more than 130 countries" — attributed to ISTQB's own material, and the article carries a self-published-sources maintenance banner. That is a certification body's scale, not a research literature's.

### 2.3 The Standard's Version, and the Paywall

**ISO/IEC/IEEE 29119** *Software and systems engineering — Software testing* is, per its Wikipedia article (cached 2026-12-29), "a series of five international standards for software testing", "First developed in 2007, released in 2013, and revised in 2021", which "defines vocabulary, processes, documentation, techniques, and a process assessment model for testing that can be used within any software development lifecycle". The article tracks the current editions as 29119-1:2022 (Part 1, Concepts and definitions, published January 2022), 29119-2:2021, 29119-3:2021, 29119-4:2021 (all October 2021) and 29119-5:2024 (Keyword-driven testing, December 2024).

On the part this guide cares most about, the article says Part 4

> "provides standard definitions of software test design techniques (also known as test case design techniques or test methods) and corresponding coverage measures that can be used during the test design and implementation processes defined in Part 2"

and that the techniques fall into three categories — specification-based, structure-based and experience-based — with the experience-based category being where exploratory-type technique lives. **The coverage-measure pairing is the important structural fact**: the standard pairs every technique with a measure, which is what makes "how deep did we test this" a question with an answer rather than an opinion.

Every attempt to open the ISO catalogue pages for the 29119 parts during this pass failed (the page fetch engine was refused; see §17). The standard is a paid document. **This guide therefore prints no clause numbers, no risk-process figure numbers and no quotation from ISO/IEC/IEEE 29119.** Where it refers to the standard it refers to the contents the encyclopedia article summarises, and flags that as second-hand. The famously contested status of the standard is documented in the same article's "Controversy" section, which cites a petition against ISO 29119 by the International Society for Software Testing (19 August 2014) and a critical article, "Why ISO 29119 Is a Flawed Quality Standard" (Christie, *Better Software*, 2015). That matters for §14: the most formalised test standard in the field is itself the subject of an organised practitioner revolt, and its opponents' main complaint — that a uniform process model is being imposed on context-driven judgement — is the same complaint that risk-based testing answers *for* when it puts judgement and its paper trail at the centre.

### 2.4 Product Risk Against Project Risk

The word "risk" in a test plan is used for at least two different objects, and conflating them is the first way a risk register becomes decorative.

**Product risk** is a property of the artefact: *there is a defect in this feature, and if it reaches production it will cause this harm.* The subject is the software; the harm is to the customer, the firm's money, or a regulatory obligation. Likelihood is a statement about defect presence and reachability.

**Project risk** is a property of the delivery: *this feature may not be delivered on time, the environment may not be ready, the vendor may not supply test data, the person who knows the ledger may resign.* The subject is the plan; the harm is to the schedule, cost or scope.

A risk register that lists both without labels cannot allocate test effort, because half its rows are about things testing does not test. The remedy is procedural and cheap: two columns, not one register — *product risks*, which drive test depth, and *project risks*, which drive contingency and escalation. The Wikipedia article's "types of risk" families (§2.1) straddle the line: complexity is a product-risk driver, while "geographic distribution of development team" and "sponsor or executive preference" are at best likelihood inputs to a product risk and at worst project risks in disguise.

### 2.5 Testing as Sampling Under a Budget

Two sources, one sentence each, state the whole problem. Wikipedia's **Software testing** article (cached 2026-12-29): "Software testing can determine the correctness of software for specific scenarios but cannot determine correctness for all scenarios. It cannot find all bugs." And the **Risk-based testing** article: "In theory, there are an infinite number of possible tests."

Put them together and risk-based testing stops being a methodology and becomes an identity. There is a finite budget *B*; there is a large or infinite set of possible tests *T*; there is a value function *V(t)* — the expected harm avoided by running test *t*. Choosing a test set under a budget is maximising *V* over a subset of *T* subject to cost. Every test strategy is an approximation of that maximisation, whether or not it says so. Equal allocation is an approximation in which *V(t)* is assumed constant. "Test the happy path" is an approximation in which *V(t)* is assumed to be highest on the path most users take. Coverage-target-driven testing is an approximation in which *V(t)* is assumed proportional to lines executed. **None of these is wrong; each is a claim about the shape of *V*, and each is falsifiable by the same evidence: the defects that escaped.** That is the frame §9 builds the rubric in and §14 refuses to escape. It also gives the honest reason risk-based testing is not a moral improvement: it is a claim about *V*, and claims can be wrong.

The **Software testing** article also supplies the language for what testing is *for*: "Software testing can provide objective, independent information about the quality of software and the risk of its failure to a user or sponsor or any other stakeholder." Information about risk, for a decision — not proof of correctness. The **Verification and validation** article (cached 2026-12-29) notes the definitions are unstable in practice — "the definitions of verification and validation can be inconsistent. Sometimes they are even used interchangeably" — and quotes PMBOK's distinction: validation is "the assurance that a product, service, or system meets the needs of the customer and other identified stakeholders", verification is "the evaluation of whether or not a product, service, or system complies with a regulation, requirement, specification, or imposed condition". This guide uses that distinction from here on: verification against the requirement, validation against the need, because a risk register that only scores requirement conformance will systematically under-score the feature that is *correctly implemented and wrong for the customer*.

### 2.6 Five Things Risk-Based Testing Is Not

**It is not "happy path only".** That is a claim about where users go. Risk-based testing asks where *harm* is, which is frequently off the happy path: an overlimit rejection, a reversal, a duplicate submission, a partial failure. The two heuristics disagree often enough that they must not be confused.

**It is not "skip the boring tests".** Every low band in a risk register is a claim with a burden of proof. If the register cannot produce, for a single feature, the sentence *"we tested this less than average because"*, the register is decoration (§1.3). "Boring" is not an evidence class. "Low usage, bounded impact, no defect history in four releases, no change in this release" is.

**It is not a tool.** No tool scores product risk for you. Tools can hold the register, compute the exposure arithmetic, join it to git churn, and render the burn-down; the judgement is a person's, and the accountability is a named person's (§16's sign-off line).

**It is not prioritisation by order.** Running the High tests first is prioritisation. It changes *sequence*. Risk-based testing changes *depth and quantity*: this feature gets boundary-value analysis plus decision-table coverage plus two exploratory sessions; that one gets a smoke test and a reviewed checklist. A team that reorders its existing test list and calls the result risk-based has not allocated anything — it has sorted it. Felderer and Schieferdecker's paper is titled "a taxonomy of risk-based testing" precisely because the field's practitioners do not agree on which of those activities the term covers; this guide takes the allocation reading for the reasons in §1.3 and states it as a position rather than a fact.

**It is not a substitute for coverage measurement.** The two answer different questions. Coverage measurement says what proportion of a defined structure (statements, branches, requirements, transitions, risk items) the tests *touched*. Risk-based allocation says which structures should be touched at all. A risk register is a hypothesis about where the defects are; coverage is the check on whether the tests went there. Dropping coverage measurement because "we are risk-based now" removes the only mechanical check you own — and §12 explains why the risk register cannot replace it, because the register is written by the same people who would be measured.

### 2.7 Risk-Based *Testing* Versus a Risk-Based *Approach* to Test Management

Two scopes, one word, and the difference is where most implementations fail.

**Risk-based testing (narrow).** The *objects* are chosen by risk: this test condition, in this depth. The output is a test set and a design depth per item. It can be done by one team inside one release, on a spreadsheet, in an afternoon.

**A risk-based approach to test management (wide).** The *whole process* is driven by the risk (re-)assessment: the master test plan's scope and entry criteria, the estimation, the staffing and skill mix (a High-band feature with a complex state machine needs a designer, not a test runner), the environment order, the review gates, the exit criteria, what is reported and to whom, and when the analysis is redone. Wikipedia's own sentence — "uses risk (re-)assessments to steer all phases of the test process, i.e., test planning, test design, test implementation, test execution and test evaluation" — is the wide version. CTAL-TM putting it under test management is the wide version. The narrow version is what a team can do without permission; the wide version is what an audit can see.

This guide covers both but insists on the distinction, because the commonest disappointment is a team that did the narrow version well and watched it change nothing: the exit criteria were still "all planned tests executed", so the Low-band features' single smoke test still gated the release the same way as the High-band feature's decision-table suite. **If the exit criteria do not vary by band, the allocation did not happen** (§7.3).

---
## 3. The Vocabulary This Guide Uses

One sentence each; the consolidated glossary is in §17. Terms are this guide's working definitions unless attributed.

- **Risk** — ISO 31000 and ISO Guide 73 define it as "effect of uncertainty on objectives" rather than "chance or probability of loss" (Wikipedia *ISO 31000*, cached 2026-12-29), which explicitly admits positive as well as negative effects; this guide uses the narrower *downside* sense throughout and says so when it matters.
- **Product risk** — the likelihood that a defect exists and is reachable, times the impact if it escapes; the currency of this guide.
- **Project risk** — a risk to the delivery (schedule, cost, environment, availability of people or data), which drives contingency, not test depth.
- **Risk level (risk class, risk band)** — the ordered category an item is placed in after likelihood and impact are combined; the unit that the intensity table keys on.
- **Risk exposure** — the product form of likelihood × impact, used here only as an *ordinal composition rule*, never as a quantity (§4).
- **Risk matrix** — a grid of likelihood categories against impact categories, each cell mapping to a level; a notation for ordering, not a measurement.
- **Risk identification** — producing the list of candidate product risks (features, conditions, failure modes) before scoring; the step where the unknown unknowns live.
- **Risk analysis** — estimating likelihood and impact for each identified risk and combining them into a level, with the evidence recorded.
- **Risk mitigation** — the action taken to reduce likelihood or impact; in this guide, the test depth and technique allocated, plus non-test mitigations such as feature flags, limits and monitoring.
- **Residual risk** — the risk that remains after mitigation, stated as a band and, at sign-off, in words a risk owner accepts (§15.6).
- **Test condition** — a testable aspect of a component or system, the thing risk is attached to; coarser than a test case, finer than a feature.
- **Test case** — a set of preconditions, inputs and expected results for a specific objective; the unit that costs person-days.
- **Coverage** — the proportion of a defined structure that the tests exercised or checked; defined by what the structure is (requirement, statement, branch, transition, risk item) and meaningless without naming it.
- **Entry criteria** — the conditions that must hold before a test activity starts; in a risk-based plan these are set per band, so a Low-band feature enters with a smoke environment and a High-band one does not.
- **Exit criteria** — the conditions that must hold to declare testing complete; in a risk-based plan these include *residual risk accepted by a named owner*, not only *tests executed*.
- **Defect** — a flaw in the work product; the cause.
- **Failure** — the observable deviation of the system from required behaviour; the *effect* of a defect when the defect is reached.
- **Severity** — the intrinsic consequence if a defect manifests, independent of any schedule or business priority.
- **Priority** — the order in which a defect will be fixed; a business and schedule decision that may legitimately differ from severity.
- **Traceability** — recorded bidirectional links between a risk item, a requirement, a test case and a result; the artefact an audit follows.
- **Defect leakage (escape rate)** — the share of defects found after a release rather than before it, over a stated period and population; the primary empirical check on a risk estimate (§12).

---
## 4. The Arithmetic of Risk, and the Limit of the Arithmetic

### 4.1 Exposure Is Defined as a Product. That Does Not Make the Product a Number.

Every risk-based method in common use composes two or three ratings into one. Wikipedia's **Risk matrix** article (cached 2026-12-29) states the classical form: "Statistically, the level of downside risk can be calculated as the product of the probability that harm occurs (e.g., that an accident happens) multiplied by the severity of that harm (i.e., the average amount of harm or more conservatively the maximum credible amount of harm)."

If probability is a real probability and severity is a real amount of money, that product is a real quantity — expected loss, with a unit. That formulation is defensible and it is not the one most test teams use. Most test teams use *ordinal* ratings: High/Medium/Low, or 1–5, for each axis. The moment you multiply two ordinal ratings you have left the arithmetic:

> "the multiplication of the severity, occurrence and detection rankings may result in rank reversals, where a less serious failure mode receives a higher RPN than a more serious failure mode. The reason for this is that the rankings are ordinal scale numbers, and multiplication is not defined for ordinal numbers. The ordinal rankings only say that one ranking is better or worse than another, but not by how much. For instance, a ranking of '2' may not be twice as severe as a ranking of '1', or an '8' may not be twice as severe as a ranking of '4', but multiplication treats them as though they are."

That is Wikipedia's **Failure mode and effects analysis** article (cached 2026-12-29), and it is the clearest statement of the objection available in a citable form. Read it as a memo to your own risk register: **3 × 5 = 15 has no unit.** It does not mean "15 of anything". It means "the cell that we named 15", where "15" is a label with the arithmetic consequences of a number and none of the meaning. Two consequences that bite immediately:

- **Rank reversal.** A Low-likelihood/high-impact item (1 × 5 = 5) can sort below a high-likelihood/low-impact item (3 × 2 = 6), which may be exactly the wrong answer for a bank. Reversal is not a bug in your matrix; it is what ordinal multiplication does systematically, and the FMEA article says so.
- **The middle anchor problem.** If 3 means "medium", then 2 and 4 are only meaningful by interpolation that the ordinal scale does not license — and two different scorers who agree on High/Low will disagree on 4 in ways that change the score by 33% with no change in judgement.

Wikipedia's Risk matrix article adds a second, weaker note: "Another common problem is to assign rank indices to the matrix axes and multiply the indices to get a 'risk score'. While this seems intuitive, it results in an uneven distribution." That sentence carries a `[citation needed]` in the cached extract, so this guide offers it as a practitioner commonplace rather than a verified finding.

### 4.2 The Standards Admit the Subjectivity, Which Is the Point

The most useful sentence in the whole literature for this argument is in **ISO 26262**. Describing the automotive standard's hazard classification, Wikipedia's article (cached 2026-12-29) says the classifications are severity (S), exposure (E) and *controllability* (C), that ASIL D is "the combination of S3, E4, and C3 classifications" — "an event having reasonable possibility of causing a life-threatening (survival uncertain) or fatal injury, with the injury being physically possible in most operating conditions, and with little chance the driver can do something to prevent the injury" — and then:

> "These severity, exposure, and control definitions are informative, not prescriptive, and effectively leave some room for subjective variation or discretion between various automakers and component suppliers."

The same article records the industry's response: the Society of Automotive Engineers issued *J2980 – Considerations for ISO26262 ASIL Hazard Classification* "to provide more explicit guidance for assessing exposure, severity and controllability for a given hazard."

That is the pattern to copy, and it is a better answer than pretending the scales are objective. A hazard classification standard with legal weight in the automotive industry **says out loud that its own scale definitions are informative**, then publishes additional guidance to narrow the discretion. The corresponding move for a test risk register is not "make the scoring objective" — that is not available — but:

1. **Write anchors.** Each level of each scale gets a sentence describing the observable evidence that puts an item there (§4.4), and the anchor cites data where data exists (§9).
2. **Publish the rubric beside the register**, as ISO 26262's definitions sit beside its levels, so two scorers can be shown to have applied the same scale.
3. **Record the discretion**, in a column: who scored, what they relied on, and what they would need to change their mind.

### 4.3 What a 3×3 Matrix Actually Is: A Sorting Machine

A risk matrix is an instrument for producing a total preorder over items using two component preorders. That is a real mathematical object and it is useful: it takes two judgements people can make — *how likely* and *how bad* — and produces one judgement they can act on. It is not a measuring instrument, and the difference is testable: a measuring instrument's output must be invariant to the choice of scale and the shape of the bins. Wikipedia's Risk matrix article, summarising Thomas, Bratvold and Bickel, says the opposite holds in practice:

> "Thomas, Bratvold, and Bickel demonstrate that risk matrices produce arbitrary risk rankings. Rankings depend upon the design of the risk matrix itself, such as how large the bins are and whether or not one uses an increasing or decreasing scale. In other words, changing the scale can change the answer."

So: **a matrix is a way of ordering, not measuring.** Use it to order. Never quote its output as a quantity. "This feature scored 15" is a category label; "this feature has expected loss 15" is a claim about the world that the method cannot support.

### 4.4 The Recommendation for a Bank: Ordinal Scores With Written Anchors, Never Free Integers

The practice this guide recommends, and the reasoning for each constraint:

**Two scales, scored separately.** Likelihood and impact are estimated from different evidence and by different arguments, and collapsing them into one "riskiness" rating destroys the ability to see why an item is High. A feature with high impact and low likelihood (a rare but catastrophic mis-posting) and a feature with low impact and high likelihood (a cosmetic error on a screen every customer sees) require different tests — a decision table and a reconciliation for the first, a review and a contract test for the second — and a single score cannot express the difference.

**Five levels at most, three is usually enough, and every level carries a written anchor.** The anchor is a sentence with an observable referent. Acceptable impact anchors, for a payments release: *"customers cannot see or move their money"* (5); *"customers are charged a wrong amount and must be refunded"* (4); *"customers see a wrong figure but the balance is correct"* (3); *"staff work around it"* (2); *"cosmetic, on a low-traffic screen"* (1). Unacceptable anchors: "very high", "high", "moderate", "low", "very low" — those are rank labels with no referent, and they will be applied differently in every session.

**Likelihood anchors are evidence classes, not moods.** Acceptable: *"changed in this release and the file has cyclomatic complexity in the top decile"* (4); *"new component, no defect history"* (3); *"unchanged for three releases with no incidents"* (1). Unacceptable: "probably", "could happen", "seems fine" — and note that "new component" must be scored *high* on the novelty argument even though it has no history to leak (§9.4).

**Anchoring trick to avoid.** Do not define the scale by relative comparison ("higher than the average feature", "riskier than last release"). Relative anchors make the score un-auditable, because you cannot reproduce an average the reader cannot see, and they silently move when the portfolio changes — add three risky features and every other feature's likelihood drops. Define *absolute* referents ("three or more escaped defects in the last twelve months"), then calibrate those referents against history (§9.3). The second anchoring trap is the *first item*: whatever the room scores first becomes the de facto scale for everything after it, which is why §8 recommends scoring independently and revealing in a second pass.

### 4.5 What the Arithmetic Cannot Do

Three limits, stated so that no later section overclaims.

It cannot tell you whether a feature is **worth** the effort. Exposure says how much harm you avoid per test; it says nothing about the cost of the test. A 12-day decision-table suite against a 2-day exploratory pass is a different portfolio decision even at identical exposure, and true maximisation would divide by cost. In practice the intensity table (§6) is a coarse stand-in for that division, which is another reason the table must be reviewed, not inherited.

It cannot see a defect whose **failure mode nobody has thought of**. The register enumerates rows; the risk that is not a row has exposure zero in your arithmetic. This is the classic objection and it is correct (§14.3); the only mitigations are exploratory testing as a *different* search pattern (§13.4) and deliberate divergence from known failure classes, not arithmetic.

It cannot **aggregate** scores across items. Expected losses with units can be summed; ordinal rank labels cannot. If your register totals 340, it has produced a number with no meaning, and any sentence of the form "the release carries 340 units of risk" should be struck from the report.

---
## 5. The Methods, Read at Source

### 5.1 What Was Reached and What Was Not

This pass read, on 2026-12-29: the cached Wikipedia extracts listed in §17.1; the ISTQB CTFL v4.0 and CTAL-TM v3.0 overview pages; the ISPE GAMP 5 second-edition product page and its table of contents PDF; the FDA's *General Principles of Software Validation* guidance landing page; the Wikipedia articles for ISO 26262, DO-178C, IEC 62304, IEC 61508, ISO 13485, ISO 31000, Risk matrix, Risk management, Exploratory testing, and the rest of the seed set listed in §17.1.

This pass could **not** reach: any `iso.org` catalogue page (the fetch engine was refused), which closes ISO/IEC/IEEE 29119's text; the ISTQB glossary (`glossary.istqb.org`, which failed to scrape, and which failed for the parent pass too); both ISTQB syllabus PDFs behind the download endpoints; `polteq.com/en/prisma/` (404); `tmap.net/building-blocks/risk-based-testing` (404); `ministryoftesting.com/articles/risk-based-testing` (404); `stickyminds.com/article/strategy-risk-based-testing` (fetch refused); and `onlinelibrary.wiley.com` for the Cox paper's publisher page (fetch refused). §17.2 is the complete list with the URLs.

### 5.2 The Methods, Side by Side

Every "origin" in the table below is a date or attribution that was on the page this pass read; where the page did not say, the cell says *not established here* rather than guessing.

| Method | Origin / date as verified this pass | What it produces | Where it is strong | Where it is weak |
|---|---|---|---|---|
| **ISTQB CTFL v4.0** | ISTQB syllabus lineage; CTFL v4.0 overview page read 2026-12-29; board founded Edinburgh, November 2002 (Wikipedia, cached 2026-12-29) | A shared vocabulary and a syllabus chapter "Risk Management" under Managing The Test Activities; the business outcome "Understand the impact of risk on testing" | Universal vocabulary; teaches the *concepts* to a whole industry at once (over 1 million certifications, per ISTQB's own figure quoted by Wikipedia) | The syllabus text itself is behind download endpoints and was not read here; a chapter is not a method — it delivers no rubric, no anchors, no arithmetic |
| **ISTQB CTAL-TM v3.0** | Overview page read 2026-12-29 | A chapter "Risk-based Testing": testing as risk mitigation, identifying quality risks, assessing them, mitigating through testing, techniques, and *"Success Metrics and Difficulties Associated with risk-based Testing"* | Treats risk-based testing as a management discipline, not a one-off workshop; names the difficulties as a topic | Advanced-level, and the sub-topic list is not the syllabus body; the "difficulties" topic presupposes difficulty that the certification market rarely advertises |
| **PRISMA** (Product Risk Analysis) | **Not reached this pass.** `polteq.com/en/prisma/` returned 404; no other source read | Not described here | — | Unverified. This guide prints no content for PRISMA: no checklist, no severity × probability table, no origin date. It is named in the brief as a method in common use in the Netherlands; that claim is itself from the brief, not from a source read here |
| **TMap** | `tmap.net` read 2026-12-29: "TMAP is Sogeti's body of knowledge for quality engineering and testing in IT delivery"; site advertises "Tmap 30 Years" | Not described here | The BOK's existence and vendor ownership are verified | The risk-based-testing page returned 404; the "product risk analysis" and "risk class" concepts could not be verified and are therefore not described in this guide |
| **FMEA / FMECA** | Wikipedia FMEA (cached 2026-12-29): "developed by reliability engineers in the late 1950s to study problems that might arise from malfunctions of military systems"; "It was one of the first highly structured, systematic techniques for failure analysis" | A worksheet of failure modes, causes, effects, with severity, occurrence and detection rankings combined into an **RPN** (Risk Priority Number); "Sometimes FMEA is extended to FMECA ... with Risk Priority Numbers (RPN) to indicate criticality" | Systematic enumeration of failure modes; a worksheet other people can review; decades of use in safety engineering | Ordinal multiplication produces rank reversals (quoted in §4.1); "The FMEA worksheet is hard to produce, hard to understand and read, as well as hard to maintain"; its results "may not be comprehensive" |
| **AIAG/VDA action priority (AP)** | Wikipedia FMEA (cached 2026-12-29): "The AP replaces the former risk matrix and RPN in the AIAG / VDA FMEA handbook 2019" | A replacement for multiplying three rankings: a rule-based priority that "makes a statement about the need for additional improvement measures" | The industry that invented the RPN retired it in 2019 — a direct precedent for retiring ordinal multiplication | Rule-based AP is still a judgement, just one with a published decision table; not read here |
| **ISO/IEC/IEEE 29119** (Parts 1–5) | Wikipedia (cached 2026-12-29): "First developed in 2007, released in 2013, and revised in 2021"; current editions 29119-1:2022, -2/-3/-4:2021, -5:2024 | A vocabulary, a generic test process model at organisational/management/dynamic levels, documentation templates, test design techniques **with corresponding coverage measures** | The only widely-published framework that pairs each technique with a coverage measure; the process is auditable | Paywalled — no clause printed here; the controversy section records an organised practitioner petition against it (ISST, 19 August 2014) and a "Flawed Quality Standard" critique (Christie, 2015) |
| **ISO 31000** | Wikipedia (cached 2026-12-29): published 13 November 2009; "ISO 31000:2018 was approved and became the new standard. It was last reviewed and confirmed in 2023"; redefines risk as "effect of uncertainty on objectives" | A management vocabulary: risk management framework vs risk management process; the definition of risk; "risk-based thinking" carried into ISO 9001:2015 | Supplies the corporate-risk language that §10 shows is *not* test language; the framework/process distinction is the one an audit will use | Says nothing about testing; adopting its vocabulary into a test register is how "risk" becomes the firm's risk and the allocation stops working |
| **GAMP 5, second edition** | ISPE product page read 2026-12-29: published July 2022, 404 pages; title "A Risk-Based Approach to Compliant GxP Computerized Systems"; TOC PDF lists ch. 5 Quality Risk Management, 5.2 Science-Based Quality Risk Management, 5.3 Quality Risk Management Process, 8.2 Making Risk-Based Decisions, Appendix M3 | A life-cycle framework in which risk decisions are made by "knowledgeable and experienced SMEs" applying "critical thinking" | The largest regulated-industry endorsement of *risk-based* validation: whole chapters, and an appendix, on it | It is a paid guide (member $540, non-member $1125 at the time of reading); the body text was not read here, only the TOC and product page |

### 5.3 The Pattern Across the Methods

Three observations, all of them supported by the table rather than by a single source.

**The methods that are verified are the ones with an arithmetic problem.** FMEA multiplies three ordinals; AIAG/VDA retired it in 2019. Risk matrices multiply two and produce arbitrary rankings (Thomas, Bratvold and Bickel, via Wikipedia). ISTQB teaches the vocabulary but the syllabus chapter is not read here. ISO/IEC/IEEE 29119 fixes the techniques and their coverage measures and leaves risk-based selection largely to the practitioner — which is honest, and is why it is paywalled and contested. **No method in this list supplies a validated formula for converting product risk into test depth.** That absence is the field's real state, and §6 is therefore explicitly a synthesis.

**The vocabulary is unstable across the same discipline, and every method with a governing body has a documented objection to it.** Wikipedia says product risk; CTAL-TM says quality risks; ISO 31000 says "effect of uncertainty on objectives"; the FMEA world says failure modes and criticality; the bank's risk function says operational, conduct and regulatory risk. Five registers, five nouns, one word — §3 fixed one vocabulary for this guide precisely because the alternative is an argument in which both sides are right. And each method's governing body has a published objection to it: ISO/IEC/IEEE 29119 has the ISST petition; FMEA has the rank-reversal critique and the 2019 retirement of the RPN; risk matrices have Cox; ISTQB has a Wikipedia article flagged for excessive reliance on self-published sources. This is not a field where deference settles arguments; it is a field where provenance does, which is the argument of §9.

---
## 6. From Risk Class to Test Intensity

### 6.1 The One Sourced Example of Risk Class Driving Intensity

There is exactly one fully verified instance this pass of a risk class setting *quantitative* test intensity, and it comes from aviation rather than from software-testing literature. Wikipedia's **DO-178C** article (cached 2026-12-29) gives the software level as a function of the failure condition and then the number of objectives:

| Level | Failure condition | Objectives | Of which, with independence |
|---|---|---|---|
| A | Catastrophic | 71 | 30 |
| B | Hazardous | 69 | 18 |
| C | Major | 62 | 5 |
| D | Minor | 26 | 2 |
| E | No Safety Effect | 0 | 0 |

That table is the whole idea of this section, in numbers a safety authority accepts. Level is assigned by the *consequence* class (§10.1), and the consequence class fixes: how many objectives must be satisfied, and — the part most risk-based test plans in banking omit — **how many of them must be satisfied by someone independent of the author.** Level A requires 30 objectives with independence against Level D's 2. Note also that the gradient is not linear: 26 objectives at D, 62 at C, 69 at B, 71 at A. Most of the intensity jump is between D and C. Any intensity table that gives equal steps per band is making an assumption that this evidence does not support.

The other verified standard-side fact is from ISO/IEC/IEEE 29119-4: techniques come with **corresponding coverage measures** (Wikipedia, cached 2026-12-29). That is the mechanical half of "how deep": a technique is a way of generating tests, and a coverage measure is how you know when that technique has been applied enough.

### 6.2 What ISTQB Actually Says About the Approach — and What Was Not Retrieved

The brief asked for the CTFL statement that risk-based testing is one of the test approaches. **That sentence was not on the overview page this pass could read**, and the syllabus PDF was not retrieved, so this guide does not quote it. What the page does state, in the business-outcomes list, is:

> "Identify the test approach and activities to be implemented depending on the context of testing"

> "Understand the impact of risk on testing"

and it lists "Risk Management" as a syllabus topic within "Managing The Test Activities". A reader who wants the syllabus sentence has it in the CTFL v4.0 syllabus PDF; this guide will not reconstruct it. The practical consequence for §6 is that the intensity table below is labelled **synthesis**, not standard.

### 6.3 The Intensity Table

The table is this guide's synthesis. Column by column provenance: *risk class* and *coverage* anchor on the DO-178C and ISO/IEC/IEEE 29119-4 facts above; *technique* draws on the 29119-4 categories (specification-, structure-, experience-based) as summarised by Wikipedia; *exploratory* and *review* weights, *exit criteria* and *sign-off* are this guide's judgement, offered as a starting point that a team must calibrate (§9.3) and review (§16).

| | **Low** | **Mid** | **High** |
|---|---|---|---|
| **Test design technique** | One specification-based technique at the requirement's boundary; smoke path; reuse existing regression | Two complementary techniques (e.g. boundary values + decision table, or state transition + equivalence partitioning) | Three or more: decision table or state transition for the logic, boundary values on every input, pairwise or combinatorial for the configuration space; structure-based coverage (branch, and condition where feasible) as a check |
| **Coverage demanded** | Requirement coverage for the smoke path only; no structural target | 100% of identified test conditions for the feature | 100% of identified test conditions **plus** a named structural coverage target, **plus** a stated number of failure modes exercised from the register |
| **Exploratory testing** | None, or a 30-minute timebox inside the reviewer's day | One charter, one session (60–90 min), debriefed and written up | Two or more charters from different heuristics (data, state, interruption, sequence), sessions debriefed against a checklist, findings triaged to the register |
| **Review depth** | Author self-check | Peer review of the test design | Independent review of design **and** of the risk estimate itself (§8.4); a second scorer signs the band |
| **Test data** | Existing data, refreshed | Purpose-built data including negative and boundary values | Purpose-built data plus production-shaped data (§7.4), with the reconciliation control (§11.5) exercised |
| **Exit criteria** | Smoke green; no open severity-1 or -2 defects against the feature | All identified conditions executed; residuals recorded; no open severity-1 | All of the above **plus**: residual risk band restated after testing and accepted **in writing by the named risk owner**; unknown-unknowns step (§13.4) performed; independent reviewer's note on file |
| **Sign-off authority** | Test lead | Test manager + product owner | Test manager + product owner + named risk owner (for a bank, the accountable risk owner in the first line, §11.4) |
| **Re-score trigger** | On change | On change | On change, or on any new incident in the feature's area, or when the regulator's view changes (§7.5) |

### 6.4 How the Table Is Used — and How It Fails

The table is a *default*, applied to a score produced by the rubric, and the two artefacts must stay separate: the rubric (§9) produces the band; the table converts the band into effort. Keeping them separate is what makes the guide auditable — an auditor can check the band against the rubric without re-deriving the effort, and can check the effort against the table without re-deriving the band.

Three failure modes of the table itself, stated here because §14 depends on them:

**The table is a policy, not a discovery.** Once written it will be applied mechanically. If the Middle band's "two complementary techniques" becomes a checklist tick for every feature, you have bought a more elaborate equal allocation. Countermeasure: the table has a column that says what *not* to do as well as what to do — the Low band needs a written reason, not a default (§16).

**The table's gradient is invented.** Only the DO-178C row's 26/62/69/71 and the independence counts are evidence. The rest of the steps are judgement. A team should back-test the table against last year's escapes (§9.3) before trusting the shape of the gradient; and much of the High band's value is spent *late* — a High-band feature whose independent review lands two days before release has received a Mid-band intervention with High-band paperwork (§7.2).

---
## 7. Risk-Based Testing Across the Lifecycle

### 7.1 The Five Places the Register Has to Appear

A risk-based approach that lives only in a workshop has one appearance. A wide one (§2.7) has five, and each is a different artefact:

**Master test plan.** Scope: which features are in and, more importantly, which are *out* — an explicit exclusion with a risk band and a reason. Entry criteria per band. The intensity table, referenced, not restated. The re-score cadence and its triggers. The naming convention for the risk ID that (in this guide's practice) is the same ID that appears in the test plan, the defect tracker and the audit evidence pack.

**Analysis.** Identification and scoring (§3, §9). Output: register rows with likelihood, impact, exposure, band, scorer, evidence, and the disputed ones marked. Output must include a **"we do not know" class** — items where nobody can name a failure mode and the band is a placeholder. That class is where exploratory testing is aimed (§13.4) and where the register's own arithmetic is weakest (§4.5).

**Design.** The band selects technique and depth per §6.3; the review column lands here. This is the step where the design of the *estimate* is also reviewed, i.e. someone other than the scorer reads the likelihood evidence (§8.4).

**Execution.** Band determines *order* (High first, which is the part everybody does), *retest depth*, and — the part almost nobody does — for a defect found in a High-band feature, the band is re-scored **upward** for the whole feature and any sibling feature sharing the same failure mode. A defect is evidence; if it does not change a score, the score was not an estimate.

**Completion.** The exit criteria are signed per band (§6.3). The completion report states residual risk by band, as counts and share of exposure, not as a total (§12.6).

### 7.2 Shift-Left: Design the Risk Early, Not the Test Late

The risk estimate for a feature is cheapest and most useful when the requirement is still being written, because that is the only moment at which "this is high risk" can change the design. Shift-left rarely means "start writing test cases earlier"; it means three specific things in a risk-based regime:

1. **Identify failure modes at story/requirement review.** A review that asks "how could this harm a customer" produces register rows, not defect counts, and is done in the same hour.
2. **Attach the band to the change request**, before the code exists, so that the design and review depth of §6.3 can be staffed. A High band discovered during execution is a Mid band's worth of work with a High band's paperwork.
3. **Use the band to price the work.** Six days for a feature is a number that has to appear in an estimate before a sprint is committed; if it appears at the end it is a slip.

The caveat, and it is real: likelihood estimates made before code exists are guesses about code that does not exist. The evidence classes of §9 do not apply to a component with no history. Design-stage scoring is a *banding for allocation*, and should be re-scored at code freeze on the actual change size (§9.1). Two scores of the same item, dated, is what the paper trail is for.

### 7.3 Entry and Exit Criteria Tied to Residual Risk, Not Test Count

This is the most consequential change in §7, and the cheapest to check.

**The version that does nothing:** *Exit when 100% of planned tests are executed and no severity-1 defects are open.* It looks risk-aware because the plan was risk-based, and it is not, because the plan's own allocation is what set the denominator. Test 12 features at 2 days each and the exit criterion is satisfied by construction whether or not the High-band feature's decision table was ever built. This is the *characteristic failure* of §1.3 in its purest form: the score changed nothing.

**The version that allocates:** exit requires each band's criteria *and* a restated residual risk. Practically, a completion record that reads: *High band — decision-table suite executed against 14 rules, boundary values at 26 inputs, 4 exploratory sessions, residual risk: the limits-application path is now exercised only in the test environment because the vendor sandbox does not model the intraday limit; accepted by [name] on [date].* A sentence like that can be checked, and an auditor can disagree with it.

**Entry criteria must vary too.** A Low-band feature can enter with a smoke environment and existing data. A High-band feature needs production-shaped data, the reconciliation control available, and a reviewer booked *before* the test window opens. Entry criteria that are identical for every band tell you the allocation is one-directional — depth added, nothing removed — which is a cost story, not a strategy.

### 7.4 Shift-Right: Production as the Calibration Population

Shift-right gives the register the one thing it cannot generate internally: the true outcome.

- **Incident history** is a likelihood input (§9.1). Not "the component is complex" but "the component produced three P3 incidents in four releases".
- **Escaped defects** are the validation population for the rubric (§9.3). If the Low band accounted for 40% of escapes, the Low band's anchors are wrong; that is a falsification, which is what §1.3 asked for.
- **Production coverage** — which code paths are actually run — turns an impact estimate into something closer to a measurement, because exposure depends on reachability. A screen with an impact of 5 that no customer can reach is not an exposure of 5.
- **Monitoring as a mitigation** is a legitimate substitute for test depth in exactly one situation: the impact is bounded, detected immediately, and reversible (a feature flag, a limit, an alert). This is a *risk mitigation* in §3's sense and it must be recorded as such — "accepted with monitoring" is a real answer, and it is a much better answer than "Low because we ran out of time".

### 7.5 Re-Scoring: The Triggers, and Why a Re-Score Is Evidence

A score with no revision date is a first impression. Five triggers that should force a re-score:

1. **A new or changed requirement.** Impact may move; reachability certainly does.
2. **A defect found in the feature, or in a sibling with the same failure mode.** Likelihood is a statement about defect presence; a defect is direct evidence.
3. **A change in the regulator's view** — a new circular, a supervisory letter, an exam finding in the same control. Impact is a function of consequences, and for a regulated firm the regulator *is* a consequence.
4. **A code-level fact: the change is larger than scoped, or the file's complexity crossed a threshold** (§9.1).
5. **An incident in production in the area, or a score that no longer explains what you are seeing.** The register disagreeing with the incident log is data about the register.

Each re-score records who changed what and why. That is not bureaucracy for its own sake: it is the only artefact that distinguishes a register from a workshop output, because it demonstrates the number was doing work.

### 7.6 Risk Burn-Down, and What It Actually Measures

Plotting "exposure remaining" against time is increasingly popular and almost always mislabelled. What a burn-down can honestly plot:

- **Count of register items not yet tested, by band.** A work-tracking number. Honest, boring, useful.
- **Share of exposure whose tests are complete at the depth the table demands.** A compliance number: it tells you whether the plan was executed, not whether the risk went away.
- **Open defects in High-band features, by age.** A quality signal.

What it **cannot** plot: risk reduced. Tests do not reduce risk in the register's own arithmetic; they reduce *likelihood of escape*, and the register's likelihood was about defect presence. After a test run, the honest statement is *"we now know more about this item's defect status"*, not *"risk fell from 20 to 4"*. A burn-down that converts "tests executed" into "risk retired" has turned a tracking artefact into a claim about the world that nobody measured. If a chart must be shown, the honest one is the second bullet above, labelled as execution compliance with the stated depth — and the residual-risk statement at the end of §15.6 is where the *claim* belongs.

---
## 8. The Human Factors: Who Sets the Number Seats the Bias

### 8.1 The Sourcing Caveat, Given First

This section is the guide's analysis. The bias names below — anchoring, availability, optimism, the highest-paid person's opinion, groupthink — are standard practice labels; this pass did **not** read the primary research literature on any of them and therefore quotes no study, no effect size and no percentage. What *is* sourced is narrower and more useful: the Wikipedia article's risk-dimension list includes **"sponsor or executive preference"** as a risk factor (cached 2026-12-29), and ISO 26262's definitions "leave some room for subjective variation or discretion between various automakers and component suppliers" (also cached). Those two statements bracket the problem: the highest-paid person is officially a *dimension of risk*, and the standard-setting body officially concedes the discretion.

That is not a quirk of the sources; it is the actual structure of the problem. **The exposure number is a judgement with an author.** Everything below follows from taking that sentence seriously.

### 8.2 The Six Ways a Score Becomes a Mood

**Anchoring.** The first feature scored sets the scale for every subsequent one, because a room asked to say "5" for something has agreed what 5 means. Anchoring also comes from outside: if the release has been publicly called "high risk" by a programme director, every item is scored against that word.

**Availability.** The last incident comes to mind. A payment failure last month makes all payment items feel likely; a feature with no incident history feels safe, which is precisely the wrong reading of a *new component* (§9.4). Availability systematically biases likelihood toward recent and vivid events, and it is why §9 prefers counts of defects per component over recollection.

**Optimism of the author.** The person who wrote the code scores the code. They know how it works, they know what they tested while writing it, and their estimate of the likelihood of a defect is an estimate made by the same mind that inbuilt the assumptions. Their design is not more likely to be wrong in their eyes; their knowledge masks the unknown.

**The HiPPO.** "Highest-paid person's opinion." A sponsor's assurance that a feature is fine is, per Wikipedia's own risk-dimension list, a *stated risk factor* ("sponsor or executive preference"), which is a tactful way of saying that executive preference is a source of risk rather than evidence about it. If the sponsor's preference changes the band, the band is a record of the sponsor's preference.

**Groupthink.** A workshop that scores aloud agrees quickly. The second speaker hears the first; disagreement costs social capital; the register is signed by a group, which means it is signed by nobody.

**The "score everything 4" collapse.** The endpoint of all of the above. Every feature is High — or every feature is 3 × 3 = 9, which is the same thing with a matrix. This is not a scoring error; it is the *absence* of a decision, recorded with the appearance of one. Note the arithmetic trap: if everything is 4, the allocation is equal, the matrix can no longer distinguish anything, and the release still went out with the same plan as before — §1.3's characteristic failure. And it is worse than having no register at all: it consumes a workshop, produces a document, is presented to a committee, and creates the impression that a judgement was made — which means the next release's real risk question ("are we sure about the limits change?") gets answered with *"we did a risk-based assessment"*. A missing register at least leaves the question open.

### 8.3 Mitigations That Actually Change the Number

Five, ordered by how cheaply they can be introduced.

**Independent scoring, two passes, one reveal.** Two people score the same list privately (likelihood and impact separately), then compare. Disagreements are the *output*, not a problem: a whole band apart means the anchors are ambiguous or one scorer has evidence the other lacks, and both are worth fixing. This is the single highest-value control in this guide and costs an hour.

**Structured dissent.** A named "red team" role on the register whose job is to argue the band down and the band up — specifically to say, in writing, "I score this 4, not 2, because of the rule count." A dissent column that is empty after three releases is not evidence of agreement; it is evidence of a churn.

**Delphi for the expensive items.** For High-band candidates, score in two rounds with the reasons circulated between them and the scorers anonymous to each other. Cheap to run by email; specifically designed to remove the HiPPO's floor effect. Kept for a handful of items per release because it is slower than a session.

**Calibration against defect history, before the workshop.** Give the room the last three releases' actual escapes by band and by component, and ask what score would have predicted them. This is the reference-class check: *last three releases: what actually shipped defective?* Not "what did we think was risky" — what shipped defective. It anchors the scale to outcomes instead of moods (§9.3).

**Pre-mortem, in fifteen minutes.** "It is six months later and this release caused a production incident. Write the incident headline." This produces register rows that no impact-vs-likelihood grid would produce, because it searches for narratives rather than scores. It is the only one of the five mitigations that targets the *identification* step (§3) rather than the scoring step — which means it is the only one that can add a row nobody had.

### 8.4 Who Signs the Number, and Why the Signature Is the Control

A register should carry, per row: **scored by**, **evidence relied on**, **disagreement recorded**, **re-scored on**, **re-scored because**. That is five columns and it is the entire paper trail the thesis in §1.3 asks for. An auditor can read those five columns and ask "what did you do differently because of this number?" — and the answer is either a plan change with a date, or nothing.

Who signs: for a High band in a bank, the accountable risk owner in the first line (§11.4), not the test manager. The reason is not ceremony. The band is a claim about *the firm's* exposure to a product defect; the person accountable for that exposure is the person who must be able to say no to the release. If the test manager is the only signer, the signer has the responsibility and no authority, which is exactly the state in which the number is quietly revised downward at the end of the quarter.

---
## 9. Evidence-Based Scoring With the Data You Already Hold

### 9.1 Six Inputs You Have Without Buying Anything

The rubric below uses only data a bank's delivery function already holds. Each input is a *likelihood* input unless noted; none of them is a research finding, and the weights are the guide's synthesis, to be calibrated per §9.3.

| Input | Where it comes from | Why it bears on likelihood | Failure mode of the input |
|---|---|---|---|
| **Defect density by component** | Defect tracker, last N releases, normalised by size | Components with a history of defects have a higher rate; the best single predictor available | Understates new components (which have none); distorted by a release where test effort varied — normalise by test effort, not just by size |
| **Change frequency / churn** | Version control: lines changed per release, number of commits touching the file | Repeated change is where defects are introduced; large changes in one release are worse than the same total spread over many | Rewards large mechanical commits (formatting, dependency bumps) — filter those; and treats a 200-line rewrite like 200 unrelated lines |
| **Complexity** | Cyclomatic complexity, branch count, file size, decision-point count | Higher complexity means more paths, and test design covers fewer of them proportionally | Complexity tools are language-dependent and can be gamed by refactoring that changes nothing |
| **Incident history** | Production incident log by component and severity | Direct evidence of escaped defects and their real consequences; also gives the *impact* anchor its referent | Under-records near-misses; over-weights vivid recent incidents (availability, §8.2) |
| **Prior escape rate** | Escaped defects / defects found, by component or team, over a stable period | Tells you whether previous allocation was adequate *for that component* | Circular for the newest components; and a component tested by a strong team has a good rate for reasons a rubric cannot see |
| **Coverage history** | Coverage measurements per component, last release, with the measure named | A path never executed is a path whose behaviour nobody knows | Line coverage overstates structural confidence; coverage of the *last* release says nothing about the new code |

### 9.2 A Transparent Additive Rubric

Two separate additive scores, because §4.4 requires likelihood and impact to be estimated independently. Weights are illustrative and must be calibrated (§9.3). Capping at 5 on each axis preserves the ordinal discipline of §4.4: the points are a way of *applying anchors*, not of pretending to measure.

**Likelihood points (0–5 from the sum, capped at 5):**

| Evidence | Points |
|---|---|
| Escaped defects from this component in the last 4 releases: 0 / 1–2 / 3+ | 0 / 1 / 3 |
| New component (no history at all) | +2 |
| Change size in this release: none / <50 lines / 50–400 / >400 lines | 0 / 1 / 2 / 3 |
| Cyclomatic complexity or branch count in the top decile for the codebase | +1 |
| Changed by a team or pair that has not owned this component before | +1 |
| Structural coverage of this component last release below the team's target | +1 |
| An open production incident on this component at scoring time | +2 |

**Impact points (0–5, capped):** scored directly against the written anchors of §4.4, then reduced by any of the following that applies, each with a written reason: the failure is **detected by an automated control before the customer sees it** (−1); the effect is **reversible within the same day with no customer action** (−1); the affected population is **staff only** (−1); the **regulator is the counterparty** (no reduction, and a floor of 4). The reductions are deliberately narrow, and each must name the control that provides it — "there is monitoring" is not a control unless you can name the alert, its threshold and who answers it.

**Band:** the pair (likelihood, impact) maps through the matrix to High / Mid / Low. Sub-scores and the evidence for them go in the register row, not in a separate appendix.

The point of the additive form is not precision; it is that **two people can disagree about a specific line item instead of about a band.** "I think this is a High" is unarguable. "You scored 0 for escaped defects but this component produced two last release" is a conversation with an outcome.

### 9.3 Back-Testing the Rubric Against Last Year's Escapes

A rubric that has never been checked is an opinion with a table. The check is a two-hour exercise, annual or per major release:

1. Take the last 12 months of **escaped** defects — the ones found in production, with their component and severity.
2. Take the components as they stood at the *previous* scoring point, and score them with the current rubric, using only the evidence that existed then (this is the discipline that makes it a test rather than a retrodiction).
3. Ask three questions: **Was the escaped defect's component in the top band?** (sensitivity). **What share of the top band's components had no escape?** (precision). **Which of the escapes came from the bottom band?** (the falsification — §1.3).
4. Adjust the *anchors and the weights*, not the number of Highs, and record what changed and why.

Two honest outcomes are likely, and both are useful. The rubric misses escapes on **new components** (§9.4) — the classic pattern, because a history-built score cannot see a component with no history. Or it over-concentrates: the top band is full of components that have always been fine, because history and complexity co-vary with being large and old. Either outcome is a *falsification of a specific claim*, which is what a risk-based strategy needs to be able to produce.

There is a trap in the exercise itself: score only the components that escaped and you will conclude the rubric is perfect. The denominator is every component scored the same way at the same time, escapes or not.

### 9.4 The Novelty Factor, and Why History Cannot Cover It

A history-built score has a hole the size of the newest thing. A component shipped last month has: no defect density, no escape rate, no incident history, no coverage history, possibly no churn figure. Five of the six inputs of §9.1 are empty, and the sixth (complexity) is a property of code that has never run under production load.

The failure mode is not that the score is low — it is that the score is *confidently* low, because zero escaped defects reads as a good record. **Zero history is not zero risk; it is unknown risk.** Hence the "+2 for a new component" row in §9.2, and hence a register convention: a new component may not be scored Low. If its evidence is thin, the band is Mid by default with the reason recorded as *"insufficient history; band set at Mid pending first production release"*. Two further mitigations, both cheap:

- **Borrow the reference class.** Score the new component against the *last* component the same team built, and against the failure modes from its post-release incidents. Same-team, same-architecture history transfers better than nothing.
- **Price the novelty explicitly.** The first production release of a new component is where likelihood is highest for reasons that have nothing to do with its code; a release-scoped flag ("first production release: +1 band floor") encodes it without pretending to measure it.

The same logic applies to a *rewritten* component: a component whose history is good and which was rewritten this release is a new component with an old name. Churn (§9.1) is the input that catches it, and the first-production-release rule should be applied to the rewritten path, not just to new files.

---
## 10. Regulated, Safety-Critical and Validation Contexts

### 10.1 The Five Regimes That Already Do Risk-Based Intensity, With Dates

These regimes are worth reading not because a bank must comply with them, but because each has already answered — in public, in a standard — the question this guide asked in §6: *how does a risk class change the amount of verification demanded?* Each answer is quoted or dated from the page this pass read on 2026-12-29.

**IEC 61508 and the safety integrity level (SIL).** Wikipedia's **Safety integrity level** article: in functional safety "SIL is defined as the relative level of risk-reduction provided by a safety instrumented function (SIF), i.e. the measurement of the performance required of the SIF", and "In the functional safety standards based on the IEC 61508 standard, four SILs are defined, with SIL4 being the most dependable and SIL1 the least." The article is explicit that the level is *assigned by risk analysis*: "Assignment, or allocation of SIL is an exercise in risk analysis where the risk associated with a specific hazard ... is calculated without the beneficial risk reduction effect of the SIF. That unmitigated risk is then compared against a tolerable risk target", with "each order of magnitude of risk reduction that is required" correlating with an increase in SIL, and the methods named as risk matrices, risk graphs and layer of protection analysis (LOPA). Wikipedia's **IEC 61508** article states the parent standard's core: "Central to the standard are the concepts of probabilistic risk for each safety function. The risk is a function of frequency (or likelihood) of the hazardous event and the event consequence severity", plus "Zero risk can never be reached, only probabilities can be reduced" and "Non-tolerable risks must be reduced (ALARP)".

The same SIL article's "Problems" section is the most candid thing in this literature, and this guide quotes it because §14 needs it: among the problems are "Poor harmonization of definition across the different standards bodies which utilise SIL", "Process-oriented metrics for derivation of SIL", "Estimation of SIL based on reliability estimates", and "System complexity, particularly in software systems, making SIL estimation difficult to impossible." It goes on to name the resulting tautology — "This system is a SIL N system because the process adopted during its development was the standard process for the development of a SIL N system" — and the misuse of applying the concept to a component: "This software is SIL 2". **That last item is the closest thing in the literature to a direct warning against the most common risk-based testing error: assigning a risk class to an artefact because of the process used to produce it.** A test-intensity band justified by "we always do High for payments" is the same tautology with the noun changed.

**ISO 26262 and the ASIL.** Wikipedia's article (cached 2026-12-29): "the first edition (ISO 26262:2011), published on 11 November 2011" and "the second edition (ISO 26262:2018), published in December 2018"; the standard "is an adaptation of the functional safety standard IEC 61508 for automotive electric/electronic systems" and "is a risk-based safety standard, where the risk of hazardous operational situations is qualitatively assessed and safety measures are defined to avoid or control systematic failures". ASIL comes from severity × exposure × controllability, with QM below ASIL A ("there is no safety relevance and only standard quality management processes are required") — and, as quoted in §4.2, the definitions are "informative, not prescriptive".

**DO-178C.** Wikipedia's article: published as DO-178C/ED-12C, "completed in November 2011 and approved by the RTCA in December 2011. It became available for sale and use in January 2012"; FAA approved AC 20-115D on 21 July 2017 designating it an "acceptable means, but not the only means" of compliance. The intensity mechanism is the Level table of §6.1. Two further facts from the same article matter to this guide's §7: "processes (and their concrete activities) must have well defined entry and exit criteria, according to DO-178C, and a project must show that it is respecting those criteria as it performs the activities in the process" — and the objectives "with independence" define who may verify what: "the person verifying the item ... may not be the person who authored the item and this separation must be clearly documented."

**IEC 62304 and ISO 13485 for medical device software.** Wikipedia's **IEC 62304** article: the standard "specifies life cycle requirements for the development and maintenance of medical device software", "was first published in 2006 and amended in 2015", and "was reviewed and confirmed in 2023". It addresses "software of unknown provenance (SOUP)", requiring identification of SOUP components, documentation of applicable requirements, "evaluating known anomalies, and managing risks associated with their use", with activities depending on the software safety classification — and risk management is one of its general requirements, with ISO 14971:2019 cited in the article's references. Wikipedia's **ISO 13485** article: the current edition "was published on 1 March 2016" and "reviewed and confirmed by ISO in 2025"; certification is voluntary; the standard "places specific emphasis on resource and environment management".

**FDA and GAMP 5 for computerised systems.** The FDA's *General Principles of Software Validation* landing page (read 2026-12-29) describes guidance that "outlines general validation principles that the Food and Drug Administration (FDA) considers to be applicable to the validation of medical device software or the validation of software used to design, develop, or manufacture medical devices", and states: "This final guidance document, Version 2.0, supersedes the draft document, General Principles of Software Validation, Version 1.1, dated June 9, 1997." The issue date of the final version was not on the page as read, so it is not printed here. ISPE's **GAMP 5** product page (read 2026-12-29) gives "Published: July 2022", "404 pages", and the full title *ISPE GAMP® 5: A Risk-Based Approach to Compliant GxP Computerized Systems (Second Edition)*; the table of contents PDF shows chapter 5 "Quality Risk Management" with 5.2 "Science-Based Quality Risk Management" and 5.3 "Quality Risk Management Process", section 8.2 "Making Risk-Based Decisions", and Appendix M3 "Science-Based Quality Risk Management". The product page states the guide "highlights the importance of applying 'critical thinking' by knowledgeable and experienced SMEs when defining the appropriate approach for specific circumstances" — which is, in a regulated-validation vocabulary, §8's argument that the judgement and its author are the control.

### 10.2 The Banking Version: Two Words, Two Objects, One Disaster

Now the part that matters most for this repository, and the reason §1.1's count of 58–64 `risk-based` files was a warning rather than a comfort.

**The regulator's risk-based approach is about the risk of the FIRM to the SUPERVISOR.** It is a statement about how a supervisor allocates *its* supervisory effort: which institutions, which activities, which examinations get more attention, on the basis of the firm's risk profile — its capital, its conduct history, its control environment, its resolvability. The object is the *institution*. The unit is the firm. The consumer is the supervisor and the firm's board and risk committee. This is the sense in which [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) owns the term: it is a regulatory-instrument concept, sitting alongside capital, conduct and outsourcing requirements. The same vocabulary is what [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) uses when it speaks of important business services and impact tolerances — again, the object is the service and the firm's ability to keep it running.

**The tester's product risk is about the risk of a FEATURE to the PRODUCT.** The object is a change; the unit is a test condition; the consumer is the release decision. Its likelihood is "does a defect exist and will it be reached"; its impact is "what happens to the customer, the money, the obligation". Nothing in it is about the firm's risk profile.

**Conflating them is the commonest misuse of the term in banking**, and it has a specific, recognisable signature: a test strategy that says "risk-based" and then cites the firm's risk rating, the business unit's operational-risk score, or the criticality tier of the application — none of which varies between two features in the same application. The same confusion appears as: *"the change is low risk because the application is not in the important business services list."* That sentence uses a firm-level classification to answer a feature-level question, and it will be wrong in exactly the case that matters — a small change to a non-critical application that nevertheless hits a customer's money.

A second, subtler form: **ISO 31000's definition of risk as "effect of uncertainty on objectives" is the firm's definition, and it is not the tester's.** It is agnostic about sign (it "caus[es] the word 'risk' to refer to negative consequences of uncertainty, as well as positive ones", per Wikipedia's ISO 31000 article, cached 2026-12-29), it is about objectives rather than defects, and it is designed to be a management vocabulary for a whole enterprise. Adopting it wholesale into a test register loses the two things the test register needs: *likelihood of a defect* and *impact if it escapes*. The two vocabularies are not in competition; they are different layers. The fix is a mapping, and the mapping has to be written down or the audit will not find it.

### 10.3 The Mapping Table: Firm-Level Risk to Feature-Level Test Intensity

This is the join that §1.3 said is usually missing. Left column: the risk taxonomy the risk function already uses. Right column: what a test plan does about it. The mapping is this guide's synthesis, and the middle column is the one that has to be filled with the firm's own anchors.

| Firm-level category (risk function's view) | What it means for a *feature* (the product-risk reading) | Test intensity consequence |
|---|---|---|
| **Conduct risk** — customer outcome, fair treatment, disclosure | The feature can produce a wrong outcome for a customer that they cannot see or correct: a mis-applied fee, a wrong interest figure, a mis-set limit | Impact floor 4; decision table over the fee/interest rules; boundary values on every rate and limit; a named conduct-risk owner in the sign-off; a reconciliation control exercised in test (§11.5) |
| **Regulatory breach / reporting** | The feature affects a regulatory return, a threshold, or a control the regulator examines | Impact floor 4; a test condition traced to the specific obligation; independent review; evidence retained for the examination cycle |
| **Financial risk / accuracy of records** | The feature moves money or changes a ledger, an accrual, or a position | Impact floor 4; reconciliation and reversal paths tested, not only the happy path; state-transition coverage; the penny test and equivalent controls exercised |
| **Financial crime** (sanctions, AML, fraud) | The feature changes screening, limits, or a decision that can let a payment through | Impact floor 5; decision-table coverage of the screening rules; independent review of the rule set; the false-negative path tested explicitly |
| **Operational risk — process execution** | The feature changes a manual control, a maker-checker step, or an operational process | Impact 3; process path coverage; the exception path with the same depth as the normal path |
| **Operational risk — system availability** | The feature creates a new dependency, load, or failure mode at run time | Impact 3 for the functional risk plus a resilience question: does the operational-resilience guide's scenario cover this dependency? ([../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md)) |
| **Third-party / outsourcing** | The feature consumes a vendor service or a cloud component | Likelihood +1 or +2 (unowned code, unknown defect history); SOUP-style handling per IEC 62304's approach: identify the component, record known anomalies, manage the risk — as the IEC 62304 article describes; contract and service-level evidence reviewed |
| **Model risk** (if the feature contains a model or an ML component) | The feature's output is produced by an estimated function, not a rule | Routed to [../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md) for the model-specific evidence (validation, monitoring, drift); the test plan still owns the *behavioural* risk: does the model's output move a customer outcome, and can that be tested at the boundary? |

The instruction that makes the table usable is one sentence: **the left column must never be copied into the risk column of the test register.** The test register's risk column holds a feature, a failure mode and a band. The left column belongs in a *traceability* column, so that when the audit asks "which control does this test evidence", the answer is available (§11.5).

---
## 11. Risk-Based Testing Inside a Bank's Change Process

### 11.1 Change Classification and the Risk Band Are Two Different Classification Systems

Every bank's change process classifies changes — Standard, Normal, Significant/Major, or an equivalent. Most banks also classify the *application* (critical, important, tier 1). Neither is the risk band of §6, and neither can replace it:

- **Change classification** is about *authority and control*: who approves, what evidence is required, whether a CAB sees it. Standard changes are pre-approved because they are low-consequence and repeatable.
- **Application criticality** is about *the service*: whether the application supports an important business service.
- **The product-risk band** is about *this feature and its failure modes*.

A change can be a Standard change (a routine, pre-approved modification) and still carry a High feature band — the classic case is a "routine" change to a rate parameter that moves a customer's interest accrual. Conversely, a Significant change to a reporting pipeline can carry Mid-band features. **The band feeds the change classification as an input, not the other way round**; using the change classification as the band is §10.2's misuse wearing a process hat.

### 11.2 What the Register Should Carry Into the CAB

For a change that reaches the board: the band distribution (count by band), the share of exposure in the High band, the High band's residual-risk statements with names, and the *reductions* — the features tested less, and the reason. That last item is the one nobody puts in a paper, and it is the one that demonstrates the allocation was real (§1.3). A CAB paper that lists only what was tested at full depth has presented half the decision.

### 11.3 Evidence for the Audit Committee

An audit committee is not asking whether the testing was good. It is asking whether the *controls* work and whether the evidence of their operation exists. In a risk-based regime the answerable artefacts are:

| Question the committee (or internal audit) asks | Artefact that answers it |
|---|---|
| How do you decide how much testing a change gets? | The rubric (§9.2) and the intensity table (§6.3), with a revision date |
| Are there changes you tested less than others? | The register's Low band, with the written reason per item |
| Who decided, and on what evidence? | The five paper-trail columns of §8.4 |
| Did the decision change anything? | One dated example: a band that changed a plan, or a defect that raised a band |
| How do you know the rubric is any good? | The back-test of §9.3, with the escapes it missed |

The fifth row is the one that separates a risk-based programme from a risk-based document. Most programmes can produce rows one to four. The back-test is a record of being wrong, and organisations that do not keep records of being wrong cannot produce it.

### 11.4 Where the High-Risk Change Criteria Come From

A bank's "high-risk change" criteria are usually a list: touches a critical application, touches money movement, touches a regulatory return, changes a control, changes a limit, involves a new third party, is the first release of a new component, is a large change. Note that each of these is a *likelihood or impact input* in the §9 rubric — not a parallel system. The clean implementation is that the high-risk-change list is expressed as **automatic floors on the band**, and the rubric handles the rest:

- Touches money movement, a limit, or a regulatory return → **impact floor 4**.
- First production release of a new component, or a rewrite → **likelihood +2** (the novelty factor, §9.4).
- New third party or cloud dependency → **likelihood +1**, plus the outsourcing evidence.
- Changes a manual control or a maker-checker step → **impact floor 4**, and the control's own test evidence required in the pack.

Floors are auditable; adjectives are not. "This is a high-risk change" cannot be checked. "Impact floor 4 because the feature moves money" can.

### 11.5 The Audit Question, and the Chain It Demands

The question is not "was this tested risk-based". It is:

> **Which control does this test evidence?**

Answering it requires a four-link chain held in one place: **obligation/risk → control → test → result**. In the language of §3: the risk row (product risk, band) is linked to the control it is meant to prove, and the control to the test case, and the test case to the result and the date. The link that is almost always missing is the first one — the join from a control in the risk-and-control matrix to a specific test case. And the join from the *firm-level* control language to the *feature-level* test language is exactly the mapping table of §10.3.

A concrete instance of the reconciliation point, since it is the one banking test every payments release already has: the penny test ([../banking/penny_test_guide.md](../banking/penny_test_guide.md)). It is a *control* — a reconciliation that proves a round-trip of value. In a risk-based plan it should appear as: risk row *"outbound transfer limit applies before the ledger posting"*, control *"round-trip value reconciliation"*, test *"one-unit round trip through the limit boundary, reversed"*, result *"executed 2026-xx-xx, matched"*. Four links, one row, and an auditor can follow it. Without the chain, the penny test is a habit rather than evidence.

### 11.6 Model Risk and ML Components: A Boundary, Not a Duplication

Where a feature contains a model — a scoring model, a pricing model, an ML component — two risks coexist and must not be merged. The **model risk** (the model is wrong, unstable, drifting, or being used outside its validation) is owned by [../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md): that guide owns validation, performance monitoring, and the governance artefact. The **behavioural product risk** (given a model output, does the software apply it correctly, at the boundary, and report it correctly to the customer) is this guide's: equivalence partitioning over the output range, boundary values at the thresholds, decision tables over the business rules that consume the score, and an explicit test that the *displayed* reason a customer sees is consistent with the reason actually applied. A bank that treats an ML component as "model risk, therefore not our problem" has left the behavioural risk unowned; the model can be perfectly valid and the feature still charge the wrong fee.

---
## 12. Metrics, and Their Abuse

### 12.1 Defect Leakage (Escape Rate)

Definition used here: the number of defects found *after* a release, divided by the number found before it plus after it, over a stated population (component, release, quarter). Example: 180 defects found before release and 20 after → leakage 20/200 = 10%.

Three things to get right, none of them hard, all of them commonly wrong. **State the denominator** — an escape *count* without the found-before count is uninterpretable, because "20 escapes" is good for a release that found 400 defects and terrible for one that found 40. **State the window** — defects found within 30 days of release, or within the release cycle, or within the quarter in which the change shipped; windows that keep moving make the series meaningless. **Segment by band** — the whole point of the metric in a risk-based regime is to check the band, so leakage must be reported *per band*, and a global 10% that hides a 40% leakage in the Low band is a metric that conceals the finding it exists to produce (§9.3).

### 12.2 Escaped-Defect Severity

Leakage counts escapes; severity tells you whether the allocation was wrong in a way that mattered. Report *escaped defects by severity and band* — and note that severity here means the realised production severity, not the severity assigned at triage. One severity-1 escape from a Low-band feature is a falsification of the Low band for that failure class regardless of the total count.

### 12.3 Coverage by Risk Class

The honest version of the risk-coverage figure, and the one §15.3 computes: for each band, the share of items whose tests were executed **at the depth the intensity table demands**, expressed both as *count of items* and as *share of exposure*. Two numbers, three bands — six cells. It is a compliance measure: it says the plan was followed, not that the risk was reduced (§7.6). Report it as compliance, and do not call it risk reduction.

### 12.4 Residual Risk Score

The most abused number in the set. A **residual risk score** per item, summed across a release to produce "the release's residual risk", is ordinal-to-interval arithmetics again (§4.1) and it should not be published. What can be published: **counts by band**, and **share of exposure by band**, plus the named acceptance of the High-band residuals. A single number labelled "residual risk: 42" will be compared between releases, will fall when people want it to fall, and will never be traceable to the sentence that produced it.

### 12.5 Defect Detection Effectiveness and DRE, Defined Precisely

**Defect detection effectiveness (DDE)** for a test phase: defects found in that phase ÷ (defects found in that phase + defects attributable to that phase found later). It answers "how good was this phase at catching what it should have caught".

**Defect removal efficiency (DRE)** is defined here, not quoted from a source, because the label is used loosely: DRE = defects removed before delivery ÷ (defects removed before delivery + defects removed after delivery), for a stated release and window. It is arithmetically the complement of leakage on the same population. Note the definitional trap: DRE and leakage are the same data with the fraction inverted, so publishing both as two metrics is one metric counted twice — and a metric counted twice looks twice as important.

A fourth, worth more than its popularity: **defect *detection* per risk point** = defects found in the High band ÷ exposure in the High band. It answers the only question that matters for the next release — *is effort in the top band buying findings?* If the High band yields no more defects per unit of exposure than the Low band, either the rubric is wrong or the High band's tests are too easy.

### 12.6 Cost per Risk Point

Person-days spent ÷ exposure points in the band covered. Purely a management number, and it must be labelled as one: the exposure in the denominator is ordinal (§4.1), so the ratio has no unit. It is useful for one thing only — comparing *the same band across releases* to see whether the spent effort is growing — and it must never be quoted across bands, because dividing an ordinal category by a cost is exactly the arithmetic §4.1 forbids. If a release-level figure is wanted, use **person-days per band** and leave the division alone.

### 12.7 Goodhart's Law, and the Metric You Would Retire

Goodhart's law in the form this guide uses: *when a measure becomes a target, it ceases to be a good measure.* Applied here it bites twice. Band counts become a target: "no more than two Highs this release" produces a rubric applied with a desired answer in mind, and the only durable fix is that band counts are never a delivery KPI — High-band count is an *outcome* of the evidence, and a release that has three genuine Highs should be a slower release, not a re-scored one. Escape rates become a target: if leakage is reported per team, teams will find fewer defects after release by finding them later, by reclassifying incidents as "enhancements", or by not reporting near-misses. The mitigation is structural: measure the *rate* on a stable population, keep it out of individual objectives, and never publish it for a team that also reports its own escapes.

**The one metric this guide would retire: the single "residual risk score" for a release (§12.4).** It is the only metric in the set that has no unit, cannot be traced to a sentence, invites ordinal arithmetic, will be compared across releases where the underlying anchors have changed, and is quoted to boards precisely because it is a number. Everything it appears to convey is conveyed better by two honest quantities: how many items sit in each band, and what share of exposure they carry. Publishing those instead costs one line and removes the most confidently wrong number in the pack.

---
## 13. Test Design Under Risk

### 13.1 Risk Changes the Sampling, Not the Technique

A technique is a way of generating tests from a model. Risk does not change what boundary-value analysis *is*; it changes **how many boundaries you enumerate, from which inputs, and what you do with the ones you skip**. A Low-band feature and a High-band feature may both use equivalence partitioning. The Low-band one partitions the one input the requirement names. The High-band one partitions every input that can reach the money, enumerates boundaries on each, and adds the interaction cases. Same technique, different sample — this is the distinction that makes §1.3's "not prioritisation by order" concrete.

Two consequences for how the plan is written. First, the *sampling decision* must be recorded, not just the technique: "equivalence partitioning on `amount` only; the `currency` and `channel` inputs were not partitioned because they are validated upstream in the same call path, evidenced by test X" is a risk decision on record. "Used equivalence partitioning" is not. Second, techniques that are *cheap to make exhaustive* (a decision table over 12 rules) should be exhaustive at every band, because there is no allocation question for the table — the allocation question is only about the cases that cost days.

### 13.2 Which Technique at Which Band

The table below is this guide's synthesis; the three technique families it draws on are the ones ISO/IEC/IEEE 29119-4 is summarised as categorising (Wikipedia, cached 2026-12-29) — specification-based, structure-based and experience-based. Provenance of the *families*: Wikipedia's 29119 article. Provenance of the *assignments*: this guide.

| Technique (family) | Low | Mid | High | Note |
|---|---|---|---|---|
| **Equivalence partitioning** (specification) | One input, the requirement's named one | All inputs named in the requirement | All inputs that can reach the harm, including configuration and channel | The cheapest technique; the allocation question is only *how many* inputs |
| **Boundary value analysis** (specification) | The stated limit, one side | Every stated limit, both sides | Every limit including derived ones (limits computed from another field, effective dates, rounding edges) plus off-by-one on both | High-band derived limits are where banking defects actually live (a limit applied after a currency conversion) |
| **Decision table** (specification) | Not used unless the requirement names rules | All rules, all combinations of named conditions | All rules including combinations the requirement does not mention; then a check that the code's rule count matches the table's | A decision table is cheap to make exhaustive: do it. The findings are in the rule combinations the analyst did not list |
| **State transition** (specification/structure) | Happy path only | All transitions named in the spec | All transitions plus illegal transitions plus interruption at each state plus re-entry after failure | For anything with a lifecycle: transfer states, card states, account states, a case |
| **Pairwise / combinatorial** (specification) | Not used | Where the configuration space is real | Wherever the space is too large to enumerate; then a named target (all pairs) and a documented reason for not doing 3-way | Pairwise is a *sampling* claim, so it belongs in the register's evidence column, not just the test plan |
| **Structure-based coverage** (structure) | No target | Statement or branch, one named | Branch + condition, with the number reported against the tool's output | The ISO 29119 excerpt pairs each technique with a coverage measure; §6.3 uses that pairing |
| **Fuzzing / property-based** (specification/experience) | Not used | Input-shape fuzzing if the feature parses anything | Boundary-generating generators on the money-bearing inputs, with the failing case minimised and added as a regression test | Risk does not change whether you fuzz; it changes whether the generator is aimed at money and limits rather than at whatever deserialises |
| **Exploratory charters** (experience) | None, or a 30-minute timebox in the reviewer's day | One charter, one session | Two or more charters from different heuristics; find one failure class nobody listed | See §13.3 |

### 13.3 Exploratory Testing Is the Classic Risk-Targeted Activity — and It Is an Approach, Not a Technique

The source is unambiguous on the last point and this guide adopts it. Wikipedia's **Exploratory testing** article (cached 2026-12-29) opens: "Exploratory testing is an approach to software testing that is concisely described as simultaneous learning, test design and test execution", notes Cem Kaner "coined the term in 1984", and quotes his definition: "a style of software testing that emphasizes the personal freedom and responsibility of the individual tester to continually optimize the quality of his/her work by treating test-related learning, test design, test execution, and test result interpretation as mutually supportive activities that run in parallel throughout the project." And, decisively for §13.1:

> "those who have studied it consider it a test *approach* that can be applied to any test technique, at any stage in the development process. The key is not the test technique nor the item being tested or reviewed; the key is the cognitive engagement of the tester, and the tester's responsibility for managing their time."

That is why exploratory testing is the archetypal risk-targeted activity: it is the only one of the "techniques" whose output can be a *new risk row*. The others find defects within the enumerated model; a charter session can find that the model was incomplete. Two of this guide's argument threads therefore meet here: the rank label produced by the other techniques cannot see an unlisted failure mode (§4.5), and the exploratory session is the mitigation (§8.3's pre-mortem is the workshop version). The risk-based framing makes it *allocatable* — a number of charters per band, with a charter's target taken from the register, a timebox, a debrief, and findings triaged back into the register. Without that framing, "exploratory testing" is a euphemism for "no plan"; with it, it is the line item that the High band pays for and the Low band does not.

### 13.4 Charters Derived From the Register

A charter is one sentence in the form *explore <target> with <heuristic> to find <failure class>*. Derived from the register, the target is the High-band feature, the heuristic is chosen to disagree with the technique that has already been run (so: if a decision table covered the rules, the charter explores *sequence* and *interruption*), and the failure class is the register row's own failure mode, extended by one step of "what else would have to be true for this to be worse". The bookkeeping that makes it risk-based rather than ad hoc: charter ID, register rows targeted, timebox, who, findings, and **which register rows the session added or re-scored**. A session that added no rows and re-scored nothing was a confirmation, and the register should record it as such.

**A note on a taxonomy this guide does not use.** The "four quadrants" taxonomy of test types is widely cited in agile testing practice; this pass verified neither its source, its attribution nor its four cells, so it is not used or claimed here. The specification/structure/experience division of ISO/IEC/IEEE 29119-4 (as summarised by Wikipedia) serves the same purpose and is the one §13.2 tabulates. A reader who wants the quadrant taxonomy should take it from its primary source.

---
## 14. The Case Against Risk-Based Testing, and the Case For It

### 14.1 The Case Against, at Full Strength

**Objection 1: it is prioritisation repackaged.** The practice so far as most teams implement it is "run the important tests first". Sorting is not allocating (§2.6). If the same tests get written, the same effort is spent, and the only change is the order on the day, then the entire apparatus of a register, a rubric and a matrix has been spent to produce a sort.

**Objection 2: the numbers are invented and they lend false assurance.** A score of 4 for likelihood is not a measurement; it is a person's assertion, dressed as a quantity. The dressing is not harmless: a band that reads "High (exposure 20)" invites the reader to believe that something was known. The threat is not that the number is imprecise — everything here is imprecise — but that *format grants authority that the underlying judgement did not earn*, and the authority then suppresses the question "who actually thinks this, and why?".

**Objection 3: it justifies testing less when the budget lands.** This is the objection with the strongest documentary support in §15, because the arithmetic in this guide's own worked example says it. When a low band receives a quarter of a day per feature, the plan has a defensible-looking reason for *not* testing in four features. Under a fixed budget, "we allocated by risk" is indistinguishable, in effect, from "we cut those four". The register's Low band becomes the place where the budget cut was booked, and the vocabulary makes the cut look like a decision rather than a constraint.

**Objection 4: any matrix is blind to the unknown unknowns.** The register enumerates rows, and the risk that is not a row has exposure zero in your arithmetic. This is not fixable by better scoring; it is structural. A defect in a failure mode nobody listed is invisible to *every* method in §5. Risk-based testing, by concentrating effort on the enumerated risk, can leave *less* attention for the unenumerated surface than an equal-allocation plan would have — which is the specific sense in which it can be worse than doing nothing.

**Objection 5: Cox's documented weaknesses of risk matrices.** The reference is Cox, L.A. Jr., "What's Wrong with Risk Matrices?", *Risk Analysis*, 2008 — cited in Wikipedia's **Risk matrix** article (cached 2026-12-29) as Vol. 28, No. 2, doi:10.1111/j.1539-6924.2008.01030.x. (The publisher's page could not be fetched this pass, so the citation is verified through the encyclopedia's reference list and not from the article itself; the issue number is printed here because the reference list carries it, and the publisher page is recorded as unreachable.) Wikipedia's summary of the article gives four findings:

> "**Poor resolution.** Typical risk matrices can correctly and unambiguously compare only a small fraction (e.g., less than 10%) of randomly selected pairs of hazards. They can assign identical ratings to quantitatively very different risks ('range compression')."
>
> "**Errors.** Risk matrices can mistakenly assign higher qualitative ratings to quantitatively smaller risks. For risks with negatively correlated frequencies and severities, they can be 'worse than useless,' leading to worse-than-random decisions."
>
> "**Suboptimal resource allocation.** Effective allocation of resources to risk-reducing countermeasures cannot be based on the categories provided by risk matrices."
>
> "**Ambiguous inputs and outputs.** Categorizations of severity cannot be made objectively for uncertain consequences. Inputs to risk matrices (e.g., frequency and severity categorizations) and resulting outputs (i.e., risk ratings) require subjective interpretation, and different users may obtain opposite ratings of the same quantitative risks."

The second finding is the one to sit with: *worse than useless, worse than random*. If frequency and severity are negatively correlated — rare and catastrophic alongside frequent and trivial, which is exactly the shape of a bank's payment risk — the matrix can rank them backwards. There is no version of this guide's §6 that survives that finding intact, because the band is the input to the intensity. What survives is the *documentation* around it.

**Objection 6: ordinal arithmetic is illegitimate.** Quoted at length in §4.1: multiplication is not defined for ordinal numbers, and the standard example is the FMEA rank reversal. The damning detail is not the criticism but the industry's response: "In the new AIAG / VDA FMEA handbook (2019) the RPN approach was replaced by the AP (action priority) in the Supplemental FMEA for Monitoring and System Response (FMEA-MSR) method", and "The AP replaces the former risk matrix and RPN in the AIAG / VDA FMEA handbook 2019" (Wikipedia FMEA, cached 2026-12-29). **The automotive industry, which invented the RPN, retired it in 2019.** A test organisation adopting exposure = likelihood × impact in 2026 is adopting a device its originators deprecated.

**Objection 7: the workshop costs, and the artefact is hard to maintain.** Wikipedia's FMEA article, on the closest cousin of a test risk register: "The FMEA worksheet is hard to produce, hard to understand and read, as well as hard to maintain", and its results "may not be comprehensive". A risk workshop consumes the time of the most expensive people in the room — a business owner, an analyst, a tester, a risk partner — and the output is a document that decays in a week unless someone owns its re-scoring. If the register's revision column is empty after two releases (§8.4), the cost was real and the benefit was a meeting.

**Objection 8: everything is High.** §8.2's collapse. The endpoint is a register where the allocation is indistinguishable from no allocation, produced at the cost of a workshop, and cited as evidence that a judgement was made.

**Objection 9: the evidence base is thin, and it says so on its own page.** Wikipedia's Risk-based testing article carries a notability banner dated February 2012 and the stub template (cached 2026-12-29); the ISTQB article carries a self-published-sources banner; ISO/IEC/IEEE 29119 has an organised practitioner petition against it (ISST, 19 August 2014) and a published "Flawed Quality Standard" critique; the ISO 61508-derived SIL article says that for software "SIL estimation [is] difficult to impossible"; the risk-matrix literature is, per Cox as summarised, that matrices compare fewer than 10% of pairs correctly. **Not one source read this pass provides a controlled study showing that risk-based test allocation reduces escaped defects.** That is the strongest form of the objection, and this guide does not have an answer to it. It is why §14.2 is an argument about necessity and not about effectiveness.

### 14.2 The Case For, at Full Strength

**An allocation must be made whether or not you call it risk-based.** This is the decisive point and it is not empirical; it is arithmetic. The budget is fixed, the surface is not (§2.5). Every test plan is choosing a subset. A team that does not score product risk allocates by something else — by who shouted, by the order the requirements arrived, by which feature has a test oracle, by the shape of the last incident. Those *are* allocation criteria; they are simply unrecorded.

**Equal allocation is itself a risk decision, and a hidden one.** Giving every feature two days is a substantive claim: that the expected harm avoided per day is equal across a payment-limit change and a branch-locator refresh. It is almost always false, and — this is the point — it is *unfalsifiable in practice*, because nobody wrote down why. §15 makes the comparison concrete: equal allocation satisfies 66.7% of the demand the same rubric implies, and it does so silently. Risk-based allocation is not more aggressive than equal allocation; it is the same decision, made legibly.

**The paper trail is the real product.** This is the thesis's second half and it survives every objection above. A register with *scored-by*, *evidence*, *disagreement*, *re-scored-on* and *what changed* is an artefact an auditor, a successor, or a post-incident review can use — regardless of whether the score was right. The objection that the numbers are invented (objection 2) is answered not by defending the numbers but by making their provenance the deliverable: a score with a named author and a cited evidence class is *less* likely to suppress the question, because the question is answered on the row.

**The alternative measures the wrong thing.** Coverage targets alone — "80% branch coverage", "all requirements have a test" — are mechanical, cheap, and honest about what they measure. They also cannot distinguish the tested path that matters from the tested path that does not, and they reward exactly the strategy §14.1 objection 4 warns about: a plan can hit 100% of requirements with a smoke test per requirement. Coverage measures the *thoroughness* of the sample; it says nothing about the *choice* of sample. A bank needs both, and only one of them is currently owned anywhere in this repository (§1.1).

**The regimes that regulators trust do exactly this.** DO-178C assigns 71 objectives and 30 independent ones to Level A against 26 and 2 at Level D (§6.1); ISO 26262 derives ASIL from severity, exposure and controllability and assigns process intensity accordingly; GAMP 5's second edition (July 2022) is titled *A Risk-Based Approach* and devotes a chapter to quality risk management, with section 8.2 titled "Making Risk-Based Decisions" (§5.2). Whatever the epistemic complaints, the aviation, automotive and pharmaceutical validation regimes have decided that consequence class sets verification intensity — and they are the regimes whose evidence survives an authority's examination. A bank's supervisor is not asking for a better theory; it is asking for a defensible rule and a record.

**Falsifiability is available, and it is the discipline's own audit.** The §1.3 corollary cuts against lazy implementations and in favour of the practice: you can tell a real risk-based strategy from a costume by asking for one feature that was tested *less* than average, with the reason. A practice that can pass that test has produced information. A practice that cannot has not, whatever it is called.

### 14.3 The Verdict This Guide Declines to Give

No correct option is declared here, and that is deliberate. The two positions are not symmetric but they are not decidable by the evidence available: the case against is largely *about the instrument* (ordinal arithmetic, matrix resolution, unknown unknowns) and is supported by verifiable citations; the case for is largely *about the alternative* (that allocation happens anyway, that equal allocation is a hidden claim, that coverage measures thoroughness not choice) and is an argument from necessity rather than from a study. A reader who concludes that the register is worth keeping *for its provenance and not for its arithmetic* has read this guide as intended — because that is the one position both cases support: the matrix is weak, the paper trail is strong, and if you cannot produce the paper trail you should not call what you are doing risk-based.

---
## 15. A Cymbal Bank Worked Example: Twelve Features, Twenty-Four Person-Days

**Every number in this section is illustrative or derived from the illustrative numbers; none is a measurement of any real release.** The arithmetic is shown in full so that it can be checked, and the sensitivity analysis in §15.5 is included because it undermines the flattering reading of the result. Cymbal Bank, Singapore-incorporated; one release; the release train's fixed test budget is 24 person-days across the feature test phase; there are 12 candidate features.

### 15.1 The Scoring

Anchors are §4.4's, applied separately; the exposures are the product of the two ordinal ratings, used as a *rank label* (§4.1) and not quoted as a quantity anywhere below.

| # | Feature | Likelihood | Impact | Exposure (L×I) | Band |
|---|---|---|---|---|---|
| 1 | Outbound transfer limit change (FAST/PayNow) | 5 | 5 | 25 | High |
| 2 | Tiered deposit interest accrual | 4 | 4 | 16 | High |
| 3 | Sanctions & PEP screening rules uplift | 3 | 5 | 15 | High |
| 4 | Card PIN change via mobile | 3 | 3 | 9 | Mid |
| 5 | Chargeback self-service | 3 | 3 | 9 | Mid |
| 6 | Rewards points redemption | 3 | 3 | 9 | Mid |
| 7 | Standing instruction edit | 2 | 4 | 8 | Mid |
| 8 | Statement archive search | 2 | 4 | 8 | Mid |
| 9 | Rewards points expiry display | 2 | 2 | 4 | Low |
| 10 | Notification preference centre | 2 | 2 | 4 | Low |
| 11 | Marketing consent flags | 1 | 4 | 4 | Low |
| 12 | Branch locator refresh | 1 | 1 | 1 | Low |

Bands: High ≥ 15, Mid 8–14, Low ≤ 7. Totals: **3 High, 5 Mid, 4 Low**; exposure sum 25+16+15+9+9+9+8+8+4+4+4+1 = **112**, of which High = 56 (50.0%), Mid = 43 (38.4%), Low = 13 (11.6%). *Derived figure worth noticing: 25% of the features carry 50% of the exposure.*

### 15.2 Equal Allocation, for the Baseline

24 person-days ÷ 12 features = **2.0 person-days per feature**.

### 15.3 Risk-Based Allocation, and the Arithmetic

Applying the intensity table of §6.3 to the bands: High 6.0, Mid 1.0, Low 0.25 person-days.

```
High:  3 features × 6.00 = 18.00
Mid:   5 features × 1.00 =  5.00
Low:   4 features × 0.25 =  1.00
                            -----
Total                     24.00 person-days   (budget: 24.00 — fits exactly)
```

Against the baseline: a High-band feature receives 3.0× the average and a Low-band feature 1/8 of it. The four Low features together receive 1.0 day — **4.2% of the budget for 11.6% of the exposure.**

**Risk-weighted coverage.** Define depth as the fraction of the intensity table's demand that the plan funds: High 1.0, Mid 0.5, Low 0.25 (i.e. the plan funds the High band fully, half the Mid band's demand, a quarter of the Low band's).

```
Risk-weighted coverage = Σ(exposure × depth) / Σ(exposure)
  High: 56 × 1.00 = 56.00
  Mid:  43 × 0.50 = 21.50
  Low:  13 × 0.25 =  3.25
                    ------
  Total             80.75  ÷ 112 = 0.721 → 72.1%
```

So **72.1% of the exposure is tested at full depth**, and 50.0% of the exposure (the three High features) is tested at full depth by design. Under equal allocation the same calc yields no headline number at all — depth is uniform, so "risk-weighted coverage" is 100% by construction, which is exactly the circularity §12.3 warns about.

**The more informative comparison is compliance with the rubric's own demand.** Under equal allocation the High band receives 2 days against a demand of 6 (0.33 of demand), the Mid band 2 against 1.0 (capped at 1.0), the Low band 2 against 0.25 (capped at 1.0):

```
Equal allocation:   (56 × 0.33) + (43 × 1.00) + (13 × 1.00) = 18.48 + 43.00 + 13.00 = 74.48
                    74.48 ÷ 112 = 0.665 → 66.7% of demand satisfied
Risk-based:         100% of demand satisfied, by construction
```

**66.7% versus 100%.** The risk-based plan does not add effort — the budget is identical — it stops over-serving the bottom of the register, and it buys **12 days for the top band**: 7 taken from the four Low-band features and 5 from the five Mid-band features, nine features that were being served 2 days each against a demand of 1.0 or 0.25 (18 days spent for 6 days of demand; the High band needed 18 and had 6). That is the entire trade, and it is a trade, not an improvement in the budget.

**Cost per risk point** (management number, unitless, §12.6): 24 person-days ÷ 112 exposure points = **0.214 person-days per exposure point** — useful only for comparing this release with the next on the same rubric.

### 15.4 The Defect-Leakage Expectation, and the Assumption It Rests On

The brief asks for the implied leakage expectation if the low band kept its historical rate. The honest answer requires stating an assumption this guide cannot source: **how escapes respond to effort**.

Take, purely as an illustrative historical baseline over the four prior releases of this service, escaped defects per feature by band: High 1.5, Mid 0.75, Low 0.40. (These are invented to make the arithmetic visible. They are in the plausible range for a payments release of this size, and that is the most that can be said for them.) Under equal allocation the expected escapes are 3(1.5) + 5(0.75) + 4(0.40) = 4.5 + 3.75 + 1.6 = **9.85 per release**.

Now the assumption. Model escapes as scaling with the inverse of effort to the power *e* — `escapes ∝ days^(−e)` — where *e* = 0 means effort has no effect and *e* = 1 means doubling effort halves escapes. With *e* = 0.5 (a square-root response, the middle of the plausible range):

| Band | Days per feature (equal → risk-based) | Escapes per feature, equal | Escapes per feature, risk-based |
|---|---|---|---|
| High | 2.0 → 6.0 | 1.500 | 0.866 |
| Mid | 2.0 → 1.0 | 0.750 | 1.061 |
| Low | 2.0 → 0.25 | 0.400 | 1.131 |
| **Total** | | **9.85** | **12.43** |

**The risk-based plan expects 2.6 more escaped defects in total, not fewer.** It concentrates them: escapes from the High band fall from 4.50 to 2.60 expected, and escapes from the Low band rise from 1.60 to 4.52. Under *e* = 1 the total is worse still (9.85 → 21.80). This is objection 3 of §14.1 appearing in the guide's own arithmetic, and it is not a defect in the example — it is the real shape of the trade. If your Low band contains four features each with a non-trivial escape rate, testing them less *will* produce more escapes somewhere.

**Whether that is a good trade depends on what an escape costs, which the band is a proxy for.** Applying illustrative cost weights (High 20 units of harm, Mid 2, Low 1 — a ratio that reflects a payment limit misapplied to a customer versus a stale branch address):

```
Equal:      3(1.500)(20) + 5(0.750)(2) + 4(0.400)(1) = 90.00 + 7.50 + 1.60 = 99.10
Risk-based: 3(0.866)(20) + 5(1.061)(2) + 4(1.131)(1) = 51.96 + 10.61 + 4.52 = 67.09
```

**99.10 → 67.09: a 32% reduction in expected harm, at the price of a 26% increase in expected escaped-defect count.** Both figures are consequences of the same illustrative model. The lesson is not that risk-based testing wins; it is that *the answer is entirely determined by the cost weights and the elasticity, neither of which a risk workshop has ever produced*. If you cannot state *e*, you cannot state the benefit — and if you cannot state the cost ratio, the band is the only thing you have, which is the argument for treating the band as a *cost class* (§16) rather than as a likelihood.

### 15.5 The One Decision the Numbers Change

The decision the arithmetic actually changes is not "which tests to run" — it is **whether this release can be handled as a standard change batch.**

Two facts, both derived: (a) the release carries three High-band features holding 50.0% of the exposure, and (b) the risk-based plan cannot fund those three at the depth the table demands (18 person-days, i.e. 75% of the release's entire test budget) without taking 7 days out of nine other features. That combination triggers §11.4's high-risk-change criteria — money movement, a limit, a regulatory return — and it changes the *governance*, not the test list:

- the three High features come out of the standard change batch and go to a named risk owner's sign-off with independent review of the estimate (§8.4, §6.3), which was not on the release calendar;
- the four Low-band features are **named in writing as tested below average**, with the reason per item — which is the falsifiability test of §1.3, and the first thing an auditor will ask for;
- the release's residual-risk statement (§15.6) is signed by the risk owner, not the test manager.

That is one decision with three consequences, and it is the kind of decision the numbers can change. A risk register that produces no such consequence has produced no decision, however carefully its cells were filled.

### 15.6 The Residual-Risk Statement the Risk Owner Signs

Written to be signed, and reprinted as a template in §16.3.

> **Residual product risk at release — Cymbal Bank, [release], [date].**
>
> Of the 12 features in scope, 3 are banded High and carry 50.0% of the scored exposure; 5 are Mid (38.4%); 4 are Low (11.6%). Testing was funded at 6.0 / 1.0 / 0.25 person-days per feature against a fixed budget of 24 person-days, satisfying 100% of the specified depth for the High band and 100% of a deliberately reduced depth for the Mid and Low bands.
>
> **Tested below average, and why.** Four features — rewards points expiry display, notification preference centre, marketing consent flags, branch locator refresh — received 0.25 person-days each (one eighth of the average). The reasons, per item: no change to money movement; bounded impact (a display error the customer can see and report); no defect history in the last four releases; and for the branch locator, no dependency on customer data. Together they carry 11.6% of the scored exposure and 1.0 of the 24 funded person-days.
>
> **Known residual exposure.** The limits-application path for the outbound transfer limit change was exercised only in the test environment; the vendor sandbox does not model the intraday limit, so the intraday interaction is **not** covered by test evidence and is mitigated by [monitoring control / manual review], not by testing. The estimated escape expectation for this release under the plan is [n] defects, of which [m] are expected in the High band; the expected harm figure is [h] units, against [h′] under equal allocation (§15.4's model, with its assumptions attached).
>
> **Acceptance.** The residual risk above is accepted by [name], [role], accountable for [control / business service], on [date]. This acceptance does not extend to the intraday limits interaction, which is accepted separately by [name].

That is what a risk-based test strategy produces at the end: not a coverage percentage, but a sentence a named person is willing to sign, containing the thing that was *not* tested and the reason. The three Low-band features named in the second paragraph are the falsifiability evidence; the unpriced sentence about the intraday limit is the honesty the whole method exists to produce.

---
## 16. The One-Page Risk-Based Test Strategy

Everything above compresses into one page a team can paste into a test strategy document. The five parts are the register, the rubric, the intensity table, the gates with their criteria and cadence, and the signatures. Copy it, fill the braces, delete what does not apply.

### 16.1 The Register — Columns

| Column | Filled by | Example entry | Why it exists |
|---|---|---|---|
| `risk_id` | Facilitator | `CB-PAY-001` | The join key to the test plan, defect tracker and audit pack (§11.5) |
| `feature / change` | Business analyst | Outbound transfer limit change | What is being scored |
| `failure_mode` | Workshop | Limit applied after currency conversion, so an over-limit transfer is allowed | A row is a failure mode, not a feature — one feature can have several |
| `control_it_evidences` | Control owner | Pre-posting limit check (control ref from the RCSA) | The audit question's answer, filled before the test is designed |
| `likelihood_anchor` | Scorer | "Changed >400 lines; 3+ escapes last 4 releases" | The anchor (§4.4) and, where available, the data (§9.2) |
| `impact_anchor` | Scorer | "Customer cannot move money" | The anchor, in words |
| `L` / `I` | Scorer | 5 / 5 | Ordinal only, never quoted outside this table |
| `band` | Rule | High | The only value that drives anything |
| `scored_by` | — | [name], [date] | Accountability (§8.4) |
| `disputed_by` | Any reviewer | [name]: "I score L 3, not 5 — the limit is checked upstream" | The dissent is the output, not a problem (§8.3) |
| `re_scored_on` / `because` | Facilitator | 2026-xx-xx / defect CB-4471 found in the same failure mode | Evidence the number did work (§7.5) |
| `test_refs` | Test lead | TC-1101…TC-1126, charter CH-07 | Traceability |
| `residual` | Test lead + risk owner | Open: intraday limit not modelled in sandbox | The sentence that is signed (§15.6) |

### 16.2 The Rubric and the Intensity Table

Paste the two scales, the anchor sentences and the additive points of §9.2 — the minimum viable version is five impact anchor sentences and five likelihood anchor sentences, each with an observable referent — then §6.3's intensity table verbatim, with a footer that reads: *this table is a policy default, reviewed on [date] by [name]; deviations are recorded in the register row.* Two rules printed above the anchors: *anchors are absolute, never relative* (§4.4); *a new component may not be banded Low* (§9.4).

### 16.3 The Gates: Entry, Exit, Cadence, Sign-Off

**Entry, per band.** Low: smoke environment, existing data. Mid: purpose-built data including negative and boundary values. High: production-shaped data, the named control available in the environment, an independent reviewer booked, the estimate reviewed by a second scorer.

**Exit, per band.** Low: smoke green, no open severity-1/2 against the feature. Mid: all identified conditions executed, residuals recorded. High: all conditions at the demanded coverage, exploratory charters performed and their findings triaged, residual risk restated and **accepted in writing by the named risk owner**.

**Re-score cadence and triggers.** At requirement approval, at code freeze, and on any of: new/changed requirement; a defect in the feature or a sibling with the same failure mode; a change in the regulator's view; change size or complexity beyond the scored figure; a production incident in the area (§7.5). Every re-score carries `re_scored_on` and `because`.

**Sign-off line.**

> Risk band assigned by: ______________________ (name, role, date)
> Risk band reviewed (independent scorer): ______________________ (name, date)
> Residual risk accepted by: ______________________ (name, role — accountable risk owner for [control/service], date)
> Release decision: ______________________ (name, role, date)

Five boxes. If the third is a test manager's name, the sign-off is paperwork (§8.4).

### 16.4 The Five Questions an Auditor Will Ask

1. **"Show me a feature you tested less than average, and why."** (Falsifiability, §1.3. If nothing was tested less, this is equal allocation.)
2. **"Who set this band, on what evidence, and who disagreed?"** (Provenance, §8.4. If `disputed_by` is empty everywhere, the register has no independent judgement in it.)
3. **"Which control does this test evidence?"** (§11.5. Answerable only if `control_it_evidences` and `test_refs` were filled before the test was run.)
4. **"Has this band ever been re-scored, and what changed as a result?"** (§7.5. A register with no revision column entries has never been used.)
5. **"How do you know the rubric works?"** (§9.3. The honest answer names the escapes the rubric missed, which is why the back-test has to exist.)

A strategy pack that answers all five is defensible even when its scores are wrong. One that answers none is a document.

---
## 17. The Claims Audit, What Could Not Be Verified, Glossary and The Close

### 17.1 Claims Audit

Status is *verified at source* (read on the page named, 2026-12-29), *second-hand* (read in an encyclopaedia article that cites the primary source, which this pass did not read), or *synthesis* (this guide's own judgement, labelled as such in the text).

| # | Claim | Status | Source and date |
|---|---|---|---|
| 1 | RBT "is a type of software testing that functions as an organizational principle used to prioritize the tests ... based on the risk of failure, the function of their importance and likelihood or impact of failure"; risk "(re-)assessments to steer all phases of the test process"; "In theory, there are an infinite number of possible tests" | verified at source | Wikipedia *Risk-based testing*, cached 2026-12-29 |
| 2 | The RBT article carries a notability banner dated February 2012 and is a stub | verified at source | same extract (banner text, stub template, hidden category "Articles with topics of unclear notability from February 2012") |
| 3 | The article's heavy-weight definition sentence carries `[citation needed]` | verified at source | same extract |
| 4 | RBT bibliography includes Bach (1995), Bach & Kaner (2004), Gerrard & Thompson (2002), Besson (2012), Felderer & Schieferdecker (2014) *IJSTT* 16(5):559–568, doi:10.1007/s10009-014-0332-3 | second-hand (bibliographic entries); none of the five read | same extract, reference list |
| 5 | ISO/IEC/IEEE 29119 is a series of five standards; developed from May 2007; released 2013; revised 2021; current editions 29119-1:2022, -2/-3/-4:2021, -5:2024 | verified at source | Wikipedia *ISO/IEC 29119*, cached 2026-12-29 |
| 6 | Part 4 pairs test design techniques with "corresponding coverage measures"; categories are specification-, structure- and experience-based | verified at source | same extract |
| 7 | An organised petition against ISO 29119 exists (ISST, 19 August 2014) and a critique "Why ISO 29119 Is a Flawed Quality Standard" (Christie, *Better Software*, 2015) | second-hand (reference list entries) | same extract, "Controversy" section and references |
| 8 | **No clause, figure or quotation from ISO/IEC/IEEE 29119 is printed in this guide** | — | `iso.org` catalogue pages refused to fetch; the standard is a paid document (§17.2) |
| 9 | ISTQB founded Edinburgh, November 2002; non-profit registered in Belgium; "more than 1.4 million ISTQB exams ... over 1 million certifications issued as of April 2025 ... 69 member boards ... more than 130 countries" | second-hand, attributed by the article to ISTQB; the article carries a self-published-sources banner | Wikipedia *ISTQB*, cached 2026-12-29 |
| 10 | CTFL v4.0 syllabus lists "Risk Management" under "Managing The Test Activities"; business outcomes include "Understand the impact of risk on testing" and "Identify the test approach and activities to be implemented depending on the context of testing"; exam 40 questions, 26 to pass, 60 minutes | verified at source | istqb.org CTFL v4.0 overview page, cached 2026-12-29 |
| 11 | CTAL-TM v3.0 lists a "Risk-based Testing" content block with six sub-topics, the last being "Success Metrics and Difficulties Associated with risk-based Testing"; terminology used is "quality risks" | verified at source | istqb.org CTAL-TM v3.0 overview page, read 2026-12-29 |
| 12 | TMAP is "Sogeti's body of knowledge for quality engineering and testing in IT delivery" | verified at source | tmap.net homepage, read 2026-12-29 |
| 13 | FMEA "developed by reliability engineers in the late 1950s to study problems that might arise from malfunctions of military systems"; "one of the first highly structured, systematic techniques for failure analysis" | verified at source | Wikipedia *Failure mode and effects analysis*, cached 2026-12-29 |
| 14 | FMEA "may be put on a semi-quantitative basis with an RPN (Risk Priority Number) model"; FMECA extends it "with Risk Priority Numbers (RPN) to indicate criticality" | verified at source | same extract |
| 15 | The RPN is produced by "the multiplication of the severity, occurrence and detection rankings"; that multiplication "may result in rank reversals"; "multiplication is not defined for ordinal numbers" (quoted at length in §4.1) | verified at source | same extract, "Limitations" |
| 16 | "The AP replaces the former risk matrix and RPN in the AIAG / VDA FMEA handbook 2019"; the RPN approach "was replaced by the AP (action priority)" | verified at source | same extract |
| 17 | "The FMEA worksheet is hard to produce, hard to understand and read, as well as hard to maintain"; results "may not be comprehensive" | verified at source | same extract |
| 18 | Cox, L.A. Jr., "What's Wrong with Risk Matrices?", *Risk Analysis*, Vol. 28, No. 2, 2008, doi:10.1111/j.1539-6924.2008.01030.x | second-hand — the reference-list entry in Wikipedia *Risk matrix*; the publisher page was unreachable (fetch refused) | Wikipedia *Risk matrix*, cached 2026-12-29, ref 15 |
| 19 | Cox's four findings — poor resolution (<10% of pairs), range compression, "worse than useless" for negatively correlated frequency and severity, suboptimal allocation, ambiguous inputs — as quoted in §14.1 | second-hand: Wikipedia's summary of Cox | same extract, "Problems" |
| 20 | Thomas, Bratvold & Bickel show risk matrices "produce arbitrary risk rankings" that change with bin size and scale direction | second-hand: Wikipedia's summary | same extract |
| 21 | ISO 26262 first edition published 11 November 2011; second edition December 2018; "a risk-based safety standard"; ASIL D = S3+E4+C3; QM is below ASIL A; definitions "informative, not prescriptive"; SAE J2980 issued for more explicit guidance | verified at source | Wikipedia *ISO 26262*, cached 2026-12-29 |
| 22 | DO-178C completed November 2011, approved December 2011, available January 2012; FAA AC 20-115D approved 21 July 2017; levels A–E with 71/69/62/26/0 objectives and 30/18/5/2/0 with independence; "with independence" means verifier is not the author; entry and exit criteria must be defined and respected | verified at source | Wikipedia *DO-178C*, cached 2026-12-29 |
| 23 | IEC 61508: four SILs, SIL4 most dependable; SIL assigned by risk analysis against a tolerable risk target; methods include risk matrices, risk graphs, LOPA; LOPA most common in large industrial facilities | verified at source | Wikipedia *Safety integrity level*, cached 2026-12-29 |
| 24 | IEC 61508's own problem list includes poor harmonisation, process-oriented metrics, estimation from reliability estimates, and that "system complexity, particularly in software systems" makes SIL estimation "difficult to impossible"; the SIL-N tautology and "This software is SIL 2" misuse are named | verified at source | same extract, "Problems" |
| 25 | IEC 61508: "Zero risk can never be reached, only probabilities can be reduced"; non-tolerable risks must be reduced (ALARP); risk is a function of frequency and consequence severity | verified at source | Wikipedia *IEC 61508*, cached 2026-12-29 |
| 26 | IEC 62304 first published 2006, amended 2015, reviewed and confirmed 2023; addresses SOUP, requiring identification, documented requirements, evaluation of known anomalies and risk management; ISO 14971:2019 cited | verified at source | Wikipedia *IEC 62304*, cached 2026-12-29 |
| 27 | ISO 13485 current edition published 1 March 2016, reviewed and confirmed 2025; certification voluntary | verified at source | Wikipedia *ISO 13485*, cached 2026-12-29 |
| 28 | FDA *General Principles of Software Validation*: final guidance Version 2.0 supersedes draft Version 1.1 dated June 9, 1997 | verified at source; **the final version's issue date was not on the page and is not printed** | fda.gov guidance landing page, read 2026-12-29 |
| 29 | ISPE GAMP 5, 2nd edition: published July 2022, 404 pages, title *A Risk-Based Approach to Compliant GxP Computerized Systems*; TOC includes ch. 5 Quality Risk Management (5.2, 5.3), 8.2 "Making Risk-Based Decisions", Appendix M3; emphasises "critical thinking" by "knowledgeable and experienced SMEs"; member $540 / non-member $1125 at time of reading | verified at source | ispe.org product page and TOC PDF, read 2026-12-29 |
| 30 | ISO 31000: published 13 November 2009; ISO 31000:2018 current, reviewed and confirmed 2023; risk redefined as "effect of uncertainty on objectives" under ISO 31000 and ISO Guide 73; "risk-based thinking" introduced in ISO 9001:2015 | verified at source | Wikipedia *ISO 31000*, cached 2026-12-29 |
| 31 | Exploratory testing: term coined by Cem Kaner in 1984; "simultaneous learning, test design and test execution"; "a test *approach* that can be applied to any test technique, at any stage" | verified at source | Wikipedia *Exploratory testing*, cached 2026-12-29 |
| 32 | Software testing "cannot determine correctness for all scenarios. It cannot find all bugs"; testing gives "information about the quality of software and the risk of its failure" | verified at source | Wikipedia *Software testing*, cached 2026-12-29 |
| 33 | V&V definitions are inconsistent in practice and sometimes used interchangeably; PMBOK 4th-edition definitions of validation and verification as quoted | verified at source | Wikipedia *Verification and validation*, cached 2026-12-29 |
| 34 | ISO/IEC 9126 "has been replaced by ISO/IEC 25010:2011" | verified at source | Wikipedia *ISO/IEC 9126* (redirects from ISO/IEC 25010), cached 2026-12-29 |
| 35 | Repository coverage counts in §1.1 | own measurement, dated above; the three non-zero discrepancies between the parent pass and the re-check are printed rather than reconciled | parent pass 2026-12-29 13:52–13:58 UTC; re-check 2026-12-29 |
| 36 | *Strengths and weaknesses* in the §5.2 table, the §6.3 intensity table, the §8 human-factors argument, the §9.2 rubric and weights, the §10.3 mapping, the §11.4 floors | **synthesis** — this guide's judgement, no source | labelled in each section |
| 37 | The elasticity model (`escapes ∝ days^−e`), the cost weights (20/2/1), the baseline rates (1.5/0.75/0.40) and every number in §15 | **illustrative synthesis**; the model and all three parameter sets are this guide's inventions, chosen to make the arithmetic visible | §15 header; not a finding |
| 38 | Goodhart's law in the form used in §12.7 | commonplace, not sourced this pass | flagged at §12.7 |
| 39 | Behavioural bias names in §8 (anchoring, availability, optimism, HiPPO, groupthink) | commonplace labels; **no primary research read this pass; no study, effect size or percentage quoted** | flagged at §8.1 |
| 40 | DDE and DRE definitions in §12.5 | this guide's definitions, stated as such | §12.5 |

### 17.2 What Could Not Be Verified

Every entry is a source this pass could not open, a content it therefore does not print, and the URL that failed. No claim in this guide rests on any of them.

1. **ISTQB glossary** — `glossary.istqb.org` failed to scrape; it also failed for the parent pass on 2026-12-29. Consequence: the guide defines its own vocabulary (§3) and quotes no ISTQB glossary definition.
2. **ISTQB syllabus PDFs (CTFL v4.0.x and CTAL-TM v3.0)** — the only links exposed on the overview pages are `istqb.org/?sdm_process_download=1&download_id=…` endpoints, which were not retrieved. Consequence: **no clause number, figure number or sentence from either syllabus is printed**, including the requested CTFL statement that risk-based testing is one of the test approaches (§6.2).
3. **ISO/IEC/IEEE 29119 itself** — `www.iso.org/standard/45142.html` (29119-1) and the catalogue pages refused to fetch; the standard is a paid document. Consequence: no clause numbers, no process-figure names, no quotations from the standard; everything about 29119 in this guide is the Wikipedia summary (§5.1, §2.3).
4. **PRISMA (Product Risk Analysis)** — `polteq.com/en/prisma/` returned HTTP 404. Consequence: the method is not described at all. In particular the **checklist structure and the severity × probability table referred to in the brief are unverified here** and deliberately not reproduced.
5. **TMap's product risk analysis and risk class** — `tmap.net/building-blocks/risk-based-testing` returned HTTP 404; the homepage verified only that TMAP is Sogeti's body of knowledge. Consequence: no description of risk classes.
6. **Cox (2008) at the publisher** — `onlinelibrary.wiley.com/doi/10.1111/j.1539-6924.2008.01030.x` refused to fetch. Consequence: the citation (author, title, journal, volume, issue, year, DOI) is taken from Wikipedia's reference list, and the four "problems" are Wikipedia's summary of Cox, not Cox read directly. The issue number is printed because the reference list carries it; the publisher page is recorded here as unreachable.
7. **The five RBT primary texts** — Bach (1995), Bach & Kaner (2004), Gerrard & Thompson (2002), Besson (2012), Felderer & Schieferdecker (2014). None was read; they are bibliographic entries in the cached Wikipedia extract and nothing more. Any statement about what those works *argue* is absent from this guide.
8. **Practitioner essay sources** — `ministryoftesting.com/articles/risk-based-testing` returned 404; `stickyminds.com/article/strategy-risk-based-testing` was refused. Consequence: no practitioner case study is cited.
9. **FDA final guidance issue date** — not shown on the guidance landing page as read; printed as "Version 2.0, superseding the draft Version 1.1 dated June 9, 1997" without a final date.
10. **The four-quadrant test taxonomy** — no source verified; withdrawn from §13.
11. **A controlled study of risk-based testing's effect on escaped defects** — none found, and web search returned empty on every probe in this environment, so the negative is on this pass's evidence rather than on a literature search. This is recorded as an open question, not as a finding that no such study exists.
12. **MAS/regulatory detail of the "risk-based approach"** — this guide relies on [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) for the regulatory instrument map rather than re-reading regulator pages; the firm-versus-product distinction in §10.2 is this guide's analysis, not a quotation from any regulator.

### 17.3 Glossary

| Term | Definition used in this guide |
|---|---|
| **Allocation rule** | The decision which tests to write and at what depth under a fixed budget; this guide's subject |
| **Band (risk class, risk level)** | The ordered category (High/Mid/Low) that the intensity table keys on; the only value that drives effort |
| **Change classification** | The bank's Standard/Normal/Significant classification, governing approval authority — not the risk band (§11.1) |
| **Coverage** | The proportion of a named structure (requirement, statement, branch, transition, risk item) exercised by tests; meaningless without naming the structure |
| **Defect** | A flaw in a work product; the cause |
| **Defect leakage (escape rate)** | Defects found after release ÷ (found after + found before), for a stated population and window |
| **Defect removal efficiency (DRE)** | Defects removed before delivery ÷ (before + after), for a stated release and window; the complement of leakage on the same population (§12.5) |
| **Defect detection effectiveness (DDE)** | Defects found in a phase ÷ (found in that phase + attributable to it but found later) |
| **Entry criteria** | Conditions required before a test activity starts; varied by band (§7.3) |
| **Exit criteria** | Conditions for declaring testing complete; in this guide include a named acceptance of residual risk |
| **Exploratory testing** | "Simultaneous learning, test design and test execution" (Kaner, as quoted in the cached Wikipedia extract); an approach, not a technique |
| **Failure** | The observable deviation of the system from required behaviour |
| **Failure mode** | The specific way a thing fails; the unit of a register row |
| **Pre-mortem** | A 15-minute exercise narrating a future incident to surface failure modes no grid produced (§8.3) |
| **Firm-level risk** | The risk function's object: the firm to the supervisor, the board, the capital position (§10.2) |
| **Impact** | The consequence if a defect escapes; scored against written anchors |
| **Intensity table** | The mapping from band to technique, coverage, exploratory effort, review depth, exit criteria and sign-off (§6.3) |
| **Likelihood** | The estimate that a defect exists and is reachable; scored against evidence-class anchors |
| **Novelty factor** | The extra likelihood carried by a component with no history; a new component may not be banded Low (§9.4) |
| **Priority** | The order in which a defect will be fixed; a business decision, distinct from severity |
| **Product risk** | Likelihood of a defect escaping × impact if it does; the currency (§1.3) |
| **Project risk** | A risk to delivery (schedule, cost, environment, people); drives contingency, not test depth |
| **Residual risk** | The risk remaining after mitigation, stated as a band and accepted in words by a named owner |
| **Risk (ISO 31000 sense)** | "Effect of uncertainty on objectives"; sign-agnostic, enterprise-level, **not** the tester's definition (§10.2) |
| **Risk exposure** | The composition of likelihood and impact; used here as an ordinal label only, never as a quantity (§4.1) |
| **Risk identification / analysis / mitigation** | Producing candidate rows / estimating and combining / acting to reduce likelihood or impact (§3) |
| **Risk matrix** | A likelihood × impact grid mapping cells to levels; an ordering device, not a measuring instrument |
| **Risk-weighted coverage** | Σ(exposure × depth) ÷ Σ(exposure); reported alongside, never instead of, compliance with the stated depth (§12.3, §15.3) |
| **Severity** | The intrinsic consequence of a defect manifesting, independent of schedule |
| **SIL / ASIL / DAL / software level** | The safety domains' risk classes (IEC 61508; ISO 26262; DO-178C), each with its own intensity mapping (§10.1) |
| **SOUP** | Software of unknown provenance; third-party or pre-existing code whose development records are inadequate (IEC 62304) |
| **Test case** | Preconditions, inputs and expected results for a stated objective |
| **Test condition** | A testable aspect of a component or system; finer than a feature, coarser than a case |
| **Traceability** | Recorded links risk → control → test → result; the chain an audit follows (§11.5) |

### 17.4 Cross-References

This guide's siblings and neighbours, and what each owns: [testable_code_guide.md](testable_code_guide.md) (designing for testability: seams, doubles, the four dependencies); [test_orchestration_guide.md](test_orchestration_guide.md) (execution infrastructure and grid orchestration); [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) (deterministic simulation of time, network, disk and faults); [chaos_engineering_guide.md](chaos_engineering_guide.md) (production failure injection); [bash_testing_in_industry_guide.md](bash_testing_in_industry_guide.md) and [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md) (shell testing); [penetration_testing_execution_standard_guide.md](penetration_testing_execution_standard_guide.md) (pen-test execution); [event_driven_architecture_guide.md](event_driven_architecture_guide.md) (event-driven delivery structure, where "which consumer do we test first" arises).

On the risk side: [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) (the regulatory instrument map and the regulator's risk-based approach); [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) (operational resilience and impact tolerances); [../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md) (model risk: validation, monitoring, governance); [../banking/penny_test_guide.md](../banking/penny_test_guide.md) (the penny test as a reconciliation control, §11.5).

The gap this guide closes, in one sentence: **no other guide in this repository decides which tests to run, at what depth, on what evidence, when to stop, and who signed.**

### 17.5 The Close

Risk-based testing is an allocation rule with a paper trail, and it is worth exactly as much as the paper trail. The matrix is an ordering device that a 2008 paper showed can rank two hazards backwards, that the automotive industry retired in 2019 after two decades of use, and that produces a number with no unit the moment it is used on ordinal ratings — which is what almost everyone does. The register, by contrast, is an artefact: who set the number, on what evidence, who disagreed, when it changed, and what the change did to the plan. That is the part that an audit, a successor and a post-incident review can all use.

The failure to watch for is not a wrong score. It is a score that changes nothing — an all-High matrix, or a workshop whose output no test plan references — because that failure is invisible in review and passes every gate. The test is falsifiability: point at a feature you tested less than average and show the evidence that let you.

And in a bank, fix the word before you fix the method. The risk function's "risk" is the firm's exposure to its supervisor; the tester's is a defect reaching a customer. Map the two in a written column (§10.3), or the test strategy and the risk register will sit in different committees for ever and the audit will find no line from a control to a test.

Verification pass: 2026-12-29. Sources read and dated in §17.1; sources unreachable listed in §17.2; no clause of a paywalled standard is quoted; every number in §15 is illustrative and the arithmetic is shown.

**Signed:** Jack Liu Shurui, Solution Architect — 2026-12-29.

---
*End of guide.*
