# Site Reliability Engineering: The Canon — the SLI, the SLO, the Error Budget, the Burn Rate, the Policy, Toil, On-Call, the Postmortem, Capacity and Change — A Guide

> **Author:** Jack Liu Shurui, Solution Architect
> **Series:** Technology Guides — the operations, reliability and AI-engineering cluster
> **Audience:** SRE and platform engineers who must build the measuring apparatus; service owners and heads of technology who must sign a target and live with the freeze it implies; change managers who are asked to accept that an accounting figure can stop a release; and solution architects who must defend the number in front of a board, an auditor or a regulator.

*This is the guide that owns the canon itself. It does not stand beside the canon looking at it — it prints the definitions, the arithmetic, the policy sentences and the measurement method, then prints the case against each of them. The canon is the discipline Google wrote down in two books and a set of appendices; the neighbouring guides in this repository each own a view *of* it (what AI changes about it, how it sits inside ITIL, how the availability maths is designed for, what an incident commander does with an alert), and every one of them defers here for the objects themselves. What this guide owns is the ten objects in the title, the arithmetic that turns four of them into numbers, and the failure modes that turn the numbers into theatre.*

**Series / boundary declared by name.** Measured this pass on **2026-12-27** across the repository's **726** markdown files: `\bSLO\b` appears in **48** files, `\bSLI\b` in **12**, `error budget` in **26**, `site reliability` (case-insensitive) in **11**, `\btoil\b` in **8** — and **no dedicated SRE canon guide existed**. The canon was scattered across three thin sites: the single §2 "The Canon in One Page, Cross-Referenced" of [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md), which explicitly defers on the canon and does not re-derive it; the short §6 "The SRE Overlay" of [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md), which is an overlay inside an ITIL-facing guide and quotes the Workbook's policy sentences without their derivation; and §2.3 of [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md), which is a design guide's availability section. The other `error budget` holders are design-side or incident-side, not canon-side: [chaos_engineering_guide.md](chaos_engineering_guide.md) (a tolerance band for experiments, §7), [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) (§4.2, the alerting decision), [ai_llm/agentops_guide.md](ai_llm/agentops_guide.md) (an agent SLI set), [nalsd_system_design_guide.md](nalsd_system_design_guide.md), [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md), [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md), and [../management/resilience_engineering_guide.md](../management/resilience_engineering_guide.md). None of them owns the canon as a subject. This one does, and therefore reprints the objects its siblings summarised.

