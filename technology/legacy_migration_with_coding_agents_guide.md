# Legacy Migration With Coding Agents

*A deep-research guide to the specific and under-documented act of moving code off a framework that exists nowhere outside the repository - no public documentation, no training data, no upstream community, no Stack Overflow corpus - and to why that act inverts the usual economics of coding agents: the model cannot recall what nobody has published, so reading becomes the whole of the work and the oracle you build becomes the binding constraint. It covers the measured gap in this repository, the private-framework problem, the oracle problem and the characterisation suite that must exist before the first edit, the inventory and its blind spots, where agents are strong and where they are not, the codemod/agent boundary and the one rule that keeps mechanical work deterministic, verification by differential testing, the artefacts a migration must leave behind, the auditability of the migration itself, cost and the stopping rule, eight named failure modes, a Cymbal Bank worked example, a claims audit, and an honest account of what could not be verified.*

*Jack Liu Shurui, Solution Architect*

**Last Updated:** December 2026

**Verification-markers convention.** Three marks appear throughout this guide, always adjacent to the claim they qualify. ✅ means the claim was checked against a primary source opened during the writing of this guide, and the source is listed with its date in Section 13. ⚠ means the claim is single-source, vendor-stated, or verified only in part - it is reported as somebody's claim rather than as established fact. ❌ means the claim could not be verified, was contradicted, or is flagged in Section 14 as an open gap. Where no mark appears, the sentence is reasoning, definition, or engineering judgement rather than an empirical assertion, and Section 13 classifies those rows as inference.

**How this guide is organised.** Section 1 states the thesis, prints the measured gap in this repository, defines the decoder vocabulary, and draws the boundary against six sibling guides that own adjacent territory. Sections 2 to 5 establish why a private framework is a different problem: no prior, the oracle, the inventory, and the asymmetry between mechanical breadth and semantic judgement. Sections 6 and 7 are the operating core - the codemod/agent boundary and the verification stack. Sections 8 to 10 cover the artefacts, the regulated-industry angle, and the economics including the stopping rule. Section 11 is the failure catalogue, Section 12 the worked example, and Sections 13 to 14 the honesty apparatus. Section 15 is the glossary and cross-reference index; Section 16 is one paragraph and one sentence.

**Table of Contents**

