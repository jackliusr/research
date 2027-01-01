# The AI Software Factory: A Metaphor, Its Evidence, and the Review Gate That Decides It

*Applying a manufacturing metaphor to a design activity — what the phrase claims, what the evidence actually shows, and what the honest production system looks like*

> **Author:** Jack Liu Shurui, Solution Architect at Cymbal Bank, Singapore
> **Context:** Technology Research — AI-Assisted Software Delivery (the production system: the claim, the evidence, the pipeline, the metrics, the constraints)
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Primary sources:** METR, "Measuring the Effect of Early-2025 AI on Experienced Open-Source Developer Productivity", 10 July 2025, and arXiv:2507.09089 (submitted 12 July 2025, revised 25 July 2025); METR, "We are Changing our Developer Productivity Experiment Design", 24 February 2026 (Becker, Rush, Cunningham, Rein, Mahamud); GitHub Blog, "Research: quantifying GitHub Copilot's impact on developer productivity and happiness", 2022; DORA, *Accelerate State of DevOps Report 2024* and *State of AI-assisted Software Development 2025*; Google Cloud / DORA, "ROI of AI-assisted Software Development" landing page (retrieved 1 January 2027); swebench.com (updated 1 September 2026, retrieved 1 January 2027); Scale AI, SWE-bench Pro public leaderboard page (retrieved 1 January 2027); Jack W. Reeves, "What Is Software Design?", *C++ Journal*, 1992 (Wayback capture, 12 November 2020); Wikipedia, "Software factory" (March 2022 inline-citation banner; retrieved 1 January 2027); Wikipedia, "NATO Software Engineering Conferences" (retrieved 1 January 2027); factory.ai homepage (retrieved 1 January 2027); Veracode, *2025 GenAI Code Security Report*, October 2025 update (landing page); Wikipedia, "Slopsquatting" (retrieved 1 January 2027); DORA, "DORA's software delivery performance metrics" (last updated 5 January 2026); Wikipedia, "Vibe coding" (retrieved 1 January 2027); and this repository's own [lit-review-software-factory.md](lit-review-software-factory.md), a ranked bibliography of 15 sources committed 1 January 2027 (cited only for its bibliography and its own stated conclusions).
> **Last Updated:** January 2027

**Table of Contents**