**What this guide does NOT do.** It does not re-explain what AI changes about measurement, the budget's two ledgers, toil in the AI era, the agent in the rotation or blamelessness when the actor was a model — [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) §3–§11 owns all of that and this guide defers to it in one line each time. It does not re-explain the ITIL service-management frame, the incident/problem/change practices, or the L1/L2/L3 and escalation machinery — [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §2–§5 and §7 own them. It does not re-derive the nines table, MTBF/MTTR, series and parallel availability, or "100 is the wrong target" as a design argument — [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2 owns them, and this guide cross-references rather than repeats (it prints the error-budget arithmetic because that arithmetic is the canon's own, and it prints the one table row that the design guide and the primary source disagree about — §4.4). It does not re-explain rolling, blue-green, canary and flag mechanics ([zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §3), drift and retraining (the MLOps sibling), incident command ([incident_management_best_practices_guide.md](incident_management_best_practices_guide.md)), or failure injection ([chaos_engineering_guide.md](chaos_engineering_guide.md)). It is not a standards document and confers nothing.

**Jurisdiction and sourcing constraint.** Every quoted definition, threshold, policy sentence and figure below was read this pass at the page named beside it, on **2026-12-27**, from `sre.google` with a browser user-agent: the *Site Reliability Engineering* book (O'Reilly, **2016**, ISBN 978-1-491-92912-4, edited by Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy — verified from the book's own copyright page) and *The Site Reliability Workbook* (O'Reilly, **2018**, ISBN 978-1-492-02950-2, edited by Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara and Stephen Thorne — verified from the Workbook's own copyright page). Thirty-three pages were retrieved and read for this pass and are listed in §15. **No figure is asserted from memory.** Where a thing could not be read at a primary source it is marked ❌ and listed in §16 rather than filled in. There is **no benchmarking figure, no market size, no vendor ranking and no vendor market share** anywhere in this guide. **Cymbal Bank is a fictional bank and is the only institution described in the worked example; every number in §14 is invented arithmetic for a fictional estate and is labelled as such.** No real bank's internal arrangements are described.

**Cross-references used throughout:** [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) (what AI changes: §3–§4 measurement and the second ledger, §5 toil, §6 on-call, §7 the postmortem), [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) (the ITIL frame and §6 the SRE overlay), [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) (§2 the availability maths, §3 deployment strategies, §7 chaos, §8 resilience patterns), [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) (incident response, §4 detection and its §4.2 on alerting), [chaos_engineering_guide.md](chaos_engineering_guide.md) (failure injection and game days), [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) (§2 the regulatory regimes, §5 important business services and impact tolerances, §8 RTO/RPO, §10 third-party resilience), and [../management/resilience_engineering_guide.md](../management/resilience_engineering_guide.md) (the safety-science cousin — a different discipline with a different canon).

**Status legend (used in the claims audit and throughout):** ✅ verified at a primary source this pass · ⚠ partially verified (secondary source, or a primary source confirms only part) · ❌ could not be verified.

### Table of Contents

1. [Overview, Decoder, Thesis, and the Seam Declared by Name](#1-overview-decoder-thesis-and-the-seam-declared-by-name)
2. [The Canon's Two Books, and What Each One Owns](#2-the-canons-two-books-and-what-each-one-owns)
3. [The Indicator: What an SLI Is](#3-the-indicator-what-an-sli-is)
4. [The Objective and the Budget Arithmetic](#4-the-objective-and-the-budget-arithmetic)
5. [Burn Rate: The Alerting Arithmetic](#5-burn-rate-the-alerting-arithmetic)
6. [The Error Budget Policy and Its Four Decisions](#6-the-error-budget-policy-and-its-four-decisions)
7. [Gaming the Policy: How a Budget Is Laundered](#7-gaming-the-policy-how-a-budget-is-laundered)
8. [Toil: Six Attributes, One Cap, and How to Measure It](#8-toil-six-attributes-one-cap-and-how-to-measure-it)
9. [On-Call: The 25% Rule and Its Integer Consequences](#9-on-call-the-25-rule-and-its-integer-consequences)
10. [The Postmortem: Blamelessness, Triggers, and the Action-Item Graveyard](#10-the-postmortem-blamelessness-triggers-and-the-action-item-graveyard)
11. [Capacity: Load, Headroom, and the Launch Spike](#11-capacity-load-headroom-and-the-launch-spike)
12. [Change and Release: Canarying as a Budget Instrument](#12-change-and-release-canarying-as-a-budget-instrument)
13. [The Case Against the Canon](#13-the-case-against-the-canon)
14. [The Cymbal Bank Worked Example](#14-the-cymbal-bank-worked-example)
15. [The Claims Audit](#15-the-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [The Glossary, the Cross-References, and the Closing Sign-off](#17-the-glossary-the-cross-references-and-the-closing-sign-off)

### Reading paths

- **SRE and platform engineers** — §3 (the indicator and its denominators), §4 (where 43.2 minutes comes from), §5 (the burn-rate numbers and why they are not constants), §8 (how to measure toil without creating it), §12 (canarying as a budget instrument).
- **Service owners and engineering leadership** — §4, §6 (what the four policy decisions commit you to), §7 (the loopholes you will be offered), §9 (why the on-call cap is an integer problem), §13 (the case against).
- **Change managers and risk** — §6 (the freeze as an accounting fact, not an opinion), §7 (exemptions and miscategorisation), §13, §14.6 (what a regulator does and does not see in a budget).
- **General readers** — §1, §4, §5, §13, §14, §17.

Each section stands alone; the tables are the quick reference; every primary-source claim carries the page it came from.

---

## 1. Overview, Decoder, Thesis, and the Seam Declared by Name

### 1.1 The short answer

Site reliability engineering is one promise and four instruments. The promise: a service's reliability can be written down as a number the user would recognise. The instruments: an **indicator** that measures the user's experience rather than the machine's mood; an **objective** that states how much of the bad outcome is tolerable over a window; a **budget** that is the arithmetic consequence of the objective and that gets spent by outages *and* by changes; and a **policy** that says what happens when the budget is gone. Around those four sit the operating constraints that keep the discipline from decaying into a helpdesk: a **cap on operational work** so that engineering time exists, a **roster** sized so the cap holds, a **blameless written account** after every event worth accounting for, and a **release process** whose pace is governed by the budget rather than by opinion.

Nothing in that paragraph is a technology. That is the first thing to understand about the canon: it is a *measurement-and-accountability* framework, and the only thing it demands of the measured system is that the promise be observable. This is why it survives contact with servers, with mainframes, with batch, and — as the sibling argues — with models.

### 1.2 The decoder

| Term | What it means in this guide | The primary page |
|---|---|---|
| **SLI** | The measurement: "a carefully defined quantitative measure of some aspect of the level of service that is provided" (book, ch. 4). | Book ch. 4 |
| **SLO** | "A target value or range of values for a service level that is measured by an SLI"; a natural structure is SLI ≤ target (book, ch. 4). | Book ch. 4 |
| **SLA** | "An explicit or implicit contract with your users that includes consequences of meeting (or missing) the SLOs they contain" (book, ch. 4). The test: what happens if the target is missed? | Book ch. 4 |
| **Error budget** | "1 minus the SLO of the service" (Workbook, Appendix B). The tolerable volume of bad outcome in a window. | Workbook App. B |
| **Burn rate** | "How fast, relative to the SLO, the service consumes the error budget" (Workbook, ch. 5). Burn rate 1 exhausts the window's budget exactly at the window's end. | Workbook ch. 5 |
| **Error budget policy** | The written rule that converts a spent budget into a consequence: halt changes, write a postmortem, escalate. | Workbook App. B |
| **Toil** | "The kind of work tied to running a production service that tends to be manual, repetitive, automatable, tactical, devoid of enduring value, and that scales linearly as a service grows" (book, ch. 5). | Book ch. 5 |
| **Operational work** | The wider category the 50% cap is written against — toil *and* non-toil operational work (Workbook, ch. 6). | Workbook ch. 6 |
| **On-call** | Being available for a set period and ready to respond to production incidents with appropriate urgency (Workbook, ch. 8). | Workbook ch. 8 |
| **Postmortem** | A written account of an incident that "focus[es] on identifying the contributing causes … without indicting any individual or team" (book, ch. 15). | Book ch. 15 |
| **Change** | The term the canon uses for both code and configuration releases — the two are the same act for budget purposes. | Workbook App. B |
| **Capacity** | The resource model behind the request rate, not the request rate itself (book, ch. 21). | Book ch. 21 |

### 1.3 The thesis, in one sentence

**The canon is an accounting system for risk, and its strength and its weakness are the same property: it converts a political argument about reliability into a number, which means whoever defines the number's numerator, its denominator, its window and its exceptions controls the argument.**

Everything in this guide is either the arithmetic that makes the conversion honest (§3–§6, §8–§12) or the audit of where it stops being honest (§7, §13). The guide prints both. A reader who finishes §6 convinced and puts the book down will not have read this guide; §7 and §13 exist because the object being defended is an accounting system, and accounting systems fail at their edges.

### 1.4 The seam declared by name

| Owner (sibling guide) | What it owns, in one clause | What this guide does with it |
|---|---|---|
| [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) | What AI changes about measurement, the error budget, toil, on-call and the postmortem; its §2 is a one-page summary that defers here. | Points at it for every AI-era consequence; re-derives none of it. |
| [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §6 | The ITIL-facing overlay: toil, error budget, the overlay table, inside a service-management guide. | Supplies the *substance* that guide's §6 summarises; keeps the ITIL frame out of here. |
| [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2–§8 | The design side: the nines, MTBF/MTTR, series and parallel availability, deployment strategies, resilience patterns, chaos. | Cross-references the maths and the deployment mechanics; prints only the error-budget arithmetic, which is the canon's. |
| [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) | Incident response: declaration, severity, roles, communication, mitigation, the postmortem review. | Cross-references §4.2 for the alerting decision; this guide owns the burn-rate maths behind it. |
| [chaos_engineering_guide.md](chaos_engineering_guide.md) | Failure injection, steady-state hypotheses, game days; the experiment's tolerance is derived from the budget. | Cross-references; does not restate an experiment method. |
| [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) | The regulator-facing frame: regimes, BIA, impact tolerances, RTO/RPO, third-party resilience. | Cross-references in §14.6; asserts no supervisory requirement. |
| [../management/resilience_engineering_guide.md](../management/resilience_engineering_guide.md) | Resilience *engineering* in the safety-science sense (Hollnagel, Safety-I/II, work-as-done). | Named once, in §10, to keep two disciplines with similar names apart. |

### 1.5 What this guide does not do

It does not restate the availability maths' derivations, the ITIL practices, the incident lifecycle, the deployment strategies or the AI-era consequences. It prints no benchmark, no market size, no vendor comparison, no salary figure, no headcount survey and no adoption percentage. It does not claim that any of the figures it quotes from the 2016 and 2018 books are current measurements of anything — they are the canon's own examples, dated, and they are quoted as such. It does not treat the canon as uniform: where the two books disagree with each other, or where a figure in the canon disagrees with the sibling guide that cites it, the disagreement is printed rather than smoothed (§4.4, §5.4).

### 1.6 How to read it

If the objects are unfamiliar, read §1.2 and §2 and stop. If you have to defend a number, read §4 and §5 with a calculator. If you are being asked to sign a freeze policy, read §6 and then §7 — the second section is the one that tells you what you are actually signing. If you suspect the whole apparatus is a way of avoiding hard management decisions, read §13 first; it is written to give that suspicion its best case, and it is the section this guide would most like to be argued with.

---

## 2. The Canon's Two Books, and What Each One Owns

The canon is two books, not a standard. The first — *Site Reliability Engineering: How Google Runs Production Systems* — was published by O'Reilly in **2016**, edited by Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (ISBN 978-1-491-92912-4, verified on the book's own copyright page this pass). It has **34 chapters** in five parts plus **six appendices** (A–F), and its table of contents is the one piece of metadata worth knowing because this guide cites chapters by number constantly.

The second — *The Site Reliability Workbook* — was published by O'Reilly in **2018**, edited by Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara and Stephen Thorne (ISBN 978-1-492-02950-2, verified on the Workbook's copyright page this pass), and carries the copyright line "2018 Google, Inc." It has **21 chapters** plus **three appendices** and an index.

The division of labour between them matters, because most citations in the wild cite "SRE" without saying which:

| Object | The 2016 book (the *why* and the *what*) | The 2018 Workbook (the *how*, with the numbers) |
|---|---|---|
| Indicators and objectives | ch. 4 "Service Level Objectives": SLIs, objectives, agreements, aggregation, choosing targets. | ch. 2 "Implementing SLOs" (Table 2-1's SLI menu); App. A "Example SLO Document". |
| Risk and the budget | ch. 3 "Embracing Risk": risk tolerance, the availability target as "both a minimum and a maximum", the motivation for error budgets. | App. B "Example Error Budget Policy" — the actual sentences. |
| Turning SLOs into alerts | ch. 6 "Monitoring Distributed Systems": symptoms, the four golden signals, black-box versus white-box. | ch. 5 "Alerting on SLOs": the four alert properties, six iterations, Tables 5-4 to 5-9. |
| Toil | ch. 5 "Eliminating Toil": the six attributes, the 50% goal, why less toil is better. | ch. 6 "Eliminating Toil": how to *measure* it, and a toil taxonomy. |
| On-call | ch. 11 "Being On-Call": the 25% cap, the eight-engineer derivation, the two-incident shift. | ch. 8 "On-Call": shift length, pager load, the overload case study. |
| The postmortem | ch. 15 "Postmortem Culture": blamelessness, triggers. | ch. 10 "Postmortem Culture" and App. C "Results of Postmortem Analysis" — the trigger statistics. |
| Release | ch. 8 "Release Engineering": the four principles. | ch. 16 "Canarying Releases": canary, control, duration, one canary at a time. |
| Load and capacity | ch. 21 "Handling Overload": QPS as a bad capacity model, criticality. | ch. 11 "Managing Load": balancing, autoscaling. |
| Availability arithmetic | App. A "Availability Table": the nines table. | ch. 5's burn-rate tables. |

Two structural observations follow, and they are this guide's first argument rather than a quotation.

**First: the canon's numbers live in the Workbook, and the canon's principles live in the book.** Every arithmetic claim that a sceptical reader will ever challenge — the 43.2 minutes, the 1,000 errors per million, the 14.4× burn rate, the 2% and 5% budget-consumption thresholds — is in the 2018 Workbook or the 2016 Appendix A. The 2016 book is almost entirely free of arithmetic on purpose: it is arguing for a way of deciding. A practitioner who has read only the 2016 book has the philosophy and none of the numbers, which is exactly the state in which the apparatus gets described as "cultural" and then abandoned.

**Second: the Workbook was written by people who had run the machinery for years and had watched it fail.** Its chapters are candid in a way the first book is not — it says outright that the naive SLO alert is inadequate, that a team may have "an SLO without teeth", and that the recommended alerting parameters are "starting point[s]" whose right value "depend[s] on the service". That candour is the most valuable thing in the canon and this guide leans on it heavily in §7 and §13.

What the canon is *not*, stated once: it is not a standard, not a certification, not an audit framework, and it confers no compliance. It has no clause numbers. It is two books and a set of appendices published between 2016 and 2018, whose empirical claim to authority rests on one organisation's practice and on a handful of case studies contributed by two customer organisations (Evernote and The Home Depot, Workbook ch. 3) ✅. The sibling guide that owns the ITIL frame has already made the comparative point — SRE is one of four frameworks and composes with the others ([operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §7) — and this guide takes that as settled.

---

## 3. The Indicator: What an SLI Is

### 3.1 The definition, and the two questions it carries

"An SLI is a service level indicator — a **carefully defined quantitative measure** of some aspect of the level of service that is provided" ✅ (book, ch. 4, extracted 2026-12-27). The weight is on *carefully defined*: the definition is not "a number you can graph", it is a number whose numerator, denominator, measurement point and window have each been chosen and written down. The Workbook's Appendix A demonstrates what "written down" means — an SLO document with a status, an author (Steven Thurgood), a date (2018-02-19), reviewers, approvers and a revisit date, in which the availability SLI reads "count of 'api' http_requests which do not have a 5XX status code divided by count of all 'api' http_requests", measured from load balancer metrics, over a four-week rolling window ✅. That is the form: an expression, a source, a window.

The book then distinguishes the terms in a way worth quoting because the distinction is routinely lost: an SLO is "a target value or range of values for a service level that is measured by an SLI", so a natural structure is "SLI ≤ target, or lower bound ≤ SLI ≤ upper bound"; and an SLA is "an explicit or implicit contract with your users that includes consequences of meeting (or missing) the SLOs they contain" ✅ (book, ch. 4). The book's own test for which one you have is one question: *what happens if the target is missed?* If the answer is money, you have an SLA. If the answer is that the team stops shipping features and writes a postmortem, you have an SLO plus a policy (§6).

This has a consequence that the design-side sibling states and this guide will not re-argue: the internal target is normally tighter than the external contract, and "100 is the wrong target" because perfection is neither achievable nor wanted ✅ ([zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.3; book ch. 3 states the principle as "**100% is probably never the right reliability target**: not only is it impossible to achieve, it's typically more reliability than a service's users want or notice" ✅). The canon's framing of the target is the sharper one and is worth keeping: "we view the availability target as **both a minimum and a maximum**" — a target is a claim about how much unreliability you are willing to *buy*, and exceeding it by a wide margin is a waste of feature opportunities ✅ (book, ch. 3).

### 3.2 The seven shapes

The Workbook's Table 2-1 is the canon's SLI menu ✅ (extracted 2026-12-27). It is short, and its shortness is the point — the canon (and this guide, following it) is *deflationary* about SLIs: seven shapes, no more.

| Service class | SLI type | What is actually measured (Workbook ch. 2, Table 2-1) |
|---|---|---|
| Request-driven | Availability | The proportion of requests that resulted in a successful response. |
| Request-driven | Latency | The proportion of requests that were faster than some threshold. |
| Request-driven | Quality | The proportion served in an undegraded state, where the service degrades gracefully (the Workbook's example: generic imagery when a datastore is down). |
| Pipeline | Freshness | The proportion of data updated more recently than some time threshold. |
| Pipeline | Correctness | The proportion of records coming in that produced the correct value coming out. |
| Pipeline | Coverage | Batch: the proportion of jobs that processed above a target amount of data; streaming: the proportion of incoming records processed within a time window. |
| Storage | Durability | The proportion of records written that can be successfully read. |

Two entries in that table carry a warning that is easy to read past. **Coverage** is the only shape that measures *the absence of work* — records that never arrived at all are invisible to a correctness SLI, which is why a pipeline's worst failure (a silent stall) is invisible to its availability SLI. And **durability** carries the Workbook's own caution, which is the best two-sentence argument in the canon about why an aggregate indicator misleads: "the data that the user wants may be only a small portion of the data that is stored" — if you have a billion records spanning ten years and today's records are unreadable, the user is unhappy "even though almost all of their data is readable" ✅ (Workbook ch. 2).

The canon's advice on how many to run is explicit: "We recommend choosing a small number (**five or fewer**) of SLI types that represent the most critical functionality to your customers" ✅ (Workbook ch. 2). It also recommends *several grades* on one indicator where the distribution matters: the Workbook's example sets a latency SLO as "90% of requests are faster than 100 ms, and 99% of requests are faster than 400 ms", so that the median experience and the tail are both covered ✅. And the book is categorical about which statistic to use: "We generally prefer to work with percentiles rather than the mean (arithmetic average) of a set of values" ✅ (book, ch. 4) — because the mean of a long-tailed latency distribution is a number no user experiences.

### 3.3 The measurement point, and why it is a decision and not a detail

The Workbook is unusually direct here: to improve the *quality* of an SLI, "move the measurement closer to the user" — "Instead of measuring success/latency at the server, measure it at the load balancer or on the client" ✅ (Workbook ch. 2). Every server-side success rate is a proxy that flatters the service: it counts a request that timed out in the client's network as a success if the server logged 200 before the connection died. The Appendix A SLO document measures its API availability from the load balancer and its HTTP-server availability from the load balancer too ✅. The canon's position is that the measurement point is part of the SLI's definition, not an instrumentation preference, because moving the point changes the number and therefore changes the budget.

### 3.4 The window, and the one piece of advice that is arithmetic rather than policy

The Workbook's ch. 2 has a section "Choosing an Appropriate Time Window" whose content is almost entirely mechanical and therefore worth printing ✅ (extracted 2026-12-27):

- **Rolling windows are "more closely aligned with user experience**: if you have a large outage on the final day of a month, your user doesn't suddenly forget about it on the first day of the following month." ✅
- **"We recommend defining this period as an integral number of weeks so it always contains the same number of weekends."** A 30-day window contains four weekends in some periods and five in others; if weekend traffic differs, "your SLIs may vary for uninteresting reasons" ✅.
- **Calendar windows are "more closely aligned with business planning and project work"** and are used to decide where next quarter's headcount goes; their cost is that "in the middle of the quarter, it is impossible to know how many requests you will receive for the rest of the quarter", so mid-quarter decisions must speculate about the remaining budget ✅.
- **Shorter windows allow faster course correction** — missing the previous week's SLO lets you prioritise bugs now rather than at quarter-end ✅.

Evernote's published case study is the counter-example that makes the point: it deliberately chose a **calendar month** at 99.95% uptime "to keep us focused and organized", and it counted maintenance windows as downtime because "we could not assume that all of our hundreds of millions of users knew about our published maintenance windows" ✅ (Workbook ch. 3). Both choices are defensible; neither is the canon's default. But the second one — maintenance counts as downtime — is the one that quietly links the SLI to the budget, and it is why §4's arithmetic bites.

### 3.5 The failure modes of an indicator

Four, and they are all in the primary source rather than invented here:

1. **A denominator that excludes the harmed.** The Workbook's own policy lists, as a reason a team may *continue* feature work after missing its SLO, "the error budget was consumed by users out of scope for the SLO (e.g., load tests or penetration testers)" ✅ (Workbook App. B). The exclusion is legitimate — and it is also the first lever anyone reaches for in §7.
2. **An indicator whose implementation is wrong.** The Workbook is explicit that a team which is "getting too many false positives or false negatives … also need[s] to improve the SLI implementation", and that the fix is either better quality (measure closer to the user) or better coverage (capture a higher proportion of interactions) ✅ (Workbook ch. 2).
3. **A metric that measures the machine's internal state.** The canon is consistent across both books and the incident sibling has already ruled on it: page on symptoms, keep cause-based heuristics "as aids to debugging problems" ✅ (book, ch. 6, quoted in [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) §4.1). The four golden signals — latency, traffic, errors, saturation — are the canon's minimal symptom set: "If you can only measure four metrics of your user-facing system, focus on these four" ✅ (book, ch. 6).
4. **A target picked from current performance.** The Workbook says the first book advised against this "because this can commit you to unnecessarily strict SLOs", and then concedes the practical case: current performance "can be a good place to start if you don't have any other information" — while warning that "if your service returns successful requests 99.999% of the time in less than 10 ms, any significant regression from that baseline may make [customers] unhappy" ✅ (Workbook ch. 2). This is the canon arguing with itself, and both halves are right: an SLO inherited from a number that was never a promise is a promise nobody signed.

The last failure mode deserves its own sentence because it is the one an architect will meet in a real governance forum: **an SLO is a promise about the aggregate, so a satisfied SLO can coexist with a badly harmed subset.** The canon's own mitigation is the multiple-grades design of §3.2 ("90% faster than 100 ms *and* 99% faster than 400 ms") plus per-customer or per-route SLIs. Where it does not mitigate is the durability case above: "almost all of their data is readable" is a green SLI and a real outage.

---

## 4. The Objective and the Budget Arithmetic

This is the section that carried the most compression risk in the sibling guides, and the one the canon's own arithmetic makes unavoidable: the availability *side* of the maths belongs to [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2, but the error-budget arithmetic is the canon's own and is printed here in full, including where each figure comes from and the one place where the canon and the sibling guide disagree.

### 4.1 The one-line definition

"An error budget is **1 minus the SLO** of the service. A 99.9% SLO service has a 0.1% error budget" ✅ (Workbook, Appendix B, extracted 2026-12-27). That is the whole of the definition. Everything else is the choice of unit the 0.1% is measured in — time, requests, or some other counted unit of work — and the choice of window over which it is allowed to accrue.

The definition implies the relationship the whole discipline rests on: **the budget is not a tolerance you negotiate per incident, it is the arithmetic remainder of a promise.** A 99.9% SLO *means* a 0.1% budget; there is no room to argue that this particular outage "shouldn't count" without either changing the SLO or inventing an exclusion (§7).

### 4.2 Where "43.2 minutes" comes from

The number is not folklore; it is a table with stated denominators. The book's Appendix A publishes the availability table as the "allowed unavailability window" per year, per quarter, per month, per week, per day and per hour, and its rows for the two targets that matter most in practice read ✅ (book, App. A, extracted 2026-12-27):

| Availability | per year | per quarter | per month | per week | per day | per hour |
|---|---|---|---|---|---|---|
| 99.9% | 8.76 hours | 2.16 hours | **43.2 minutes** | 10.1 minutes | 1.44 minutes | 3.6 seconds |
| 99.95% | 4.38 hours | 1.08 hours | **21.6 minutes** | 5.04 minutes | 43.2 seconds | 1.8 seconds |
| 99.99% | 52.6 minutes | 12.96 minutes | 4.32 minutes | 60.5 seconds | 8.64 seconds | 0.36 seconds |

Reverse-engineer any cell and the book's denominators fall out immediately: a year is **365 days**, a quarter is **90 days**, a month is **30 days**, a week is **7 days**, a day is 24 hours, an hour is 60 minutes. So:

- 0.001 × 365 × 24 = **8.76 h** per year ✅
- 0.001 × 90 × 24 = **2.16 h** per quarter ✅
- 0.001 × 30 × 24 × 60 = **43.2 min** per month ✅
- 0.0005 × 30 × 24 × 60 = **21.6 min** per month at 99.95% ✅

This is the honest provenance of the figure. **43.2 minutes is 0.1% of a 30-day month**, and it is 43.2 and not 43.8 because the canon defines its month as 30 days rather than as one twelfth of a year. The book's own ch. 3 gives the same arithmetic in the annual form: "a system with an availability target of 99.99% can be down for up to **52.56 minutes in a year**" ✅ (note the two forms: 52.56 is 0.0001 × 365 days × 24 × 60, and the appendix's row prints the rounded 52.6).

### 4.3 The disagreement with the sibling guide, printed rather than smoothed

[zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.1 and §2.5 print **43.8 minutes/month** at 99.9% and **21.9 minutes/month** at 99.95% (and 8.77 hours/year at 99.9%), on a year of 365.25 days: 0.001 × 30.4375 × 24 × 60 = 43.83 min. Both are correct arithmetic. The difference is the length of the month, and it is 1.4%.

Why this matters rather than being pedantry: **any figure of this family is only meaningful with its divisor stated**, and the divisor is a policy choice, not a physical constant. Three consequences a practitioner should carry:

1. **The canon's numbers are 30-day numbers.** Every burn-rate constant in §5 is calibrated on a 720-hour window. If you adopt a four-week (28-day, 672-hour) rolling window — which the Workbook's own Appendix A SLO document does, and which the Workbook recommends in ch. 2 as an "integral number of weeks" — then **the canon's burn-rate constants are wrong for you** and must be rescaled (§5.4). A team that pastes the 14.4× alert rule into a 28-day-window SLO has built an alert that fires at the wrong sensitivity and will be argued about.
2. **A calendar month is not a fixed number of minutes.** A 31-day month at 99.9% allows 44.64 minutes and a 28-day February allows 40.32 minutes. A budget defined per calendar month therefore *gives you different budgets in different months*, which is fine if it is written down and a source of endless dispute if it is not. This is the strongest practical argument for a rolling window and the reason the Workbook recommends one.
3. **Write the divisor in the document.** The Appendix A SLO document's strength is that the window is stated in the document ("The SLO uses a four-week rolling window" ✅), so the arithmetic has a basis. Most SLO disputes are disputes about an unstated denominator.

The one thing to take from the disagreement is not who is right. It is that the design-side sibling and the canon are computing two different promises — one annualised at 365.25 days, one monthly at 30 — and both are quoted around this repository. When a document in this estate says "21.6 minutes of budget per month", the reader should now know which table it came from.

### 4.4 The same budget in requests, and why the two forms are not convertible

The Workbook expresses the budget in errors as well as in time: "If our service receives **1,000,000 requests in four weeks**, a 99.9% availability SLO gives us a budget of **1,000 errors** over that period" ✅ (Workbook, App. B). That is 0.001 × 1,000,000. The book's ch. 3 does the same at a different scale and target: "a system that serves **2.5M requests in a day** with a daily availability target of 99.99% can serve up to **250 errors**" ✅. And the Workbook's ch. 5 fixes the conversion for alerting: with a 99.9% SLO over 30 days, a constant 0.1% error rate "uses exactly all of the error budget: a **burn rate of 1**" ✅.

The two forms — minutes and error counts — are **not** interchangeable, and the reason is in the primary source. The book's Appendix A note says an aggregate unavailability metric ("X% of all operations failed") "is more useful than focusing on outage lengths for services that may be partially available — for instance, due to having multiple replicas, only some of which are unavailable — and for services whose load varies over the course of a day or week rather than remaining constant" ✅. And ch. 3 is blunter about time-based availability at scale: "At Google, however, a time-based metric for availability is usually not meaningful because we are looking across globally distributed services" — if any subset is serving somewhere, the service is "at least partially 'up' at all times" ✅.

The conversion only holds under one assumption that is almost never true: that a minute of "unavailability" equals a minute at full traffic. Three failure modes follow directly, and they are arithmetic rather than cultural:

- **A partial failure is invisible to the time-based budget and lethal to the request-based one.** A routing fault that fails 30% of requests for an hour costs the request-based budget an hour's worth of 30% error, and costs a time-based budget *zero* if the health check stays green. The SLI must therefore be the request-based one wherever the service can be partially available ✅ (book, App. A).
- **A low-traffic window spends less budget than a high-traffic one, and the time-based budget cannot tell.** Twenty minutes of outage at 03:00 and twenty minutes at 12:00 are the same withdrawal from a minutes budget and very different withdrawals from an error budget. The Workbook makes the point in the other direction when it warns that alerting "can become particularly sensitive to nonsignificant events during low-traffic periods" ✅ (Workbook ch. 5).
- **A maintenance window spends budget in both forms and is invisible to neither.** This is the point that makes the budget a management instrument. Evernote counted maintenance as downtime because uninformed users experience it as downtime ✅ (Workbook ch. 3); the Workbook's policy says releases "including data changes" proceed "according to the release policy" — that is, under the same accounting ✅ (App. B). A ten-minute user-visible maintenance window at a 99.95% target is 10/21.6 = **46% of a 30-day month's budget** — the arithmetic that [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.5 uses to turn "the business refuses the maintenance window" from an opinion into a fact, and which this guide reprints because it is the budget's arithmetic rather than the design guide's.

### 4.5 The budget as an incentive — the book's own account

The canon does not pretend the budget is only arithmetic. Book ch. 3, in the section "Motivation for Error Budgets", states the diagnosis the mechanism was built to answer ✅ (extracted 2026-12-27):

- "Product development performance is largely evaluated on product velocity, which creates an incentive to push new code as quickly as possible. Meanwhile, SRE performance is (unsurprisingly) evaluated based upon reliability of a service, which implies an incentive to push back against a high rate of change."
- "**Information asymmetry** between the two teams further amplifies this inherent tension" — product has better visibility into the cost of writing and releasing code, SRE has better visibility into production behaviour.
- The budget's function is to let both teams "reach the same conclusion about production risk without rancor" ✅.

Two sentences in that same chapter are the preconditions the mechanism silently assumes, and both are worth quoting because they are the two things a bank's governance usually does not grant:

- "**the number of new pushes may be reduced for the remainder of the quarter**" — the budget is enforced by throttling change, which requires that change be throttlable by this mechanism and not by another one.
- "Of course, this outcome **relies on an SRE team having the authority to actually stop launches if the SLO is broken**" ✅.

That is the canon's own statement of its dependency on authority. Where the authority lives elsewhere — a change advisory board, a release calendar, a regulator's change moratorium — the budget describes a decision it cannot make. §13 makes this the centre of the case against the canon; §14.6 shows what it means in a bank.

---

## 5. Burn Rate: The Alerting Arithmetic

### 5.1 The definition, and the conversion that makes it usable

"**Burn rate is how fast, relative to the SLO, the service consumes the error budget**" ✅ (Workbook, ch. 5, extracted 2026-12-27). The scale is anchored: "The example service uses a burn rate of 1, which means that it's consuming error budget at a rate that leaves you with exactly 0 budget at the end of the SLO's time window … With an SLO of 99.9% over a time window of 30 days, a constant 0.1% error rate uses exactly all of the error budget: a burn rate of 1" ✅.

The conversion that makes the number operational is one division:

```
burn rate = observed error rate ÷ (1 − SLO)
```

For a 99.9% SLO the denominator is 0.001, so the canon's own table reads directly ✅ (Workbook ch. 5, Table 5-4):

| Burn rate | Error rate for a 99.9% SLO | Time to exhaustion |
|---|---|---|
| 1 | 0.1% | 30 days |
| 2 | 0.2% | 15 days |
| 10 | 1% | 3 days |
| 1,000 | 100% | 43 minutes |

Read the last row and then the first. **A 100% error rate exhausts a 30-day budget in 43 minutes** — which is the same 43.2 minutes as §4.2's monthly row, arrived at from the other direction ✅. The table is closed: burn rate × time-to-exhaustion = the window, always. That closure is what makes it a usable alerting scale rather than a metric, and it is worth checking against a partition on any dashboard you are handed, because a burn-rate number that does not close against the window is a number computed against some other window.

### 5.2 Turning the rate into an alert: the recommended parameters

The Workbook derives the recommended alert thresholds from two policy inputs — *how much of the budget may a single alert's event be allowed to spend* and *how long may the alert take to fire* — rather than from statistics. Its starting parameters ✅ (Workbook ch. 5, Table 5-8, "Recommended parameters for a 99.9% SLO alerting configuration", extracted 2026-12-27):

| Severity | Long window | Short window | Burn rate | Error budget consumed |
|---|---|---|---|---|
| Page | 1 hour | 5 minutes | 14.4 | 2% |
| Page | 6 hours | 30 minutes | 6 | 5% |
| Ticket | 3 days | 6 hours | 1 | 10% |

Every burn-rate figure in that table is itself arithmetic, and the derivation is one line:

```
burn rate = (fraction of budget × window in hours) ÷ (alert window in hours)
```

- 2% of 30 days in 1 hour: (0.02 × 720) ÷ 1 = **14.4** ✅
- 5% of 30 days in 6 hours: (0.05 × 720) ÷ 6 = **6** ✅
- 10% of 30 days in 3 days: (0.10 × 720) ÷ 72 = **1** ✅

And the chapter works one more to make the method explicit: "By keeping the alert window fixed at one hour and deciding that a 5% error budget spend is significant enough to notify someone, you can derive the burn rate to use for the alert … Five percent of a 30-day error budget spend over one hour requires a burn rate of **36**" — giving the rule `> 36 * 0.001` ✅. This is the most useful thing in the chapter: the parameters are not revealed constants to be adopted on faith, they are the output of two policy choices you are entitled to change.

What each threshold means in error rates, for a 99.9% SLO: 14.4 × 0.1% = **1.44%**; 6 × 0.1% = **0.6%**; 1 × 0.1% = **0.1%**. So the paging rule fires on a 1.44% error rate sustained for an hour, or a 0.6% error rate sustained for six hours; the ticket fires at the SLO's own error rate sustained for three days. The ticket rule is the one that catches the slow drip that no page would ever catch — and it is the one teams most often skip, because it generates no urgency.

### 5.3 The short window, and the 1/12 rule

The second window in Table 5-8 is not a refinement; it is the fix for the reset-time problem. The Workbook's recommendation: "A good guideline is to make the short window **1/12 the duration** of the long window" ✅. The worked example it gives is exact and worth reprinting: "After experiencing 15% errors for 10 minutes, the short window average goes over the alerting threshold immediately, and the long window average goes over the threshold after 5 minutes, at which point the alert starts firing. The short window average drops below the threshold 5 minutes after the errors stop, at which point the alert stops firing. The long window average drops below the threshold **60 minutes** after the errors stop" ✅. So the pair buys a *fast stop* without giving up the *slow start* — the alert fires only once the long window confirms a real burn, and stops as soon as the burn does.

### 5.4 The constants are 30-day constants — the rescaling this guide adds

Because the three burn-rate figures in Table 5-8 are derived from a 720-hour window, they are not universal constants. If your SLO window is the four-week rolling window the Workbook's own Appendix A uses (672 hours), the same three policy choices — 2% in 1 hour, 5% in 6 hours, 10% in 3 days — give different numbers:

| Policy choice | Burn rate on a 30-day (720 h) window | Burn rate on a 4-week (672 h) window |
|---|---|---|
| 2% in 1 hour | 14.4 | **13.44** |
| 5% in 6 hours | 6 | **5.6** |
| 10% in 3 days | 1 | **0.933** |

The ratio is 28/30 = 0.933, applied uniformly, because the burn rate of a given error rate scales with the window length. **This is arithmetic of this guide's, not a claim from the source**, and it is stated as such: the Workbook does not discuss 28-day windows, and a reader who adopts its constants verbatim on a four-week SLO will be alerting at 7% too high a sensitivity (14.4 instead of 13.44), which sounds trivial until the alert that should have fired on a Saturday does not. The general rule is the one to memorise: **a burn-rate threshold is a statement about a window, and a threshold quoted without its window is not an alert design, it is a fragment.**

### 5.5 The failure modes of burn-rate alerting

Four, all of them stated by the chapter itself rather than invented here.

1. **A single burn-rate alert has low recall — and the chapter prints the number.** Its own critique of the 36× rule: "Low recall: **A 35x burn rate never alerts, but consumes all of the 30-day error budget in 20.5 hours**" ✅ (Table 5-5). That is the arithmetic of the omission: 720 h ÷ 35 = 20.57 h. A single threshold lets you lose the month's entire budget in under a day, silently.
2. **Multiple thresholds fire together unless suppressed.** The chapter's own example: "10% budget spend in five minutes also means that 5% of the budget was spent in six hours, and 2% of the budget was spent in one hour. This scenario will trigger three notifications unless the monitoring system is smart enough to prevent it" ✅. An alert set that does not suppress is an alert set that trains its responders to close three tickets for one event.
3. **Reset time is a design parameter, not an artefact.** The four properties the chapter uses to judge an alert design — precision, recall, detection time and reset time — are owned in the alerting-decision sense by [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) §4.2, which also prints the chapter's demonstration of why the naive rule fails ("a 0.1% error rate for 10 minutes would alert, while consuming only 0.02% of the monthly error budget", and at the extreme "you could receive up to 144 alerts per day every day, not act upon any alerts, and still meet the SLO" ✅). This guide adds only the arithmetic: the naive rule is not *too sensitive*, it is sensitive to the wrong quantity — the error rate rather than the budget spend.
4. **The parameters are "starting point[s]" whose right value depends on the service.** The Workbook says the numbers "depend on the service and the baseline page load" and that "for busier services" the thresholds may need to differ ✅. There is no canonical threshold. A guide that printed one would be inventing it; §16 records that this is the one place where the canon explicitly declines to be prescriptive.

The correct summary of the chapter, in the chapter's own words, is that multiwindow multi-burn-rate alerting is the sixth of six iterations and "the most viable and most highly recommended option" ✅. The first three iterations are shown and discarded — which is a rare and useful thing in a technical book, and is why §13's case against the canon has to take the canon's self-criticism seriously rather than charitably.

---

## 6. The Error Budget Policy and Its Four Decisions

### 6.1 The document itself

Appendix B of the Workbook is four short sections — "Non-Goals", "SLO Miss Policy", "Outage Policy", "Escalation Policy" — followed by a boilerplate "Background" ✅ (extracted 2026-12-27). It is a template, and it is the most consequential page in the canon because it is the page that converts measurement into authority. Its four decisions:

**Decision 1 — What happens while you are within budget.** "If the service is performing at or above its SLO, then releases (including data changes) will proceed according to the release policy" ✅. Note the parenthesis: *including data changes*. The policy's authors knew that the migration is a release.

**Decision 2 — What happens when the budget is exceeded.** "If the service has exceeded its error budget for the preceding four-week window, we will **halt all changes and releases** other than P0 issues or security fixes **until the service is back within its SLO**" ✅. Three properties of that sentence deserve attention because they are what make it a policy rather than a slogan: it has a *measured trigger* (exceeded budget), a *defined action* (halt all changes and releases), a *bounded scope* (P0 and security fixes excepted) and an *exit condition* (back within the SLO). It has no discretion clause.

**Decision 3 — What triggers a postmortem, and what the postmortem must contain.** "If a single incident consumes more than **20% of error budget over four weeks**, then the team must conduct a postmortem. The postmortem must contain **at least one P0 action item** to address the root cause" ✅. And the slower, larger-scale variant: "If a single **class** of outage consumes more than 20% of error budget over a **quarter**, the team must have a P0 item on their quarterly planning document to address the issues in the following quarter" ✅. The 20% figure is a policy choice, not a derived constant — but it converts cleanly into an operational threshold: at a 99.95% SLO it is 20% of 21.6 minutes = **4.32 minutes** of full unavailability, or 20% of 20,000 errors in a 40-million-request window = **4,000 errors**. A single incident of five minutes' duration triggers a mandatory postmortem with a mandatory P0 action item. That is a strong commitment, and it is the reason the policy has an escalation clause.

**Decision 4 — Who decides when the parties disagree.** "In the event of a disagreement between parties regarding the calculation of the error budget or the specific actions it defines, the issue should be escalated to the **CTO** to make a decision" ✅. A named role, not a committee. The canon's view is that a budget dispute is an executive decision and should be resolved in hours, not in a governance forum.

### 6.2 What the policy explicitly says it is not

"In this policy is not intended to serve as a punishment for missing SLOs. Halting change is undesirable; this policy gives teams **permission to focus exclusively on reliability** when data indicates that reliability is more important than other product features" ✅ (App. B, "Non-Goals"). This is the sentence to quote to a manager who reads the freeze as a sanction. The freeze is a *reframing*: it moves the argument from "whose priority wins" to "what the number says", and it hands the team an answer to the question "may we stop shipping features now?".

The canon also never hides the cost. Book ch. 3: the budget "helps to highlight some of the costs of overly high reliability targets, in terms of both inflexibility and slow innovation. If the team is having trouble launching new features, they may elect to **loosen the SLO** (thus increasing the error budget) in order to increase innovation" ✅. That sentence is the policy's own escape valve and, as §7 shows, its largest hole.

### 6.3 "Roughly 70%" — where the number comes from

The policy's background section asserts: "**Changes are a major source of instability, representing roughly 70% of our outages**, and development work for features competes with development work for stability. The error budget forms a control mechanism for diverting attention to stability as needed" ✅ (App. B). That figure is not a survey citation; it is the summary of the Workbook's own appendix of postmortem data, which is worth printing because 68% is what the table actually says ✅ (Workbook, App. C, Table C-1, "Top eight outage triggers, 2010–2017", "based on a sample of thousands of postmortems over the last seven years", extracted 2026-12-27):

| Trigger | Share of outages |
|---|---|
| Binary push | 37% |
| Configuration push | 31% |
| User behavior change | 9% |
| Processing pipeline | 6% |
| Service provider change | 5% |
| Performance decay | 5% |
| Capacity management | 5% |
| Hardware | 2% |

**37% + 31% = 68%. The "roughly 70%" is the two push rows.** Two consequences follow, and they are the most useful findings in this guide's reading of the canon:

1. **The budget is, empirically, a change-control instrument.** Two thirds of the recorded outage triggers are a release — a binary push or a configuration push. This is why the freeze bites where it does: halting releases is aimed at the two largest categories of cause in the only dataset the canon publishes.
2. **A third of the recorded outages are not change, and the policy still spends budget on them.** User behaviour change, processing pipelines, provider changes, performance decay, capacity management and hardware are 32% of the triggers. The budget does not distinguish; every error spends budget regardless of whether the team could have released differently. And ch. 3 says so explicitly — a "network outage or datacenter failure" that reduces the measured SLO "also eat[s] into the error budget. As a result, the number of new pushes may be reduced for the remainder of the quarter" ✅. **The budget cannot tell an own-goal from a bad day, and it was designed not to.** That is the mechanism working as intended (shared risk) and the first thing a team will try to argue around (§7).

The appendix also publishes the root-cause categories, and they are quoted here because §13 leans on them ✅ (Table C-2): Software 41.35%; Development process failure 20.23%; Complex system behaviors 16.90%; Deployment planning 6.74%; Network failure 2.75%. **The second-largest root cause in the canon's own dataset is "development process failure"** — which is to say that the canon's evidence points at process, not at heroic recovery, and the budget's decision to throttle releases is aimed precisely at the second row.

### 6.4 The four preconditions, and "an SLO without teeth"

The Workbook states plainly the state a team must reach before an error-budget approach can work ✅ (Workbook ch. 2, "Getting Started", extracted 2026-12-27). It names four, and they are the checklist to run against any organisation that says it has SLOs:

1. "There are SLOs that **all stakeholders** in the organization have approved as being fit for the product."
2. "The people responsible for ensuring that the service meets its SLO have agreed that it is **possible** to meet this SLO under normal circumstances."
3. "The organization has **committed to using the error budget for decision making and prioritizing**. This commitment is formalized in an error budget policy."
4. "There is a **process in place for refining** the SLO."

The same section names the failure state that precedes them with a phrase worth stealing: a running deployment with an SLO below 100% "but without a common understanding about its importance or how to leverage it to make continuous improvement choices — in other words, **an SLO without teeth**" ✅. The four preconditions are the definition of teeth. Without them the number is a dashboard; with them, it is a decision procedure that can stop a release, which is the only sense in which the canon changes anything.

---

## 7. Gaming the Policy: How a Budget Is Laundered

The canon is an accounting system, and every accounting system is attacked at the definition of its terms. This section is the taxonomy of the attacks — not hypothetical ones: six of the seven levers are named, in effect, by the primary source itself. That is the uncomfortable finding here, and it is the reason this section sits immediately after the policy rather than in the "anti-patterns" appendix of a management chapter. **A policy that lists its own exemptions has handed the reader the list of ways it will be defeated.**

### 7.1 The two axes

Every laundering move does one of two things: it **moves the denominator** (redefines what counts as a request, an error, a user, a window) or it **moves the consequence** (invokes an exemption, loosens the target, or reclassifies the event). The levers below are ordered from the least detectable to the most.

### 7.2 Lever 1: reclassify the error — the strongest, and the policy's own words

The Workbook's policy lists, among the situations in which "the team **must** work on reliability", this: "**Miscategorized errors fail to consume budget that would have caused the service to miss its SLO**" ✅ (App. B, extracted 2026-12-27). And among the situations in which "the team **may continue to work on non-reliability features**", this: "**Miscategorized errors consume budget even though no users were impacted**" ✅.

Read those two together. The policy's authors knew that the entire mechanism rests on a classification they cannot verify: an error is either in the budget or not, and someone decides which. So they wrote a rule for each direction of mistake. What they did *not* write is who audits the classification, how it is sampled, or what happens when the same person who wants the budget to last is the person who decides what counts as an error. **The budget's truthfulness is bounded by the honesty of a classification step that the policy acknowledges but does not govern.** No amount of burn-rate arithmetic survives a numerator that is negotiable.

### 7.3 Lever 2: move the denominator by declaring traffic out of scope

The policy's exemption list includes "The error budget was consumed by users **out of scope for the SLO** (e.g., load tests or penetration testers)" ✅ (App. B). Load tests and pen-testers are legitimate exclusions — an authorised test is not a customer. The laundering is in the generalisation: any traffic class the team can argue is "not a real user" stops spending budget. The three that appear in practice are synthetic monitoring, partner or internal API traffic, and retries generated by a client's own malfunction. Each is arguable. Each, once excluded, is a permanent hole in the denominator: the excluded class grows (a partner integration becomes 20% of calls), the budget that appears to be spent shrinks, and **the freeze never fires on a service whose measurable SLO is computed on a shrinking share of its real work.** The countermeasure is structural, not moral: the share of requests excluded from the SLI belongs in the SLO document next to the expression, and it should be reviewed when it moves (§3.1's Appendix A discipline — author, approvers, revisit date).

### 7.4 Lever 3: choose the window that forgives

Two window choices do political work, and both are legitimate-sounding:

- **Rolling versus calendar.** A rolling window means a bad Tuesday stays in the budget for 28 days, so the freeze arrives late *and lifts late*. A calendar month means the bad Tuesday disappears in seven days. A team that wants to ship will discover the calendar window, and the Workbook's own argument for rolling windows is the answer to that preference ✅ (Workbook ch. 2: "your user doesn't suddenly forget about it on the first day of the following month").
- **The window the policy names.** Read the policy's two sentences again: the freeze fires if the service "has exceeded its error budget for the **preceding four-week window**"; the postmortem fires if "a single incident consumes more than 20% of error budget **over four weeks**" ✅ (App. B). One is a lookback, the other is a consumption measure; with a rolling 28-day budget they coincide, with a calendar-month budget they do not, and with a quarterly budget the four-week test is ambiguous. **The policy is written for a four-week rolling window** — that is the reading most consistent with its own arithmetic — and any other window requires the policy to be rewritten, not merely reinterpreted. That is a drafting point, and a reader who adopts App. B verbatim while running 30-day calendar months has accepted a policy that does not describe their measurement.

### 7.5 Lever 4: loosen the target — the canon's own escape valve

Book ch. 3, quoted in §6.2: if the team is having trouble launching, "they may elect to **loosen the SLO** (thus increasing the error budget) in order to increase innovation" ✅. This is not cheating; it is the mechanism's designed pressure-release, and it is *correct* when the promise was too tight. It is laundering when the loosen is not documented, not dated, and not reviewed — because the SLO is the only thing standing between the team and an unlimited budget. Two derived moves make it worse:

- **A target set from current performance.** The Workbook warns that the first book advised against picking an SLO from present performance "because this can commit you to unnecessarily strict SLOs", and then concedes that current performance is "a good place to start if you don't have any other information" ✅ (Workbook ch. 2). Here is the inversion: a bad quarter sets the new baseline, and the new baseline forgives the bad quarter permanently. The Workbook's own hedge is the mechanism — "good process for iterating in place" — and without that process, "start from current performance" means "ratchet to current performance".
- **The budget that cannot be spent.** Set a 99.9% target on a service that has always delivered 99.99% and the budget is never exhausted, the freeze never fires, and the policy is decorative. This is the failure state the Workbook calls "**an SLO without teeth**" seen from the other side: an SLO whose target was chosen so that the policy never engages. Nothing in the canon detects this; only a comparison against the user's actual expectation does, which is why the SLO's sign-off requirement (all stakeholders approved it as "fit for the product" ✅) is load-bearing rather than ceremonial.

### 7.6 Lever 5: the exemption list, which the policy supplies

The four "may continue to work on non-reliability features" grounds ✅ (App. B): the outage was caused by "a company-wide networking problem"; by "a service maintained by another team, **who have themselves frozen releases** to address their reliability issues"; the budget was consumed by out-of-scope users; or by miscategorised errors that hurt no user. The second is the structural problem. **A team cannot verify that another team has frozen its releases**, particularly in an enterprise where the other team's release calendar is governed by a change board and not by its own budget. The exemption is therefore self-certifying, and a self-certifying exemption in a policy is an exemption that will be asserted. The least cynical reading is also the most useful: these exemptions exist because the canon's authors ran a single organisation where release freezing was observable across teams. Ported to an estate where it is not, the clause becomes a hole, and the fix is organisational — one scheduling authority that can see all freezes — not textual.

### 7.7 Lever 6: the toil figure is self-reported

The canon tells you *how* to measure toil (§8.6) and does not tell you who verifies it. The measurement is "minutes and hours" of human effort ✅ (Workbook ch. 6), collected by the people doing the work. So the incentive runs the wrong way: **a team that documents its toil honestly reports a higher toil percentage than a team that quietly automated its work before the survey and now reports the remainder.** A toil target used as a performance measure therefore rewards the team that keeps the evidence and punishes the team that made the evidence unnecessary. The Workbook anticipates the softer version of this ("streamline the measurement process … so that collecting these measurements doesn't create additional toil" ✅) and not the harder one. The fix is the one the canon applies to errors: the unit must be something a machine already recorded — a ticket, a manual change, an applied patch — rather than an estimate of hours.

### 7.8 Lever 7: scope the incident, diversify the label

Two derived from the policy's wording, and stated as this guide's argument rather than the source's. The postmortem trigger is "a single incident" consuming 20% of budget ✅; the quarterly planning trigger is "a single **class** of outage" ✅. Both create a labelling incentive. One outage that could be recorded as two incidents halves its consumption against the threshold; one recurring cause recorded under four different class labels never trips the quarterly 20% for any class. **The 20% rule measures the size of the label, so the defence against it is to change the labels.** A classification taxonomy that is controlled by the team being measured — rather than published with counts — turns a preventive control into a reporting exercise. This is why §6.3's Appendix C table is worth reading as a *control* and not just as a statistic: the canon's table of triggers and root-cause categories is the artefact that makes labelling visible, and it exists because someone at Google kept the counts.

### 7.9 What actually holds

Five things, in order of strength, all of them requiring a document rather than a virtue:

1. **A written, dated, approved, revisited SLO document** in the Appendix A form — expression, source, window, reviewers, approvers, revisit date ✅ — because every lever above is an argument about a term that the document fixes.
2. **A classification log that a second party can read**, sampled on a cadence, with the counts published next to the budget.
3. **A named escalation role**, which is the policy's own answer to the lever of argument: "the issue should be escalated to the CTO" ✅ (App. B).
4. **A periodic joint review** with the party that cares about the budget and not about the release calendar — the Workbook's Evernote case is the model: "teams from both Evernote and Google conduct a **monthly review** of SLO performance … and perform a deep dive" on misses ✅ (Workbook ch. 3).
5. **Publication of exemptions.** If a material share of a quarter's budget is consumed by traffic the SLO excludes, the SLO is wrong (it is measuring the wrong population) rather than the traffic being illegitimate. That diagnosis is only available if the excluded volume is counted.

The honest summary of §7: the canon's arithmetic is sound and its policy is a template written by people who knew where the template would be attacked and chose to name the attacks rather than close them. Naming, not closing, was the right choice for a book — and a misplaced trust for an institution, which is why §14.6 puts the classification log in front of the auditor rather than the error budget.

---

## 8. Toil: Six Attributes, One Cap, and How to Measure It

### 8.1 The definition, verbatim

"Toil is the kind of work tied to running a production service that tends to be **manual, repetitive, automatable, tactical, devoid of enduring value, and that scales linearly as a service grows**. Not every task deemed toil has all these attributes, but the more closely work matches one or more of the following descriptions, the more likely it is to be toil" ✅ (book, ch. 5, extracted 2026-12-27).

Three negative definitions precede the list and are quoted as often as the list itself, for good reason:

- "Toil is **not just 'work I don't like to do.'** It's also not simply equivalent to administrative chores or grungy work." ✅
- **Overhead** is the name for the administrative category — "work not directly tied to running a production service", including "team meetings, setting and grading goals … and HR paperwork" ✅.
- **Grungy work with enduring value is not toil.** "Cleaning up the entire alerting configuration for your service and removing clutter may be grungy, but it's not toil" ✅.

The epigraph the chapter opens with is the one-line test the whole section reduces to: "**If a human operator needs to touch your system during normal operations, you have a bug.**" — Carla Geisser, Google SRE ✅.

### 8.2 The six attributes

| Attribute | The chapter's own test (book ch. 5) | The question to ask of a task |
|---|---|---|
| **Manual** | Includes "manually running a script that automates some task" — "the hands-on time a human spends running that script (not the elapsed time) is still toil time." | Does a human have to be present, even just to press it? |
| **Repetitive** | First- or second-time work is not toil — it is learning. | Have we done this before, and will we do it again? |
| **Automatable** | "If a machine could accomplish the task just as well as a human … that task is toil." | Could it be a job, and if not, why not? |
| **Tactical** | Interrupt-driven and reactive. | Was this triggered by the pager rather than planned? |
| **No enduring value** | "If the service remains in the same state after you have finished a task, the task was probably toil." | Is the service different afterwards? |
| **O(n) with growth** | "An ideally managed and designed service can grow by at least one order of magnitude with zero additional work, other than some one-time efforts to add resources." | Does the work grow with traffic, users or machines? |

### 8.3 The cap, in the canon's own words

"Our SRE organization has an advertised goal of keeping operational work (i.e., toil) **below 50%** of each SRE's time. At least 50% of each SRE's time should be spent on engineering project work that will either reduce future toil or add service features" ✅ (book, ch. 5). And the reason is stated plainly in the same paragraph: "**toil tends to expand if left unchecked and can quickly fill 100% of everyone's time**" ✅.

The 2016 book's on-call chapter refines the same 50% into two components — and the refinement is the number to memorise: "we strive to invest **at least 50%** of SRE time into engineering; of the remainder, **no more than 25%** can be spent on-call, leaving up to another **25%** on other types of operational, nonproject work" ✅ (book, ch. 11). Three caps, one budget: 50 engineering / 25 on-call / 25 other operational.

The Workbook adds the sentence that closes a common misreading: "Google limits the time SRE teams spend on operational work (**including both toil- and non-toil-intensive work**) at 50%" ✅ (Workbook ch. 6). The cap is on operational work as a category, not on the subset that passes the six-attribute test — a distinction that matters because teams argue about whether a task is *really* toil and thereby escape the cap entirely.

Why the cap matters is a list the canon gives in ch. 5 and which [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §6.2 already quotes: excessive toil creates confusion about what an engineering organisation is, slows progress, sets a precedent that attracts more operational work, promotes attrition, and causes "breach of faith" with people hired for engineering work ✅. This guide will not repeat the list; it notes only that all five reasons are *organisational*, not technical, which is why the cap is enforced as a budget rather than argued as an aesthetic.

### 8.4 How to measure it — the method the 2018 book adds

The 2016 book defines toil and does not tell you how to count it. The Workbook's ch. 6 supplies the method, and it is short enough to execute:

- **Reject intuition on the record.** "Experience and intuition are not repeatable, objective, or transferable. Members of the same team or organization often arrive at different conclusions regarding the magnitude of engineering effort lost to toil" ✅ (Workbook ch. 6). Toil reduction "can span quarters or even years", so "you need an objective measure of progress" ✅.
- **Do the cost-benefit before the project.** "Confirm that the time saved through eliminating toil will (at minimum) be proportional to the time invested in first developing and then maintaining an automated solution" ✅ — the chapter's illustration is the well-known automation-cost asymmetry cartoon (xkcd 1319), reproduced as Figure 6-1 ✅.
- **Step 1 — identify it**, with "stakeholders, including those who will perform the actual work" ✅.
- **Step 2 — pick a unit of human effort.** "Minutes and hours are a natural choice because they are objective and universally understood. Be sure to account for the cost of context switching." Where effort is "distributed or fragmented", use a different well-understood bucket: "an applied patch, a completed ticket, a manual production change, a predictable email exchange, or a hardware operation" ✅. The test of a unit: "objective, consistent, and well understood" ✅.
- **Step 3 — track continuously** "before, during, and after toil reduction efforts", and "streamline the measurement process using tools or scripts so that collecting these measurements doesn't create additional toil" ✅.

That second bullet is the most operationally useful sentence in the chapter: *account for the cost of context switching*. A ticket that takes four minutes of hands-on work and two interruptions of twenty minutes of recovery is not a four-minute ticket, and a toil figure that counts only hands-on time will systematically understate the thing the cap exists to limit.

### 8.5 The taxonomy: where toil hides

The Workbook names six categories and warns that the list is deliberately uncomfortable: "Many of these categories seem like 'normal' engineering work, and they are. It's helpful to think of **toil as a spectrum rather than a binary classification**" ✅ (extracted 2026-12-27).

| Category | Workbook ch. 6's own example | Why it survives detection |
|---|---|---|
| **Business Processes** | Onboarding users, configuring and securing machines, software updates, adding and removing servers. "Ticket toil is a bit insidious because ticket-driven business processes usually accomplish their goal." | It works, and it is spread evenly across the team, so nobody's day is visibly ruined. |
| **Production Interrupts** | Freeing disk, restarting a leaking application, replacing drives, "kicking" unresponsive systems, tweaking capacity. | It is time-sensitive, so it always wins priority over the project it interrupts. |
| **Release Shepherding** | Release requests, rollbacks, emergency patches, manual configuration changes. | Automation handles the happy path; the toil lives in the exception path. |
| **Migrations** | Data stores, cloud vendors, source control, libraries. | It is "one-time", so it is exempted from measurement — and the chapter says it "quite likely involves toil" regardless. |
| **Cost Engineering and Capacity Planning** | Purchase orders, reserved instances, contract negotiation, launch and holiday preparation, footprint optimisation, spot/preemptible refactoring. | It is regarded as commercial work rather than operational work. |
| **Troubleshooting for Opaque Architectures** | Logging in to individual systems, ad-hoc log queries, no tracing or high-fidelity monitoring. | It produces a fix, so it reads as incident work rather than as a missing-capability tax. |

The last row is the one that a bank will recognise and the one with the clearest architectural consequence: **troubleshooting cost is a design output.** A distributed estate without tracing converts every diagnosis into toil, and the toil percentage is then a measurement of the observability debt rather than of the team's discipline.

### 8.6 The measurement's failure mode

Stated as this guide's argument: the toil figure is the least defensible number in the canon, for three reasons that the budget does not suffer from. It is **self-reported** (the person counting is the person being measured, §7.7); it is **unadjudicated** (the policy has an escalation path to the CTO for the budget and no equivalent for the toil percentage); and it is **not reproducible** (two people counting the same week will disagree about whether a twenty-minute interruption is one period of toil or two, and the chapter's own "context switching" instruction makes that disagreement measurable). The remedy is to count things a system already records rather than hours a person estimates — a ticket, a manual change, an applied patch, a pager event — which is exactly the "different well-understood bucket" the Workbook permits ✅. In that form the number is an accounting figure, and it can be argued with. In hours, it is a story.

---

## 9. On-Call: The 25% Rule and Its Integer Consequences

### 9.1 The three caps, restated as a budget

§8.3 has the sentence; this section owns its consequence. The 2016 book's caps are: at least **50%** of SRE time on engineering, **no more than 25%** on-call, and up to another **25%** on other operational work ✅ (book, ch. 11). On-call is therefore a *budgeted fraction of a person*, and the budget implies a headcount. The canon does the division in the open:

> "Using the 25% on-call rule, we can derive the minimum number of SREs required to sustain a 24/7 on-call rotation. Assuming that there are always **two people on-call** (primary and secondary, with different duties), the minimum number of engineers needed for on-call duty from a single-site team is **eight**: assuming week-long shifts, each engineer is on-call (primary or secondary) for **one week every month**." ✅ (book, ch. 11, extracted 2026-12-27)

And the multi-site variant, in the same paragraph: "For dual-site teams, a reasonable minimum size of each team is **six**, both to honor the 25% rule and to ensure a substantial and critical mass of engineers" ✅.

### 9.2 The arithmetic behind the eight — and the unit the canon did not state

Two slots × four weeks = eight shift-weeks of coverage per four-week period. Each engineer can take one shift-week per period if the cap is 25% of the period. Eight shift-weeks ÷ one shift-week per engineer = **eight engineers**. The formula generalises:

```
engineers required = (slots per hour × weeks in the rotation period) ÷ (shift-weeks one engineer may take per period)
```

With a 25% cap, an engineer may take a quarter of the period, so the divisor is 0.25 and the multiplier is 4: **engineers = 4 × slots**. Two slots → 8. One slot (no secondary) → 4. This is the integer structure of on-call, and it is why the answer to "can we cover with seven?" is *no* — not because seven is unfair but because 7 × 0.25 = 1.75 people of on-call time cannot fill two continuous slots.

There is a unit question hidden in that arithmetic, and it is worth surfacing because it changes the headcount by a factor of four. **The canon's 25% is 25% of wall-clock time, not of the working week.** Two slots covering 24/7 = 2 × 168 = **336 person-hours per week** of on-call availability; spread over eight engineers that is 42 hours each, and 42 ÷ 168 = 25% exactly. Measured instead against a 40-hour working week, 25% would be 10 hours, and covering 336 hours per week at 10 hours each would need **33.6 full-time engineers**. The book's derivation is only consistent with the wall-clock reading, and the 50% engineering cap is only consistent with a working-week reading. So the two caps in the same chapter are expressed in different units, and the canon does not say so. A reader who wants a defensible position should state the unit explicitly in their own policy: *on-call is capped at 25% of calendar time (one week in four, 24/7) and engineering is protected at 50% of working time.* Both numbers are then auditable.

### 9.3 The quality axis: two incidents per shift

Quantity is the cap; quality is the load. The book's arithmetic is exact and is the most useful single line in the chapter:

> "We've found that on average, dealing with the tasks involved in an on-call incident — **root-cause analysis, remediation, and follow-up activities like writing a postmortem and fixing bugs** — takes **6 hours**. It follows that the maximum number of incidents per day is **2 per 12-hour on-call shift**. In order to stay within this upper bound, the distribution of paging events should be very flat over time, with a likely median value of 0." ✅ (book, ch. 11)

Two things about that paragraph deserve emphasis because they are usually dropped when it is quoted. First, the six hours **includes the postmortem and the bug fix** — it is the *total* cost of an incident, not the time on the bridge. Second, "median value of 0" is the canon's actual target: most shifts should page nobody. A team whose median is one page per shift has lost half its shift's capacity even before the incidents are counted.

The 2018 Workbook states the same target and adds the shift-length cap: "We target a maximum of **two incidents per on-call shift**, to ensure adequate time for follow-up" ✅, and "we recommend **limiting shift lengths to 12 hours**. Shorter shifts are better for the mental health of your engineers" ✅ (Workbook ch. 8). Its overload case study is the arithmetic made concrete: a team "had an established pager budget of two paging incidents per shift, but for the past year they had regularly been receiving **five paging incidents per shift** … fully **one-third of shifts** were exceeding their pager budget" ✅. Five incidents × six hours = **30 hours of work per 12-hour shift** — 250% of the shift — which is the canon's own explanation of why "there simply was not enough time in the day to find the root cause and properly fix the incoming issues", and why "some engineers left the team to join less operationally burdened teams" ✅.

### 9.4 The roster, and the two failure directions

| Coverage model | Slots | Minimum engineers (25% wall-clock cap) | What it costs |
|---|---|---|---|
| Primary only | 1 | 4 | No secondary; every page during a fix becomes a queue. |
| Primary + secondary | 2 | **8** | The canon's baseline ✅ (book ch. 11). |
| Two sites, primary + secondary each | 2 per site | **6 per site, 12 total** | Avoids night shifts; adds coordination overhead ✅. |

The book gives both failure directions. Too few in the rotation and the cap is breached; too many and "engineers … lose touch with the production systems" — the chapter's name for it is "A Treacherous Enemy: **Operational Underload**" ✅ (book, ch. 11), and it is a real design constraint rather than a rhetorical flourish: a rotation of forty engineers on a service with two pages a month means each engineer pages six times a year and has no mental model of the system when they do. The canon's answer to too-small is a multi-site team and to too-large is to narrow the rotation ✅ (same paragraph).

Two smaller mechanisms from the same chapter that belong in this section because they are quota mechanisms rather than culture:

- **Night shifts are a health finding, not a preference.** "Night shifts have detrimental effects on people's health [Dur05], and a multi-site 'follow the sun' rotation allows teams to avoid night shifts altogether" ✅.
- **Compensation is a de facto cap.** "Google offers time-off-in-lieu or straight cash compensation, capped at some proportion of overall salary. The compensation cap represents, in practice, a **limit on the amount of on-call work** that will be taken on by any individual" ✅. On-call is being rationed by price inside the organisation; a bank that pays no on-call allowance has removed both the rationing mechanism and any evidence that the load was recognised.

### 9.5 The on-call failure modes

Five, in the order they appear in real estates. **A rotation smaller than 4 × slots** (the cap is already breached, and every incident now costs engineering time that was budgeted for automation). **Two rotations on eight people** (rail plus cards on the same eight means 8 × 0.25 = 2.0 people of on-call time for 4 required slots — 50% of the cap available per rotation). **Pager load above two per shift** (the 30-hours-of-work-in-a-12-hour-shift case above). **The pager as the only feedback loop** — where the on-call engineer's only contact with the system is being paged, the toil taxonomy of §8.5 applies in full. And **the unmeasured rotation**: no count of pages per shift, so the workload is discussed anecdotally, which is precisely the failure the Workbook's case study describes — the team "heroically responded to the daily onslaught of pages but couldn't keep up" for a **year** before it was analysed ✅.

The Workbook's remedy for the last of those is a small, cheap mechanism worth quoting because it is a measurement design rather than a policy: file "a placeholder bug for each paging alert in your bug tracking system", have the on-call engineer link the alert to the bug "as and when they realize that each alert is symptomatic of a preexisting issue", and the team accumulates "a list of as-yet-not-understood" causes ✅ (Workbook ch. 8). That is the toil ledger, the pager ledger and the problem register in one artefact — and it is the same artefact that makes the two-incident target auditable.

---

## 10. The Postmortem: Blamelessness, Triggers, and the Action-Item Graveyard

### 10.1 The definition the canon gives, and why every word of it is load-bearing

"**Blameless postmortems are a tenet of SRE culture.** For a postmortem to be truly blameless, it must focus on identifying the **contributing causes** of the incident without indicting any individual or team for bad or inappropriate behavior. A blamelessly written postmortem assumes that everyone involved in an incident had good intentions and did the right thing with the information they had. If a culture of finger pointing and shaming individuals or teams for doing the 'wrong' thing prevails, people will not bring issues to light for fear of punishment" ✅ (book, ch. 15, extracted 2026-12-27).

The chapter's derivation of the practice is worth keeping because it is the argument that survives a sceptical audience: blameless culture "originated in the healthcare and avionics industries where mistakes can be fatal", and "when postmortems shift from allocating blame to investigating the systematic reasons why an individual or team had incomplete or incorrect information, effective prevention plans can be put in place. **You can't 'fix' people, but you can fix systems and processes** to better support people making the right choices" ✅. The claim is instrumental, not sentimental: blame produces less information, and less information produces worse fixes.

The Workbook's chapter on the same subject adds the empirical claim the 2016 book asserts: "**Our experience shows that a truly blameless postmortem culture results in more reliable systems**" ✅ (Workbook, ch. 10, "By Daniel Rogers, Murali Suriar, Sue Lueder, Pranjal Deo, and Divya Sudhakar with Gary O'Connor and Dave Rensin"). Note that this is experience, not evidence — the canon nowhere publishes a control-group finding, and §16 records that.

### 10.2 The triggers, which are the operational part

The chapter lists the conditions under which a postmortem is expected, and the list is the most copyable page in the canon ✅ (book, ch. 15):

- "User-visible downtime or degradation beyond a certain threshold"
- "**Data loss of any kind**"
- "On-call engineer intervention (release rollback, rerouting of traffic, etc.)"
- "A resolution time above some threshold"
- "A monitoring failure (which usually implies manual incident discovery)"

And the governing rule: "It is important to **define postmortem criteria before an incident occurs** so that everyone knows when a postmortem is necessary. In addition to these objective triggers, **any stakeholder may request a postmortem** for an event" ✅. Two design decisions sit inside that sentence. The criteria are written before the event, so the event cannot negotiate its own review; and the stakeholder trigger is unconditional, so the review is not controlled by the team that had the incident.

The chapter also prices the practice honestly: "**The postmortem process does present an inherent cost in terms of time or effort, so we are deliberate in choosing when to write one**" ✅ — and immediately sets against it: "Writing a postmortem is not punishment—it is a learning opportunity for the entire company" ✅.

### 10.3 The mechanical trigger bolted onto the ethical one

The error-budget policy adds one trigger that no human has to judge: "If a single incident consumes more than **20% of error budget** over four weeks, then the team **must** conduct a postmortem. The postmortem must contain **at least one P0 action item**" ✅ (Workbook App. B). This is the canon's most underrated design: it converts "we should write this up" into "the arithmetic says you must", and it is the only trigger in the canon that is a number rather than a threshold someone chose. At a 99.95% SLO, 20% of the budget is 4.32 minutes of full unavailability (§4.2) — so a five-minute outage is a mandatory postmortem with a mandatory P0 action. A team that finds that threshold uncomfortable is free to argue about the 20%; arguing about the five minutes is arguing with arithmetic.

### 10.4 Action items, and the graveyard

The canon names the graveyard and gives the mechanism that prevents it. Workbook ch. 10: "Our postmortems are stored in Requiem's database. Any resulting action items are filed as bugs in our centralized bug tracking system. Consequently, we can **monitor the closure of action items** from each postmortem. With this level of tracking, we can ensure that action items don't slip through the cracks, leading to increasingly unstable services" ✅ (Workbook, ch. 10). Note the shape of the claim: the postmortem's action items live in the *same* system as other engineering work, with the same prioritisation, rather than in a document.

The chapter's critique of the canon's own example postmortem is the more valuable passage, because it is a book auditing its own template ✅ (Workbook, ch. 10): the example's action items are "**mostly mitigative**"; "To minimize the likelihood of the outage recurring, you should include some **preventative** action items and fixes"; the "Recovery Efforts" section was "left empty"; and the template's own "Things that went poorly" section is where the *blameful* narrative reappears — "The entire team is blamed for the outage, while two members … are specifically called out", "The last item in the list targets [a named individual] for succumbing to pressure", and "Root causes and trigger: [the individual] is held solely responsible" ✅. The Workbook's verdict on that last pattern: "It may seem like a good idea to highlight individuals in a postmortem. Instead, this practice leads team members to become risk-averse" ✅. **Blamelessness fails by template, not by intention.**

The one piece of outcome evidence the canon publishes is worth quoting because it is rare: of the satellite incident used as the case study, "**Three years after this outage**, we experienced a similar incident … The action items implemented from the original postmortem dramatically reduced the blast radius and rate of the second incident" ✅ (Workbook, ch. 10). That is the strongest claim the canon makes for its own practice — a recurrence, bounded by the actions taken three years earlier — and its honesty lies in reporting the recurrence at all.

### 10.5 What belongs to the neighbours

The mechanics of the postmortem *review* — the timeline reconstruction, the meeting, who attends, the difference between a review and a tribunal — are owned by [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) §12. Blamelessness when the actor was a model, and "the model did it" as the new form of blame-avoidance, are owned by [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) §7. And the safety-science reading of why people "did the right thing with the information they had" — work-as-done versus work-as-imagined, the new view of human error — is owned by [../management/resilience_engineering_guide.md](../management/resilience_engineering_guide.md) §5 and §8, which is a different discipline with a different, older literature. This guide's contribution is the trigger arithmetic of §10.3 and the observation that the canon's blamelessness is a *template property*: the 2016 chapter argues it, the 2018 chapter shows how it fails in the section headings.

### 10.6 The failure modes

Four, in the order they appear. **A trigger list with no numbers** ("beyond a certain threshold", "above some threshold") — the canon's own wording, which means the criteria are only as good as the fill-in; the fill-in is the error-budget trigger of §10.3, and a team that has one has closed this hole and a team that has not has not. **Action items filed nowhere** — the postmortem ends in a document, the document is not a work item, and the third recurrence of the same cause is recorded as a new discovery. **Mitigative-only action items** — the Workbook's own finding, and the one that produces the "same incident twice" pattern. **A "P0 action item" with no closure date** — the policy requires at least one P0 item ✅ (App. B) and the canon nowhere requires it to be scheduled, which is the difference between a commitment and a sentence.

---

## 11. Capacity: Load, Headroom, and the Launch Spike

### 11.1 The canon's first claim: capacity is not the request rate

"We learned this lesson the hard way: **modeling capacity as 'queries per second' or using static features of the requests that are believed to be a proxy for the resources they consume (e.g., 'how many keys are the requests reading') often makes for a poor metric.** Even if these metrics perform adequately at one point in time, the ratios can change. Sometimes the change is gradual, but sometimes the change is drastic (e.g., a new version of the software suddenly made some features of some requests much more expensive)" ✅ (book, ch. 21, extracted 2026-12-27).

That is the capacity lesson this guide has not seen quoted elsewhere, and it is an architect's lesson rather than an operator's: **the unit of capacity is the resource, and every request-rate proxy is a bet that the mix of work will not change.** The canon's own illustration is arithmetic and worth reprinting ✅ (book, ch. 21): "if a datacenter runs 100 backend tasks and each task can process up to 500 requests per second, the load balancing algorithm will not allow more than **50,000 queries per second** to be sent to that datacenter."

### 11.2 Criticality: the canon's capacity promise

The canon gives a request-level priority scale — **CRITICAL_PLUS, CRITICAL, SHEDDABLE_PLUS, SHEDDABLE** — and states the capacity commitment attached to the top two: "**Services are expected to provision enough capacity for all expected CRITICAL and CRITICAL_PLUS traffic**" ✅ (book, ch. 21). SHEDDABLE_PLUS is "the default for batch jobs, which can retry requests minutes or even hours later"; SHEDDABLE is traffic "for which frequent partial unavailability and occasional full unavailability is expected" ✅. Four values, and the book's note on why four is deliberate: "We found that four values were sufficiently robust to model almost every service."

The commitment is the capacity section's counterpart to the error budget: **enough capacity is defined against a class of traffic, not against total load.** A service that sheds batch work to protect payments has met its capacity obligation; one that sheds both has not. Cross-reference [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §8 for the resilience patterns (bulkheads, load shedding) that implement the shed; this guide owns only the classification.

### 11.3 Redundancy arithmetic: N+1, N+2, and what they buy

The canon's launch checklist names the provisioning target as a list: "**Machines and bandwidth, datacenters, N+2 redundancy, network QoS**" ✅ (book, App. E, extracted 2026-12-27). The Workbook describes the modern equivalent on its own load balancer: spreading packets across a pool "enables Maglev redundancy to be modeled as **N+1**, enhancing availability and reliability over traditional load balancing systems (which typically rely on active/passive pairs to give 1+1 redundancy)" ✅ (Workbook ch. 11).

The arithmetic is one division and it is worth doing out loud, because N+2 is the difference between surviving one failure and surviving two:

| Provisioning | Peak requirement | Unit capacity | Units for peak | Units provisioned | Survives how many losses |
|---|---|---|---|---|---|
| N (no redundancy) | 1,200 TPS | 400 TPS | 3 | 3 | 0 |
| N+1 | 1,200 TPS | 400 TPS | 3 | 4 | 1 (3 remain = peak) |
| N+2 | 1,200 TPS | 400 TPS | 3 | **5** | 2 (3 remain = peak) |

**The first spare costs 33% more capacity than none (3 → 4 units); the second spare costs a further 25% (4 → 5).** The table also shows why N+1 is inadequate in a maintenance regime that can take a unit out for patching while another fails: N+1 survives *one* event; N+2 survives an event *during* a patch. That is the argument for N+2 in the launch checklist, and it is the same argument the availability maths makes about maintenance windows spending the error budget ✅ ([zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.5). Capacity headroom and error-budget headroom are the same argument at two time scales.

### 11.4 The launch spike

The canon's most uncomfortable capacity figure is about prediction: "Public interest is notoriously hard to predict, and **some Google products had to accommodate launch spikes up to 15 times higher than initially estimated**" ✅ (book, ch. 27), and "it is very hard to predict from first principles how a service will react to overload. Therefore, **load tests are an invaluable tool**, both for reliability reasons and capacity planning, and **load testing is required for most launches**" ✅. The mitigation the same chapter offers is not better forecasting but a staged release: "Launching initially in one region or country at a time helps develop the confidence to …" ✅.

Fifteen times the estimate is the number to carry into a design review: **a provisioned peak of 1,200 TPS would need 18,000 TPS available if your launch resembles the worst case Google recorded.** Nothing about a retail bank's estate makes its demand model intrinsically better than Google's was; the honest position is that the spike multiple is unknown and that the response is a staged rollout and a load test, not a larger forecast.

### 11.5 The measurement's failure mode

Capacity management is itself a toil category in the canon ✅ (Workbook ch. 6, "Cost Engineering and Capacity Planning" — purchase orders, reserved instances, contract negotiation, holiday preparation, footprint optimisation). The failure mode a bank will recognise is that **capacity work is invisible until it is an incident**: the quarterly review that rightsizes a cluster produces no dashboard, whereas its absence produces a Sev-1. The canon's answer is the same one it gives for on-call (§9.5): count the thing. The counts that matter are the number of capacity exceptions granted, the number of launches that needed an emergency quota increase, and the percentage of peak that the provisioned estate represents on the busiest day of the quarter. None of these is in the primary source; they are this guide's suggestion, and they are offered as such.

---

## 12. Change and Release: Canarying as a Budget Instrument

### 12.1 The identity `§6.3` already established

Two thirds of the canon's own outage triggers are a push — 37% binary, 31% configuration, 68% combined ✅ (Workbook App. C, Table C-1). The policy says "roughly 70%" ✅ (App. B). The budget's trigger is exceeded releases ✅ (App. B). Therefore **release engineering is not adjacent to the error budget; it is the largest single input to it**, and the arithmetic of a release's exposure is budget arithmetic.

### 12.2 The four principles of release engineering

The 2016 book states its philosophy as four principles ✅ (book, ch. 8, extracted 2026-12-27): the **Self-Service Model** ("teams must be self-sufficient … individual teams can [release] on their own schedule"), **High Velocity** ("we have embraced the philosophy that frequent releases result in fewer changes between versions" — a smaller diff is a smaller risk), **Hermetic Builds** ("If two people attempt to build the same product at the same revision number … we expect identical results"; builds are "insensitive to the libraries and other software installed on the build machine"), and **Enforcement of Policies and Procedures** (gated operations including who may approve a change, create a release, or deploy). The chapter also names the rebuild tactic — **cherry picking** "at the same revision as the original build and including specific changes that were submitted after that point in time" — and the convention that a project built last month "won't use this month's version of the compiler", because the toolchain is versioned alongside the project ✅.

### 12.3 Canary, control, and the definition

The Workbook's definition is the one to quote because it names both halves: "**We define canarying as a partial and time-limited deployment of a change in a service and its evaluation.** This evaluation helps us decide whether or not to proceed with the rollout. The part of the service that receives the change is 'the canary', and the remainder of the service is '**the control**' … Canarying is effectively an A/B testing process" ✅ (Workbook, ch. 16, extracted 2026-12-27).

Three of the chapter's findings are operational rules that survive being lifted out of context:

- **Use the SLIs.** "We typically recommend using **SLIs** as a place to start thinking about canary metrics. Good SLIs tend to have strong attribution to service health. If SLIs are already being measured to drive SLO compliance, we can reuse that work" ✅ — the canary and the SLO should measure the same thing, which is the identity of §12.1 restated as a design rule.
- **Duration is a function of release velocity.** "If you release daily, you can't let your canary last for a week while running only one canary deployment at a time. If you deploy weekly, you have time to perform fairly long canaries. If you deploy continuously (for example, **20 times in a day**), your canary duration must be significantly shorter" ✅.
- **One canary at a time.** "Running simultaneous canaries also increases the risk of **signal contamination** if the canaries overlap. We strongly advise running only **one canary deployment at a time**" ✅.

And the chapter's own modesty: "We recommend using **the simplest model** that meets your technical and business objectives. In our experience, focusing on making the model as technically correct as possible often leads to overinvestment in modeling" ✅.

The mechanics of *how* a canary is routed, rolled back and promoted — weighted routing, service mesh, flags, dark launches, blue-green as an alternative — belong to [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §3, and the experiment design (steady state, blast radius, hypothesis) belongs to [chaos_engineering_guide.md](chaos_engineering_guide.md). Neither is restated here.

### 12.4 The canary's budget spend, computed

Here is the arithmetic the neighbours do not do, and it is the reason this section is in this guide. A canary that is completely broken for a period spends budget in proportion to the traffic it receives. Treating a "minute of full outage" as one minute of budget at a 99.95% SLO (21.6 minutes per 30-day month ✅, book App. A):

| Canary share | Duration | Budget-equivalent spent | Share of a 99.95% monthly budget |
|---|---|---|---|
| 1% | 1 hour | 0.6 min | 2.8% |
| 1% | 4 hours | 2.4 min | 11.1% |
| 1% | 24 hours | 14.4 min | 66.7% |
| 5% | 1 hour | 3.0 min | 13.9% |
| 5% | 4 hours | 12.0 min | **55.6%** |
| 10% | 1 hour | 6.0 min | 27.8% |
| 100% (no canary) | 1 hour | 60.0 min | **278%** |

**This table is this guide's arithmetic, not a table from the source**; it assumes constant traffic and a total-failure canary, both of which are the worst case. Its purpose is to make an argument that the deployment-strategy literature makes qualitatively: **the canary's blast radius is not a risk score, it is a budget withdrawal with a number.** The last two rows are the reason the release decision and the budget decision are the same decision: a one-hour total failure with no canary exhausts the month's budget 2.8 times over and triggers the freeze outright, while the same failure at 5% for an hour costs a seventh of the month and triggers — at 20% consumption — a mandatory postmortem ✅ (App. B). A team that has done this arithmetic will find that the questions "how long do we canary?" and "how much traffic does the canary get?" have answers, and that they are budget answers.

### 12.5 The failure modes

Three, of which the first is the canon's own admission in §5.5. **A canary too small to see anything** — at 1% of traffic, a defect affecting 1 in 1,000 requests produces one observation per 100,000 requests, and the canary's evaluation window is finite; the traffic share and the window have to be chosen against the defect rate you are trying to catch, which is a statistical question the chapter raises (signal contamination, noise, duration versus velocity ✅) and does not solve. **A canary that never ramps** — the deployment-strategy sibling names it "a canary that stays small forever because nobody dares to ramp it" ✅ ([zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §3.4). And **the canary that evaluates the wrong thing** — a canary judged on CPU and error *count* rather than on SLIs will pass a release that degrades 10% of requests in the tail, which is exactly the class §3.2's multiple-grade latency SLO exists to catch.

---

## 13. The Case Against the Canon

This section is the guide printing the case against its own subject at its strongest, before §14 asks anyone to adopt it. Six of the seven objections below are made, in effect, by the canon's own text; the seventh is made by the shape of the evidence. None of them is answered by saying the canon is "a culture".

### 13.1 The objection from authority: the mechanism needs a power it does not confer

The canon's own sentence, quoted in §4.5: the budget's outcome "relies on an SRE team having **the authority to actually stop launches** if the SLO is broken" ✅ (book, ch. 3). Now place that sentence in an estate where the authority to stop a release sits with a change advisory board, a release calendar, a vendor's maintenance schedule or an outsourcing contract. The error budget can compute that the service is out of budget; it cannot halt anything. **A mechanism whose stated precondition is a governance arrangement that its owner does not have is, in that estate, a reporting mechanism.** The case against the canon is not that its arithmetic is wrong; it is that the arithmetic arrives at a door it cannot open, and the canon is honest enough to say the door has to be open.

The corollary is sharp: in such an estate, the freeze becomes something *asked for* rather than something *triggered*. And a freeze that is asked for is negotiated — the very outcome the budget was invented to end ("reach the same conclusion about production risk without rancor" ✅, book ch. 3).

### 13.2 The objection from transferability: the numbers are one organisation's, dated

Every empirical figure this guide quotes has the same provenance: one company, two books, published 2016 and 2018, with the trigger statistics drawn from "a sample of thousands of postmortems over the last seven years", i.e. **2010–2017** ✅ (Workbook App. C, Table C-1). The "roughly 70%" is a 2018 summary of that data ✅ (App. B). Nothing in the canon claims these proportions transfer, and the canon nowhere offers an argument for why they would. A bank whose release stream is mostly vendor-delivered and whose changes are mostly configuration in a packaged core system has a completely different trigger mix from an organisation doing 20 binary pushes a day ✅ (the Workbook's own figure for continuous deployment, ch. 16) — and if its outage mix is dominated by, say, data and pipeline faults, then a **release freeze is a control aimed at the wrong category**.

That is not a small point, and it is the one that should be tested at the door: before adopting a freeze policy on the strength of the 70%, count your own triggers for a quarter and see whether the two push rows dominate. If they do not, the policy still works, but the reason given for it is someone else's reason.

### 13.3 The objection from fairness: the budget cannot tell your fault from someone else's

User behaviour change 9%, service provider change 5%, capacity management 5%, hardware 2% ✅ (Table C-1). These are not the team's errors, and they spend the team's budget. Book ch. 3 acknowledges the case directly: a network outage or datacenter failure reduces the measured SLO, "as a result, the number of new pushes may be reduced for the remainder of the quarter" ✅. The canon's reading is "shared fate" — "the entire team supports this reduction because everyone shares the responsibility for uptime" ✅. The reading a regulator, an auditor or a head of risk will have is different: **the team that did nothing lost its release capacity, and the register cannot show why.** In an estate where accountability is expected to attach to a named function, a control that punishes an innocent team is a control that will be quietly disabled the first time it fires for the wrong reason. The canon's answer (the exemption list of §7.6) exists precisely for this, and §7.6 showed that the second exemption is self-certifying.

### 13.4 The objection from measurement: the soft numbers are the ones about people

The error budget is anchored to a machine-measured count. The toil percentage and the on-call load are not — the toil figure is self-reported in hours or in chosen units (§8.4, §8.6), and the on-call load depends on a page count that is only as good as the alerting configuration. **The canon's most human constraints are its least auditable ones.** A guide that is rigorous about 43.2 minutes and relies on "experience and intuition … not repeatable, objective, or transferable" ✅ (Workbook ch. 6, in its own words about toil measurement) for the 50% cap has a rigour gradient, and the gradient runs the wrong way: the constraint that protects people is the one that can be reported rather than measured.

### 13.5 The objection from accountability: blamelessness as an alibi

"You can't 'fix' people, but you can fix systems" ✅ (book, ch. 15) is a claim about causal explanation, and it is right. It is also a sentence that can be used to end an inquiry at "no individual is accountable". The canon never says the second thing, and the 2018 postmortem chapter's demand for action items with owners, priorities and tracking bugs ✅ is an accountability mechanism — for *actions*. What the canon does not supply is the connection to a regime in which a named person is accountable for the service's resilience; that connection is owned elsewhere in this repository ([incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) §6 on roles, and [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) §3 on board ownership and the three lines). **A bank that adopts blameless postmortems without adopting the accountability layer beside them will discover after its first serious incident that it has bought the vocabulary and not the control.**

### 13.6 The objection from shape: the canon is a serving-path discipline

The four golden signals (latency, traffic, errors, saturation ✅, book ch. 6), the burn-rate tables (Workbook ch. 5), the canary (ch. 16) and the availability SLI all assume a request and a response. The canon does have pipeline material — the 2016 book's ch. 25 on data processing pipelines, and the Workbook's three pipeline rows in Table 2-1 ✅ — so the criticism is not that batch is absent. It is that **the canon has no arithmetic for a nightly window**, which is the single most exposed hour in a bank's estate. For a batch job, "availability" and "freshness" are on opposite sides of the same clock: a job that must be complete before the ledger close has no generous notion of a tolerant rate, and a slow job that is 100% "successful" has still failed its user. The canon's SLI menu offers freshness ✅ but its burn-rate and canary arithmetic is calibrated for steady traffic, and the batch estate's traffic is a step function. That the Workbook added pipeline SLIs and left the arithmetic of batch exposure absent is the most consequential gap for a bank, and §16 records that this guide found no primary-source treatment of it.

### 13.7 The objection from cost: nobody paid for the budget

The canon assumes joint ownership ("the entire team supports this reduction" ✅) and provides no mechanism by which the cost of the freeze is shared with anyone outside the team — no chargeback, no schedule credit, no re-planning. A budget whose cost falls entirely on the party that does not control the release calendar is a budget that will be funded by under-reporting. This one is this guide's argument, not the canon's; it is offered with the observation that the canon's own remedy (a named escalation to the CTO ✅) is exactly the admission that the cost has to be allocated somewhere above the team.

### 13.8 What survives the case

All of the arithmetic survives. §4's 43.2, §5's fourteen-point-four and its rescaling, §9's eight-engineer derivation and the two-incident shift, §11's N+2 and 15× spike, §12's canary budget spend — these are the parts that do not depend on authority, transferability or culture, because they are consequences of a definition. What the case against the canon attacks is its **transmission**: the claim that an organisation can import the budgets and inherit the authority, the trigger statistics and the shared cost that made them bite at Google. That claim the canon never quite makes and the field has quite widely assumed. The right posture is the one this guide takes: adopt the arithmetic, and rebuild the four preconditions of §6.4 locally rather than importing them from the case studies.

---

## 14. The Cymbal Bank Worked Example

**Every number in this section is invented for a fictional bank and is arithmetic illustration, not a benchmark, an observed measurement or a benchmark of any real institution's reliability.** "Cymbal Bank" is used in this repository as its fictional institution; no real bank's internal arrangements appear here. Where a figure is a recognised constant from the canon it is marked ✅ and traced to the page it came from in §15.

### 14.1 The estate, and why only the rail gets a budget

| Service | Users | Change stream | SLO (invented) | Why this target |
|---|---|---|---|---|
| **Instant payments rail** | External, scheme-connected | Frequent releases plus scheme-mandated configuration | 99.95% availability, 4-week rolling; latency 90% < 0.35 s, 99% < 0.9 s | External users; the target is a promise to a counterparty, not internal |
| **Card authorisation** | External, via the network | Monthly plus seasonal configuration | 99.99% availability | The user is a merchant at a terminal |
| **Internet banking** | External | Weekly | 99.5% availability | Used in bursts; the demand is forgiving |
| **End-of-day batch (ledger close)** | Internal and regulatory | Quarterly release window | Freshness: 100% of files by the close deadline (target as written) | A "successful" but late job has failed |

Four services, three different kinds of promise, and one that the canon's SLI menu fits poorly (§13.6). The selectivity is the point made by the ITIL-facing sibling ✅ ([operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §6.1: "you cannot run SLOs and an error budget for every internal tool"): **a budget is a commitment, and a commitment costs something to keep, so it is granted where the user is external and the promise is real.** Only the payments rail is worked in full below.

### 14.2 The SLO document — Appendix A's form, filled in

The canon's Appendix A document has a status block, a service overview, and a table of SLIs and SLOs ✅. Filled in for the rail (all values invented; the *form* is the canon's):

> **Status** Published · **Author** (name) · **Date** 2026-11-02 · **Reviewers** (names) · **Approvers** (names) · **Revisit date** 2027-05-01

| Category | SLI | Measurement point | SLO |
|---|---|---|---|
| Availability | Proportion of API requests returning a status outside 5xx | Load balancer (not the server) | **99.95%** |
| Latency | Proportion of API requests completed within 350 ms; and within 900 ms | Load balancer | **90% within 350 ms; 99% within 900 ms** |
| Window | Four-week (28-day) rolling | — | — |
| Excluded from the SLI | Authorised performance-test traffic; authenticated internal reconciliation calls | Counted and published | **4.1% of requests** in the current window (invented) |

Three choices in that table are the whole method, and each is a §3 decision rather than a §14 one: the measurement point is the load balancer because a server-side success rate counts a client-side timeout as a success ✅ (Workbook ch. 2); the window is four weeks because a 30-day window contains four or five weekends and the rail's weekend mix differs ✅; and the exclusions are *published with their share* because an unpublished exclusion is §7.3's leverage and a published one is a number somebody owns.

### 14.3 The budget, in both forms

Invented volume: **40,000,000 API requests** in the four-week window. Then:

- Availability budget = 1 − 0.9995 = **0.05%** ✅ (definition, Workbook App. B) → 0.0005 × 40,000,000 = **20,000 errors** per window (arithmetic; the canon's own version of this is 1,000 errors per million requests at 99.9%, App. B ✅).
- Time budget on a 30-day month at 99.95% = **21.6 minutes** ✅ (book, App. A). On a **28-day** window it is 0.0005 × 28 × 24 × 60 = **20.16 minutes** — the §4.3 divisor point, applied. The rail's document says four weeks, so the rail's budget is 20.16 minutes and the 21.6 figure is *not* its budget.
- Errors per hour at burn rate 1 = 20,000 ÷ 672 h = **29.76**; request rate = 40,000,000 ÷ 672 h = **59,524 per hour**; the SLO's own error rate is 0.05% ✅.
- **20% postmortem trigger** = 4,000 errors, or 20% of 20.16 min = **4.03 minutes** of full outage ✅ (App. B's threshold applied to the rail's window).
- **Freeze trigger** = 20,000 errors, or 20.16 minutes of full outage in the rolling window ✅.

### 14.4 The alert set, rescaled to the rail's window

The canon's recommended parameters are 30-day constants ✅ (Workbook ch. 5, Table 5-8); rescaled to a 28-day window by the 28/30 factor of §5.4 (this guide's arithmetic):

| Severity | Long window | Short window | Burn rate (28-day) | Budget consumed | Error rate at the rail's 99.95% |
|---|---|---|---|---|---|
| Page | 1 hour | 5 min | **13.44** | 2% | 0.672% (≈ 400 errors/hour) |
| Page | 6 hours | 30 min | **5.6** | 5% | 0.28% |
| Ticket | 3 days | 6 hours | **0.933** | 10% | 0.0467% |

Check the first row against the budget: 0.672% of 59,524 requests/hour = 400 errors in an hour = 2% of 20,000 ✅. Check it against the burn rate: 0.672% ÷ 0.05% = 13.44 ✅. **The alert threshold and the budget are the same fact stated twice**, which is the test to run on any alert rule handed to you: convert it to errors per hour and see whether the number is a budget number.

### 14.5 The quarter, worked to the freeze

Five events in one 28-day window (invented; "min-equivalent" is minutes of full outage, so a partial failure counts pro rata on the request-based budget):

| Day | Event | Budget-equivalent | Cumulative | Consequence under the policy ✅ |
|---|---|---|---|---|
| 3 | Total outage, 6.2 min | 6.2 min | 6.2 min (31%) | >20% → **postmortem mandatory**, ≥1 P0 action |
| 9 | 30% of requests failing for 1.8 min | 0.54 min | 6.74 min (33%) | — |
| 14 | Total outage, 4.4 min | 4.4 min | 11.14 min (55%) | >20% → **postmortem mandatory** |
| 19 | Canary release at 5% of traffic, 90 min, entirely broken | 4.5 min | 15.64 min (78%) | — |
| 26 | Total outage, 4.6 min | 4.6 min | **20.24 min (100.4%)** | **Budget exceeded → freeze** |

The last row is the money shot: **the freeze is triggered by 20.24 minutes against a 20.16-minute budget — four seconds over.** Any practitioner who reads the policy as "we stop when we are well out of budget" has the physics wrong; the threshold is a threshold. And the event that crossed it was not a release but an ordinary outage, on top of a canary whose spend (§12.4) nobody had counted in the quarter's arithmetic until this table was drawn.

Two consequences follow, and both are the guide's own arithmetic:

1. **The freeze's duration is set by the age of the oldest error, not by the depth of the breach.** With a rolling window, the 6.2-minute incident from day 3 leaves the window on day 31. From day 26 to day 31 the rail is frozen — **about five days** — and if nothing new fails it returns to 14.04 min (70% of budget) on day 31 and the freeze lifts. A breach of 0.08 minutes therefore buys a five-day freeze; a breach of six minutes on day 4 would buy a *longer* freeze, because the error's life in the window is fixed at 28 days and the freeze cannot lift until it ages out. **Under a rolling window, the freeze is not paid down — it is waited out.** That is a property of the window choice ✅ (§7.4), not of the policy, and a bank that dislikes it can choose a calendar window and accept §7.4's forgiveness in the other direction.
2. **The canary is a budget line, not a free action.** 4.5 minutes of the quarter's 20.16 were spent by a release that was caught before it reached 95% of traffic. That is the canary working *and* the canary being expensive; §12.4's table is what makes the trade visible.

### 14.6 What the regulator sees, and what it does not

The regulator-facing frame — the regimes, the business impact analysis, impact tolerances, RTO/RPO, third-party resilience and the notification clocks — is owned by [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) (§2, §4–§5, §8, §10), and this guide asserts no supervisory requirement, invents no threshold and cites no clause. Three structural points, offered as structure only:

- **An error budget and an impact tolerance are different instruments measuring different objects.** The budget is an aggregate promise to users over a window; an impact tolerance is a statement about how much disruption a *named important business service* can absorb in a severe-but-plausible scenario ✅ (that framing is the banking sibling's, §5). A green budget across a quarter is not evidence that a tolerance would be met, and a breach of a tolerance would not necessarily show in the budget. They must not be reported as one number, and a governance pack that shows a burn-rate dashboard where an impact-tolerance statement was asked for has answered a different question.
- **A provider's SLO is global, and your view of it is local.** The canon's own evidence: Google Compute Engine's published availability target is "three and a half nines" — 99.95% ✅ (book, ch. 4), and Evernote's account is that "even when GCP SLO graphs are green … Evernote's view of the same SLO might be very different", because "outages isolated to our region … may be 'lost' in the overall rollup to a global level" ✅ (Workbook ch. 3). **A third-party SLO cannot be inherited as your SLO**, and the third-party material that governs what can be contractually relied on is the banking sibling's §10.
- **The auditable artefacts are the documents, not the dashboard.** The SLO document with its approvers and revisit date ✅ (Workbook App. A), the classification log of §7.2, the postmortem trigger list with its thresholds ✅ (book ch. 15), the action-item closure record ✅ (Workbook ch. 10) and the published exclusion share of §14.2 — these are the things a review can read, and each of them is a control in a way that a graph of a burn rate is not. The dashboard is the instrument; the document is the evidence.

### 14.7 The four lessons

1. **State the divisor.** The rail's budget is 20.16 minutes, not 21.6, because its window is four weeks. A team that quotes 21.6 while measuring 28 days has a budget that is 7% too generous and no idea why the freeze came early.
2. **Count the canary.** 4.5 minutes of budget went to a release, and no page fired. Budget consumption is not the same as an incident, which is why the ticket-level alert (the three-day rule of §14.4) exists and why it is the rule most often missing.
3. **Publish the exclusions.** 4.1% of requests were excluded. If that number were 41%, the rail's SLO would be measuring a different service from the one its users use.
4. **Choose the window for its freeze, not only for its fairness.** A rolling window is fairer to users and produces a freeze you wait out rather than pay down. This is a decision with a governance consequence, and it should be taken by the person who will have to explain the freeze.

---

## 15. The Claims Audit

**Method.** On **2026-12-27** thirty-three `sre.google` pages were retrieved with a browser user-agent, converted to text and read: sixteen from `sre.google/sre-book/` (table-of-contents, preface, embracing-risk, service-level-objectives, eliminating-toil, monitoring-distributed-systems, release-engineering, being-on-call, postmortem-culture, practical-alerting, handling-overload, reliable-product-launches, launch-checklist, accelerating-sre-on-call, load-balancing-frontend, availability-table) and seventeen from `sre.google/workbook/` (table-of-contents, preface, colophon, implementing-slos, slo-engineering-case-studies, monitoring, alerting-on-slos, eliminating-toil, on-call, managing-load, postmortem-culture, canarying-releases, engagement-model, simplicity, slo-document, error-budget-policy, postmortem-analysis). Quotations below are verbatim from the extracted text; ellipses mark elision; a figure marked "arithmetic" is this guide's calculation from a quoted figure and is labelled as such wherever it appears.

| # | Claim | Status | Source | Read |
|---|---|---|---|---|
| 1 | SRE book: O'Reilly **2016**, ISBN 978-1-491-92912-4, edited by Beyer, Jones, Petoff, Murphy; 34 chapters, 6 appendices | ✅ | sre-book copyright page; TOC | 2026-12-27 |
| 2 | Workbook: O'Reilly **2018**, ISBN 978-1-492-02950-2, edited by Beyer, Murphy, Rensin, Kawahara, Thorne; 21 chapters, 3 appendices | ✅ | workbook copyright page; colophon; TOC | 2026-12-27 |
| 3 | SLI/SLO/SLA definitions; SLA distinguished by consequences; SLI ≤ target | ✅ | sre-book ch. 4 | 2026-12-27 |
| 4 | "100% is probably never the right reliability target"; the target as "both a minimum and a maximum" | ✅ | sre-book ch. 3 | 2026-12-27 |
| 5 | Appendix A table: 99.9% = 8.76 h/yr, 43.2 min/month; 99.95% = 4.38 h/yr, 21.6 min/month; 99.99% = 52.6 min/yr | ✅ | sre-book App. A | 2026-12-27 |
| 6 | Those rows imply 365-day years, 90-day quarters, 30-day months (43.2 = 0.001 × 30 × 24 × 60) | ✅ arithmetic | sre-book App. A | 2026-12-27 |
| 7 | "a system with an availability target of 99.99% can be down for up to 52.56 minutes in a year"; 2.5 M requests/day at 99.99% → 250 errors | ✅ | sre-book ch. 3 | 2026-12-27 |
| 8 | Error budget = 1 − SLO; 99.9% → 0.1%; 1,000,000 requests in four weeks → 1,000 errors | ✅ | workbook App. B | 2026-12-27 |
| 9 | Policy sentences: four-week freeze "halt all changes and releases other than P0 issues or security fixes"; 20%-of-budget postmortem with ≥1 P0 action item; quarterly class variant; escalation to the CTO; the non-goal; the must/may exemption lists | ✅ | workbook App. B | 2026-12-27 |
| 10 | "Changes are a major source of instability, representing roughly 70% of our outages" | ✅ | workbook App. B | 2026-12-27 |
| 11 | Top eight triggers, 2010–2017: binary push 37%, config push 31% (68% combined), user behaviour 9%, pipeline 6%, provider 5%, performance decay 5%, capacity 5%, hardware 2% | ✅ | workbook App. C, Table C-1 | 2026-12-27 |
| 12 | Root-cause categories: software 41.35%, development process 20.23%, complex behaviours 16.90%, deployment planning 6.74%, network 2.75% | ✅ | workbook App. C, Table C-2 | 2026-12-27 |
| 13 | Burn-rate definition; Table 5-4 (1 → 0.1% → 30 d; 2 → 0.2% → 15 d; 10 → 1% → 3 d; 1,000 → 100% → 43 min) | ✅ | workbook ch. 5 | 2026-12-27 |
| 14 | Recommended parameters, Table 5-8: page 1 h/5 min/14.4/2%; page 6 h/30 min/6/5%; ticket 3 d/6 h/1/10%; short window = 1/12 of long; 36× for 5% in 1 hour | ✅ | workbook ch. 5 | 2026-12-27 |
| 15 | "A 35x burn rate never alerts, but consumes all of the 30-day error budget in 20.5 hours"; three-notification suppression case; 15%-errors-for-10-minutes timing | ✅ | workbook ch. 5 | 2026-12-27 |
| 16 | Toil definition, six attributes, 50% goal, "toil tends to expand if left unchecked"; the Geisser epigraph | ✅ | sre-book ch. 5 | 2026-12-27 |
| 17 | 50% engineering / ≤25% on-call / up to 25% other operational; eight engineers for 24/7 primary+secondary on week-long shifts, one week a month; six per site for dual-site | ✅ | sre-book ch. 11 | 2026-12-27 |
| 18 | 6 hours per incident on average → max two incidents per 12-hour shift; median paging value should be 0; "operational underload"; compensation cap as a limit | ✅ | sre-book ch. 11 | 2026-12-27 |
| 19 | "We target a maximum of two incidents per on-call shift"; shift length ≤12 hours; the 5-pages-per-shift team with one-third of shifts over budget | ✅ | workbook ch. 8 | 2026-12-27 |
| 20 | Toil measurement: identify, choose a unit, track continuously, account for context switching; toil taxonomy of six categories; "spectrum rather than a binary classification" | ✅ | workbook ch. 6 | 2026-12-27 |
| 21 | Blameless postmortem definition; the trigger list (downtime, data loss, on-call intervention, resolution time, monitoring failure, stakeholder request); "not punishment"; "define criteria before an incident" | ✅ | sre-book ch. 15 | 2026-12-27 |
| 22 | Action items filed as bugs and monitored for closure; the three-years-later recurrence bounded by those actions; the example postmortem's mitigative-only action items | ✅ | workbook ch. 10 | 2026-12-27 |
| 23 | QPS and static proxies are a poor capacity model; 100 tasks × 500 rps = 50,000 qps; four criticality values; provision for all CRITICAL and CRITICAL_PLUS | ✅ | sre-book ch. 21 | 2026-12-27 |
| 24 | Launch spikes "up to 15 times higher than initially estimated"; load testing "required for most launches"; N+2 in the launch checklist | ✅ | sre-book ch. 27, App. E | 2026-12-27 |
| 25 | Four release-engineering principles; hermetic builds; cherry picking; versioned toolchain | ✅ | sre-book ch. 8 | 2026-12-27 |
| 26 | Canary/control definition; SLIs as canary metrics; duration tied to deployment velocity; "only one canary deployment at a time" | ✅ | workbook ch. 16 | 2026-12-27 |
| 27 | GCE's target is "three and a half nines" (99.95%); Evernote's view of the same SLO can differ while the provider's graph is green | ✅ | sre-book ch. 4; workbook ch. 3 | 2026-12-27 |
| 28 | The four preconditions for an error-budget culture; "an SLO without teeth"; rolling-vs-calendar window advice and "integral number of weeks"; "five or fewer" SLI types; 90%<100 ms and 99%<400 ms | ✅ | workbook ch. 2 | 2026-12-27 |
| 29 | Appendix A SLO document: dated 2018-02-19, four-week rolling window, 97% availability, 90% ≤0.4 s and 99% ≤0.85 s, measured at the load balancer | ✅ | workbook App. A | 2026-12-27 |

**Flagged (⚠), and why.**

| Claim | Status | Why |
|---|---|---|
| The sibling's 43.8 min/month at 99.9% and 21.9 min/month at 99.95% ([zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.1) | ⚠ | Arithmetically right on a 365.25-day year (30.4375-day month); the canon's table is 365/90/30. Both correct; the divisor differs. Printed at §4.3 rather than reconciled. |
| The workbook's own example doc uses 99.9% and 97%; the availability appendix's rows are 99.9%/99.95%. | ⚠ | Different examples in the same book; neither is a recommendation for a particular service, and the Workbook says so. |
| "Roughly 70%" | ⚠ | The table behind it sums to 68%; the figure is a rounding in a prose sentence, and the data is 2010–2017 only. |
| The 20% postmortem trigger as a "derived" number | ❌ | No derivation is given anywhere in the pages read; the count remains a policy choice. |

**Rejected, with the reason.**

- **"The error-budget policy is in the 2016 SRE book."** Rejected: the policy is **Workbook Appendix B**, published 2018 ✅. The 2016 book motivates error budgets in ch. 3 and contains no policy document.
- **"The canon's month is one twelfth of a year."** Rejected: Appendix A's own rows are consistent only with a 30-day month (43.2 minutes at 99.9%) ✅.
- **"The burn-rate thresholds are empirically derived."** Rejected: the Workbook presents them as recommended starting parameters that "depend on the service and the baseline page load" ✅ — they are the output of two policy choices (§5.2), not of a fit.

---

## 16. What Could Not Be Verified

Seven entries, none of them filled in from memory.

1. **❌ Any quantitative evidence that blameless postmortems improve reliability.** The Workbook's claim is "our experience shows that a truly blameless postmortem culture results in more reliable systems" ✅ — an assertion of experience with no study, sample or comparison published on the pages read. The canon's one outcome anecdote is the three-years-later recurrence ✅ (ch. 10), which is a case, not evidence.
2. **❌ Whether the 2010–2017 trigger distribution still describes the same organisation's outages.** No updated appendix, later edition or follow-up publication was found on the retrieved pages. Every use of "roughly 70%" in this guide is therefore a 2018 statement about 2010–2017 data, and §13.2 treats it as a prior to be re-derived rather than a fact to be applied.
3. **❌ Any arithmetic for a nightly batch window.** This guide did not retrieve the book's ch. 25 (Data Processing Pipelines), so §13.6's claim is scoped to the pages retrieved. What is missing from the retrieved pages is any formula converting a batch miss into a budget spend where "availability" and "freshness" trade against the same deadline.
4. **❌ A formula for converting a partial-outage minute into an error count when traffic is non-uniform.** The book's Appendix A note says the aggregate metric is *more useful* where load varies ✅, but no conversion is given, and §4.4's table of three failure modes is this guide's argument rather than a source's derivation.
5. **⚠ The on-call compensation proportion.** The book says compensation is "capped at some proportion of overall salary" ✅ and does not give the proportion. No figure is printed here.
6. **⚠ O'Reilly's own product pages for the two books** were not retrieved this pass; the publication years and ISBNs are taken from the books' **own copyright pages** on `sre.google`, which is the stronger source, so this omission does not weaken #1 and #2 in §15.
7. **⚠ One retrieval failure, recorded for completeness:** `https://sre.google/sre-book/relaunch/` returned HTTP 404 this pass (it was a guess at a URL, not a known page). The forty-page-per-book chapter list retrieved from the two tables of contents is therefore the authority for what exists, not this guide's memory.

Two things deliberately not sought, for the record: **any adoption rate, market share, salary or headcount survey** (none is used, so none is needed), and **any vendor's SLO or reliability claim beyond the two Google targets quoted from the canon itself** (§14.6).

---

## 17. The Glossary, the Cross-References, and the Closing Sign-off

### 17.1 The glossary

| Term | Definition as used here |
|---|---|
| **SLI** | "A carefully defined quantitative measure of some aspect of the level of service that is provided" ✅ (book ch. 4). |
| **SLO** | "A target value or range of values for a service level that is measured by an SLI" ✅ (book ch. 4). |
| **SLA** | "An explicit or implicit contract with your users that includes consequences of meeting (or missing) the SLOs they contain" ✅ (book ch. 4). |
| **Error budget** | "1 minus the SLO of the service" ✅ (Workbook App. B): the tolerable volume of bad outcome in a window, in minutes or in counted errors. |
| **Burn rate** | "How fast, relative to the SLO, the service consumes the error budget" ✅ (Workbook ch. 5); burn rate 1 exhausts the window exactly at its end. |
| **Multiwindow, multi-burn-rate alerting** | The sixth and recommended alerting iteration ✅ (Workbook ch. 5): a long window for confirmation, a short window (~1/12 the long) for reset time. |
| **Error budget policy** | The written rule turning a spent budget into consequences: halt changes, mandatory postmortem with a P0 item, escalation ✅ (Workbook App. B). |
| **Freeze** | Halting "all changes and releases other than P0 issues or security fixes until the service is back within its SLO" ✅ (App. B). |
| **Toil** | "Manual, repetitive, automatable, tactical, devoid of enduring value, and … scales linearly as a service grows" ✅ (book ch. 5). |
| **Overhead** | Administrative work "not directly tied to running a production service" — meetings, goal-setting, HR paperwork ✅ (book ch. 5). |
| **Operational work** | The category the 50% cap applies to: "both toil- and non-toil-intensive work" ✅ (Workbook ch. 6). |
| **On-call** | Being available for a set period and ready to respond with appropriate urgency ✅ (Workbook ch. 8). |
| **Pager budget** | The per-shift incident target: "a maximum of two incidents per on-call shift" ✅ (Workbook ch. 8; book ch. 11). |
| **Postmortem** | A written account identifying contributing causes "without indicting any individual or team" ✅ (book ch. 15). |
| **P0 action item** | The highest-priority fix; required "at least one" in a postmortem triggered by the 20% rule ✅ (Workbook App. B). |
| **Criticality** | The four request classes CRITICAL_PLUS / CRITICAL / SHEDDABLE_PLUS / SHEDDABLE; capacity must be provisioned for the top two ✅ (book ch. 21). |
| **N+1 / N+2** | Spare-unit provisioning: N+1 survives one loss during normal operation, N+2 survives one loss during a maintenance outage (§11.3 arithmetic). |
| **Canary / control** | The changed and unchanged parts of a service in "a partial and time-limited deployment of a change … and its evaluation" ✅ (Workbook ch. 16). |
| **Time-based availability** | Share of time the service is up ✅ (book ch. 3) — the form the canon says is "usually not meaningful" for globally distributed services. |
| **Aggregate availability** | Share of requests that succeed over a rolling window ✅ (book ch. 3) — the canon's preferred form. |
| **Rolling / calendar window** | A moving window (recommended as an integral number of weeks ✅, Workbook ch. 2) versus an aligned period such as a calendar month. |
| **SLO document** | The written artefact: status, author, approvers, revisit date, SLI expressions, measurement points, window, exclusions ✅ (Workbook App. A's form). |

### 17.2 The cross-references

- [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) — **the AI-era owner.** §2 is the one-page summary that defers here; §3–§11 own what a non-deterministic component does to the indicator, the second ledger, toil, the agent in the rotation and blamelessness when the actor was a model. This guide owns the canon those sections read forward.
- [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) — **the ITIL owner.** §2–§5 and §7 own the service-management frame, the practices and the framework comparison; §6 is the brief overlay whose substance this guide supplies. Read §7.3 there for how SRE composes with ITIL rather than competing with it.
- [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) — **the design-side owner.** §2 for the nines, MTBF/MTTR and series/parallel availability (with §4.3 here on the divisor disagreement), §3 for deployment mechanics, §7 for chaos, §8 for the resilience patterns that implement load shedding.
- [incident_management_best_practices_guide.md](incident_management_best_practices_guide.md) — **the incident-response owner.** §4.2 for the alerting decision and the four alert properties, §12 for the postmortem review, §6 for roles and the DRI distinction.
- [chaos_engineering_guide.md](chaos_engineering_guide.md) — **the failure-injection owner**; its §7 derives an experiment's tolerance band from the error budget, which is the one place the budget is a safety constraint rather than an accounting one.
- [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) — **the regulator-facing owner.** §2 the regimes, §4–§5 the BIA and impact tolerances, §8 RTO/RPO, §10 third-party resilience; §14.6 here says only what an error budget is *not*.
- [../management/resilience_engineering_guide.md](../management/resilience_engineering_guide.md) — **the safety-science cousin**: Hollnagel, Safety-I/II, work-as-done. A different discipline, cited once in §10.5 so the two names are not confused.
- [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.5 and [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §6.3 — the two places this repository previously quoted the freeze sentence, the 20% trigger, the 70% figure and the 1,000-errors-per-million example. This guide is now the derivation behind both.

### 17.3 The closing sign-off

The canon is one promise and four instruments, and the promise is the only part that has to be believed. Everything else — the SLI expression, the 30-day divisor, the burn-rate rescaling, the four policy sentences, the eight engineers, the two incidents per shift, the 20% trigger, the canary's budget spend — is arithmetic, and arithmetic can be checked. What cannot be checked is whether the number you have written down is a promise you meant: whether 99.95% is what the person at the terminal was told, or what a document says because someone once chose a round figure and nobody has revisited it since.

So the closing advice is the one the canon's own form implies. Write the promise down, with the window and the divisor next to it. Publish the part of the traffic you have chosen not to measure. Name the person who decides when two parties disagree. And read the table in §14.5 once more before you sign, because the freeze is not a deterrent you hold in reserve — it is a date on a calendar, and under a rolling window it is the day the oldest error finally ages out.

*— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore. The budget is 1 − SLO; the argument is about who defines the 1.*