1. [The Overview, the Decoder and the Boundary](#1-the-overview-the-decoder-and-the-boundary)
   - 1.1 [The Thesis](#11-the-thesis)
   - 1.2 [The Scope](#12-the-scope)
   - 1.3 [The Measured Gap](#13-the-measured-gap)
   - 1.4 [What the Numbers Actually Say](#14-what-the-numbers-actually-say)
   - 1.5 [The Decoder](#15-the-decoder)
   - 1.6 [The Three Consequences](#16-the-three-consequences)
   - 1.7 [The Boundary Against the Siblings](#17-the-boundary-against-the-siblings)
2. [Why a Private Framework Changes the Problem](#2-why-a-private-framework-changes-the-problem)
   - 2.1 [What "Private Framework" Means Precisely](#21-what-private-framework-means-precisely)
   - 2.2 [No Prior Means the Advantage Inverts](#22-no-prior-means-the-advantage-inverts)
   - 2.3 [Semantics Live in Conventions](#23-semantics-live-in-conventions)
   - 2.4 [The Contract Is Only Visible at Use Sites](#24-the-contract-is-only-visible-at-use-sites)
   - 2.5 [Why Hallucination Is Cheapest Here](#25-why-hallucination-is-cheapest-here)
3. [The Oracle Problem](#3-the-oracle-problem)
   - 3.1 [The Suite Is a Precondition, Not a Deliverable](#31-the-suite-is-a-precondition-not-a-deliverable)
   - 3.2 [The Problem Stated](#32-the-problem-stated)
   - 3.3 [Testing a System You Do Not Understand](#33-testing-a-system-you-do-not-understand)
   - 3.4 [Pinning Behaviour You Believe Is Wrong](#34-pinning-behaviour-you-believe-is-wrong)
   - 3.5 [Migration and Repair Must Not Travel Together](#35-migration-and-repair-must-not-travel-together)
   - 3.6 [The Minimum Viable Suite](#36-the-minimum-viable-suite)
4. [Inventory Before Trust](#4-inventory-before-trust)
   - 4.1 [The Map Is Not the Territory](#41-the-map-is-not-the-territory)
   - 4.2 [Where Static Reachability Fails](#42-where-static-reachability-fails)
   - 4.3 [The Framework's Own Indirection](#43-the-frameworks-own-indirection)
   - 4.4 [Dead Code That Is Not Dead](#44-dead-code-that-is-not-dead)
   - 4.5 [The Inventory Artefact](#45-the-inventory-artefact)
5. [Where Agents Are Strong and Where They Are Not](#5-where-agents-are-strong-and-where-they-are-not)
   - 5.1 [The Strong Column](#51-the-strong-column)
   - 5.2 [The Weak Column](#52-the-weak-column)
   - 5.3 [Breadth Is Not Judgement](#53-breadth-is-not-judgement)
   - 5.4 [The Plausible Diff](#54-the-plausible-diff)
   - 5.5 [The Division of Labour](#55-the-division-of-labour)
6. [The Codemod/Agent Boundary](#6-the-codemodagent-boundary)
   - 6.1 [The Rule](#61-the-rule)
   - 6.2 [What "Expressible as a Rule" Means](#62-what-expressible-as-a-rule-means)
   - 6.3 [The Tooling Landscape](#63-the-tooling-landscape)
   - 6.4 [Why an LLM Rewrite Is a Slower Codemod](#64-why-an-llm-rewrite-is-a-slower-codemod)
   - 6.5 [The Residue](#65-the-residue)
   - 6.6 [The Workflow](#66-the-workflow)
7. [Verification](#7-verification)
   - 7.1 [Passing Is Not Preserving](#71-passing-is-not-preserving)
   - 7.2 [Differential Testing and Parallel Run](#72-differential-testing-and-parallel-run)
   - 7.3 [Golden Master and Approval Tests](#73-golden-master-and-approval-tests)
   - 7.4 [Property-Based Tests Where They Fit](#74-property-based-tests-where-they-fit)
   - 7.5 [The Verification Stack](#75-the-verification-stack)
8. [The Artefacts the Migration Must Produce](#8-the-artefacts-the-migration-must-produce)
   - 8.1 [The Four Artefacts](#81-the-four-artefacts)
   - 8.2 [The Framework Contract](#82-the-framework-contract)
   - 8.3 [The Suite, the Inventory, the Leave-Alone List](#83-the-suite-the-inventory-the-leave-alone-list)
   - 8.4 [Why Artefacts Are Load-Bearing](#84-why-artefacts-are-load-bearing)
9. [The Banking and Regulated Angle](#9-the-banking-and-regulated-angle)
   - 9.1 [The Question the Regulator Asks](#91-the-question-the-regulator-asks)
   - 9.2 [The Evidence Pack](#92-the-evidence-pack)
   - 9.3 [Change Control With a Non-Deterministic Editor](#93-change-control-with-a-non-deterministic-editor)
   - 9.4 [Segregation of Duties](#94-segregation-of-duties)
   - 9.5 [What Replaces "The Agent Did It"](#95-what-replaces-the-agent-did-it)
10. [Cost, Risk and the Stopping Rule](#10-cost-risk-and-the-stopping-rule)
    - 10.1 [Three Dispositions](#101-three-dispositions)
    - 10.2 [The Honest Case for Not Migrating](#102-the-honest-case-for-not-migrating)
    - 10.3 [Ranking Signals](#103-ranking-signals)
    - 10.4 [The Stopping Rule](#104-the-stopping-rule)
    - 10.5 [Cost Without Invented Numbers](#105-cost-without-invented-numbers)
11. [The Failure Modes](#11-the-failure-modes)
    - 11.1 [Eight Named Modes](#111-eight-named-modes)
    - 11.2 [The Common Structure](#112-the-common-structure)
12. [The Cymbal Bank Worked Example](#12-the-cymbal-bank-worked-example)
    - 12.1 [The Estate](#121-the-estate)
    - 12.2 [The Migration That Went Wrong](#122-the-migration-that-went-wrong)
    - 12.3 [The Correction](#123-the-correction)
    - 12.4 [The Lesson](#124-the-lesson)
13. [The Claims Audit](#13-the-claims-audit)
14. [What Could Not Be Verified](#14-what-could-not-be-verified)
15. [The Glossary, the Cross-References and the Closing Summary](#15-the-glossary-the-cross-references-and-the-closing-summary)
    - 15.1 [The Glossary](#151-the-glossary)
    - 15.2 [The Cross-References](#152-the-cross-references)
    - 15.3 [The Closing Summary](#153-the-closing-summary)
16. [The Closing Line](#16-the-closing-line)

---

## 1. The Overview, the Decoder and the Boundary

### 1.1 The Thesis

An agent migrating code built on a private framework is not applying knowledge. It is applying search.

That sentence is the whole guide, and it is worth unpacking slowly, because it runs against the way coding agents are usually sold. The usual story is that a language model has read a very large fraction of the public internet, that it therefore knows how Spring, React, Django, JUnit and a hundred other frameworks behave, and that pointing it at a codebase lets it bring that accumulated knowledge to bear on your particular mess. For public frameworks the story is roughly true, and the model's advantage is real: it can recognise the shape of a pattern, name the idiomatic replacement, and recall the migration that the framework's own maintainers published. The knowledge is in the weights. The codebase is the local instantiation of it.

For a private framework the story collapses at the first step. There is no documentation to have read. There is no upstream repository to have memorised. There is no question on a public forum, because the framework has never been public. The framework exists in exactly one place: the repository in front of the agent, plus whatever of its history survives in the heads of the people who built it. The model has no prior over it. Nothing about how it resolves a handler, when it flushes a buffer, what it does with a null, which conventions it enforces silently, can be recalled, because none of it was ever written down anywhere the model could have seen.

The moment that is true, the usual asymmetry between model and engineer inverts. On public technology the model's recall is an advantage and the engineer's local knowledge is a cost to be transferred; on private technology the model's recall is worth nothing and the local reading is everything. The model must reconstruct the framework's contract from its use sites - from a few thousand examples of the framework being called - and infer the rule from the samples. That is a different cognitive task from recall, and it is a task at which the model is plausible rather than reliable, because inference from a sample is exactly where a confident wrong answer is cheapest to produce and hardest to detect.

Which produces the guide's central claim: the binding constraint is not the model's capability but the oracle you give it. An oracle, in the testing sense, is any procedure that can decide whether an output is correct. For legacy behaviour the only reliable oracle is the behaviour itself, captured before anything changes. Tests written first, against the old system, recording what it actually does, are not a quality ritual and not a deliverable of the migration. They are the precondition for being allowed to start. A migration without them is not a migration; it is a rewrite with a hopeful diff, and nobody - not the model, not the reviewer, not the auditor - can say afterwards whether the behaviour survived.

### 1.2 The Scope

In scope: the act of transforming source code that runs on a framework the team owns and nobody else has, so that it runs on something else (a public framework, an in-house successor, a different runtime, or no framework at all). The estate is typically large, old, business-critical, and thinly tested. The change is behaviour-preserving by intent. The tool doing the mechanical work may be a codemod, an agent, or both.

Out of scope, deliberately: how legacy systems talk to each other (that is integration), how a monolith is decomposed into services (that is decomposition), how an agent harness is built (that is harness engineering), and how large language models are evaluated in general (that is the evaluation literature). Each of those has a sibling in this repository, and Section 1.7 draws the line precisely, because the most common failure of a guide like this one is to become a second, worse copy of four other guides.

The unit of analysis is the call site. A migration off a private framework is, mechanically, the transformation of a very large number of call sites: every place the code invokes the framework, extends its base classes, implements its interfaces, satisfies its annotations, or relies on a convention it enforces. The intellectual problem is that the call sites are the only documentation, and the call sites are also what you are about to change.

### 1.3 The Measured Gap

This guide was written because the repository does not already contain it. That claim was tested rather than asserted: the corpus at `/home/ubuntu/research` was probed on 9 December 2026 with the counts below. The corpus is 700 markdown files.

| Probe (markdown corpus, 9 December 2026) | Files matched |
|---|---|
| `characterization test` OR `golden master` OR `approval test` | 1 |
| `codemod` OR `code mod` | 15 |
| `strangler` | 31 |
| `brownfield` | 6 |
| `coding agent` OR `agentic coding` | 30 |
| `\bAST\b` (word boundary, case-sensitive) | 14 |
| `AST` as a crude case-insensitive substring | 696 |
| `agent` and `migration` co-occurring in one file | 207 |
| ... of those, under `banking/` | 52 |
| `agentic migration` | 0 |
| `agent-driven migration` | 0 |
| `migration agent` | 0 |

The single owner of the characterisation-testing family is `technology/monolith_to_microservices_guide.md` - a guide about service decomposition, not about migrating code off a private framework. It mentions the technique in passing: at line 368 ("property/characterization tests on migrated logic"), lines 376 to 377 (the testing table, where characterisation and golden-file tests each get one row), line 393 (the challenges table), line 624 (the summary table: "contracts + characterization"), and line 685 (the glossary). Five mentions across a 707-line guide whose subject is something else. That is not a criticism of the monolith guide; it is an accurate description of where the repository's attention has been.

The two crude counts are the instructive ones. `\bAST\b` matches 14 files, which is a defensible measure of how many documents discuss abstract syntax trees. A case-insensitive substring search for `AST` matches 697 of 700 files, because "last", "cast", "fast", "east" and "database" all contain it. A count that says almost every file in the corpus discusses ASTs is not wrong about the string; it is wrong about the world. Every measurement in this guide is reported with the exact pattern used, because a migration guide that cannot state its own method has no business telling anyone else how to verify a migration.

### 1.4 What the Numbers Actually Say

Read together, the counts describe a repository with a specific and slightly awkward shape.

It owns coding agents as a discipline. Thirty files mention coding agents or agentic coding; the `ai_llm/` cluster contains a harness engineering guide, a scaffolding guide, a coding-agents research survey, a Ramp Inspect guide with thirty mentions, and a guide on documentation in the agentic coding age with twenty-four. That is a serious body of work on how agents are built, scoped, tooled, and supervised.

It owns legacy modernisation as an integration problem. Thirty-one files mention the strangler pattern, but the deep treatment lives in `technology/legacy_integration_patterns_guide.md`, whose Section 7 is "The Modernization Patterns" and whose Section 9 is a banking worked example. That guide is about how legacy systems talk to each other and how a facade routes traffic away from them. It is excellent at that. It is not about editing the legacy code.

It does not own the act of transforming legacy code, and it barely mentions the one technique that makes that act safe. One file, in passing, five times. Fifteen files mention codemods at all, and most of those are incidental. Six mention brownfield.

The co-occurrence number is the trap, and it is worth naming as a trap because an agent doing this analysis would fall into it. `agent` and `migration` co-occur in 207 files, 52 of them under `banking/`. It would be easy to read that as evidence of a rich literature on agent-driven migration. It is not. Every hit is a false friend: branch migration in version control, "migration agent" as a named role in a data migration runbook, agent banking in a retail-channel guide, migration of an agent platform between vendors. The three phrases that would actually indicate the subject - "agentic migration", "agent-driven migration", "migration agent" used in the sense of an agent that migrates code - match zero files each.

So the accurate summary is this. The repository owns coding agents as a discipline and owns legacy modernisation as an integration problem. It does not own the act of transforming legacy code, and it barely mentions the one technique that makes that act safe. This guide is the missing piece, and it is deliberately narrow: not another agent tutorial, not another integration catalogue, but the specific problem of changing code that runs on a framework nobody outside the building has ever seen.

### 1.5 The Decoder

Ten terms carry the argument. They are defined here in one line each and again, with more texture, in the glossary at Section 15.

| Term | Meaning in this guide |
|---|---|
| **Legacy** | Code that is running, valuable, and not adequately covered by tests - Feathers' definition, "code without tests", which is about the safety of change rather than the age of the code ✅ |
| **Private framework** | A framework that exists only inside the organisation: no public documentation, no upstream project, no training-data presence, semantics encoded in conventions and in the heads of its authors |
| **Characterisation test** | A test that pins what the code actually does, as opposed to what it should do; written against the existing system before it changes ✅ |
| **Golden master** | A recorded output of the whole system, or a large slice of it, used as the reference against which a changed system is diffed |
| **Codemod** | A program that mechanically rewrites source, usually via an AST or a structural pattern, applied uniformly to every match |
| **Strangler fig** | Growing the replacement around the old system, function by function, until the old system can be retired; Fowler's metaphor, 2004, restated 2024 ✅ |
| **Branch by abstraction** | Introducing an abstraction over the dependency, moving callers onto it, then swapping the implementation underneath; Hammant, named 2013, Fowler 2014 ✅ |
| **Differential testing** | Running two implementations on the same input and diffing the outputs; also called back-to-back testing ✅ |
| **Oracle** | Any procedure that decides whether a given output is correct; for legacy behaviour, the recorded behaviour is the only trustworthy one |
| **Call graph** | The graph of which routine calls which; the migration's map, and the artefact whose incompleteness causes the worst failures |

Two of the ten deserve a warning attached at the point of definition. An **oracle** is not the same thing as a test suite. A suite is a finite sample; an oracle is the thing that tells you whether a sample passed. When the suite was written by observing the old system, the suite is a partial oracle, and its coverage of the framework's contract - not its line coverage - is what determines whether the migration is safe. And a **call graph** is not the same thing as a dependency dump. A dependency dump tells you that module A imports module B. A call graph tells you that `SettlementService.post` is invoked from fourteen places, three of which are reached only through a configuration table. The first is cheap to produce and nearly useless; the second is expensive and load-bearing.

### 1.6 The Three Consequences

The thesis is not a slogan; it forces three structural commitments, and the rest of the guide is organised around them.

**First, the agent's usual advantage inverts.** On public technology, give the model a task and it brings knowledge. On private technology, give the model a task and it brings reading speed. That is still useful - reading a hundred thousand lines and summarising the conventions is genuinely valuable, and no human wants to do it - but it is a different capability with a different failure profile. A model that reads fast and infers confidently will produce a coherent, well-argued, wrong account of what the framework does, and the wrongness will be invisible because the account is internally consistent. Section 2 develops this; Section 5 separates the tasks where reading speed is decisive from the tasks where it is dangerous.

**Second, the work starts with tests, not with code.** A characterisation suite is not a deliverable of the migration. It is the precondition for being allowed to start. This is not a methodological preference; it is the only way to have an oracle at all. If the suite is written after the change, it encodes the change, and the migration's verification becomes circular. Section 3 is the longest section in this guide because this is the load-bearing claim.

**Third, anything expressible as a deterministic transform should not consume a model call.** An agent rewriting four thousand call sites one by one is a slower, costlier, noisier version of a codemod. The codemod is deterministic, reviewable as a rule, reusable, and free at the margin; the agent is non-deterministic, unreviewable as a rule, and charges per call site with silent variance between identical inputs. Section 6 states the rule and defends it.

### 1.7 The Boundary Against the Siblings

Six guides own adjacent territory. This one is deliberately the narrowest of the seven, and the cross-references are meant to be followed rather than decorative.

| Sibling | What it owns | What this guide takes from it |
|---|---|---|
| [ai_llm/agent_harness_engineering_guide.md](ai_llm/agent_harness_engineering_guide.md) | The harness: execution, tooling, context, lifecycle, observability, verification, governance as an engineering discipline | The vocabulary of harness and the assumption that the agent is a supervised component, not an autonomous one |
| [ai_llm/agent_scaffolding_guide.md](ai_llm/agent_scaffolding_guide.md) | Scaffolding and the structure around a task | How to scope a migration task so the agent has a bounded job |
| [ai_llm/coding_agents_research.md](ai_llm/coding_agents_research.md) | The research literature on coding agents | What the published evaluations do and do not establish |
| [ai_llm/ramp_inspect_guide.md](ai_llm/ramp_inspect_guide.md) | A worked, documented agent deployment | What a real deployment's tooling looks like |
| [documentation_in_agentic_coding_age.md](documentation_in_agentic_coding_age.md) | Documentation as an input to agents | Why the absent documentation of a private framework is the central fact |
| [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) | Integration styles, enterprise integration patterns, middleware, and Section 7's modernisation patterns | The distinction between routing traffic away from legacy and changing legacy code |
| [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) | Decomposition, and the only existing treatment of characterisation testing | The testing technique, which this guide extends from "migrated logic" to "the framework contract" |

The distinction that matters most is the one against the integration guide, because the two are easy to confuse and the confusion is expensive. Integration asks: how does the old system talk to the new one, and how do we route around it? Migration asks: how do we change the code itself so that it no longer needs the old thing? A strangler fig can retire a system without anyone editing a single line of its internals - the facade simply stops sending it traffic. That is a perfectly good modernisation strategy and it is not this guide's subject. This guide's subject is the case where the code has to change, because the framework is being replaced, the runtime is being retired, or the licence has expired, and there is no facade that can save you.

---

## 2. Why a Private Framework Changes the Problem

### 2.1 What "Private Framework" Means Precisely

The phrase covers a family, and the family has degrees. It is worth separating them, because the difficulty and the correct response differ.

**Fully private.** Written in-house, never published, no external users. Its only description is its source code and the habits of the team that wrote it. There is no name for it in any package registry, and a web search for it returns either nothing or an unrelated company.

**Private fork of a public framework.** The most dangerous case, and the one that produces the most confident failures. The team forked Spring, or Struts, or an internal copy of a vendor product, and then modified it for a decade. The model has a strong prior - it knows the upstream framework well - and that prior is ninety percent correct. The ten percent that the fork changed is invisible, because the model has no way to know that a fork exists, let alone what was done to it. A model working on unfamiliar code with no prior will at least read carefully. A model working on a private fork will pattern-match to upstream and be fluent, specific, and wrong.

**Internal DSL over a public substrate.** The framework is a thin layer of annotations, base classes, and code generation over something public. Half the semantics are the substrate's, which the model knows, and half are the layer's, which it does not. The failure mode is attribution: the model credits the substrate with behaviour that the layer actually implements, or vice versa.

**Abandoned commercial product.** A vendor framework whose vendor has been acquired, renamed, or dissolved. There may be documentation, but it is a PDF from 2009, the vendor's site is gone, and the version in production is three major releases past the last documented one.

The tests below decide which you have. Can the framework be installed from a public package registry at the version in production? Is there public documentation that matches that version? Would a model trained on public code have seen idiomatic use of it? If all three answers are no, you have the fully private case, and everything in this guide applies at full strength. If the third answer is yes but the second is no, you have the fork case, and the guide applies with an extra warning: the model's fluency is not evidence.

### 2.2 No Prior Means the Advantage Inverts

A language model's competence at code is, mechanically, a conditional distribution over tokens given context. When the context contains idioms it has seen a million times, the distribution is sharp and usually right: it knows what a Spring `@Transactional` boundary does because it has read thousands of examples and the documentation. That is recall, and recall is why a coding agent can be useful on a codebase it has never seen.

On a private framework the distribution over the framework's idioms is not sharp. It is not absent either, which is the subtle part: the model will place probability mass on the nearest public neighbour. `@Settle` looks like `@Transactional`. A base class called `BatchProcessor` with a `process()` method looks like every batch framework the model has read. A registry keyed by string looks like a service locator. The model does not report "I do not know this framework". It reports the inference that the surface form suggests, in fluent prose, with the confidence that comes from having been right about the surface form ten thousand times before.

So the inversion is precise. On public technology, the model's recall does work that the engineer would otherwise have to do, and the engineer's job is to check it. On private technology, the model's recall produces a plausible substitute for the truth, and the engineer's job is to do the work and check the model. The direction of verification reverses. This is why "the model read the whole repository" is not reassuring: reading is necessary and it is not sufficient, because the thing being read is a sample of behaviour, not a statement of the rule.

### 2.3 Semantics Live in Conventions

A public framework documents its semantics because strangers have to use it. A private framework encodes its semantics in conventions because everyone using it was in the same building, and the conventions were cheaper than documentation. The conventions are where the behaviour lives, and they are precisely what a reader - human or model - is least likely to notice.

The classes of convention that bite, in rough order of how often they cause silent migration defects:

**Naming as dispatch.** A class named `*Handler` is resolved by a dispatcher that strips the suffix and looks up the remainder as a message type. A method named `on*` is invoked by an event bus. A field named `*_CD` is mapped by an ORM to a column. Nothing in the code says "this name is load-bearing"; the name just is the contract.

**Annotations and attributes as behaviour.** An annotation that looks decorative - a marker, a category, a hint - turns out to be read at startup by a scanner that registers, wraps, or excludes the class. Removing it during a "cleanup" changes behaviour without changing a line of logic.

**Base-class lifecycle.** An abstract base class calls `beforeProcess`, `process`, `afterProcess` in an order, wraps them in a transaction, retries on a specific exception, and swallows another. A subclass that overrides `process` inherits all of it. A migration that moves the logic into a plain method loses the wrapper, and the wrapper was doing the transaction, the retry, and the logging.

**Registration order as execution order.** Handlers, validators, interceptors, and filters run in the order they were registered, and registration order is the order of a configuration file, or the alphabetical order of class names, or the order the classpath happened to yield. This is the classic case where the contract is not in any single call site but in the relation between all of them.

**Transaction and flush boundaries.** When the framework opens a transaction, when it flushes, what it does on a constraint violation, whether it retries. A framework that flushes once at the end of a batch behaves very differently from one that flushes per record, and neither behaviour is visible in the business logic.

**Error policy.** Which exceptions are swallowed, which are logged and continued, which abort the batch. A private batch framework that catches `Exception`, logs, and continues is a different system from one that aborts, and the difference only appears on the failing path, which is exactly the path with the fewest tests.

**Defaults and coercions.** Null versus empty string, zero versus absent, default timezone, default locale, default scale on a decimal, default encoding on a file read. The framework chose one, silently, a decade ago, and every downstream number depends on it.

**Idempotency and keys.** How the framework derives a deduplication key, whether it retries a message with the same key, what it does with a duplicate. In a payments-adjacent estate this is not a detail; it is the difference between one debit and two.

A migration that treats these as implementation details will preserve the code and change the system. The purpose of Section 3 is to make that statement testable rather than rhetorical.

### 2.4 The Contract Is Only Visible at Use Sites

If the framework's semantics are conventions, the only place they can be observed is where the conventions are used. That gives the migration its epistemology: the framework's contract must be reconstructed from a sample of call sites, because there is nothing else.

And a sample is not a specification. Suppose ninety call sites round with half-up and ten round by truncation. The majority is not the contract. The contract is whatever the framework does, and the framework may well branch on a transaction family, an account type, a currency, or a configuration flag that only ten call sites happen to exercise. A reader - and especially a model - that infers the rule from the majority has inferred a rule that is right most of the time, which is the most dangerous kind of right, because it passes most tests.

This is the mechanism behind the worked example in Section 12, and it is worth stating abstractly here: **the majority convention is not the contract; the contract is the union of the majority convention and every exception the framework applies, and the exceptions are exactly the cases the sample under-represents.** The inventory in Section 4 exists to find the exceptions. The suite in Section 3 exists to pin them. Neither is optional, and neither can be replaced by a model's summary of the code, because the summary will report the majority - that is what summarisation does.

### 2.5 Why Hallucination Is Cheapest Here

Three conditions make this the environment where a confident wrong answer is cheapest to produce and most expensive to catch.

**The correct answer is expensive to obtain.** Establishing what a private framework does in a corner case may require reading two hundred files, or running the system with a crafted input, or finding the one engineer who remembers. The plausible answer requires reading three files and generalising.

**There is no external artefact to contradict the model.** On a public framework, a reviewer can check the model's claim against documentation in thirty seconds. On a private framework, the reviewer must do the same reading the model did, or trust it. The verification cost is not lower for the reviewer than for the model, which means it usually does not happen, which means the claim enters the migration plan unchallenged.

**The wrongness is behaviourally invisible until production.** A migration that gets the rounding convention wrong compiles, passes the tests that exist, passes the demo, and fails on the one transaction family nobody tested. The feedback loop is months long, and it terminates in an incident rather than a build failure.

Put together: cheap to produce, expensive to check, invisible when wrong. That is the definition of a trap, and it is why this guide keeps returning to the same remedy. Do not ask the model what the framework does. Ask the system, record the answer, and make the model's work pass or fail against the record.

---

## 3. The Oracle Problem

### 3.1 The Suite Is a Precondition, Not a Deliverable

State the rule plainly, because it is the one most often violated: **the characterisation suite must exist, and must be green against the untouched system, before the first line of migrated code is written.**

Not "in parallel". Not "as we go". Not "we will add tests as we touch each file". Before. The reason is not process purity; it is that a test written after the change cannot distinguish the old behaviour from the new one, because the only system available to record from is the new one. A test written afterwards encodes the change and then certifies the change. The suite becomes a mirror, and a mirror is a poor oracle.

This inverts the usual project shape. In a normal project, tests are a deliverable that arrives alongside the code and is judged by coverage. In a migration, the suite is an asset that must be paid for up front, by people who will not see the benefit until months later, against a system they may not understand. That is a hard sell, and the honest answer to the sell is that the alternative is not cheaper: it is the same work, done after the fact, with no ability to attribute a failure.

There is one genuinely encouraging consequence. Writing characterisation tests is a task at which an agent is useful, because the oracle is executable and external. The agent proposes a test; the test runs against the old system; the recorded output either matches or does not. The old system adjudicates, not the model. This is the safest thing an agent can do in the whole migration, and it is the first thing it should be pointed at.

### 3.2 The Problem Stated

An oracle is a procedure that decides whether an output is correct. There are exactly three ways to obtain one for a legacy system, and only one is available at the start of a migration.

**The specification.** Somebody wrote down what the system should do. If this exists, it is the best oracle, and it almost never exists in the form the migration needs. Where a specification does exist, it is usually the specification of the system as designed, not as built, and the gap between the two is the interesting part.

**A second implementation.** Differential testing - running two implementations on the same input and diffing the outputs - gives an oracle without a specification, but it requires the second implementation to already exist. That is what you are building. So differential testing is the oracle for the *middle and end* of the migration, not for the beginning.

**The recorded behaviour of the system itself.** Available on day one, for free, in unlimited quantity, and completely authoritative about what the system does, including everything it does wrong. This is the only oracle a migration has at the start, and the characterisation suite is how it is captured.

The trap is that the third oracle is authoritative about behaviour and silent about intent. It will tell you that the system truncates; it will not tell you whether truncation was intended. That is fine, and it is the subject of Section 3.4: pin the behaviour, record the doubt, and do not resolve the doubt inside the migration.

### 3.3 Testing a System You Do Not Understand

The mistake is to start with unit tests on the internals, because the internals are what you do not understand and the tests will be wrong in the same way your understanding is wrong. Work from the outside in.

**Step one: enumerate the entry points.** A legacy estate has fewer entry points than it has classes, and they are the places where behaviour is observable without understanding the internals. Batch jobs that read files and write files. Message consumers that read a queue and write a database. HTTP endpoints that take a request and return a response. Scheduled tasks. Command-line tools. Stored procedures invoked by a scheduler. Write them all down; this list is the skeleton of the suite.

**Step two: record input and output at the boundary.** For a batch job, the cheapest oracle in existence is a function from an input file set to an output file set. Capture a real input, run the job, capture the output, and you have a golden master. It is coarse, it is end-to-end, and it is exactly the right granularity for a migration, because the migration's claim is that the system as a whole behaves the same. For a message consumer, capture the inbound message and the resulting database state. For an endpoint, capture the request and the response body, headers, and status.

**Step three: seed data deterministically.** The test must produce the same output twice. That means fixed clocks, fixed random seeds, fixed account numbers, fixed ordering, and a database snapshot restored to a known state. Determinism is not a nicety here; a non-deterministic golden master is a test that fails randomly, gets muted, and stops being an oracle. The determinism shelf in this repository - [deterministic_engineering_guide.md](deterministic_engineering_guide.md) and [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) - owns the technique; the migration needs it applied to the harness, not to the framework.

**Step four: use seams to break dependencies.** A batch job that calls a mainframe at 02:00 cannot be tested until the call is interceptable. Feathers' definition, quoted by Fowler, is the one to work from: "a seam is a place where you can alter behavior in your program without editing in that place" ✅. Fowler adds the honest caveat that "a team can spend several months figuring out how to introduce seams into a well-worn legacy system" ✅ - which is a useful sentence to have available when somebody asks why the test work is taking a quarter. Introducing a seam is itself a change to the system, so it must be done before the suite is frozen, and the seam must be behaviour-preserving.

**Step five: approval tests for the wide, shallow coverage.** Where the output is large and the interesting question is "did anything change", an approval test - record the output, diff it on every run, require a human to approve an intentional change - gives coverage of a whole scenario family for the cost of one test. It is the right tool for the breadth-first pass, and it is the tool that catches the change nobody predicted.

**Step six: contract probes for the framework itself.** This is the step most migrations skip and the one that matters most here. Write tests that exercise the framework's documented-by-convention behaviours directly: a handler whose name carries a suffix, a class with the annotation, a batch that fails on record three, a decimal that rounds at the boundary, a null that arrives where an empty string was expected. These tests are not about the application's business logic. They are about the framework's contract, and they are the tests that will fail when the migration silently changes a convention.

### 3.4 Pinning Behaviour You Believe Is Wrong

Here is the hardest instruction in this guide: pin the behaviour you believe is wrong.

You will find, within the first week, a rounding rule that loses a cent, a date handling that is off by a day at month end, an error path that swallows an exception it should raise, a truncation where a round was intended. Every instinct says fix it now, while you are in the file. Do not.

Three reasons, in ascending order of importance.

**You may be wrong about it being wrong.** Legacy behaviour that looks like a bug is often a workaround for something upstream: a counterparty's format, a regulator's reporting rule, a downstream system that cannot accept the correct value. The cent that "disappears" may be booked to a suspense account by a process you have not found yet. The day that is "off by one" may be correct in the settlement calendar the system actually uses.

**The business depends on it, including on its wrongness.** Contracts, reconciliations, historic reports, and customer expectations are all calibrated to the behaviour as it is. A silent correction changes the numbers that other systems reconcile against, and the first symptom is a break in a reconciliation that nobody can explain, weeks later.

**Mixing repair into migration destroys the oracle.** This is the decisive reason. A migration asserts `new(x) == old(x)`. A repair asserts `new(x) == desired(x)`. If both happen in the same change, a difference in output has two possible explanations, and you cannot tell which one applies. You have traded a verifiable change for an unverifiable one.

So the discipline is: pin the behaviour, record the judgement in a defect register, and treat the repair as a separate, deliberate change with its own justification, its own test, and its own approval. The defect register is an artefact in its own right (Section 8), and it is the mechanism by which "we know this is wrong" survives the migration instead of being lost in it.

### 3.5 Migration and Repair Must Not Travel Together

Make the separation structural, not cultural. Two changes, two commits, two suites, two approvals.

The migration change is defined by an equality: for every captured input, the output is identical, byte for byte where the output is a file, field for field where it is a record. The repair change is defined by an inequality: for a named input, the output is different, in a named way, for a named reason, approved by a named person. The first is verified by a diff that must be empty. The second is verified by a diff that must be exactly the expected one. Neither can be verified if they are the same commit.

In practice this means the characterisation suite has two states: the frozen state, in which every recorded output is the pre-migration behaviour and any diff is a failure; and the repaired state, in which the deliberately changed cases are updated with a documented reason. The transition between them is an event with a date and a signature, not a side effect of refactoring.

### 3.6 The Minimum Viable Suite

A migration does not need a beautiful suite. It needs a suite that covers the framework contract and the entry points, and it needs it fast. The table below is the minimum, in the order it should be built.

| Layer | What it covers | Built from | Cost |
|---|---|---|---|
| **Entry-point smoke** | Every entry point runs and returns | Enumerated entry points, one trivial input each | Days |
| **Golden master by scenario family** | End-to-end behaviour for each business scenario | Replayed production input, captured output | Weeks |
| **Framework contract probes** | The conventions of Section 2.3, one test each | Reading the framework, plus targeted experiments | Weeks |
| **Failure-path coverage** | What happens on error, timeout, duplicate, partial batch | Injected faults, seeded bad records | Weeks |
| **Defect register regression** | The known-wrong behaviours stay wrong, deliberately | The defect register | Days |

Two notes on the table. The third layer is the one that pays for itself, because it is the only layer that tests the thing being replaced rather than the thing being preserved. And the fifth layer looks odd until you have seen a repair leak into a migration: it exists to make the leak fail loudly.

---

## 4. Inventory Before Trust

### 4.1 The Map Is Not the Territory

A migration needs a map: every place the framework is used, what it is used for, and what would have to change. The temptation is to generate that map with a static tool - an IDE's "find usages", a dependency analyser, a language server - and to treat the output as complete. It is not complete, and the incompleteness is not random. It clusters precisely where private frameworks live.

The reason is structural. Static analysis computes reachability from syntax and, at best, from type information. A private framework's whole design philosophy is usually to move decisions out of the syntax and into runtime: a name is resolved by a dispatcher, a class is discovered by a scanner, a handler is chosen by a configuration row, a plugin is loaded from a directory. Each of those mechanisms is invisible to the analyser, and each of them is a place where a call site exists in the running system and does not exist in the map.

The agent inherits this limitation exactly. When an agent builds a migration plan, it builds it from what it can read, and what it can read is the same static structure the analyser sees, plus prose. An agent that reports "these are all the call sites" is reporting the static reachability of the repository, with the same blind spots as the tool, expressed with more confidence. The map is only as good as the repository's static reachability, and legacy private frameworks are exactly where that reachability lies.

### 4.2 Where Static Reachability Fails

| Mechanism | How it hides the call site | How to find it |
|---|---|---|
| **Reflection** | `Class.forName(name)` then `getMethod(...).invoke(...)`; the target appears in no call graph | Grep for reflection APIs; enumerate the string constants that feed them; instrument the loader |
| **Dynamic loading** | Plugins discovered from a directory, a jar, a `ServiceLoader` file, a classpath scan | List the discovery mechanism's input; log every class actually loaded at runtime |
| **Configuration-driven dispatch** | A routing table in XML, YAML, or a database table maps a code to a class or bean name | Read the configuration as data; resolve every row to a class; diff against the static map |
| **String-based dispatch** | A map keyed by concatenated strings, a method name assembled at runtime, a message type that becomes a class name | Grep for string concatenation near dispatch; log the resolved keys at runtime |
| **Dependency injection with conditional wiring** | Two implementations, selected by profile, environment, or a flag; only one is in the static graph at a time | Enumerate every profile; build the graph once per profile |
| **Annotation processing / code generation** | Source that does not exist until the build runs; the generated call sites are in the build output, not the repository | Build the project, then analyse the generated sources; treat the generator as part of the framework |
| **Template engines** | Logic embedded in templates, resolved by name at render time | Treat templates as source; enumerate the template registry |
| **Stored procedures and database triggers** | Behaviour invoked by the database, not by the application code | Include the schema in the inventory; a migration that stops at the JVM boundary is half a migration |
| **Message routing by header or type** | The consumer is selected by a field in the message, not by a call | Trace a sample of production messages to their handlers |

The table is not exhaustive, but it is representative, and it makes the point: the mechanisms that hide call sites are the mechanisms a private framework uses to be a framework. If the framework did not do any of these things, it would be a library, and libraries are easy.

The practical rule is that every row of that table needs an owner and an evidence type. A call site discovered by grep is static evidence, with the confidence that implies. A call site discovered by instrumenting a production-shaped run is runtime evidence, which is stronger for existence and weaker for completeness - you only see what the traffic exercised. The inventory must record which is which, because the migration's risk concentrates in the difference.

### 4.3 The Framework's Own Indirection

There is a second layer of indirection that is easy to miss because it is the framework's, not the application's. The application calls `handler.handle(msg)`; the framework decides which `handler`. The application declares a class; the framework decides when to instantiate it and what to inject. The application writes a method; the framework decides whether it is a transaction boundary.

This means the migration cannot be planned from the application's call sites alone. It needs the framework's dispatch table: the mapping from the application's declarations to the framework's runtime behaviour. For a private framework, that table exists only as code inside the framework, plus whatever the running system demonstrates.

Two techniques produce it. The first is to read the framework's resolution code - the scanner, the dispatcher, the registry - and write down its rules as a table. That is a bounded reading task, usually a few thousand lines, and it is exactly the kind of task an agent does well, because the output is checkable against the second technique. The second is to instrument: run a production-shaped workload with logging at the framework's resolution points, and record what was actually resolved. The first gives you the rule; the second gives you the instances. The inventory needs both, and the discrepancies between them are the most valuable rows in the whole document.

A worked pattern: a framework that resolves handlers by stripping a suffix from the class name, then looking up the remainder in a registry populated by an annotation scan. Reading the resolver gives the rule: `FooHandler` handles `Foo`, if and only if `@Handler` is present and the class is in a scanned package. Instrumenting a run gives the instances: forty-one handlers, of which two are in a package the scanner does not cover and are therefore never invoked, and one is invoked only when a feature flag is on. Neither artefact alone would have told you that. Together they tell you which call sites are live, which are dead, and which are conditional.

### 4.4 Dead Code That Is Not Dead

The single most expensive inventory error is declaring code dead. Legacy estates contain three kinds of not-dead code, and static analysis finds none of them.

**Dead by static analysis, alive by reflection or configuration.** Nothing calls `LegacySettlementAdapter`. A configuration row names it. It runs every night.

**Dead by traffic, alive by calendar.** Nothing called `YearEndAccrualJob` in the four weeks of traffic you sampled. It runs on the last business day of the fiscal year, and it is the most important job in the estate.

**Dead by happy path, alive by failure.** Nothing calls the compensation branch, because the sampled traffic never failed. The branch exists because the system failed in 2019 in a way nobody wants to repeat, and it is the code that keeps a failed batch from double-posting.

Google's engineers have a name for the systems this produces: haunted graveyards, "a system that is so ancient, obtuse, or complex that no one dares enter it" ✅. The book's counter is not better static analysis; it is testing: "when software is thoroughly tested, we can make arbitrary changes to it and know with confidence whether those changes are breaking, no matter the age or complexity of the system" ✅. That is the same argument this guide makes from a different direction. Dead code is only safely dead if you have an oracle that would notice if it came alive.

The operational rule follows: **nothing is deleted in the migration on the basis of static analysis alone.** Code that appears unreachable is either migrated with a marker, or quarantined behind a flag with an owner and a date, or - if the owner is certain - deleted in a separate change with its own justification. The migration's job is to preserve behaviour, and deleting reachable code is the largest possible behaviour change.

### 4.5 The Inventory Artefact

The inventory is not a dependency dump. A dependency dump says module A imports module B and is nearly free to produce and nearly useless for planning. The inventory is a table of call sites with semantics attached, and every column exists because some decision downstream depends on it.

| Column | Why it exists |
|---|---|
| **Call-site id** | Stable identifier so the codemod, the tests, and the review can refer to the same thing |
| **File and line** | Location at the time of capture; the codemod will move it |
| **Framework API invoked** | The concrete method, annotation, base class, or convention in play |
| **Inferred convention** | What the framework does here, as understood at inventory time |
| **Evidence type** | Static, runtime, or both - the confidence attached to the row |
| **Scenario family** | Which business scenario exercises it; the link to the golden master |
| **Test coverage** | Which characterisation test would fail if this row changed |
| **Disposition** | Migrate, wrap, quarantine, or leave alone (Section 10) |

Two columns carry most of the value and are most often omitted. **Evidence type** is what stops a static guess from being treated as a fact. **Test coverage** is what stops a call site from being migrated without an oracle; an empty cell in that column is not a documentation gap, it is a hole in the migration's safety case, and it should be tracked as a defect until it is filled.

---

## 5. Where Agents Are Strong and Where They Are Not

### 5.1 The Strong Column

The strengths are real, they are substantial, and they are mostly about breadth and mechanical consistency rather than judgement.

**Reading at scale.** An agent can read a hundred thousand lines, extract the conventions it observes, and produce a structured summary - a list of base classes, a list of annotations, a list of naming patterns, a first draft of the framework contract. No human wants to do this, and the output is checkable against the code.

**Enumerating call sites.** Given a pattern, an agent can find every instance of it and produce a table with file, line, and surrounding context. This is exactly the inventory's raw material, and it is a task where the agent's error rate is visible: a missed call site shows up as a compile error or a failing test.

**Applying a described transformation consistently.** If you can describe a change precisely enough, an agent can apply it across hundreds of files with consistent formatting and consistent naming. Vendor documentation makes exactly this claim for its own tools - Claude Code's docs describe "writing tests for untested code, fixing lint errors across a project, resolving merge conflicts, updating dependencies" as routine work ⚠ (vendor documentation). Treat the claim as a claim, and note that all four examples are tasks with an external check: the test runs, the lint passes, the merge completes, the build resolves.

**Writing the boring test.** Characterisation tests are repetitive, and their correctness is adjudicated by the old system. This is the agent's best task in a migration, because the oracle is external and the failure is loud.

**Drafting the migration map.** A first-pass map - this module uses these framework APIs, that module uses those - is a useful scaffold for a human to correct. It is a draft, not an answer, and it should be labelled as such in the artefact.

**Writing the codemod.** This is the underrated one. An agent is good at writing a jscodeshift or OpenRewrite transform, because the transform is a small, testable program with a clear specification, and the agent's output can be checked against a fixture. Pointing the agent at writing the tool is better than pointing it at doing the work.

### 5.2 The Weak Column

The weaknesses are equally real, and they are all about judgement.

**Deciding whether two behaviours are semantically equivalent.** The migration's core question. An agent can tell you that two code paths look similar; it cannot tell you that they are equivalent under the framework's transaction semantics, error policy, and coercion rules. That judgement requires a model of the system, and the model of the system is what nobody has.

**Knowing which invariants the framework silently enforces.** The conventions in Section 2.3 are invisible until violated. An agent reading a call site sees the call; it does not see the wrapper, the retry, the flush, or the ordering that the framework supplies. It will therefore under-count what a change costs, consistently and confidently.

**Deciding what should change.** Scope is a business judgement. An agent will happily migrate everything it can see, including the things that should have been left alone (Section 10), because it has no access to the reasons for leaving them alone.

**Judging the adequacy of coverage.** An agent can report line coverage. It cannot tell you whether the suite samples the framework contract, which is the question that matters (Section 7.5).

**Recognising that a call site is the minority.** Summarisation reports the majority. The exception is, by construction, the thing a summary drops.

Anthropic's own documentation names the general shape of this failure in a sentence worth quoting: a session goes wrong when "Claude said it was done and it wasn't quite, usually because it had no way to check its own work" ⚠ (vendor documentation). The remedy the same page recommends is to "give Claude a check to run". That is this guide's thesis, arrived at from the vendor's side: the fix for unreliable self-assessment is an external oracle, not a better prompt.

### 5.3 Breadth Is Not Judgement

The asymmetry is worth stating precisely, because it explains why "the agent was right about so much" is not evidence that it is right about the rest.

Breadth tasks have a high base rate of success and a visible failure mode. Enumerating call sites: a miss produces a compile error or a failing test. Applying a mechanical rename: a mistake produces a diff a reviewer can see. Summarising a file: a wrong summary is corrected the moment somebody opens the file. The agent's accuracy on these tasks is genuinely high, and the errors are cheap because they surface.

Judgement tasks have a low base rate of success and an invisible failure mode. Deciding equivalence: a wrong decision produces code that compiles, passes the tests that exist, and misbehaves in a case nobody wrote a test for. Judging invariants: a missed invariant produces a system that works in the demo and fails in production at month end. The agent's accuracy on these tasks is unknown, and the errors are expensive because they do not surface.

### 5.4 The Plausible Diff

The characteristic failure of an agent-driven migration is not a broken build. It is a diff that is plausible.

Its anatomy is consistent. The names are updated. The formatting matches the surrounding code. The structure is preserved - the same loops, the same branches, the same comments, translated into the new idiom. The tests that exist pass. And somewhere in the middle, one semantic detail has been silently substituted: a rounding mode normalised to the majority, a null check dropped because the new framework "handles nulls", a transaction boundary moved because the new annotation implies a different propagation, an ordering assumed because the new collection is ordered.

Nothing about the diff signals the substitution. It is locally indistinguishable from a correct change, because the change that produced it was locally plausible. That is the definition of the failure: plausibility is the mechanism, not a side effect.

Review does not reliably catch it, for two reasons. First, a reviewer reads a diff for intent - does this do what the author says - and the substitution is consistent with the stated intent. Second, the diff is too large to read closely. Google's engineers are explicit about this: reviewing large commits is "tedious, onerous, and even error prone", and breaking a large-scale change into shards "makes this much easier" ✅. The mitigation is structural - small changes, mechanical transforms, an oracle that fails - not a more careful reviewer.

### 5.5 The Division of Labour

| Task | Who | Why |
|---|---|---|
| Read the framework, write the contract | Agent drafts, human verifies | Reading is cheap; the contract's exceptions need judgement |
| Enumerate call sites | Agent | Breadth, checkable by compile and test |
| Decide equivalence of two behaviours | Human | Judgement, and the failure is invisible |
| Write characterisation tests | Agent | The oracle is external and adjudicates |
| Decide what the suite must cover | Human | Coverage of the contract is a judgement |
| Write the codemod | Agent | Small, testable program with fixtures |
| Run the codemod, review the rule | Human | The rule is the reviewable artefact |
| Handle the residue | Agent with human review | Irregular, small, and each case is different |
| Decide what to leave alone | Human, with the business | Scope is a business decision |
| Sign off | Human | Accountability cannot be delegated |

The table has one property worth noticing: every row that says "agent" has an external check that fails loudly when the agent is wrong. Every row that says "human" is a row where no such check exists. That is not a coincidence; it is the criterion.

---

## 6. The Codemod/Agent Boundary

### 6.1 The Rule

**If you can write the transform, write the transform, and keep the agent for finding what you cannot.**

That is the whole of Section 6, and the rest of it is the defence. The rule is not a preference for old tools over new ones, and it is not a claim that agents are bad at rewriting code. It is a claim about what kind of artefact you want to be holding when the change is reviewed, audited, and re-run six months later.

A transform is a rule. It can be read, argued with, tested against fixtures, re-run on a new branch, and shown to have covered every match. An agent's rewrite is a set of edits. It cannot be read as a rule because it is not one, it cannot be re-run to the same result, and the only way to establish coverage is to inspect every edit. For a mechanical change across thousands of sites, the transform is the better artefact on every axis that matters: correctness, reviewability, reproducibility, cost, and audit.

The corollary is where the agent earns its place: discovery, mapping, and the residue that resists a rule. Finding which patterns exist, which call sites are irregular, which files are generated, which cases need a human decision - that is search and reading, and it is exactly what an agent is good at. The boundary is not "agent bad, tool good". It is "rule where a rule is possible, agent where it is not, and an explicit, counted residue between them".

### 6.2 What "Expressible as a Rule" Means

Three tests decide whether a change belongs on the codemod side.

**Syntactic regularity.** The sites share a shape that a parser can match: a call with a fixed number of arguments, an annotation on a class, a named import, a method chain. If the shape varies per site, the rule needs a parser with semantic information, or it belongs in the residue.

**Semantic locality.** The correct replacement at a site depends only on that site, or on information the tool can obtain (the type of an expression, the package of a class, the value of a constant). If the correct replacement depends on what the surrounding business code means, no syntactic rule can decide it, and an agent guessing is not better than a human deciding.

**Verifiability.** You can write a fixture - an input file and the exact expected output - and the rule either produces it or fails. If you cannot state the expected output for a fixture, you do not yet know what the rule is, and you should not be applying it at scale.

A rule that passes all three is a codemod. A change that passes the first two but not the third is a rule you have not finished thinking about. A change that fails the second is residue, and residue is where the agent goes - one case at a time, with a human reviewing, because each case is a judgement.

### 6.3 The Tooling Landscape

The tools below are the ones worth knowing. The point of the table is not to recommend one; it is to show that the deterministic option exists for most languages and most shapes, so "we used an agent because there was no tool" is rarely true.

| Tool | Mechanism | Strength | Documented as |
|---|---|---|---|
| **jscodeshift** | AST transform over JavaScript and TypeScript, with a runner that applies a transform across a tree of files | Fast, scriptable, testable; the transform is a JS module | "A JavaScript codemod toolkit" ✅ |
| **OpenRewrite** | Lossless semantic trees plus "recipes"; preserves formatting, applies minimally invasive changes | Java-centric but expanding; recipe catalogue for framework migrations; the recipe is the reviewable artefact | "an open-source automated refactoring ecosystem for source code" ✅ |
| **Comby** | Structural matching over balanced delimiters, strings, and comments; light parsers for many languages | Works where no full parser exists; good for cross-language and for languages with no AST tooling | "matching syntactic structures of a program's parse tree" with a "general grammar so that it works on a lot of languages" ✅ |
| **Semgrep** | Pattern-based rules in YAML, with fixes; semantic-aware matching for many languages | Excellent for finding, good for simple rewrites; rules are declarative and reviewable | Rule files with "patterns, detailed output messages, and Rule-defined fixes" ✅ |
| **tree-sitter** | Parser generator producing a concrete syntax tree; incremental, robust to syntax errors | Build your own tool when nothing off-the-shelf fits; usable from many host languages | "a parser generator tool and an incremental parsing library" ✅ |
| **Language Server Protocol** | Rename, find references, and related refactorings exposed by a language server | Highest-fidelity rename when the language server understands the code; the server is the semantic authority | Defines features "like auto complete, go to definition, find all references" ✅ |
| **IDE structural search and replace** | Pattern-based search over the IDE's syntax tree, with a replacement template | Available in every serious IDE; no build step; good for a first pass and for the long tail | Documented practice in IDE manuals; not verified at source in this run ⚠ |

Two notes on using the table. First, several of these compose: Semgrep or Comby to find and classify, an AST tool to rewrite, a formatter to normalise. Google's large-scale change infrastructure works exactly this way - analysis to find, an AST-based transformer to rewrite, a formatter as a separate pass, a sharder to split the change ✅. Second, the choice between an AST tool and a structural matcher is a choice about how much you trust the parser on this codebase. A private framework's code is often syntactically odd - generated files, macro-heavy constructs, unusual formatting - and a structural matcher that tolerates oddness may be more useful than a strict AST tool that refuses the file. That trade-off is empirical, and it is decided by running both on a sample.

### 6.4 Why an LLM Rewrite Is a Slower Codemod

Five properties, each of which is a regression against the tool.

**Non-determinism.** Run the same codemod twice and you get the same output. Run the same agent twice on the same file and you may get two different edits, because sampling is part of the mechanism. That means the change cannot be reproduced from a description; the only reproducible artefact is the diff itself, which is the output, not the rule.

**No reusable rule.** A codemod's value compounds: the rule you wrote for this migration is the rule you run on the next repository, and the next team's repository, and the branch cut next month. An agent's edits have no such afterlife. The knowledge that produced them lives in a prompt and a context window, and it evaporates when the session ends.

**No reviewable rule.** A forty-line transform can be reviewed by a competent engineer in minutes, and the review is a review of the *rule* - every site it will touch is covered by the argument. Four thousand individual edits cannot be reviewed in any meaningful sense; what happens instead is that a sample is reviewed, the sample passes, and the population is assumed to be like the sample. It usually is. The failures are in the part that is not.

**Cost per call site.** A codemod costs the same for one file as for ten thousand: a parse, a match, a rewrite. An agent costs tokens per call site, and the cost grows linearly with the thing you have most of. The slowest, most expensive way to rename a method across four thousand files is to ask a model to do it four thousand times.

**Silent variance between identical sites.** This is the subtle one. Two call sites that are textually identical should receive identical edits. A codemod guarantees that, because the same rule fires on the same shape. An agent may treat them differently depending on context it has accumulated, and the difference will be invisible in review because both edits look locally reasonable. Variance between identical inputs is not a bug you can find by sampling; it is a property of the process.

### 6.5 The Residue

The residue is the set of call sites the rule does not handle. It is the most valuable list in the migration, because it is a finite, enumerated, evidence-backed statement of where the mechanical approach stops and judgement begins.

It contains recognisable kinds of site. Sites where the replacement depends on business context - a handler whose new equivalent differs by transaction family. Sites with no syntactic regularity - hand-edited generated code, code with unusual macros, code written by someone who did not follow the convention. Sites where the rule fires but the result is wrong, because the old API's semantics were subtly different from the new one's. Sites that are themselves broken, and where the "correct" migration is a decision rather than a translation. And sites in languages or file types the toolchain does not parse.

The residue is where the agent is worth its cost, and the reason is that each residue case is different, so the marginal value of reading and reasoning is high, while the marginal value of a rule is zero. The agent reads the case, proposes a change, and a human reviews it. The volume is small by construction - if the residue is large, the rule was wrong, and the answer is a better rule, not more agent.

### 6.6 The Workflow

The workflow that follows from the rule has eight steps, and the fifth is the one that makes it work.

1. **Mine candidate patterns from the inventory.** Group call sites by shape. The groups with many members are codemod candidates; the singletons are residue candidates.
2. **Write the rule for the largest group.** Start with the group that has the most members and the most regular shape, because it pays for the tooling.
3. **Write fixtures.** One input, one expected output, per shape variant. The fixtures are the rule's test suite and its documentation.
4. **Dry run and count.** Apply the rule without writing, and record the number of matches. The count is a measurement, and measurements are what make the next step possible.
5. **Reconcile the count against the inventory.** The difference between "sites the rule matched" and "sites the inventory says exist" is the residue, plus any inventory errors. This reconciliation is the single most useful control in the migration: it turns coverage from a hope into a number, and it surfaces the invisible call sites of Section 4 before they become production incidents.
6. **Apply, and gate on the suite.** The codemod lands behind the characterisation suite. If the suite is green before and red after, the rule is wrong, and the failure is attributable because the change was mechanical.
7. **Hand the residue to the agent, one case at a time.** Each residue case gets a human review. The output is a second, smaller diff, and it is reviewed as judgement rather than as mechanics.
8. **Re-run until the count reaches zero.** The migration is done when the rule matches nothing, the inventory has no unmigrated rows, and the suite is green. "The agent says it is done" is not a completion criterion; a count of zero is.

---

## 7. Verification

### 7.1 Passing Is Not Preserving

The migration's claim is universal: for all inputs, the new system behaves as the old one did. The test suite's evidence is existential: for these inputs, the outputs matched. The gap between the two is the entire subject of verification, and it is closed only by arguing that the sample covers the behaviour that matters.

That argument is not about the number of tests. A suite of ten thousand tests that all exercise the same path proves the same thing ten thousand times. The argument is about coverage of the framework contract: does the suite exercise each convention the framework enforces, each dispatch path, each error policy, each coercion, each boundary? A suite of two hundred tests that covers the contract is stronger evidence than ten thousand that cover the happy path.

So the honest sentence to write in the migration's evidence pack is not "the tests pass". It is: "the tests pass, and the suite exercises these named framework behaviours, and here is the argument that the list is complete". The first clause is cheap; the second is the work.

### 7.2 Differential Testing and Parallel Run

Differential testing, also called back-to-back testing, runs the same input through two implementations and compares the outputs; a difference is a candidate defect ✅. Its virtue is that it needs no specification: the old implementation is the specification, which is exactly the situation a private-framework migration is in.

Three practical requirements make it work rather than merely exist.

**Inputs must be real.** Synthetic inputs exercise the paths the test author imagined. Replayed production input exercises the paths the business actually takes, including the malformed records, the duplicate messages, the zero amounts, and the transaction family nobody documented. Capture production input - with the usual controls on personal data - and replay it.

**Non-determinism must be normalised before comparison.** Timestamps, generated identifiers, hash ordering, floating-point formatting, and locale-dependent output will differ between two runs of the *same* system. Diff the business content, not the serialisation: compare at the level of the business key, normalise the fields that are allowed to differ, and record the normalisation rules as part of the evidence.

**Differences must be classified, not counted.** A diff is either expected (a documented, approved difference) or unexpected (a defect). An unclassified diff count is a number nobody can act on, and it will be argued about until it is ignored.

Parallel run is differential testing in production: the new system runs alongside the old on live or shadowed traffic, and the outputs are reconciled continuously. The monolith guide's parallel-run section (Sections 3.3 and 5.3 of [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md)) owns the operational mechanics - facade routing, reconciliation reports, drift metrics - and they transfer directly. The migration-specific addition is that the reconciliation must be segmented by scenario family, because an aggregate match rate hides the family that is entirely wrong.

### 7.3 Golden Master and Approval Tests

A golden master is a recorded output used as the reference for future runs. An approval test is the workflow around it: record, diff, and require a human to approve any change. The combination gives wide, shallow coverage cheaply, and it is the right first tool for a legacy estate because it requires no understanding of the internals.

The failure mode is approval fatigue. When the diff is large and frequent, reviewers approve without reading, and the suite degrades into a rubber stamp. Three mitigations: keep the golden master segmented by scenario so a diff points at a family rather than at everything; summarise the diff (counts by field, first N differences) so a reviewer can see the shape before reading; and enforce a rule that during the migration window any diff is a failure, with the only exceptions being the enumerated, pre-approved ones. A rule that says "any diff is a bug" is enforceable; a rule that says "review the diff carefully" is not.

### 7.4 Property-Based Tests Where They Fit

Property-based tests state invariants and generate inputs to try to break them. They are valuable in a migration when the invariant is genuinely a property of the system rather than an artefact of its implementation.

Properties that usually survive a migration and are worth asserting: a batch's debits equal its credits; running the same message twice has the same effect as running it once; a sequence number is strictly increasing within a file; a parse-then-serialise round trip is stable; no account balance goes negative without an override record.

Properties that do not survive, and where a property test gives false confidence: anything defined by an arbitrary legacy rule with no external justification. Rounding is the canonical example. "The rounded amount equals the exact amount within half a unit" is a property that both the old and the new implementation satisfy while disagreeing on every individual case. The property is true and the migration is broken, which is worse than no test at all, because it produces a green tick over a real defect.

The rule: use property tests for invariants the business would state, and use characterisation tests for conventions the framework happens to implement. The first kind survives translation; the second kind is the thing being translated, and only a recorded output can pin it.

### 7.5 The Verification Stack

| Layer | What it proves | When it runs | Cost |
|---|---|---|---|
| **Framework contract probes** | The conventions still behave as recorded | Every commit | Low, and the highest value per line |
| **Unit tests on migrated logic** | Individual functions still compute what they computed | Every commit | Low |
| **Golden master by scenario** | End-to-end output is unchanged for each family | Every merge, nightly for the full set | Medium |
| **Differential replay** | Old and new agree on replayed production input | Per wave, and before cutover | High |
| **Parallel run** | Old and new agree on live traffic, continuously | During the coexistence window | High |
| **Production reconciliation** | The business's own numbers still reconcile | Daily, post-cutover | Ongoing |

Read the table from the top. The cheapest layer is the one that tests the thing being replaced, which is why Section 3.6 puts contract probes in the minimum viable suite. The most expensive layer is parallel run, which is why it is reserved for the waves where the risk justifies it. And the bottom layer never stops: a migration is not verified at cutover, it is verified every day the business reconciles.

The determinism shelf is the reference for making these layers reproducible: [deterministic_engineering_guide.md](deterministic_engineering_guide.md) for the discipline of removing non-determinism from the harness, and [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) for simulation-based testing where the dependency cannot be made deterministic. A verification stack that produces a different answer on every run is not a stack; it is a random number generator with a test framework around it.

---

## 8. The Artefacts the Migration Must Produce

### 8.1 The Four Artefacts

A migration produces four artefacts, and only one of them is code. The other three are the reason the migration is defensible.

**The framework contract**, written down: what the private framework does, in the terms of Section 2.3, with the evidence for each claim.

**The characterisation suite**: the executable record of the old system's behaviour, green before the migration and green after it.

**The inventory**: the call-site map with semantics, evidence type, scenario family, and disposition.

**The leave-alone list**: the explicit, justified enumeration of what the migration deliberately did not touch, and why.

The order matters. The contract and the suite come first, because they are the precondition. The inventory comes next, because it is the plan. The leave-alone list comes last but is written continuously, because every decision not to migrate something is a decision that needs a reason attached before the reason is forgotten.

Miss any one of them and the migration still ships, usually. It just ships without the ability to answer the questions that arrive afterwards: what did the old system do, how do you know, what did you change, and what did you decide not to change.

### 8.2 The Framework Contract

The contract is a document, not a feeling. It has a fixed structure, because the structure is what makes it checkable.

| Section | Contents |
|---|---|
| **Resolution rules** | How the framework maps a declaration to a runtime behaviour: naming conventions, annotations, registries, scans, configuration tables |
| **Lifecycle and ordering** | What is called, in what order, with what wrapping; where registration order determines execution order |
| **Transaction and flush boundaries** | When work is committed, when it is flushed, what happens on failure, whether there is a retry |
| **Error policy** | Which exceptions abort, which are logged and continued, which are swallowed, and at what granularity |
| **Coercion and defaults** | Null versus empty, absent versus zero, default scale, locale, timezone, encoding |
| **Identity and idempotency** | How keys are derived, what a duplicate does, what a retry does |
| **Concurrency** | Threading model, shared state, ordering guarantees, what is safe to call in parallel |
| **Configuration surface** | Every flag, table, and file that changes behaviour, with its production value |
| **Known unknowns** | The behaviours nobody could establish, recorded as unknowns rather than guessed |

The last row is the one that distinguishes an honest contract from a marketing document. A contract that claims completeness it does not have is worse than one that names its gaps, because the gaps are where the migration will fail and the reader needs to know where to look. Each claim in the contract carries its evidence: a file and line, a runtime observation, or a test. A claim with no evidence is a hypothesis, and it should be labelled as one.

### 8.3 The Suite, the Inventory, the Leave-Alone List

The suite is an artefact in the ordinary sense - it is code, it lives in the repository, it runs in CI - but it is unusual in that its value is historical. It encodes what the system did on a particular date. That means it must be versioned, tagged at the point the migration starts, and preserved after the migration ends, because it is the only remaining description of the old behaviour once the old system is gone.

The inventory is a table (Section 4.5) plus the queries that produced it. Keep the queries. A year later, when somebody asks why a module was migrated a particular way, the query is the explanation.

The leave-alone list is short and specific: the module that is being retired next year anyway, the calculation that a regulator has frozen, the batch that nobody understands and everybody is afraid of, the code path that is dead but cannot be proven dead. Each entry has an owner, a reason, and a review date. The list is not an admission of failure; it is the scope statement, and a migration without one has an implicit scope of "everything", which is never what anybody meant.

### 8.4 Why Artefacts Are Load-Bearing

A migration destroys the thing it documents. When the last call site is migrated and the old framework is removed, the only remaining description of how the old system behaved is what was written down before it was removed.

This matters more than it first appears, for three reasons.

**The second migration is already scheduled.** Every system is migrated more than once. The team that migrates the successor in eight years will need to know what the predecessor did, and the artefacts are the only source. A migration that leaves no artefact describing the old system has destroyed the only record of what it did, and the next team starts from zero - or, worse, from a plausible summary produced by a model that read the new code and inferred the old.

**The people leave.** The engineer who knew why the truncation was correct retires, transfers, or forgets. The contract document is the transfer mechanism, and it is the only one that survives a reorganisation.

**The audit arrives later.** Regulated estates are examined years after the change. The evidence pack of Section 9.2 is built from these four artefacts, and it cannot be reconstructed after the fact, because the system that produced the evidence no longer exists.

---

## 9. The Banking and Regulated Angle

### 9.1 The Question the Regulator Asks

The question is not "did you use AI". Regulators have generally been careful not to prohibit tooling, and a bank that banned code-generation tools would be making a statement about competitive posture rather than about risk. The question is the older, harder one: **how do you know the behaviour is unchanged, and who is accountable for the claim?**

That question has always been asked of migrations. What is new is that the tool doing part of the work is non-deterministic, which means the traditional answer - "a competent engineer made the change and a competent reviewer checked it" - needs supplementing, because the change was not made by an engineer in the ordinary sense, and the reviewer cannot reconstruct the reasoning that produced it.

The rest of this section is the supplement: what evidence to keep, how to control the change, how to separate duties, and what to say instead of "the agent did it".

### 9.2 The Evidence Pack

The evidence pack is the file an examiner asks for, and it should be assembled during the migration rather than reconstructed afterwards. Its contents are unglamorous and specific.

| Item | What it demonstrates |
|---|---|
| **Framework contract, versioned** | The migration knew what it was preserving, and recorded it with evidence |
| **Characterisation suite, tagged at start** | An oracle existed before the change, and it was green |
| **Inventory with evidence types** | The scope was enumerated, and the confidence in each row is stated |
| **Rule definitions (codemod sources and fixtures)** | The mechanical changes were deterministic, and their behaviour is inspectable |
| **Differential test reports, by scenario family** | Old and new agreed on replayed production input, segment by segment |
| **Parallel-run reconciliation records** | Agreement held on live traffic during coexistence |
| **Review records, per shard** | A human read each change, and the reviewer is named |
| **Defect register and disposition** | Known-wrong behaviours were preserved deliberately, and repairs were separated |
| **Leave-alone list with owners** | Scope was decided, not defaulted |
| **Rollback plan and its rehearsal** | The change could be reversed, and that was tested |
| **Approvals and sign-off** | Accountability is attached to a named person, not to a tool |

Two items are worth dwelling on. The **rule definitions** are the strongest single artefact in the pack, because they convert "the tool changed the code" into "this transform, with these fixtures, was applied to these matches". That is a statement an examiner can audit, and it is unavailable if the change was made by prompting. The **defect register** is the item that most often surprises reviewers: it shows that the migration knew about the wrong behaviours, chose not to fix them, and can prove the choice was deliberate. That is a much better answer than discovering the wrong behaviour in production and explaining it afterwards.

### 9.3 Change Control With a Non-Deterministic Editor

The controls that make a non-deterministic editor acceptable in a production-bound codebase are the same controls that make any large change acceptable, tightened in three places.

**Nothing lands directly.** Every change is a pull request with a reviewer, including the mechanical ones. The codemod's output is reviewed as a diff and its rule is reviewed as code; the agent's output is reviewed as judgement. No exceptions for "it is only a rename", because a rename is exactly the kind of change that hides a semantic substitution.

**The generative step is disclosed.** The commit message or the pull request records that the change was produced with a coding agent, which model and version, and what the reviewer verified independently. This is not bureaucracy; it is the same discipline as recording which compiler version built a binary. When a defect is found six months later, the first question is what produced the code.

**The gates are deterministic.** Tests, type checks, linters, schema validation, and the characterisation suite are all deterministic, and they run on every change. A non-deterministic process that must pass deterministic gates is a controlled process; a non-deterministic process whose only check is another non-deterministic process is not controlled at all.

**The context is archived.** For the agent's work, keep the prompt, the files it was given, and the model version. This is the closest thing to reproducibility that a sampling process allows, and it is what lets an investigator reconstruct why the change looked right at the time.

**The model is pinned.** A model version that changes mid-migration changes the behaviour of the tool mid-change. Pin the version, record it, and treat an upgrade as a change with its own review.

### 9.4 Segregation of Duties

Segregation of duties is a control on people, and an agent is not a person, so the control maps onto the humans around it. Three separations matter.

**The operator is not the approver.** The person who runs the agent and the codemod cannot be the person who approves the merge. This is the ordinary four-eyes rule, and it is more important here than usual, because the operator has a psychological stake in the tool's output being right.

**The rule author is not the rule approver.** A codemod's rule is the load-bearing artefact; the person who wrote it should not be the only person who signed it off. Reviewing a rule is fast, and it is the highest-leverage review in the whole migration.

**The test author is not the only test reviewer.** The characterisation suite is written against the old system, so its correctness is partly self-evident - it either reproduces the recorded behaviour or it does not - but its *coverage* is a judgement, and a second person should agree that the scenario families are the right ones.

A note on the temptation to automate the controls: an agent can be asked to review another agent's diff, and it will produce a review that reads well. That is not segregation of duties; it is one non-deterministic process checking another. It can be a useful additional signal, and it is not a control.

### 9.5 What Replaces "The Agent Did It"

"The agent did it" is not an answer a regulator accepts, for the same reason "the compiler did it" is not an answer: it names a tool and omits the accountability. The answer that works has four parts, and all four are artefacts rather than assurances.

**The rule.** "This change was made by a deterministic transform, which is here, with these fixtures, and it matched these sites." The transform is inspectable, testable, and re-runnable - which is exactly what makes it auditable.

**The suite.** "The behaviour was pinned before the change, by these tests, recorded from the old system on this date, and they pass unchanged after it." The suite is the oracle, and the oracle is the thing that makes the claim about behaviour rather than about code.

**The diff review.** "A named reviewer read this change, and the review record is here, and the reviewer verified these specific properties independently of the tool." The review is what converts a generated artefact into an approved one.

**The sign-off.** "A named accountable person approved the change on this evidence, on this date." Accountability cannot be delegated to a tool, and the sign-off is where it lands.

Those four answers are the same four answers a bank would give for a change made by a junior engineer with a script, and that is the point. The tool changes the mechanics of the change, not the accountability for it. A migration that can produce those four answers for every shard is auditable regardless of what produced the code. A migration that can produce only the first is a migration that has confused automation with control.

There is a further, quieter point about model risk. If the agent is a third-party service, the vendor's evaluation claims are the vendor's claims - they describe average behaviour on the vendor's benchmarks, not your behaviour on your framework. The evidence that matters is your suite, your differential runs, and your review records. A vendor's benchmark score is not evidence about your migration, and treating it as evidence is the regulated-industry version of the mistake Section 2.5 describes.

---

## 10. Cost, Risk and the Stopping Rule

### 10.1 Three Dispositions

Every module in scope gets one of three dispositions, and the default is not "migrate".

**Strangle.** Migrate the module incrementally, behind a facade or an abstraction, retiring the old code as the new code takes over. The right choice when the behaviour is understood well enough to pin, the call sites are enumerable, and the module is on the critical path of the framework's retirement. This is the disposition the rest of the guide assumes.

**Freeze and wrap.** Declare a change freeze on the module's internals, put an adapter in front of it, and never edit it again. The framework stays, the module stays, and the rest of the estate talks to it through a boundary that can be replaced later. The right choice when the behaviour is not understood, the tests cannot be built, or the module is scheduled for retirement by a different programme. This is the disposition that most migrations under-use, and it is often the correct one.

**Leave alone.** No adapter, no freeze, no work. The right choice when the module is dead, or when the business has decided the behaviour is frozen by regulation, or when the cost of touching it exceeds any plausible benefit. Document it on the leave-alone list and move on.

| Disposition | Requires | Cost | Residual risk |
|---|---|---|---|
| **Strangle** | An oracle, an inventory, and a seam | High | Low, if the suite covers the contract |
| **Freeze and wrap** | A boundary and a freeze policy | Medium | The framework stays on the estate, with its support and security exposure |
| **Leave alone** | An owner and a review date | Low | Unknown, because nobody is looking |

### 10.2 The Honest Case for Not Migrating

There is a case for not migrating, and it is stronger than the industry's default enthusiasm suggests.

**The framework may still be the best tool for the job.** An in-house batch framework that does exactly what the estate needs, is understood by the team, and has no external dependency problem is not technical debt; it is an asset that happens to be unfashionable.

**A half-finished migration is worse than none.** An estate split across two frameworks pays both costs: two sets of conventions, two testing disciplines, two hiring profiles, two sets of defects. If the funding is not committed to finish, the correct decision is to freeze and wrap, not to start.

**The business may not value the outcome.** Migrating off a private framework buys maintainability, hiring, support, and security posture. Those are real, and they are also abstract, and a programme that cannot articulate which of them the business is buying will be cut at the first budget cycle.

**The risk may exceed the benefit.** A module that reconciles the bank's positions and has no tests is a module where a migration's downside is measured in regulatory incidents and the upside is measured in developer convenience. That trade is sometimes worth making and it is not obviously worth making.

### 10.3 Ranking Signals

Where the estate is too large to migrate at once, rank modules by signals that predict both value and risk. The signals below are directional, not scores; the point is to argue about them explicitly rather than to compute a number nobody trusts.

| Signal | Direction | Why it matters |
|---|---|---|
| **Change frequency** | Higher first | Frequently changed code pays back a migration fastest, and its behaviour is best understood |
| **Test coverage at entry points** | Higher first | An existing oracle lowers the cost of the characterisation suite dramatically |
| **Number of call sites** | Higher first, if regular | Many regular sites are a codemod's best case; many irregular sites are the worst |
| **Number of distinct conventions observed** | Lower first | A module that uses one convention is easy; a module that uses five is where the minority hides |
| **Runtime or platform dependency** | Higher first | If the platform is end-of-life, the migration has a deadline that is not negotiable |
| **Regulatory freeze** | Excluded | A frozen calculation is not a migration candidate, whatever its other scores |
| **Knowledge concentration** | Higher first, with caution | Code understood by one person is high value to migrate and high risk to migrate |
| **Defect density** | Higher first, but split the work | Defective code needs repair as well as migration; do not do both in one change |

### 10.4 The Stopping Rule

**Stop migrating a module when the remaining call sites cannot be covered by the suite, and stop the programme when the residue stops shrinking.**

The rule has two clauses and both are load-bearing.

The first clause is about the module. A module whose remaining call sites cannot be covered - because the behaviour cannot be captured, because the scenario cannot be reproduced, because the oracle would be a guess - has passed the boundary of what a behaviour-preserving migration can honestly claim. The correct disposition at that point is freeze and wrap, not "proceed carefully". Proceeding carefully without an oracle is proceeding without verification, and the phrase "carefully" is doing no work.

The second clause is about the programme. The residue is the set of call sites the rules do not handle (Section 6.5). Early in a migration it shrinks quickly, because the large regular groups fall to the first few rules. Later it shrinks slowly, because what remains is irregular, and each case costs a judgement. When the residue's size stops falling across a wave, the programme has reached the part of the estate where the mechanical approach has exhausted itself, and the marginal cost per migrated call site has risen past the point where the business case holds. That is the moment to stop, freeze what remains, and declare the migration complete at its actual scope rather than at its intended one.

A stopping rule stated in advance is a control. A stopping rule discovered at the end is a post-hoc justification, and it will always be discovered at whatever point the money ran out.

### 10.5 Cost Without Invented Numbers

This guide will not give you a productivity multiplier, because the published evidence does not support one (Section 13), and because the number would be about somebody else's estate.

What can be given is the shape of the cost, which is enough to make the decisions.

The migration's cost has four terms. The **suite** is a fixed cost per module, dominated by the effort of making the system testable - seams, fixtures, deterministic harness. The **rules** are a fixed cost per pattern, dominated by the effort of writing and testing the transform. The **residue** is a variable cost per irregular call site, dominated by human judgement plus agent time. The **verification** is a variable cost per wave, dominated by differential replay and parallel run.

The codemod/agent decision is a comparison of two of those terms. Writing a rule costs a fixed amount and covers every site that matches. Using an agent per site costs a smaller amount per site and covers only that site. The rule wins as soon as the number of matching sites exceeds the ratio of the two costs - which, for a pattern with hundreds of matches, is almost immediately.

There is a documented practice threshold worth knowing, not as a law but as a calibration point. Google's engineers report the rule of thumb that "if a change requires more than 500 edits, it's usually more efficient for an engineer to learn and execute our change-generation tools rather than manually execute that edit" ✅. Note what the threshold is about: not model versus human, but manual editing versus tooling. The same logic applies with more force to an agent doing manual editing at machine speed, because the agent's per-site cost is real money rather than salaried time, and because the agent's per-site variance is the failure mode that the tooling eliminates.

The risk side has a similar shape. The dominant risk is not the cost of the migration; it is the cost of a silent behaviour change discovered in production. That cost is unbounded in the regulated case - incident response, remediation, reporting, and the loss of confidence that funds the next wave. Which is why the suite and the differential runs are not overhead on the migration; they are the thing that makes the migration's expected cost finite.

---

## 11. The Failure Modes

### 11.1 Eight Named Modes

Each mode below has a name, a mechanism, and a countermeasure. The names matter: a failure that has a name can be looked for, and a failure that is called "a mistake" cannot.

**1. The Invented Contract.**
*Mechanism.* The agent cannot find a rule, so it supplies the nearest public analogue and describes it as the framework's behaviour. The description is fluent, internally consistent, and wrong. Downstream, the migration plan, the tests, and the code are all built on it.
*Countermeasure.* Every contract claim carries evidence - a file and line, a runtime observation, or a test - and claims without evidence are labelled as hypotheses. The contract's known-unknowns section is mandatory.

**2. The Retro-Fitted Oracle.**
*Mechanism.* Tests are written after the migration, from the new code's behaviour, and they pass. The suite now certifies the change rather than the behaviour, and the migration has no oracle at all - only a mirror.
*Countermeasure.* The suite must be tagged and green against the untouched system before the first change. This is a gate, not a guideline: no tag, no merge.

**3. The Unguarded Codemod.**
*Mechanism.* A transform is written correctly for the pattern it was designed for, applied to the whole codebase, and breaks the small set of sites that matched the pattern but not the rule's assumption. Nothing catches it because the suite does not cover those sites.
*Countermeasure.* Run the codemod behind the suite, in shards, with the count reconciled against the inventory. Any red test after a mechanical change is attributable, which is the whole point of the change being mechanical.

**4. The Invisible Call Site.**
*Mechanism.* A call site is reached through reflection, configuration, string dispatch, or a framework scan. It is not in the inventory, so it is not migrated, so it fails at runtime - usually in a batch, usually at night, usually on a path with no test.
*Countermeasure.* Runtime evidence in addition to static analysis: instrument the framework's resolution points and run production-shaped traffic. The inventory records evidence type, and rows with static evidence only are treated as provisional.

**5. It Compiles and the Demos Work.**
*Mechanism.* The migrated code compiles, the happy-path demo runs, and the team concludes the migration is sound. Compilation proves type compatibility; the demo proves one scenario. Neither is evidence about behaviour under the framework's error policy, coercion rules, or minority conventions.
*Countermeasure.* A completion criterion that is a measurement rather than an impression: rule matches at zero, inventory rows migrated, suite green, differential diffs classified. "It works" is not a criterion.

**6. The Silent Repair.**
*Mechanism.* The person or agent migrating a module notices a bug and fixes it while in the file. The migration now has two intents, and a difference in output can no longer be attributed to either.
*Countermeasure.* The defect register. Pin the wrong behaviour, record it, fix it in a separate change with its own test and approval. Section 3.4 is the long form of this countermeasure.

**7. The Dependency Dump.**
*Mechanism.* The inventory is generated as a list of imports and references, with no semantics. It is complete as a graph and useless as a plan: it says module A uses module B, and nothing about what A expects B to do. The migration proceeds on the assumption that a complete list is a complete understanding.
*Countermeasure.* The inventory's columns of Section 4.5: framework API, inferred convention, evidence type, scenario family, test coverage, disposition. A row that cannot fill those columns is not an inventory row; it is a to-do.

**8. The Majority Convention.**
*Mechanism.* The agent (or a human) infers the framework's rule from the most common usage, then applies it uniformly. The framework actually branches on a family, a flag, or a type, and the minority sites are normalised into the majority. Every existing test passes, because no test covered the minority.
*Countermeasure.* Enumerate conventions from the framework's resolution code and from runtime observation, not from call-site frequency. Treat frequency as a hypothesis generator, never as a specification. This is the mode Section 12 dramatises.

### 11.2 The Common Structure

The eight modes have one cause between them: a missing or mis-scoped oracle.

Modes 1, 7 and 8 are failures of understanding - the team believed it knew what the framework did, on evidence that could not support the belief. Modes 2, 3, 5 and 6 are failures of verification - the check existed, but it was checking the wrong thing, or checking it too late, or checking a sample that did not include the failure. Mode 4 is a failure of enumeration, which is a special case of the same problem: the map was treated as the territory.

Which is why the countermeasures converge. Pin the behaviour before changing it (Sections 3 and 8). Enumerate the exceptions rather than inferring them (Sections 4 and 12). Make the mechanical part deterministic so that a failure is attributable (Section 6). Then verify against the record rather than against an impression (Section 7). Four moves, eight modes, and no fifth move that substitutes for them.

---

## 12. The Cymbal Bank Worked Example

*Cymbal Bank is a fictional institution, and everything in this section is illustrative. The framework, the estate, the incident, and the numbers are invented to make a mechanism visible; they are not a description of any real bank, any real migration, or any real product. The numbers are story parameters, not measurements.*

### 12.1 The Estate

Cymbal Bank runs a payments-adjacent estate of two halves. The batch half is a nightly settlement engine: it reads instruction files from three clearing channels, applies fees and currency conversion, writes settlement files, and posts to the ledger. The online half is a payment-instruction service that accepts, validates, and queues instructions for the batch. Both halves are built on Ledgerflow.

Ledgerflow is Cymbal's in-house framework, first written in 2011 and extended continuously since. There is no documentation. There is a wiki with four pages, three of which are stale and one of which is a list of people to ask. It provides:

- A base class, `LedgerTask`, with a lifecycle: `validate`, `prepare`, `execute`, `commit`, and a framework-supplied wrapper that opens a transaction, retries once on a deadlock, and logs and continues on a validation failure.
- An annotation, `@LedgerStep`, read at startup by a scanner that builds an execution plan from the annotated classes in a package.
- A registry that resolves a task by stripping the `Task` suffix from its class name and matching the remainder against the step name in the plan.
- A context object, `LedgerContext`, that carries the transaction family, the clearing channel, the value date, and a policy object selected by family.
- An amount utility, `Amounts.normalise(BigDecimal, LedgerContext)`, called by the framework before every task's `execute`.

The framework is not bad. It is fast, it is understood by the eleven people who maintain it, and it has run the bank's settlement for fifteen years. It is also a private framework with no documentation, and the bank has decided to move off it because the runtime it depends on is going out of support.

The migration scope is roughly three thousand eight hundred task classes and call sites across the two halves. The estate has forty-one tests. None of them was written against Ledgerflow's conventions; they test business rules, and they test them on the happy path.

### 12.2 The Migration That Went Wrong

The team's plan was agent-driven. An agent would read the estate, infer Ledgerflow's conventions, and migrate the call sites to a mainstream open-source batch framework. The plan was reasonable on its face: the code was regular, the patterns repeated, and the agent was good at exactly this kind of breadth work.

The agent did the reading well. It produced a summary of Ledgerflow's conventions that a senior engineer reviewed and pronounced broadly correct. It identified the lifecycle, the annotation, the registry, and the transaction wrapper. It found `Amounts.normalise` and reported that amounts are rounded to two decimal places using half-up rounding. It then migrated the estate, normalising every amount to half-up at two decimals in the new framework, and it did so consistently and cleanly across all three thousand eight hundred sites.

The summary was accurate about the majority and silent about the exception, and the exception was structural.

`Amounts.normalise` did not round half-up. It delegated to a policy object obtained from `LedgerContext.policy()`, and the policy was selected by transaction family from a lookup table that lived in the framework, not in the application. Four policies existed. Two of them rounded half-up. Two of them - the ones selected for the `FX_SETTLE` and `STRUCTURED_FEE` families - truncated. The truncation was not an accident: years earlier, rounding up on those families had produced amounts that did not match the clearing counterparties' files, and the bank had changed the framework to truncate so that its output matched the format its counterparties actually sent.

The agent read the method it found, saw half-up, and did not follow the lookup. That is the whole failure, and it is worth being precise about why it happened, because the reason is not carelessness. The lookup was one method call away, in a class the agent had no reason to open: the call site said `Amounts.normalise(amount, ctx)`, and the method it resolved to said `HALF_UP`. The branch was in a policy object selected by a family code, and nothing in the call site or in the method's main path mentioned families at all. The agent summarised what it read. What it read was the majority path.

Every test passed. The forty-one tests covered fee calculation, conversion arithmetic, file formatting, and the happy path of each channel. Not one of them asserted a settlement amount for an `FX_SETTLE` or `STRUCTURED_FEE` instruction whose third decimal was a five. The demo passed, because the demo used a domestic payment. The migration went live on a Tuesday.

The break surfaced nine days later, in the weekly reconciliation for the FX family: Cymbal's settlement file and the counterparty's record differed by small amounts on a subset of instructions. Not large amounts. Cents. The kind of difference that is invisible in aggregate and material in a control. The reconciliation team raised it, the incident was opened, and the migration was rolled back for the two affected families while the rest stayed live.

The post-incident review found the policy table in forty minutes, once somebody thought to look for a family-specific branch. That is the detail that makes the story instructive: the information was not hidden, it was three lines into a method nobody had opened, and the failure was not that the agent could not have found it. The failure was that there was no reason to look, because there was no test that would have failed.

### 12.3 The Correction

The correction was not a better prompt. It was a rebuild of the oracle, and it ran in six steps.

**Stop and freeze.** The two affected families were frozen at the last known-good state. No further migration on them until the oracle existed.

**Record the behaviour.** Six months of production input was replayed through the old system, with personal data masked, and the outputs captured. Golden masters were built per transaction family, not per channel, because the family was where the behaviour differed. Contract probes were written directly against `Amounts.normalise` and against `LedgerContext.policy()`, at boundary values: third decimal of four, five, and six; negative amounts; zero; the maximum scale each family accepted.

**Enumerate the conventions from the framework, not from the call sites.** The team read the resolution code and wrote the contract: four policies and their family mappings; the retry-once-on-deadlock wrapper; the log-and-continue policy for validation failures, which differed by family; the flush size, which was per task rather than per record; and the idempotency key, which was derived from the instruction reference plus the value date and not from the instruction reference alone. Five conventions, three of which the agent's original summary had not mentioned because the call sites did not reveal them.

**Codemod the mechanical bulk.** Two rules covered three thousand one hundred of the three thousand eight hundred sites: one for the lifecycle methods, one for the registry registration. Each rule had fixtures, each was dry-run and counted, and the counts were reconciled against the inventory. The reconciliation surfaced eleven call sites the inventory had missed, all reached through the annotation scanner in a package the analyser had excluded.

**Agent for the residue.** Seven hundred sites resisted a rule: task classes with hand-edited generated code, three classes that overrode the lifecycle in ways the base class did not anticipate, and forty sites where the correct new behaviour depended on a business decision about a family that was being retired. The agent drafted each, a human reviewed each, and the forty decisions went to the product owner with the contract attached.

**Differential run, segmented by family.** The replayed input was run through old and new, and the diffs were compared per family. Two further discrepancies surfaced that the incident had not: a flush-boundary difference that changed the ordering of ledger postings within a task, and a duplicate-key behaviour that differed when the same instruction arrived twice in one file. Both were fixed before the second cutover. The parallel run then held for one full monthly cycle before the freeze was lifted.

The cost of the correction was higher than the cost of the original migration and lower than the cost of the incident plus the rollback plus the second attempt. The team's summary afterwards was blunt: the agent had done what it was asked, the summary had been accurate about what it read, and the migration had failed because the oracle did not exist.

### 12.4 The Lesson

The lesson is about the oracle, not about the model.

The agent was not lazy, and it was not hallucinating in the ordinary sense. It read a method and reported what the method said. The method said half-up, and the method was the majority path. The exception lived one call away, in a lookup keyed by a value the call site never mentioned, and the only way to know it existed was to have a reason to look - which is what a failing test provides and what a summary never does.

Three things follow, and they generalise beyond Cymbal.

**A summary reports the majority.** This is not a defect of summarisation; it is what summarisation is. The exception is, by construction, the thing a summary drops, and a private framework's exceptions are exactly where its behaviour is defined. The agent gave a correct account of the majority path and was silent about the part that mattered. No amount of prompting fixes that, because the prompt cannot tell the model which unopened method contains the branch.

**Frequency is not specification.** The team's inventory had three thousand eight hundred rows and the call sites were overwhelmingly uniform. Uniformity is what a migration wants and it is not what a framework promises. The contract was the union of the majority and the exceptions, and the exceptions had to be enumerated from the framework's own resolution logic and from runtime observation.

**The oracle is the deliverable.** The correction did not produce better code than the first attempt; it produced the same code with a record behind it. What changed was that the record existed - six months of replayed input, golden masters per family, contract probes at the boundaries, a written contract, a reconciled inventory. With the record, the second migration could fail loudly. Without it, the first migration failed quietly, nine days later, in a reconciliation.

The epilogue is the part teams forget. The contract document, the suite, and the inventory were kept. When the bank migrates off the successor framework in some future decade, those artefacts will be the only description of what Ledgerflow did - and the only reason anyone will know that two families truncate.

---

## 13. The Claims Audit

**Method.** Every capability claim in this guide was checked against a source opened during the writing of it, on 9 December 2026. Where a source could not be opened, the claim is marked ❌ and appears in Section 14. Where a claim is reasoning rather than evidence, it is marked as inference and no source is offered, because offering one would be a lie about the claim's status. No productivity multiplier, success rate, cost figure, or benchmark score appears in this guide except as a named source's claim, with the source's date attached.

| Claim | Status | Source (opened) | Source date | Kind |
|---|---|---|---|---|
| An RCT of 16 experienced open-source developers, 246 tasks, found that allowing early-2025 AI tools increased completion time by 19 percent, against a forecast reduction of 24 percent and a post-hoc belief of 20 percent | ✅ | https://arxiv.org/abs/2507.09089 | Submitted 12 Jul 2025; v2 25 Jul 2025 | Published evaluation |
| The same study reports economists predicting a 39 percent reduction and ML experts 38 percent | ✅ | https://arxiv.org/abs/2507.09089 | 12 Jul 2025 | Published evaluation |
| SWE-bench comprises 2,294 issues from 12 Python repositories, and at publication the best model resolved 1.96 percent | ✅ | https://arxiv.org/abs/2310.06770 | 10 Oct 2023; v3 11 Nov 2024 | Published evaluation |
| The SWE-bench Verified leaderboard's top entries report roughly 79 percent resolved on its 500-instance subset | ✅ | https://www.swebench.com/ | Retrieved 9 Dec 2026 | Published evaluation |
| DORA's 2025 report frames AI as "an amplifier, magnifying an organization's existing strengths and weaknesses" | ✅ | https://dora.dev/dora-report-2025/ | 2025 | Published evaluation |
| Google's large-scale changes are "almost always generated using automated tooling"; a change needing more than 500 edits is usually better done with change-generation tools; reviewing large commits is "tedious, onerous, and even error prone" | ✅ | https://abseil.io/resources/swe-book/html/ch22.html | Book published 2020; page retrieved 9 Dec 2026 | Documented practice |
| "Haunted graveyards" are systems too ancient or complex to change, and thorough testing is the counter | ✅ | https://abseil.io/resources/swe-book/html/ch22.html | 2020 | Documented practice |
| A seam is "a place where you can alter behavior in your program without editing in that place" (Feathers), and introducing seams into a well-worn legacy system can take months | ✅ | https://martinfowler.com/bliki/LegacySeam.html | 4 Jan 2024 | Documented practice |
| The strangler fig metaphor dates from 2001 and was posted in 2004; replacing a system is hard because "it's hard to figure out the details of existing behavior" | ✅ | https://martinfowler.com/bliki/StranglerFigApplication.html | 22 Aug 2024 (page) | Documented practice |
| Branch by abstraction was named by Paul Hammant, who credits Stacy Curl; Fowler's article is dated 7 January 2014 | ✅ | https://martinfowler.com/bliki/BranchByAbstraction.html | 7 Jan 2014 | Documented practice |
| Differential testing (back-to-back testing) runs the same input through two implementations and treats differences as candidate defects | ⚠ | https://en.wikipedia.org/wiki/Differential_testing | Retrieved 9 Dec 2026 | Reference work (tertiary) |
| Claude Code "understands your entire codebase and can work across multiple files and tools" and handles tasks such as "writing tests for untested code" and "updating dependencies" | ⚠ | https://code.claude.com/docs/en/overview | Retrieved 9 Dec 2026 | Vendor documentation |
| A Claude Code session commonly fails because it "had no way to check its own work", and the recommended remedy is to give it a check to run | ⚠ | https://www.anthropic.com/engineering/claude-code-best-practices | Retrieved 9 Dec 2026 | Vendor documentation |
| Claude Code's guidance distinguishes non-deterministic instructions (the model decides) from deterministic ones (the harness enforces) | ⚠ | https://www.anthropic.com/engineering/claude-code-best-practices | Retrieved 9 Dec 2026 | Vendor documentation |
| GitHub Copilot's agentic mode works through multiple steps and the user "remain[s] responsible for reviewing and approving" | ⚠ | https://docs.github.com/en/copilot/get-started/what-is-github-copilot | Retrieved 9 Dec 2026 | Vendor documentation |
| jscodeshift is "A JavaScript codemod toolkit" | ✅ | https://github.com/facebook/jscodeshift | Retrieved 9 Dec 2026 | Vendor documentation |
| OpenRewrite is "an open-source automated refactoring ecosystem" working on lossless semantic trees via recipes, and claims to reduce effort "from hours or days to minutes" | ✅ (existence and mechanism); ⚠ (the effort claim) | https://docs.openrewrite.org/ | Retrieved 9 Dec 2026 | Vendor documentation |
| Comby matches syntactic structure with general parsers across many languages | ✅ | https://comby.dev/docs/overview | Retrieved 9 Dec 2026 | Vendor documentation |
| Semgrep rules are YAML files with patterns and rule-defined fixes | ✅ | https://semgrep.dev/docs/writing-rules/overview | Retrieved 9 Dec 2026 | Vendor documentation |
| tree-sitter is a parser generator and incremental parsing library producing a concrete syntax tree | ✅ | https://tree-sitter.github.io/tree-sitter/ | Retrieved 9 Dec 2026 | Vendor documentation |
| The Language Server Protocol standardises editor-to-server features including "find all references" | ✅ | https://microsoft.github.io/language-server-protocol/ | Retrieved 9 Dec 2026 | Vendor documentation |
| Models have no training-data prior over a truly private framework, so their behaviour there is inference from local context rather than recall | No mark | None offered | n/a | Inference |
| An LLM rewriting a mechanical pattern across thousands of sites is slower, costlier, and noisier than a deterministic transform | No mark | None offered | n/a | Inference from the properties of sampling and from the tooling evidence above |
| Agents are stronger at breadth tasks with external checks than at semantic judgement without them | No mark | None offered | n/a | Inference, consistent with the METR result and the vendor guidance above |
| The majority convention at call sites is not the framework contract; the contract includes the minority branches | No mark | None offered | n/a | Inference |
| A migration that leaves no artefact describing the old system has destroyed the only record of what it did | No mark | None offered | n/a | Inference |
| A controlled study exists of agents migrating code off an in-house framework | ❌ | Searched; none found | n/a | Absence of evidence |
| Public data exists on how often such migrations fail | ❌ | Searched; none found | n/a | Absence of evidence |
| Cymbal Bank and Ledgerflow are real | ❌ | They are not | n/a | Fictional illustration |

Read the table's marks as a hierarchy of confidence, not as a score. A ✅ next to a vendor's documentation means the vendor said it and the page was opened; it does not mean the claim was independently tested. That distinction is the reason the "Kind" column exists, and it is the distinction most agent-vendor material elides.

---

## 14. What Could Not Be Verified

The list below is the honest counterpart to Section 13. Each entry states what is missing, why it matters, and what would be needed to close it.

**1. There is no controlled study of agents migrating code off an in-house framework.** The published evaluations that exist test agents on issue resolution (SWE-bench and its variants), on repository-level coding tasks, and on developer productivity in mature open-source projects. None of them tests the specific act this guide is about: taking a codebase built on a framework that exists nowhere outside the repository and moving it to another framework without changing behaviour. The closest proxies are issue-resolution benchmarks, and they differ on the dimensions that matter here - the code is public, the framework is public, the oracle is a held-out test suite derived from the accepted patch, and the task is a localised bug fix rather than a systematic transformation of thousands of call sites.

**2. There is no public data on how often such migrations fail.** Failure rates for legacy migrations are not published, for understandable reasons: the failures are commercially sensitive, they are usually described as programme delays rather than as technical failures, and the organisations that experience them have no incentive to publish. The consequence for a reader is that any confident claim about the success rate of agent-driven migration - in either direction - is unsupported. This guide therefore does not make one, and treats the failure modes in Section 11 as mechanisms rather than as frequencies.

**3. SWE-bench measures something narrower than it appears to.** The benchmark's 2,294 instances are real GitHub issues from twelve popular Python repositories ✅, and the leaderboard's top entries report roughly 79 percent resolved on the 500-instance Verified subset ✅. That is a genuine and impressive result on the thing being measured. It is not evidence about migration: the repositories are public, the issues are self-contained, the tests that decide success are written by the maintainers and are part of the task's oracle, and the model's training data almost certainly includes the repository. A private framework inverts every one of those properties.

**4. METR's result is important precisely because it is narrow.** The randomised trial found a 19 percent slowdown on 246 tasks by 16 experienced developers in mature repositories they had five years of experience with ✅. The authors themselves note that "the influence of experimental artifacts cannot be entirely ruled out", and that the finding is about experienced developers on familiar code with a particular toolchain. It is not a measurement of migration, and it would be a mistake to read it as one. Its value here is narrower and still substantial: it is a well-designed study showing that the intuitive direction of the productivity effect is not guaranteed, which is a reason to demand evidence rather than assume it.

**5. DORA's finding is a framing, not a measurement of migration outcomes.** The 2025 report's central claim - that AI acts as "an amplifier, magnifying an organization's existing strengths and weaknesses" ✅ - comes from a survey-based research programme and is correlational. It says nothing specific about migration, and its categories are not the categories of this guide. It is cited here for one purpose: to support the claim that organisational capability, not tool capability, is the dominant variable, which is consistent with this guide's thesis but does not prove it.

**6. Vendor documentation describes capability, not efficacy on your estate.** The Claude Code, Copilot, OpenRewrite, jscodeshift, Comby, Semgrep, tree-sitter, and LSP documentation pages were all opened ✅, and every claim attributed to them in Section 13 is a claim they make about themselves. None of them publishes an evaluation of migrating a private framework, because none of them can: the framework is private. A vendor's benchmark result is evidence about the vendor's benchmark.

**7. A source could not be retrieved, and the quotation is therefore second-hand.** Martin Fowler's bliki entry for the characterisation test returned HTTP 404 during this run, so the Feathers definition used in Section 1.5 and the seam definition used in Section 3.3 are quoted from Fowler's Legacy Seam page (4 January 2024) rather than from *Working Effectively with Legacy Code* (2004) directly. The book itself was not opened. The definitions are consistent across every secondary source consulted, but the exact wording in the book has not been verified in this run, and a reader who needs the precise wording should go to the book.

**8. The DORA report's full text was not opened.** The report is distributed through a download flow; only the public landing page and summary were retrievable. No statistic from the report is quoted beyond the framing sentence, and no number from it should be attributed to this guide.

**9. The cost model in Section 10.5 is arithmetic, not measurement.** It states the shape of the trade-off - fixed cost per rule against variable cost per site - and it deliberately contains no figures, because any figure would be a property of a particular estate. The one number in the section, Google's 500-edit rule of thumb, is a documented practice heuristic from a single organisation ✅, not a measured threshold.

**10. The worked example is fiction, and its numbers are story parameters.** Cymbal Bank and Ledgerflow do not exist. The counts in Section 12 are there to make a mechanism visible, and they are not estimates of anything. A reader who cites them as evidence has misread the section.

---

## 15. The Glossary, the Cross-References and the Closing Summary

### 15.1 The Glossary

**Branch by abstraction.** Introducing an abstraction over a dependency, moving callers onto it, then swapping the implementation underneath without a long-lived branch. Named by Paul Hammant, who credits Stacy Curl; Fowler's article is dated January 2014 ✅.

**Call graph.** The graph of which routine calls which. Distinct from a dependency graph, which records imports rather than invocations, and much harder to compute in the presence of reflection and configuration-driven dispatch (Section 4).

**Characterisation test.** A test that pins what the code actually does, rather than what it should do. Written against the existing system, before it changes; the executable form of the oracle.

**Codemod.** A program that rewrites source mechanically, usually through an AST or a structural pattern. Deterministic, reviewable as a rule, and reusable (Section 6).

**Contract probe.** A characterisation test aimed at the framework rather than the application: one test per convention, asserting that the framework still behaves as recorded.

**Defect register.** The list of behaviours the migration knows to be wrong and has deliberately preserved. The mechanism that keeps repair out of migration (Section 3.4).

**Differential testing.** Running the same input through two implementations and diffing the outputs. Also called back-to-back testing. The verification method that needs no specification, because the old implementation is the specification (Section 7.2).

**Evidence pack.** The set of artefacts and records an examiner asks for: contract, suite, inventory, rules, differential reports, review records, defect register, leave-alone list, rollback rehearsal, approvals (Section 9.2).

**False friend.** A search hit that looks like evidence of a subject and is not - "migration agent" meaning a person, "branch migration" meaning version control. The reason this repository's 207 agent-and-migration files say nothing about agent-driven migration (Section 1.4).

**Golden master.** A recorded output of the system, or a large slice of it, used as the reference for future runs. Coarse, end-to-end, and the cheapest oracle for a batch estate (Section 7.3).

**Haunted graveyard.** Google's term for a system too ancient, obtuse, or complex for anyone to dare change ✅. The condition that makes "leave alone" a legitimate disposition.

**Inventory.** The call-site map with semantics attached: framework API, inferred convention, evidence type, scenario family, test coverage, disposition (Section 4.5).

**Leave-alone list.** The explicit enumeration of what the migration did not touch, with an owner, a reason, and a review date. The scope statement that prevents "everything" from being the implicit scope (Section 8.3).

**Legacy.** In Feathers' sense, code without tests - a statement about the safety of change rather than the age of the code ✅. A twenty-year-old system with a good suite is less legacy than a two-year-old system without one.

**Majority convention.** The usage pattern that most call sites follow. A hypothesis generator, never a specification; the framework's contract includes the exceptions the majority does not exhibit (Sections 2.4 and 12).

**Migration.** The act of changing code so that it runs on a different framework, runtime, or platform while preserving behaviour. Distinct from integration (how systems talk) and from decomposition (how a system is split).

**Oracle.** Any procedure that decides whether an output is correct. For legacy behaviour, the recorded behaviour is the only trustworthy oracle available at the start of a migration (Section 3.2).

**Private framework.** A framework that exists only inside the organisation: no public documentation, no upstream project, no training-data presence. The four varieties, including the private fork, are in Section 2.1.

**Residue.** The set of call sites a rule does not handle. The most valuable list in the migration, because it is the enumerated boundary between mechanics and judgement (Section 6.5).

**Rule.** A deterministic transform plus its fixtures: the reviewable, re-runnable artefact that a codemod embodies. The thing an agent's edits are not.

**Seam.** "A place where you can alter behavior in your program without editing in that place" (Feathers, quoted by Fowler) ✅. The prerequisite for testing a system that calls things you cannot call in a test.

**Strangler fig.** Growing the replacement around the old system, function by function, until the old system can be retired. Fowler's metaphor, from a Queensland vacation in 2001, posted in 2004, page updated 2024 ✅.

### 15.2 The Cross-References

| Guide | Read it for | Relationship to this guide |
|---|---|---|
| [ai_llm/agent_harness_engineering_guide.md](ai_llm/agent_harness_engineering_guide.md) | The harness as engineering: execution, tooling, context, lifecycle, observability, verification, governance | Parent. This guide assumes a harness rather than describing one |
| [ai_llm/agent_scaffolding_guide.md](ai_llm/agent_scaffolding_guide.md) | How to structure a bounded task for an agent | Sibling. Use it to scope the residue work and the test-generation work |
| [ai_llm/coding_agents_research.md](ai_llm/coding_agents_research.md) | The research literature on coding agents | Sibling. The evidence base that Section 13 and Section 14 draw on |
| [ai_llm/ramp_inspect_guide.md](ai_llm/ramp_inspect_guide.md) | A documented agent deployment with real tooling | Sibling. A concrete picture of what supervised agent work looks like |
| [documentation_in_agentic_coding_age.md](documentation_in_agentic_coding_age.md) | Documentation as an input to agents | Sibling. Explains why the absent documentation of a private framework is the central fact of this guide |
| [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) | Integration styles, enterprise integration patterns, middleware, and Section 7's modernisation patterns | Parent for the integration question. This guide is about changing code, not routing around it |
| [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) | Decomposition, and the repository's existing treatment of characterisation testing | Parent for the technique. This guide extends it from migrated logic to the framework contract |
| [deterministic_engineering_guide.md](deterministic_engineering_guide.md) | Removing non-determinism from harnesses and tests | Dependency of Section 7's verification stack |
| [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) | Simulation-based testing where dependencies cannot be made deterministic | Dependency for estates whose externals cannot be stubbed |

### 15.3 The Closing Summary

The argument fits in four sentences.

A private framework has no prior, so the agent's recall advantage inverts into an inference risk: it will read the code, summarise the majority, and be fluent and wrong about the exceptions. The correction is not a better model or a better prompt; it is an oracle, and the only oracle available before the change is the recorded behaviour of the old system, which means a characterisation suite is the precondition for starting rather than a deliverable of finishing. Because the mechanical bulk of a migration is expressible as rules, the work should be done by deterministic transforms - with the agent reserved for discovery, mapping, and the residue that resists a rule - so that a failure is attributable and the change is auditable. And because the migration destroys the system it documents, the contract, the suite, the inventory, and the leave-alone list are not paperwork; they are the only surviving record of what the old system did, and the only thing that makes the next migration possible.

---

## 16. The Closing Line

The temptation, at the end of a guide like this, is to reach for a claim about the technology - that agents are or are not ready, that migrations will or will not get easier. The evidence does not support either claim, and the guide has been careful not to make it. What the evidence does support is narrower and more useful: the tool is improving quickly, the evaluations that exist measure something other than this, and the binding constraint in a private-framework migration was never the tool's intelligence. It was whether anybody had written down what the old system did before they changed it.

Every failure in Section 11, and the one in Section 12, comes back to that. Every countermeasure comes back to the same four moves: pin the behaviour, enumerate the exceptions, make the mechanical part deterministic, verify against the record. A team that does those four things can use any tool it likes, including a very ordinary one, and a team that does none of them will fail with the best model available - and will not know it until the reconciliation.

**An agent migrating code built on a private framework is not applying knowledge but applying search, and the binding constraint is not the model but the oracle - the only reliable record of what the legacy system does is the behaviour you captured before you changed it.**
