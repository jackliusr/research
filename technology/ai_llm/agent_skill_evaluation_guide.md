# Agent Skill Evaluation - The Difference, Not the Result: Trigger Precision, Counterfactual Delta and Cost

> **Author:** Jack Liu Shurui, Solution Architect
> **Repo:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Series:** Agent Skills and Evaluation
> **Focus:** Banking and regulated industries (Singapore, EU, global)
> **Last Updated:** December 2026

---

**Contents**

1. [The Ambiguity, the Gap, and the Thesis](#1-the-ambiguity-the-gap-and-the-thesis)
2. [The Three Axes and the Collapses That Follow](#2-the-three-axes-and-the-collapses-that-follow)
3. [The Counterfactual Problem as an Economic Problem](#3-the-counterfactual-problem-as-an-economic-problem)
4. [Trigger Precision: Two Failure Modes, Measured Separately](#4-trigger-precision-two-failure-modes-measured-separately)
5. [The Evaluation Set: Representativeness, Size, Contamination](#5-the-evaluation-set-representativeness-size-contamination)
6. [Judges and Executable Checks](#6-judges-and-executable-checks)
7. [Regression: Affected and Protected](#7-regression-affected-and-protected)
8. [Cost Accounting: The Context Tax](#8-cost-accounting-the-context-tax)
9. [The Catalogue Problem: Overlap, Precedence, Orphans](#9-the-catalogue-problem-overlap-precedence-orphans)
10. [Reproducibility](#10-reproducibility)
11. [Auditability: The Run Record and the Banking Angle](#11-auditability-the-run-record-and-the-banking-angle)
12. [The Tooling Landscape, Structurally](#12-the-tooling-landscape-structurally)
13. [Eight Failure Modes](#13-eight-failure-modes)
14. [Cymbal Bank: When the Aggregate Hides the Trigger](#14-cymbal-bank-when-the-aggregate-hides-the-trigger)
15. [The Claims Audit](#15-the-claims-audit)
16. [What Could Not Be Verified, with Glossary and Cross-References](#16-what-could-not-be-verified-with-glossary-and-cross-references)

---

## 1. The Ambiguity, the Gap, and the Thesis

Start with what the repository already holds, because the size of the gap is the argument for this guide.

`technology/ai_llm/agent_skills_vs_multi_agent_systems_guide.md` is 819 lines.
Its section 11, "Documentation, Versioning, and Evaluation of Skills as a Catalogue", begins at line 569.
The next section, `## 12`, begins at line 614.
Section 11 therefore spans lines 569-613:

```
$ awk 'NR>=569 && NR<=613' technology/ai_llm/agent_skills_vs_multi_agent_systems_guide.md | wc -l
45
```

Forty-five lines, on a subject that decides whether a skill library is an asset or a liability.
Those 45 lines contain four subsections: 11.1 What makes a skill reviewable; 11.2 What makes a skill versionable; 11.3 What makes a skill catalogue testable; 11.4 The governance of a skill library.
That is the entire treatment of skill evaluation in this repository, and 11.3 - the subsection that carries the word - is one subsection asking what "testable" means.

Section 11.3 already does the taxonomy work.
It names three layers in a table: the **trigger layer** (did the skill that should fire actually fire, and did it fire when it should not), the **behaviour layer** (given the skill loaded, does the agent behave as the procedure requires), and the **outcome layer** (does the end-to-end task succeed on tasks that exercise the catalogue).
It also states the key consequence, that trigger failure and procedure failure have different causes and different fixes, so a catalogue needs its trigger layer evaluated separately from its outcome layer.

This guide therefore does **not** re-derive that taxonomy.
It takes the three layers as given, cites section 11.3 for them, and goes where section 11.3 does not go: the measurement economics, the counterfactual, contamination, judges, regression, cost, the catalogue problem, reproducibility and audit.
Every section below that touches triggering assumes the reader has seen that table.
Nothing here restates 11.1's four reviewability criteria or 11.2's versioning argument either; those are owned there.

One disambiguation, because the search term is overloaded: this guide takes the *artefact* sense of "skill evaluation" - evaluating a packaged agent skill, as in Agent Skills and `SKILL.md` - because that continues this repository's agent-architecture shelf, and a reader who arrived meaning the other sense, people's skills and competency frameworks, should stop here.

The counts below are the measurement behind the choice.
All were run on 2 December 2026 at the repository root, with `--include='*.md'`, before this file existed.

| Command | Result |
|---|---|
| `grep -rliE 'agent skill\|claude skill\|\\bSKILL\\.md\\b' --include='*.md' .` | **11 files** |
| `grep -rliE 'skill (evaluation\|eval)' --include='*.md' .` | **0 files** |
| `grep -rliE 'skill library\|skill registry' --include='*.md' .` | **4 files** |
| `grep -rli 'skill' --include='*.md' .` | **320 files** |

These are the pre-existence baseline, which is the gap being measured.
Re-run today and each count rises by one, because this guide now matches its own pattern: 12, 1 and 5, with the raw count at 321.
That is the honest form of the number - the repository held 11 artefact mentions and no evaluation of them until this file was written.

The raw count is the misleading one, and it needs saying plainly: "skill" is a severe false friend in this repository.
The 320 files include the skill-gap career guides under `personal/`, `management/facilitation_skills_guide.md`, `technology/storytelling_skills_guide.md`, and dozens more.
Nine of the 320 sit under `personal/` alone, and they are personal and career-development material - `personal/skill_gaps_enterprise_architect_guide.md`, `personal/data_architect_skillgaps_guide.md`, `personal/agent_runtime_engineer_skill_gaps_guide.md` and their siblings.
Only 11 files match the artefact pattern at all, and none of them measures it: the dedicated search for "skill evaluation" or "skill eval" returns zero, in either sense of the term.
Four files mention a skill library or registry, and no file in the repository contains a skill evaluation under either sense - so the four mention the governance object without ever assessing one.

The target file did not exist before this run.
This guide is the first measurement-oriented treatment of the artefact in the repository, which is also why so much of it is about method rather than about results: there are no repository results yet to report.

**The thesis.** A skill is not evaluated by whether the agent succeeded; it is evaluated by the difference it made, measured on three axes: **trigger precision** (did it fire when it should, and only then), **counterfactual delta** (did the outcome improve against the same model without it), and **cost** (what it charged in context and latency).
An evaluation that measures only the end result cannot distinguish a skill that helps from a skill that merely loaded.
The sharper half: a skill is discovered by its description, so it has two distinct failure modes - never triggered, and wrongly triggered - and a single end-to-end pass rate collapses both into one number that hides them.

That thesis has a corollary that shapes the whole guide.
Because the two trigger failures push the aggregate in opposite directions - a never-firing skill contributes nothing to the numerator, a wrongly-firing skill can still produce a pass - an aggregate can stay flat while the library degrades in both directions at once.
Section 14 works that shape through; section 13 catalogues the ways it happens.

**Decoder.** Nine terms carry the argument, and several are used loosely elsewhere, so they are fixed here once.

| Term | Meaning in this guide |
|---|---|
| **Skill** | A packaged procedural artefact: a directory with a `SKILL.md` whose YAML frontmatter has `name` and `description`, an instruction body, and optionally bundled scripts and reference files. |
| **Skill library / catalogue** | The set of skills installed in one environment, considered as a unit, because selection happens across the whole set rather than within one skill. |
| **Trigger** | The event by which a skill's body is loaded into context because the model matched the request against the skill's `description`. |
| **Counterfactual** | The same task run on the same model with the skill absent, used as the comparison arm for the skill's contribution. |
| **Delta** | The difference in outcome between the skill-present and skill-absent arms, on the same task set. |
| **Contamination** | Any route by which the evaluation set comes to encode the skill's own wording or its author's assumptions, so the score measures memorisation of the test rather than generalisation. |
| **Judge** | A model (or rubric-driven scorer) that grades process or output; distinguished from an executable check, which is deterministic. |
| **Regression** | The demonstration that a change did not break behaviour that previously worked, which requires keeping the earlier task set and marking which tasks were supposed to be protected. |
| **Catalogue** | Used interchangeably with library, but with emphasis on the selection problem: many descriptions competing to match one request. |

**The boundary against the neighbours.** Nine guides in `technology/ai_llm/` own adjacent ground, and this one builds on them rather than repeating them.
`agent_skills_vs_multi_agent_systems_guide.md` owns what a skill is and its 45-line section 11 is the starting point for evaluation.
`agent_tool_routing_guide.md` is the closest sibling: its section 4, "The Description Is the Interface", is the argument this guide's trigger section depends on, and section 3, "Why the Model Picks Wrong", is the mechanism.
`llm_evaluation_frameworks_guide.md` owns metric design and harnesses.
`llm_evaluation_vs_validation_guide.md` owns the evaluation/validation distinction and the regulated validation context.
`rag/rag_evaluation_methodology_guide.md` owns retrieval metrics and test-set design, which the catalogue problem borrows.
`agentops_guide.md` owns observability and production evaluation.
`agent_harness_engineering_guide.md` owns context and memory management, which is where the context tax lands.
`ai_agent_drift_guide.md` owns behavioural drift measurement after a change.
`rag/deepeval_guide.md` owns the test-driven harness pattern.
Section 16 gives each one a line on what it owns and what this guide adds.

What follows: section 2 states the three axes and the three collapses that follow from dropping any one.
Section 3 argues the counterfactual as economics.
Sections 4-12 take the mechanics in order - trigger, set, judges, regression, cost, catalogue, reproducibility, audit, tooling.
Section 13 is the failure-mode table, section 14 the worked example, section 15 the claims audit, section 16 the honest gaps.

---

## 2. The Three Axes and the Collapses That Follow

The three axes are not three scores to average.
They answer three different questions, and each returns a different kind of answer: a rate, a difference, and a price.

| Axis | Question it answers | What measuring it costs | Failure it can see |
|---|---|---|---|
| **Trigger precision** | Did the skill fire on the tasks that should fire it, and only those? | A labelled task set with an expected skill per task; runs with the skill present and absent from the candidate set | Never-triggered skill; always-triggered skill; selection error between two plausible skills |
| **Counterfactual delta** | Did the outcome improve against the same model without the skill? | A second full evaluation arm per skill, per model, per version, repeated for sampling noise | A skill whose procedure the base model already performs; a skill that helps on some tasks and hurts on others |
| **Cost** | What did it charge in context and latency? | Token accounting on the always-loaded metadata, the fired body, and any bundled resources read; wall-clock or step-count latency | A skill that is a marginal quality win at a large standing charge; a library whose total charge exceeds the task's working budget |

Now the collapses.
Each is a real and common evaluation design, and each licenses a decision it cannot support.

**Collapse 1: outcome-only.** You measure the end-to-end pass rate on a task set, add the skill, and observe the rate.
The number moves; you attribute the movement to the skill.
What this design cannot see is whether the skill fired at all, and whether it fired on tasks where something else was already working.
The decision it wrongly licenses: *ship the skill because the pass rate went up after adding it.* Pass rates move for reasons unrelated to the skill - a model upgrade behind an unpinned endpoint, a prompt edit shipped in the same week, a task set that drifted toward easier cases.
With no trigger record and no counterfactual arm, "went up after" is the only evidence available, and it is a temporal correlation.

**Collapse 2: outcome plus trigger, no counterfactual.** Now you know the skill fired on the tasks that should have fired it.
This is a genuine improvement and it is where most careful teams stop.
What it still cannot answer is whether the skill *contributed* anything, because firing is not helping.
A skill whose procedure the current model already performs from its own competence will fire, will be followed, and will produce the same outcome as no skill - with extra context and latency.
The decision it wrongly licenses: *retain the skill because it fires correctly*, and, worse, *believe you know its value when the model underneath it changes*.
Vendor documentation is explicit that effectiveness depends on the underlying model, so the contribution of a skill is a function of the model it runs on and is not a fixed property of the skill.
Without the counterfactual you cannot notice the month the contribution goes to zero.

**Collapse 3: counterfactual, no cost.** You have the delta: the skill improves the outcome on the tasks it targets.
What you do not have is the price.
The decision it wrongly licenses: *install every skill with a positive delta.* Positive deltas are additive in quality but the cost is additive too, and it is charged on every request whether or not the skill fires - the metadata is always present.
This is how a library of individually justified skills becomes a system-level loss: each skill wins its own comparison and the aggregate context budget, the latency budget, or the model's attention to the actual task loses.
`agent_harness_engineering_guide.md` section 4 owns the context-and-memory mechanics; the point here is only that a delta without a price is half a trade.

The three collapses share a shape.
Each one produces a number that is true and a decision that is not supported by it.
The number is not wrong; it is answering a narrower question than the decision requires.
That is why the thesis says "measured on three axes" and not "measured well" - the axes are the minimum for a decision, not a quality grade for a measurement.

Two consequences for how the rest of this guide is built.
First, no section below reports a single figure as a verdict; where a number appears it is attached to the axis it measures and to what it does not cover.
Second, the axes are ordered by cost, not by importance: trigger precision is cheapest to measure and is skipped most often, which is the worst combination and the subject of section 4.
The counterfactual is the expensive one and the one that gets deferred indefinitely, which is section 3.

---

## 3. The Counterfactual Problem as an Economic Problem

The claim a skill owner wants to make is: *this task would have gone worse without it.* Unpack that claim and it is a controlled experiment with four requirements, each of which is a cost line.

1. **Same model.** The comparison arm must run on the identical model version, because effectiveness depends on the model.
   A baseline captured before an upgrade is not a baseline for the upgraded model.
2. **Same tasks.** The comparison arm must run the same task set, with the same files and the same expected behaviour, or the difference measures the tasks rather than the skill.
3. **Repeated.** Task-level outcomes are noisy.
   A single sample per task cannot separate a skill's effect from sampling variation, so each task needs several samples per arm, and the cost multiplies by the sample count.
4. **Skill absent.** The skill must be genuinely unavailable in the control arm, not merely unused.
   If it is installed and simply does not fire, you are measuring trigger behaviour and calling it a counterfactual.

Read those four as a budget rather than a method.
Requirement 4 alone means a second full evaluation run: the same task set executed with the skill removed from the environment.
That run is per skill (each skill needs its own absent-arm, or at least its own subset), per model (the vendor's own guidance is to test with every model you plan to use), and per version (a skill update invalidates its comparison until re-run).
A catalogue of N skills, M models and V live versions implies on the order of N x M x V baseline arms before the sample-count multiplier is applied.
The multiplier is not small: if each arm needs k samples per task to separate signal from noise, the true figure is N x M x V x k task executions, and every one of them is model inference.

**Variance is the second cost, and it is the one that gets underestimated.** End-to-end task success is close to binary per trial, which means the variance of a pass rate estimated from a handful of trials is large.
Detecting a modest improvement against that variance needs many trials, and the trials are the expensive part.
`llm_evaluation_frameworks_guide.md` section 4 owns the metric and variance machinery; the point here is only that "repeated" is not a rhetorical qualifier, it is where most of the bill sits.

**The cost-benefit asymmetry is the reason the work does not happen.** The counterfactual is paid for by the skill's owner - one team, one budget line, one engineer's week.
Its benefit accrues to the library - every team that now trusts the catalogue, every reviewer who does not have to re-derive whether a skill is worth keeping, every auditor who can point at a number.
That is a public-goods structure: the payer and the beneficiary are different parties, the benefit is non-excludable, and each owner's rational move is to under-invest and let someone else establish the baseline.
Nobody is accountable for the library-level total because the library is not a budget centre.

State the conclusion honestly and label its status: **this is an inference from the cost structure, not a measured survey.** No count of how many organisations evaluate skills is asserted anywhere in this guide, because no such measurement was found, and inventing a rate would be exactly the failure this guide is about.
What can be said is structural: the counterfactual is a second evaluation with a private cost and a shared benefit, and that shape reliably produces under-provision.
The observable symptom is a library where every skill has an author and none has a baseline.

**The vendor protocol makes this sharper, not smaller.** The best-practices documentation does name the baseline: step 3 of its evaluation-driven development is "Establish baseline: Measure Claude's performance without the Skill", and the framing is that evaluations should be created before extensive documentation is written.
So the gap is not ignorance of method.
The method is documented and it names the control arm.
What the documentation describes is a baseline as an *authoring* step - part of the sequence that produces a skill, measured once, used to justify the instructions - not as a *maintained control* that persists alongside the skill and is re-measured on every change.
That distinction is the whole economic problem in one sentence: a one-off baseline is an artefact of the authoring process, and the claim a skill owner needs to make is a standing claim about the current version on the current model.

The same documentation supplies the mechanism that makes a stored baseline decay: "Skills act as additions to models, so effectiveness depends on the underlying model.
Test your Skill with all the models you plan to use it with." If effectiveness is model-relative, then a model upgrade silently invalidates every baseline in the library, and a baseline that has not been re-measured is a historical document.
This is a maintenance liability that no authoring checklist budgets for, and it converts the counterfactual from a one-time cost into a recurring one - which is precisely why it gets dropped rather than done once.

**What would make it cheaper**, stated as design options rather than measured savings, because no cost data was collected here.
First, a **paired design**: run both arms on the same tasks in the same session so that task difficulty cancels, which is cheaper than two independent samples of the same size.
Second, **shared control arms**: the no-skill arm for a given model version is reusable across every skill that targets the same task set, so a library can amortise one baseline across many skills instead of paying per skill.
Third, **baseline as a versioned artefact**: store the no-skill results keyed by model version and task-set version, so a model upgrade triggers one re-run of the control rather than N.
None of these removes the cost; they change who pays it and how often, which is the part that decides whether it happens at all.

There is one more economic point, and it belongs here rather than in section 11.
Because the counterfactual is expensive, the temptation is to run it once, at the moment of greatest enthusiasm - the launch - and cite it forever.
The claim then in circulation is about a skill that no longer exists, evaluated on a model that has been retired, against a task set that has since been edited.
Section 7 treats that as a regression problem and section 10 as a reproducibility problem; economically it is the same liability: an asset whose book value was struck once and never marked to market.
---

## 4. Trigger Precision: Two Failure Modes, Measured Separately

A skill is not invoked by a call.
It is invoked by a match between the request and the skill's `description`, which is the only part of the artefact always in context.
Vendor documentation states the mechanism plainly: "The `description` is what Claude matches your request against when determining whether to trigger the Skill, so it must say both what the Skill does and when to use it." That sentence is the whole reason trigger precision is the first axis.
The description is a retrieval key, written by a human, matched by a model, and never tested by the compiler - because there is no compiler.

`agent_tool_routing_guide.md` owns the mechanism: section 4, "The Description Is the Interface", and section 3, "Why the Model Picks Wrong".
This section does not re-explain description-as-interface.
It takes the finding - that selection is a semantic match against prose, over a candidate set, with no arbitration rule - and asks what it implies for measurement.

**The two failure modes are not symmetric.**

| Failure | What happens | Why it is invisible to an outcome metric | What it costs |
|---|---|---|---|
| **Never triggered** | The skill exists, is installed, and never loads because no request matches its description | Indistinguishable from a skill that does not exist; the task is attempted without the procedure, and the pass rate reflects the model's unaided competence | The entire authoring cost, plus the false confidence that a documented procedure is being followed |
| **Wrongly triggered** | The skill loads on tasks it was not meant for | It can still produce a pass, because a plausible procedure applied to the wrong task sometimes works; the aggregate does not move | Context (up to the body's size, plus any resources it reads), latency (extra reads and tool calls), and the displacement of whatever should have fired |

The asymmetry matters for measurement design.
A never-triggered skill is silent: nothing in the output says "the procedure was not applied", because the model simply proceeded on its own.
A wrongly-triggered skill is loud in the trace and quiet in the result: the loader shows a skill fired, the output looks fine, and only a model of what *should* have happened reveals the error.

**Measuring them separately requires a labelled set, and the label is not the one the vendor schema records.** The documented evaluation record has exactly four fields:

```
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": ["..."]
}
```

`skills`, `query`, `files`, `expected_behavior`.
There is no field for whether the skill should have fired, and no field for which skill should have been selected.
This is a precise and important finding, not a quibble: the documented schema **presumes the skill is supplied**, so trigger precision is not expressible in it.
An evaluation built to the letter of the vendor format cannot measure the first axis, because the format's first field is the answer to the question a trigger test asks.

So the labelled set has to be built outside that schema, with at least three labels per task:

- **should_fire** - the task genuinely needs this skill's procedure.
- **should_not_fire** - the task is in the skill's neighbourhood but does not need it; this is where false fires come from.
- **expected_skill** - when several skills could plausibly match, which one is correct.
  Without this label you can measure that *something* fired, not that the *right* thing fired.

Three rates fall out, and they must be reported separately:

1. **Fire rate on should-fire tasks** - the recall of the description.
   A skill that never fires scores zero here and is indistinguishable from an absent skill.
2. **False-fire rate on should-not-fire tasks** - the precision side.
   A skill that fires on everything scores perfectly on (1) and is useless; this rate is the only thing that separates it from a good skill.
3. **Selection error** - on tasks where two or more skills plausibly match, the rate at which a skill fired but not the expected one.
   This is a catalogue-level measurement and belongs with section 9, but it is collected here because it needs the same labelled set.

**The composition rule that matters:** run the trigger test with the *full catalogue installed*, not with the one skill under test.
A skill measured alone always fires when its description matches, because there is nothing to compete with; the false-fire rate and the selection error only appear when the other descriptions are present.
This is also the cheapest test in the guide to run - no counterfactual arm, no judge, just a labelled set and a record of which skill loaded - and it is the one most often skipped, which is the worst combination available.

**Why outcome measurement cannot substitute.** SkillCoach (arXiv:2607.01874, 2 Jul 2026, preprint) states the problem in its abstract: "Final verifier success is too coarse for both evaluation and training, since an agent may pass through trial and error while selecting distractor skills, skipping required steps, composing workflows incorrectly or omitting final checks." That is the wrongly-triggered case described from the inside - a pass achieved *through* a distractor selection, which an aggregate records as a success.
The paper's response is to decompose evaluation into four dimensions - skill selection, skill following, skill composition, skill-grounded reflection - and to keep "the external verifier as a separate outcome signal, allowing process quality to be distinguished from accidental task success." Its rubrics, the authors report, "expose failures hidden by final accuracy."

That is the strongest available statement of this guide's first principle, and it comes from a preprint, not a measurement of your library.
The transferable part is the structure: selection is a dimension of its own, scored separately, because a pass can contain a selection error.
The non-transferable part is every number in the paper, which was produced in the authors' harness and is not reproduced here.

**A worked shape, with nothing measured.** Consider a catalogue of twenty skills and a trigger test of two hundred labelled tasks.
The aggregate end-to-end pass rate is healthy and has been flat for three quarters.
The trigger measurement shows skill A firing on a large share of the tasks it should not, and skill B firing on none of the tasks it should.
The aggregate did not move because A's false fires produce passes on tasks the model would have passed anyway, and B's tasks were being passed without it.
Two opposite failures, one flat line.
Section 14 gives this shape a name and a decision.

---

## 5. The Evaluation Set: Representativeness, Size, Contamination

The trigger test, the counterfactual and the regression suite all consume the same object: a task set with labels.
Its quality bounds every measurement downstream, and it is the cheapest thing to get wrong because nothing fails loudly when it is wrong.

**Representativeness.** The set must look like production traffic, and production traffic is mostly boring.
A set assembled by asking "what are the hard cases?" over-weights the interesting tail and under-weights the routine majority that the skill will actually see.
For a bank's account-servicing catalogue, the representative set is dominated by routine balance and statement requests and contains a minority of disputes, closures and exceptions - and a set of nothing but disputes will show every skill in a flattering light, because the skill's procedure is exactly what dispute handling needs.
`rag/rag_evaluation_methodology_guide.md` section 6 owns test-set design, including sampling from real traffic and stratification; `llm_evaluation_frameworks_guide.md` section 16 owns evaluation data strategies.
The point to carry from both: sample the distribution, then deliberately add the tail as a *separate* stratum, so a tail failure cannot be averaged away by the boring majority.

There is a second representativeness problem specific to skills.
The set must include tasks where the skill **should not** fire, drawn from the *neighbourhood* of the skill's competence rather than from unrelated work.
Unrelated tasks are easy negatives and prove nothing: no description of a PDF-extraction skill will match a request to reconcile a ledger.
The useful negatives are the requests that sit just outside the skill's boundary - the ones a careless description would catch - because those are the false fires that occur in production.

**Size.** The vendor floor is explicit and small: the testing checklist asks for "At least three evaluations created", and the development sequence says to "Build three scenarios that test these gaps".
Three is a defensible authoring floor and an indefensible measurement floor, and the difference is arithmetic rather than opinion.

With three tasks, one task flipping moves the observed rate by a third of the scale.
The resolution of the instrument is coarser than any difference you would act on: a skill that improves three of ten tasks and a skill that improves one of three can post similar numbers, and neither number can be distinguished from noise at that sample size.
Three scenarios can support a *smoke test* - does the skill load, does the output have the right shape, does the script run - and a *sanity check on the instructions*.
They cannot support a rate, a comparison between two skills, or a claim that the skill helped.
The honest reading of the vendor floor is that it is calibrated to authoring (does this skill do the thing at all?) and not to evaluation (is this skill better than its absence?).

What the set needs to support, stated as requirements rather than as a number, because no power analysis was run here: enough tasks per stratum that a single flip does not move the headline; enough should-not-fire tasks that a false-fire rate is estimable at all; and separate reporting per stratum so that a hard-tail failure is visible.
The number that satisfies this depends on the variance of the task family, which is exactly the quantity you do not know before you measure - which is why the first pass is a pilot and the second pass is the measurement.

**Contamination is the silent failure.** A skill written from its own test cases scores well and generalises badly, and nothing in the score reveals it.
The mechanism is simple: the skill's instructions converge on the cases, the cases converge on the instructions, and the evaluation measures the convergence.
The score goes up monotonically as the two are co-authored, which reads as progress.

Three routes, and they are worth naming separately because each has a different guardrail:

1. **The author writes the skill from the cases.** The instructions encode the specific inputs, phrasings and edge cases in the set.
   Guardrail: author from production traces and domain documents, and hold out a portion of cases the author never sees.
2. **The cases are written by reading the skill.** The set adopts the skill's vocabulary, so a request phrased the way a real user would phrase it does not appear.
   Guardrail: write cases from user language - tickets, call transcripts, chat logs - before the skill exists, and never edit cases to match the skill's wording.
3. **The same person owns both, and the set converges on the skill's wording.** No single decision is wrong; the drift is in the iteration.
   Guardrail: separate authorship, or at minimum a review step where someone who did not write the skill checks whether the cases would pass without it.

SCAFFOLD (arXiv:2611.23990, 18 Nov 2026, preprint) names the deeper version of the problem: "evaluations may inherit the same erroneous specification".
Contamination is usually described as the test leaking into the artefact; SCAFFOLD's point is that the specification itself can be wrong, in which case a clean, uncontaminated, well-sized evaluation still certifies the wrong procedure.
Its abstract lists the family: "Tests may cover only observable contract clauses, outcome oracles may be absent, evaluations may inherit the same erroneous specification, and permissions or dependencies may change between validation and invocation." No task set can detect a specification error it was built from, which is why the human review of the *procedure* - owned by `agent_skills_vs_multi_agent_systems_guide.md` section 11.1 - cannot be replaced by evaluation.
The two are complements, not substitutes.

**A note on sequencing.** The vendor guidance "Create evaluations BEFORE writing extensive documentation" is a genuine anti-contamination control, and it should be read as one.
Cases written before the skill exists cannot encode the skill's wording, because there is no wording yet.
The tension is that the documented record format presumes the skill is supplied in the `skills` field, so the mechanics of running the case assume the artefact is already there.
The resolution is procedural: author the cases and their expected behaviour from user-side evidence first, freeze them, then write the skill against them, then never edit the frozen set to make the skill pass.
Section 13 makes the violation of that last rule its first failure mode.

---

## 6. Judges and Executable Checks

Two instruments grade a skill evaluation, and they have different failure modes.
Choosing the wrong one is a design error that no amount of sample size repairs.

**What a model judge can decide.** A rubric-driven judge is good at the things that require reading: whether a procedure's steps are present in the output, whether the output satisfies a written standard, whether a response is grounded in the provided files, whether the tone and structure match a policy.
SkillCoach's four dimensions - skill selection, following, composition, grounded reflection - are exactly this kind of judgement, and the paper's claim that rubrics "expose failures hidden by final accuracy" is a claim about process grading, which is the judge's home ground.

**What a model judge cannot decide.** Two things, and both matter for skills.
First, whether the procedure itself was the right one: that is a normative question about policy, owned by the domain reviewer, not an observational question about the trace.
A judge can see that the procedure was followed; it cannot see that the procedure was worth following.
Second, whether a novel correct path should count: a judge anchored to a reference behaviour will mark down a solution that reaches the right outcome a different way, which is precisely the behaviour a good agent sometimes exhibits.
For a skill catalogue, where the point is to encode a *required* procedure, the second limitation is often acceptable - you want the documented path - but it must be a decision, not an accident of rubric design.

**When a check must be deterministic.** If a property can be checked by a program, check it with a program.
File exists; field populated; schema valid; value within range; script exit code zero; record count matches; extracted text contains the required identifier.
Deterministic checks are cheap, perfectly reproducible, and immune to judge variance, so the design rule is: **make the deterministic set as large as possible, and use a judge only for the residue that requires reading.** A guide that reaches for a judge to verify that a file was written has chosen the expensive, noisy instrument for a job a filesystem call performs exactly.

The residue is real, though, and it is where skills live.
"Did the agent apply the dispute procedure rather than the complaint procedure?" is not a filesystem check.
"Did the summary omit the sanctioned counterparty?" might be, if the identifier is known; "did the summary characterise the risk accurately?" is not.

**The self-grading conflict.** A model judge grading a skill it could have written, or that was written with its help, has a conflict of interest, and it is not hypothetical: the vendor's own development loop uses a Claude instance to author the skill and other instances to test it.
That is a reasonable authoring practice and an unacceptable evaluation practice if the same model family, at the same version, both writes and grades.
The conflict is not that the judge is dishonest; it is that a judge tends to find a procedurally familiar output correct, so the bias runs toward the skill's own style.

Manage it, do not ignore it.
Four controls, in increasing cost: an **independent judge** with a rubric written before the skill; a **different model family** as judge, which removes the shared-style bias at the price of a judge that may misunderstand the domain; a **human spot-check** on a sample, which is the only control that can catch a specification error; and **held-out cases** the skill's author never saw, which is the only control that catches contamination rather than bias.
No single control covers all four threats, and a programme that uses only one should say which threat it is accepting.

**Automated judgement of the artefact is itself unreliable.** A security aside, used once: the hub-detector study (arXiv:2611.30913, 23 Nov 2026, preprint) evaluated four hub-adopted and two community malicious-skill detectors over 1,477 skills from seven datasets, and reports that the best by overall F1 "still misses 4.9% of malicious skills and incorrectly flags 17.8% of benign skills".
Those are the authors' reported figures on their datasets, not a general false-positive rate for detectors everywhere.
The structural lesson is what transfers: judging a skill artefact automatically is hard enough that the best available tool is wrong in both directions at material rates, so a pipeline that gates on an automated verdict without a review step is gating on a noisy classifier.
Section 13's guardrails assume a human in the loop for anything that blocks a release.

One reproducibility requirement belongs here rather than in section 10: the judge is part of the instrument, so its model, version and rubric must be pinned and recorded with the result.
A judge that silently upgrades is an instrument that silently recalibrates, and every score in the baseline becomes incomparable to every score after.

---

## 7. Regression: Affected and Protected

A skill update must be shown not to break what worked.
That sentence contains a precondition that is usually missed: you can only show it if you kept the earlier set, and only if the earlier set recorded which tasks were *supposed to keep working*.

**Affected and protected tasks.** LifecycleSkillBench / CoordinateClosure (arXiv:2611.39662, 29 Nov 2026, preprint) states the problem: "an update that fixes today's failure can silently break working behavior and propagate errors into future tasks." The protocol's response is to pair "reproducible environmental changes with affected and protected tasks" and track "recovery, retention, and error propagation across updates".
The pairing is the design contribution: **affected** tasks are the ones the update is meant to fix, and **protected** tasks are the ones it must not break.
A regression suite with only affected tasks measures whether the fix worked.
It cannot measure whether the fix cost anything, because the cost shows up on the tasks nobody re-ran.

The authors report, in their own controlled development experiment on their protocol, first-pass state-check acceptance rising from 68.8% to 98.4% for Qwen3.7-Plus and from 76.6% to 85.9% for GLM-5.2, 64/64 positions preserved versus 56/64 for whole-state rewriting, and recorded tokens falling from 958,833 to 42,225 (a 95.6% reduction).
Those are their numbers, on their tasks, in their harness.
They are cited here as an existence proof that affected/protected pairing is measurable and that the protected arm can discriminate between methods - not as an expectation for any other catalogue.

**Why the unit of regression is the catalogue, not the skill.** A descriptor edit changes when the *whole catalogue* fires.
`agent_skills_vs_multi_agent_systems_guide.md` section 11.2 makes this argument: a change to one skill's description is a change to the selection problem for every skill whose description overlaps it, and a change to one procedure owner's body can shift triggering for others.
So the regression suite for a descriptor edit must include the trigger tests of the *neighbouring* skills, not only the edited one.
A skill-level regression suite will report a clean pass on a change that has broken a neighbour, because the neighbour's tasks were never in scope.

This is the most common structural error in skill regression, and it is invisible in the test report: the report says "skill A: 40/40", which is true, and says nothing about skill B, which now fires on A's tasks and fails them.

**What each side of the suite needs.**

| Suite component | Contents | Failure it catches |
|---|---|---|
| Affected | Tasks the update targets, with expected behaviour | The fix did not work |
| Protected | Tasks that passed before, were not targeted, and must still pass | The fix broke something else |
| Neighbour trigger | Tasks where a neighbouring skill must fire, run with the full catalogue | The descriptor edit stole a neighbour's traffic |
| Boundary negative | Neighbourhood tasks where nothing should fire | The new description is over-broad |

The protected arm is the one that requires discipline before the change: the tasks must have been recorded as passing, on a pinned model and skill version, or "protected" is an assertion rather than a baseline.
That is why regression and reproducibility are the same problem seen from two sides, and why section 10 treats the stored result as the regression baseline rather than as a report.

**The behavioural-drift connection.** A skill update that changes behaviour without changing the outcome is a drift event, and `ai_agent_drift_guide.md` owns the detection of it: section 3 the types, section 5 the detection methods, section 6 the measurement framework.
This guide does not re-derive drift.
The specific point to carry there is that a skill version is a drift *cause* that the drift guide's generic machinery will see as an unexplained shift unless the version is recorded against the run - which is the auditability problem of section 11 arriving early.
---

## 8. Cost Accounting: The Context Tax

A skill is not free when it is idle.
That is the single most counter-intuitive fact about the artefact, and it is documented: Level 1 metadata - the `name` and `description` - is "Always (at startup)", at "~100 tokens per Skill".
The vendor frames this as a benefit, and per skill it is: "you can install many Skills without context penalty: until a Skill is triggered, only its name and description occupy context." Read the same sentence as an accountant and it says something else.
The charge is small per skill and linear in the number of skills, which means it is never small for a library.

| Layer | Vendor figure (2 Dec 2026) | When charged | How it scales |
|---|---|---|---|
| **Level 1: metadata** | "~100 tokens per Skill" | Always, at startup, on every request | Linear in catalogue size: the standing charge |
| **Level 2: body** | "Under 5k tokens" | When the skill is triggered | Per fire, so it multiplies with false-fire rate |
| **Level 3+: bundled resources** | "None until accessed" | When a file is read by the model | Per read, and a single skill can read several |
| **Scripts** | "the script code itself never enters context" | Only the script's output enters | Converts context cost into output cost |

Four consequences follow, and they are the substance of this section.

**The standing charge is a catalogue tax.** Take the vendor's unit figure as a unit and do arithmetic on it - this is arithmetic on a documented number, not a measurement of any deployment.
Twenty skills at roughly 100 tokens each is roughly 2,000 tokens of metadata present on every request, whether or not any of them fires.
One hundred skills is roughly 10,000.
Set that against the documented body budget: a single triggered skill is "under 5k tokens".
A hundred-skill catalogue therefore carries, in idle metadata, more context than two fired skills' worth of instructions - before the task, before any tool call, before any file.
No measurement stands behind these totals; the multiplication is the point, and the unit is the vendor's.

**The body charge is per fire, so it compounds with trigger error.** The body loads when the skill fires, and it loads on *every* fire, including the wrong ones.
A skill with a 4k-token body that fires on unrelated traffic is charging 4k tokens to requests that did not need it.
This is where section 4 and this section are the same problem: a false-fire rate is not only a correctness defect, it is a line item.
And because the false fire usually produces a plausible pass, the cost is invisible in the quality metric and visible only in the token bill.

**Bundled resources are the second charge, and the one nobody models.** "None until accessed" is true and slightly beside the point: the model accesses them precisely when the skill is doing its job, so the cost arrives at the moment of maximum context pressure.
A skill that says "read `references/schema.md` before proceeding" charges the body plus the reference, both live at once, in the middle of a task that also needs its own working state.
This is where the context tax meets `agent_harness_engineering_guide.md` section 4: the skill's own instructions consume the budget the task needs to reason, and the failure looks like a reasoning failure rather than a skill cost.

**Scripts are the cheap path, and the design lever.** Because "the script code itself never enters context" and only output does, pushing deterministic logic into a bundled script converts a large context cost into a small output cost.
A skill that inlines a 300-line procedure costs 300 lines of context on every fire; the same skill that ships the procedure as a script and instructs "run `scripts/check.py` and act on its output" costs the instruction lines plus the output.
The design rule that follows: **anything deterministic belongs in a script, anything requiring judgement belongs in the body**, because the body is charged per fire and the script is not.

**Latency is the third channel, and it is billed in round trips.** A triggered skill adds tool calls before the task work begins: a read of `SKILL.md`, possibly a read of a reference or two, possibly a script execution, each a round trip to the sandbox and back.
The metadata match itself is not a separate call - it happens inside the model's turn - but everything after the match is.
So the latency shape of a fired skill is a step function: baseline task latency, plus one to three round trips, plus the tokens of the body and any resources.
A skill that halves the number of reasoning steps but adds two file reads may be latency-neutral; a skill that adds four reads to save one step is a latency regression that the quality metric will never show.

**Report it as a trade, not a win.** The unit of reporting is a triple:

```
quality: +delta   context: +tokens   latency: +round-trips
```

A skill that improves quality and doubles the context it consumes is a trade that someone must accept, not a success that gets announced.
The decision needs a budget: who owns the context ceiling for a request, and what is the library allowed to spend of it?
Without that owner, every positive delta is installed and the ceiling is discovered by failure.
This is the same public-goods problem as section 3 with a different currency: the skill owner captures the quality gain, the library absorbs the context bill.

**Cost must be measured, not assumed, and it must be measured per model.** The science-gateway study (arXiv:2611.31480, 23 Nov 2026, preprint) reports that across 21 open-weight models on 17 tasks, "the five highest-scoring models are close in quality after one trial per task, and their median response times differ twelvefold".
Twelvefold, as the authors report it, on their tasks.
The lesson for cost accounting: latency is not a property of the skill but of the skill-model pair, so a latency figure measured on one model is not transferable, and the cost column of the triple is a function of the model version as much as the artefact.

---

## 9. The Catalogue Problem: Overlap, Precedence, Orphans

At small N, trigger precision is a per-skill property.
At large N it is a catalogue property, and the catalogue has no arbitration rule.
The vendor documentation is explicit about the scale and silent about the tie-break: "Claude uses it to choose the right Skill from potentially 100+ available Skills." One hundred descriptions, one request, no documented ranking, no documented precedence, no documented conflict resolution.
That silence is not a criticism of the product - a semantic match over prose is a reasonable design - but it is a hard constraint on evaluation, because it means the selection outcome is a property of the whole candidate set at once.

`rag/rag_evaluation_methodology_guide.md` section 2 owns retrieval metrics, including precision@k and recall@k, and this section borrows them rather than re-deriving them.
The mapping is direct and worth stating once: the request is the query, each skill's `description` is a document, the catalogue is the index, and selection is retrieval with k effectively equal to one, because a fired skill's body occupies the context and a second fired skill competes with it.

The mapping has one disanalogy that changes the metric.
In retrieval, returning two relevant documents is usually fine - the reader uses both.
In a skill catalogue, firing two skills is a conflict: both bodies load, the token charge doubles, and if their procedures disagree the model must adjudicate between two sets of instructions it was told to follow.
So precision@1 is the operative measure, and recall@k matters only for the prior question of whether any correct skill was in the candidate set at all.

**Three catalogue-level defects.**

**Overlap.** Two descriptions match the same class of request.
Nothing in the format arbitrates, and `agent_skills_vs_multi_agent_systems_guide.md` section 11.1 already names overlap as a catalogue-level review task.
The tell is that the same request produces different selections across runs, or across models - the selection is decided by whichever description the model weights higher that time, which is a coin-flip dressed as routing.

**Precedence.** Nothing states which skill wins when two match.
There is no documented ordering, no priority field, no explicit conflict resolution.
In practice precedence is emergent from description wording: the more specific-sounding description tends to win, which means precedence is being set by whoever wrote the most assertive prose, not by the procedure owner who should own the boundary.

**Orphans.** Skills installed and never selected.
An orphan is indistinguishable from a missing skill in the outcome data and costs its metadata on every request regardless.
At scale, orphans accumulate silently: a skill is added for a workflow that was later retired, its description no longer matches anything, and it sits in the catalogue charging tokens and widening the candidate set for every other selection.

**Three catalogue metrics, defined so they can be recomputed.**

| Metric | Definition | What it detects |
|---|---|---|
| **Selection accuracy** | Over a labelled set where `expected_skill` is unique, the share of runs where the loaded skill equals the expected one | Wrong-skill fires, including the plausible-neighbour case |
| **Ambiguity rate** | Two components: the share of labelled requests where more than one skill is a defensible match (human label), plus the share of repeated identical runs where the selected skill differs | Overlap, and nondeterministic selection |
| **Orphan rate** | The share of installed skills with zero recorded fires over a defined window | Dead weight, and descriptions that never match real traffic |

All three require two things the guide has already argued for and cannot assume: a labelled set with `expected_skill` (section 4), and a record of which skill loaded per run (section 11).
Without the second, the orphan rate is unmeasurable and the ambiguity rate's nondeterminism component is invisible.

**The stability property that makes catalogue metrics awkward.** Adding a skill changes the fire rate of every skill it overlaps with.
There is no such thing as a per-skill trigger number that survives a catalogue change, which is why section 7 insists the regression suite is catalogue-level.
The practical consequence: report trigger metrics with a catalogue version stamp, exactly as you would report a model metric with a model version.
A trigger accuracy figure without the catalogue it was measured against is a number about a set that no longer exists.

**What the remedy looks like, and it is editorial.** Because the format has no arbitration field, mutual exclusivity has to be written into the descriptions: each one states its boundary, not only its competence - "use for X; do not use for Y, which is skill Z's territory".
That is a description-writing discipline, owned jointly by `agent_tool_routing_guide.md` section 4 and the catalogue review in section 11.1, and it is only verifiable by the ambiguity-rate measurement above.
The catalogue also needs a named owner with the authority to retire orphans and to reject a new skill that overlaps an existing one, because the alternative is that the catalogue grows by accretion and the selection problem degrades with every addition.

---

## 10. Reproducibility

An evaluation you cannot re-run is an anecdote.
That is not a rhetorical flourish; it is the operational definition of evidence, and it is the reason the audit argument in section 11 has anything to stand on.

A skill evaluation has more things to pin than a model evaluation, because it has a second artefact in the loop.
The table is the checklist.

| Dimension | What must be pinned | Why it changes the result |
|---|---|---|
| **Model** | Exact model identifier and version, not the family name | Effectiveness is model-relative by the vendor's own statement; a family name spans versions with different behaviour |
| **Sampling** | Temperature and any exposed sampling parameters, seeds where the API exposes them | Trigger selection and output both vary with sampling; an unpinned temperature makes the ambiguity rate unmeasurable |
| **Skill version** | The custom version id (`skver_...`) or the dated version; never `latest` | `latest` is a pointer, not a version: it cannot answer "which one ran" |
| **Catalogue** | The full set of installed skills and their versions | Selection is a property of the candidate set; a trigger number is meaningless without it |
| **System prompt** | The harness prompt, verbatim, with a hash | The harness prompt competes with descriptions for the model's attention and changes selection |
| **Tool set** | The tools exposed to the model | Adding a tool changes routing behaviour, and a skill's procedure may assume a tool that is absent |
| **Runtime** | Sandbox assumptions: network, package installation, filesystem | On the API, Skills require the code execution tool, and the sandbox has no network access and no runtime package installation |
| **Task set** | The labelled tasks, labels, files and hashes | The set is the instrument; an edited set is a new instrument |
| **Judge** | Judge model, version and rubric text | A silently upgraded judge recalibrates every score after it |

**The runtime row deserves its own paragraph**, because it is where a skill evaluation most often produces a false negative that gets blamed on the model.
If a skill's procedure assumes it can install a package and the sandbox forbids runtime installation, the skill fails, the task fails, and the recorded cause is "the model could not do it".
The science-gateway paper names the general form of this error: "evaluation failures can be mistaken for model failures" (arXiv:2611.31480, 23 Nov 2026, preprint).
Its setting is open-weight models evaluated with skills written for a frontier model, over 21 models and 17 tasks, where it also reports repeated scores of 0.76 on workflow building against 0.82 for Claude - the authors' figures on their tasks, cited to make the point that a skill-model mismatch is a real and measurable failure mode, not to rank the models.

**The control must be enforced, not requested.** The same paper reports that "In a controlled ablation, an initially significant effect disappeared when the restrictions were properly enforced." That single sentence is the most important reproducibility finding available here, and it generalises beyond its setting: an agent operating within its privilege domain can route around an experimental control that is merely stated.
If the absent-arm is implemented by telling the agent "do not use the skill", the agent may read the skill anyway - the file is there.
The absent-arm must uninstall it.
If the control is "no network", the control is a sandbox with no network, not an instruction saying so.
The harness enforces; the prompt only requests.

This has a direct consequence for section 3's counterfactual: the "skill absent" requirement is a *runtime* requirement, not a prompt requirement, and a counterfactual implemented as an instruction is not a counterfactual.
It also has a consequence for section 4's trigger test: "the skill did not fire" must be established from the loader, not inferred from the fact that the output does not look like the skill was used.

**What reproducibility does not fix.** Pinning makes a result re-runnable; it does not make it valid.
A pinned evaluation of a contaminated set reproduces the contamination exactly.
That is why sections 5, 6 and 10 are three separate controls against three separate threats, and why a programme that pins everything and holds nothing out has achieved auditability without achieving evidence.

---

## 11. Auditability: The Run Record and the Banking Angle

The question an auditor asks is narrow and answerable in principle: **which skill version ran on which task, and is the evidence an artefact or a re-derivation?**

The distinction is the whole section.
An **artefact** is a record produced at run time that names the version - a request field, a log line, a signed event.
A **re-derivation** is an argument constructed afterwards from whatever survived: the transcript contains a block of instruction text, someone recognises it as version 3 of a skill, and the provenance is inferred.
A re-derivation is not worthless, but it is an opinion about evidence rather than evidence, and it degrades every time the text is edited.

**The honest finding is that most skill deployments cannot answer the question.** The reason is structural rather than careless.
A skill enters the run as content: the body is read into context, so the transcript shows instructions or a bash `cat` of a path.
Neither names a skill id or a version.
The run record therefore contains the *effect* of the skill and not its *identity*.
Presented with the transcript, an auditor can see that a procedure was followed; they cannot see which version of which artefact supplied it, and they cannot distinguish a skill body from a paragraph the harness prompt happened to include.

**What the vendor's audit trail does and does not prove.** The Skills API guide documents that when the Compliance API is enabled, its Activity Feed "records the creation and deletion of Skills and Skill versions", and warns that "Operations that occur while the Compliance API is off aren't recorded and can't be recovered." That is a genuine control and it answers a real question: *did version 4 exist, when was it created, when was it deleted, and who did it.* It is **management-plane evidence** - evidence about the lifecycle of artefacts.

It is not **run-plane evidence** - evidence about what a particular task execution read.
To say it precisely: the Compliance API audit trail records the creation and deletion of skill versions; it does not, by that description, record that a given request loaded a given version.
The two are different claims, and conflating them is the most likely audit failure in a skill programme, because the trail looks like the answer and is not.
The distinction matters most in the case an auditor actually cares about: a customer outcome that was wrong, on a date, under a procedure that was edited the following week.
The lifecycle record says version 3 was live that week.
It does not say this run used version 3 rather than version 2, or a local copy, or nothing at all.

**What run-plane evidence would require.** Three items, and only the first is documented:

1. **A request-level skill reference.** The API request carries `container.skills` with up to 20 entries, each with a `type`, a `skill_id`, and an optional `version` - custom versions are `skver_...` ids or `latest`, and Anthropic-provided skills use date-based versions.
   If the request names an id and a version, the *input* side of the run is pinned in the request payload, which is an artefact.
2. **A per-run record of what actually loaded**, with the resolved version and the token counts per level.
   Whether any product surface records this per run was not established in this research - it is listed in section 16 as an open question, not asserted either way.
3. **The test evidence bound to the same pair.** The evaluation results keyed by the skill version and model version they were produced on, so the claim "this version was tested" is checkable against the claim "this version ran".

Item 3 is where most programmes are weakest, and it is a documentation discipline rather than a product capability: results stored without a version key are unattributable the moment a second version exists.

**`latest` is unauditable by construction.** A version value that means "whatever is current" cannot answer "which one ran", because its referent changes over time.
Any deployment that ships with `latest` in the request has, by that choice, given up the run-plane answer for as long as it keeps the setting.
This is a one-word configuration decision with an audit consequence, which makes it exactly the kind of thing that is missed.

**The banking angle.** In a regulated process, a skill is closer to a policy document than to a prompt, because it prescribes the procedure that produces a customer outcome.
That framing is not rhetorical: it determines the evidence standard.
A policy document is expected to be versioned, approved, and retrievable *as of* a date, and a decision taken under it is expected to cite the version in force.
`llm_evaluation_vs_validation_guide.md` section 5 owns the regulated validation context and the eval/validation distinction; the point to carry is that validation asks whether the thing is fit for purpose and whether that fitness was demonstrated, which is a stronger claim than whether the evaluation passed.

**The standard to aim at.** SCAFFOLD (arXiv:2611.23990, 18 Nov 2026, preprint) proposes a **Warranted Reuse Claim**: "a defeasible, claim-specific authorization tied to a versioned skill, target context, evidence, assumptions, and identified defeaters".
Read the elements against the three items above and the mapping is close to exact - versioned skill, the context it is claimed for, the evidence, the assumptions, and the conditions that would defeat the claim.
The paper's own framing of the requirement is the audit question in one sentence: "An agent skill that succeeded yesterday may be executable today without being justified for reuse today."

Two honesty notes on SCAFFOLD, because it is a proposal and not a product: the authors state that the paper offers "not an implemented verifier, empirical superiority result, or proof of universal agent safety".
So it is cited here as a *specification of what the evidence should contain*, which is its contribution, and not as a mechanism anyone can deploy today.
The gap between that specification and a run record that names a skill version is the gap this section has described, and closing it is mostly engineering and process, not research.
---

## 12. The Tooling Landscape, Structurally

This section names no products and ranks nothing.
The question it answers is structural: what must a tool be able to do before it can support the three axes at all?
A tool that cannot answer these seven questions is not an evaluation tool for skills, whatever else it does well.

| Capability | Why the axis needs it | What its absence forces |
|---|---|---|
| **Store a labelled task set with an expected skill** | Trigger precision cannot be measured without a `should_fire` and `expected_skill` label per task | The evaluation degrades to outcome-only, because the vendor record format has no trigger field |
| **Run the task set with the skill absent** | The counterfactual is a second arm, and the arm must be enforced at runtime | The delta is never computed, and "it helped" becomes an assertion |
| **Pin model and skill versions per run** | A result is only attributable to a pair of versions | Results accumulate without a referent; regression cannot distinguish a skill change from a model change |
| **Capture whether, and which, skill loaded** | The trigger layer and the orphan rate both depend on it | False fires and orphans are invisible; only the outcome is known |
| **Score process and outcome separately** | The thesis requires the two to be distinguishable | A pass containing a selection error is recorded as a success |
| **Store results as a regression baseline** | Regression needs the earlier run, not just the earlier verdict | Every release is evaluated against a memory, and protected tasks cannot be protected |
| **Report token and latency deltas** | Cost is the third axis, and it is per request | Quality wins are reported without their price, and the catalogue tax is discovered by failure |

Read the table as categories rather than products, because the market currently splits the job across four kinds of tool and no single kind covers all seven.

**Evaluation harnesses** own the labelled set, the scoring, and the stored result.
`rag/deepeval_guide.md` section 4 owns the test-driven evaluation pattern and section 6 the CI/CD integration; `llm_evaluation_frameworks_guide.md` section 15 owns CI/CD integration and section 3 the approaches.
These are the natural home for the task set and the scoring, and the gap is usually the two skill-specific fields: none of the harness patterns in those guides anticipate a label for "which skill should have fired", because the pattern predates the artefact.

**Observability and trace platforms** own the run record: what the agent read, which tools it called, what it spent.
`agentops_guide.md` section 3 owns observability, section 4 evaluation in production and section 5 monitoring.
This is the only category that can plausibly supply run-plane evidence of a loaded skill, and whether a given platform surfaces a skill identifier is a per-platform question this research did not settle.

**Registries and management planes** own the version inventory: what exists, what version, who owns it, when it was retired.
The vendor's own console and versioning endpoint are the reference example, and the Compliance API's Activity Feed is the audit surface for it.
This category answers the lifecycle question and, as section 11 argues, not the run question.

**Cost accounting** is usually not a tool at all but a query over the trace store: tokens in, tokens out, tokens of skill metadata if the loader exposes them, round trips and wall-clock.
The measurement is cheap once the run record exists, which is why cost is the axis most often missing despite being the easiest to add to an existing trace pipeline.

**The gap that no category currently fills** is the join: a single record that ties a *run* to a *skill version* to a *verdict* to a *token count*.
Registries know versions but not runs; traces know runs but often not versions; harnesses know verdicts but not which skill loaded.
The integration is the work, and it is integration rather than invention - each of the four categories has the data, and none of them owns the key that joins them.

A build-versus-buy note, briefly: the harness and the trace store are commodity; the labelled set is not.
The labelled set is domain knowledge - which requests are in the skill's neighbourhood, which are boundary negatives, which skill is expected - and it cannot be bought, because it encodes the institution's own procedure boundaries.
A programme that buys a tool and does not author the set has bought an instrument with no sample.

---

## 13. Eight Failure Modes

The table is the index; the notes after it are the substance, because the guardrail is what differs between them.
Each mode is stated as Symptom / Cause / Guardrail.

| Mode | Symptom | Cause | Guardrail |
|---|---|---|---|
| (a) Tuned to its own test set | Score rises with every iteration; production does not | The skill and the set were co-authored | Frozen held-out set, authored before the skill |
| (b) Pass rate hides a trigger failure | Aggregate is flat and healthy; the library is not | Two trigger errors offset in the mean | Trigger metrics reported separately from outcome |
| (c) Judge grades its own output | Scores are stable and flattering; audit disagrees | Author and judge are the same model, or kin | Independent judge, different family, human spot-check |
| (d) Fires on everything | Good outcome score, rising token bill | Description states competence but not boundary | Boundary negatives in the trigger set; false-fire rate as a gate |
| (e) Breaks a neighbour | The edited skill passes; another regresses | Regression suite is skill-level, not catalogue-level | Neighbour trigger tests in every descriptor change |
| (f) Evaluation nobody kept | "We tested it at launch" | Results not stored against a version | Results are artefacts, keyed by model and skill version |
| (g) Library past the point of trust | Nobody can say what will fire | Accretion without an owner or a retirement path | Named catalogue owner; orphan rate as a standing metric |
| (h) No baseline at all | The skill's value is asserted, never measured | The counterfactual was deferred as too expensive | Baseline established once per model version, and re-used |

**(a) The skill tuned to its own test set.** The symptom is the most deceptive in the list because it looks like progress: every iteration improves the score, the author is productive, and the numbers are real.
The cause is co-authorship - the skill was written while looking at the cases, and each edit moved the instructions closer to their wording.
The guardrail is structural, not disciplinary: a portion of the set must be frozen before the skill is authored and never shown to the author, and the reported score must be the held-out score.
A programme that reports only the score it optimised against is reporting the training loss and calling it generalisation.

**(b) The pass rate that hides a trigger failure.** The aggregate stays flat while the library degrades in two directions at once: one skill fires on unrelated traffic and produces plausible passes, another never fires and the model proceeds unaided on tasks it happens to pass.
The two errors cancel in the mean, so the mean is the one number that cannot see either.
The guardrail is to report trigger precision and outcome on separate lines, never a combined "accuracy", and to treat a flat aggregate alongside a changed trigger profile as a warning rather than a reassurance.

**(c) The judge grading its own output.** The symptom is a stable, generous score that a human reviewer disputes on inspection.
The cause is that the same model family authored the skill and grades the result, so procedural familiarity reads as correctness - the vendor's own loop, which uses one instance to write and others to test, makes this the default outcome rather than an unlikely one.
The guardrail is a judge whose rubric was written before the skill, ideally on a different model family, with a human sample.
The point is not that the judge lies; it is that it agrees with itself, and agreement is not accuracy.

**(d) The skill that fires on everything.** The symptom is a healthy outcome score and a token bill that climbs quarter over quarter, with no single request obviously at fault.
The cause is a description that states the skill's competence but not its boundary - it says what it does and never says when not to use it, which is the half of the vendor's own instruction that gets dropped.
The guardrail is the false-fire rate as a release gate, measured on boundary negatives drawn from the skill's neighbourhood, with the full catalogue installed so that competition exists.

**(e) The update that breaks a neighbour.** The symptom is a clean pass on the changed skill and a quiet regression somewhere else, discovered later by a user.
The cause is a skill-level regression suite: the edited skill's tasks all pass, and the tasks that would have caught the neighbour interaction were never in scope.
The guardrail is the catalogue-level suite of section 7 - affected, protected, neighbour-trigger and boundary-negative - with the descriptor edit treated as a change to the whole selection problem.

**(f) The evaluation nobody kept.** The symptom is the phrase "we evaluated it before launch", offered in good faith and unverifiable.
The cause is that the evaluation was an event rather than an artefact: results were read, acted on, and not stored against the versions that produced them.
The guardrail is to treat the result file as a deliverable with a key - model version, skill version, catalogue version, task-set version - so that the next release can diff against it.
Section 10's checklist is the schema.

**(g) The library grown past the point where any single skill can be trusted to fire.** The symptom is that no one in the organisation can predict which skill a given request will load, including the people who wrote them.
The cause is accretion without ownership: skills added by different teams, descriptions written to be persuasive rather than exclusive, orphans never retired, and no arbitration rule anywhere in the format.
The guardrail is a named catalogue owner with the authority to reject overlaps and retire orphans, plus a standing ambiguity rate.
At a hundred skills the selection problem is a governance problem, and it does not solve itself by adding more descriptions.

**(h) The skill with no baseline.** The symptom is an assertion of value - "this skill improves handling" - with no comparison arm behind it.
The cause is section 3's economics: the counterfactual is a second full evaluation with a private cost and a shared benefit, so it is deferred, permanently.
The guardrail is to make the baseline cheap and reusable - one no-skill arm per model version and task set, shared across every skill that targets it - and to treat a skill without a baseline as an unvalidated change rather than a shipped improvement.

Two structural observations close the section.
First, six of the eight modes are invisible to an outcome-only evaluation, and the two that do surface - a judge grading its own output, and a neighbour regression caught by an aggregate - appear as a number that is wrong rather than missing. That is the thesis restated as a failure catalogue: the instrument that is cheap is blind to almost everything on the list.
Second, none of the guardrails is a better metric.
Each is a *second measurement* - a held-out set, a separate trigger line, an independent judge, a protected arm, a stored artefact, an owner, a baseline.
That is why the cost of evaluation is what it is, and why section 3's economics, not anyone's discipline, is the binding constraint.

---

## 14. Cymbal Bank: When the Aggregate Hides the Trigger

> **This section is explicitly fictional and illustrative.** Cymbal Bank is the fictional institution used across this repository as the worked example, and it is the only institution named in this guide. The library, the procedures and the decisions below are invented to show the shape of a result. **No figure in this section is a measurement**, and no percentage is given, because inventing one would be the exact error the section describes.

### 14.1 The setup

Cymbal Bank's account-servicing agent carries a skill library for servicing procedures: statement reconstruction, disputed-transaction intake, account-closure handling, standing-instruction changes, dormant-account reactivation, and the exception paths around each.
The library grew over several quarters, one workflow at a time, each skill added by the team that owned the procedure.

The evaluation in place is a quarterly end-to-end pass rate over a task set drawn from servicing tickets.
It is a real measurement, competently run, and it has been stable and healthy for four quarters.
On the strength of that stability, and of individual teams reporting that their procedures were now documented and followed, the library was expanded twice.

### 14.2 What the trigger measurement showed

A separate exercise, run because a risk review asked a different question, labelled a sample of servicing requests with the skill that *should* fire and ran the full catalogue against them.
Three findings came back, and none of them was visible in the quarterly number.

**One skill fired on a large share of unrelated tasks.** The dormant-account reactivation skill - whose description emphasised "account status" and "reactivation of servicing" - matched a wide band of requests that merely mentioned an account state.
It loaded, its procedure ran, and on most of those requests the outcome was still acceptable, because reactivating nothing and reporting the account's status is a plausible response to a status question.

**Another skill never fired at all.** The standing-instruction change skill, whose description used the institution's internal jargon for the procedure, matched almost nothing that real customers or agents asked for.
Requests that needed it were handled without it, by the model's unaided competence, and most of them succeeded.

**The aggregate stayed flat.** The two errors pushed in opposite directions and cancelled.
The false fires added passes on tasks that would have passed anyway; the missed fires removed the procedure from tasks that mostly passed without it.
The quarterly number was, in the precise sense, true and uninformative.

### 14.3 Why the aggregate could not have shown it

The arithmetic is not subtle once it is written down, which is the point - it was never written down.
Let the task set contain tasks of three kinds: those the model passes with or without the procedure, those it passes only with it, and those it fails either way.
A false fire on the first kind changes nothing in the numerator and adds context and latency.
A missed fire on the second kind removes a pass.
If the library has one skill producing false fires on the first kind and another producing missed fires on the second, and if the volumes happen to be similar, the aggregate is the same number before and after both defects - and it is the same number whether the defects are present or absent.

An aggregate is a sum, and a sum cannot distinguish "no errors" from "equal and opposite errors".
That is not a flaw in the metric's construction; it is what a sum is.
The only instrument that separates them is a measurement that keeps the two error types on separate lines, which is section 4's labelled set with `should_fire` and `expected_skill`.

### 14.4 The decision

Cymbal's servicing committee had a choice between two gates for the next release.
The first was the one already in place: hold the aggregate pass rate at its current level and ship if it holds.
The second was to gate on trigger precision and a no-skill baseline, and to use the aggregate only as a regression check.

It chose the second, for three reasons that generalise beyond the example.

**The aggregate had already licensed the wrong decision twice.** Both library expansions were justified by a stable aggregate.
A gate that would have passed the same expansions is not a gate; it is a formality with a number attached.

**The trigger measurement was cheap relative to the counterfactual, and it found the defects.** It needed a labelled sample and a record of which skill loaded - no second evaluation arm, no judge, no additional model spend beyond the runs themselves.
The cheapest instrument found the failures that the expensive aggregate could not see, which is an argument for ordering the work by cost per defect found rather than by sophistication.

**The baseline was needed anyway, for a different reason.** The no-skill arm was not primarily a counterfactual for the library's value.
It was the only way to answer the question the risk review had actually asked: whether the procedures were doing anything, or whether the model was carrying the work and the library was documenting it after the fact.
Those are different claims, and only the second one can be made without a comparison arm.

So the gate became: no release if the false-fire rate on boundary negatives exceeds the agreed threshold; no release if any installed skill records zero fires over the window without a retirement decision; no release if the no-skill baseline on the target stratum is not measurably worse than the with-skill arm.
The aggregate stays in the pack as a regression check, with a note that it cannot detect offsetting trigger errors.

### 14.5 The amended thesis

The example amends the thesis in one respect and confirms it in another.
Confirmed: the three axes are not optional refinements.
Cymbal had an outcome measurement, competently run, and it was blind to both trigger defects at once - which is the thesis's first half, that an evaluation measuring only the result cannot tell a skill that helps from one that merely loaded.

Amended: the two trigger failure modes are not a detail of the trigger axis, they are the reason the axis exists, and they are *opposite in sign and invisible in aggregate*.
A skill that never fires is a skill that does not exist; a skill that always fires is worse than one that does not exist, because it displaces the right skill and spends context to do it.
Both can coexist in one library, both can produce passes, and their sum is a number that looks like health.
That is why the closing claim is about difference rather than result, and why it names two failure modes rather than one.
---

## 15. The Claims Audit

Every claim in this guide is marked.
The marks are the only non-ASCII characters in the file, and they mean exactly one thing each: ✅ the claim is directly supported by the cited source as quoted; ⚠ the claim is supported but conditional, attributed, or an inference rather than a measurement; ❌ the claim is rejected and appears here so that a reader can see it was considered and refused.
The Kind column distinguishes vendor documentation from a published specification, a preprint, documented practice in this repository, and inference by this author.
A preprint marked ✅ means the paper says it, not that it is true.

| # | Claim | Source | Date | Kind | Mark | Note |
|---|---|---|---|---|---|---|
| 1 | Skills load in three levels: metadata always at ~100 tokens, body under 5k when triggered, resources none until accessed | platform.claude.com overview | 2 Dec 2026 | vendor documentation | ✅ | Quoted figures; unit is per skill |
| 2 | The `description` is what the request is matched against and must state both what the skill does and when to use it | platform.claude.com overview | 2 Dec 2026 | vendor documentation | ✅ | Verbatim; the basis of section 4 |
| 3 | `name` max 64 chars, lowercase letters/numbers/hyphens, no XML, no reserved words; `description` max 1,024 chars, non-empty, no XML | platform.claude.com overview and best practices | 2 Dec 2026 | vendor documentation | ✅ | Two pages agree |
| 4 | Scripts run through bash and the script code never enters context; only output does | platform.claude.com overview | 2 Dec 2026 | vendor documentation | ✅ | The basis of the cost lever in section 8 |
| 5 | Many skills can be installed without context penalty because only name and description occupy context until triggered | platform.claude.com overview | 2 Dec 2026 | vendor documentation | ⚠ | True per skill; linear in catalogue size, so not true of a large library in aggregate |
| 6 | Custom skills do not sync across surfaces (claude.ai, API, Claude Code) | platform.claude.com overview | 2 Dec 2026 | vendor documentation | ✅ | A portability constraint on any evaluation claim |
| 7 | On the API, Skills require the code execution tool; the sandbox has no network and no runtime package installation | platform.claude.com overview | 2 Dec 2026 | vendor documentation | ✅ | The runtime row of section 10 |
| 8 | Evaluations should be created before extensive documentation; baseline measured without the skill is step 3 of five | platform.claude.com best practices | 2 Dec 2026 | vendor documentation | ✅ | Names the control arm as an authoring step |
| 9 | The documented evaluation record has exactly four fields - `skills`, `query`, `files`, `expected_behavior` - with no trigger field | platform.claude.com best practices | 2 Dec 2026 | vendor documentation | ✅ | Verified in the cached page; the section 4 finding |
| 10 | The testing checklist asks for at least three evaluations, tested with Haiku, Sonnet and Opus, on real scenarios | platform.claude.com best practices | 2 Dec 2026 | vendor documentation | ✅ | An authoring floor, not a measurement floor |
| 11 | Skill effectiveness depends on the underlying model, so test with every model you plan to use | platform.claude.com best practices | 2 Dec 2026 | vendor documentation | ✅ | Makes a stored baseline decay on upgrade |
| 12 | Claude chooses the right skill from potentially 100+ available; body should stay under 500 lines | platform.claude.com best practices | 2 Dec 2026 | vendor documentation | ✅ | Scale of the catalogue problem |
| 13 | Up to 20 skills per request; custom versions are `skver_...` or `latest`; Anthropic skills use date-based versions | platform.claude.com skills guide | 2 Dec 2026 | vendor documentation | ✅ | The pinning vocabulary of section 11 |
| 14 | With the Compliance API on, the Activity Feed records creation and deletion of Skills and Skill versions; operations while it is off are not recorded | platform.claude.com skills guide | 2 Dec 2026 | vendor documentation | ✅ | Management-plane evidence only; claiming run-plane would be ❌ |
| 15 | Final verifier success is too coarse, because an agent may pass while selecting distractor skills, skipping steps, composing workflows incorrectly or omitting checks | arXiv:2607.01874 | 2 Jul 2026 | preprint | ✅ | Quoted from the abstract |
| 16 | Decomposing evaluation into selection, following, composition and grounded reflection, with the verifier kept as a separate signal, distinguishes process quality from accidental success | arXiv:2607.01874 | 2 Jul 2026 | preprint | ✅ | The structural transfer is sound; the numbers are theirs |
| 17 | An update that fixes today's failure can silently break working behaviour and propagate errors into future tasks | arXiv:2611.39662 | 29 Nov 2026 | preprint | ✅ | The regression premise |
| 18 | Pairing affected and protected tasks tracks recovery, retention and error propagation across updates | arXiv:2611.39662 | 29 Nov 2026 | preprint | ✅ | The design this guide adopts |
| 19 | First-pass acceptance rose 68.8% to 98.4% and 76.6% to 85.9%; 64/64 positions preserved vs 56/64; tokens fell 958,833 to 42,225 | arXiv:2611.39662 | 29 Nov 2026 | preprint | ⚠ | Authors' controlled development experiment, not reproduced here, not generalisable |
| 20 | Evaluation failures can be mistaken for model failures | arXiv:2611.31480 | 23 Nov 2026 | preprint | ✅ | Quoted; the section 10 warning |
| 21 | In a controlled ablation, an initially significant effect disappeared when restrictions were properly enforced | arXiv:2611.31480 | 23 Nov 2026 | preprint | ✅ | Quoted; the enforce-don't-request finding |
| 22 | Across 21 open-weight models on 17 tasks, the top five are close after one trial per task and median response times differ twelvefold; 0.76 vs 0.82 on workflow building | arXiv:2611.31480 | 23 Nov 2026 | preprint | ⚠ | Their setting and tasks only; cited for model-relativity and latency spread |
| 23 | Skills written for a frontier model may not work with an open-weight model | arXiv:2611.31480 | 23 Nov 2026 | preprint | ✅ | Their stated finding |
| 24 | Analysis of skill revisions is hard because of prioritising failures, reconstructing case-level evidence and preserving context across revisions | arXiv:2611.28706 | 21 Nov 2026 | preprint | ✅ | Formative study with five developers; between-subjects study with 20 participants |
| 25 | Automated judgement of a skill artefact is unreliable: the best detector still misses 4.9% of malicious and flags 17.8% of benign skills | arXiv:2611.30913 | 23 Nov 2026 | preprint | ⚠ | Best of six detectors over 1,477 skills from seven datasets; their datasets |
| 26 | A skill that succeeded yesterday may be executable today without being justified for reuse today, and a Warranted Reuse Claim ties authorization to a version, context, evidence and defeaters | arXiv:2611.23990 | 18 Nov 2026 | preprint | ✅ | A proposal; the authors state it is not an implemented verifier |
| 27 | Evaluation sets can inherit the same erroneous specification, so tests may cover only observable clauses and outcome oracles may be absent | arXiv:2611.23990 | 18 Nov 2026 | preprint | ✅ | The contamination citation |
| 28 | Repository state: 11 files match the artefact pattern, 0 match "skill evaluation", 4 mention a skill library or registry, 320 match "skill" raw | this repository, `grep` at root | 2 Dec 2026 | documented practice | ✅ | Pre-existence baseline; including this guide the counts are 12, 1, 5 and 321 |
| 29 | Section 11 of the 819-line skills guide spans lines 569-613, exactly 45 lines | this repository, `awk` | 2 Dec 2026 | documented practice | ✅ | The gap this guide fills |
| 30 | A skill's value equals its pass rate | none | - | - | ❌ | Rejected: a pass rate cannot separate a skill that helped from one that merely loaded |
| 31 | A specific percentage of teams or libraries evaluate their skills | none | - | - | ❌ | Rejected as unmeasured; no such figure is asserted anywhere in this guide |
| 32 | A stable aggregate pass rate is sufficient evidence to expand a skill library | none | - | - | ❌ | Rejected: offsetting trigger errors leave the aggregate unchanged, as section 14 shows |
| 33 | Counterfactual evaluation is under-provided because its cost is private and its benefit is shared | this guide | Dec 2026 | inference | ⚠ | An inference from cost structure, explicitly not a survey |
| 34 | Most deployments cannot say which skill version ran on a given task | this guide | Dec 2026 | inference | ⚠ | Argued from the artefact's structure, not measured |

Three notes on how to read the table.
First, the ⚠ rows are not weaker evidence; they are evidence with a boundary drawn around it, and the boundary is the useful part - row 19 is the only place in this guide where a large improvement figure appears, and it appears attached to a protocol, a harness and the word "controlled".
Second, the ❌ rows exist because a reader will otherwise assume the guide endorses the obvious metric; the pass rate is not useless, it is insufficient, and the distinction is the whole thesis.
Third, rows 33 and 34 are marked as inference rather than demoted to unsupported, because an argument from structure is legitimate evidence - it is just a different kind from a measurement, and it should be labelled so that a reader can decide whether the structure holds in their setting.

---

## 16. What Could Not Be Verified, with Glossary and Cross-References

### 16.1 What could not be verified

Seven honest gaps.
Each is something this guide would have used if it had been available, and each is a place where a confident sentence would have been an invention.

**1. The selection mechanism is not documented at the level needed to predict false-fire rates.** The vendor states that the description is matched against the request and that Claude chooses among potentially 100+ skills.
It does not document how candidates are ranked, what happens when two descriptions match equally well, or how the presence of many near-duplicate descriptions affects the choice.
Without that, a false-fire rate can be measured for a specific catalogue but not predicted for a new skill joining it.

**2. The descriptor token budget is stated as approximately 100 tokens with no accounting for how it scales.** The figure is per skill and the word "approximately" is doing real work: a long description at the 1,024-character maximum plausibly costs more than a short one, and no published accounting says how the total scales with catalogue size.
The arithmetic in section 8 multiplies the documented unit and labels it as arithmetic for that reason.

**3. The documented evaluation schema has no trigger field, and whether any product surface records the loaded skill id per run was not established.** The first half is verified (row 9 of section 15).
The second half is the open question that section 11's audit argument depends on: a request can name a `skill_id` and `version`, which pins the input side, but whether the run record shows what actually loaded was not determined from the documentation reviewed.

**4. No published measurement of how many organisations evaluate skills exists in the material reviewed.** Consequently no rate is asserted anywhere in this guide, in either direction.
Statements about prevalence are limited to structural inference, and are marked as such.

**5. The reported effect sizes in the cited preprints come from their own harnesses and were not reproduced here.** Every figure attributed to arXiv:2611.39662, arXiv:2611.31480 and arXiv:2611.30913 is the authors' reported result on their tasks, and none of it was re-run for this guide.
The transferable content is the design - affected/protected pairing, the enforced control, the process/outcome split - not the magnitudes.

**6. Whether a model judge can reliably grade procedural following without access to the trace was not tested.** Section 6 argues that a judge can score step presence, which presumes the judge sees the trajectory.
Whether a judge given only the final output can score following at all is an empirical question this guide does not answer, and the rubric-based systems cited (SkillCoach) are described as systems, not as evidence about judge reliability without traces.

**7. The test-set size needed for a given statistical power was not computed.** Section 5 argues that three is too few and explains why in terms of resolution rather than power.
It does not give a number, because the number depends on the variance of the task family, which is unknown before measurement - and inventing one would have been the exact failure mode this guide catalogues.

A note on what is deliberately absent: no claim is made about frontmatter fields beyond `name` and `description`, about discovery ordering, about caching of skill bodies between turns, or about how a skill interacts with a harness prompt.
Those are all things a reader might reasonably want to know and none of them was established from the sources reviewed.

### 16.2 Glossary

| Term | Definition |
|---|---|
| **Skill** | A packaged procedural artefact: a directory containing `SKILL.md` with YAML frontmatter (`name`, `description`), an instruction body, and optional bundled scripts and resources |
| **`SKILL.md`** | The file whose frontmatter carries the descriptor and whose body carries the instructions loaded on trigger |
| **Descriptor** | The `name` and `description` pair - the always-present metadata and the retrieval key |
| **Progressive disclosure** | The three-level loading model: metadata always, body on trigger, resources on access |
| **Trigger / fire** | The event by which a skill's body is loaded because the request matched its description |
| **False fire** | A trigger on a task the skill was not meant for |
| **Never-triggered skill** | An installed skill that records no fires; indistinguishable from an absent skill in outcome data |
| **Labelled set** | A task set carrying `should_fire`, `should_not_fire` and `expected_skill` labels |
| **Counterfactual** | The same tasks run on the same model with the skill absent |
| **Delta** | The outcome difference between the skill-present and skill-absent arms |
| **Contamination** | Any route by which the evaluation set encodes the skill's wording or its author's assumptions |
| **Judge** | A model or rubric-driven scorer for properties that require reading |
| **Deterministic check** | A programmatic assertion - file exists, schema valid, exit code zero - that a judge should never replace |
| **Regression** | Demonstration that a change did not break behaviour that previously worked |
| **Protected task** | A task that passed before the change, was not targeted by it, and must still pass |
| **Orphan** | An installed skill with zero recorded fires over a defined window |
| **Ambiguity rate** | The share of requests with more than one defensible match, plus the share of repeated runs that select differently |
| **Selection accuracy** | The share of runs where the loaded skill equals the labelled expected skill |
| **Context tax** | The standing metadata charge plus the per-fire body charge plus resource reads |
| **`skver_...`** | The identifier form for a custom skill version; `latest` is a pointer, not a version |
| **Management plane** | Evidence about artefact lifecycle - creation, deletion, version existence |
| **Run plane** | Evidence about a specific execution - which version loaded, what it cost |
| **Warranted Reuse Claim** | A defeasible authorization for reuse tied to a versioned skill, context, evidence, assumptions and defeaters (SCAFFOLD, preprint) |

### 16.3 Cross-references

All paths relative to `technology/ai_llm/`.
Each neighbour owns the listed ground; the last column is what this guide adds rather than repeats.

| Guide | Owns | What this guide adds |
|---|---|---|
| `agent_skills_vs_multi_agent_systems_guide.md` (819 lines) | What a skill is as an artefact; section 11 (11.1-11.4) is the 45-line evaluation boundary note, including the three-layer table | The measurement economics, counterfactual, contamination, judges, cost, catalogue metrics and audit that section 11.3 names but does not develop |
| `agent_tool_routing_guide.md` (879 lines) | Section 4 "The Description Is the Interface"; section 3 "Why the Model Picks Wrong"; section 5 "Routing Versus Retrieval"; section 11 "The Failure Modes" | The labelled-set design that turns description-as-interface into a measurable trigger precision, and the two-failure-mode split |
| `llm_evaluation_frameworks_guide.md` (816 lines) | Section 3 approaches; section 4 metric categories and variance; section 15 CI/CD integration; section 16 evaluation data strategies | The skill-specific record: expected skill, absent-arm, per-fire token accounting |
| `llm_evaluation_vs_validation_guide.md` (687 lines) | Section 2 the evaluation track; section 5 the banking regulated validation context | The skill version as the validation unit, and the artefact-versus-re-derivation evidence standard |
| `rag/rag_evaluation_methodology_guide.md` (732 lines) | Section 2 retrieval metrics (precision@k, recall@k); section 6 test-set design | The mapping of selection to retrieval with k=1, and the ambiguity/orphan metrics that follow |
| `agentops_guide.md` (783 lines) | Section 3 observability; section 4 evaluation in production; section 5 monitoring | Which observability fields are needed for trigger and cost measurement, and why the join to skill version is the gap |
| `agent_harness_engineering_guide.md` (777 lines) | Section 4 context and memory management; section 7 verification and evaluation | The context tax as a budget line against the task's working memory, and the script-versus-body cost lever |
| `ai_agent_drift_guide.md` (1624 lines) | Section 3 types of drift; section 5 detecting drift; section 6 the measurement framework | The skill version as a named drift cause, so a behavioural shift is attributable rather than unexplained |
| `rag/deepeval_guide.md` (762 lines) | Section 4 test-driven evaluation; section 6 CI/CD | The skill-specific labels and the absent-arm that the generic test-driven pattern does not carry |

### 16.4 Closing

The gap this guide opened with is real and small: 45 lines in an 819-line guide, a subsection asking what "testable" means, in a repository where the phrase "skill evaluation" appears in no file at all.
What fills that gap is not a new taxonomy - section 11.3's three layers were right - but the measurement discipline the layers imply and the economics that decide whether it happens.

That discipline reduces to three axes and two failure modes.
The axes are trigger precision, counterfactual delta and cost, and each answers a question the others cannot: did it fire, did it help, what did it charge.
Drop one and the remaining number is true but cannot support the decision it is being used for - the outcome-only number says a skill shipped, the trigger-plus-outcome number says it fired, the delta-without-cost number says it helped at any price.
The failure modes are the two ways a description can be wrong: never triggered, which is indistinguishable from absence, and wrongly triggered, which is worse than absence because it displaces the right skill and spends context to do it.

The two halves meet in the same place.
An aggregate cannot see either failure mode, and an aggregate is what most programmes have.
The remedy is not a better aggregate; it is a second measurement - a labelled set, an absent arm, a pinned version, a stored result - and the reason it so often does not happen is not that anyone doubts the method.
It is that the method has a private cost and a shared benefit, and no one owns the library-level number.
Naming that as an economic problem rather than a discipline problem is the most useful thing this guide can do, because it points at the fix: make the baseline cheap, share it across the catalogue, and give someone the budget line.

A skill is evaluated by the difference it made, not by the result it accompanied - measured on trigger precision, counterfactual delta and cost, because an evaluation that measures only the outcome cannot tell a skill that helps from one that merely loaded.
