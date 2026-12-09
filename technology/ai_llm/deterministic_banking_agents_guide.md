# How to Build Truly Deterministic Banking Agents

**Jack Liu Shurui, Solution Architect**

9 December 2026

## Table of Contents

1. [The Overview, the Decoder and the Boundary](#1-the-overview-the-decoder-and-the-boundary)
   - 1.1 [The Thesis](#11-the-thesis)
   - 1.2 [The Decoder](#12-the-decoder)
   - 1.3 [The Measured Seam](#13-the-measured-seam)
   - 1.4 [What the Neighbours Own](#14-what-the-neighbours-own)
   - 1.5 [The Scope](#15-the-scope)
2. [Why Lowering the Temperature Is Not Determinism](#2-why-lowering-the-temperature-is-not-determinism)
   - 2.1 [The Model Is One Term](#21-the-model-is-one-term)
   - 2.2 [What Else Varies](#22-what-else-varies)
   - 2.3 [Why the Demo Is the Wrong Experiment](#23-why-the-demo-is-the-wrong-experiment)
3. [The Banking Nondeterminism Inventory](#3-the-banking-nondeterminism-inventory)
   - 3.1 [Business-Day and Holiday Calendars](#31-business-day-and-holiday-calendars)
   - 3.2 [Rounding Conventions](#32-rounding-conventions)
   - 3.3 [FX Rate Sources and the Snapshot Moment](#33-fx-rate-sources-and-the-snapshot-moment)
   - 3.4 [Fee and Tariff Tables as Data](#34-fee-and-tariff-tables-as-data)
   - 3.5 [Cut-Off and Value-Date Rules](#35-cut-off-and-value-date-rules)
   - 3.6 [Reference and Standing Data](#36-reference-and-standing-data)
   - 3.7 [The Batch Clock](#37-the-batch-clock)
   - 3.8 [How They Interact](#38-how-they-interact)
4. [The Determinism Budget](#4-the-determinism-budget)
   - 4.1 [The Unpriced Requirement](#41-the-unpriced-requirement)
   - 4.2 [The Budget Table](#42-the-budget-table)
5. [Pinning in Practice](#5-pinning-in-practice)
   - 5.1 [The Pinned Set as a Named Artefact](#51-the-pinned-set-as-a-named-artefact)
   - 5.2 [The Manifest](#52-the-manifest)
   - 5.3 [The Four Rules](#53-the-four-rules)
6. [The Decision Record](#6-the-decision-record)
   - 6.1 [What Must Be Written](#61-what-must-be-written)
   - 6.2 [The Schema](#62-the-schema)
   - 6.3 [The Test of Sufficiency](#63-the-test-of-sufficiency)
7. [The Replay Test](#7-the-replay-test)
   - 7.1 [What a Replay Must Capture](#71-what-a-replay-must-capture)
   - 7.2 [Why a Test Suite Is Not a Replay](#72-why-a-test-suite-is-not-a-replay)
   - 7.3 [The Harness](#73-the-harness)
   - 7.4 [The CI Gate](#74-the-ci-gate)
8. [The Acceptance Test for 'Truly'](#8-the-acceptance-test-for-truly)
   - 8.1 [A Falsifiable Definition](#81-a-falsifiable-definition)
   - 8.2 [The Procedure](#82-the-procedure)
   - 8.3 [The Pass Criterion and Sampling](#83-the-pass-criterion-and-sampling)
9. [The Evidence Pack](#9-the-evidence-pack)
   - 9.1 [What the Pack Contains](#91-what-the-pack-contains)
   - 9.2 [The Sentence That Matters](#92-the-sentence-that-matters)
   - 9.3 [Mapping to Model-Risk Expectations](#93-mapping-to-model-risk-expectations)
10. [Where Determinism Must Yield](#10-where-determinism-must-yield)
    - 10.1 [The Table](#101-the-table)
    - 10.2 [The Honest Concession](#102-the-honest-concession)
11. [Failure Modes](#11-failure-modes)
    - 11.1 [The Named Modes](#111-the-named-modes)
    - 11.2 [The Common Structure](#112-the-common-structure)
12. [The Cymbal Bank Worked Example](#12-the-cymbal-bank-worked-example)
    - 12.1 [The Setup](#121-the-setup)
    - 12.2 [The Run Record](#122-the-run-record)
    - 12.3 [The Investigation](#123-the-investigation)
    - 12.4 [The Pinning Fix](#124-the-pinning-fix)
    - 12.5 [The Lesson](#125-the-lesson)
13. [The Claims Audit](#13-the-claims-audit)
14. [What Could Not Be Verified](#14-what-could-not-be-verified)
15. [The Glossary, the Cross-References and the Closing Summary](#15-the-glossary-the-cross-references-and-the-closing-summary)
    - 15.1 [The Glossary](#151-the-glossary)
    - 15.2 [The Cross-References](#152-the-cross-references)
    - 15.3 [The Closing Summary](#153-the-closing-summary)

---

## 1. The Overview, the Decoder and the Boundary

### 1.1 The Thesis

Truly deterministic banking agents are not achieved by lowering the temperature. They are achieved by making the bank's own nondeterminism - its calendars, rounding conventions, rate sources, fee tables and cut-off clocks - explicit, versioned and pinned, so that the model's residual variance becomes the smallest and most visible source of variation in the run rather than the one nobody thought to look for.

The word "truly" carries the whole brief. A team that sets temperature to zero believes it has determinism, because the sampler is now greedy and the same prompt returns the same tokens. Then the run varies anyway: it lands on a different business-day calendar, a holiday table that was revised, a rate snapshot taken at a different minute, or a fee table that was updated overnight. The variation was never in the sampler. It was in the bank.

The guide is therefore an inversion of the usual effort. Most teams spend their determinism budget on the model - a pinned version, a temperature of zero, a fixed seed, a fixed prompt - and spend nothing on the reference data the model reasons over. This guide moves the effort to where the variance actually is. The model is one input among many, and in a banking decision it is usually not the largest. When the run changes, the question to ask is not "what did the model do differently" but "what did the world do differently between the two runs", because the answer is almost always a calendar, a rate, a table, or a clock.

### 1.2 The Decoder

The vocabulary below is used with a fixed meaning throughout. Where a term has a looser meaning in common use, the fixed meaning governs.

| Term | Meaning in this guide |
|---|---|
| Deterministic | The same inputs produce the same output, where "inputs" include the pinned set and not only the user request |
| Reproducible | A third party, given the recorded inputs and the same pinned set, re-derives the same output without asking the original team |
| Pinned set | The named, digest-addressed collection of every versioned reference artefact a run consumed (Section 5) |
| Determinism budget | The written, per-decision-class decision about what must reproduce and what tolerance is permitted (Section 4) |
| Decision record | The artefact written at decision time that lets the decision be re-derived (Section 6) |
| Replay | Re-deriving a decision from the record and the pinned set, and failing loudly when the world moved (Section 7) |
| Reference data as-of | The version of reference data that was current at a stated instant, not the version current now |
| Business-day calendar | The set of days a given scheme, market, currency or counterparty treats as open |
| Value date | The date on which funds are economically due, as distinct from the date a message is sent or settled |

### 1.3 The Measured Seam

The claim that this guide fills a gap is measurable, and it was measured against the repository's own Markdown corpus on 9 December 2026. A six-pattern count over `*.md`, counting files that match, returns the following.

| Pattern | Files matching |
|---|---|
| `business.day calendar\|value date\|settlement date` | 45 |
| `fee (table\|schedule)` | 45 |
| `cut.?off time` | 13 |
| `\bFX rate\b\|rate source` | 27 |
| `holiday calendar` | 21 |
| `rounding (convention\|mode\|policy)` | 8 |

The cut-off number deserves a warning. An earlier pass recorded 34 files for `cut.?off time`; 13 is what the corpus returns today. The count depends on the pattern: 63 files match bare `cut-off` and 89 match `cut.?off`, because the wider pattern picks up every occurrence of the string and not only the phrase "cut-off time". A crude count is not a measurement of engineering practice, and a reader who quotes one number without the pattern has quoted nothing.

The decisive control is the rounding row. Of the eight files that match the rounding-convention pattern, the banking shelf owns three: `banking/interest_calculation_engine_guide.md`, `banking/interest_engines_core_banking_guide.md` and `banking/posting_rules_mechanics_guide.md`. The only agent guide among the eight is `technology/legacy_migration_with_coding_agents_guide.md`, and it treats rounding as a migration-semantics hazard, not as a determinism mechanism. `technology/ai_llm/ai_red_teaming_guide.md` matches only because the substring "grounding model" contains "rounding mode" - a false positive, and a reminder that substring matching is not subject matching.

The honest, stronger form of the seam is not "no agent guide mentions banking mechanics". It is this: the banking mechanics live on the banking shelf, where the six patterns return 45, 45, 13, 27, 21 and 8 files; the agent determinism mechanics live on the tech shelf, in the guide named in Section 1.4; and nobody joins them. At most one agent guide on the tech shelf touches a banking mechanic at all, and none treats calendars, rounding, cut-offs, rate snapshots or fee tables as determinism mechanisms. `technology/ai_llm/agents_work_fall_apart_guide.md` mentions "value date" once, inside a task description near line 645, and never as a mechanism.

The counts also carry false friends of their own. "Rounding" matches prose about rounding out a portfolio; "FX rate" matches market commentary that has nothing to do with a rate source; "calendar" matches release calendars and publication schedules. The numbers measure prose mentions, not engineering practice, and they are quoted here to locate the seam, not to prove that the seam matters.

### 1.4 What the Neighbours Own

Three sibling guides own adjacent territory, and this guide must not repeat them.

| Guide | Lines | What it owns | What it does not give this guide |
|---|---|---|---|
| `deterministic_engineering_guide.md` | 891 | The argument: sources-of-nondeterminism taxonomy (Section 3), deterministic replay, deterministic simulation testing, durable execution, reproducible builds, deterministic arithmetic (Section 8), and LLM nondeterminism in eight subsections (Section 9) | Section 9.8 is only a three-point sketch - constrain the output space then verify with a deterministic checker, orchestrate deterministically and record inputs, fix the serving configuration. It defers the design decision to `ai_llm/agents_work_fall_apart_guide.md` and never mentions bank calendars, rounding conventions, rate snapshots, fee tables as data, cut-off clocks, a pinned-set artefact, a decision-record schema, a replay harness, or a third-party reproduction criterion |
| `durable_ai_agent_workflows_guide.md` | 1,137 (36 sections) | Durability: durable execution engines, replay of workflow history, the durable agent loop, HITL, saga, plus a reference architecture (Section 27), a loan-approval case study (Section 28), and workflow history as audit trail (Section 29) | Durability is resumability, not reproducibility. A workflow can resume from exactly where it stopped and still not reproduce the same decision, because resuming replays recorded results while reproducing re-derives them from a pinned set |
| `ai_llm/production_ready_llm_agents_guide.md` | 843 | Generic production readiness: requirements, design, reliability, testing, deployment, operations, cost, security | Nothing banking-specific. Its checklists are general and this guide does not repeat them |

The bit-reproducibility question - whether any model or vendor guarantees identical output bytes - is settled in `deterministic_engineering_guide.md` Section 9.7, where the answer found was that none does. This guide does not re-litigate it. It assumes the residual sampler variance is real and asks what to do about the much larger variance around it.

### 1.5 The Scope

This guide is not the argument for determinism; that argument is `deterministic_engineering_guide.md`. It is not durability; that is `durable_ai_agent_workflows_guide.md`. It is not production readiness; that is `ai_llm/production_ready_llm_agents_guide.md`. It is the specific and under-documented act of making a banking agent's decision reproducible when the bank's own reference data is the dominant source of variation.

The distinction that the rest of the guide depends on is stated once, here, and used everywhere after. Durability and reproducibility are different properties. A durable workflow can resume from the step where it stopped, because it recorded the results of the steps that already ran. A reproducible decision can be re-derived from its inputs, because the inputs themselves were pinned. The first replays history; the second re-executes logic. A system can be perfectly durable and completely irreproducible, and a banking agent that confuses the two will pass every resumability test and fail the first audit.

---

## 2. Why Lowering the Temperature Is Not Determinism

### 2.1 The Model Is One Term

Write the decision as a function, and the point becomes obvious.

```
decision = f(model_output, reference_data_as_of, calendar, rounding_policy,
             fee_tariff_version, clock_and_cutoff, configuration,
             retrieval_index, the_human)
```

The model is the first argument. It is not the only one, and in a banking decision it is rarely the largest. If the calendar is wrong, the value date is wrong before the model speaks. If the rate snapshot is from the wrong minute, the amount is wrong before the model speaks. If the fee table was updated overnight, the fee is wrong before the model speaks. Temperature zero fixes the first argument and leaves every other argument free to move.

### 2.2 What Else Varies

The table below is the practical inventory. The third column is the one that matters: a source can vary on every run and still be invisible in a temperature-zero demo, because the demo holds the world still.

| Variance source | Varies per | Visible in a temperature-0 run? | Who notices |
|---|---|---|---|
| Model sampling | Request, unless pinned to a fixed version and settings | No - it is held fixed | The engineer who pinned it |
| Business-day calendar | Jurisdiction, scheme, currency, counterparty, and date | Sometimes, and silently | Reconciliation, days later |
| Rounding convention and mode | Currency, product, and code path | Rarely, and only at boundary cases | Finance, at period close |
| FX rate source and snapshot moment | Source, fixing, and the minute of the fetch | Often, and plausibly | Treasury, or a customer |
| Fee and tariff table | Effective date, and out-of-band updates | Often, and plausibly | Complaints, or audit |
| Cut-off clock | The scheme's rulebook revision and the business date | Often, at the boundary | Operations |
| Reference and standing data | Nightly loads and intraday changes | Yes, if the run straddles a load | Whoever reconciles |
| Retrieval index | Rebuild, re-embed, and document updates | Yes, if the corpus moved | Nobody, until the answer is wrong |
| Configuration | Deploy, feature flag, and environment | Yes | Whoever diffs the environments |
| The human | The person, the day, and the information they had | Not applicable | Audit, if the record is thin |

### 2.3 Why the Demo Is the Wrong Experiment

A temperature-zero demo is convincing because it runs twice in the same minute against the same reference data. Of course it repeats: nothing in the world moved between the two runs. The demo is a test of the sampler and a test of nothing else. It cannot detect the calendar, because the calendar did not change during the demo. It cannot detect the rate snapshot, because both runs read the same cache. It cannot detect the fee table, because the table was not reloaded.

The correct experiment is the one the demo avoids: run the decision again after the world has moved, and ask whether the decision moved with it. That experiment is the replay test in Section 7, and it is the only experiment that answers the question the business actually asked. A team that has only ever run the demo will report that the system is deterministic, and will be wrong in a way that no amount of temperature tuning can fix.

---

## 3. The Banking Nondeterminism Inventory

The model is one term. This section is the rest of the sum, one mechanic at a time. Each subsection answers the same three questions: what varies, how it surfaces in a run, and what pinning it actually requires. The mechanics are not exotic. They are the ordinary furniture of a bank, which is exactly why agent teams overlook them: they are looking at the model.

### 3.1 Business-Day and Holiday Calendars

"The calendar" is not one calendar. It is one per scheme, per counterparty and per currency, and the differences are the point.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| Which days a market or scheme is closed | A settlement date lands on a day one venue treats as open and another treats as closed | A versioned calendar set, addressed by digest, one entry per scheme and currency |
| The weekend-to-business-day roll convention | A date that falls on a weekend moves forward, backward, or to the next TARGET day | The roll rule recorded alongside the calendar, not implied by a library default |
| The revision history of the holiday table | A table that was right last year is wrong this year, and the library that computes it was upgraded | The exact calendar version used at decision time, kept immutable |

Two public examples make the point without any bank's internal data. The Eurosystem's T2S platform is open Monday to Friday and, for euro settlement, is also closed on 1 January, Good Friday, Easter Monday, 1 May, 25 December and 26 December ✅. That is one scheme's calendar. The Federal Reserve's K.8 table is a different one, and it encodes a rule that no naive calendar library expresses: "For holidays falling on Saturday, Federal Reserve Banks and Branches will be open the preceding Friday; however, the Board of Governors will be closed" ✅. The footnotes to that table list 3 July 2026, 18 June 2027, 24 December 2027, 31 December 2027 and 10 November 2028 as days on which the Reserve Banks are open and the Board is closed ✅. A payment that depends on whether "the Fed" is open therefore depends on which part of the Fed the rule means. A holiday calendar is a scheme-specific artefact, and a single shared table is a bug waiting for a calendar edge.

### 3.2 Rounding Conventions

Rounding is two decisions wearing one word, and teams routinely pin neither.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| The number of decimal places (the minor unit) | A "round to 2dp" rule applied to a 0- or 3-decimal currency | A per-currency minor-unit map derived from ISO 4217, not a constant |
| The rounding mode | A half-cent tie rounds up in one code path and to even in another | The mode recorded explicitly per product and per currency |
| The arithmetic context | A default precision silently truncates a large amount | The context precision and rounding recorded with the calculation |

ISO 4217 defines minor units as part of the standard: "For currencies having minor units, ISO 4217:2015 also shows the relationship between the minor unit and the currency itself (i.e. whether it divides into 100 or 1000)" ✅. The exponents differ: JPY has 0 decimal places, USD and EUR have 2, and KWD, BHD and OMR have 3 ✅. The authoritative published list is maintained by SIX, the standard's Maintenance Agency ✅. So "round to 2 decimal places" is not a rounding rule; it is a currency bug that happens to be correct for USD and EUR. The minor unit is a property of the currency, and a hard-coded 2 is wrong for a large fraction of the world's currencies.

The mode is a separate decision. Python's `decimal` module documents "a user alterable precision (defaulting to 28 places)", and its context defaults are precision 28 and `ROUND_HALF_EVEN`, defined as "Round to nearest with ties going to nearest even integer" ✅. A finance team that assumes half-up, or that assumes the platform rounds the way its ledger does, will disagree with the code at every tie. The documentation also notes that decimal is "preferred in accounting applications which have strict equality invariants" ✅, which is the reason the mode matters at all: accounting cares about exact equality, and rounding mode is where exactness is decided. No rounding convention is universal. The convention is a per-currency, per-product, per-ledger decision, and it must be pinned like one.

### 3.3 FX Rate Sources and the Snapshot Moment

An FX rate is not a number. It is a number from a source, at a fixing, at a timestamp.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| Which source (vendor, central bank, broker) | Two services read "the rate" and get different numbers | The source named and versioned in the pinned set |
| Which fixing (a published fix, a live quote, a contract rate) | A payment priced at the wrong fixing misses or gains a few basis points | The fixing named, not the source alone |
| The timestamp of the read | Two reads of the same source minutes apart return different rates | The snapshot timestamp recorded per fetch, and the bytes kept |
| The direction and quotation convention | A rate applied inverted produces a plausible wrong amount | The quotation convention recorded with the rate |

The subtle failure is the timestamp. Two services can read the same authoritative source, agree on the source and the fixing, and still disagree, because one read at 14:00:00 and the other at 14:00:03 and the rate moved. Pinning the source without pinning the moment pins nothing. What a replay needs is not "the ECB rate" but "this rate, from this source, at this fixing, as fetched at this instant, with these bytes".

### 3.4 Fee and Tariff Tables as Data

A fee table is data that changes on a business schedule, and treating it as code is the most common category error in the inventory.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| The fee amount or rate per product and tier | A fee charged on Monday differs from the same fee charged on Tuesday | The table version and its effective date recorded per decision |
| The effective date of a change | A change goes live at midnight and splits a batch that straddled it | The effective-dated artefact, not the currently loaded one |
| The approval trail of the change | Nobody can say who changed the fee or when | The table's change history retained with the pinned set |

A fee table that is edited and redeployed with the application is a data-change process pretending to be a release. The people who own fees are not the people who own the release train, the change cadence is different, and the approval is different. When the table ships as code, every fee change waits for an engineering deployment, so the business routes around it, edits the table out of band, and the version that ran is now unknowable. The fix is not to freeze fees; it is to treat the table as an effective-dated, versioned artefact that the decision record can name.

### 3.5 Cut-Off and Value-Date Rules

A cut-off is a clock, and a value date is a calendar computation, and both are business rules that change.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| The cut-off time for a scheme's cycle | A payment submitted at 15:59 and one at 16:01 land in different cycles | The cut-off rule and its version recorded with the business date |
| The processing cycle length | A three-day cycle and a same-day cycle produce different entry dates | The scheme's cycle definition pinned per payment type |
| The value-date convention | Value date and settlement date are conflated, and the amount is due on the wrong day | The convention recorded explicitly, with the scheme named |

Bacs is the plain example of a multi-day cycle: the scheme's own material describes a processing cycle with an input day, a processing day and an entry date ⚠. The exact wording of "input day" comes from a search-result description of the Bacs site rather than from a page body that was opened in this run, so it is marked flagged rather than verified; a reader who needs the rule should open the Little Bacs Book directly. The general shape is not in doubt and does not depend on the exact quotation: a payment submitted before a cut-off enters one cycle, a payment submitted after it enters the next, and the difference is expressed as a later entry date.

ISO 20022, the messaging standard T2 uses ✅, carries both a value date and a settlement date as distinct fields, and the distinction is a business distinction rather than a formatting one: value date is when funds are economically due, settlement date is when the transfer is final ⚠. A system that collapses the two will be right most of the time and wrong exactly at the boundary the business cares about. And a cut-off clock is not a constant. It changes with the scheme's rulebook, with the business date, and with the calendar, which is why it belongs in the pinned set and not in a configuration constant.

### 3.6 Reference and Standing Data

Below the named mechanics sits the standing data that every decision reads and nobody versions.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| Counterparty static (names, identifiers, accounts) | A counterparty is amended mid-run and two records disagree | The as-of version of the static record used |
| Limits and exposures | A limit is reduced overnight and a decision that was valid is now a breach | The limit version and the exposure snapshot recorded |
| Nostro and account mappings | A mapping changes and a payment routes to the wrong account | The mapping version pinned per run |
| Product parameters | A product is repriced and the agent's eligibility rule is stale | The parameter set versioned with the decision |

Standing data is the quiet term. It is loaded nightly, amended intraday, and rarely carries an as-of timestamp the application respects. A decision that reads a limit at 23:59 and another that reads it at 00:01 are not the same decision, and neither record says which one it was unless the version was captured.

### 3.7 The Batch Clock

In a bank, "today" is not an ambient fact. It is an input.

| What varies | How it surfaces | What pinning requires |
|---|---|---|
| The business date | The batch rolls and the application's notion of today changes mid-run | The business date passed explicitly, never read from the wall clock |
| The end-of-day cycle | A decision taken before EOD and one after it belong to different accounting days | The cycle and the roll recorded with the decision |
| The timezone of the roll | A roll defined in one zone fires at a different instant in another | The zone and the roll instant recorded |

An agent that calls `now()` to decide which day it is has imported the wall clock as a hidden input. The wall clock is not reproducible, not versionable, and not visible in the prompt. The business date is an input that the orchestrator supplies and the record captures. The difference between the two is the difference between a system that can be replayed and one that cannot.

### 3.8 How They Interact

The mechanics compound, and the compounding is what makes them dangerous. A value date computed from the wrong scheme's calendar, then priced with a rate snapshot from the wrong minute, is a plausible-looking wrong answer that no schema validator catches. Every field is well-formed. Every type is correct. The amount is a valid decimal, the date is a valid date, the currency is a valid code. The answer is wrong because two terms in the sum were wrong, and the sum is still shaped like an answer.

This is why the unit of determinism is the decision and not the field. A validator checks that a date is a date; it cannot check that the date is the right date for this currency under this scheme on this business day. Only a pinned set plus a replay can check that, because only a replay knows what the inputs were supposed to be. The compounding is also why the inventory in this section is worth its length: a team that pins one mechanic and not the others has moved the variance, not removed it, and the run will still diverge on the term nobody pinned.

---

## 4. The Determinism Budget

### 4.1 The Unpriced Requirement

You cannot pin everything, and a guide that pretends otherwise is selling certainty it cannot deliver. Pinning every byte of the world is not just expensive; it is impossible, because some of the world is a market, a human, or a deliberately random process. The question is not "should we pin everything" but "for which decisions, to what tolerance, and who accepted the residual".

An unpriced determinism requirement becomes an unbounded engineering bill. "The agent must be deterministic" is not a requirement; it is an instruction to spend without limit, and it will be interpreted differently by every engineer who hears it. The budget converts it into a decision: for this class of decision, these terms must reproduce exactly, these may vary within this tolerance, and this named person accepted the residual on this date. The budget is a written decision with a name against it, and it is reviewed when the decision class changes, because a tolerance that was right for a fee waiver is not right for a regulatory report line.

### 4.2 The Budget Table

| Decision class | Must be reproducible? | Tolerance permitted | Who decides | What an unbounded requirement would cost |
|---|---|---|---|---|
| Posted monetary amount | Yes, to the minor unit | None on the amount; the mode is fixed | Product owner with model risk and internal audit | Pinning every upstream feed to the byte, including feeds the bank does not control |
| Limit and eligibility decision | Yes, on the decision; inputs may be as-of | The as-of timestamp may lag by a defined window | Product owner with credit risk | Reconciling every intraday change to standing data, indefinitely |
| Regulatory report line | Yes, exactly | None | Compliance owner with internal audit | Freezing the reporting estate, which the regulator will not accept |
| Customer-facing narrative | No, only the facts it states | Prose may vary; amounts, dates and references may not | Product owner with conduct risk | Trying to make a sampler produce identical prose, which no vendor guarantees |
| Fraud score | Partly; the inputs must reproduce | The score may move with a pinned model and features | Model risk with financial crime | Pinning a model that must by design be hard to predict |
| Exploratory analysis | No | Wide | The analyst's manager | Nothing; over-pinning here is pure waste |

The table is a template, not a policy. Its purpose is to force the conversation that most teams skip: the moment someone says "deterministic", ask which row they mean, and make them name the tolerance and the acceptor. A team that fills this table once, for its actual decision classes, has done more for reproducibility than a team that pins temperature to zero and calls it done.

---

## 5. Pinning in Practice

Pinning is the act of turning a moving reference into a named, immutable input. There are familiar pieces - immutable snapshots with as-of timestamps, versioned configuration and rule sets, pinned model and engine versions, seeded and recorded tool responses - and there is one piece that organises all the others: the pinned set as a single, named, addressable artefact.

### 5.1 The Pinned Set as a Named Artefact

The pinned set is not a folder of files and not a wiki page. It is a named artefact with a digest, and it is addressed by that digest rather than by a name or a date. The distinction is not pedantic. Names get reused: "the 2026 calendar" is a name that can point to last quarter's table or this quarter's. Dates are ambiguous across timezones: an as-of date of 9 December is two different instants in London and Singapore, and a rate snapshot taken at the boundary will differ depending on which instant the reader meant. A digest is neither reused nor ambiguous. It names one byte sequence, and the same digest always names the same bytes.

Pinning the model belongs in the same artefact, and the model is the easy part. A pinned model version, a pinned engine version and recorded sampling parameters are necessary and not sufficient. The engine-determinism question - whether a given inference engine reproduces output under a fixed version - is covered in `deterministic_engineering_guide.md` Sections 9.4 and 9.7 and is not re-argued here. This guide's contribution is the other nine-tenths of the set.

### 5.2 The Manifest

The manifest below is the shape of a pinned set for one decision. It is illustrative, and the field names are the point rather than the exact serialisation.

```yaml
pinned_set_id: ps-2026-12-09-000417
as_of: 2026-12-09T14:00:00Z
calendar_set:
  version: cal-2026.4
  digest: sha256:5f1c...e9a2
  schemes: [TARGET, FED-K8, BACS]
rounding_policy_map:
  version: rnd-2026.2
  digest: sha256:71ab...0c44
fx_source:
  name: <source-name>
  fixing: <fixing-name>
  quotation: <base>/<quote>
  snapshot_ts: <iso-timestamp-with-offset>
fee_table:
  version: fee-corp-2026.12
  digest: sha256:aa03...7f10
config:
  version: cfg-prod-4411
  digest: sha256:2b7e...9d31
model:
  id: <model-identifier>
  engine_version: <engine-build>
  sampling: {temperature: 0, top_p: 1, seed: <seed>}
retrieval_index:
  version: idx-2026.12.09
  digest: sha256:cc19...4b8e
prompt_digest: sha256:d07f...1a55
tool_response_recording: trr-2026-12-09-000417
decision_record_schema: drs-3
```

Every line answers a question that a replay will ask. If a field is missing, the replay has a term it cannot re-derive, and the decision is not reproducible no matter how well the model was pinned. The manifest is not documentation of the system; it is an input to the system, and it is the same input the replay consumes.

### 5.3 The Four Rules

Four rules turn the manifest from a description into a guarantee.

- **Digest-addressed.** The set is named by its digest, and the digest travels with every decision. A reference to "the current calendar" is not a reference to a pinned set.
- **Immutable.** A pinned set is never edited. A change produces a new set with a new digest. Mutating a set in place destroys the only record of what an earlier decision consumed.
- **Single fetch per run.** Each external read happens once, its bytes are kept, and every consumer in the run reads the kept bytes. Two fetches of the same source are two chances to disagree.
- **The same set is the input to the replay test.** The replay does not reconstruct the set from current state; it loads the recorded set. If the replay cannot load it, the set was not really pinned.

The rules are cheap to state and expensive to skip. A bank that follows them can answer "what did this decision consume" with a digest. A bank that does not can answer only "what does the system consume now", which is a different question and not the one an auditor asks.

---

## 6. The Decision Record

A pinned set tells you what the world was. A decision record tells you what the system did with it. The two are different artefacts and a system needs both; the pinned set without the record cannot show what was decided, and the record without the set cannot re-derive it.

### 6.1 What Must Be Written

The record must be written at decision time, not reconstructed afterwards, because afterwards the world has moved and the reconstruction is a guess. It must contain, at minimum:

- The inputs as received, not as normalised. The raw request, the raw response, the bytes that arrived, because normalisation is itself a transformation that can differ between runs.
- The pinned-set digest, so the record points at exactly one immutable set.
- The thresholds and rules applied, each with its version.
- The model identity and sampling parameters actually used.
- The model's raw output, before any parsing or repair.
- The deterministic checker's verdict, and the checker's identity.
- The effective business date and the calendar used to compute it.
- If a human was involved, the human's identity, their authority, and the reason.

The phrase "as received, not as normalised" is deliberate. A record that stores only the parsed amount has already discarded the evidence of how the amount was parsed. The replay needs to re-run the parse, and it cannot if the raw input is gone.

### 6.2 The Schema

```text
DecisionRecord {
  record_id:            string
  decision_class:       enum
  received_at:          timestamp (UTC)
  inputs_raw:           list<bytes-ref>        # stored as received, content-addressed
  pinned_set_digest:    string
  rules_applied:        list<{rule_id, version, threshold}>
  model:                {id, engine_version, sampling_params}
  model_output_raw:     bytes-ref
  checker:              {id, version, verdict, detail}
  business_date:        date
  calendar_used:        {scheme, version, digest}
  rounding_applied:     {currency, minor_unit, mode}
  human:                optional<{identity, authority, reason}>
  outcome:              {amount?, date?, decision?, currency?}
}
```

The schema is intentionally boring. A decision record is not a narrative; it is a set of pointers and values that a replay can dereference. The optional `human` field is not an afterthought: a discretionary override is reproducible as an event even when it is not reproducible as a computation, and the record must be able to say so.

### 6.3 The Test of Sufficiency

The record is sufficient when an engineer who has never seen the system can reconstruct the inputs and needs nothing from the team. That is the whole test, and it is stricter than it sounds. It excludes the record that says "see the runbook", the record that omits the raw input because "the parser is obvious", and the record that names a calendar by version but not by digest. Each of those requires a conversation with the team, and a record that requires a conversation has not been written for the auditor; it has been written for the author.

This is where the decision record meets the durability guide without duplicating it. `durable_ai_agent_workflows_guide.md` Section 29 treats workflow history as an audit trail, and that is correct for what it covers: the workflow history proves what ran. The decision record proves what was decided and from what. The history is a log of steps; the record is the input-output relation of the decision, and a replay needs the second.

---

## 7. The Replay Test

Same input plus same pinned set must produce the same decision - demonstrated, not asserted. Everything in Sections 5 and 6 exists to make this test possible, and the test is the only thing that turns the other sections from good intentions into a property.

### 7.1 What a Replay Must Capture

| Capture | Why it is required |
|---|---|
| The pinned-set digest | To load exactly the set the original run consumed |
| The fetch log, every external read with its response bytes | To replay the reads without the network, and to prove the bytes did not change |
| The clock, as supplied to the run | Because "now" is an input, and an unpinned clock is an unreproducible term |
| The configuration digest | Because a config change between runs is a divergence with no code diff |
| The retrieval index snapshot | Because a rebuilt index returns different documents for the same query |
| The tool responses | Because a tool that answers differently the second time is a source of variance the model did not cause |

The fetch log is the one teams most often omit, and it is the one that makes the replay honest. A replay that re-fetches from the live source is not a replay; it is a second production run that happens to have the same input, and it will diverge whenever the world moved. The recorded bytes are what let the replay be run in an isolated environment with no network.

### 7.2 Why a Test Suite Is Not a Replay

A passing test suite feels like proof and is not. Tests assert outputs that the same team authored, against fixtures that the same team froze, and they pass without fetching anything. That is what a unit test is for, and it is a good thing. It is not a replay, because it never asks whether the decision would still be produced from the recorded inputs in the world as it actually was.

The difference shows up the moment the world moves. A test that asserts "this input yields amount 1,234.56" keeps passing after the fee table changes, because the fixture hard-codes the expected amount and the test never reads the table. A replay re-derives 1,234.56 from the recorded fee table, and fails the moment the recorded table is not the table the replay loaded. The test proves the code matches the team's expectation. The replay proves the decision matches its own record. Only the second is determinism.

### 7.3 The Harness

```text
def replay(record, pinned_set):
    env = isolated_environment(no_network=True)
    env.load(pinned_set)                       # digest-addressed, immutable
    env.clock = record.clock                   # supplied, never read
    env.config = record.config_digest
    env.retrieval = record.retrieval_snapshot
    env.tool_responses = record.fetch_log      # bytes, replayed not re-fetched
    out = run_decision(record.inputs_raw, env)
    if out != record.outcome:
        raise Divergence(
            record=record.record_id,
            expected=record.outcome,
            actual=out,
            term=first_divergent_term(record, out),   # name the term
        )
    return out

for record in sample(last_n_per_class):
    replay(record, load(record.pinned_set_digest))
```

The harness is deliberately small. Its whole job is to run the decision with the recorded world and to fail with the name of the term that diverged. A harness that cannot name the divergent term produces a red build and no diagnosis, and a red build with no diagnosis gets muted.

### 7.4 The CI Gate

The replay runs nightly against the last N decisions of each decision class, and a divergence is a P1 with the divergent term named in the ticket. The N is a budget decision, not a constant: enough decisions to cover the calendar, rate and fee boundaries that matter, not so many that the run cannot finish before morning. The point of running against recent production decisions rather than synthetic fixtures is that recent decisions carry the real reference data, the real cut-off, and the real calendar edge cases that a fixture author would not think to construct.

A nightly divergence is a genuine alarm. It usually means one of three things: a pinned artefact changed without a new digest, a code path started reading an unpinned source, or the replay environment differs from production in a way the record did not capture. All three are fixable, and all three are invisible to a test suite. The P1 rule matters because a divergence that is triaged as "probably the calendar" is a divergence that will be ignored until it is a reconciliation break. Naming the term in the ticket is what makes the alarm actionable.

---

## 8. The Acceptance Test for 'Truly'

### 8.1 A Falsifiable Definition

A decision is truly deterministic, in the sense this guide uses, when a third party - given only the decision record and the pinned set - reproduces the decision without asking anyone: the same amounts, the same dates, the same verdict. If they need to ask a question, it was not deterministic. The definition is deliberately operational. It does not ask whether the model is deterministic, whether the vendor guarantees anything, or whether the team believes the system is stable. It asks whether a stranger can re-derive the decision from the artefacts, and it has a yes or no answer.

The strength of the definition is that it cannot be satisfied by assertion. A team can assert that its agent is deterministic; it cannot assert that a stranger reproduced the decision, because either the stranger did or did not. The test is falsifiable, which is what makes it an acceptance test rather than a slogan.

### 8.2 The Procedure

1. **Isolated environment.** A machine that has never run the system, with no credentials to production and no access to the team's tooling.
2. **No network except the recorded fetches.** The only external reads permitted are the bytes in the fetch log. Anything else is a live fetch and disqualifies the run as a replay.
3. **No access to the team.** The reviewer works from the record and the pinned set. If they need to ask what a field means, the record failed Section 6.3 and the test fails there, before the replay even runs.
4. **A fixed time budget.** The reproduction is attempted within a stated budget, because a reproducibility claim that requires unbounded effort is not a claim the business can rely on.
5. **Record the result.** The reviewer writes down the outcome, the environment, the time taken, and any divergence, and that write-up becomes part of the evidence pack in Section 9.

### 8.3 The Pass Criterion and Sampling

The pass criterion is byte-identical decision output. Where the output cannot be byte-identical - the prose of a customer communication, for instance - the divergence must be explained and traceable to a named unpinned term, and that explanation is a FAIL for any decision class whose budget in Section 4 required the term to reproduce. An explained divergence is not a pass; it is a documented residual, and whether the residual is acceptable is the budget owner's decision, not the reviewer's.

The sampling rule matters as much as the criterion. "We passed it once" is not the criterion. The sample must cover the decision classes in the budget, the calendar and rate boundaries that the inventory in Section 3 identified, and a spread of business dates wide enough to hit a holiday, a month end, and a cut-off edge. A single passing reproduction proves that one decision in one world reproduced. It does not prove the system is deterministic, and a team that treats it as proof has confused a sample with a property.

---

## 9. The Evidence Pack

### 9.1 What the Pack Contains

The evidence pack is what an auditor or regulator actually receives. It is not a slide deck and not a demo; it is a bundle of artefacts that a reviewer can work from without the team in the room.

| Item | What it establishes |
|---|---|
| The decision record | What was decided, from what inputs, by what rules and model |
| The pinned-set manifest with digests | Exactly which versioned world the decision consumed |
| The replay result with its environment description | That a third party re-derived the decision, and under what conditions |
| The approval that set the determinism budget | Who accepted which tolerance for this decision class, and when |
| The model validation reference | That the model itself was validated, and to which validation |
| The change history of the fee table, calendar and config for the window | What moved in the reference data around the decision |

The pack is cumulative and versioned. A pack for one decision points at the pinned set for that decision; a pack for a period points at the change history across it. The reviewer should be able to move from the decision to its set to the change history without asking for a file that was not included.

### 9.2 The Sentence That Matters

"The agent did it" is not an answer. The pack has to let a reviewer re-derive the decision without believing anyone - not the team, not the vendor, not the model. That is the standard, and it is a higher standard than most agent deployments meet. A pack that says "the model approved the payment" has recorded an outcome and explained nothing. A pack that contains the record, the set, the replay and the approval has recorded a decision and made it checkable.

### 9.3 Mapping to Model-Risk Expectations

The mapping below is documented practice, not a citation to a specific rulebook, and it should be read as a shape rather than as compliance with any named regulation.

| Model-risk expectation | Evidence-pack item that answers it |
|---|---|
| Documentation and lineage of inputs | The decision record and the pinned-set manifest |
| Data versioning and reproducibility | The digests, the as-of timestamps and the replay result |
| Validation and testing | The model validation reference and the replay result |
| Governance and approval | The determinism-budget approval for the decision class |
| Change management | The change history of the fee table, calendar and config |

A bank that maps its pack onto these expectations has a story an examiner can follow. A bank that has only a decision record and no pinned set has a story that stops at "the model produced this", which is where the examiner's questions begin rather than end.

---

## 10. Where Determinism Must Yield

### 10.1 The Table

A guide claiming total determinism is lying. Some things cannot be reproduced, and the honest move is to name them, record what can be recorded, and assign the residual to a person.

| Exempt item | Why it cannot be reproduced | What is recorded instead | Who accepts the residual |
|---|---|---|---|
| A human discretionary override | The human's judgement is not a computation | The human, their authority, and the reason; the override reproduces as an event | The approver with delegated authority |
| Judgement on incomplete information | The information was incomplete when the decision was made | The information available, the gap, and the judgement made | The decision owner |
| Deliberate non-reproducibility | A randomised control sample must vary; a fraud model must not be predictable | The seed or the randomisation policy, and the purpose | Model risk and financial crime |
| Market data beyond the pinned snapshot | The market moved after the snapshot was taken | The snapshot and its timestamp; the movement is acknowledged | Treasury |
| The narrative layer | The prose is sampled; the facts it states are not | The facts, dates and amounts; the prose is allowed to vary | Conduct risk |

Each row is a decision, not an excuse. The override row does not say "humans are unpredictable, so we gave up"; it says the override is recorded as an event with an identity and an authority, so it reproduces as "this person overrode for this reason", which is the only reproducibility an override can have. The deliberate-non-reproducibility row is the most counter-intuitive: a fraud model that were perfectly reproducible would be a fraud model an adversary could game, so non-reproducibility is a requirement rather than a defect, and it must be recorded as such.

### 10.2 The Honest Concession

The concession is worth stating plainly because the rest of the guide is demanding. Not every decision can be made deterministic, and not every term should be pinned. The narrative layer of a customer communication is a good example: the amount is reproducible, the prose is not, and trying to make the prose reproducible costs more than it is worth and produces worse writing. The skill is not pinning everything; it is knowing which terms belong in the pinned set, which belong in the record as accepted residual, and which belong in neither because the decision class never needed them.

---

## 11. Failure Modes

### 11.1 The Named Modes

Each mode below has a name, a signature that shows it in logs or in a review, a reason it survives review, and a countermeasure. The list is not exhaustive, but every mode on it has been seen in the shape of real agent deployments, and several appear together.

**1. Temperature-zero theatre.**
Signature: the only documented determinism control is a temperature setting; the pinned set names no calendar, rate or fee table.
Why it survives review: temperature zero is a real control, so the reviewer sees a control and stops looking.
Countermeasure: require the pinned-set manifest as a review artefact, and reject a determinism claim that names no reference data.

**2. A pinned prompt with an unpinned retrieval index.**
Signature: the prompt digest is recorded; the retrieval index version is not; answers change when the corpus is re-embedded.
Why it survives review: the prompt is visibly pinned and the index is invisible, so the review checks the visible artefact.
Countermeasure: pin the index version and digest alongside the prompt, and replay against the recorded index snapshot (Section 7.1).

**3. A holiday table that is right today and wrong in the replay.**
Signature: the original run used one calendar library version; the replay environment upgrades the library, and the value date shifts.
Why it survives review: the table was right when the decision was made, and the run looks correct in production.
Countermeasure: pin the calendar set by digest (Section 5.3), never by library version, and load the recorded set in the replay.

**4. A fee table treated as code when it is data.**
Signature: a fee change requires a deployment, so the business edits the table out of band; the version that ran is unknowable.
Why it survives review: the fee is correct at the moment of review, and the process looks like ordinary change control.
Countermeasure: make the fee table an effective-dated, digest-addressed artefact and record its version per decision (Section 3.4).

**5. A replay test that passes because it never fetched anything.**
Signature: the replay runs green; the fetch log is empty or the harness re-reads current state.
Why it survives review: green is reassuring, and nobody asks whether the replay touched the world.
Countermeasure: require a non-empty fetch log in the replay, and fail the run if any external read was not served from recorded bytes.

**6. An audit trail that records the output but not the pinned set.**
Signature: the record shows the amount and the decision; it shows no digest, no calendar, no rate source.
Why it survives review: the output is documented, which looks like an audit trail.
Countermeasure: make the pinned-set digest a required field of the decision record (Section 6.2) and reject records without it.

**7. A value date computed from the wrong scheme's calendar.**
Signature: the value date is off by one or two business days on days when two venues disagree.
Why it survives review: the date is plausible, the field is well-formed, and the error only appears at a calendar edge.
Countermeasure: pin calendars per scheme and per currency, and assert the scheme in the record (Sections 3.1 and 3.8).

**8. "Deterministic by configuration" that never pinned the clock.**
Signature: the config is pinned; the business date is read from `now()`; a run that straddles midnight splits.
Why it survives review: the configuration is versioned, so the system looks configured rather than clock-dependent.
Countermeasure: pass the business date as an explicit input and record it (Section 3.7); fail any run that reads the wall clock.

### 11.2 The Common Structure

The eight modes share one structure: the team pinned the term it could see and left the term it could not see free. Temperature, prompt, config and model are visible in the code and in the review; calendar, rate, fee table, index, clock and pinned set are ambient, and ambient terms do not appear in a diff. The countermeasure is therefore always the same move in a different place: make the ambient term explicit, give it a digest, and put it in the record. A failure mode is not a bug in the model. It is a blind spot in the inventory, and the inventory is the thing this guide exists to supply.

---

## 12. The Cymbal Bank Worked Example

Cymbal Bank is fictional. It is the only bank and the only institution in this example, and the amounts and references below are illustrative settings, not measurements of anything. The example exists to make one mechanism visible: a team that pinned the model and nothing else, and watched the decision vary on a banking mechanic rather than on the sampler.

### 12.1 The Setup

Cymbal Bank runs an agent that assesses FX settlement-date feasibility and applies a late-settlement fee for corporate payments. The agent is, by the team's own description, "deterministic by configuration": the model version is pinned, the temperature is zero, the prompt is fixed, and a seed is set. The team has run the demo twice and the output repeated. They have concluded that the system is deterministic.

The agent handles a corporate payment - reference `CP-2026-000417`, amount USD 4,250,000.00, instructed on Wednesday 8 July 2026 - and has two jobs. It computes the settlement date for the currency, and it decides whether a late-settlement fee of USD 350.00 applies. The settlement date is computed from Cymbal's own holiday calendar. The fee rule is keyed off the correspondent's calendar for the currency, which for USD is the Federal Reserve calendar. Nobody had noticed that these are two different calendars, because in most weeks they agree.

### 12.2 The Run Record

On 8 July 2026 the same payment produced two different decisions, three days apart, from the same pinned model and the same prompt. The run record, as it existed before the fix, looked like this.

| Field | Run A | Run B |
|---|---|---|
| Payment reference | `CP-2026-000417` | `CP-2026-000417` |
| Business date | 2026-07-08 | 2026-07-08 |
| Calendar used | Correspondent USD (both steps) | Cymbal (settlement); correspondent USD (fee) |
| Value date | Friday 10 July 2026 | Tuesday 14 July 2026 |
| Late-settlement fee | Waived | USD 350.00 applied |
| Model output | Identical tokens | Identical tokens |

Run A used the correspondent calendar for both steps: two US business days from Wednesday landed on Friday 10 July, and the fee was waived. Run B used Cymbal's calendar for the settlement and the correspondent's for the fee, which is what the original configuration did. Cymbal's calendar closed the Thursday and the Friday for a Cymbal-local holiday and a bridge day, so Run B's settlement step counted two Cymbal business days and landed on Tuesday 14 July. Its fee rule then compared that date with the Friday it expected from the correspondent calendar, concluded the payment was late, and applied the fee. Both runs believed they had computed T+2. The label was the same; the dates were two business days apart, and the second decision disagreed with itself without knowing it.

The records, as they existed before the fix, carried the outcome and the model but not the terms that moved. A trace of the two looked like this.

```text
Run A: { amount: 4250000.00, value_date: 2026-07-10, fee: 0.00,
         model_output_sha: 9f2c... }
Run B: { amount: 4250000.00, value_date: 2026-07-14, fee: 350.00,
         model_output_sha: 9f2c... }
# neither record contains: calendar_set_digest, fee_table_version, fx_snapshot_ts
```

The identical `model_output_sha` is the proof that the model did not vary, and it is also the reason the team's instinct was wrong: they were looking for a difference in the one field that matched. The absent fields are the reason neither record could be replayed. A record that names an outcome and a model but not the calendar that produced the date is a record of what happened, not a record of why.

### 12.3 The Investigation

The divergence was found the way these divergences are usually found: in reconciliation, not in testing. Two decisions on the same payment reference disagreed, and the operations team raised it because the customer had been quoted one fee and charged another. The investigation walked the decision record and found that the model output was byte-identical in both runs. That was the first surprise, and it is the point of the example. The thing everyone suspected - the model - was the one term that had not varied.

The second surprise was the calendar. Cymbal's own calendar and the correspondent's calendar were both correct. Each was right for its own scheme. The bug was that the decision used one calendar for the settlement date and a different calendar for the fee, and on a day when the two disagreed, the decision contradicted itself. The investigation also noticed, in passing, that the Fed's K.8 table lists 3 July 2026 as a day when the Reserve Banks are open and the Board of Governors is closed ✅ - a reminder that even "the Fed calendar" is not one calendar, and that a scheme's open days and a regulator's open days are different facts.

The reconciliation timeline is worth reconstructing, because it shows how long a reference-data divergence survives before anyone sees it. The first decision ran under one configuration, in which the settlement step read Cymbal's calendar and the fee rule read the correspondent's. The second ran under a later configuration in which the settlement step had been switched to the correspondent's calendar during an unrelated change. Both were "the agent"; they differed in one line of configuration, and that line was not in the pinned set, so no review saw it move. The customer was quoted one fee and charged another, and the discrepancy surfaced at reconciliation rather than at run time, by which point the calendar cache had been reloaded and the intermediate state was gone. The only reason the investigation could reconstruct the divergence was that both records retained the value date and the model hash; a record that had retained only the final fee would have shown two numbers and no way to explain either.

### 12.4 The Pinning Fix

The fix was not a prompt change and not a model change. It was four changes to the pinned set.

- **The calendar set was versioned per scheme and per currency.** "Cymbal calendar" and "correspondent USD calendar" became two named entries in one digest-addressed set, and the decision record named which entry computed the settlement date and which computed the fee.
- **The fee table became an effective-dated artefact.** The late-settlement fee stopped being a constant in the fee code and became a versioned table with an effective date, so the version that applied on 8 July 2026 is recoverable.
- **The snapshot timestamp was recorded per fetch.** The FX rate used for the payment carried the source, the fixing and the fetch instant, so a replay reads the recorded bytes rather than the live rate.
- **The acceptance test was amended.** The replay sample now includes a decision that straddles a day when two calendars disagree, because that is the case the original sample never contained and the case that broke the run.

The amended test had three explicit criteria that the original lacked. It required the replay sample to include at least one decision per decision class on a business date when two configured calendars disagree; it required the replay to assert the calendar digest used by each step, not just the calendar's name; and it required a failing replay to name the step and the digest that diverged. The first criterion is a sampling rule, the second is a record rule, and the third is a diagnostics rule, and a suite missing any one of them can go green on the case that matters.

The amended acceptance test is the part teams skip. A replay suite built from ordinary days will pass forever and prove nothing about the days that matter. The sample has to include the boundary, and the boundary here was not a rare market event; it was a two-day local closure that happens every year.

### 12.5 The Lesson

The honest close is the one that costs the team its story. The model's output was identical across every re-run. The divergence was two business days in the value date, and it moved a fee of USD 350.00. The model was the smallest term in the sum. The terms that moved were a calendar, a calendar, and a fee rule that read the wrong one.

What would have caught it earlier is not a better model or a larger sample of ordinary days. It is a single replay of a decision that straddled 9 July 2026, run with the recorded calendar set, which would have diverged on the settlement step immediately. The team did not have that test because its sample was built from days when the two calendars agreed, and days when they agree are, by construction, the days on which the bug is invisible.

The amended thesis for Cymbal Bank is the thesis of this guide: the effort that went into pinning the model would have been better spent pinning the calendars, and it would have been cheaper. The model was never the problem. The bank's own reference data was, and nobody had put it in the pinned set because nobody had thought of it as an input.

---

## 13. The Claims Audit

**Method.** Every factual claim in this guide was checked on 9 December 2026. A source that could not be opened is marked ❌ and appears in Section 14. A claim that is single-source, vendor-stated, or verified only in part is marked ⚠ and reported as somebody's claim rather than as established fact. A claim that is reasoning rather than evidence carries no mark and is classified as inference, with no source offered, because offering one would misstate the claim's status. No correctness rate, error reduction, cost figure, latency figure, or productivity percentage appears anywhere in this guide except as a clearly illustrative setting in Section 12.

| Claim | Status | Source (opened) | Source date | Kind |
|---|---|---|---|---|
| Six-pattern file counts over `*.md`: 45, 45, 13, 27, 21, 8 | ✅ | Repository corpus, direct measurement | 2026-12-09 | Documented practice |
| `cut.?off time` returns 13 files today; an earlier pass recorded 34; bare `cut-off` returns 63 and `cut.?off` returns 89 | ✅ | Repository corpus, direct measurement | 2026-12-09 | Documented practice |
| Of the 8 rounding-pattern files, the banking shelf owns 3, the only agent guide is the legacy-migration guide, and `ai_red_teaming_guide.md` matches only via "grounding model" | ✅ | Repository corpus, direct measurement | 2026-12-09 | Documented practice |
| `agents_work_fall_apart_guide.md` mentions "value date" once near line 645 and never as a mechanism | ✅ | Repository corpus, direct measurement | 2026-12-09 | Documented practice |
| T2S is open Monday to Friday and, for euro settlement, closed on 1 January, Good Friday, Easter Monday, 1 May, 25 December and 26 December | ✅ | https://www.ecb.europa.eu/paym/target/t2s/html/index.en.html | Retrieved 2026-12-09 | Regulator/official documentation |
| For holidays falling on Saturday, the Reserve Banks are open the preceding Friday while the Board of Governors is closed; 3 July 2026, 18 June 2027, 24 December 2027, 31 December 2027 and 10 November 2028 are listed as such days | ✅ | https://www.federalreserve.gov/aboutthefed/k8.htm | Last updated 8 July 2026; retrieved 2026-12-09 | Regulator/official documentation |
| T2 is the Eurosystem RTGS system, uses ISO 20022, settles payments one by one with immediate finality, and has no value limits | ✅ | https://www.ecb.europa.eu/paym/target/t2/html/index.en.html | Retrieved 2026-12-09 | Regulator/official documentation |
| Banca d'Italia states T2 is operational Monday to Friday and closed on the same six days | ⚠ | https://www.bancaditalia.it/compiti/sistema-pagamenti/target2/index.html | Retrieved 2026-12-09 (search-result summary only) | Regulator/official documentation |
| ISO 4217 defines minor units as part of the standard; JPY has 0 decimals, USD and EUR 2, KWD, BHD and OMR 3; SIX is the Maintenance Agency | ✅ | https://www.iso.org/iso-4217-currency-codes.html | Retrieved 2026-12-09 | Published standard |
| Python `decimal` has a user-alterable precision defaulting to 28, and the context defaults are precision 28 and `ROUND_HALF_EVEN` ("ties going to nearest even integer"); decimal is "preferred in accounting applications which have strict equality invariants" | ✅ | https://docs.python.org/3/library/decimal.html | Retrieved 2026-12-09 (Python 3.15.3 docs) | Vendor documentation |
| Bacs material describes a processing cycle with an input day, a processing day and an entry date | ⚠ | https://www.bacs.co.uk/bacs-schemes/getting-started/bacs-direct-credit/ | Retrieved 2026-12-09 (search-result description; Little Bacs Book opened, wording not found) | Regulator/official documentation |
| ISO 20022 carries value date and settlement date as distinct fields, and the distinction is economic due-date versus final transfer | ⚠ | No field-level page opened; T2's use of ISO 20022 verified ✅ | n/a | Documented practice |
| The model is one term in the decision, and in a banking decision the reference data is usually the larger term | No mark | None offered | n/a | Inference |
| Durability is resumability, not reproducibility | No mark | None offered | n/a | Inference |
| A passing test suite is not a replay | No mark | None offered | n/a | Inference |
| "The agent did it" is not an answer to an examiner | No mark | None offered | n/a | Inference |
| No model or vendor guarantees bit-reproducible output | No mark | Deferred to `deterministic_engineering_guide.md` Section 9.7 | n/a | Inference |
| Cymbal Bank is fictional, and its amounts and references are illustrative settings | ❌ | It is not a real institution | n/a | Fictional illustration |
| A public source documents a specific bank's internal fee-table effective-dating or its rate-snapshot moment | ❌ | Searched; none found (vendor- and contract-specific) | n/a | Absence of evidence |

Read the marks as a hierarchy of confidence, not a score. A ✅ beside a vendor's documentation means the vendor said it and the page was opened; it does not mean the claim was independently tested. A ✅ beside the repository counts means the pattern was run and the number is what the corpus returned on that date; it does not mean the number measures engineering practice, for the false-friend reasons in Section 1.3. The Kind column is the distinction most agent material elides, and it is the distinction this table exists to preserve.

---

## 14. What Could Not Be Verified

The list below is the honest counterpart to Section 13. Each entry states what was wanted, why it could not be settled, and what would settle it. None of these gaps changes the argument; all of them change what a reader should do next.

**1. Which FX fixing a given bank's systems actually consume.** It was wanted to state whether a named bank prices at a central-bank fix, a vendor fix, or a contractual rate. That is vendor- and contract-specific and not public, so the guide describes the categories and refuses to name a bank's choice. The bank's own rate-source inventory and its vendor contract would settle it.

**2. Whether a specific core banking platform's fee table is effective-dated in the database or applied at run time.** The platform documentation was not opened for this run, so the guide does not assert how any named platform stores fee versions. The platform's data-model documentation and a schema inspection on a test instance would settle it.

**3. The exact publication time of the ECB euro reference rates, and whether systems snapshot at publication or at first read.** The publication page and the bank's fetch logs together would settle both halves. This run did not open either at the level needed, so the guide treats the snapshot moment as a field to record rather than a time it can state.

**4. The internal cut-off of a specific clearing scheme's second-cycle window.** The rulebook that defines the second-cycle cut-off is member-only and behind an access wall. The scheme's current member rulebook, or the scheme operator directly, would settle it.

**5. Whether a specific inference engine's determinism mode was enabled on a bank's serving stack.** Serving configuration is internal to the bank and not observable from outside. A configuration audit of the serving stack, checked against the engine vendor's documentation, would settle it.

**6. The treatment of value date under a scheme whose rulebook is behind a paywall.** The distinction between value date and settlement date is standard terminology, but the precise treatment under a named scheme is defined in a rulebook this run could not open. The rulebook, read with counsel, would settle it.

**7. The precise processing-cycle wording in the Little Bacs Book.** The PDF was opened, but the passage describing the input day, processing day and entry date was not present in the retrieved text, so the three-day cycle is marked flagged in Section 3.5 rather than verified. The current edition's processing section, or the Bacs service desk, would settle the exact wording.

The pattern across these entries is worth naming: the gaps are almost all about specific banks, specific platforms and specific rulebooks, and almost none are about the standards. The standards are public and were opened. The operational specifics are private, and a guide that pretended otherwise would be inventing exactly the kind of detail this subject cannot afford to invent.

---

## 15. The Glossary, the Cross-References and the Closing Summary

### 15.1 The Glossary

**As-of timestamp.** The instant at which a version of reference data was current, recorded so a later reader knows which version a decision saw.

**Business date.** The accounting date a run belongs to, supplied as an explicit input rather than read from the wall clock.

**Business-day calendar.** The set of days a given scheme, market, currency or counterparty treats as open; not one calendar but one per scheme, per counterparty and per currency.

**Cut-off.** The time on a business date after which a submission enters the next processing cycle; a business rule that changes with the scheme's rulebook.

**Decision record.** The artefact written at decision time that lets the decision be re-derived: inputs as received, pinned-set digest, rules, model identity, raw output, checker verdict, business date, calendar, and any human override.

**Determinism budget.** The written, per-decision-class decision about what must reproduce, to what tolerance, and who accepted the residual.

**Effective-dated.** Describing a reference artefact that carries the date from which a version applies, so the version in force on a given business date is recoverable.

**Entry date.** The date on which a payment under a multi-day scheme is entered to the recipient's account, as distinct from the day it was submitted.

**Fee table.** An effective-dated, versioned table of fees or rates per product and tier; data that changes on a business schedule, not code that ships with a release.

**Fixing.** The specific published rate-setting event a system uses, as distinct from the source that publishes it and the timestamp at which it was read.

**Holiday table.** The scheme-specific list of closed days; distinct from a library's default calendar and from another scheme's table.

**Minor unit.** The number of decimal places a currency uses, defined by ISO 4217 and differing between currencies (0, 2 or 3 exponents).

**Pinned set.** The named, digest-addressed, immutable collection of every versioned reference artefact a run consumed, and the input to the replay.

**Reference data.** The standing and market data a decision reads: calendars, rates, fees, limits, counterparty static, product parameters and mappings.

**Replay.** Re-deriving a decision from its record and pinned set in an isolated environment, and failing loudly when the world moved.

**Reproducible.** A third party, given the record and the pinned set, re-derives the same decision without asking the original team.

**Rounding convention versus rounding mode.** The convention is how many places and which rule a product uses; the mode is the tie-breaking behaviour (half-up, half-even, and others). They are two decisions, and teams often pin neither.

**Settlement date.** The date on which a transfer becomes final, as distinct from the date funds are economically due.

**Value date.** The date on which funds are economically due under a payment, as distinct from the date a message is sent or a transfer settles.

**Snapshot.** A recorded copy of a source's bytes at a stated instant, kept so the fetch can be replayed without the network.

### 15.2 The Cross-References

| Guide | Read it for | Relationship to this guide |
|---|---|---|
| [deterministic_engineering_guide.md](../deterministic_engineering_guide.md) | The argument for determinism: the sources-of-nondeterminism taxonomy, deterministic replay, deterministic simulation testing, deterministic arithmetic, and the eight-part treatment of LLM nondeterminism including Section 9.7's finding that no vendor guarantees bit-reproducible output | Parent for the argument. This guide assumes it and does not re-argue it; Section 9.8's three-point sketch is the starting point this guide turns into a banking procedure |
| [durable_ai_agent_workflows_guide.md](../durable_ai_agent_workflows_guide.md) | Durable execution, replay of workflow history, the durable agent loop, HITL and saga, the reference architecture and the loan-approval case study, and workflow history as audit trail in Section 29 | Adjacent, not overlapping. Durability is resumability; this guide is about reproducibility, and Section 6.3 states the difference |
| [production_ready_llm_agents_guide.md](production_ready_llm_agents_guide.md) | Generic production readiness: requirements, design, reliability, testing, deployment, operations, cost and security | Sibling for the engineering baseline. This guide assumes a production-grade system and adds only the banking-determinism layer |
| [agents_work_fall_apart_guide.md](agents_work_fall_apart_guide.md) | Why agents fail in production and the design response, which `deterministic_engineering_guide.md` Section 9.8 defers to | Sibling for the design decision. This guide takes that decision and makes it operational for a bank's reference data |

### 15.3 The Closing Summary

The argument fits in a short chain. A banking decision is a function of the model and of the bank's reference data, and the model is usually the smaller term. Lowering the temperature pins the smaller term and leaves the larger ones free, so a temperature-zero system can be perfectly repeatable in a demo and completely irreproducible across a business date. The fix is to make the bank's own nondeterminism - calendars, rounding conventions and modes, rate sources and snapshot moments, fee tables, cut-offs, standing data and the business clock - explicit, versioned and pinned, and to give the whole collection one name and one digest. That pinned set, together with a decision record written at decision time, makes the decision re-derivable by a stranger, which is the only definition of "truly" that survives an auditor. The replay test demonstrates the property rather than asserting it. The determinism budget prices the requirement per decision class, so the effort goes where the variance actually is. And the honest concessions in Section 10 keep the guide from claiming a total determinism it cannot deliver.

What remains is discipline rather than technology. The mechanics in Section 3 are ordinary; the failure modes in Section 11 are ordinary; the fix in Section 12 was four changes to reference data and none to the model. The reason the seam exists is that the people who understand the model and the people who understand the bank's calendars do not sit in the same review, and the guide's job is to put them there. A team that does that can use an ordinary model and still reproduce a decision. A team that pins only the sampler will pass its demo and fail its first reconciliation, and the term that moved will be the one nobody thought to pin.

**truly deterministic banking agents are not achieved by lowering the temperature, but by making the bank's own nondeterminism explicit and pinned, so the model's variance becomes the smallest and most visible term rather than the one nobody thought to look for.**