1. [Overview: The Gap, the Boundary and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [Three Senses and the Lineage of the Metaphor](#2-three-senses-and-the-lineage-of-the-metaphor)
3. [What the Factory Metaphor Claims](#3-what-the-factory-metaphor-claims)
4. [The Evidence: How Much Faster Is It, Really?](#4-the-evidence-how-much-faster-is-it-really)
5. [What Actually Gets Automated, and What Moves the Bottleneck](#5-what-actually-gets-automated-and-what-moves-the-bottleneck)
6. [The Spec Becomes the Artefact](#6-the-spec-becomes-the-artefact)
7. [The Pipeline, Stage by Stage](#7-the-pipeline-stage-by-stage)
8. [Metrics That Survive Contact](#8-metrics-that-survive-contact)
9. [Security and the Attack Surface](#9-security-and-the-attack-surface)
10. [The Bank's Constraints](#10-the-banks-constraints)
11. [The Economics](#11-the-economics)
12. [The Organisation That Implements a Factory](#12-the-organisation-that-implements-a-factory)
13. [The Tool and Vendor Landscape, in One Section](#13-the-tool-and-vendor-landscape-in-one-section)
14. [The Failure Modes](#14-the-failure-modes)
15. [The Case Against, and the Case For It](#15-the-case-against-and-the-case-for-it)
16. [A Cymbal Bank Worked Example](#16-a-cymbal-bank-worked-example)
17. [The Claims Audit, the Glossary and the Close](#17-the-claims-audit-the-glossary-and-the-close)

---

## 1. Overview: The Gap, the Boundary and the Thesis

In January 2027 this repository contains **no guide** that owns the software-production sense of "software factory". A case-insensitive search across the markdown corpus returns two files: this one and [lit-review-software-factory.md](lit-review-software-factory.md) (23 hits), a 63-line ranked bibliography of the recent preprint literature committed on 1 January 2027 — a *survey of papers*, not a guide to the production system. Ten files use the neighbouring phrase "AI factory" — [ai_factory_build_guide.md](ai_factory_build_guide.md) alone has 22 hits — and every one of them means the platform or the physical sense. No guide owns the production system itself. This guide is that file.

The chronology is worth printing because it dates the subject precisely: the neighbouring literature review landed at 14:14 UTC on 1 January 2027 and this guide was written in the same pass, so the repository's coverage of the phrase went from zero files to two in a single day. The review is a genuinely useful complement — it is the pointer to a body of 2026 preprints (Amdahl's-law framing of the coding-versus-SDLC gap, review-agent benchmarks, factory-harness boundary criteria) that this guide does not attempt to survey paper by paper. Read it for the bibliography; read this for the evidence, the pipeline, the metrics and the constraints. Its own closing judgement is compatible with this guide's thesis: "There is not yet a controlled study showing that an AI software factory improves delivered, validated software relative to strong agentic coding without a factory."

### 1.1 The boundary, stated before the argument

Three senses of "factory" are now in circulation and they must not be conflated. **This guide is about the third.**

- **[ai_factory_build_guide.md](ai_factory_build_guide.md)** owns the physical AI factory and the platform sense of the phrase. Its Section 1 is a "Two-Sense Decoder": sense (a), the internal governed GenAI platform; sense (b), the physical GPU data-centre build. Neither of those is this guide's subject. Where this guide says "factory" and means software production, it is not borrowing sense (a) or sense (b), and a reader who substitutes the platform sense into this text will get the economics wrong by an order of magnitude — the capital item here is people, not accelerators.
- **[lit-review-software-factory.md](lit-review-software-factory.md)** owns the *literature survey* of the term across both eras: a 63-line ranked bibliography of 15 sources, from Bratman and Court (1975) and Cusumano (1989, 2002) through Greenfield and Short (2003) to the 2026 preprint wave (end-to-end data-systems factories, review-agent benchmarks, factory-harness boundary criteria, self-improvement limits). It surveys papers; it does not assess the productivity evidence, the pipeline, the metrics or a bank's constraints. Cross-referenced here, not duplicated.
- **[spec_driven_development_frameworks_guide.md](spec_driven_development_frameworks_guide.md)** owns spec-driven development in the **API-contract sense**: OpenAPI, AsyncAPI, JSON Schema, Protocol Buffers, GraphQL SDL, Avro, TypeSpec, Smithy, Pydantic, contract testing, code generation, schema registries. This guide owns the **agent-era sense**: the spec as the human-reviewable artefact in an agent pipeline — the document a person reads instead of reading the diff. The two senses share a word and almost nothing else; Section 6 states the fence.
- **[ai_llm/coding_agents_research.md](ai_llm/coding_agents_research.md)** owns the coding-agent tool landscape. Products are named here only where the argument needs a name.
- **[ai_llm/agentic_engineering_guide.md](ai_llm/agentic_engineering_guide.md)** and **[ai_llm/agent_harness_engineering_guide.md](ai_llm/agent_harness_engineering_guide.md)** own agent-engineering internals — loops, context management, tool protocols, harness design.
- **[ai_platform_engineering_guide.md](ai_platform_engineering_guide.md)** owns the AI platform; **[sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md)** owns AI in operations.

What remains, and what this guide claims: **the AI software factory as a production system** — the claim, the evidence for and against it, the pipeline it implies, the metrics that survive contact with a real delivery organisation, and the constraints that bound it in a regulated bank.

### 1.2 The thesis

**The "AI software factory" is a manufacturing metaphor applied to a design activity, and most of the error starts with the metaphor.**

A factory's throughput is set by its slowest station, and its quality is set by its inspection. Software does not behave that way. Writing the code was never the binding constraint — understanding the change is — and a large language model removes typing without removing comprehension. It compresses one station and leaves the others intact, and it can be relied on to *increase* the load on the station that was already the constraint.

Three consequences follow, and they are the spine of this guide:

1. **The brightest version of the claim has already been reversed once.** METR's 2025 randomised trial found experienced developers *19% slower* with AI allowed, while believing they were 20% faster. METR's February 2026 update finds a speedup large enough to reverse the sign — and then says, in its own words, that its data is "only very weak evidence for the size of this increase". Anyone citing either number as settled is citing a study that its own authors have qualified.
2. **The honest production system is not an assembly line but a review-and-verification pipeline.** Agents do more of the mechanical work; the human stays at the acceptance gate; the acceptance gate is the load-bearing element, not the automation.
3. **The gain is real only where the review cost is lower than the writing cost.** That is an inequality, not a slogan, and it can be written down: if writing falls by a share `s` of `W` hours and review rises by a factor `r` of `R` hours, the programme pays only while `(r − 1) ≤ s · W / R`. Section 16 derives the break-even. Where review is the expensive activity — which in a regulated bank it usually is — the arithmetic does not close on volume alone.

This guide does not declare a correct option. Section 15 prints the case against this thesis at full strength, including Jack Reeves' 1992 argument that the whole manufacturing frame is a category error, and then prints the counter-case. Both are strong. The reader is expected to hold both.

### 1.3 What is an AI software factory?

*One paragraph.* An AI software factory is a software delivery system in which large language models and agents perform a substantial share of the mechanical work of change — generating code, tests, migrations, boilerplate, dependency files and review commentary — inside a governed harness of repository access, sandboxes, tool permissions, CI, security scanning and human gates, with production acceptance still held by a named human being. Its characteristic artefacts are not just code but the *reviewable* artefacts upstream of code: a written specification, an acceptance test, a change record. Its characteristic economics are a shift from per-seat licence spend to per-token inference spend, and a shift in the constraint from typing to review. Its characteristic failure is not bad code but *unreviewable* code: volume arriving faster than comprehension can absorb it. Its characteristic measure is not lines produced but whether lead time falls and change failure rate does not rise.

---

## 2. Three Senses and the Lineage of the Metaphor

### 2.1 The three senses, side by side

| Sense | What it is | Capital item | Owned by |
|---|---|---|---|
| (a) The AI platform | An internal, governed GenAI platform: models, guardrails, evaluation harnesses, data pipelines | Compute, as a line item | [ai_factory_build_guide.md](ai_factory_build_guide.md) |
| (b) The physical AI factory | A purpose-built training/inference facility: power, cooling, networking, concrete | Accelerators and megawatts | [ai_factory_build_guide.md](ai_factory_build_guide.md) |
| (c) The software-production factory | An agent-assisted delivery system: spec → code → review → test → deploy, with humans at the gate | People and review hours | **this guide** |

The metaphor's age is the first fact that matters. Sense (c) is not new and it is not an AI invention. It is a fifty-seven-year-old term, applied first to this exact activity, and it failed to deliver on its promise before AI existed.

### 2.2 The term's real history

The history below is taken from Wikipedia's "Software factory" article, retrieved 1 January 2027, which carries a maintenance banner flagging that it **"lacks sufficient corresponding inline citations"** (dated March 2022). The dates and attributions are consistent with the cited literature (Cusumano 1989, 1991; Griss 1993) but the article's own sourcing is thin, and a reader who needs the primary record should go to Cusumano, *Factory Concepts and Practices in Software Development*, *Annals of the History of Computing* 13(1), 1991, pp. 3–32.

- **1969 — the first use.** Hitachi adopted the term with its "Hitachi Software Works" in 1969.
- **1975.** System Development Corporation followed.
- **1976–77.** NEC, Toshiba and Fujitsu adopted the same organisational approach.
- **Cusumano's six phases** (mid-1960s to late 1980s): basic organisation and management structure; technology tailoring and standardisation; process mechanisation and support; process refinement and extension; integrated and flexible automation; incremental product/variety improvement.
- **What the Japanese approach actually produced.** Software "primarily used for control systems, nuclear reactors, turbines, etc." The stated objective was quality matched with productivity, and an environment in which design, programming, testing, installation and maintenance could be performed in a unified manner. And then the sentence that should be printed above every modern "software factory" slide: *"The key in improving quality and productivity is the reuse of software."* The dominant organisational traits were **"a determined effort to make operating work routine, simple and repetitive and to standardize work processes."**
- **Europe.** The Eureka Software Factory, funded under the Eureka programme: an architecture and framework for integrated development environments, with components marketed by independent suppliers.
- **North America.** Two variants: the experience-based component factory at NASA's Software Engineering Laboratory at Goddard (measurement-led, continuous improvement), and the "mature software organisation" defined by the Capability Maturity Model (CMM, from the SEI) — "a predictable, reliable, and self-improving software development process," with process and product quality "kept within measurable limits."

**Read that list carefully, because it explains why the metaphor keeps reviving.** Every historical implementation of the software factory depended on two preconditions: a *stable, bounded, repetitive domain* (control systems for reactors and turbines; a product line of applications in one style), and a *reuse library* that turned new features into configuration of existing components. CMM then turned the factory into a process-maturity argument, and the factory model travelled into outsourcing, where repeatable delivery of similar applications for many clients was the actual business model — which is why the article's definition says software factories are "generally involved with outsourced software creation".

Neither precondition holds for a payments platform in a regulated bank. That is not an insult to the metaphor; it is the boundary condition of the metaphor, and it is testable: where the domain is not stable and repetitive, the factory has nothing to standardise.

### 2.3 The 1968–69 conferences: where "software engineering" got its name

The metaphor's sibling is older still. The **NATO Software Engineering Conferences** were held in **1968 at Garmisch, Germany, and 1969 at Rome, Italy**; they produced two reports ("Software Engineering", 1968; "Software Engineering Techniques", 1969) and "played a major role in gaining general acceptance for the term software engineering". The historian Nathan Ensmenger reads them as a reaction to rising tension between operational management and programmers. The Wikipedia article is a **stub that "needs more citations"** (September 2016), so treat the framing as historiography, not as a verified record.

The lineage matters for a concrete reason: the ambition to make software behave like engineering *predates* the factory metaphor, and it already had a critic. Reeves' 1992 essay (Section 3.4) is a reply to exactly this ambition. The 1968 conference asked whether software could be engineering; Reeves answered that if you look at what an engineer actually produces — a design handed to someone else to build — the only artefact in software that qualifies is the source code, and manufacturing was already done by the compiler.

### 2.4 The agent-era revival

The phrase returned in 2025–26 in a specific commercial form. **factory.ai's homepage, retrieved 1 January 2027, says literally "Build your software factory"**, with the sub-line "The building blocks to connect your tools, models, and compute in your software factory." The company sells "AI Coding Agents for the Enterprise", "Model agnostic. Deployed anywhere.", a model router, cloud agents, and two deployment modes (Factory Managed, where the vendor operates the platform; Factory Private, deployed inside the customer's own infrastructure and security boundary). Its customers' logos — NVIDIA, RBC, T-Mobile, Blackstone, Adyen — are on the page, and its case studies are the page's own claims (Section 13).

Note what has changed and what has not. The 1969 version standardised *work processes* and reused *components*. The 2026 version standardises the *prompt-and-harness interface* and reuses *model capability*. What has not changed is the argument being made: that a bounded, repetitive process with reusable parts will produce quality and productivity together. Whether an LLM is closer to a reuse library than a compiler is exactly the question Reeves forces, and Section 15 puts it at full strength.

---

## 3. What the Factory Metaphor Claims

### 3.1 The production properties being borrowed

A factory model imports six properties. Stated as claims about software, they are testable:

| Factory property | The claim as applied to software | Test in a real delivery organisation |
|---|---|---|
| **Standardisation** | Work can be reduced to standard operations and repeatable steps | Does the same class of change follow the same steps twice? |
| **Specialised stations** | Work divides into stations with different skills, each optimising locally | Are there stations, or is one engineer doing all of them interleaved? |
| **Flow** | Work moves through stations; work-in-progress is the enemy | Is WIP bounded, or is it a queue of unmerged branches? |
| **Throughput** | Output is set by the slowest station (the constraint) | Where does work actually wait? Measure queue time, not work time |
| **Defect rate** | Defects are produced at a rate that inspection can measure and reduce | Is the defect rate measurable per station, or only per release? |
| **Inspection** | Quality is achieved by inspecting output at the end of the line | Is review a gate, or a formality on a queue that nobody can clear? |

The last two are where the metaphor does the most damage, because in manufacturing inspection is a *sampling* activity on a *homogeneous* output: you can inspect every hundredth unit because units are identical. Code changes are not identical. Every diff is a unique object requiring individual comprehension, and the marginal cost of inspecting a diff does not fall as volume rises — it rises, because a larger queue of unfamiliar changes is harder to review than a smaller one. A factory can inspect 1% of output; a codebase cannot review 1% of its changes and stay correct.

### 3.2 The pipeline that maps to the stations

The pipeline that the factory metaphor implies, as normally drawn:

`spec → plan → code → review → test → deploy → operate`

Now ask, station by station, what can actually be standardised:

| Station | Standardisable? | Why |
|---|---|---|
| **Spec** | Partly | Templates, acceptance-criteria formats and definition-of-ready checklists standardise the *shape* of a spec. The content is the design decision and does not standardise |
| **Plan** | Partly | Task decomposition for a bounded class of change (a migration, a dependency bump, a test backfill) is genuinely repetitive. Decomposition of a product decision is not |
| **Code** | **Yes — mostly** | This is the station the model compresses. Boilerplate, CRUD layers, adapters, test scaffolding, migration transforms: highly standardisable |
| **Review** | **No** | Review is comprehension of a specific change against a specific codebase. It resists standardisation and it is where the residual risk sits |
| **Test** | Partly | Test *generation* standardises; test *adequacy judgement* (does this suite falsify the change?) does not |
| **Deploy** | Yes | Already automated long before AI, which is the point — the standardisation gains here were captured by CI/CD a decade ago |
| **Operate** | Yes, but out of scope | Owned by [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) |

The shape of that table is the argument. **The station the model compresses most is the one that was already cheapest and most automated-adjacent; the station it cannot touch is the one that was already the constraint.** If the constraint is review, then accelerating code generation is not a throughput gain — it is an increase in the arrival rate at the bottleneck, which (per Little's Law) converts into a longer queue unless the bottleneck's service rate rises.

### 3.3 The constraint question, asked plainly

In a factory, the theory of constraints says: find the slowest station, and any improvement elsewhere is an illusion. Applying that honestly to software delivery before AI:

- The constraint was rarely typing. It was understanding the change, agreeing it, verifying it, and getting it through the gates in a regulated environment.
- The station that limits throughput is usually review-and-verification, not authoring.
- Therefore the only intervention that raises throughput is one that raises the service rate at review — by making the change *easier to comprehend*, not by generating more of it.

This is not an intuition. It is the reason a model that writes code quickly can make a team slower: it raises arrival rate at an unchanged service rate, and the queue absorbs the difference in the form of unmerged branches and pending reviews. Section 7 prices that queue; Section 16 measures it.

### 3.4 Reeves, 1992: the objection in the author's own words

Jack W. Reeves, "What Is Software Design?", *C++ Journal*, 1992. The live page at bleading-edge.com no longer resolves; the text quoted here is from the Wayback Machine capture of 12 November 2020 (`web.archive.org/web/20201112010237/http://www.bleading-edge.com/Publications/C++Journal/Cpjour2.htm`), read during this pass.

The argument's structure is a comparison with hardware engineering. A design effort produces documentation; the documentation goes to a manufacturing team with "completely different skills"; if the design is complete, manufacturing can proceed "all without any further intervention of the designers". Then, on software:

> "the only software documentation that actually seems to satisfy the criteria of an engineering design is the source code listings"

And from that premise, four consequences, each quoted verbatim:

> "programming is not about building software; programming is about designing software"

> "software is cheap to build. It does not qualify as inexpensive; it is so cheap it is almost free. If source code is a software design, then actually building software is done by compilers and linkers."

> "Real software is incredibly expensive to design. This is true because software is incredibly complex and because practically all the steps of a software project are part of the design process."

> "Programming is a design activity — a good software design process recognizes this and does not hesitate to code when coding makes sense."

And the operative conclusion for anyone planning a factory:

> "it is cheaper and simpler to just build the design and test it than to do anything else. We do not care how many builds we do — they cost next to nothing in terms of time and the resources used can be completely reclaimed later if we discard the build."

Note two things that are often lost when this essay is cited as an anti-factory slogan. First, Reeves' target in 1992 was the *software-engineering-as-construction* analogy — the idea that there is a design phase and then a build phase — and he calls testing and debugging "the software equivalent of the design validation and refinement processes of other engineering disciplines". Second, his conclusion is not that code does not matter; it is the reverse: code is the design, so the act of writing it *is* the design act, and a design act cannot be commissioned at industrial scale the way a build can. His own final judgement is deflationary: "Software development is still more a craft than an engineering discipline."

The precise implication for the AI factory: if the source listing is the design, then a machine that produces listings is producing *designs*, not manufactured units — and designs are interrogated, not inspected. That is the category error in one sentence, and it is the strongest single objection in this guide. Section 15 gives it its full weight; the counter-case is that the model also produces *design options* at a rate that no human designer could, and that this changes the economics of exploration in a way Reeves did not consider.

---

## 4. The Evidence: How Much Faster Is It, Really?

This is the centrepiece. Every number below was checked at source during this pass and is dated. The honest summary in advance: **task-level speedups are real, flow-level slowdowns are real, and nobody has solved the measurement problem.** Any deck that quotes one of these studies without the others is quoting a selection.

### 4.1 METR, early 2025: the randomised trial that found a slowdown

Source: METR blog, "Measuring the Effect of Early-2025 AI on Experienced Open-Source Developer Productivity", 10 July 2025; paper arXiv:2507.09089 (submitted 12 July 2025, revised 25 July 2025), Becker, Rush, Barnes, Rein. **Retrieved 1 January 2027. This blog post now opens with the banner: "These results are out of date."** METR states that current results were released in early 2026 and that "these historical results no longer reflect the current impact of AI models on open-source developer productivity."

**Design.** 16 experienced developers from large open-source repositories (averaging 22k+ stars and 1M+ lines of code) they had contributed to for years; the arXiv abstract puts their prior experience on those projects at an average of 5 years. 246 real issues, submitted by the developers themselves from their normal work; each issue randomly assigned to allow or disallow AI. Tasks averaged ~2 hours. Paid **$150/hour**. In the AI-allowed arm, developers used any tool — primarily Cursor Pro with Claude 3.5/3.7 Sonnet, the frontier at the time.

**Result.**

| Quantity | Value |
|---|---|
| Observed effect on completion time | **19% longer** with AI allowed |
| Confidence interval | **+2% to +39%** |
| Developer forecast before the study | **24% faster** |
| Developer belief after experiencing the slowdown | **still ~20% faster** |
| Economist experts' prediction | 39% shorter |
| ML experts' prediction | 38% shorter |

The perception gap is the finding that has aged best: the developers' *experience* of being faster was wrong by roughly 40 percentage points, in a study where their own screens were being recorded.

**What METR says it does not claim.** Table 2 of the post lists claims METR explicitly does not provide evidence for, with clarifications:

| METR does *not* provide evidence that | Their clarification |
|---|---|
| AI systems do not currently speed up many or most software developers | "We do not claim that our developers or repositories represent a majority or plurality of software development work" |
| AI systems do not speed up individuals or groups in domains other than software development | "We only study software development" |
| AI systems in the near future will not speed up developers in our exact setting | "Progress is difficult to predict" |
| There are not ways of using existing AI systems more effectively to achieve positive speedup in our exact setting | "Cursor does not sample many tokens from LLMs, it may not use optimal prompting/scaffolding, and domain/repository-specific training/finetuning/few-shot learning could yield positive speedup" |

METR's own summary of the reconciliation problem is worth quoting because it is the fairest thing written on this question: the RCT measures "PRs from large, high-quality open-source codebases" where success means "human user is satisfied code will pass review - including style, testing, and documentation requirements"; SWE-bench Verified measures "open-source PRs with author-written tests" scored algorithmically; and anecdotal adoption measures "human user finds code useful (potentially as a throwaway prototype or ~single-use research code)". Those are three different task distributions with three different definitions of success. The study also reports factor analysis over 20 candidate explanations, finding evidence that 5 likely contribute, and rules out several experiment artefacts (treatment compliance, differential dropping of issues, quality of submitted PRs).

### 4.2 METR, February 2026: the reversal, with its own caveats attached

Source: METR, "We are Changing our Developer Productivity Experiment Design", **24 February 2026**, Becker, Rush, Cunningham, Rein, Mahamud. Retrieved 1 January 2027.

**Design.** A second study begun August 2025: **57 developers** (10 from the original study plus 47 newly recruited from a more diverse set of repositories, including smaller, greener, less mature ones), **143 repos**, **800+ tasks**, still randomised task-by-task. Pay was **cut from $150/hr to $50/hr** — a design change METR itself names as a likely source of selection effects.

**Result.**

| Group | Estimated effect | Confidence interval |
|---|---|---|
| Original developers (early 2025 study) | **19% longer** | +2% to +39% |
| Returning developers, late 2025 | **18% speedup** (i.e. −18%) | **−38% to +9%** |
| Newly recruited developers, late 2025 | **4% speedup** (−4%) | **−15% to +9%** |

Both new confidence intervals **include zero**. That is the reversal stated precisely: METR's point estimate moved from +19% slower to −18% faster for returning developers, but the interval spans −38% to +9%, which is not a demonstration of speedup — it is a failure to resolve the sign for the returning cohort. (Note also a small internal inconsistency worth printing: the 2026 post's opening paragraph describes the earlier paper as having found "a 20% slowdown", while the blog and abstract of that paper say 19%. Use 19% and cite the 2025 blog/arXiv; the 2026 post's "20%" is a rounding artefact in a summary line.)

**METR's own caveats, in their words and numbers.** The reasons they give for why "the data from our new experiment gives us an unreliable signal":

1. **Refusal to work without AI.** "An increased share of developers say they would not want to do 50% of their work without AI, even though our study pays them $50/hour to work on tasks of their own choosing." Their conclusion: "our study is thus systematically missing developers who have the most optimistic expectations about AI's value."
2. **Task withholding.** "When surveyed, **30% to 50% of developers** told us that they were choosing not to submit some tasks because they did not want to do them without AI." This means the study is "systematically missing tasks which have high expected uplift from AI."
3. **Task-type substitution.** Some developers said the types of tasks they attempted differed with agentic AI, "leaning on the strengths of AI".
4. **Quality differences.** "Some developers told us the quality of the final work, for a given task, was different between AI-allowed and AI-disallowed conditions".
5. **Non-completion.** Developers were less likely to complete submitted tasks in the AI-disallowed arm; one completed none at all.
6. **Time measurement with concurrent agents.** "Some developers reported it was challenging to report time-spent in completing tasks when they used agentic tools, because they would often work an unrelated task while waiting for the agent to complete its work." The post states plainly that measurements of time-spent are "unreliable for the fraction of developers who use multiple AI agents concurrently."

Their overall verdict: the selection effects make the estimate "likely a lower-bound on the true productivity effects"; the central estimate is "likely a bad proxy for the real productivity impact"; and — the sentence every citation should carry — **"our data is only very weak evidence for the size of this increase."** They also list six replacement research designs: more intensive short experiments with higher pay; observational data (they cite "approximately 4% of GitHub commits are authored by Claude Code" from SemiAnalysis — a third-party claim METR is repeating, not one it measured); questionnaires; fixed-task experiments; evaluations; and developer-level randomisation.

**Why this matters to the factory thesis.** The reversal is real but it is not a vindication of the claim that AI makes software delivery faster. It is a demonstration that the *measurement* has broken down: the more developers adopt agentic tools, the more the counterfactual arm (work without AI) becomes unpopulated. As METR puts it, "as AI capabilities continue to increase and developers' expectations grow as well, these effects will only get more dramatic, further limiting the validity of this study design." A research programme whose control arm is emptying cannot deliver the number the factory argument needs.

### 4.3 GitHub's Copilot experiment, 2022: a clean result, from the vendor

Source: GitHub Blog, "Research: quantifying GitHub Copilot's impact on developer productivity and happiness", 2022, conducted by GitHub Next in partnership with the Microsoft Office of the Chief Economist (Sida Peng, Aadharsh Kannan). Retrieved 1 January 2027.

**Design.** **95 professional developers**, randomised into two groups; the task was to **write an HTTP server in JavaScript**; all participants already knew JavaScript; same instructions; auto-graded for correctness and completeness by a test suite via GitHub Classroom.

**Result.**

| Quantity | Value |
|---|---|
| Copilot group time | 1 hour 11 minutes |
| Control group time | 2 hours 41 minutes |
| Speedup | **55% faster** |
| Significance | **p = 0.0017** |
| 95% confidence interval | **[21%, 89%]** |
| Task completion | **78% vs 70%** |

**Three caveats that belong immediately after those numbers.** (1) It is **vendor-run** — the tool's own vendor, with a co-authoring body inside the same parent company (Microsoft). (2) The task is **greenfield and self-contained**: one file, one language, one hour, no existing codebase, no reviewers, no CI pipeline, no ticket history. That is the *most* favourable possible task for a code model, and it is the opposite end of the distribution from METR's 1M-line repositories. (3) **The widely circulated "55.8%" figure does not appear in the source.** The post says "55% faster"; the interval is [21%, 89%]. Print 55% and note that the decimalised version is a citation-chain artefact — which is a small but instructive example of how benchmark numbers drift once they are quoted (see Section 14.7 and Section 17).

The same post's survey (>2,000 respondents, ~60% professional developers) reports 60–75% feeling more fulfilled or less frustrated, 73% reporting they stay in flow, 87% reporting preserved mental effort on repetitive tasks — all self-reported. GitHub explicitly states it selected measures using the **SPACE** framework (Section 8.2).

### 4.4 DORA 2024 and 2025: the flow-level finding

Source: DORA, *Accelerate State of DevOps Report 2024*, landing page and report (retrieved 1 January 2027); DORA, *State of AI-assisted Software Development 2025* (retrieved 1 January 2027).

**2024, verbatim from the report page:** "AI adoption significantly increases individual productivity, flow, and job satisfaction. However, it also negatively impacts software delivery stability and throughput, reminding teams that fundamentals like small batch sizes and robust testing remain crucial."

That single sentence is the most inconvenient fact in this guide for both sides. Individual productivity and satisfaction go *up*; delivery stability and throughput go *down*. The 2024 report's AI preview (updated 30 August 2024) adds the trust datum: **"only 24% of respondents saying that they trust AI-generated code 'a lot' or 'a great deal'"**, and notes that roughly half of respondents reported not interacting with AI as an automated part of their toolchain.

The same 2024 report makes a closely related finding about internal developer platforms: platform engineering improves individual productivity, team performance and organisational performance, "however, it can also lead to decreased change stability and throughput". The pattern is consistent, and it is not about AI specifically — it is about what happens when you reduce the friction of *producing* changes without reducing the friction of *integrating* them.

**2025, the thesis in their words:** AI's primary role is "an amplifier, magnifying an organization's existing strengths and weaknesses", and "the greatest returns on AI investment come not from the tools themselves, but from a strategic focus on the underlying organizational system." A companion "DORA AI Capabilities Model" is published alongside.

**Read the sponsor list before quoting the finding.** The 2025 report is presented by Google Cloud, with IT Revolution as premier research partner and **GitHub and GitLab among the research partners**, plus SkillBench and Workhelix. The 2024 report lists gold sponsors including Datadog, Deloitte and others. DORA is not a vendor marketing document — it is the longest-running, most-cited programme in this field, and its 2024 finding is *unflattering* to the vendors who sponsor it, which is some evidence of independence. But "Google Cloud presents a report in which GitHub and GitLab are research partners" is a conflict-of-interest fact, and a claims audit (Section 17) records it rather than hiding it. Note also the asymmetry that the same sentence is used in two directions: adopters cite "AI raises individual productivity"; sceptics cite "negatively impacts stability and throughput". DORA's own 2025 answer — the amplifier — is the one that accounts for both.

### 4.5 SWE-bench Verified and SWE-bench Pro: what the benchmarks do and do not measure

**SWE-bench Verified.** Source: swebench.com, page **updated 1 September 2026**, retrieved 1 January 2027. SWE-bench Verified is **500 human-validated tasks**, created in August 2024 with OpenAI (SWE-bench Lite, March 2024; SWE-agent, March 2024, at 12.47%). Top of the board on that date: **81.20% (MiniMax-M2.5 with the Lingxi harness)**, then Claude 4.5 Sonnet 79.40, Claude 4.5 Opus at 79.20 (two different harnesses). **The entries are (model, agent harness) pairs, not models** — a score is a property of a combination, and a leaderboard ranking by model name alone misrepresents what was measured. The harness matters enough that reading a score without the harness column is reading half a number.

**SWE-bench Pro.** Source: Scale AI's public leaderboard page for SWE-bench Pro, retrieved 1 January 2027. **1,865 tasks across 41 repositories**: public 731, private 276 (18 proprietary codebases from startup partners), held-out 858. Built explicitly against four failures of earlier benchmarks — data contamination, limited task diversity, oversimplified problems, and irreproducible testing — with strong copyleft (GPL) licences used as a contamination deterrent, and human-in-the-loop checkpoints for environment construction, issue augmentation and test verification. Gold patches average **107.4 lines across 4.1 files**; difficulty degrades as solution size grows, which the page states and charts.

**The discrepancy, printed as found.** The page's own prose still says: "top models score around 23% on the SWE-Bench Pro public set, compared to 70%+ on SWE-Bench Verified", and the results section names GPT-5 at 23.3% and Claude Opus 4.1 at 23.1%. **The live leaderboard on the same page shows 61.50 (Muse Spark 1.1), then gpt-5.4 at 59.10, Muse Spark at 55.00, claude-opus-4-6 (thinking) at 51.90.** The prose is stale relative to the table, by a factor of roughly 2.6. This is a live, dated example of benchmark-claim drift, and it cuts both ways: the marketing narrative ("frontier models get ~23% on realistic tasks") is now wrong in the *pessimistic* direction, while a reader who quotes the prose gets a number a year out of date. Either way, a guide that cited "23%" as the state of the art in January 2027 would be quoting a page against its own leaderboard.

The deeper point about both benchmarks stands regardless of the score: they measure **resolve rate on curated tasks with author-written or human-verified tests**, where success means "new fail-to-pass tests pass and no pass-to-pass test breaks". They do not measure whether a human accepts the change, whether it meets a design intent, whether it survives a regulator's audit, or what it cost in review hours. Section 14.7 returns to this.

### 4.6 The honest reading

Four findings survive contact with all of the above:

1. **Task-level speedups are real and well-attributed.** On a self-contained greenfield task with a test suite (GitHub, 55%, CI 21–89%) and on self-reported productivity (METR's Feb 2026 returning-cohort point estimate of −18%), the direction of the effect for a *single task* is plausibly positive and the magnitude is large.
2. **Flow-level slowdowns are real and well-attributed.** DORA 2024 reports that AI adoption "negatively impacts software delivery stability and throughput" across a large industry sample, on the two measures that matter to a delivery organisation.
3. **The best randomised evidence has a sign that has moved once and a control arm that is emptying.** METR's 19%-slowdown result and its 18%-speedup result have overlapping-vintage methods and both carry intervals that, in the second case, cross zero.
4. **There is a measurement problem nobody has solved.** METR's own conclusion — "our data is only very weak evidence" — plus its six replacement designs, is the current state of the art. Anyone who tells you the productivity question is settled is not reading the authors.

The literature survey in [lit-review-software-factory.md](lit-review-software-factory.md) reaches the same wall from the other direction: it reports a data-systems factory team's own diagnosis that "AI-assisted coding tools deliver significant acceleration of coding, but only limited impact across the end-to-end software development lifecycle (SDLC) — an Amdahl's law effect!", and closes that "there is not yet a controlled study showing that an AI software factory improves delivered, validated software relative to strong agentic coding without a factory". Two independent passes over different evidence — this guide over the controlled studies and the industry surveys, that review over the 2026 preprint wave — land on the same sentence: the coding station is not the constraint, and nobody has yet shown the rest of the line moved.

A guide that stops at "it depends" is useless. So the operational restatement is: *the effect of AI on a *delivery organisation's* throughput is not determined by the model's capability, because the binding constraints are review, integration, testing and the change-management gate — and the model has not moved any of those.*

---

## 5. What Actually Gets Automated, and What Moves the Bottleneck

### 5.1 The task taxonomy that matters

"Software engineering task" is not one category, and the productivity literature's contradiction is largely a category error in how it aggregates. Four axes matter:

- **Greenfield vs brownfield.** Writing an HTTP server in JavaScript (GitHub, 2022) is greenfield: no existing design to honour, no compatibility constraint, no reviewer with five years of context. METR's 1M-line repositories are the opposite pole. Almost every favourable benchmark and almost every unfavourable RCT sits at opposite ends of this axis, which is why Section 4.1's reconciliation table is the most useful thing METR published.
- **Bug fix vs feature vs migration.** Bug fixes are the best case for an agent: a failing test, a bounded search space, an objective pass condition. Migrations (framework upgrades, language ports, dependency replacements) are the best case for *volume*: highly repetitive, mechanically verifiable, large enough to justify the harness cost. Features are the worst case: the acceptance criterion is a judgement, not a test.
- **Bounded vs open-ended.** A task with a written acceptance test is a different problem from a task with a written paragraph of intent. SWE-bench's tasks are the former; a bank's change request is usually the latter.
- **Local vs systemic.** A change confined to one service with a stable interface is reviewable in an hour. A change that alters a shared contract, a data model or a tenant boundary is reviewable only by someone holding the whole system in their head — and that is the scarce resource in every payments platform.

### 5.2 Writing the code was never the constraint

This claim needs defending rather than asserting, because it sounds like sour grapes. The defence:

**By the time a change reaches code, it has already passed through the expensive stages.** Requirements gathering, design agreement, impact analysis across services, architecture review, data-model and interface negotiation, the security and resilience questions, and the change-approval path. Those consume senior attention; code authorship consumes mid-level attention. The difference in cost per hour is roughly a factor of two or three, and the difference in *scarcity* is larger than that.

**The historical record supports it.** The software-factory programmes of 1969–1991 (Section 2.2) were aimed at the typing problem — reuse libraries, standardised processes, code generation from templates — and the outcome was not a step change in delivery performance. If authoring effort were the binding constraint, fifty years of tooling aimed at authoring — CASE tools, 4GLs, code generation, framework scaffolding, and now code models — would have shown a cumulative effect. What the tooling changed was *what is written* (far more code, and far more of it generated), not the pace at which change is understood and accepted.

**DORA's 2024 result is the empirical form of the claim.** If authorship were the constraint, raising the supply of code per unit time would raise throughput. DORA reports the opposite direction on stability *and* throughput. The most economical explanation is that production was not the constraint.

### 5.3 Where the bottleneck moves when code becomes cheap

The bottleneck does not disappear; it relocates, in a predictable order:

1. **Spec.** If the model can write anything, the binding question becomes: what exactly is wanted, provably? Ambiguity, previously tolerated because the developer would resolve it while typing, is now a filter on throughput.
2. **Review.** Unbounded authoring produces an unbounded review queue. Review capacity is set by senior headcount and does not scale with code supply. This is the new constraint, and it is measurably the constraint (Section 7.6).
3. **Test.** A test that passes is only evidence if it would have failed before the change. Generated tests that pass on both sides of a change add CI time and confidence without adding coverage of the change. The bank's answer — a mutation/falsification requirement on AI-authored tests — is in Section 7.4.
4. **Integration.** Two changes that are individually correct can be jointly broken, and an increased rate of change increases the rate at which independently-correct changes collide: shared contracts, shared fixtures, shared feature flags, shared schemas.
5. **Deployment and operation.** Unchanged by AI, and owned elsewhere — [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md).

The order matters. A programme that invests in station 2 through 5 and not station 1 tends to discover that review queue growth is proportional to authoring growth, and that the only lever left is to lower the review standard — which is the point at which the factory stops being a delivery system and becomes an incident source.

### 5.4 The five-line change fallacy

The strongest argument for the factory is that most changes are small. The fallacy is the inference from *small diff* to *small understanding*.

Take a five-line change in a 1,000,000-line repository. The diff review takes two minutes. The comprehension question — *is this the right place to change, does this function have another caller, does this branch mean what it appears to mean, does this assumption about nullability hold across the call graph, did the agent find the one call site or the five it needed to find* — is not a five-line question, and no amount of diff viewing answers it. A reviewer who reads only the diff is doing exactly what reviewers are instructed *not* to do in a regulated codebase, because the risk is not in the diff, it is in the difference between what the diff does and what the system needs.

The corollary is quantitative and important: **the marginal cost of an *ungrounded* small change can exceed the marginal cost of a well-grounded large one**, because the reviewer must reconstruct context from scratch either way, and reconstructing it for a one-line change in an unfamiliar corner is often more expensive per unit of risk retired than reading a well-explained 200-line one. This is why review cost does not fall with diff size, and why the arithmetic in Section 16 uses *review hours per change* rather than *lines per change*.

### 5.5 The 80/20, stated without the usual enthusiasm

The repeatable, verifiable tail of software work is large and it is real: dependency upgrades and CVE remediation, test backfill, framework and language migrations, XSLT/report-format conversions, boilerplate CRUD and adapter layers, documentation and changelog generation, dead-code removal, log and metric instrumentation, mechanical refactors (rename, extract, move), lint and format remediation, i18n string extraction, schema-to-code generation, and the tedious 20% of every change that is plumbing around the 80%.

**The honest version of the 80/20 claim is this:** the mechanical work is somewhere between a fifth and a half of engineering effort, it is unevenly distributed across teams, and the value of automating it depends entirely on whether the review cost of the automated output is lower than the authorship cost of the same work done by a person. For dependency bumps and test backfill — where verification is objective and cheap — the answer is usually yes. For a change that touches a payment message format or a ledger posting rule, the answer is usually no, because the reviewer must reconstruct the intent either way, and the agent's copy has no better provenance than the engineer's.

That distinction — *objective verification cheap* vs *objective verification expensive* — predicts the outcomes of most factory pilots better than the model's benchmark score does, and it is the single most useful planning heuristic in this guide.

---

## 6. The Spec Becomes the Artefact

### 6.1 The agent-era claim

The industry's answer to the review bottleneck is a specific reframing: **if the code arrives faster than comprehension, change the object of comprehension.** Do not review the diff; review the intent. The spec — a paragraph of prose plus a list of acceptance criteria plus, optionally, an example-driven test — becomes the artefact that a human reads and signs, and the diff becomes secondary evidence.

This is the agent-era sense of "spec-driven development", and it is not the same thing as the API-contract sense.

### 6.2 The fence against the contract-first guide

**[spec_driven_development_frameworks_guide.md](spec_driven_development_frameworks_guide.md)** (1,301 lines, dated August 2026) owns spec-driven development in the **API-contract sense**: OpenAPI, AsyncAPI, JSON Schema, Protocol Buffers, GraphQL SDL, Avro, TypeSpec, Smithy, Pydantic, contract testing, code generation from schemas, and schema registries. That guide's question is *what shape does the interface take, and how do the consumer and provider agree on it and keep agreeing*.

This guide's question is different: *what document does a human read in order to decide whether to accept an AI-authored change, and what makes that document trustworthy?* The artefacts overlap (a JSON Schema may appear in both) and the tooling overlaps (a code generator is a code generator), but the concerns do not: contract-first is about interoperability and versioning across service boundaries, and the agent-era spec is about **human comprehension as a throughput constraint**. A team can do either without the other. This guide does not re-teach contract languages; Section 17 cross-references the owner.

### 6.3 What a reviewable spec contains

In practice, a spec that a reviewer can actually accept a change against has five parts:

1. **Intent** — the problem, in the requester's words, including the business reason.
2. **Acceptance criteria** — falsifiable statements, each of which can be turned into a test that would fail before and pass after.
3. **Interface and data impact** — what changes at the boundary: schema, contract, event, table, report.
4. **Non-functional constraints** — latency budget, idempotency, PII handling, residency, audit requirements. These are the constraints that a code model will silently violate because they are not visible in the surrounding code.
5. **Out of scope** — what must *not* change. This is the one most often omitted and the one that catches the most regressions, because the agent's failure mode is not "cannot implement" but "also improved something adjacent that nobody asked it to touch."

### 6.4 The risks, named honestly

- **Spec-code drift.** Two artefacts, two authors, no compiler that checks them against each other. Drift is not a possibility; it is the default trajectory, and it accelerates when the code is regenerated from the spec and then hand-patched.
- **The spec nobody reads.** A spec written *for* the reviewer, by the authoring agent, at a length the reviewer will not read, is theatre. The measurable failure is a spec whose acceptance criteria are never referenced in the review comments; if no reviewer cites a criterion, the criterion is decorative.
- **Tests as the only spec that is actually enforced.** The one specification a build will genuinely enforce is the test suite: a claim without a test is a comment. This is an argument for specs that *compile down* to tests, and it is an argument against long prose specs as the primary vehicle.
- **The two-sources-of-truth problem.** Once there is a spec and a codebase, every change must be applied to both, and there is no source of truth that a machine enforces unless one of them is generated. Three options exist, each with a named cost: spec-generated code (then the spec is the source of truth and hand edits are drift); code-generated spec (then the spec is a summary and not an intent document); or tests as the enforced artefact (then rationale lives in neither). Teams should pick one explicitly; the failure mode is picking all three implicitly.

### 6.5 When the spec is a liability

There is a real cost to the spec-as-artefact model that the vendor literature does not price: **writing a good spec is as hard as writing the change was.** The spec has to be precise enough to be implementable and brief enough to be reviewable, and the judgement about *what the change should be* is the design decision that Reeves (Section 3.4) locates in the act of coding itself. A team that adopts specs-and-review without noticing that it has moved the hard work upstream may have moved the bottleneck rather than widened it. The empirical test is cheap: if spec-review time per accepted change (in senior hours) exceeds the diff-review time it replaced, the spec has not solved the bottleneck, it has renamed it.

---

## 7. The Pipeline, Stage by Stage

### 7.1 The stages and their gates

| Stage | Who/what does it | Gate | Failure mode at the gate |
|---|---|---|---|
| **Request** | Named human | Ticket exists, owner named, business reason | Backlog of unattributed wishes |
| **Spec** | Human + agent draft | Acceptance criteria falsifiable; NFRs stated | Spec nobody reads (Section 6.4) |
| **Plan** | Agent | Decomposition checked by a human; files-to-touch enumerated | Hidden scope — the agent's plan omits the impact analysis |
| **Implement** | Agent in sandbox | Builds, lints, unit tests pass | Scope creep beyond the spec |
| **Review** | Human (named, accountable) | Explicit approval against criteria; second pair of eyes for material risk | Rubber-stamp on a queue |
| **Test** | Agent + CI | New tests fail without the change; coverage of the change | Tests that pass both ways — no evidence |
| **Merge** | Engineer / pipeline | Required checks green; traceability record complete | Merge on a stale branch |
| **Deploy** | Pipeline, human-gated where required | Change record, approvals, rollback plan | Change failure rate rises |
| **Operate** | SRE, owned elsewhere | SLO and error budget | Owned by [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) |

### 7.2 The harness requirements

An agent that cannot read the repository cannot ground a change; an agent that can write to it without a sandbox is an incident generator. The minimum harness, as most organisations discover after the first incident:

- **Sandboxed execution** — a container with no credentials beyond the task, no network egress by default, an allow-listed package proxy.
- **Repository access, read-scoped** — the agent should read more of the repo than the diff suggests, because that is what grounding means.
- **Scoped write access** — on a branch, never the default branch; write access scoped to the worktree, not the org.
- **Tool permissions** — an explicit allow-list of commands (test runner, linter, formatter, build) with anything requiring network, secrets or production data denied by default and named in an exception record.
- **CI access** — the agent may *run* CI and read results; it may not *change* the CI config, the test filters, the security scanning policy, or the required-check list. This one is non-negotiable and is the most commonly granted exception.
- **Session record** — every prompt, tool call and file edit retained for audit, because in a regulated environment the agent session *is* the evidence for how a change was arrived at (Section 10.3).
- **Cost and rate limits** — per-session token budget, per-team daily budget, and an alarm at 80% of it.

These are harness concerns in the proper sense and are owned in depth by [ai_llm/agent_harness_engineering_guide.md](ai_llm/agent_harness_engineering_guide.md) and [ai_llm/agentic_engineering_guide.md](ai_llm/agentic_engineering_guide.md). What this guide asserts is narrower: **the harness is a control, and in a bank it must be evidenced as one.** A deployment where any engineer can point an autonomous agent at a payments repository with a network-connected container and a personal token is not a factory, it is an unauthorised-change channel that happens to produce commits.

### 7.3 Who approves agent-authored pull requests

The governance question is not "can the agent merge?" — the answer is no, everywhere, always. It is: **what does an approval mean when the approver did not write the code, and how is the approver competent to approve it?**

Three workable models, each with a cost:

1. **The author stays accountable.** The engineer who directed the agent is the author of record; a second engineer reviews. This preserves two-person integrity and costs one extra review per change — which is the real price of the model, and the one that must appear in the Section 16 arithmetic.
2. **Agent PRs are exempt from the author's sign-off but not the reviewer's.** Cheaper, and in a regulated firm it usually fails the four-eyes requirement because "the author" is the machine and the machine has no accountability. Do not use this in a bank.
3. **Tiered review.** Green-tier changes (docs, tests only, dependency patch within the approved allow-list) get one approval; amber (application logic) get an author plus an independent reviewer; red (contract, data model, money movement, auth, keys) get the standard four-eyes plus a second-line escalation. This is the only model that scales, and it requires the tiering to be *enforced by the pipeline*, not by convention, because tiering by convention is tiering by opt-in.

### 7.4 The test-quality gate

The single highest-leverage control in the whole pipeline, and the cheapest:

**A test added by an agent must be demonstrated to fail without the change.** Harnesses can do this mechanically: apply the test to the pre-change commit, expect red; apply to the post-change commit, expect green. If the test is green in both directions it is not evidence, it is padding, and it costs CI time on every future build. The same mechanism is the standard defence against the "AI wrote a test suite that passes and proves nothing" failure (Section 14.4), and it converts the acceptance criterion in the spec into an enforced artefact rather than a hope. Mutation testing is the stronger and more expensive version — inject faults and confirm the suite catches them — and is worth running on the modules the tiering marks as red.

### 7.5 "Agent as junior teammate" vs "agent farm"

Two operating models recur, and they produce different organisations.

- **Agent as junior teammate.** One engineer directs one or two agents on a bounded task; the agent's output goes through the same review path as a junior's would, with the same mentorship loop. Throughput gain is modest; comprehension debt is minimised; the engineer stays able to review what the agent wrote because they watched it be written. This is the model the evidence supports (Sections 4 and 4.4).
- **Agent farm.** A queue of tickets fans out to N parallel agents; PRs land in a review queue; humans triage. Throughput per engineer can look very high; review becomes triage; the person approving no longer holds the context, and the failure mode is a merge queue whose approvals are demonstrably worse evidence of correctness than they were before. Factory.ai's own product language ("Run Droids in parallel. Execute tasks remotely and asynchronously", retrieved 1 January 2027) is the farm model, presented as a virtue. It may be — if the queue is only fed with work whose verification is cheap (the Section 5.5 test).

The diagnostic is simple: **in the farm model, count how long a reviewer spends per PR and how often a reviewer reverses a change after merge.** If per-PR review minutes fall while post-merge reversions rise, the farm has converted review into rubber-stamping and the reported throughput is borrowed against future incident response.

### 7.6 The cost of the review queue, priced

Little's Law, applied to review: `queue time = arrival rate × service time`. If an agent doubles the arrival rate of changes and the review service time per change is unchanged (Section 5.4 argues it is, at best, unchanged), then queue time doubles — and if reviewers respond to a longer queue by spending less time per item, the average service time falls but so does the evidence content of each approval, and the quality loss appears later as a change failure rate (Section 8.1).

The arithmetic that follows is unavoidable: **either review capacity rises, or the arrival rate does not.** There is no third option in which both stay fixed and stability holds. Everything in DORA 2024's "negatively impacts software delivery stability and throughput" points at organisations that tried for the third option.

---

## 8. Metrics That Survive Contact

### 8.1 DORA's metrics — and the fact that the "four keys" are no longer the current model

DORA's own metrics page (dora.dev/guides/dora-metrics, **last updated 5 January 2026**, retrieved 1 January 2027) states that the metrics "have evolved alongside the technology landscape: shifting from the original **four keys** to the current **five-metric model**", and that MTTR has been replaced by **failed deployment recovery time**. The commonly cited four keys — deployment frequency, lead time for changes, change failure rate, time to restore service — are therefore the *previous* generation. The current five:

**Throughput** — change lead time (committed to version control → deployed in production); deployment frequency; failed deployment recovery time.
**Instability** — change fail rate (deployments requiring immediate intervention); deployment rework rate (unplanned deployments triggered by a production incident).

DORA's guidance is explicit that these are best applied per application or service and that blending across teams "can be problematic", and that speed and stability are correlated for most teams rather than traded off. Two properties make them the right frame for this guide: they are outcome measures (they cannot be gamed by producing more code), and they are already instrumented in most banks.

Mapped onto the factory claim, the DORA metrics are the acid test:

| Metric | What the factory claim predicts | What DORA 2024 found |
|---|---|---|
| Change lead time | Falls, because code arrives faster | Throughput negatively affected |
| Deployment frequency | Rises | Throughput negatively affected |
| Change fail rate | Falls or flat, if agents also write tests | **Delivery stability negatively affected** |
| Failed deployment recovery time | Flat — this station was never the constraint | Not the reported problem |
| Deployment rework rate | Flat | Not the reported problem |

The 2024 report also flags the AI preview finding that only **24%** of developers trust AI-generated code "a lot" or "a great deal" (30 August 2024 update). A delivery organisation whose own engineers trust the output at 24% and whose stability metric is falling has all the information it needs.

### 8.2 SPACE, and why the vendor studies reach for it

GitHub's Copilot research explicitly states that it "used the SPACE productivity framework to pick which aspects to investigate", and the blog explains the acronym: Satisfaction and well-being; Performance; Activity; Communication and collaboration; Efficiency and flow. Its paper is Forsgren et al., "The SPACE of Developer Productivity", *ACM Queue*, 2021.

SPACE matters here for two reasons. First, it is the honest acknowledgment that productivity is multidimensional — the GitHub post says so plainly, and reports satisfaction and flow numbers alongside the timed experiment. Second, **it is a warning label when cited selectively**: a vendor citing SPACE's satisfaction dimension while omitting its Performance and Activity dimensions is using a multidimensional framework as a single-dimension argument. DORA's finding is the sharper version of the same point: individuals report more satisfaction, flow and productivity *while* the delivery system's stability falls. Both can be true; only one of them appears in a case study.

### 8.3 The vanity metrics, named

Each of these is easy to measure, easy to move, and tells you nothing about whether the factory works:

- **Lines of code (added, or net).** A generated 800-line file is not more valuable than a 40-line one; in most codebases the reverse is nearer the truth. Any metric that rewards volume of code rewards the failure mode.
- **Pull requests opened / merged.** A count that a loop of agents can raise monotonically. The informative variant is *PRs merged, by tier, with review minutes per PR*.
- **"Acceptance rate" of AI suggestions.** Measures whether developers accept suggestions, not whether the change should have been made. Rising acceptance rate is fully compatible with rising change failure rate.
- **Tokens consumed / cost per seat.** A cost measure, not a value measure. It becomes informative only as the numerator of a cost-per-accepted-change calculation (Section 11).
- **Benchmark scores (SWE-bench, terminal-bench, etc.).** Measure model+harness capability on curated tasks. Section 4.5 and 14.7.
- **Self-reported productivity.** METR's 2025 study is the cleanest demonstration that this instrument is off by roughly 40 percentage points in one direction.

### 8.4 The measures that would actually tell you whether the factory works

If the thesis of this guide is right — the gain is real only where review cost is lower than writing cost, and the bottleneck is comprehension — then the measurement programme should be:

1. **The five DORA metrics, per service, monthly, with a baseline before the pilot.** No exceptions; these are the outcome.
2. **Measured write-hours saved, per accepted change.** Instrumented, not self-reported: session duration of the authoring agent plus the human's directing time, minus the equivalent estimate for the same class of change pre-pilot. This is the numerator of the economics.
3. **Measured review-hours added, per accepted change.** Review comments and review duration from the PR system. This is the denominator, and it is the number nobody instruments and everybody argues about.
4. **The ratio, tracked per change tier.** This is the only number that behaves like a decision rule; Section 16 turns it into a break-even.
5. **Change failure rate by author type** (human-authored vs agent-authored) — the single most informative split available to a bank, and the one most likely to be refused on the grounds that it is unfair to agents.
6. **Post-merge reversion rate and hotfix rate by author type.** The lagging indicator of rubber-stamp review.
7. **Test adequacy**: share of agent-authored tests demonstrated to fail without the change; mutation score on red-tier modules.
8. **Comprehension debt indicators**: onboarding time to first meaningful review comment on the module; share of modules with a single identified owner; the "one-person-away" count — how many modules would become unreviewable if their owner left.
9. **Security**: new critical findings per 1,000 changed lines, by author type; unknown-dependency blocks; SAST/SCA pass rate on agent PRs.
10. **Cost per accepted change**: (licence + inference + enablement amortised) ÷ accepted changes, per quarter.

Numbers 2–5 and 10 are the ones that decide the programme. Numbers 1 and 6 are the ones that tell you whether you are fooling yourself.

---

## 9. Security and the Attack Surface

A factory that writes code at volume writes *defects* at volume, and in a bank the class of defect that matters is the exploitable one. Four distinct mechanisms are at work, and they are usually conflated.

### 9.1 Generated-code quality: the vendor's own finding

Source: Veracode, *2025 GenAI Code Security Report*, **October 2025 update** (landing page retrieved 1 January 2027). Headline: **"AI-generated code introduced risky security flaws in 45% of tests."** Sample: **over 100 large language models**, across **Java, JavaScript, Python and C#**. Second headline finding: **"Larger, newer AI models didn't improve security."** The page adds that "no major language was immune, but one posed the greatest risk" (the language is not named on the landing page).

**Two honest caveats, both of which must accompany the 45%.** First, this is **vendor-published** research by a security-testing vendor whose product line is the remedy, and the **PDF is gated** — the methodology (what a "test" is, how the prompts were written, what counts as a "risky security flaw", whether the sample was drawn to explore the failure space or to estimate population rates) could not be read during this pass. Second, the **unit is a test, not a deployed change**: "45% of tests" is not "45% of production code has a vulnerability", and any deck that swaps the unit is overstating. Treated as a directional finding from an interested party, it is consistent with the rest of the literature and with the non-vendor evidence in Sections 9.2 and 14.3; treated as a population estimate it is unusable without the methodology.

The second finding — newer and larger models did not improve security — is the more strategically important one, because it argues that **capability scaling does not solve this**. If a more capable model does not generate safer code, then no procurement decision in this space buys safety, and the control has to live in the pipeline (SAST/DAST/SCA, dependency allow-lists, human review) rather than in the model choice.

### 9.2 Slopsquatting: the hallucinated dependency

Source: Wikipedia, "Slopsquatting", retrieved 1 January 2027, and the sources it cites (Spracklen et al., arXiv:2406.10279; Vangala, Gehani and Malik, ACM REP '26; Vangala and Malik, arXiv:2610.00425).

The term is a portmanteau of "AI slop" and "typosquatting": registering a non-existent package name that an LLM is known to hallucinate, so that a developer who copy-pastes the install command fetches the attacker's package. **Coined April 2025** by Seth Larson (Python Software Foundation Developer-in-Residence), popularised by Andrew Nesbitt on Mastodon. The origin case is earlier: in 2023 Bar Lanyado noted that LLMs hallucinated a package named `huggingface-cli`; an empty package uploaded under that name received **over 30,000 downloads in three months**.

The numbers that make it a control problem rather than a curiosity:

| Finding | Figure | Source |
|---|---|---|
| LLM-recommended packages that did not exist | **19.7%** | "We Have a Package for You!" (Spracklen et al., May 2025, arXiv:2406.10279) |
| Open-source models vs proprietary/black-box | **21.7% vs 5.2%** | same |
| Worst offenders | CodeLlama 7B and 34B hallucinated in **over a third** of outputs | same |
| Unique hallucinated package names observed | **205,000+** | same |
| Projects that ran in a clean environment from an agent's own dependency list | **only 68.3%** | Vangala, Gehani, Malik, ACM REP '26 |
| Overlap between two agents' dependency lists for the same task | **as little as 7%** | Vangala and Malik follow-up preprint, 30 September 2026 |

The 68.3% finding is the operationally devastating one, and it is not primarily a security finding: agents **omitted packages their own code imported, listed incompatible versions, and listed packages the code never used**. The 7% overlap finding means the dependency list is not a stable artefact of the task — two agents solving the same problem in the same language produce nearly disjoint dependency sets. A bank that treats an agent's dependency list as a *manifest* rather than a *suggestion* has an unreproducible build and an unbounded supply-chain surface.

And the honest status: **as of July 2026 there had not yet been a reported cyberattack using slopsquatting.** The risk is demonstrated in the laboratory and not yet in the wild. That is not a reason to ignore it — the empty `huggingface-cli` package drew 30,000 downloads before anyone weaponised anything — but it is a reason to describe it as a *demonstrated vulnerability class with no confirmed exploitation*, not as an active campaign. The controls are cheap and standard: lock files with hashes, a private registry proxy with an allow-list, manual verification of any new package name, and an automated block on any dependency not in the approved catalogue.

### 9.3 Prompt injection via repository content, specs and tickets

The agent reads the repository — that is what grounding means — and therefore the agent reads content that other people wrote, including content an attacker can influence: issue text, PR comments, documentation, commit messages, test fixtures, data files, dependency READMEs, and the spec itself. An instruction embedded in any of those is indistinguishable to the model from an instruction from its operator. This is the injection surface of an agentic coding tool, and it is larger than the chat-use-case version because **the agent has tools**: shell, file write, git, CI, package install.

The threat shapes, in increasing severity:

- **Exfiltration of context.** A malicious instruction in a README asks the agent to include environment variables, tokens or source excerpts in a comment, a commit message, a log line or an outbound URL.
- **Silent change injection.** A "helpful" instruction in a docstring causes the agent to add an unrelated modification — a backdoor in a test, a weakened assertion, a permissive CORS header, an extra dependency.
- **Instruction persistence.** An instruction written into a file the agent will read on every subsequent run, so that a single injection becomes a lasting behavioural change.
- **Spec and ticket poisoning.** The highest-value target in this guide's pipeline: the *spec* is the artefact humans trust, so an injected instruction that reaches the spec-review stage has already passed through the human gate in an unexamined form.

Mitigations that actually work, in order of value: treat all repository and ticket content as data and never as instruction (delimit and label it in the prompt); no network egress from the sandbox by default; no secrets in the agent's environment; a diff allow-list per task (the agent may only modify files enumerated in the plan, and any out-of-scope write is a blocked build rather than a warning); and — the one that only works in a human gate — a reviewer who knows the spec and reads the diff against it rather than trusting the diff's own summary of itself.

### 9.4 Secrets, permission, and the write-access threat model

- **Secrets in prompts.** A developer pasting a connection string, a customer record, a production query result or a log excerpt into an agent chat has sent it to a third party outside the estate. This is not hypothetical in any bank with an unmonitored desktop tool; it is the most common leak in an adoption wave, and it is prevented by tooling (DLP/egress control on the client, an approved gateway, chat transcripts retained in the corporate tenant) rather than by policy alone.
- **Over-permissioned agents.** The standard failure is an agent carrying a personal developer token — with org-wide read, package write, and often production-adjacent secret access — because it was the fastest way to make the demo work. The threat model to write down: an agent is an *untrusted* workload with *trusted-looking* credentials, subject to prompt injection (9.3) and to hallucinated dependencies (9.2); it must therefore get least-privilege credentials issued per session, scoped to the task, with no persistent secret in its environment or its memory, and it must be attributable in the audit log.
- **Write access is the whole question.** An agent that can read is a risk to confidentiality; an agent that can write, install, push and sign is a risk to integrity. The tiering question (Section 7.3) is really a *write-permission* question: which repositories may an agent write to unattended, which require an author of record, and which are human-only (release pipelines, key material, IAM policy, payments configuration, database migration scripts, CI configuration).

### 9.5 The bank's gates, and where the AI-specific controls attach

The existing control set does not need to be reinvented; it needs to be *evaluated against a new arrival profile*. A payments domain in a regulated bank typically already runs:

| Gate | What it catches | What the AI change adds |
|---|---|---|
| **SCA / dependency scanning** | Known-vulnerable versions | The hallucinated-dependency class (9.2); needs an allow-list/private-proxy rule, not just a CVE database |
| **SAST** | Injection, XSS, weak crypto, hardcoded secrets | Triage volume rises; rules tuned for human style may under-detect a generator's stylistic patterns |
| **DAST** | Runtime behaviour of the deployed service | Unchanged — still the only check on behaviour, still post-build |
| **Secret scanning** | Committed credentials | Agent sessions leaking secrets into commits, comments and logs |
| **Licence/provenance** | Copyleft contamination | Generated code that reproduces training-data code; a licensing question nobody can currently answer with confidence |
| **Branch protection, required checks** | Unreviewed merges | The agent must not be able to edit the required-check list — Section 7.2 |
| **Four-eyes approval, change record** | Unauthorised change | The accountable human, named, on every production change (Section 10) |

The most common failure of an AI pilot in a bank is not a security breach. It is a pilot that bypassed these gates because the tool sat outside the pipeline — a local IDE agent, a personal token, a commit pushed directly — and was therefore unauditable exactly during the period of greatest learning. Section 16's go/no-go rule set makes gate compliance a stop condition for a reason.

---

## 10. The Bank's Constraints

This section states consequences, not teaching; the instruments are owned elsewhere. Three guides are cited rather than paraphrased: **[../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md)** for the model-risk programme, **[../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md)** for the MAS rules of the house (including FEAT), and **[../banking/ai_risk_governance_control_functions_guide.md](../banking/ai_risk_governance_control_functions_guide.md)** for what a control function does when it is itself the AI user.

### 10.1 The regulated environment collides with the factory at four points

**Change management and separation of duties.** A factory optimises for short cycle time. A bank's change management optimises for traceable authorisation. These conflict structurally: the shortest cycle time is achieved by removing approvals, and the approvals are the control. In practice this means the factory can compress everything *upstream* of the change record (spec, code, tests) but cannot compress the change record itself. The pilot design consequence: **do not put the change-management gate on the critical path of the pilot's measurement.** If the pilot's lead-time metric includes the CAB, the pilot measures the bank, not the tool.

**Four-eyes and the author question.** Section 7.3's model 1 (the directing engineer is the author of record, a second engineer reviews) is the only one that satisfies both separation of duties and accountability, because a machine cannot be the author of record in any control that requires a person to be accountable for a decision. The uncomfortable consequence is that **agent-authored changes cannot get cheaper in the gate** — the four-eyes requirement is one of the constraints the factory does not move, and it is priced into Section 16's review-hours term.

**Audit trail and traceability.** In a regulated firm, the question asked after an incident is not "what changed" but "who decided this should change, on what basis, and who approved it". An agent session that is not recorded breaks the chain: the diff exists, the test passes, and the reasoning is gone. The minimum acceptable record is: the ticket, the spec version reviewed, the agent session transcript (prompts, tool calls, files touched, model and version), the CI and security-scan results, the reviewer's identity and comment, and the approval. This is also the cost driver that most pilots omit from the business case: **retaining and indexing agent sessions is an engineering-line item**, and it grows with adoption.

**Data residency and confidentiality.** A prompt leaves the estate unless the gateway is inside it. Three distinct exposures: the code itself (proprietary), the ticket text (may contain customer data), and the surrounding context the agent retrieved (logs, fixtures, config). For a Singapore-incorporated bank processing payments, the question is where inference happens and under which jurisdiction, and whether the *session* is retained by the provider — and the answer differs per vendor and per deployment mode, which is why "Factory Private: deploy Factory within your own infrastructure and security boundary" (factory.ai, retrieved 1 January 2027) is a procurement argument rather than a feature. Note what the vendor's own customer quote concedes about why this matters to a vendor of models as well: NVIDIA's post-training lead says "We used Factory to improve Nemotron 3 Ultra's capabilities while keeping our code, models, and other critical IP within our own infrastructure."

### 10.2 Model risk: what actually applies — checked, not assumed

This was flagged in the brief as a thing to verify rather than assert, and the repository's own guide resolves it more precisely than the brief anticipated. From [../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md), Section 9.1:

- **On 17 April 2026 the Board of Governors, with the OCC and the FDIC, issued SR 26-2, *Revised Guidance on Model Risk Management*, superseding SR 11-7 (4 April 2011) and SR 21-8 (9 April 2021).**
- SR 26-2's **footnote 3**, quoted in full in that guide, reads: "Generative AI and agentic AI models are novel and rapidly evolving. As such, they are not within the scope of this guidance. Nonetheless, a banking organization's risk management and governance practices should guide the determination of appropriate governance and controls for any tools, processes, or systems not covered in this document. However, the principles described in this guidance apply to traditional statistical and quantitative models and non-generative, non-agentic AI models."

So the honest answer to "is the coding model a model under SR 11-7?" is that the question has moved. **SR 11-7 is superseded, and its successor expressly excludes generative and agentic AI from its scope — while instructing the firm to determine its own governance and controls for what is excluded.** The practical consequences for an AI software factory:

1. **A coding assistant is not automatically in MRM scope**, and a team that says "we validated it under the model risk programme" is describing a programme that excludes it.
2. **Out of scope is not out of governance.** The second sentence of the footnote is an instruction to the firm, and it lands on whatever use-case approval process exists — which, absent a documented method, is whatever the approval workflow happens to do on the day.
3. **The classification decision is now load-bearing.** "Is this generative or agentic?" is the sorting question for the inventory team, and the model-risk guide calls it "the most important classification decision in the programme". A code agent that is used to *generate* code is generative; a tool that *retrieves and reranks* is not. This guide makes no claim beyond that.
4. **The firm's own discipline still applies to the model provider.** The model-risk guide's Section 9.5 makes the point that a hosted foundation model breaks three assumptions of vendor-model management at once: the conceptual soundness is not disclosable, the version changes without the firm's consent, and the performance envelope changes with the version. That applies here: the coding model behind an API name can change between quarters, so any acceptance result from a pilot has a shelf life.

**MAS.** [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) carries **FEAT** (Fairness, Ethics, Accountability, Transparency — the Principles to Promote FEAT in the Use of AI and Data Analytics, published by MAS on 12 November 2018, as a *voluntary-but-authoritative* guideline) and records that a **13 November 2025 consultation proposed Guidelines on AI Risk Management (AIRM)** to apply to all FIs and complement FEAT and the national Model AI Governance Framework for Generative AI (2024), with AIRM status *proposed at the time of writing*. Both the FEAT date and the AIRM status are flagged in that guide as unverified at source (⚠) — this guide repeats the flag rather than resolving it. **No MAS document was read for this guide**, so no MAS position on coding agents is attributed. What can be said with confidence is structural: FEAT's **Accountability** principle and TRMG's expectation of defined responsibility are the MAS-side analogue of the change-approval requirement — a named human accountable for an outcome — and an agent that writes production code has no accountability to offer.

### 10.3 The requirement that a human be accountable

This is the constraint the factory cannot optimise away, and it is worth stating as an operational rule rather than a principle:

> Every production change has exactly one named human accountable for it, that human has read the spec and the diff, and that human can be named in an incident review six months later.

Everything else in this guide's pipeline is negotiable. That sentence is not. It is also the design constraint that forces model 1 in Section 7.3 and the four-eyes term in Section 16 — and the reason the honest description of the system is "a review-and-verification pipeline with more mechanical work delegated", never "autonomous delivery".

### 10.4 Procurement and the estate

Three procurement facts that shape the programme:

- **Licensing is per-seat and per-token at once**, so the cost model is hybrid: seats for identity, audit and IDE integration; inference metered by consumption (Section 11).
- **Deployment mode determines the control story** — managed (vendor hosts; data leaves the estate; the vendor holds the audit log) versus private (customer hosts; the estate holds the log; the customer owns the upgrade burden). A bank generally needs the private mode for code, which is a real cost: version currency, patch cadence, model access.
- **Egress and identity are the gating items**, not model quality. The reason a bank pilot stalls at month four is usually that the tool needs a service account, an egress exception and a DLP decision, and not that the model is not good enough.

---

## 11. The Economics

### 11.1 What changed in the pricing model

Historically, an engineering tool was licensed per seat, and the licence was a rounding error beside the salary. Agentic coding tools are **hybrid**: a seat fee for identity, IDE integration and audit, plus **metered inference** proportional to usage. Three consequences:

1. **Cost scales with adoption, not with headcount.** A heavy user of an agent runs up a bill a light user does not, and the variance is large enough that finance notices. Factory.ai's router pitch — "72% median inference cost savings for Router users in their first week" (Adyen, **vendor claim**, retrieved 1 January 2027) — is a claim about this variance, which is real.
2. **Cost scales with the *review* workload too, if review is assisted.** Assistive review costs tokens per PR; at a queue of hundreds of PRs a week that is a line item, not a rounding.
3. **The unit economics become measurable per change**, which is the one genuine management gain: you can compute `(licence + inference + enablement) ÷ accepted changes`. Most organisations do not, which is why the ROI debate is unresolvable from published material (11.5).

### 11.2 Cost per feature, and why the naive version misleads

The naive calculation: licence cost ÷ features shipped. It misleads because it ignores the term that decides the outcome — the change in review hours (Section 16.3). The correct frame is the marginal one:

```
net hours per accepted change  =  (saved authoring hours)  −  (added review hours)
net currency value             =  net hours × loaded hourly cost
net programme value per year   =  net currency value × accepted changes per year
                                  − (licences + inference + enablement headcount)
```

Two properties of this expression matter, and both are counter-intuitive:

- **The first term is bounded by the authoring share of effort.** Even total elimination of typing cannot save more than the typing term, which in an experienced team is a minority of effort (Section 5.2). METR's own framing makes the point: their developers averaged 5 years on their projects and worked in 1M-line repositories — the typing term there is as small as it ever gets.
- **The second term is unbounded in the wrong direction.** Review hours per change can rise more than proportionally, because a reviewer of machine-generated code has to reconstruct intent from a diff whose author cannot be asked a question (Section 5.4).

### 11.3 Throughput up and cost up: the honest statement

Both the licence line and the inference line rise with adoption. The productivity literature is not unanimous on the benefit; the billing literature is unanimous on the cost. A programme that reports "engineers ship 20% more" without reporting the inference bill, the review-hours delta and the enablement headcount has reported a numerator and hidden two denominators. The bank's finance function will find them in quarter two; better that the programme finds them in quarter one.

### 11.4 The benchmark-to-P&L gap

The gap between a benchmark score and a P&L effect has four multiplicative discount factors, each of which a pilot can measure:

| Step | Discount | Typical size |
|---|---|---|
| Benchmark score → task speedup for a real developer | Capability ≠ realised speedup; harness, context, elicitation | Large and contested (Section 4) |
| Task speedup → team throughput | Constraint moves to review, integration, test | Could be negative (DORA 2024) |
| Team throughput → accepted changes | Gate time, environment, queue | Organisation-specific |
| Accepted changes → currency value | Is the extra change worth shipping, or is it rework? | Unmeasured |

Multiplying four numbers, each below one, produces a result that surprises people who quoted the first number. This is why Section 16 uses measured hours rather than benchmark percentages as its inputs.

### 11.5 Which published ROI figures are vendor-commissioned — the audit

This was checked at source during this pass, because the honest statement is that most published ROI figures in this field are produced by parties with a commercial interest, and a guide that repeats them without labels is doing marketing.

| Source | Interest | Status |
|---|---|---|
| **factory.ai case studies** (Blackstone "3x faster"; Comarch "10,000 person-days in 45 days"; Wipro "15 minutes for a 2–3 day fix"; Adyen "72% median inference cost savings"; NVIDIA "+27% on Terminal-Bench 2.0") | The vendor, about its own product, on its own homepage, quoting its own customers | **Vendor self-report.** No methodology, no control group, no denominator, no baseline definition on the page. Retrieved 1 January 2027 |
| **GitHub Copilot experiment** (55%, p=0.0017) | The tool's vendor, with Microsoft's Office of the Chief Economist | **Vendor-run controlled experiment.** Methodologically strong *for its task* (95 professionals, randomised, auto-graded) and unrepresentative of brownfield work |
| **DORA 2024 / 2025** | DORA (independent research programme) **presented by Google Cloud**, with IT Revolution as premier partner and GitHub and GitLab as research partners | **Independent-ish with named sponsors.** Publishes findings *unfavourable* to the sponsor group (stability and throughput decline), which is evidence of editorial independence; the sponsor list is still a conflict-of-interest fact |
| **Google Cloud / DORA, "ROI of AI-assisted Software Development"** | Google Cloud, gated behind a download form | **Publishes no number on the page.** Page text only: "Navigate the J-Curve", explicitly budgeting for the "productivity dip"/"tuition cost", and "Reinvest capacity, don't reduce headcount", plus a claimed interactive ROI calculator. **No numeric ROI is visible on the landing page**, and the report itself requires the form — which is itself a finding: the most-cited ROI artefact in this space does not publish a checkable number |
| **Veracode 45%** | Security vendor whose products remediate the finding | **Vendor-published**, PDF gated (Section 9.1) |

**What survives this audit.** The independent evidence says: individual experience improves; delivery stability and throughput may not; and the effect on *cost* is positive and known. That is not a case for stopping — it is a case for measuring at the right level and budgeting for the dip, exactly as DORA's ROI page advises even without publishing a number.

### 11.6 The one financial argument that holds

For a bank, the strongest financial case is not cost reduction. It is the **retirement of deferred work that has no other funding path**: dependency and CVE remediation that has been "planned" for three years, the test-coverage backfill on the payments module, the framework migration that no team can spare a quarter for. This work is (a) mechanically verifiable, (b) mostly not worth a senior engineer's afternoon, and (c) already an audit finding. If a factory pilot does nothing but clear that backlog at a review cost below its authoring cost, it is worth doing. That is also the class of work where the evidence is most favourable and the review cost is lowest — which is not a coincidence; it is the Section 5.5 test.

---

## 12. The Organisation That Implements a Factory

### 12.1 The roles that have to exist

A factory adds roles that do not exist in a conventional delivery team, and the failure to staff them is one of the two or three most common causes of a stalled programme.

| Role | Accountable for | Why it cannot be a side duty |
|---|---|---|
| **Spec owner** | The written intent, the acceptance criteria, and the NFR list | If nobody owns the spec, the spec is a paraphrase of the ticket and the review gate has nothing to review against |
| **Reviewer of record** | The diff, and the explicit statement that it satisfies the criteria | Must be a named person, per change, per Section 10.3 — not a team, not a rota |
| **Agent-enablement engineer** | The harness: sandbox, credentials, CI integration, session logging, cost controls, prompt and tool library | This is a platform role. A team that assigns it as a side duty gets a personal-token demo and no audit trail |
| **Evaluation owner** | The task suite that the tool must pass before rollout, and the regression suite that catches a model change | The model version will change under you (Section 10.2). Without an owned evaluation suite, you find out from production |
| **Change-gate owner** | The tiering rules and their enforcement in the pipeline | Tiering by convention is tiering by opt-in (Section 7.3) |
| **Security liaison** | SAST/SCA/allow-list policy for agent-authored code, injection review, egress | The AI-specific controls in Section 9 are new rules in old tools |

### 12.2 The centre of excellence, and what it must not become

Three patterns have historically been tried for new delivery capability, and the lessons are the same in AI enablement as they were in DevOps and agile:

- **A central CoE that does the work** becomes a bottleneck, then a shadow IT function, then a cost centre with no users. The tell is that the CoE's own velocity is the reported metric.
- **A central CoE that publishes guidance** becomes a documentation graveyard. The tell is that no team can name a single artefact the CoE produced that changed their pipeline.
- **A small central team that owns the platform and the standards, and hands them to teams to operate** is the pattern that works — and it works because the platform is the product: harness templates, credential issuance, CI plugins, the evaluation suite, the tiering rules as code, the session-log pipeline. The CoE's job is to make the right thing the default and to measure adoption, not to write code for teams.

### 12.3 Team topology: a factory team or all teams?

Two shapes, and the choice is not close in a bank.

**A "factory team"** — a dedicated group with the harness and the discipline, delivering work for other teams — is the easier pilot because the growth of the practice is contained and the metrics are clean. Its failure is that the factory team optimises for the work it is given (greenfield, well-specified, low-review work), the other teams do not learn, and the organisation ends the year with one team that can do it and nine that cannot. It is also, in practice, a consultancy with a captive client.

**"All teams, one platform"** — the harness is central, the practice is universal — is the harder pilot because variance in adoption is high and the measurement is noisy. Its advantage is that the constraint finally moves: review capacity, spec discipline and test adequacy rise across the estate, which is the only way a factory thesis can come true.

The honest middle: **pilot with one team to build the platform, then make adoption a per-team decision with a per-team gate** (Section 16's go/no-go rule set applies per team, not just per pilot). What must not happen is that the factory team becomes permanent and the pilot never generalises — which is Section 14.1.

### 12.4 The junior-developer pipeline problem

This is the structural objection that the factory thesis answers least well, and it should be faced rather than deferred.

The current supply chain for senior engineers runs through juniors writing code. If juniors do not write code, where do seniors come from? The honest answer has three parts:

1. **Some of the pipeline is lost.** A junior who has never written the code cannot review the agent's version of it, and a junior who has never debugged a production incident has not learned the thing seniority is made of. There is no version of this transition that does not cost something in the junior cohort.
2. **The apprenticeship has to be re-pointed, deliberately.** What a junior learns from writing a payment adapter by hand is not the typing — it is the *consequences*: the idempotency requirement, the reconciliation break, the exception path, the audit trail. Those can be taught against agent output, but only if somebody teaches them; the apprenticeship does not happen by exposure to diffs. The junior who only accepts agent changes learns to *trust* code, which is the opposite of the skill required to review it.
3. **Hiring and role design change before the pipeline does.** If review is the scarce skill, the entry role should be "reviewer-under-supervision with a mandatory explanation of every change", and the promotion ladder should weight review judgement and design articulation over throughput. That is a management decision (see **[../management/team_lead_methodologies_guide.md](../management/team_lead_methodologies_guide.md)** for the method and **[../management/high_performance_team_guide.md](../management/high_performance_team_guide.md)** for the team design), and it is the one that determines whether the organisation has senior engineers in 2032.

### 12.5 The two-speed workforce

In every adoption wave, three groups form within a quarter: the enthusiastic minority (maybe 15–25%) who go faster than the platform, the majority who use the tool cosmetically, and a minority who refuse. Three consequences a manager should plan for rather than discover:

- **The spreadsheet lies.** Productivity metrics that average these groups measure adoption, not effect. Per-team or per-tier segmentation is required (Section 8.4).
- **The platform must be a floor, not ceiling.** The enthusiasts will use unapproved tools; the correct response is a fast approval path with the same controls, not a prohibition that drives the activity underground where it leaves no audit trail.
- **Refusal is a legitimate position and needs a policy.** Given Section 4.2's finding that 30–50% of developers preferred not to submit work that required working without AI, the refusal question is already live in the opposite direction: the honest policy states whether an engineer may decline agent-assisted work, and whether their throughput is measured against a team that used the agent.

### 12.6 Management of trust

The one durable management finding in this literature: **engineers' trust in AI output is low (24% "a lot" or "a great deal", DORA 2024) and their confidence in their own speedup is high and wrong (METR 2025, off by ~40 points).** Both facts are about the same instrument — human judgement — and they point in opposite directions. The management response is neither trust nor distrust but *calibration*:

- Publish the measured hours, not the perceptions (Section 8.4, items 2–4). Teams respond to measured deltas; they discount banners.
- Make the review the curriculum: the fastest improvement available to any team is a reviewer being able to say "I would not have written this, and here is the case where it breaks."
- Treat a failed agent change as a design problem in the pipeline rather than a trust failure in the team; the fail-to-pass test gate (Section 7.4) exists to catch it before it is a trust failure.

---

## 13. The Tool and Vendor Landscape, in One Section

Categories only. The detail is owned by **[ai_llm/coding_agents_research.md](ai_llm/coding_agents_research.md)** (664 lines, dated 8 June 2026); this section exists so that a reader of this guide knows which category the argument has been talking about.

| Category | What it is | Where it fails | Control that matters |
|---|---|---|---|
| **IDE agents** | Completion plus agent mode inside the editor; the developer drives, one file at a time, in their working tree | Context is what fits in the editor; a personal token; no session record | Egress control on the client, DLP, approved gateway |
| **CLI agents** | Terminal-resident agent; runs tests, edits files, can act autonomously for long stretches | Has the developer's shell, hence the developer's credentials; unbounded action | Sandbox, credential scoping, session logging |
| **Autonomous / cloud agents** | Tickets in, branches/PRs out; agents run in parallel on vendor-or-customer infrastructure ("Run Droids in parallel. Execute tasks remotely and asynchronously on infrastructure you control" — factory.ai, retrieved 1 January 2027) | Review queue; no human holding the context; attribution | Tiering, required checks, fail-to-pass test gate |
| **App builders** | Prompt-to-application for non-developers | No governance, no review, no audit trail; the worst fit for a regulated environment | Use outside the regulated estate or not at all |
| **Platform plays** | Harness plus routing plus governance, sold to the enterprise: models, integrations, model routing, deployment in the customer's boundary | Cost, lock-in, and the governance claim being a sales claim | A control assessment against Section 9 and 10, not a feature list |

**A worked example of a vendor claim set, labelled.** factory.ai's homepage (retrieved 1 January 2027) is the clearest instance of the phrase being sold, and it is also the clearest illustration of the claim-to-evidence gap this guide has been describing. What the page claims:

| Claim | Customer named | Evidence offered on the page |
|---|---|---|
| "3x faster" feature delivery — "a month of PM and engineering work, delivered by one engineer in ~1.5 weeks" | Blackstone | A customer quote from the CTO, no method, no baseline, no denominator |
| "10,000 person-days of work delivered in 45 days on a scoped XSLT modernization" | Comarch | A customer quote; "scoped" is the operative word |
| "15 minutes to deliver a 2–3 day fix" | Wipro | A customer quote |
| "72% median inference cost savings for Router users in their first week" | Adyen | No method, no counterfactual |
| "+27% gain on Terminal-Bench 2.0 for Nemotron 3 Ultra after training with Factory harness" | NVIDIA | A benchmark delta on a public benchmark, from a partner |
| "I think every single business, in general, out there today - should be thinking about how to build a software factory in their business to out-innovate their peers in the market" | John Stecher, CTO, Blackstone | A quote — but note this is the sentence that carries the *ideology*, not the numbers |

**All of the above are vendor claims.** They are customer logos and self-reported case studies, not controlled studies. That does not make them false — the Comarch XSLT claim is the shape of the work this guide says is genuinely automatable (Section 5.5: repetitive, mechanically verifiable, large), and the NVIDIA claim is a benchmark number from a third party that manufactures the model. But three of the five are unverifiable as stated, and the guide's position is that the *shape* of the claims is worth planning against while the *numbers* are not quotable as evidence. A bank's procurement should ask for the same three things for any of these claims: the baseline, the definition of "delivered", and the review hours.

**The market claims that have not shipped.** Across the sources reviewed for this guide, no vendor or benchmark source published a controlled result for **autonomous end-to-end delivery of a production change in a regulated, brownfield codebase** — meaning: an agent that takes a ticket, produces the change, passes all gates, and is accepted by an accountable human reviewer with review effort lower than the authorship it replaced. What exists is (a) case-study self-reports (above), (b) benchmark scores on curated tasks (Section 4.5), and (c) productivity studies whose own authors qualify the result (Section 4). "AI software engineer" is, as of the sources read here, a product position rather than a demonstrated capability; the credible near-term description is "AI software engineering *assistant* with a large mechanical range".

---

## 14. The Failure Modes

Eight ways this programme fails, ordered by how commonly each is observed in the public record rather than by severity.

### 14.1 The pilot that never ships

The pilot is measured on a contained class of work (greenfield, well-specified, low-review), succeeds, and is never generalised because the class of work that would prove it does not exist in the pilot's scope. The tell: the pilot's own documentation cannot name a production change in the team's real backlog that the pilot improved. **Antidote:** fix the go/no-go rules before the pilot (Section 16.6), and define the measurement on the team's *actual* change population, not on a curated one.

### 14.2 The demo-to-production gap

A demo in a clean repository with no legacy code, no CI, no dependency policy and no reviewer is not evidence about production. The gap is produced by everything that production has and demo does not: 100k-line modules, a dead-code layer nobody understands, a dependency allow-list, a change record, a second-line reviewer, a model version that changes. **Antidote:** pilot in the real repository with the real gates; the harness work (Section 7.2) *is* the pilot.

### 14.3 The PR mountain and the review bottleneck

Authoring rate rises; review capacity does not; the queue grows; reviewers triage. The observable progression is: review minutes per PR fall → comment quality falls → post-merge reversions rise → change failure rate rises. DORA 2024 reports the end of this chain at industry scale: "negatively impacts software delivery stability and throughput". **Antidote:** bound the arriving work to the review capacity (WIP limits per reviewer, per team), not the other way round; instrument review minutes (Section 8.4, item 3).

### 14.4 The test debt of AI-written tests that pass

An agent generates tests that pass against the code it also generated. They assert what the code does, not what it should do. They are green, they increase coverage, and they are **not evidence**: applied to the pre-change commit they would also pass, which means they would not have caught the bug and cannot support the claim that the change is correct. Over time the suite grows, the build slows, and confidence in the suite falls without anyone being able to point at the tests that were worthless. **Antidote:** the fail-to-pass demonstration in the harness (Section 7.4) — cheap, mechanical, and the highest-leverage single change most teams can make.

### 14.5 Comprehension debt

The codebase grows faster than the number of people who understand it. The symptom is not a bug; it is a *question someone cannot answer*: "why is there a retry here?", "who decided this ordering?", "is this branch reachable?". Every such question is a future incident's unknown and a future change's cost. The measure is exactly the one in Section 8.4 item 8 — the "one-person-away" count — and the mitigation is a rule, not a tool: **a change that nobody on the team can explain is not merged, regardless of the tests.** Reeves makes the point in 1992 form: the design lives in the code, so code nobody comprehends is a design nobody holds.

### 14.6 The drift

Two variants, both corrosive. **Specification drift**: the spec and the code diverge as the code is regenerated and hand-patched, and the reviewable artefact becomes fiction (Section 6.4). **Baseline drift**: the "before" measurement degrades because the organisation itself changes during the pilot — a reorganisation, a platform migration, a key engineer leaving — so a year-two comparison has no valid counterfactual. Both are made worse by the absence of a frozen baseline. **Antidote:** version the spec alongside the code and record which version a change was reviewed against; freeze a baseline metric set at pilot start and do not "correct" it later.

### 14.7 Over-trust in benchmarks

The SWE-bench Pro page's own prose says "top models score around 23%" while its own live leaderboard shows 61.50 (Section 4.5). That single page contains the whole failure mode: a number that was true when written, quoted after it stopped being true, against a table that contradicts it, on the same URL. Two lessons: **a benchmark number is a statement with a date and a harness attached**, and any benchmark that a vendor or a team cites without (a) the date, (b) the harness, and (c) the task distribution should be treated as an advertisement. The second-order lesson is worse: the same drift runs in the pessimistic direction, so a team using a stale "23%" to argue that agents cannot do realistic work is using the same bad evidence as the vendor using a fresh "81%" to argue they can.

### 14.8 Velocity without direction

For the first time, a delivery organisation can produce more candidate changes than it can decide about. The failure is not that the changes are bad; it is that nobody chose them. A backlog that fills faster than a roadmap can be formed inverts the entire planning function: the team stops asking "what should we build next" and starts asking "what shall we accept from the pile". In a bank that produces a different problem than in a startup — the pile is not corrected by the market, it is corrected by a change board that now sits downstream of a production process it cannot keep up with. **Antidote:** keep the upstream gate (what is worth doing, who asked, what outcome) at human capacity and let it be the throttle; the factory is a factory for *decided* work, not a suggestion engine.

---

## 15. The Case Against, and the Case For It

Both cases are printed at full strength. This guide does not pick a winner, and a reader who finishes this section and feels that one side has been quietly softened has read it correctly — that is the intended condition.

### 15.1 The case against

**Against, item 1 — the metaphor is a category error, and we have the argument in the author's own words.** Reeves, 1992 (Section 3.4): "programming is not about building software; programming is about designing software"; "the only software documentation that actually seems to satisfy the criteria of an engineering design is the source code listings"; "software is cheap to build. It does not qualify as inexpensive; it is so cheap it is almost free"; "If source code is a software design, then actually building software is done by compilers and linkers." If the source listing is the design, then a software factory is not a factory at all — it is a design studio with a great many drafts, and the manufacturing step it claims to industrialise was already automated by `gcc`. The consequence is not academic: everything a factory optimises (standardisation, station specialisation, throughput, inspection sampling) is a property of *reproduction*, and reproduction of designs is not what was expensive. **The 1969–1991 record is the empirical confirmation:** Hitachi, SDC, NEC, Toshiba, Fujitsu, the Eureka Software Factory and the CMM all built the metaphor into an operating model, all of it depended on reuse of components in stable, repetitive domains (control systems, nuclear reactors, turbines), and none of it produced the step change in delivery performance that the metaphor promised. When a metaphor has been implemented seriously for twenty-two years and did not deliver, the burden of proof is on the metaphor's revival.

**Against, item 2 — the productivity evidence has reversed and is confounded in both directions.** The single best-designed study in the field found a **19% slowdown** with AI allowed, against developer forecasts of a 24% speedup and post-hoc beliefs of a 20% speedup (METR, 10 July 2025; CI +2% to +39%). Its 2026 continuation reports a sign change — **−18% (CI −38% to +9%) returning, −4% (CI −15% to +9%) new** — and then says its data is "only very weak evidence for the size of this increase", with 30–50% of developers withholding tasks and a control arm that is emptying (METR, 24 February 2026). An effect whose point estimate moves from +19% to −18% in seven months, with both intervals wide, is not a settled question — and the direction of the confounding is *against* the sceptic (selection removes the most enthusiastic developers and the most AI-favourable tasks), which means the field has no unbiased estimate at all, in either direction. Meanwhile the favourable controlled experiment (GitHub, 55%, CI 21–89%) is vendor-run, from 2022, on a one-hour greenfield task that looks nothing like a brownfield change, and the favourable industry survey (DORA 2024) reports that the same adoption "negatively impacts software delivery stability and throughput". **You cannot build a factory on a number that moved its sign once and whose authors say it is weak.**

**Against, item 3 — the review cost is the real cost, and the metaphor hides it.** A factory's economics are cost-per-unit, and the unit's cost is set at the tightest station. In software, the tightest station is comprehension — reading the change, checking the design, verifying the risk, approving. Section 5.4's five-line change is the demonstration: the diff is trivial, the comprehension is not, and comprehension does not get cheaper per line as volume rises. The review term is also the one that *grows* under agentic authoring, because a reviewer of machine-written code cannot ask the author what they meant. The industry's response — spec-driven development (Section 6) — moves the work upstream without removing it: a spec precise enough to review is as hard to write as the change was, and it introduces a second source of truth with a drift problem nobody has solved. On this reading the factory does not reduce total work; it redistributes attention from mid-level engineers to senior ones, which is a *worse* allocation in an organisation where senior attention is the scarcer commodity.

**Against, item 4 — the quality evidence, from both directions.** Veracode (October 2025, 100+ LLMs, four languages): "AI-generated code introduced risky security flaws in 45% of tests", and "larger, newer AI models didn't improve security" — so capability scaling does not solve it, and the vendor's unit problem does not change the direction. DORA 2024: adoption negatively impacts delivery stability. Slopsquatting: 19.7% of LLM-recommended packages did not exist, and only 68.3% of agent-generated projects ran in a clean environment from the agent's own dependency list (ACM REP '26) — a defect class that did not exist before the tooling. And the AI-written tests are not the safety net one hopes for, because a test that passes on both sides of a change is decoration (Section 14.4). Add the 24% trust figure and you have the picture: the engineers who use the output trust it least.

**Against, item 5 — accountability in a regulated firm.** A factory produces units; a bank produces *decisions* that must be attributable to a named person. SR 26-2's footnote 3 (17 April 2026) excludes generative and agentic AI from the model-risk guidance's scope and simultaneously instructs the firm to govern it anyway — which leaves a coding agent in the worst possible place: out of the method and inside the risk. FEAT's Accountability principle and TRMG's defined-responsibility expectation both assume a human who owns the outcome. No amount of harness engineering produces a machine that can be the author of record for a change to a payments platform. The four-eyes gate therefore cannot get cheaper, the audit record grows (session transcripts, spec versions, token bills), and the cost of the control apparatus is a permanent additional line that no case study prices.

**Against, item 6 — the junior pipeline.** Senior engineers are made by writing code badly and then understanding why it was bad. A cohort that reviews machine output instead of authoring its own learns to *trust*, not to verify — the exact inverse of the skill required to review it. If the factory model is adopted at scale for five years, the organisation faces a senior-supply problem in the 2030s that no amount of model capability resolves, because the capability that is scarce is judgement about systems, and judgement is not in the training data.

### 15.2 The case for

**For, item 1 — the mechanical work is enormous, and it was never the point.** The strongest fact for the factory is not that the model writes good code; it is that a large share of professional engineering effort is work nobody chose to do: dependency upgrades that must be done before the next CVE window, format conversions, report migrations, framework moves, test backfill, adapter boilerplate, documentation that is always three releases behind, dead code that nobody will delete by hand. Reeves' own position implies this: if code is design, then removing a million lines of mechanical design debt is a design activity of enormous value, and the only reason it has not been done is that the marginal hour of a senior engineer is too scarce to spend on it. **The factory does not need to make engineers faster on the hard work. It needs to make the undoing of accumulated mechanical debt affordable, and it does that on the class of work where verification is objective and cheap** — which is exactly the class Section 5.5 identifies. Tesla did not beat the horse by making a faster horse; it removed the horse. Nobody is arguing the model writes payment rules well; the argument is that it rewrites the XSLT.

**For, item 2 — the long tail is real, and it has a shape.** factory.ai's case-study claim that **10,000 person-days of XSLT modernisation were delivered in 45 days on a scoped project** (Comarch; **vendor self-report**, retrieved 1 January 2027) is the shape of the genuinely automatable work: a bounded input language, a mechanical transformation, verifiable output, and a backlog large enough that nobody would ever have funded it human-by-human. Label the number; the *shape* is what is instructive, and it is corroborated by the fact that this is precisely the workload the 1969 factory model was built for (reuse, standardisation, repetition) and that the 1969 model's arguments about *process* failed while its argument about *repetitive transformation* still holds. If a bank has ten of these — CVE backlogs, framework upgrades, test coverage on core ledgers — the programme has a business case that does not depend on the contested productivity numbers at all.

**For, item 3 — a review bottleneck is a better problem than a typing bottleneck.** Both are constraints, but they are not equally good constraints to have. A typing bottleneck binds on *volume* and is relieved only by hiring; a review bottleneck binds on *judgement* and can be improved by hiring senior engineers, by better specs, by better tests, by smaller batches, by architecture that is easier to reason about. In other words: the review bottleneck is a problem whose solutions *stay* — they make the organisation better at software in the way the DevOps literature has always described, and which DORA 2024 confirms ("fundamentals like small batch sizes and robust testing remain crucial"). A typing bottleneck had no such property. Even if the factory delivers nothing but a shift of the constraint from typing to review, an organisation that has made that shift is one that can now do *small batches, test automation, spec discipline and senior judgement* — the things that predict performance independently of AI. It is a strictly better position to be in, and it is what DORA's "AI is an amplifier" thesis implies: the tool does not fix a weak system, it makes the system's constraints visible sooner and harder.

**For, item 4 — the factories that work are the ones that kept the acceptance gate human.** This is the empirical claim, and it is the one this guide has been building toward. Every credible positive result in Section 4 — GitHub's controlled experiment with a test suite, METR's −18% point estimate, the case-study classes with objective verification — shares one property: the acceptance criterion was **external, objective and independent of the generator** (a test suite; a failing test; an equivalence check on a migration). Every negative result shares the opposite property: the acceptance criterion was a *judgement* that had to be made at human speed against a change the human did not author. That pattern is the design rule. The factory works where verification is cheap; it fails where verification is the expensive act; and in both cases the human at the acceptance gate is what makes the difference. That is not an argument for the assembly line — it is an argument for keeping the gate, which is the thing the metaphor is least likely to tell you to do.

### 15.3 Both, held together

| The claim | The strongest objection | The strongest support |
|---|---|---|
| Writing code was the constraint | Reeves 1992: code is design, not manufacturing | Mechanical debt is enormous and was never going to be funded |
| AI makes engineers faster | METR 19% slower, CI +2% to +39%; sign then reversed, still confounded | GitHub 55%, CI 21–89% on a greenfield task; METR 2026 −18% point estimate |
| A factory raises throughput | DORA 2024: stability and throughput negatively affected | DORA 2025: AI is an amplifier; the constraint becomes visible |
| Review is the real constraint | Then the factory's gain is capped by senior capacity | A review bottleneck is solvable in ways a typing bottleneck is not |
| The metaphor misleads | Fifty-seven years of implementations without a step change | The successful cases are exactly the ones that kept the human gate |

**Read the table as the honest state of the argument.** Each row has a real objection and a real support, and the resolution in four of the five rows is conditional on something a team can measure: the verification cost of the work, the review multiplier, the tier of the change, the harness. That is why Section 16 is written as an arithmetic exercise and a go/no-go rule set rather than as a recommendation.

---

## 16. A Cymbal Bank Worked Example

**Cymbal Bank**, Singapore-incorporated, payments-domain engineering group of **40 engineers**, adopting an agent-assisted pipeline. **Every number in this section is labelled either [ILLUSTRATIVE] — an assumption chosen to make the arithmetic visible, not a measured value — or [DERIVED] — computed in this section from the illustrative inputs, with the working shown.** No number below is a vendor quotation or a benchmark result.

### 16.1 The baseline, and the assumptions

| Input | Value | Label |
|---|---|---|
| Engineers in scope | 40 | [ILLUSTRATIVE] |
| Accepted features per quarter (baseline) | 12 → **48/year** | [ILLUSTRATIVE] |
| Median change lead time (commit → production) | **9 days** | [ILLUSTRATIVE] |
| Deployments per day | 4 | [ILLUSTRATIVE] |
| Change failure rate | **12%** | [ILLUSTRATIVE] |
| Failed deployment recovery time | 4 hours | [ILLUSTRATIVE] |
| Loaded cost per engineer-year | S$180,000 | [ILLUSTRATIVE] |
| Productive hours per engineer-year | 1,600 | [ILLUSTRATIVE] |
| **Loaded cost per productive hour** | **S$112.50** = 180,000 ÷ 1,600 | **[DERIVED]** |
| Licence + inference per engineer-year | S$3,000 (S$480 seat + S$2,520 inference) | [ILLUSTRATIVE] |
| Enablement / platform headcount, year one | 1 FTE = S$180,000 | [ILLUSTRATIVE] |

**Effort per accepted feature, baseline [ILLUSTRATIVE]:** 160 hours total, split as writing 60 / review 30 / other (comprehension, design, testing, environment) 70 in the **conservative** case, and writing 80 / review 20 / other 60 in the **central** case. The split is the single most important assumption in the model: it determines both the size of the prize and the break-even.

### 16.2 The break-even, derived

Let `W` = baseline writing hours per feature, `R` = baseline review hours per feature, `s` = the share of writing the agent displaces, `r` = the multiplier on review hours (so added review = `(r − 1) · R`).

```
net hours per feature  =  s · W  −  (r − 1) · R
break-even:  s · W = (r − 1) · R   ⇒   (r − 1) = s · W / R
maximum tolerable review multiplier:  r_max = 1 + s · W / R
```

| Case | W | R | s (writing displaced) | r (assumed review multiplier) | r_max = 1 + s·W/R | Verdict at assumed r |
|---|---|---|---|---|---|---|
| Conservative | 60 | 30 | 0.40 | 1.40 | **1.80** | Inside |
| Central | 80 | 20 | 0.45 | 1.40 | **2.80** | Inside, with room |
| Optimistic | 80 | 20 | 0.55 | 1.30 | **3.20** | Inside, with room |

**The break-even, stated in plain terms [DERIVED].** With writing at 37.5% of effort (60h of 160h) and review at 19% (30h), the agent can make review **80% more expensive** before the gain vanishes; at 25% of the writing displaced (s = 0.25), review may only rise 50%. Flip it: if review rises 40% (r = 1.4), the writing reduction must be at least `0.4 × 30 ÷ 60 = 20%` in the conservative split, and at least `0.4 × 20 ÷ 80 = 10%` in the central split. **This is the number to instrument first, because it is the number that decides everything else.** Note that it is also the number a vendor case study never reports.

**Net hours per feature [DERIVED].**

| Case | Saving s·W | Added review (r−1)·R | Net hours/feature | Net % of 160h |
|---|---|---|---|---|
| Conservative | 0.40 × 60 = 24.0 | 0.40 × 30 = 12.0 | **12.0** | **7.5%** |
| Central | 0.45 × 80 = 36.0 | 0.40 × 20 = 8.0 | **28.0** | **17.5%** |
| Optimistic | 0.55 × 80 = 44.0 | 0.30 × 20 = 6.0 | **38.0** | **23.8%** |

**Capacity-derived throughput ceiling [DERIVED].** If every net hour converts to released features: 48 × (1 + net%/100) → **51.6** features/year (12.9/quarter) conservative, **56.4** (14.1/quarter) central, **59.4** (14.9/quarter) optimistic. **These are ceilings, not forecasts.** DORA 2024's finding that AI adoption negatively affects throughput is the empirical warning that converting capacity to shipped features requires the review, test and integration stations to absorb the arrival rate (Sections 7.6, 14.3). On the median change lead time of 9 days: capacity does not touch gate and queue time directly, so **the plausible lead-time effect is small and could be zero or negative** — which is exactly why it is a metric in the gate rather than a benefit in the case.

### 16.3 The cost side, and the year-one net

| Line | Year one | Label |
|---|---|---|
| Licences + inference: 40 × S$3,000 | **S$120,000** | [DERIVED] |
| Enablement / platform: 1 FTE | **S$180,000** | [ILLUSTRATIVE] |
| **Total year-one programme cost** | **S$300,000** | [DERIVED] |

| Case | Net hours saved/year = net × 48 | Value at S$112.50/h | Year-one net | Label |
|---|---|---|---|---|
| Conservative | 12.0 × 48 = **576h** (0.36 FTE) | S$64,800 | **−S$235,200** | [DERIVED] |
| Central | 28.0 × 48 = **1,344h** (0.84 FTE) | S$151,200 | **−S$148,800** | [DERIVED] |
| Optimistic | 38.0 × 48 = **1,824h** (1.14 FTE) | S$205,200 | **−S$94,800** | [DERIVED] |

**The honest reading of that table: on this team, year one does not pay for itself in any of the three cases.** That is not a perverse result; it is the arithmetic of a fixed enablement cost of S$180,000 against a capacity gain of under one FTE, and it is the same shape as the "productivity dip"/"tuition cost" the DORA ROI page (which publishes no number) tells you to budget for. **At the central case, the licence line alone (S$120,000) consumes 79% of the value created (S$151,200)** — so the programme's profitability is not a productivity question at all, it is a *pricing* question. Two consequences follow, and they are the two findings this worked example was built to produce:

1. **The programme is a fixed-cost-amortisation business.** At the central case each team contributes S$151,200 − S$120,000 = **S$31,200** towards the enablement cost; S$180,000 ÷ S$31,200 = **5.8 teams** → the enablement FTE is only covered at **6 teams (240 engineers)**. Optimistic: contribution S$85,200/team → covered at **3 teams (120 engineers)**. Conservative: contribution is **−S$55,200/team** → **never covers the enablement cost, at any scale.** *That* is the decision the Cymbal Bank steering committee actually faces: not "does AI help", but "is the per-team contribution positive, and do we have six teams?" A pilot on one team cannot answer it, because the pilot cannot see the amortisation.
2. **Cost per accepted change is the number finance will ask for.** S$300,000 ÷ 48 features = S$6,250 per feature of programme overhead in year one, against a value of S$3,150 per feature (28h × S$112.50) in the central case. Any business case that does not put those two numbers side by side is asking for a decision on a feeling.

### 16.4 The DORA deltas to watch

Pre-registered, before the pilot, per service:

| Metric | Baseline [ILLUSTRATIVE] | Watch threshold |
|---|---|---|
| Change lead time (median) | 9 days | Any increase > 20% over the pilot → escalate |
| Deployment frequency | 4/day | No change expected; a fall is a signal that batching has increased |
| Change fail rate | 12% | **> 14%** (+2pp) → stop (see 16.5) |
| Failed deployment recovery time | 4h | Any increase → investigate batching and review depth |
| Deployment rework rate | not measured at baseline | **Instrument it before the pilot** — a factory's characteristic signature is unplanned deploys |
| Review minutes per PR, by tier | not measured at baseline | Must be measured per Section 8.4 item 3 or the whole model is unevidenced |

### 16.5 The go/no-go rule set, fixed before the pilot

These six rules are agreed by the steering committee and frozen **before** the first ticket is run. A rule changed mid-pilot is a pilot that has already decided.

1. **Net hours.** Measured writing hours saved must exceed measured review hours added, with the ratio at or above **1.5 : 1**, over at least **40 accepted changes** spanning at least two sprints. Failure → no expansion. (The 1.5 margin exists because the instruments are new; a 1.0 rule fails on measurement noise.)
2. **Stability.** Change failure rate must stay at or below **14%** (baseline 12%) over a rolling 90-day window, measured the same way as the baseline. Breach → **stop the pilot**, not "monitor".
3. **Review queue.** Median time-to-first-review ≤ **1 business day**; agent-authored PRs older than 3 days ≤ **10%** of the open queue. Breach → reduce agent WIP, not review standards.
4. **Traceability.** **100%** of agent-authored changes carry ticket, spec version, session record, CI and scan results, and reviewer identity. A random sample of 10 changes with any missing element → stop.
5. **Security.** Zero new critical findings on agent-authored changes passing the pipeline; **zero** dependencies outside the approved allow-list; the fail-to-pass test demonstration enforced for every agent-authored test. Breach → stop and re-baseline the harness.
6. **The human gate is not a metric.** Every production change has one named accountable approver who has read the spec and the diff (Section 10.3). This may not be waived, delegated to a rota, or relaxed for green-tier changes. It is a *precondition*, not a rule that can fail and be retried.

**One further condition, agreed with the auditors rather than the sponsors:** the pilot runs inside the existing change-management and review gates from day one. The single largest audit risk in a pilot is not bad code; it is an uncontrolled channel run "temporarily" to see how fast it goes. If the pilot cannot run under the real gates, it is measuring a system that will not be deployed.

### 16.6 What the arithmetic does not say

Three cautions on the model above, stated so the arithmetic is not over-claimed. First, **the 160-hour split is the whole result**: a team whose writing share is 30% (heavy design, low boilerplate) cannot break even at any realistic review multiplier (at s = 0.40, r_max = 1.8; at s = 0.30 with W = 48, R = 32, r_max = 1.45 — one and a half times the review budget is the entire headroom). Second, **the single biggest upside is excluded**: it does not include the deferred-work classes of Section 11.6 (CVE backlogs, test backfill, framework migrations), which are the work the factory does best and which cannot be measured in "features per quarter". Third, **the cost line is the one number a bank can negotiate** and the only one that changes the sign quickly: at S$1,500 per engineer-year instead of S$3,000 the central case turns year-one net from −S$148,800 to −S$88,800 (cost falls from S$300,000 to S$240,000) and the amortisation point from 6 teams to 2 (contribution S$91,200 per team against the S$180,000 enablement cost). Pricing is the lever, not capability.

---

## 17. The Claims Audit, the Glossary and the Close

### 17.1 Claims audit — verified, flagged, rejected

Verified at source during this pass (1 January 2027 unless stated):

| # | Claim | Status | Source |
|---|---|---|---|
| 1 | METR 2025 RCT: 16 developers, 246 tasks, ~2h tasks, paid $150/hr, AI allowed → **19% longer**, CI **[+2%, +39%]** | ✅ Verified | metr.org blog 10 July 2025; arXiv:2507.09089 |
| 2 | Developers forecast **−24%** and still believed **−20%** after the study | ✅ Verified | arXiv:2507.09089 abstract; blog |
| 3 | Economists forecast 39% shorter, ML experts 38% shorter | ✅ Verified | arXiv:2507.09089 abstract |
| 4 | METR Table 2 lists four claims it explicitly does **not** make | ✅ Verified | blog, "Core Result" |
| 5 | METR 2026: 57 developers, 143 repos, 800+ tasks, pay cut to **$50/hr**, returning **−18% CI [−38%, +9%]**, new **−4% CI [−15%, +9%]** | ✅ Verified | metr.org 24 Feb 2026 |
| 6 | **30–50%** of developers withheld tasks; concurrent-agent time measurement unreliable; METR: "our data is **only very weak evidence**" | ✅ Verified (verbatim) | metr.org 24 Feb 2026 |
| 7 | METR 2025 blog opens with a banner: "These results are out of date" | ✅ Verified | metr.org blog |
| 8 | GitHub: 95 professional developers, HTTP server in JavaScript, **1h11m vs 2h41m**, **55%** faster, **p=0.0017**, CI **[21%, 89%]**, completion 78% vs 70%; vendor-run; 2022 | ✅ Verified | github.blog |
| 9 | The widely quoted "**55.8%**" figure is **not** in the GitHub source | ✅ Verified (absent) | github.blog |
| 10 | DORA 2024: AI adoption raises individual productivity, flow, satisfaction and "**negatively impacts software delivery stability and throughput**" | ✅ Verified (verbatim) | dora.dev/research/2024/dora-report/ |
| 11 | DORA 2024 AI preview: only **24%** trust AI-generated code "a lot" or "a great deal" | ✅ Verified | dora.dev AI preview, updated 30 Aug 2024 |
| 12 | DORA 2025: "AI is an amplifier"; sponsors: Google Cloud (presented), IT Revolution, **GitHub, GitLab**, SkillBench, Workhelix | ✅ Verified | dora.dev/research/2025/dora-report/ |
| 13 | DORA ROI report page publishes **no numeric ROI**; advises budgeting for the "productivity dip"/"tuition cost"; "reinvest capacity, don't reduce headcount" | ✅ Verified | cloud.google.com resources page text |
| 14 | DORA's metrics have moved from the **four keys** to a **five-metric model**; MTTR replaced by "failed deployment recovery time"; rework rate added | ✅ Verified | dora.dev/guides/dora-metrics, last updated 5 Jan 2026 |
| 15 | SWE-bench Verified: **500** human-validated tasks; top **81.20%** (MiniMax-M2.5 + Lingxi) as of the board updated **1 Sep 2026**; entries are (model, harness) pairs | ✅ Verified | swebench.com |
| 16 | SWE-bench Pro: **1,865 tasks / 41 repos** (731 public, 276 private, 858 held-out); gold patches average **107.4 lines across 4.1 files** | ✅ Verified | scale.com SWE-bench Pro page |
| 17 | SWE-bench Pro prose says "**~23%**" while its own live leaderboard shows **61.50**; "70%+" on Verified | ✅ Verified (discrepancy) | same page |
| 18 | Veracode Oct 2025: **45%** of tests introduced risky flaws; 100+ LLMs; Java/JS/Python/C#; "larger, newer models didn't improve security" | ⚠️ **Vendor-published, landing page only** | veracode.com report page |
| 19 | Slopsquatting: **19.7%** nonexistent packages; **21.7%** OSS vs **5.2%** proprietary; **205,000+** hallucinated names; only **68.3%** of agent-generated projects ran clean; lists overlap as little as **7%**; **no reported attack as of July 2026** | ✅ Verified via Wikipedia's citations | Wikipedia "Slopsquatting"; arXiv:2406.10279; ACM REP '26; arXiv:2610.00425 |
| 20 | Wikipedia "Software factory": Hitachi **1969** (Hitachi Software Works); SDC **1975**; NEC/Toshiba/Fujitsu **1976–77**; Cusumano's six phases; "reuse of software"; "a determined effort to make operating work routine, simple and repetitive and to standardize work processes" | ⚠️ Verified **as Wikipedia states it**, with the article's own "needs more inline citations" banner (March 2022) | Wikipedia |
| 21 | NATO conferences **1968 Garmisch / 1969 Rome**; article is a stub needing citations | ⚠️ Verified as Wikipedia states it | Wikipedia |
| 22 | factory.ai homepage literally says "**Build your software factory**"; Blackstone **3x faster**; Wipro **15 minutes**; Adyen **72%**; NVIDIA **+27%** on Terminal-Bench 2.0 | ⚠️ **Vendor claims**, labelled | factory.ai |
| 23 | Comarch: **10,000 person-days in 45 days**, "scoped XSLT modernization" | ⚠️ **Vendor claim** | factory.ai case-study tile |
| 24 | Reeves 1992 quotations (four quoted verbatim in Section 3.4) | ✅ Verified | Wayback capture 12 Nov 2020 of bleading-edge.com |
| 25 | SR 11-7 superseded **17 April 2026** by **SR 26-2**, whose footnote 3 excludes generative and agentic AI | ✅ Verified in-repo (guide quotes the footnote in full) | ../banking/model_risk_management_guide.md §9.1 |
| 26 | METR cites "**~4% of GitHub commits authored by Claude Code**" | ⚠️ **Third-party claim repeated by METR** (SemiAnalysis) | metr.org 24 Feb 2026 |

**Rejected / corrected in this pass:**

| Claim | Why rejected | What to say instead |
|---|---|---|
| "GitHub found Copilot makes developers **55.8%** faster" | The figure is not in the source | "55%, CI [21%, 89%], p=0.0017" |
| "The **four keys** are DORA's metrics" | DORA's own page has moved to five metrics | Four keys, now superseded by five (5 Jan 2026) |
| "METR found a **20%** slowdown" | The paper and blog say 19%; the 2026 post's summary line says 20% | "19% longer, CI +2% to +39%" |
| "Top models score **~23%** on SWE-bench Pro" | Contradicted by the live leaderboard on the same page (61.50) | Quote the date and the table; the prose names GPT-5 at 23.3% and Opus 4.1 at 23.1%, so the number belongs to the mid-2025 model generation |
| "AI makes banks **X%** faster" (any such figure, from a vendor case study) | No controlled basis; the closest independent evidence says stability and throughput may fall | "task-level speedups measured; flow-level effects negative at industry scale" |
| "A coding model is a model under SR 11-7" | SR 11-7 is superseded; SR 26-2's footnote 3 excludes generative/agentic AI while requiring the firm to govern it | Quote the footnote |

### 17.2 What Could Not Be Verified

Honest entries, in the order they matter to the argument:

1. **The DORA ROI report's actual numbers.** The landing page publishes none; the report is behind a download form. It advertises an interactive calculator and a J-curve with a "tuition cost", but **no numeric ROI could be read during this pass**. Everything in this guide about DORA's ROI position is therefore drawn from page text, and this guide asserts nothing about the report's contents beyond that text.
2. **The Veracode PDF methodology.** The 45% figure and the "larger, newer models didn't improve security" finding are from the October 2025 landing page. The PDF is gated; the unit of analysis ("tests"), the prompt construction, and whether the sample estimates a population rate or explores a failure space could not be read. The figure is reported as **vendor-published and unverified as to method**.
3. **Whether SR 11-7 or MAS FEAT applies to a coding model.** Resolved *partly*, and the residual is stated: SR 11-7 no longer exists (superseded 17 April 2026) and SR 26-2 excludes generative/agentic AI from scope by its own footnote 3 — verified via the repository's MRM guide, which quotes the footnote. But **no MAS document was read for this guide**, so no MAS position on coding agents is attributed; FEAT's publication date and the November 2025 AIRM consultation's status are carried as **flagged in the MAS guide** (⚠), not re-verified here.
4. **The 55.8% figure's origin.** It is not in GitHub's post. Where it entered the citation chain was not traced. What can be said is only that the source says 55%.
5. **Any vendor list price.** The S$3,000 per engineer-year used in Section 16 is [ILLUSTRATIVE]. No vendor list price for seats or inference was verified in this pass; pricing in this market moves faster than guides do, and a bank should substitute its own quotes.
6. **Whether the SEI/CMM "software factory" lineage helped or merely coexisted with the Japanese approach.** Wikipedia's CMM and Japanese-approach sections are separate and the article is thin-cited; the causal claim that CMM institutionalised the factory model in the West is a reading, not a verified fact. This guide states it as a reading.
7. **The true size of the AI productivity effect.** METR's own conclusion — "only very weak evidence" — is the current state of the art, and it is the state of the art *because* the measurement is broken. This guide cannot resolve it and does not pretend to.

### 17.3 Glossary

| Term | Definition |
|---|---|
| **AI software factory** | A software delivery system in which agents perform a substantial share of mechanical change-work inside a governed harness, with production acceptance held by a named human. Not the physical AI factory, not the GenAI platform. |
| **Agentic SDLC** | A software development lifecycle in which agents act (read, write, run, test) rather than only suggest, with the consequential steps gated by humans and controls. |
| **Spec-driven development (agent-era sense)** | The practice of making a written, reviewable specification — intent, acceptance criteria, interface impact, NFRs, out-of-scope — the artefact humans accept, with code as downstream evidence. Distinct from the API-contract sense owned by [spec_driven_development_frameworks_guide.md](spec_driven_development_frameworks_guide.md). |
| **SWE-bench (Verified / Pro)** | Benchmarks of agent resolve rate on curated repository tasks with human-authored or human-verified tests. Verified: 500 tasks, board top 81.20% (1 Sep 2026). Pro: 1,865 tasks / 41 repos, board top 61.50 (Jan 2027) against page prose of "~23%". |
| **DORA** | The research programme (Google Cloud-presented) that publishes the software delivery performance metrics: change lead time, deployment frequency, failed deployment recovery time, change fail rate, deployment rework rate. |
| **Lead time for changes** | Time from commit to version control to deployed in production. |
| **Change failure rate** | The share of deployments that require immediate intervention (rollback or hotfix). |
| **Review bottleneck** | The condition in which changes arrive faster than comprehension can accept them; the constraint Section 7.6 prices and Section 16 instruments. |
| **Comprehension debt** | The gap between code that exists and code that someone on the team can explain; measured by "one-person-away" counts and onboarding time. |
| **Slopsquatting** | Registering a non-existent package name that an LLM hallucinates, so that a copy-pasted install fetches the attacker's package. 19.7% of LLM-recommended packages did not exist; no confirmed attack as of July 2026. |
| **Harness** | The surrounding machinery an agent runs in: sandbox, repository access, tool permissions, CI, session logging, cost limits. A control in a bank, not only a productivity feature. |
| **Vibe coding** | Describing a task in natural language and accepting the model's code without thorough review; term coined February 2025 by Andrej Karpathy. The named opposite of the acceptance gate this guide defends. |
| **Fail-to-pass demonstration** | The requirement that a test added by an agent is shown to fail without the change and pass with it. The cheapest defence against test debt (Section 7.4). |

### 17.4 Cross-references

- **[lit-review-software-factory.md](lit-review-software-factory.md)** — the ranked bibliography of the software-factory literature, classic (1975–2003) and preprint-era (2026). Committed 1 January 2027, 63 lines.
- **[ai_factory_build_guide.md](ai_factory_build_guide.md)** — owns the physical AI factory and the platform sense of "AI factory" (its Section 1 is the Two-Sense Decoder). Not this guide's subject.
- **[spec_driven_development_frameworks_guide.md](spec_driven_development_frameworks_guide.md)** — owns spec-driven development in the API-contract sense: OpenAPI, AsyncAPI, protobuf, JSON Schema, contract testing, registries.
- **[ai_llm/coding_agents_research.md](ai_llm/coding_agents_research.md)** — the coding-agent tool landscape (664 lines, 8 June 2026).
- **[ai_llm/agentic_engineering_guide.md](ai_llm/agentic_engineering_guide.md)** and **[ai_llm/agent_harness_engineering_guide.md](ai_llm/agent_harness_engineering_guide.md)** — agent-engineering and harness internals.
- **[ai_platform_engineering_guide.md](ai_platform_engineering_guide.md)** — the AI platform; **[sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md)** — AI in operations.
- **[site_reliability_engineering_guide.md](site_reliability_engineering_guide.md)** and **[deterministic_engineering_guide.md](deterministic_engineering_guide.md)** — the reliability and determinism disciplines the review gate depends on.
- **[../banking/model_risk_management_guide.md](../banking/model_risk_management_guide.md)** — the model-risk programme, SR 26-2 and footnote 3 (Section 9.1 of that guide).
- **[../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md)** — the MAS rules of the house: notices, guidelines, TRMG, FEAT, the AIRM consultation.
- **[../banking/ai_risk_governance_control_functions_guide.md](../banking/ai_risk_governance_control_functions_guide.md)** — governing the AI a control function itself uses.
- **[../management/high_performance_team_guide.md](../management/high_performance_team_guide.md)** and **[../management/team_lead_methodologies_guide.md](../management/team_lead_methodologies_guide.md)** — team design and the management of trust.

### 17.5 The Close

The phrase "AI software factory" is doing two incompatible jobs at once. It is a description — there really is more mechanical work available than there are engineers' hours to spend on it, and a properly harnessed agent really can take a large share of it. And it is a promise — that software delivery behaves like manufacturing, that throughput is set by a line, and that quality comes from inspection at the end. The description is largely true. The promise is where this guide's thesis lives, and the promise is not supported by the evidence reviewed here: writing was never the constraint, a model removes typing and not comprehension, the best randomised evidence has changed its sign once while its authors call their own data weak, the industry survey finds stability and throughput moving the wrong way, and the review gate — the one thing the metaphor tells you least about — is the thing that decides the outcome.

So the honest system is not an assembly line. It is a review-and-verification pipeline with a human at the acceptance gate, populated by agents that are good exactly where verification is cheap and dangerous exactly where it is not. The gain is real in that system, and it is bounded by an inequality a team can write on a whiteboard: if writing falls by a share of the authoring hours and review rises by a multiple of the review hours, the programme pays while `(r − 1) ≤ s · W / R` — and in a payments domain with a four-eyes gate, that inequality is not generous. The factories that will work are the ones that kept the acceptance gate human, instrumented review minutes, counted the tests that would fail without the change, and pre-registered their stop conditions before the first ticket was run.

Reeves wrote in 1992 that programming is designing, that the source listing is the design, and that the build was already done by compilers and linkers. Fifty-seven years of software-factory programmes, from Hitachi in 1969 to an enterprise vendor's homepage in 2026, have not refuted him. What has changed since 1992 is that a machine can now produce a candidate design at conversational speed — which is a genuinely new fact about the economics of design work, and a genuinely awkward one for a metaphor that assumed design was the part machines could not do. Whether that becomes a factory, a studio, or something the language has not named yet, the operative control is the same one this guide has returned to in every section, and it is older than any of the tools: a named person read the change, understood it, and accepted it.

**— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore**
